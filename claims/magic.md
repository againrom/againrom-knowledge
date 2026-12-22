# Claim registry — MAGIC (spells: the book, the cast, the damage and the resistance)

Level 2 ledger. Index: [registry.md](registry.md) · spec: [`formats/magic/format.md`](../formats/magic/format.md). Legend: `✔ promoted` (also in the spec) · `● active` · `✖ retracted`. IDs are permanent.

Not a file format — the **simulation area** that turns a learned spell into a wound or a buff. It
sits on `claims/hero.md` (the skills, Mind, mana and the five protections are that ledger's fields)
and on `claims/databin.md` (the `Data.bin` **Spells** table is the parameter source), and it owns
the two things neither of those does: the `Spell` / `Spellbook` / `Effect_DirectDamage` classes,
and the one routine that resolves a hit of any kind. Opened by
[EXP-0065](../experiments/EXP-0065-magic/).

**Why its own ledger and not more `HERO-*` rows.** The consumer question is different — "cast a
spell" rather than "build a hero" — and half of what is below is reached by actors that are not
heroes at all: a monster with a `knownSpells` column, an enchanted weapon, the AI. Two rows this
round went the other way for the same test and are in `claims/hero.md`, because their subject is
the actor's own fields: `HERO-REGEN-021` and `HERO-DAMAGE-022`.

Vocabulary is the **engine's own**: the 28 spell names are the array at `L05034` in `rom.exe`
and `Data.bin`'s own `Spell Name` column, which agree 28/28; the column names are `Data.bin`'s
title arrays; `permanent`/`singleuse`/`charges`/`duration`/`continuous` are the image's literals.
Runtime column *i* is title *i+1* throughout (`DAT-GRAM-003`, `HERO-EQUIP-017`). `__ftol`
(`R0279`) truncates toward zero; `IDIV` truncates toward zero.

**EXP-0243 correction controlling the older rows below.** `MAGIC-POWER-004`'s and
`MAGIC-SING-019`'s `min(power/20+2,7)` quantity is Prismatic Spray's ranked-path final victim-list
count, not a radius: the primary victim is first and consumes one place. Empty A returns the primary
before reading the cap. `MAGIC-TARGET-017`'s diplomacy
absence applies to the spell-effect dispatcher, not this selector; the selector directly invokes
the group candidate builder, whose ordinary secondary candidates have already passed its
first-member diplomacy filter. `MAGIC-BOLTLIST-071`'s open fill is closed: simulation sends those
selected ids in list order, and client opcode `0x8a` or `0x8c` copies them into the caster or
temporary projectile source at `+0xac/+0xb0`. The former `L05035` attribution is unrelated.
Those changed-meaning clauses are recorded in `retracted.md`; the new `MAGIC-SPRAY-*` rows are the
current account.

| ID | Claim | Confidence | Status | Evidence |
|----|-------|------------|--------|----------|
| MAGIC-REACH-178 | Fire Ball's calculated range and the order's range are separate stored values. | High / Unknown | ● active | [EXP-0369](../experiments/EXP-0369-cast-reach/) (`evidence/measurements.json`, `verification.md`) |
| MAGIC-REACH-179 | Unit-target cast order8 has a facing gate followed by a footprint-gap comparison, with a self-target bypass. | High / Medium | ● active | [EXP-0369](../experiments/EXP-0369-cast-reach/) (`evidence/orders.tsv`, `evidence/instructions.tsv`) |
| MAGIC-REACH-180 | Point-target cast order9 uses whole-cell maximum-axis distance, and neither selected predicate directly reads altitude. | High | ● active | [EXP-0369](../experiments/EXP-0369-cast-reach/) (`evidence/`, `EXP-0369.md`) |
| MAGIC-REACH-181 | Ordinary client Fire Ball selects a point even over an actor, and the selected cursor arm has a separate aggregate visibility-field gate. | High / Medium | ● active | [EXP-0369](../experiments/EXP-0369-cast-reach/) (`evidence/measurements.json`, `verification.md`) |
| MAGIC-CONSUME-142 | Shipped non-spell Potions have three effects on state, not one universal timer. | High / Medium | ✔ promoted | [EXP-0275](../experiments/EXP-0275-consumable-use/) |
| MAGIC-CONSUME-143 | Timed potion identity is zero, shared across characteristics, and repeat use preserves the old kind. | High | ✔ promoted | [EXP-0275](../experiments/EXP-0275-consumable-use/) |
| MAGIC-CONSUME-144 | Timed potion expiry and save/load preserve the existing attachment, not a fresh potion duration. | High / Medium | ✔ promoted | [EXP-0275](../experiments/EXP-0275-consumable-use/) |
| MAGIC-SPRAY-134 | On the ranked path, Prismatic Spray's capped argument is the final victim-list count and the primary consumes one place; an empty candidate list returns the primary without reading the cap. | High | ● active | [EXP-0243](../experiments/EXP-0243-prismatic-victims/) |
| MAGIC-SPRAY-135 | Book and caster-item Prismatic Spray converge on the same selector; a fighter rider does not, and shipped script instants contain no Prismatic Spray. | High / Medium / Unknown | ● active (amended) | [EXP-0243](../experiments/EXP-0243-prismatic-victims/) |
| MAGIC-SPRAY-136 | The selected victim order is the visible Prismatic Spray branch order. | High | ● active | [EXP-0243](../experiments/EXP-0243-prismatic-victims/) |
| MAGIC-SPRAY-137 | The selector's secondary rank is deterministic, uses unchecked fixed pointer and winner storage, and is independent of cast range. | High | ● active | [EXP-0243](../experiments/EXP-0243-prismatic-victims/) |
| MAGIC-SPELL-001 | A spell is a 0x14-byte handle onto a `Data.bin` Spells row, and the id space is 1..28 with the game's own names. | High | ● active | [EXP-0065](../experiments/EXP-0065-magic/) |
| MAGIC-BOOK-002 | The spellbook is a sparse array subscripted by spell id, and "knowing" a spell is a non-null slot. | High / Unknown | ● active | [EXP-0065](../experiments/EXP-0065-magic/) |
| MAGIC-CAST-003 | `R0268` is the cast, and the whole cost is one flat column subtracted once. | High | ● active (partially retracted) | [EXP-0065](../experiments/EXP-0065-magic/) |
| MAGIC-POWER-004 | What a magic school skill buys — `power = clamp(skill[school] + Mind − 30, 0, 100)`, and it is not the weapon skill's term. | High | ● active (partially retracted) | [EXP-0065](../experiments/EXP-0065-magic/) |
| MAGIC-DMG-005 | A damage spell becomes an `Effect_DirectDamage` whose elemental kind is its own school, and the second damage byte is a spread. | High | ● active | [EXP-0065](../experiments/EXP-0065-magic/) |
| MAGIC-RESIST-006 | A resistance is a straight percentage, it applies only to the elemental component, and a spell never rolls to hit. | High / Unknown | ● active (amended) | [EXP-0065](../experiments/EXP-0065-magic/) |
| MAGIC-ITEM-007 | `castSpell` is a dead arm of the effect dispatch because a castSpell effect is never applied — it is read as data. | High | ● active (amended, partially retracted) | [EXP-0065](../experiments/EXP-0065-magic/), [EXP-0191](../experiments/EXP-0191-itemcast-training/) |
| MAGIC-SHAPE-008 | Two `Data.bin` columns decide a spell's shape, and they are read at four sites in the apply's tail. | High / Unknown | ● active (partially retracted) | [EXP-0065](../experiments/EXP-0065-magic/) |
| MAGIC-EFFMODE-009 | The four gate bits of `effect+0x3d` are the game's own five duration words. | High | ● active | [EXP-0065](../experiments/EXP-0065-magic/) |
| MAGIC-MIND-010 | Everything Mind does to magic: the power term, the Prismatic victim cap through the one unclamped helper, the AI's decision to cast at all, and one spell arm that reads the *target's* Mind. Nothing else. | High / Unknown | ● active | [EXP-0066](../experiments/EXP-0066-mind-spirit/) |
| MAGIC-SPIRIT-011 | Spirit reaches magic through exactly two derived fields and one spell arm — and never directly. | High / Unknown | ● active | [EXP-0066](../experiments/EXP-0066-mind-spirit/) |
| MAGIC-AI-012 | What decides whether a monster casts — and Mind above 59 makes it cast *less*. | High / Medium | ● active | [EXP-0066](../experiments/EXP-0066-mind-spirit/), [EXP-0387](../experiments/EXP-0387-creature-spellbook/EXP-0387.md) |
| MAGIC-221 | The spell a creature picked — from either the per-slot draw or the Mind-gated walk — reaches a cast order through `R0209`'s own 28-entry jump table, which sends 16 ids to the shared writer `R0018`, 10 to a kind-9 order ... | High / Medium | ● active (amended) | [EXP-0387](../experiments/EXP-0387-creature-spellbook/EXP-0387.md) |
| MAGIC-CEIL-013 | The reachable domain of the power, the one consumer that reads it unclamped, and the twelve expressions that consume it. | High / Medium | ● active (amended, superseded) | [EXP-0066](../experiments/EXP-0066-mind-spirit/) |
| MAGIC-ARM-014 | 28 spells are 17 rules, and a spell with damage never reaches its own. | High | ● active | [EXP-0067](../experiments/EXP-0067-spell-catalogue/) |
| MAGIC-EFFECT-015 | What an arm builds: the `Effects` column supplies the kind, the arm supplies the number, and only the first record of the column is ever parsed. | High / Medium | ● active (amended) | [EXP-0067](../experiments/EXP-0067-spell-catalogue/) · [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) |
| MAGIC-ATTACH-016 | `actor+0x144` is a bitmask of timed-effect ids (including non-spell Potion id 0), same-id timed effects do not stack, and Bless and Curse annihilate each other. | High | ● active (amended, partially retracted, superseded) | [EXP-0067](../experiments/EXP-0067-spell-catalogue/), [EXP-0179](../experiments/EXP-0179-effect-action/)  · [EXP-0275](../experiments/EXP-0275-consumable-use/) · [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) |
| MAGIC-TARGET-017 | Two different columns decide what a spell is aimed at, they disagree on one shipped row, and Prismatic Spray has a separate selector. | High | ● active (partially retracted) | [EXP-0067](../experiments/EXP-0067-spell-catalogue/) |
| MAGIC-TRAIN-018 | Casting trains the spell's own school by half its mana cost, and only for a hero. | High | ● active (amended, partially retracted) | **[EXP-0067](../experiments/EXP-0067-spell-catalogue/)**, **[EXP-0135](../experiments/EXP-0135-skill-raise/)**, **[EXP-0191](../experiments/EXP-0191-itemcast-training/)** |
| MAGIC-SING-019 | Eight spells do something no other spell does, and each is a named instruction rather than a shape. | High / Medium | ● active (amended, partially retracted) | [EXP-0067](../experiments/EXP-0067-spell-catalogue/), [EXP-0191](../experiments/EXP-0191-itemcast-training/) |
| MAGIC-AUTOCAST-020 | A weapon-borne spell has two triggers, not one, and they are exact complements — the caster's attack is *replaced* by the cast while the fighter's carries it as a rider. | High | ● active | [EXP-0137](../experiments/EXP-0137-staff-autocast/) |
| MAGIC-AUTOCAST-021 | A caster attacking with a spell-carrying weapon cannot miss and cannot be absorbed, and the reason is structural: the routine that rolls is never entered. | High | ● active (amended) | [EXP-0137](../experiments/EXP-0137-staff-autocast/) |
| MAGIC-STAFF-022 | The character generator hands a caster a staff and only a staff, and that is a fact about distribution — nothing in the image refuses an item on account of class. | High | ● active | [EXP-0137](../experiments/EXP-0137-staff-autocast/) |
| MAGIC-SPELLHOP-023 | `MAGIC-ITEM-007`'s open hop is dead code, and the question it framed has a false premise: nothing in the image resolves a weapon's spell by NAME. | High | ● active | [EXP-0137](../experiments/EXP-0137-staff-autocast/) |
| MAGIC-ICON-024 | A spell's icon is a POSITION in one pre-composited strip, not an indexed cell — and four of the twenty-eight spells have none. | High | ● active | [EXP-0139](../experiments/EXP-0139-spell-pictures/) |
| MAGIC-ICON-025 | The panel's other per-slot decisions, and the two shipped text tables cut 24 and 28. | Medium | ● active | [EXP-0139](../experiments/EXP-0139-spell-pictures/) |
| MAGIC-PIC-026 | The picture a cast puts on the map is COMPUTED, not looked up: `2*spellId + 8`, or `+9` for the burst variant — and seven spells compute an id no art defines. | High / Medium | ● active | [EXP-0139](../experiments/EXP-0139-spell-pictures/) |
| MAGIC-PIC-027 | The wire, and the parity fork: an EVEN picture id puts nothing on the map. | High / Unknown | ● active (amended, superseded) | [EXP-0139](../experiments/EXP-0139-spell-pictures/) |

### MAGIC-REACH-178

**Fire Ball's calculated range and the order's range are separate stored values.** Both preserved definitions have ID2, Sphere1 and Max Range10. Constructor resolver `R0624` stores parameter6's low byte to Spell+9 at `L03040`. `R0904` clamps signed skill[Sphere]+Mind-30 to 0..100; `R0625` reloads parameter6 and adds integer power/30 when its byte is nonzero, producing10..13 for Fire Ball. Player handler stores `L05036/L05037` and `L05038/L05039`, and unit constructor `L05040/L00075`, copy Spell+9 into order+0x14, replacing weapon reach. Nineteen original producer and 12 terminal-copy executions distinguish clamp/division boundaries, zero/changed base and copied ranges. These are snapshots: the selected player handlers initially set parent state0x0d/0x0e and order kind0.

**Confidence.** High for the two-root scalar data and named conditional producer/copy operations. Unknown whether current power is refreshed before every order decision, and the intervening parent state to child kind8/9 path.

**Original status.** ● active

**Evidence.** [EXP-0369](../experiments/EXP-0369-cast-reach/) (`evidence/measurements.json`, `verification.md`)

### MAGIC-REACH-179

**Unit-target cast order8 has a facing gate followed by a footprint-gap comparison, with a self-target bypass.** `L00108` calls `R0041` unless caster equals target at `L05041`. The predicate requires mover+0 to equal `R0051`'s direction, then compares the low byte from `R0036` unsigned <= order+0x14. For each axis, c=u16(((size+2*cell+511)<<7)+fraction); gap=max(abs(cCaster-cTarget)-(sizeCaster+sizeTarget)*128,0); distance=1+floor(max(gapX,gapY)/256). Cell/fraction come from Position+0/+1 and+4/+5, and typed virtual+0x1c reaches `R0256`, actor+0x49 tokenSize. Success installs action0x0d/Spell/target; refusal reaches approach `R0042`. Original fragments discriminate maximum-axis from Euclidean/Manhattan distance, both footprint contributions, wrong facing and self at range0.

**Confidence.** High for these typed conditional branches, arithmetic and rejecting mutation. Medium for gameplay inference: execution begins after parent gates, stops at approach or success stores, and does not witness movement or release. Other virtual receiver classes remain Unknown.

**Original status.** ● active

**Evidence.** [EXP-0369](../experiments/EXP-0369-cast-reach/) (`evidence/orders.tsv`, `evidence/instructions.tsv`)

### MAGIC-REACH-180

**Point-target cast order9 uses whole-cell maximum-axis distance, and neither selected predicate directly reads altitude.** `L05042` calls `R0086`; it requires mover+0 to equal `R0089`'s direction from current Position+0/+1, then measures max(abs(dx),abs(dy)) from Position+2/+3 to the packed point. Size and fraction do not enter this distance. Success installs action0x0e/Spell/cell; refusal reaches approach `R0087`. The 388 unit/point axis/diagonal cases at range10 admit10 and refuse11 for centred1x1 actors with matched facing, at caster height64 and distinct target heights32/64/96. Coincident cells have one height. Both complete typed predicates and heading helpers produce zero world reads; range11/13 controls move the cutoff accordingly.

**Confidence.** High for the local instruction contract, finite original-fragment sweep and JA-to-JBE controls. The altitude negative is confined to these predicates and selected child-order arms. Parent AI-state, upstream sight, native release, and naturally reachable non-centre/stored-coordinate diagnostic states remain Unknown.

**Original status.** ● active

**Evidence.** [EXP-0369](../experiments/EXP-0369-cast-reach/) (`evidence/`, `EXP-0369.md`)

### MAGIC-REACH-181

**Ordinary client Fire Ball selects a point even over an actor, and the selected cursor arm has a separate aggregate visibility-field gate.** Ordinary selector index1 reads 0 from `L00200+4` through `R0094`; click adds 1 and command remap `L00198+8` remains 2. The `R0211` click arm reaches point builder `R0090` with no hit, a non-actor hit or an actor-class hit; changing only the target-type table cell to 1 exposes unit builder `R0091`. The ordinary point opcode0x1f remains the existing AI-CLICK-050/AI-CMD-032 contract. `R0218` sets capability0x400 when four tile words OR/mask differently from0xc000; selected-spell cursor arm `L05043..L01421` then changes cast to move. An aggregate0xc000 passes, including mixed0x8000/0x4000 corners; no individual-visible-corner equivalence is claimed. Neither fragment compares caster distance.

**Confidence.** High for the pinned table identity, conditional original click/cursor execution and mutation. Medium for whole client/gameplay inference: prior cursor selection, later modifiers, builder/network reception, altitude-to-visibility updates and projected screen-plane production are not executed. No global absence of a visibility gate follows.

**Original status.** ● active

**Evidence.** [EXP-0369](../experiments/EXP-0369-cast-reach/) (`evidence/measurements.json`, `verification.md`)

### MAGIC-CONSUME-142

**Shipped non-spell Potions have three effects on state, not one universal timer.** Both roots contain four mode 0 +1 attribute potions (Body/Reaction/Mind/Spirit), four mode 0 current-health/current-mana potions (+30/+100), and five mode 1 temporary rows. `R0935` converts mode 0 to 8 before `R0612`; mode 8 applies once and stores no attachment. Attribute cases2..5 in `R0843` add to live words +84/+86/+88/+8a and skip modifier bytes +d4..d7 when bit 8 is set; the effect arm first caps at 100, then its common tail `L04870..L06977` invokes actor vt+50, the Human `R0280` derivation that caps live values at `50 + signed modifier`. A potion at the effective cap can therefore be consumed without raising the stat. Health/mana cases6/9 clamp to maxima. Timed rows are Antipoison (actual kind 16 absorption, +50 for 480 ticks), Health/Mana Regeneration (kind 8/11, +100 for 960), and Fighter/Mage Bonus (kind 8/11, +250 for 1920). They modify regeneration percentages or absorption, not per-tick healing directly. Mana-regeneration kind 11 has a mage-bit gate in the apply consumer, not a Potion input refusal.

**Confidence.** High for connected original mode/apply/derive branches; Medium for matching two-root authored population.

**Original status.** ✔ promoted

**Evidence.** [EXP-0275](../experiments/EXP-0275-consumable-use/)

### MAGIC-CONSUME-143

**Timed potion identity is zero, shared across characteristics, and repeat use preserves the old kind.** `R1049` initializes Effect Token+0c=0; `R1000` sets kind+3c, mode+3d and operands+40/+42 but not that id, and `R0891 → R0992 → R0999` is the authored Potion path. `R0612` considers only mode bits 1/2 timed, then searches actor+20 for equal Token+0c. Missing id copies/applies/appends the effect. Present id with incoming continuous bit 2 refreshes only old duration; otherwise it un-applies old, copies only new low magnitude and duration, and re-applies old. Kind, mode and id are not replaced. Thus Health Regeneration followed by Mana Regeneration before expiry keeps health regeneration, and reverse order keeps mana regeneration; Fighter Bonus then Health Regeneration lowers the existing health bonus to 100 and resets duration to 960. All five shipped timed potion rows collide at id 0 and set mask bit 0; no per-kind stack or magnitude sum exists on this path.

**Confidence.** High; constructor/parser identity and exact old-object stores refute per-kind refresh. Runtime sequence remains an unwitnessed, falsifiable prediction.

**Original status.** ✔ promoted

**Evidence.** [EXP-0275](../experiments/EXP-0275-consumable-use/)

### MAGIC-CONSUME-144

**Timed potion expiry and save/load preserve the existing attachment, not a fresh potion duration.** Actor tick `R0037`, except terminal act `0x10`, iterates actor+20 and invokes Effect vt+38=`R0673` before its health branch. Duration/continuous are bits 1/2; charges bit 4 alone is not timed. Continuous reapplies when remaining counter is divisible by 8; counters >9600 skip decrement. Others decrement; on zero, non-continuous un-applies, all clear the id bit and set mode bit 128, which the actor loop removes. Unit Serialize `R0210` passes actor+20 to `R0951`, actor+d4 to the 0x40-byte block serializer `R1570`, and stores live attributes, health/mana and actor+144. Effect `L08329` saves/loads kind, mode, packed magnitude/remaining duration and Token id after the Token head; no attach/restart runs in those readers. Human `L08212 → R0954` delegates Unit. The static record thus carries remaining duration plus already-applied modifiers and live persistent attribute changes; only transient Effect+44 is omitted. The 27 existing first-Effect save witnesses include 18 kind 8/mode 1/id 0 records: 17 hold duration 960 and EN game0007 holds776. Nine others are kind 41/mode 0/id 0. These first-class-body measurements do not identify the attachment owner or prove a newly executed drink-save-reload sequence.

**Confidence.** High for writer/reader and expiry; Medium for archived witnesses; runtime reload and town-to-mission transfer effects Unknown.

**Original status.** ✔ promoted

**Evidence.** [EXP-0275](../experiments/EXP-0275-consumable-use/)

### MAGIC-SPRAY-134

**On the ranked path, Prismatic Spray's capped argument is the final victim-list count and the primary consumes one place; an empty candidate list returns the primary without reading the cap.** `R0269` passes `(u8)min(power/20+2,7)` as the fourth stack argument to `R0109(session,caster,primary,out,cap)`. The selector clears `out`, selects secondaries into ten fixed winner slots, then appends `primary` first, appends winners in selection order while skipping a winner equal to `primary`, and removes the tail while `out.count > cap`. The cap is neither a radius nor an attempt budget: each of `cap` winner scans examines every admitted candidate before the final list is truncated. With nonempty A, a zero cap removes even the primary; with empty A, the early return preserves it. The ordinary authored book/item domain supplies 2..7, but the item expression has no lower clamp and is narrowed to a byte before the call.

**Confidence.** High. The complete caller and selector fix the argument order, clear, empty-A early return, fixed winner storage, append order, duplicate test and ranked-path tail removal. `selector-model.csv` is a fixed illustration of those instructions, not separate evidence.

**Original status.** ● active

**Evidence.** [EXP-0243](../experiments/EXP-0243-prismatic-victims/)

### MAGIC-SPRAY-135

**Book and caster-item Prismatic Spray converge on the same selector; a fighter rider does not, and shipped script instants contain no Prismatic Spray.** A book cast derives power from the Sphere-2 actor expression. With `caster+0x68 != 0`, `R0269` instead finds the item's kind-`0x29` effect and uses signed `effect+0x42`; both divide by 20, add 2 and clamp only above at 7. Actor states `0x0d` and `0x0e` both reach `R0268`; its id-14 arm calls this selector directly. A caster item's admission path reaches that arm while item context is live, after which `R0002` refuses id 14 to prevent a duplicate; a fighter rider reaches only that refusal. Script instant 24 structurally creates state `0x0d` with a unit target and would converge; instant 21 creates state `0x0e` with a null target, while the selector dereferences the primary before any null gate. Both preserved campaign roots contain zero spell-14 instances among 35 instant-21 and 20 instant-24 records. `Spell+0x09`, derived separately from Max Range plus the power bonus, is copied into order `+0x14` and governs cast approach/admission; it is not the selector cap and does not bound the secondary group-sight population.

**Confidence.** High for the routes, formulas and separate order-range field, each asserted as executable bytes on both roots and discriminated by the item/book branch. Medium for the dual-root shipped-script absence. The instant-21 null-target fault is a static prediction, not a witnessed result; temporary-caster group ownership is narrowed by `MAGIC-235` to Medium for casters built by the wrappers (no assignment found in the named population) and stays Unknown for a caster created any other way, and for the link between those wrappers and the script instants.

**Original status.** ● active

**Evidence.** [EXP-0243](../experiments/EXP-0243-prismatic-victims/)

**Amended.** `MAGIC-235` narrows the Unknown on temporary-caster group ownership: a caster built by the `R0914` wrappers has no owner and no group at construction, and no assignment was found in the named population (Medium). The link from those wrappers to the script instants above is by state value `0x0d` or `0x0e` only and remains Unknown. The route, formulas and shipped-script absence above are unchanged.

### MAGIC-SPRAY-136

**The selected victim order is the visible Prismatic Spray branch order.** `R0269` sends opcode `0x8a` for an ordinary caster or `0x8c` for a temporary script caster, with message count `selectedCount+1`, source identity in word 0 and the selected runtime victim ids in words 1 onward. The client `0x8a` arm resolves the caster; the `0x8c` arm creates picture 36 at the packed source cell. Both clear and refill the source object's word array at `+0xac`, set `+0xb0` to the selected count and set picture 36's primary field. The projectile spawner copies that array, and `MAGIC-BOLTLIST-071` draws one generated link per id in its stored order. The old proposed `L05035` `SetSize` site does not fill this array.

**Confidence.** High. Producer and both client consumers are complete instruction streams, the client dispatch is read through the next opcode boundary, and the raw anchors agree on both preserved roots. `MAGIC-BOLTLIST-071` independently fixes the downstream one-link-per-id consumer.

**Original status.** ● active

**Evidence.** [EXP-0243](../experiments/EXP-0243-prismatic-victims/)

### MAGIC-SPRAY-137

**The selector's secondary rank is deterministic, uses unchecked fixed pointer and winner storage, and is independent of cast range.** The pointer array at `stack+0x60` has room for 100 group candidates, but both source-list loops lack a bound check. Their parallel scores go to `[session+0xd74+4*i]`; this round did not establish that scratch region's capacity. Ten `u32` winner-index slots and ten `u16` score-threshold slots are fixed in the stack frame, and a custom cap above ten is not guarded. List A score is `((edgeDistance<<8)+turnCost)&0xffff`; list B score is `((((edgeDistance<<8)+turnCost)&0xffff)<<8)`. Each winner scan uses strict `<`, so equal stored scores retain candidate-source order. Both winner indices and thresholds begin at 65530. A winner index below 60000 gates only the write of 65500 into that candidate's score scratch; append separately requires both winner index and saved threshold below 65000. Ordinary caps stop at 7. Above 100 candidates the pointer writes leave their 100-entry stack region; whether the score write leaves its owning scratch region is Unknown. A cap above ten leaves the fixed winner/threshold storage.

**Confidence.** High for the pointer and winner capacities, both score formulas, strict tie rule and sentinel control flow: each is an instruction-level read asserted on both roots. The score-scratch capacity and the concrete result of either overflow remain Unknown.

**Original status.** ● active

**Evidence.** [EXP-0243](../experiments/EXP-0243-prismatic-victims/)

### MAGIC-SPELL-001

**A spell is a 0x14-byte handle onto a `Data.bin` Spells row, and the id space is 1..28 with the game's own names.** `R0463(id)` and `R1040(name)` construct it (vtable `L05044`); `R0624` resolves — `this+0x04 = Spells[id]` (`L05045`, the collection at `L05046`), `this+0x0c` (u16) `= getParam(row, 1)` = title 2 **`Mana Cost`** (`L05047`), `this+0x09 = getParam(row, 6)` = title 7 `Max Range`, `this+0x0a = (getParam(row, 0x12) == 1)` = title 19 `Defensive`. Id 0 is refused with `"Invalid spell #0 - can't cast."`, an unknown name with `"Invalind spell <s> - no such ID"`. `Spell::Serialize` (`R1013`) stores exactly `+0x08`/`+0x09`/`+0x0a` as bytes and `+0x0c` as a word, restoring `+0x04` from the id, so **`+0x0e`, `+0x0f`, `+0x10` are per-cast scratch** (`MAGIC-POWER-004`). Corpus: `evidence/spell-names.txt` reads the 29-entry name array at `L05034` out of `.data` by virtual address and matches it against the shipped Spells rows — **28/28 by name**, entry 0 `unused_spell_0` having no row, which is also the id the resolver refuses

**Confidence.** High (every field is a named instruction with the column index as its own argument; the id↔name identity is a corpus match on the image's own array, and the four `Protection from …` rows sharing one `switch` arm re-derive it from the code)

**Original status.** ● active

**Evidence.** [EXP-0065](../experiments/EXP-0065-magic/)

### MAGIC-BOOK-002

*(amended by EXP-0066: **nothing about the book is gated on a stat.** `EnumRefs disp:88` and `disp:8a`, whole image, place no hit in `R0464`, `R0017`, `R1041` or the `teachSpell` arm, so neither Mind nor Spirit bounds the capacity, decides what may be learned, or gates learning — `MAGIC-MIND-010`.)* **The spellbook is a sparse array subscripted by spell id, and "knowing" a spell is a non-null slot.** `actor+0x140` holds a `Spellbook` (`0x1c` B) = `[vtable][CObArray 0x14 B at +0x04][int lastFound at +0x18]`. `R0464(book, id, spell)` grows the array to `id+1` with `-1` fill when it is short (`L05048`), deletes any existing occupant, then `array[id] = spell` (`L05049`). `R0017(book, id)` returns 0 when `id >= GetSize()` or the slot is null, else stamps `book+0x18 = id` and returns it. The destructor `R1041` deletes every non-null element. **Learning is only the `teachSpell` effect arm** (`HERO-EFFECT-019` kind 42, `L05050`): no book → nothing; `Get(id) != 0` → nothing; else `new Spell(id)` (`0x14` bytes at `L05051`) and `SetAt`, then `actor+0x150 \|= 0x400000`. `R0842` allocates the book on demand and sets `actor+0x4c` bit 1, plus **bit 2 — `HERO-CLASS-013`'s mage bit — when `manaMax != 0`** (`L05052`). **Unknown:** `EnumRefs callto:R0842` on the repaired table returns **0 hits / 0 owners / 0 orphan**, so no enumerated route reaches the allocator and how an actor first acquires a book is not established; 32 of the 33 `SetAt` sites are in the spawn `R0184` and the human constructor `R0656`

**Confidence.** High (the three container routines are read whole and the sizes are their own allocation arguments) / **Unknown** (the allocator's reachability, with the instrument stated)

**Original status.** ● active

**Evidence.** [EXP-0065](../experiments/EXP-0065-magic/)

### MAGIC-CAST-003

**Correction:** The scheduling clause is partially retracted by MAGIC-CASTCLOCK-171: the delay is a presentation-message field, not a queued simulation apply; the mana arithmetic stands.  **`R0268` is the cast, and the whole cost is one flat column subtracted once.** Eleven instructions decide the economy: `if (!R0442(caster))` skip (`L01998` — `HERO-CLASS-020` fixes that predicate as the **mage** test), `if (caster+0x68 != 0)` skip (`L05053` — a cast from an item), `if ((i16)spell+0x0c > (i16)caster+0x9a) return 0` (`L05054` — refused, and *nothing else happens*), else `caster+0x9a -= spell+0x0c` (`L05055`). **No skill, stat, level or spell-power term enters**: there is no multiply between `L05056` and `L05057`. So a **fighter is never charged**, an **item cast is never charged**, and the shipped costs are the raw `Mana Cost` column, 3…100 with `Fire Sacrifice` at 0 (`evidence/spell-table.txt`). Three further acts of the same routine: casting at anyone but yourself sets any active **invisibility** effect's remaining duration to 1 (`L05058`…`L05059`, spell 15); a `Delivery System == 2` spell is queued with a delay of `distance / SpellEffectSpeed` — a fixed **5** for Lightning and Prismatic Spray (`L05060`, `L05061`); everything else is queued at once, on `L00522`. Instrument: `EnumRefs callto:R0268` — 2 hits, 1 owner (`R0037`, `L01994`/`L01995`), 0 orphan

**Confidence.** High (the routine is read whole; the refusal, the subtraction and both exemptions are the `CMP`/`SUB` operands themselves)

**Original status.** ● partially retracted

**Evidence.** [EXP-0065](../experiments/EXP-0065-magic/)

**Amended.** The table ledger carried the status "● partially retracted". `retracted.md` records a correction against this claim.

**Amended.** EXP-0575 adds the null case: the cost read at `L05056` dereferences the Spell `this` without a test, so a mage with `+0x68` zero faults there with a null Spell, and the other paths read `[this+4]` at `L16082` (`MAGIC-376`). The mana arithmetic stands.

### MAGIC-POWER-004

*(**the "exactly four expressions" clause is RETRACTED by EXP-0066** — the power is read 21 times inside `R0003` alone, in twelve distinct expressions; `MAGIC-CEIL-013` carries the corrected enumeration. Amended by EXP-0066 twice more: `R0253` has **no upper clamp**, so the `clamp(…, 0, 100)` in this headline is `R0003`'s and `R0904`'s and not the Prismatic victim cap's, and the sum can reach **170**, so the clamp binds in play.)* **What a magic school skill buys — `power = clamp(skill[school] + Mind − 30, 0, 100)`, and it is not the weapon skill's term.** `R0253(actor, school)` is `max(skill[school] + Mind − 30, 0)` in six instructions: `L05062` reads the signed 16-bit skill of the school from the array at `+0xa8` of the actor, `L05063` reads the signed 16-bit Mind at `+0x88`, `L05064` forms `skill + Mind − 0x1e`, and a branch-free clamp at zero follows, returned as a byte. `R0003` repeats it at `L05065..L05066` with a `[0,100]` clamp. The school is the spell's own `Sphere` column (`getParam(row, 2)`, `L05067`) and indexes the very array the five weapon skills live in (`HERO-SKILL-009`). The power is consumed in **twelve** distinct expressions, all outside `R0280` (`MAGIC-CEIL-013`), of which four are the shared cast quantities: damage `f = power/30 + 1` (`L05068`, `[L05069] = 30`, `[L04115] = 1`); duration `ftol(1.025^power × durationColumn × 16)` (`L05070`, `L05071`, `[L05072] = 16`); cast range `+ power/30`, or `+ power/3` for Teleport (`L05073`, `L05074`); Prismatic victim cap `min(power/20 + 2, 7)` (`L05075`). **So Mind is worth exactly as much as the school skill, one for one, and there is no `+3 × skill` to-hit term and no `skill/5` damage floor for a spell** — a spell's damage does not pass the to-hit roll at all (`MAGIC-RESIST-006`). Instrument for the absence: `EnumRefs disp:a8`, whole image — a `disp:` sweep, which is the mode a structure field needs and the only one that sees the indexed form `word ptr [reg + i*2 + 0xa8]` these two readers use — **260 hits / 118 distinct owners / 1 in orphan code**, that one being `L05076`, a `dword` store in the unrelated orphan run `L05077..L05078`. Inside the actor family the readers are `R0253`, `R0003`, `R0904`, `R0280` (`HERO-COMBAT-011`'s weapon terms), the four experience routines and `Weapon::Equip`'s ranged arm; blind only to bytes never disassembled. For an **item** cast the power is not this expression at all: it is the item's `castSpell` effect's `+0x42` (`MAGIC-ITEM-007`)

**Confidence.** High (the formula is six named instructions read twice over; the "no symmetric term" clause states its instrument, its mode and its one orphan hit) / **the withdrawn clause carried the same High**, and it was an enumeration argued from the same cell as the formula — the shape `REG-GMAP-066` records

**Original status.** ● partially retracted

**Evidence.** [EXP-0065](../experiments/EXP-0065-magic/)

**Amended.** The table ledger carried the status "● partially retracted". `retracted.md` records a correction against this claim.

### MAGIC-DMG-005

**A damage spell becomes an `Effect_DirectDamage` whose elemental kind is its own school, and the second damage byte is a spread.** `R0625(spell, power)` fills the scratch pair (`L05079`…`L05080`): `spell+0x0e = ftol(damageMin × f)`, and `spell+0x0f = ftol(damageMax × f) − spell+0x0e` — the subtraction is the `FSUBP` at `L04069`, against the byte just written. `R0003` then allocates `0x60` bytes, runs `R1042`, sets `+0x0c = the spell id` and `+0x44 = the caster`, and dispatches on the school through the jump table at `L05081` into five instruction-for-identical setters differing in one immediate: `R1043/e90/ec0/ef0/f20` write `effect+0x5b = spell+0x0e`, `effect+0x5c = spell+0x0f`, `effect+0x5d = 1/2/3/4/5`. Since `Effect_DirectDamage+0x48` is a `0x16`-byte combat block of the `actor+0xa6` layout (`R1044`, `L05082` offsetting the base by 0x48), those are block `+0x13/+0x14/+0x15` — the three fields `HERO-EFFECT-019`'s `damageFire…damageAstral` arms write. **School *i* becomes damage kind *i*.** The whole arm is skipped when the pair sums to 0 or the spell is 6 (`Heal`) or 11 (`Drain Life`), both of which carry damage columns and are not damage (`L05083`, `L05084`). Corpus: re-executing the arithmetic at power 0 (`f = 1`) makes the rolled range `base … base+spread` reproduce `Data.bin`'s own `damageMin … damageMax` columns **exactly on 9 of 9 damage spells** — 4–8, 7–13, 1–3, 8–16, 10–14, 3–5, 5–15, 5–15, 5–25 (`evidence/spell-table.txt`); under the rival "the second byte is a maximum" reading, 0 of 9

**Confidence.** High (the fill and all five setters are read at instruction level; the corpus test at power 0 discriminates against the only live rival)

**Original status.** ● active

**Evidence.** [EXP-0065](../experiments/EXP-0065-magic/)

### MAGIC-RESIST-006

**A resistance is a straight percentage, it applies only to the elemental component, and a spell never rolls to hit.** In `R0265` (`HERO-DAMAGE-022`) the elemental component is `v = block+0x13 + U[0, block+0x14]`, admitted iff the hit compare passes **or the attacker has no physical damage at all** (`L05085`…`L05086`), then reduced by the protection word of its own kind — `A+0x15 − 1` bounded `0..4` through the jump table at `L04134`, kind 1→`target+0xc4` Fire, 2→`+0xc6` Water, 3→`+0xc8` Air, 4→`+0xca` Earth, 5→`+0xcc` Astral, default printing `"Unknown magic damage type"`. Each arm is the same seven-instruction FPU block: `ftol(v × (100 − p)/100 + 0.75)` — `[L02972] = 100`, `[L05087] = 0.75` — then `max(v, 0)`. **Absorption (`target+0xc0`) is subtracted from the physical component only** (`L04133`), so nothing flat reduces a spell; and because an `Effect_DirectDamage`'s block carries no physical pair, a spell's elemental damage always applies. `HERO-RESIST-012` clamps the protection to `[0,100]`, so **100 is immunity and no value can invert the sign** (`evidence/resistance.txt` re-executes the curve over `[1,1000] × [0,100]`). Consequence in a player's terms, on the sheet `EXP-0063/evidence/owner-testimony.txt` T5 records: Spirit 42 → protection 21 → a 100-point fireball lands for **79**. A second component sits between the two — `block+0x11 + U[0, block+0x12]`, run whenever that pair is nonzero and reduced by `target+0xc6` (protection index 2, `protectionWater`) — and it is **not gated on the hit**: `L05088`, a jump on less-or-equal to `L05089`, jumps a missed swing straight into it. Its filler was not located

**Confidence.** High (seven identical FPU blocks read at instruction level, the jump table resolved, and the flat rival excluded by the presence of the `FDIV`) / **Unknown** (what writes the `block+0x11`/`+0x12` pair)

**Original status.** ● active (amended)

**Evidence.** [EXP-0065](../experiments/EXP-0065-magic/)

**Amended.** The table ledger carried the status "● active (amended)". `retracted.md` records a correction against this claim. The admission clause is corrected there (`MAGIC-455`): the auto-hit bit and a roll of 90 or more land the physical swing but do not admit the elemental component.

### MAGIC-ITEM-007

*(amended by EXP-0191: the fighter rider's admission/order and shipped-power clauses are retracted; `MAGIC-ITEMTRAIN-116` carries the full branch, award order, authored corpus and shop producer.)* *(amended by EXP-0191: the item context also suppresses the immediate cast award; later hit, damage, pseudo-damage and kill producers are separate and are enumerated by `MAGIC-ITEMTRAIN-116`.)* *(amended by EXP-0066: the item branch **jumps past the `[0,100]` clamp** — `L05090` reads the signed 16-bit field `effect+0x42` and `L05091` jumps unconditionally to `L05092`, so `effect+0x42` reaches `f = power/30 + 1` as a raw signed 16-bit value and reaches `R0625` truncated to a byte. Shipped items carry 10 and 20, so nothing in the shipped data exercises it; it is the **only** unclamped power in the image that is not `R0253`'s, and it reads no stat.)* *(amended by EXP-0137 on the exclusivity clause and on the Unknown, neither of them a correction of the instructions this row reads. **"only a fighter fires it" is withdrawn** — `L05093` is the fighter predicate and the rider is a fighter's, but this row never read the melee strike's own caller, where the mage takes the same weapon's spell down a second path that replaces the attack (`MAGIC-AUTOCAST-020`, retracted.md). And the Unknown's premise is false: `R1045` is **dead code**, so no hop resolves a spell **name** — the live builder `R1012` takes an id byte (`MAGIC-SPELLHOP-023`))* **`castSpell` is a dead arm of the effect dispatch because a castSpell effect is never applied — it is read as data.** The shipped item name `Wood Staff {castSpell=Fire_Arrow:20}` (`L05094`) becomes an effect of kind `0x29` = 41 on the item's list plus a `Spell` object at `weapon+0x80`. `R0858(item)` walks `item+0x20` for `effect+0x3c == 0x29` (`L05095`) and returns it; both the cast (`L05096`) and the area applier (`L05097`) take **`effect+0x42` as the power** in place of `MAGIC-POWER-004`'s expression, and `MAGIC-CAST-003`'s mana gate exempts the whole path. The trigger is the melee strike `R0246`: after the damage lands, `L05098` requires the weapon to carry a spell and **`L05093` requires the wielder to be a fighter** (`R0859`, `HERO-CLASS-020`'s exact negation of the mage test); the strike then stamps `caster+0x64 = weapon+0x80`, `caster+0x68 = the weapon` and calls `Spell::Apply` (`R0002` → `R0003`), clearing both afterwards. A dead target still triggers it when the weapon's spell is id 2, `Fire Ball` (`L05099`). ~~**Unknown:** `R1045`, which builds the `Spell` into `weapon+0x80` from a name, has **0 hits / 0 owners / 0 orphan** on `EnumRefs callto:R1045`, so the hop that parses the `{castSpell=…:n}` syntax is not located~~ — closed by `MAGIC-SPELLHOP-023`

**Confidence.** High (each hop is a named instruction) for what the strike itself does; the **exclusivity** clause is withdrawn at the High it carried (retracted.md)

**Original status.** ● active (amended; exclusivity, fighter-rider admission/order and shipped-power clauses retracted)

**Evidence.** [EXP-0065](../experiments/EXP-0065-magic/), [EXP-0191](../experiments/EXP-0191-itemcast-training/)

**Amended.** The table ledger carried the status "● active (amended; exclusivity, fighter-rider admission/order and shipped-power clauses retracted)". `retracted.md` records a correction against this claim.

### MAGIC-SHAPE-008

*(**the `effect+0x4c` clause is RETRACTED by EXP-0067** — the first term is the `Area Effect Duaration` column, `getParam(row, 0x0b) << 4` at `L05100`…`L05101`, not the distribution value, and the corrected expression is in the headline below. `MAGIC-CEIL-013` quoted the same error and was corrected with it.)* **Two `Data.bin` columns decide a spell's shape, and they are read at four sites in the apply's tail.** `getParam(row, 8)` — title 9 `Distribution system` — at `L05102`: value **1** builds a `PointEffect` (`R1046`) and **requires a target unit**, printing `"Spell, oops - can't cast point effect of x,y"` when there is none; anything else builds an `AreaEffect` (`R0652`) sized by `getParam(row, 9)` = title 10 `Radius, Length/2` (`L05103`) and `getParam(row, 0x0b)` = title 12 `Area Effect Duaration` (`L05100`), with `effect+0x4c = (AreaEffectDuaration << 4) + (power << 4)/10` — the column, shifted left by 4 at `L05104`, into `+0x4c` at `L05101`, and the power term added at `L05105` only when that is nonzero, which also sets `effect+0x08 = 1` — and a second arm for distribution **5** (`L05106`), which instead writes `+0x08 = 2` and `+0x4c = 0`. `getParam(row, 5)` — title 6 `Delivery System` — at `L05107`/`L05108`: **1** attaches the effect immediately, **2** wraps it in a `SpellTransport` (`R0633`) whose flight uses `getParam(row, 7)` = title 8 `Spell Effect Speed` (`L05109`), the same column `MAGIC-CAST-003`'s delay divides by. Corpus, EN `Data.bin`: `Delivery System` is 2 on exactly the four missile spells `Fire Arrow`, `Fire Ball`, `Lightning`, `Prismatic Spray` and 1 on the other 24; `Distribution system` takes `{1, 3, 4, 5}` over 18/5/2/3 rows and never 2. **Unknown:** the five words `Point` / `Round` / `Long` / `Phase` / `Hang On Unit` at `L05110` are the obvious enum for that column and the shipped values do not fall in an order that reading explains; the mapping is left unread

**Confidence.** High (the four call sites and their column indices are the call arguments themselves and the two constructors are named) / **Unknown** (the value→word mapping) / **the withdrawn `+0x4c` clause carried the same High**, and it was a fifth statement — about what is *done* with one of those values — argued from the cell that names the call sites

**Original status.** ● partially retracted

**Evidence.** [EXP-0065](../experiments/EXP-0065-magic/)

**Amended.** The table ledger carried the status "● partially retracted". `retracted.md` records a correction against this claim.

### MAGIC-EFFMODE-009

**The four gate bits of `effect+0x3d` are the game's own five duration words.** `R0857(word, &out)` is the only referrer of the literals at `L05111` (`refto:` 1 hit each, 1 owner) and is called once, by `R1000` at `L05112`, which is what `Effect::Effect(magicRow)` (`R1047`) calls to build its template. It returns `permanent → 0`, `singleuse → 8`, `charges → 4`, `duration → 1`, `continuous → 2`, the last three also parsing a trailing number into `*out`. Those are exactly the four `.data` bytes `R0843` tests: `[L04012] = 1`, `[L04013] = 2`, `[L04014] = 4`, `[L03991] = 8` (`evidence/spell-names.txt` reads all four out of the image). So `HERO-EFFECT-019`'s unnamed magnitude gate is **"is this effect timed"** — a timed effect keeps a 16-bit magnitude at `+0x40` and its remaining ticks at `+0x42`, an untimed one a 32-bit magnitude at `+0x40` — and `HERO-CAP-015`'s "unless `effect+0x3d & [L03991]`" is **"unless it is single-use"**. Every lasting effect the apply builds ORs in bit 0 (`L05113` and siblings) and writes its ticks to `+0x42`

**Confidence.** High (one parser, one call site, four constants read out of the image, and the mapping is the parser's own return values beside its own literals)

**Original status.** ● active

**Evidence.** [EXP-0065](../experiments/EXP-0065-magic/)

### MAGIC-MIND-010

**Everything Mind does to magic: the power term, the Prismatic victim cap through the one unclamped helper, the AI's decision to cast at all, and one spell arm that reads the *target's* Mind. Nothing else.** Instrument: `EnumRefs disp:88`, whole image, on the repaired table — **461 hits / 235 distinct owners / 4 in orphan code**, those four being 32-bit stores to the stack slot `+0x88` at `L05114`, `L05115`, `L05116`, `L05117` (stack frames, named rather than dropped). The field is a `u16`, so the 461 were reduced by a stated filter and both halves of it were read: **every hit of byte or 16-bit width** (31 — the complete non-dword population, classified one by one in `evidence/readers.csv`) and **every dword hit not based on the stack pointer inside the address ranges where actor methods live** (`L05118`, `L05119`, `L05120`, `L05121`, `L01769`, plus the `L05122..L05123` `CUnit` block), none of which is on an actor pointer — a dword at `+0x88` would span Mind *and* Spirit. There is **no indexed form**: grepping the sweep for `*0x` returns nothing, and `disp:84`/`disp:86` carry no `[reg + i*2 + 0x84]` loop, so the four stats are never treated as an array. On the spell path the readers are exactly four: `R0253` (`L05063`), `R0003` (`L05124`), `R0904` (`L05125`) — the three `power` sites — and `R0003` again at `L05126`, the **`Control Spirit` arm**, which copies the *victim's* `+0x88` **verbatim** into the `"Ghost"` it raises (`L05127`) while halving its Reaction, health and healthMax; the arm is `[L05128, L05129)`, bounded on both sides off the image's own 29-entry jump table at `L03242` (`evidence/apply-arms.txt`). Off the spell path: `R0280` (the cap, sight), `R0810` (`HERO-XP-010`), `R0843` (as the target of effect kind 3), two serialisers, five default-stat writers, and two AI routines (`MAGIC-AI-012`). **Absences, over the same enumeration:** the cast `R0268`, the fill `R0625`, the hit resolver `R0265`, the regeneration tick `R0654` and all three spellbook routines contain **no** hit — so Mind does not touch admission, the mana gate, the cost, the delay, the to-hit question, a target's resistance, regeneration, the book's capacity, what may be learned, or whether learning is gated

**Confidence.** High (the four spell-path readers are named instructions; the classification filter, its two halves and the instrument's mode are all stated, and the arm attribution is bounded on both sides by the image's own table rather than by listing order) / **Unknown** (a wholesale block copy (string move or `memcpy`) of an actor would copy both stats carrying **no displacement at all** and no `disp:` sweep can see it; the field-by-field shape of the `Control Spirit` copy is evidence against one existing on this path, not proof)

**Original status.** ● active

**Evidence.** [EXP-0066](../experiments/EXP-0066-mind-spirit/)

### MAGIC-SPIRIT-011

**Spirit reaches magic through exactly two derived fields and one spell arm — and never directly.** Instrument: `EnumRefs disp:8a`, whole image — **36 hits / 13 distinct owners / 0 in orphan or undisassembled code**, small enough that every hit was read; the table is `evidence/readers.csv`. Of the 13 owners one is not the actor at all (`R0043`, four hits, writing `[actor+0x154] + 0x8a` — the mover). Inside the actor family: `R0280` holds **13 of the 36** — the cap (`L04190`/`L04191`/`L04192`), `manaMax` twice (`L04193`, a doubling, and `L04194` into `R0874`'s `pow(1.1, spirit)`, `HERO-MP-006`), `prot[i] = spirit/2` (`L04195`, one loop body `i = 1..5`) and the eight reads of `spirit/2 + 70` that make up the clamp loop `L05130..L03966` (`HERO-RESIST-012`; MSVC evaluates each `min` arm twice and the body carries two nested `min`s). The remainder are chargen, the two serialisers, five default-stat writers, and `R0843` as the target of effect kind 4. **On the spell path there is exactly one hit and it is not a formula:** `L05131`/`L05132`, the `Control Spirit` arm copying the victim's Spirit verbatim into the `"Ghost"` (`MAGIC-MIND-010`). So a caster's Spirit buys **mana** and a target's Spirit buys **resistance**, each in one hop through `R0280`, and nothing else in magic reads `+0x8a`: not the mana gate (`R0268` reads `caster+0x9a`, the pool), not regeneration (`R0654`'s mana term is `manaMax × (actor+0xe2 + 100) × rate / actor+0x9e`, `HERO-REGEN-021`), not the power, not damage, not duration, not the resistance arithmetic itself (`R0265` reads the derived `+0xc4…+0xcc`)

**Confidence.** High (the enumeration is complete at 36 hits and every one was read; the two hops are `HERO-MP-006`'s and `HERO-RESIST-012`'s own instructions and the absence carries the same instrument as `MAGIC-MIND-010`) / **Unknown** (the same `memcpy` blind spot)

**Original status.** ● active

**Evidence.** [EXP-0066](../experiments/EXP-0066-mind-spirit/)

### MAGIC-AI-012

**What decides whether a monster casts — and Mind above 59 makes it cast *less*.** `R0393(this, actor, target)` is the routine `claims/magic.md`'s open item 1 named. Its **only** caller is `R0009` at `L05133` (`EnumRefs callto:R0393`: 1 hit / 1 owner / 0 orphan), reached only when `actor+0x4c & 4` — the mage bit (`HERO-CLASS-020`) — and `[actor+0x14]+0x28 != 0` (`L01740`, `L01774`), so **a fighter never reaches it**. The body: `if ((i16)actor+0x88 > 59)` (`L01768` compares the 16-bit field `actor+0x88` with 0x3b) **and** `rand()*100 / [this+0] < 30` (`L05134`…`L05135`), call `R0009` again and **return 0 — no spell is ordered this pass**; otherwise walk ids `1..0x1c` through `Spellbook::Get(actor+0x140, id)` (`L05136`, bound `L05137`: the loop index compared with 0x1d), keep a spell iff `spell+0x0c` (Mana Cost) `<= actor+0x9a` (current mana, `L05138`) **and** `spell+0x0a == 0` (`Defensive`, `L05139`), then pick `k = rand()*count / [this+0]` uniformly (`L05140`), set `[actor+0x158]+0x60 = 1` and call `R0018`. `[this+0]` is **`0x8000`**, written by the class's own base constructor at `L00371` immediately after `srand(time(0))`, and `R0179` is the CRT `rand` (`seed = seed×0x343fd + 0x269ec3`, `return (seed>>16) & 0x7fff`) — so the first roll is exactly **30 %** and the second is exactly uniform. Consequences a consumer must reproduce: **the AI never casts a `Defensive` spell**, never picks by school, skill or power, and its only stat input is the Mind gate. A second AI reader exists and is not the spell path: `R0225` (3 callers / 3 owners) scales a score by 3/2 in one mode and 3/4 in another when `A->vt+0x1c() < 2` and `A->Mind >= 15` (`L01766`, `L01767`)

**Confidence.** High (the routine is read whole; the two roll denominators are the constructor's own immediate and the CRT `rand`'s own mask, so the 30 % is arithmetic rather than an inference from the constant 0x1e) / **Medium** on the second prior Unknown, **High** on the first — *narrowed by [EXP-0387-correction]: `[actor+0x14]+0x28` is `Player+0x28` at High. Reading its zero value as "not human" is Medium at most: `UNIT-OWNER-009` is partially retracted on exactly this point and no longer supports reading zero as proof of human authorship on an arbitrary map. `R0009`'s own `L01738`…`L01764` (the per-slot spellbook draw, `AI-341`) runs **before** the call into this routine and only falls through to it when that loop already found no match this tick (`L05141`, a zero test with a jump on zero); so reaching `R0393` at all already means the slot draw failed this call. The hand-back branch (`L05142`…`L05143`, Mind > 59 and roll < 30 %) re-runs `R0009` in full, not merely a bookkeeping re-entry: the call at `L01992` to R0009 passes the same actor and target, and reaching `R0393` at all already required owner `+0x28 != 0`, so that unchanged value keeps the re-entered call's own `L05144`…`L05145` prologue from diverting early — the loop at `L01761` runs again with one to three fresh `rand()` calls, and if it fails again the re-entered call can itself reach `R0393` a second time, so the path can recurse. `R0393` itself then returns 0 unconditionally on this branch, so the outer `R0009` call's own default write (`L01735`…`L00159`) fires regardless of what the re-entered call wrote, overwriting `ord+0x08` (to `5`), `ord+0x0c` (the candidate target) and `ord+0x14` (the actor's own weapon-reach byte); a re-entered call's own `ord+0x28`, `+0x30`, `+0x3c` and `ord+0x60 = 1` are not among those three fields and survive. The other branch — Mind ≤ 59, or Mind > 59 with the roll ≥ 30 %, both reaching `L05146` — is a second, independent cast attempt, not a fallback: it walks the actor's full spellbook (ids `1..0x1c`, not the three slots) and, given a non-empty affordable-and-non-Defensive candidate list, calls `R0018` directly (`L05147`) and returns 1, issuing a cast order outside the `ord+0x78..0x8c` mechanism entirely. An empty candidate list (`L05148`, a jump on zero to `L05149`, list head null) skips the pick and instead tests whatever `Spellbook::Get` last returned inside the `1..0x1c` filter loop — its own final iteration, id `28` (Slow, `MAGIC-ITEMTRAIN-116`): an actor whose book holds id 28 therefore still casts it through `L05147` and returns 1 even though Slow was never filtered for mana or `Defensive`, and only an actor whose book also lacks id 28 returns 0 and reaches the same default-engage fallthrough. So `R0393` reaching `ord+0x08 = 5` is conditional on the hand-back branch or an id-28-less empty spellbook, not a blanket property of "failure here". A fresh call on a later tick re-runs the slot loop with fresh draws independently. Class reachability of this routine at all is narrower than "any mage": a fresh read of `R0184` finds exactly one bit-set touching `actor+0x4c`'s bit 2 (the mage bit) in the whole function, `L01773` (setting bits 0x6) gated on `actor+0x0e ∈ {0x47,0x48}` (Dragon, Daemon; `UNIT-SPELL-007`) — every other spellbook-bearing class (10 of the 12 `UNIT-SPELL-007` names) gets only bit 1 (set at `L01772` as bit 0x2, gating spellbook allocation, not the mage bit). `R0184` is one of three writers of the mage bit, not the sole one: `HERO-CLASS-013`'s own Human placement-path read-modify-write (`L04438`/`L04440` setting bits 0x6/`L04439`) sets the identical bit whenever streamed `ManaMax` is positive, and `R0842` sets it too for a book with positive mana (`MAGIC-BOOK-002`), though `MAGIC-BOOK-002` finds no enumerated caller of `R0842` at all, so that third writer's own practical reachability is itself Unknown. Within `R0184` alone, only Dragon and Daemon receive the mage bit; the other ten classes it hands only bit 1. For an actor without the mage bit, `R0009`'s per-slot draw is unconditional inside that routine; a mage-bit actor with reach `< 2` and owner `+0x28 == 0` skips it, and owner `+0x28 == 0` by itself blocks only `R0393` (`L01774`), not the per-slot draw (`AI-341`), never through this routine (`AI-341`, `MAGIC-221`)*

**Original status.** ● active

**Evidence.** [EXP-0066](../experiments/EXP-0066-mind-spirit/), [EXP-0387](../experiments/EXP-0387-creature-spellbook/EXP-0387.md)

### MAGIC-221

**The spell a creature picked — from either the per-slot draw or the Mind-gated walk — reaches a cast order through `R0209`'s own 28-entry jump table, which sends 16 ids to the shared writer `R0018`, 10 to a kind-9 order `R0209` writes itself, and 2 to no order at all; the Mind-gated walk bypasses `R0209` and calls `R0018` directly.** `R0209(this, actor, target, spellId)`: looks the id up via `Spellbook::Get(actor+0x140, spellId)` (`L05150`…`L05151`, `EnumRefs callto:R0017` places this call among Spellbook::Get's 10 image-wide callers); on a null result (`L05152`, a jump on zero to `L05153`), jumps past every write in the routine, including `ord+0x60 = 1` — **a null lookup writes nothing**; otherwise range-checks `spellId − 1 ≤ 0x1b` (`L05154`…`L05155`) and dispatches through the 28-entry jump table at `L05156` keyed by `spellId − 1` (`L05157`), read directly off both lawful roots by `tools/spellarms` (`evidence/dispatch-table.tsv`; the roots agree byte-for-byte over the table's own span) into six distinct targets: `L05158` (ids 1, 11, 13, 14, 20, 27, 28) and `L05159` (ids 5, 6, 10, 15, 16, 18, 22, 23, 24) both call `R0018` — 16 ids total; `L05160` (ids 2, 3, 7, 8, 12, 17, 19, 21) writes `ord+0x08 = 9` and the target's own cell directly, bypassing `R0018`; `L05161` (id 9, Acid Stream) and `L05162` (id 26, Teleport) also write kind 9 themselves — 10 ids total reach a kind-9 order without `R0018`; `L05163` (id 4, Fire Sacrifice; id 25, Control Spirit) writes no order at all, only `ord+0x60 = 1`. The Teleport arm (`L05162`…`L05164`) contains no call to `R0179` (`AI-RAND-058`'s `rand()`): when `R0167` returns more than 2 it runs a 3×3 nested search over up to nine `R0144` calls (`L05165`…`L05166`) for an empty adjacent cell, and either way it always falls through `L05164` into the same `L05161` tail Acid Stream uses, which overwrites `ord+0x3c` with the cell adjacent to the actor in the target's own direction (`L05167`…`L05168`) regardless of what the search found — out of scope as spell-effect mechanics, noted only for the record. Every arm that does not already return converges on `ord+0x60 = 1` before return (`L05163`…`L05153`). `R0018(this, actor, target, spell)`: when `target` is non-null, or a null target's own occupancy-block/diplomacy search (`R0020`, `R0021`, `AI-336`/`AI-FILTER-001`) finds one, writes `ord+0x08 = 8` (cast-at-actor), `ord+0x28 = target`, `ord+0x30 = spell`, and `ord+0x14` from the actor's own weapon-reach byte (`actor+0x12c`, `L05169`…`L00074`); when the target stays null (a null argument and a failed search), it instead calls `R0022` (`L05170`…`L00076`) and writes no target/kind/spell fields. **Both branches then converge and write `ord+0x14` a second time, from the spell's own Range byte** (`spell+0x9`, `L05040`/`L00075`) — on the found-target branch this replaces the weapon-reach byte just written; on the no-target branch it is the only write to that field inside this routine. The instructions at `L05040`/`L00075` are the same pair `MAGIC-REACH-178` already cites (there, as "unit constructor... copy `Spell+9` into `order+0x14`, replacing weapon reach") — this is a re-read of the same call site, not an independent corroboration from an unrelated one. `R0393` and `R1048` (`MAGIC-AIBIT-082`'s own fixed-id-list picker) both also terminate by calling `R0018` directly, without passing through `R0209` at all (`EnumRefs callto:R0209`: 1 hit / 1 owner, `R0009` only) — confirming `R0018` itself, not `R0209`, as the shared cast-order writer for at least three distinct spell-selection entry points (`EnumRefs callto:R0018`: 13 hits / 8 owners). `R1048` has zero direct or `.rdata`-slot callers image-wide (`EnumRefs callto:R1048`: 0 hits / 0 owners) — noted, not itself a claim of this row, since it does not touch the six spell-slot dwords this experiment traces

**Confidence.** High for `R0209`'s dispatch structure, the spell-id identity of its fourth argument (proven by its own body's `Spellbook::Get` call, not inferred from the caller), the 28-entry table's own id-to-target mapping (read directly off both lawful roots, not decompiler-resolved, and every value checked against the six branch-target addresses already visible in `R0209`'s own disassembly), the null-lookup no-write finding, and the reach-byte/Range-byte write order on the found-target branch (each a complete-body read; the `MAGIC-REACH-178` overlap is the same instructions re-read, not cross-corroboration) / Medium for the two non-`R0018` arms' own further behavior — read only far enough to confirm they write a cast-at-cell order and reach `ord+0x60 = 1`, not disassembled past that for their own random-cell-offset math, which is spell-effect territory out of this experiment's scope

**Original status.** ● active

**Evidence.** [EXP-0387](../experiments/EXP-0387-creature-spellbook/EXP-0387.md)

**Amended.** `AI-962`: a linear sweep of `.text` lists 18 rel32 sites of the lookup `R0017` in 11 routines against the 10 image-wide callers counted here by `EnumRefs`; the difference is not explained (Unknown). The call at `L05151` stands.

### MAGIC-CEIL-013

**The reachable domain of the power, the one consumer that reads it unclamped, and the twelve expressions that consume it.** Both terms are bounded by named instructions: the school skill is clamped to `[0,100]` twice in the derive (`L03933`, `L03934`, `HERO-SKILL-009`) and every stat arm of the effect dispatch clamps the live stat with a comparison against 0x64 — Mind's at `L03981`, Spirit's at `L03982` — while the school is the `Sphere` column, `1..5` on all 28 shipped rows, so skill slot 0 is never it. **Therefore `skill + Mind − 30` ranges over `[−30, 170]` and the `[0,100]` clamp binds from `skill + Mind = 130` upward: it is reachable, not defensive.** Three sites compute the expression and **they do not agree**: `R0003` (`L05171`…`L05066`) and `R0904` (`L05172`…`L05173`) clamp to `[0,100]`; **`R0253` does not** — `L05174`…`L05175` is `max(x, 0)` returned as a byte, and its single caller `R0269` (`EnumRefs callto:R0253`: 1 hit / 1 owner / 0 orphan) takes it with a mask of 0xff at `L05176` for the **Prismatic victim cap** and for nothing else. That unclamped read is nonetheless **inert**: `victims = min(power/20 + 2, 7)` reaches 7 at power 100, exactly where the clamp begins, and re-executing both forms over **all 10 201 reachable `(skill, Mind)` pairs** gives a different victim count on **0** of them (`evidence/power-domain.txt`). Ceilings, as integers the engine stores: `f = power/30 + 1` tops at **4.3333**, so damage is 4.25×–4.33× the `Data.bin` columns (Meteor Storm 5–25 → 21–108); duration multiplies by `1.025^100 = 11.81` (Invisibility by `1.05^100 = 131.5` on its own arm, capped at 65 000 ticks from power 148 — unreachable); range's `/30` adds at most **3** cells and Teleport's `/3` adds **33**; the Prismatic victim count saturates at **7**. And the power is consumed in **thirteen** distinct expressions, not four (twelve as first published; EXP-0067 re-counted the same 21 reads and separated Stone Curse's duration from the four this row grouped): 21 reads of the local plus one of `f` inside `R0003`, each attributed to its arm off the image's own jump table (`evidence/apply-arms.txt`) — `Freezing Cloud −(p/15 + 1)`, `Light p/30 + 1`, `Darkness −1 − p/30`, the four `Protection` spells `p/2`, `Shield p/10 + 3`, `Haste`/`Slow p/15 + 1`, `Bless`/`Curse (p×4)/5 + 20`, `Poison Cloud ftol(effect+0x40 × f)`, `Fire Sacrifice`'s two totals capped at `0x200`, **five** `pow(1.025, p)` durations — `L05177` the four Protections, `L05178` Shield, `L05179` Haste/Slow, **`L05180` Stone Curse** and `L05181` Bless/Curse, the Stone Curse one added by EXP-0067 because its arm writes no magnitude and the enumeration reached it through the magnitudes — and two `pow(1.05, p)`, and the area builder's `effect+0x4c = (AreaEffectDuaration << 4) + (p << 4)/10` past the switch, whose first term this row originally quoted from `MAGIC-SHAPE-008` as `distribution << 4` (retracted.md)

**Confidence.** High (every bound, every divisor and the clamp/no-clamp split are named instructions read at instruction level, and the "the unclamped read never matters" clause is not an argument from shape but an exhaustive re-execution over the whole reachable domain, which discriminates) / **Medium** for the store audit alone — over all 28 shipped spells × power 0..100 the maxima are base 43 and spread 87 against byte fields and duration 6 312 against a `u16`, so **nothing overflows and the clamp rather than a truncation is the binding ceiling**; that is a statement about the shipped table and moves with it

**Original status.** ● active (amended)

**Evidence.** [EXP-0066](../experiments/EXP-0066-mind-spirit/)

**Amended.** The table ledger carried the status "● active (amended)". `retracted.md` records a correction against this claim. The qualifier follows that record.

### MAGIC-ARM-014

**28 spells are 17 rules, and a spell with damage never reaches its own.** `R0003`'s per-spell dispatch is the 29-dword table at `L03242` (`L05182` bounds the id against 0x1c, `L03243` jumps through the table entry at `L03242 + id*4`), indexed by the spell id itself: **18 distinct arm addresses, 17 of them reachable by a shipped id**, with `protection_from_fire/water/air/earth` on one address (`L05183`), `bless`/`curse` on one (`L05184`), `haste`/`slow` on one (`L05185`) and the seven pure damage spells on the default (`L03046`). **The switch is reached only when the spell has no damage:** the damage half runs first, and `L05186`, a jump on less-or-equal (scratch base + spread ≤ 0), `L05083`, a compare with 0x6, and `L05084`, a compare with 0xb, are the only ways in — so `fire_arrow`, `fire_ball`, `wall_of_fire`, `acid_stream`, `lightning`, `prismatic_spray` and `meteor_storm` never execute an arm at all and `L03046` is dead code, while `heal` and `drain_life` reach theirs *because* their ids are excluded by name. What makes that safe is a third guard nobody had read: `R0625` writes a literal 0 rather than computing when a damage column is ≤ 0 (`L05187`/`L05188`, `L05189`/`L05190`), so the `−1` sentinel scores 0 — re-executed over the shipped rows, **19 of the 19 spells with no damage column reach their arm; under the unguarded rival, which stores `ftol(−1 × f)` as the byte `0xff`, 0 of 19 do** (`evidence/discrimination.txt` D2). The same routine's `L05191`, a zero test with a jump on zero, means a **`Max Range` column of 0 gets no range bonus**, which bites `fire_sacrifice` and `shield` (D4). Independent corroboration of the table itself: `EXP-0066/evidence/apply-arms.txt` extracted it for another purpose and the two agree **29/29**

**Confidence.** High (the table is read out of `.text` by virtual address, not inferred from similar code, and all 17 arms are read whole; the two guard clauses are their own compare-and-jump operands and the 19/19-vs-0/19 test discriminates against the only live rival)

**Original status.** ● active

**Evidence.** [EXP-0067](../experiments/EXP-0067-spell-catalogue/)

### MAGIC-EFFECT-015

**What an arm builds: the `Effects` column supplies the kind, the arm supplies the number, and only the first record of the column is ever parsed.** Eleven arms allocate `0x48` bytes and call `R1047(row+0x1c)`, which runs `R1000` over the row's own `Effects` string — `Find('=')`, then a linear search of the 50 kind names at `L05192` (`L05193`…`L05194`, **the only back edge in the routine**), then `effect+0x3c = the index`, then `R0857` for the mode word (`MAGIC-EFFMODE-009`). Index 0 means "not found" and the build returns 0, leaving the `Effect` all-zero. **Five arms use `R1049` instead** — `bless`, `curse`, `invisibility`, `wall_of_earth` and the dead default — which writes `+0x3c = 0`, `+0x3d = 0`, `+0x40 = 0`, `+0x0c = 0`, `+0x44 = 0`, so those spells' `Effects` columns (`toHit=+1`, `toHit=-1`, `Invisibility = ON`) are **never parsed**. Where the arm writes `+0x40` the column's own number is dead — the four `Protection` rows ship `+30` and get `power/2` (`L05195`) — and where it does not, the column's number is the magnitude: `poison_cloud`'s `health=-2` scaled by `f` (`L05196`, the only arm that scales a template magnitude) and `stone_curse`'s `absorbtion=+5`. **The parser has one construction site and no loop over `,`**, so `stone_curse`'s second record, `defence=-20:duration 8`, is never built. Per-arm magnitudes, each a named instruction: `p/2` protections, `p/10 + 3` shield, `p/15 + 1` haste, its negation slow (negation at `L05197`) and freezing cloud (negation at `L05198`), `p/30 + 1` light and `−1 − p/30` darkness, `(p×4)/5 + 20` bless and curse; durations are `ftol(1.025^p × SpellDuration × 16)` recomputed inside the arm, except `freezing_cloud`, `light`, `darkness` and `poison_cloud`, which write no `+0x42` and keep the mode and count their own column parsed. `spell+0x10`, which `R0625` fills with exactly that duration, is read by none of the twelve routines that take a `Spell*` (the spellbook fold reads it from a record, `TEXT-096`): in those routines the only `word ptr [reg + 0x10]` is a stack argument

**Confidence.** High (every arm is read at instruction level and every magnitude is its own divide, add or negation; the "one record" clause is the routine's own single back edge and single construction site) / **Medium** for the two magnitudes that come from the string — `poison_cloud`'s `−2` and `stone_curse`'s `+5` — in the original experiment because numeric conversion was unread. `MAGIC-POISONINPUT-157` now reads the Poison numeric/parser path and conditionally executes its valid-text input to kind 6, mode 2, magnitude −2 and counter 128; CString/decimal-library substitution keeps that joined parse Medium. Stone Curse's numeric conversion remains outside that new population

**Original status.** ● active (Poison parser frontier amended)

**Evidence.** [EXP-0067](../experiments/EXP-0067-spell-catalogue/) · [EXP-0332](../experiments/EXP-0332-area-damage-overlap/)

**Amended.** The table ledger carried the status "● active (Poison parser frontier amended)". `retracted.md` records a correction against this claim.

**Amended.** The statement that `spell+0x10` is read by nothing holds among the twelve routines that take a `Spell*`; the spellbook fold `R0082` reads the field from the record by displacement for the duration line (`TEXT-096`).

### MAGIC-ATTACH-016

**`actor+0x144` is a bitmask of timed-effect ids (including non-spell Potion id 0), same-id timed effects do not stack, and Bless and Curse annihilate each other.** `R0612(actor)` is what an attached effect runs: `L05199` builds the one-bit value and sets `1 << effect+0x0c` — which is why every arm stamps the spell id, and which is the mask `R0254` tests (`L05200` builds the one-bit value and tests it against the field `+0x144`). Before that, `L05201`…`L05202` walks the actor's effect list for a `+0x0c` of **23 while the new one is 27, or 27 while the new one is 23**: the old one is un-applied and its bit cleared, and the new effect is then **dropped** (`L05203`, an unconditional jump past the attach) — so casting `curse` on a blessed actor removes the bless and leaves nothing, and vice versa. Otherwise an effect of the **same** id already present is not stacked: `continuous` refreshes its `+0x42` only (`L05204`), anything else is un-applied, given the new `+0x40` and `+0x42`, and re-applied (`L05205`…`L05206`); only when none is present is a copy stored on `actor+0x20`. An **untimed** effect (`+0x3d & 3 == 0`, `R0674`; charges bit 4 alone does not enter this timer) is applied and never stored. `R0673` is the tick: a `continuous` effect re-runs `vt+0x40` when its **old remaining counter is divisible by 8**, before decrement (`L05207`, `L05208`'s sign-preserving mask with 7). This gives eight-tick spacing while unrefreshed; incoming continuous refresh can change that phase and cause application in the later actor phase of the same world tick (`MAGIC-POISONPHASE-159`); **`+0x42 > 9600` skips the countdown entirely** (`L05209`, a compare with 0x2580), which no shipped spell can reach — the longest is `1.025^100 × 30 × 16 = 5670`; on expiry it un-applies unless continuous, clears the id bit, and ORs `[L05210] = 128` into `+0x3d`, a **fifth** flag byte that is not one of `MAGIC-EFFMODE-009`'s five words. **The mask is self-healing**: `R0265` pairs every `R0254(actor, id)` bit test with `R1050(actor, id)`, which walks the effect list for that `+0x0c`, and when the bit is set with no effect behind it the bit is cleared in place — `L05211` masks with 0xff7fffff for id 23 and `L05212` with 0xf7ffffff for id 27. Instrument: `EnumRefs disp:144` — 125 hits / 63 owners / 2 orphan, the actor-family ones being `R0185` (zeroes it), `R0612` (sets), `R0673` (clears on expiry), `R0265` (clears a stale bit), `R0210` (serializes it), `R0254`, and the AI's `R0225`/`R1048` testing `0x100000`, i.e. bit 20, `stone_curse` *(this enumeration is INCOMPLETE — [EXP-0179] adds three actor-family readers it omits: `R0016` at `L05213` and `L00543`, `R0394` at `L05214` and `R0293` at `L05215`. `MAGIC-MASKREAD-081` carries the complete set; see [`retracted.md`](retracted.md))*

**Confidence.** High (the set, the clear, the annihilation and the no-stack replacement are read at instruction level, and the enumeration states its mode and its two orphan hits)

**Original status.** ● active (amended)

**Evidence.** [EXP-0067](../experiments/EXP-0067-spell-catalogue/), [EXP-0179](../experiments/EXP-0179-effect-action/)  · [EXP-0275](../experiments/EXP-0275-consumable-use/) · [EXP-0332](../experiments/EXP-0332-area-damage-overlap/)

**Amended.** The table ledger carried the status "● active (amended)". `retracted.md` records a correction against this claim. The qualifier follows that record.

### MAGIC-TARGET-017

*(EXP-0243 retracts this row's Prismatic no-diplomacy and own-party clauses: the selector reaches the first-member diplomacy filter through `R0110`; other spell-effect arms stand.)* **Two different columns decide what a spell is aimed at, they disagree on one shipped row, and Prismatic Spray has a separate selector.** `R0621` is `getParam(row, 4) == 1` — title 5 **`Spell Target`** — and it is the cast's own routing: 1 queues the cast against the **target unit** (`R0617`), anything else against the **point** (`R0618`, `L05216`…`L03025`). At apply time a *different* column decides the shape, `Distribution system` (`MAGIC-SHAPE-008`), and value 1 **requires a unit**: with none, the tail prints `"Spell, oops - can't cast point effect of x,y"` and jumps to the epilogue, so the effect is built, orphaned and dropped (`L05217`, `L05218`). The two columns agree on 27 of 28 rows; `shield` alone ships `Spell Target 2` with `Distribution 1`. **No direct diplomacy-matrix operand occurs in the selector itself:** `EnumRefs disp:a9c4` — 32 hits / 14 owners / 0 orphan, and `imm:a9c4` returns **0**, the mode that would have missed the table entirely — puts no hit in `R0109`, the area collector, and exactly **one** in the whole 6 KB apply, inside `heal`'s arm at `L05219`, where bit 0 of `[L00004] + 0xa9c4 + caster.player×0x32 + target.player` **refuses** the heal. So `heal` is the only spell-effect arm with a direct matrix load; Prismatic secondaries separately reach diplomacy through `R0110`, while the other AreaEffect arms remain unchanged. Dead targets: `heal` refuses `health <= -10` or `target+0x98 == 0` (`L05220`, `L05221`); `drain_life`, `stone_curse`, `haste`/`slow` and `bless`/`curse` require `target->vt+0x2c()`, which the base actor returns 1 for; `control_spirit` requires a corpse at stage 2 and nothing else. And `MAGIC-RESIST-006`'s "a spell never rolls to hit" **holds for all 17 arms** — no arm calls `R0265` — with one arm that reaches a resistance by another route (`MAGIC-SING-019`)

**Confidence.** High (both routing tests are the `getParam` index and the comparison that reads it; the diplomacy clause is an enumeration with its mode, its blind spot and its one in-apply hit named in place)

**Original status.** ● partially retracted

**Evidence.** [EXP-0067](../experiments/EXP-0067-spell-catalogue/)

**Amended.** The table ledger carried the status "● partially retracted". `retracted.md` records a correction against this claim.

### MAGIC-TRAIN-018

*(partially retracted by EXP-0191: the immediate book-cast award stands. The later claim that every nonzero-id damage or kill award reaches a school and none can reach a weapon skill is false: bit 4 selects the school arm, the clear-bit item rider substitutes the current weapon skill, `MAGIC-ITEMTRAIN-116` replaces that clause; `MAGIC-ITEMKILL-117` follows the separate kill feed through its post-apply repair.)* **Casting trains the spell's own school by half its mana cost, and only for a hero.** `L02776`, a virtual call of the slot at offset 0x68, runs on **every** apply from a book — gated on `R1051(caster)`, i.e. `caster+0x4c & 2`, the spellbook bit, and on `caster+0x68 == 0`, not an item cast (`L05222`, `L05223`, `L05224`). On the plain actor vtable `L00001` that slot is `R1052`, a two-instruction stub, so **a monster's casting trains nothing**; on both hero vtables (`L00002`, `L00003`) it is `R1053`, which requires the mage predicate `R0442`, reads the spell's `Sphere` (`getParam(row,2)`) as the skill slot and its `Mana Cost` (`getParam(row,1)`) as the amount, and calls `vt+0x5c` with `ftol(manaCost × 0.5 + 0.5)` — `[L02973] = 0.5`, so **round(manaCost/2), 2…50 over the shipped table, and 0 for `fire_sacrifice`, which is free**. Its two siblings in the same vtable block take a spell id the same way and are the same three-line shape: `vt+0x60` (`R1054`, a kill) awards `ftol(victim+0x1c × 0.5)`, `vt+0x64` (`R0870`, damage) awards `ftol(victim+0x1c × 0.5 × amount / victim.healthMax + 1)`, with a nonzero identifier, but the sink's class-bit arm still decides between a school and the current weapon skill — which is how `drain_life` (its real amount), `slow`, `curse` and `stone_curse` (`ftol(target.healthMax × 0.03)`, `[L05225] = 0.03`) pay experience for doing no damage. Two consequences: an **area spell trains once per unit hit**, because `R0269` runs a whole `Spell::Apply` per collected actor; and the whole of `claims/hero.md`'s open item 5 and `EXP-0065`'s open item 6 — "the school's training" — is these three routines. *(amended by EXP-0135: the sink `R0810` is read end to end and its two class arms are `HERO-SKILLUP-073` / `HERO-SKILLGATE-074`. Two clauses of this row gain a bound the round could not state. **this row's call-site gate and the callee's predicate are two DIFFERENT bits of `actor+0x4c`**, and both must hold for a cast to train: `R1051` is a mask with 0x2 at `L05226` and `R0442` — which `R1053` requires, and on which the sink itself branches at `L04498` — is a mask with 0x4 at `L05227`. Since the sink's `& 4` arm is the one that takes a school, **that conclusion applies only while bit 4 is set; a clear-bit item rider can route the same damage award to the current weapon skill**: the sibling arm of the sink refuses any slot but 0 and then substitutes `actor+0xb6`. The reverse follows as well — a book carrier's melee kill arrives with spell id 0, hence slot 0, and the book arm drops it. And the amount is capped on arrival at one level's worth of the target school, `S(n+1) - S(n)`, or a fifth of that with more than one participant, so `acid_stream`'s 50 is not always 50.)*

**Confidence.** High (the gate, the two column reads and the rounding are named instructions; the fighter/hero split is the vtable slot itself, not a naming argument) / ~~**Unknown** (what `R0810` does with the three arguments)~~ — **closed by [EXP-0135]** (`HERO-SKILLUP-073`, `HERO-SKILLGATE-074`); `HERO-XP-010`, which this row pointed at for the per-skill accounting, is itself **retracted** and replaced by `HERO-XP-077`

**Original status.** ● active (partially retracted)

**Evidence.** **[EXP-0067](../experiments/EXP-0067-spell-catalogue/)**, **[EXP-0135](../experiments/EXP-0135-skill-raise/)**, **[EXP-0191](../experiments/EXP-0191-itemcast-training/)**

**Amended.** The table ledger carried the status "● active (partially retracted)". `retracted.md` records a correction against this claim. By `MAGIC-639`: "a book carrier's melee kill arrives with spell id 0" holds when the attacker's live kind `+0xbb` is 0; with a worn element kind 1..5 the kill pays Fire.

### MAGIC-SING-019

**Correction:** The universal never-queued/never-flies shorthand for Prismatic Spray is partially retracted by MAGIC-DELIVERY-170 and MAGIC-CASTCLOCK-171: the admission fan prepares a transport per victim; selection and the duplicate-prevention wrapper stand.  *(EXP-0243 retracts the Prismatic radius clause: `min(power/20+2,7)` is the final selected-victim count, primary included.)* **Eight spells do something no other spell does, and each is a named instruction rather than a shape.** (a) **`fire_sacrifice`** computes its own damage pair from the caster: `base = min(health + mana, 255)`, `spread = min(min(health + mana + power, 512) − base, 255)`, then `health := 1`, `mana := 0` (`L05228`, `L05229`) and stamps the pair with the **hard-coded fire setter** `R1043` rather than the `Sphere` table; the `protectionFire 100 / 32 ticks` effect it also builds is **never attached to anybody**. (b) **`teleport`** moves the caster with `R1055` and is the only spell whose range divisor is `power/3` (`L05074`). (c) **`control_spirit`** consumes a stage-2 corpse (health `:= −10001`, stage `:= 5`) and constructs a **new `0x198`-byte actor from the `Data.bin` template named by the literal at `L05127` — `Ghost`** — at that cell, owned by the caster's Player, copying `reaction/2 + 1`, Mind, Spirit, `healthMax/2`, `+0xa6` and `+0xbe` from the corpse; the power enters no expression in the arm. (d) **`stone_curse`** multiplies its **duration** by `(100 − target+0xca)/100` — protectionEarth — with a floor of one tick (`L05230`…`L05231`): the only place a resistance shortens an effect instead of reducing damage. (e) **`bless`/`curse`**: the magnitude is a **probability**, `(power×4)/5 + 20`, that `R0265` tests as `magnitude > R0861(100)` — an inclusive `U[0,100]` — to take the maximum (`L05232`, `L04068`) or the minimum (`L05233`) of a damage roll without rolling: `20/101` at power 0, `100/101` at power 100. (f) **`invisibility`** takes its duration from the literal `[L05234] = 3` on a base of `1.05`, ignoring its own `Spell Duration` 20 except as a `> 0` gate, and is cancelled by its owner's next cast at another actor (`L05235`) and by his own melee approach (`R0245`). (g) **`prismatic_spray`** is never queued and never flies: the cast's own `id == 14` arm re-fills the scratch and calls the multi-target applier, giving each entry of the selected list, capped at `min(power/20 + 2, 7)` total victims, a **separate, complete `Spell::Apply`** — and `R0002`, the common item wrapper, **refuses id 14 outright** (`L05236`, a compare with 0xe). EXP-0191 retracts the universal item conclusion: the caster item route has already run the fan during admission while the item context is live, and the wrapper prevents a duplicate; only the fighter rider reaches the wrapper without that admission fan and does nothing. (h) **`wall_of_earth`** builds an `Effect` that carries nothing at all — not even `+0x0c`, so it is the one spell that sets no `actor+0x144` bit

**Confidence.** High for (a), (b), (d), (e), (f), (g), (h) — each is read at instruction level and each singularity is an immediate or an absent store / **High / Medium** for (c)'s `Ghost`: the by-name constructor and the Units row it resolves are read by `MAGIC-249` (row and field provenance High, row streaming Medium) and the difficulty question by `MAGIC-250` (Medium)

**Original status.** ● active (item and delivery clauses partially retracted)

**Evidence.** [EXP-0067](../experiments/EXP-0067-spell-catalogue/), [EXP-0191](../experiments/EXP-0191-itemcast-training/)

**Amended.** The table ledger carried the status "● active (item and delivery clauses partially retracted)". `retracted.md` records a correction against this claim. EXP-0464 narrows the clause (c) Medium: the by-name constructor and the Units row are now read (`MAGIC-249`, `MAGIC-250`).

### MAGIC-AUTOCAST-020

**A weapon-borne spell has two triggers, not one, and they are exact complements — the caster's attack is *replaced* by the cast while the fighter's carries it as a rider.** `MAGIC-ITEM-007` read `R0246` and not its caller. `R0001`, the strike wrapper, has **exactly one** reacher — `L00006`, inside the actor tick `R0037` — and so does the attack start `R0245` (`L05237`); neither address occurs as a dword anywhere in the file, so neither can be dispatched through a vtable, a jump table or a callback array. That one call site is the **else** of a four-part test the tick carries twice, at phase 0 (`L05238`) and at the phase-5 countdown expiry (`L05239`): `actor+0x54 == 3` **and** `actor+0x74 != 0` **and** `R0408(weapon)` = `weapon+0x80 != 0` **and** `R0442(actor)` = `actor+0x4c & 4`. When all four hold, the arm writes `actor+0x64 = weapon+0x80`, `actor+0x68 = weapon` and `actor+0x54 = 0xd`, and the strike is never called; `R0268` then validates, the wind-up runs `actor+0x134` frames, and the call at `L00007` to `R0002` applies the spell — the **same** routine `L03045` reaches from inside the strike, and `R0002` has exactly those two callers. State `0xe` is the same arm aimed at a point (`R0003`, `actor+0x60`/`+0x61`), and after either release an item whose kind `R1056` returns `0xe` is destroyed along with its `Spell` (`L05240`…`L04547`), which is why a staff survives its own cast and something else does not. **The bit's polarity is fixed at its write, not by naming:** `L04440`, a bit-set of 0x6 on `actor+0x4c`, sits behind `L04441`/`L04442`, a test with a jump on less-or-equal, over `actor+0x9c`, the streamed `ManaMax` column (`HERO-HP-071`), and the same arm then allocates the spellbook — so set is the caster, `R0442 != 0` is the caster, and it is the caster whose attack becomes a cast

**Confidence.** High (every hop is a named instruction; all four `rel8` displacements in the phase-5 arm resolve to `L05241` and the arm's exit `eb13` to `L05242`, so the block is internally consistent without a second decode). The single-caller enumeration is **complete by three instruments with disjoint blind spots** — Ghidra's reference manager, a whole-file LE-dword scan that returns 3 `.rdata` slots for `R0037` in the same run, and a byte-by-byte `E8`/`E9` `rel32` walk of `.text` that reproduces `EnumRefs` on three controls (24 / 7 / 1). **Blind spot:** a call whose target address is held in a register loaded from neither an immediate nor a table is invisible to all three. The polarity is discriminated by three independent legs — the `ManaMax` gate, the starting-kit assignment (`MAGIC-STAFF-022`) and `HERO-HP-005`'s multiplier — of which two are new here

**Original status.** ● active

**Evidence.** [EXP-0137](../experiments/EXP-0137-staff-autocast/)

### MAGIC-AUTOCAST-021

**A caster attacking with a spell-carrying weapon cannot miss and cannot be absorbed, and the reason is structural: the routine that rolls is never entered.** `HERO-AUTOHIT-031`'s auto-hit bit `actor+0x4c & 0x10` is not involved and could not be — its only located writer is the **units** streamer's `attackKind == 3` arm, whose shipped population is 8 creature rows, a different collection from any weapon. What happens instead is that the to-hit roll, the damage roll, the flat absorption and the per-class reduction all live inside `R0246` and its `vt+0x4c` damage call (`L02047`, `HERO-DAMAGE-022`), and `MAGIC-AUTOCAST-020`'s diversion means a caster with `weapon+0x80 != 0` never reaches `R0001` at all. What a consumer must build is therefore **not** an auto-hit flag on an item: it is that such an actor's attack **is** a cast and delivers no weapon damage. The reach test changes hands with it — `L05243`…`L00736` compares `actor+0x12c` against `R0247(attacker, target)` on the melee path only, and the cast path's admission is `R0268`'s. The predicate is the item's `Spell`, not its shape: a caster holding a weapon with `weapon+0x80 == 0`, or holding nothing, falls to the melee path and rolls like anyone else

**Confidence.** High for the **bypass**, which is `MAGIC-AUTOCAST-020` plus the single-caller enumeration and adds no new reading. The clause that nothing else grants a weapon auto-hit rests on `HERO-AUTOHIT-031`'s own **Medium** writer-set clause and inherits it — the byte-wide bit-set of 0x10 at `+0x4c` through a base register and a wholesale copy of the containing block are unswept. What a player sees is a **prediction**, not a measurement: the write-up states five, each with what would refute it

**Original status.** ● active

**Evidence.** [EXP-0137](../experiments/EXP-0137-staff-autocast/)
**Amended.** `MAGIC-409` and `MAGIC-410` scope the reach clause. For a mage attacking with a spell weapon the admission `R0268` does not replace the strike's reach test: it tests mana only and no distance. The reach compare is the act gate and the approach stop, both against `actor+0x12c`, before the conversion to the cast. The clause stands for the strike path it names.

### MAGIC-STAFF-022

**The character generator hands a caster a staff and only a staff, and that is a fact about distribution — nothing in the image refuses an item on account of class.** `R0837` splits on `frame+0xc & 0xff` against 10 and each half is partitioned by `R0442` (`L05244`, `L05245`). `StrDump fnstr:R0837` returns **fourteen** string operands and no others, so the table is complete for that routine: caster, tier `> 10` — `Wood Staff {castSpell=Fire_Arrow:20}` and `Uncommon Wood Staff {castSpell=Fire_Arrow:20}`; caster, tier `<= 10` — the same two at `:10`; non-caster, tier `> 10` — `Uncommon Steel Two Handed Sword`, `Uncommon Steel Axe`, `Uncommon Steel Mace`, `Uncommon Steel Pike`, `Uncommon Magic Wood Short Bow`; non-caster, tier `<= 10` — `Iron Short Sword`, `Uncommon Bronze Axe`, `Uncommon Bronze Mace`, `Bronze Pike`, `Uncommon Wood Short Bow`. The second gate `R0841` is **not** a class test — it compares `actor+0x0e`, the typeID (`DAT-ACT-006`), against `0x22` or `0x24`, which under `HERO-CLASS-013`'s `gender + 0x21`/`0x23` overwrite selects a gender — so it picks the plain or `Uncommon` variant, not the weapon. Each name goes to `R0665`, the item-from-name constructor, on a fresh `0x84`-byte allocation. **What this does and does not say:** the code gives a generated caster exactly one weapon and it is a staff carrying a levelled `Fire_Arrow`; it does not refuse anything, and `ITEM-SUIT-035` (two display flags with no routine that refuses on them) and `ITEM-HUMEQ-030` (no class restriction on the equip path) stand unchanged. *A caster only has staves* is therefore about what the game **gives**, not about what it **allows**

**Confidence.** High for the enumeration — `StrDump fnstr:` prints every string operand of the named function, so the fourteen are a population rather than a selection, and both gates are short bodies read as raw listings. **Blind spot:** an item built from a name assembled at runtime rather than from a literal would carry no string operand and would not appear; nothing in the listing does that, but the instrument could not see it. Says nothing about what a *map*, a *shop* or a `Data.bin` template gives an actor

**Original status.** ● active

**Evidence.** [EXP-0137](../experiments/EXP-0137-staff-autocast/)

### MAGIC-SPELLHOP-023

**`MAGIC-ITEM-007`'s open hop is dead code, and the question it framed has a false premise: nothing in the image resolves a weapon's spell by NAME.** `R1045` — which takes a `CString`, builds a `Spell` through `R1040` and stores it at `item+0x80` — has **no reacher by any instrument**: 0 on `EnumRefs callto:`, **0 occurrences of `R1045` as an LE dword anywhere in the 1 977 344-byte file** (so it is in no vtable, static-init table, jump table or callback array in any section), and **0** `E8`/`E9` `rel32` in the whole of `.text` including bytes never disassembled. The live builder is its near-twin **`R1012`**, which differs in exactly one thing — its argument is a **byte** and it calls `R0463(spell, id)` — reached only from `L05246` inside `R1011`, reached only from `L05247` inside `R0850`, the item's `vt+0x38`. `R1011` is three steps: `R0858(item)` finds the effect with `effect+0x3c == 0x29`, `L05248` reads the spell id out of `effect+0x40`, and `R1012` allocates `0x14` and hangs the `Spell` on `item+0x80`. So the chain from the shipped text is: `R0665(item, name)` zeroes `item+0x80` (`L05249`), resolves the text **outside** the braces to the kind `item+0xc`, and passes the text **inside** them to `R0992` only when non-empty (`L05250`, a jump on less-or-equal); `R0992` is two instructions — `R0999(text, item+0x20)`, which trims and splits on `,` (`L05251`/`L05252` supplying 0x2c) and hands each token to `R1000`, then `vt+0x4c` = `R0962`, which is the **price** walk and adds a castSpell effect's own `vt+0x4c` to `item+0x1c`, clamped at 9 999 999. The four occurrences of the ASCII `castSpell` in the image are the four shipped item names themselves; there is no keyword string and no xref to one, consistent with the token dispatch living in `R1000` against the `Data.bin` Magic-row machinery (`MAGIC-EFFECT-015`) rather than against a literal

**Confidence.** High. The deadness rests on three instruments with disjoint blind spots, each shown able to return non-zero on a control in the same run — the `rel32` walk returns 24 / 7 / 1 for `R0442` / `R0859` / `R0246`, matching `EnumRefs` hit for hit, and the dword scan returns 3 `.rdata` slots for `R0037`. **Blind spot, stated:** an address computed at runtime by arithmetic that never materialises the constant is invisible to all three. **Not established:** which of `effect+0x40` (id) and `effect+0x42` (`MAGIC-ITEM-007`'s power) receives the `:n` suffix and which the name — `R1000` was not read

**Original status.** ● active

**Evidence.** [EXP-0137](../experiments/EXP-0137-staff-autocast/)

### MAGIC-ICON-024

**A spell's icon is a POSITION in one pre-composited strip, not an indexed cell — and four of the twenty-eight spells have none.** `graphics\interface\SpellBook.bmp` (480x85, 24bpp, identical bytes on both roots) is loaded into the global at `L05253` by `R1057` — `L05254` pushes the path, `L05255` stores the object, and the store **follows** the constructor, so a path pairs with the NEXT store; pairing it with the preceding one shifts every interface surface by one slot and makes this atlas look unread. `EnumRefs refto:L05253` on the repaired table returns **7 hits / 3 owners / 0 orphan**: the load, `R1058`'s release sweep, and five in `R1059`, the spell panel, which blits the atlas **whole and once** (`L05256`, a virtual call of the slot at offset 0x38) with no source rectangle and no cell index anywhere in the draw. What is per-spell is the *masking*: `L05257`…`L05258` is `for (i = 0; i < 0x18; i++)`, testing `1 << i` against a 24-bit mask at `+0x148` (`L05259`, a test of the 32-bit field `+0x148` against the bit) — read here as *the spells this panel may offer*, because the identically shaped loop in `R0082` tests a 24-bit mask and constructs a `Spell` for each set bit, not because the field itself has a named consumer and, where the bit is **clear**, pasting `SpellBack.bmp` — 36x36, exactly the cell — at `x = 6 + 38*(i % 12)`, `y = 6 + 38*(i / 12)`. The arithmetic is its own instructions: `L05260` multiplies by the magic constant 0x2aaaaaab and shifts right by 1, the signed divide by 12, `L05261` is a signed divide by 0xc whose remainder is used, and each coordinate is built by address arithmetic (9*d, then 19*d, then 38*d + 6). The grid's bounding box is 6 + 12*38 = 462 <= 480 and 6 + 2*38 = 82 <= 85, i.e. the atlas itself. The **only** slot-to-spell mapping the engine computes is a 24-dword table at **`L00199`** (file `0x1c032c`; the RU `ROM.EXE` carries the same bytes at the same offset) reading `1 2 3 4 5 23 24 16 15 14 13 12 6 7 8 9 10 25 26 22 21 20 19 18`; `EnumRefs refto:L00199` returns **1 hit / 1 owner / 0 orphan** — `L05262` reads a byte of the table at `L00199` with stride 4 in `R0082`, whose loop is `L05263` (the frame-local index compared with 0x18), `L05264` (a read of the 32-bit field `+0x18`, the mask), `L05265` (a call of R0463) — `MAGIC-SPELL-001`'s own `Spell(id)` constructor. **Ids 11, 17, 27, 28 — `drain_life`, `darkness`, `curse`, `slow` — are in no slot**, so 24 cells serve 28 spells and those four have no icon of their own. Corpus: cutting `spellbook.bmp` by that grid yields 24 cells each carrying 782..1194 distinct colours over 1296 pixels, modal share 0..3 %, so no cell is blank (`evidence/icon-cells-*.csv`). **G2:** 24 is an **engine** limit stated twice — the loop bound `0x18` and the table's length — and lifting it changes no shipped file's bytes, but needs both plus a wider atlas; the atlas geometry itself is a plain 24bpp BMP and is a file-format-free limit

**Confidence.** High (the single blit, the grid arithmetic and the table's one reader are each their own instructions; the table was located by a byte-exact scan of the image and then confirmed by what its sole reader constructs, so the shipped text is corroboration rather than the evidence)

**Original status.** ● active

**Evidence.** [EXP-0139](../experiments/EXP-0139-spell-pictures/)

### MAGIC-ICON-025

**The panel's other per-slot decisions, and the two shipped text tables cut 24 and 28.** In `R1059` the selected slot is the panel object's `+0x60` and receives a 36x36 outline — `R1060(x, y, x + 0x24, y + 0x24, 4)` — but only when its known-bit is set (`L05266` reads the 32-bit field `+0x60`, `L05267` tests the known-bit); four further slots at `+0x64`..`+0x70` are matched against the loop index and, on a match, a numeral `index + 5` is drawn two pixels further in when that slot is also the selected one; and the side panels fork on the global at `L01259` — below `0x1e1` none is drawn, `0x1e1`..`0x258` uses `spb800l/r` (the global at `L05268`/the global at `L05269`), `0x259` and above `spb1024l/r` (the global at `L05270`/the global at `L05271`) — the six shipped bitmaps being 80, 96, 192 and 208 wide by 85 high, the atlas's own height. Shipped text, both roots: `main.res::text/spell.txt` is **28** non-empty lines keyed by spell id (line *i* is id *i+1*) and `main.res::text/spells.txt` is **24** lines keyed by bar slot, each `Title#line#line…` — the same 24-against-28 split as the icons, reached from the data before the code was read. Three of the 24 titles disagree with the image's own 29-entry name array (`MAGIC-SPELL-001`, `L05034`): slot 9 reads `Chain Lightning` where the array reads `prismatic_spray`, slot 17 `Raise Spirit` for `control_spirit`, slot 22 `Stone Wall` for `wall_of_earth`. The RU root differs only in bytes — 421 and 1611 against 360 and 1216 — never in record count. **G2:** the two record counts are file-format-free, both files being line-delimited text, but a 25th line is unreachable without the engine change `MAGIC-ICON-024` prices

**Confidence.** Medium (the geometry and the resolution fork are instruction-level, but reading `+0x64`..`+0x70` as hot-keys is inferred from the numeral drawn beside them and from the save section `[SpellBook] Shortcuts` — `L05272` supplying L05273 with `L05274` as the section, read by the array getter `R1061` — not from a consumer; the slot-to-**name** pairing is a corpus match on shipped text and caps at Medium by construction — the slot-to-**id** pairing does not and is `MAGIC-ICON-024`'s)

**Original status.** ● active

**Evidence.** [EXP-0139](../experiments/EXP-0139-spell-pictures/)

### MAGIC-PIC-026

**The picture a cast puts on the map is COMPUTED, not looked up: `2*spellId + 8`, or `+9` for the burst variant — and seven spells compute an id no art defines.** No `Data.bin` `Spells` column carries it: over 28 rows on both roots `Delivery System` takes two values and `Distribution system` four, neither with the cardinality of a 31-valued id nor order-matching one. The arithmetic is in the image, seventeen times. Instrument, chosen because `docs/INSTRUMENT.md` rules out a function-table sweep for a completeness claim: a **raw opcode scan of the whole `.text`**, no disassembler in the path, for the address form `b + b*1 + disp8` with `disp8` in 8 or 9 (the address-form opcode, modrm mod=01 rm=100, sib ss=0 index==base) followed within 28 bytes by a 16-bit store to displacement 0x0e of a register (its prefix and opcode, a modrm and the displacement byte 0x0e). **28 sites match the first pattern image-wide; exactly 17 match both, and all 17 lie in `0x4fce`..`0x5006`** — the eleven discarded sit in `0x429`, `0x48f`, `0x490` and `0x4e9` and store nothing at `+0x0e`, which is what shows the filter discriminates. `+8`: `L05275 L05276 L05277 L05278 L05279 L05280 L05281 L05282 L05283 L05284 L05285`. `+9`: `L05286 L05287 L05288 L05289 L03050 L05290`. The source byte is the spell id at every site — `L05291` reads the byte at `+0x8` off the `Spell` (`MAGIC-SPELL-001` fixes `+0x08` as the id) or `L05292` reads the byte at `+0xc` off an already-built `Effect` (`MAGIC-ATTACH-016` fixes `+0x0c` as the id). **Completeness:** the same scan enumerated every 16-bit store to `[r + 0x0e]` anywhere in `.text` — 51 instructions, 21 of them inside `L05293`..`L05294`, 17 the above and the remaining four a literal `0` (`L05295 L05296 L05297 L05298`). No other value ever reaches the field. Against the shipped `projectiles.reg` (`REG-PROJ-086`), `2*id + 8` is a defined row for spells 1 2 5 6 8 10 11 13 14 16 18 22 23 26 27 and `2*id + 9` for 2 3 4 7 8 9 19 21 — so `fire_ball` and `poison_cloud` own **two** pictures each, and **`light`(12), `invisibility`(15), `darkness`(17), `stone_curse`(20), `haste`(24), `control_spirit`(25) and `slow`(28) compute an id with no row at either parity**. **G2:** the formula is an engine limit and a hard one — it pins the picture id to the spell id, so re-pointing one spell's art means editing `projectiles.reg`'s `ID`, which changes a shipped file's bytes; and it bounds the reachable id at `2*28 + 9 = 65`, one past the `ID + 1` array the loader grows

**Confidence.** High (a complete opcode-level enumeration over the whole section, immune to the function-coverage blind spot, with a control set of 11 near-misses; the two source fields are each fixed by an existing claim) / Medium (the receiving object is the one the arm is filling at sixteen sites and that object's `+0x44` at `L05299`; only the `L05300` site was traced to its 0x48-byte allocation)

**Original status.** ● active

**Evidence.** [EXP-0139](../experiments/EXP-0139-spell-pictures/)

### MAGIC-PIC-027

**The wire, and the parity fork: an EVEN picture id puts nothing on the map.** Four senders write the message opcode the client dispatches on (`ANIM-MSG-005`: `msg+0x9`), located by scanning `.text` for `C6 /r 09 <op>` — `0x86` at `L05301 L05302 L05303 L03055 L05304`, `0x8a` at `L05305`, `0x8b` at `L03021 L03022`, `0x8c` at `L03023`. `R0617(src, spell, target, dir)`, read whole: `L05301` writes opcode `0x86` and `L05306` the source's `+0x04` runtime id; if `word ptr [src + 0x0e]` is zero (`L05307`, `L05308`) the opcode is rewritten to **`0x8b`** and the two cell helpers `R0299`/`R0300` fill `msg+0xa`/`msg+0xb` instead; then `L05309` reads the spell id byte at `+0x8` of the `Spell`, `L05310` forms `2*id + 8` and `L05311` stores it at `msg+0xc` — **`msg+0xc` is `2*spellId + 8`, taken straight off the `Spell`**. `R0618` is the same routine aimed at a place rather than a unit (same store at `L05312`). `R0638` is the **deferred** path and the one consumer of `MAGIC-PIC-026`'s stamp: `L05313` reads the byte at `+0xe` and `L05314` stores it at `msg+0xc`. `R0619` sends `0x8a`/`0x8c` and writes no picture byte at all. On the client, `tools/animdrv -mode dispatch` puts opcode `0x86` on arm `L03098`, and that arm opens with `L05315` reads the byte `msg+0xc`, `L03011` isolates its bit 0 and `L05316` jumps to `L03013` on zero — **an even picture creates no map object**; control goes to `L03013`, which looks the caster up in the world hash at `+0x9b8` and gives it the cast action. An odd picture must additionally index a **loaded** slot (`L05317`, `L05318`, `L03012`) or nothing happens, and only then is a `0x14c`-byte `CProjectile` allocated (`L05319` supplies the size 0x14c, then the call of R0609) with `L03226` storing the 32-bit value at `+0x20` — `picture = msg+0xc` — and its cell from `msg+0xd`/`msg+0xe` scaled by `0x100` plus `0x80`. Arms `0x8b` (`L05320`) and `0x8c` (`L05321`) allocate the same `0x14c` with **no parity guard**. This resolves part of `ANIM-MSG-005`'s open item 1: `0x86` and `0x8b` are one sender's unit-addressed and cell-addressed forms, `0x8a` and `0x8c` another's, and the pair that carries a picture is `0x86`/`0x8b`

**Confidence.** High (every cited address is an instruction in a listing dumped over an address range, and the opcode set comes from a fixed-length byte scan rather than from a sweep that could miss orphan code) / Unknown (which routine calls each sender, hence which spells take the deferred path rather than the direct one)

**Original status.** ● active (amended)

**Evidence.** [EXP-0139](../experiments/EXP-0139-spell-pictures/)

**Amended.** The table ledger carried the status "● active (amended)". `retracted.md` records a correction against this claim. The qualifier follows that record.

## Open items

1. ~~**The AI's spell choice.**~~ Closed by `MAGIC-AI-012`, narrowed and completed by `MAGIC-221`/
   `AI-341` (`EXP-0387`): `R0209` resolves a slot value as a spell id via `Spellbook::Get`
   and dispatches through its own 28-entry table to six targets — 16 of 28 ids reach the shared
   writer `R0018` (`ord+0x08 = 8`, target and spell fields, reach overwritten by the spell's
   own Range byte), 10 reach a kind-9 order `R0209` writes itself, and 2 write no order; the
   Mind-gated walk bypasses `R0209` and calls `R0018` directly. The three alternative
   orders at
   `[actor+0x158] + 0x78..0x84` are the same class spellbook slots `UNIT-SPELL-007` writes, read by
   a per-slot `rand()` draw in `R0009` that is unconditional for an actor without the mage
   bit; a mage-bit actor with reach `< 2` and owner `+0x28 == 0` skips it instead
   (`AI-341`, narrows `AI-THREAT-044`); `[actor+0x14] + 0x28` is `Player+0x28` (`UNIT-OWNER-009`,
   partially retracted on reading zero as proof of human authorship).
   The other four routines EXP-0065 listed are still unread.
2. **`Data.bin` Magic row → `Effect`.** `R1000` builds the template `R1047` copies;
   only its mode parse is read (`MAGIC-EFFMODE-009`). `HERO-EFFECT-019`'s open item 1 stands.
3. **The `Distribution system` enum**, `MAGIC-SHAPE-008`.
4. **The `block+0x11`/`+0x12` damage pair**, `MAGIC-RESIST-006` — always applied, always resisted
   by protection index 2, and no writer located.
5. **The projectile.** `SpellTransport` (`R0633`, `R1062`, `R0634`) counts
   `+0x4c` down and hands its payload over at zero; its art and its per-tick step are unread.
6. **`R0904`**, the Prismatic Spray fan, which reads a school skill of its own.
7. **How an actor first gets a book** (`MAGIC-BOOK-002`) — one 0-caller routine, not two.
   ~~who authors a weapon's spell (`MAGIC-ITEM-007`)~~ closed by `MAGIC-SPELLHOP-023`: the 0 was
   real and meant *dead code*, and the live builder is one displacement away. What remains of that
   half is narrower — **`R1000`**, which turns one comma-separated brace token into an
   effect and is where the spell **name** becomes the id byte in `effect+0x40` and the `:n` suffix
   becomes a number. `MAGIC-EFFECT-015` reads only its first-record clause.
8. **What `actor+0x13c` is** — the byte `Control Spirit` selects its victim by (`== 2`) and then
   sets to 5 beside a health of `0xd8ef`; and `R0225`'s mode table at
   `[EBX + kind*4 + 0xb94]` and its `vt+0x1c()` (`MAGIC-AI-012`).
9. **The `memcpy` blind spot named in `MAGIC-MIND-010`.** A displacement sweep cannot see a
   wholesale actor copy. Closing it needs a different instrument — a census of `REP MOVSD` sites
   whose count matches an actor's size, which no experiment has run.
10. **Whether a cast object with `actionsegments = 0` is ever drawn.** `MAGIC-CASTSPAWN-033`
   establishes that 44 of the 51 switched picture ids get a zero flight length and that the driver
   then returns finished before its own arm runs. Whether the draw pass sees the object once before
   the driver removes it depends on the order of the two passes inside one world tick, which was not
   read. It decides whether the eight defined but zero-length cast sheets — `p_fire`, `poison_d`,
   `p_water`, `p_air`, `shield`, `p_earth`, `bless`, `Curse` — flash for one frame or never appear.
11. **What fills a unit's own effect lists at `+0x124` and `+0x128`.** Eleven even picture ids take a
   driver arm that inserts `picture << 16 \| 0xffff` into `+0x124`, and two more write
   `picture << 16 \| 0x20` into a slot of `+0x128`. Under `MAGIC-CASTSPAWN-033` those eleven ids are
   unreachable from the cast spawner, so either another producer fills those lists or the arms are
   reachable only through client arm `0x8b`. Neither was established.
12. **`Data.bin` parameter 7**, the divisor `MAGIC-DELIVER-035` uses for the simulation's own flight
   time. Its column title was not read.
| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-CAST-028 | (rom.exe) Four `projectiles.reg` sheets are also drawn as per-unit status overlays, by flag bits and not by a cast. | High / Unknown | ● active (partially retracted) | [EXP-0140](../experiments/EXP-0140-cast-art-drawn/), [EXP-0176](../experiments/EXP-0176-area-draw/) |
| MAGIC-CASTANIM-029 | A cast always animates the caster, and the even picture is what makes it do so. | High / Medium | ● active | [EXP-0163](../experiments/EXP-0163-cast-picture/) |
| MAGIC-CASTTICK-030 | The tick a spell is applied, in units a consumer can implement: tick `actor+0x134` of the action, counting the tick that started it as 0. | High / Medium | ● active (partially retracted, amended) | [EXP-0163](../experiments/EXP-0163-cast-picture/) |
| MAGIC-BURST-031 | `MAGIC-PIC-027`'s Unknown is answerable: the `Distribution system` column decides the burst picture, and 10 of 28 shipped spells reach it. | High / Medium | ● active | [EXP-0163](../experiments/EXP-0163-cast-picture/) |
| MAGIC-SENDER-032 | Two corrections to `MAGIC-PIC-027`'s sender enumeration, one of which changes what a consumer must build. | Medium | ● active | [EXP-0163](../experiments/EXP-0163-cast-picture/) |
| MAGIC-CASTSPAWN-033 | The caster builds the cast map object; seven picture IDs get a nonzero countdown. | High / Medium | ● active (amended, partially retracted) | [EXP-0167](../experiments/EXP-0167-spell-art/) |
| MAGIC-BURSTLIFE-034 | (rom.exe) A burst is stationary, and its sender chooses its lifetime. | High | ● active (amended, partially retracted) | [EXP-0167](../experiments/EXP-0167-spell-art/), [EXP-0175](../experiments/EXP-0175-ring-geometry/) |
| MAGIC-DELIVER-035 | (rom.exe) The simulation and the client each compute a cast projectile's flight length, by different rules, and on the normal path the client's wins. | High / Medium | ● active | [EXP-0167](../experiments/EXP-0167-spell-art/) |
| MAGIC-AREATICK-036 | (rom.exe) The `AreaEffect` per-tick entry is vtable slot `+0x18`, and `effect+0x08` selects one of three exclusive per-tick modes. | High / Medium | ● active (amended) | [EXP-0172](../experiments/EXP-0172-area-tick/) |
| MAGIC-AREAPULSE-037 | (rom.exe) A cloud pulses once every 16 ticks, a staged effect runs its first stage immediately and later stages every 3 ticks, and a blast runs once. `effect+0x4c` is a counter with mode-specific meaning. | High | ● active (amended, partially retracted) | [EXP-0172](../experiments/EXP-0172-area-tick/), [EXP-0175](../experiments/EXP-0175-ring-geometry/) · [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) |
| MAGIC-AREAAPPLY-038 | (rom.exe) An area effect invokes its inner effect's per-target virtual entry; the dynamic class determines direct damage versus ordinary attachment. | High / Medium | ● active (amended, partially retracted) | [EXP-0172](../experiments/EXP-0172-area-tick/), [EXP-0174](../experiments/EXP-0174-area-movement/), [EXP-0271](../experiments/EXP-0271-multicell-area/) |
| MAGIC-AREACELL-039 | (rom.exe) Three different cell sets, and the simulated set is not the mask sent on the wire. | High / Medium | ● active (amended, partially retracted) | [EXP-0172](../experiments/EXP-0172-area-tick/), [EXP-0174](../experiments/EXP-0174-area-movement/) |
| MAGIC-MAPLAYER-040 | (rom.exe) The map carries exactly six area-effect layers, one per spell id, and five conflict rules delete one layer when another is laid. | High / Medium | ● active | [EXP-0172](../experiments/EXP-0172-area-tick/) |
| MAGIC-AREAEND-041 | (rom.exe) All three modes end at the same byte; cloud teardown removes its owned cell layers, whose helper can restore saved terrain/flags. | High | ● active (amended, partially retracted) | [EXP-0172](../experiments/EXP-0172-area-tick/) · [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) |
| MAGIC-WALLEARTH-042 | (rom.exe) `wall_of_earth` applies nothing to any unit and refuses occupied cells, and no passability write was found for it. | High / Medium | ● active (amended) | [EXP-0172](../experiments/EXP-0172-area-tick/), [EXP-0174](../experiments/EXP-0174-area-movement/) |
| MAGIC-AREATARGET-043 | (rom.exe) No per-tick routine of an area effect consults diplomacy, so an area effect pulses on the caster's own party. | High | ● active (amended) | [EXP-0172](../experiments/EXP-0172-area-tick/), [EXP-0191](../experiments/EXP-0191-itemcast-training/) |
| MAGIC-LIGHTDARK-044 | (rom.exe) `light` and `darkness` are the same effect with opposite sign, and only `darkness` provokes its victims. | High / Medium / Unknown | ● active (amended) | [EXP-0172](../experiments/EXP-0172-area-tick/) |
| MAGIC-WALLBLOCK-045 | (rom.exe) `wall_of_earth` blocks movement through the ordinary terrain-block bits, and a routine outside the area module derives them from the cell record. | High | ● active | [EXP-0174](../experiments/EXP-0174-area-movement/) |
| MAGIC-AREACOST-046 | (rom.exe) Every occupied area layer multiplies its cell's movement cost byte by four, and the step-duration path divides it back by four once and stores the result. | High / Unknown | ● active | [EXP-0174](../experiments/EXP-0174-area-movement/) |
| MAGIC-FIREDIV-047 | (rom.exe) `fire_ball`'s footprint-squared divide is a per-cell normalisation, not a size penalty — because a unit is stored in every cell record it covers. | High | ● active (amended, partially retracted) | [EXP-0174](../experiments/EXP-0174-area-movement/), [EXP-0271](../experiments/EXP-0271-multicell-area/) |
| MAGIC-RING-048 | (rom.exe) The three staged AreaEffect spells use three distinct cell generators. | High / Medium | ✔ promoted (amended) | [EXP-0175](../experiments/EXP-0175-ring-geometry/) |
| MAGIC-BOLTGATE-069 | (rom.exe) Exactly two picture ids produce a drawn path, and the routine that produces it is one virtual slot whose whole body sits behind a two-comparison gate. | High | ✔ promoted | [EXP-0178](../experiments/EXP-0178-bolt-path/) |
| MAGIC-BOLTSHAPE-070 | The bolt figure starts with a bounded random walk, inserts midpoint knots, samples quadratic triples and rotates the resulting points onto the projectile-to-target segment. | High | ✔ promoted (partially retracted, superseded) | [EXP-0178](../experiments/EXP-0178-bolt-path/); [EXP-0504](../experiments/EXP-0504-bolt-figure/) |
| MAGIC-BOLTLIST-071 | (rom.exe) The point list is rebuilt on every driver tick and it does not accumulate: picture 34 replaces it, picture 36 clears it and concatenates one generated set per victim id. | High | ✔ promoted (superseded) | [EXP-0178](../experiments/EXP-0178-bolt-path/) |
| MAGIC-BOLTSTILL-072 | On the inspected action-1 driver path, Lightning and Prismatic Spray keep their raw position; normal caster construction gives a 13-call countdown. | High | ✔ promoted (amended) | [EXP-0178](../experiments/EXP-0178-bolt-path/); [EXP-0504](../experiments/EXP-0504-bolt-figure/) |
| MAGIC-TRAIL-073 | (rom.exe) The trail behind a Fire Arrow or a Fire Ball is a queue of at most six PAST positions, and its oldest entry is dropped one at a time. | High | ✔ promoted | [EXP-0178](../experiments/EXP-0178-bolt-path/) |
| MAGIC-BOLTEND-074 | (rom.exe) Nothing is created when a Lightning or Prismatic Spray figure ends, and the whole figure ceases with the object. | High / Unknown | ✔ promoted | [EXP-0178](../experiments/EXP-0178-bolt-path/) |
| MAGIC-AREADRAW-049 | (rom.exe) The three `AreaEffect` tick modes create three different kinds of drawable, and only one of them creates one object per covered cell. | High | ● active | [EXP-0176](../experiments/EXP-0176-area-draw/) |
| MAGIC-OVERLAY-050 | (rom.exe) What a cloud puts on the client is a per-cell bitmask, not a set of objects. | High | ● active | [EXP-0176](../experiments/EXP-0176-area-draw/) |
| MAGIC-OVERLAYART-051 | (rom.exe) The retained overlay's art is four immediates, and `R0607` is the per-cell area-effect draw, not a per-unit status overlay. | High | ● active | [EXP-0176](../experiments/EXP-0176-area-draw/) |
| MAGIC-CLOUDLIFE-052 | (rom.exe) A cloud's overlay stands for the whole life of the effect, and the damage pulse draws nothing. | High | ● active | [EXP-0176](../experiments/EXP-0176-area-draw/) |
| MAGIC-CELLSET-053 | (rom.exe) The cells drawn are the cells the map layer actually holds, re-read from the map, not the nominal geometry. | High | ● active | [EXP-0176](../experiments/EXP-0176-area-draw/) |
| MAGIC-AREARADIUS-054 | (rom.exe) An `AreaEffect`'s radius is the shipped `Radius, Length/2` column read once at construction, not a power term, and the overlay bitmap is sized for the shipped values and no more. | High / Medium | ● active | [EXP-0176](../experiments/EXP-0176-area-draw/) |
| MAGIC-LIGHTDRAW-055 | (rom.exe) `light` and `darkness` create no sprite. They write the terrain brightness plane directly, four vertices per covered cell, and the removal recomputes those vertices. | High | ● active | [EXP-0176](../experiments/EXP-0176-area-draw/) |
| MAGIC-LIGHTLEVEL-056 | (rom.exe) A higher brightness byte is darker: `light`'s 0 is the brightest row of the shading table and `darkness`'s 0x50 is a half-brightness row. | High / Medium | ● active | [EXP-0176](../experiments/EXP-0176-area-draw/) |
| MAGIC-UNITLIGHT-057 | (rom.exe) The same per-cell mask drives a second, per-frame lighting input: the light level units are drawn at. | High | ● active (amended, partially retracted) | [EXP-0176](../experiments/EXP-0176-area-draw/), [EXP-0503](../experiments/EXP-0503-spell-light/EXP-0503.md) |
| MAGIC-WALLFIRE-058 | (rom.exe) `wall_of_fire` is the singular overlay spell, in four separate ways. | High | ● active | [EXP-0176](../experiments/EXP-0176-area-draw/) |
| MAGIC-MARK-059 | (rom.exe) A lasting effect draws on its actor through an array of 8-byte mark records the client unit owns, and the unit draw walks that array twice, once before its own sprite and once after. | High | ✔ promoted | [EXP-0177](../experiments/EXP-0177-effect-marks/) |
| MAGIC-MARK-060 | (rom.exe) The mark set is not stored: it is re-derived every rebuild from a list of kind-and-countdown pairs the simulation opens and closes with two dedicated messages. | High / Medium | ✔ promoted | [EXP-0177](../experiments/EXP-0177-effect-marks/) |
| MAGIC-MARK-061 | (rom.exe) Ten spells put a mark on an actor and eighteen put none; the split is a 45-byte table in `.text`, not a data column. | High | ✔ promoted | [EXP-0177](../experiments/EXP-0177-effect-marks/) |
| MAGIC-PROT-062 | (rom.exe) The four Protections share one builder and differ only by a placement table; together they form a diamond of half-width 6 pixels. | High | ✔ promoted | [EXP-0177](../experiments/EXP-0177-effect-marks/) |
| MAGIC-SHIELD-063 | (rom.exe) `shield` is the one effect that draws a figure enclosing the actor rather than a mark beside it. | Medium | ● active (superseded) | [EXP-0177](../experiments/EXP-0177-effect-marks/), [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/) |
| MAGIC-BLESS-064 | (rom.exe) `bless` and `curse` each place twenty marks on a rotating circle, and the two rotate in opposite senses. | Medium | ✔ promoted | [EXP-0177](../experiments/EXP-0177-effect-marks/) |
| MAGIC-CLOUD-065 | (rom.exe) `poison_cloud` puts one mark above the actor; `heal` and `drain_life` append no mark and instead carry the previous rebuild's records forward. | Medium | ● active (partially retracted) | [EXP-0177](../experiments/EXP-0177-effect-marks/), [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/) |
| MAGIC-ACTOR-066 | (rom.exe) `stone_curse` and `invisibility` change the actor's own sprite instead of adding a mark, and the unit draw tests for them by kind directly. | High / Medium | ✔ promoted (amended, superseded) | [EXP-0177](../experiments/EXP-0177-effect-marks/) |
| MAGIC-ACTGATE-079 | (rom.exe) An actor carrying spell 20 runs no arm of the order switch, and the refusal is one byte above the choice of action; it has one bounded escape. | High / Medium | ● active (amended) | [EXP-0179](../experiments/EXP-0179-effect-action/) |
| MAGIC-ACTKEY-080 | (rom.exe) The refusal is keyed to the spell id, and to nothing about the effect. | High / Medium | ● active | [EXP-0179](../experiments/EXP-0179-effect-action/) |
| MAGIC-MASKREAD-081 | (rom.exe) The reader set of `actor+0x144` is nine routines, and `MAGIC-ATTACH-016`'s enumeration names six of them. | High / Medium | ● active | [EXP-0179](../experiments/EXP-0179-effect-action/) |
| MAGIC-AIBIT-082 | (rom.exe) Two AI decisions read bit 20, neither of them gates an action, and the second is one case of a general no-restack rule. | High / Medium | ● active | [EXP-0179](../experiments/EXP-0179-effect-action/) |
| MAGIC-EFFLOOK-083 | (rom.exe) The effect list at the drawable has one reader, `R0615`, and its complete call-site set is fourteen addresses over six routines, all in the presentation layer. | High | ● active | [EXP-0182](../experiments/EXP-0182-effect-at-actor/) |
| MAGIC-STONEDRAW-084 | (rom.exe) The `stone_curse` arm of the unit draw has two parts: it replaces the frame index with the facing, and it replaces the shade table with a greyscale one. | High / Medium | ● active | [EXP-0182](../experiments/EXP-0182-effect-at-actor/) |
| MAGIC-INVISOWN-085 | (rom.exe) The per-player bit that gates the invisibility sprite is an ownership test: an `invisibility` element hides the unit from every client except its owner's. | High / Medium | ● active | [EXP-0182](../experiments/EXP-0182-effect-at-actor/) |
| MAGIC-089 | (rom.exe) Heal and Drain Life carry an eight-output particle cohort with a constant, tile-scaled vertical step. | High | ✔ promoted | [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/) |
| MAGIC-090 | (rom.exe) Heal and Drain Life append a 3–5-particle elliptical cohort on each rebuild whose unsigned countdown is at least 8. | High | ✔ promoted (partially retracted) | [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/) |
| MAGIC-091 | (rom.exe) Shield Component A is a sampled midpoint circle transformed into two ordered kind-44 records per source point. | High | ✔ promoted | [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/) |
| MAGIC-092 | (rom.exe) Shield Component B is a second, independently rasterised pair of circles appended after all Component A records. | High | ● active (amended, partially retracted) | [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/) |
| MAGIC-093 | (rom.exe) Meteor Storm owns placement on the simulation side: 32 stages at effect ticks `0,3,...,93`, two ordered bounded-RNG calls per stage, and one stationary projectile per accepted cell. | High | ✔ promoted | [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/) |
| MAGIC-ITEMTRAIN-116 | A weapon-borne spell receives no immediate cast award; training comes from later event producers, and cadence follows accepted targets and damage ticks rather than releases. | High | ● active (partially retracted) | [EXP-0191](../experiments/EXP-0191-itemcast-training/) |
| MAGIC-ITEMKILL-117 | Item-spell delayed-kill credit is not an award for release; it consumes the victim's surviving attribution state. | High / Medium | ● active (amended, partially retracted) | [EXP-0191](../experiments/EXP-0191-itemcast-training/) |
| MAGIC-ATTRGATE-118 | PointEffect and AreaEffect attribution are two different post-payload programmes; definition loss clears prior credit, and their null-owner outcomes differ. | High / Medium | ● active | [EXP-0191](../experiments/EXP-0191-itemcast-training/) |
| MAGIC-CADENCE-126 | A cast adds the Spell row's `Complication Level` only when state is `0x0d` or `0x0e` and `actor+0x64` still holds the Spell at recovery; retained order casts do, weapon-diverted caster casts do not. | High / Medium | ● active | [EXP-0234](../experiments/EXP-0234-action-cadence/) |
| MAGIC-CADENCE-127 | Insufficient mana writes no failed-cast recovery; after a completed cast leaves `actor+0x136 = 1`, a retained refusal attempts admission on three actor ticks, skips one, then repeats. | High / Unknown | ● active | [EXP-0234](../experiments/EXP-0234-action-cadence/) |

### MAGIC-CAST-028

**(rom.exe) Four `projectiles.reg` sheets are also drawn as per-unit status overlays, by flag bits and not by a cast.** `R0607` takes a flag word and, for four bits, looks a projectile record up by a **constant byte offset** into the global at `L02822` and blits it through `vt+0x18` at the unit's position less the registry's `Width`/`Height` halves: bit `0x8` -> `+0x3c` = id **15** (`firewall`), bit `0x80` -> `+0x5c` = id **23** (`freeze`), bit `0x100` -> `+0x64` = id **25** (`poison`), bit `0x80000` -> `+0xbc` = id **47** (`wall`). Each takes its phase from `R0376(unit+0xa70/2 + x*y, 0, 0)` reduced modulo the record's `Phases` -- a hash of the unit's own position, so two afflicted units in the same frame are at different phases and one unit's overlay does not flicker as it moves. The `firewall` arm is the odd one: its phase is `hash % 5 + 3`, restricted to five of that sheet's eleven frames. `0x80` and `0x100` are mutually exclusive in the routine's structure (`if`/`else`), and both are gated on a second argument alongside the bit. This is a **second consumer** of the same table that `MAGIC-PIC-026`'s `2*spellId + 8` addresses, reached without any message and without a projectile object, and it is why four of the effect sheets have to be readable as a loop rather than as a one-shot animation. **G2:** the four ids are immediates in `.text`, so the sheet a status effect shows is an **engine** limit -- re-pointing it means editing `rom.exe`, not `projectiles.reg` -- while the art behind each id is a data file and free. **RETRACTED IN PART by [EXP-0176] (`MAGIC-OVERLAYART-051`): the subject is wrong. The routine's two call sites are both in the map draw and the flag word is the client's per-cell AREA-EFFECT mask at `view+0x9f0`, whose bits are `1 << spellId` for spell ids 3, 7, 8 and 19. Nothing about a unit reaches the routine, and the phase multiplies the cell's SCREEN position within the visible window, not a unit's position, so the two consequences the row drew -- that two afflicted units are at different phases and that one unit's overlay does not flicker as it moves -- do not follow. Everything else in this row stands: the four bits, the four record ids, the constant-offset lookup, the phase expression, the `firewall` exception and the `0x80`/`0x100` exclusivity. The row's own Unknown, which flag word this is and which effect sets each bit, is closed.**

**Confidence.** High (one routine read whole, every id an immediate displacement in a listed instruction, and the phase expression read from the same listing) / Unknown (which simulation flag word this is and which effect sets each bit: the routine's caller was not read, so the mapping bit -> named spell effect is not established here)

**Original status.** ● partially retracted

**Evidence.** [EXP-0140](../experiments/EXP-0140-cast-art-drawn/), [EXP-0176](../experiments/EXP-0176-area-draw/)

**Amended.** The table ledger carried the status "● partially retracted". `retracted.md` records a correction against this claim.

### MAGIC-CASTANIM-029

**A cast always animates the caster, and the even picture is what makes it do so.** Every cast reaches one of two senders from `MAGIC-CAST-003`'s cast routine `R0268`, and `EnumRefs callto:` gives each exactly one call site: `L03024` to `R0617` (aimed at a unit) and `L03025` to `R0618` (aimed at a place), the `MAGIC-TARGET-017` fork. Both write `msg+0xc = 2*spellId + 8`, which is **even for every spell id**, so `MAGIC-PIC-027`'s parity guard `L03011`, the bit-0 isolation, takes the even branch on every cast. That branch is not a no-op. `L05322` reads `msg+0xa`, the **caster's** runtime id (`L05306`, `L05323`), finds it in the world hash at `+0x9b8`, and then: `L05324` stores `classRecord+0x68` at the 32-bit field `+0xa0`, `L05325` stores the byte 0x8 at `+0x84` and `L02566` stores the 32-bit zero at `+0x94`. `ANIM-STATE-002` fixes action code **8** as the cast arm of `R0548`'s 8-entry table; `ANIM-CLOCK-001` fixes `+0x94` as the action clock and `+0xa0` as the ticks remaining. The class record is `units.reg`: the arm reaches it as `R1063(L05326, unit+0x20)`, and `R0548` reads the same array directly at `L05327` reads the global `[L02113]` and `L02637` its entry at the index, so `+0x68` is `REG-UNITS-049`'s **expanded Attack timeline length**. The whole branch is skipped when `unit+0xa0 != 0` (`L05328`) and when the class record's `+0x1c` `AttackPhases` is 0 (`L05329`). **A cast therefore plays the caster's own Attack run, once, one frame per game tick, for `len(Attack)` ticks** — the cast arm sets `+0x70 = +0x94` with no modulus (`L02500`) and `+0x94` increments once per tick at `L05330`, while the common tail decrements `+0xa0` at `L02481` and the action ends when it reaches 0 (`L05331`). Corpus, 34 classes: expanded Attack lengths 8 to 28 (`REG-UNITS-049`). The melee attack takes the same two fields through a different message: `R0245` to `R0549` to `R1064` sends opcode `0x72`, whose arm at `L02511`/`L05332` writes the same `+0xa0` and `+0x84 = 7`, shoot. **G2:** the run length is a registry field and the action code an immediate, so lengthening a cast animation is a `units.reg` edit and re-pointing which run a cast plays is a `rom.exe` edit

**Confidence.** High (every hop is a named instruction in a listing dumped over an address range; the registry's identity is settled by a second, independent reader of the same array that `REG-UNITS-049` and `ANIM-STATE-002` already interpret, and the two senders' call-site counts come from `EnumRefs callto:`, which also enumerates `.rdata` dwords holding the address) / Medium (that no other message can reach the same fields first: the guard `unit+0xa0 != 0` makes the outcome order-dependent between the `0x72` and `0x86` arms, and no probe here established which arrives first when both are sent in one tick)

**Original status.** ● active

**Evidence.** [EXP-0163](../experiments/EXP-0163-cast-picture/)

### MAGIC-CASTTICK-030

**Correction:** Application-at-windup wording is narrowed by MAGIC-DELIVERY-170 and MAGIC-CASTCLOCK-171: the call prepares payloads; a delivery2 transport must expire before its child enters application.  **The tick a spell is applied, in units a consumer can implement: tick `actor+0x134` of the action, counting the tick that started it as 0.** The actor tick `R0037` dispatches on `actor+0x54` through an 8-bit index table at `L01775` into `L01776` (`L05333`, `L01797`) and then on the sub-phase `actor+0x58`. Sub-phase **0** starts the action: either the attack start (`L05237`, a call of `R0245`), or `MAGIC-AUTOCAST-020`'s diversion to state `0xd`; in both cases the arm ends at `L05334`, which stores 0x5 at the 32-bit field `+0x58`, and loads the countdown — `L05335`/`L04379` `actor+0x6c = actor+0x134` for a cast, `L02726`..`L04380` `actor+0x6c = actor+0x134 + <out-param of R0245>` for a melee attack. Sub-phase **5** is one decrement per tick: `L05336`/`L05337` read the byte `actor+0x6c` and decrement it by 1, and `L05338` jumps to `L05339` while it is non-zero. On the tick it reaches **zero** the arm falls through to exactly one application — `L00006` (a call of `R0001`) for a weapon strike, or `L00007` (a call of `R0002`, unit) / `L00008` (a call of `R0003`, point) for a cast — and then sets `L05340 actor+0x58 = 7`, the recovery. **A melee swing and a spell application land on the same tick of the same counter; they are the two branches of one `if`.** The wind-up `actor+0x134` and the recovery `actor+0x135` are bytes with defaults **8** and **4**: `L05341`/`L05342`, `L05343`/`L05344` and `L05345`/`L05346` are the only immediate writes, and `L04639`/`L04640` overwrite them from elements **12** and **13** of an equipped item's own array (`R0476(item+0x3c + 8, 12` \| `13)`, `-1` meaning leave the default). The sum is what the simulation tells the client: `L05347`..`L05348` puts `actor+0x134 + actor+0x135` in `msg+0xd` of the `0x72` message and `L02469` stores `globalClock + that` in `actor+0x138`, `ANIM-CLOCK-001`'s end-of-run tick. **The client does not use it for the animation.** Neither the `0x72` arm nor the `0x86` arm reads `msg+0xd`; both take the run length from the class record instead (`MAGIC-CASTANIM-029`). Inside the client's own arms the visible moments are separate numbers again: the attack arm calls `vt+0x64` on the tick `+0x94 == classRecord+0x100` `AttackDelay` (`L05349`, `L02693`) and the cast arm calls `vt+0x5c` on the tick `+0x94 == classRecord+0xfc` `ShootDelay` (`L05350`, `L02723`), except when `+0xa4 == 0x3c`, which fires it at tick 0 (`L02720`..`L02722`). **The original therefore runs two clocks: the simulation applies the effect after `actor+0x134` ticks, and the client spawns the visible projectile after `ShootDelay` ticks, and nothing in the image equates the two.** A consumer that wants swing and application to coincide has to choose which one to follow; the simulation's is the one that changes hashed state

**Confidence.** High for the simulation clock (the sub-phase machine is read whole from one listing, every branch displacement in the block resolves inside it, and the `+0x134`/`+0x135` write census is complete under the fields' own byte width from `EnumRefs disp:134` and `disp:135`) / High for the client's two delay reads (named instructions in `R0548`, with `REG-UNITS-049` supplying the column names) / Medium for the negative half, that `msg+0xd` is unread on the client: both arms were read whole, but only those two arms, so a third consumer of the field elsewhere in the dispatcher is not excluded

**Original status.** ● partially retracted

**Evidence.** [EXP-0163](../experiments/EXP-0163-cast-picture/)

**Amended.** The table ledger carried the status "● partially retracted". `retracted.md` records a correction against this claim.

**Amended.** MAGIC-TELEPORT-370 reads the same sub-phase machine again and SAV-1256 stores it for one cast: in an owner EN series of one Teleport cast (mission 110, one caster) the countdown is 6 at sub-tick 10658 and the relocation is first stored at 10664, eight actor ticks after the admitting tick 10656. That is a stored-value observation of this card's tick `actor+0x134`, counting the admitting tick as 0. The grades above are unchanged.

### MAGIC-BURST-031

**`MAGIC-PIC-027`'s Unknown is answerable: the `Distribution system` column decides the burst picture, and 10 of 28 shipped spells reach it.** The deferred sender `R0638` has exactly one caller, `L03060` inside `R0639` (`EnumRefs callto:R0638` — 1 hit, 1 owner, 0 orphan), and `R0639` has exactly one caller, `L05351` inside `R0629`. `R0629` is slot `+0x18` of vtable **`L05352`**, which `R0652` installs (`L05353` stores the vtable L05352 into the object's first field) — `MAGIC-SHAPE-008`'s **AreaEffect**, allocated with the 0x50-byte size supplied at `L05354`. The sibling **PointEffect** (`R1046`, `L05355` storing the vtable L05356 into the first field, the 0x4c-byte size supplied at `L05357`) carries `R1065` in the same slot. `MAGIC-SHAPE-008` already fixes the fork: `getParam(row, 8)`, title 9 `Distribution system`, at `L05102` — value **1** builds the PointEffect, anything else the AreaEffect. **The spells that put a burst picture on the map are exactly those whose `Distribution system` is not 1.** Shipped EN `Data.bin`, `evidence/spell-effect-class.csv`: **18 PointEffect, 10 AreaEffect** — `fire_ball`(2), `wall_of_fire`(3), `fire_sacrifice`(4), `freezing_cloud`(7), `poison_cloud`(8), `acid_stream`(9), `light`(12), `darkness`(17), `wall_of_earth`(19), `meteor_storm`(21). Independent agreement: `MAGIC-PIC-026` reports `2*id + 9` is a defined `projectiles.reg` row for spells **2 3 4 7 8 9 19 21** — eight of exactly these ten, the two without art being `light` and `darkness`, whose visible effect is a lighting change. `R0639` paints a **pattern of cells**, not one: it switches on `this+0x0c`, the spell id (`MAGIC-ATTACH-016`), with its own arms for **4** `fire_sacrifice`, **9** `acid_stream` and **0x15** `meteor_storm` and a default for the rest, and for each cell it recomputes `L05286` (`2*id + 9`) and stores it before sending, so the odd id is written once per cell per ring. Rings advance a stage counter `this+0x4b` and end at `L05358`, which stores the byte 1 at `+0x40`. **The 11 `+8` stamps `MAGIC-PIC-026` found inside `R0003` never reach the wire on this path**: the only reader of that field is `R0638` at `L05313`, and its only caller overwrites the field with `2*id + 9` immediately before every call

**Confidence.** High for the routing (three single-caller enumerations by `EnumRefs callto:`, which also lists the `.rdata` dwords holding each address, plus a vtable dump in which the two classes differ in the decisive slot, plus each constructor's own vtable store; the column and its two branches are `MAGIC-SHAPE-008`'s already-High reading) / Medium for the 18/10 split, a corpus count over one root's `Data.bin` — what raises the AreaEffect set above corpus agreement is that a second, disjoint instrument, `MAGIC-PIC-026`'s scan of the shipped `projectiles.reg`, independently selects 8 of the same 10 / Medium for the last clause: the `+0x0e` reader census is a byte-, word- and `MOVZX`-form scan of the whole `.text` (34 hits, 18 owners, 0 orphan) whose hits outside these two classes were not each attributed to their object

**Original status.** ● active

**Evidence.** [EXP-0163](../experiments/EXP-0163-cast-picture/)

### MAGIC-SENDER-032

**Two corrections to `MAGIC-PIC-027`'s sender enumeration, one of which changes what a consumer must build.** (1) `L05304` is not a sender. It is the message class's **constructor** `R0626`, which installs vtable `L05359` and default-initialises `+0x9 = 0x86`, `+0xc = 0`, `+0xd = 0`, `+0xe = 0` (`L05360`..`L05361`); the opcode byte is a default, not a send. (2) `L03055` is not inside `R0638`. It is inside a **separate routine `R0635`**, and that routine is reached far more than the four `MAGIC-PIC-027` read: `EnumRefs callto:R0635` returns **11 call sites over 6 owners**, all but one in the effect module (`R1066`, `R1067`, `R0637`, `R0630`, `R0636` six times, `R0131`), against 1 caller for `R0638`. `R0635(effect, flag)` branches on `effect+0x0c`: **== 2** sends opcode `0x86` at the effect's own cell with `L05362`/`L05363`, a copy of the byte at `+0xe` to `msg+0xc` — the same picture field, forwarded the same way — and `msg+0xf = 0x16`; anything else sends opcode **`0x87`**, a message `MAGIC-PIC-027` did not enumerate, carrying a `(2r+1)` square cell mask built from `effect+0x49` into `msg+0x10` onward (`L05364`, `L05365`, `L05366`, `L05367`). **Consequence:** a consumer that builds only the four senders of `MAGIC-PIC-027` will draw a cast's start and an area effect's rings and still miss whatever these eleven sites emit. This row states what was measured and does not name `R0635`'s argument class

**Confidence.** Medium. The two corrections are each a named instruction in a dumped listing and the call-site counts come from `EnumRefs callto:`, so the **negative** half — that `L05304` sends nothing and that `MAGIC-PIC-027` mis-attributed `L03055` — is settled. The **positive** half is not: the class of `R0635`'s argument was not identified, so `effect+0x0c == 2` is not resolved to a spell property, and opcode `0x87`'s client arm was not read. Both are named as open in the experiment

**Original status.** ● active

**Evidence.** [EXP-0163](../experiments/EXP-0163-cast-picture/)

### MAGIC-CASTSPAWN-033

**(rom.exe) The object a cast puts on the map is built by the CASTER, not by the message, and its flight length comes from a hard-coded switch on the picture id -- non-zero for 7 picture ids and zero for the other 44.** `EnumRefs callto:R0609` plus `imm:14c` enumerate every construction of the `0x14c`-byte `CProjectile`: 6 call hits over 4 owners, 0 orphan -- the cast spawner `R0620`, the unit shot `R0603`, three arms of the client dispatcher `R0509` (`L03002`, `L03003`, `L03004`) and the savegame loader `R0099`. `R0620` is `CUnit` `vt+0x5c` and `CAirUnit` `vt+0x5c` (`.rdata` slots `L05368`, `L05369`; both vtables dumped, 0 of 33 slots without a function), and inside the unit action driver that slot has exactly two call sites, both in the **cast arm**: the 8-entry jump table at `L02482` sends action 8 to `L02712`, and `L02723`, a virtual call of the slot at offset 0x5c, fires on the tick `actionphase == classRecord+0xfc` `ShootDelay` (`L05370`, `L05350`) while `L02722` fires on tick 0 when `actionspell == 0x3c` (`L02720`). A whole-image `EnumRefs re:` sweep for a call through a register-based `+0x5c` slot returns **32 hits over 26 owners, 1 orphan**, of which these are the only two in `R0548`; the other 30 sit in the runtime and MFC address families and their object class was not established here. The spawner: `L05371`/`L05372`, a copy of the 32-bit field `+0xa4` of the source to `+0x20` of the new object -- **`picture = actionspell`, which `MAGIC-CASTANIM-029` fixes as `2*spellId + 8`**; the spawn point is the class's own muzzle table `classRecord+0xec` indexed by `(casterDir - 8) & 0xe` minus `classRecord+0x34`, times 8, added to caster `+0x58` (`L05373`..`L05374`), used only when `classRecord+0xf0` is non-zero and the picture is not `0x3c`, otherwise the class bounding-box centre `(class+0x8c - class+0x84)/2` (`L05375`); `actionx`/`actiony`/`actionz` are the target's `+0x58`/`+0x5c`/`+0x10` when `actiontarget` is set and the caster's own `+0x88`/`+0x8c`/`+0x90` otherwise; `action = 1` (`L05376`), `actionphase = 0` (`L05377`). The flight length is `L05378` bounding `picture - 10` at 0x32, `L05379` reading the index byte from the table at `L05380` and `L05381` jumping through the table at `L05382` with stride 4 -- **51 index bytes, an 8-entry jump table, six distinct arms**, read out of the PE by virtual address (`tools/castflight -mode tables`): `dist/200` for picture 10, `dist/384` for 12, `1` for 20 and 30, `13` for 34 and 36, `21` for 60, and `0` for the remaining 44. **A zero means the driver `R0558` returns finished at `L02817` before reaching its own switch at `L02834`, so those cast objects never execute a driver arm.** `picture == 0x3c` alone allocates a **second** `CProjectile`, copy-constructed at `L05383`/`L03009` and placed at the caster's own bounding-box centre -- teleport draws two sprites. **G2:** the 51-byte table and its arms are `.text`, so which spells throw something and for how long is an **engine** limit; the muzzle table, `ShootDelay` and the sheet are `units.reg` / `projectiles.reg` data and free

**Confidence.** High (every quantity is an immediate, a displacement or a compare bound in a listing dumped over an address range; the two switch tables are read from the PE by section walk with no disassembler in the path; the construction census and the `vt+0x5c` call-site sweep are both `EnumRefs`, which attributes orphan hits rather than dropping them; and the competing model "the switch is also reached by a unit's shot" is excluded by the vtable dump giving `vt+0x58` a different routine that computes `dist/200` inline) / Medium (the muzzle-table reading, whose `classRecord+0xec` / `+0xf0` field names are not established here)

**Amended.** MAGIC-261 names the class fields and exact fallback arithmetic.
The second Teleport object's caster-centre placement clause is partially
retracted in `retracted.md`: MAGIC-265 establishes destination-derived raw
`+08/+0c` and source-derived cached `+28/+2c` at construction. Native first
draw remains Unknown. Construction, timing and lifetime clauses stand.

**Original status.** ● active

**Evidence.** [EXP-0167](../experiments/EXP-0167-spell-art/)

**Amended.** MAGIC-TELEPORT-358 and ANIM-TELEPORT-167 read the complete producer/copy and cached-coordinate geometry. ANIM-TELEPORT-168 bounds the picture-60 phase and countdown by driver calls. The earlier caster-centre clause remains partially retracted; first native draw remains Unknown.

### MAGIC-BURSTLIFE-034

**(rom.exe) A burst is stationary, and its sender chooses its lifetime.** The odd-picture client arm copies its own position into `actionx` and `actiony`, clears `actiontarget`, and loads `msg+0xf` into `actionsegments`; the projectile driver therefore divides zero on all three axes. The staged sender uses **16** ticks, raised to **18** for `acid_stream`; the other sender uses **22**. `acid` has 9 phases and gets 18 ticks, and `fireexpl` has 11 phases and gets 22, so those two bespoke lifetimes equal `2 * Phases`. The staged sender also runs on stage ticks **0, 3, 6, ...**: `L05384` reloads the stage timer with 2, but `L05385`…`L05386` consumes old values 2 and 1 on separate return ticks before old value 0 permits the next stage. The prior two-tick clause is corrected by EXP-0175. The client plays sound id `500 + picture`, at volume `(10000 - screenDistance)/100`, except for picture 51. **G2:** lifetimes 16, 18 and 22 and the stage-timer reload are `.text` immediates. Changing them changes engine code, not a burst sheet or `Data.bin`.

**Confidence.** High for stationarity, the three lifetimes and the corrected stage sequence. The object fields and immediates are named instructions; `tools/ringgeom` asserts the complete counter sequence on both preserved roots.

**Original status.** ● active (cadence clause amended)

**Evidence.** [EXP-0167](../experiments/EXP-0167-spell-art/), [EXP-0175](../experiments/EXP-0175-ring-geometry/)

**Amended.** The table ledger carried the status "● active (cadence clause amended)". `retracted.md` records a correction against this claim. The qualifier follows that record.

### MAGIC-DELIVER-035

**(rom.exe) The simulation and the client each compute a cast projectile's flight length, by different rules, and on the normal path the client's wins.** The 4th argument of both cast senders `R0617` and `R0618` reaches `msg+0xf`, which every object-building client arm reads as `actionsegments` (`MAGIC-BURSTLIFE-034`), so it is a **flight time**; `MAGIC-PIC-027` named it `dir`, and no arm read here reads it as a direction. Its value is computed in `MAGIC-CAST-003`'s cast routine `R0268`: `L05387` initialises it to **0**; `L05388` (a call of R0476 with the argument 0x5) reads `Data.bin` parameter **5**, `Delivery System`, and only when it is **2** does `L05060`, a signed divide by a 32-bit value, sets it to the caster-to-target distance divided by parameter **7**; `L05061` stores 0x5 at the frame local −0x10 and so overrides it to **5** for spell ids **13** and **14**. On a normal cast this number is never used: the senders write an even picture, the client's parity guard takes the caster-animation branch, and the projectile is built later by the caster's own spawner, which computes its own length from the `L05380` switch (`MAGIC-CASTSPAWN-033`). The simulation's number is used only when the source has no client-side runtime id, which rewrites the opcode to `0x8b` (`L05308`, `L03021`) -- an arm that builds the object directly, with an even picture and no parity guard, and takes `actionsegments` from `msg+0xf` (`L05389`). **Two disjoint instruments select the same four spells.** `Delivery System == 2` holds for exactly `fire_arrow`(1), `fire_ball`(2), `lightning`(13) and `prismatic_spray`(14) over the shipped 28 rows on both roots; the client's own 51-byte table gives a travelling or ramped arm to exactly the four cast pictures 10, 12, 34, 36 -- those same four spells -- and `ANIM-CAST-027` independently gives those four picture ids the only four special draw arms in `R0556` (a smoke trail for 10 and 12, a polyline for 34 and 36). **G2:** the column is data and the table is `.text`, so making a fifth spell throw something is a `Data.bin` edit **and** a `rom.exe` edit, and doing only the first changes what the simulation sends without changing what the client draws

**Confidence.** High for the field's role and the two computations (named instructions in dumped listings, and the negative half -- that the even branch never reads `msg+0xf` -- rests on that branch being read whole rather than sampled) / Medium for the four-spell agreement: the `Delivery System` half is a corpus census over two roots, and what lifts it is that a second, disjoint instrument in `.text` selects the same four

**Original status.** ● active

**Evidence.** [EXP-0167](../experiments/EXP-0167-spell-art/)

### MAGIC-AREATICK-036

**(rom.exe) The `AreaEffect` per-tick entry is vtable slot `+0x18`, and `effect+0x08` selects one of three exclusive per-tick modes.** `EnumRefs callto:R0629` returns 1 hit / 0 owners / 0 orphan: the `.rdata` dword at `L05390`, which is `L05352 + 0x18`, `MAGIC-BURST-031`'s AreaEffect vtable. The driver is `R0641`: it walks the effect list, clears a dead caster reference at `L05391` (`effect+0x3c` non-null and `caster+0x14 == 0` gives `effect+0x3c = 0`), calls `effect->vtable[+0x18]()` at `L03082`, and removes the effect from the list at `L05392` when `effect+0x40` is non-zero. It runs once per simulation tick: `R0193` increments the tick counter `session+0x4` at `L05393`…`L05394` and calls `R0426(session+0x14)` at `L01866`, which calls `R0641(that+0x4)` at `L03066`. The effect is added to that list at `L05395` and `L03053`. `R0629` reads two one-instruction predicates: `R0631` is `effect+0x08 & 2` (`L05396`) and `R0632` is `effect+0x08 & 1` (`L05397`). Bit 1 set selects `R0639`, the ring walker; bit 0 set selects the cloud branch; neither selects `R0630`, a single-pass blast. The builder `R0003` writes `+0x08` three times: `L05398` sets 0 in the constructor, `L05399` (storing 1 at `+0x8`) runs when `+0x4c > 0` after `Area Effect Duaration` is loaded, and `L05400` (storing 2 at `+0x8`) runs when `Distribution system == 5` together with `L05401` (storing the 16-bit zero at `+0x4c`). The distribution-5 arm runs second and overwrites both fields, so **`meteor_storm`'s shipped `Area Effect Duaration = 10` is overwritten to 0 and has no effect**; the same holds for any authored row combining the two columns. Over both roots the ten AreaEffect spells split **1 blast** (`fire_ball`), **3 ring** (`fire_sacrifice`, `acid_stream`, `meteor_storm`), **6 cloud** (`wall_of_fire`, `freezing_cloud`, `poison_cloud`, `light`, `darkness`, `wall_of_earth`)

**Confidence.** High for the routing and the mode selection: the `callto:` enumeration names the single `.rdata` slot that reaches `R0629`, the tick chain is three named call instructions, and each of the three `+0x08` writes and both predicates are named instructions in dumped listings. The competing model, that the six unread `R0635` owners of `MAGIC-SENDER-032` are the tick slots of six distinct `AreaEffect` subclasses, is excluded: `callto:` on each returns a single caller inside this one module / Medium for the 1/3/6 split, which is a corpus count of two `Data.bin` columns over both roots

**Original status.** ● active

**Evidence.** [EXP-0172](../experiments/EXP-0172-area-tick/)

**Amended.** By `AI-922`: same walk; registration list identity Medium.

### MAGIC-AREAPULSE-037

**(rom.exe) A cloud pulses once every 16 ticks, a staged effect runs its first stage immediately and later stages every 3 ticks, and a blast runs once. `effect+0x4c` is a counter with mode-specific meaning.** In cloud mode `+0x4c` starts at `(AreaEffectDuaration << 4) + (power << 4)/10`. The first driver call paints without decrement or pulse. On a later call, a positive old counter decrements and the new value pulses when divisible by 16, **including zero**; cleanup occurs on the next call. For unchanged initial positive `V0`, there are `ceil(V0/16)` pulse-branch entries and `V0 + 2` calls including registration and teardown. Thus `V0=240` has 15 pulse entries, last at relative tick 240 and teardown at 241; these are not per-target damage counts. `MAGIC-CLOUDCLOCK-154` corrects the former positive-only endpoint and counts; the historical cloud examples are retracted separately. In staged mode the builder sets `+0x4c = 0`. `R0639` reads the old word, decrements it, returns when the old value was positive, and otherwise reloads **2** (`L05385`…`L05402`). The resulting sequence is stage ticks **0, 3, 6, ...**, not every 2 ticks. The earlier reading treated the reload value as the interval and omitted the tick on which the counter reaches 0. `effect+0x4b` increments after the complete cell loop, and `+0x40 = 1` when the incremented stage reaches the arm limit. Blast mode does not read `+0x4c` and sets `+0x40 = 1` in its only pass.

**Confidence.** High. The counter load, decrement, old-value test, reload, stage increment and completion comparison are named instructions in the complete routine listing. `tools/ringgeom` independently asserts their byte strings on both preserved roots and re-executes the counter sequence. The cloud endpoint is re-read from complete original instructions and conditionally executed in `MAGIC-CLOUDCLOCK-154`; the first-paint and zero-pulse calls are distinguished explicitly.

**Original status.** ● active (staged cadence and cloud endpoint amended)

**Evidence.** [EXP-0172](../experiments/EXP-0172-area-tick/), [EXP-0175](../experiments/EXP-0175-ring-geometry/) · [EXP-0332](../experiments/EXP-0332-area-damage-overlap/)

**Amended.** The table ledger carried the status "● active (staged cadence and cloud endpoint amended)". `retracted.md` records a correction against this claim. The qualifier follows that record.

**Amended.** `MAGIC-463`: counted in world steps, stage 0 runs on the step after the step whose actor pass applies the cast, not on it (Medium: the caller of the list append is not read); the driver-call cadence stands.

### MAGIC-AREAAPPLY-038

**(rom.exe) An area effect invokes its inner effect's per-target virtual entry; the dynamic class determines direct damage versus ordinary attachment.** `R0267(unit)` is the single per-unit apply of all three modes: `EnumRefs callto:R0267` returns **7 hits / 3 owners / 0 orphan** — `R0629` at `L05403` (cloud pulse), `R0639` at `L05404`, `L05405` and `L05406` (ring), `R0630` at `L05407`, `L05408` and `L05409` (blast). Its body returns on a null unit (`L05410`), returns for spell id `0x13` (`L05411`, a compare with 0x13), and otherwise pushes the unit and calls `[areaEffect+0x44]->vtable[+0x3c]` at `L05412`…`L05413`. `areaEffect+0x44` is the inner `Effect` the spell's own apply arm built and passed to the AreaEffect constructor (`L05414` pushes it, `L03047` calls `R0652`); the builder then writes `innerEffect+0x44 = caster` at `L05415`. The two **base Effect** constructors install vtable **`L02981`** — `L05416` in the plain `R1049` and `L05417` in the template `R1047`, both storing the vtable L02981 into the first field — and slot `+0x3c` of that vtable is **`R0612`**, the attach routine `MAGIC-ATTACH-016` decodes. `EnumRefs callto:R0612` returns **1 hit / 0 owners / 0 orphan**, the `.rdata` dword at `L05418 = L02981 + 0x3c`, This identifies the base-Effect attach slot, not every inner effect's virtual target. For the base-Effect route, the applied magnitude is the inner `Effect`'s `+0x40`, written by the spell's own apply arm (`MAGIC-CEIL-013`), and no per-tick magnitude exists anywhere in the area module; whether an application damages once or is stored and re-run is the inner effect's mode byte `+0x3d` (`MAGIC-EFFMODE-009` — an untimed effect is applied and never stored, a `continuous` one is stored and re-runs `vt+0x40` every 8th tick from `R0673`); and `MAGIC-ATTACH-016` governs timed base-Effect re-application, not every area damage object. **The broader virtual-target and universal non-stacking clauses are REFUTED by `UNIT-AREADIRECT-072`: `Effect_DirectDamage` overwrites its vtable with `L02980`, whose `+0x3c` points directly to `R0564`; the read damage-ring producers carry that object in area `+0x44`. Untimed base effects are also applied without being stored.** Two per-spell exceptions in the same routine: for spell id **2** (`fire_ball`), `L05419`…`L05420` copy-construct the inner effect (`R1068`), call `unit->vtable[+0x1c]` twice, multiply the two results, divide the copy's byte fields at `+0x5b` and `+0x5c` by that square, apply the copy through `R0564` and destroy it at `R1069`; for spell id **0xc** (`light`), `L05421`, a compare with 0xc, jumps to the epilogue before the kill-credit block

**Confidence.** High for the routing: three `EnumRefs` enumerations reported with hit, owner and orphan counts, both constructor vtable stores, and a vtable dump in which `+0x3c` of `L02981` is `R0612` while `+0x3c` of both `L05356` and `L05352` is null, **This does not establish an exclusive target class for `L05413`; the derived DirectDamage table was omitted (amended by `UNIT-AREADIRECT-072`).** The magnitude clause is a negative scoped to what was read: the whole per-tick path was dumped and contains no arithmetic on a damage value / **Medium** for the purpose of the `fire_ball` divide. The divisor is the square of one `vt+0x1c` result and all three modes iterate per cell, which reads as a normalisation for a multi-cell unit being found in several cells, but nothing read here establishes that a large unit's pointer is stored in every cell record it covers. *(Discriminated 2026-08-15 by [EXP-0174]: it is stored in every one of its `n × n` cells (`TERR-FOOTPRINT-147`), the blast reads all three occupant slots per cell, and `R0564` applies without a stacking test — so the divide is a **per-cell normalisation**, `MAGIC-FIREDIV-047`.)*

**Original status.** ● active (amended)

**Evidence.** [EXP-0172](../experiments/EXP-0172-area-tick/), [EXP-0174](../experiments/EXP-0174-area-movement/), [EXP-0271](../experiments/EXP-0271-multicell-area/)

**Amended.** The table ledger carried the status "● active (amended)". `retracted.md` records a correction against this claim. The qualifier follows that record.

### MAGIC-AREACELL-039

**(rom.exe) Three different cell sets, and the simulated set is not the mask sent on the wire.** `Distribution system == 3` (`fire_ball`, `freezing_cloud`, `poison_cloud`, `light`, `darkness`) paints through `R1067`, which walks `dx, dy` over `[-r, +r]` with `r = effect+0x49` and filters on `abs(dx) + abs(dy) <= r + 1` (`L05422`, `L05423`, `L05424`): a **diamond of Manhattan radius `r + 1`**, not the `(2r+1)` square `R0635` transmits on opcode `0x87` (`MAGIC-SENDER-032`). `Distribution system == 4` (`wall_of_fire`, `wall_of_earth`) paints through `R1066`, which builds its pattern with `R1070(L05425, L05426, effect+0x4a)`; both tables are `struct { int count; int dx[20] at +0x04; int dy[20] at +0x54; }`, table A holding **10** cells as a 5x2 block and table B **9** as a doubled anti-diagonal, and the 8-way switch at `L05427` picks a table, optionally swaps the `dx`/`dy` arrays and negates one or both multipliers. **A wall occupies 10 cells on an axis and 9 diagonally whatever its `Radius, Length/2` column**, while its radius still bounds the pulse scan and the removal loop. `effect+0x4a` is written at `L05428` as `(map->R0089(caster, targetCell) & 0xff) >> 5`, one of 8 directions. The blast mode paints no cell at all: `R0630` walks the `(2r+1)` square once and ends at `L03056`. The pulse scan at `L05429`…`L05430` walks the `(2r+1)` square regardless of which shape was painted, and per cell reads the effect stored in this spell's own map layer (`MAGIC-MAPLAYER-040`), so a cloud pulses only where it painted. **Which occupants are reached differs by mode.** The map cell record carries three occupant dwords in its payload, read by four accessors that share one hash lookup and differ only in the field returned: `R0035` and `R1071` return `+0x4` (`L05431`, `L05432`), `R1072` returns `+0x8` (`L05433`), `R1073` returns `+0xc` (`L05434`). The cloud pulse reads **only `+0x4`** (`L05435`); ring (`L05436`, `L05437`, `L05438`) and blast (`L05439`, `L05440`, `L05441`) read **all three**

**Confidence.** High for the shapes and the occupant readings: every loop bound, every filter and every accessor is a named instruction in a dumped listing, the two wall tables were read out of the shipped `ROM.EXE` bytes, and the four accessors were disassembled and differ only in the returned displacement. The diamond-versus-square conclusion is discriminating because both shapes exist in the same effect and the transmitted one is a different routine / Medium for the per-spell attribution, which rests on the `Distribution system` column read from `Data.bin` over both roots. **The occupant count is corrected**: the record carries **four** occupant dwords, not three — the fourth is `+0x10`, the sack slot, with its own three accessors ([EXP-0174], `TERR-CELLREC-146`, `claims/retracted.md`). The three named here are read correctly and are correctly attributed; what they are *keyed by* is the actor's movement domain

**Original status.** ● active (amended)

**Evidence.** [EXP-0172](../experiments/EXP-0172-area-tick/), [EXP-0174](../experiments/EXP-0174-area-movement/)

**Amended.** The table ledger carried the status "● active (amended)". `retracted.md` records a correction against this claim. The qualifier follows that record.

### MAGIC-MAPLAYER-040

**(rom.exe) The map carries exactly six area-effect layers, one per spell id, and five conflict rules delete one layer when another is laid.** `R1074` maps a spell id to a layer index as `idx = spellId - 3` over the valid range `0..0x10`, with a byte table at `L05442` and a jump table at `L05443`; it returns **0..5 for spell ids 3, 7, 8, 19, 12, 17** and for every other id logs `"MapLayer() call - Invalid Area Effect"` (`L05444`) and returns 0. The slots live in the map's per-cell record at payload dwords 5..10: `R1075` writes `scratch[0x14 + idx*4] = effect` at `L05445` and then counts occupied slots in a 6-iteration loop (`L05446`, a loop count of 0x6) into the payload byte at `+0x2`; `R1076` walks the same 6 slots (`L05447`, a count of 0x6). **The six spells with a layer are exactly the six cloud-mode spells** of `MAGIC-AREATICK-036`; the four AreaEffect spells without one — `fire_ball`, `fire_sacrifice`, `acid_stream`, `meteor_storm` — are exactly the four that never register a cell, so the log arm is unreachable on shipped data. `R0636` is the conflict rule, dispatched on `spellId - 2` over `0..0xf`: `fire_ball` and `wall_of_fire` remove the poison layer and then the freezing layer, `freezing_cloud` removes the fire layer, `poison_cloud` removes itself when a fire layer is present, and `light` and `darkness` each remove both the light and the darkness layer. Each removal calls `map->R1077(other, x, y)` and, for one of the pair, `R0635(other, 0)`

**Confidence.** High for the index function and the slot count: the byte and jump tables were read out of the shipped `ROM.EXE` bytes, and the 6 is an immediate in two independent loops in different modules. The claim that the layered set equals the cloud-mode set is corroborated by two disjoint instruments, the mode coming from two `Data.bin` columns and the layer from a `.text` jump table / Medium for the five conflict rules, which are read from one dispatch table and its arms and were not exercised

**Original status.** ● active

**Evidence.** [EXP-0172](../experiments/EXP-0172-area-tick/)

### MAGIC-AREAEND-041

**(rom.exe) All three modes end at the same byte; cloud teardown removes its owned cell layers, whose helper can restore saved terrain/flags.** `R0641` reaps an effect whose `effect+0x40` is non-zero (`L05392`). Cloud mode reaches it through `R0637`, which walks the `(2r+1)` square calling `map->R1077(effect, x, y)` per cell, then `R0635(effect, 0)` and `+0x48 = 0` at `L05448`, after which the caller sets `+0x40 = 1` at `L05449`. Blast mode sets it at `L03056` at the end of its single pass. Ring mode sets it at `L05358` when the stage counter `+0x4b` reaches the per-arm limit (`MAGIC-BURST-031`). The complete removal helper can restore the cell record's saved terrain/flag bytes when that record becomes empty (`MAGIC-CLOUDEND-163`), so the former blanket no-terrain-write clause is retracted. This cloud cleanup does not revoke effects already attached to units by `MAGIC-AREAAPPLY-038`; the tested Poison attachment expires on its separate `+0x42` countdown (`MAGIC-POISONREFRESH-158`, `MAGIC-FIREPOISON-160`). `R1075`'s record-creation tail sets only bit `0x20` of the plane at `map + 0x10000` (`L05450`) and snapshots the existing terrain and flag bytes

**Confidence.** High for the three end sites and the removal walk, each a named instruction in a dumped listing. The prior negative omitted the complete helper `R1078`; its empty-record restoration is now read through both returns. Poison non-revocation is conditionally exercised, while native target transitions remain outside that instrument

**Original status.** ● active (terrain-cleanup clause amended)

**Evidence.** [EXP-0172](../experiments/EXP-0172-area-tick/) · [EXP-0332](../experiments/EXP-0332-area-damage-overlap/)

**Amended.** The table ledger carried the status "● active (terrain-cleanup clause amended)". `retracted.md` records a correction against this claim. The qualifier follows that record.

### MAGIC-WALLEARTH-042

**(rom.exe) `wall_of_earth` applies nothing to any unit and refuses occupied cells, and no passability write was found for it.** Three things are unique to spell id `0x13` in this module. (1) `R0267`, the per-unit apply, returns immediately for it at `L05411`…`L05451`, so the spell touches no unit at any power. This agrees with its inner effect: `MAGIC-EFFECT-015` records that `wall_of_earth` uses the plain constructor, which is `R1049`, and that constructor zeroes `+0x0c`, `+0x3c`, `+0x3d`, `+0x40` and `+0x44` at `L05297`…`L05452`, so the effect carries no spell id, no mode and no magnitude. (2) `R1079`, the per-cell add, tests `map->R0035(x + (y << 8))` at `L05453` for id `0x13` only and **skips the cell when occupant slot `+0x4` is non-null**; it also skips `R0636` and `R1080` on that arm (`L05454`…`L05455`). (3) Its apply arm at `L05129` allocates the effect and calls `R1049` with no arguments, writing no magnitude, no spell id and no picture. **No passability write was found.** What was searched: every caller of `R1074` (7 hits, 4 owners — the add `R1075`, the remove `R1078`, and the queries `R1081` and `R1082`) and every caller of each layer accessor (`callto:R1081` 1 owner, `callto:R1083` 2, `callto:R1075` 1, `callto:R1078` 1). The four read sites are the damage pulse, the sender `R0635`, the conflict rule `R0636` and the client duration sync `R1076`; none is a mover or a path search. The area module makes exactly **two** terrain-plane writes and `wall_of_earth` reaches only one of them: `R1075` sets bit `0x20` of the plane at `map + 0x10000` at `L05450`, the "this cell has a spell record" bit that all four cell accessors gate on, and `R1080` sets bit `0x10` of **both** planes, `map + 0x10000` at `L05456` and `map + 0x20000` at `L05457`. `EnumRefs callto:R1080` returns **2 hits / 2 owners / 0 orphan**, `L05458` inside `R1079` and `L05459` inside `R0630`, and the first is on the arm `wall_of_earth` skips. **What makes `wall_of_earth` block movement is not established.** The census covers the map-layer slots and the area module's own plane writes, not every path a mover could take

**Confidence.** High for the three uniquenesses, each a named comparison or call in a dumped listing, with the zeroing constructor read instruction by instruction and independently agreeing with `MAGIC-EFFECT-015` / Medium for the negative: the enumeration of layer readers is complete and reported with hit and owner counts, but it bounds only the layer slots, so absence of a passability effect is **not** established and is named open. *(Answered 2026-08-15 by [EXP-0174], `MAGIC-WALLBLOCK-045`: every statement in this row stands — the passability write is not in the area module and no layer reader is a mover. `R1075` stores the effect into cell-record payload `+0x20` and then calls **`R0453`**, which derives plane bits 0 and 2 from that slot on both planes; the search blocks on its own mask. The one map call this row identifies, `R1084`, is the whole path. **The recompute and its `+0x20` arm were already promoted** in `formats/terrain/format.md` from EXP-0070 and EXP-0085, under the open item *"what each of the six holds is still open"* — so this row's question was one hop from an answer this repository had published, in a file the round did not cross-read.)*

**Original status.** ● active (amended)

**Evidence.** [EXP-0172](../experiments/EXP-0172-area-tick/), [EXP-0174](../experiments/EXP-0174-area-movement/)

**Amended.** The table ledger carried the status "● active (amended)".

### MAGIC-AREATARGET-043

*(amended by EXP-0191: the `vt+0x20` call is movement domain, not liveness; the branch and its attribution-only scope stand, and `MAGIC-ATTRGATE-118` replaces the label.)* **(rom.exe) No per-tick routine of an area effect consults diplomacy, so an area effect pulses on the caster's own party.** `EnumRefs disp:a9c4`, the diplomacy table displacement `MAGIC-TARGET-017` identifies, returns **32 hits / 14 distinct owners / 0 orphan**: `R0131` (7), `R0430`, `R0061` (2), `R0132` (6), `R0128` (3), `R0127` (2), `R0810`, `R0003`, `R0021`, `R0124`, `R0262` (4), `R1085`, `R0400`, `R0293`. **None of the per-tick routines is among them**: `R0629`, `R1086`, `R0639`, `R1066`, `R1067`, `R1079`, `R0637`, `R0267`, `R0630`, `R0636`. The single hit inside the 6 KB apply `R0003` is `L05219`, `heal`'s arm, which `MAGIC-TARGET-017` already reports. `MAGIC-TARGET-017` also reports `imm:a9c4` returning 0 image-wide, which covers the addressing form a displacement sweep would miss. `MAGIC-TARGET-017`'s conclusion therefore extends from the cast path to the tick path: every unit standing in an area effect's cells is applied to, whatever its player. The attribution block's other gates are the null check and `unit->vtable[+0x20]() <= 0` at `L05460`…`L05461`; the virtual returns movement domain `actor+0x4a`, so it does not suppress credit merely because the payload was lethal

**Confidence.** High. The enumeration is reported with its mode, its hit, owner and orphan counts, and its blind spot named, and it reproduces `MAGIC-TARGET-017`'s own 32/14 figure on the same query. The negative is a complete owner list checked against a complete list of the routines on the per-tick path, every one of which was dumped. The movement-domain correction is fixed independently by `TERR-MOVE-055` and EXP-0191's raw call-site assertions

**Original status.** ● active (amended)

**Evidence.** [EXP-0172](../experiments/EXP-0172-area-tick/), [EXP-0191](../experiments/EXP-0191-itemcast-training/)

**Amended.** The table ledger carried the status "● active (amended)". `retracted.md` records a correction against this claim.

### MAGIC-LIGHTDARK-044

**(rom.exe) `light` and `darkness` are the same effect with opposite sign, and only `darkness` provokes its victims.** Both are cloud-mode spells with `Radius, Length/2 = 4` and `Area Effect Duaration = 20` on both roots. Their apply arms at `L05462` and `L05463` allocate the same effect, call the same template constructor `R1047(row + 0x1c)`, and differ in one field: `light` writes `effect+0x40 = power/30 + 1` at `L05464`…`L05465` and `darkness` writes `effect+0x40 = -1 - power/30` at `L05466`…`L05467`. `MAGIC-CEIL-013` names the same two expressions and the same field. At pulse time both reach `R0267` and apply through `[effect+0x44]->vtable[+0x3c]` like every other cloud spell (`MAGIC-AREAAPPLY-038`). They then diverge: `light` returns at `L05468` before the kill-credit block, while `darkness` continues to write `unit+0x40 = caster` and `unit+0x48 = innerEffect+0x0c` (`L05469`, `L05470`), the two fields `R0427` reads back as a unit's kill-credit fields at `L05471` and `L05472`, and then calls `[L00004]->R0226(caster, unit)` at `L00877`, which sets the victim's AI alert state at `victim+0x158`. **Nothing in either arm writes a lighting or visibility value**, and the two are the only AreaEffect spells with no `projectiles.reg` row (`MAGIC-BURST-031`), so what the client draws from map layers 4 and 5 is where their visible difference must live; that was not read

**Confidence.** High for the two magnitude expressions and the `light` early return, each a named instruction in a dumped listing, and for the shared constructor. The kill-credit field identity rests on `R0427` reading the same two displacements back / Medium for the alert clause, which names `R0226`'s writes but does not establish that the state it sets is what makes a unit attack. **Unknown**: the client rendering of layers 4 and 5

**Original status.** ● active

**Evidence.** [EXP-0172](../experiments/EXP-0172-area-tick/)

**Amended.** On the units they reach the two spells are not one effect of opposite sign: the inner Effect's apply lowers a plain Unit's `actor+0xa4` for `light` and a Humanoid's or Human's `+0xe4` and `+0xa4` for `darkness` (`MAGIC-443`, EXP-0642). The arm expressions, the shared constructor and the `light` early return stand; the statement that nothing in either cast arm writes a visibility value is limited to the two cast arms. The client-rendering Unknown is answered by `MAGIC-LIGHTDRAW-055`.

### MAGIC-WALLBLOCK-045

**(rom.exe) `wall_of_earth` blocks movement through the ordinary terrain-block bits, and a routine outside the area module derives them from the cell record.** The wall's own arm of the per-cell add makes exactly one map call: `L05473`/`L05474` (a compare with 0x13 and a jump to `L05475` when not equal) select it, and it ends at `L05455`, an unconditional jump to `L05476`, after `L05477` calls R1084. `R1084(effect, x, y)` packs the coordinates and tail-calls `R1075(effect, (y<<8)+x)`, which resolves the area layer with `L05478` (a call of R1074), stores the effect at `L05445` (the payload slot `payload+0x14+4*layer`), and calls `R0453` on the same cell — `L05479` on the arm where the record existed, `L05480` on the arm that creates one. **`R0453` recomputes both plane bytes for one cell from that record.** That routine was already read end to end by EXP-0070 and EXP-0085 and its pseudocode is in `formats/terrain/format.md`, including the line `if payload+0x20: static \|= 5 ; dynamic \|= 5` and the note *"what each of the six holds is still open"*. **What is new here is which spell owns `+0x20`**, which is what turns that arm into an answer. Its last conditional arm is `L05481`..`L05482` (a read of the payload dword `+0x20`, a zero test and a jump on zero): when it is non-null the arm sets the bits of the constant 5 in the static plane (`L05483`, `L05484`, `L05485`) and into the dynamic plane (`L05486`, `L05487`, `L05488`) — **bits 0 and 2, the terrain-block and object-occupies bits `TERR-PASS-073` names**. Payload `+0x20` is area layer index 3, and `tools/areamove` reads `R1074`'s byte table at `L05442` and jump table at `L05443` out of the shipped image: index 3 is reached only from byte-table entry 16, i.e. **spell id 19, `wall_of_earth`**, and no other of the six layers has a passability arm. The search then blocks on the mover's own mask (`MOVE-DOM-025`): `0x41` carries bit 0, `0x44` carries bit 2, `0x82` carries neither — so **movement domains 1 and 2 are blocked and domain 3 is not**. Removal restores passability by the same route: `R1078` clears the slot at `L05489` (storing zero at `payload+0x14+4*layer`) and calls `R0453` at `L05490`. **None of the three candidate mechanisms is the mechanism**: the search reads neither the layer index nor any occupant slot, and the two bits the area module writes itself — bit 5 at `L05450` and bit 4 at `L05456`/`L05457` — are in no mover mask

**Confidence.** High (every instruction above is transcribed from full listings of five routines, `evidence/listing-plane-derive.txt` and `evidence/listing-layer-add-remove.txt`; `tools/areamove` re-asserts 95 of them as literal byte strings read through the PE section table with no disassembler, 0 mismatches on both roots, and derives the spell-to-slot mapping from the image's own tables. The reading is discriminating rather than merely consistent: of the six area layers exactly one has a passability arm, and it is the one the layer-index tables assign to spell id 19. **Attribution:** the recompute, its `+0x20` arm and the `OR 5` polarity are EXP-0070's and EXP-0085's, promoted into `formats/terrain/format.md`; this row adds the spell-to-slot link, the removal path and the mask consequence. `MAGIC-WALLEARTH-042` was published one hop from an answer this repository had already promoted, and the reason nobody made the hop is that the spec calls `+0x20` a payload displacement while the area module calls it a layer index — `docs/INSTRUMENT.md` rule 8's corollary, grep the offset rather than the id, applies to `formats/` as well as to the ledgers)
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

**Original status.** ● active

**Evidence.** [EXP-0174](../experiments/EXP-0174-area-movement/)

### MAGIC-AREACOST-046

**(rom.exe) Every occupied area layer multiplies its cell's movement cost byte by four, and the step-duration path divides it back by four once and stores the result.** In `R0453` the cost byte is first reset from the record's saved copy (`L05491`/`L05492` copy the first payload byte to `&cost[cell]`), so the multiplication is not cumulative across calls; then `L05493`/`L05494` (the slots at `payload+0x14` and a count of 6) walk the six layer slots and `L05495`, a left shift of the cost byte by 2, runs once per non-null slot — **that loop is EXP-0085's**, promoted into `formats/terrain/format.md`; what this row adds is the truncation it implies and the routine that divides it back. The shift is **8-bit**, so bits leave the byte: with the shipped cost range 6…16 (`TERR-COST-052`) one layer gives 24…64, two layers give 96…256 where 256 truncates to 0, and three layers truncate every shipped value to 0 or 128. On the consuming side `R1087(map, cell)` returns `cost[cell]` when static bit 5 is clear (`L05496` tests bit 0x20), and otherwise looks the record up and, when the layer-count byte `payload+0x2` is non-zero (`L05497` reads the byte at stack offset +0xe), executes `L05498` (a right shift by 2) and **`L05499` (a byte store), writing the divided value back into the cost plane**. `R1088` (`TERR-MOVE-056`) is its only caller, twice — `L05500` and `L05501` — and averages the two results (`L05502`/`L05503`: the two results added and halved), substituting 8 for a mean of 0 at `L05504`. So the route search (`MOVE-COST-002`, which reads the cost plane inline for a `movementType == 1` mover) sees the multiplied byte while the step-duration sees it divided once

**Confidence.** High for the instructions: both loops, both shifts, the store-back and the mean are named instructions in full listings, and `tools/areamove` asserts them as byte strings / **Unknown** for the net effect in a running session: whether repeated `R1087` calls can drive a layered cell's cost down before `R0453` restores it depends on a call ordering that was not established (the order is now read: `MOVE-084`, `MOVE-085`)

**Original status.** ● active

**Evidence.** [EXP-0174](../experiments/EXP-0174-area-movement/)

### MAGIC-FIREDIV-047

**(rom.exe) `fire_ball`'s footprint-squared divide is a per-cell normalisation, not a size penalty — because a unit is stored in every cell record it covers.** `MAGIC-AREAAPPLY-038` graded this Medium and named the missing input. `R0050(map, actor)` reads the footprint side once (`L05505`, a virtual call of the slot at offset 0x1c), then runs two nested loops bounded by that side (`L05506`, `L05507`) and calls `R0458` once per covered cell (`L05508`) with `x0 + inner` and `y0 + outer`, so a unit of side `n` occupies `n²` cell records (`TERR-FOOTPRINT-147`). `fire_ball` is blast mode: `R0630` walks the `(2r+1)` square once and reads all three occupant slots per cell (`L05439`, `L05440`, `L05441`), passing each to `R0267`, whose spell-id-2 arm divides the copied inner effect's `+0x5b` and `+0x5c` by the square of the target's own `vt+0x1c` and applies through `R0564`. **`R0564` is a direct application with no stacking test**: `L05509` tests the target through `vt+0x2c`, `L05510` computes damage through `vt+0x4c`, `L05511` (a 16-bit store at `+0x94`) writes back the reduced health. **The old claim that every other area application uses `R0612` and repeated visits are idempotent is REFUTED (`UNIT-AREADIRECT-072`).** Non-fireball DirectDamage objects also reach `R0564` through their own `+0x3c` slot; only the spell-2 copy/divide branch is exclusive in this local dispatcher. The unit footprint-squared division and partial-coverage result stand. They do not extend to rectangular Buildings, whose `vt+0x1c` returns 1 (`UNIT-AREAHP-073`). Two exact consequences: the division is integer on byte fields, so `n²` applications of `floor(m/n²)` total **at most** `m` and a magnitude below `n²` divides to 0; and a unit only partly inside the square is found fewer than `n²` times and takes proportionally less

**Confidence.** High (the `n²` storage is a two-loop walk with the side as both bounds, read end to end; `R0564` was read end to end and contains no stacking test; the discriminator is a present instruction pair, not an absence)

**Original status.** ● active (amended)

**Evidence.** [EXP-0174](../experiments/EXP-0174-area-movement/), [EXP-0271](../experiments/EXP-0271-multicell-area/)

**Amended.** The table ledger carried the status "● active (amended)". `retracted.md` records a correction against this claim. The qualifier follows that record.

### MAGIC-RING-048

**(rom.exe) The three staged AreaEffect spells use three distinct cell generators.** All offsets are relative to the target cell and are visited in the written order. `fire_sacrifice` has two fixed stages: stage 0 is `(-1,1) (-1,0) (-1,-1) (0,1) (0,-1) (1,1) (1,0) (1,-1)`; stage 1 is `(-2,1) (-2,0) (-2,-1) (-1,2) (0,2) (1,2) (-1,-2) (0,-2) (1,-2) (2,1) (2,0) (2,-1)`. It ignores `effect+0x4a`. `acid_stream` has six stages and an orientation `o = (directionByte & 0xff) >> 5`. Define `A_s = [(x,s) for x=-s..s]` for `s=0..4`, `A_5=[]`, and `B_s = [(s-i,i) for i=0..s]` for `s=0..5`. Even orientations use A: `o=0:(+dx,-dy)`, `2:(+dy,+dx)`, `4:(-dx,+dy)`, `6:(-dy,+dx)`. Odd orientations use B: `o=1:(+dx,-dy)`, `3:(+dx,+dy)`, `5:(-dx,+dy)`, `7:(-dx,-dy)`. Thus the sixth stage is empty on even orientations and has six cells on odd orientations. `meteor_storm` has 32 stages of one cell each; every stage calls `R0861(5)` twice in x-then-y order and uses `(first-2, second-2)`, so each coordinate lies in `[-2,3]` and stages may repeat. The two fixed families use `0xa4`-byte records `{count:i32, dx[20]:i32, dy[20]:i32}`; terminal counts are 2 and 6, while Meteor uses immediate 32 and one mutable record of count 1. Construction sets `stage=0`, `timer=0`, mode 2 and the orientation. Stages run on ticks `0,3,6,...`. Each target-plus-offset coordinate is truncated to bytes. The position helper accepts it exactly when `8 <= x <= mapWidth-9` and `8 <= y <= mapHeight-9`; on rejection it clamps the stored position to that range but the walker neither sends nor applies the cell. An accepted cell sends picture `2*spellId+9` once and applies to occupant slots `+0x4`, `+0x8`, `+0xc` in that order. The walker increments the byte stage counter after the full list and sets `+0x40=1` when `stage >= limit`; the common driver reaps it on the same tick. Staged effects register no map layer and perform no separate cleanup. Shipped `Data.bin` selects exactly ids 4, 9 and 21 through `Distribution system = 5` on both roots. **G2:** the 20-cell table capacity, 2/6/32 stage bounds, 8-orientation transform, `[-2,3]` random domain, byte stage and map coordinates, and timer width are engine tables, immediates or fields. Changing the shipped fixed geometry changes `ROM.EXE`, not `Data.bin`; an externalized replacement table can preserve every shipped file byte. More than 20 cells, 255 stages, 8 directions or single-byte coordinates requires a wider engine representation.

**Confidence.** High for the consumer, tables, transforms, random order, cell gate, terminal conditions and cleanup: `R0639`, `R0290`, both table helpers and the common driver were read end to end; 49 byte assertions and every table value reproduce identically from both preserved `ROM.EXE` roots. Medium for the three-row shipped attribution, which is a `Data.bin` corpus measurement over both roots. The competing shared-generator model is excluded by two separate fixed table families and a random arm with no stage table.

**Original status.** ✔ promoted

**Evidence.** [EXP-0175](../experiments/EXP-0175-ring-geometry/)

**Amended.** `MAGIC-463`: counted in world steps, stage 0 runs on the step after the step whose actor pass applies the cast, not on it (Medium: the caller of the list append is not read); the stage ticks 0, 3, 6 count driver calls.

### MAGIC-BOLTGATE-069

**(rom.exe) Exactly two picture ids produce a drawn path, and the routine that produces it is one virtual slot whose whole body sits behind a two-comparison gate.** `R1089` is `CProjectile` vtable slot `+0x50`; `EnumRefs callto:R1089` returns 1 hit, the `.rdata` slot `L05512`, 0 orphan. The driver `R0558` calls it on itself once per tick, on the path taken when `actionsegments != 0` (`L05513`, a jump to `L05514` on non-zero) and the object's `action` byte is 1 (`L05515`/`L05516`: a decrement of the action byte and a jump to `L05517` on non-zero, and the spawner sets `action = 1` at `L05376`): `L05518`..`L05519` (a virtual call of the slot at offset 0x50 on the object). Its entry is `L05520` (a read of the 32-bit field `+0x20`, the picture), then `L05521`/`L05522` (the picture biased by −0x22, jumping to `L05523` on zero) and `L05524`/`L05525` (a further bias of −2, jumping to `L05526` on non-zero) — so only pictures **34** and **36** have a body, and every other picture returns having touched nothing. The geometry generator `R1090` has `EnumRefs callto:R1090` = 2 hits, 1 owner, 0 orphan, both inside that routine (`L05527`, `L05528`), so nothing else in the image can reach a generated path. The draw switch agrees independently: the byte table at `L02868` and the jump table at `L05529`, indexed by `picture - 7` and bounded at 0x35 by `L02866`, give the two polyline arms `L05530` and `L05531` to exactly one picture each, 34 and 36, while 48 of its 54 indices take the default arm. By `MAGIC-PIC-026`'s `2*spellId + 8` those are spell **13 `Lightning`** and spell **14 `Prismatic Spray`**, two of `MAGIC-DELIVER-035`'s four `Delivery System == 2` spells and the two whose flight-length arm is the constant 13 (`MAGIC-CASTSPAWN-033`). **G2:** both comparisons are immediates in `.text` and both draw arms are hard-coded ids, so giving a third spell a drawn path is a `rom.exe` edit; re-pointing either spell's art at another `projectiles.reg` row moves the art and loses the path

**Confidence.** High. The gate is five named instructions re-read from the raw image bytes at their own addresses (`tools/boltpath -mode asserts`, 74 of 74 holding on three roots); the reachability rests on `EnumRefs callto:`, which counts `.rdata` slots and orphan hits rather than dropping them, and returns a single slot for each of the driver, the producer and the draw, all three in the `CProjectile` vtable `L02587`; the draw switch is read out of the PE by section walk with no disassembler in the path. The competing model — that the two fields are a base-class pair whose projectile use is incidental — is excluded by the generator's two-caller census

**Original status.** ✔ promoted

**Evidence.** [EXP-0178](../experiments/EXP-0178-bolt-path/)

### MAGIC-BOLTSHAPE-070
The picture gate remains MAGIC-BOLTGATE-069.
The complete builder first creates the bounded random source walk, inserts
midpoint knots, evaluates quadratic samples, rejects an excessive sampled
ordinate, then rotates/truncates accepted samples. MAGIC-275 through
MAGIC-278 and MAGIC-282 define those local passes and their exact arithmetic.
The final point list is therefore interpolated from random knots; the former
unqualified "not an interpolation" clause is withdrawn. The stored -0.5 is
used for midpoint insertion before the quadratic helper, not inside its fit.

**Confidence.** High for the random source structure and the enumerated local
pass order. The former Medium parametric reading is superseded by the exact
operand/control-word recipe in MAGIC-275, MAGIC-277 and MAGIC-282. The
endpoint-order Unknown is closed by MAGIC-275's two producer captures.
Native entry CW and cache/frame scheduling remain Unknown in those claims.

**Evidence.** [EXP-0178](../experiments/EXP-0178-bolt-path/),
[EXP-0504](../experiments/EXP-0504-bolt-figure/).

**Amended.** The unqualified no-interpolation clause and the -0.5 smoothing
attribution are partially retracted in claims/retracted.md. The random-walk
source, gate, rotation and whole-figure retry stand; the former parametric
reading and endpoint Unknown are superseded by MAGIC-275 through MAGIC-278
and MAGIC-282.

### MAGIC-BOLTLIST-071

*(EXP-0243 closes and retracts the fill Unknown below: opcode `0x8a/0x8c` refills `+0xac/+0xb0` with selected ids; `L05035` is unrelated.)* **(rom.exe) The point list is rebuilt on every driver tick and it does not accumulate: picture 34 replaces it, picture 36 clears it and concatenates one generated set per victim id.** The list is a `CArray` of 8-byte records at object `+0x110`: `R1093(newSize, growBy)` is its `SetSize`, and with `newSize == 0` it frees the buffer and zeroes `[this+0x4]`, `[this+0x8]` and `[this+0xc]` (`L05554` to `L05555`), which fixes `+0x114` as the data pointer, `+0x118` as the count and `+0x11c` as the capacity. **Picture 34** reads `actiontarget` (`L05556` reads the 16-bit field `+0x86`), resolves it through the world map at `+0x9b8` (`L05557`, a call of L05558), passes the constant tag 0x22 (`L05559`), generates at `L05528`, then calls `SetSize(generatedCount, -1)` at `L05560` and copies the new records over the array; when the target does not resolve it jumps to `L05561` and leaves the array as it was. **Picture 36** clears first — `L05562`/`L05563` (a call of R1093 with the argument 0x0) — then loops over `frame+0xb0` entries of the word array at `frame+0xac` (`L05564` reads the 16-bit entry at the loop index), resolving each id through the same hash, tagging each generated set with the loop index modulo 7 (`L05565`..`L05566`: a signed divide by 0x7 whose remainder is passed on), and appending: `L05567` reads the current count at `+0x8`, `L05568` adds the new one, `L05569` calls R1093 to grow the array. That victim-id array reaches the projectile from the caster, copied word by word by the spawner: `L05570` reads the count `+0xb0`, `L05571` forms the address `+0xa8` of the destination array, `L05572` calls L05573, `L05574` reads the source array pointer `+0xac` and `L05575` reads one 16-bit entry. Since the generator always spans the whole source-to-target segment and no argument carries a partial length, every point of the figure is present from the first tick

**Confidence.** High for the array identity, the clear, the replace, the concatenate and the spawner copy, each a named instruction in a dumped listing and re-read from the raw image bytes by `tools/boltpath`; `R1093` was read end to end, which is what makes `newSize == 0` a clear rather than a resize. **EXP-0243 closure:** opcode `0x8a/0x8c` refills caster or temporary-source `+0xac/+0xb0` with selected victim ids in order, so the selected-victim count is the link count; the former `L05035` lead is unrelated

**Original status.** ✔ promoted

**Evidence.** [EXP-0178](../experiments/EXP-0178-bolt-path/)

**Amended.** The table ledger carried the status "✔ promoted". `retracted.md` records a correction against this claim. The qualifier follows that record.

### MAGIC-BOLTSTILL-072

**(rom.exe) A Lightning or Prismatic Spray projectile keeps its raw position; normal caster construction supplies a 13-call countdown rather than distance.** The driver computes a per-axis step before its switch — `L05576`, `L05577` and `L02830`, three signed divides by `actionsegments` — into stack slots, and **only the default arm applies it**: `L05578`..`L05579` read the three step values and store them as the 32-bit fields `+0x8`, `+0x10` and `+0xc`, the value read from stack slot `0x20` going to `+0x10` and the other two going to `+0x8` and `+0xc` respectively. Pictures 34 and 36 take arm `L05580` instead — a bias of −1, `L02882` (a bound at 0xc) and `L05581` (a jump through the table at `L02881` with stride 4) — whose thirteen entries write only `+0x70`, the sheet frame. So on this action-1 path the object's `x`, `y` and `z` keep the spawner's values, while normal caster construction's `MAGIC-CASTSPAWN-033` flight-length arm `L05582` gives it `actionsegments = 13` and `L05583`/`L02836` (a decrement stored to the 32-bit field `+0xa0`) counts that down once per tick. The target is still re-read every tick before the switch (`L02824`, `L02825`, `L02826`), and the producer resolves it again itself, so the figure follows a moving target by being regenerated onto it rather than by travelling toward it. **G2:** the arm assignment is the `.text` switch table at `L02879` and the length is the `.text` switch table at `L05380`, so making these two spells travel is an engine edit

**Confidence.** High. The three signed divides, the four position writes of the default arm, the arm's own three instructions and the decrement are each their own instruction in a dumped listing and re-read from the raw image bytes; the arm assignment is read out of the PE by section walk (`tools/castflight -mode tables`), which excludes the competing model that the 34/36 arm falls through into the default one

**Original status.** ✔ promoted

**Evidence.** [EXP-0178](../experiments/EXP-0178-bolt-path/)

**Amended.** The universal 13-tick clause is narrowed to normal caster
construction in claims/retracted.md. MAGIC-281 supplies direct-message,
source-cell and saved-state lifetimes. Stationary raw-coordinate stores stand.

### MAGIC-TRAIL-073

**(rom.exe) The trail behind a Fire Arrow or a Fire Ball is a queue of at most six PAST positions, and its oldest entry is dropped one at a time.** The array is the `CObArray` the constructor builds at object `+0x138` — `L05584`/`L05585` (the address `+0x138` passed to a call of L05586), and `0x138 + 0x14 = 0x14c`, the object size — so `+0x13c` is its data pointer and `+0x140` its count, the pair `ANIM-CAST-027` reports the default draw arm walking. The driver saves the object's position at entry, before any arm has moved it: `L05514` reads the 32-bit field `+0xc` and `L05587` the field `+0x8`. After the switch, and only for pictures 10 and 12 (`L05588`..`L05589`: the picture `+0x20` biased by −0xa and a further −0x2), it runs `L05590` (the 32-bit count `+0x140` compared with 0x6), and when the count has reached six calls `RemoveAt(0, 1)` — `L05591`..`L05592` (a call of L05593 with the arguments 0x1 and 0x0) — before appending the saved position packed as `(y shl 16) or x` through `SetAtGrow` at `L05594` (a call of L05595). The two arms at `L05590` and `L05596` are the same code twice, one per picture. This trail therefore accumulates and its entries expire individually, oldest first, which is the opposite of `MAGIC-BOLTLIST-071`'s wholesale rebuild, and six is a hard bound in `.text`. **G2:** the bound, the packing and the per-picture selection are immediates in `.text`

**Confidence.** High. Every quantity is an immediate or a displacement in a dumped listing, all re-read from the raw image bytes by `tools/boltpath`; the saved-before-moved ordering is fixed by the two loads sitting above the switch and the append sitting below it, in one linear routine

**Original status.** ✔ promoted

**Evidence.** [EXP-0178](../experiments/EXP-0178-bolt-path/)

### MAGIC-BOLTEND-074

**(rom.exe) Nothing is created when a Lightning or Prismatic Spray figure ends, and the whole figure ceases with the object.** On the tick `actionsegments` is already 0 the driver returns before its switch and before the producer call: `L02817`..`L05513` (the 32-bit field `+0xa0` compared with zero, jumping to `L05514` on non-zero) and `L02818` (the return value set to 0) — the finished return `ANIM-PROJ-025` identifies. That path allocates nothing, sends nothing and writes nothing but `+0x74 = 1` for picture 13, which is neither of these two. The point list is a member array of the object, so it goes with it, and nothing removes points before that. Neither spell has a second picture to leave behind: `2*spellId + 9` gives 35 for Lightning and 37 for Prismatic Spray, and `tools/castflight -mode map` finds no `projectiles.reg` row defined for either id on either preserved root, which extends `MAGIC-PIC-027`'s undefined-picture list by measurement. The damage is on the simulation's own clock and is not tied to this figure (`MAGIC-CASTTICK-030`)

**Confidence.** High for the finished path and for the absence of a burst row, the first from a dumped listing re-read as raw bytes and the second a corpus census over both roots. **Unknown:** which routine deletes the object once the driver has returned 0. The driver's own return is the only removal instruction read here; the reaper was not located, and an `EnumRefs re:` sweep for a call through a register-based `+0x3c` slot returns 209 hits over 61 owners, none of which was classified

**Original status.** ✔ promoted

**Evidence.** [EXP-0178](../experiments/EXP-0178-bolt-path/)

### MAGIC-AREADRAW-049

**(rom.exe) The three `AreaEffect` tick modes create three different kinds of drawable, and only one of them creates one object per covered cell.** `R0629` forks to the staged arm (`L05351`), the first-tick paint arm (`L05597` to `L05598`), the end arm (`L05599` to `L03058`) or the blast arm (`L03079`). A **cloud** creates no object at all: its paint arm registers each cell in the map layer and then sends exactly one message. A **blast** sends exactly one message and the client builds one transient object at the effect's own position (`L05600`) with a 22-tick life (`L02927`). A **staged** effect sends one message per accepted cell inside its cell loop (`L03060`), each building one transient object with a 16-tick life, 18 for `acid_stream` (`L02925`, `L02926`). Two senders are involved and they carry different opcodes: `R0638` writes `0x86` (`L05303`) and `R0635` writes `0x86` for spell id 2 and `0x87` for every other spell (`L05601`, `L03055`, `L05364`). Shipped `Data.bin` puts exactly one spell in the blast mode (`fire_ball`), three in the staged mode and six in the cloud mode, identically on both roots. **G2:** the mode fork, the two opcodes and the three lifetimes are `.text` immediates; which mode a spell takes is the `Distribution system` and `Area Effect Duaration` columns and is data

**Confidence.** High: the fork, both senders and all three arms were read end to end, and the send counts are a byte census rather than a reading. `tools/areadraw` scans each routine's range for direct `rel32` calls and finds 0 sends in the tick routine, 1 in each cloud generator, 1 in the end arm, 1 in the blast and 1 in the staged arm; 165 byte assertions and 11 censuses reproduce identically on both roots

**Original status.** ● active

**Evidence.** [EXP-0176](../experiments/EXP-0176-area-draw/)

### MAGIC-OVERLAY-050

**(rom.exe) What a cloud puts on the client is a per-cell bitmask, not a set of objects.** Opcode `0x87` carries the bounding box `(centre-radius, 2*radius+1)` at `msg+0x0b..0x0e`, an add/remove flag at `msg+0x0f`, the picture at `msg+0x0a`, and a cell bitmap from `msg+0x10` whose bit index is `rowY*(2*radius+1) + colX` (`L05602`, `L05603`). The client arm at `L05604` converts the picture back to the spell id with `picture/2 - 4` (`L05605`) and calls `R0483`, which walks the box, tests bit `y*w + x` (`L05606`, `L05607`) and keys a hash at `view+0x9f0` by `x` OR `y << 8` (`L05608`, `L05609`). An add ORs `1 << spellId` into the cell's dword (`L05610`); a remove ANDs it out (`L05611`) and drops the entry when the dword reaches zero (`L05612`). Nothing else is stored per cell: no object, no counter, no phase. `EnumRefs callto:R0483` returns exactly one call site, this arm, with 0 hits in orphan or undisassembled code. **G2:** the mask is a dword, so a cell can carry at most 32 concurrent area layers, and the spell id **is** the bit index, an engine limit a spell id above 31 would break silently

**Confidence.** High: the sender, the client arm and the consumer were read end to end; the one-caller statement is a whole-image `callto:` sweep; the rival reading, a sheet index rather than a spell id, is excluded because the six values `picture/2-4` produces are exactly the six spell ids that reach this path and are the constants both consumers test

**Original status.** ● active

**Evidence.** [EXP-0176](../experiments/EXP-0176-area-draw/)

### MAGIC-OVERLAYART-051

**(rom.exe) The retained overlay's art is four immediates, and `R0607` is the per-cell area-effect draw, not a per-unit status overlay.** `EnumRefs callto:R0607` returns exactly two call sites, both inside the map draw `R0379` (`L02991`, `L02995`), each reached after looking the drawn cell up in the `view+0x9f0` mask (`L05613`, `L05614`) and each gated on that cell's fog word being exactly `0xc000` (`L05615`, `L05616`). The routine's four arms test mask bit 3, 7, 8 and 19 and index projectile records **15, 23, 25 and 47** as literal immediates (`L05617`, `L05618`, `L05619`, `L05620`) into the array at `L02822`. Those are `2*spellId + 9` for `wall_of_fire`, `freezing_cloud`, `poison_cloud` and `wall_of_earth`, but the value is baked, not computed: the picture id the message carried was already discarded by `MAGIC-OVERLAY-050`'s conversion. The fourth argument splits the arms into two passes. Bits 3 and 19 draw when it is non-zero, bits 7 and 8 when it is zero (`L05621`, `L05622`, `L05623`, `L05624`). Arms 2 and 3 exit the routine after drawing while arm 1 falls through, so `freezing_cloud` and `poison_cloud` cannot both draw at one cell but `wall_of_fire` and `wall_of_earth` can. This **corrects `MAGIC-CAST-028`**, which read the same routine as a per-unit status overlay phased by a unit's position. **G2:** the four sheet ids and the four mask bits are `.text` immediates, so which four of the six cloud spells have a sprite at all is an engine limit; the art behind each id is a data file and free

**Confidence.** High: the routine was read whole, every id and bit is an immediate in a listed instruction re-asserted as bytes, and the two-caller enumeration is a whole-image `callto:` sweep with 0 hits in orphan code

**Original status.** ● active

**Evidence.** [EXP-0176](../experiments/EXP-0176-area-draw/)

### MAGIC-CLOUDLIFE-052

**(rom.exe) A cloud's overlay stands for the whole life of the effect, and the damage pulse draws nothing.** The paint arm runs once, on the first tick, guarded by the byte `effect+0x48` which it then sets to 1 (`L05625`, `L05626`, `L05627`). The damage pulse at `abs(timer) mod 16 == 0` (`L05628`) walks the cells and calls only the per-unit apply; a byte census of `R0629..R1094` finds **0** direct calls to either sender. Teardown is the end arm `R0637`, reached when the duration word `effect+0x4c` falls to 0: it clears the map layer cell by cell (`L05629`) and then sends **one** message with flag 0 (`L05630`, `L05631`), whose bitmap is the cells at which that spell's layer slot is now empty (`L05632`). The overlay is therefore added by one message and removed by one message, per effect and not per cell. Nothing else clears it: `imm:9f0` returns ten owners over the whole image, of which the only writer is `R0483` and the readers are the two map-draw sites, the per-frame light-grid rebuild `R0608` and the overview redraw `R0484`

**Confidence.** High: the guard, the pulse, the end arm and the sender polarity are byte-asserted, and the absence of a send in the pulse is a call census over the routine's own byte range rather than a reading

**Original status.** ● active

**Evidence.** [EXP-0176](../experiments/EXP-0176-area-draw/)

### MAGIC-CELLSET-053

**(rom.exe) The cells drawn are the cells the map layer actually holds, re-read from the map, not the nominal geometry.** `R0635` does not transmit the generator's cell list. It walks the `(2*radius+1)` square and, per cell, calls `R1082`, which returns the effect registered in that spell's own layer slot at that cell, and sets the bit on that answer (`L05633` under flag 1, `L05632` under flag 0). The registration `R1079` skips a cell when the map's structure-slot accessor returns non-zero (`L05634`) and the first byte of the record the cell accessor returns has bit 2 set (`L05635`), and for `wall_of_earth` also any cell already holding a ground actor (`L05636`). A skipped cell is therefore absent from the bitmap and is never drawn. This amends `MAGIC-AREACELL-039`'s parenthesis: the sender does transmit a `(2r+1)` square, but as a bounding box carrying a per-cell mask, so the drawn set is the diamond or the fixed table minus its skips, not the square

**Confidence.** High: the per-cell query and both polarities are byte-asserted, and the registration's two skip conditions are each their own instruction in a listing read end to end

**Original status.** ● active

**Evidence.** [EXP-0176](../experiments/EXP-0176-area-draw/)

### MAGIC-AREARADIUS-054

**(rom.exe) An `AreaEffect`'s radius is the shipped `Radius, Length/2` column read once at construction, not a power term, and the overlay bitmap is sized for the shipped values and no more.** `R0003` reads Spells column element 9 (`L05103`) and passes it to the constructor, which stores it at `effect+0x49` (`L05637`); `EnumRefs callto:R0652` returns exactly one construction site. `MAGIC-POWER-004`'s `min(power/20 + 2, 7)` is at `L05075`, inside the different routine `R0269`, and feeds Prismatic Spray's selected-victim count and sender. The shipped `Radius, Length/2` over the ten `AreaEffect` rows is 1, 2, 3 or 4 on both roots. The `0x87` sender zeroes exactly 12 bitmap bytes (`L05367`), which is 96 bits, and writes bit `y*(2r+1)+x` with no bound; `(2r+1)^2 <= 96` holds for `r <= 4` and fails from `r = 5`, and the largest shipped radius among the six cloud spells is 4. **G2:** raising a cloud spell's radius column above 4 writes bits outside the region the sender zeroes. What reaches the wire past 96 bits is not established: the message class's transmitted length is taken from its own `vt+0x10` on a `.bss` instance whose vtable is installed at runtime and was not read

**Confidence.** High for the radius source and the one construction site, both byte-asserted with a whole-image `callto:` sweep; High for the 12-byte zero and the unbounded bit write, which are their own instructions; Medium for the shipped radius range, which is a `Data.bin` corpus measurement over both roots

**Original status.** ● active

**Evidence.** [EXP-0176](../experiments/EXP-0176-area-draw/)

### MAGIC-LIGHTDRAW-055

**(rom.exe) `light` and `darkness` create no sprite. They write the terrain brightness plane directly, four vertices per covered cell, and the removal recomputes those vertices.** Both are cloud-mode and lay the same per-cell mask as the other four, but no arm of the draw `R0607` tests bit 12 or bit 17, and the retained path never touches the projectile record array, which is why `MAGIC-PIC-026`'s observation that pictures 33 and 43 have no `projectiles.reg` row costs them nothing. Instead the add path of `R0483` has an arm for spell id 12 (`L05638`) and one for spell id 17 (`L05639`), both writing four bytes into `[[view+0x80] + 0x18]` at `p`, `p+1`, `p+stride`, `p+stride+1` with stride `view+0x84`: **light writes 0** (`L05640`, `L05641`, `L05642`, `L05643`) and **darkness writes 0x50** (`L05644`, `L05645`, `L05646`, `L05647`). That plane is `TERR-LIGHT-012`'s per-vertex brightness grid, the one both terrain blitters sample. On the remove the two ids share one arm that calls `R0468(x, y, 2, 2)` (`L05648`, `L05649`), the routine that recomputes the same plane from the terrain slope and the sky intensity bytes `L05650` and `L02293`. **G2:** the two values and the 2x2 vertex footprint are `.text` immediates; there is no data column behind either

**Confidence.** High: both arms and the removal call are byte-asserted, and the plane is identified by two independent routes, the field `[[view+0x80]+0x18]` and the routine the removal calls writing the same plane, with `TERR-LIGHT-012` having established it as the blitters' source at High

**Original status.** ● active

**Evidence.** [EXP-0176](../experiments/EXP-0176-area-draw/)

### MAGIC-LIGHTLEVEL-056

**(rom.exe) A higher brightness byte is darker: `light`'s 0 is the brightest row of the shading table and `darkness`'s 0x50 is a half-brightness row.** `TERR-LIGHT-018` gives the terrain shading table 96 rows of 256 entries and `TERR-LIGHT-019` its per-entry transform `out = clamp(((palette + tint) * m)/32, 0, 255)` with `m` counting **down** from 96 to 1 as the row index rises. Level 0 is therefore `m = 96`, a multiplier of 3.0 that saturates most palette entries, and level `0x50` = 80 is `m = 16`, a multiplier of 0.5. `R0468` clamps its own output to `[0, 95]` (`L05651 = 95.0`, `L05652 = 0.0`), so both written values are inside the table. `TERR-LIGHT-029` measures the natural terrain level over the 38 shipped height grids as 30 to 70 at the default sun angle, so `light` is brighter than any vertex the shipped maps produce and `darkness` darker than any of them

**Confidence.** High for the polarity and the two multipliers, which follow from `TERR-LIGHT-019`'s transform read at High and the clamp constants read from the image. Medium for the clause that `darkness` is darker than any natural vertex: the shipped-corpus census is 30 to 70 but `TERR-LIGHT-029`'s proved per-axis bound is `[30, 89]`, so 80 is inside the range the engine could compute for some height field

**Original status.** ● active

**Evidence.** [EXP-0176](../experiments/EXP-0176-area-draw/)

### MAGIC-UNITLIGHT-057

**(rom.exe) The same per-cell mask drives a second, per-frame lighting input: the light level units are drawn at.** `R0608` rebuilds `CMapView+0xb0`, which is `TERR-SPR-065`'s light level handed to the unit body pass `vt+0x28`, by first filling it with `[L05650] / 4` (`L05653`, `L05654`), the sky intensity `TERR-LIGHT-119` puts at 14 by day and 32 at night, giving 3 and 8; then walking the same `view+0x9f0` hash (`L05655`) and, per cell in the visible window, testing three bits: `0x1000` (`light`) sets the level to **0** (`L05656`), `0x20000` (`darkness`) sets it to **12** (`L05657`), and `0x8` (`wall_of_fire`) calls `R1095(x, y, 1, level)` (`L05658`), which splats a level over a radius-1 square. `light` and `darkness` therefore change how units standing inside them are drawn as well as the ground, on a different scale from the terrain plane, and `wall_of_fire` is a light source. The splat is gated on `[L05659] == 0`, which was not read

**Confidence.** High: the seed, the three bit tests, the two literal levels and the splat call are each byte-asserted, and `TERR-SPR-065` identifies `CMapView+0xb0` at High

**Original status.** ● active

**Evidence.** [EXP-0176](../experiments/EXP-0176-area-draw/)

**Amended.** The radius-1 square and L05659 stamp-gate clauses are partially retracted. MAGIC-271 gives the clipped distance-table footprint; MAGIC-273 separates the Lighting stamp gate from the Animation invalidation gate. The mask bits, literal unit levels and wall_of_fire source call stand. See claims/retracted.md.

### MAGIC-WALLFIRE-058

**(rom.exe) `wall_of_fire` is the singular overlay spell, in four separate ways.** First, it is the only spell id with an add arm in `R0483` that is not a lighting write: it skips a cell whose tile word already carries `0x2000` (`L05660`), skips one whose terrain type byte is 0 (`L05661`), requires that type's entry in the table at `L02099` to have `+0x44` other than `-1` (`L02100`, `L05662`), records the cell in a **second** hash at `view+0xa7c` (`L05663`) and then ORs `0x2000` into the tile word (`L05664`), so a cell only burns where the terrain type permits it. Second, it is the only draw arm whose frame law is not `mod Phases` (`ANIM-WALLFIREFRAME-033`). Third, it is the only arm of `R0607` that falls through instead of exiting, so it can be drawn together with `wall_of_earth` at one cell. Fourth, it is the only mask bit that appears in both the sprite draw and the per-unit light grid, that is, the only area effect that is also a light source. Its removal arm does none of this: it increments `view+0x3f6c` and nothing else (`L05665`), so what was written to the tile word and to the `view+0xa7c` hash is not undone on the path this experiment read

**Confidence.** High for the four singularities, each byte-asserted in a routine read end to end. The terrain type table `L02099` and the `view+0xa7c` hash's consumer were not read, so what the terrain-type test selects, and what un-does the tile-word bit, are open

**Original status.** ● active

**Evidence.** [EXP-0176](../experiments/EXP-0176-area-draw/)

### MAGIC-MARK-059

**(rom.exe) A lasting effect draws on its actor through an array of 8-byte mark records the client unit owns, and the unit draw walks that array twice, once before its own sprite and once after.** The array object is at `unit+0x110`: data pointer `unit+0x114`, count `unit+0x118`, capacity `unit+0x11c`. A record is `+0x00 i16 dx`, `+0x02 i16 dy`, `+0x04 i16 depth`, `+0x06 u8 record index`, `+0x07 u8 phase`. `R0552` walks it at `L05666` before dispatching the actor's own sprite and again at `L05667` after. The first pass draws a record only when `depth > 0` (`L05668`, a jump on less-or-equal), the second only when `depth <= 0` (`L05669`, a jump on greater); both otherwise compute the same position, `x = unit+0x60 - Width/2 + dx` and `y = unit+0x64 - unit+0x68 - unit+0x10 - Height/2 + dy - depth`, where `Width` and `Height` are `record+0x1c` and `record+0x20`. Art resolves through the same record array at `L02822` that `MAGIC-PIC-026` addresses, by the byte at `record+0x06` (`L05670`), with `R0604` loading the sheet when `record+0x38` is zero. Both passes blit through the sprite's `vt+0x18` with `(x, y, phase, 0, 0)`, taking `phase` from `record+0x07` (`L05671`, `L05672`). The vertical base every builder starts from is `R0586`, which returns the actor class record field `+0xd0`, loaded from the `units.reg` key `TileSize` at `L05673` and defaulting to the parent record's value or to 1 -- so every mark offset scales with the actor's footprint. **G2:** the record width, the field offsets, the two-pass split and the `TileSize` multiplier are engine layout and immediates; changing any of them changes `ROM.EXE`. `TileSize` itself and the sheet behind each record index are data and are free.

**Confidence.** High. `R0552` was read end to end, both passes and the anchor arithmetic are single instruction sequences, and the depth polarity is fixed by two opposite conditional branches on the same word. 159 byte assertions reproduce identically from both preserved `ROM.EXE` roots.

**Original status.** ✔ promoted

**Evidence.** [EXP-0177](../experiments/EXP-0177-effect-marks/)

### MAGIC-MARK-060

**(rom.exe) The mark set is not stored: it is re-derived every rebuild from a list of kind-and-countdown pairs the simulation opens and closes with two dedicated messages.** The client unit carries a second array at `unit+0x124`, data `unit+0x128`, count `unit+0x12c`, whose elements are one dword each: high 16 bits a kind, low 16 bits a countdown. `R0612`, `MAGIC-ATTACH-016`'s attach routine, sets `1 << effect+0x0c` into `actor+0x144` (`L05674` through `L05675`) and then, when `effect+0x0c` is non-zero (`L05676`, a zero test), calls `R0627`, which writes opcode `0x88` (`L05677`) and carries the target runtime id at `msg+0x0a` and the `Effect` picture field `effect+0x0e` at `msg+0x0c` (`L05678`). `R0673`, the expiry routine, clears the same bit (`L05679`, a bit inversion of the mask) and calls `R0628`, which passes opcode `0x89` (`L05680`). Attach also evicts a same-spell effect first, so a recast sends `0x89` then `0x88`. On the client, `R0509` case `0x88` builds `(kind << 16) or 0xffff` (`L05681`, `L05682`) and either overwrites the element of that kind, located by `R0615`, or appends one; case `0x89` removes it (`L05683`). There is a **third** writer: the projectile driver `R0558` dispatches the arriving projectile's picture (`projectile+0x20`) over the closed range 13..64 through the tables at `L02879` and `L03000`, and two of its arms write the same list. The arm at `L05684`, selected only by pictures **20 `healing`** and **30 `Drain`**, replaces or appends an element with countdown **`0x20` = 32** (`L05685`, `L05686`); the arm at `L05687`, selected by pictures 18, 24, 28, 40, 44, 48, 52, 54, 56, 62 and 64, appends one with countdown `0xffff` and no by-kind check (`L05688`). Under `MAGIC-CASTSPAWN-033` the cast spawner gives flight length 0 to all eleven of those and 1 to the two, so on the cast path only the countdown-32 arm is reached. `R0610` decrements every element's low half once per rebuild and removes it at zero (`L05689`, `L05690`), then discards and rewrites the whole mark array. There are therefore **two lifetimes**: an element opened by `0x88` at `0xffff` is bounded by the `0x89` message and its countdown is only the phase clock, while an element the projectile driver opens at 32 expires by itself after 32 rebuilds. **G2:** the two opcodes, the `0xffff` initial value, the 16-bit split of the element and the one-dword element are engine constants; a longer countdown or a wider kind changes `ROM.EXE` and the wire format together.

**Confidence.** High. Both simulation routines, both message senders and both client arms were read end to end; the pairing is fixed by the two opcode immediates and by the same `effect+0x0c` gate on each side. Medium for the reachability clause about the countdown-`0xffff` driver arm, which rests on `MAGIC-CASTSPAWN-033`'s flight-length table rather than on a fresh enumeration of every projectile creator. The three writers were found by `EnumRefs disp:128` and `callto:R0615` together, and either sweep alone misses one.

**Original status.** ✔ promoted

**Evidence.** [EXP-0177](../experiments/EXP-0177-effect-marks/)

### MAGIC-MARK-061

**(rom.exe) Ten spells put a mark on an actor and eighteen put none; the split is a 45-byte table in `.text`, not a data column.** `R0610` computes `kind = element >> 16`, rejects anything outside the closed range `0x12..0x3e` (`L05691` biases the kind by −0x12, `L05692` bounds it at 0x2c), and dispatches through the index table at `L05693` and the 11-entry jump table at `L05694`. A kind is `2*spellId + 8`, the even half of `MAGIC-PIC-026`'s pair. Ten kinds reach seven builders: `0x12` `0x1c` `0x28` `0x34`, the four Protections, share `L05695`; `0x14` `heal` takes `L05696`; `0x18` `poison_cloud` takes `L05697`; `0x1e` `drain_life` takes `L05698`; `0x2c` `shield` takes `L05699`; `0x36` `bless` takes `L05700`; `0x3e` `curse` takes `L05701`. The other 35 kinds in range reach `L05702`, which appends nothing and only runs the countdown. Consequently `freezing_cloud` (0x16), `invisibility` (0x26), `stone_curse` (0x30), `haste` (0x38), `light` (0x20), `darkness` (0x2a), `lightning` (0x22), `prismatic_spray` (0x24), `acid_stream` (0x1a), `wall_of_earth` (0x2e), `meteor_storm` (0x32), `control_spirit` (0x3a) and `teleport` (0x3c) draw no mark, and `slow` (0x40), `fire_arrow` (0x0a), `fire_ball` (0x0c), `wall_of_fire` (0x0e) and `fire_sacrifice` (0x10) fall outside the dispatch range entirely. Each spell's arm is independent of every other, so an actor carrying several effects shows the union of their record sets. **G2:** which spells can be marked is an engine table -- adding one means editing `ROM.EXE`, not `Data.bin` or a registry.

**Confidence.** High. The dispatch bound, both tables and every arm entry are extracted from the shipped image by `tools/effectmark` and cross-checked against the image's own 29-entry spell name array at `L05034`, which the probe reads rather than transcribing; identical on both roots.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

**Original status.** ✔ promoted

**Evidence.** [EXP-0177](../experiments/EXP-0177-effect-marks/)

### MAGIC-PROT-062

**(rom.exe) The four Protections share one builder and differ only by a placement table; together they form a diamond of half-width 6 pixels.** `R1096` receives the vertical base `TileSize*32`, the kind, and `countdown mod 6` as the phase (`L05703` through `L05704`). It dispatches the kind over `0x12..0x34` through the index table at `L05705` and the 5-entry jump table at `L05706`, setting one of four terms, then writes exactly one 8-byte record: `dx = -h`, `dy = -(v + base)`, `depth = 0`, `record index = kind`, `phase = the caller's phase`. Four of the 35 index bytes select a non-centre arm, and the assignment is `protection_from_fire` (kind `0x12`) `dx = -6`; `protection_from_water` (`0x1c`) `dx = +6`; `protection_from_air` (`0x28`) `dy = -6`; `protection_from_earth` (`0x34`) `dy = +6`. All four therefore sit `TileSize*32` pixels above the actor anchor, 6 pixels left, right, up and down of one another, and all four carry `depth = 0`, so all four draw after the actor sprite. Nothing in the arm consults the other effects, so the diamond is what four simultaneous Protections produce rather than a case the code recognises. **G2:** the 6-pixel radius, the four-way assignment and the `*32` base are `.text` immediates and tables; a different arrangement means editing `ROM.EXE`. The art at each record index and the `TileSize` scale are data.

**Confidence.** High. The builder was read end to end, the single append is one instruction pair at `L05707`, and both placement tables are extracted from the shipped image; the competing shared-anchor reading is excluded by the four distinct jump targets the table selects.

**Original status.** ✔ promoted

**Evidence.** [EXP-0177](../experiments/EXP-0177-effect-marks/)

### MAGIC-SHIELD-063

**(rom.exe) `shield` is the one effect that draws a figure enclosing the actor rather than a mark beside it.** Its arm calls `R1097` with `TileSize*11`, `float TileSize*28`, `float TileSize*16` and `countdown mod 90` (`L05708` through `L05709`). That builder calls `R1098`, which calls the midpoint circle rasteriser `R1099` -- its initial term is `2 - 2r` at `L05710` and `L05711` -- and then rotates each generated point through `FSIN` and `FCOS` and appends **two** records per point, both with record index `0x2c` (`L05712`, the constant 0x2c, stored at two record offsets 8 bytes apart). The vertical envelope is `ftol(abs(phase/45 - 1) * TileSize*28)`, using `1/45` at `L05713` and `1.0` at `L05714` with an absolute value at `L05715`, and the two records of a point are placed at `-(envelope + a)` and `envelope - a`. The envelope contracts to zero at phase 45 and expands again, on a 90-step cycle. The per-record frame index is `4` minus a quotient by 9 (`L05716` loads 0x4, `L05717` subtracts the phase term from it). Because a signed vertical term is written into the record's `depth` field, `MAGIC-MARK-059`'s two passes split the figure: the half above the actor draws behind its sprite and the half below draws in front. **G2:** the rasteriser, the 90-step cycle, the `*11`, `*28` and `*16` multipliers and the two-records-per-point rule are engine code; the sheet at record index `0x2c` is data. **↪ SUPERSEDED IN PRECISION by `MAGIC-091` and `MAGIC-092` (EXP-0189).** The original instructions and 90-step envelope observation stand, but the wording combines two separately rasterised components and leaves their coordinate assignment open. Component A is a fixed-radius rotated point set; Component B is the changing pair of circles.

**Confidence.** Medium. Every cited immediate, constant and call is asserted byte for byte, and the two-records-per-point and rasteriser facts are read from the instructions. The assignment of each computed term to each record was read from the store order rather than proved, and the rotation inside `R1098` was not fully decoded, so the point count and the closed form of the horizontal extent are not established.

**Original status.** ● active (superseded by EXP-0189)

**Evidence.** [EXP-0177](../experiments/EXP-0177-effect-marks/), [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/)

**Amended.** The table ledger carried the status "● active (superseded by EXP-0189)". `retracted.md` records a correction against this claim.

### MAGIC-BLESS-064

**(rom.exe) `bless` and `curse` each place twenty marks on a rotating circle, and the two rotate in opposite senses.** Both arms pass `TileSize*32`, the float `20.0` and `countdown mod 5`; the radius immediate is `0x41a00000` at `L05718` and `L05719`. `R1100` and `R1101` each run a five-step loop appending four records per step, so 20 records, with record index `0x36` and `0x3e` written at four offsets 8 bytes apart at the top of each routine. The angle is in degrees, converted through `pi` at `L05720` and `1/180` at `L05721`. `bless` starts its step counter at 89 and steps down by 18 while it is positive (`L05722`, `L05723`, `L05724`), giving 89, 71, 53, 35, 17; `curse` starts at 0 and steps up by 18 while it is below 90 (`L05725`, `L05726`, `L05727`), giving 0, 18, 36, 54, 72. The step direction is opposite, so the two trails sweep opposite ways as the countdown falls. The per-record frame index is `4 - step/18`, which runs 0,1,2,3,4 for `bless` and 4,3,2,1,0 for `curse` -- five different frames visible at once, one per trail step. The four records of a step take `+cos`, `-cos`, `+sin` and `-sin` terms, and a sine term goes into the record's `depth` field rather than into `dy`, so `MAGIC-MARK-059`'s two passes carry the upper half of the ring behind the actor and the lower half in front. **G2:** the 20-mark count, the five steps, the 18-degree increment, the 20.0 radius and the 89-degree offset are `.text` immediates and constants.

**Confidence.** Medium. The loop bounds, step increments, angle constants, record indices and frame arithmetic are each asserted byte for byte and reproduce on both roots. The assignment of the four sign combinations to the four records per step was read from the store order rather than proved, and the stack frame shifts under the array-growth calls between those stores.

**Original status.** ✔ promoted

**Evidence.** [EXP-0177](../experiments/EXP-0177-effect-marks/)

### MAGIC-CLOUD-065

**(rom.exe) `poison_cloud` puts one mark above the actor; `heal` and `drain_life` append no mark and instead carry the previous rebuild's records forward.** `R1102` receives `TileSize*32` and `countdown mod 6` and appends exactly one record: `dx = 0` (`L05728`), `dy = -base` (`L05729`, a negation), `depth = 0` (`L05730`), record index `0x18` (`L05731`), phase from the caller. `R1103` and `R1104` instead receive a pointer to `unit+0x110` together with `TileSize*16`, `TileSize*8`, `TileSize*32` and the countdown, and walk the array `MAGIC-MARK-059` left at `unit+0x114` on the previous rebuild -- which is still intact, because `R0610` writes the new array only after every arm has run. For each record whose index equals their own, `0x14` and `0x1e` (`L05732`, `L05733`), and whose frame at `+0x07` is below 7 (`L05734`, `L05735`), they increment that frame and subtract `ftol(1 - c*(-1/7))` from the record's `dy`, using `1.0` at `L05714` and `-1/7` at `L05736`, where `c` is the element's countdown read **sign-extended**. A particle therefore lives seven rebuilds and moves on each one. This is the only arm family whose output depends on the previous frame, so `MAGIC-MARK-060`'s re-derivation holds for eight of the ten kinds and not for these two. Their countdown is also the only one that is a real lifetime: `MAGIC-MARK-060`'s projectile-driver arm opens a `healing` or `Drain` element at 32 rather than at `0xffff`, so `c` runs 32 down to 0 and the subtracted rise falls from 5 pixels to 1 over the element's life. **G2:** the seven-frame particle life, the `-1/7` step and the three `TileSize` multipliers are engine constants. **✖ HEAL/DRAIN CLAUSES REFUTED by `MAGIC-089` and `MAGIC-090` (EXP-0189).** The `poison_cloud` clause stands. Heal and Drain do append fresh 3–5-particle cohorts; the motion term reads constant `32T`, not countdown; a cohort is visible at phases 0–7; and Drain adds the step while Heal subtracts it.

**Confidence.** Medium. `R1102` was read end to end and is High on its own; the carry-forward branch of the other two was read and asserted, but their spawn branch -- what they append when no carried record of their index exists -- was not read, so the number of particles alive at once is not established.

**Original status.** ✖ partially retracted (EXP-0189)

**Evidence.** [EXP-0177](../experiments/EXP-0177-effect-marks/), [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/)

**Amended.** The table ledger carried the status "✖ partially retracted (EXP-0189)". `retracted.md` records a correction against this claim.

### MAGIC-ACTOR-066

**(rom.exe) `stone_curse` and `invisibility` change the actor's own sprite instead of adding a mark, and the unit draw tests for them by kind directly.** `R0552` calls `R0615`, the by-kind lookup on the effect list, four times on its own account outside the mark passes. Two calls push kind `0x30`, which is `2*20 + 8`, `stone_curse` (`L05737`, `L05738`), and gate an arm that holds the actor's animation frame. Two push kind `0x26`, which is `2*15 + 8`, `invisibility` (`L05739`, `L05740`), and gate the whole actor sprite on a per-player bit, `L05741` (a test of bit 0x8 in the byte of the tile word at the cell), skipping the sprite when it is clear. `R0379` performs the same `0x26` test at `R1105` before drawing a unit at all. Neither kind reaches a mark arm under `MAGIC-MARK-061`. Two models of what a lasting effect looks like are therefore both present in the image, over disjoint spell sets: eight spells add records to the mark array and these two modify the actor's own draw. This is the client-side half of the long-open question about what makes an invisible unit unseeable. **G2:** both are `.text` arms keyed on hard-coded kinds; neither is reachable from data.

**Confidence.** High for the two kinds, their three call sites and the two arms they gate, each a single instruction sequence asserted byte for byte. Medium for the description of the `stone_curse` arm as an animation hold: the gate and the frame arithmetic were read but the arm's full effect on sprite selection was not traced. The per-player bit's owning table was not identified.

**Original status.** ✔ promoted (amended)

**Evidence.** [EXP-0177](../experiments/EXP-0177-effect-marks/)

**Amended.** The table ledger carried the status "✔ promoted (amended)". `retracted.md` records a correction against this claim. The qualifier follows that record.

### MAGIC-ACTGATE-079

**(rom.exe) An actor carrying spell 20 runs no arm of the order switch, and the refusal is one byte above the choice of action; it has one bounded escape.** `R0016`, the per-actor order machine, reads `actor+0x144` at `L05213` — eleven instructions before it reads the order kind at `L05742` — and when the test of 0x100000 at `L05743` passes and the order object's progress byte `ord+0x09` is 0 (`L05744`…`L05745`) it writes, at `L00546`, the byte 4 loaded at `L05746` to `ord+0x09`. `L00547`, a jump on zero to `L00548` (rel32 `0xd8`), is the only entry to the fifteen-arm order switch and it is taken only while that byte is 0, so kinds 1 walk, 2 attack, 8 cast-at-actor and 9 cast-at-cell (`AI-ORDER-039`) are refused by one test rather than by four. Value 4 routes through the 255 index bytes at `L00090` into the six arms at `L00091`, both read out of the PE by virtual address, and lands on `L00543`: `L02932` (storing 0x1a at the 32-bit field `+0x54`), `L05747` (a test against 0x100000), then either `L05748`, a jump on non-zero to `L00010` (rel32 `0x41e`), or `L05749` (storing the byte 0 at `ord+0x9`). The arm calls nothing. **The refusal has one bounded escape and it is not in the switch:** both exits of the arm reach the machine's common tail at `L00010`, which is not gated on the mask. The tail runs when `mover+0x98` is non-zero, clears that flag (`L05750`), and for any command state but 1, `0xa` and `0x17` calls `L00011` (a call of R0004), target acquisition. When that finds a target the reach test `L00741` (a call of R0041) accepts, it calls `R0005` — one caller image-wide — whose whole body is `ord+0x09 = 1`, `ord+0x15 = 0`, `actor+0x54 = 3`, `actor+0x5c = ord+0x0c`: order kind 2's own attack install, **overwriting the parked 4**. The gate does not re-park while the byte reads 1, so progress arm 1 at `L00092` runs, holding `actor+0x54 = 3` and incrementing `ord+0x15` until it exceeds 2 with `actor+0x136` set, then returns the byte to 0 and the gate parks the actor again. **The escape cannot repeat within one refusal:** `EnumRefs disp:98` (215 hits / 140 owners / 4 orphan) and `disp:99` (0 hits) give `mover+0x98` exactly three setters — `L01720` in `R0178`, `L00161` in `R0043`, `L00162` in `R0055`, whose own `callto:` is those same two — and all three are inside movement executors that `MOVE-GATE-039` shows are reachable only from an order arm. Progress arm 4 calls none of them, and the tail clears the flag itself, so the tail can admit at most one re-decision per refusal, on the first parked tick. Instrument for the writer set: `EnumRefs "text:+ 0x9],"`, whole image — **157 hits / 111 distinct owners / 0 in orphan or undisassembled code**, of which 18 have a base loaded from `actor+0x158`; their value set is `{0,1,2,3,4,0xff}`, **value 4 is written at `L00546` and nowhere else**, and value `0xff` at `L00545` and nowhere else, on the tail's `actor+0x50 == 0x17` arm, cleared only by `R0146` (`L05751`, `L05752`). Five further `0xff` stores at the same displacement are on other objects — `L05753` and `L05754` on the mover at `actor+0x154`, `L05755` on the position object at `actor+0x10`. So an actor stops acting for three unrelated reasons, not one: this bit, `ord+0x09 = 0xff`, and `actor+0x54 == 0x10`, which makes `R0037` return at `L05756` before the machine runs at all

**Confidence.** **High** (every cited instruction re-read from the raw image bytes at its own address, 65/65, and every cited branch target recomputed from the branch's own displacement, 10/10, by `tools/effectgate -mode asserts`; both switch tables are read out of the PE with no disassembler in the path; the rival reading "the gate is movement-specific" is excluded by the fixed order of two reads inside one routine, not by plausibility) / **Medium** for the completeness of the `ord+0x09` writer set — the sweep is complete for byte stores through a register base, and the wide-store check at displacements 6..9 (`EnumRefs re:`, 2765 hits, filtered to non-stack bases inside the order module, 20 candidates, all linked-list nodes from the allocator at `R0052`) came back empty, but neither can see a store through a pointer offset by address arithmetic, and both `ord+0x08` and `ord+0x09` sit inside the order object's serialized `0x94`-byte raw block, which is `AI-PROGRESS-034`'s own blind spot

**Original status.** ● active (amended)

**Evidence.** [EXP-0179](../experiments/EXP-0179-effect-action/)

**Amended.** `AI-513`, with `AI-510` and `AI-516`, narrows "it has one bounded escape" and "the tail can admit at most one re-decision per refusal, on the first parked tick". The instructions named and the three setters of `mover+0x98` stand (High). The escape needs `mover+0x98` nonzero at the entry of the parked pass, and no path read produces that (Medium for the entry value: six state functions have no `E8` or `E9` caller found). The escape is a bound, not a shown path; it is not reached with the flag zero at entry.

### MAGIC-ACTKEY-080

**(rom.exe) The refusal is keyed to the spell id, and to nothing about the effect.** `actor+0x144` bit *n* is set by one instruction sequence in the image: `L05674`..`L05675` (read the byte `effect+0xc`, shift 1 left by it and merge it into the 32-bit mask at `+0x144`), in the attach `R0612`. `effect+0x0c` is stamped from `spell+0x8` by the arm that builds the effect — for spell 20, `L05757`/`L05758` (a copy of the byte `spell+0x8` to `effect+0xc`). The gate's immediate `0x00100000` is `1 << 20`, and entry 20 of the image's own 29-entry spell-name array at `L05034` is `stone_curse` (`tools/effectgate -mode spells`, `evidence/spell-bits.csv`). `R0016` reads none of `effect+0x3c` (kind), `+0x3d` (mode), `+0x40` (magnitude) or `+0x42` (duration): the effect record is not on the path at all, only the id bit it left on the actor. **Consequence for a consumer: implementing spell 20 from its `Effects` column produces `absorbtion=+5` and no immobilisation**, because the column supplies the kind (`MAGIC-EFFECT-015`) and the immobilisation comes from the id. Confirming `MAGIC-EFFECT-015`'s "a duration and no magnitude" for this arm: `L05759`…`L05760` stores `+0x3d` once (`L05761`, mode `duration` from `[L04012]`), `+0x42` four times, `+0x0c` and `+0x0e`, and contains **no store to `+0x40` and no occurrence of the displacement `0x40` at all**. The refusal ends by the ordinary countdown: `R0673` decrements `+0x42` (`L05762`, a decrement by 1) and at zero clears the same bit through `L05763`..`L05764` (the one-bit value `1 << effect+0xc` inverted and applied to the mask at `+0x144`). Before resistance the duration is `ftol(1.025^power × 10 × 16)` ticks — 160 at power 0, 262 at 20, 549 at 50, 1890 at 100 — then multiplied by `(100 − target+0xca)/100` with a floor of one tick (`MAGIC-SING-019` d)

**Confidence.** **High** for the keying (the immediate, the single bit-setting writer and the id stamp are named instructions, byte-asserted at their own addresses; the rival "keyed to an effect kind, mode, magnitude or spell column" is excluded by the *absence* of any such read on a routine read end to end) / **Medium** for the tick figures, which are EXP-0067's re-execution of the arm's arithmetic on the shipped `Data.bin` row rather than a measurement of a running game and move with that row

**Original status.** ● active

**Evidence.** [EXP-0179](../experiments/EXP-0179-effect-action/)

### MAGIC-MASKREAD-081

**(rom.exe) The reader set of `actor+0x144` is nine routines, and `MAGIC-ATTACH-016`'s enumeration names six of them.** Instrument: `EnumRefs disp:144 disp:145 disp:146 disp:147`, whole image, on the repaired function table — **125 / 0 / 7 / 0 hits**, the `disp:144` set being 63 distinct owners with 2 in orphan code. The field is a dword, so `0x145`…`0x147` are the displacements a narrower access could reach it through; the seven `disp:146` hits are word accesses in the code-region, code-region and code-region classes and none of them is the actor. Of the 125, nineteen have an actor base. Writers, all in the effect machinery: `L05765` zeroes it at spawn, `L05675` sets a bit, `L05766` and `L05767`/`L05768` clear one, `L05769` un-applies, `L05770` serializes. Readers: `L05771` the generic `1 << id` tester `R0254`; `L05213` and `L00543` the order machine, whose `this` is the actor because its only live caller passes its own `this` (`L05772`/`L05773`/`L00086`) and is reached through offset `0x18` of the three actor vtables, independently confirmed by a raw dword scan that found `R0037` stored at `L03030`, `L03031` and `L03032` and nowhere else; `L00788` and `L05774` the two AI sites `MAGIC-ATTACH-016` names; `L05214` `R0394`, testing `1 << spell+0x8` built at `L05775`/`L05776`; and `L05777` `R0293`, testing bit 15 as the byte test of 0x80 at `L05215`. **The three the ledger's enumeration omits are `R0016`, `R0394` and `R0293`, and the first of them is the routine that answers what the mask does.** The last is also the shape `INSTRUMENT.md` rule 8 warns about from the other side: a bit test folded into a sub-register makes the mask invisible to any `imm:` sweep — `EnumRefs imm:100000` returns 31 hits over 20 owners and finds the two literal bit-20 tests, while no immediate sweep for `0x8000` would ever have found a byte-wide test of 0x80 in the high byte

**Confidence.** **High** (the enumeration states its instrument and its blind spot, every hit at the field's own width and at the three narrower displacements was read, no hit was dropped for want of a function name, and the base-register identification rests on a caller read at instruction level plus a raw pointer scan rather than on a name) / **Medium** for the writer half: a displacement sweep cannot see a wholesale structure copy, and `R0210` restores the field from a save through `CArchive`

**Original status.** ● active

**Evidence.** [EXP-0179](../experiments/EXP-0179-effect-action/)

### MAGIC-AIBIT-082

**(rom.exe) Two AI decisions read bit 20, neither of them gates an action, and the second is one case of a general no-restack rule.** `R0225` returns a melee target cost — `L00781` (the constant 0xffffff) is its unreachable-target sentinel, so lower is preferred — and adds a flat 127 for a target that carries the bit: `L00788`/`L05778` (a test of the mask `+0x144` against 0x100000, jumping to `L05779` on zero, rel8 `0x0d`) and `L05780` (adding 0x7f), floored at 1 by `L05781`/`L00789`. `R1048` picks a spell for an AI caster by asking the book for ids `0xe`, `0x14`, `0xd` and `1` in that order (`R0017`), each gated on the caster's mana at `+0x9a`, and gives id `0x14` one extra condition the other three do not have: `L05774`/`L05782` (a test of the mask `+0x144` against 0x100000, jumping to `L05783` on non-zero, rel8 `0x05`), so the target must not already carry it. That pairing of `L05784` (the argument 0x14) with a test of `1 << 20` thirty-two bytes later fixes the bit index as the spell id independently of the attach's own shift. The same refusal generalised is `R0394`: `L05775`..`L05785` (the spell id byte `+0x8` turned into a one-bit value, tested against the mask `+0x144` with a jump on non-zero), for whatever spell the loop is holding. So the mask serves the AI as a "has this target already got this spell" index, and the action gate is the one consumer that reads a fixed bit out of it

**Confidence.** **High** (each test, its branch displacement and its arithmetic are named instructions, byte-asserted at their own addresses; the 0x14-argument/0x100000-test pairing is a second, independent fixing of the id-to-bit relation) / **Medium** that lower is better in `R0225`: the sentinel and the `+0x7f` are read, the routine's consumer was not

**Original status.** ● active

**Evidence.** [EXP-0179](../experiments/EXP-0179-effect-action/)

### MAGIC-EFFLOOK-083

**(rom.exe) The effect list at the drawable has one reader, `R0615`, and its complete call-site set is fourteen addresses over six routines, all in the presentation layer.** `R0615(this, kind)` walks the container at `drawable+0x124` -- data `+0x128` (`L05786`), count `+0x12c` read as a **dword** (`R0615`) -- one dword per element, and returns the index of the first element whose `element >> 16` equals the argument (`L05787`..`L05788`: the high 16 bits of a 32-bit entry compared with the argument) or -1 (`L04364`, the constant 0xffffffff). The sites are `L05789` (`R0379`, map draw); `L05790` and `L05791` (`R0509`, the `0x88` and `0x89` message arms); `L05792`, `L05793`, `L05794`, `L05795` (`R0552`); `L05796`, `L05797`, `L04337`, `L05798`, `L05799` (`R0553`); `L05800` (`R1106`); `L05801` (`R0558`, the projectile driver). Eleven pass a literal kind, and the only literals in the image are `0x30` (`stone_curse`) and `0x26` (`invisibility`); the other three take the kind from the wire or from `projectile+0x20`. `R0552`, `R0553` and `R1106` are vtable slots 4, 5 and 6 of the client unit class, read out of `.rdata` at `L05802`/`414`/`418` and `L05803`/`49c`/`4a0`, beside `R0586` at slot 2 (`MAGIC-MARK-059`). `MAGIC-ACTOR-066` names two of these six routines; `R0553` and `R1106` are the two it does not.

**Confidence.** **High** (the call-site set was located twice with instruments that have different blind spots -- `EnumRefs callto:R0615` on the repaired function table, and a raw scan of every executable section for the `E8 rel32` encoding whose recomputed target is `R0615` -- and the two agree address for address: 14 hits, 6 owners, 0 orphan. `EnumRefs callto:` on `R0553` and `R1106` returns only `RDATA-SLOT` rows, which `INSTRUMENT.md` rule 7 says is not an answer, so the slots were read out of the PE by virtual address instead. Blind spot: a call through a computed pointer is invisible to both instruments, so a seventh caller of that form cannot be excluded)

**Original status.** ● active

**Evidence.** [EXP-0182](../experiments/EXP-0182-effect-at-actor/)

### MAGIC-STONEDRAW-084

**(rom.exe) The `stone_curse` arm of the unit draw has two parts: it replaces the frame index with the facing, and it replaces the shade table with a greyscale one.** Both are gates on `R0615(this, 0x30)` in `R0552`, and both carry the same second condition, a compare of the byte at `+0x15a` with 0x2 and a jump on above. **Frame** (`L05737`): after the per-state arm has computed the frame index, `L05804`..`L05805` (read `+0x6c`, subtract 0x8, mask with 0xf) overwrite it with the facing at full 16-way resolution, and above 8 mirrors it (`L05806`..`L05807`: 0x10 minus the facing) with the mirror flag at stack offset +0x10 set to 1 (`L05808`); `drawable+0x6c` is the same field the routine's head reduces to 8 directions at `L05809`..`L05810`. Both values reach the blit at `L05811` and `L05812`. The identical arm is present a second time in `R0553` at `L05813`..`L05814`. **Shade** (`L05815`): the object at `stack+0x14`, selected earlier on `record+0x98` (`PAL-KEY-002`'s `Palette`), is overwritten. When `Palette == 0` it becomes `[[L05816] + 0x40]`, element 16 of the array whose elements 0..15 are the sixteen team tables (`PAL-OWN-007`, `TERR-LIGHT-064`); otherwise `R1107([record+0xac], 0x10, 5, 0)` builds one on the stack (`L05817`..`L05818`), against `(0x10, 2, 1)` on the ordinary paths at `L05819` and `L05820`. Mode 5 is the arm at `L05821`, read from the six-entry jump table at `L05822`, and it writes one grey per level from `(r+g+b) * level * 2 / 3 / levels`. This closes `TERR-LIGHT-064`'s Unknown on what the two mode-5 overrides are for. `MAGIC-ACTOR-066`'s single description of the arm as an animation hold covers the frame gate and not the shade gate.

**Confidence.** **High** for the two gates, their conditions, the frame arithmetic and the shade arguments: every cited instruction was re-read from the raw image bytes at its own address and every cited branch target recomputed from its own displacement, 93 assertions and 18 anchors with 0 mismatches, identically from both preserved roots; the mode table was read out of the PE by virtual address, which refuted the assumption that arm order follows address order. **Medium** for the statement that both shade forms render grey: mode 5's arm is read at instruction level, but element 16's own build (`R0395`) was not read here and rests on `PAL-OWN-007`. `drawable+0x15a`, which gates both parts, is **Unknown**

**Original status.** ● active

**Evidence.** [EXP-0182](../experiments/EXP-0182-effect-at-actor/)

### MAGIC-INVISOWN-085

**(rom.exe) The per-player bit that gates the invisibility sprite is an ownership test: an `invisibility` element hides the unit from every client except its owner's.** At `L05739`..`L05823` the drawable's owner index is `*(*(drawable+0x14)+0x4)` (`PAL-SHADE-012` identifies `drawable+0x14` as a `CPlayer`), the row is `[[session + 0x9b4] + 0x38]`, and `L05741` (a test of bit 0x8 in the byte of the tile word at the cell) decides between the blit at `L05824` through `vt+0x34` and a jump to the routine's epilogue at `L05825`, which destroys the stack shade table and returns without drawing. A unit with no `invisibility` element blits through `vt+0x14` at `L05826`. The row is the 32-entry `CWordArray` at `CPlayer+0x34` that `UNIT-VPLAYER-021` publishes, and `UNIT-VISBIT-044` establishes that bit 3 is set on exactly one entry, the local player's own. The same test appears at `L05827` and at the four further invisibility gates in `R0553` and `R1106` (`L05828`, `L05829`, `L05830`), and outside the spell at `L05831` in the map draw (`MAGIC-ACTOR-066`). `MAGIC-ACTOR-066` records the owning table as unidentified; it was already published in `claims/unit.md` on 2026-08-04, so this is a cross-ledger join and not a new identification.

**Confidence.** **High** for the instruction chain and for the reduction to an ownership test, which follows from `UNIT-VISBIT-044`'s write population rather than from corpus agreement. **Medium** for what the owner sees: the two blit slots are different call sites of the object at `drawable+0x194` and neither implementation was read, so that an invisible unit looks different to its owner rather than identical is inferred from the slot difference alone. The four gates in `R0553` and `R1106` were classified by their kind and by the bit test that follows, not read end to end

**Original status.** ● active

**Evidence.** [EXP-0182](../experiments/EXP-0182-effect-at-actor/)

### MAGIC-089

**(rom.exe) Heal and Drain Life carry an eight-output particle cohort with a constant, tile-scaled vertical step.** Each builder walks the previous mark array first, keeps only its own kind (20 or 30) whose phase is below 7, increments the phase, and copies it before any fresh record. Heal then subtracts `s` from `dy`; Drain adds it, where `s = trunc_toward_zero(1 + 32T/7)` and shipped `T={1,2,3}` gives `s={5,10,14}`. The fourth explicit builder argument, `32T`, supplies this term, not the changing countdown; `R0279` selects x87 truncation before `FISTP`. Thus old phase 6 becomes visible phase 7 and old phase 7 is dropped on the next rebuild. **G2:** the kind ids, phase bound, sign, `32T/7` law and carry-before-spawn order are engine code; `TileSize` and the sheets are data.

**Confidence.** High. The stack positions, kind/phase tests, stores and truncation helper are among `tools/spellvisual`'s 94 PE assertions, 94/94 on the install and both preserved roots, and the independent falsifier reconstructed the argument order and terminal phase.

**Original status.** ✔ promoted

**Evidence.** [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/)

### MAGIC-090

**(rom.exe) Heal and Drain Life append a 3–5-particle elliptical cohort on each rebuild whose unsigned countdown is at least 8.** One shared CRT call gives `N=rand()%3+3`; each particle consumes one further call and uses the same `a=rand()%360` degrees for `dx=trunc(cos(a)*16T)` and `depth=trunc(sin(a)*8T)`. Heal starts `dy=0`, kind 20; Drain starts `dy=-32T`, kind 30; both start phase 0. A countdown opened at 32 therefore spawns 25 cohorts, 75–125 particles total. Each cohort is visible at phases 0–7, eight cohorts overlap in steady state, and 24–40 particles can be live there. The process-wide RNG is `state=state*214013+2531011 mod 2^32`, returning `(state>>16)&0x7fff`, seeded once from `time(0)`; there is no private effect seed. Heal and Drain share cadence, ellipse and phase life, but differ in initial `dy`, carried motion sign and cast-projectile draw arm. **G2:** spawn gate, count, RNG order, angle modulus and multipliers are engine code.

**Confidence.** High. Both builders, the CRT recurrence/seed and the modulo operations are byte-asserted on all three roots; cohort totals are arithmetic over closed bounds, and the independent review reproduced them.

**Original status.** ✔ promoted

**Evidence.** [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/)

**Amended.** By `MAGIC-818`: the clauses "process-wide" and "seeded once from `time(0)`" are withdrawn. The state is one
dword per thread (`MAGIC-279`), and three direct seed sites exist, two with `timeGetTime()` and one with `time(0)`. The spawn gate,
the counts, the recurrence and the multipliers stand.

### MAGIC-091

**(rom.exe) Shield Component A is a sampled midpoint circle transformed into two ordered kind-44 records per source point.** The integer rasteriser starts `x=0,y=r,err=2-2r`, samples the first iteration and thereafter whenever its counter reaches the interval, and emits axis duplicates in order `(+x,+y),(-x,+y),(+x,-y),(-x,-y)` while `y>0`; radius zero emits nothing. A uses `r=16T`, interval 4, `p=countdown%90`, `theta=4p` degrees. For each sampled `(x,y)`, `q=trunc(y*28T/16T)` and `f=abs(4-trunc(abs(y)*5/16T))`, then A1 is `(dx=trunc(x*cos(theta)),dy=-q,depth=11T+trunc(x*sin(theta)),phase=f)` and A2 is `(dx=-trunc(x*sin(theta)),dy=-q,depth=11T+trunc(x*cos(theta)),phase=f)`. Both records use kind 44 and A1 precedes A2. **G2:** the rasteriser, radius, interval, transforms and record order are engine code.

**Confidence.** High for the instructions and formulas: every branch, constant and truncating store is asserted on all three roots and independently reconstructed. The committed Go phase hashes are a transcription, not proof that a host transcendental library rounds identically to x87 at every truncation boundary.

**Original status.** ✔ promoted

**Evidence.** [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/)

### MAGIC-092

**(rom.exe) Shield Component B is a second, independently rasterised pair of circles appended after all Component A records.** For `p=countdown%90`, stored qword `c45` has bits `0x3f96c16c16c16c17` and exact value `6405119470038039/2^58`. CRT startup requests precision `0x10000` under mask `0x30000`, whose translator sets x87 PC bits `0x0200`. A debugger observation after the initializer returns and before `WinMain` reads full control word `0x027f`, PC53 and round-to-nearest, on both lawful roots. A raw scan classifies all 127 FLDCW, FLDENV, FRSTOR, FSAVE/FNSAVE, FNINIT and FXRSTOR candidates. The two valid FSAVE resets each execute one call and then immediately restore the saved environment with FRSTOR before any branch or return; no lasting PC64 writer remains on the normal Shield path. The envelope therefore rounds every arithmetic instruction to 53-bit significand precision: `x1=round53(p*c45)`, `x2=round53(x1-1)`, `x3=abs(x2)`, `x4=round53(x3*float32(28T))`, `E=trunc(x4)`. `__ftol` changes only the rounding-control bits to truncation and restores the saved word. It then computes `F=4-floor(abs(p-45)/9)` and `R=trunc(sin(acos(E/(28T)))*16T)`. Exact-dyadic retention and division by 45 are not interchangeable: the shipped discriminants are `T=3,p=15:E=56`, `p=30:E=27`, and `p=60:E=28`. It rasterises radius `R` at interval `2F`, and for each source `(u,v)` appends B1 `(dx=u,dy=-(E+11T),depth=v,phase=F)` then B2 `(dx=u,dy=E-11T,depth=v,phase=F)`, both kind 44. The raw stack discriminator is explicit: after the interval push, `stack+0x34` aliases the pre-push `16T` argument at `[P+0x30]`, while `E`, stored at pre-push `[P+0x34]`, has moved to `stack+0x38`. At `p=0`, `F=-1` and `R=0`, so no invalid frame is drawn. For every shipped `T={1,2,3}`, this is the only zero-radius phase; at `p=45`, `E=0` and `R=16T`. Every emitted B record uses a frame in 0..4. The builder reads neither RNG nor previous marks. Rebuild precedes countdown decrement, so the low `0xffff` countdown descends modulo 90; recast detach/attach resets the cycle. The older one-circle-plus-envelope account is superseded. **G2:** every formula, append order and the 90-step cycle are engine code; sheet 44 is data. **The former `*E` radius clause, its derived zero-phase sets, exact-division envelope and exact-dyadic envelope are refuted below.**

**Confidence.** High for the instruction formula, stored constant, startup runtime control word on both roots, the 127-candidate raw and recursive all-opcode census, raw stack aliases, stores, state inputs and zero-radius edge. The PC53 model scans all 270 shipped rows: exact-dyadic retention disagrees at `T=3,p=15`, division at `p=30` and `p=60`, round-down at `p=30`, `p=60` and `p=75`, and round-toward-zero at `p=15`, `p=30`, `p=60` and `p=75`. Round-up agrees on the integer outputs, so the runtime control-word observation supplies that discriminator. A direct Shield-entry control-word witness was not obtained. Pixel identity at a transcendental truncation boundary still requires original x87 evaluation rather than the evidence table's Go transcription.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

**Original status.** ● active (corrected after fresh review)

**Evidence.** [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/)

**Amended.** The table ledger carried the status "● active (corrected after fresh review)". `retracted.md` records a correction against this claim. The qualifier follows that record.

### MAGIC-093

**(rom.exe) Meteor Storm owns placement on the simulation side: 32 stages at effect ticks `0,3,...,93`, two ordered bounded-RNG calls per stage, and one stationary projectile per accepted cell.** Each stage takes x then y from `floor(rand()*(5+1)/32768)-2`, so each offset is in `[-2,3]`. A candidate is accepted only for `8 <= x <= mapWidth-9` and `8 <= y <= mapHeight-9`; a rejected edge cell is clamped internally but sends, applies and draws nothing. An accepted stage applies to occupants and sends picture 51 at the cell with lifetime 16. Repeated cells are allowed and create independent projectiles. The client receives a point, not a region, and consumes no placement RNG. **G2:** stage count/cadence, RNG bound/order, interior gate, picture and lifetime are engine code; map extent and picture-51 art are data.

**Confidence.** High. Producer, bounded RNG and sender instructions are asserted at their addresses on three roots; the stage schedule and acceptance chain were independently reconstructed.

**Original status.** ✔ promoted

**Evidence.** [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/)

### MAGIC-ITEMTRAIN-116

**A weapon-borne spell receives no immediate cast award; training comes from later event producers, and cadence follows accepted targets and damage ticks rather than releases.** Item context makes `actor+0x68 != 0`, so the `vt+0x68` half-mana award is skipped. Positive direct damage calls `vt+0x64` once per application; Drain Life uses the positive capped transfer; Slow id 28, Stone Curse and Curse id 27 use `trunc(target.healthMax*0.03)` once per accepted target before attachment; Poison Cloud id 8 calls on every nonzero signed tick while its recorded caster has health `>= 0`; negative caster health clears the pointer. Before the common sink, the damage-award caller requires a victim owner whose `+0x28` is nonzero and refuses when owner `+0x5c` and multiplayer `server+0x0c` are both nonzero. The damage award then becomes `trunc(target.XPvalue*0.5*amount/target.healthMax + 1)`. The common sink first requires recipient `typeID` in `[0x21,0x3f]`, then applies Mind scaling, relation refusal, the per-award level cap and the skill-100 ceiling. Thus transferred low-type Humans train nothing even when every later event gate passes. On the fighter route an ordinary-id rider requires positive physical damage and post-physical health above zero; Fire Ball alone is admitted whenever that conjunction fails, including after a miss or zero damage. The item spell runs before physical experience. That later award separately requires positive physical damage, the saved pre-hit target gate and post-spell health above `-10`, so rider damage can suppress it. The sink has no scaled-zero refusal and preserves signed amounts below its positive cap, so a custom negative-power Poison can heal by subtraction yet reduce slot and aggregate XP without lowering the level. One release can pay zero, one or many awards, and a refresh or Bless/Curse annihilation does not undo a pseudo-damage award already sent. **Prismatic Spray is route-dependent:** a caster item runs the fan during admission and the wrapper suppresses a duplicate; a fighter rider reaches only the refusing wrapper. Harmless buffs other than the three pseudo-damage arms train nothing. A delayed kill is another award with its own victim-owner gates and attribution history (`MAGIC-ITEMKILL-117`, `MAGIC-ATTRGATE-118`). The authored Data.bin corpus is 48 weapon-borne cells per root: 46 Human staffs plus Catapult and Ballista Unit weapons. The live shop is an additional runtime producer: unflagged generated weapons select ids `{1,11,13,14,20}` and store a price-derived random power capped at 100. Plain Unit `vt+0x60/+0x64/+0x68` are stubs, so those siege actors can release a rider but never train. The authored corpus exercises 18 distinct unclamped powers `{1,5,10,15,25,30,34,35,40,50,60,63,65,70,82,90,98,99}`; it is not a bound on generated runtime stock. The selected-inventory Cast command is not a third shipped Weapon route: its UI requires descriptor bits `0x10|0x01`, while a Weapon effect supplies bit 4 but its class descriptor can never supply the MagicItems-only bit 0. A crafted item order could reach the latent server arm, which is a G2 engine/client boundary.

**Confidence.** **High.** The raw-PE probe asserts 201 route, caller-gate, recipient-gate, item-Spell mutation, attribution, persistence, shop-producer and selected-item-control facts on the byte-identical executable; independent reference scans find two item-wrapper callers, three `Spell::Apply` callers, and a raw 42-candidate slot-`0x64` census selects seven actor award sites with none unclassified. The normal 32-bit-address forms are complete and a separate scan finds zero address-size-override candidates. An independent `disp:64` sweep finds 538 instructions / 213 owners image-wide and classifies all 36 actor/effect-module hits; its 12 loads contain no indirect call. `UNIT-OWNER-009` identifies owner `+0x28 == 0` as a human participant; owner `+0x5c` remains unnamed. Per-root data agreement is Medium by itself and supplies the mapping and authored equipment population, not route completeness; the shop table and formula are independently raw-byte asserted.

**Original status.** ● active

**Amended.** The clause "a Weapon effect supplies bit 4" is partially retracted ([`retracted.md`](retracted.md), ITEM-211). The Effect writer sets descriptor bit `0x10` for kind 41, and the Weapon packer `R1033` clears it before returning (`L16548..L16549`), so a Weapon descriptor carries neither `0x10` nor `0x01`. The conclusion that the selected-inventory Cast command is not a shipped Weapon route stands.

**Evidence.** [EXP-0191](../experiments/EXP-0191-itemcast-training/)

### MAGIC-ITEMKILL-117

**Item-spell delayed-kill credit is not an award for release; it consumes the victim's surviving attribution state.** The resolver leaves prior state for a null source or null source definition. A definition-bearing source with no owner clears `victim+0x40`; one with an owner writes itself, then bit-4 actors copy damage kind to `+0x48` while clear-bit actors write zero. Shipped direct-damage PointEffects and nonzero-domain AreaEffects normally replace admitted resolver state with the actual spell id, so an isolated direct spell kill reaches the actual Sphere with actor bit 4 set and current weapon skill with it clear. Point and Area tails both clear `+0x40` when the recorded caster's definition becomes null; a null caster owner retains prior state for Point but clears it for Area. Drain Life constructs neither envelope and writes no fresh attribution. Poison Cloud can seed id 8 during area application, but later continuous ticks do not refresh it. Drain and later Poison deaths can therefore inherit, lose or redirect credit according to prior and intervening combat; non-damaging offensive envelopes can overwrite or clear it too. The death processor calls `vt+0x60` once only when `victim+0x40` remains non-null. Its caller also requires a victim owner and refuses when owner `+0x5c` and multiplayer `server+0x0c` are both nonzero, but unlike damage award it has no owner-`+0x28` test. Low-type credited Humans still receive no award at the sink. `Unit::Serialize` stores `+0x40` as a raw `u32` and `+0x48` as a byte. **G2:** widening ids changes actor and save state; per-source attribution or tick refresh requires additional state. The earlier inference that portable actor identity also requires new state is withdrawn: the world LOAD lifecycle explicitly resolves the raw `+0x40` key through `R1108`, replacing a map hit and clearing a miss (`SAV-908`). The wire primitive is not the whole identity programme.

**Confidence.** **High** for each resolver writer/gate, envelope writer/clear, recipient gate and the two bypasses, all asserted from disjoint raw instructions; `MAGIC-ATTRGATE-118` owns the shape-specific tails. **Medium** for the eventual recipient after Drain, Poison or another intervening effect because runtime history decides it. Raw-pointer validity after load is unobserved.

**Original status.** ● active (amended)

**Evidence.** [EXP-0191](../experiments/EXP-0191-itemcast-training/)

**Amended.** The table ledger carried the status "● active (amended)". `retracted.md` records a correction against this claim. The qualifier follows that record.

### MAGIC-ATTRGATE-118

**PointEffect and AreaEffect attribution are two different post-payload programmes; definition loss clears prior credit, and their null-owner outcomes differ.** A PointEffect enters the tail only when it recorded a caster and `PointEffect+0x41 != 0`; its builder sets `+0x41 = !spell+0x0a`, while cached `spell+0x0a` is one exactly for raw `Defensive == 1`. A now-null caster definition clears `victim+0x40`. Otherwise a non-null owner admits the recorded-caster and actual-id writes; a null owner leaves prior state. An AreaEffect instead excludes Wall of Earth before payload and Light after payload, then requires a nonzero byte from target `vt+0x20` and a recorded caster. A null definition or null owner clears `victim+0x40`; only a surviving owner admits the recorded-caster and actual-id writes. The virtual returns movement-domain byte `actor+0x4a`, not health, and the caller zero-extends it before testing: ordinary domains 1..3 and custom `0xfe` pass, while only zero suppresses the tail. All shipped direct-damage PointEffects are non-Defensive and ordinary shipped AreaEffect targets have nonzero movement domain, so their actual-id overwrite is normally reached. **G2:** changing `Defensive`, delivery shape, zero/nonzero movement domain or caster definition/owner lifetime can change delayed credit without changing damage; those are authored seams, while the gates and clears are engine code.

**Confidence.** **High** for both complete tails, the builder polarity, distinct clear arms and unsigned movement-domain identity, each raw-byte asserted and cross-checked against `DAT-ACT-006` and `TERR-MOVE-055`. **Medium** for shipped reachability of definition or owner loss between envelope build and payload: no such transition was observed at runtime.

**Original status.** ● active

**Evidence.** [EXP-0191](../experiments/EXP-0191-itemcast-training/)

### MAGIC-CADENCE-126

**A cast adds the Spell row's `Complication Level` only when state is `0x0d` or `0x0e` and `actor+0x64` still holds the Spell at recovery; retained order casts do, weapon-diverted caster casts do not.** After loading relax, inclusive `U[0,3]` and any equipped-Humanoid penalty, `L05832`..`L04383` tests the two states and then the pointer before calling the row parameter accessor with index 0 and adding its byte result to `actor+0x6c`. Parameter 0 is title 1 because the parameter array excludes the name column; title 1 is `Complication Level`. An ordinary retained order cast has null item pointer `actor+0x68`, so its Spell survives application and its uninterrupted interval is `charge + relax + U[0,3] + humanoidPenalty + ComplicationLevel + 2 actor ticks`. A weapon diversion enters state `0x0d` with both pointers set, then `L04547`..`L04548` clears them before recovery; its corresponding interval omits `ComplicationLevel`. Physical state 3 also skips the addend. Both shipped roots contain 28 Spell rows with distribution `3:6, 10:11, 20:9, 25:1, 30:1`. This narrows but still refutes the EXP-0067 report's statement that the column is never read on the cast path; that published report is not rewritten

**Confidence.** High for the state/pointer gates, pointer-clear ordering, accessor index and addition (named instructions and raw-byte anchors on both byte-identical executables; the two route outcomes discriminate a state-only rival) / Medium for the dual-root distribution

**Original status.** ● active

**Evidence.** [EXP-0234](../experiments/EXP-0234-action-cadence/)

### MAGIC-CADENCE-127

**Insufficient mana writes no failed-cast recovery; after a completed cast leaves `actor+0x136 = 1`, a retained refusal attempts admission on three actor ticks, skips one, then repeats.** In `R0268`, `L05833`..`L01999` compares cost against current mana and returns zero before the phase-0 arm changes phase, countdown or the stale completion byte. Re-arming progress 2 resets its counter and attempts in that tick; the next two progress ticks increment the counter to 1 and 2, bypass the completion test and attempt again. At 3, `L00094`..`L05834` consumes the still-set completion byte, clears progress and actor state, and no admission occurs; the pending order re-arms on the following tick. If the completion byte was already zero, the progress arm does not clear the state and refusal continues to be attempted each tick. No refusal path writes phase 7 or a countdown. Once admitted, an ordinary order cast uses `MAGIC-CADENCE-126`'s complication addend; a weapon-diverted cast uses its pointer-cleared form. Player and AI ownership does not select another executor after order 8 or 9 is armed

**Confidence.** High (cast admission, pending-order re-arm and progress arm 2 are read whole; their counter, latch and state writes fix both retry patterns, while the alternative failed-cast cooldown would require a phase/countdown writer absent between the compare and return) / Unknown for what every external command writer does if the retained order is replaced during these retries

**Original status.** ● active

**Evidence.** [EXP-0234](../experiments/EXP-0234-action-cadence/)

## Fire Wall and Poison Cloud overlap

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-CLOUDCLOCK-154 | A registered cloud can pulse at new counter zero; first paint, final pulse and cleanup are separate calls. | High | ✔ promoted | [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`) |
| MAGIC-CLOUDOWNER-155 | Same-spell cell ownership does not select a single ticking area or payload. | High | ✔ promoted | [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`) |
| MAGIC-CLOUDVISIT-156 | Fire Wall and Poison Cloud visit occupied cells without a per-target set; their inner routes give different repeat behavior. | High | ✔ promoted | [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`) |
| MAGIC-POISONINPUT-157 | Poison Cloud supplies Token 8 to the general HP body; its parsed counter and scaled magnitude are different fields. | High / Medium | ✔ promoted | [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`) |
| MAGIC-POISONREFRESH-158 | An incoming continuous same-id Poison effect changes only the retained counter, while first attachment copies and applies immediately. | High | ✔ promoted | [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`) |
| MAGIC-POISONPHASE-159 | Continuous refresh can change Poison event phase, and first attachment can be followed by an actor-phase HP event in the same tick. | High / Medium | ✔ promoted | [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`) |
| MAGIC-FIREPOISON-160 | Fire/Poison conflict removes a cell layer and preserves existing target attachments and area clocks in the bounded paths. | High / Medium | ✔ promoted | [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`) |
| MAGIC-AREASOURCE-161 | The retained Poison producer and a target's later area-credit producer can differ. | High / Medium | ✔ promoted | [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`) |
| MAGIC-AREAOVERLAP-162 | The finite Fire/Poison overlap population has reproducible conditional streams, not native acceptance. | Medium / Unknown | ✔ promoted | [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`) |
| MAGIC-CLOUDEND-163 | Cloud layer removal can restore a saved cell's terrain and flags when its record becomes empty. | High | ✔ promoted | [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`) |

### MAGIC-CLOUDCLOCK-154

**A registered cloud can pulse at new counter zero; first paint, final pulse and cleanup are separate calls.** Complete `R0629..L05835` reads `+0x48` first: unset paints and returns. Otherwise old unsigned `+0x4c > 0` guards the decrement, and the new counter's modulo-16 zero branch enters `L05836`, including when the stored word is zero. The next call with old zero invokes cleanup and marks `+0x40`. With unmodified initial `V>0` and registration at relative tick 0, pulse ticks are `(V-1)%16+1`, then every 16 through `V`; count is `ceil(V/16)`, teardown tick `V+1`, inclusive driver calls `V+2`. `V=0` in forced cloud mode paints then tears down without a pulse. These are pulse-branch entries, not admitted target applications. Ring/blast behavior is outside this correction.

**Confidence.** High for this complete local branch and arithmetic. Both executable hashes agree; forced boundary cases 145–160 and ordinary selected states execute the original instructions. Synthetic forced cloud zero does not establish ordinary constructor reachability.

**Original status.** ✔ promoted

**Evidence.** [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`)

### MAGIC-CLOUDOWNER-155

**Same-spell cell ownership does not select a single ticking area or payload.** `R0647` appends areas; original `R0641` visits each remaining list member. Layer add writes the incoming pointer at `cell+0x14+4*index`, overwriting the previous same-spell slot. Query `R1081` returns that slot, and pulse `L05837` tests only nonzero before invoking `R0267` with the ticking area itself. Its own `+0x44` supplies the inner payload. Thus an area can apply where another area owns the layer within its scan square, even outside its own painted pattern. Cleanup `L05838` requires pointer equality; removal clears the slot and does not reinstate a saved prior owner. An older area's clock can continue after a newer owner removes their common cell gate.

**Confidence.** High for the named local list, stores and predicates, with same-spell/shifted/reverse-strength conditional witnesses. Whole-game producer lifetime and arbitrary insertion interleaving remain Unknown; no global overlapping-spell rule follows.

**Original status.** ✔ promoted

**Evidence.** [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`)

### MAGIC-CLOUDVISIT-156

**Fire Wall and Poison Cloud visit occupied cells without a per-target set; their inner routes give different repeat behavior.** In `R0629`, dx is the outer loop and dy the inner, both from `-radius` through `radius`. Every nonzero spell-layer query reads cell occupant `+4` through `R0035` and invokes the same ticking area's `R0267`. Only outer Token id 2 takes the footprint-square division; ids 3 and 8 dispatch inner virtual `+0x3c` unchanged. Fire's DirectDamage route can write HP for each reached cell; Poison's ordinary timed route first attaches then refreshes the same-id effect on later visits. Case 001 has two Fire areas and one occupied cell with 30 HP stores; case 002 aliases a 2×2 target footprint, of which the wall reaches two cells, with 60. This is not a claim that every 2×2 placement receives four hits.

**Confidence.** High for the complete local loops and id-2-only normalization gate. Conditional store counts hold with the fixture's nonterminal stationary target and controlled damage resolver; native HP totals and later target transitions are Unknown.

**Original status.** ✔ promoted

**Evidence.** [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`)

### MAGIC-POISONINPUT-157

**Poison Cloud supplies Token 8 to the general HP body; its parsed counter and scaled magnitude are different fields.** The selected lawful Poison effect text runs through complete parser `R1000`, mode parser `R0857` and integer helper `L05839`, conditionally yielding kind `+0x3c=6`, mode `+0x3d=2`, magnitude `+0x40=-2`, remaining `+0x42=128`. The numeric duration is shifted left four at `L05840`; Poison's builder scales only magnitude at `L05841..L05842`, stamps spell Token id 8 at `L05843`, and does not overwrite that counter. The common area tail copies envelope source `+0x3c` to inner Effect `+0x44` at `L05415`. Original virtual dispatch/copy/tick then reaches ANIM-074's Token-8 HP/notification branch. This identifies a spell producer, not a separate item equip/use producer.

**Confidence.** High for the literal stores and static builder-to-attachment dispatch. Medium for the joined valid-text parse: CString, valid-decimal sscanf and constructor support are explicit substitutes. Both input record hashes and conditional parses agree; malformed text, Stone Curse numeric parsing and a native cast witness remain outside scope.

**Original status.** ✔ promoted

**Evidence.** [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`)

### MAGIC-POISONREFRESH-158

**An incoming continuous same-id Poison effect changes only the retained counter, while first attachment copies and applies immediately.** `R0612` searches by Token `+0x0c`; when absent it calls copy `R1001`, which explicitly copies kind, mode, packed magnitude/counter, id and source `+0x44`, invokes copied effect virtual `+0x40` at `L05844`, then appends at `L05845`. When the id is already present and the incoming continuous bit is set, `L05846` is the only payload write: old `+0x42 = incoming +0x42`. It neither applies immediately in that repeat branch nor changes retained magnitude, source, kind or mode. The target therefore has one timed Poison record, not one per area, producer or cell. A later actor phase can still apply that record in the same world tick (`MAGIC-POISONPHASE-159`).

**Confidence.** High for the complete copy/search/refresh branches and finite same/different-source, equal/unequal-magnitude conditional executions. Only the continuously refreshed Poison record and ordinary target list state are claimed; arbitrary effect combinations and native source destruction remain Unknown.

**Original status.** ✔ promoted

**Evidence.** [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`)

### MAGIC-POISONPHASE-159

**Continuous refresh can change Poison event phase, and first attachment can be followed by an actor-phase HP event in the same tick.** The named world caller `R0193` invokes entity/area driver `R0426` at `L01866`, then actor driver `R0427` at `L01867`. The actor processes attachments before its health/action branch; terminal act `0x10` skips its tick. `R0673` tests old remaining counter modulo 8 before decrement. An attachment/refreshed counter of 128 is therefore eligible in the later actor phase of that same call order. First attachment has already applied once; a continuous repeat itself only refreshed. Staggered area pulses can reset the counter so intervals between actor-phase HP events are not an invariant eight ticks. At unrefreshed count 1, decrement to zero marks removal without another modulo-zero pulse.

**Confidence.** High for the named driver order and local counter branch. Medium for the complete conditional streams: the probe follows this driver path and skips later target health/action/regen processing. No native scheduling census, target death transition or arbitrary other-list population is claimed.

**Original status.** ✔ promoted

**Evidence.** [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`)

### MAGIC-FIREPOISON-160

**Fire/Poison conflict removes a cell layer and preserves existing target attachments and area clocks in the bounded paths.** Complete `R0636` queries the opposing spell layer: Fire Wall removes a present Poison layer; Poison encountering Fire removes its own layer. Both creation orders therefore leave Fire as the cell's admitted spell of this pair. The conflict calls per-cell removal, not removal of the other area list member or revocation of an attached Poison. In case 167 Poison attaches at tick 16, Fire clears its target-cell layer at 21, the attachment runs to expiry 143, and the original Poison area still reaches its own teardown at 241. Same-type overwrite behavior is separately `MAGIC-CLOUDOWNER-155`; other spell conflicts retain MAGIC-MAPLAYER-040's older confidence.

**Confidence.** High for the selected complete local conflict branches and their scope. Medium for the joined stationary-target event streams; native world evolution, other conflicts and arbitrary geometry are not established.

**Original status.** ✔ promoted

**Evidence.** [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`)

### MAGIC-AREASOURCE-161

**The retained Poison producer and a target's later area-credit producer can differ.** Effect copy carries source `+0x44`; continuous refresh does not rewrite it. Separately, after payload application, `R0267`'s established movement-domain/source/owner gates can write area `+0x3c` to target `+0x40` and inner Token id to target `+0x48` at `L05469`/`L05470`. In case 144, B's tick-21 refresh retains magnitude -4 and source A, then target credit reads B/id 8; the later actor HP event still uses A. Token-8 nonzero HP application consults retained `+0x44` before its `vt+0x64` call (`L05847`), independently of those target credit fields. MAGIC-ITEMTRAIN-116, MAGIC-ITEMKILL-117 and MAGIC-ATTRGATE-118 remain the authority for their later gates.

**Confidence.** High for the original copy/refresh/credit stores and conditioned source distinction. Medium for the joined event history; positive-health valid producers and admitted owner/domain gates are fixture conditions, and training sinks are substituted. Eventual native kill credit, awards and destroyed-source lifetime remain Unknown.

**Original status.** ✔ promoted

**Evidence.** [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`)

### MAGIC-AREAOVERLAP-162

**The finite Fire/Poison overlap population has reproducible conditional streams, not native acceptance.** EXP-0332 retains 178 lifecycle cases plus one parser vector per locale, over exactly 32 complete lifecycle bodies and 16 immediate helpers. Both locale streams agree. It distinguishes independent area clocks, latest cell ownership, cell visits, first attachment, continuous refresh, phase reset, cross-spell suppression and separate expiry under the recorded inputs. The probe admits only listed original instructions or explicit environment substitutes; complete body listings and executed-address coverage are separate. Map records, target/source state, object construction and some library calls are synthetic; Fire RNG/resolver, notifications and training are substituted, and target health/action/regen after the attachment loop is skipped. Powers are 0 and 30: zero is a disclosed deviation from the preregistered positive-power population.

**Confidence.** Medium for the finite joined conditional result. Unknown for an observed native event stream, all legal power/placement populations, native RNG totals, terminal transitions, producer destruction and broader scheduling. A native witness requires a proven isolated write boundary and was not performed.

**Original status.** ✔ promoted

**Evidence.** [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`)

### MAGIC-CLOUDEND-163

**Cloud layer removal can restore a saved cell's terrain and flags when its record becomes empty.** In the complete `R1078..L05848`, pointer equality at `L05838` gates slot clearing, layer recount and recomputation. The empty-record test examines occupants `+4/+8/+0xc/+0x10`, layer count `+2` as well as the byte `+0x2c` at `L05849..L05850`. On the empty branch, `L05851` writes the saved payload byte to `map+key`, and `L05852` writes the saved flag byte to `map+key+0x10000`; later code preserves the existing fire-plane bit and unlinks the record. The old MAGIC-AREAEND-041 universal no-terrain-write wording omitted this helper tail. Clearing a last cell layer does not restore an older area pointer or revoke the target's separate Poison attachment.

**Confidence.** High for the complete local identity/empty-record predicates and named restoration stores. The occupied conditional fixtures deliberately retain their records, so empty-record deletion and its allocator/free helper effects are static-only, with native consequences unobserved.

**Original status.** ✔ promoted

**Evidence.** [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) (`evidence/`, `RESULT.md`)

## Fire Wall and Poison Cloud overlap (continued)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-DELIVERY-170 | A simulation SpellTransport delivers by a saved signed countdown, not by the visible projectile reaching a collision point. | High | ● active | [EXP-0362](../experiments/EXP-0362-cast-delivery/) |
| MAGIC-CASTCLOCK-171 | Cast admission, prepared simulation effects and client flight use different clocks. | High / Medium | ● active (amended) | [EXP-0362](../experiments/EXP-0362-cast-delivery/) |
| MAGIC-TELEPORT-174 | A destination veto can keep Teleport in place after mana payment and cast presentation. | High / Medium | ● active (amended) | [EXP-0363](../experiments/EXP-0363-blocked-teleport/) |

### MAGIC-DELIVERY-170

**A simulation SpellTransport delivers by a saved signed countdown, not by the visible projectile reaching a collision point.** ConstructorR0633 stores distance/speed into word+4c; Apply's delivery2 arm wraps its prepared payload and enqueues the transport. TickR0634 subtracts1, hands child+44 or alternate+48 to the effect collection when signed remaining<=0, clears both references and sets retirement+40. Its complete43-instruction body never moves Position or calls the client projectile. The PointEffect consumer separately calls nested effect virtual+3c on an admitted target. Both installed28-row spell tables assign delivery2 to IDs1,2,13,14 and delivery1 to the other24.

**Confidence.** High for the named instruction/data contract and 24 conditional paired serializer/load/tick cases; native scheduler ordering and moving/dead target outcomes Unknown

**Original status.** ● active

**Evidence.** [EXP-0362](../experiments/EXP-0362-cast-delivery/)

### MAGIC-CASTCLOCK-171

**Cast admission, prepared simulation effects and client flight use different clocks.** R0268 spends mana and sendsR0617/R0618's animation packet; its distance/speed or fixed5 value is a message field. Actor phase5 later reachesR0002/R0003 after charge. Apply independently builds a transport with distance/speed and overrides IDs13/14 to 10 atL03086. ID14 selects/applies each victim during admission atL03027, and the later unit-target wrapper excludes that ID to avoid duplication. MAGIC-CAST-003's queued-apply description and MAGIC-SING-019's universal no-queue shorthand were too broad; MAGIC-CASTTICK-030's call timing is payload preparation, not universal HP-change timing. Client MAGIC-CASTSPAWN-033 remains a separate presentation object.

**Confidence.** High for bounded call/operand ordering, table selection and transport consumer; Medium for end-to-end original cast timing without native process observation

**Original status.** ● active

**Evidence.** [EXP-0362](../experiments/EXP-0362-cast-delivery/)

**Amended.** For Teleport, an actor in phase 5 reaches the application at the charge tick: MAGIC-TELEPORT-370 reads the sub-phase machine and SAV-1256 stores the relocation at 10664, eight actor ticks after the admitting tick 10656, in one EN series of one cast. That is a one-cast, stored-value observation of the same tick; the grades above are unchanged, and end-to-end timing for other spells stays Medium.

### MAGIC-TELEPORT-174

**A destination veto can leave an admitted teleport in place after mana was spent and cast presentation was produced.** Mage book-cost subtractionL05055/L05057 precedes application. Teleport armL05853 callsR1055 and ignores its return before issuing the0x20 update atL05854. Relocation intersects map plane+20000 with mover+5 over the actor footprint; a matching bit atL05855 or the laterR0048 refusal returns before Position storesL05856/L05857. Neither early path refunds mana; value1 is also returned on this veto. The coordinate cast packet has picture60 for ID26 and the distinct client path owns its two sprites (MAGIC-CASTSPAWN-033). Fourteen paired original-fragment cases distinguish passable/masked/unmasked/placement-refused and mana59/60/100 with synthetic cost60; branch inversion changes the blocked result.

**Confidence.** High for named conditional instruction ordering and mutations; Medium for whole-game inference from separated fragments and explicit service stubs; native selected-tile/pixel acceptance Unknown

**Original status.** ● active

**Evidence.** [EXP-0363](../experiments/EXP-0363-blocked-teleport/)

**Amended.** MAGIC-TELEPORT-356 reads the complete relocation and separates pre-store mask veto from a release/entry failure that still stores Position. MAGIC-TELEPORT-360 retains the Unknown player-click exploration and fog boundary. Existing payment and unconditional-update clauses stand.

**Amended.** MENU-CAST-153 and TERR-CLICK-262 narrow the click/cursor Unknown to the compiled aggregate gate and its cursor fallback. MAGIC-TELEPORT-365/366 add bounded sender, setter and executor evidence. Native delivery, presentation and complete refusal effects remain Unknown; the payment and later destination-veto clauses stand.

## Fire Wall and Poison Cloud overlap (continued)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-TARGETID-182 | PointEffect::Tick's attribution tail (`R0266`) reads its own `+44` (target) six times across its branches; two of those reads feed an unconditional dereference with no null check anywhere between function entry and the dereferencing ... | High | ● active | [EXP-0371](../experiments/EXP-0371-saved-effect-identity/) |
| MAGIC-TICKGATE-183 | Within the graph this experiment traced, cast-time construction is the only target-specific gate on the population PointEffect::Tick reaches; a separate, target-blind exclusion also exists, and one caller of the registrar ... | High | ● active (partially retracted) | [EXP-0371](../experiments/EXP-0371-saved-effect-identity/); [EXP-0388](../experiments/EXP-0388-effect-construction/EXP-0388.md) |
| MAGIC-SIBLINGREF-184 | AreaEffect's own `+44` and SpellTransport's own `+44`/`+48` are read by different functions than PointEffect's raw target dword, through the standard typed-reference mechanism rather than a raw identity dword — but the guard contrast ... | High / Medium | ● active | [EXP-0371](../experiments/EXP-0371-saved-effect-identity/) |
| MAGIC-187 | `R0641` walks a container whose `+0x4`/`+0x8` hold head/tail node pointers and whose nodes hold next/payload at `+0x0`/`+0x8`, through the standard GetHeadPosition/GetNext idiom that advances the walk's position before it reads ... | High / Medium / Unknown | ● active (amended) | [EXP-0374](../experiments/EXP-0374-ticked-effect-population/) |
| MAGIC-188 | `R0641` reads exactly two fields on a member before dispatching Tick — `member+0x3c` and the member's own vtable pointer at `member+0x00`, which the dispatch itself loads — plus, conditionally, `(*(member+0x3c))+0x14`, a field ... | High | ● active | [EXP-0374](../experiments/EXP-0374-ticked-effect-population/) |
| MAGIC-189 | `R0641`'s own body writes exactly one field on any member object — `member+0x3c = 0`, conditionally — and no other instruction in its complete 50-instruction body (`R0641`-`L05858`, 148 contiguous bytes) touches member ... | High | ● active | [EXP-0374](../experiments/EXP-0374-ticked-effect-population/) |
| MAGIC-190 | `R0641`'s own body never reads or writes a member's `+0x44` anywhere, and gates nothing on it; a member whose `+0x44` is null — including one left null by `SAV-1010`'s load-time identity-map miss — is not filtered, skipped, or ... | High | ● active | [EXP-0374](../experiments/EXP-0374-ticked-effect-population/) |
| MAGIC-197 | `R0634` (SpellTransport's own Tick) computes the identical shared-list container operand at both of its own registrar calls that `R0003` computes at both of its own — closing `MAGIC-187`'s own left-open Unknown — and ... | High | ● active | [EXP-0378](../experiments/EXP-0378-transport-scheduling/) |
| MAGIC-202 | After a ROM1 archive LOAD resolves a `SpellEffect`-lineage record, the archive's own load arm inserts it into a container by the identical generic primitive, and the identical operand-computation formula, `MAGIC-187`/`MAGIC-197`'s own ... | High / Medium / Unknown | ● active | [EXP-0380](../experiments/EXP-0380-transport-rebind/EXP-0380.md), `evidence/container-serialize-R1109-body.txt`, `evidence/wrapper-R1122-body.txt`, `evidence/document-loader-body.txt`, `evidence/container-serialize-call-sites.txt`, `evidence/store-load-split.txt`, `evidence/manager-lazy-alloc-and-call-window.txt`, `evidence/postload-dispatch-R1126-body.txt`, `evidence/owner-R1125-reachability.txt`, `evidence/readobject-wrapper-R1124-body.txt`; MAGIC-187, MAGIC-197, MAGIC-TICKGATE-183, SAV-DOC-053, SAV-774, SAV-1030, SAV-TOKENLOAD-093, SAV-TOKENLOAD-094 |
| MAGIC-209 | The STORE arm of `R1109` (the same container-level `Serialize` `MAGIC-202` already reads on its LOAD side) writes a `u32` element count and then calls the identical generic write wrapper (`R1110`) once per element, with no ... | High / Medium / Unknown | ● active | [EXP-0381](../experiments/EXP-0381-transport-store/EXP-0381.md), `evidence/container-serialize-R1109-body.txt`, `evidence/store-head-R1117-body.txt`, `evidence/store-getcount-R1127-body.txt`, `evidence/store-getnext-R1128-body.txt`, `evidence/store-writeu32-R0685-body.txt`, `evidence/writeobject-wrapper-R1110-body.txt`, `evidence/unresolved.json`, `evidence/program-digest.tsv`; MAGIC-187, MAGIC-202, SAV-982, SAV-PLAYER-028, SAV-1042, SAV-1047 |
| MAGIC-213 | `PointEffect`'s own real destructor deletes exactly one field, `+0x48`; `AreaEffect`'s own real destructor deletes exactly one field, `+0x44`; each is the class's own "inner Effect" payload, never the sibling offset the other class ... | High | ● active | [EXP-0382](../experiments/EXP-0382-shared-effect-owner/EXP-0382.md), `evidence/pointeffect-realdtor-L05905-body.txt`, `evidence/areaeffect-scalardtor-L05956-body.txt`, `evidence/areaeffect-realdtor-L05962-body.txt`, `evidence/spelleffect-realdtor-L05960-body.txt`, `evidence/furtherbase-realdtor-R1130-body.txt`, `evidence/vtable-slots.json`, `evidence/unresolved.json`, `evidence/program-digest.tsv`; MAGIC-187, MAGIC-197, SAV-CLASSSER-174, SAV-CLASSSER-175, MAGIC-SIBLINGREF-184 |
| MAGIC-214 | `SpellTransport`'s own real destructor treats `+0x44` and `+0x48` as two independent owning pointers, each conditionally deleted through the pointee's own vtable `+0x04` slot and then cleared, in the identical single-field pattern ... | High / Medium | ● active | [EXP-0382](../experiments/EXP-0382-shared-effect-owner/EXP-0382.md), `evidence/spelltransport-realdtor-R1062-body.txt`, `evidence/spelltransport-tick-R0634-body.txt`, `evidence/spelltransport-ctor-R0633-body.txt`, `evidence/registrar-wrapper-R1113-body.txt`, `evidence/unresolved.json`, `evidence/program-digest.tsv`; MAGIC-213, MAGIC-197, MAGIC-TICKGATE-183, MAGIC-215, SAV-CASTCONT-1006, SAV-CLASSSER-175, SAV-1042 |
| MAGIC-215 | `SpellTransport`'s own constructor is the only construction site this experiment locates, and it never stores its own object argument at `frame+8` into more than one owning field: `+0x44` is written unconditionally from the argument ... | High / Medium | ● active | [EXP-0382](../experiments/EXP-0382-shared-effect-owner/EXP-0382.md), `evidence/spelltransport-ctor-R0633-body.txt`, `evidence/spelltransport-tick-R0634-body.txt`, `evidence/registrar-wrapper-R1113-body.txt`, `evidence/call-site-census.json`, `evidence/unresolved.json`; MAGIC-TICKGATE-183, MAGIC-197, MAGIC-187, MAGIC-214 |
| MAGIC-216 | The two primitives `MAGIC-187` left unread inside the removal path do exactly what that row inferred from their call shape: `R1111` locates a node by its own payload pointer without touching the payload, and `R1112` unlinks ... | High / Medium | ● active | [EXP-0382](../experiments/EXP-0382-shared-effect-owner/EXP-0382.md), `evidence/removal-findnode-R1111-body.txt`, `evidence/removal-unlinknode-R1112-body.txt`, `evidence/removal-bulk-clear-R1131-body.txt`, `evidence/removal-wrapper-R1118-body.txt`, `evidence/removal-unlink-dispatch-R1119-body.txt`, `evidence/call-site-census.json`, `evidence/unresolved.json`; MAGIC-187, MAGIC-189 |
| MAGIC-217 | `PointEffect`'s and `AreaEffect`'s own per-tick attribution tails dereference the recorded caster's own pointee exactly three times each, in the identical order: first, through the "definition" test callee `R0416`, with no ... | High / Medium | ● active | [EXP-0383](../experiments/EXP-0383-effect-token-reference/EXP-0383.md), `evidence/pointeffect-tick-attribution-R0266-body.txt`, `evidence/areaeffect-tick-attribution-R0267-body.txt`, `evidence/caster-definition-test-R0416-body.txt`, `evidence/unresolved.json`, `evidence/program-digest.tsv`; SAV-1011, MAGIC-ATTRGATE-118, MAGIC-TARGETID-182, MAGIC-188, MAGIC-189, MAGIC-AREATICK-036, SAV-1056 |

### MAGIC-TARGETID-182

**PointEffect::Tick's attribution tail (`R0266`) reads its own `+44` (target) six times across its branches; two of those reads feed an unconditional dereference with no null check anywhere between function entry and the dereferencing instruction.** Tick (vtable slot `+0x18`, `R1065`) is a bare one-instruction thunk that always calls `R0266(this)`; inside it, after an unrelated cleanup of the attached Effect payload's own source field (that Effect object's own `+44` at `this+0x48`, a different field on a different object — the mechanism `formats/magic/application.md`'s "Effect ownership and credit" section already documents), the raw sequence `L05859..645` loads `this+44` and dereferences it (the load of the target's vtable pointer through that field at `L05860`) to fetch the target's vtable before calling `+0x2c`, with no comparison or test of `this+44` anywhere before that load — unguarded site 1. Its return value gates the rest of the function: nonzero falls to `L05861`, where `this+44` is reloaded into a stack local (`L05862`) and that local is null-checked (`L05863`) and its own `+0x14` checked (`L05864`) before any further use — a guarded read, not a third unguarded site. Zero instead branches to `L05865`, where `this+44` is read and dereferenced a second time, again unconditionally (`L05866..722`, the load of the vtable pointer through that field), to invoke vtable `+0x34` — unguarded site 2, reached only on this path, not the entry path. That call's own return value gates a final read: nonzero reaches `L05867`, where `this+44` is read once more and passed, unchecked, as an argument to the Effect payload's own `+0x3c` virtual call (`L05868`) — read but never itself compared to zero on this path.

**Confidence.** High for the complete instruction sequence and the presence/absence of a comparison or test on `this+44` at each read, cross-checked against the Tick thunk's own body (`evidence/ranges.txt:271-387`). Whether the game ever reaches either unguarded site (`L05860`, always; `L05869`, when the first virtual call returns zero) with `this+44` null — i.e. whether a load-time identity-map miss (`SAV-1010`) on an in-flight PointEffect is reachable in any admitted native save/load population — is Unknown; that would fault at whichever site is reached, a falsifiable, unrun prediction naming two possible fault addresses, not one.

**Original status.** ● active

**Evidence.** [EXP-0371](../experiments/EXP-0371-saved-effect-identity/)

### MAGIC-TICKGATE-183

**Within the graph this experiment traced, cast-time construction is the only target-specific gate on the population PointEffect::Tick reaches; a separate, target-blind exclusion also exists, and one caller of the registrar (`R0641`) was not read.** Live constructor `R1046` stores its target argument into `this+44` unconditionally (`L05870`) and immediately dereferences it (`L05871..5e0`, reading target `+0x10` to copy its Position into the effect Position through `L05872`; the former target-registration gloss is retracted by SAV-1068) with no null check of its own; the target-typing this depends on is `MAGIC-SHAPE-008`'s, not independently re-derived here. The documented guarantee that a cast-time PointEffect always has a target is enforced earlier, at attachment (`formats/magic/application.md`'s "REQUIRES a target unit" / dropped-construction rule), not inside this constructor. `MAGIC-AREATICK-036` already reads that AreaEffect "is added to that list at `L05395` and `L03053`"; the intervening bytes (`L05873..L05874`) show `L05395` is fed by one local variable that both the PointEffect branch (`R1046`'s return copied to it at `L05875..L05876`) and the AreaEffect branch (`R0652`'s return copied the same way at `L03047..L13149`) write identically, so `L05395`'s call of R1113 is the same registration call for either constructed object, taken when `getParam(row,5)==1` (`L05877`). When the value is 2 instead, the object instead becomes the `+0x44` child of a new SpellTransport (`+0x48` remains zero on this constructor path, MAGIC-215) (`R0633` at `L03052`), and the transport itself is what reaches `L03053`'s call of R1113, matching `MAGIC-DELIVERY-170`'s later hand-off through the same transport Tick. When the value is neither 1 nor 2, `L05878` jumps straight to the function's epilogue (`L05879`): no transport construction and no registration occur in that suffix. The PointEffect/AreaEffect was already constructed before delivery selection; the former no-construction clause is retracted by MAGIC-225. This is a registration exclusion gated on the delivery-system field, not on the target. `R0647`, the append `R1113` calls, is a generic doubly-linked insert with no field access on the object being appended. `MAGIC-AREATICK-036` names `R0641` as a walker of the same shared list; this experiment did not disassemble it, so whether it applies any further filter before invoking a member's Tick is Unknown. So within the traced graph, the only target-specific exclusion is the one-time cast-time attachment gate; a PointEffect that later has its own `+44` rewritten to null by a load-time identity-map miss (`SAV-1010`) re-enters the same, otherwise target-unfiltered Tick population, whether it was originally admitted directly or by way of a SpellTransport.

**Confidence.** High for the constructor's own unconditional store/dereference, the shared-local-variable proof that PointEffect and AreaEffect reach the identical `R1113` call, the delivery-field exclusion at `L05878`, and the registrar's generic, field-blind append — each read as complete bodies. That the attachment gate is the only target-specific exclusion is bounded to the functions this experiment read; `R0641` in particular was not traced and could filter further. Reachability of the null-miss case itself is the same Unknown as `MAGIC-TARGETID-182`.

**Original status.** ● partially retracted (Position/admission wording; target gate retained)

**Evidence.** [EXP-0371](../experiments/EXP-0371-saved-effect-identity/); [EXP-0388](../experiments/EXP-0388-effect-construction/EXP-0388.md)

**Amended.** The table ledger carried the status "● partially retracted (Position/admission wording; target gate retained)". `retracted.md` records a correction against this claim.

### MAGIC-SIBLINGREF-184

**AreaEffect's own `+44` and SpellTransport's own `+44`/`+48` are read by different functions than PointEffect's raw target dword, through the standard typed-reference mechanism rather than a raw identity dword — but the guard contrast with PointEffect is narrower than a single function, and at least one further unguarded AreaEffect reader exists.** `MAGIC-AREAAPPLY-038` already reads AreaEffect's shared per-target tail `R0267` (called from AreaEffect's own Tick `R0629` and from `R0639`/`R0630` — 7 call sites, 3 owners) returning on a null caller-supplied target parameter at `L05410`. Inside that function, `this+0xc==2` (`L05880..3c1`) diverts to a path (`L05419`) that reads `this+44` but only passes it, unchecked, as a raw argument to `R1068` (no dereference of it in that arm); the ordinary `this+0xc!=2` fall-through (`L05412`) is where `this+44` is read twice and dereferenced unconditionally (`L05881`, the vtable-pointer load) to invoke the Effect payload's own virtual `+0x3c(target)` — an unguarded read, not a guarded one, contrary to this row's own earlier framing of the branch. That field is `SAV-CLASSSER-175`'s typed `ar<<*(+0x44)` object reference, resolved by the ordinary archive-reference loader on LOAD, not by `R1108`'s raw-dword map lookup — the fact this row adds is that connection between the serialization-side typing (`SAV-CLASSSER-174`/`-175`) and the consumer-side reader `MAGIC-AREAAPPLY-038` already named, not a guard-strength contrast with `MAGIC-TARGETID-182`. A separate AreaEffect vtable method, `R1114` (vtable `L05352` slot `+0x38`), also dereferences `this+44` unconditionally, with no null check anywhere in its own body (`L05882..371`); this experiment did not run a caller census on it, so whether it is ever reached is Unknown. SpellTransport's own `+44`/`+48` (`SAV-CASTCONT-1006`) are typed nested SpellEffect/AreaEffect references; besides its own Tick (`R0634`), which hands the non-null one to the same registrar (`R1113`) that `MAGIC-TICKGATE-183` shows a directly cast PointEffect or AreaEffect also reaches, `SAV-CASTCONT-1006`'s own "child repair" language already documents a post-load hook (`R1115`) touching the same fields; AreaEffect has an analogous post-load hook, `R1116`. No image-wide reader census was run for either sibling's own `+44`/`+48`; "read only by its own Tick" is retracted as overstated. One registrar and one Tick population reach all three siblings, but three different readers and two different persistence mechanisms serve their own `+44`.

**Confidence.** High for the reader-identity and mechanism contrast (typed archive reference vs. raw identity dword), built on already-published `MAGIC-AREAAPPLY-038`/`SAV-CLASSSER-175` plus this experiment's own `MAGIC-TARGETID-182`/`MAGIC-TICKGATE-183`, with the connecting fact (registrar/mechanism identity across all three) newly read here. Medium, not High, for any guard-strength contrast between the siblings: AreaEffect's own dereference at `L05881` is itself unguarded, and `R1114` is a second, uncensused unguarded reader. Whether AreaEffect's or SpellTransport's own typed-reference resolution can itself produce an unrepaired dangling or null reference under any admitted LOAD population is Unknown; this experiment traced consumer identity and mechanism, not that loader's own failure modes or a complete reader population.

**Original status.** ● active

**Evidence.** [EXP-0371](../experiments/EXP-0371-saved-effect-identity/)

### MAGIC-187

**`R0641` walks a container whose `+0x4`/`+0x8` hold head/tail node pointers and whose nodes hold next/payload at `+0x0`/`+0x8`, through the standard GetHeadPosition/GetNext idiom that advances the walk's position before it reads the member being processed; it removes a member from inside its body, by unlink-then-destroy, never later.** New here are the container and node layout, the advance-before-return idiom, the removal call chain and its `+0x04` slot identification, and the two-owner registrar census. Three of the facts this row restates are published: `MAGIC-AREATICK-036` carries the tick chain into this function by its instruction addresses (`L01866`, `L03066`), names `L05395`/`L03053` as the two sites that add an effect to the list, and places the removal at `L05392` inside this body gated on `member+0x40`; `MAGIC-AREAEND-041` publishes that same in-body reap together with the three Tick-callee end sites (`L05449`, `L03056`, `L05358`) that set `+0x40`. `R0647` (the append `MAGIC-TICKGATE-183` reads as "a generic doubly-linked insert with no field access on the object being appended") writes the layout: container `+0x8` (tail) `!=0` links `oldTail->+0x0 = newNode` (`L05883`) or, on an empty list, sets container `+0x4` (head) `= newNode` (`L05884`); either way container `+0x8 = newNode` (`L05885`) and `newNode->+0x8 = payload` (`L05886`); the allocator `R0651` independently confirms the same two node fields, initializing the carved node's `+0x0` to `0` and `+0x4` to the old tail (`L05887`/`L05888`), a field this walk never reads. `R0648` ("begin", called at `L05889`) stores the container into the local iterator's slot `0` and, via `R1117` (`return *(x+4)`), the head node into slot `4`; `R0650` (the shared core both `R0648` and `R0649`/"GetNext", called at `L05890`, delegate to) reads `*posRef` as the current node, writes `*posRef = curNode->+0x0` (advances to next) **before** reading and returning `curNode->+0x8` (payload) — the walk's live position has moved past a node before that node's loop-body processing (Tick, possible removal) runs, and the local iterator object is never passed into the removal call chain (only the container and the payload pointer are, at `R1118`) — no aliasing path exists for this function's same-pass removal, which always targets the member it is currently processing (`frame−0x4`), to corrupt the walk, independent of what the unread primitives below do internally. Removal of some *other* member during the same pass, for instance by Tick's callee (whose body is out of scope here), is **not** covered by that negative: the iterator's live position is the next node, and nothing read here excludes that node being the one removed. Removal happens at `L05392`, inside this function's body, calling `R1118(container, member)` on the identical pointer the walk uses: `L05891`/`L05892` recomputes `this+0x4`, the same value `L05893`/`L05894` computed and `L05895` pushed into `R0648`. `R1118` stores its incoming `this` at `frame−0xc` (`L05896`), loads exactly that back (`L05897`) and hands it to `R1119` (`L05898`), so the walk, the wrapper and the unlink routine all hold one and the same container pointer. `R1119` pushes `0` and the member pointer and calls `R1111` with that `this` (`L05899`), then, only when the result is non-null, pushes the result and calls `R1112` with the same `this` (`L05900`); **both callee bodies are unread, so that this pair unlinks the node is inference from the call shape — a lookup whose non-null result is handed to a second call on the same container — not a read fact.** `R1118` then unconditionally dispatches `member`'s vtable `+0x04` slot with argument `1` (the argument 1 supplied at `L05901`, the virtual call of slot `+4` at `L05902`), the scalar-deleting-destructor convention. For PointEffect specifically this is confirmed, not inferred: `EnumRefs callto:R1120` returns 1 hit / 0 owners, the sole reference the `.rdata` slot at `L05903`, which is `L05356+0x4` — PointEffect's vtable, established by `SAV-1010`'s citation of that same vtable's `+0x24` slot (`L05904`) and `MAGIC-TARGETID-182`'s of its `+0x18` slot (`R1065`) — and `R1120`'s body matches the exact shape (a call of L05905 for the real destructor, a mask of the incoming argument with 0x1, a conditional call of R1121) that `TRIG-TAKEITEM-038` independently found for four unrelated item vtables, both naming the identical operator-delete target `R1121` — the only row any ledger returns for that address. Entry: `R1113` (the registrar) has exactly 2 owner functions image-wide (`EnumRefs callto:R1113`: 4 hits / 2 owners); this experiment traced one, `R0003`, at both its call sites (`L05395`, `L03053`) and found its container operand computed as `*(*(X+0x14)+0x4)+4` with `X = *(L00285)` — and found the walk's operand, reached through `R0193(this=S) -> R0426(*(S+0x14)) -> R0641(*(*(S+0x14)+0x4))`, is the identical formula applied to `X = S` (`R0193`'s `this`). The second registrar owner, `R0634`, is not a fresh unknown: `MAGIC-SIBLINGREF-184` names it as SpellTransport's Tick, "which hands the non-null one to the same registrar (`R1113`) that `MAGIC-TICKGATE-183` shows a directly cast PointEffect or AreaEffect also reaches," and `MAGIC-DELIVERY-170` independently describes the same address's body handing a child off "to the effect collection" on delivery completion — this experiment did not re-derive `R0634`'s operand-computation instructions (a search over `claims/*.md` for `R0634`, `L03083`, `L03084` — `evidence/claim-search.txt` — surfaces these two rows and no operand-level detail), so whether its container operand matches the identical offset formula found for `R0003` remains unconfirmed for this owner specifically.

**Confidence.** High for the container/node layout (four independent writers/readers agree: insert, allocator, begin, GetNext), the advance-before-return idiom, the removal call chain's instructions through `R1118` and `R1119`, and the PointEffect-specific `+0x04` dispatch, each read as complete bodies, the last cross-corroborated by `TRIG-TAKEITEM-038`'s identical-pattern finding for four unrelated item vtables. That the two unread primitives `R1119` calls unlink the node is inference from the call shape, marked as inference in the row and on the canonical page, not part of this High. Medium for treating the registration and the walk as the same list at runtime: the two chains compute an identical offset formula, but this experiment read no caller of `R0193` and ran no `callto:` census on it, so it did not re-derive that function's `this`. Searching the pinned pre-publication ledgers for `R0193`, `R0426` and `L00285` returns four active rows that do bear on the identity: `UNIT-GATE-012` names `[L00285]` the server singleton; `SESS-TICK-004` places the `server+0x04` sub-tick increment at the head of `R0193`; `SESS-TICK-006` names `R0426(server+0x14)` — the exact hop traced here — as that function's per-sub-tick work; and `SAV-657` publishes `[L00285]+0x14` as the constructor-written literal `L05906` (`L05907`), which would make both formulas resolve through one fixed static object. Those four leave little room for the alternative that `R0193`'s `this` and `*(L00285)` are two distinct, same-shaped objects, but they are other experiments' evidence cited here, not this experiment's discrimination — hence Medium. Unknown: the internal unlink mechanics inside `R1111`/`R1112` (unread bodies); whether `R0634` (named by `MAGIC-SIBLINGREF-184`/`MAGIC-DELIVERY-170` as SpellTransport's Tick, feeding the same-named registrar) computes the identical offset formula this experiment found for `R0003`, which was not re-derived here.

**Evidence.** [EXP-0374](../experiments/EXP-0374-ticked-effect-population/)

**Amended.** By `AI-922`.

### MAGIC-188

**`R0641` reads exactly two fields on a member before dispatching Tick — `member+0x3c` and the member's own vtable pointer at `member+0x00`, which the dispatch itself loads — plus, conditionally, `(*(member+0x3c))+0x14`, a field on whatever object `+0x3c` points at rather than on the member; neither of the two branches those `+0x3c`-derived reads control skips the Tick call; every member the walk reaches is Tick-dispatched unconditionally, so this function applies no filter beyond `MAGIC-TICKGATE-183`'s already-named cast-time attachment gate.** `L05908`/`L05909` (the field `+0x3c` compared with zero, jumping to `L05391` on zero) and, on the non-null arm, `L05910`/`L05911` (the field `+0x14` of the pointed-to object compared with zero, jumping to `L05391` on non-zero) are the walk's only two conditional branches between a member's arrival at the top of the loop body and the Tick dispatch; both targets, and the straight-through path when neither branch is taken, converge at the identical instruction, `L05391`, which reloads the member pointer from its frame local; the vtable load is the next instruction, `L05912`, `L05913` sets the `this` argument between it and the dispatch, and the dispatch is `L03082`, the virtual call of the slot at offset 0x18. The two `+0x3c`-derived reads gate only whether `member+0x3c` is zeroed first (`MAGIC-189`), never whether Tick executes; the `member+0x00` read is the dispatch's own operand fetch and controls no branch. This resolves the Unknown `MAGIC-TICKGATE-183` names verbatim — "whether it applies any further filter before invoking a member's Tick" — for this function specifically: no. The walk's own loop-termination check (the fetched member pointer is null) ends the walk when the list is exhausted; it is not a per-member skip, since null is never a member.

**Confidence.** High — the complete set of conditional branches between per-iteration entry and the Tick dispatch was read, and both targets traced to the identical call instruction. Bounded to this function's own body, per `MAGIC-TICKGATE-183`'s own framing: whether some other function excludes a member from reaching the list at all is the entry question (`MAGIC-187`), not this one.

**Original status.** ● active

**Evidence.** [EXP-0374](../experiments/EXP-0374-ticked-effect-population/)

### MAGIC-189

**`R0641`'s own body writes exactly one field on any member object — `member+0x3c = 0`, conditionally — and no other instruction in its complete 50-instruction body (`R0641`-`L05858`, 148 contiguous bytes) touches member memory as a write.** The function's sole write through the member pointer is `L05914` (a 32-bit store of zero at `member+0x3c`), reached only when `member+0x3c != 0` and `(*(member+0x3c))+0x14 == 0` (`MAGIC-188`'s two gating reads). Every other member-touching instruction in the body is a read — `L05908`/`L05915`/`L05910` (`+0x3c`, then `(*+0x3c)+0x14`), `L05912` (the vtable pointer itself), `L05916` (`+0x40`, the post-Tick removal flag) — or a call through the vtable (`L03082`) or into the shared removal helper (`L05392`); every remaining instruction operates on the local stack frame or the local iterator object. This extends `MAGIC-AREATICK-036`, which documents this write's own trigger condition but not its exclusivity, with that completeness: it is the only write, not merely a write. Whatever fields the opaque callees this function reaches — Tick's own vtable `+0x18` body, the removal chain (`R1118`, `R1119`, the unread `R1111`/`R1112`), and the deleting destructor `R1120`/`L05905` — themselves write on a member is outside this census, which is scoped to `R0641`'s own instruction stream only; `member+0x40` itself, the flag this function's own body only reads (`L05916`), is set by three separate Tick-callee end sites `MAGIC-AREAEND-041` already names (`L05449`, `L03056`, `L05358`), not by any instruction in this function.

**Confidence.** High — the complete, non-truncated function body (`evidence/functions.txt`, `R0641`-`L05858`, bounded by its own frame setup and return) was read and every instruction classified as a member-read, member-write, control-flow, local-frame access, or call; exhaustiveness follows directly from having read the whole body rather than a search over it.

**Original status.** ● active

**Evidence.** [EXP-0374](../experiments/EXP-0374-ticked-effect-population/)

### MAGIC-190

**`R0641`'s own body never reads or writes a member's `+0x44` anywhere, and gates nothing on it; a member whose `+0x44` is null — including one left null by `SAV-1010`'s load-time identity-map miss — is not filtered, skipped, or specially routed by this function's own instructions.** Cross-referenced against `MAGIC-189`'s exhaustive per-member read/write census, the only offsets `R0641` touches on the member pointer are `+0x00` (vtable), `+0x3c`, and `+0x40`; `+0x44` appears nowhere in its body. A member reaching this function's walk with `+0x44` null therefore receives the identical unconditional treatment `MAGIC-188` already establishes for every member — the two `+0x3c`-conditioned reads and the Tick dispatch neither test nor depend on `+0x44` in any way. This answers only what this function's own body does, per the question's own scope: whether Tick's own callee (vtable `+0x18`, the function `MAGIC-TARGETID-182` traces to `R0266`, whose two unguarded `+0x44` dereferences at `L05860`/`L05869` that claim already names as the fault sites) is ever actually invoked with a null `+0x44` present is the separate, still-open reachability question `MAGIC-TARGETID-182`/`MAGIC-TICKGATE-183` leave Unknown; this claim neither narrows nor extends that reachability, it only confirms nothing in `R0641`'s own body would intercept such a member before the dispatch those claims already show is unguarded.

**Confidence.** High that `R0641`'s own body contains no `+0x44` access, from the same complete-body read as `MAGIC-189`. The reachability of an actual null-`+0x44` member reaching this function at all remains the Unknown `MAGIC-TARGETID-182`/`SAV-1010` already carry, not narrowed here.

**Original status.** ● active

**Evidence.** [EXP-0374](../experiments/EXP-0374-ticked-effect-population/)

### MAGIC-197

**`R0634` (SpellTransport's own Tick) computes the identical shared-list container operand at both of its own registrar calls that `R0003` computes at both of its own — closing `MAGIC-187`'s own left-open Unknown — and SpellTransport's own vtable `+0x04` slot follows the identical scalar-deleting-destructor shape `MAGIC-187` confirmed only for PointEffect's, extending that confirmation to a second class.** Each of `R0634`'s own two calls to `R1113` (`L03083`, hand-off of `this+0x44`; `L03084`, hand-off of `this+0x48`) is immediately preceded by the pointer chain from the global `L00285` through the displacements `+0x14` and `+0x4` and an advance of 4 — identical, up to the carrying register, to the sequence at each of `R0003`'s own two calls (`L05395`, `L03053`) that `MAGIC-187` already reads as `*(*(X+0x14)+0x4)+4` with `X=*(L00285)`: same base literal, same two displacements, same order, only the carrying register free to differ. `SpellTransport`'s own constructor (`R0633`) installs vtable `L05917` (stored into the first field at `L05918`); that vtable's own `+0x04` slot is `L05919`, a distinct address from PointEffect's own `R1120` but the identical body shape `MAGIC-187` reads for it: a call of R1062 (the real destructor), a mask of the incoming argument with 0x1, a conditional call of R1121 (the same operator-delete target `MAGIC-187` and `TRIG-TAKEITEM-038` already name). Both facts read as complete instruction sequences against the lawful EN and RU images independently, confirmed byte-identical between them. Neither reads `AreaEffect`'s own `+0x04` slot, which was not read by `MAGIC-187`/EXP-0374 or by this experiment — no image-wide census of every ledger row for an AreaEffect vtable-slot address was run, so this is bounded to the two experiments that traced this call graph, not a claim that no row anywhere describes it.

**Confidence.** High for the two facts actually read, and for what they exclude: a transport-private or per-caster/per-session container would compute its own operand from a different base address or displacement chain than the shared list's own, and `MAGIC-187`'s own `callto:R1113` census (4 hits / 2 owners, image-wide) makes the four call sites read here — two in `R0634`, two in `R0003` — the complete population, not a sample; all four carry the identical base literal `L00285` and displacement chain `+0x14`/`+0x4`/`+4`, which excludes that alternative directly rather than by inference from the two functions sharing a registrar. Each read is a complete, EN/RU-cross-checked instruction sequence. This narrows `MAGIC-187`'s own "assumed, not shown, for any other member class" to specifically shown for a second class; it remains unshown for AreaEffect. It does not itself re-derive `MAGIC-187`'s own separate Medium (whether `R0193`'s own `this` equals `*(L00285)` at runtime) or read the unlink primitives `R1111`/`R1112`, both still Unknown as `MAGIC-187` already states.

**Original status.** ● active

**Evidence.** [EXP-0378](../experiments/EXP-0378-transport-scheduling/)

### MAGIC-202

**After a ROM1 archive LOAD resolves a `SpellEffect`-lineage record, the archive's own load arm inserts it into a container by the identical generic primitive, and the identical operand-computation formula, `MAGIC-187`/`MAGIC-197`'s own Tick/Apply-time registrar uses — not a separate post-archive pass, and not something left to the first Tick — though whether the load-time container and the Tick-time container are the identical runtime object is the same Medium gap `MAGIC-187` already carries, not re-derived here.** `R1109` (“the SpellEffect list” `SAV-DOC-053` already names, reached `R1122`→`R1109`) branches its own `IsLoading` arm at `L05920`/`L05921` (a call of R1123, then a jump on equal); its LOAD arm (`L05921`-`L05922`) clears the container first (`L05923`, a call of L05924 that itself calls L05925 on the same object), reads a `u32` element count (`L05926`, a call of R0686), then loops: `L05927` (a call of R1124) resolves one element through `CArchive::ReadObject` (`L05928`, `SAV-774`) with descriptor `L05929` pushed inside that wrapper, and `L05930` (a call of R0647 on the container, with the just-resolved pointer as argument) appends it — the same insert primitive `MAGIC-TICKGATE-183`/`MAGIC-187` already read as “a generic doubly-linked insert with no field access on the object being appended,” and one of only 3 owners EXP-0374's own image-wide `callto:R0647` census finds (`R1113`, the Tick/Apply registrar; `R1125`, a distinct class's own Serialize, reached only through a `.rdata`/`.data` vtable dword by this experiment's own narrower call-target/data-pointer scan, not traced further; and this function). `R1122` adds a literal `4` to its own incoming `this` before the call (`L05931`); the whole document loader `R0414` calls it from exactly two addresses, one on each side of `SAV-1030`'s own store/load split (`L05932`/`L05933`): `L05934`, inside the store arm (address below the split), and `L05935`, inside the load arm (address above it) — so a LOAD reaches this container exactly once, not twice, resolving what looked like a duplicate call site before the store/load boundary was checked directly. The load-arm call site is preceded by a lazy allocation of the manager pointer itself when absent (`L05936`-`L05937`: the field `Q+4` is compared with zero and a jump to L05937 on non-zero skips allocation when already present; otherwise a call of R0747 with the size 0x20, then constructor `L05938`, storing the result at `Q+4`) — first-touch construction, not a standing container guaranteed to already exist. The final operand computation at both the load-arm call site and `MAGIC-187`'s own Tick-time registrar site is the identical literal displacement chain: `D=frame−0x90` (the document loader's own cached `this`, `SAV-1030`'s own `S`) → `Q=*(D+0x14)` → `M=*(Q+4)` → operand `M+4` (the `+4` supplied by `R1122` itself) — matching `MAGIC-187`'s own `*(*(X+0x14)+0x4)+4` term for term, with `D` playing `X`'s own role. A separate pass over the same manager also exists and was read whole: `R1126` (31 instructions, dispatched through the manager's own vtable slot 0 per `SAV-TOKENLOAD-094`), computing `this+4` as its own container and walking it via the standard begin/GetNext idiom, calling each present element's own vtable `+0x24` slot — the Token-lineage post-load hook (`SAV-TOKENLOAD-093`) — but containing no call to `R0647` or any other write to the container's own head/tail fields anywhere in its body. That pass exists, and runs after the archive completes, but it does not register anything; whatever it walks was already inserted by the load arm above.

**Confidence.** High for the insertion mechanism itself — that a rebuilt `SpellEffect`-lineage record is appended into a container by the archive's own load arm, using the same primitive and, at the outer document-loader level, the identical operand-computation formula the Tick/Apply-time registrar uses, read as complete, EN/RU-cross-checked instruction sequences, with the load-arm/store-arm ambiguity resolved by locating `SAV-1030`'s own split address directly rather than assumed — and for the negative half: the one pass proven to run after the archive completes (`R1126`) performs no insertion, so “a parent/root registers children after the archive completes, as a separate pass” does not describe what happens; the pass that does exist dispatches, it does not register. Medium for treating the load-time container (`M`, reached from the document loader's own `this`, `D`) as the identical runtime object the Tick-time registrar reaches (`MAGIC-187`'s own `X`, `*(L00285)`) — the two chains compute the identical displacement formula off their own respective `this`, exactly as `MAGIC-187` already found for the Tick-time walker versus the Tick-time registrar, but this experiment did not itself trace any caller of `R0193` or `R0414` to compare `D` against `X` at runtime; this is a gap of the same shape as the one `MAGIC-187` names, over a different function's own `this`: `MAGIC-187` leaves open whether `R0193`'s `this` equals `*(L00285)`, while this row leaves open whether `R0414`'s does, and the rows narrowing the first do not bear on the second. Unknown: whether `R1125` (the third owner of `R0647`) inserts into this same container or a distinct one — this experiment's own scan found it reachable only through a vtable dword, with no direct call site, and did not read its body past confirming that shape.

**Original status.** ● active

**Evidence.** [EXP-0380](../experiments/EXP-0380-transport-rebind/EXP-0380.md), `evidence/container-serialize-R1109-body.txt`, `evidence/wrapper-R1122-body.txt`, `evidence/document-loader-body.txt`, `evidence/container-serialize-call-sites.txt`, `evidence/store-load-split.txt`, `evidence/manager-lazy-alloc-and-call-window.txt`, `evidence/postload-dispatch-R1126-body.txt`, `evidence/owner-R1125-reachability.txt`, `evidence/readobject-wrapper-R1124-body.txt`; MAGIC-187, MAGIC-197, MAGIC-TICKGATE-183, SAV-DOC-053, SAV-774, SAV-1030, SAV-TOKENLOAD-093, SAV-TOKENLOAD-094

### MAGIC-209

**The STORE arm of `R1109` (the same container-level `Serialize` `MAGIC-202` already reads on its LOAD side) writes a `u32` element count and then calls the identical generic write wrapper (`R1110`) once per element, with no class descriptor pushed by any instruction inside this STORE loop itself — unlike the LOAD arm's own per-element wrapper, which always pushes a literal expected-class descriptor before resolving; class identification on a STORE is instead a runtime lookup made inside the generic write call's own callee (`SAV-1047`'s own `GetRuntimeClass` dispatch and first-occurrence `WriteClass` push), never a literal this loop supplies itself.** `R1109`'s `IsLoading` branch (`L05939`/`L05920`) selects the arm not taken by `MAGIC-202`'s own LOAD reading; the STORE arm (`L05940`-`L05941`) reads the head node through `R1117` (the object as `this`; the same `return *(x+4)` primitive `MAGIC-187` already reads as `R0648`'s own "begin" wrapper's internal call — here it is the direct, sole call, not reached through that wrapper) into a local iterator (`L05942`-`L05943`), reads the element count through `R1127` (`return *(this+0xc)`, `L05944`) and writes it as a `u32` through `R0685` (`L05945`; the same width-4 helper `SAV-PLAYER-028` already names for `L08300`/`R0685`, confirmed here by its own 11-instruction body forwarding to `L05946`, an address no other claim row cites). It then loops while the iterator is non-null (`L05947`/`L05948`): `R1128` (`L05949`; the container as `this`, the container — the same `frame−0x18` slot `R1117`/`R1127` also read, reloaded at `L05950`, not the iterator — one stack argument, the iterator's own address `&frame−4` pushed at `L05951`) writes the current node's own `+0x0` field into `*position` — advancing past the current node — before returning the address of that same node's own `+0x8` payload slot (the identical advance-before-return idiom `MAGIC-187` already reads for a different pair of accessors, `R0648`/`R0650`, confirmed here from a second, distinct accessor function used only by this STORE-side loop); the caller dereferences that address (`L05952`) to get the element pointer and calls `R1110(ar, element)` (`L05953`-`L05954`). `R1110` is the thin wrapper `SAV-982` already names as forwarding the archive as `this` and one stack argument, to `R1129` without reading `R1129`'s own body (`SAV-1047` reads that body). No instruction in this loop pushes a literal class descriptor, in contrast to the LOAD arm's own per-element wrapper `R1124` (called at `L05927`), which always pushes a literal expected-class descriptor before calling `CArchive::ReadObject`; the visible call site `L05955`-`L05927` itself pushes only a local output-slot address and `ar`, not the literal, which `MAGIC-202` already places inside `R1124`'s own body (`SAV-1042` reads that body whole as a 10-instruction wrapper) — the corrected citation for where the LOAD-side literal actually lives.

**Confidence.** High for the STORE arm's own complete instruction sequence and every accessor it calls (`R1117`, `R1127`, `R1128`, `R0685`), each read whole, zero unresolved branches (`evidence/unresolved.json`) — this directly answers what the STORE arm emits per element: a generic write call carrying only the element pointer, with class identification deferred entirely to the callee (`SAV-1047`). EN/RU instruction-level agreement is asserted by `disasm.py`'s own `_assert_equal` check on the disassembled bodies, not read from `unresolved.json` (a per-function, EN-only unresolved-branch list); `evidence/program-digest.tsv` records the identical SHA-256 for both preserved roots, so on this pair of installs the EN/RU comparison cannot discriminate anything and adds no confirming power beyond the single image actually read. Medium/Unknown carried forward unchanged, not re-derived here: whether this container's own runtime identity at STORE time is the object `MAGIC-187`'s own Tick-time registrar reaches is the same gap `MAGIC-187`/`MAGIC-202` already name.

**Original status.** ● active

**Evidence.** [EXP-0381](../experiments/EXP-0381-transport-store/EXP-0381.md), `evidence/container-serialize-R1109-body.txt`, `evidence/store-head-R1117-body.txt`, `evidence/store-getcount-R1127-body.txt`, `evidence/store-getnext-R1128-body.txt`, `evidence/store-writeu32-R0685-body.txt`, `evidence/writeobject-wrapper-R1110-body.txt`, `evidence/unresolved.json`, `evidence/program-digest.tsv`; MAGIC-187, MAGIC-202, SAV-982, SAV-PLAYER-028, SAV-1042, SAV-1047

### MAGIC-213

**`PointEffect`'s own real destructor deletes exactly one field, `+0x48`; `AreaEffect`'s own real destructor deletes exactly one field, `+0x44`; each is the class's own "inner Effect" payload, never the sibling offset the other class uses; and `AreaEffect`'s own vtable `+0x04` slot, left assumed and not shown by `MAGIC-197`, is now read.** `PointEffect`'s own vtable (`L05356`) `+0x04` is `R1120` (`MAGIC-187`'s own subject); `AreaEffect`'s own vtable (`L05352`) `+0x04` is `L05956`, read here as raw data for the first time and confirmed the identical scalar-deleting-destructor shape `MAGIC-187`/`MAGIC-197` already read for the other two classes (a call of the real destructor, a mask of the argument with 1, a conditional call of R1121) — the third of three classes this area names, closing `formats/magic/application.md`'s own "assumed, not shown, for `AreaEffect`" sentence. `PointEffect`'s own real destructor (`L05905`, 40 instructions, `evidence/pointeffect-realdtor-L05905-body.txt`), read whole: after installing its own vtable, a single branch (`L05957`, a jump to `L05958` on equal) skips an entire dispatch-then-clear block when `this+0x48` is already null; when non-null, the pointee's own vtable `+0x04` slot is dispatched with argument `1` (the scalar-deleting-destructor convention `MAGIC-187` already names) and `this+0x48` is then written `0`; no other member offset is read or written anywhere in the body, whose own last call, at `L05959`, reaches `L05960` — not a tail call, since five more instructions follow it before the body ends at `L05961 ret`. `AreaEffect`'s own real destructor (`L05962`, 40 instructions, `evidence/areaeffect-realdtor-L05962-body.txt`) reproduces the identical shape at `this+0x44` instead — never reading `+0x48` anywhere in its own body — and calls the identical `L05960` at `L05963`, again its own last call and not a tail call. The address all three sibling real destructors this experiment reads call directly — `L05959`, `L05963`, and `MAGIC-214`'s own `L05964`, each a call read directly and none of them a tail call, not a raw call-site census — is `L05960` (9 instructions, `evidence/spelleffect-realdtor-L05960-body.txt`), attributed here to `SpellEffect`'s own real destructor by that shared-call-chain position rather than by any vtable or descriptor anchor; it installs no vtable of its own and does nothing but an unconditional forward to `R1130` — no member access at all. `R1130` (44 instructions, `evidence/furtherbase-realdtor-R1130-body.txt`), read one level further per this experiment's own stopping rule, installs a further base vtable (`L05965`) and touches only `+0x10` (released through `R0525`) and a sub-object at `+0x20` (torn down through `L05966`/`L05967`/`L05968`) — `+0x44`/`+0x48` appear nowhere in this body either. The base chain does not end here: `L05969` calls `L05970` with the same `this`, unread, so one further base destructor remains uncensused as a possible second deleter.

**Confidence.** High for all five instruction sequences (`PointEffect` real dtor, `AreaEffect` scalar and real dtor, `SpellEffect` real dtor, the further base dtor), each read whole, zero unresolved branches (`evidence/unresolved.json`), EN/RU-identical. This directly answers sub-question 2 of this experiment's own preregistration for the "inner Effect" field family: each class's own destructor deletes, not merely clears, its own inner-Effect field exclusively, and never reads the sibling offset the other class uses — read from the instruction stream, not assumed by symmetry between the two classes. Scope: this row is about the inner-Effect field only (`PointEffect`'s own `+0x48`, `AreaEffect`'s own `+0x44`, per `SAV-CLASSSER-174`/`SAV-CLASSSER-175`'s own typed archive-reference identification); `SpellTransport`'s own destructor treats a structurally different field pair and is `MAGIC-214`. This row does not determine whether the deleted inner-Effect pointer is ever independently shared elsewhere — `MAGIC-187`'s own image-wide registrar census (4 call sites, 2 owners, none of them this offset) already excludes it from the shared container specifically; a broader image-wide writer/reader census for these two offsets was not run by this experiment.

**Original status.** ● active

**Evidence.** [EXP-0382](../experiments/EXP-0382-shared-effect-owner/EXP-0382.md), `evidence/pointeffect-realdtor-L05905-body.txt`, `evidence/areaeffect-scalardtor-L05956-body.txt`, `evidence/areaeffect-realdtor-L05962-body.txt`, `evidence/spelleffect-realdtor-L05960-body.txt`, `evidence/furtherbase-realdtor-R1130-body.txt`, `evidence/vtable-slots.json`, `evidence/unresolved.json`, `evidence/program-digest.tsv`; MAGIC-187, MAGIC-197, SAV-CLASSSER-174, SAV-CLASSSER-175, MAGIC-SIBLINGREF-184

### MAGIC-214

**`SpellTransport`'s own real destructor treats `+0x44` and `+0x48` as two independent owning pointers, each conditionally deleted through the pointee's own vtable `+0x04` slot and then cleared, in the identical single-field pattern `MAGIC-213` reads for `PointEffect`'s/`AreaEffect`'s own inner-Effect field, applied twice to two different fields in the one body — and, on the one delivery path this experiment traced, `SpellTransport::Tick`'s own hand-off/clear ordering, read here for instruction adjacency (`MAGIC-197`'s own subject is the registrar call sites and their operand computation, not this ordering), keeps this destructor's own dispatch from ever running against a field the shared container has already been given.** `R1062` (60 instructions, `evidence/spelltransport-realdtor-R1062-body.txt`), read whole, zero unresolved branches, EN/RU-identical: after installing vtable `L05917`, it runs the `+0x44` block first (`L05971`..`L05972`: single branch skips dispatch-and-clear entirely when already null; otherwise dispatch the pointee's own vtable `+0x04` with argument `1`, then `this+0x44 = 0`), then, independently, the `+0x48` block (`L05972`..`L05973`, the identical instruction pattern reproduced verbatim at a different offset and a different stack-local slot), before calling `L05960` (`MAGIC-213`'s own shared base) at `L05964`, this body's own last call and not a tail call — five more instructions follow it before the body ends at `L05974`, its return. Neither block's own five-instruction dispatch sequence (the argument 1 through the virtual call of slot `+4`) reads the other field: the `+0x44` block never references `+0x48` and vice versa — each field's own deletion is self-contained. This is the field pair `SAV-CASTCONT-1006`/`SAV-CLASSSER-175` already type as nested `SpellEffect`(`+0x44`, accepting `PointEffect` or `AreaEffect`)/`AreaEffect`(`+0x48`) archive references, and that `SpellTransport::Tick` (`R0634`, `MAGIC-197`'s own subject, re-read here) hands to the shared container's own registrar (`R1113`). Re-reading `R0634` for instruction adjacency: it hands off exactly one of `{+0x44, +0x48}` to the registrar (the primary if non-null, else the fallback), then clears both fields to null (`L05975`, `L05976`) before returning, always inside this one function body. The transient double reference ends when the handed-off field itself is cleared: three instructions after the call on the `+0x44` arm (`L03083` to `L05975`), four after on the `+0x48` arm (`L03084` to `L05976`) — the registrar wrapper `R1113` (11 instructions, re-read here) is a bare pass-through to the generic insert primitive `R0647`, itself already read by `MAGIC-187` as touching only the container's own head/tail/newNode fields, never the caller's own `SpellTransport` fields, so nothing between the hand-off and the clear can re-enter this object. By the time this destructor's own body could run afterward, the just-registered field is already null and its own dispatch for that field is skipped — no double-delete and no double-registration on this path. A second, narrower path this destructor's own reading covers that Tick does not: a `SpellTransport` destroyed before its own delivery countdown reaches zero still holds a live, unregistered child at `+0x44` (`MAGIC-215`'s own constructor reading: unconditional, no null check), and this destructor deletes it correctly — a genuine, exclusive single-owner path. What this row does not establish: a producer that leaves both `+0x44` and `+0x48` simultaneously non-null at the moment Tick's own countdown reaches zero. Tick's own body only hands off `+0x48` when `+0x44` IS null (an else-branch); if `+0x44` is non-null, `+0x48` is cleared without ever being read by the registrar or by this destructor's own dispatch for that field — an orphan-by-construction case if `+0x48` could ever be independently non-null at that moment. That fallback arm also carries no null guard of its own (`L05977`-`L03084`): when `+0x44` is null it hands `+0x48` to the registrar regardless of whether `+0x48` is itself null, so a transport with both fields null at expiry hands a null member to the shared container. The only writer of `+0x48` this experiment located is the constructor's own unconditional zero-write (`MAGIC-215`) and the LOAD arm's own `ReadObject` call (`SAV-1042`); no live, non-LOAD producer that sets `+0x48` non-zero while `+0x44` is also non-null was found within the functions this experiment read, and no image-wide census of every writer to a `SpellTransport` instance's own `+0x48` was run.

**Confidence.** High for the destructor's own complete instruction sequence and the field-independence within it, and for the hand-off/clear ordering in `SpellTransport::Tick` that prevents double-deletion/double-registration on the one traced delivery path — both functions read whole, the double-reference window measured directly from the instruction stream at three instructions after the call on the `+0x44` arm and four after on the `+0x48` arm. Medium for the overall answer to sub-question 2 for this class: it is complete for what the destructor does with each field independently, but whether either field can ever be simultaneously populated by a producer this experiment did not read is the named, unclosed Unknown above — the live alternative that keeps this row from High is a producer this experiment did not trace populating `+0x48` while `+0x44` is also non-null, which Tick's own else-branch shape would then silently orphan (cleared, neither deleted nor registered) — a case this evidence does not exclude.

**Original status.** ● active

**Evidence.** [EXP-0382](../experiments/EXP-0382-shared-effect-owner/EXP-0382.md), `evidence/spelltransport-realdtor-R1062-body.txt`, `evidence/spelltransport-tick-R0634-body.txt`, `evidence/spelltransport-ctor-R0633-body.txt`, `evidence/registrar-wrapper-R1113-body.txt`, `evidence/unresolved.json`, `evidence/program-digest.tsv`; MAGIC-213, MAGIC-197, MAGIC-TICKGATE-183, MAGIC-215, SAV-CASTCONT-1006, SAV-CLASSSER-175, SAV-1042

### MAGIC-215

**`SpellTransport`'s own constructor is the only construction site this experiment locates, and it never stores its own object argument at `frame+8` into more than one owning field: `+0x44` is written unconditionally from the argument, `+0x48` is always zero-written; the closest the traced graph comes to a doubly-referenced state is transient and confined to three instructions after `SpellTransport::Tick`'s own hand-off call on the `+0x44` arm and four after on the `+0x48` arm, ending when the handed-off field itself is cleared, both inside the one function body `MAGIC-214` already reads.** `R0633` (41 instructions, `evidence/spelltransport-ctor-R0633-body.txt`), read whole, matches `MAGIC-TICKGATE-183`'s own citation of this address as the class's single construction site (`L03052`), independently reproduced by this experiment's own raw call-site census (`evidence/call-site-census.json`: `spelltransport-ctor-R0633` target `R0633`, sites `[L03052]`, count 1 — one of three already-published counts this experiment's own method cross-checks before trusting it for a fresh target, per this experiment's own stopping rule). Both field writes below happen after the constructor's own unread base-class call returns (`L05978 call L05979`, not read by this experiment); its second argument, `frame+0xc`, is passed to that unread call and is not itself established as an object. Field order: install vtable `L05917` (`L05918`), then `this+0x44 = frame+8` (the argument, `L05980`, an unconditional store with no null test of the argument anywhere in the body), then `this+0x48 = 0` (`L05981`, also unconditional, a literal, not derived from any argument) — three instructions from the vtable install to the `+0x44` store, two more to the `+0x48` store, in that order — before computing the delivery countdown at `+0x4c` from `frame+0xc`, `frame+0x10` and `*(*(this+0x44)+0x10)` — the child pointer just stored at `L05980`, dereferenced through the field `+0x44` at `L05982` with no null test anywhere in between. No instruction in this constructor's own body writes a non-null value to `+0x48`. Cross-referenced against `MAGIC-214`'s own destructor reading and this experiment's own re-read of `SpellTransport::Tick` (`R0634`, `MAGIC-197`'s own subject) for instruction adjacency: the only place in the traced call graph where `+0x44` and `+0x48` could name objects simultaneously owned by the transport AND already handed to the shared container is inside `Tick`'s own body, between the registrar call (`L03083` or `L03084`) and the unconditional clear of both fields (`L05975`/`L05976`) — always inside the one function, never re-entrant, since the registrar wrapper `R1113` is a bare pass-through with no access to the caller's own fields (`MAGIC-214`). So the transiently-doubly-referenced state sub-question 1 of this experiment's own preregistration asks after does occur, in exactly this one narrow window, and collapses unconditionally before `Tick` returns.

**Confidence.** High that the constructor is the sole producer of `+0x44`/`+0x48` this experiment locates and that its own two writes are as described — a complete instruction-level read with a reproduced single-call-site census. High that no producer this experiment traced (constructor, `Tick`, and the LOAD arm `SAV-1042` already reads) stores one pointer into two owning positions that survive past the producing function's own return. Medium for the sub-question's own full wording, "any code path in the image": this row answers it for the graph this experiment's own preregistration named, not for an image-wide census of every writer to these two offsets; a producer entirely outside this traced graph is not excluded.

**Original status.** ● active

**Evidence.** [EXP-0382](../experiments/EXP-0382-shared-effect-owner/EXP-0382.md), `evidence/spelltransport-ctor-R0633-body.txt`, `evidence/spelltransport-tick-R0634-body.txt`, `evidence/registrar-wrapper-R1113-body.txt`, `evidence/call-site-census.json`, `evidence/unresolved.json`; MAGIC-TICKGATE-183, MAGIC-197, MAGIC-187, MAGIC-214

### MAGIC-216

**The two primitives `MAGIC-187` left unread inside the removal path do exactly what that row inferred from their call shape: `R1111` locates a node by its own payload pointer without touching the payload, and `R1112` unlinks that node from the doubly-linked list and hands the node — not the payload — to a container method (`L05983`, unread; graded Medium below as a node free by position), also without touching the payload. Removal is: locate the node holding that payload; unlink and free that node only if one is found; then, independently, delete the payload whenever the payload pointer is non-null (`R1118`'s own dispatch, already published). The two steps carry different guards, and a payload not in the container is deleted without ever being unlinked. A second caller of the removal wrapper exists, a bulk remove-all routine, raising this experiment's own direct-call census of the wrapper's caller population to at least 2, beyond `MAGIC-187`'s single-caller reading.** `R1111` (find-node-by-payload, 36 instructions, `evidence/removal-findnode-R1111-body.txt`), read whole: walks the list from a given node's own `+0x0` (next) or, when no start node is supplied, the container's own `+0x4` (head), and at each candidate compares node `+0x8` (the payload slot `MAGIC-187` already names) against the caller's own supplied payload pointer through an unread comparator (`L05984`, out of scope past this confirmation, per this experiment's own stopping rule) — returns the matching node pointer or `0`. No instruction anywhere in the body writes through the payload pointer; the only writes are to the local walk state. `R1112` (unlink-node, 41 instructions, `evidence/removal-unlinknode-R1112-body.txt`), read whole: a standard doubly-linked unlink — rewrites the container's own head (`+0x4`) to the node's own next when the node given is the current head, otherwise rewrites the node's own predecessor's own next; symmetric for the container's own tail (`+0x8`) against the node's own prev, the field this experiment newly locates at node `+0x4` (`MAGIC-187` names only `+0x0`/`+0x8`, next and payload). It then calls `L05983` once (`L05985`), handing it the node pointer itself, not the payload; `L05983`'s own body is unread past confirming it is called at the position a node free would occupy (graded Medium below). No instruction anywhere in this body reads or writes through the payload pointer at any offset. `R1118`'s own already-published body (`MAGIC-187`'s subject, re-read here at `evidence/removal-wrapper-R1118-body.txt`) shows `L05986`/`L05987` (the frame local −4 compared with zero, jumping to L05988 on equal) guarding the payload's own vtable `+0x04` dispatch, argument `1`, on the payload pointer itself being non-null — a different condition from the unlink dispatcher's own guard at `L05989`/`L05990` inside `R1119` (`evidence/removal-unlink-dispatch-R1119-body.txt`, the same shape `MAGIC-187` already describes, re-read here for its own instructions). This confirms the two-different-guards shape stated above from each primitive's own instructions, with the delete step being the payload's own scalar-deleting destructor already read by `MAGIC-187`/`MAGIC-213`/`MAGIC-214`. `MAGIC-187`'s own inference — "that this pair unlinks the node is inference from the call shape... not a read fact" — is now a read fact for the unlink itself. A raw `E8 rel32` call-site census of `R1118`, keyed to that one target address image-wide (`evidence/call-site-census.json`), finds 2 call sites in 2 owner functions, where `MAGIC-187` named only `L05392` (the walker's own same-pass reap): `L05392` (confirmed, matching `MAGIC-187`) and `L05991`, inside a second function, `R1131` (20 instructions, `evidence/removal-bulk-clear-R1131-body.txt`), read whole — a bulk remove-all: it calls `L05992` (a head-member accessor, not read past this call site) to fetch a node, and while non-null, calls `R1118` on it, then re-fetches the next remaining node, looping until the container reports none — clearing the entire shared container one member at a time through the identical removal-plus-delete wrapper, rather than a separate bulk-free path. An indirect or vtable-dispatched caller is not excluded by this direct-call instrument, so this raises the wrapper's own known caller population to at least 2, not a complete count.

**Confidence.** High for both primitive bodies (complete, zero unresolved, EN/RU-identical) and for what they read, which directly answers sub-question 3 of this experiment's own preregistration: removal is locate-then-conditionally-unlink, then, independently, delete-when-non-null — two steps under different guards, read from `R1119`'s and `R1118`'s own guard instructions; a payload not in the container is deleted without being unlinked. High for the bulk-remove-all caller and its own reuse of the identical wrapper, read as a complete body and a reproduced direct-call-site census. This closes `formats/magic/application.md`'s own "neither primitive's body was read" sentence. Medium for `L05983` (the node's own free, called on the node pointer at the position a free would occupy, not read past that confirmation), the comparator `L05984`, and `L05992` (the head-member accessor `R1131` calls, not read past confirming it returns that member) — none of these three callees were read past confirming they are called at the position their names imply. Medium also for the wrapper's own caller population: the census is a raw `E8 rel32` direct-call scan, which cannot see an indirect or vtable-dispatched caller — this experiment's own `call-site-census.json` reports zero direct sites for `pointeffect-scalardtor-R1120`, an address `MAGIC-187`'s own `EnumRefs` census found reached through a `.rdata` vtable slot, the identical blind spot applied to `R1118`; 2 is a lower bound, not a complete population.

**Original status.** ● active

**Evidence.** [EXP-0382](../experiments/EXP-0382-shared-effect-owner/EXP-0382.md), `evidence/removal-findnode-R1111-body.txt`, `evidence/removal-unlinknode-R1112-body.txt`, `evidence/removal-bulk-clear-R1131-body.txt`, `evidence/removal-wrapper-R1118-body.txt`, `evidence/removal-unlink-dispatch-R1119-body.txt`, `evidence/call-site-census.json`, `evidence/unresolved.json`; MAGIC-187, MAGIC-189

### MAGIC-217

**`PointEffect`'s and `AreaEffect`'s own per-tick attribution tails dereference the recorded caster's own pointee exactly three times each, in the identical order: first, through the "definition" test callee `R0416`, with no liveness check on the caster performed before that call — that dereference is still gated by `this->+0x3c != 0` and by `+0x41` (`PointEffect`) or `vt+0x20` (`AreaEffect`), only not by the caster's own `+0x14`; the other two dereferences, in both tails, are themselves the caster's own `+0x14==0` liveness check — no further field of the caster is ever dereferenced in either tail, and every later use of the caster's own pointer value (storing it into another field, or passing it to the final notify call) is preceded by at least one of those two checks.** `R0266` (`PointEffect`, 116 instructions, whole, zero unresolved, `evidence/pointeffect-tick-attribution-R0266-body.txt`, `MAGIC-TARGETID-182`'s own subject for `+0x44`, re-read here for `+0x3c`) and `R0267` (`AreaEffect`, 131 instructions, whole, zero unresolved, `evidence/areaeffect-tick-attribution-R0267-body.txt`, not previously committed whole by any claim) both reach `this->+0x3c` only after an unrelated block that dereferences a payload object's own vtable `+0x3c` slot (a virtual call, `L05993`/`L05868` and `L05413` — the unrelated `Effect`-class vtable slot at the same numeric offset, not this field; `PointEffect`'s own `L05868` lies on the `L05865` arm taken when the earlier, unrelated `+0x2c` call returns zero, which never reaches the caster-attribution block below) and the caster-attribution block proper: a comparison of `this+0x3c` with zero (`L05994`, `L05995`) gates entry; the load of `this+0x3c` and the call of R0416 (`L05996`-`L05997`, `L05998`-`L05999`) is the first dereference of the caster's own pointee — `R0416` (12 instructions, whole, `evidence/caster-definition-test-R0416-body.txt`): a comparison of `+0x3c` with zero producing a boolean — tests the caster's *own* `+0x3c` field (a different field on the caster's own class, the "definition" `SAV-1011` already names from this same callee's usage inside `Spell::Apply`), not `SpellEffect`'s own `+0x3c`. Only after this call returns does either tail read the caster's own `+0x14`: once to decide whether the credit write proceeds (a comparison of `caster+0x14` with zero, `L06000` / `L06001`) and once more, independently, immediately before the final notify call (the same comparison again, `L06002` / `L06003`). `PointEffect`'s own tail additionally re-tests `this->+0x3c` for null a second time (`L06004`) between those two liveness checks; `AreaEffect`'s own tail does not repeat that null test at the equivalent point, going straight from the credit write to the final liveness check — one asymmetry. The zero-`+0x14` arms also differ, as `MAGIC-ATTRGATE-118` publishes: `AreaEffect` clears `victim+0x40` (`L06005`-`L06006`), and `PointEffect` leaves it unchanged (`L06007`). Neither affects the guard order. Both tails reach the identical external call at the end, a call of R0226 on the object at `[L00004]` (a global singleton, the same address in both functions) and the caster/target pair pushed as arguments — `MAGIC-ATTRGATE-118`'s own delayed-kill-credit branch, confirmed here to be the identical mechanism for both classes, not assumed from the shared row text. Grep-verified: every `0x3c`-displacement instruction in both bodies is accounted for above, split between three classes of dereference (payload-vtable-slot virtual calls, unrelated; `this->+0x3c` field reads, which only ever retrieve the caster pointer value; and the one caster-pointee dereference inside `R0416`). `MAGIC-ATTRGATE-118` already documents the outcome of these same two gates ("a now-null caster definition clears victim+0x40... only a surviving owner admits the recorded-caster... writes") for both classes; this row adds the guard order the outcome-level description does not state — the "definition" test is not itself gated by the liveness check that gates everything downstream of it. Neither tail writes `this->+0x3c` anywhere in its own body (`SAV-1056`). This is not the only guard in the citation graph: `MAGIC-188`/`MAGIC-189` already read the shared-list Tick driver (`R0641`, cited, not re-read here) as performing the identical `caster+0x14==0` test on a member's own `+0x3c` and clearing it to null immediately before dispatching that member's own Tick call, every simulation tick, for every member the walk reaches — so the unguarded `R0416` dereference this row finds is reached with a stale `+0x3c` only if the recorded caster becomes invalid strictly between the driver's own per-member check and that same member's own Tick call completing, on the same tick; a caster already dead going into a given tick has its recording cleared by the driver before either tail runs at all. Whether a caster can die inside that window — for instance as a side effect of an earlier member's own Tick call in the same list walk, if that earlier call's own damage application can reduce a Unit's own health to zero synchronously — was not traced by this experiment: no Tick callee's own body was read for this question, and this row does not claim either the possibility or its absence.

**Confidence.** High for the guard order itself — a complete, zero-unresolved instruction-level read of both tails, cross-checked by an explicit accounting of every `0x3c`-displacement instruction in each. This directly answers what each reader does with a non-null `+0x3c`: one specific dereference (feeding `R0416`) is not preceded by this codebase's own `pointee+0x14` liveness convention; every other one is. Medium for the consequence this experiment's own sub-question 3 ultimately asks after — what happens when the named object no longer exists — since whether a freed `Unit`'s own memory is ever reused, unmapped, or merely flagged dead by this same `+0x14` convention (never independently confirmed as a general law by this experiment, a bounded observation only) is an object-lifetime question outside a static instruction read; no in-flight-population census was run, the same Unknown `SAV-1011` already leaves open, and the driver-level gate cited above narrows but does not close the reachability question. The `R0416` dereference's own reachability against a genuinely dangling caster pointer is therefore stated as a read fact about guard order, not as a demonstrated fault.

**Original status.** ● active

**Evidence.** [EXP-0383](../experiments/EXP-0383-effect-token-reference/EXP-0383.md), `evidence/pointeffect-tick-attribution-R0266-body.txt`, `evidence/areaeffect-tick-attribution-R0267-body.txt`, `evidence/caster-definition-test-R0416-body.txt`, `evidence/unresolved.json`, `evidence/program-digest.tsv`; SAV-1011, MAGIC-ATTRGATE-118, MAGIC-TARGETID-182, MAGIC-188, MAGIC-189, MAGIC-AREATICK-036, SAV-1056

## The caster's own `+0x14`: what "liveness" names on the write side

`EXP-0387` was allocated ids `221`..`224` of `claims/magic.md` (4 ids) and spent
`MAGIC-221`, 1 id. **`MAGIC-222`..`MAGIC-224` (3 ids) are returned unused**, never
reissued: the brief's Part 3 questions (how a picked spell becomes a cast order,
and whether a creature's cast spends mana/respects cooldown/range/fails
differently than a human's) resolved to `R0209`'s own six-target dispatch
table (`R0018` and `R0209`'s own kind-9 arms), read into one row, and
a parity question graded Medium/Unknown against the same shared, actor-type-agnostic
apply routine (`Spell::Cast`, already read whole by this page's own "Cast sequence"
section) — a single row was enough to carry both findings, and the mana/`Defensive`
filter Part 3's third question asks about is `MAGIC-AI-012`'s own pre-existing text,
not a new one. A returned range stays retired; the next free `magic.md` id is
therefore past it, at `MAGIC-225`.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-219 | A writer this experiment locates does zero an already-constructed object's own `+0x14` at runtime, inside a removal/detach routine (`R1132`) distinct from every construction path `SAV-1058` reads and from every function ... | High / Medium / Unknown | ● active | [EXP-0384](../experiments/EXP-0384-effect-token-field14/EXP-0384.md), `evidence/call-site-census.json`, `evidence/actor-owner-status.tsv`, `evidence/population.txt`, `evidence/token-removal-R1132-body.txt`, `evidence/token-ownerctor-R1135-body.txt`, `evidence/spellapply-ownerwrite-L06023-window.txt`, `evidence/item-site-L06012-window.txt`, `evidence/item-site-L06013-window.txt`, `evidence/item-site-L06014-window.txt`, `evidence/building-site-L06015-window.txt`, `evidence/unit-ctor1-R0901-body.txt`, `evidence/unit-ctor2-R0501-body.txt`, `evidence/unit-ctor4-L06020-body.txt`, `evidence/unit-ctor5-L06021-body.txt`; SAV-1058, MAGIC-188, MAGIC-189, MAGIC-217, MAGIC-AREATICK-036, UNIT-OWNER-009, UNIT-CLASS-023, UNIT-T9CTOR-110, ITEM-CLASS-001, HERO-DEATH-026 |
| MAGIC-236 | Continuation of `MAGIC-219`: the `Unit` constructor census, the `Spell::Apply` owner store and the saved-corpus owner cross-check. | High | ● active | [EXP-0384](../experiments/EXP-0384-effect-token-field14/EXP-0384.md), `evidence/call-site-census.json`, `evidence/actor-owner-status.tsv`, `evidence/population.txt`, `evidence/token-removal-R1132-body.txt`, `evidence/token-ownerctor-R1135-body.txt`, `evidence/spellapply-ownerwrite-L06023-window.txt`, `evidence/item-site-L06012-window.txt`, `evidence/item-site-L06013-window.txt`, `evidence/item-site-L06014-window.txt`, `evidence/building-site-L06015-window.txt`, `evidence/unit-ctor1-R0901-body.txt`, `evidence/unit-ctor2-R0501-body.txt`, `evidence/unit-ctor4-L06020-body.txt`, `evidence/unit-ctor5-L06021-body.txt`; SAV-1058, MAGIC-188, MAGIC-189, MAGIC-217, MAGIC-AREATICK-036, UNIT-OWNER-009, UNIT-CLASS-023, UNIT-T9CTOR-110, ITEM-CLASS-001, HERO-DEATH-026 |

### MAGIC-219

**A writer this experiment locates does zero an already-constructed object's own `+0x14` at runtime, inside a removal/detach routine (`R1132`) distinct from every construction path `SAV-1058` reads and from every function `HERO-DEATH-026`'s own combat-death teardown traces — so the write-side evidence does not discriminate between `UNIT-OWNER-009`'s own "owning Player" meaning and a liveness-adjacent meaning for `+0x14`; this row grades that discrimination Unknown, not Medium. The caster `MAGIC-188`/`MAGIC-217`/`MAGIC-AREATICK-036` read as `caster+0x14==0` is, per `SAV-1011`'s own naming, a `SpellEffect+0x3c` object generally described as `Unit`/`Human`, but `UNIT-T9CTOR-110` shows at least one cast path (the building-associated type9 arm) constructs a distinct `VirtualCaster` object instead and copies its own `+0x14` from the source `Building`'s own `+0x14` at construction — so the caster's own concrete class is Unknown in the general case, not established as `Unit`/`Human` by either cited row.** `R1132` (157 instructions, whole, zero unresolved, `evidence/token-removal-R1132-body.txt`, 2 direct callers in the raw `E8` census, `L06008`/`L06009`, neither read by this experiment) walks a list off its own single argument's `+0x20` field (guarded by that argument's own `+0x50`/`+0x3d` fields, an iterator built through `R0027`/`R0028`/`R0029`) and, for each list member reached, unregisters it from two global tables (`R0865` on `[L04624]`, `R1133` on `[L00240]+4`), writes `[member+0x14]=0` (`L06010`) and `[member+0x94]=0xffce` (`L06011`, a `word`, `s16 -50`) before advancing. `HERO-DEATH-026` already publishes `actor+0x94` as the same signed-16-bit health field this teardown's own decay machine drives below `-10`/`-20`/`-40`/`-600`, so a member walked here is shaped like an actor and this write is consistent with force-setting its health to a below-`-10` sentinel as part of removal — inferred from the matching field width and an already-published field identity elsewhere, not proven: `R1132`'s own body installs no vtable and reads no class descriptor for the walked member, so its concrete class (`Unit`, `Human`, or another list element sharing this field shape) is not fixed by this function alone. `HERO-DEATH-026`'s own three-stage teardown (`claims/hero.md:51`) is a traced call chain — `R0864`'s tick, `R0208`'s teardown, `R0867`'s decay, `R0868`'s id release — and `R1132` is not one of its own named callees; its silence on `+0x14` is silence within that traced chain, not a claim that chain is the complete set of functions touching a dying or removed actor's own fields, and this row does not read it as such. `SAV-1058`'s own call-site census (`evidence/call-site-census.json`) finds `R0923`/`R1009`/`R1134`/`R1135` — `Token`'s own four constructors — called from sites across the image outside the `SpellEffect`/`Effect` lineages' own chains. Three of `R0923`'s own 13 sites (`L06012`, `L06013`, `L06014`) and one of `R1009`'s own 7 (`L06015`) were read in an earlier pass of this row only by address-range proximity as "consistent with... though not itself proof of" a `Unit`/`Human` writer; a short linear window at each (`evidence/item-site-L06012-window.txt`, `-L06013-`, `-L06014-`, `evidence/building-site-L06015-window.txt`) shows each instead installs `Item`'s own vtable (`L04580`, at `L06016`/`L06017`/`L06018`) or `Building`'s own (`R0492`, at `L06019`) — already-published class identities: `ITEM-CLASS-001`'s own `Item::Item` at `R0884` matches this row's own `L06012` site to the byte, and names the same `Token::Token`/vtable/field sequence. `Item` and `Building` are therefore two further `Token`-lineage classes (`ITEM-CLASS-001` already states this for `Item`), each reached through the shared zero-constructor and writing no further `+0x14` of their own in the window read — evidence that the shared construction-time zero is not scoped to the six classes `SAV-1058` names, but not evidence about `Unit`/`Human` specifically; this row withdraws the earlier "consistent with... `Unit`/`Human`" reading of these four sites. The `Unit` constructor census, the `Spell::Apply` owner store and the corpus cross-check continue in `MAGIC-236`.

**Confidence.** High for the writer census within the population read: `SAV-1058`'s own eighteen fresh whole-body reads plus `EXP-0382`'s/`SAV-1011`'s own already-published bodies account for every construction/destruction/post-load-hook instruction across the six `SpellEffect`/`Effect`-lineage classes; the four `Unit` constructors, the removal routine and the `Spell::Apply` store are each read whole or as a bounded window and zero-unresolved; the `Item`/`Building` reclassification is a direct vtable read, not an inference. Unknown for the owner-versus-liveness discrimination this row set out to make: a runtime writer that zeros a member's own `+0x14` does exist (`R1132`), so `+0x14` is not exclusively a construction-time default, and this experiment did not trace `R1132`'s own two callers, what removal condition reaches it, or whether that condition is death specifically or a broader despawn/detach — so the finding is equally consistent with "owner cleared on removal" and a liveness-adjacent flag, and rules out neither. Medium for the reconciliation attempted in an earlier pass of this row: `HERO-DEATH-026`'s own text is read in full for its own named field set, but it traces one specific call chain, not every function touching a dying or removed actor, so its silence on `+0x14` bounds only that chain. High for the corpus's own 100%-resolved finding, bounded as before to 70 admitted saves — it still shows no saved `Human` or `Unit` carries a zero owner-reference, which is compatible with either meaning of the constructed/removed zero, not itself discriminating.

**Original status.** ● active

**Evidence.** [EXP-0384](../experiments/EXP-0384-effect-token-field14/EXP-0384.md), `evidence/call-site-census.json`, `evidence/actor-owner-status.tsv`, `evidence/population.txt`, `evidence/token-removal-R1132-body.txt`, `evidence/token-ownerctor-R1135-body.txt`, `evidence/spellapply-ownerwrite-L06023-window.txt`, `evidence/item-site-L06012-window.txt`, `evidence/item-site-L06013-window.txt`, `evidence/item-site-L06014-window.txt`, `evidence/building-site-L06015-window.txt`, `evidence/unit-ctor1-R0901-body.txt`, `evidence/unit-ctor2-R0501-body.txt`, `evidence/unit-ctor4-L06020-body.txt`, `evidence/unit-ctor5-L06021-body.txt`; SAV-1058, MAGIC-188, MAGIC-189, MAGIC-217, MAGIC-AREATICK-036, UNIT-OWNER-009, UNIT-CLASS-023, UNIT-T9CTOR-110, ITEM-CLASS-001, HERO-DEATH-026

### MAGIC-236

**Continuation of `MAGIC-219`: the `Unit` constructor census, the `Spell::Apply` owner store and the saved-corpus owner cross-check.** It follows the `Item` and `Building` reclassification on `MAGIC-219`: `Unit`'s own construction is instead read directly: four of the six constructors `UNIT-CLASS-023` already names for vtable `L00001` (`R0901`, `R0501`, `L06020`, `L06021` — two further sites for that vtable, `L06022`/`R1136`, are not read here) each call one of `Token`'s own four constructors (`R0901`/`R0501` call the first zero-constructor `R0923`; `L06020` calls the second zero-constructor `R1009`; `L06021` calls the owner constructor `R1135`) and then install `L00001` (`L00494`/`L00496`/`L00500`/`L00502`), writing no separate `+0x14` of their own — direct, whole-body evidence, not an address-range inference, that `Unit`'s own `+0x14` is `Token`'s own inherited field, set at construction by the same shared layer `SAV-1058` reads for `SpellEffect`/`Effect`. `Human`'s own constructor is not separately read by this experiment (out of scope; `Human` and `Unit` share `UNIT-OWNER-009`'s own field naming, not independently re-derived here). `Spell::Apply` (`R0003`, `MAGIC-TICKGATE-183`'s own subject) stores a newly constructed object's own `+0x14` from a local at `L06023` (`evidence/spellapply-ownerwrite-L06023-window.txt`), after copying `+0x96`/`+0xa6`/`+0xbe` from a second object and registering the new object with `[L00240]` (the same global `R1132` unregisters a walked member from) — a further, previously uncited located writer, read only as a short window (`Spell::Apply` is not one of this experiment's own six classes and is already partially read elsewhere for a different field). `UNIT-OWNER-009` (`claims/unit.md:52`) already publishes the spawn/placement-time assignment writer for a live actor's own `+0x14` (manager lookup `R0425` at `L01836`, storing the resulting `Player` pointer at `actor+0x14` at `L06024`) — unaffected by this row's own findings. A corpus cross-check (`experiments/EXP-0384-effect-token-field14/corpus.sh`, `evidence/actor-owner-status.tsv`): across the same 70-save admitted population `SAV-1059` reads, every `Human`/`Unit` "owner"-kind reference — 773 `Human` + 1247 `Unit`, 2020 total — is `resolved`; zero are `zero` or `unresolved`.

**Confidence.** High for the clauses moved here, with the scope and bounds `MAGIC-219` states for them; the Unknown and Medium clauses stay on `MAGIC-219`.

**Original status.** ● active

**Evidence.** [EXP-0384](../experiments/EXP-0384-effect-token-field14/EXP-0384.md), `evidence/call-site-census.json`, `evidence/actor-owner-status.tsv`, `evidence/population.txt`, `evidence/token-removal-R1132-body.txt`, `evidence/token-ownerctor-R1135-body.txt`, `evidence/spellapply-ownerwrite-L06023-window.txt`, `evidence/item-site-L06012-window.txt`, `evidence/item-site-L06013-window.txt`, `evidence/item-site-L06014-window.txt`, `evidence/building-site-L06015-window.txt`, `evidence/unit-ctor1-R0901-body.txt`, `evidence/unit-ctor2-R0501-body.txt`, `evidence/unit-ctor4-L06020-body.txt`, `evidence/unit-ctor5-L06021-body.txt`; SAV-1058, MAGIC-188, MAGIC-189, MAGIC-217, MAGIC-AREATICK-036, UNIT-OWNER-009, UNIT-CLASS-023, UNIT-T9CTOR-110, ITEM-CLASS-001, HERO-DEATH-026

## Direct cast-admission construction fields

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-225 | The direct PointEffect admission caller supplies fields that the containing SpellTransport never copies into itself. | High / Medium | ✔ promoted | [EXP-0388](../experiments/EXP-0388-effect-construction/EXP-0388.md), `evidence/point-admission.txt`, `evidence/delivery-admission.txt`, `evidence/vectors.tsv`, `evidence/controlled-calls.tsv`, `evidence/call-boundaries.tsv`; SAV-1068, SAV-1069, MAGIC-ATTRGATE-118, MAGIC-PIC-026, MAGIC-215 |

### MAGIC-225

**The direct PointEffect admission caller supplies fields that the containing SpellTransport never copies into itself.** In `R0003`'s selected PointEffect branch, the constructor return receives `+0c=Spell+08` at `L06025`, `+41=(Spell+0a==0)` at `L06026` (MAGIC-ATTRGATE-118's existing polarity), and `+0e=2*(Spell+08)+9` at `L06027` (MAGIC-PIC-026's existing expression). Delivery 1 repeats the type write at `L06028` and appends the PointEffect at `L05395`. Delivery 2 constructs SpellTransport `R0633` at `L03052`, passing caster Position and the child; it appends the transport at `L03053`. After that constructor returns, the caller's only direct transport store is the existing `+4c` override, outside the selected Token/common fields. Thus no direct caller store fills transport `+0c` or either object's `+08`, nor copies the child's type/common fields into the transport. Its constructor stores remain `+0e/+40/+41=0/0/1` under the probe controls; the child retains its own fields. The registrar wrapper/insert directly manipulate the node and container, not payload fields; node allocation is an explicit unexpanded boundary. A delivery value other than 1 or 2 skips wrapping/registration in this suffix after child construction, correcting MAGIC-TICKGATE-183's no-construction wording. The chosen transport constructor stores the child only in `+44` and zeroes `+48`, as MAGIC-215 already establishes; the earlier `+44/+48` wording is also retracted for this call path.

**Confidence.** High for direct field sources and exclusions within the two bounded caller windows, with four constructor and eight admission runs producing 16 checked object states. Medium for native admission completeness; allocation/failure/exception paths, transitive external-helper effects, arbitrary aliases, AreaEffect/alternate construction and outer-Apply prehistory are outside the execution population. First native SAVE and all intervening writers are Unknown; explicit unrun predictions and reachable falsifiers are in the write-up.

**Original status.** ✔ promoted

**Evidence.** [EXP-0388](../experiments/EXP-0388-effect-construction/EXP-0388.md), `evidence/point-admission.txt`, `evidence/delivery-admission.txt`, `evidence/vectors.tsv`, `evidence/controlled-calls.tsv`, `evidence/call-boundaries.tsv`; SAV-1068, SAV-1069, MAGIC-ATTRGATE-118, MAGIC-PIC-026, MAGIC-215

## Temporary caster owner and group

Every quoted instruction is asserted byte for byte on both editions' `rom.exe`, which are identical
(162 rows, 0 mismatches). The instrument is capstone disassembly of address ranges plus direct `CALL rel32`
cross-references and displacement sweeps (`+0x70` over `L06029..L06030`, `+0x14` over `L02478..L06030`);
indirect calls are not followed.

`EXP-0443` was allocated ids `235`..`236` of `claims/magic.md` (2 ids) and spent both: `MAGIC-235`, and
`MAGIC-236`, the continuation of `MAGIC-219` that the card limit required when this ledger was rewritten as
cards. The next free `magic.md` id is `MAGIC-237`.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-235 | A temporary caster built by R0914 has owner (+0x14) and group (+0x70) zero from its constructors, no call site of its two wrappers assigns either, and the Prismatic Spray selector reads both without a null test. | High / Medium / Unknown | ● active (amended) | [EXP-0443](../experiments/EXP-0443-footprint-slot/EXP-0443.md) |

### MAGIC-235

`R0914` builds the object that states `0x0d` and `0x0e` use as a temporary caster. It allocates `0x198`
bytes and calls `R0901` (`L06031`), one of the constructors `MAGIC-219` lists for the `Unit` vtable
`L00001`. It then zeroes `+4`, appends the object to the list at `this+0x2c` (`L06032`), sets the position
from its arguments through `R0289` (`L06033`), builds a `0x1c`-byte and a `0x14`-byte member, stores the
spell at `+0x64` (`L06034`), writes `+0x88 = 0x1e` (`L06035`) as well as the bytes `+0x134` and `+0x135` (`1`), and
returns. It makes no store at `+0x14` or `+0x70`. Two wrappers set the state: `R1137` writes `0x0d` at
`L06036` and `+0x5c`, and `R1138` writes `0x0e` at `L06037` as well as the bytes `+0x60` and `+0x61`.

The zero values come from the constructors. `R0901` calls the base constructor `R0923` (`L06038`),
which stores `[ECX+0x14] = 0` (`L06039`), and the initialiser `R0185` (`L00495`), which stores
`[EDX+0x70] = 0` (`L06040`) and the defaults `+0x49 = 1` and `+0x4a = 1` (`L00821`, `L00820`).
`UNIT-OWNER-009` names `actor+0x14` the owning Player.

The wrappers have ten direct call sites: `L06041`, `L06042` and `L06043` in `R0262`; `L06044`,
`L06045` and `L06046` in `R0156`; `L06047` and `L06048` in `R1139`; and `L06049` and
`L06050` in `R0458`, where they run for a cell record whose byte `+0x2c` is non-zero and not `0x1a`
(`MOVE-088`). None of the ten sites stores the returned pointer. After each call the next instruction is a jump to
the caller's exit or loop (`L06051`, `L06052`, `L06053`, `L06054`, and for `L06048` the loop test at
`L06055`), a return (`L06056`, `L06057`, `L06058`), or, in `R0458`, a path to `L06059`, which
reloads `frame−8` over the result. At the jumps to `L00892` and at the returns the return value still holds the new object,
so it is the return value of the enclosing function. The direct callers of `R0262` (`L06060`, `L06061`,
`L01870`), of `R0156` (`L01860`) and of `R1139` (`L06062`) were read one instruction past the
call, and none uses EAX there; `R0431` returns it (`L06063`), and its callers and everything after those
one-instruction reads were not read. Nothing at the ten sites stores `+0x14` or `+0x70`, or calls `R0152` on
the new object.

`R0152(group, actor)` is the group assignment. It removes an existing membership through `R1140`
when `actor+0x70` is non-zero, appends the actor to the group list (`L06064`), stores the group at `actor+0x70`
(`L06065`) and copies `actor+0x14` to `group+0x44` (`L06066`). It has 15 direct call sites in 11 routines: `R0064`, `R0823`, `R1141`, `R0061`,
`R0066`, `R0151`, `R0062`, `R0003`, `R0432`, `R1142` and
`R1143`; none is a wrapper, a wrapper caller or `R0914`. In `L06029..L06030` seven instructions store at displacement `0x70`: the zero above, the
store and the clear in `R0152` and `R1140`, and four others in classes with other vtables
(`L06067`, `L06068`, `L06069`, `L06070`).

The selector `R0109(session, caster, primary, out, cap)` calls `R0126(caster, primary)` at `L00878`.
That routine loads `caster+0x14` (`L06071`) and reads byte `+4` of it (`L06072`), then does the same for the
primary, and indexes a table with the two bytes (`L06073`..`L04127`), with no null test. The selector then passes `[caster+0x70]`
(`L06074`) to `R0110`, whose first read of it is a comparison of the field `+0xc` (`L06075`), again with no null
test. `MAGIC-SPRAY-135` gives the route from states `0x0d` and `0x0e` to this selector.

Of the three live readings, a group or owner inherited from the script's actor or the spell's origin caster
and a fixed neutral group are not found: no store or call in the population names either. The remaining reading
is that the caster has no owner and no group when it casts. A cast of spell 14 by such a caster reads address
4 at `L06072`. That is a static prediction and was not run.

**Confidence.** High for the builder's body, the zero stores of the constructors, the ten call sites and the
two unguarded reads, each an asserted instruction read whole. Medium for the absence of a later assignment:
the population is the ten call sites, the 15 direct call sites of `R0152`, the `+0x70` sweep over
`L06029..L06030` and the `+0x14` sweep over `L02478..L06030`, which excludes the wrapper module and
`L01836`; a store through a computed pointer, a `REP MOVS` copy of an object, an indirect call and code outside
the sweeps are not covered.

**Unknown.** Whether a wrapper owner is one of the script-instant creators named in `MAGIC-SPRAY-135`; only
the state values `0x0d` and `0x0e` link them. The runtime result of spell 14 cast by a temporary caster. Whether
a state routine of the new object assigns an owner on a later tick. Where the returned pointer goes beyond the
one-instruction reads at the callers named above.

**Amended.** The selector's unguarded reads are located by `MAGIC-241`: the owner read at `L06071` in `R0126`, called at selector entry, comes before the group read named above. The rest of the claim stands.

## Slot-drawn creature casts: aim, execution and retention

Evidence is a static read of `rom.exe` (one image on both lawful installs, sha256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`); no process was run. The instrument is capstone disassembly of address ranges, direct `CALL rel32` cross-references and displacement sweeps; indirect calls are not followed. Every instruction quoted below is asserted on both editions (`evidence/asserts-en.txt`, `evidence/asserts-ru.txt`: 170 rows, 0 mismatches). `ord` is the order block at `actor+0x158` and `mover` the block at `actor+0x154`. `MAGIC-221` already records the arm table, the Teleport overwrite and the `ord+0x60 = 1` store; the claims below add the aim of each arm, the failure behaviour and the retention test. The next free `magic.md` id is `MAGIC-241`.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-237 | A slot-drawn spell is aimed by its `R0209` arm: 7 ids at the engage victim, 9 at the caster, 8 at the victim's cell, Acid Stream and Teleport at the cell next to the caster, 2 at nothing. | High / Medium | ✔ promoted (amended) | [EXP-0444](../experiments/EXP-0444-creature-books/EXP-0444.md) |
| MAGIC-238 | A drawn Acid Stream or Teleport orders a kind-9 cast at the cell one step from the caster toward the victim; Teleport's nine-cell search is overwritten by that store. | High / Medium | ✔ promoted (amended) | [EXP-0444](../experiments/EXP-0444-creature-books/EXP-0444.md) |
| MAGIC-239 | Kind-8/9 reach or facing failure selects approach rather than release; approach with a non-empty route retries, while route-search failure or the point obstacle branch can replace the pending kind. | High / Medium | ✔ promoted (amended) | [EXP-0444](../experiments/EXP-0444-creature-books/EXP-0444.md), [EXP-0497](../experiments/EXP-0497-out-of-range-cast/EXP-0497.md) |
| MAGIC-240 | `ord+0x60` is a retention flag read by the two cast install arms: zero runs the stop-and-reset at install, nonzero keeps the order armed; the eight stores of 1 found in the AI module are in creature cast selectors. | High / Medium | ✔ promoted (amended) | [EXP-0444](../experiments/EXP-0444-creature-books/EXP-0444.md) |

### MAGIC-237

`R0209(this, actor, target, spellId)` receives `target` unchanged from `R0009`'s own second argument (`L06076` reads the stack slot `+0x20`, `L01739` calls R0209). After a non-null `Spellbook::Get` (`MAGIC-221`) its 28-entry table at `L05156` selects one of six arms. Each arm's aim, read from its instructions (`evidence/spell-arms.tsv` lists the arm beside each spell's name, Max Range and Defensive column):

- Arm `L05158`, ids 1, 11, 13, 14, 20, 27, 28 (Fire Arrow, Drain Life, Lightning, Prismatic Spray, Stone Curse, Curse, Slow): `R0018(actor, target, spell)` with the engage victim (`L05158`..`L06077`).
- Arm `L05159`, ids 5, 6, 10, 15, 16, 18, 22, 23, 24 (the Protections, Heal, Invisibility, Shield, Bless and Haste; `evidence/spell-arms.tsv` names each id): `R0018(actor, actor, spell)`. The arm passes the caster twice (`L06078`, `L06079`), so the caster is its own target (`L06080`, a call of R0018).
- Arm `L05160`, ids 2, 3, 7, 8, 12, 17, 19, 21 (Fire Ball, Wall of Fire, Freezing Cloud, Poison Cloud, Light, Darkness, Wall of Earth, Meteor Storm): a kind-9 order at the victim's packed cell. `R0019` (reading the 16-bit word at `+2`) reads it from the victim's position object (`L05160`..`L06081`), `ord+0x3c` takes it (`L06082`), and the shared tail stores `ord+0x30` and `ord+0x14 = spell+9` (`L06083`..`L06084`).
- Arm `L05161`, id 9 (Acid Stream), and arm `L05162`, id 26 (Teleport): a cell next to the caster (`MAGIC-238`).
- Arm `L05163`, ids 4 and 25 (Fire Sacrifice, Control Spirit): no order, only `ord+0x60 = 1`.

So Shield, Bless, Haste and Invisibility are aimed at the caster; Darkness at the victim's cell; Stone Curse at the victim; Acid Stream at the cell of `MAGIC-238`. None of the 28 arms is aimed at an ally. The ally search lives in `R0018` and runs only for a null target (`L06085`/`L06086`: a null test of the target and a jump to `L06087` on non-zero); it passes 1 or 0 by the spell's cached Defensive byte (`L06088`, a zero test). The caster arm never passes a null target. The victim arm's seven ids all have an empty Defensive column (`EXP-0067` catalogue, `Defensive=-1`), so a null target there would take the hostile search, not the ally one. Given the catalogue's Defensive column and a non-null target, the ally-selecting branch is not taken for any of the 28 slot-path ids. Light (id 12) and Teleport (id 26) carry a Defensive value; Light still goes to the victim's cell and Teleport to its own arm.

**Confidence.** High for the arm table (read off both roots, identical), each arm's aim and the single-push structure of the caster arm; the seven, nine, eight and two-id counts are the table's own. Medium for the caster being the whole target set of a Defensive spell: the arms were read whole, but `R0018`'s ally search was read only to the branch that selects it. The Defensive column values come from committed catalogue evidence, not from a fresh read of Data.bin.

**Unknown.** The cell arms (`L05160`, the tail at `L05161`) read `target+0x10` and call `R0051` with no null test, so a null target with a drawn cell spell would read low memory. Of the fourteen direct call sites of `R0009`, nine follow a zero test of the passed value (`L01989`, `L06089`, `L00586`, `L02072`, `L02073`, `L00842`, `L01990`, `L01708`, `L01991`), two supply a null in a branch the preceding zero test and jump on equal makes unreachable (`L06090`, `L00333`), `L00336` compares with a frame-held value, `L01992` passes the working target that `R0009` has just tested nonzero, and `L01988` (command state 3) passes `ord+0xc` with no test in its routine. Whether `ord+0xc` can be zero there was not traced.

**Amended.** `AI-786`: the caster is the whole target set of a Defensive spell only within `R0209`; `R0394` aims a Defensive spell at one drawn unit of the caster's own Player, possibly the caster (Medium).

**Evidence.** [EXP-0444](../experiments/EXP-0444-creature-books/EXP-0444.md), `evidence/asserts-en.txt`, `evidence/listing.txt`, `evidence/spell-arms.tsv`

### MAGIC-238

Both ids end at the shared tail `L05161`. It calls `R0051(plane, caster, victim)` (`L05167`), which classifies the direction from the caster's position to the victim's into one of eight and returns it in the top three bits of the returned byte (`L06091` clears bit 0 and `L06092` shifts left by 4; `L06093` shifts right by 5 and leaves 0..7). The tail adds the caster's cell bytes (`R0299` x, `R0300` y) to the step bytes `plane+0x58eb0+dir` and `plane+0x58eb8+dir` (`L06094`, `L06095`), stores kind 9 (`L06096`) and the word `(y << 8) + x` at `ord+0x3c` (`L05168`), then `ord+0x30 = spell` (`L06097`), `ord+0x14 = spell+9` (`L06084`) and `ord+0x60 = 1` (`L06098`). The plane initialiser `R0116` stores the step tables at `L00472`..`L00473`: dx = 0, 1, 1, 1, 0, -1, -1, -1 and dy = -1, -1, 0, 1, 1, 1, 0, -1. Every step is one cell, so the aimed cell is adjacent to the caster; when the victim stands one cell away on one of the eight lines it is the victim's own cell. The reach byte is the Max Range column: 3 for Acid Stream, 1 for Teleport.

Teleport's arm (`L05162`) first reads the victim's and the caster's packed cells and calls `R0167` (`L06099`). When the result is above 2 it scans the nine cells around the victim, (-1..+1, -1..+1), with `R0144(caster, cell)` (`L06100`) and, on the first cell that passes, stores kind 9, that cell, the spell and the reach (`L06101`..`L06102`). Every path then reaches `L05164`, falls into the tail and executes the store at `L05168`, which replaces `ord+0x3c`. The scan therefore cannot change the final order's cell. The arm contains no call to `R0179` (`MAGIC-221`).

**Confidence.** High for the tail, the overwrite and the step tables (complete-body read, instruction assertions on both roots, `R0051` read whole). Medium for the eight-way meaning of the direction byte: its sector boundaries were read as branches on the signed deltas and not tabulated against positions.

**Unknown.** What `R0167` and `R0144` return was not read; it does not affect the final cell. What the Teleport application does with the final cell is `MAGIC-TELEPORT-174`'s territory. The tail adds one step to the caster's packed cell with no clamp or passability test (`L06103`..`L05168`); edge wrap and the effect of an out-of-map cell were not read.

**Evidence.** [EXP-0444](../experiments/EXP-0444-creature-books/EXP-0444.md), `evidence/asserts-en.txt`, `evidence/listing.txt`, `evidence/spell-arms.tsv`

**Amended.** By `MAGIC-714`: the two cell adds are 8-bit (`L22029`, `L22030`), so cell 0 with step −1 gives 255, and no compare sits between the adds and the store `L05168` (the bodies of the called helpers are not read).

### MAGIC-239

The order machine `R0016` selects the kind arm only while order+9
is zero. Kind 8 at `L00108` bypasses distance and facing for self-target;
otherwise `R0041` gates installation at `L06105`. A false result
calls actor approach `R0042` at `L06107`. Kind 9 at `L05042`
uses `R0086`; a false result calls point approach `R0087`
at `L06112`. Their exact metrics are MAGIC-REACH-179 and
MAGIC-REACH-180. Forty-nine original-instruction controls in EXP-0497
stop at approach or install and corroborate these branches without a
service stub.

`R0042` passes the target and order reach to `R0043`.
Non-centred caster position calls the step-follow helper. At a centre,
distance within reach selects a direction/turn request and returns;
distance above reach selects path work. The path stores mover+0x7c
from the target pointer argument at `L13495/L01899`; reach is the
separate byte compared at `L00580`. AI-373 covers the subsequent
search, list and step preparation.

`R0087` passes cell and reach to `R0178`. Non-centred
caster position calls the step-follow helper. At a centre, whole-cell
distance within nonzero reach requests direction/turn and returns before
path search; distance above reach reaches path work. Both wrappers store
progress 3 and order+0x15 = 0 if the position centre predicate returns
zero, and end with actor action 1. Progress arm 3 can clear progress at
the next centre, allowing the kind arm to be evaluated again.

Complete point helper `R0178` also contains an obstacle branch.
After a centred out-of-range case reaches dynamic-route refresh, a blocked
candidate footprint and a nonzero external `R0402` verdict reach
a direction comparison. Wrong facing writes pending kind 10 at
`L13340`; matching facing writes pending kind 0 at `L13496`.
These local stores do not clear the parent cast state or queued Spell.

Route-search failure is a second path that replaces the pending kind. The
point helper stores mover+0x98 = 1 at `L01720` when `actor+0x168` is zero
after its full search `R0053`; the actor helper stores it at
`L00161` when the static path list is empty (AI-373). AI-373 also names
the near search `R0055`, an external callee, as a setter. The
executor epilogue is the flag's sole consumer (AI-ROUTE-045). For an
`actor+0x50` other than 1, 0xa and 0x17 it stores ord+0x08 = 0 at
`L00114` and calls reacquisition `R0004`, which writes kind 6, 0xb
or 0 (AI-350). The manual setters write parent state 0xd/0xe at
`L13497/L13498`, so an admitted manual cast whose route search fails
loses its pending cast kind in the same executor pass. The four complete
approach/wrapper bodies are the bounded store population; external callees
are not covered by that negative. MAGIC-253 establishes the ordinary manual
parent reissue and progress preservation.

The body of `R0268` has no range/facing test and its mage mana
refusal remains MAGIC-CADENCE-127's retained retry contract. This does
not close additional checks in its callees or the unit-tick gates.

**Confidence.** High for the selected gate branches, four complete
approach/wrapper bodies' direct stores, the conditional obstacle writes and
the two route-failure flag stores. The flag's consumer is the published
High AI-ROUTE-045 and AI-350 contract, not re-read here. Raw disassembly
and finite original-instruction execution exclude immediate install at the
selected distant non-self gates. Medium for approach, re-evaluation and
eventual movement as gameplay: path services, turn/step helpers and native
scheduling are not executed. The obstacle verdict is an untraced call, not
a claim that every blocked destination reaches this branch; which
destinations leave the route search empty is not established either.

**Unknown.** Native arrival and release, repeated path failure, sound/text,
removed or dead targets, the obstacle verdict and multi-tick parent outcome.
After a route failure, whether the next parent state-0xd/0xe evaluation
reissues kind 8/9 over the reacquisition order, or `R0004` leaves the
command state, is not established. A read of `R0004`'s `actor+0x50`
stores and of the parent evaluation's caller cadence, or a native trace of
order+0x08 and `actor+0x50` across ticks after a failed search, would settle
it. Whether cast-admission callees or unit-tick gates add range, facing or
owner checks remains unclosed. No whole-image absence is claimed.

**Amended.** The former mover+0x7c reach operand is corrected to the target
pointer; the non-centred branch reads caster position, not target position.
The unconditional pending-kind-retention consequence is narrowed by two
paths: route-search failure through mover+0x98 and the point obstacle
branch. The ordinary failed reach still selects approach, not immediate
release. The two correction entries preserve the former
wording; the kind-8 metric is independently MAGIC-REACH-179.

**Evidence.** [EXP-0444](../experiments/EXP-0444-creature-books/EXP-0444.md),
[EXP-0497](../experiments/EXP-0497-out-of-range-cast/EXP-0497.md),
`evidence/instructions.tsv`, `evidence/orders.tsv`.

### MAGIC-240

Both cast install arms read `ord+0x60` after installing the cast. The kind-8 arm stores progress 2, `actor+0x54 = 0x0d`, `actor+0x5c` = target, `actor+0x64` = spell and `ord+0x5c = 1` (`L00034`..`L00035`), then loads `ord+0x60` (`L06124`) and, when it is 0, calls `R0401` (`L06125`); a nonzero value jumps to the common tail (`L06126`, a jump to `L00010` on non-equal). The kind-9 install `R0013` stores progress 2, state `0x0e`, the cell bytes at `actor+0x60`/`+0x61`, the spell and `ord+0x5c = 0` (`L00036`..`L00037`), tests `ord+0x60` at `L06127` and jumps to its exit (`L06128`) when it is nonzero. Its zero path holds the same stop and reset stores inline (`L06129`).

`R0401` (read whole) stores `ord+0x14 = actor+0x12c`, `ord+0x60 = 0`, `mover+0x7c = 0` and `actor+0x54 = 0`, then `actor+0x50 = 0x0c` (`L06130`), `ord+8 = 0` (`L06131`) and `ord+0x50 = 1` (`L06132`). It does not store `ord+9`, `actor+0x5c`, `actor+0x64` or `ord+0x5c`. With `ord+0x60 == 0` the install therefore clears the order kind and the actor state in the same call and leaves progress 2 behind. The next pass takes progress arm 2 (`L00093`), which writes `actor+0x54` as 0x0d when `ord+0x5c` is nonzero and 0x0e otherwise (`L00093`..`L06133`), so the actor re-enters the cast state with the fields the install left. With `ord+0x60 != 0` the order kind survives the install, and after the cast completes (progress cleared at `L00095`) the kind arm runs again for the same order.

The stores of the literal 1 at displacement `0x60` over the whole image (`evidence/scan-disp60-store1.txt`, only the immediate 32-bit store forms at `+0x60`) number ten, none of them a register-source store: `L06134` and `L06135` outside the AI module (the second stores to a stack local), and eight in the bodies of creature cast selectors, `L06098` (`R0209`), `L00061` and `L00063` (`R0015`), `L06136` and `L06137` (`R0113`), `L06138` (`R0393`), `L06139` and `L06140` (`R0394`). The stores of zero at `ord+0x60` read are `L06141`, `L06142` and `L06143` in `R0401` and `L06129` in the inlined reset of `R0013`.

`MAGIC-CADENCE-126` and `MAGIC-CADENCE-127` already describe retained order casts and the progress-arm retry; this claim adds the flag that makes an order retained. A creature's drawn cast is therefore a retained order. Between AI slots the same cast order is re-armed and executed again after each completed cast, until another writer replaces the order (`AI-376`).

**Confidence.** High for the reads, the two arms' branch, `R0401`'s stores and the ten literal stores (complete-body reads and a whole-image displacement sweep for the stores). Medium for the retained-repeat consequence: it composes the arm, the progress arm and the unit tick's state dispatch (`MAGIC-CADENCE-127`) and no run was observed.

**Unknown.** Register-source stores to `ord+0x60` are outside the sweep: `L01143`, a 32-bit store of a register value at `+0x60`, in `R0305` is one that `AI-FOLLOWHEAL-118` cites, and its register value was not traced. Readers of `ord+0x60` outside the three sites named were not enumerated, so "the arms" is the population read, not a census. Stores of other nonzero values were not swept. Which value player-issued cast orders leave in `ord+0x60` was not traced.

**Amended.** The last Unknown is answered: both manual cast setters store `ord+0x60 = 0` (`MAGIC-253`, `AI-489`), so a player's cast order runs one cycle. The grades and the other Unknowns stand.

**Evidence.** [EXP-0444](../experiments/EXP-0444-creature-books/EXP-0444.md), `evidence/asserts-en.txt`, `evidence/listing.txt`, `evidence/spell-arms.tsv`

## Fire_Ball burst remainder

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-245 | Fire_Ball's transport target point is the footprint centre minus one sub-unit per axis for a target of size above 1 (`L06144`), and the cell centre of the cast's x and y bytes for a null target (`R0289`). | High / Medium | ● active (amended) | [EXP-0453](../experiments/EXP-0453-shot-burst/) |
| MAGIC-246 | The area effect's size byte `+0x49` is spell parameter 9 (1 for Fire_Ball), so the blast arm `R0630` applies the blast to cells -size to +size on both axes: a 3 x 3 area for Fire_Ball. | High / Medium | ● active | [EXP-0453](../experiments/EXP-0453-shot-burst/) |
| MAGIC-247 | The Ballista's weapon spell in the EN data is Fire_Ball with value 40 (Catapult: 70), taking the weapon-spell path and not a cast divert. | High / Medium | ● active | [EXP-0453](../experiments/EXP-0453-shot-burst/) |

### MAGIC-245

- Branch on the target's size byte (target slot `+0x1c`, `L06145` to `L06146`; `evidence/disasm-rider-position-L13150.txt`). Above 1: per axis, word = cell * 256 + fine + (size - 1) * 128 - 1 (`R0862` for x, `R0863` for y, a mask with 0xffff and a subtraction of 1), unpacked by `L06144` into cell (high byte) and fine (low byte); the packed word at `+2` is rewritten and the dword at `+8` stays from the earlier copy `R1010` (`evidence/disasm-centre-L06144.txt`, `evidence/disasm-size-offset-R0862.txt`). That is the centre of the size x size footprint minus one sub-unit.
- Null target (`L06147`): `R0289(position, x byte, y byte, global L04624)` gives cell (x, y), fine x and y 128 and the dword at `+8` = the global (`evidence/disasm-null-target-point-R0289.txt`). A point cast takes the bytes from the actor's `+0x60` and `+0x61` (call `L00008`, `evidence/disasm-point-cast-L13151.txt`).

**Confidence.** High for the arithmetic of both branches (instructions); Medium that a shot reaches the null branch only through a point cast: callers of `R0003` were read in `EXP-0441` and here only for the point cast.

**Unknown.** A saved Fire_Ball with a multi-cell or null target; none was read.

**Amended.** `MAGIC-449` narrows the footprint-centre wording to a unit at rest (fine 128): the word is P + (n-1)*128 - 1 with the unit's own fine, it wraps mod 65536 per axis, and a size of 0 is not adjusted. The point is handed to the AreaEffect of an area spell (`MAGIC-450`), not to a transport as a destination (`MAGIC-293`).

### MAGIC-246

- The constructor call `R0652` at `L06148` receives spell parameter 9 (`push 9` at `L05103`) and stores it as the size byte `+0x49`; duration `+0x4c` = parameter 11 shifted left by 4 (`evidence/disasm-area-effect-ctor-call-L13152.txt`). Fire_Ball's row has parameter 9 = 1 (`EXP-0432` `evidence/spell-pictures.txt`).
- The tick `R0629` takes the blast arm `R0630` when the stage tests `R0631` and `R0632` fail (`ANIM-114`). `R0630` sends the burst message (`L03054`, `evidence/disasm-effect-sender-R0635.txt`), applies `R0267` to the cells from -size to +size (calls at `L05407`, `L05408`, `L05409`) and sets the reap flag (`L03056`) (`evidence/disasm-blast-arm-R0630.txt`, `evidence/disasm-area-tick-R0629.txt`).
- The client's 3 x 3 registration is constant (`ANIM-123`), so a customised parameter 9 would change the simulated area and not the client's registration.

**Confidence.** High for the parameter flow and loop bounds (instructions); Medium for the per-cell effect `R0267`, not re-read here.

**Unknown.** Parameter 9 for spells other than Fire_Ball.

### MAGIC-247

- `EXP-0428` `shot-classes.csv`: Units row 27 (Ballista, class "Catapult 2", Projectile 6, charge 2, relax 50, ShootDelay 0) has weapon `Boulder Thrower{castSpell=Fire_Ball:40}`, `weapon_spell` true and `cast_divert` false; the Catapult (row 26, Projectile 5) has `Fire_Ball:70`. The EN weapon-spell table of `EXP-0191` lists the same two rows.
- Both therefore reach the Fire_Ball rider path of `ANIM-115`.

**Confidence.** High for the EN data: table rows of the EN `Data.bin`. Medium for the RU rows, which these files do not list.

**Unknown.** The RU weapon spells; none were read here.

## Prismatic Spray caster pointers, heading and facing

Evidence is a static read of `rom.exe` (one image on both lawful installs, sha256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`); no process was run. Every quoted instruction is asserted on both editions (`evidence/listings/asserts-en.txt`, `evidence/listings/asserts-ru.txt`, 0 differences). `EXP-0452` was allocated ids `241`..`244` of `claims/magic.md` and spent `MAGIC-241`..`MAGIC-243`; `MAGIC-244` is unused.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-241 | A spell 14 cast by a R0914-built caster reads the null owner +0x14 unguarded in R0126, called at selector entry before the group read and the empty-list test; a null primary faults earlier. | Medium / Unknown | ● active | [EXP-0452](../experiments/EXP-0452-area-cost/EXP-0452.md) |
| MAGIC-242 | The Prismatic Spray heading is an 8-way multiple of 0x20 from the signs and a 2:1 magnitude test of the fine centres, each P + (n-1)*128 including the sub-cell; the selector ranks by edge gap and turn cost. | High / Medium | ● active (amended) | [EXP-0452](../experiments/EXP-0452-area-cost/EXP-0452.md) |
| MAGIC-243 | No facing test is found in the three routines read (R0268, R0269, the selector); book and scroll casts are gated upstream by executor row 8 or 9 and a weapon cast by rows 5 and 6, not row 2 (Medium). | High / Medium / Unknown | ● active | [EXP-0452](../experiments/EXP-0452-area-cost/EXP-0452.md) |

### MAGIC-241

Actor states `0x0d` and `0x0e` call `R0268`. For id 14 (`L03028`, a compare with 0xe) the code calls `R0904`, which reads no pointer, then `R0269`, which selects the item arm (`caster+0x68` non-zero) or the book arm (`R0253`) and calls the selector `R0109` (`L06149`) with the cap. The delivery test of `MAGIC-DELIVERY-170` takes the branch for id 14, so the early return at `L06150` for a caster with `+0x3c == 0` is not reached.

A caster built by `R0914` has `+0x14 = 0` (`L06039`), `+0x70 = 0` (`L06040`), `+0x3c = 0` (`L06151`) and health `+0x94 = 0x1e` (`L06152`); `MAGIC-235` records that no site assigns owner or group. The selector reads in this order:

1. `[primary+0x158]` at `L06153`: a null primary (state `0x0e`) faults here, address `0x158`;
2. `R0126(caster, primary)` at `L00878`, which reads `[caster+0x14]` at `L06071` and then `[owner+4]` at `L06072`: with a null owner it faults at address `4`, with no test;
3. `[caster+0x70]` passed to `R0110` at `L06074`, whose first read is `[group+0xc]` at `L06075`: a second fault site, not reached after the first;
4. the empty-list return at `L06154`, after all of these.

The three frames read (`R0269`, the actor tick `R0037`, the teardown `R0208`) have FuncInfo with nTryBlocks 0 (`evidence/listings/tryblocks.txt`).

**Confidence.** Medium: the stores of zero and the read order are asserted instructions on both roots; the fault is a static prediction, since no cast was run and shipped scripts contain no spell-14 instant (`MAGIC-SPRAY-135`). Unknown for a caster created any other way, and for any exception filter outside the three frames.

**Unknown.** Whether a script cast of spell 14 is ever built in play. What the process does on that fault.

**Evidence.** [EXP-0452](../experiments/EXP-0452-area-cost/EXP-0452.md), `evidence/listings/rom-selector.txt`, `evidence/listings/rom-spray.txt`, `evidence/listings/rom-caster.txt`, `evidence/listings/tryblocks.txt`

### MAGIC-242

`R0051(caster, candidate)` calls `R0862` and `R0863` for each object (`L06155`..`L06156`). Each returns the fine point P from the position record (`R0165`, `R0166`) plus `(n-1) << 7` for the footprint size n (`L06157`, `L06158`), so a multi-cell footprint is measured from its centre and the sub-cell bytes are included (`MOVE-087`). The two differences feed a sign test and a 2:1 magnitude test (a comparison of the two magnitudes and a doubling of one, `L06159`..`L06160`), giving a raw index 0..15; the tail (`L06161`..`L06092`) adds 1 when non-zero, clears bit 0 and shifts left 4. The heading is therefore one of eight bytes, multiples of 0x20; a fractional offset moves it only through the sign and the 2:1 comparison.

`R0115(facing, heading)` returns the absolute byte difference folded to at most 0x80. The selector score is `((edgeDistance << 8) + turnCost) & 0xffff`, with the edge gap from `R0036` and the facing byte `[caster+0x154][0]`. Edge distance dominates; turn cost breaks ties. It is a ranking term, not a gate (`MAGIC-243`).

**Confidence.** High for the heading formula, the fold and the score form: asserted instructions. Medium for the edge-gap routine's footprint handling, read only through its call.

**Unknown.** The body of `R0036` is listed (`rom-heading.txt`, `R0036`..`L06162`) but its footprint handling was not decoded. Whether the 16-bit mask wraps in play.

**Evidence.** [EXP-0452](../experiments/EXP-0452-area-cost/EXP-0452.md), `evidence/listings/rom-heading.txt`, `evidence/listings/rom-fine.txt`

**Amended.** `MAGIC-736` reads `R0036` to its return: a footprint larger than one cell is measured from its nearest cell (centre distance less `(n1+n2) << 7` per axis, floored at 0). The Medium clause for the edge gap's footprint handling and the matching Unknown are answered there; the heading formula, the fold and the score form stand. `AI-813` states the same arithmetic of `R0036`; `MAGIC-736` adds the nearest-cell form.

### MAGIC-243

`R0268`, `R0269` and the selector `R0109` contain no compare of the facing byte against a heading with a branch to a refusal on any arm; the only use is the turn cost of `MAGIC-242`. The gates are upstream:

- book and scroll casts: executor row 8 (`L00108`, unit target; `R0041` is skipped when the caster is the target) or row 9 (`L05042`, point target; `R0086`), installed by the setters at `R0011` and `R0012` (opcodes `0x1e`, `0x1f`, `0x25`, `0x26`). `R0041(world, actor, target, range)` requires the facing byte `[actor+0x154][0]` to equal the bearing from `R0051` and an edge gap within range;
- weapon and caster-item casts (state 3 to `0x0d` at `L05238`, `L05239`): attack rows 5 (`L00101`) and 6 (`L00581`) call `R0041` and install action 3; row 2 (`L06163`) installs action 3 with no `R0041` call.

**Confidence.** High for the absence in the three routines, read over the listed bodies (`rom-spray.txt`, `rom-selector.txt` through `L06164`, the only facing-byte reads being the two turn-cost sites) and for the gates of rows 5, 6, 8 and 9: asserted instructions. Medium for any facing test outside those three routines. Medium for the arm-to-row mapping, composed from the setters and the actor slot.

**Unknown.** Which code issues pending order 2. Callers of the setters other than those read.

**Evidence.** [EXP-0452](../experiments/EXP-0452-area-cost/EXP-0452.md), `evidence/listings/rom-cast-states.txt`, `evidence/listings/rom-setters.txt`, `evidence/listings/rom-death.txt`, `evidence/listings/rom-heading.txt`

## Control Spirit template, difficulty and the item-cast route

Evidence is a static read of `rom.exe` (one image on both lawful installs, sha256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`) and of `Data.bin` from `world.res` on each root; no process was run. Every quoted instruction is asserted on both editions (`evidence/anchors.tsv`, 105 anchors, 0 differences).

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-249 | The Control Spirit arm builds the new actor from the first Units row named `Ghost`; the corpse supplies seven listed stores and the row the rest; EN and RU rows are identical. | High / Medium | ● active | [EXP-0464](../experiments/EXP-0464-control-spirit/EXP-0464.md) |
| MAGIC-250 | The mission difficulty is not applied to the raised actor by the arm or by the constructor chain; only the corpse's copied to-hit and defence words can carry it. | Medium | ● active | [EXP-0464](../experiments/EXP-0464-control-spirit/EXP-0464.md) |
| MAGIC-251 | The item entry reaches the Control Spirit arm for id 25; the arm consumes the corpse before placement, finds it by cell, never reads or writes the target object and leaves the corpse on the dead list. | High / Medium | ● active (amended) | [EXP-0464](../experiments/EXP-0464-control-spirit/EXP-0464.md) |
| MAGIC-252 | No authored Data.bin weapon or item, no executable shop weapon-spell table entry and no raw-scanned file carries spell id 25 on EN or RU; a shop-generated Scroll or Book can. | Medium | ● active | [EXP-0464](../experiments/EXP-0464-control-spirit/EXP-0464.md) |

### MAGIC-249

**The raised actor is the first exact-name Units row `Ghost` plus seven stores from the corpse.** The arm pushes the `CString` built from the literal at `L05127` (`Ghost` on both roots) and calls `R0501` (`L03125`). The constructor reaches `R0184(name)`. A name of length zero skips the loader. The loop runs the Units ordinals from `0x1a` upward, skipping `0x1c`..`0x3e`, and compares the name to the row name at `row+4` with the CRT string compare, exact and case-sensitive (`R0751`); the probe's name match is case-sensitive as well and finds the same single row. The first match wins; its ordinal goes to `+0xc` and its row to `+0x3c`. The Humans table is not consulted. The Units table has 118 entries; the names `Ghost`, `Ghost.2`, `Ghost.3` and `Ghost.4` are adjacent entries, and the exact name selects only the unsuffixed one, which is also the loader's first match. The row has 55 parameters and empty equipment strings. The whole Units table (118 rows) is identical on EN and RU.

From the corpse the arm makes seven stores: reaction as `corpse/2 + 1` (`+0x86`), Mind (`+0x88`), Spirit (`+0x8a`), health maximum as `corpse/2` (`+0x96`), health set equal to it (`+0x94`), the first 16-bit word at `+0xa6` and the first 16-bit word at `+0xbe`. Both are 16-bit moves, so only the first word of each live block is copied. `+0xa6` is the to-hit block and `+0xbe` is the defence block; the corpse's defence word was already halved by the first dying tick (`L04104`, a signed shift right by 1). The owner (`+0x14`) is set to the caster's owner after placement. The arm reads no spell power. The new actor is registered in the global actor list and the owner's list, and is added to a new `0x48`-byte group object that is added to the owner's list.

**Confidence.** High for the resolution rule, the Humans exclusion, the copied fields and the EN and RU row identity: each is a named instruction (`evidence/anchors.tsv`) or a census row (`evidence/controlspirit.txt`). Medium for the claim that every other stat comes from the row: the `R0184` to `R0180` row streaming is taken from earlier experiments and was not re-read here.

**Unknown.** Whether code other than the arm reaches `Ghost.2` to `Ghost.4`. What the later words of the two blocks hold for the raised actor.

**Evidence.** [EXP-0464](../experiments/EXP-0464-control-spirit/EXP-0464.md), `evidence/controlspirit.txt`, `evidence/anchors.tsv`, `evidence/exe.tsv`

### MAGIC-250

**No difficulty adjustment is applied to the raised actor in the arm or in the constructor chain.** The ALM spawner `R0151` applies the difficulty after its own `R0501` call (`L06165..L06166`), reading the session value at `[[L00285]+0x84]`: value 1 scales health maximum, value 3 adds `0x32` to the `+0xa6` and `+0xbe` words and scales health maximum, value 2 does nothing. The Control Spirit arm contains no read of that field; its `L00285` loads are the dead-list reads. The direct-call closures searched (`tools/ghidra/ConeNameRefs.java`, argument `L00285`, each root expanded separately) start at `R0501` (294 functions) and at `R0976`, `R0932` and `R0979`, which are actor vtable `L00001` slots `+0x3c`, `+0x40` and `+0x54`, plus `R0850` (136); none contains an instruction that names `L00285` (`evidence/closures.txt`). The arm's other callees were not searched for `L00285`: `R1145` (about 36 functions in its closure alone, among the 329 that closure holds), `R0059`, `R0411`, `R0032`, `R0149`, `R0198`, `R0152`, `R0044` and `R0063`; the vtable slots of `R0037` and `R0654` were not searched either. A reader that reaches the field through another base register or a copied pointer would not be seen by an instruction search on the global's address.

**Confidence.** Medium. The closures follow direct calls only, with 61, 15 and 36 computed sites not followed in the three large ones, and the search population is the one listed above. Because the corpse's own to-hit and defence words are copied, a corpse that was itself spawned under difficulty 3 passes that adjustment on.

**Unknown.** Computed call sites in the closures. The callees and vtable slots not searched. Whether any later tick rescales a raised actor.

**Evidence.** [EXP-0464](../experiments/EXP-0464-control-spirit/EXP-0464.md), `evidence/closures.txt`, `evidence/anchors.tsv`

### MAGIC-251

**An item cast of spell id 25 reaches the arm, and the arm body does not read or write the target object.** `R0002` refuses only spell id 14 (`L06167`, a compare with 0xe) and otherwise calls `R0003(caster, target, 0, 0)`. Control Spirit's two damage parameters are -1 on both roots, so the damage gate takes the no-damage jump table, whose entry 25 is the arm (`L05128`); id 25 is the only id that dispatches there on both roots. Two callers reach `R0002`: `L00007` in the actor tick (caster item state `0xd`, target at `+0x5c`) and `L03045` in the melee strike `R0246` (fighter rider). Both pass target and caster as pointers. After the call the tick path clears `+0x64` and `+0x68` and sets `+0x58 = 7`, and the tick path deletes the objects at `+0x64` and `+0x68` through a virtual deleting call; nothing in the range `L06168..L06169` reads `+0x5c`; the melee path reads `target+0x94` and calls `R0561` and a virtual method at `+0x64`, and the strike requires damage above zero and a living target (`L06170..L06171`), so the target is not the consumed corpse. The arm selects the corpse by cell: the first actor on the dead list with stage `+0x13c == 2` whose packed cell word equals the target cell (`R1146`), the target cell being built in the entry's prelude (`L06172..L06146`) from the target position, which reads `target+0x10` and calls the virtual method at `+0x1c` (`R0863`, `R0862`), or from x and y when the target is null. The arm body itself never reads or writes the target object. A stage-2 corpse released its cells at teardown (`HERO-DEATH-026`), so a living actor can share its cell.

The arm stores health `-10001` and stage `5` into the corpse first (`L06173`, `L06174`), then constructs and places. Placement `R1145` is called with radius zero: it tries only the corpse's own cell. If placement fails, the new actor is deleted and the arm exits; the corpse stays consumed and nothing is raised. The `0x198`-byte allocation is null-tested at `L06175`, and that test skips only the constructor, so a null `this` would reach placement (`L06176..L06177`). The allocator `R1147` was not read, so whether it can return null is Unknown.

The arm does not unlink the corpse: none of the direct-call closures of the arm's callees contains a call to the list unlink `R1133` other than the group re-link under `R0152`, and the decay routines `R0867`, `R0860` and `R0208` contain none either (`evidence/closures.txt`). The dead list is saved whole (`SAV-DOC-053`); `SAV-DEADLOAD-127` and `SAV-DEADLOAD-128` already record stage-5 corpses and this route as a stage cause.

**Confidence.** High for the dispatch, the id-14-only refusal, the cell selection, the order of effects, the pointer use after the call and the placement-failure exit: each is a named instruction. Medium for the dead-list persistence, which is an absence over direct-call closures with computed sites not followed, and for the allocation-failure path, whose allocator was not read.

**Unknown.** Whether a script reads the dead list. Whether placement at radius zero fails in ordinary play (the blocking planes were not enumerated).

**Evidence.** [EXP-0464](../experiments/EXP-0464-control-spirit/EXP-0464.md), `evidence/anchors.tsv`, `evidence/closures.txt`

**Amended.** `MAGIC-539`: its Unknown on placement at radius zero is narrowed at Medium.

### MAGIC-252

**The searched population (Data.bin census, executable shop tables, raw scan) carries no spell id 25.** The census read the cells of eleven Data.bin collections on both roots. It found 48 `castSpell` cells (46 in Humans, 2 in Units); the Magic collection's one `castSpell` occurrence is a definition entry, not a cell. Each resolves by name to a Spells ordinal, with 0 unresolved and 0 naming ordinal 25. The string `Control Spirit` occurs once per root, as the Spells row itself. The authored MagicItems collection (49 rows) carries no `castSpell` cell. The shop weapon-spell tables in the executable at `L06178` list spell ids 20 and 11 (flagged) and 1, 13, 14, 20 and 11 (unflagged), none 25. The table words and their two reading sites are asserted in `evidence/controlspirit.txt` and `evidence/anchors.tsv`. A raw ASCII scan of every file under both install trees (139 EN, 42 RU), case-insensitive, finds the identifier form `control_spirit` only in the executable, and the display form `Control Spirit` in the Data.bin container `world.res` on both roots and in the EN `Map Editor.exe` (`evidence/controlspirit.txt`). Shop-generated Scrolls (spell ids 1 to 27) and Books (a per-school set that includes 25) can carry id 25 within the shop price window (`SHOP-CONSUME-073`); those are not an authored population and were not bounded per shop.

**Confidence.** Medium: a bounded census of authored Data.bin cells, tables in the executable and a raw string scan. Saves, the compressed ALM and LM containers and script content were not read, so an id-25 reference there is not excluded; the shop generator's per-shop admission of id 25 was not decided.

**Unknown.** Which shops admit an id-25 Scroll or Book under their price cap. Whether a compressed ALM or LM container, a save or a script gives a weapon or item id 25.

**Evidence.** [EXP-0464](../experiments/EXP-0464-control-spirit/EXP-0464.md), `evidence/controlspirit.txt`

## Manual cast retention and parent reach reload

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-253 | Admitted manual actor/point setters clear order+0x60; parent states 13/14 reissue kind 8/9 and reload stored Spell+9 without changing the progress byte or that flag. | High | ✔ promoted | [EXP-0497](../experiments/EXP-0497-out-of-range-cast/EXP-0497.md) |

### MAGIC-253

The admitted non-null Spell branches of `R0011` and `R0012`
write EBX to order+0x60 at `L13499` and `L13500`. EBX is zeroed at the
function heads `L13501` and `L13502`. The 67 instructions between each
head and its admitted slice contain no EBX writer and five calls, which are
assumed to preserve EBX by the callee-saved convention. The store therefore
replaces both zero and nonzero previous values with zero. Their
target/Spell/range and progress boundary is otherwise the contract AI-356
establishes.

`R0008` dispatches parent states 13 and 14 through the table at
`L00322` to `L01993` and `L13503`. With a non-null actor target,
state 13 calls `R0018`, whose non-null branch writes kind 8 and
loads reach from Spell+9 at `L05040/L00075`. State 14 writes kind 9
and loads the same byte at `L13504/L13505`. These reached parent paths
leave order+9 and order+0x60 unchanged.

Each setter slice is entered with the EBX value that the executed head
`xor` leaves from a nonzero sentinel. A sentinel-entered control per form
stores the sentinel at order+0x60, so the stored value is the register, not
a constant. Eighteen original-instruction cases use both setter forms,
previous flag values 0/1/7 and progress 0/2/3. The setter copies Spell+9 =
33 to order+0x14. Spell+9 is then set to 35 before the first and 31 before
the second complete parent execution; order+0x14 reads 35 and then 31
after the two passes. The parent retains progress, leaves the active victim
unchanged and retains flag zero. No external service is substituted. Forty-nine
selected child-gate cases corroborate the reused self/facing/distance
contracts; they stop before approach or install and do not witness release.

**Confidence.** High for the named local stores, parent representation chain
and finite original-instruction contrasts. Retaining the previous nonzero
flag is excluded by the listing (head `xor`, no EBX writer before the store)
and the sentinel control; the five skipped calls rest on the callee-saved
convention, not on execution. Fixing reach at setter time is excluded by the
order+0x14 reads after each parent pass, each differing from the value
stored before it. Clearing progress at these parent evaluations is excluded
by the executed parent passes. These are admitted setter slices, not a full
command admission or native game run. Both locale executables are one image.

**Unknown.** Whether current power is recalculated before an individual
order; null-target selection, native event timing, route completion,
release success and feedback. Single-cast cleanup composes this zero flag
with MAGIC-240; no native repetition count is observed.

## Cast delivery start positions

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-261 | The normal CUnit/CAirUnit cast producer starts at cached caster centre plus class ShootOffset minus Center, times 8; an empty array or picture 60 uses an unscaled Selection fallback. | High | ● active | [EXP-0502](../experiments/EXP-0502-spell-launch-point/EXP-0502.md) |
| MAGIC-262 | Human state 8 uses idle weapon/shield name selection in R0551; the class-store path maps an unshielded empty-handed mage to 23 and staff categories to 24. | High | ● active | [EXP-0502](../experiments/EXP-0502-spell-launch-point/EXP-0502.md) |
| MAGIC-263 | EN/RU units.reg has three distinct human ShootOffset arrays for mage/xbowman, mage_st and archer; the other 12 human class IDs use delta (-48,-57), with exact eight-direction integer vectors established. | High / Medium | ● active | [EXP-0502](../experiments/EXP-0502-spell-launch-point/EXP-0502.md) |
| MAGIC-264 | Among the 12 EN/RU Units rows with positive spell slots, Goblin_Sling.4, Orc_Bow.4 and Bat_Sonic.4 have ShootOffset arrays; the other nine use the normal cast producer's Selection fallback. | High | ● active | [EXP-0502](../experiments/EXP-0502-spell-launch-point/EXP-0502.md) |
| MAGIC-265 | Teleport's second raw point is destination-derived; inspected cell-effect arms use cell centres. | High | ● active (amended) | [EXP-0502](../experiments/EXP-0502-spell-launch-point/EXP-0502.md) |
| MAGIC-266 | Direct simulation delivery-2 admission copies caster Position into SpellTransport; its tick leaves Position unchanged, while the nested PointEffect copies the target Position. | High | ● active | [EXP-0502](../experiments/EXP-0502-spell-launch-point/EXP-0502.md) |
| MAGIC-267 | The visible projectile SAV writer stores current +08/+0c as Prj<ID>/x and /y; its sixteen leaves have no separate launch-point copy from +28/+2c, so a moved projectile does not preserve its original point there. | High | ● active | [EXP-0502](../experiments/EXP-0502-spell-launch-point/EXP-0502.md) |

### MAGIC-261

`R0620` occupies slot `+5c` in CUnit vtable `L02468` and
CAirUnit vtable `L02585`. The inspected hero constructor creates CUnit.
The action-8 driver calls that slot at class ShootDelay; picture 60 uses
clock zero. The all-byte executable dword search finds two pointers to the
producer, both in those vtables. This is not a census of relative calls.

The complete origin window `L13393..L13394` uses class ID `caster+20`,
class array `L02113`, facing `caster+6c`, and cached centre
`A=(caster+58,caster+5c)`. With `i=(facing-8)&14`, nonempty ShootOffset
`class+ec` and picture other than 60 give
`A+8*(ShootOffset[i:i+2]-Center)`. Center is `class+34/+38`.
Otherwise each axis is `A+trunc((Selection2-Selection1)/2)-Center`, with
Selection at `class+84/+88/+8c/+90`. The fallback neither multiplies by 8
nor adds Selection1. The loader stores Selection values unscaled.

REG-UNITS-049 supplies the registry key-to-offset mapping: CenterX/Y at
`class+34/+38` and the ShootOffset CArray at `class+e8`, with data at
`+ec` and size at `+f0`. The fragment controls use that mapping; they
verify the arithmetic, not the key-to-offset mapping.

The producer writes new object `+08/+0c` and copies them into `+28/+2c`.
`R0614` derives A from cached `P28/P2c` plus
`128*(TileSize-1)` through the two TileSize getters. The unit-shot path in
SAV-1142 instead reads caster `+08/+0c`; those inputs are not interchangeable
without the geometry step. The complete origin window has no call, frame
lookup or equipment read. Equipment can select the class upstream.

**Confidence.** High for the exact integer formula and direct input population.
Both branches execute in 18,816 original-fragment controls across 28 class/row
inputs, 28 even pictures and eight directions. Translation/frame/equipment
controls and odd-facing aliases agree; both output copies agree. Static
memory operands exclude direct equipment and frame terms in this window.

**Unknown.** Native first-visible-frame position and external cache ordering
were not observed. Alternate producers and arbitrary memory aliases are
outside the population.

### MAGIC-262

`R0551` requires `caster+18c & 1`, reads slot-0 weapon `+15c`, and
uses `(byte[weapon+6]&31)-1` to select `main.res::text/heropicture.txt`.
Absent weapon uses index 0, `unarmed`. Slot-1 shield `+160` appends `_`.
Mage flag `+18c & 2` changes the exact name `unarmed` to `mage`.
In this selector, cast action 8 uses the idle weapon/shield name selection.
Action 6 bypasses it and uses `mage_st` or `unarmed`; this is the death control.

The subsequent original name-to-class chain maps `mage` to 23, `mage_st`
to 24, sword names to 3/4/5, axes to 7/8/9, clubs to 10/11, pikes to
12/13, archer/bowman to 14, xbowman to 15 and unarmed names to 1/2.
Shipped Data.bin Weapons rows 13 `Staff` and 14 `Shaman Staff` correspond
to name indices 12/13, both `mage_st`, on EN and RU. Unsupported suffix
combinations do not acquire a class meaning from this claim.
HERO-APPEAR-040 through HERO-APPEAR-046 supply the body-art route;
the geometry still comes from the selected units.reg class.

The cast-message window `L05328..L13395` sets action 8 without calling
the selector. At ShootDelay, the held class matches this selection when
the selector last wrote it for the current equipment and no other
`caster+20` writer ran since.

**Confidence.** High for the selector's static branches, name-to-ID stores
and isolated original name controls. The original selector and table accessor execute 144 times:
two mage-flag values, two shield values, twelve weapon cases and states 0/8/6.
Cast and idle names agree in all controls. The class chain has explicit
matching names and ID stores.

**Unknown.** The `caster+20` writer population was not enumerated. Hero
creation writes the message class `[L03223]` at `L02143`, then calls
the selector at `L03209`. The selector can return at `L04246` ->
`L03172` without a class write when `+18c & 2` is set and the body name
is unchanged. A writer census and native observation of the held class at
ShootDelay would settle cast-time selection freshness. Native
equipment-message freshness, changes during wind-up and unsupported names
were not observed. Successful class/art allocation is the boundary;
no asset pixels are claimed.

### MAGIC-263

Both shipped `graphics.res::units/units.reg` members are byte-identical.
The 16 human body IDs are 1,2,3,4,5,7,8,9,10,11,12,13,14,15,23,24.
All have Center `(64,78)`, Selection `(48,48,80,90)` and TileSize 1.
The effective ShootOffset arrays, in eight stored pairs, are:

| Class IDs | ShootOffset |
|---|---|
| 23,15 | 57,75;45,66;44,53;52,43;68,42;80,50;81,62;73,73 |
| 24 | 52,79;36,64;37,46;54,33;75,34;91,46;91,65;75,79 |
| 14 | 61,90;36,80;28,58;40,39;65,30;85,40;96,60;87,81 |

The other twelve IDs have empty arrays after the inspected parent fallback.
MAGIC-261 then yields `(-48,-57)` in every direction. For these TileSize-1
classes A equals cached `P28/P2c`. Original `L02828` resolves
N/NE/E/SE/S/SW/W/NW to facing 0/2/4/6/8/10/12/14, with positive y south.
The corresponding pair indices are 8/10/12/14/0/2/4/6; odd facings use the
preceding even pair. Exact integer deltas are in the evidence vectors and
the canonical presentation table. Teleport yields the fallback for all 16.

**Confidence.** High for registry values, parent provenance, original direction
labels and integer deltas. The parser consumes full registry members and
the original origin fragment verifies every human class in eight directions.
Medium for eight fine units per map pixel, retained from SAV-1130 and
UNIT-STRUCTDELIVERY-065; no native pixel witness upgrades that scale.

**Unknown.** Native first draw and art-dependent pixel extent remain unobserved.
The registry File descriptor is geometry provenance; dynamically selected
hero art is a separate route.

### MAGIC-264

The full EN/RU Data.bin parser consumes all 118 stored Units rows;
56 carry parameters and 12 have a positive spell ID in the three spell slots.
These rows and their class IDs are Goblin_Pike.4 (64), Goblin_Sling.4 (79),
Orc_Sword.4 (80), Orc_Bow.4 (65), Ogre.4 (66), Troll.4 (68),
Bat_Sonic.4 (70), Ghost.4 (69), Bee.4 (73), Squirrel.4 (74),
Foot_Animated.4 (75) and Turtle.4 (76). Derived rows agree across locales.

Classes 79 and 65 use pairs
`59,77;44,67;42,53;51,42;66,39;80,45;85,59;77,72`.
Class 70 uses eight `(64,64)` pairs and Center `(64,64)`, giving zero delta
for a normal non-Teleport cast. The other nine rows have no effective array
and use their own Selection/Center fallback, not necessarily zero.
The evidence records all twelve classes' geometry and vectors.
MAGIC-238 remains the authority for creature cast selection and aimed cells.

**Confidence.** High for this stored population and its inputs to MAGIC-261.
The parser joins each positive spell-slot row to its shipped graphics class;
original-fragment execution checks all twelve geometries in eight directions.

**Unknown.** A stored spell slot does not prove native visible-cast reachability
for that row. Modded rows and unexamined construction paths are outside scope.

### MAGIC-265

The population is all 28 shipped Spells rows joined to projectiles.reg,
normal producer `R0620`, and the three inspected client arms at
`L03226`, `L13396` and `L13397`. Normal pictures with nonzero
cast lifetime are 10,12,20,30,34,36,60. They share MAGIC-261's origin
window; picture 60 alone forces its Selection fallback.

Teleport creates a second object through copy constructor `L03008`,
which calls drawable copy constructor `R2159`. The producer then
uses copied action target `+88/+8c` plus the same Selection delta for its
raw `+08/+0c` at `L13398/L13399`. It preserves source `+28/+2c`
through construction. Driver tail `L13400/L13401` later copies raw
current coordinates into those cached fields. Thus the second object's raw
point is destination-derived, while its construction cache is source-derived.
The caster-centre placement clause of MAGIC-CASTSPAWN-033 is partially
retracted. This does not determine the first rendered Teleport point.

The odd-picture 0x86 arm writes
`(256*msg[0d]+128,256*msg[0e]+128)`. Source-cell opcode 0x8b writes
`(256*msg[0a]+128,256*msg[0b]+128)`. Source-cell 0x8c picture 36 uses
the low/high bytes of packed source word `msg+0e`, each multiplied by 256
and increased by 128. These message arms do not use the normal class origin.
MAGIC-DELIVER-035 supplies the no-client-ID sender boundary.

**Confidence.** High for the enumerated registry join and raw coordinate stores,
copy paths and driver-tail sync. Whole copy constructors have no unresolved
branches in the recursive instruction capture. Direct coordinate windows
distinguish caster, destination and message-cell alternatives.

**Unknown.** Global producer completeness, native reachability, external
geometry/draw ordering and the first displayed Teleport point remain unknown.
A native capture or complete draw-order trace would settle that presentation
boundary; no native game was run here.

**Amended.** ANIM-TELEPORT-167 narrows external geometry: the producer's second geometry call reads the copied source cache. This is an instruction-bound input result, not a native first-visible-frame result. MAGIC-TELEPORT-358 rereads the producer and copy scalar stores.

### MAGIC-266

The direct-admission window `L05107..L03052` inside `R0003`
supplies caster Position `+10` from that function's `[ebp+8]` caster
argument at `L13402..L13403` to `R0633`.
MAGIC-DELIVERY-170 supplies the enclosing dispatch and caster argument.
The base chain through `L05979`, `R1009` and `R1010`
copies coordinate and
binding fields of that 12-byte Position; offsets 6/7 are not copied.
Class ShootOffset, equipment, frame and visible projectile
coordinates are not inputs to this direct Position copy. The nested
PointEffect constructor `R1046` separately supplies target Position
to assignment helper `L05872`. SAV-1068 retains the padding boundary.

The inspected `R0634` tick body has 43 reached instructions and
does not move Position. MAGIC-DELIVERY-170 supplies its countdown role;
MAGIC-225 and SAV-1068 retain admission/allocation/alias boundaries.
SAV-TOKENPOS-074, SAV-1054 and SAV-CASTCONT-1006 establish persistence in
the common Token/SpellEffect prefix. Token serializer `R0950`
calls `R1494` for the 12 Position bytes at body offset 0.

**Confidence.** High for the direct pointer and Position-copy chain and
unchanged tick field. Every captured body has zero unresolved branches.
This establishes simulation position, separately from visible origin.

**Unknown.** Native ordering, arbitrary aliasing, later writes outside this
tick body and native SAVE/LOAD continuation were not tested.

### MAGIC-267

The visible writer window `L13404..L13405` stores projectile `+08/+0c`
as top-level `Prj<ID>/x` and `/y`, with z and thirteen other action leaves.
`Projectiles/IDs` indexes those records. The sixteen-leaf list in
SAV-PROJSTORE-428 contains no dedicated leaf sourced from `+28/+2c`, which
MAGIC-261 initializes as coordinate copies. SAVE records the current point,
not an immutable origin. A moving Fire Arrow/Fire Ball can save a later
point; stationary Lightning/Prismatic retain the initial raw point under
the inspected driver in MAGIC-DELIVER-035.

SAV-1130 and SAV-1142 supply coordinate/layout and related unit-shot evidence.
SAV-PROJLOAD-429 supplies the loader's defaults and post-load helper;
this writer claim does not upgrade native restoration. Simulation transport
persistence uses the separate Position prefix in MAGIC-266, not these leaves.

**Confidence.** High for the complete writer leaf population, exact source
fields and absence of a dedicated coordinate-copy leaf within that writer.
The absence claim is limited to those sixteen leaves.

**Unknown.** Native resave, first post-load frame, cache restoration and
continued flight were not observed. A native SAVE/LOAD in flight would settle
those behaviors.

## Spell-object light

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-269 | The CProjectile light selector deposits vertex stamps for pictures 10, 12, 13, 34 and 36 during the client view rebuild. | High | ● active (amended) | [EXP-0503](../experiments/EXP-0503-spell-light/EXP-0503.md) |
| MAGIC-270 | Lightning and Prismatic Spray overwrite the four vertices of each admitted drawn-path cell with the low byte of 10 times phase. | High | ● active | [EXP-0503](../experiments/EXP-0503-spell-light/EXP-0503.md) |
| MAGIC-271 | Fire Arrow, Fire Ball flight and its explosion use clipped uniform point stamps with radii 0, 1 and an explosion phase table. | High | ● active | [EXP-0503](../experiments/EXP-0503-spell-light/EXP-0503.md) |
| MAGIC-272 | Spell light is rebuilt per client frame; normal caster construction gives Lightning and Prismatic Spray 13 successful phase steps before shared cleanup. | High | ● active (amended, partially retracted) | [EXP-0503](../experiments/EXP-0503-spell-light/EXP-0503.md); [EXP-0504](../experiments/EXP-0504-bolt-figure/) |
| MAGIC-273 | Dynamic lighting gates point stamps and bit-clear terrain lighting; bolt light still reaches units with the option off, while native activation and visible results of the L10964 & 2 set branch are Unknown. | High / Unknown | ● active (amended, partially retracted) | [EXP-0503](../experiments/EXP-0503-spell-light/EXP-0503.md) |
| MAGIC-274 | The measured spell light is client draw state; the direct Prj SAV program saves 16 source scalars and omits the light grids and drawn-path array. | High / Medium | ● active | [EXP-0503](../experiments/EXP-0503-spell-light/EXP-0503.md) |

### MAGIC-269

R2160 is CProjectile vt+0x40 (slot L13406, vtable L02587). R1657 calls that slot in the primary store at L13407 and the deferred projectile store at L13408. The frame painter R0379 calls the rebuild at L13409. The unsigned selector uses pictures 10..36 and 27 index bytes. Five arms are reached over all 256 byte picture IDs; the jump table at L13410 is not in the committed evidence. Only 10, 12, 13, 34 and 36 reach a light store. Other integer pictures take this method's default.

The original-x86 probe runs all 256 byte picture IDs at phase 0 with both lighting options enabled and one supplied valid path point. Only those five IDs change view+0xa8. MAGIC-PIC-026 identifies their spell names; MAGIC-BOLTGATE-069 identifies the two drawn paths. The source is separate from the standing light, darkness and wall_of_fire cell bits.

**Confidence.** High for this complete local selector, vtable slot and named callers. The owned EN/RU executable is one byte-identical input, not two independent witnesses.

**Unknown.** R1657 has a third R1095 call at L13411 over a second store: radius 1, level selected by an 11-arm value >> 1 switch at L13412, default no stamp. This identified point source is unattributed. Other object classes and indirect lighting methods were not enumerated. Their own dispatch populations would settle the global question.

**Amended.** The target-count clause is narrowed to the five arms reached by the committed evidence; claims/retracted.md records the former wording. The five light picture IDs, vtable slot and named callers stand.

### MAGIC-270

Pictures 34 and 36 use the point array at object+0x114, count +0x118 and stride 8. For each signed point, c = pointX >> 5 and r = R0377(pointX, pointY). The method admits 0 <= c <= visibleColumns and 0 <= r <= visibleRows+4. With stamp stride visibleColumns+7, it writes (c+3,r+3), (c+4,r+3), (c+3,r+4) and (c+4,r+4), each as u8(10 * object.phase). These are path-cell vertices, not a radial halo at the object's position.

The stores at L13413/L13414/L13415/L13416 overwrite prior bytes. They do not add or take a minimum. Adjacent path cells share vertices. Empty paths and off-view columns deposit nothing. The original method and inverse-row helper run on a synthetic planar view; path controls distinguish an empty list, adjacent cells, an off-view point and overwriting an existing zero stamp with 40.

**Confidence.** High for the complete local arm and its executed stores. MAGIC-BOLTLIST-071 (superseded in part) and MAGIC-BOLTSTILL-072 supply path storage and stationary-object context.

**Unknown.** Native random path geometry, fog admission and overlapping object order were not observed. A native cast with initialized view grids would settle the resulting pixels.

### MAGIC-271

Picture 10 calls R1095(worldCellX,worldCellY,0,16). Picture 12 calls it with radius 1 and level 16. Picture 13 uses this phase table:

| Phase | Radius | Level |
|---:|---:|---:|
| 0 | 1 | 16 |
| 1 | 2 | 8 |
| 2,3 | 3 | 0 |
| 4 | 3 | 8 |
| 5 | 3 | 16 |
| 6 | 3 | 24 |
| 7 | 3 | 32 |
| 8 | 3 | 40 |
| 9,10 | 3 | 46 |

The helper subtracts view scroll. For nonnegative i,j <= radius it accepts i*i+j*j < radius*(radius+1), with threshold 1 at radius 0. Relative to the unpadded source cell, the X choices are 4+i and 3-i, and Y choices are 4+j and 3-j. Each reflected vertex gets the same byte; each write is separately viewport-clipped. There is no radial falloff. Unclipped radii 0,1,2,3 touch 4,12,32,52 distinct vertices. The original initializer at L13417..L13418 fills all 1681 square-distance entries; the original helper executes against it.

**Confidence.** High for the named point helper, phase table and executed vertex populations. This corrects the square-radius wording of MAGIC-UNITLIGHT-057 (partially retracted).

**Unknown.** Synthetic explosion phases above 10 take a default in the probe, but are not established native frames. Native edge pixels and overlapping source order require observation.

### MAGIC-272

R1657 copies the previous stamp at L13419 when L10964 == 2. It clears view+0xa8 to 255 at L13420 and its write count to zero at L13421 before object vt+0x40 calls. It finishes by calling R0608 at L13422. In the original reset control, four stamped vertices become unstamped and ambient 48 gives unit level 12 without a source. The current frame does not subtract an expired object's old contribution.

For pictures 34/36 from normal caster construction, R0558 writes phases 4,3,2,1,0,1,2,1,0,1,2,3,4 on successful calls 1..13 (MAGIC-CASTSPAWN-033, MAGIC-BOLTSTILL-072). The stamp bytes on that route are 40,30,20,10,0,10,20,10,0,10,20,30,40. The probe supplies actionsegments = 13; it does not enumerate every construction route. The direct 0x8b message route takes actionsegments from msg+0xf: 5 for spells 13 and 14, starting actionphase at -1 and giving phases 0,4,3,2,1 (MAGIC-DELIVER-035, MAGIC-281). A loaded object resumes from its saved actionsegments and actionphase (MAGIC-274). The common tail decrements actionsegments and returns 1; the next call with zero returns 0. The shared updater R0334 calls vt+0x3c at L02474, collects zero-return IDs, unlinks their store nodes and calls the scalar destructor at L13423. That cleanup arm has no picture filter. Removal prevents later deposits by that object. SAV-1133 supports this positive shared cleanup route.

Fire Arrow and Fire Ball flight retain their fixed stamp levels while present. On normal caster construction, MAGIC-CASTSPAWN-033 supplies distance-derived countdowns dist/200 for picture 10 and dist/384 for 12; the direct message route instead supplies its message counter (MAGIC-DELIVER-035). The normal picture-13 explosion receives 22 ticks (MAGIC-BURSTLIFE-034, amended only for staged-area cadence), with its two-tick sheet clock in ANIM-PROJ-025. The positive shared cleanup route applies when their driver returns zero. MAGIC-BOLTSTILL-072 supplies the existing bolt countdown authority. The bolt probe executes counter/phase instructions while skipping only the separate geometry call.

**Confidence.** High for the frame reset, positive cleanup route and executed bolt phase/countdown path with the normal caster counter. The named direct-message counter and loaded-counter route are scoped by MAGIC-DELIVER-035 and MAGIC-274.

**Unknown.** Exact native spawn/removal frame ordering and scheduling were not observed. A timed native cast is required to join successful driver calls to visible frames.

**Amended.** The universal 13-step clause is narrowed to normal caster construction; claims/retracted.md records the former wording. The direct 0x8b and loaded-object routes use their own supplied or saved counters. The direct sequence formerly written 4,3,2,1,0 is also partially retracted: MAGIC-281 executes its initializer and measures 0,4,3,2,1. Frame reset and positive shared cleanup stand.

### MAGIC-273

VIDEO-077 identifies Lighting at L06417 and Object animations at L05659. R1095 skips point stamps when Lighting is zero. Object animations controls its invalidation rectangle, not its stamp stores. The picture34/36 arm of R2160 reads neither flag. All four flag combinations give the same bolt vertices and original unit-grid merge. MENU-074 identifies the options OK path that clears Lighting when Animation is zero.

R0608 initializes view+0xb0 from ambient>>2. Each stamped cell maps each corner to max(stamp-32,0), substitutes ambient for a 255 corner, sums and shifts right 4, then takes min(result,ambient>>2). Four 255 corners leave the prior initialized/cell-bit value. Four equal bolt bytes at phases 0..4 give levels 0,0,0,0,2 at ambient 48. The merge has no Lighting predicate.

The software terrain call at L13424 requires nonzero write count, L10964 & 2 clear and Lighting nonzero. With that bit clear and Dynamic lighting off, bolt light reaches units and not the ground. R1816 selects terrain+0x18 at an unstamped corner and min(stamp,terrainByte) at a stamped corner. The L10964 & 2 set branch is selected at L13425..L13426; calls at L13427 and L13428 pass view+0xa8 without a Lighting test in the inspected local dispatch/call paths. R0541 uses a present stamp directly, falling back to terrain+0x18 at 255. R2161 constructs update regions from current/previous stamps; it is not a colour converter. The persistent terrain plane is not overwritten by these deposits.

The Lighting test at L13429 skips WallFire art and rejoins before the ordinary object reads of view+0xb0 at L10388/L10389. TERR-SPR-065 and TERR-LIGHT-061 (partially retracted) keep the Medium boundary for unit-body passes that force zero or interpret the argument differently. The same grid does not guarantee identical lighting for every drawable pass.

**Confidence.** High for the named local gates, stores, branch, stamp-else-terrain fallback, consumer arithmetic and executed synthetic controls. Native activation and the visible result of the L10964 & 2 set branch are Unknown. TERR-FAMILY-187 found no enabling writer in its file-backed embedded-address scan for L10968..L10969 and records the startup write of 0 at L10967; computed pointers, bulk copies and native lifecycle remain outside that search. No original game was run.

**Unknown.** Native activation and the visible result of the L10964 & 2 set branch, other options, fog admission, outer frame suppression, exact overlap ordering and native pixels. A native selector/lifecycle observation and casts under both Lighting states would settle the corresponding boundaries.

**Amended.** The hardware-mode label and Medium visible-result clause are withdrawn; claims/retracted.md records the former wording. The selector-bit branch and local fallback remain High. TERR-FAMILY-187 bounds native activation, and the bit-set visible result is Unknown.

### MAGIC-274

R2160 reads the object's attached client view at +0xe0 and deposits into view+0xa8. R0608 derives view+0xb0 for drawing. These methods write viewport light and invalidation, not simulation lighting. MAGIC-DELIVERY-170 is the separate simulation delivery authority; the measured presentation effect does not replace it.

The direct Prj writer in R0084, L13430..L08365, and loader in R0099, L13431..L13432, preserve 16 scalars: x,y,z,picture,dir,phase,lastaction,action,actiondir,actiontarget,actionx,actiony,actionz,actionphase,actionsegments,actionspell. Manager IDs and FreeIndex are separate leaves. The field program omits the viewport stamp and unit-level grids, and the point array +0x114/+0x118. The loader reattaches the client view, inserts into the projectile store and rebinds the drawable. SAV-PROJSTORE-428, SAV-PROJLOAD-429 and SAV-1130 supply the typed field authorities. SAV-914 and SAV-915 bound the direct consumer/producer program and retain their unexpanded-helper Unknown.

**Confidence.** High for the positive client writes and complete direct Prj scalar field program. Medium for absence of independent light persistence and simulation lighting outside these routines: other alias/helper populations were not independently enumerated.

**Unknown.** Identical Lightning/Prismatic light and random geometry after original LOAD before the first client tick. The bounded SAV population in SAV-1152 has no picture14+ witness. A live-object SAV, original LOAD, frame observation, post-load ticks and resave comparison would settle that boundary. Other simulation or SAV routes require their own enumeration.

## Bolt figure arithmetic and drawing

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-275 | Both inspected bolt producers pass the projectile display point first and the resolved target display point second; rotation subtracts the first generated sample, then truncates to coordinate words. | High | ✔ promoted | [EXP-0504](../experiments/EXP-0504-bolt-figure/) |
| MAGIC-276 | The bolt walk admits only deflection magnitude greater than 2 and abscissa step greater than stored 0.15; accepted steps alternate sign, clamp the ordinate and stop at abscissa at least stored 0.7. | High | ✔ promoted | [EXP-0504](../experiments/EXP-0504-bolt-figure/) |
| MAGIC-277 | The bolt builder inserts midpoint knots with -0.5, fits overlapping quadratic triples, and samples each triple every six canonical x units over a half-open interval. | High | ✔ promoted | [EXP-0504](../experiments/EXP-0504-bolt-figure/) |
| MAGIC-278 | The bolt builder rejects a completed sampled figure only when a sampled ordinate exceeds the stored 0.15-times-length band; retry consumes the continued random stream and rebuilds every point. | High | ✔ promoted | [EXP-0504](../experiments/EXP-0504-bolt-figure/) |
| MAGIC-279 | The bolt walk reads the current thread's CRT seed, shared with same-thread callers; the bounded direct-call census names potential consumers but does not determine the native interval between bolt ticks. | High / Medium / Unknown | ✔ promoted (amended) | [EXP-0504](../experiments/EXP-0504-bolt-figure/) |
| MAGIC-280 | The selected software bolt drawer stamps each stored point once, in list order, using the own-table forward .16a receiver; sequential table blending and rectangle clipping preserve that order. | High / Unknown | ✔ promoted | [EXP-0504](../experiments/EXP-0504-bolt-figure/) |
| MAGIC-281 | Normal caster, direct 0x8b and source-cell 0x8c bolt routes have different initial phase/countdown pairs; every live action-1 driver call invokes geometry after phase selection and before countdown decrement. | High / Unknown | ✔ promoted (partially retracted) | [EXP-0504](../experiments/EXP-0504-bolt-figure/); [EXP-0509](../experiments/EXP-0509-flight-records/) |
| MAGIC-282 | Finite bolt length uses a scaled PC64 hypot with explicit binary64 spills and restores the incoming control word; later arithmetic inherits that word, whose precision and rounding can change integer points. | High / Unknown | ✔ promoted | [EXP-0504](../experiments/EXP-0504-bolt-figure/) |

### MAGIC-275

The original producer calls L05528 and L05527 pass four doubles in this
order. Each SUB wraps to 32 bits before the result is interpreted as signed.

```
Ax = s32(projectile+50)
Ay = s32wrap(projectile+54 - projectile+10 - projectile+68)
Bx = s32(target+60)
By = s32wrap(target+64 - target+68 - target+10)
```

FILD dword and FSTP qword preserve each resulting integer exactly. Picture
34 passes tag 34; picture 36 passes the original victim-list index modulo 7.
Twenty-two original-producer controls execute construction, zero-size array
clear and target hash lookup without substitution. Independent field changes
and signed-wrap cases distinguish the endpoint order and every operand.
MAGIC-261 and MAGIC-265 supply the upstream raw construction origins; these
display fields are later inputs, not interchangeable raw world coordinates.

Let R round each arithmetic instruction under the incoming x87 control word,
and S store binary64 under that word. MAGIC-282 defines L. The horizontal end
is H=S(R(Ax+L)); the walk uses D=S(R(H-Ax)), not an algebraically substituted
L. Real deltas are dx=S(R(Bx-Ax)) and dy=S(R(By-Ay)). Rotation stores
c=S(R(dx/L)), s=S(R(dy/L)). For final canonical arrays X and Y:

```
u = R(X[i]-X[0]); v = R(Y[i]-Y[0])
rx = R(R(R(c*u)+X[0])-R(s*v))
ry = R(R(R(c*v)+R(s*u))+Y[0])
```

The original R0279 helper saves CW, ORs its RC bits with 0x0c00, FISTPs
to signed i64, restores CW and returns the low/high dwords. The point stores
only the low 16 bits of each result. The record is i16 x, i16 y, i16 zero,
u8 tag, u8 zero. This is truncation then word wrapping, not screen clipping.
The origin is the projectile end; the first generated Y can differ from Ay
by floating evaluation residue. Subtracting the literal Ay instead of Y[0]
does not implement the displayed instruction sequence.

**Confidence.** High for local argument order, conversions and ordered
rotation operations. The original instruction capture and native fragment
controls agree. This does not establish native cache refresh order.

### MAGIC-276

R1091 clears output arrays and starts raw arrays t=[0], q=[0]. It
sets verticalScale=S(R(L*0.03)) and band=S(R(L*0.15)). All constants are
stored binary64 values; MAGIC-282 names their bits and precision boundary.
The first rand selects sign +1 for an odd return and -1 for an even return.
Each attempt consumes two further draws, even when it is not admitted:

```
v = (rand()%7)*sign
d = S(R((rand()%50)*stored_0.01))
if abs(v)>2 and d>stored_0.15:
    qnext = clamp(R(q[-1]+v), -3, +3)
    tnext = S(R(t[-1]+d))
    append(qnext, tnext)
    sign = S(R(sign*stored_minus_1))
continue while t[-1] < stored_0.7
```

The initial sign draw is at L05538, the two attempt draws at L05539 and
L05540. The magnitude and step comparisons branch on less-or-equal at
L13433/L13434. Magnitudes 0,1,2 and step residues 0..15 are rejected.
The clamp and signed-scale store precede the next attempt. If the last t is
at least 1, the builder removes that last raw t/q pair, then appends (1,0).
Otherwise it appends (1,0) directly. The terminal raw endpoint is not the
last stamped point; MAGIC-277 defines sampling.

**Confidence.** High for this complete local walk and finite predicates.
Original instructions distinguish strict admission, alternating accepted
steps and independent pair consumption. No finite maximum retry count is
claimed.

### MAGIC-277

Transform raw point j by the ordered, stored operations:
Px=S(R(R(t[j]*D)+Ax));
Py=S(R(R(R(t[j]*0)+R(q[j]*verticalScale))+Ay)).
The local knot arrays start with P0 and P1. For each j from 2 through the
penultimate raw point, append M then Pj, where each component is
M=S(R(previous-R(R(Pj-previous)*stored_minus_half))). Here previous is
the last knot P(j-1). The exact factor -0.5 creates a midpoint; it does not
scale a quadratic coefficient. Append the canonical terminal endpoint last.

R1092 receives overlapping triples K[0:3], K[2:5], K[4:7], in that
order. It computes coefficients A,B,C for a quadratic y=(A*x+B)*x+C.
The reproducible coefficient program has 43 ordered operations and ten
binary64 stores. It preserves the determinant cancellation. With tN denoting
its arithmetic temporaries, outputs are A=S(t42), B=S(t41), C=S(t43). The coefficient
program and the complete instruction operands are in the evidence. A
closed-form polynomial is a real-arithmetic interpretation, not permission
to reorder those operations.

Each triple starts with held x=first.x. While held x<third.x, evaluate
R(R(R(R(A*heldX)+B)*heldX)+C), store y to binary64, and append binary64 x/y
to generator arrays +94/+a8, count +98/+ac. The next held x is
R(storedPreviousX-stored_minus_6). It is retained on the x87 stack for the
comparison and polynomial; x's array store is a separate rounding boundary.
The last endpoint is excluded. Shared triple starts are included once.
Six is horizontal canonical spacing, not arc length; the final interval can
be shorter, and rotation/truncation can change integer spacing or duplicate
points. Drawing does not insert intermediate stamps.

**Confidence.** High for local knot order, coefficient instruction program
and half-open six-unit sampling. Twenty native helper controls cover four
distinct triples and five CW values. All 33 PC53-nearest helper sample y
words match the independent 43-operation evaluator bit for bit.

### MAGIC-278

After all quadratic triples, L13435..L13436 visits every sampled Y in
array +a8, count +98. It accepts abs(R(Y[i]-Ay))<=stored band; it retries
when the comparison is greater, not when equal. The band is
S(R(L*stored_0.15)), not a screen-space clipping rectangle.

The recursive call at L05553 receives the same four endpoint arguments.
The next invocation clears its point/raw arrays and consumes the continued
CRT stream; no rewind or per-bolt seed occurs. It replaces the complete
sampled output rather than deleting offending points. Rotation and word
conversion follow acceptance. No deduplication or point clipping appears
in these complete producer/generator/rotation bodies. Screen clipping is
per stamp in MAGIC-280.

**Confidence.** High for the bounded pass order and strict retry predicate.
Among 300 native supplied-state controls, 58 encounter one rejected figure;
none exceeds one retry in that population. This is not a global retry bound.

### MAGIC-279

Original rand R0179 and srand R0291 both call R0228. TlsGetValue
uses index L13437; on null the getter allocates 0x74 bytes and installs a
block with TlsSetValue. Seed is block+14. Initializer L12226 writes 1.
The recurrence is state=214013*state+2531011 modulo 2^32; return is
(state>>16)&0x7fff. CRT-created threads initialize their own block and do
not inherit the creator's seed.

Three direct srand sites take timeGetTime at L12227 and L12228, and
time(0) at L00376. The walk has no local seed. Synchronous routes R0260
and R0454 call simulation tick, client dispatch and message 0x401 on the
same thread. The separate callback R0261 is created through CRT R0457
and has its own block. Client/simulation sharing therefore depends on route.

Raw E8 scanning covers all executable PE sections. It retains 88 rand sites:
87 inventory-boundary matches across 44 owners and orphan L13438, whose
local start/fallthrough is decoded but native reachability is unknown. It
also retains three srand sites, 44 integer-range wrapper calls and one float
wrapper call. The whole-file dword scan finds no rand/srand/getter entry
pointer; computed addresses remain outside this population.

Potential same-thread consumers include Heal R1103, Drain R1104,
music selection R2050 and shuffle R1230, AI spellbook R0009,
idle turn R0205, roaming R0155, and the measured map/actor/item range
wrapper callers. A refused walk attempt and each regenerated Prismatic link
also advance the stream. These are possible consumers, not a runtime interval
list. One figure is reproducible from the pre-generation thread seed plus
the numeric inputs/CW. Cast, object and tick identities alone do not fix it.

**Confidence.** High for TLS, recurrence, initialization and the named seed
operand sources. Medium for the bounded potential-caller classification.
Unknown for the executed caller sequence, thread assignment and seed of a
native bolt. A trace of thread IDs, srand arguments, every rand seed/return
and consecutive walk entries would settle the chosen mode's interval.

**Amended.** The thread-assignment Unknown becomes Medium: the bolt walk is
placed on the main thread by exclusion (MAGIC-283), and the separate callback
R0261 is the server loop, whose launcher has no reference (SESS-082). The executed caller sequence and the seed at a native bolt stay
Unknown; SESS-083 gives the reseed points.

### MAGIC-280

Each arm of R0556 visits point indices 0..count-1 and sends one call
to sprite vt+18: (i16x-8,i16y-8,frame,0,0). Fixed sheets are record 34
lightnin, five 16x16 frames, and record 36 chain, thirty-five 16x16 frames.
Frame34=phase. Frame36=phase+5*u8tag; generator tag is victim index modulo 7.
All points of one link share its frame, while distinct links can differ.
There is no facing fold, interpolation, b-sibling pass or trail in these arms.
The thirteen phase values are 4,3,2,1,0,1,2,1,0,1,2,3,4 for actionphase 1..13.
Outside that range the driver retains the previous phase. MAGIC-281 names
construction-dependent sequences.

The selected own-table .16a receiver is R1785, forward decoder R1518.
It uses sprite+1c and the current framebuffer. For each literal source word W,
it adds read16(sourceTable+W) to a destination-table u16 modulo 65536.
Normal destination offset is 2*entries+2*old+((W<<8)&0x1e0000).
Low-memory selector 1 uses 2*(old>>3)+((W<<5)&0x3c000).
For installed even words, L=(W>>9)&15; normal source palette scaling is
(L+1)/16 and destination scaling (15-L)/16, separately quantized and packed.
Low-memory source uses /18 and destination row L, not the normal extra row.
SPR16A-080 and PAL-MODE4-010 supply table-generation authorities.

Each stamp uses active [left,right) x [top,bottom) globals L01503..14,
buffer L01168 and stride L01511. Whole exterior stamps return; crossing
stamps trim forward literal runs and skip excluded source words. No point
list entry changes. Later stamps blend with earlier output.
Normal projectile insertion joins view+9d4 to software painter R0379's
collection pass: buckets ascending, then node+0 chains; payload vt+28 is
called at L02994 with (0,0,0). This follows selector-3 shadows and precedes
retained-area/selector-3 body passes, markers/bars and shroud.

**Confidence.** High for the joined software path and finite measurement:
22 stamp captures, 17 ramp cases, three collection cases and 1120 installed
frame/clip/memory-mode decoder comparisons. EN/RU executables are one witness.
Unknown for native framebuffer words, packing masks, clip, stride, tables,
current collection and frame gates. Capture them before/after drawing and
byte-compare the resulting buffer to settle native pixels and overlap order.

### MAGIC-281

The original driver tests nonzero actionsegments before geometry. On action 1
it increments actionphase, selects/retains phase, invokes vt+50, then decrements
actionsegments and returns 1. With zero it returns 0 before either operation.
Other actions bypass geometry. The thirteen-entry ramp is bounded unsigned;
an actionphase outside 1..13 preserves the preceding phase.

| Named construction | Initial actionphase | Counter | Successful phase values |
|---|---:|---:|---|
| Normal caster, pictures 34/36 | 0 | 13 | 4,3,2,1,0,1,2,1,0,1,2,3,4 |
| Direct 0x8b, spells 13/14 | -1 | message 5 | 0,4,3,2,1 |
| Source-cell 0x8c, picture 36 | -1 | 13 | 0,4,3,2,1,0,1,2,1,0,1,2,3 |
| Loaded Prj | saved value | saved counter | Ramp indexed by saved value+call, otherwise retained phase |

The direct initializer writes -1 at L02569; source-cell writes -1 at
L02570 and 13 at L03020. The base constructor initializes phase to 0.
N positive saved remaining calls do not imply N new ramp entries. The next
zero-counter call returns 0; shared updater R0334 collects that result,
unlinks the node and calls the scalar destructor at L13423.

Producer admission still matters: unresolved picture-34 target retains its
previous list; picture 36 clears then appends only resolved victim entries,
in their original index order. The schedule promises a vt+50 invocation,
not a resolved target or a visible frame. MAGIC-BOLTLIST-071 (superseded in
part) and MAGIC-274 supply list/loaded-scalar boundaries.

**Confidence.** High for executed original route initializers and 96 driver
calls across 17 controls. Geometry is captured at a substituted vt+50 stub;
these controls establish call timing and state, not random path pixels.
Unknown for native spawn/update/draw/removal ordering, redraw counts per
tick and loaded first draw. A timed native cast or live-object LOAD trace
would settle the selected route's visible-frame schedule.

**Amended.** The spell set "13/14" of the direct 0x8b row is retracted
([`retracted.md`](retracted.md)): spell apply sends spell 14 through
`R0269` as 0x8a or 0x8c and never as 0x8b (`MAGIC-287`), so the direct
0x8b row with message counter 5 holds for spell 13, picture 34, only.

### MAGIC-282

L05533 delegates the finite hypot to L13439. For differences of
signed-i32 endpoints and incoming masked precision exception, it installs
CW 0x133f: PC64, nearest, all exceptions masked. It selects m=max(abs(dx),
abs(dy)); m=0 restores caller CW and returns +0. For m>0, R64 means x87
64-bit-significand arithmetic, nearest; S53 means a separate binary64 store.

```
a=S53(R64(abs(dx)/m)); b=S53(R64(abs(dy)/m))
q=S53(R64(R64(a*a)+R64(b*b)))
h=S53(R64(sqrt(q)))
(fm,em)=frexp(m); (fh,eh)=frexp(h)
p=S53(R64(fm*fh)); ep=encodedExponent(p)-1022
n=ep+em+eh
top16=(oldTop16(p)&0x800f)|((n+1022)<<4)
```

Normal frexp replaces exponent bits with 1022 and reports oldExponent-1022.
The last helper rebuilds p's exponent, preserving sign/fraction; it is not
another multiply. FSQRT runs with CW 0x037f, then restores 0x133f; the masked
precision path can add an equivalent binary64 spill. Hypot stores length,
restores caller CW, then reloads length. It must not be replaced by one
binary64 sqrt(dx*dx+dy*dy).

Later operations use caller PC/RC, including coefficient arithmetic, stores,
walk comparisons, midpoint operations and rotation. __ftol temporarily sets
RC to truncation and restores it. Stored constants' bits are:

| Value | Binary64 bits |
|---|---|
| -6 | c018000000000000 |
| 0.15 | 3fc3333333333333 |
| 0.03 | 3f9eb851eb851eb8 |
| 1 | 3ff0000000000000 |
| -1 | bff0000000000000 |
| 0.01 | 3f847ae147ae147b |
| 2 | 4000000000000000 |
| 3 | 4008000000000000 |
| -3 | c008000000000000 |
| 0.7 | 3fe6666666666666 |
| -0.5 | bfe0000000000000 |

**Confidence.** High for the finite masked length sequence, exact operand
bits and conditional arithmetic recipe. Three hundred original native x86
fragment controls use six endpoint pairs, ten seeds and five explicit CWs.
Against CW027f, integer point lists change in 35/60 PC64, 38/60 round-down,
32/60 round-up and 41/60 truncating-round controls. Each completed host run
executes original geometry, arrays, rand, hypot and conversion; allocation,
free and TLS access are controlled substitutions. No application entry runs.

**Unknown.** The CW at a native bolt entry was not observed. MAGIC-092
records prior startup CW027f, not a bolt-entry witness. A native breakpoint
must capture CW before R1090, alongside endpoints, TLS seed and target
resolution order. Cache scheduling, arbitrary IEEE-special/unmasked inputs
and native buffer identity are outside these controls.

## Random stream placement and call forms

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-283 | Of the MAGIC-279 census, 87 `rand` sites, 44 range-wrapper calls, the float-wrapper call and 3 `srand` sites run on the main thread; orphan `L13438` is not placed. | High / Medium | ✔ promoted (amended) | [EXP-0507](../experiments/EXP-0507-random-stream/) |
| MAGIC-284 | `R0861(n)` returns 0 without drawing when n is 0 and otherwise draws once for `rand()*(n+1)` shifted right 15; `R1715(n)` is `1+R0861(n-1)`; `L13564` is `rand()/32767.0`; dice `L13565` has no caller. | High | ✔ promoted | [EXP-0507](../experiments/EXP-0507-random-stream/) |
| MAGIC-285 | Every consumer family named for the shared stream draws through raw `rand()` with an inline scale, the range wrapper or the float wrapper; existing claims give each family's arithmetic, and the random item kind and school timers are added. | High / Medium | ✔ promoted | [EXP-0507](../experiments/EXP-0507-random-stream/) |
| MAGIC-286 | A music list replace draws its start track as `rand()%n` after the stop and before the order build; an order build draws 2n times only in Random Order mode. | High / Medium | ✔ promoted | [EXP-0507](../experiments/EXP-0507-random-stream/) |

### MAGIC-283

Input: the 88 `rand` sites, 3 `srand` sites, 44 range-wrapper calls and one
float-wrapper call of MAGIC-279, each re-verified as an `E8` call to its
target.

| Target | Direct path from an anchor | By exclusion, stored roots | By exclusion, some roots unreferenced | Not placed |
|---|---:|---:|---:|---:|
| `rand` | 19 | 60 | 8 | 1 (`L13438`) |
| range wrapper `R0861` | 24 | 14 | 6 | 0 |
| float wrapper `L13564` | 1 | 0 | 0 | 0 |
| `srand` | 3 | 0 | 0 | 0 |

The anchors are InitInstance `R0326`, OnIdle `R0560` and the frame
window procedure `R0701` (SESS-082). A site is placed by exclusion when its
owner is reached only from functions stored in data (vtable slots, callback
tables) or from roots without a reference, and no launched secondary thread's
closure contains it. 13 `rand` sites, 24 range-wrapper calls, the float-wrapper
call and `srand` `L00376` also lie in the unlaunched server loop's closure;
each of them also has a direct path from OnIdle or the frame window procedure.
The roots without a reference include the dice wrapper `L13565`
(MAGIC-284).

**Confidence.** High for the 47 direct-path placements. Medium for the
exclusion placements, which inherit SESS-082's bound on library and
unresolved computed calls.

**Unknown.** The owner and reachability of `L13438`.

**Amended.** EXP-0684 (`SESSION-123`): the owner of `L13438` is the routine `L20458..L20459`, which itself has no rel32, dword or immediate reference in the image; its reachability stays Medium.

### MAGIC-284

- `R0861(n)`: `n == 0` returns 0 at `L13566` with no call. Otherwise one
  `rand()` call; `rand()*(n+1)` is divided by 32768 with truncation toward zero
  (`cdq`, `and edx, 0x7fff`, `add`, `sar 15`). The product is a 32-bit
  `imul` at `L13567`. For 0 ≤ n ≤ 65537 that is
  `floor(rand()*(n+1)/32768)`, range 0..n; above 65537 the product can wrap.
  n = -1 draws and returns 0.
- `R1715(n)` passes `n-1` and adds 1, so n = 1 returns 1 without drawing.
- `L13564` is one draw, `rand()/32767.0` (`[L13568]` = 32767.0), range
  0.0..1.0 inclusive.
- `L13565(k, s)` sums k calls of `R0861(s-1)` and adds k (k dice of s
  sides); no reference to it exists.

A consumer that counts draws therefore counts no draw for a zero-width range.

### MAGIC-285

Forms: raw `rand()` with an inline scale; the range wrapper (MAGIC-284); the
float wrapper. The inline scales are `n*rand()/32767` (multiply by `0x80010003`
or `idiv` by `0x7fff`), `n*rand()/AImgr[0]` with `AImgr[0] = 0x8000`
(AI-RANGE-102), `rand()/511` (`0x80402011`), `rand()/10` (`0x66666667`),
`rand()/65` (`0x7e07e07f`), shifts and masks, signed `rand()%k` by a
constant, and unsigned `rand()%n`.

| Family | Owners (sites) | Form | Authority |
|---|---|---|---|
| AI roam, idle turn, guard and aggression rolls | `R0155` (1), `R0205` (2), `R0258`, `R0259` (1 each), `R0024` (2), `R0161` (2), `R0175` (2), `R0146` (2) | raw, `n*rand()/AImgr[0]` | AI-ROAM-025, AI-TURN-104, AI-JITTER-103, AI-DEADROLL-078, AI-GUARD-012, AI-POST-095 |
| AI spellbook slot pick | `R0009` (5), `R0393` (5), `R0394` (5), `R0293` (1) | raw against thresholds, `n*rand()/AImgr[0]` | AI-341, MAGIC-221, MAGIC-AI-012, MAGIC-AIBIT-082, MAGIC-MASKREAD-081 |
| combat damage, hit, Bless and Curse | `R0265` (6), buildings `R0653` (1) | range wrapper | HERO-DAMAGE-022, UNIT-STRUCTDAMAGE-064 |
| Meteor, Heal and Drain, bolt walk | `R0639` (2), `R1103`, `R1104` (2 each), `R1091` (3) | range wrapper; raw `rand()%3`, `rand()%360`; raw parity, `rand()%7`, `rand()%50` | MAGIC-093, MAGIC-CLOUD-065, MAGIC-276, MAGIC-279 |
| mission load drop pick, scatter, seating; death gold; trigger return | `R0065` (3), `R0945` (4 and the item kind), `R1145` (2), `R0208` (2), `R0948` (1) | range wrapper | MISSION-DROP-002, ITEM-SPAWN-027, MISSION-SEAT-012, TRIG-RETURN-042, MISSION-DROP-074 |
| shop stock | `R1779` (3), `R1711` (2), `R1038` (2), `R1031` (2), `R1035` (2), `R1627` (2), `R1715` | range wrapper | SHOP-RNG-008, SHOP-EFFALT-071, ITEM-155, SAV-775 |
| random item | `L13569` (float), `L09853` (1), `L13570` (3) | float then range wrapper | this card |
| town square | `R1906`, `R1383`, `R1489`, `R1924`, `R1925`, `R1907`, `R1916`, `L11546`, `R0706` | raw, `n*rand()/32767`, `rand()%100` | TOWN-505, TOWN-MARKER-508 |
| tavern | `R1902` (3) | raw, `rand()/16 + 3000` | TOWN-409 |
| shop interior | `L09858` (2), `L09664` (1), `R1539` (1) | raw, `n*rand()/32767`, `rand()%5` | SHOP-109, SHOP-ANIMATION-085 |
| school | `L11522`, `L11521` (2 each), `R1971` (3), `L13571`, `L13572` (2 each) | raw, `n*rand()/32767`; `rand()/10` | TOWN-499, this card |
| music | `R2050` (1), `R1230` (2 per swap) | raw, unsigned `rand()%n` | MAGIC-286, VIDEO-MUSIC-056 |
| voice speaker and recording | `R2089` (3), `R0578`, `R0579` (1 each) | raw, `n*rand()/32767`; `rand()>>13`, `rand()>>14` | VIDEO-067, ANIM-119 |
| item stars | `R2171` (2 per pair) | raw, `rand()/511 + 8` | ITEM-STARPIX-098, SESS-083 |

Within one routine the draws run in address order along the executed branch;
`evidence/sites.tsv` gives each site's instruction window.

- **Random item kind.** `L13569` draws u from `L13564` and selects
  `Weapon` (u < 0.4), `Armor` (u < 0.65), `Shield` (u < 0.8) or `Potion`
  (`[L13573]`, `[L13574]`, `[L13575]`), then calls the generator
  `L09853` with that kind; the generator's range calls are
  `R0861(12)+1` at `L13576` and, in `L13570`, `R0861(v-lo)+lo`
  with v from `L13577`, `R0861(5)` and `R0861(16)`. Callers: the scatter `R0945`,
  `L08216` (two), `L13578` and `L09853`.
- **School timers.** `L13571` and `L13572` each draw `rand()/10` into a
  delay global (`L13579`, `L13580`) on first use, and again when more
  than delay + 3000 ms have passed since the stamp while `+0x324 & 3` is clear (`L13581`, `L13582`,
  from `timeGetTime`); both are reached from the school paint `R1487`.

**Confidence.** High for the forms, read at each call site. Medium that the
family list is complete: it is bounded by the MAGIC-279 direct-call census.

### MAGIC-286

- **Replace** `R2050(list)`, when the player buffer `+0x9c` is set: stop
  `R1233`; copy the list; n = its count; one draw, `rand()%n` (unsigned
  `div`) at `L13583`; then `R1232(start)`.
- **Order build** `R1232(value)`: calls `R1230(+0x20)`, which writes the
  identity order 0..n-1 and, when the mode word `+0x20` is non-zero (Random
  Order), runs n swaps, each drawing a = `rand()%n` then b = `rand()%n` and
  exchanging `order[a]` and `order[b]` (VIDEO-MUSIC-056). It then sets the
  current position to the index holding `value`, so the start track does not
  depend on the order.
- **Stop** `R1233`: when `+0x9c`, `+0x10` and `+0x18` are all non-zero it
  calls `R1232(+0x1c)`, an order build.
- A replace therefore draws 1 time with Random Order off, and 1 + 2n times
  with it on, plus any order build its stop makes. The Random Order setter
  path through `L03131` calls `R1230` and `R1232` directly.
- Callers of `R2050`: nine screen routines reached from the frame window
  procedure (`R1315`, `R1317`, `R0816`, `R1318`, `R1319`,
  `R1320`, `L08084`, `R0909`, `R2087`). The service `L13584`,
  run from OnIdle (SESS-082), calls the stop at `L13585`. All run on the
  main thread.

**Confidence.** High for the draw counts and order, read whole. Medium for
when the service's stop call runs.

**Unknown.** The service's stream-end conditions that reach `L13585`.

## Cast messages and Fire Ball target size

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-287 | Spell apply sends a cast through the target sender when Spell Target is 1 and the cell sender otherwise; Prismatic Spray sends 0x8a or 0x8c, and 0x8b is stored only by those two senders, so spell 14 never sends 0x8b. | High | ✔ promoted | [EXP-0509](../experiments/EXP-0509-flight-records/) |
| MAGIC-288 | The client picks a cast's target word or aim cell by the picture's Homing key: Shield's cell bytes are read as a unit ID; a 0x8b of a picture with no row reads a null or out-of-array slot; a null target leaves the segment word stale. | High / Unknown | ✔ promoted | [EXP-0509](../experiments/EXP-0509-flight-records/) |
| MAGIC-289 | Fire Ball's area and burst retain one target point; the burst sits at its cell centre without the fine byte, and AreaEffect +0x49 stores spell Radius rather than target size. | High | ✔ promoted (partially retracted) | [EXP-0509](../experiments/EXP-0509-flight-records/); [EXP-0527](../experiments/EXP-0527-projectile-flight/) |

### MAGIC-287

- Spell apply `R0268(caster, target, x byte, y byte)`, `this` = spell
  (`+8` ID). Data.bin spell parameter k is the Spells title k + 1: p4 Spell
  Target, p5 Delivery, p7 Speed, p8 Distribution, p9 Radius.
- The segment word starts at 0 (`L05387`). For Delivery 2 it is
  distance / Speed (`L13752..L13753`), set to 5 for spells 13 and 14
  (`L05061`). For any other Delivery, `R0416` (caster `+0x3c` == 0)
  makes the routine return with no message (`L03033..L03035`).
- Spell 14 calls `R0269` (`L03028..L03027`), whose only sender is
  `R0619`: 0x8a (`L05305`), or 0x8c (`L03023`) for a source without a
  client ID. Every other spell calls `R0621`: p4 == 1 selects the target
  sender `R0617` (`L03024`), else the cell sender `R0618`
  (`L03025`).
- Both senders write 0x86 into the shared buffer `L03042` with picture
  byte `+0xc` = 2 × spell + 8, and rewrite it to 0x8b when the source word
  `+0xe` is 0, putting the source cell at `+0xa/+0xb`. The target sender
  puts the target ID word at `+0xd` and the segment word at `+0xf` only for a
  non-null target. The cell sender puts the point's cell bytes at
  `+0xd/+0xe` and the segment word at `+0xf`.
- The `.text` opcode sweep finds 0x8b stored as an immediate only at
  `L03021` and `L03022`, and each sender has one rel32 caller.
  Register-form opcode writers and senders that reuse the shared buffer
  without writing `+9` are closed by `ANIM-110` and `ANIM-122`.
- Shipped routing (28 spells): target sender for 1, 5, 6, 10, 11, 13, 15,
  16, 20, 22, 23, 24, 27, 28; cell sender for 2, 3, 4, 7, 8, 9, 12, 17, 18,
  19, 21, 25, 26; 0x8a/0x8c for 14.

**Confidence.** High: the branch, both senders and the immediate sweep are
listed, and `ANIM-110` and `ANIM-122` close the register-form and
buffer-reuse cases. The spell-14 clause is read directly at
`L03028..L03026`. The sweep does not see an opcode copied by a message
relay.

**Evidence.** [EXP-0509](../experiments/EXP-0509-flight-records/),
`evidence/q1-listings.txt`, `evidence/q1-opcode-sweep.txt`,
`evidence/q1-spell-routes.tsv`.

### MAGIC-288

- Client arm 0x86, even picture: with the picture at or above the registry
  count, or a null slot, the caster aims at its own x/y with target 0. With
  slot `+0x2c` (Homing) non-zero, the target is the word at `+0xd`. Otherwise
  the aim is cell `+0xd/+0xe` × 256 + 128 with target 0.
- Client arm 0x8b (`L05320`) takes the slot through `L13754` with no
  bound and no null test and reads `[slot + 0x2c]` at `L13755`. Homing
  selects the target word `+0xd`, else the aim cell. Segments = word `+0xf`,
  actionphase −1, action 1.
- `projectiles.reg` (EN = RU) Homing 1 rows: 10, 18, 20, 28, 30, 34, 36, 40,
  44, 52, 54, 62. Cast pictures with no row: 14, 16, 22, 26, 32, 38, 42, 46,
  48, 50, 56, 58, 64.
- Shield (18) has Spell Target 2, so the cell sender fills `+0xd/+0xe` with
  cell bytes, and picture 44 has Homing 1: the client reads the packed cell
  as a unit ID.
- A 0x8b of a picture with no row: `L13754` returns array + 4 × picture
  with no bound. For a picture below the array count (spells 3, 4, 7, 9, 12,
  15, 17, 19, 20, 21, 24 and 25, pictures 14 to 58) the slot is null and
  `L13755` reads `[0 + 0x2c]`. The highest row ID is 62, so picture 64
  (spell 28) is past the last row; unless the array is larger, the read
  takes whatever lies past it, not a null slot. The array count (the global
  `L02840` that arm 0x86 tests) was not measured.
- The target sender with a null target writes 0 into `+0xd/+0xe` and leaves
  `+0xf` holding the shared buffer's previous value.

**Confidence.** High for the arm and sender code (listings). Unknown which
shipped sources lack a client ID, so whether play reaches the null read or
the stale segment word.

**Unknown.** What a Shield caster does with a unit ID made of cell bytes
beyond the cast producer's missing-target return. The registry array count,
which the loader's allocation sets. Which shipped sources lack a client ID:
an owner save taken while such a source casts would show it.

**Evidence.** [EXP-0509](../experiments/EXP-0509-flight-records/),
`evidence/q1-listings.txt`, `evidence/q1-projectile-rows.tsv`,
`evidence/q1-spell-routes.tsv`.

### MAGIC-289

- Spell apply and the effect creator compute the point by the same
  branches (`MAGIC-245`). The shared shape/delivery suffix beginning at `L14298` builds for Distribution other than 1 an AreaEffect
  `R0652` with the local point and parameter 9 (`L05354..L03047`).
  For Delivery 2 it wraps that object in a SpellTransport `R0633` with
  the caster's position and parameter 7, Speed (`L05108..L03052`). The
  call site `L13756..L03052` pushes Speed, the caster's `+0x10`
  Position and the AreaEffect (stored to that local at `L13757`), and no
  target. MAGIC-293 measures the constructor and stationary countdown; the child owns the destination and no target size is added.
- The AreaEffect constructor stores `+0x44`, `+8` = 0, `+0x48` = 0,
  `+0x49` = parameter 9 (Radius, 1 for Fire Ball), `+0x4b` = 0 and `+0x4c` =
  0. Its base `L05979` and the token `R1009` keep a copy of the point at
  `+0x10`.
- Position (`R0287`): cell x `+0`, cell y `+1`, packed word `+2`, fine x
  `+4`, fine y `+5`, dword `+8`. The constructor and both copies
  (`R1010`, `L05872`) never write bytes 6 and 7.
- The blast sends the cell bytes of `+0x10` (`ANIM-148`); client arm 0x86
  places the record at cell × 256 + 128 on each axis, so the fine byte is
  lost. The record has no size field (`ANIM-123`).
- Per axis, anchor cell c (`evidence/q4-points.tsv`): a size-2 target at
  fine 128 gives word c × 256 + 255, burst at the anchor cell's centre; a
  size-3 target at fine 128 gives cell c + 1, the footprint centre. A homing
  client record aims at `+0x58` = cached x + 128 × (TileSize − 1), which is
  c × 256 + 256 for a size-2 unit at fine 128.

**Confidence.** High for the retained burst cell and absence of a target-size field. The former Medium transport-flight interpretation is partially retracted; MAGIC-293 gives the stationary wrapper, child destination and shared-tail entry.

**Unknown.** A saved Fire Ball with a multi-cell target remains unread
(`MAGIC-245`).

**Evidence.** [EXP-0509](../experiments/EXP-0509-flight-records/),
`evidence/q4-listings.txt`, `evidence/q4-points.tsv`.


**Amended.** The default-entry and transport-flight/no-own-Position clauses are partially retracted in `claims/retracted.md`. Positive damage enters `L14298`; SpellTransport is a stationary countdown whose child retains the destination (MAGIC-293). The burst cell, fine-byte loss and no-target-size clauses stand.

## Flight destination and application

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-293 | Ordinary actor PointEffect delivery retains an actor pointer; Fire Ball AreaEffect retains a fixed Position and applies to current occupants of its radius-1 square after a separate transport countdown. | High / Unknown | ✔ promoted | [EXP-0527](../experiments/EXP-0527-projectile-flight/) |
| MAGIC-294 | Prepared DirectDamage fixes base/spread/school before its transport wait, then resolves RNG and current victim resistance and subtracts HP at application; its local actor applier has no HP or distance gate. | High | ✔ promoted | [EXP-0527](../experiments/EXP-0527-projectile-flight/) |
| MAGIC-295 | The inspected ROM1 EN/RU executables, unit/projectile registries and all 28 spell parameter rows are equal; these inputs select the same measured flight and application branches. | High | ✔ promoted | [EXP-0527](../experiments/EXP-0527-projectile-flight/) |

### MAGIC-293

Positive damage preparation jumps from `L14299` to shared suffix
`L14298`. It bypasses default constructor entry `L03046`, then reads
Distribution and Delivery in the common tail. This corrects the default
entry shorthand in MAGIC-289 without changing its burst-cell/size facts.

Distribution 1 constructs PointEffect `R1046`. It stores raw target
pointer `+0x44`, child effect `+0x48`, and a copy of target Position at
`+0x10`. Its tick `R0266` uses the retained actor pointer, not that copy
or a cell occupant lookup. For an actor-type target with Player owner
`+0x14` nonzero it calls child virtual `+0x3c` and retires. No range,
footprint or HP test precedes that local dispatch. A moved actor can
receive the prepared effect at its new position while the pointer remains
valid and bound. The Building branch has its separate type test and lacks
the actor owner guard.

Fire Ball Distribution 3 constructs an AreaEffect holding the fixed point
computed at preparation (`MAGIC-245`), radius byte `+0x49=1` and child
`+0x44`. Delivery 2 constructs SpellTransport with that child. Constructor
`R0633` sets child `+0x44`, second child `+0x48=0`, and word countdown
`+0x4c=low16(trunc(distance(caster Position, child Position)/Speed))`.
The helper measures XY Euclidean point distance with native integer/FPU
boundaries. The tick decrements the word and, at signed result <=0,
enqueues the child, clears both child fields and sets retirement byte
`+0x40=1` (`MAGIC-DELIVERY-170`). It neither moves a point nor tests a
target, path or collision. A zero initial count transfers on its first tick.
After construction, the shared caller overwrites this counter with 10 for
spell IDs 13 and 14 at `L03086`, before enqueueing the wrapper. Lightning
and Prismatic Spray therefore use this simulation count, independently of
their normal 13-call visual records.

The blast `R0630` sends the burst and visits the fixed destination's
inclusive square X=cx-1..cx+1, Y=cy-1..cy+1. Each visited cell supplies
ordinary unit, second unit and Building occupancy in that order; every
non-null pointer is passed to `R0267`. There is no pointer deduplication
across cells (`UNIT-AREAVISIT-071`, `UNIT-AREADIRECT-072`). Fire Ball copies
the DirectDamage block and divides its base/spread by target size squared
per reached call. Moving the originally selected actor out of this square
does not move the area; another current occupant can be affected. This is
cell/footprint occupancy, not collision along the visual flight or a radial
distance test. The burst record's cell centre drops the fine byte
(`MAGIC-289`, whose transport-flight/default-entry clauses are partially
retracted here).

**Confidence.** High for the complete named constructors/ticks/blast,
shared-tail branch, local occupancy application and prepared-actor guard.
Unknown for pointer lifetime and native scheduling, as bounded below.
Four PointEffect trials execute the tick with type/apply services stubbed;
18 transport calls execute the tick with enqueue stubbed. These establish
dispatch/countdown, not native child scheduling or damage. Existing area
claims establish occupancy aliases and size normalization.

**Unknown.** Complete lifetime of the retained actor pointer after death,
deletion, ID reuse or leave-map; null restored-pointer behavior; native
ordering of child enqueue/tick versus client flight and burst draw. A
native pointer/schedule trace or full static lifetime closure would settle
these. The separate latent second-child constructor is not generalized.

### MAGIC-294

The prepared effect's combat block is at `+0x48`. Its base, spread and
school are bytes `+0x5b/+0x5c/+0x5d`, filled from the cast's power-scaled
spell scratch before wrapping/delay (`MAGIC-DMG-005`). This is preparation
time, not necessarily the client visual-release frame.

`R0564` calls target virtual `+0x4c` with this prepared block and source
pointer `effect+0x44`, then immediately subtracts the returned low word from
actor HP `+0x94`. The complete applier has no actor HP, source HP, current
range, endpoint or path-occupant guard. The complete actor resolver
`R0265` has no direct HP operand or position/reach admission predicate.
Its elemental damage roll and current target protection remain
`MAGIC-RESIST-006`: random base+spread, school-specific current protection,
native rounding and clamp. The source's and victim's current effect state
can affect the resolver (`HERO-DAMAGE-022`).

The physical dead-shooter refusal is in `R0246`, which this payload route
does not call. A prepared payload reaching a surviving valid actor pointer
is therefore not cancelled by that physical gate. PointEffect's bound-owner
gate and AreaEffect's occupancy selection are separate (MAGIC-293).

**Confidence.** High for the named complete applier/resolver's local fields,
calls and absence of direct HP/flight predicates, and the reused damage
preparation/resistance contracts. This is not a global absence claim about
all called effect services or a proof of pointer validity after death.

### MAGIC-295

SHA-256 and byte comparison identify one EN/RU executable witness, not
independent locale corroboration. Both installed unit registries and both
projectile registries parse to equal values. All numeric parameters of
the 28 Spells rows compare equal. `inputs.txt`, `unit-shots.tsv` and
`spell-routes.tsv` record the population and equality; whole Data.bin and
world.res equality is not asserted.

**Confidence.** High for these read input populations. The executable bytes
are equal; the route-selecting data compares equal under the cited ROM1
registry/Data.bin reader. No runtime locale environment, external mod,
asset appearance or native scheduling equality is claimed.

## Death and departure lifecycle

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-297 | Prepared spell source cleanup tests owner+14 rather than HP: the global effect still ticks after attribution clear, PointEffect retains its victim, and transport expiry has no local caster-HP gate. | High / Unknown | ● active (branch candidate) | [EXP-0528](../experiments/EXP-0528-death-lifecycle/) |

### MAGIC-297

Manager `R0641` zeros effect source attribution `+3c` if the retained actor's owner `+14` is zero, then calls effect virtual `+18` regardless. PointEffect `R0266` separately tests the child source `+44` and clears it on owner loss; its own victim `+44` remains. Actor delivery calls the retained victim's type predicate, then tests victim owner `+14`, invokes child virtual `+3c` and retires. Its local actor branch has no HP/range/off-map test.

DirectDamage `R0564` receives the prepared block and retained victim, invokes victim virtual `+4c` and subtracts HP. This local body does not require living caster HP. Transport `R0634` decrements its word counter, enqueues retained children on expiry, clears child pointers and retires, without reading actor HP in that body. MAGIC-293/294 supply the prepared child and application contract; virtual callees remain a separate boundary.

**Confidence.** High for the named local stores, branch predicates and call order. The weakest new dependency is aligned x86 decoding and the selected branch/table identity; the committed windows preserve those boundaries. Unknown for the whole-lifetime or scheduling alternatives named below.

**Unknown.** Complete source/victim allocation lifetime, null-victim safety and reached virtual side effects. Close referring-pointer owners and delivery/destructor callees; local absence of an HP gate is not a global safe-dead-caster promise.

**Evidence.** [EXP-0528](../experiments/EXP-0528-death-lifecycle/EXP-0528.md), [w27-effect-manager.txt](../experiments/EXP-0528-death-lifecycle/evidence/w27-effect-manager.txt), [w34-effect-vtables.txt](../experiments/EXP-0528-death-lifecycle/evidence/w34-effect-vtables.txt), [w52-effect-input-cleanup.txt](../experiments/EXP-0528-death-lifecycle/evidence/w52-effect-input-cleanup.txt), [w53-direct-damage-input.txt](../experiments/EXP-0528-death-lifecycle/evidence/w53-direct-damage-input.txt), [w55-spell-transport-tick.txt](../experiments/EXP-0528-death-lifecycle/evidence/w55-spell-transport-tick.txt)

## Retained actor-cast policy target

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-298 | The selected actor-cast policy uses a nonnull target without local HP, terminal-action or off-map rejection and queues it in Orders+28; null target instead triggers acquisition. | High / Unknown | ● active (branch candidate) | [EXP-0528](../experiments/EXP-0528-death-lifecycle/) |

### MAGIC-298

The 27-entry policy table binds policy `0x0d` to `R0018`. Its nonnull
argument branches from `L06086` to `L06087`, bypassing candidate acquisition.
A retained nonnull target queues command `Orders+8=8`, target `+28`, spell `+30`
and range derived from the spell. This complete local body contains no target
HP, action `+54=0x10` or off-map bit 8 rejection. Null target follows candidate
acquisition and `R0021` filtering instead.

Attack/follow terminal checks in AI-469 are separate from this cast policy.
Actor-cast application reads current actor `+5c` as AI-471 states; the queued
policy target is not an immutable released-effect target. MAGIC-297 bounds the
prepared PointEffect's later target-owner delivery gate.

**Confidence.** High for the table identity, complete local target branch and
queued stores. The weakest dependency is the selected argument and policy-arm
identity. Unknown for eligibility through callers and target pointer lifetime.

**Unknown.** Complete cast-policy callers, invalidation callbacks, replacement
cast input setter and pointer safety after destruction. Trace those entries and
retained-target transitions before asserting a universal dead/off-map cast result.
The provisional `w64-queued-cast` label is an attack setter, not cast evidence.

**Evidence.** [EXP-0528](../experiments/EXP-0528-death-lifecycle/EXP-0528.md),
[w41](../experiments/EXP-0528-death-lifecycle/evidence/w41-actor-policy.txt),
[w65](../experiments/EXP-0528-death-lifecycle/evidence/w65-cast-policy.txt),
[w66](../experiments/EXP-0528-death-lifecycle/evidence/w66-actor-policy-dispatch.txt),
[w42](../experiments/EXP-0528-death-lifecycle/evidence/w42-candidate-filter.txt).

## ROM1 cast damage and duration sources

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-300 | The seven row-driven harmful ROM1 book ids copy freshly scaled Spell bytes into DirectDamage before delivery; target application reads that payload, not the popup aggregate. | High / Medium | ✔ promoted (branch candidate) | [EXP-0535](../experiments/EXP-0535-cast-damage-source/) |
| MAGIC-301 | The decoded ROM1 DirectDamage unit path narrows scaled damage to bytes, draws inclusive CRT spread, then applies signed resistance with a 0.75 bias; buildings use a separate minus-five rule. | High / Medium | ✔ promoted (branch candidate) | [EXP-0535](../experiments/EXP-0535-cast-damage-source/) |
| MAGIC-302 | ROM1 Fire Sacrifice, Poison Cloud and Heal bypass the ordinary row-driven harmful damage rule; their decoded arms use caster HP/mana, periodic magnitude, or a shifted healing interval. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0535](../experiments/EXP-0535-cast-damage-source/) |
| MAGIC-303 | ROM1 popup duration is Spell+10; status arms recompute Effect+42, while template counters and AreaEffect+4c give separate lifetimes for several offered ids. | High / Medium | ✔ promoted (branch candidate) | [EXP-0535](../experiments/EXP-0535-cast-damage-source/) |
| MAGIC-304 | The decoded ROM1 ordinary timer decrements counters only at 9600 or below; active ordinary areas decrement by one before pulsing, so a stored duration word alone does not prove elapsed lifetime. | High / Medium | ✔ promoted (branch candidate) | [EXP-0535](../experiments/EXP-0535-cast-damage-source/) |
| MAGIC-305 | The two installed ROM1 EN/RU executables and all 28 parsed Spells rows match, including Effects strings; their whole Data.bin payload hashes differ. | High | ✔ promoted (branch candidate) | [EXP-0535](../experiments/EXP-0535-cast-damage-source/) |

### MAGIC-300

The 24 book ids are the dwords at L00199. Their row-driven harmful
DirectDamage ids are 1, 2, 3, 9, 13, 14 and 21. The positive damage-column
population also contains Heal 6 and non-book Drain Life 11; these ids skip
the generic allocation and enter separate arms. Fire Sacrifice 4 and Poison
Cloud 8 are additional HP-damage paths without positive damage columns
(MAGIC-302). The other offered ids are 5, 7, 10, 12, 15, 16, 18, 19, 20,
22, 23, 24, 25 and 26. Rows 11, 17, 27 and 28 are not book cells.

Spell::Apply at R0003 obtains Sphere from the row reference at Spell+4.
For caster+68 zero it reads signed i16 school skill at caster+a8+2*Sphere
and signed i16 Mind at+88, adds them in signed32, subtracts 30 and clamps
to 0..100. The alternate caster+68 branch obtains an effect and reads its
signed i16+42, or uses zero for a missing effect; that branch has no power
clamp. At L14398 it fills the Spell using the low byte of this power.
It separately computes signed32 power/30+1 with a binary64 spill for later
status arms. These are Apply preparation reads, not reads of the popup.

When zero-extended Spell+0e plus+0f is positive, except ids 6 and 11,
Apply constructs a 0x60-byte DirectDamage at L14399..L14400. Its
constructor initializes the combat block at+48. Setters copy Spell+0e/+0f
to payload+5b/+5c and write kind at+5d. Sphere 1..5 selects kind 1..5.
The payload carries id at+c and a conditional caster source at+44.
It contains no Spell reference used by the decoded damage consumer.

PointEffect construction at R1046 stores its Effect pointer at+48 and
target at+44. The read Tick invokes Effect virtual+3c; the transport Tick
releases the child through the known registration path. Area application
at R0267 invokes the same Effect virtual+3c for admitted targets.
DirectDamage virtual+3c is R0564: a unit receives the payload combat
block+48 and source+44 through target virtual+4c. Resistance and random
spread are resolved there. No row or current caster power is reread by
this complete consumer (MAGIC-301).

The reused MAGIC-CASTCLOCK-171 places ordinary Apply preparation in actor
phase 5; id 14 prepares per selected victim in the admission fan at R0269.
The decoded cast-entry window agrees with that exception. The values are
copied before the decoded point/transport consumer reaches the target.

**Confidence.** High for the complete listed local reads, stores, table
population and id grouping. Medium for the whole cast/release schedule and
dynamic receiver join, reusing MAGIC-DELIVERY-170, MAGIC-CASTCLOCK-171 and
HERO-DAMAGE-022. This does not establish an image-wide absence of later
payload writers or a runtime sampling witness.

**Unknown.** Every possible payload mutation, receiver class and exact
elapsed interval between admission, Apply and HP application. A bounded
writer/receiver census and authorized whole-cast trace would settle these.

### MAGIC-301

In R0625, power is u8 and row p16/p17 are signed32. Let T denote
R0279's signed64 truncation toward zero, and u8/u16 denote low bits.
The encoded sequence is f=binary64(power/30+1), then B=u8(T(p16*f))
when p16>0, otherwise B=0. For p17>0, S=u8(T(p17*f-B)); otherwise S=0.
The subtraction uses the already narrowed, zero-extended B before T.
The qword f spill is binary64; the following products/subtraction are
x87 operations, not a demonstrated float 32 computation.

R0279 saves the x87 control word, sets rounding-control bits to 11,
FISTP-converts to signed64, restores the word and returns EDX:EAX.
Damage storage takes AL. Other callers take AX or EAX. This fixes
conversion rounding, not the precision or rounding of prior operations.

R(n) at R0861 returns zero without a draw for n=0. Otherwise it calls
R0179 once. The CRT updates its state by 214013*x+2531011 modulo 2^32
and returns (state>>16)&32767. The wrapper computes signed32 low product
r*(n+1), adds the sign correction and arithmetic-shifts by 15, implementing
truncation toward zero of that product/32768. For the spell's u8 spread,
there is no product overflow: R(S)=floor(r*(S+1)/32768), in 0..S inclusive.
Equal raw-r weights do not give exactly equal endpoint buckets unless
S+1 divides 32768. The state is the current CRT context's+14, as in
MAGIC-284; this experiment did not enumerate every RNG consumer.

DirectDamage's combat initializer zeroes its physical base/spread.
Nevertheless R0265 runs the preceding physical calculation: zero physical
spread skips that draw; active Bless/Curse can each consume R(100); the
accuracy step always consumes R(200)-100. Elemental damage is admitted when
its byte pair is nonzero and either the hit succeeds or the physical pair
is zero. Thus pure DirectDamage is not vetoed by that accuracy result,
but its spread draw follows those earlier calls in the shared stream.

Fire Ball id 2 has a target-side AreaEffect exception before that resolver.
R0267 copies its DirectDamage, obtains two zero-extended byte results
from target virtual+1c and multiplies them in signed32. It signed-IDIV
divides each zero-extended copied B/S byte by that product and writes the
low bytes, then applies the copy. Thus stable equal virtual results q
give divisor q*q; the original payload is retained. Zero product would
fault at IDIV. Receiver meaning and admitted nonzero values need the
virtual-method contract; no global nonzero guard is claimed.

Elemental v=B+R(S) is signed32. Kind 1..5 selects signed i16 target resistance
at+c4,+c6,+c8,+ca,+cc, respectively. Zero resistance keeps v directly.
Nonzero resistance computes the x87 sequence v*(100-r)/100+0.75, takes
T's low EAX and signed max(result,0). Only a positive component enters
the aggregate, whose return is also clamped at zero. The elemental branch
does not subtract the physical branch's flat absorption. The three recorded
unit virtual+4c slots all point to R0265 (HERO-DAMAGE-022).
R0564 subtracts the low 16 return from target HP word+94 without a local
HP floor. The word operation can wrap for arbitrary extreme HP states.

For a target admitted as Building, R0564 calls R0653 instead. A null
combat block or zero signed i16 building+44 gives zero. Only positive u8
spread admits B+R(S); it subtracts five and returns zero when the signed
result is nonpositive. The complete body reads no elemental resistance or
kind. The caller subtracts low 16 from building HP+42, then clamps the
signed i16 stored result at zero. A zero spread therefore suppresses even
a positive base on this building path.

**Confidence.** High for ordered instructions, widths, constants and local
branches in the committed windows. Medium for the full dynamic unit/Building
dispatch join. The arithmetic is an encoded operation contract, not a claim
that host floating-point evaluation reproduces every native integer boundary.

**Unknown.** Entry x87 precision/rounding state, intervening RNG consumers,
and receiver classes outside the three recorded unit slots. A control-state
witness and bounded receiver/consumer census would settle these.

### MAGIC-302

Fire Sacrifice 4 has p16=p17=-1. Its Apply arm sums signed i16 caster
HP+94 and mana+9a in signed32. B=min(HP+mana,255). It computes
S=min(min(HP+mana+power,512)-B,255), without lower clamps, and writes their
low bytes to Spell scratch. It resets caster HP to 1 and mana to zero,
constructs a DirectDamage and copies the pair through the fire setter.
These HP/mana reads occur in Apply preparation, after admission's separate
mana-cost path, not in the target's damage resolver. Target resolution then
uses MAGIC-301. No positive row damage pair is displayed for this id.

Poison Cloud 8 also has p16=p17=-1. Its Effects string is
health=-2:continuous 8. The parsed template carries signed word magnitude
at+40 and a word counter at+42. Apply scales magnitude using the signed
full-power f=power/30+1 and takes T's low 16; it does not create a positive
damage-column pair. In the complete id 8 branch of R0565, v=-s16(Effect+40).
Zero water resistance at target+c6 keeps v; otherwise signed32 low IMUL
v*(100-s16(resistance)) is loaded into x87, divided by 100, biased by 0.5
and truncated to low EAX. A nonzero result is subtracted from target HP+94
as a word. This branch has no random draw or local HP floor. The retained
template counter is 128; continuous timer admission uses the old counter
modulo eight before decrement (MAGIC-303, MAGIC-304; MAGIC-POISONINPUT-157,
MAGIC-POISONPHASE-159).

Heal 6 uses row-driven B/S but calls R1715(S), which is 1+R(S-1).
For positive S the result is B+1..B+S, rather than the popup's B..B+S.
For S=0 the wrapper calls R(-1), consumes a CRT draw, multiplies by zero
and returns one; Heal therefore still requests B+1. Its arm caps the
requested amount at signed maxHP-currentHP before calling R0671.
The read target gates include HP>-10, nonzero maxMana and a diplomacy
branch. Native HP-update helper R0671 was not newly decoded.

Drain Life 11 is outside the book population. Its Apply arm also draws
B+1..B+S, narrows to signed16 and caps against signed current targetHP+10.
A positive amount subtracts the target HP word and calls the caster's
R0671 helper. Neither the Heal nor Drain arm reads elemental resistance.
They do not share the generic DirectDamage target calculation.

**Confidence.** High for the complete Apply/id 8 branches, table values and
R wrapper. Medium for the template parser's string/decimal helper join and
the unread healing helper, reusing MAGIC-EFFECT-015 and MAGIC-SING-019.

**Unknown.** Full native healing-helper behavior and parser helper edge
inputs outside the retained shipped strings. Their complete local decodes
would settle those joins. Runtime target eligibility was not observed.

**Amended.** `MAGIC-465` reads the Heal arm's diplomacy branch: it exits to the epilogue when the low bit of the caster-to-target byte is 1 (Medium: polarity from `AI-FILTER-001`).

**Amended.** By `MAGIC-485`: the Heal gate read as "nonzero maxMana" tests s16 `+0x98`, the health regeneration period; Catapult and Ballista ship a zero period, so the gate skips them unless `+0x98` is written later (writers not censused, Medium).

### MAGIC-303

At Apply preparation, signed32 power is the clamped skill+Mind-30
for caster+68 zero, or an unclamped signed i16 effect power for its alternate
branch (MAGIC-300). T is the truncating signed64 helper. Ordinary book status
ids 5, 10, 16, 18, 22, 23 and 24 compute D=u16(T(pow(1.025,power)*p14*16))
and store it into Effect+42. The p14 row values are 30 for protections and
15 for Shield, Bless and Haste. This overwrites the Effects-string duration;
these arms do not read Spell+10. The same arm families cover non-book
Curse 27 and Slow 28.

Invisibility 15 uses literal 3*16*pow(1.05,power), compares the result with
65000, chooses the cap when not below it, spills the chosen binary64 and
stores u16(T(value)). Its positive p14=20 is a gate, not the multiplier.
Popup filling has the same encoded formula with its u8 power input.

Stone Curse 20 first computes D=u16(T(pow(1.025,power)*10*16)). For an
admitted unit it multiplies zero-extended D by 100-signed i16 Earth
resistance+ca using signed32 low IMUL, signed IDIV 100, then low 16 storage.
A resulting zero is replaced by one. For resistance 0..100 and ordinary
power this is floor(D*(100-r)/100), with a minimum of one. There is no
general positive cap for arbitrary signed resistance. A separate mode-4
charge branch divides the word by seven and adds ten; ordinary book
duration mode is distinct.

Freezing Cloud 7 retains its Effects-string duration 20 counter 320. Light 12
retains duration 1 counter 16. Poison 8 retains continuous 8 counter 128.
Their Apply arms scale signed word magnitude but do not overwrite that
template counter. The parser scans the whole Effects string; its decimal
duration path multiplies the integer by 16 and stores a low word. Darkness 17
is outside the book and shares Light's counter arm.

For area distributions 3/4, Apply initializes AreaEffect+4c to u16(p11<<4).
If nonzero, it adds signed (power<<4)/10 and narrows the sum to u16;
AreaEffect mode+8 is then 1. Thus Wall of Fire 3, Freezing 7, Poison 8 and
Wall of Earth 19 use 240+trunc(16*power/10); Light 12 uses
320+trunc(16*power/10), before word narrowing. This counter is separate
from the inner Effect+42. Distribution 5 instead sets mode 2 and clears+4c
to zero, even for Meteor Storm 21 whose p11=10 gives a popup duration.
Acid Stream 9 and Fire Sacrifice 4 share this staged distribution.

The remaining book ids 1,2,6,13,14,25,26 have no popup duration. Teleport 26
sets a delivery transition counter to 10; this is not a popup Effect lifetime.
Control Spirit 25's separate actor construction is not a duration-line arm.
The full staged-area transition helpers were not read (MAGIC-304).

**Confidence.** High for local formulas, row populations and stores. Medium
for the shipped Effects-string parser/helper join and complete native
lifecycle. The ordinary sequence converts signed p14 to a binary64 spill, calls
pow with the base and binary64 signed power, multiplies the return by
the spilled p14 and then by binary64 16, calls T, and stores AX.
All pow calls are identified by the reused native contract;
their encoded bases are reconstructable immediates in the listings.

**Unknown.** CRT pow internals, entry x87 state, and exact boundary values
of the transcendental formulas. A bounded pow decode/control-state witness
would settle them. Total staged-area lifetime needs its transition helpers.

### MAGIC-304

R0674 admits a timer only for mode bits 1 or 2. A mode 4 charge count
is not decremented by that timer. At R0673, continuous bit 2 invokes its
virtual+40 pulse when the old zero-extended Effect+42 is divisible by 8,
before the decrement guard. The guard skips decrement for a word>9600.
Otherwise it subtracts one as a word. A resulting zero invokes inverse
virtual+44 only for a noncontinuous effect, clears the target spell bit,
notifies when appropriate, and ORs retirement bit 128 into the mode.
An initial zero wraps to 65535 and subsequent calls skip decrement.
Values>9600 therefore cannot expire through this decrement alone; other
removal paths were not enumerated. For a continuous value>9600 divisible
by 8 the pulse can recur on every admitted timer call.

In the complete ordinary-area Tick branch at R0629, active+48 equal 1
and positive zero-extended+4c cause a word subtraction of one (L14401 SUB dx, 1). A pulse
occurs when the new counter is divisible by 16, including zero. Entry
counter zero performs expiry instead. The final pulse at counter zero can invoke the inner Effect application
before area expiry. That Effect has its own counter; the area counter
does not establish the remaining duration of a refreshed attachment. The selected timer contracts do not prove total
wall-clock seconds or frame cadence.

The attachment body at R0612 can refresh an existing same-id Effect
instead of introducing an independent lifetime. Continuous refresh retains
the old source and replaces counter state; noncontinuous refresh applies
the inverse/new values. Bless/Curse conflict handling is reused from
MAGIC-ATTACH-016 and MAGIC-POISONPHASE-159. PointEffect marks completion
after applying its payload; the recorded transport reaches its child
through its separate arrival branch (MAGIC-DELIVERY-170).

**Confidence.** High for complete local counter and branch windows. Medium
for admitted scheduler/attachment joins, not a runtime lifetime measurement.

**Unknown.** Other removal writers, the full scheduler, staged mode 2
area-transition bodies and persistence across SAVE/LOAD. Bounded local
decodes of the scheduler/stage bodies and an authorized lifecycle witness
would settle them. No save or runtime population was searched.

### MAGIC-305

The EN and RU rom.exe SHA 256 is
942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03.
The final reproduction hashes each executable independently. Code equality
is identity of one image, not independent corroboration of its behavior.

The complete derived Spells population has stored rows 28, in-memory count 29
and ids 1..28 in each root. The schema and all row dictionaries match,
including signed parameter arrays, names, spans and retained trailing
strings. The book table offers 24 of those ids. Data.bin is 88327 bytes in
each root, but hashes differ: EN
96a10beb71b0657f867a75a1ff4c4d4a536210b2d63c692a0755017a6f1b6dde;
RU 3b65650d3fd00b418ebbb3e4a6f0a3082975e2356e96f8a3eb4df7615002c27f.
The parser completes eight schema groups and eleven collections with zero
terminal residue. It validates nested table dimensions, element counts,
string lengths and monotonic cursor bounds.

**Confidence.** High for hashes and exact derived equality in the two named
installed roots. This excludes a root-specific code or Spells-input
difference for MAGIC-300..304; it does not establish identical entire
archives, display locales or runtime state.

## Effects-string duration and attached counters

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-306 | ROM1 numerical modes discard one character after the keyword and use a decimal prefix; a successful integer N is stored as low16(16*N), while initially empty input selects zero. | High / Medium | ✔ promoted (branch candidate) | [EXP-0538](../experiments/EXP-0538-effect-lifetimes/) |
| MAGIC-307 | The 14 installed ROM1 count-bearing Spells rows use different lifetime routes: four retain the parsed word, other status arms replace or bypass it, and Stone's second element is not built. | High / Medium | ✔ promoted (branch candidate) | [EXP-0538](../experiments/EXP-0538-effect-lifetimes/) |
| MAGIC-308 | A fresh unrefreshed ROM1 attachment with word W in 1..9600 retires on ordinary timer call W; retained words predict 320 calls for Freezing, 128 for Poison and 16 for Light or Darkness. | High / Medium | ✔ promoted (branch candidate) | [EXP-0538](../experiments/EXP-0538-effect-lifetimes/) |
| MAGIC-309 | ROM1 item use reaches the ordinary attachment path, while equipment dispatches apply/remove directly; no numerical mode occurs in the 2386 equipment cells per installed locale. | High / Medium | ✔ promoted (branch candidate) | [EXP-0538](../experiments/EXP-0538-effect-lifetimes/) |

### MAGIC-306

The complete mode helper prioritizes exact permanent/singleuse, then searched
charges/duration/continuous substrings. Their requested suffix lengths are
total length minus match position minus 8/9/11. One following character is
discarded without a delimiter test. The selected Right helper clamps a
negative length to zero; its zero-length copy path selects an empty string.

The integer helper returns zero for initially empty input. Otherwise it
retains a span from +-1234567890 and requests native %d conversion. The
measured dispatch selects the signed decimal route, without the auto-radix
path. Its default size is 32 bits. For consumed decimal digits, the local
accumulator recurrence is (10*a+digit) modulo 2^32; optional negation and
dword assignment are explicit. No overflow clamp appears in that loop.
The caller ignores the conversion return. No assignment leaves its
destination local unwritten rather than selecting the empty-input zero.

On a successful result N, modes 1/2/4 write low16(16*N) to Effect+42.
Scalar magnitude remains the low word at+40; range operands retain their
two low bytes. Kind 41 instead uses its suffix as power, and modes 0/8
retain the scalar dword. Under the small-decimal support contract, helper
inputs 010, 0x10, 20s and 1.5 yield 10, 0, 20, 1. Complete suffix duration20
requests 0, duration=20 requests 20, and duration1 or bare duration request
empty input. These are conditional static predictions.

**Confidence.** High for literal tables, local dispatch, character-skipping,
widths, integer recurrence and stores. Medium for complete installed-text
conversion through mutable locale/classification, end-of-buffer, pushback
and CString/heap support. The raw byte decoder examines only selected
ranges; no global parser/writer or runtime census is claimed.

**Unknown.** Arbitrary malformed/overflow acceptance and concrete values after
no assignment; the remaining support joins. A bounded helper/initialization
trace or authorized native watchpoint on input 20, 2147483648 and a lone
plus sign would settle them. No such execution was performed.

### MAGIC-307

Each installed EN/RU Data.bin has 28 Spells rows, 14 with a numerical
mode and 15 text elements. Their selected rows match exactly.
IDs 7/8/12/17 retain the text-derived Effect+42 word, conditionally
320/128/16/16. Their arms change magnitude or identity, not that word.

IDs 5/10/16/22 overwrite it with u16(T(pow(1.025,power)*30*16)).
IDs 18/24/28 use the corresponding 15 multiplier. IDs 23/27 bypass
the Effects text, use the default constructor, and write that 15 formula.
ID 20 parses only its first absorbtion element; the second defence
element constructs no Effect. Its first counter is the reused power-10
word followed by signed Earth-resistance arithmetic and zero-to-one
replacement. Invisibility 15 has no numerical mode in its Effects text
and is outside this row population. MAGIC-303 supplies its separate formula.

The row-string constructor copies the operand dword. Fresh unit attachment
also copies it through the Effect copy constructor. Refresh writes the new
word directly; continuous refresh leaves the old source/magnitude, and
noncontinuous refresh also replaces magnitude. These explicit stores
introduce no rescale or positive clamp.

**Confidence.** High for complete row enumeration, named arm dispatch,
constructor/copy/refresh stores and the one-element parser. Medium for
the native string conversion and complete delivery/callback/target joins.
MAGIC-300/303 supply the signed power, T and resistance contracts.

**Unknown.** Later callback mutations, exact pow integer boundaries and the
whole native lifecycle. A bounded receiver/callback trace and authorized
last-counter-write through retirement witness would settle them.

### MAGIC-308

MAGIC-304's ordinary timer reads the word before decrement. For an admitted
attachment with W in 1..9600 and no intervening refresh or removal, it
subtracts one per call and sets retirement on call W. Initial zero wraps
to 65535; words above 9600 skip the decrement. This is not exclusion of
other removal paths. Continuous mode pulses on the old counter modulo
eight before decrement and skips inverse application at retirement.

MAGIC-306/307's retained-word predictions give 320 calls for Freezing Cloud
7, 128 for Poison Cloud 8 and 16 for Light 12/Darkness 17. Recomputed status
rows last W calls only within the same word domain. Stone's second text
element has no timer because no Effect is built. Area+4c, popup Spell+10,
refresh and the last area pulse remain separate contracts. Poison's
retirement is not a promise to undo cumulative HP changes.

**Confidence.** High for the local counter recurrence and its conditional
call count. Medium for joined retained input values and the entire admitted
scheduler/attachment lifecycle. No elapsed-seconds or SAVE/LOAD result is
claimed.

**Unknown.** Scheduler cadence/suppression, refresh, cancellation and other
removal. An authorized mission 1 Freezing Cloud cast on a
stationary unit, then departure from the area and a count of admitted
timer calls after the last+42 write through retirement, would settle the
320-call prediction. A corresponding Light witness predicts16 calls;
Darkness needs a script/mission source. These owner runs are unperformed.

Persistence remains Unknown. No save or runtime population was searched.
Unrun settling probe: in ROM1 mission 1, create a fresh Freezing Cloud or
Light attachment and prevent further area refresh. Record its effect ID,
target association, mode, initial counter word W0 and affected-unit state.
SAVE at a measured remaining word R in 1..9600 with R<W0. Cold LOAD in a
fresh original process. At the first restored state, before an admitted
timer call, compare attachment identity, mode, counter and affected-unit
state with the saved state. Count subsequent admitted timer calls through
retirement, without refresh, counter mutation or other removal. The same
attachment and unit state with counter R and retirement after R calls
identify preservation. A restored counter W0>R and retirement after W0
calls identify restart. No attachment in the first restored state identifies
attachment loss; record any lingering unit-state change separately. Other
counter or state combinations leave persistence Unknown. This probe was
not run.

### MAGIC-309

Item construction sends a text list into the same element parser.
The inspected item-use body changes mode zero to 8, but preserves an
existing numerical mode and calls Effect virtual+3c. The measured slot
is the ordinary unit attachment body, with the same copied/refreshed
duration word. Charges4 alone still fails ordinary timer admission.
Equipment walks virtual+40 directly for application and+44 for removal;
this direct walker does not itself establish a timed unit attachment.

The complete installed Humans/Units equipment-string population has
2386 cells and 260 first-brace effect tails per locale. No numerical mode
occurs outside kind 41's power suffix in those tails. Corresponding
equipment strings and Spells rows match between EN/RU. Their independently
hashed executables match; this is identity of one code image.

**Confidence.** High for local item-list/use/equipment dispatch, slot identity,
the bounded cell inventory and selected EN/RU input equality. Medium for
the complete item-input/use/target and equipment callback joins. The earlier
timed Potion population is reused from MAGIC-CONSUME-142..144.

**Unknown.** MagicItems recipes, map-authored items, shop products, saves and
arbitrary equipped callback behavior are outside this census. Decode the
five known timed Potion recipes and count one fresh id 0 attachment after
the inspected use route to settle that input-to-lifetime join. No native
owner use was observed.

## Cast phases and a new order

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-310 | Phase-0 admission subtracts mana before wind-up (High); its own charged return paths yield 1 (Medium, bounded to the read body). | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0544](../experiments/EXP-0544-order-machine/), [EXP-0545](../experiments/EXP-0545-order-machine-cells/), [EXP-0569](../experiments/EXP-0569-teleport/) |
| MAGIC-311 | No setter read stores progress or phase for a new order (High); that the running cast stays charged and unrefunded, and that a repeated cast pays again, is composed from bodies read (Medium). | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0544](../experiments/EXP-0544-order-machine/), [EXP-0545](../experiments/EXP-0545-order-machine-cells/) |
| MAGIC-312 | A player's cast refused for mana stays at progress 2 with pending 0: with completion byte 1 progress clears after three passes and the cast is dropped uncharged; with 0 the retry repeats on every pass (Medium). | Medium / Unknown | ✔ promoted (branch candidate) | [EXP-0544](../experiments/EXP-0544-order-machine/) |
| MAGIC-316 | Caster mana word `actor+0x9a` has 17 word stores in 13 segments (census); one subtracting store among the sites read (`L05057`); `R0654` (a quotient of a division by 100, body unread) is not read. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0545](../experiments/EXP-0545-order-machine-cells/) |
| MAGIC-317 | A scroll cast pays no mana at admission (`actor+0x68` nonzero skips the subtraction); at the end of application the item and the Spell are released and the pointers cleared. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0545](../experiments/EXP-0545-order-machine-cells/) |
| MAGIC-318 | The application routine `R0003` stores caster health 1 and mana 0 at `L05228`/`L05229` after preparing its pair; the spell-id condition rests on `MAGIC-302`. | High / Medium | ✔ promoted (branch candidate) | [EXP-0545](../experiments/EXP-0545-order-machine-cells/) |
| MAGIC-323 | Arm `L05759..L05760` stores `+0x3d`, then `+0x42` four times (the `MAGIC-303` formula steps), then `+0xc` := spell id and `+0xe` := 2*id+8; its operands come from `MAGIC-303`, the tick from `MAGIC-304`. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0548](../experiments/EXP-0548-order-machine-branches/) |
| MAGIC-324 | Bit `0x100000` set at `L14772` in the effect apply dispatcher `R0843` lands in `actor+0x150`, not `actor+0x144`; the executor tests `[actor+0x144]` (`L00543..L05747`) (High). | High | ✔ promoted (branch candidate) | [EXP-0548](../experiments/EXP-0548-order-machine-branches/) |
| MAGIC-328 | `R0654`, slot `+0x14` of the three actor vtables, stores mana word `+0x9a` and fraction byte `+0xa3` for a living actor with mana below the maximum; adds the instruction-level stores to `HERO-REGEN-021`. | High | ✔ promoted (branch candidate) | [EXP-0550](../experiments/EXP-0550-order-machine-callees/) |

### MAGIC-310

In the shared body `L00005`, phase 0 (`actor+0x58 == 0`) of action 0xd calls `R0268` at
`L01994` with the active Spell, the caster and target `actor+0x5c`; action 0xe calls it at
`L01995` with the cell bytes `actor+0x60/+0x61`. A zero return leaves through `L14659`
with phase, countdown and completion unchanged. A nonzero return stores completion
`actor+0x136 = 0` (`L14660`), phase 5 (`L08582`) and countdown `actor+0x6c` = charge
`actor+0x134` (`L04379`). `R0268` tests the mage predicate `R0442` and
`actor+0x68 == 0`, returns 0 only when the Spell cost word `+0xc` exceeds mana `+0x9a`
(`L05054..L01999`), and otherwise subtracts it (`L05055..L05057`). The rest of the
routine, read to its return at `L14661`, returns 1 at `L14662`, `L06150`, `L14663`
and `L14664` and 0 nowhere. Phase 5 decrements the countdown each pass and at zero calls
`R0002` (actor target, `L00007`) or `R0003` (cell, `L00008`), then stores phase 7
and the recovery countdown (`L05340`, `L04382`), adding the Complication Level while the
Spell pointer is set (`MAGIC-CADENCE-126`). Phase 7 at zero stores phase 0 and completion 1
(`L08584`, `L04544`). Over the 28 windows read, three of them (`w26`, `w27`, `w28`)
past the budget, the only store to `+0x9a` is `L05057`. For a player's order cast, the
admission pass is the pass after the install (`AI-489`).

**Confidence.** High for the compare and subtraction (`L05054..L05057`, window `w24`),
the phase 0 call sites and the stores after a nonzero return, all within the budget.
Medium for the return census after the subtraction (`L14665..L06122`, window `w26`,
read past the budget) and for the `+0x9a` negative, which is bounded to the windows read,
three of them over budget, and is not an image-wide census.

**Unknown.** Whether another routine writes `+0x9a` between admission and application; a
`disp:9a` census over the image would settle it.

**Amended.** The census named as missing exists: `MAGIC-316` lists 17 word stores, one
subtracting store among the sites read (`L05057`). Its population is not closed (the
blind spots, the 61 dword stores and the unread site `R0654` in `MAGIC-316`), so the
Unknown is answered in part.

**Amended.** EXP-0569 reads the complete admission body in
[admit.txt](../experiments/EXP-0569-teleport/evidence/out/admit.txt), within its
preregistered window budget. The post-subtraction joins at `L14662`,
`L06150`, `L14663` and `L14664` set EAX to 1 before the local return
at `L14661`. The own return census therefore has an in-budget acquisition;
the historical `w26` cap receipt remains unchanged. High / Medium grades are
retained. This does not close unread helper or runtime effects, or the
incomplete mana-writer population of the existing MAGIC-316 amendment.

### MAGIC-311

Phases of a player's cast, with the fields that mark them: queued (command state 0xd/0xe,
pending 0, `AI-487`); approach (pending 8/9 at progress 0, or progress 3 while a step
runs, `MAGIC-239`); install (progress 2, then command state 0xc and pending 0, `AI-489`);
admission (phase 0, mana, `MAGIC-310`); wind-up (phase 5); release (countdown 0,
application call); recovery (phase 7); exit (phase 0 with completion 1, then progress 0 once
`ord+0x15 > 2`). The queue drain runs before the executor in a tick (`AI-371`).

| new order | queued or approach (progress 0 or 3) | install to exit (progress 2) |
|---|---|---|
| same Spell, same target (0x1e/0x1f) | queued fields rewritten, pending 0; the cast restarts from the next group pass; no mana | running cast kept; the new cast installs after exit and is charged at its own admission |
| other Spell or target | as above with the new fields | as above; the running cast keeps its own `actor+0x5c`/`+0x60`/`+0x64` |
| move (0x16, 0x1a, 0x1c) | pending 1 at once; walks at the first progress-0 pass; no mana | running cast kept; walk after exit |
| attack (0x19) | command state 3, pending 0; pursuit after the group pass; no mana | running cast kept; attack after exit and the group pass |
| stand 0x18, 0x17, retreat 0x14 | cast order dropped; no mana | running cast kept to exit; no refund |

No setter, the pre-arm helper for a book cast, or the executor stores progress, phase,
countdown or completion on an order's arrival (`AI-487`, `AI-490`, `AI-491`). The
subtraction is made once per admitted cycle and is not reversed in the windows read
(`MAGIC-310`; Medium, see Confidence). A release's delivery runs on its own countdown (`MAGIC-DELIVERY-170`),
outside the order record. The map-view cancel message 0x405 clears the armed cursor mode
and stores no order (`AI-CURSOR-177`).

**Confidence.** High for the stores of the setters, which write no progress, phase,
countdown or completion. Medium for "the subtraction is made once per cycle and not
reversed", for "the running cast is kept" and for "a repeated cast pays again". Open
alternatives: a second charge or a refund inside the application callees `R0002`,
`R0003` and `R0001` or the recovery cleanup, none of which is in a window, with no
image-wide `+0x9a` census; the executor tail of `AI-354`, which can write progress 1, action 3
and `actor+0x5c` for a command state other than 1, 0xa and 0x17 (a player cast leaves 0xc)
when `mover+0x98` is nonzero. The repeat is composed through the group pass that writes
pending 8 (`AI-491`, Medium) and is no stronger. The timing column entries compose the
group pass cadence, the over-budget command-state table and unread callees (`AI-491`).

**Unknown.** Native tick placement of a command, settled by a native trace of command and
tick order; the `AI-354` tail during a player's cycle, settled by a read of the writers of
`mover+0x98` (`MAGIC-239`, `AI-373`) against the cycle; the application callees, settled by
reading `R0002`, `R0003`, `R0001` with the `disp:9a` census; scroll casts, whose
pointer cleanup is `AI-357`, settled by reading `R0011` and `R0012` from the scroll
arm; what the group pass makes a hero in command state 0xc do after the cycle (`R0022`,
read over budget, writes kind 6 for an enemy within reach + 1), settled by a second read of
that routine inside the budget.

**Amended.** The "no image-wide `+0x9a` census" and the `disp:9a` census named in the
Confidence and Unknown exist as `MAGIC-316` (population not closed). "Not reversed in the
windows read" stands, narrowed: the census finds one subtracting store among the sites read,
and `MAGIC-318` reads one arm of `R0003` (health 1, mana 0); `R0002` and `R0001`
stay unread. The scroll-cast Unknown stays open for the setters `R0011` and `R0012`;
`MAGIC-317` reads the admission skip and the release at the end of application.

**Amended.** `MAGIC-341` reads the executor tail: for command state 0x17 with `mover+0x98` set, the tail stores progress 0xff (`L00545`), which selects the arm `L00544` (action 0x1a); the alternative above excluded state 0x17 from the tail's writes. "Running cast kept" for a stand order (0x17) holds only when `mover+0x98` is zero; the writers of `mover+0x98` stay unread. The scroll-cast Unknown is settled for the setters `R0011` and `R0012` (read whole, no progress, phase, countdown or completion store) and stays open for the scroll arm of `R0061` (`L00038..L15283`).

**Amended.** `AI-617` reads the scroll arm of `R0061`: within the arm it stores `actor+0x68` and `actor+0x44` and no progress, phase, action or command state (its helpers `R0095`, `R2173`, `R0463`, `R0930` and `R0625` past `L15371` are unread, Medium). `MOVE-171` reads 4 of the 72 exact `mover+0x98` stores, so the alternative that the executor tail ends a cast when `mover+0x98` is nonzero stays open for the 68 unread stores.

### MAGIC-312

After install, a player's cast has pending 0 (`AI-489`). A refused admission leaves phase 0
(`MAGIC-310`), so each pass at progress 2 retries it. Progress arm 2 clears progress only
when `ord+0x15 > 2` and `actor+0x136` is set (`AI-488`); `actor+0x136` is cleared only at an
admission (`L14660`, `L14666`) and set only at recovery end (`L04544`) in the windows
read. With the byte set by an earlier completed cycle, the third pass clears progress and the
cast is gone with no charge. With the byte clear, the retry repeats until mana suffices, and
because the executor reads pending only at progress 0, a later order waits for it
(`MAGIC-CADENCE-127`, `AI-491`).

**Confidence.** Medium: a composition of read bodies and `MAGIC-CADENCE-127`, without a
native run.

**Unknown.** The constructor's value of `actor+0x136` and other writers outside the windows
read, which decide whether a never-cycled hero takes the repeating branch; whether input
refuses a cast order for missing mana before the command record is sent.

### MAGIC-316

The census (`evidence/census.tsv`, one linear pass over EN `.text`) lists 17 stores of a word
at displacement `0x9a` (bytes `+0x9a..+0x9b`), all `mov word ptr [reg + 0x9a]`, in 13
segments. Classes, with the context read:

- admission `R0268`: the one subtraction (`L05055`, store `L05057`), read whole in
  `MAGIC-310`;
- application `R0003`: one store of 0 (`L05229`, `MAGIC-318`);
- virtual routines (only `.rdata` slots, no direct call): regeneration `R0654` (two stores,
  slots `L04033`, `L04034`, `L04035`), the recompute `R0280` (two stores: zero when
  the `ManaMax` column is zero, and a clamp of mana to the maximum, `L14720`, `L14721`;
  slots `L03967`, `L03968`) and the potion routine `R0843` (two adding stores clamped to
  the maximum or gated by the mage predicate, `L14722`, `L14723`; slots `L04015`,
  `L04016`);
- construction and stream fills (`R0160`, `R0180`, `R0656`, `R0657`, `R0151`),
  which set mana from a maximum, from a stream field or to 0;
- restore sequences `R1378`, `R0826`, `R0823`, which store health and mana from the
  maxima; the first two first call the cut routine (`AI-503`).

Read in a window (EN root): 15 of the 17 store sites, `L05057` (`b01`, both roots),
`L05229` (`x04`), `L14724` (`x05`) and the sites of the restore, fill, recompute and potion
routines in `x08` to `x18` (`L14725`, `L14726`, `L04480`, `L04518`, `L12695`,
`L14727`, `L14720`, `L14721`, `L14728`, `L14729`, `L14722`, `L14723`). Those
windows cover the store site, not the routine body. Among the 15, one store subtracts
(`L05057`); `L14723` stores a sum of the mana word and a local; the others store an
immediate or a value loaded from a register or memory (receipt context). Not read in a window:
the two stores of `R0654`, `L08220` (the receipt shows `mov ecx, 0x64 ; idiv ecx` before
the store of `ax`: a quotient of a division by 100, not a loaded or immediate value) and
`L04040`. The class "regeneration" of that routine comes from `HERO-REGEN-021`, and the
classes "recompute" (`R0280`) and "potions" (`R0843`) from `HERO-MP-006` and the store
sites, not from a read of the routine bodies. Stores of a dword at `+0x98` also cover `+0x9a`: 61 were
found, 7 in actor-bearing segments (five zero stores in `R0509` beside a store at `+0x9c`,
`L05750`, which clears a field of the mover reached through `[actor+0x154]`, and `L01720`)
and 54 in segments with no actor-bearing operand; they are not classified. Block copies, a
record reached through a pointer argument and the deserializer (`R0210`, which reaches the
field through `add ecx, 0x9a` and a helper call) are outside the census.

**Confidence.** High that the 17 stores are all the word stores of the census; Medium for the
classes of the sites not read (`R0654` and `R0280` by `HERO-REGEN-021` and
`HERO-MP-006`, the restore and fill callers) and for the absence of any other writer.

**Unknown.** Whether a restore sequence can run for a unit in a cast; the 61 dword stores;
whether the recompute or a potion runs between admission and exit; the body of `R0654` and
its two stores. Receipt rows not classified: `add eax, 0x9a` at `L14730` in `R0572`, the
two `lea ... + 0x9b` at `L14731` and `L14732` in `L14733`, and `add ecx, 0x9a`
(`L14734`) and `add eax, 0x136` (`L14735`) in `R0210`. The census marks a segment
actor-bearing when it holds an operand at `0x158`, `0x136` or `0x9a`, so a segment with a
`+0x9a` store is bearing by construction; the 13 segments are not evidence that the base is an
actor.

**Amended.** `EXP-0550` reads `R0654` at instruction level (`MAGIC-328`; `HERO-REGEN-021` reads it whole): its mana stores are the byte `+0xa3` at `L08219`, the word `+0x9a` at `L08220` and the clamp at `L04040`, for a living actor whose action word is not 0x10 with mana below the maximum.

### MAGIC-317

The admission `R0268` subtracts only when the mage predicate `R0442` holds and
`actor+0x68` is zero (`L01998..L14736`), so a cast with a scroll pointer pays no mana. The
scroll arm `L00038` stores `actor+0x68` = the item (`L00039`) and parks a Spell in
`actor+0x44` (`L00040`) before `R0011` or `R0012`; it requires the item's effect kind
0x29 (`L14737`). The application tail (`L06168..L00044`) releases the item through its
virtual method `+4` when the item kind from `R1056` is 0xe, releases the active Spell the
same way, and stores `actor+0x68` = 0 and `actor+0x64` = 0. The pre-arm helper `R0014`,
re-read in this experiment, returns at once for a zero `+0x68`, for an item byte `+0x44` of 2,
for an effect kind other than 0x29 and for action 0xd or 0xe with completion 0 (`AI-490`).

**Confidence.** High for the admission skip and the tail stores (windows read in both roots);
Medium for the meaning of the item kind 0xe, which the bodies do not name.

**Unknown.** What a new order does to a scroll cast in each executor state beyond `AI-490`;
the setters `R0011` and `R0012` (window `R0011..R0108` generated, not examined).

**Amended.** MAGIC-TELEPORT-365 reads the complete cell setter R0012 and the client point sender; MAGIC-TELEPORT-366 reacquires the complete payment body. The unread actor setter R0011, arming and interruption cases remain Unknown. Existing grades and cleanup clauses stand.

### MAGIC-318

In the application routine `R0003` (callers `L00008`, `L03043`, `L03044`), the arm
read in window `L14738..L14739` computes a pair from the caster's health `+0x94` and mana
`+0x9a`, stores two bytes at the Spell record offsets `+0xe` and `+0xf`, then stores caster
health `+0x94` = 1 (`L05228`) and mana `+0x9a` = 0 (`L05229`) and allocates an object of
0x48 bytes. The spell-id test that selects this arm lies before the window and is not read; the
arm matches the Fire Sacrifice description of `MAGIC-302`. This is the only mana store in
`R0003` found by the census.

**Confidence.** High for the stores in the EN root (window `x04`, read in EN only; the RU
executable is the same image, one SHA-256); Medium for the id condition (reused from
`MAGIC-302`).

**Unknown.** The branch that selects the arm, settled by reading `R0003` between
`L14740` and `L14738`.

### MAGIC-323

The arm `L05759..L05760` is the arm that `MAGIC-ACTKEY-080` (High) identifies as the builder of
the spell 20 effect. Read whole, it stores `+0x3d |= [L04012]`, then the word `+0x42` four times
(`L14919`, `L14920`, `L14921`, `L14922`), then `+0xc` := the spell id byte `[spell+8]` and
`+0xe` := `2 * id + 8`. The four `+0x42` stores are the steps of the Stone Curse 20 formula
`MAGIC-303` gives: `ftol(p14 * 1.025^power * 16.0)`, divided by 7 plus 10 on the mode-4 charge
branch, scaled by `(100 - word [target+0xca]) / 100`, and raised to 1 when zero. This card adds
the instruction-level order of the stores and the constants. It adds no formula and no tick
figure (High for the stores read; Medium for the operand meanings, which are inherited).

**Observation.** `z14-spell20-arm` (`L05759..L05760`, 118 instructions). The doubles read from
the PE in both roots are `L05072` = 16.0 (`0x4030000000000000`) and `L05225` = 0.03
(`0x3f9eb851eb851eb8`), and the base 1.025 is the immediate `0x3ff0666666666666`. The 0.03 is
multiplied with the signed word `[object+0x96]` and the converted result goes to a virtual
`[vt+0x64]` of the object `[ebp+8]` with the spell id byte (`L14923..L14924`); it is not part of
the countdown. The stores guarded by `[caster+0x68]` and the local `[ebp-0x28]` (nonzero) and by
the target's virtual `+0x2c` (nonzero) are the `/7 + 10` and scaling steps.

**Inherited, not read here.** `power` is the local `[ebp-0x3c]` and `[ebp-0x28]` the second flag;
neither is assigned in `z14`, and their meaning is `MAGIC-303`'s (the clamped power and the mode-4
charge branch). `[caster+0x68]` nonzero is a scroll cast (`MAGIC-317`). `L09843` is `pow` and
`R0279` the truncating conversion `T` by call shape and `MAGIC-303`'s reading; neither body is
read here. `p14` is `R0476(..., 0xe)`, the row word `MAGIC-303` calls `p14`.

**Tick.** The countdown is consumed by `R0673`, entry `+0x38` of the Effect tables `L02981` and
`L02980` (`MOVE-EVENT-061`, High), invoked from the actor tick `R0037` before its health
branch (`MAGIC-CONSUME-144`, High). The tick subtracts one per call when the word is not above
9600 (`L05209`, compare with `0x2580`); an initial zero wraps to 65535 (`MAGIC-304`,
`MAGIC-308`). The arm's minimum of 1 is what avoids that wrap for spell 20. Dword hits at
`L14915` and `L14916` (`dwords-run6.tsv`) are `+0x38` of those two tables.

**Confidence.** High for the order of stores, constants and guards in `z14` (one image, one
witness; the EN and RU images are byte-equal). Medium for the operand meanings inherited from
`MAGIC-303`, whose own grade is High for local formulas. The card claims no figure that
`MAGIC-ACTKEY-080` or `MAGIC-303` does not already state at High or Medium.

**Unknown.** The bodies of `pow` (`L09843`) and `T` (`R0279`); the assignment of `[ebp-0x3c]`
and `[ebp-0x28]` in the application routine, which `MAGIC-303` reads; the virtual `[vt+0x64]` at
`L14924` and the virtual `+0x2c` at `L14925`.

**Amended.** MAGIC-404 answers the target virtual +0x2c case for the
three acquired Unit/Humanoid/Human tables: their slots resolve to L16247
or L14949, both returning constant 1 without an HP test. This narrows
the Unknown at L14925 only for those three receiver classes. Other
receivers, the +0x64 callback at L14924, the other listed unread bodies
and assignments, and runtime outcomes remain Unknown. The original
acquisition limits and High / Medium grades remain unchanged.


### MAGIC-324

The `or ecx, 0x100000` at `L14772` (`q02`, window `L14926..L14927`) writes `actor+0x150` after adding
to `actor+0x10c`; the executor's progress-4 arm loads `[actor+0x144]` and tests `0x100000`
(`y05`, `L00543..L05747`). The hold bit the order machine reads is therefore the
timed-effect bit of `actor+0x144` (`MAGIC-ATTACH-016`; the bit for spell 20 is set by the attach
`L05674..L05675` and cleared by the tick `R0673`, `MAGIC-ACTKEY-080`), and this other writer
does not set it.

**Confidence.** High for the two sites (one image, one witness). The arm of `R0843` that
contains `L14772` is not identified (its jump-table index is unread).

**Unknown.** Which effect kind the `+0x10c` / `+0x150` arm applies.

### MAGIC-328

`R0654` (`d01`, whole, 188 instructions; `ecx` is the actor) is the regeneration routine that `HERO-REGEN-021` (High, amended by EXP-0284) reads whole. The factor test, the health arm gated by the counter's two low bits, the mana arm gated only on `mana < manaMax`, the divisors and the remainder bytes `+0xa2` and `+0xa3` are its. `SAV-REGENWIDTH-528`..`SAV-REGENWIRE-532` (High) give the operand widths, stores, faults and serialization, `SAV-REGENORDER-531` (High) the callback order and the factor test, `HERO-EFFECT-019` (High) the writers of the modifier words `+0xde` and `+0xe2`, `SESS-CLOCK-005` (High) the clock pacing, and `UNIT-REGEN-130` and `HERO-DECAY-069` the call cadence and the dying arm. The branches read here agree with them: return at once when `[actor+0x54]` is 0x10 (`L12771`), factor 3 when `R0547` exceeds 0x50 (`L04036..L14983`), no counter gate on mana, health decreased by 1 for negative health (`L04420`).

This card adds, at instruction level, the three mana stores that `MAGIC-316` left as an Unknown: the byte `+0xa3` at `L08219`, the word `+0x9a` at `L08220` and the clamp at `L04040`, taken only when mana `[+0x9a]` is below the maximum `[+0x9c]` (`L14984..L14985`). The stamp `+0x138` behind the factor is stored by the release `R0549` (`AI-561`), and the three vtables with slot `+0x14` = `R0654` are those of `AI-557` (`vtscan.tsv`).

**Confidence.** High for the stores, branches and gates read in `d01` (one image, one witness). The meanings of the fields, periods, modifiers and the clock are those of the cited claims at their grade.

**Unknown.** The effects of the callee `R0059` (`SAV-REGENORDER-531` excludes them).

## Casting without a player order

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-320 | The heal arm `R0015` casts spell id 6 from a human owner's unit's book on itself, else on the most damaged ally in range, without an order; stored as pending 8 with `ord+0x60` = 1. | High / Medium | ● active (amended) | [EXP-0547](../experiments/EXP-0547-sighting-response/) |
| MAGIC-321 | The armed cast mode stores nothing on the unit; a unit that cast returns to state 0xc, and the cast states 0xd and 0xe only re-issue the stored cast, so the mode adds no automatic cast. | Medium | ● active | [EXP-0547](../experiments/EXP-0547-sighting-response/) |
| MAGIC-322 | The engage `R0009` rolls the unit's spell slots on every call and, on a hit, `R0209` stores a cast (pending 8 or 9, spell, reach; an arm for ids 4 and 25 stores no order); a mage-mask unit in melee reach of a human owner skips it. | High / Medium | ● active | [EXP-0547](../experiments/EXP-0547-sighting-response/) |
| MAGIC-340 | For a cast started through pending kind 8 or 9: selectors test mana cost, the executor gate tests facing and reach, the admission refuses only on mana; a refusal retries until the progress-2 exit (High bodies, Medium outcome). | High / Medium | ● active (amended) | [EXP-0556](../experiments/EXP-0556-cast-starts/), [EXP-0571](../experiments/EXP-0571-teleport-admission/) |
| MAGIC-341 | A cast start is reached at executor progress 0 only; a new order during a step or a cast leaves progress alone and waits; one read path ends a cast, command state 0x17 with `mover+0x98` set, cause unread (Medium). | Medium | ● active (amended) | [EXP-0556](../experiments/EXP-0556-cast-starts/) |
| MAGIC-348 | `R2078` returns 1; `L13144`, `R0621` test Spell row parameter 4; `R0904`, `R0269`, `R0617`, `R0618`, `R0254` test no range or sight (Medium). | High / Medium | ● active (amended) | EXP-0559 |

### MAGIC-320

`R0015(session, actor)` (window `b08`, read whole) stores pending `ord+8` = 0 and returns on five paths:
spell book `actor+0x140` null (`L00054`), mana word `actor+0x9a` zero (`L00055`), `+0x9a` not above the word
`+0xa0` (`L00056`), no book record for id 6 from `R0017` (`L00057`), and no ally whose health quotient is
below 1 (`L00058`). When the word `+0x94` differs from `+0x96` (health, maximum) it stores `ord+0x60` = 1 and calls
the cast install `R0018(actor, actor, record)` (`L00060`..`L00062`). Otherwise it takes the actor's cell, builds
the block of cells of radius `record+9` through `R0020`, keeps allies with the diplomacy filter `R0021` and wanted
bit 1, and picks the candidate with the lowest integer quotient `+0x94 / +0x96` whose word `+0x98` is nonzero; a pick
stores `ord+0x60` = 1 and calls `R0018` with it (`L00063`..`L00064`). `R0018` (window `b09`) stores pending 8
(`L00071`; the caster arm of `R0209` aims at the caster, `MAGIC-237`), `ord+0x28` = target, `ord+0x30` = the record, `ord+0x14` = reach and then `record+9` (`L00072`..`L00075`); its
`R0022` branch needs a zero target and is not reached from here. The heal arm is called by the walker for order 3
(`L00051`), by the order 1, 2 and 5 arms (`L00078`, `L00079`, `L00080`), by the order 4 arm and the state
arms through `R0022` (`L00077`) and by the two small wrappers at `L14879` and `L14880` (`L14881`,
`L14882`); the rel32 scan lists the eight sites `L00077`, `L14881`, `L14882`, `L00051`, `L00078`,
`L00079`, `L00080` and `L14883` (the last lies between `R0155` and `R0154`, the region of the order `0x11` arm, and is not read). The sites read are
guarded by `Player+0x28` equal to zero, the human-participant test. Pending 8 is then run by the executor row `L00108`:
it casts at once when the target is the caster or the gate passes at reach `ord+0x14` and otherwise approaches.

**Confidence.** High for the bodies and call sites read. The heal arm is not the only cast an owner's unit starts
without an order: the engage `R0009` draws a spell slot from `ord+0x78..0x83` and casts through `R0209`
(`MAGIC-322`). Medium that a human owner's unit casts that way in play, as in `MAGIC-322`. The caster arm `R0113` is reached for `Player+0x28` nonzero only. What spell id 6 is stays
unresolved (`AI-349`, `AI-FOLLOWHEAL-118`), and `+0xa0` is unidentified.

**Unknown.** The callee iterators `R0027`, `R0028`, `R0029`.

**Amended.** `AI-784`: the eighth site `L14883` lies in `R2211`, which no rel32 and no dword in the image names (Medium that no indirect or computed entry exists). `AI-789`: "the most damaged ally" is the first listed unit below maximum health with word `+0x98` nonzero, and spell id 6 is Heal.

**Amended.** `AI-968`: `+0xa0` is the side-percentage floor of `HERO-MP-006` and `UNIT-DERIVE-003` (maximum mana times `Player+0x58` over 100), not unidentified; `AI-964` restates the compare at `L00056` with widths and signedness and reads the four guarded callers `L00051`, `L00078`, `L00079` and `L00080`.

### MAGIC-321

The panel's cast mode is a cursor state that clears after the consuming click (`AI-PANEL-123`); the cast setters
store a command state `0xd` or `0xe` with pending 0 (`AI-487`) and the install pass resets the state to `0xc`
with pending 0 once the cast is installed (`AI-489`). The state arm for `0xd` calls `R0018` with the stored
target and Spell (`L01993`..`L14884`), which re-stores pending 8; the arm for `0xe` stores pending 9 and the stored
cell (`L13503`..`L13505`). No arm read stores a cast for a state other than these, so a unit that holds a spell in
the cast mode behaves as any unit in questions 1 to 5 until a click arrives (the slot draw of `MAGIC-322` does not read the mode), and a caster after its cast is a state `0xc`
unit that acquires like any other (`AI-518`).

**Confidence.** Medium: the arms are read (window `b02`), the setters and the install pass rest on `AI-487` and
`AI-489`, and nothing here reads the cast panel's own fields.

**Unknown.** Whether a cast-mode cursor can be armed and left across a group pass without a click is a panel fact, not read.

### MAGIC-322

`R0009(session, actor, target)` (window `b07`, read whole) first skips the draw when the actor's mask `+0x4c` has bit 4,
its reach byte `+0x12c` is below 2 and `Player+0x28` is zero, running standing acquisition `R0022` instead
(`L01736`..`L01737`). Otherwise it visits the three slots at `ord+0x78`, `+0x7c`, `+0x80`: for a nonzero id it calls `rand()` and keeps the
id when the draw is below the dword at slot `+0xc` (`L01738`..`L14885`; a later hit overwrites an earlier one); a kept id calls
`R0209(actor, target, id)` (`L01739`) and returns. `R0209` (window `e09`, `R0209`..`L14886`) looks the id up in the
actor's book `actor+0x140` through `R0017` and returns when the record is null (`L05152`); it switches on the id (28 arms,
table `L05156`, all read by `MAGIC-237`: the caster arm aims at the caster, the victim arm at the victim, and an arm for ids 4 and 25 stores no
order and only `ord+0x60` = 1): the unit-target arms call the cast install `R0018` (pending 8, `AI-349`); the point-target arms store `ord+8` = 9,
the cell word `ord+0x3c` (a free neighbour cell found by `R0144` when the target is more than 2 cells away, else a cell offset
from the heading of `R0051`), the record in `ord+0x30` and `ord+0x14` = `record+9`; every arm that reaches `L05163` ends with `ord+0x60` = 1
(`L06098`). The slots are filled at spawn from the class's spell columns for the twelve spellbook classes (`AI-341`,
`UNIT-SPELL-007`); whether a class a human owner plays has a nonzero probability is class data, not read here (the corpus of `UNIT-SPELL-007` is 12 of 56 classes with a nonzero `Spell 1`, both roots). `R0009` is called for a
member that has a scored victim under group orders 1, 2, 3 and 5 (`AI-520`) and from the state arm for state 3 (the player's Attack
order, `AI-521`) every pass, so each pass re-rolls the slots. The cast starts only at the executor row for pending 8 or 9,
under the same gate and hold as an ordered cast (`AI-522`). `L14679` (window `b18`) is a cast install pass: it stores progress 2,
`ord+0x15` = 0, action `0xd`, `actor+0x5c` = `ord+0x28`, `actor+0x64` = `ord+0x30` and `ord+0x5c` = 1, and when `ord+0x60` is zero it stands
the unit down (three resets, state `0xc`, `ord+8` = 0, `ord+0x50` = 1); its caller was not read.

**Confidence.** High for the bodies of `b07`, `e09` and the stores listed (one image, one witness). Medium that a human owner's unit casts
this way in play: the slot contents of the classes a human owner plays, the scale of the probability dword and the value of
`rand()` bound are data and the CRT routine, not read here; the caller of `L14679` is not read.

**Unknown.** The probability data of the classes a human owner plays (`UNIT-SPELL-007` reads the columns and counts 12 of 56 classes with a nonzero `Spell 1`; the
installed class data of the classes a human owner plays would settle it); the caller of `L14679`.

### MAGIC-340

Population: windows read in EN, listed under `evidence/run1/listings`: the setters `R0011`, `R0012`; the member reset `R0007` and stop-and-reset `R0401`; the executor `R0016` (whole, with its switch tables); the installs `R0013` and the kind-8 arm; the gates `R0041`, `R0086`; the wrappers `R0042`, `R0087`; the selectors `R0009`, `R0209`, `R0018`, `R0015`, `R0113`, `R0305`, `R0138`, `R0393`, `R0394`, `R1048`; the admission `R0268` (`R0268`); the action body of `R0037` from the phase test.

**Observation.** The setters test only whether the member holds a parked Spell (`actor+0x44`, `L15291`, `L15292`); with none they stand the member (state 0xc, `ord+8` 0). They test no mana, range, sight, target state or progress. The group pass arms for states 0xd and 0xe store kind 8 (through `R0018`) or kind 9 without a test (`L01993`, `L13503`). The selectors test, before parking a cast: `R0305` spell cost `+0xc` against mana `+0x9a` (`L01141`); `R0393` cost against mana and spell byte `+0xa` equal 0 for each id 1..28 (`L05138`, `L05139`); `R0394` the same with `+0xa` nonzero and mana equal to the maximum `+0x9c` (`L15293`), and an ally's flag bit (`L05214`); `R1048` cost against mana for ids 0xe, 0x14, 0xd, 1; `R0015` mana nonzero and above the word `+0xa0` (`L00056`); `R0113` mana above 10 (`L15294`); `R0009` a random draw per slot against the dword at the slot's `+0xc`. `R0018` tests only for a null target (then `R0022`). The executor tests, at progress 0 and kind 8 (`L00108`), that the target is the caster or the gate `R0041` passes (facing byte equal to the heading and edge distance within the reach `ord+0x14`), and at kind 9 (`L05042`) the gate `R0086` (facing equal to the heading to the cell and Chebyshev distance within reach). A failing gate calls the approach wrapper `R0042` or `R0087` and stores action 1; the wrappers store progress 3 and `ord+0x15` 0 when the caster is not at a cell centre. The install stores progress 2, action 0xd or 0xe and the Spell. The admission `R0268` refuses at one place: for a caster with the mage mask (`byte +0x4c` bit 4) and no scroll pointer (`+0x68` zero) whose mana word `+0x9a` is below the Spell cost word `+0xc` it returns 0 (`L15295`); otherwise it subtracts the cost and returns 1 on the four paths read. The action body leaves a refused cast at phase 0 (`L04575`, `L04576`) and stores no `actor+0x136`, so the admission is evaluated again on the next pass of the slot; an admitted cast stores completion 0 (`L14660`), phase 5 and the countdown (`L15296..L04379`). The install (`L15297..L06125`) stores progress 2 and calls `R0401` when `ord+0x60` is zero. The progress-2 arm (`L00093..L00095`) ends the cast once `ord+0x15` exceeds 2 and `actor+0x136` is nonzero. The weapon-backed conversion in the action body (`L15298..L13664`, `L15299..L15270`) tests action word 3, the weapon pointer `actor+0x74` nonzero, `R0408` on it and the mage mask `R0442` on the actor, then stores the Spell from weapon `+0x80`, the weapon in `+0x68` and action 0xd; it reaches the admission without the executor gate. The wrappers `R1137` and `R1138` and the four gap action-word stores (`AI-609`) are not part of this path and their checks are unread.

**Inference.** In the read server setters `R0011` and `R0012`, the pre-parking check tests only the member's parked Spell; range and facing are tested at the executor install and mana at the admission, one pass later (`AI-489`). The outcomes for a cast started through kind 8 or 9: a setter without a Spell stands the member (replace); a gate failure approaches and the order stays. After an admission refusal the progress-2 arm runs again on the next pass and ends the cast (progress 0) once `ord+0x15` exceeds 2 and `actor+0x136` is nonzero; the byte is cleared at an admitted pass and set at phase 7 (`MAGIC-311`). A refused manual cast therefore retries for about three passes when the byte holds 1 from an earlier cast, and until mana suffices when it holds 0; the manual cast's order is not kept (command state 0xc after `R0401`). The order is kept only for `ord+0x60` nonzero (heal and creature casts). The retry bound depends on `actor+0x136`.

**Confidence.** High for the instructions and the paths listed (read whole bodies, EN, one image for both roots). Medium for the composed statements about outcomes, including the refusal retry, which add the pass order of `AI-371` and the progress arms; the callee bodies `R0051`, `R0036`, `R0089`, `R0043`, `R0178`, `R0617`, `R0618` and `R0254` are not read here.

**Unknown.** The meaning of the words `actor+0xa0` and `+0x9c` beyond their use as operands; whether the admission callees test range or sight (`R0621`, `R0904`, `R0269` unread); the checks of a cast started through the wrappers `R1137` and `R1138` and the four gap action-word stores; the checks before the scroll arm's setter call.

**Amended.** `MAGIC-348` reads `R0621`, `R0904`, `R0269`, `R0617`, `R0618`, `R0254` (no range or sight test); `AI-617` reads the scroll arm; `AI-618` the wrapper starts.

**Amended.** EXP-0571 bounds the parked-Spell-only observation to server setters `R0011` and `R0012`, not the full manual-cast path. TERR-CLICK-262 and MENU-CAST-153 establish earlier client hover predicates and cursor dispatch (High local branches; Medium player outcome/feedback). MAGIC-TELEPORT-364 and MAGIC-TELEPORT-365 establish earlier selected-value, target-form and builder actor-inclusion checks (High instructions/stores; Medium Teleport identification and book/item composition). Setter, executor, admission, retry and cleanup facts retain their existing grades. Arming, complete reception and native delivery remain Unknown.

**Amended.** `MAGIC-377` adds that no progress arm stores `+0x64`, that the executor replaces the stored action word on every pass, and that phase 5 clears `+0x64` only when `+0x68` is nonzero; `MAGIC-376` shows that a null `+0x64` at phase 0 faults in the admission. The retry and exit facts stand.

**Amended.** MAGIC-403 through MAGIC-407 read phase-5 release, application,
motion-helper and cleanup frontiers. These cards retain bounded Unknowns
for callbacks, removed targets and whole-image refunds. Existing admission,
retry and confidence clauses stand.

**Amended.** `AI-968`: the meaning of `actor+0xa0` is the side-percentage floor of `HERO-MP-006` and `UNIT-DERIVE-003`, which narrows the Unknown on `+0xa0`; the meaning of `+0x9c` is maximum mana (`HERO-MP-006`). `AI-963`, `AI-964`, `AI-965` and `AI-966` restate the selector compares at `L15294`, `L00056`, `L01141` and `L15293` with widths and signedness and add the second compare `L17528` of `R0394`.

**Amended.** `MAGIC-541`: the completion byte `actor+0x136` is set to 1 at the end of recovery (`L08584`, `L04544`, as `AI-890` reads), which the clause "set at phase 7" abbreviates; the cancel routine also stores 1; the retry clause otherwise stands.

### MAGIC-341

Population: the windows of `MAGIC-340` plus the progress map (`L00090`, 255 bytes), the progress switch (`L00091`, 6 dwords), the kind switch (`L00099`, 15 dwords) and the group-pass table (`L00322`, 27 dwords).

**Observation.** The executor selects the pending-kind arm only while `ord+9` is 0 (`L00547`); a nonzero progress selects a progress arm: progress 1 `L00092`, 2 `L00093`, 3 `L00096`, 4 `L00543`, 5..0xfe `L00542`, 0xff `L00544`. Progress 3 stores action 1, calls `R0039` and stores progress 0 and action 0 when `R0040` reports a cell centre (`L04568..L04569`). Progress 2 stores action 0xd when `ord+0x5c` is nonzero and 0xe otherwise, increments `ord+0x15` and stores progress 0 only when `ord+0x15` exceeds 2 and the completion byte `actor+0x136` is nonzero (`L00093..L00095`). The setters and the member reset store no progress; the reset releases a destination claim only when the caster is at a cell centre and the claimed cell differs from the current cell (`L15300..L15301`) and zeroes `actor+0x54` and `ord+0x60`. The executor head resets the action word to 0 each pass unless it is 2 or 0xf (`L00539..L00540`). The executor tail (`L00010`) reads `mover+0x98` (`[actor+0x154]+0x98`); when it is nonzero the tail clears it and, for command state 0x17, stores progress 0xff in the order record (`L00545`). Progress 0xff selects the arm `L00544`, which stores action 0x1a, so a cast in progress loses its action word 0xd/0xe by this store.

**Inference.** A cast order given while the caster is walking (progress 3) or casting (progress 2) is parked in the order record and its install waits for progress 0: the next cell centre, or the exit of the running cast; except command state 0x17 with `mover+0x98` set, whose cause is unread, no read path ends the step or restarts the running cast. A second kind 8/9 reaching the executor during wind-up or recovery cannot install, because the install lies behind the progress-0 test. The actor body's phase test (`L15302`: 0, 5, 7, else no store) means a pass in phase 5 or 7 neither admits nor installs.

**Confidence.** Medium: the arms and the stores are read whole (High), but the claim composes them with the unit tick and the step code, which are not read, and `R0039` and `R0040` are labels by use; a cast order for an unclaimed mid-step state with progress 0 is not excluded.

**Unknown.** The writers of `mover+0x98` against a cast (named by `MAGIC-311`); a caster between two cells with progress 0; the writers of progress outside the executor; the native tick order of a command and the executor.

**Amended.** `MOVE-171` reads the writers of `mover+0x98` among the stores preceded by a `+0x154` load: the step starts `R0178`, `R0043`, `R0055`.

### MAGIC-348

Population: EN `rom.exe`, windows `R2078..L15362`, `R0269..R0002`, `R0617..R0619`, `R0254..R1050`.

**Observation.** `R2078` returns 1 and ignores its stack argument. `L13144` and `R0621` read the Spell row's parameter 4 and return 1 when it equals 2 and 1 (neither uses the cell arguments of the 0x26 call). `R0904(caster)` clamps `word[caster+0xa8+2*param2] + word[caster+0x88] - 0x1e` to 0..100 and calls `R0625`. `R0269` takes a radius from the scroll item (`actor+0x68`, type byte 0x29, word `+0x42` / 0x14 + 2) or `R0253`, clamps it to 7, collects cells through `R0109` and calls `R0619` and, per entry, `R0003`; it has no refusal. `R0617` and `R0618` fill the record at `L03042` (type 0x86 or 0x8b when the target word is zero, caster cell bytes) and call `R0646`; their branches all continue. `R0254(n)` returns `(1 << n) & dword[this+0x144]`.

**Inference.** None of the six refuses by range, sight, target state or the caster's action in the windows read; the admission's mana refusal stays the one (`MAGIC-340`). `R0254`'s result is used at `L15399` (admission), not re-read here.

**Confidence.** High for the instructions. Medium for the whole: `R0625` past `L15371`, `R0619`, `R0646`, `R0003`, `R0109`, `R0253` and the use of `R0254` at `L15399` are unread.

**Unknown.** Those bodies; what the bit set in `actor+0x144` means.

**Amended.** MAGIC-404's acquisition reads the direct application body
R0003 through its return at L16488 and R0625 through L16489,
including the former unread portion past L15371. Only these direct bodies
are now answered. The original acquisition limits and High / Medium grades
remain unchanged. Unread callees, the other listed bodies and bit-meaning
question, transitive checks and runtime outcomes remain Unknown.

## Teleport relocation and presentation

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-TELEPORT-356 | The read relocation recentres Position even when old-cell release or new-cell entry reports failure. | High / Medium | ● active (branch candidate, amended) | [EXP-0569](../experiments/EXP-0569-teleport/) |
| MAGIC-TELEPORT-357 | The relocation's read stand helper resets command state and pending kind, but retains open movement effects. | High / Medium | ● active (branch candidate) | [EXP-0569](../experiments/EXP-0569-teleport/) |
| MAGIC-TELEPORT-358 | The read normal producer builds two Teleport records; the copy's raw point changes while its source cache stays. | High / Medium | ● active (branch candidate) | [EXP-0569](../experiments/EXP-0569-teleport/) |
| MAGIC-TELEPORT-359 | The read Teleport cast cue hook uses bank entry 60 and the caster's raw point at the class AttackDelay. | High / Medium | ● active (branch candidate, amended) | [EXP-0569](../experiments/EXP-0569-teleport/) |
| MAGIC-TELEPORT-360 | Teleport's read relocation checks two footprint masks; exploration, fog and full click admission stay Unknown. | High / Medium / Unknown | ● active (branch candidate, amended) | [EXP-0569](../experiments/EXP-0569-teleport/) |


### MAGIC-TELEPORT-356

R1055 first tests the destination footprint in plane +0x20000 and then calls R0048 with flag 1. Either veto returns 1 before Position stores. With both guards passed, each successful R0057 call caches the old Position in mover +0x86..+0x89. A release refusal sets the result to 0 and still reaches the stores.

The own store order is Position byte +0 (x), word +2 (packed cell), bytes +4 and +5 (both 0x80), then byte +1 (y), at L05856..L05857. This path has no old-sub-cell test before those stores. It calls R0050, R0044 and R0059(actor,0,-1). An occupy refusal changes the result, without restoring Position. The Teleport arm in R0003 calls this routine at L16009, ignores its result and requests R0059(actor,0,0x20) at L05854.

**Confidence.** High for these complete-body branches and own stores in the equal EN/RU image. Medium for the composed footprint and publication effect: downstream cell-record, trigger and virtual bodies remain unread.

**Unknown.** Native mid-step reachability, later movement, packet reception and rollback outside these bodies. An admitted call overwrites the old fine bytes locally; this does not prove a complete transit cancellation. The unexpanded calls and indirect sites are enumerated in the experiment.

**Amended.** MAGIC-TELEPORT-370 places this call in the actor tick, on the tick whose countdown reaches 0. ANIM-TELEPORT-171 reads the client reception of the 0x20 update. SAV-1254 observes the listed stores in an owner save taken after the relocation. The store-order, veto and failure clauses stand.

### MAGIC-TELEPORT-357

After Position stores, R1055 calls R0044. The complete helper copies mover +0 to wanted facing +1 when different. Twice it conditionally calls R0045 when the claim is nonzero, R0040 reports a centre and the claim differs from current packed Position. The read centre getter tests fine bytes +4/+5 against 0x80; R0019 returns word +2. Claim release clears mover words +0x80, +0xa6 and +0x76 after R0046.

The stand helper writes order +0x14 from actor +0x12c, clears order +0x60, mover +0x7c, actor +0x54 and order +0x50, then sets actor +0x50 to 12, order word +0 to the current packed cell and order byte +8 to 0. R0050 writes mover +0x72 and +0x82..+0x85 from the destination's cost and Position before footprint registration. The successful old-cell release writes mover +0x86..+0x89 from the preceding Position.

**Confidence.** High for the own stores and call order in the complete read bodies. Medium for the bounded negative: no own store to current facing, route-list nodes, target pointer, transit duration or elapsed counter was found in relocate, stand, occupy, release, claim-clear and claim-word release. No displacement, rel32 or dword census was run.

**Unknown.** A later executor pass and the unread cell/trigger/publication callees can change movement or target state. Copied-pointer accesses, computed offsets, bulk copies and indirect calls bound the negative. Stopping the command is not proof that every movement field was cleared.

### MAGIC-TELEPORT-358

R0620 constructs a 0x14c-byte projectile through R0609. Picture +0x20 comes from caster actionspell +0xa4. Picture 60 forces MAGIC-261's Selection fallback at the cached caster centre. The first object's raw +8/+0xc are copied to cache +0x28/+0x2c. Aim +0x88/+0x8c/+0x90 comes from the action point on the point-target route.

The decoded picture-10 selector table maps picture 60 to selector 6 and arm L16010, which stores remaining +0xa0 = 21. The producer stores action +0x84 = 1 and actionphase +0x94 = 0, calls R0614 and inserts the first object in the view's +0x9d4 store.

For picture 60 it allocates a second 0x14c-byte object through L03008. R2159 copies raw position, cache, action, aim, phase and remaining scalars. The producer then overwrites the second raw x/y with copied aim plus the Selection fallback and z with actionz, calls R0614 and inserts it in the same store. It does not itself replace the second cache before that geometry call. ANIM-TELEPORT-167 gives the geometry input; ANIM-TELEPORT-168 gives the driver.

**Confidence.** High for the producer stores, decoded selection and copy-body scalar stores. Medium for the whole constructed state because base constructor R1652 and subsidiary collection-copy helpers are unread. This supports two records on this producer route, not a global object census.

**Unknown.** Additional objects created inside allocation/copy helpers, non-normal producers, allocation failure and first native draw. Program text used elsewhere to name picture 60 does not establish an asset filename here.

### MAGIC-TELEPORT-359

The decoded CUnit vtable places L13062 at slot +0x60 and R0620 at +0x5c. In R0548's action-8 arm, clock +0x94 equal to class +0x100 calls slot +0x60. Picture 60 separately calls +0x5c at clock 0. MAGIC-CASTANIM-029 supplies the class Attack timeline and AttackDelay names at their published grade.

L13062 selects the pointer at [L01636]+0x7d0+4*actionspell. Thus actionspell 60 selects entry 60. It passes caster raw +8/+0xc and its view to R0574. For a nonnull cue it calls R0386 with the returned spatial terms and the setting at L02733. VIDEO-SFX-088 supplies the spatial helper's established arithmetic; it was navigation, not a new body read.

**Confidence.** High for the clock condition, slot identity, bank index and coordinate operands in the read bodies. Medium for the sound-start interpretation because the cue loader and R0386 were not read. No second sound invocation was found in the own normal spawn or picture-60 driver arm; that is a local negative without scans.

**Unknown.** Cue filename, actual audible start, device success and relative timing against relocation. The two projectile records do not themselves prove two sounds. Unread constructors, indirect calls and sound helpers bound that conclusion.

**Amended.** MAGIC-TELEPORT-371 narrows the relative timing: the cue falls AttackDelay driver calls after the cast message's step. For classes 23 and 24 with charge 8 that is the relocation's timer step, after the simulation step (Medium). Audible start, filename and device success stay Unknown.

### MAGIC-TELEPORT-360

R1055 tests every footprint cell's dynamic byte at manager +0x20000 against mover byte +5. It then calls R0048(destination,1), whose complete nonzero-flag branch tests the static byte at +0x10000 against the same mask. Either hit returns before Position stores. The footprint coordinates use low-byte arithmetic; input x/y are narrowed to bytes.

The complete R0086 requires mover current facing +0 to equal R0089's returned heading, then max(abs(cellX-destX),abs(cellY-destY)) <= the supplied reach byte. MAGIC-340 supplies this predicate's executor location and approach behavior; its caller was not reread here. R0268 performs its mana subtraction before the ordinary presentation sender. MAGIC-TELEPORT-174 and MAGIC-CASTTICK-030 retain their bounded payment/application ordering.

**Confidence.** High for the two local mask predicates and point-distance arithmetic. Medium for the composed destination and payment outcome. No direct exploration, current-fog, actual-map-size or connected-area predicate was found in relocation and preflight; no section scans or complete caller/callee census were run. Unknown for the player-click-to-arm admission table.

**Unknown.** An in-range unexplored cell, an explored cell under fog, cells outside actual map dimensions and a different connected area remain unsettled for a player cast. Occupancy is refused when its dynamic bit meets the mover mask; every class/bit population was not reread. Read the Teleport click/cursor arm and its predecessors in R0509, the executor R0016 and named helper population to settle the full table. MAGIC-REACH-181's Fire Ball aggregate visibility clause is not evidence of Teleport equivalence.

**Amended.** MAGIC-TELEPORT-364 and MENU-CAST-153 read the client cast/cursor bodies; TERR-CLICK-262 establishes their four-corner visibility guard and TERR-CLICK-263 the coordinate conversion. MAGIC-TELEPORT-366 reads the point executor gate. The full admission Unknown is narrowed to unread arming, reception, lower route/heading/install and runtime edges. The existing footprint and grade clauses stand.

## Player point-cast admission

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-TELEPORT-364 | The read client slot-18 cast route selects a point over an actor or empty ground; its wire selector 19 maps to Teleport ID 26 through the established command remap. | High / Medium | ● active (branch candidate) | [EXP-0571](../experiments/EXP-0571-teleport-admission/) |
| MAGIC-TELEPORT-365 | Book and item point casts share the read client coordinate builder; item selection changes opcode 0x1f to 0x26 before sending, while lower reception stays bounded. | High / Medium | ● active (branch candidate) | [EXP-0571](../experiments/EXP-0571-teleport-admission/) |
| MAGIC-TELEPORT-366 | The read kind-9 executor tests a heading result and byte-coordinate reach before install; its failure approaches, while shared admission separately tests and subtracts book mana. | High / Medium | ● active (branch candidate, amended) | [EXP-0571](../experiments/EXP-0571-teleport-admission/) |

### MAGIC-TELEPORT-364

R0211 uses selected +0x74 when nonnegative and otherwise +0x60. A negative selection exits the cast arm. With an actor hit, a zero R0094 selector chooses R0090; without a hit only that zero selector calls the point builder. Both decoded target tables have zero at index 18 (L16025 and L16026). The caller passes selection+1, so slot 18 supplies 19. The decoded remap dword at L16027 is 26. AI-CMD-032 supplies the dispatcher use of that table at its existing grade; its body was not reacquired.

**Confidence.** High for the complete client branches and decoded selected values in the equal EN/RU image. Medium for identifying slot 18 with a player's Teleport: the remap use is reused navigation, and the book/scroll arming producers are unread. No global target-form census is claimed.

**Unknown.** Which producer sets each selected slot, forged or out-of-range selectors, and the unread unit builder R0091. The complete dispatcher R0061 and arming producers would settle the representation chain.

### MAGIC-TELEPORT-365

R0090 stores destination words at command +0x0a/+0x0c. A nonnegative selected +0x74 stores opcode 0x26 and word +0x10 from selected-object +0x78. Otherwise it stores opcode 0x1f and byte +0x10 from selection+1. Member inclusion requires actor +0x7c nonzero and either its +0x18 spell bit or the item-selected condition. The builder invokes R0217; that complete sender branches on command +7 and calls unread record virtuals and connection helpers. No own cell admission test was found in these two complete bodies. Displacement, rel32 and dword section scans: zero.

AI-CMD-032 and AI-617 supply the separate ordinary and item reception arms and their convergence on R0012 at their published grades. MAGIC-317 supplies the later scroll-pointer payment skip. The read cell setter takes the low byte of each coordinate, packs y in the high byte of order +0x3c, stores command state 0x0e and the parked Spell at order +0x30, then clears parked actor +0x44. A null parked Spell takes the stand branch.

**Confidence.** High for the own builder opcode/coordinate stores and setter stores. Medium for book/item interpretation and the composed player admission, which depends on unread arming, serialization, dispatcher and reset helpers. Shared storage does not prove identical scroll/item validation.

**Unknown.** Opcode 0x25's unit sender, item selection provenance, packet reception and feedback. Read R0091, complete R0061, R0092, L02443 and the record virtual +8/+0x10 implementations to close those edges.

### MAGIC-TELEPORT-366

The decoded R0016 kind table maps kind 9 to L05042. At progress zero this block passes order +0x3c and reach +0x14 to R0086. A nonzero return calls unread R0013. A zero return reaches R0087 through L14189 and stores action +0x54 = 1. The complete approach wrapper calls unread R0178 and R0040, and can store progress 3 and counter 0.

R0086 first requires mover current-facing byte to equal R0089's returned byte. It computes absolute differences between Position's packed-cell bytes and destination bytes, takes their maximum by unsigned byte comparisons, and returns 1 when that maximum is at most reach. No own walking-route, region or on-foot-distance term was found in the read client click, point builder, sender, cell setter, point gate or admission body. This is a body-local negative with zero displacement, rel32 and dword scans.

R0268 applies its cost branch only when R0442 returns nonzero and actor +0x68 is zero. It sign-extends Spell +0x0c and actor mana +0x9a for the signed comparison at L05054; equality passes. Insufficient mana returns 0 before subtraction. Otherwise L05055..L05057 subtracts the cost before point construction and presentation calls. Its own later returns set 1. MAGIC-310 and MAGIC-317 retain the established phase and scroll semantics; MAGIC-TELEPORT-360 retains the later footprint masks.

**Confidence.** High for the own comparisons, stores, complete-body call order and kind-table value. Medium for full reachability, cost and refusal outcomes. The heading, approach, install, phase and presentation helpers are not newly read. No connected-region acceptance or global lack of pathfinding is established.

**Unknown.** R0089, R0178, R0013, parent R0008 and phase body R0037 are settling reads for reachability and ordering. Full destination admission and runtime feedback remain open. All other unread direct and indirect sites are in the experiment's generated callee receipt.

**Amended.** MAGIC-TELEPORT-370 reads the Unknown's phase body R0037 whole: sub-phase 0 calls the admission and loads the charge countdown; the countdown's zero tick calls the application. R0089, R0178, R0013 and R0008 stay unread.

## Teleport cast time line

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-TELEPORT-370 | The read actor tick applies a point cast, Teleport's relocation included, on the actor tick whose countdown reaches 0: charge byte +0x134 ticks after the tick that admitted the cast. | High / Medium | ● active (branch candidate) | [EXP-0572](../experiments/EXP-0572-teleport-timing/) |
| MAGIC-TELEPORT-371 | An admitted point cast sends message 0x86 and stores the send sub-tick in actor +0x138; from that message the client starts the Attack run and both picture-60 records, and calls the cue AttackDelay calls later. | High / Medium | ● active (branch candidate) | [EXP-0572](../experiments/EXP-0572-teleport-timing/) |

### MAGIC-TELEPORT-370

R0037 is read whole. With signed health +0x94 above 0 it calls R0016 when R0416 returns 0, then indexes byte table L01775 with actor +0x54 - 1 and jumps through L01776. States 3, 13 and 14 reach the sub-phase machine at L00005. Sub-phase +0x58 values 0, 5 and 7 select L16037, L13484 and L04543.

In sub-phase 0, state 14 calls R0268 at L01995 with the Spell at +0x64, target 0 and the destination bytes +0x60/+0x61. A zero return stores nothing. Otherwise L14660..L04379 store +0x136 = 0, +0x58 = 5 and +0x6c = byte +0x134.

In sub-phase 5, L05337 decrements byte +0x6c and leaves while it is nonzero. At zero, state 14 calls R0003 at L00008 with the same arguments. L05340 then stores +0x58 = 7, and L04382 loads +0x6c with byte +0x135 plus a weapon term and R0861(3); for states 13 and 14 with a Spell, L04383 adds the byte R0476 returns for element 0. Sub-phase 7 counts +0x6c down, then stores +0x58 = 0 and +0x136 = 1.

R0003's read entry dispatches Spell byte +8 through table L03242, unless Spell bytes +0xe + +0xf are positive and the id is not 6 or 11; that branch builds a 0x60-byte object and jumps to L14298. The arm MAGIC-TELEPORT-356 places at L05853 calls R1055 with the point's bytes at L16009, then R0059(actor, 0, 0x20), and leaves through L05879. The actor tick has one call of R0003 and one point call of R0268.

MAGIC-CASTTICK-030 reads the same sub-phase machine's stores and the point call at L00008, and MAGIC-CASTCLOCK-171 left its end-to-end timing Medium; SAV-1256 is a one-cast stored observation of that tick.

The relocation therefore runs inside the actor tick. A picture-60 record is a client object (MAGIC-TELEPORT-358) and its driver arm makes no simulation call (ANIM-TELEPORT-168). Counting the admitting actor tick as 0, the relocation runs on actor tick +0x134.

**Confidence.** High for the complete actor tick, its two decoded tables, the admission call and the read application entry, Teleport arm and epilogue. Medium that Teleport takes the per-id branch: Spell bytes +0xe/+0xf of id 26 were not read; SAV-1254 shows the relocation with no added Effect record. Medium that this tick runs once per sub-tick: SAV-1254's countdown falls by the head sub-tick difference, and the scheduler was not read here.

**Unknown.** R0416 (it skips the executor and, in admission, the packet), R0861's range, R0003's other 28 per-id arms and the branch at L14298 were not read. The application entry also calls R1051, R2288, R0858, R0625 and an actor virtual at +0x68 (L02776) before its dispatch; none was read. The default arm at L03046 and the five-way switch through table L05081 were not read. R0621, R0617 and the sender of R0617 were not read (MAGIC-TELEPORT-371).

### MAGIC-TELEPORT-371

R0268 is read whole. When R0442 returns nonzero and actor +0x68 is 0 it compares the signed Spell cost +0xc with mana +0x9a, returns 0 when the cost is larger and otherwise subtracts it. When Spell element 5 is not 2 and R0416 returns nonzero it returns 1 without a packet. For an id other than 14 it sends through R0617 when R0621 returns nonzero, else through R0618 with the built point.

R0618 is read whole. It fills message 0x86, or 0x8b when actor typeword +0xe is 0: id +4 at +0xa, picture 2 * id + 8 at +0xc, the point's cell bytes at +0xd/+0xe and its fourth argument at +0xf. When actor virtual +0x2c returns nonzero, L16038 stores dword [[L00285]+4] in actor +0x138. [L00285] is the server singleton (SAV-657); its +4 is the sub-tick counter (SESS-TICK-004).

The even branch of client arm 0x86 (L05322..L05320) finds the drawable by id. If drawable +0xa0 is nonzero, or the class AttackPhases is 0, it stores nothing. Otherwise it stores +0xa0 = class +0x68 (Attack timeline length), +0x84 = 8 and +0x94 = 0. Aim +0x88/+0x8c is the destination cell centre (byte * 256 + 0x80), the drawable's own point or a target id, chosen by picture table L16039. It stores the picture in +0xa4.

R0548 is read whole. In action 8 it calls slot +0x60 when clock +0x94 equals class +0x100 (AttackDelay), and slot +0x5c when picture +0xa4 is 60 and the clock is 0. It stores phase +0x70 = clock, increments the clock, copies raw +8/+0xc to cache +0x28/+0x2c, stores +0x74 = action and decrements +0xa0. The slot identities are MAGIC-TELEPORT-359's.

On the local path the packet is dequeued in its own timer step (ANIM-121), and the sweep that runs R0548 follows the dispatcher (ANIM-113). For admission step S, the producer and the records' first driver call fall on S, the cue on S + AttackDelay, and the last action-8 call on S + Attack length - 1. EN units.reg classes 23 and 24, the classes HERO-APPEAR-042 gives a mage hero, have AttackDelay 8, ShootDelay 8 and Attack length 12. With charge 8 the cue falls in the relocation's timer step. That step's simulation runs first, so the cue reads the destination point when the relocation sync is dequeued in that step (ANIM-TELEPORT-171). AttackDelay and charge are separate fields; their equality here is a value of these classes, not a rule.

**Confidence.** High for the stores and call conditions of R0268, R0618 and R0548, each read whole, and for the two class rows. High for the stores of the even branch of arm 0x86 from L05322; its head, the opcode 0x86 dispatch and the parity branch are cited from MAGIC-CASTANIM-029, which was not re-read. R0548 is read whole, but its action table at L02482 was not decoded here: that the caster is in action 8 is cited from MAGIC-CASTANIM-029 and ANIM-TELEPORT-169. Medium for the composed alignment: scheduling, delivery and the hero's drawn class, which the client derives from equipment and the save does not store, are cited, not read here.

**Unknown.** Audible cue start, paint order, and casters of other classes or with a charge other than 8. R0621, whose result selects R0617 instead of R0618, and the sender of R0617 were not read. The application entry's pre-dispatch callees (R1051, R2288, R0858, R0625, the actor virtual at +0x68), its default arm at L03046 and the five-way switch through table L05081 were not read (MAGIC-TELEPORT-370).

## Cast admission with a null Spell

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-376 | The owner's dump faults at L05056: the admission R0268 reads the cost [Spell+0xc] with Spell 0 for a mage whose +0x68 is zero, called from the tick's action-0xd site L01994. | High | ● active (branch candidate) | [EXP-0575](../experiments/EXP-0575-load-cast-fault/) |
| MAGIC-377 | Progress 2 of R0016 sets action 0xd or 0xe on every pass without storing +0x64 and ends only when ord+0x15 exceeds 2 and +0x136 is nonzero; a book cast keeps its Spell in +0x64 after phase 5. | High / Medium | ● active (branch candidate) | [EXP-0575](../experiments/EXP-0575-load-cast-fault/) |
| MAGIC-378 | Read stores put into actor +0x64 an order Spell (ord+0x30), the worn weapon's +0x80, a new Spell or zero; the readers read are the tick's phase-0 and phase-5 sites, where the weapon conversion rewrites +0x64 first. | Medium | ● active (amended, branch candidate) | [EXP-0575](../experiments/EXP-0575-load-cast-fault/) |

### MAGIC-376

Inputs: the owner's minidump of the fault (SHA256 1883909c16e81656e8710c2b9c1877e875b780559dfaba62c1d694a6821d1666), decoded by `evidence/dump.py` into `out/dump/dump.txt`; EN `rom.exe` windows f01, f02, f03, f06 and f23 in `out/native/`. EN `rom.exe` and RU `ROM.EXE` have one SHA256, 942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03 (1977344 bytes). The dump's module record for `rom.exe` gives image size 0x239000 and time stamp 35c8443a, the values in the install's PE header.

**Observation, dump.** Exception c0000005, a read of address 0x0000000c, at EIP L05056. ecx, edx and esi hold 0; eax holds 122088a0. The ebp chain returns to L16083 (the call at L01994), L12369 (the call through vt+0x18 in R0427), L16084 (in R0193) and L09144 (in R0147). The admission frame holds the arguments caster 122088a0, target 0, x 0 and y 0. The decode prints these four argument dwords of the first frame and the full register context; none of the four lies inside `rom.exe`. A stale dword L16085 in the caller's frame equals the return address of R0016's call at L16086.

**Observation, code.** R0268 is a this-call with this = Spell (ret 0x10; arguments caster, target, x byte, y byte). At L01998 it calls R0442, which returns caster byte +0x4c & 4, the mage mask. For a mage it tests caster +0x68 at L05053; when that is zero it loads this into ecx (L05833) and reads the signed word [ecx+0xc], the cost, at L05056. With this = 0 the read address is 0xc. The other paths with this = 0: a mage with +0x68 nonzero, and a non-mage, read [this+4] at L16082 (address 4); a non-mage whose +0x74 is nonzero and equal to +0x68 returns 1 at L14662 with no Spell read. The direct callers (`EnumRefs callto`, MAGIC-CAST-003) are L01994 and L01995 in the actor tick R0037, both with ecx = actor +0x64. L01994 serves action word 0xd with arguments (actor, +0x5c, 0, 0); L01995 serves 0xe with (actor, 0, +0x60, +0x61). The tick reaches both only at phase +0x58 = 0, through its switch on +0x54 - 1 (byte table L01775, dword table L01776), in which actions 3, 0xd and 0xe share the phase code at L00005.

**Inference.** The faulting pass called the admission from the action-0xd site with a null Spell for a mage whose +0x68 was zero. The zero x and y equal that site's constant arguments.

**Confidence.** High for the fault site, the faulting read, the call site and the arguments: the dump's EIP, registers and return chain agree with the bodies read. The caster's address 122088a0 and four other requested addresses are not in the captured ranges, so the dump does not name the caster (SAV-1263 gives the inference). The High on the fault does not depend on the caller count: the dump's return address names the site.

**Unknown.** The roles of R0193 and R0147 beyond the observed chain. No dword scan for R0268 was run; a table or virtual caller of the admission is not excluded.

### MAGIC-377

Inputs: EN windows f01 (actor init and tick, R0185..L01776), f13, f14 to f17 (R0016 and its tables L00091, L00090, L00099), f18 and f19, in `out/native/`.

**Observation, executor.** R0037 calls R0016 (ecx = server, argument actor) before its action switch when R0416 returns 0, that is when actor +0x3c is nonzero. R0016 stores +0x54 = 0 at L00539 unless the action word is 2 or 0xf. With progress ord+9 nonzero it switches through byte table L00090 and dword table L00091: 1 stores action 3 (L00092); 2 stores action 0xd when ord+0x5c is nonzero and 0xe otherwise (L00093); 3 walks; 4 stores action 0x1a; 5 to 0xfe store progress 0 and action 0x1a; 0xff stores action 0x1a. After arms 1 and 2 (L16087) it increments ord+0x15 and, when ord+0x15 exceeds 2 and +0x136 is nonzero, stores progress 0 and action 0. No progress arm stores +0x64. With progress 0 it dispatches on kind ord+8 (table L00099). Kind 8 (L00108) installs at L06105..L06125 progress 2, ord+0x15 = 0, action 0xd, +0x5c = ord+0x28, +0x64 = ord+0x30 and ord+0x5c = 1, and calls R0401 when ord+0x60 is zero. Kind 9 installs through R0013: action 0xe, +0x64 = ord+0x30, ord+0x5c = 0.

**Observation, phase code (L00005).** Phase 0: for action 3, a worn weapon +0x74 whose +0x80 is nonzero (R0408) and the mage mask, it stores +0x64 = weapon +0x80, +0x68 = weapon and action 0xd (L15298..L13664). Then action 0xd or 0xe calls the admission. A refusal leaves phase 0; an admission stores +0x136 = 0, phase 5 and countdown +0x6c = +0x134. Phase 5 decrements +0x6c. At zero it repeats the weapon conversion for action 3 and, for 0xd or 0xe, calls R0002 (L00007) or R0003 (L00008) with ecx = +0x64 and no null test; R0002 reads [this+4] at L16088. When +0x68 is nonzero (test at L16089) it deletes both objects for an item of kind 0xe and then stores +0x68 = 0 and +0x64 = 0 (L04547..L00044). When +0x68 is zero it stores neither. It then stores phase 7 and the recovery countdown, whose Spell term is read only when +0x64 is nonzero. Phase 7 at zero stores phase 0 and +0x136 = 1.

**Inference.** While progress is 2 and the exit test fails, every pass sets action 0xd or 0xe from ord+0x5c alone; the stored action word is replaced before the switch reads it. A pass at phase 0 then passes +0x64 to the admission, and a pass whose phase-5 countdown reaches zero passes it to R0002 or R0003. A book cast (+0x68 zero) keeps its Spell in +0x64 through phase 7 and after it.

**Confidence.** High for the stores, tests and calls listed: the bodies were read whole in EN, and the RU program is the same image. Medium for the per-pass composition, which assumes one executor call before each tick switch and no other writer of +0x64, +0x136 or ord+9 between them (MAGIC-378 bounds the +0x64 writers).

**Unknown.** R0003 with this = 0, whose body was not read.

### MAGIC-378

Inputs: scan s01 in `out/scans/` (86 hits: a dword write to [register+0x64], base not esp or ebp, linear sweep of EN `.text`) and windows f01, f04, f05, f13, f14, f18, f19, f21 and f24.

**Observation.** 19 of the 86 hits were read in their routines:

| store | routine | value stored |
|---|---|---|
| L16090 | actor init R0185 | 0 |
| L16091 | R1136 | 0, after deleting the Spell |
| L00045, L00047 | tick phase 0 and phase 5 | weapon +0x80, for action 3, a mage and a nonzero weapon +0x80 |
| L00044 | tick phase 5 | 0, only when +0x68 is nonzero |
| L16092, L16093 | cancel R1380 | 0, with phase 0, +0x136 = 1 and action 0 |
| L16094 | R0014 | 0, after deleting the Spell |
| L00049, L15277 | strike R0246 | weapon +0x80, then 0 in the same call |
| L16095 | Unit::Serialize load arm | the stored u32 |
| L06034 | R0914 | a new Spell, null only on allocation failure |
| L16096, L15275, L16097, L15276, L16098, L16099 | installs: after L14677's entry, R0016 kind 8, L14679, R0013, L14681, L14742 | ord+0x30 |
| L16100 | R2292 | 3, into an object whose +0x90 is 1000 (not an actor field, inference) |

The install at L16096 reads [ord+0x30]+0xc before its store; the other five copy ord+0x30 without a read through it.

**Inference.** The readers read are the tick's phase-0 and phase-5 sites. At those sites a loaded +0x64 reaches a read for an order-borne cast: an actor at progress 2 (MAGIC-377) or the caster R0914 builds, whose wrappers R1137 and R1138 store the action word. A weapon-borne cast at action 3 replaces +0x64 from the weapon at phases 0 and 5 before those reads.

**Confidence.** Medium: 67 of the 86 hits were not read and may include actor stores; the sweep misses stores through a computed offset, a stack base or a bulk copy.

**Unknown.** The 67 unread hits; whether an executor pass replaces the action word of the R0914 caster. No read census of +0x64 was run (no sweep of loads from +0x64), so a reader beyond the tick's two sites is not excluded. No store census of +0x136 was run.

**Amended.** By `UNIT-373`: a census of loads at displacement 0x64 finds, beyond the tick, the destructor `R1136`, the cancel
`R1380`, `R0014`, the strike `R0246` and the serializer `R0210`. The tick also reads the reference after the release,
for the recovery countdown. The loads at `L22620`, `L22621`, `L22622` and `L22623` are of other objects. The strike's stores
at `L00049` and `L15277` run only for an actor with the mage bit clear.

## EXP-0673 claims

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-528 | The four Building constructors `R1834`, `L14461`, `L14463` and `R0485` install vtable `R0492`; it and `L17267`, `L10143`, `R0491` hold the same slot `+0x2c` and `+0x34` targets. | High / Medium | ● active | [EXP-0673](../experiments/EXP-0673-rom1-open-unknowns/) |
| MAGIC-529 | Prismatic Spray (id 14) at a Building reaches the selector, which loads `[primary+0x158]` as a pointer and stores through it; the Building allocation at `L19151` is 0x6c bytes, so that word lies past the object. | Medium | ● active | [EXP-0673](../experiments/EXP-0673-rom1-open-unknowns/) |
| MAGIC-530 | The Stone Curse (id 20) child is a 0x48-byte object of class `L02981`; its slot `+0x3c` (`R0612`) writes `+0x150` and `+0x144` of its argument, past a 0x6c-byte Building; delivery to a Building is Unknown. | Medium | ● active | [EXP-0673](../experiments/EXP-0673-rom1-open-unknowns/) |
| MAGIC-531 | Fire Arrow and Lightning reach the Building rule through the PointEffect, which changes the state words only when its result is positive; ids 14 and 20 take the arms of `MAGIC-529` and `MAGIC-530`. | Medium | ● active | [EXP-0673](../experiments/EXP-0673-rom1-open-unknowns/) |

### MAGIC-528

Listings `evidence/p1/listings/w-R1834.txt`, `w-L14461.txt`, `w-L14463.txt`, `w-R0485.txt`; tables `evidence/p2/tables.tsv` (72 slots from `R0492`), `evidence/p3/tables.tsv`; dword census `evidence/p3/dwordrefs.tsv`.

- Constructors. Each of the four stores `R0492` into the object (`L19152`, `L06019`, `L19153`, `L19154`), whole windows of 35, 37, 28 and 39 instructions. `R0485` is the constructor the allocation at `L19151` (0x6c bytes) calls. Image: `rom.exe`, EN; the RU `ROM.EXE` is the same image.
- Tables. In the table from `R0492`, slots `+0x2c` and `+0x34` of `R0492`, `L17267`, `L10143` and `R0491` are `L04905` and `L19155`. Slot `+0x14` is `R0538` for `R0492` and `L10143`, `L12568` for `L17267` and `R1724` for `R0491`.
- Dword census. `R0492` is stored at five sites (the four constructors and `L19156`); `L17267` at three, `L10143` at two, `R0491` at four, `L08393` and `L19157` at two each.

**Extends.** `UNIT-STRUCTREACH-063` (the bodies of the `+0x2c` and `+0x34` targets, read for `R0492` only; for the other three vtables the card shows equal slot targets), `SAV-1388`, `TAVERN-048`, `UNIT-STRUCTZERO-080`, `TERR-240`, `SAV-1385`, `ALM-CLS-037`: those cards name the Outpost (`L17267`), Tavern (`L10143`) and Shop (`R0491`) classes and the constructors `R0485` and `L14461`; this card adds the slot table comparison.

**Amends.** `MAGIC-516`: its sentence that the target classes passing the PointEffect tick's `vt+0x2c` and `vt+0x34` tests are unread now has an answer for the four vtables above.

**Confidence.** High for the constructor stores and the table values. The bodies of `L04905` and `L19155` are in no window of this experiment; false at `+0x2c` and true at `+0x34` is `UNIT-STRUCTREACH-063`'s read for `R0492`, and for the other three vtables the card shows equality of the slot targets only. Medium that every Building object carries one of the four vtables: the constructors of `L08393` and `L19157` and the allocations of the other callers were not read.

**Unknown.** Settle with the original: place one Building of each shipped class and read the vtable dword at its object start.

### MAGIC-529

Listings `evidence/p4/listings/w-L02105-multi.txt` (allocation `push 0x6c` at `L19158..L19151`, constructor call `L02201`); older reads `MAGIC-474`, `AI-SPRAY-266`, `MAGIC-CAST-003`, `MAGIC-SPRAY-135`, `MAGIC-241`, `AI-DIPLO-084` (the selector listing committed in EXP-0243, `L06153..L00881`).

- Path. The conversion at tick phase 0 and 5 names no target class (`MAGIC-516`). The wrapper `R0002` returns without a cast for id 14, and the admission `R0268` applies id 14 through `R0269` and the ranked selector `R0109`, which reads `[primary+0x158]` first (`MAGIC-474`).
- Size. The type-4 walker allocates 0x6c bytes for the object it constructs with `R0485` (`L02201`) and 0x74 bytes for the arm that calls `R0490` (`ALM-CLS-037`). `L02105` is the start of the window, not a read entry: the listing begins mid-routine. A word at `+0x158` lies past both.
- Effect. The selector loads `[primary+0x158]` as a pointer and stores 1 at its `+0x54`, the caster's cell at `+0x58` and 0 at `+0x5a` (`L06153..L00881`, `AI-DIPLO-084`), with no class test of the primary first (`MAGIC-241`, `MAGIC-SPRAY-135`). The value of that word past a Building is Unknown, so the target of the three stores is Unknown.

**Extends.** `MAGIC-SPRAY-135`, `MAGIC-241`, `AI-DIPLO-084`, `MAGIC-235`: those cards read the selector's order of reads and stores and the null-owner fault of a temporary caster; this card adds the Building allocation size.

**Confidence.** Medium. The two allocation sizes are read; the other callers of the four constructors (`L19159`, `L19160`, `L19161`, `L19162`, `L14466`, `L19163`) allocate in code that was not read.

**Unknown.** Settle with the original: order a mage whose weapon is a Prismatic Spray carrier to attack a Building and record the Building's state words and the mage's mana before and after.

### MAGIC-530

Listings `evidence/p4/listings/w-R1047.txt`, `evidence/p5/listings/w-R0612.txt`, `evidence/p1/listings/w-R1049.txt`; table `evidence/p4/tables.tsv`.

- Child. The id 20 arm of `R0003` allocates 0x48 bytes (`L05759`) and builds the child through `R1047`; that constructor stores the vtable `L02981` (`L19164`).
- Slot. Slot `+0x3c` of `L02981` is `R0612`. It takes the target pointer, stores `+0x150` = 0 (`L17545`) and sets or clears the bit `1 << byte(effect+0xc)` of `+0x144` (`L05675`, `L05769`), then notifies. `MAGIC-ATTACH-016` and `MAGIC-442` read this attach for an actor (`actor+0x144`, `actor+0x150`); the argument is named "actor" there.
- Size. A Building from the allocation at `L19151` is 0x6c bytes (`MAGIC-529`), so both offsets lie past it.

**Extends.** `MAGIC-ACTKEY-080`, `MAGIC-323`, `MAGIC-ATTACH-016`, `MAGIC-AREAAPPLY-038`, `MAGIC-442`: those cards read the arm `L05759..L05760` whole, the attach `R0612` and the base Effect slot `+0x3c` of `L02981`; this card adds the Building allocation size.

**Confidence.** Medium. The arm builds the child before any test of the target; the test at `L14925` guards only the later resist scaling and the call through `[this+0x64]` (`MAGIC-323`). Whether the child is delivered to a Building depends on the wrapper that carries it (the PointEffect tick of `MAGIC-483` calls the child's slot `+0x3c` for a `vt+0x2c` false, `vt+0x34` true target), which is not read for id 20.

**Unknown.** Settle with the original: cast Stone Curse by weapon at a Building and record the process for a fault or a changed neighbouring object.

### MAGIC-531

Composition of `MAGIC-516`, `MAGIC-528`, `MAGIC-529`, `MAGIC-530`, `MAGIC-483`, `UNIT-STRUCTDAMAGE-064`, `UNIT-STRUCTDELIVERY-065`, `UNIT-STRUCTORDER-062`.

- Order. The order reaches the Building as in `UNIT-STRUCTORDER-062`; the mage stops at its weapon reach (`MAGIC-409`); no mana is charged (`MAGIC-CAST-003`).
- Ids. Fire Arrow (id 1, 22 of the 46 Human staff-template cells of the EN table) and Lightning (id 13, 14 cells) reach the PointEffect, whose tick sends a `vt+0x2c` false, `vt+0x34` true target to the child's slot `+0x3c` with no owner test (`MAGIC-483`); a Building is that target (`MAGIC-528`). The Building rule is `max(B+R(S)-5,0)` with zero for maximum 0 (`UNIT-STRUCTDAMAGE-064`). Prismatic Spray (id 14, 8 cells) and Stone Curse (id 20, 2 cells) take the arms of `MAGIC-529` and `MAGIC-530`.
- Hit points. The Building rule changes the state words only when `B+R(S)-5` is positive and the maximum is nonzero (`UNIT-STRUCTDAMAGE-064`, `MAGIC-516`); the damage pair of ids 1 and 13 is not evaluated here. The PointEffect tail's stores at victim `+0x40` and `+0x48` (`MAGIC-517`, `MAGIC-ATTRGATE-118`) overlap a Building's selector byte and hit-point word (`R0538`, `UNIT-STRUCTZERO-080`), and whether the tail runs for a `vt+0x34` target is unread.
- Population. Among the arms of `R0003` for ids 1, 13, 14 and 20, no other route is read.

**Confidence.** Medium: the chain is composed of High / Medium parts and the two unread branches above.

**Unknown.** Settle with the original: one attack with each of the four weapons on one Building, reading the state words after each.

**Amends.** None. **Extends.** `MAGIC-516`, `MAGIC-517`, `MAGIC-ATTRGATE-118`, `MAGIC-SPRAY-135`, `MAGIC-241`, `AI-DIPLO-084`, `MAGIC-323`, `UNIT-STRUCTZERO-080`.

## Weapon attack with a null Spell

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-379 | A mage wearing a `castSpell` Weapon with `+0x80` null attacks without a cast: reach above 1 posts message 0x72 with no spell field; the unit shot would take class Projectile 10 for the Human Mage row (Medium; Ferion's class is not read). | High / Medium | ● active (branch candidate) | [EXP-0576](../experiments/EXP-0576-difficulty-weapon-spell/) |

### MAGIC-379

Inputs: EN windows x05, x09, x15, x16, x18, x20, x21, x32 and x33 in
`out/native/`; `out/prj/projectiles.txt`; `out/fields/named-records.txt`;
SAV-1129, SAV-1134 and EXP-0428's `shot-classes.csv`.

- Tick phase 0 (`L16037`) skips its block unless `+0x54` is 3 (`L16119`). Phase
  0 and the phase-5 countdown convert the action to a cast only when `+0x54` is
  3, a weapon is worn, `R0408` holds (weapon `+0x80` non-zero) and
  `R0442` holds (actor `+0x4c & 4`, mage). Otherwise, at action 3, phase 0
  calls the attack start `R0245` (`L05237`) and phase 5 the strike
  `R0001` (`L00006`).
- `R0245` calls `R0549`, which calls `R1064` when actor
  `+0x12c` is above 1 and `R0622` with 0x71 otherwise.
- `R1064` fills message 0x72 with a sound, `+0x134` + `+0x135`, the actor id
  and the target id (`+0x5c`'s `+4`), stores actor `+0x138`, and sends it through
  `R1661`. It reads no weapon and no Spell.
- The strike `R0246` casts from the weapon only when `+0x80` is non-zero
  and the actor is a fighter (`R0859`: `+0x4c & 4` is 0).
- Client side: message 0x72 starts action 7, whose driver calls the unit shot
  `R0603` when the class Projectile is non-zero (SAV-1129). The unit shot
  sets the picture from the class row `+0xd4` (`L13450`), action 1 and action
  spell 0. The Human Mage row of `shot-classes.csv` has Projectile 10, which is
  also the fire_arrow cast picture (SAV-1134). The decoded record names no class
  for Ferion: the claim uses the mage bit `+0x4c & 4` and `+0x12c` = 5, so the
  Human Mage row is the likely class and is not read from the save.
- Ferion (Human 53) has `+0x12c` 5 in `againrom-quick-save-3.sav` and
  `game0031-original-resave.sav`, with action `+0x54` 3.
- `game0031-original-resave.sav` holds Prj11274: picture 10, action 1, action
  spell 0, target 189 (Troll.3 token id 0xbd), segments 5, phase 2. The stimuli
  hold no projectile.

**Confidence.** High for the server path: the tick sites, the attack start, the
post routines and the strike are read. Medium for the client half: SAV-1129 is
Medium that the classes it lists are the ones that reach the unit shot, and
Medium for how often a 0x72 arrives while the drawable is idle (a 0x72 during a
running action builds no projectile); Ferion's class is not read from the save.
Medium that Prj11274 is Ferion's shot: a projectile records no shooter, and a
fire_arrow cast record also uses picture 10 (SAV-1134).

**Unknown.** `R1661` and the client's 0x72 arm were not read here (they
are SAV-1129's). Damage of the shot follows the simulation's own countdown
(SAV-1132), not the projectile.

## Selected cloud attachment lifetimes

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-397 | ROM1 duration helper returns integer N unchanged; the outer Effects parser stores low16(16*N), with complete CString/CRT input conversion still Medium. | High / Medium | ✔ promoted (branch candidate) | [EXP-0594](../experiments/EXP-0594-effect-lifetimes/) |
| MAGIC-398 | Selected ROM1 EN/RU spell 7/12/17 builders retain Effects counters 320/16/16 independently of power; fresh attachment copies the counter without rescaling. | High / Medium | ✔ promoted (branch candidate) | [EXP-0594](../experiments/EXP-0594-effect-lifetimes/) |
| MAGIC-399 | The selected ROM1 live-actor path ticks each attachment once per simulation step; terminal actor removal instead forces its word to 1 before a timer call. | High / Medium | ✔ promoted (branch candidate) | [EXP-0594](../experiments/EXP-0594-effect-lifetimes/) |
| MAGIC-400 | ROM1 same-id duration landings reset +42; under a single-target final-pulse model, Freezing retires 318 ticks after area teardown and Light/Darkness 14; actual teardown side effects remain Unknown. | High / Medium / Unknown | ✔ promoted (branch candidate) | [EXP-0594](../experiments/EXP-0594-effect-lifetimes/) |

### MAGIC-397

R0857's duration route writes integer helper L05839's EAX to its output dword at L16454. Effects parser R1000 shifts that dword left four at L05840 and stores CX into Effect+42 at L16455. Thus the intermediate is N and the stored counter is low16(16*N). Charges/continuous share this outer shift; permanent/singleuse select other mode routes.

The measured literals are +-1234567890 and %d. Reuse MAGIC-306's decimal-dispatch contract: conditional 010/0x10/20s/1.5 inputs yield 10/0/20/1. Empty helper input returns zero. Nonempty failed conversion leaves the ignored-result destination local unwritten.

**Confidence.** High for local calls, unchanged intermediate, shift and word store in complete committed windows. Medium for the full CString/CRT join, retaining MAGIC-306's support boundary. Capstone 5.0.7 raw x86-32 decode is local evidence, not an image-wide writer or input census.

**Unknown.** Full locale/string support, malformed/overflow acceptance and failed-conversion values. A native watchpoint from shipped suffix 20/1 to L16455, followed by separately authorized malformed inputs, would settle them.

### MAGIC-398

Both installed ROM1 tables have 28 parsed Spells rows and zero Data.bin residue. Selected EN/RU text pairs match: spell 7 speed=-3: duration 20, spell 12 scanRange=+2:duration 1, spell 17 scanRange=-2:duration 1. These are Effects operands, separate from p11=15/20/20 and p14=0/0/0.

Template calls are L16456/L16457/L16458. Constructor R1047 copies the operand dword at L16459, including word+42. Selected arms change magnitude+40 and identity, retaining that counter. Fresh target attachment calls R1001 at L16460; L16461 copies the same dword. Under MAGIC-397's successful parse the initial words are 320/16/16 at power 0,20,50,100 and every other admitted power on those arms.

**Confidence.** High for six shipped measurements and complete selected arm/constructor stores. Medium for the complete parsing, delivery, callback and receiver join. These conditional initial values extend MAGIC-307 without promoting its support assumptions. EN/RU identical executable bytes are one witness.

**Unknown.** Runtime callback mutation and successful target admission. A watchpoint from template counter through fresh target copy at recorded power would settle the concrete initial state.

### MAGIC-399

World step R0193 increments counter+4, calls entity/area driver at L01866 and actor driver at L01867. Actor driver R0427 invokes actor vt+18 at L01868 unless action+54 equals 0x10. Actor R0037 invokes each attachment vt+38 at L16462 before the HP/action branch. The measured base Effect vtable maps vt+38 to R0673. No modulo-N gate lies on this selected ordinary call path.

The timer subtracts one at L05762, stores+42 at L14764, and on zero invokes noncontinuous inverse, clears the id bit and marks retirement. The actor tests/removes the entry at L16463..L16464. MAGIC-304/308 retain the 9600 guard, zero-wrap and conditional W-call contract. Terminal action instead enters another loop: L16465 stores 1 into each attachment+42, then L16466 invokes its timer. Ordinary W-call lifetime is not a death/removal lifetime.

**Confidence.** High for ordered local calls, branch gates, stores and conditional recurrence. Medium for dynamic receiver/container/callback completion and composition into game-tick lifetime. No complete scheduler or writer enumeration is claimed; raw linear Capstone ranges and inherited class-slot claims have those blind spots.

**Unknown.** Other scheduler entries, cancellation/writers and native completion. Record world counter, receiver vtables, each admitted timer call and last counter write through retirement on a stationary living target; record terminal removal separately.

### MAGIC-400

On an admitted same-id duration attachment, L05205 calls inverse, L16467 replaces magnitude, L16468 resets counter and L05206 reapplies. If absent, L16460 constructs a fresh copy (MAGIC-ATTACH-016).

The active-area branch pulses after decrement to zero and tears down on the next entry (MAGIC-AREAPULSE-037, MAGIC-304). Ordinary V before word narrowing is 240+trunc(16*power/10) for 7 and 320+trunc(16*power/10) for 12/17. On the selected area-before-actor route, define first-paint call as t=0. Final pulse is t=V and teardown t=V+1. If its landing succeeds, that same tick consumes count one of W. Without subsequent mutation/removal/suppression, retirement is t=V+W-1, hence 318/14/14 ticks after teardown.

For one stationary single-cell target visited once per pulse by one area, the conditional recurrence refreshes an existing Freezing attachment every 16 ticks. Light/Darkness retire on the actor call preceding the next area pulse and are freshly copied on that pulse. This does not assert that every footprint occupant is admitted. Powers 0/20/50/100 are emitted; tests check all ordinary powers 0..100.

**Confidence.** High for local reset stores and area/actor call order. Medium for conditional joined schedules. Unknown for unconditional native persistence through teardown. Selected teardown R0637 calls cell helper R1077 and notification R0635; their complete transitive effects were not read. Its complete local listing cannot exclude callee cancellation.

**Unknown.** Actual surviving tail, dynamic admission, callbacks and other areas/writers. An authorized ROM1 mission-1 Freezing/Light trace must log final pulse, every +42 write, area teardown and attachment retirement on one stationary single-cell living target. Darkness needs an owner-prepared ROM1 map/script applying spell 17 at recorded power. No such run/source selection was made. SAVE/LOAD and elapsed seconds are outside this result.

## Admitted cast release

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-403 | At phase-5 zero, ROM1 releases through R0002 for actor aim or R0003 for cell aim; the local release branch repeats no mana, reach, facing or sight gate. | High / Medium | ✔ promoted (branch candidate) | [EXP-0595](../experiments/EXP-0595-cast-release/) |
| MAGIC-404 | ROM1 application has spell-specific target checks; PointEffect tests target class and owner, while Unit/Humanoid/Human virtual +0x2c returns 1 without testing health. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0595](../experiments/EXP-0595-cast-release/) |
| MAGIC-405 | The loaded-cast helper R0014 preserves action 0xd/0xe with completion 0; the cut routine R1380 clears Spell, phase, action and command state, with no direct mana refund. | High / Medium | ✔ promoted (branch candidate) | [EXP-0595](../experiments/EXP-0595-cast-release/) |
| MAGIC-406 | An admitted ROM1 book cast has paid mana before wind-up; phase-5 release has no second payment branch, but whole-image refunds and mana writes remain unclosed. | High / Medium | ✔ promoted (branch candidate) | [EXP-0595](../experiments/EXP-0595-cast-release/) |
| MAGIC-407 | The unread MAGIC-340 motion helpers compute bearing or distance and perform approach; the acquired bodies contain no additional spell-admission or mana-refund branch. | High / Medium | ✔ promoted (branch candidate) | [EXP-0595](../experiments/EXP-0595-cast-release/) |

### MAGIC-403

The tick decrements byte actor+0x6c at L13484..L14859. A resulting
zero enters release. Action 0xd passes actor+0x5c and Spell actor+0x64 to
R0002 at L00007. Action 0xe passes null target, actor+0x60/+0x61 and
the Spell to R0003 at L00008. This local branch checks no target HP,
ownership, visibility, distance, line of sight or mana and has no approach
or retry arm. The separate action-3 weapon conversion repeats weapon/mage
checks before becoming 0xd.

R0002 reads Spell+4/+8. ID 14 returns without forwarding; every other
ID calls R0003(caster,target,0,0). It checks neither null Spell nor null
target. ID 14 is Prismatic Spray (MAGIC-237); its admission collector is
separate (MAGIC-340, MAGIC-348). On ordinary return the tick cleans up
items and sets phase 7. Reaching a release call does not prove delivery.

**Confidence.** High for these local instructions in run1/actor-tick.txt,
run1/release-application.txt and run2/actor-action-table.tsv. Medium for
composed outcomes. Python 3.12.10 / Capstone 5.0.7 raw x86-32 uses one
identical EN/RU image. Internal branches agree with decoded boundaries.
The negative excludes transitive callees, callbacks and external writers.

**Unknown.** Native release after movement, lost sight or target removal.
Close application/delivery callbacks, or observe mission 1 Fire Arrow while
the target leaves range and passes behind terrain, recording release
arguments and eventual payload. No runtime population was observed.

### MAGIC-404

R0003 recomputes power through R0625 and uses the target's current
Position when nonnull, otherwise cell arguments. Distribution parameter 8
equal 1 requires a nonnull target at L05217; null reports through
R1347 and exits at L05879. Other values construct an area object.
Delivery parameter 5 selects enqueue now (1), transport (2), or epilogue.
These shape decisions are not a universal target-validity predicate.

The acquired table maps ID 6 to L03244 and ID 11 to L03256. Heal skips
for an available owner/diplomacy bit-0 refusal, signed target HP+0x94 at
most -10 or signed target+0x98 zero. Drain Life requires target vt+0x2c
and a positive bounded amount; failure exits at L16490. Other spell-arm
contracts are reused from MAGIC-TARGET-017 at their grade.

PointEffect R0266 calls target vt+0x2c before its null/owner checks.
On the true branch child vt+0x3c requires target and target+0x14 nonnull.
On the false branch target vt+0x34 must return nonzero. Failed eligibility
still reaches retirement effect+0x40=1 at L16491. Tables L00001,
L00002 and L00003 put L16247/L14949 at +0x2c, both constant 1.
Their +0x34 is L16248, constant 0. These predicates do not exclude an
owned retained actor merely because its HP is nonpositive.

**Confidence.** High for literal branches/tables/constant virtuals in
run1/release-application.txt, run2/point-effect.txt and run3 virtual listings.
Medium for dead-target outcomes and inherited spell identities. Capstone
does not identify every virtual receiver; child/callback closure is absent.

**Unknown.** Removed-target lifetime, owner changes and per-spell children.
Trace R1133 and target-reference cleanup callbacks and child vt+0x3c.
An owner mission 1 Lightning cast while another actor kills its target
during wind-up would distinguish retained HP 0..-9, terminal death and
removal. That observation was not made.

**Amended.** By `MAGIC-483`: the owner test at `L05864` is reached only for a target whose `vt+0x2c` is true; a target whose `vt+0x2c` is false and `vt+0x34` true takes the child's `vt+0x3c` at `L05868` with no owner test (target classes not read).

### MAGIC-405

R0014 returns for no actor+0x68, item byte +0x44 equal 2, absent type,
type+0x3c not 0x29, or action 0xd/0xe with actor+0x136 zero. Otherwise
matching Spell ID and signed type+0x40 delete the active Spell, clear
actor+0x64, call R0929(actor+0x7c,item) and clear actor+0x68. Mismatch
reports an error. R0929 forwards the item and collection+0x1c to unread
R0930. The helper directly changes no mana, phase, countdown, order
progress, active target or cell.

R1380 calls that helper. With completion 0, nonnull item and
R1056(item)==0xe it deletes item and Spell and clears both pointers.
Every path clears actor+0x64, phase+0x58, action+0x54 and command state+0x50,
and sets completion+0x136=1. Direct stores retain countdown, target, cell
and order progress and do not refund mana. AI-503 places its two known
callers in restore sequences; ordinary new-order cancellation is not shown.

At normal release return nonnull actor+0x68 clears +0x68/+0x64; kind 0xe
also deletes both objects. Without an item the Spell remains. Recovery
sets phase 7, then phase 0/completion 1 at countdown zero (MAGIC-317, MAGIC-377).

**Confidence.** High for direct predicates/stores in run1/abandon-cleanup.txt,
run2/actor-restore.txt and run3/item-return.txt; item kind extraction is in
run2/actor-predicates.txt. Medium for inventory/interruption outcomes:
virtual destructors, R0930 and restore callers are not closed.

**Unknown.** Refund/removal callbacks and restore eligibility during a cast.
Read R0930, relevant destructors and complete R1378/R0826 callers
before asserting a global no-refund rule.

### MAGIC-406

Reacquired R0268 compares signed Spell+0xc with signed caster+0x9a
for a mage with actor+0x68 zero. Insufficient mana returns 0 at L15295;
otherwise L05055..L05057 subtract the cost. Its local admitted paths
return 1. MAGIC-310/317 supply the admission/item skip contract.

The tick sets phase 5 and completion 0 after admission returns nonzero.
Phase-5 release repeats no cost compare/subtraction. A later target/shape
refusal returns to cleanup/recovery, not admission again in that pass.
The acquired cleanup bodies do not directly restore mana. This excludes
neither intended spell effects nor restore sequences/callbacks writing it;
MAGIC-316's incomplete writer population is not a closed census.

**Confidence.** High for local subtraction, returns and phase branches in
run1/admission.txt and run1/actor-tick.txt. Medium for payment after a
composed interruption. Mage predicate meaning is reused from MAGIC-340.
No runtime or complete mana-writer census occurred.

**Unknown.** Other writers between admission, interruption and recovery.
Close typed overlapping-width, alias and bulk-copy mana writers, or record
mission 1 book Heal admitted then refused on target state, with mana before
admission, at release and after recovery.

### MAGIC-407

R0051 computes actor-centre bearing (exact sector rule MOVE-175).
R0089 computes corresponding bearing to packed cell bytes. R0036
uses both virtual sizes and Position: max of nonnegative axis separations
after size subtraction, shifted by 8, plus 1. These three bodies directly
write only stack temporaries.

R0041 requires mover facing equal to R0051 and byte distance from
R0036 at most reach. R0086 requires facing equal to R0089 and
whole-cell Chebyshev distance at most reach. Failure returns 0; kind 8/9
approaches before admission. R0043 finishes an off-centre step, otherwise
turns within reach or refreshes paths outside reach. It stores tracked
target mover+0x7c and raises mover+0x98 on an empty static path. R0178
is the point counterpart, including MAGIC-239's obstacle/pending 0 or 10
branches. Wrappers R0042/R0087 set action 1 and, off-centre,
progress 3 and order+0x15 zero. Their direct bodies contain no mana,
cast-phase or cast-countdown store. Path/step callees update motion.

None is called from the phase-5 spell-release branch. MAGIC-348 already
answers R0617, R0618 and R0254; its local grades are reused.

**Confidence.** High for named direct instructions in run1 motion/pursuit/
gate listings and run2/run3 wrappers. Medium for motion and transitive
spell-check absence: path, step and claim helpers are unread. No global
line-of-sight or actor-field writer enumeration occurred.

**Unknown.** Callee effects and native path failure during an admitted cast.
Read path/step callbacks and settle mover+0x98 entry during progress 2
before treating the failure tail as an observed interruption.

## Spell-weapon attack distance

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-409 | A mage whose worn weapon carries a Spell, ordered to attack, stops where the edge distance to the target is at most its weapon reach actor+0x12c and starts the cast there; the stop and the act gate take no operand from Spell+9. | High / Medium | ✔ promoted (branch candidate) | [EXP-0597](../experiments/EXP-0597-spell-weapon-reach/) |
| MAGIC-410 | From attack order to release, the read path compares distance only at the approach stop (ord+0x14) and the row-5 gate (actor+0x12c); conversion, admission and release add no distance or range test. | High / Medium | ✔ promoted (branch candidate) | [EXP-0597](../experiments/EXP-0597-spell-weapon-reach/) |
| MAGIC-411 | Shipped castSpell weapons of mages resolve to Staff (@.range 5) and Shaman Staff (@.range 4) on EN and RU; each authored spell's Spell+9 (6..11) exceeds that reach in all 46 Humans cells. | High / Medium | ✔ promoted (branch candidate) | [EXP-0597](../experiments/EXP-0597-spell-weapon-reach/) |

### MAGIC-409

The attack path, each link with its claim:

1. Order `0x19` (`R0006`) stores command state `actor+0x50 = 3`,
   target `ord+0x0c` and `ord+0x14 = actor+0x12c` (AI-CMD-054).
2. The group pass arm for state 3 calls engage `R0009` at `L01988`
   (AI-STATE-011, AI-376), once per 16 ticks (AI-385). For a mage with reach
   2 or more and Player `+0x28` zero, engage stores pending 5, the target and
   `ord+0x14 =` the live byte `actor+0x12c` (`L00018..L00159`; AI-672,
   AI-337). AI-678 gives the other branches.
3. Executor row 5 calls the gate `R0041(actor, ord+0x0c, actor+0x12c)`
   at `L00743` (AI-443): facing byte equal to the heading (`L00577`) and
   edge distance `R0036` at most the reach (`L00578`) (AI-PURSUE-040,
   AI-405).
4. On failure `R0042` passes `ord+0x14` to `R0043` at
   `L06113`. Off a cell centre it finishes the step. At a centre, edge
   distance at most `ord+0x14` (`L00580`) turns and stands; above it routes
   (AI-414, AI-443).
5. A passing gate stores progress 1, action 3 and the target (AI-522).
6. Action-body phase 0 (`L15298..L13664`) turns action 3 into `0x0d`
   for a worn weapon whose `+0x80` is non-null and a mask-4 actor, with
   `actor+0x64 = weapon+0x80` and `actor+0x68 = weapon` (MAGIC-377,
   MAGIC-AUTOCAST-020). No executor gate runs between (MAGIC-340).
7. Admission `R0268` skips the cost for `actor+0x68` non-zero and has
   no range test (MAGIC-CAST-003, MAGIC-348). It stores phase 5 and the
   wind-up countdown `actor+0x6c = actor+0x134` (MAGIC-310).

Metric: the edge distance of MAGIC-REACH-179, `1 + floor(max(gapX, gapY)/256)`
with both token sizes subtracted. Two touching tokens measure 1. For two
one-cell tokens at cell centres it equals the Chebyshev cell distance.

Value: `actor+0x12c` is 1 from the constructor (`L00325`) plus
`weapon+0x50 - 1` at Weapon::Equip (`L04088..L04091`). `weapon+0x50` is
Weapons slot `0x0b` `@.range`, or 1 when the cell is `-1` (HERO-REACH-025,
UNIT-COMBAT-006, ITEM-WEAPCOL-021). The four stores of the `disp:12c` sweep
in HERO-REACH-025 are the constructor, equip, removal `R0853`
(SAV-EQUIPORDER-552) and `L00278` (typeID `0x18`); the save LOAD restore and
a wholesale archive copy are outside that sweep.
On this path `ord+0x14` is written by `R0006` and `L00159`, both from
`actor+0x12c`. The stores that copy `Spell+9` into `ord+0x14`
(`L05036`, `L05038`, `L00075`; MAGIC-REACH-178) belong to book, scroll
and creature cast orders.

Inference: the mage stops at the first cell centre on its route whose edge
distance is at most its reach, turns to the heading, and starts the wind-up
on the pass after the gate admits. The shipped Staff gives reach 5 and the
Shaman Staff 4 (MAGIC-411).

**Confidence.** High for the operand chain: the only `ord+0x14` store on the
path and the gate argument both load `actor+0x12c`, and every link is a High
instruction-level claim (AI-PURSUE-040, AI-443, AI-672, AI-CMD-054,
HERO-REACH-025, MAGIC-377, MAGIC-340, MAGIC-310); this card adds no
instruction read. That excludes a Max Range replacement and a minimum of the
two as the stop. It is a statement about operand sources, not about every
reader of `Spell+9`. The bodies it covers are the executor `R0016` (row 5
and the progress arms), engage `R0009`, the gate `R0041`,
`R0042`, `R0043`, the action body from phase 0 to the release
and the admission `R0268`. Medium for the absence of any other `Spell+9`
comparison on the path. Medium for the player-visible stopping point: no
runtime run, centre-only evaluation, turn time, group-pass cadence and a
moving target all enter it.

**Unknown.** A native observation. Run the original EN with a caster hero
wearing the generator Wood Staff, order an attack on a stationary one-cell
monster on open ground, and record the cell distance at the first wind-up
frame. Not closed: the action-body virtual calls (AI-408: `L13251`,
`L13252`, `L13253`), the path and step callees (MAGIC-407), a reader
census of `Spell+9` (MAGIC-REACH-178 lists three stores that copy it, not its
readers), the save LOAD restore of `actor+0x12c` (SAV-UNITFLD-049 records
carry the byte) and register-form writers of `ord+0x14`.

### MAGIC-410

Tests on the path from order `0x19` to the release, with operands:

| test | site | operand | effect | claim |
|---|---|---|---|---|
| attack-order scorer | `R0006` via `R0225` | domain matrix byte | `0xffffff` (byte 0) turns the member and sets state `0xc` | AI-CMD-054, AI-560 |
| engage diversion | `L01736..L01737` | mask 4, `actor+0x12c < 2`, Player `+0x28` zero | standing acquisition, then row 6 clears pending | AI-377, AI-462, AI-673 |
| engage book cast | `L01740..L01741` | mask 4, Player `+0x28` non-zero | `R0393` may install a kind-8 book cast | AI-678 |
| engage slot draw | `L00610..L01739` | `ord+0x78..0x83` ids and thresholds; reached by any non-mage, a mage with reach 2 or more, and Player `+0x28` non-zero | a match orders a creature-slot cast through `R0209` and `R0018`, which stops at that Spell's range | AI-341, MAGIC-237, AI-678 |
| approach stop | `L00580` | edge distance against `ord+0x14` | turn and stand, or route | AI-414 |
| route failure | `L00161`, epilogue `L00114` | `mover+0x98` | pending 0 and reacquisition | MAGIC-239, AI-353 |
| arrival stand | `L00117` | cell record | pending 0 | AI-353 |
| act gate | `L00577`, `L00578` | facing; edge distance against `actor+0x12c` | approach or turn until both hold | AI-405 |
| conversion | `L15298..L13664` | action 3, weapon, `+0x80`, mask 4 | action `0x0d` | MAGIC-377 |
| admission | `R0268` | mana only when `actor+0x68` is zero | none for a weapon cast | MAGIC-CAST-003 |
| release | `L13484..L00008` | countdown `actor+0x6c` | none | MAGIC-403 |

The strike's reach test (`L00735..L00736`) is not entered on this path
(MAGIC-AUTOCAST-021). The progress-1 arm counts `ord+0x15` and tests no
distance (MAGIC-377). Only the approach stop and the act gate compare a
distance, and both compare the same edge distance with a value copied from
or read live as `actor+0x12c`; the slot draw and the book cast divert to an
order that stops at a Spell's range instead. Whether a shipped Humans slot
block is non-zero is not established (AI-678). Application after the release
is outside this question (MAGIC-404).

**Confidence.** High for each listed test and operand: each is a High
claim's instruction. Medium that the list is complete: the action-body
virtual calls (AI-408), path and step callees (MAGIC-407) and computed
writers are not closed.

**Unknown.** Callee and callback effects during approach; whether a native
path failure or an occupied destination cell delays the cast. A native trace
of pending, progress, action and `mover+0x98` from the order to the release
would settle it.

### MAGIC-411

Population: EN and RU `world.res:data/data.bin`, parsed by
`tools/placedb -mode parse`; every `{castSpell=...}` cell of the Humans and
Units tables (46 and 2 per root) and the four generator staff literals of
MAGIC-STAFF-022. Each item name is joined to the Weapons row named by its
longest whole-word suffix; 0 names stay unmatched.

| Weapons row | @.attackType | @.range | reach | @.charge / @.relax | cells |
|---|---|---|---|---|---|
| Staff | 3 | 5 | 5 | 8 / 4 | 31 Humans, 4 generator |
| Shaman Staff | 3 | 4 | 4 | 8 / 4 | 15 Humans |
| Boulder Thrower | 5 | 20 | 20 | -1 / -1 | Units Catapult, Ballista |

| spell | id | Max Range | Spell+9 at power 0..100 | authored cells |
|---|---|---|---|---|
| Fire Arrow | 1 | 7 | 7..10 | 22 Humans, 4 generator |
| Lightning | 13 | 8 | 8..11 | 14 Humans |
| Prismatic Spray | 14 | 7 | 7..10 | 8 Humans |
| Stone Curse | 20 | 5 | 5..8 | 2 Humans |
| Fire Ball | 2 | 10 | 10..13 | Catapult, Ballista |
| Drain Life | 11 | 3 | 3..6 | shop only |

- All 46 Humans rows have ManaMax above 0, so each spawns with mask 4
  (HERO-HP-071, MAGIC-AUTOCAST-020), and a nonzero knownSpells cell.
- At the authored power, `Spell+9` lies in 6..11 and exceeds the reach in
  46 of 46 Humans cells; it equals or falls below it in 0.
- The Catapult and Ballista rows are Units without mask 4 (AI-341), so
  their Fire Ball rides the strike instead of replacing it.
- The shop also attaches Stone Curse or Drain Life to fighter weapons
  (SHOP-EFFCAST-065). Their reach is the row's `@.range`: Short Bow 4,
  Long Bow 5, Crossbow 6, and 1 for every melee row (`@.range -1`).
- SHOP-EFFCAST-065 gives the mage selection as Fire Arrow, Lightning,
  Prismatic Spray, Stone Curse and Drain Life, and ten mage-only weapon
  triples that include the Staff and Shaman Staff. Drain Life has Max Range 3,
  so `Spell+9` is 3..6 against Staff reach 5 and Shaman Staff reach 4.

Inference: on the authored data a weapon-reach model and a
`min(reach, Spell+9)` model give the same stopping distance, so the shipped
staffs do not discriminate them; MAGIC-409 does. A mage wearing a shop
Crossbow with Drain Life is one of the cases where the two would differ:
reach 6 against `Spell+9` 3..6. A shop Staff or Shaman Staff carrying Drain
Life would also separate them, if the mage draw yields that pair.

**Confidence.** High for the column values: a complete table parse on both
roots, whose generated tables agree apart from the root column. Medium for
the name-to-row join (the suffix grammar of UNIT-EQUIP-005 and
ITEM-AUTHCAST-086) and for `Spell+9` at the cell power (the TEXT-096 formula
applied to the authored power, ITEM-CASTSTATE-056).

**Unknown.** Map-placed and save-carried spell weapons, which this table
does not enumerate; which shop weapons a mage can buy in a given town; the
shop staff-spell product (whether the forced-cast draw gives Drain Life on a
Staff or Shaman Staff), which is not computed here.

## Cast-built effect fields at the first SAVE

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-413 | A cast-built SpellTransport comes from R1147 through R0747 to R0722 with no zeroing in the windows read; its Token +08/+0c have no store there, yet the original saved them nonzero in game0018. | High / Medium / Unknown | ✔ promoted (amended) | [EXP-0599](../experiments/EXP-0599-flight-at-save/) |

### MAGIC-413

- Allocation: the caller allocates the 0x50-byte SpellTransport through
  `R1147` (`L16492..L16493`). `R1147` reaches `R0747`, which
  calls `R0722` and retries through the new-handler. Neither window holds a
  zeroing loop; `R0722` was not read. The PointEffect's allocation lies
  before the read caller window (`L16494`).
- Stores on the cast path, with the existing sources: PointEffect `+0c` =
  Spell `+08`, `+41` = (Spell `+0a` == 0), `+3c` = caster or 0, `+0e` =
  2·Spell `+08` + 9 (MAGIC-225); `+40`=0 from the base; `+44` target, `+48`
  child; Position copied from the target without `+06/+07` (SAV-1068,
  SAV-TOKENPOS-074). SpellTransport: `+0e`=0, `+3c`=0, `+40`=0, `+41`=1 from
  the base `L05979` (`L05296..L09055`), `+44` child, `+48`=0, `+4c` from
  `R1144` or 10 for Spell `+08` 0xd or 0xe (`L03086`, MAGIC-293); Position
  copied from the caster without `+06/+07`. Both Token paths store `+14`=0 and
  call `R1624` (`+18`=0, `+1c`=0).
- Unstored: PointEffect Token `+08`; SpellTransport Token `+08` and `+0c`;
  Position `+06/+07` of both (SAV-1068).
- The delivery tail at `L05107` reads the delivery value: 1 stores the
  PointEffect's `+0e` again with the same expression (`L06028`) and adds it
  to the effect container; 2 builds the SpellTransport around it
  (`L16492..L03052`). The transport arm stores no Token field.
- The original's own SAVE `game0018.sav` holds one pending cast (transport
  counter 4, so an unknown number of ticks after the cast). Its PointEffect has
  `+0c`=1, `+0e`=0xb and `+41`=1; Spell 1's `+0a` is 0, so these agree with the
  stores. Its unstored fields are nonzero: PointEffect Token `+08`=0xa,
  transport Token `+0c`=0x47 and `+08`=0xa, PointEffect Position `+06/+07`
  0xec/0x6c. `game9609.sav` carries the same three effect records unchanged
  (SAV-1321).

**Confidence.** High for the transport's allocation chain, every listed store
and the saved values. Medium that the unstored fields come from allocator
contents: the nonzero saved values exclude a zeroing allocator with no later
writer, but `R0722`, the PointEffect's allocation and the tick bodies were
not read, so allocator residue and a writer between construction and SAVE
both remain.

**Unknown.** Which of allocator residue or a later writer supplies the
nonzero values, and their values at a first SAVE. An original SAVE written
within one tick of a cast, read with `savfull -fields`, together with a read
of the PointEffect and SpellTransport tick bodies, settles it.

**Amended.** `SAV-1789` reads `R0722` and the transport's tick: a 0x50-byte block comes from the small-block pool, which does not clear it, and no store of the tick or the append reaches Token `+0x08`/`+0x0c`; residue is the source at Medium, its values stay Unknown.

## Teleport relocation and other actors

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-417 | Teleport's arm, relocation and stand bodies store into no other actor; five callees hold no `[reg+0x158]` load (Medium); three EN relocations left every pursuer's order record unchanged; the Mover is Unknown. | High / Medium / Unknown | ✔ promoted (branch candidate) | [EXP-0621](../experiments/EXP-0621-teleport-pursuit/) |

### MAGIC-417

- Arm `L05853..L13011`: `R1055(caster, x, y)` at `L16009`, then
  `R0059(caster, 0, 0x20)` at `L05854`.
- `R1055..L16958`: every store is addressed through the caster `edi`, its Position
  `[edi+0x10]` or its Mover `[edi+0x154]`: Position bytes 0..5 (`L05856..L05857`), Mover
  `+0xa6`, `+0x80`, `+0x76` cleared (`L16959..L16422`). Calls `R0048`, `R0057`,
  `R0046`, `R0050`, stand `R0044(caster)` at `L14857` and
  `R0059(caster, 0, -1)` at `L12996` (MAGIC-TELEPORT-356).
- `R0044` stores only into the actor it receives (`ord+0x14`, `ord+0x60`, `ord+0x50`,
  `actor+0x54`, Mover `+0x7c`). In a separate read outside `evidence/`, `R0057`, `R0050`, `R0046`, `R0048` and
  `R0059` hold no `[reg+0x158]` load; that search does not cover a Mover (`[reg+0x154]`) store.
- Live: in B1, B2 and the relocation into sight of EXP-0621 (EN), no pursuer's `ord+8`, `ord+0xa`,
  `ord+0xc`, `ord+0x20` or `ord+0x58` changed on the relocation sub-tick (AI-750).

**Confidence.** High for the direct stores of the arm, relocation and stand bodies and for the
three relocations. Medium for the callee statement: the callee windows are not committed.

**Unknown.** Not read: the virtual calls `L15942` and `L15943`; the leaves `R0300`,
`R0299`, `R0040` and `R0019`; the second level of `R0059`; `R0045`. Whether the
relocation changes a pursuer's Mover; the RU build.

## Spell range after LOAD

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-420 | In the EN LOADs measured (a hero with a Spell book, the `0x46` subtype-3 sender path), Spell `+9` held the SAV byte until the first sub-tick, where the derive's book walk `R0903` rewrote every slot's `+9` at the current clamped power. | High | ✔ promoted (branch candidate) | [EXP-0622](../experiments/EXP-0622-teleport-reach-load/) |
| MAGIC-421 | Five EN Teleport casts after LOAD (first, second, after a book toggle, after a Light cast, from a SAV the original wrote) each held `ord+0x14` = 3, Max Range 1 + power/3, during the approach and moved the hero 3 cells. | High | ✔ promoted (branch candidate) | [EXP-0622](../experiments/EXP-0622-teleport-reach-load/) |
| MAGIC-422 | Between LOAD and a book order, `+9` is written via `R0625` by the derive and skill-raise book walks, and by the application only after the reach test; the walk treats every id alike, so another spell's reach likely follows the same rule. | High / Medium | ✔ promoted (branch candidate) | [EXP-0622](../experiments/EXP-0622-teleport-reach-load/) |

### MAGIC-420

- Load arm of `Spell::Serialize` `R1013`: `+8`, `+9` and `+0xa` are read through pushed
  addresses and `+0xc` as a word (`L16960..L16961`); no refresh follows.
- The resume `R0099` sends the `0x46` subtype-3 record through `R1192` at `L14419` when
  frontend `+6bc` != 3. Executor arm `L07740..L14420` calls `vt+0x50` of each actor in
  `player+0x20` at `L08636` (MOVE-142). For a Human that slot is the derive `R0280`
  (`L03967`, `L03968`); its tail calls `R0903(actor)` when `actor+0x140` is nonnull
  (`L16962..L13187`).
- `R0903` walks book indices 1..size-1 and calls `R0904(actor)` on each nonnull Spell
  (`L13188`). `R0904` computes
  `clamp(word[actor+0xa8+2*Sphere] + word[actor+0x88] - 30, 0, 100)` and passes it to `R0625`
  (`L16963`), which stores `+9` (TEXT-096).
- Live, EN, `game0021`, hero Fergard (Mind 26, Astral 10): held at the first sub-tick entry (372),
  Teleport `+9` = 1 in two LOADs. At sub-tick 373 one hero derive returned to `L16964`, its
  book walk returned to `L16965`, and 28 refresh calls ran (power 0 for ids 1..22, 6 for ids
  23..28). Teleport `+9` was then 3. The 17 derives at sub-tick 372 (return `L16966`) made no
  book walk. A LOAD of a SAV the original wrote (stored 3, Astral 11) showed the same derive at
  its first sub-tick; its rewrite value equals the stored byte.
- The 1 → 3 change is attributed to the sub-tick-373 walk by the matching value (1 + 6/3) and the
  hooked calls: no `R0625` call falls between sub-tick 373 and the later read. The store itself
  was not traced; the resolver store `L03040` was not hooked.

**Confidence.** High for the measured LOADs: two LOADs of `game0021` read `+9` = 1 at the hold and
3 after sub-tick 373. The sender at `L14419` (`R1192`, subtype 3) and frontend `+6bc` were not
read live; the path from the resume to the executor is a static read, inferred live from the
executor's return `L16964`.

**Unknown.** A LOAD with frontend `+6bc` = 3, where the sender is skipped; a town LOAD; the RU
build live (the image is the same).

### MAGIC-421

| input | event before the cast | approach sub-ticks | `ord+0x14` in the approach | cast start → landing | application power |
|---|---|---|---|---|---|
| `game0021` | none | 1223..1256 | 3 | (16,66) → (13,66) | 6 |
| `game0021` | the first cast | 2823..2899 | 3 | (17,66) → (20,66) | 7 |
| `game0021` | spellbook bar toggled off and on | 1623..1656 | 3 | (16,66) → (13,66) | 6 |
| `game0021` | Light (id 12) cast | 1415..1448 | 3 | (16,66) → (13,66) | 6 |
| SAV the original wrote after two casts | an automatic Heal | 4012..4070 | 3 | (17,66) → (14,66) | 7 |

- The approach is command state `actor+0x50` = 14, where the reach is tested. From the first
  state-12 row of the cast phase (sub-ticks 1257, 2900, 1657, 1449, 4071) `ord+0x14` reads 5, the
  value the idle state-12 rows before the order also hold; the meaning of 5 was not read.
- Each click lay 7 cells from the hero; the hero walked until the reach covered it, then moved 3
  cells.
- The point setter copies `[Spell+9]` into `ord+0x14` (`L05038..L05039`); the Spell is the
  book's own slot, `actor+0x44 = Book.Get(id)` (`L16967..L16968`, `R0017`).
- Astral rose 10 → 11 at the first application; the skill-raise book walk (returns `L04466`,
  `L16965`) left `+9` at 3 (power 7). The toggle made no `R0625` call on a book slot.
- Light's approach held `ord+0x14` = 6 (Max Range 6, Air power 0; sub-ticks 931..934). Its hover
  read RANGE 9 in a screenshot kept in the owner's notes, not committed. That 9 is consistent with
  the fold's byte-wrapped power, 6 + 100/30 (inference); TEXT-097 settles only the fold
  arithmetic.

**Unknown.** The RU build; a hero whose power crosses a multiple of 3 between LOAD and the
first cast.

### MAGIC-422

- Callers of `R0903`: the spawn `R0184` (`L16969`), the skill raise `R0810`
  (`L16970`) and the derive tail (`L13187`). Other callers of `R0904`: the admission
  `R0268` at `L16971`, only for id 0xe (`L03028`).
- Other callers of `R0625`: stack locals at `L16533` and `L16147`, the fold `L11201` →
  `L16972`, the scroll arm `L16973` on a new Spell with item power `+0x42`, and the
  application `R0003` at `L14398` on the cast Spell with the clamped power.
- The phase body passes `actor+0x64` to the admission (`L01994`, `L01995`) and the
  application (`L00008`); the application runs after the reach test, so its write first
  affects the next order. Live, each application's `ecx` was the book slot.
- Byte stores at displacement 9 in `L16974..L16975`: the constructors (`L16976`,
  `L16977`, value 1), the resolver `L03040` and `R0625` (`L03041`, `L16978`,
  `L16979`); `L05399` and `L05400` store into an effect local.
- The id enters only `R0625`'s formula (power/3 for id 26, otherwise power/30) and the
  admission's id-0xe test.
- Live, for the spells other than Teleport: the sub-tick-373 walk made 28 `R0625` calls, at
  power 0 (ids 1..22) or 6 (ids 23..28). For a non-Teleport id these give the stored Max Range
  byte, so no non-Teleport order separates a refreshed byte from a stale one.

**Confidence.** High for the listed callers, the order and the walk treating every id alike.
Medium that another book spell's reach follows the same rule: no non-Teleport order discriminated
it. Medium that no other code writes a slot's `+9`: the image-wide sweep's 166 byte, 82 word and
1555 dword rows at displacement 9 outside the window, and computed-pointer writes, were not
classified.

**Unknown.** A non-Teleport spell whose power crosses a multiple of 30 between LOAD and the first
cast was not measured.

## A missile cast with a null target

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-424 | A cast admitted with a null target sends packet 0x86 with target 0; the client keeps its drawable's zero aim, and R0620 copies that aim into the missile, which moves to map point (0,0). | High / Medium | ✔ promoted (branch candidate) | [EXP-0623](../experiments/EXP-0623-flight-corner/) |

### MAGIC-424

The chain, read statically in EN `rom.exe` and seen at run time after LOAD of `game9609.sav`
(SAV-1365, SAV-1366):

1. Admission `R0268(caster, target, x, y)` sends through `R0617` for this spell
   (`L03029..L03024`). The sender writes packet kind `0x86`, the caster ID at `+0xa`,
   `2·Spell+08 + 8` at `+0xc` (10 for the measured spell), and zero bytes at `+0xd/+0xe`
   (`L16980..L16981`). Only a nonnull target overwrites them with its ID
   (`L16982..L16983`). The traced send at sub-tick 3453 had a null target.
2. The client arm `L03013` sets the drawable's action `+0x84` to 8 and phase `+0x94` to 0
   (`L05325`). When the spell's table entry `+0x2c` is nonzero it stores the packet word
   `+0xd` as target `+0x86` (`L16984`) and writes no aim. The traced store wrote 0. The other
   two arms store the drawable's own position (`L16985..L16986`) or a cell centre
   `byte·256+0x80` (`L16987..L16988`) as the aim. It stores `+0xc` as `+0xa4`
   (`L16989`).
3. The unit drawable constructor `R0593` calls `R1652`, which stores 0 at
   `+0x88/+0x8c/+0x90` (`L16990..L16991`, `ebx` cleared at `L16992`). At all 98 `R0620`
   calls seen in five LOADs (every one by runtime ID 2), the drawable's aim read (0, 0, 0).
4. When the action phase reaches the class's release value, `L02723` calls slot `+0x5c`,
   `R0620`. With target `+0x86` = 0 it copies the drawable's aim into the record
   (`L16993..L16994`). It sets segments from the distance to that aim (167 for the
   measured record) and action 1.
5. The driver finds no target and keeps the aim (SAV-1323). The record steps to (0, 0).

With a nonzero target, `R0620` copies the target drawable's centre instead
(`L16995..L16479`). The unit-shot creator `R0603` builds no record when the shooter's
target ID is not in the drawable map (`L16996..L13657`).

**Confidence.** High for the values the run read, on the measured spell (packet `+0xc` = 10)
and caster: the send's target argument (LOADs 2 and 4), the target store `L16984` (LOADs 2
and 4), the creator's target and the drawable aim (0, 0, 0) at all 98 calls, and every driver
step of Prj267. Static reads, not confirmed by a value at that instruction: the packet bytes
`+0xc` and `+0xd` written by the sender (the run read the argument), the spell table `+0x2c`
nonzero branch, the absence of an aim store in that client branch, the release-phase test at
`L02723`, and the constructor `R1652` as the source of the zero (the run read the zero at
the creator, not at the constructor). Medium that every spell sent through `R0617` behaves alike:
the spell table `+0x2c` values of the other spells were not read, and one spell was measured.

**Unknown.** Whether another caller of `R0268` passes a null target in ordinary play.

## Cast and shot class of a map-placed hero-kind human

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-426 | A map-placed human with a hero typeID (0x21..0x24) is drawn class 1, or 23 for a mage, until its first equipment message: creation derives over empty slots, and the server typeID is not set from items. | High / Medium | ✔ promoted (branch candidate) | [EXP-0630](../experiments/EXP-0630-hero-class-read/) |

### MAGIC-426

- Server. The `typeID` at `actor+0xe` of a Human built in non-zero constructor mode is
  `gender + 0x21` or `+ 0x23` (HERO-CLASS-013); the npc arm passes the npc's `Hero` flag as that
  mode (ANIM-106). No equipment input enters that store, and the producers do not read the
  server field (HERO-187).
- Client. A new drawable gets the wire `typeID`, then `R0590` stores 1 and sets the hero and
  mage bits, then `R0551` runs over the twelve slots of the freshly constructed drawable
  (HERO-188). With slot 0 empty the name is `unarmed` (1), or `mage` (23) for a mage
  (HERO-190). The slots are filled only by arm `0x76` or `0x9c`, which re-derive (HERO-189);
  `R0669` picks `0x76` for every `typeID` in `[0x21,0x40)`.
- Order. One serializer call queues the field message (`L03237`) before the equipment message
  (`L03240`), so with a mask holding bit `0x80` the drawable exists when its equipment message
  is handled. A shot or cast producer that runs before that message is handled reads 1 or 23
  (MAGIC-263: class 1 has an empty ShootOffset array, class 23 the mage/xbowman array); one
  that runs after reads the class the equipment derives (ANIM-107).

**Confidence.** High for the server store, the creation sequence and the empty-slot result.
Medium that such a human's first serializer call carries bit `0x80`: 27 of the 51 direct
serializer call sites pass `-1` or a register mask, and others pass `0xbf7fff7f`, which omits
`0x80`; which one runs first for a map placement was not traced.

**Unknown.** Settle with the original: a mission whose map places an npc with the `Hero` flag
and a weapon; on the first frames record that human's client drawable `+0x20`, and whether an
equipment message reaches it before it first attacks or casts.

## Retained creature casts and the Dragon draw

Evidence is a static read of `rom.exe` (one image on both lawful installs) and of `data/data.bin` in both `world.res` files (the rows read, `data-en.tsv` and `data-ru.tsv`, are equal and only the hash line differs; the two files have different hashes, so other rows may differ); no process was run. `EXP-0636` was allocated `MAGIC-428`..`MAGIC-432` and spent `MAGIC-428`..`MAGIC-430`; `MAGIC-431` and `MAGIC-432` are unused. A repeat is a further install of a kind-8 or kind-9 order kept armed by `ord+0x60` (`MAGIC-240`).

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-428 | A kind-8 repeat calls the range gate at progress 0 and releases at the target's position as `MAGIC-449` adjusts it, except id 14, applied per list entry from the admission (`MAGIC-450`; its point Unknown); no HP or sight test gates. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0636](../experiments/EXP-0636-dragon-casts/) |
| MAGIC-429 | A retained cast does not cut a step except at command state 0x17 with `mover+0x98` set (`MAGIC-341`); a repeat is installed and cast from the cell the step reached. | Medium | ✔ promoted (branch candidate) | [EXP-0636](../experiments/EXP-0636-dragon-casts/) |
| MAGIC-430 | A computer-owned Dragon or Daemon has empty class slots, so each engage draw reaches `R0393`: Mind 75..99 gives about 30-in-100 kind 5 (CRT `rand()` / `0x8000`), else an equal-weight kind-8 pick of an affordable book spell. | High / Medium | ✔ promoted (branch candidate) | [EXP-0636](../experiments/EXP-0636-dragon-casts/) |

### MAGIC-428

- Kind-8 arm `L00108`: a self target bypasses the gate; otherwise `R0041(actor, ord+0x28, ord+0x14)` is called with the target pointer. It compares the facing byte of `R0051` with the direction byte and then the distance from `R0036` with reach (`L14169..L00578`); both callees are unread here, the reading of the target's position inside `R0036` is inherited from `AI-522`, and a failure may be a facing failure. On failure the arm approaches through `R0042`. On success the install copies `ord+0x28` to `actor+0x5c` and `ord+0x30` to `actor+0x64`, stores `ord+0x5c` := 1 and tests `ord+0x60`.
- Release `R0002` calls `R0003(caster, target, 0, 0)` except for spell id 14 (Prismatic Spray, `L06167..L17368`), which bypasses it; id 14 is applied per list entry from the admission (`MAGIC-450`) and where its point effect lands is Unknown. Prismatic Spray is in the books of Dragon.3, Dragon.4 and the Daemon (`UNIT-167`). The application reads `target+0x10` at release (`L16485..L06146`, with the multi-cell adjustment through `vt+0x1c`, `R0863`, `R0862`); a null target uses the cell arguments.
- So a retained Fire Ball, Wall of Fire or Poison Cloud (ids other than 14) ordered at an actor lands at that actor's position, moved by `MAGIC-449` for a size of 2 or more, at each release, after its wind-up, and follows it between repeats.
- Kind 9 (`L05042`) gates with `R0086` and the cell `ord+0x3c` stored at the draw (`MAGIC-237`) and installs through `R0013`.
- Dead target: no HP test gates the range call, the install or the release call. The application listing tests the target's health in two arms: `L17369` (health above −10, in the arm at `L03244..L17370`) and `L17371..L03258` (the arm at `L03256..L16490` clamps the amount to health + 10 and applies nothing when the clamp is not positive). Which spell ids reach those arms is not shown; Drain Life (id 11) is in four dragon books. The strike path refuses only a null victim, a zero owner or reach (`AI-640`), and a body below 1 stays a target until the dying arm tears it down at health ≤ −10 (`AI-719`); no sweep clears other actors' order targets (`AI-470`). Out of sight: no sight-map routine is reached at direct-call depth 3 or less with a target set (`AI-718`). Out of range: the arm approaches.

**Confidence.** High for the call of the gate, the install copies and the release read of `target+0x10` (ids other than 14). Medium for the dead-target and sight clauses, which compose `AI-640`, `AI-718`, `AI-719` and `AI-470` at their grades, with the Drain Life exception above. Unknown: where the point effect of id 14 lands (`MAGIC-450`), the effect of a dead target on the application's health arms, what the gate's two callees test, and what a repeat does with a target pointer after teardown.

**Unknown.** Settle with the original: a computer-owned Dragon face 1 against a moving unit; record each Fire Ball release position against the target's `+0x10`, then kill the target and record `ord+0x28`, `ord+0x08` and the next release until the target is torn down.

**Amended.** `MAGIC-450` reads the aim of id 14: its application runs from the admission `R0268` through `R0269`, which calls `R0003` once per list entry, and for id 14 (Distribution 1) the adjusted point is not read (static reading of the listings, Medium: `R0619`'s callees are unread and `MAGIC-241` grades the admission path Medium). `MAGIC-449` states what the adjustment computes and for which sizes. The other clauses stand.

### MAGIC-429

- The kind-8 and kind-9 arms run only from the pending switch at progress 0 (`MAGIC-341`, `AI-488`). Out of range the arm approaches; the step runs at progress 3 and clears progress only when the mover is at a cell centre (`AI-509`).
- The step bodies read no order-record operand (`AI-509`), and an auto-started strike or cast begins only at progress 0 with no mover access in the action body (`AI-522`).
- Therefore the repeat's range test, install and release take the caster's position at the cell centre where the step left progress.
- Exception: command state 0x17 with `mover+0x98` set is the one read path that ends a step or a cast, and its cause is unread (`MAGIC-341`). `AI-509` grades "no order kind changes the step" Medium and says a relocation arrival replaces the order.

**Confidence.** Medium: a composition of `AI-509` (Medium for the unread setters and the tail flag), `MAGIC-341` and `AI-522`; no repeat during a step was observed.

**Unknown.** Settle with the original: a computer-owned Dragon whose victim walks out of range; record per tick the Dragon's mover sub-cell bytes, `ord+0x09` and the caster position the cast object starts from.

### MAGIC-430

- The order-block constructor `R0286` zeroes 0x94 bytes, and the class setup fills `ord+0x78..+0x8c` only from positive Spell columns; the Dragon and Daemon rows carry Spell 1..3 = −1 (Data.bin Units rows 112..116). The engage slot loop skips zero ids (`L01761..L00611`, `AI-377`), so it never matches.
- `R0009` then calls `R0393` for mask 4 and `Player+0x28 != 0` (`L01740..L05133`). The class setup sets mask 4 for typeID 0x47 and 0x48 (`L01773`, `UNIT-167`).
- `R0393` (`MAGIC-AI-012`, `AI-554`): Mind word above 59 and a draw below 30 in 100 (`rand() * 100 / 0x8000 < 30` with `R0179` the CRT `rand()`, `AI-RAND-058`, and the divisor `[this+0]` = `0x8000`: 9831 of 32768 values, 30.003 percent; `L01768..L17372`) re-enter the engage selector and return 0, so the outer call writes kind 5 with `ord+0x14` := reach; a re-entered pick's `ord+0x28`, `ord+0x30` and `ord+0x60` survive under kind 5. Otherwise a pick among book ids whose Mana Cost is at most current mana and whose Defensive byte is 0, index `rand() * n / 0x8000` over the affordable ids in id order (equal weight up to the modulus; `L17373..L05149`), `ord+0x60` := 1, and `R0018` writes kind 8 at the victim with `ord+0x14` := `Spell+9`. An empty list with no id 28 returns 0 and the outer call writes kind 5.
- Data.bin Mind is 75, 83, 91, 99 for Dragon faces 1..4 and 99 for the Daemon, all above 59. Every book spell of `UNIT-167` has Defensive −1, so none is filtered by that byte. The book walk bypasses `R0209`, so Fire Ball, Wall of Fire and Poison Cloud are ordered at the victim actor, not at its cell (`MAGIC-221`).
- Mana at creation equals manaMax (500, 750, 1125, 1688; Daemon 2000), written by the streamed load step of the creation sequence that `formats/unit/creation.md` describes (manaMax to `+0x9c`, `+0x9a` and `+0xa0`); the listing of `R0184` holds no store to `+0x9a` or `+0x9c`. Per engage call the frequencies over time depend on mana, which the static read does not give. The cheapest book spell costs 5 (Darkness) or 10 (Lightning, Curse).
- Reach: a Dragon's EquipItem Flame Thrower has Weapons range 8, so reach 1 + 8 − 1 = 8; the Daemon has no EquipItem and keeps reach 1. For `Player+0x28 == 0` a Dragon reaches neither the diversion (reach 8 ≥ 2) nor `R0393`, so its draw writes kind 5; a Daemon with reach 1 is diverted into standing acquisition (`AI-341`, `AI-678`).

**Confidence.** High for the slot contents, the Data.bin rows read and the routine bodies cited. Medium for the random source's divisor (read from `AI-RAND-058` and its manager-constructor amendment, not re-read here), for the mana source (the writer was not read in this experiment) and for reading nonzero `Player+0x28` as computer control (`MAGIC-AI-012`) and for the reach values, which apply the reach rule of the unit format to the rows without reading the equip call.

**Unknown.** Settle with the original: a mission with a computer-owned Dragon face 1 fighting a unit for 100 group passes; record per pass `ord+0x08` and `ord+0x30` (prediction, not a finding: about 70 kind-8 orders spread over Fire Ball, Wall of Fire and Lightning while mana lasts; the static read gives per-call odds, not frequencies over time).

## Cell trap cast schedule

Evidence is a static read of `rom.exe` (one image on both lawful installs; EN and RU byte-equal) and a census of the installed maps; no process was run. `EXP-0639` was allocated `MAGIC-433`..`MAGIC-436` and spent `MAGIC-433`..`MAGIC-435`; `MAGIC-436` is unused. Sub-tick c is the step call that admits the trap (`MOVE-194`).

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-433 | A Lightning trap admitted on c sends 0x8b on c+1, releases on c+2 into a SpellTransport of count 10 and damages the walker on c+12 when the transport is the last effect, c+11 only if the unread iterator fixes the successor first. | Medium | ✔ promoted (branch candidate, amended) | [EXP-0639](../experiments/EXP-0639-rom1-trap-order/) |
| MAGIC-434 | The installed maps' cell traps (438 EN, 154 RU records) use 25 EN and 21 RU payload values (26 relocates), never 14; a trap spell whose row is not delivery 2 (ids not read) sends no cast message and its effect is first visited on c+2. | High / Medium / Unknown | ✔ promoted (branch candidate) | [EXP-0639](../experiments/EXP-0639-rom1-trap-order/) |
| MAGIC-435 | Each sub-tick runs the receiver list and the effect walk before the ordinary actor pass, so an effect an ordinary actor appends on tick R is first visited on R+1, and one a temporary caster appends on R is visited on R. | High / Medium | ✔ promoted (branch candidate) | [EXP-0639](../experiments/EXP-0639-rom1-trap-order/) |

### MAGIC-433

| Sub-tick | Event | Instructions |
|---|---|---|
| c | Step occupy builds the caster and appends it to receiver list `+0x2c` | `MOVE-194`, `UNIT-169` |
| c+1 | First caster tick, phase 0: apply `R0268` (`L01994`); delivery 2 sets 5 segments for id 13 (`L05061`); target sender `R0617` (`L03024`) writes 0x8b because caster word `+0xe` is 0, picture 34; return 1 sets `+0x136=0`, phase 5, `+0x6c` = `+0x134` = 1 (`L15296..L04379`) | `w16`, `w20`, `w21` |
| c+1 | Client builds the 0x8b record in the dispatcher; the 0x401 pass makes its first driver call; phases 0,4,3,2,1 on c+1..c+5, return 0 and removal on c+6 | `MAGIC-281`, `ANIM-113`, `ANIM-121` |
| c+2 | Phase 5: `+0x6c` 1 to 0 (`L13484..L05338`); release `R0002` calls `R0003(caster, target, 0, 0)`; delivery 2 wraps the prepared child in SpellTransport `R0633`, count set to 10 for ids 13/14 (`L03086`), appended at `L03053`; phase 7 (`L05340`) | `w16`, `w22`, `w23`, `w24` |
| c+2..c+11 | The effect walk of the same sub-tick (`L03066`) visits the transport; each visit subtracts 1 and the tenth (c+11) appends the child at the list tail and retires the transport | `w02`, `w25`, `w26` |
| c+11 or c+12 | The child's first visit: c+12 when the transport was the last node at its fire visit, c+11 when another node followed it (`ANIM-114` states the last-visit case; the other case rests on the walk iterator `R0648`/`R0649`, which was not read here) | `ANIM-114` |
| same | PointEffect tick calls the child's vt+0x3c on the retained actor; DirectDamage `R0564` subtracts HP and sends 0x73 for positive damage, applied by the client in that timer step | `MAGIC-293`, `MAGIC-297`, `ANIM-125`, `ANIM-124` |

- The caster ends phase 7 after `+0x135` (1) plus `R0861(3)` ticks (`L17463..L04382`; the Spell object is already deleted, so no Spell parameter is added) and is removed by the receiver walk (`L17464..L16782`).
- At stride 16 (`MOVE-195`, `evidence/order.tsv`) the damage falls on call 19 or 20 of a positive-axis step and 20 or 21 of a negative-axis step, after the arrival on call 16: the walker is at the destination centre, or on the next step.
- The PointEffect retains the actor pointer (`MAGIC-293`), so the damage follows the walker wherever it has moved.

**Confidence.** Medium: each row is a listed instruction or a cited claim, but the chain is composed. The weakest links are the list identity of `[[L00285]+0x14]` with the sub-tick's session (`ANIM-114`, `AI-478`), the selection of a PointEffect with DirectDamage as Lightning's prepared child (`MAGIC-293`, `MAGIC-225`; Lightning's Distribution row was not read here), the iterator rule that splits c+11 from c+12 (`ANIM-114`, Medium for the tail link; the iterator `R0648`/`R0649` was not read), and the observed paint of a 0x8b record (`MAGIC-281`). `SAV-1154` shows a saved Fire_Ball chain one tick off a composed prediction; `MAGIC-435` names the order that accounts for that tick.

**Unknown.** An original run on mission 10 that steps a unit onto 21,63 or 22,64 with a per-sub-tick dump of the receiver list, the effect list and the walker's HP would settle c+11 against c+12; a frame capture would date the first visible bolt frame.

**Amended.** The iterator is read in `SESS-239`: it fixes the successor before the payload runs, so the child is first visited on c+11 when a node follows the transport and on c+12 when the transport is last.

### MAGIC-434

- Census `census.py` (`evidence/census`): 72 map files (38 EN, 34 RU; loose `.alm` and `scenario.res` members). Cell-entry type-9 records (X or Y nonzero, A below 4): 438 EN in 17 files, 154 RU in 12 files, the populations of `ALM-T9WORD-330`. Spell low byte, records EN/RU: 1 4/2, 2 90/51, 3 19/5, 4 30/7, 5 11/5, 6 14/12, 7 8/2, 8 32/13, 9 14/0, 10 6/1, 11 22/0, 12 4/0, 13 7/4, 15 12/6, 16 10/1, 17 11/3, 19 2/1, 20 31/9, 21 29/4, 22 10/3, 23 28/11, 24 12/3, 26 3/0, 27 16/5, 28 13/6. Powers range 0..170 (`trap-spells.tsv`).
- Spell 26 is 0x1a: the attach skips it and the arrival relocation reads it (`MOVE-129`, `UNIT-M10LIFE-057`). Spell 14 is in no record.
- A spell row whose Delivery System is not 2 (the column was not read here, so which ids these are is Unknown; `MAGIC-DELIVERY-170` covers only the transport countdown): apply returns 1 at `L06150` without calling a sender when getter `R0416` is true, which it is for the caster (`+0x3c` = 0). The release on c+2 appends the effect at `L05395` during the receiver walk, before that sub-tick's effect walk, so the effect is first visited on c+2.
- Any delivery-2 row takes distance/Speed segments (`L17465..L13753`); ids 13 and 14 override them to 5 (`L05061`). The 0x8b picture is 2*id+8, and outside ids 13 and 14 the transport count is distance/Speed with no override (`MAGIC-293`).
- Ids 6 and 11 bypass the 0x60 effect construction (`L05083`, `L05084`) to an unread branch.

**Confidence.** High for the counts over the stated population. Medium for the schedules of a row that is not delivery 2 and of a delivery-2 row (same composition as `MAGIC-433`, with the delivery branch read). Unknown which ids have which Delivery System (the Spell table column was not read), for ids 6 and 11, for effects other than PointEffect and AreaEffect damage, and for any picture an effect of a row that is not delivery 2 sends on its visit.

**Unknown.** A read of the Spell table's Delivery System column would name the ids of each branch; an original run with one trap of each id would show what is drawn and when the effect lands.

### MAGIC-435

- Sub-tick `R0193` (`w01`): message drain `R0191`, then `R0426` on `[this+0x14]` (`L01866`), then the ordinary actor pass `R0427` on `[L00240]` (`L01867`), then the flush (`L09336`).
- `R0426` (`w02`) ticks every receiver-list `+0x2c` element through vt+0x18 and removes one whose `+0x136` is nonzero (`L07024..L16782`), then calls the effect walk `R0641` (`L03066`). `R0427` (`w03`) ticks its list through vt+0x18 (`L01868`); a stepping unit reaches the step there (`MOVE-CLOCK-032`).
- An effect appended by an ordinary actor's tick on R misses R's effect walk and is first visited on R+1. An effect appended by a receiver-list caster on R is visited by R's effect walk.
- `SAV-1154`'s catapult rider ticks in the ordinary pass on R: its transport is first visited on R+1, fires on its third visit R+3, and an inner effect appended behind a last-node transport first ticks on R+4, the observed record tick 3102.

**Confidence.** High for the call order inside `w01` and `w02`. Medium for the composed statement, which joins them as `AI-474` does and depends on the list identity of `MAGIC-433`; Medium for the `SAV-1154` consequence, which also takes that card's transport count and rider dating.

**Unknown.** A per-sub-tick dump of the effect list across a catapult shot would confirm the R+1 first visit.

## Bounded saved status notification fields

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-437 | Installed names map protections to rows 5/10/16/22, invisibility to 15 and battle luck to 23. | Medium | ✔ promoted (branch candidate) | [EXP-0640](../experiments/EXP-0640-rom1-effects-sav/) |
| MAGIC-438 | Same-id refresh replaces magnitude/timer, with no explicit store to retained type +0x0e or kind +0x3c. | Medium | ✔ promoted (branch candidate) | [EXP-0640](../experiments/EXP-0640-rom1-effects-sav/) |

### MAGIC-437

The bounded query rereads only the previously located EN/RU main.res spell-name members, verifies both full digests, and splits their 28 lines. All six exact RU name queries match: protection-fire/water/air/earth rows 5/10/16/22, invisibility 15 and battle luck 23. The paired EN row23 is Bless. `evidence/tables/owner-name-matches.tsv` records row, zero-based line and full line hash; `name-query-inputs.tsv` records both exact intervals and full digests. TEXT-091 supplies the spell_id-1 line rule. The 28-row numeric Spells catalogue remains in `spell-rows.tsv`; no native text is published.

**Amendment.** Corrected protection queries and the direct invisibility match supersede the earlier omitted-word/absent-query limitation. The source member digests match the earlier navigation receipt. Confidence remains Medium for the row/catalogue composition; the new two-window name query was performed once, not independently reproduced.

### MAGIC-438

Jump table L03242 selects R0003 branches that write 2*spell_id+8 for rows 5, 10, 15, 16, 18, 22, 23 and 24; other branches write 2*id+9. The body passes its object to R1046 or R0652. No listing here shows that object reaching R0612, so the cast-to-attachment join rests on the 13 nonzero records equalling 2*row+8 and remains Medium.

Separately, fresh attachment in R0612 calls Effect copy R1001 at L16460, then Token copy R1134, which reads/writes +0x0e at L17480/L03176; insertion follows at L05845. The attachment search compares +0x0c. The retained noncontinuous arm calls unapply at L05205, replaces magnitude +0x40 at L16467 and counter +0x42 at L16468, then calls apply at L05206. Those explicit stores write neither retained +0x0e, +0x3c nor +0x0c. The continuous arm refreshes only the counter. Callback mutations and other cast routes are not excluded.

**Confidence.** Medium for complete local EN/RU attachment/copy listings (one image), not a global store census or complete cast-to-attachment path. SAV-1397 supplies the mixed-lineage snapshot/timer fit: ten pairs with parent timers above the 628 delta depart from simple decay and retain type0, while two parent Bless timers below 628 fit expiry/fresh creation. It is one file pair, not an observed cast sequence. Actual refresh, creation and LOAD-to-draw behaviour remain Unknown without an original-runtime witness.

## Release point of a kind-8 cast at a target wider than one cell

Evidence is a static read of committed listings of `rom.exe` (one image on both lawful installs, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` on EN and RU), two caller instruments, and the Spells and Units collections of `data/data.bin` in both `world.res` files; no process was run. `EXP-0648` was allocated `MAGIC-449`..`MAGIC-452` and used the first three. A fine unit is 1/256 of a cell.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-449 | At a cast with a target, `R0003` keeps the record that the pointer at `target+0x10` designates as is when body size n (`vt+0x1c` low byte) is 0 or 1; for n of 2 to 255 each axis word becomes cell*256+fine+(n-1)*128-1, mod 65536. | High / Medium | ✔ promoted (branch candidate) | [EXP-0648](../experiments/EXP-0648-rom1-body-aim/) |
| MAGIC-450 | `R0003` has three callers and each target-bearing one passes the MAGIC-449 prelude, Prismatic Spray's list entries included; only the ten area ids, Control Spirit and Teleport read the adjusted point. | High / Medium | ✔ promoted (branch candidate) | [EXP-0648](../experiments/EXP-0648-rom1-body-aim/) |
| MAGIC-451 | Only the 15 shipped Units rows with tokenSize 2 (11) or 3 (4), EN and RU equal, give MAGIC-449 a size above 1; Humans, heroes and structures give 1, and a loaded actor takes its saved byte (62 rows without a value read as 1, Medium). | High / Medium | ✔ promoted (branch candidate) | [EXP-0648](../experiments/EXP-0648-rom1-body-aim/) |

### MAGIC-449

For a non-null target `R0003` builds a 12-byte Position record at `ebp-0x20` in `L17691..L17692`. Sources are the listing of `L13150..L17693` (EXP-0441 `evidence/disasm-rider-position-L13150.txt`, the same bytes in EXP-0595 `run1/release-application.txt`), `R0862` and `R0863` whole (EXP-0595 `run2/position-centres.txt`), `L06144` (EXP-0441 `evidence/disasm-position-centre-L06144.txt`; EXP-0509 `evidence/q4-listings.txt` adds its `RET 8` at `L17694`), and `R1010`, `L05872`, `R0165`, `R0166` (EXP-0441 `evidence/disasm-position-copy-R1010.txt`).

- Copy. `R0287` builds the record. `R1010` copies the Position record that the pointer at `target+0x10` designates (`L17695` loads it with `mov ecx, [eax+0x10]`) into a temporary and `L05872` copies the temporary into the record. Both copy bytes `+0`, `+1`, `+4`, `+5`, the word `+2` and the dword `+8`; bytes `+6` and `+7` are not written (`MAGIC-289` states the same).
- Size n. `L06145` calls `[vt+0x1c]` on the target, `L17696` masks the result with `0xff`, and `L17697..L09266` compare it with 1 and jump over the adjustment when it is at most 1. The masked value is never negative, so n of 0 or 1 leaves the record equal to the copy of the record that the pointer at `target+0x10` designates, and n of 2 to 255 runs the adjustment.
- Word. P is cell*256 + fine per axis: `R0165` for x from bytes `+0` and `+4`, `R0166` for y from `+1` and `+5`. `R0862` (x) and `R0863` (y) return (P + ((n-1) << 7)) mod 65536, re-reading n through `vt+0x1c` (`AI-444`, `MOVE-087`). The caller masks each result with `0xffff` and subtracts 1 (`L09267..L17698`; y first, then x).
- Store. `L06144(record, x word, y word)` writes cell x = high byte of the x word at `+0`, cell y at `+1`, fine x = low byte at `+4`, fine y at `+5`, and the word `+2` = cell y*256 + cell x. The dword `+8` keeps the copy's value. A centre of 0 gives the word `0xffff`; a cell sum past 255 wraps per axis (`evidence/generated/points.tsv`).
- At rest. A unit at rest has fine 128 on both axes (`MOVE-087`). The table gives the result per axis for that fine and agrees with `MAGIC-289`'s sizes 1 to 4:

| n | cell offset from the anchor cell | fine |
|---|---|---|
| 0, 1 | 0 | 128 |
| 2 | 0 | 255 |
| 3 | +1 | 127 |
| 4 | +1 | 255 |
| 5 | +2 | 127 |
| 6 | +2 | 255 |
| 255 | +127 | 127 |

For a general fine f the word is P + (n-1)*128 - 1 with the unit's own fine. The point is the centre of the n by n block minus one fine unit only for a unit at rest.

**Confidence.** High for the copy, the compare, the arithmetic and the stores: named instructions in committed listings of one image, and the sum is the one `AI-444` and `MOVE-087` read at High. Medium that the receiver of `vt+0x1c` is one of the 20 vtables `AI-557` read, whose grade is High / Medium with 220 anchor positions unread. Medium that every writer of a resting position stores fine 128 (`MOVE-087`: 13 writer bodies unread). No original run observed the point.

**Unknown.** The point the original passes for a size-2 or size-3 target in play, and a release position against `target+0x10`. Settle with the original as in `MAGIC-428`: a computer-owned Dragon against an Ogre at rest and against a moving one; record `target+0x10` and each Fire Ball release position.

**Amends.** `MAGIC-245`: its footprint-centre wording holds for a unit at rest only; a unit with another fine value gets P + (n-1)*128 - 1 with its own fine; the word wraps mod 65536 per axis; a size of 0 is not adjusted. The point goes to the application, which hands it to the AreaEffect of an area spell (`MAGIC-450`); it is not a transport destination (`MAGIC-293`).

### MAGIC-450

Callers, read as three instruments over `rom.exe`: the byte scan of EXP-0648 pass 1 (`E8` and `E9` rel32 in `.text`, aligned dwords of every section; `evidence/pass1/callers-en.tsv`), the unaligned `imm32` scan of `.text` for seven entry addresses (pass 4, no hit; `evidence/pass4`), and the Ghidra reference enumeration of EXP-0243 (`evidence/refs.txt`, `callto`). The three agree:

- `R0002` is called by `L00007` (actor tick, action `0xd`, target `actor+0x5c`; `MAGIC-403`) and `L03045` (the rider of `R0246`, which passes its own target argument; EXP-0441 `disasm-rider-R0246.txt`).
- `R0003` is called by `L03044` (inside `R0002`, skipped for id 14 at `L06167..L17699`), `L00008` (action `0xe`, null target and cell bytes `actor+0x60`, `actor+0x61`: no adjustment) and `L03043`.
- `L03043` is the loop of `R0269`, read whole in EXP-0559 `run1/listings/w-R0269-R0002.txt`. It calls `R0003(spell, caster, entry, 0, 0)` for each entry of the list that `R0109` fills (primary first, then the ranked secondaries; `MAGIC-SPRAY-134`). Between them `L03026` calls `R0619`, which reads the list (the word at `+4` of each entry) and the caster and stores nothing into the list (EXP-0243 `listings.txt`, 84 instructions; its callees `R1369`, `L08089`, `R0069`, `R0646` are unread). `R0269` has one caller, `L03027` in `R0268` (the id-14 arm, `MAGIC-241`), which the actor tick calls at `L01994` and `L01995`.
- So every Prismatic Spray list entry passes the `MAGIC-449` prelude with its own size, and the application of id 14 is reached from the admission, not from the release.

Consumers of the adjusted record, from the listing of `R0003` (EXP-0595 `run1/release-application.txt`, jump tables in `run2/application-tables.tsv`; `evidence/generated/arm-map.tsv` lists every operand). Over `R0003..L16488` the record `ebp-0x20` appears in 9 operands: 4 build it, and 5 read it:

- `L05853`, `L17700`: the Teleport arm (id 26) takes cell x (`R0299`) and cell y (`R0300`) from it for `R1055`, called with the caster.
- `L17701`: the Control Spirit arm (id 25) compares it with an object's `+0x10` (`R1146`).
- `L06148`: the AreaEffect constructor `R0652` receives it, in the branch of Distribution other than 1 (`L05102..L17702` test `getParam(row, 8)`).
- `L17703`: the packed cell word (`R0019`) goes to `R0089` with the caster and sets AreaEffect byte `+0x4a`, in the same branch.

The target pointer `[ebp+0xc]` appears in 24 operands of the same range: 7 in the prelude (among them `L17704`, the argument of a caster `vt+0x68` call), 15 in arms, and 2 in the suffix. The arms are the Heal arm (id 6, `L17705..`), the Drain Life arm (id 11, `L03256..`), the arms of ids 24 and 28 (`L17706..`), id 20 (`L17707..`) and ids 23 and 27 (`L17708..`). The suffix `L14298` reads it at `L05217` and `L17709`, where Distribution 1 with a non-null target passes it to the PointEffect constructor `R1046`; with a null target `L05217` jumps to `L05218`, which calls `R0473` and `R1347` (not read here). A control-flow walk over the listing (the two indirect jumps are the tables at `L05081` and `L03242`, both read) finds that the arms of ids 0, 6, 11, 25 and 26 do not reach `L14298` and every other arm and the damage half do.

Distribution (Spells parameter 8, EN and RU equal; `evidence/generated/databin-spells-en.tsv`) is 1 on ids 1, 5, 6, 10, 11, 13, 14, 15, 16, 18, 20, 22, 23, 24, 25, 26, 27, 28, 3 on ids 2, 7, 8, 12, 17, 4 on ids 3 and 19, and 5 on ids 4, 9, 21. Hence the adjusted point reaches an AreaEffect for ids 2, 3, 4, 7, 8, 9, 12, 17, 19 and 21 (Fire Ball, Wall of Fire, Fire Sacrifice, Freezing Cloud, Poison Cloud, Acid Stream, Light, Darkness, Wall of Earth, Meteor Storm), and Teleport and Control Spirit read it in their arms. For the other 16 ids (1, 5, 6, 10, 11, 13, 14, 15, 16, 18, 20, 22, 23, 24, 27, 28; among them Fire Arrow, Lightning and Prismatic Spray) the record is built and not read; they act through the target pointer.

**Confidence.** High for the instructions, tables and the Distribution column, each read in a committed listing or table. The split of ids between the damage half and the arms is `MAGIC-ARM-014`'s (High); every route of every id ends the same way here, in an arm that reads the point or the target, or in the suffix, whose branch is `MAGIC-SHAPE-008`'s column 8 read in this card. Medium for completeness of the caller census: three instruments agree, and a call through an address computed at run time is outside all three. Medium for the control-flow walk, which follows jumps inside the listed range and treats calls as returning. Medium for `R0619`'s callees and for whether the primary and the secondaries of `R0109` can be anything but actors.

**Unknown.** What the PointEffect (`R1046`, `R0266`) does with the target position for Distribution 1 ids, so where Fire Arrow, Lightning and each Prismatic Spray entry land; the body of the AreaEffect and SpellTransport beyond `MAGIC-289`'s constructor read. A saved Teleport or Control Spirit cast with a multi-cell unit target (`MAGIC-245`).

**Amends.** `MAGIC-428`: the aim of id 14 is the per-entry application above, reached from the admission; the adjusted point is not read for id 14 (Distribution 1). Static reading of the listings, Medium: `R0619`'s callees are unread and `MAGIC-241` grades the admission path Medium.

### MAGIC-451

Tables come from the Units and Humans collections of `data/data.bin` in `world.res` of both roots (`evidence/generated/databin-token-en.tsv`, `-ru.tsv`; the two tables equal apart from their hash header lines). The columns are named by the file's own titles: Units parameter 31 `tokenSize`, Humans parameter 21 `TokenSize`. `AI-699` and `AI-722` state the same census and the loaded, summoned and hero sides at High / Medium; this card ties the table to `MAGIC-449`. The committed tables list by row the 15 rows above size 1 and give the histogram of the others; the 41 rows of size 1, the 62 rows with no value and the 5 Humans rows with no value are counted, not listed.

- Units, 118 rows (collection count 119, entry 0 skipped): tokenSize 1 on 41 rows, 2 on 11 rows, 3 on 4 rows, and no value in the row on 62 rows. Rows with 2: Catapult (row 26), Ballista (27), Ogre and Ogre.2 to .4 (80 to 83), Troll and Troll.2 to .4 (84 to 87), Daemon (116). Rows with 3: Dragon and Dragon.2 to .4 (112 to 115). The suffixed rows are the difficulty variants of `TERR-MOVE-057`.
- Humans, 215 rows: -1 on 190, 1 on 20, no value on 5; none above 1. The streamer skips the store for -1 and the constructor's 1 stays (`TERR-MOVE-057`, `AI-699`).
- `vt+0x1c` returns `[this+0x49]` for the three actor vtables `L00001`, `L00002`, `L00003` and 1 for 17 other vtables, among them the slots `L16486` of Building and `L16487` of Shop (`AI-557`; EXP-0648 pass 1, `evidence/pass1/vtable-slot1c-en.tsv`). A building or shop target takes the size-1 branch of `MAGIC-449`: its point is the anchor cell's centre (`MOVE-184`).
- A summoned creature takes its Units row's value and a hero 1; a loaded actor takes the saved byte, which holds the class value in the install saves (2 on the 5 Ogre records, 1 elsewhere; `AI-722`).
- So the adjusted branch of `MAGIC-449` is reached by targets built from the 15 Units rows above. Every other Units row, a Human, a hero, a building and a shop keep the position as is.

**Confidence.** High for the 15 rows and the histograms (the file's own bytes, equal on both roots, the walk consuming the whole payload); the rows outside the 15 are not listed in the evidence, and their grade is Medium. Medium for the 62 Units rows with no value: the walk shows a shorter parameter list, and the streamer's treatment of a missing slot is not read, so their size is taken as the constructor's default. Medium for "only these": other writers of `+0x49` and the 220 vtables of `AI-557` are not enumerated, and a loaded actor's byte is read only in the install saves. Medium for the structure clause (`MOVE-184`).

**Unknown.** Whether a spell can target a structure, and the byte of a loaded actor outside the install saves. A decode of `+0x49` in a save holding such a unit and a read of the streamer for a short parameter list settle them.

## Element resistance arms, effect owner and elemental admission

Evidence is a static read of committed listings of `rom.exe` (one image, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`, identical on the EN and RU installs) and the Units titles of `data/data.bin` in both `world.res` files; no process was run. Listings are under `experiments/EXP-0649-rom1-magic-five/evidence/nav/`. In `R0265` `this` is the target, `[ebp+8]` the attack record A and `[ebp+0xc]` the attacker.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-453 | Jump table `L04134` of `R0265` leads attack kind 1..5 to arms `L17776`, `L17777`, `L17778`, `L17779`, `L17780`, reading target words `+0xc4`, `+0xc6`, `+0xc8`, `+0xca`, `+0xcc` (Fire, Water, Air, Earth, Astral). | High / Medium | ✔ promoted (branch candidate) | [EXP-0649](../experiments/EXP-0649-rom1-magic-five/) |
| MAGIC-454 | A timed effect's owner is the raw pointer at `effect+0x44`; `R1050` finds an effect by `+0x0c` alone, and effect 8 clears an owner whose health word is below zero (`R1561`) and still damages, without credit. | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-0649](../experiments/EXP-0649-rom1-magic-five/) |
| MAGIC-455 | In `R0265` the elemental component runs only when toHit + roll(200) - 100 exceeds target `+0xbe` or the physical pair is zero; the auto-hit bit and a roll of 90 or more do not admit it. | High | ✔ promoted (branch candidate) | [EXP-0649](../experiments/EXP-0649-rom1-magic-five/) |

### MAGIC-453

`R0265` builds the elemental value from A+0x13 and A+0x14 (`L17781..L17782`) and dispatches on the kind byte A+0x15 at `L17783..L17784`: the index is A+0x15 - 1, an unsigned compare with 4 sends larger values to `L04135` (`L17785`, `L17786`), and `jmp [index*4 + L04134]` (`L17784`). The five table dwords are `L17776`, `L17777`, `L17778`, `L17779`, `L17780` (`evidence/nav/p1/r0265tab.txt`). Each arm loads one signed word of the target, skips on zero, otherwise computes `ftol(v*(100-p)/100 + 0.75)` through `R0279` (constants at `L02972` and `L05087`), replaces a negative result by 0 and jumps to `L04151`, where a positive result joins the sum (`evidence/nav/p1/r0265a.txt`, `r0265b.txt`).

| kind A+0x15 | table dword | arm | word read |
|---|---|---|---|
| 1 | `L04134` | `L17776` | target `+0xc4` (`L04149`) |
| 2 | `L17787` | `L17777` | target `+0xc6` (`L17788`) |
| 3 | `L17789` | `L17778` | target `+0xc8` (`L17790`) |
| 4 | `L17791` | `L17779` | target `+0xca` (`L17792`) |
| 5 | `L17793` | `L17780` | target `+0xcc` (`L17794`) |

- The arms lie in memory in the order kind 1, 4, 3, 2, 5 (`L17776`, `L17779`, `L17778`, `L17777`, `L17780`). `HERO-DMG2-029` and `UNIT-COMBAT-006` read them by address and so gave kind 2 the word `+0xca` and kind 4 the word `+0xc6`. The table index decides, and `MAGIC-RESIST-006` and `MAGIC-301` have the right words.
- Kind 0 and kinds above 5 take `L04135`, which prints the error string at `L17795` through `R0473` and `R1347` and applies no reduction; the unreduced elemental value (A+0x13 plus the draw) still joins the sum at `L04151` when positive.
- The second damage component, A+0x11 and A+0x12, reads `+0xc6` at `L04148` and `L17796`, whatever the attack kind (as `HERO-DMG2-029` says).
- Names. `R0180` stores five u16 reads into actor `+0xc2 + 2i`, i = 1..5 (`L17797..L17798`, `evidence/nav/p2/unitload.txt`), after 19 earlier reads (slots 0..18: nine u16, two u8, three u32, three u16 and two u8 helper calls, counted from the listing). Slot s is Units title s+1 (`UNIT-STREAM-001`), so `+0xc4`, `+0xc6`, `+0xc8`, `+0xca`, `+0xcc` hold titles 20..24: `prot Fire`, `prot Water`, `prot Air`, `prot Earth`, `prot Astral` (`evidence/nav/g1/titles-en.tsv` and `titles-ru.tsv`, 57 Units titles in each root, titles equal).
- The Human derive stores Spirit divided by two into all five words (`L03963..L17799`, `evidence/nav/p4/derivehuman.txt`; `HERO-RESIST-012`).
- Kind written by a spell: school i becomes kind i (`MAGIC-DMG-005`); kind written by an item effect: keys 44..48 write 1..5 (`ITEM-253`).

**Confidence.** High for the table dwords, the five arms, the word each reads and the arithmetic: the listings decode them whole and the comparison with the table index is by address. Medium for the element names: the read count and the title offset rest on `UNIT-STREAM-001` (High / Medium, contested) and on counting helper calls in the listing, not on a decoded row of a unit.

**Amends.** `HERO-DMG2-029` and `UNIT-COMBAT-006`: kind 2 reads `+0xc6` and kind 4 reads `+0xca`, not the reverse. `MAGIC-RESIST-006` and `MAGIC-301` stand.

### MAGIC-454

- Lookup. `R1050` (`evidence/nav/p2/lk R1050.txt`) walks the list at actor `+0x20` and returns the first effect whose byte `+0x0c` equals the argument (`L17800..L17801`); it reads no other field. Its callers are the two sites in `R0265`, `L17802` (id 0x17) and `L17803` (id 0x1b) (`evidence/nav/p2/c4f4c47.txt`, rel32 and dword scan, no dword reference). After a hit `R0265` reads only the signed word `+0x40` (`L17804`, `L17805`). `R0265` reads only the signed word `+0x40` of the effect it finds.
- Owner field. `Effect_DirectDamage` `R0564` passes `effect+0x44` as the attacker argument of the target's `vt+0x4c` (`L17806..L05510`; `vt+0x4c` is `R0265`, `AI-546`), subtracts the result from target `+0x94`, and when the result is positive and both `effect+0x44` and the byte `effect+0x0c` are nonzero calls the owner's `vt+0x64` with target, damage and the byte (`L17807..L17808`). A zero `+0x44` skips the call and the damage still lands. The body tests no owner health.
- Effect with `+0x0c` equal to 8 (`R0565`, `L17809..L17810`). Damage is the negated signed word `+0x40`, scaled by target `+0xc6` when that word is nonzero (`L17811..L17812`), subtracted from target `+0x94` (`L17813..L16826`). If `effect+0x44` is nonzero, `R1561` (`evidence/nav/p2/own R1561.txt`) returns 1 when the signed word `owner+0x94` is below zero: then `effect+0x44` is set to 0 and no credit call is made (`L16323..L17814`); otherwise the owner's `vt+0x64` is called with target, damage and 8 (`L17815..L05847`). The notify call `R0561` follows in both (`L02978..L02979`).
- The pointer is raw: no id, no registry lookup and no reference count appear in these bodies. `R0003` stores the caster there (`MAGIC-DMG-005`).

**Confidence.** High for the three bodies read whole. Medium for the census of `R1050`: two rel32 sites and no dword reference; a call through a register or a computed target is outside the scans. Medium that the effect 8 body and `R0564` are the only readers of `+0x44` that act on the owner (other effect ids were not read for this field). Unknown for the writers of `+0x44` on ids other than the one `MAGIC-DMG-005` names, and for what happens when the owner object is freed or its memory reused while the effect lives: no read here tests object lifetime, and the health test reads the word at `owner+0x94` of whatever the pointer holds.

**Unknown.** Run of the original, no edit: poison a unit with Poison Cloud (effect 8) and kill the caster with other means; keep the poisoned unit alive for ten ticks and record whether the poisoned unit keeps losing health, whether the caster's experience changes, and whether the game stays up after the caster's body is removed. Compare with a run where the caster stays alive.

**Amended.** `SAV-1787`: a caster that dies stays allocated on the dead list, so an owner pointer held by another unit's effect names an object that is still allocated; the owner is stored as 0 for a caster whose `+0x3c` is 0. A deletion of a hired unit clears no such pointer in the bodies read (Medium).

### MAGIC-455

`R0265` rolls the hit once: toHit is the signed word A+0 plus `rand(0xc8) - 0x64` (`L17816..L17817`) and the target defence is the signed word `+0xbe` (`L17818`). The physical component takes damage when toHit + roll exceeds the defence (`L04064`, `L17819`), or when the attacker's `+0x4c & 0x10` bit is set (`L04159..L04160`, a nonnull attacker), or when the roll is 90 or more (`L04066`). The elemental component (A+0x13, A+0x14; `L17820..L17821`) is skipped when `A+0x13 + A+0x14` is not above zero; otherwise it is entered only through `L17822..L17781`: toHit + roll above the defence (`jg L17781`), or the flag at `[ebp-0xc]`, which `L05085..L17823` set to 1 when `A+0xe + A+0xf` is zero. The auto-hit bit and the roll of 90 are checked only on the physical side and do not reach this test. With a null attacker the auto-hit test is absent as well (`L17736`).

**Confidence.** High: the compare, the flag and both exits are named instructions in `evidence/nav/p1/r0265a.txt`.

**Amends.** `MAGIC-RESIST-006` says the elemental component is admitted when "the physical swing landed". A swing that lands through the auto-hit bit or a roll of 90 or more does not admit it unless the compare above also passes or the physical pair is zero. `MAGIC-301` words the same gate as "the hit succeeds or the physical pair is zero"; read as the compare alone it agrees with this claim, and `MAGIC-301` stands.

## Light and Darkness sight

Evidence is a static read of committed listings of `rom.exe` (one image on both lawful installs, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` on EN and RU) and of ROM1 claims; no process was run. `EXP-0642` was allocated `MAGIC-441`..`MAGIC-448`. `p` is the cast power; one cell is 256 units of `actor+0xa4`.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-441 | A Light or Darkness cast builds one cloud AreaEffect of radius 4 and counter 320+trunc(16p/10) holding an Effect of id 12 or 17 with word +0x40 = p/30+1 or -1-p/30 and counter +0x42 = 16. | High / Medium | ✔ promoted (branch candidate) | [EXP-0642](../experiments/EXP-0642-rom1-light-sight/) |
| MAGIC-442 | Each cloud pulse lands the Effect on every actor in ground slot +4 of a covered cell; no side, owner or caster test is on the path, so the caster and its allies standing there are landed on; air actors and structures are not reached. | High / Medium | ✔ promoted (branch candidate) | [EXP-0642](../experiments/EXP-0642-rom1-light-sight/) |
| MAGIC-443 | Light's apply lowers a plain Unit's sight word +0xa4 by p/30+1 cells; Darkness's lowers a Humanoid's or Human's +0xe4 and +0xa4 by 1+p/30 cells; both set state bit 0x2000 and neither applies the scanRange kind. | High / Medium | ✔ promoted (branch candidate) | [EXP-0642](../experiments/EXP-0642-rom1-light-sight/) |
| MAGIC-444 | Sight is read by the state sender L16270 and seven +0xa5 byte reads, the AI stamp seed among them; Effect +0x40 by apply, remove, attach refresh and two copy constructors; no wider census was run. | High / Medium | ✔ promoted (branch candidate) | [EXP-0642](../experiments/EXP-0642-rom1-light-sight/) |
| MAGIC-445 | Both set actor+0x144 bit 12 or 17 and refresh instead of stacking; only Darkness records the caster for kill credit and calls the struck hook; expiry runs the remove, which restores sight. | High / Medium | ✔ promoted (branch candidate) | [EXP-0642](../experiments/EXP-0642-rom1-light-sight/) |
| MAGIC-446 | At book power Light takes 1..4 cells off a plain Unit's sight, owner fog and AI stamp; Darkness as many off a Humanoid's or Human's, credits and hooks a reached ground actor under MAGIC-445's conditions; air actors, structures keep theirs. | High / Medium / Unknown | ✔ promoted (branch candidate) | [EXP-0642](../experiments/EXP-0642-rom1-light-sight/) |

### MAGIC-441

- Light's arm `L05462` and Darkness's `L05463` in the cast body `R0003` each allocate `0x48` bytes and call the template constructor `R1047(row+0x1c)`, base Effect vtable `L02981`. They store the spell id in `+0x0c` (`L17540`, `L17541`), the word `+0x40` (Light `p/30 + 1` at `L05464`..`L05465`, Darkness `-1 - p/30` at `L05466`..`L05467`) and `+0x0e = 2*id + 8` (`L17542`, `L17543`). The two expressions are `MAGIC-LIGHTDARK-044`'s (High). The meaning of `+0x0e` is not read here.
- The template parses the rows' Effects strings `scanRange=+2:duration 1` and `scanRange=-2:duration 1`: duration mode and counter `+0x42 = 16` at every admitted power (`MAGIC-398`, High / Medium). Whether the `scanRange` kind is applied is decided by the apply arms (this topic's sight claim).
- The AreaEffect part of the same body allocates `0x50` bytes and calls the cloud constructor `R0652(inner, &point, radius)` at `L03047` with the row's radius byte, 4 for both spells on both roots (`MAGIC-LIGHTDARK-044`). It stores `+0x3c` = the caster, or 0 when `R0416(caster)` returns nonzero (`L17544`..`L08776`); `+0x0c` = id (`L16449`); `inner+0x44 = area+0x3c` (`L05415`); `+0x0e = 2*id + 9` (`L03051`); `+0x4c` = Area Effect Duration `20 << 4` = 320 (`L05101`), then `+= (p << 4)/10` with `+0x08 = 1` (`L05105`..`L05399`); `+0x4a = (R0089(...) & 0xff) >> 5` (`L05428`).
- `p` is the cast power: the clamped `skill + Mind - 30` (0..100) when caster `+0x68` is zero, otherwise an unclamped signed `i16` (`MAGIC-303`, High / Medium). On the clamped path `p/30 + 1` is 1 for p 0..29, 2 for 30..59, 3 for 60..89 and 4 for 90..100.
- The cloud pulses when its decremented counter is a multiple of 16, zero included (`MAGIC-304`, High / Medium): `ceil(V/16)` pulse entries for `V = 320 + trunc(16p/10)` (`MAGIC-AREAPULSE-037` as partially retracted, High).

**Confidence.** High for the arm and builder stores: each is a named instruction in the EXP-0172 listings `listing-spell-arms-12-17-19.txt` and `listing-area-builder.txt`. Those listings record no image hash; they are reused at `MAGIC-LIGHTDARK-044`'s High, and EN and RU `rom.exe` are one image (SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`, `evidence/generated/rom-hashes.tsv`). Medium for the caster-zero condition and `+0x4a`, which rest on the unread helpers `R0416` and `R0089`, and for the counter values at `MAGIC-398`'s and `MAGIC-303`'s Medium clauses.

**Unknown.** Cast sources other than the player book and the Dragon and Daemon books (items, traps, scripts) and the power each passes.

### MAGIC-442

- The cloud tick `R0629` walks dx, then dy, over `-r..r`; for each cell whose spell-layer query is nonzero it reads the cell's occupant slot `+4` and calls `R0267(area, unit)`, with no set of visited targets (`MAGIC-CLOUDVISIT-156`, High). Slot `+4` holds the ground actors (movement domains 1 and 2); air actors sit in `+8` and structures in `+0xc` (`TERR-CELLREC-146`, High / Medium), so neither is reached.
- `R0267` (EXP-0383 `areaeffect-tick-attribution-R0267-body.txt`) exits for a null unit (`L05410`) and for area id `0x13` (`L05411`), takes its own branch for id 2, and otherwise calls `[area+0x44]->vt+0x3c(unit)` (`L05412`..`L05413`), the attach `R0612` (`MAGIC-AREAAPPLY-038`, partially retracted, its dispatch clause High / Medium).
- The attach (EXP-0594 `attachment.txt`) clears `actor+0x150` (`L17545`), admits the duration mode through `R0674`, passes the Bless/Curse loop that ids 12 and 17 do not match (`L05201`..`L05202`) and lands the Effect; its stores are this topic's other-changes claim.
- No routine on the tick path reads the diplomacy table (`MAGIC-AREATARGET-043`, High), and neither `R0629` nor `R0267` compares the occupant with the caster `area+0x3c`, so the caster and its allies standing in a covered cell are landed on.
- The only test on the unit before the sight store is in the Effect's apply `R0565` (EXP-0538 `evidence/n1/effect-apply-inverse.txt`): `target->vt+0x30()` at `L16324` for Light and `L16325` for Darkness. That slot is the humanoid predicate: `R0182` (`XOR EAX,EAX`, returns 0) in the plain Unit table `L00001`, `R0183` (returns 1) in the Humanoid table `L00002` and the Human table `L00003` (`SAV-ACTORBIND-544`, High; EXP-0287 `evidence/instructions.tsv`).

**Confidence.** High for every test in the bodies read whole (`R0267`, `R0612`, `R0565`) and for the class predicates. Medium that air actors and structures are never reached: the slot rule is reused at `TERR-CELLREC-146`'s High / Medium, and no other route that could land an area Effect was searched.

**Unknown.** Whether an actor whose token covers more than one cell is landed on once per covered cell in one pulse; the same-id refresh makes extra landings leave sight unchanged.

### MAGIC-443

- The apply `R0565` (Effect `vt+0x40`; EXP-0538 `evidence/n1/effect-apply-inverse.txt`, range `R0565`..`R0843`) reads the id byte `+0x0c` and compares it with 8 (`L02966`), 12 (`L02967`) and 17 (`L02968`); any other id calls `vt+0x48(target, 1)` at `L16326`, the kind dispatcher.
- Id 12: when `target->vt+0x30()` returns 0, `target+0xa4 = u16(target+0xa4 - (movsx(+0x40) << 8))` (`L17546`..`L17547`) and `target+0x150 |= 0x2000` (`L17548`). When it returns nonzero nothing is written.
- Id 17: when it returns nonzero, `target+0xe4 += movsx(+0x40) << 8` (`L17549`..`L17550`), `target+0xa4 += movsx(+0x40) << 8` (`L17551`..`L17552`) and `target+0x150 |= 0x2000` (`L17553`). With `+0x40 = -1 - p/30` both words fall. When it returns 0 nothing is written.
- The remove `R1004` (`vt+0x44`) re-tests `vt+0x30` and mirrors both arms: id 12 adds the amount back to `+0xa4` (`L17554`..`L17555`, bit at `L17556`); id 17 subtracts it from `+0xe4` and `+0xa4` (`L17557`..`L17558`, bit at `L17559`).
- Neither id reaches `vt+0x48`, so the `scanRange=+2` and `scanRange=-2` kind of the Effects strings is not applied to Light or Darkness.
- Bit `0x2000` is the state bit whose message carries `actor+0xa4` (the sender's read at `L16270`) to the owner's client, and to every client when `vt+0x30` is nonzero and `+0x0e` lies in 0x21..0x3f; the client stores it at `drawable+0x102` (`L16269`) (`TERR-FOG-275`, High / Medium / Unknown). The attach sends `actor+0x150` at `L03264` after the apply.
- The client fog seeds from the signed word `+0x102` and the server sight stamp from the byte `+0xa5` (`AI-SIGHT-094`, High / Medium); a body whose `+0x102` is 0 stamps no fog (`L10542`, `TERR-TILE-079`, amended and superseded, its guard clause High). A change of whole cells lowers both seeds by the same number of cells.
- The drawn light is the cell mask, bits `0x1000` and `0x20000`, which set the terrain brightness and the unit draw level (`MAGIC-LIGHTDRAW-055`, High; `MAGIC-UNITLIGHT-057`, partially retracted, its mask clause High); no read of the Effect's `+0x40` is on that path.

**Amends.** `MAGIC-LIGHTDARK-044`: on the units they reach the two spells are not one effect of opposite sign; the inner Effect writes sight, downward for both, on disjoint actor classes. `AI-SIGHT-092`: four more `actor+0xa4` writers, `L17547`, `L17552`, `L17555` and `L17558`; its count of six and the completeness of its displacement-form enumeration are partially retracted. `actor+0xa4` has at least twelve writers: the six `AI-SIGHT-092` names, the four Light and Darkness apply and remove stores (`MAGIC-443`), `L17538` in `R0840` (`HERO-MOD-016`) and `L17539` in `R0843`.

**Confidence.** High for the arms, the remove and the class predicates: named instructions in listings whose inputs carry the image's SHA256 (EXP-0538 `evidence/provenance.json`, EXP-0287 `evidence/inputs.tsv`). The fog route carries `TERR-FOG-275`'s High / Medium / Unknown and the seeds `AI-SIGHT-094`'s High / Medium. Medium that a reached unit's fog shrinks on its owner's screen on the tick of the apply: the send at `L03264` was not followed into the message builder.

**Unknown.** What a wrapped word does when the magnitude exceeds the unit's sight, possible off the clamped power path or when other reductions are in force: the server byte would read 252 cells or more and the client seed would be negative.

### MAGIC-444

- Effect `+0x40`: read by the apply `R0565` (`L17560`, `L17561`, `L17562`) and the remove `R1004` (`L17563`, `L17564`, `L17565`) (EXP-0538 `evidence/n1/effect-apply-inverse.txt`); copied by the attach's same-id refresh (`L17566`) and as a dword with `+0x42` by the two copy constructors (`L17567`..`L17568`, `L17569`..`L16461`) (EXP-0594 `generated/attachment.txt`, `generated/construct-copy.txt`). The population is those Effect-class bodies; `+0x40` is a common displacement and no image-wide search was run.
- `actor+0xa5`, the whole-cell sight byte: a Ghidra `EnumRefs` displacement census (EXP-0187 `evidence/width-refs.txt`) lists 10 references, the writers `L00260` and `L00261`, a stack-frame address at `L00262`, and seven byte reads: `L00268` (`R0138`), `L00270` (`R0139`), `L00267` (`R0137`, a compare), `L04077` (`R0140`), `L04078` (`R0141`), `L00263` (`R0134`, the sight-stamp seed, `AI-SIGHT-094`) and `L04079` (`R0142`). The stamp read zero-extends (`XOR ECX,ECX` at `L17570`). The roles of the other six readers are not read here.
- `actor+0xa4` as a word: the state sender's read at `L16270` (`TERR-FOG-275`) and the apply and remove arms. No census of word reads was run.
- `actor+0xe4`: `R0280` rewrites `+0xa4` from Mind and Reaction (`HERO-SIGHT-007`, `L00919`, High) and then adds `+0xe4` into it through `R0840` (`HERO-MOD-016`, `L17538`, High).
- The acquisition rule `R0022` draws its candidates from the stamp `R0114` and discards a pick past reach (`AI-ACQUIRE-002`, High / Medium), so the stamp read is the acquisition input.

**Confidence.** High for each named read, an instruction in a committed listing. Medium for completeness: the `+0xa5` census covers the displacement form only, not an address carried in a register or a field or a wholesale copy of the actor (the blind spot `AI-SIGHT-092` names), and no census of `+0xa4` word reads, `+0xe4` reads or Effect `+0x40` reads was run.

**Unknown.** Readers reached through a computed address, and what the five `+0xa5` readers other than the stamp and `L00267` compute.

### MAGIC-445

- The attach `R0612` (EXP-0594 `generated/attachment.txt`) sets `actor+0x144 |= 1 << id` (`L05199`..`L05675`) and calls `R0627` (body not read). It searches the actor's list for the same id (`L17571`..`L17572`). A present non-continuous copy is removed (`L05205`), given the new `+0x40` (`L16467`) and `+0x42` (`L16468`) and applied again (`L05206`), so a second cloud or pulse replaces the magnitude and the counter instead of adding to them. With none present a copy is constructed (`L16460`), applied (`L05844`) and appended to `actor+0x20` (`L05845`). It then sends `actor+0x150` (`R0059` at `L03264`). The no-stack rule agrees with `MAGIC-400` (High / Medium / Unknown).
- After the attach `R0267` returns for Light at `L05468`. For Darkness, as for every area id other than `0xc` and `0x13`, when the unit's `vt+0x20` (movement domain) is above 0 and the caster `area+0x3c` is nonzero: `unit+0x40 = 0` if `R0416(caster)` (not read) returns nonzero; otherwise, with caster `+0x14` nonzero, `unit+0x40 = caster` (`L05469`) and `unit+0x48 = inner+0x0c` (`L05470`), the kill-credit pair (`MAGIC-LIGHTDARK-044`, High), else `unit+0x40 = 0`. When caster and unit `+0x14` are both nonzero it calls `[L00004]->R0226(caster, unit)` at `L00877`, the struck hook, which sets a turn flag, a remembered cell and a diplomacy flip and writes no pursuit (`AI-706`, Medium; `AI-707`, High / Medium). The tail does not test the class, so Darkness credits and hooks a plain Unit whose sight it leaves alone.
- Expiry: the timer `R0673` decrements `+0x42` once per actor call; at zero it calls the remove for a non-continuous Effect, clears the id bit and marks the copy retired (`MAGIC-304`, High / Medium). The remove restores the sight words (this topic's sight claim). Under `MAGIC-400`'s single-target model a copy expires before the next pulse and is copied again, and the last copy retires 14 ticks after the cloud's teardown (Medium).
- Derive: the plain Unit derive (`vt+0x50` = `R0836`, EXP-0347 `evidence/game-instructions.tsv`) writes `+0xa0` and not `+0xa4`, so nothing in it undoes Light's change. `R0280` rewrites `+0xa4` from Mind and Reaction (`HERO-SIGHT-007`, `L00919`, High) and then adds `+0xe4` into it through `R0840` (`HERO-MOD-016`, `L17538`, High), so Darkness's share in `+0xe4` keeps the reduction across a derive.
- The remove writes neither `unit+0x40` nor `unit+0x48`; the kill-credit pair outlives the Effect.

**Amended.** `AI-829`: the tail has no comparison of caster and unit; whether the loops pass the caster into its own cloud is Medium, and then the hook receives the same actor twice.

**Confidence.** High for the stores in the attach, the `R0267` tail and the remove, each read whole in a committed listing. Medium for the per-pulse schedule (`MAGIC-400`'s Medium model), for the hook's effects (`AI-707`'s grade) and for the routes through the unread helpers `R0416` and `R0627`.

**Unknown.** Whether the bit `0x2000` the remove sets at expiry is sent before the next pulse lands, so whether the owner's fog widens for the tick between two pulses.

### MAGIC-446

`m` is `p/30 + 1` cells: 1 to 4 at book power 0..100 (`MAGIC-441`). Sight changes are `MAGIC-443`'s, reach `MAGIC-442`'s, other changes `MAGIC-445`'s.

| class (`vt+0x30`) | actors | Light | Darkness |
|---|---|---|---|
| plain Unit (0) | Units-table ground actors | `+0xa4` minus `m` cells: own sight, the owner's fog seed and the AI stamp; no kill credit, no hook | sight unchanged; kill credit and hook under `MAGIC-445`'s conditions |
| Humanoid, Human (1) | Humans-table actors and heroes | unchanged; no kill credit, no hook | `+0xe4` and `+0xa4` minus `m` cells; the owner's fog, and every client's copy when `+0x0e` is 0x21..0x3f; kill credit and hook under `MAGIC-445`'s conditions |
| air actor (slot `+8`) | flying units | not reached | not reached |
| structure (slot `+0xc`) | buildings | not reached | not reached |

- Shipped streamed sight is 4..12 cells on the Units rows and 4..7 on the Humans rows (`TERR-FOG-081`, superseded, its corpus clause Medium), and a hero's derived sight is at least 4 cells while Mind + Reaction is not negative: `R0280` rewrites `+0xa4` from Mind and Reaction (`HERO-SIGHT-007`, High) and then adds `+0xe4` into it through `R0840` (`HERO-MOD-016`, High). A reached unit whose sight is its shipped streamed value or the derive's base, with no other reduction in force, keeps sight 0 or more at book power (Medium: the 4-cell minimum is `TERR-FOG-081`'s corpus row and `HERO-SIGHT-007`'s base); whether other writers bring sight below `m` is Unknown. A body at sight 0 stamps no fog (`TERR-TILE-079`, amended and superseded, its guard clause High) and its AI stamp has radius 0.
- Acquisition draws on the stamp and is capped by reach (`AI-ACQUIRE-002`, High / Medium): a reached unit whose lowered sight is below its reach acquires only inside the lowered sight; the reach cap itself is unchanged.
- Darkness is in no player book (`MAGIC-303`); the Dragon face 4 and Daemon books hold it (`UNIT-167`, High). Light is a book spell.

**Confidence.** High for the sight-word writes, the kill-credit stores and the hook call in the plain-Unit and Humanoid/Human rows (`MAGIC-443`, `MAGIC-445`). The owner-fog and AI-stamp entries carry `TERR-FOG-275`'s High / Medium / Unknown and `AI-SIGHT-094`'s High / Medium. The air-actor and structure row carries `MAGIC-442`'s Medium. Medium for the actor column: that every Units-table actor carries the plain Unit table and every Humans-table actor a Humanoid or Human table is taken from the creation sequence and was not re-read; and Medium for the shipped minimum and the acquisition consequence, at their sources' grades. Unknown off the clamped power path or when other reductions are in force, where `m` can exceed the unit's sight and the word wraps.

**Unknown.** Settle with the original: in a mission, an own Units-table creature and an own hero stand in one Light cast at power 90 or more; per tick for 40 ticks record each one's revealed radius. Prediction from this claim, not a finding: the creature's radius falls by 4 cells and the hero's does not change.
## The attacker record a spell writes and the kill slot it selects

Evidence is a static read of `rom.exe` (one image, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` on both roots) in the windows of `experiments/EXP-0651-rom1-fidelity-batch4/evidence/nav/` and in committed listings of earlier experiments. No original run was made.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-473 | Spell damage stores its caster at victim `+0x40` and, for a mage caster, the damage kind (Sphere 1..5) at `+0x48`, via a slot the melee blow also calls; the kill award reads that byte as a Spells id, so kinds 1..5 pay the Fire slot. | High / Medium | ● active (amended) | [EXP-0651](../experiments/EXP-0651-rom1-fidelity-batch4/) |

### MAGIC-473

Listings `evidence/nav/p1/q3-resolver-stores-L16253.txt`, `q3-owner-test-R0416.txt`, `q3-mage-test-R0442.txt`, `q3-kill-award-R1054.txt`, `q3-spell-row-L16239.txt` and `evidence/nav/p2/q3-spell-lookup-L16441.txt`; EXP-0332 `evidence/direct-hp.txt`; EXP-0385 `evidence/reap-sweep-R0427-body.txt`; EXP-0535 `evidence/en-spells.tsv` and `evidence/ru-spells.tsv`.

- Delivery. DirectDamage `R0564` tests the target's `vt+0x2c` and calls its `vt+0x4c` with the combat block at payload `+0x48` and the source at payload `+0x44`. Block `+0x15` is payload `+0x5d`, the damage kind 1..5 that Sphere 1..5 selects; the source is conditional (`MAGIC-300`). The melee strike `R0246` calls the same victim slot `vt+0x4c` with the attacker as source and the attacker's block `+0xa6` (`L17892..L02047`).
- Stores. In the resolver tail `L16253..L00875`, when the source is non-null and its `+0x3c` is non-zero (`R0416` returns 0): with source `+0x14` (Player) set, victim `+0x40` = source, and victim `+0x48` = block `+0x15` when the source has `+0x4c` bit 4 (`R0442`), else 0; with source `+0x14` zero, victim `+0x40` = 0 and `+0x48` is not written. When both Players are set, `R0226(source, victim)` runs (`AI-641`). A null source, or a source with `+0x3c` zero, stores nothing, and the earlier attacker keeps the credit. Which body `vt+0x4c` reaches for each victim class was not read; the tail above is the one read.
- Kill. For a credited killer, the death processor `R0427` calls killer `vt+0x60(victim, (i8)victim+0x48)` (`HERO-XPKILL-203`). The human kill award `R1054` sets slot 0; when the byte is non-zero and the killer has `+0x4c` bit 4, the slot is parameter 2 (Sphere) of the Spells collection `L05046` at index byte: `L16239` calls `L16441`, which returns collection `+4` + 32 × byte. It pays `ftol(victim+0x1c × 0.5)` through `vt+0x5c(amount, victim, slot)`.
- Rows. Spells ids 1..5 are Fire Arrow, Fire Ball, Wall of Fire, Fire Sacrifice and Protection from Fire, each Sphere 1 in EN and in RU. A mage's spell kill with damage kind k therefore pays Sphere 1 (Fire) for every k in 1..5.
- A killer without bit 4 gets 0 in `+0x48` and slot 0; the sink then uses the active weapon skill (`HERO-SKILLGATE-074`).

**Confidence.** High for the stores, the index lookup and the row values. Medium for the paid school in play: the sink's slot handling is `HERO-SKILLGATE-074`'s read, and the caster written into payload `+0x44` per spell is `MAGIC-300`'s conditional source, not re-read here. Medium that the stores belong to spell damage alone: the melee strike `R0246` calls the same victim slot `vt+0x4c` with the attacker as source (`L17893..L02047`); the byte a mage's blow stores from its own block `+0x15` was not read, and neither was whether the slot is one body for every victim class.

**Amends.** `HERO-KILL-027`, `HERO-SKILLGATE-074`: on the kill feed the slot is the Sphere of the Spells row whose id equals the damage kind, not the killing spell's own Sphere.

**Unknown.** Settle with the original: a hero mage with known Fire and Air experience kills a unit with an Air damage spell; record both schools' experience before the cast and after the kill. For the melee case, the same mage kills a unit with a weapon blow; record the same two schools before and after.

**Amended.** By `MAGIC-517`: the sentence "kinds 1..5 pay the Fire slot" holds for a kill whose last write to `victim+0x48` is the resolver store `L19082`; the PointEffect tail store `L19083` or the AreaEffect tail store `L05470` replaces it with the spell id when it runs (Medium). By `MAGIC-639`: on a weapon blow the stored byte is the
attacker's live kind `+0xbb` (block `+0xa6` plus `0x15`); 0 with no worn element, which the mage arm of the sink
refuses.

## Callers of the ranked secondary-target selector

Evidence is a caller census of `rom.exe` (one image, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` on both roots) in `experiments/EXP-0651-rom1-fidelity-batch4/evidence/nav/p2/q4-callers-R0109.txt`. No original run was made.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-474 | The ranked selector `R0109` has one rel32 caller, `L06149` in Prismatic Spray's `R0269`, and no aligned-dword reference in the sections searched; its candidate, score and order rules are read from that one caller. | High / Medium | ● active | [EXP-0651](../experiments/EXP-0651-rom1-fidelity-batch4/) |

### MAGIC-474

Census `evidence/nav/p2/q4-callers-R0109.txt`: E8, E9 and 0F 8x rel32 sites in `.text` and aligned dwords of every section equal to `R0109`.

- One site: `call` at `L06149`, owner `R0269` in the function index. No jump and no aligned dword equals the address. Immediate operands in code (`push`, `mov reg, imm32`) and computed calls were not searched.
- Rules of that one consumer, unchanged: candidates are the actors of the global list that pass the caster group's sight and first-member gates; living ones (health >= 1) go to list A with score `((edge<<8)+turn)&0xffff`, fallen ones (health < 1) to list B with that score shifted left by 8; when A is empty, B moves into A and takes the A score; selection is the strict minimum, so equal scores keep list order; the primary is appended first and the cap is `min(power/20+2, 7)` (`AI-SPRAY-266`, `AI-SPRAY-267`, `MAGIC-SPRAY-134`).
- Inference from those formulas: beside a non-empty list A a fallen unit is appended only when its B score is below 65000, that is when the masked A-form score is at most 253.

**Confidence.** High for the census over its population. Medium that no other spell ranks secondaries this way: a call through a computed pointer is outside the census, and other multi-target spells may collect targets by other routines, which were not read.

**Unknown.** Settle with the original: cast Prismatic Spray at power 100 into a group of five living units with two bodies beside them, and record which units the rays strike, in order.

## A weapon's spell on a melee blow

Evidence is a static read of `rom.exe` (one image, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` on both roots) in the windows of `experiments/EXP-0651-rom1-fidelity-batch4/evidence/nav/`. No original run was made.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-475 | When the strike's gates pass (`R0247` unread), after a fighter's blow subtracts health its weapon's spell fires if damage > 0 and the target stays > 0, or if it is Fire Ball (id 2); a kill fires Fire Ball only, Prismatic Spray never. | High / Medium | ● active | [EXP-0651](../experiments/EXP-0651-rom1-fidelity-batch4/) |

### MAGIC-475

Listings `evidence/nav/p1/q8-strike-R0246.txt`, `q8-weapon-spell-R0002.txt`, `evidence/nav/p2/q8-weapon-test-R0408.txt` and `q8-fighter-test-R0859.txt`.

- Gates of the strike `R0246`: victim and attacker non-null with a Player each, attacker health above 0, and attacker byte `+0x12c` at least the signed result of `R0247(attacker, victim)` (`L16249..L17869`). It notes whether the victim's health was already at or below 0 (`L04106..L04396`), calls the victim's `vt+0x4c` with the attacker's block `+0xa6` and subtracts the result from victim health (`L02047..L04164`).
- Weapon spell (`L17894..L00050`), all required: weapon `+0x74` non-null; `R0408` true (weapon `+0x80`, its Spell, non-null); `R0859` true (attacker `+0x4c` bit 4 clear, a fighter); and either damage > 0 with victim health > 0 after the subtraction, or the Spell's id byte `+8` equal to 2. It stores the Spell in attacker `+0x64` and the weapon in `+0x68`, calls `R0002(attacker, victim)` and clears both fields.
- `R0002` returns without a cast for id 14 (Prismatic Spray); otherwise it calls Spell::Apply `R0003(attacker, victim, 0, 0)`.
- Cases, when the gates pass. A blow that kills, or leaves the victim at or below 0, fires only Fire Ball. A blow of 0 damage fires only Fire Ball. A blow on a body already at or below 0 fires only Fire Ball. A mage's weapon spell never fires here (`MAGIC-379`).
- After the spell the strike shows the damage numeral (`R0561`) unless the victim was already down and is now at or below -10, and pays the blow award when damage > 0, the victim was alive before and its health is above -10.

**Confidence.** High for the branch conditions and their order, read as instructions. Medium for the reach gate: `R0247` is not read.

**Unknown.** Settle with the original: a fighter with a Fire Arrow weapon and one with a Fire Ball weapon each strike a unit with a killing blow; record whether a projectile appears.

## Bounds on effect protection and speed

Evidence is a static read of `rom.exe` (one image, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` on both roots) in the windows of `experiments/EXP-0651-rom1-fidelity-batch4/evidence/nav/` and in committed listings of earlier experiments. No original run was made.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-476 | The protection arms floor their modifier word at 0 and store no cap; only the Human derive was found to clamp protection to 0..100 (no census of readers of `+0x102..+0x10c`); a speed modifier above 24 is zeroed at every effect dispatch. | High / Medium | ● active (amended) | [EXP-0651](../experiments/EXP-0651-rom1-fidelity-batch4/) |

### MAGIC-476

Listings `evidence/nav/p2/q9-dispatch-head-R0843.txt`, `evidence/nav/p3/q9-dispatch-table-L04018.txt`, `q9-dispatch-arms-a.txt`, `q9-dispatch-arms-b.txt` and `evidence/nav/p1/q9-unit-derive-R0836.txt`; EXP-0549 `evidence/listings/m52-fn-R0280.txt`.

- Prelude. The effect dispatcher `R0843` sets actor `+0xd8` (the speed modifier word) to 0 when its signed value is above 24 (`L17895..L17896`), before any kind's arm. It forms `S` from the sign argument and the Effect operand and switches on kind byte `+0x3c` through the table `L04018`.
- Speed, kind 17 (`L17897`). When the actor's `vt+0x30` is true (humanoid) it adds `S` to modifier `+0xd8`, else to the live speed `+0x8c`; it sets flag 0x200000 in `+0x150`. The arm has no floor and no cap.
- Protection, kinds 20..25 (`L17898`, `L17899`, `L17900`, `L17901`, `L17902`, `L17903`). Each adds `S` to modifier word `+0x102`, `+0x104`, `+0x106`, `+0x108`, `+0x10a` or `+0x10c` and stores 0 when the signed result is negative; no arm has an upper bound or a class test (`ITEM-EFFARM-146`).
- Human derive. Protections are `spirit/2`, then after the equipment fold `clamp(min(spirit/2 + 70, prot), 0, 100)` (`HERO-RESIST-012`). Speed adds modifier `+0xd8`; when the sum is negative the derive zeroes `+0xd8`, not the speed, and copies the speed's low byte to the mover (`SAV-1116`).
- Unit derive. `R0836`, the Unit family's `vt+0x50`, writes only `+0xa0` (`+0x9c` times `Player+0x58` / 100, or `+0x9c` without a Player) and returns at `L12584`; it reads no modifier protection word and no speed field.
- Use. The damage expression takes a signed protection `r`: `v × (100 - r) / 100 + 0.75`, then 0 at least; `r` above 100 gives 0 and `r` below 0 adds damage (`MAGIC-301`). The step rate is clamped to 1..63 for each transit (`MOVE-RATE-029`).

**Confidence.** High for the prelude, the arms, the table targets and the Unit derive, read as instructions. Medium that no other routine folds the modifier protections into a Unit's live protections: no census of reads of `+0x102..+0x10c` was run. Medium for the absence of another clamp and for every in-play speed value.

**Amends.** `ITEM-EFFKEY-147`: the Unit family's `vt+0x50` (`R0836`) does not fold modifier protections into the live block.

**Unknown.** Settle with the original: cast Protection from Fire on a monster and on a hero, then strike each with Fire Arrow and compare damage; give a hero stacked Slow effects and record speed and the mover byte.

**Amended.** By `MAGIC-484`: the census of operands at `+0xfe..+0x10d` is run; it finds the six modifier words `+0x102..+0x10c` touched in `.text` `L13163..L15278` only by `R0843` and `R1562`, 86 owners outside that range are not classified, and the fold `R0840` is called at creation and in the Human derive (Medium).

## Spell power rounding, resistance signs, protection, Heal, Prismatic Spray and ground layers

Evidence is a static read of `rom.exe` (one image, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` on both roots) in the windows and censuses of `experiments/EXP-0664-rom1-spell-power/evidence/code-en/`, with derived tables in `evidence/derived/`. No original run was made.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-481 | Spell power scales by f = power/30 + 1 (binary64); base B = chop(p16·f), spread S = chop(p17·f − B) and the Poison word chop(−2·f) truncate; 95 of 909 book cells differ among PC24, PC53 and PC64 (PC53: 10 off exact; precision Unknown). | High / Medium | ● active (amended) | [EXP-0664](../experiments/EXP-0664-rom1-spell-power/) |
| MAGIC-482 | A negative resistance leaves Drain Life unchanged (no operand read; callees unread, Medium); Stone Curse's D·(100 − Earth)/100 doubles at −100 and has no ceiling but the 16-bit word (3780 at book power 100, −100). | High / Medium | ● active | [EXP-0664](../experiments/EXP-0664-rom1-spell-power/) |
| MAGIC-483 | For a target whose `vt+0x2c` is true and owner `+0x14` is 0, the PointEffect tick jumps past its DirectDamage child's `vt+0x3c`; a `vt+0x2c` false, `vt+0x34` true target takes no owner test. | High / Medium | ● active | [EXP-0664](../experiments/EXP-0664-rom1-spell-power/) |
| MAGIC-484 | Protection on a non-humanoid changes only modifier words `+0x102..+0x10c`; the census finds them touched in `L13163..L15278` only by `R0843` and `R1562`; live resistance unchanged (Medium). | High / Medium | ● active (amended) | [EXP-0664](../experiments/EXP-0664-rom1-spell-power/) |
| MAGIC-485 | Heal needs target health above −10 and a nonzero regeneration period `+0x98` (Catapult and Ballista ship 0, skipped unless `+0x98` is later written); the amount is B + 1..S capped at maximum − current, and a body above −10 revives. | High / Medium | ● active | [EXP-0664](../experiments/EXP-0664-rom1-spell-power/) |
| MAGIC-486 | Prismatic Spray strikes at most min(power/20 + 2, 7) units, primary included: 2 at book power 0..19, one more per 20, 7 at 100 and above; an item power (signed `+0x42`, kind 41) below −19 gives 1, 0 or wraps. | High / Medium | ● active | [EXP-0664](../experiments/EXP-0664-rom1-spell-power/) |
| MAGIC-487 | A scroll's Prismatic Spray selects its secondaries and applies every ray at cast admission, before the wind-up countdown is loaded; the release at the countdown's end skips spell 14. | High / Medium | ● active | [EXP-0664](../experiments/EXP-0664-rom1-spell-power/) |
| MAGIC-488 | Light laid on a tile holding Darkness, or Darkness on Light, removes both layers from that tile; with no opposite layer nothing is removed, and no other layer is touched. | High / Medium | ● active | [EXP-0664](../experiments/EXP-0664-rom1-spell-power/) |
| MAGIC-489 | A cloud-mode painter (Poison Cloud among six) skips a footprint tile when the map holds a structure there and the tile's plane byte has value 4 set (building-occupied); every other tile of the diamond is painted, with no bounds test. | High / Medium | ● active | [EXP-0664](../experiments/EXP-0664-rom1-spell-power/) |
| MAGIC-490 | A Fire Ball blast with spread 0 leaves Poison layers on its tiles; with spread above 0 it runs the conflict rule there, removing Poison, then Freezing, and shipped Fire Ball has spread 6..26 at book power. | High / Medium | ● active | [EXP-0664](../experiments/EXP-0664-rom1-spell-power/) |

### MAGIC-481

Listings `evidence/code-en/listings/q1-fill-seg.txt`, `q1-chop.txt`, `q1-apply-factor-seg.txt` and `q1-poison-arm-seg.txt`; constants `evidence/code-en/values.tsv`; control-word census `evidence/code-en/census-fpu.tsv` and `imports.tsv`; tables `evidence/derived/damage-fill.tsv`, `damage-fill-pc-sensitive.tsv`, `poison-word.tsv` and `model.json` (`model.py`, exact fractions rounded to a declared precision).

- Factor. The fill `R0625` loads the power's low byte (`L18614..L18615`), divides by the binary64 at `L05069` (30.0), adds the one at `L04115` (1.0) and spills f as binary64 (`L05068..L18616`).
- Base and spread. When table slot 0x10 (p16) is above 0, B = chop(p16 × f) goes to byte `+0xe` (`L18617..L11181`), else 0. When slot 0x11 (p17) is above 0, S = chop(p17 × f − B) goes to byte `+0xf` (`L18618..L11182`), else 0. chop is `R0279`: it sets the rounding control to toward zero (`or ah, 0xc`), stores a 64-bit integer and restores the control word; the callers keep the low byte.
- Poison. The apply body recomputes f from the signed power dword (`L18619..L18620`). The Poison arm stores chop(s16 `+0x40` × f) to word `+0x40` (`L05841..L05842`). With the template word −2 (parsed from the Effects text, Medium: `MAGIC-POISONINPUT-157`, `MAGIC-EFFECT-015`) the magnitude is 2 + floor(power/15) over power 0..100: 2 at 0, 3 at 15, 4 at 30, 5 at 45, 6 at 60, 7 at 75, 8 at 90 (`poison-word.tsv`; no precision dependence).
- Later steps. The Poison tick keeps the magnitude v when the resistance r is 0, else takes chop(v(100 − r)/100 + 0.5) (`MAGIC-302`). A direct hit takes chop(v(100 − r)/100 + 0.75), then 0 at least (`MAGIC-301`).
- Precision. Each product is rounded to the x87 precision before chop. Over power 0..100 and the 9 shipped damage pairs (909 cells), 95 cells differ between PC24, PC53 and PC64. If the precision is PC53, 10 cells differ from exact arithmetic; PC64 differs from exact arithmetic in 82 and PC24 in 15. Example: Lightning and Prismatic Spray at power 20 give S = 16 under PC53 and 17 under PC64 and exact arithmetic.
- Control word. The three absolute `fldcw` operands load 0x027F (PC53) in runtime-library math routines (`census-fpu.tsv` rows `L03745`, `L03751`, `L03752`; `ctx-L03745.txt`: the tangent routine loads 0x027F when the control word differs). One `fninit` sits at `L03717` with no committed caller. The precision in force when `R0625` runs is not established by committed lines. The import list holds `ddraw.dll`, `dsound.dll` and `smackw32.dll` and no Direct3D library.

**Confidence.** High for the factor, the two chops and the instructions of the Poison arm, read as instructions with the constants read as values; High / Medium for the shipped Poison magnitude, because the −2 template word is parsed from the Effects text. Medium that the runtime library's math routines run at PC53 (three absolute `fldcw` of 0x027F, committed). Unknown which precision is in force when `R0625` runs: the startup chain (a `_controlfp`-style call with 0x10000 and 0x30000 from `L03697`) was read in passes 5 and 6 whose output is not committed, the caller of `L03697` is unread, and a library may change the control word.

**Unknown.** Settle with the original: cast Lightning at power 20 many times at a unit with zero Air resistance and record the largest health loss: 24 under PC53, 25 under PC64.

**Amended.** `MAGIC-572`: the caller of `L03697` (the dispatcher `R0803`, reached from the PE entry) and the setter chain are read and committed, and the precision requested before `R0625` is 53-bit (Medium); the Unknown on the precision in force narrows to the loader, runtime-loaded libraries, the unaudited exits of the `0x133f` routines and the unread `fldenv`, `frstor` and merge-helper sites.

### MAGIC-482

Listings `evidence/code-en/listings/q2-drainlife-seg.txt` and `q2-stonecurse-seg.txt`; census `evidence/code-en/census-disp.tsv`; table `evidence/derived/stonecurse-duration.tsv`.

- Drain Life `L03256`. The arm calls the target's `vt+0x2c` (`L18082`), takes byte `+0xe` + `R1715(byte +0xf)` (`L18621`), caps it at target health + 10 (`L17371..L18622`) and writes health directly (`L16319`), with the caster gain through `R0671` (`L18623`). In the Drain Life arm (`L03256..L16490`) and in the rest of the apply body `R0003`, no resistance operand is read except Stone Curse's Earth read `L05230` (census of displacements `0xc0..0xcd`, base other than `esp` or `ebp`). The callees reached through `vt+0x64` (`L16327`) and `R0059` (`L03259`, `L03260`) are not read, so a negative Astral resistance not changing the drain is Medium.
- Stone Curse `L05759`. D = chop(1.025^power × table value × the binary64 at `L05072`) stored as a word (`L18624..L14919`; 10 × 16 per `MAGIC-303`). With caster `+0x68` and local `ebp-0x28` both nonzero, D = D/7 + 10 (`L18625..L14920`). For a target whose `vt+0x2c` is true, D = u16(D) × (100 − s16 Earth `+0xca`) by signed `imul`, `idiv` 100, stored as a word (`L05230..L14921`); a zero word becomes 1 (`L18626..L18627`).
- Sign. Resistance −100 doubles D; −50 multiplies it by 1.5. A resistance above 100 makes the quotient negative and its low 16 bits are stored. No compare bounds D; the 16-bit words are the only ceiling. At book power 100 D = 1890, and 3780 at resistance −100 (`stonecurse-duration.tsv` covers resistance −100..100). An item or scroll cast uses the unclamped signed i16 effect power (`MAGIC-303`) and a resistance outside −100..100 gives other words. `L05072` is read as 16.0 from `MAGIC-303`, not from a committed value.

**Confidence.** High for both arms, read as instructions. Medium for the census negative: it covers direct displacements with a base other than `esp` or `ebp`, not a pointer formed elsewhere. Medium for the duration's use: the countdown reader is not read here.

**Unknown.** Settle with the original: cast Stone Curse at power 100 on two units with Earth resistance 0 and −100 and record the petrification length of each; cast Drain Life on a unit with Astral resistance −100 and record the drained amount.

### MAGIC-483

Listings `evidence/code-en/listings/q3-pointeffect-tick.txt` and `q3-directdamage.txt`; slot `evidence/code-en/values.tsv`.

- Fire Arrow is Distribution 1, Delivery 2, delivered by a PointEffect (`MAGIC-SHAPE-008`).
- The tick `R0266` jumps to `L18628` when the target local is 0 (`L05863..L18629`). The owner test at `L05864` is reached only when the target's `vt+0x2c` is true (`L18630`, `je L05865`); for such a target an owner `+0x14` of 0 jumps from `L18631` to `L18628`. Both jumps pass the call of the child's `vt+0x3c` at `L05993`. When `vt+0x2c` is false the tick calls `vt+0x34` (`L18632`) and, when that is true, the child's `vt+0x3c` at `L05868` with no owner test; which targets take each path is not read. Slot `L02980+0x3c` holds `R0564`, the DirectDamage applier, which has no owner test (`UNIT-AREADIRECT-072`).
- From `L18628` the tick runs the credit block on caster `+0x3c` and retires the effect (`MAGIC-404`).
- `MAGIC-404` ("tests target class and owner") carries the gate for every PointEffect delivery at High / Medium; this card narrows it to the `vt+0x2c` path.

**Confidence.** High for the branch, read as instructions. Medium that Fire Arrow reaches only this path (`MAGIC-SHAPE-008`). Unknown which targets have `vt+0x2c` true or `vt+0x34` true (target classes not read), and which shipped units have no owner.

**Amends.** `MAGIC-404`: the owner gate applies on the `vt+0x2c` path only; the `vt+0x34` path calls the child with no owner test.

**Unknown.** Settle with the original: hit a unit with no owner with Fire Arrow and record its health before and after.

### MAGIC-484

Listings `evidence/code-en/listings/q4-protection-arm-seg.txt`, `q4-unit-vt50.txt`, `q4-fold.txt`, `q4-fold-helper.txt`, `q4-addblock.txt`, `q4-subblock.txt`, `q4-block-546c.txt`, `q4-block-5604.txt`, `q4-block-974d.txt` and `q4-modword-fc2e8.txt`; contexts `evidence/code-en/context/ctx-L12761.txt` and `ctx-L18633.txt`; censuses `census-disp.tsv`, `census-base.tsv` and `census-calls.tsv`.

- Write. The protection arm `L05183` stores power/2 in Effect word `+0x40` (`L05195..L18634`); the dispatcher kinds 20..25 add it to modifier words `+0x102..+0x10c`, floor at 0 and call `vt+0x50` (`MAGIC-476`). A Unit's `vt+0x50`, `R0836`, stores only `+0xa0` (`L12588`, `L12589`).
- Fold. `R0840` runs on the modifier object at actor `+0xd4` (formed at `L18635`). It adds the object's words to `+0x8c`, `+0x92`, `+0x96`, `+0x9c` and `+0xa4`, and adds the 0x16-byte block at object `+0x2a` (actor `+0xfe`) into the live block at actor `+0xbe` through `R0875` and `R0845` (`L18636..L18637`). Its direct callers are `L04002` (creation, in `R0184`) and `L03969` (Human derive `R0280`). `R0845` is called by `R0875` and Armor and Shield equip; `R0847` by their removal.
- Live stores. Over the census of operands at `+0xc0..+0xcd` (base other than `esp` or `ebp`), sub-dword stores to a live resistance word occur in `R0280` (indexed `+0xc2`) and `R0151`, the placement spawner, which copies nonzero placement bytes into `+0xc4..+0xcc` (`L18638..L12761`). The byte store `L18633` sits among stores to `+0x150..+0x174` in a constructor of another object family (`ANIM-120`). Dword stores at `+0xc0`, `+0xc4`, `+0xc8` and `+0xcc` fall in no Unit routine named in this card and were not classified one by one.
- Block writers. Routines forming `+0xbe`: the constructors `R0901..L06021`, the template readers `R0180` and `R0657` (archive reads at creation), the fold, the Human derive, `Unit::Serialize` `R0210` and the equip routines. `L17042` copies an object's block into the live block (`L18639..L18640`); no direct call reaches it.
- Readers of `+0x102..+0x10c`: the census finds the six modifier words touched in `.text` `L13163..L15278` only by the dispatcher `R0843` and the setter `R1562`; 86 owners outside that range (other object families by address) are not classified (Medium). The census also lists weapon equip `R0850` and `R0853` (rows at `+0xfe`) and a block copy in `R2159`. The resolver reads live `+0xc4..+0xcc` (`MAGIC-453`). The "#modify" setter `R1562` writes 100 to all six modifier words and calls `vt+0x50` (`L16297`, `L08131`).

**Confidence.** High for each body read. Medium for the composition: a call through a pointer, a dword store in an unclassified owner, `L17042`'s caller and a save-and-load round trip are not excluded.

**Amends.** `MAGIC-476`: the census of `+0x102..+0x10c` readers is run; it finds the six words touched in `.text` `L13163..L15278` only by `R0843` and `R1562`, and 86 owners outside that range are not classified (Medium).

**Unknown.** Settle with the original: cast Protection from Fire on a monster and on a hero, strike each with Fire Arrow and compare the damage with an unprotected twin; repeat after a save and load.

**Amended.** By `MAGIC-712`: the 86 outside owners of its `+0x102..+0x10d` census are restated as 18 word operands at `+0x102..+0x10c` outside `L13163..L15278`, each in a routine whose nearest rel32 target at or below is a client routine (Medium; bases untraced).

### MAGIC-485

Listings `evidence/code-en/listings/q5-heal-arm-seg.txt` and `q5-heal-helper.txt`; slot meanings EXP-0072 `databin-slots.csv` and `unit-census.txt`.

- Gates. After the diplomacy test (`MAGIC-302`, amended), the arm leaves when s16 health `+0x94` is at or below −10 (`L17369..L18641`) or s16 `+0x98` is 0 (`L05221..L03246`). `+0x98` is the health regeneration period (slot 5; `HERO-REGEN-021`). Catapult and Ballista ship a zero period (`EXP-0072` `unit-census.txt`, `databin-slots.csv` slot 5), so the gate skips them unless `+0x98` is written later (writers of `+0x98` not censused, Medium). A zero period is a skip, not a divisor.
- Amount. Byte `+0xe` + `R1715(byte +0xf)` (`L17885..L18642`): B + 1..S, with 1 for S = 0 (`MAGIC-302`). It is capped at s16 `+0x96` − s16 `+0x94` (`L18643..L17886`), so a full-health target gets 0. The arm stores `+0x150` = 0 and calls `R0671(amount)` (`L03248`).
- Helper `R0671`. It adds the amount to `+0x94`, clamps at `+0x96` and calls `R0672` when health crossed from at or below 0 to above 0 (`L03253`). A body at −9..0 is healed and revived.

**Confidence.** High for the arm and the helper, read as instructions. Medium for the regeneration period of a unit at run time: the Human derive may write `+0x98`.

**Amends.** `MAGIC-302`: the Heal gate it calls "nonzero maxMana" reads `+0x98`, the health regeneration period.

**Unknown.** Settle with the original: cast Heal on a damaged Catapult and on a unit at −5 health, and record health before and after.

### MAGIC-486

Listing `evidence/code-en/listings/q6-spray-select.txt`; table `evidence/derived/prismatic-count.tsv`.

- Item power. The routine `R0269` walks the caster's attachments for kind byte `+0x3c` = 0x29 and takes s16 `+0x42` (`L18644..L18645`), then power/20 by signed `idiv` (toward zero) + 2 (`L18646..L18647`).
- Book power. It takes `R0253(slot 2 byte)` & 0xff, /20 + 2 (`L18648..L18649`).
- Cap. A count above 7 becomes 7 (`L18650..L18651`). For book power from the clamped forms (0..100): 2 at 0..19, 3 at 20..39, 4 at 40..59, 5 at 60..79, 6 at 80..99, 7 at 100. The helper `R0253` is unclamped, up to 170, and every value from 100 gives 7 (`MAGIC-CEIL-013`, inert over all 10201 pairs).
- Item power. The cap is pushed as a byte (`L18652`, `MAGIC-SPRAY-134`): item power from −20 to −39 gives 1, from −40 to −59 gives 0, below −59 the byte wraps to 255 and below (the selector's ten fixed winner slots, `MAGIC-SPRAY-137`). −19 gives 2.
- The cap is the victim-list length at most: `MAGIC-SPRAY-134` removes the tail while the list exceeds the cap and returns the primary alone for an empty candidate list, so fewer units are struck when fewer candidates exist.

**Confidence.** High for the formula, read as instructions; the item branch rests on `MAGIC-SPRAY-135` (High / Medium / Unknown) and the book domain on `MAGIC-CEIL-013` (High / Medium), so the card is High / Medium.

**Unknown.** An item with no kind-41 effect reaches `L18646` with `[ebp-0x3c]` unset (the window sets it only at `L18645`). Which shipped items carry kind 41 is not read here.

### MAGIC-487

Listings `evidence/code-en/listings/q7-admit-seg.txt`, `q7-release.txt` and `q7-setter.txt`; EXP-0569 `evidence/out/admit.txt` (`L18653..L18654`).

- The scroll arm stores caster `+0x68` = the scroll before the setters (`AI-357`, `MAGIC-317`); the setter `R0011` leads to state 0xd (`MAGIC-428`, `MAGIC-340`).
- Admission `R0268` returns 1 early at `L14662` only for a non-mage (`R0442` zero) whose worn weapon `+0x74` equals the source `+0x68`. A scroll is not the worn weapon, so a scroll cast reaches `L05387` (inference).
- The id 0xe arm is reached through the delivery-2 branch (`L03034`, Prismatic Spray ships delivery 2, `en-spells.tsv`); `L18655` jumps to `L18656` for any other delivery, and `L06150` returns 1 there when `R0416(caster)` is nonzero, with no call of `R0269`. The new content here is the order against the countdown; the rest restates `MAGIC-428` and `MAGIC-DELIVERY-170`.
- Spell 0xe (`L03028..L18657`) calls `R0904` (`L16971`) and `R0269` (`L03027`), which builds the victim list and calls `R0003` once per entry (`MAGIC-SPRAY-134`), and returns 1 (`L14663`).
- Only after admission returns does the phase-0 body store phase 5 and countdown `+0x6c` = charge (`HERO-196`). At the countdown's end the release `R0002` skips `R0003` for spell 0xe (`L06167..L17699`). A book cast takes the same path; the source `+0x68` only decides mana payment.

**Confidence.** High for the call order, read as instructions. Medium that a scroll cannot equal the worn weapon, and for what the screen shows during the wind-up.

**Unknown.** Settle with the original: read a Prismatic Spray scroll at a group and record the tick the rays strike and the tick the caster's wind-up ends.

### MAGIC-488

Listings `evidence/code-en/listings/q8-paint-cell.txt`, `q8-conflict.txt`, `q8-slots.txt` and `q8-remove.txt`; spell-to-arm mapping EXP-0172 `wall-tables-and-switches.txt`.

- The per-cell paint `R1079` adds the incoming layer, then calls the conflict rule `R0636` (`MAGIC-MAPLAYER-040`).
- `R0636` takes the cell's slot array from `R1083` (Light at `+0x10`, Darkness at `+0x14`; offsets are relative to the pointer `R1083` returns, snapshot + 0x14 at `L18658`; the order Light then Darkness is the layer index of `MAGIC-MAPLAYER-040`, spell id − 3: Light 4, Darkness 5) and dispatches on spell id − 2 (`L18659..L18660`). Light (12) goes to `L18661`, Darkness (17) to `L18662`.
- `L18661`: with the Darkness slot 0 it exits (`L18663..L18664`). Otherwise it removes the Light record (`L18665`) and the Darkness record (`L18666`) through `R1077`, then calls `R0635(darkness, 0)` (`L18667`; body not read). `L18662` is the mirror with the Light slot.
- The two arms touch no other slot. Other rules: Fire Ball and Wall of Fire remove Poison then Freezing; Freezing Cloud removes Fire; Poison Cloud removes its own layer when Fire is present (`MAGIC-MAPLAYER-040`).

**Confidence.** High for the arms, read as instructions. Medium for the area objects: `R0635` is not read here, and the rule was not exercised.

**Unknown.** Settle with the original: cast Darkness, then Light over half of it, and record which tiles stay dark, lit or plain while both spells last.

### MAGIC-489

Listings `evidence/code-en/listings/q9-diamond.txt`, `q8-paint-cell.txt`, `q9-plane.txt` and `q9-struct.txt`.

- The painter `R1067` walks dx and dy over −r..r with r = byte `+0x49` and keeps cells with |dx| + |dy| ≤ r + 1 (`L18668..L18669`), then calls `R1079` per cell (`L18670`). It has no map-bounds test.
- `R1079` skips the cell when `R1073` (the cell's structure) is nonzero (`L05634..L18671`) and the `R1349` plane byte has value 4 set (`L18672..L18673`); `MAGIC-CELLSET-053`. Value 4 is the building-occupied bit, cleared on a passable footprint (`TERR-STRUCT-071`, `TERR-PASS-073`).
- The skip runs for every layer the painter lays (six cloud-mode spells), not for Poison Cloud only. `R0376` is read as the absolute value (not in a committed window; the `q1-chop` window ends at `L18674`).
- So building-blocked tiles are not painted; a structure tile with value 4 clear, a passable footprint tile, is painted.

**Confidence.** High for the test, read as instructions. Medium for the bit's meaning on every shipped building: it rests on `TERR-STRUCT-071` and `TERR-PASS-073`.

**Unknown.** Settle with the original: cast Poison Cloud centred beside a building and record which footprint tiles show the cloud and poison a unit standing there.

### MAGIC-490

Listings `evidence/code-en/listings/q10-blast.txt` and `q10-iskindof.txt`; table `evidence/derived/damage-fill.tsv`.

- The blast `R0630` sets its flag when the inner effect is a kind of `L08689` (DirectDamage, `SAV-774`) and its byte `+0x5c` (the spread S, `MAGIC-294`) is above 0.
- Per cell it applies the effect to the cell's occupants (`L05409`). With the flag 0 it jumps from `L18675` to `L18676`, past the conflict rule `R0636` (`L18677`) and `R1080` (`L05459`).
- With the flag set, the conflict rule removes the Poison layer and then the Freezing layer on each blast cell (`MAGIC-MAPLAYER-040`). The Poison area object is not ended (`MAGIC-FIREPOISON-160`).
- Shipped Fire Ball (7/13) has S = 6 at power 0 and 26 at power 100 (`damage-fill.tsv`, PC53), so a book Fire Ball always takes the conflict branch.

**Confidence.** High for the branch, read as instructions. Medium for a spread-0 Fire Ball in play: no shipped book cast produces one, and an item cast's power was not traced.

**Unknown.** Settle with the original: cast Fire Ball onto a Poison Cloud and record which tiles keep the cloud.

## The cost source of the book-cast school award

Evidence is the committed listing `experiments/EXP-0647-rom1-xp-relation/evidence/listings.txt` (`R1053..L18719`, read whole, EN root), a static read of `rom.exe` made by EXP-0647; EXP-0665 runs no native pass for it.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-501 | The hero book-cast award `R1053` reads its amount from the Spells collection `L05046` (column 1, `Mana Cost`) at its spell-id argument and reads no field of the book's Spell object, so the cached `Spell+0x0c` does not enter it. | High / Medium | ● active (amended) | [EXP-0665](../experiments/EXP-0665-rom1-spell-items/) |

### MAGIC-501

Listing `experiments/EXP-0647-rom1-xp-relation/evidence/listings.txt`, routine `R1053` (the hero `vt+0x68`, `MAGIC-TRAIN-018`).

- Gate. With the second stack argument `[ebp+0xc]` (the spell id, `MAGIC-TRAIN-018`) zero, `cmp dword ptr [ebp+0xc], 0` at `L18720` and `jz` at `L18721` skip to `L18722`; with the mage predicate `R0442` returning zero, `test eax, eax` at `L18723` and `jz` at `L18724` skip there too (`HERO-CLASS-020`).
- Skill slot. `push 2`, the id, `mov ecx, L05046`, call `L16239`, `add ecx, 8`, call `R0476` (`L18725..L18726`); the dword at the result is stored at `[ebp-4]` (`L18727`). With it zero, `cmp` at `L18722` and `jz` at `L18728` skip the award.
- Amount. `push 1`, the id, `mov ecx, L05046`, call `L16239`, `add ecx, 8`, call `R0476` (`L18729..L18730`); `fild dword ptr [eax]` at `L18731`, `fmul` by the double at `L02973` (`L18732`) and a second operation on the same double at `L18733` whose mnemonic the listing does not print, call `R0279`, and the result is pushed after the slot and an immediate 0 to the actor's `vt+0x5c` (`L18734`). The rounding `round(manaCost / 2)` is `MAGIC-TRAIN-018`'s reading of that tail.
- No instruction of the body reads a Spell object: the two table reads take the constant `L05046` in `ecx` and the id from the stack, and the only `this` use is the caster (`[ebp-8]`, the `vt+0x5c` call). The body reads no matrix cell in its own instructions; the sink it calls through `vt+0x5c` is the reader of the matrix (`HERO-XPCELL-202`).

Helpers. `L16239` calls `L16441`, which returns collection `+4` + 32 × index (`HERO-XPCELL-202`). `R0476`, the column getter, is not read in this experiment. The Spell resolve `R0624` caches the same column (`getParam(row, 1)`) into `Spell+0x0c` at `L05047` (`MAGIC-SPELL-001`).

**Confidence.** High that the body reads the collection `L05046` at the id argument and no field of a Spell object: the two loads and their `ecx` operand are the listed instructions. Medium that the value is the row's `Mana Cost` column: it rests on the column index 1 matching `MAGIC-SPELL-001` and `MAGIC-TRAIN-018`, and the body of `R0476` is not read here. Medium for a loaded book whose `Spell+0x0c` differs from the table: what the nine-byte saved Spell record holds (`SAV-SPELL-044`) is not read here, so whether a save can carry a cost at all is not established.

**Unknown.** Settle with the original: in a save whose hero mage knows a spell, record the school experience before and after one book cast of that spell; compare the gain with half the `Mana Cost` column of the spell in `Data.bin`.

**Amended.** The unread body of `R0476`: read first by `MAGIC-574` and again by `MAGIC-608` (element `index` of the row's parameter array).

## A charges-only stat effect repeated on one target

Evidence is a static read of the EN `rom.exe` (SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`; the RU image was not read in this experiment) in the committed listing `experiments/EXP-0594-effect-lifetimes/evidence/generated/attachment.txt` (`R0612`), composed with published claims. No original run was made.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-502 | A stat Effect whose only usage is charges takes the untimed branch of `R0612`: no id-bit, Bless/Curse or same-id test, nothing stored; each repeat cast adds its modifier to the modifier byte again; the recompute bounds the live stat. | High / Medium | ● active | [EXP-0665](../experiments/EXP-0665-rom1-spell-items/) |

### MAGIC-502

Composed with `MAGIC-ATTACH-016`, `MAGIC-309`, `MAGIC-CONSUME-142` and `ITEM-EFFSYM-148`; the item-use route is `ITEM-260`.

- Branch. `call R0674` (`L18715`, the timed test: bits 1 and 2 of the usage byte) returns zero for an Effect whose usage is the charges bit alone, and `je L18716` (`L18717`) reaches the apply `call dword ptr [edx + 0x40]` (`L18718`); the branch stores no copy of the Effect (`MAGIC-ATTACH-016`).
- Skipped tests. The `actor+0x144` id bit, the Bless/Curse test and the search for an Effect of the same id sit inside the timed branches `L18735` and `L18717`, not in this one (`MAGIC-ATTACH-016`).
- Arithmetic. The apply adds `multiplier × signed +0x40` to the stat at the field's width: kinds 2..5 add to the live word (capped at 100) and to the modifier byte (wrapping modulo 256) (`MAGIC-309`, `ITEM-EFFSYM-148`). A second apply therefore adds again to what the first left (to the modifier byte, wrapping modulo 256, and to the live word, capped at 100). Every arm ends in the `vt+0x50` recompute (`ITEM-EFFSYM-148`), which caps the live value at `50 + signed modifier` (`MAGIC-CONSUME-142`). Nothing is stored for an expiry or a remove of this Effect to reverse (`MAGIC-ATTACH-016`); other writers of the modifier byte (derive, restore, load) are not read.

So the modifier byte of a charges-only stat Effect grows with each cast and is never removed by an Effect-list remove; the live stat is bounded by the recompute (Medium).

**Confidence.** High for the attachment branch and the add arithmetic: the branch is read whole in the committed listing. Medium that a cast stat spell reaches `R0612` through its Effect's `vt+0x3c`: the per-target route from the cast to the attachment is not read in this experiment. Medium for the cap and wrap at kinds other than 2..5. Medium that the live stat after repeated casts equals a sum: the recompute bounds it, and the writers of the modifier byte other than this arm are not read.

**Unknown.** Settle with the original: cast a charges-only stat spell three times on one target; record the stat and its modifier byte after each cast and after 2000 ticks. Statically: the per-target route from the cast to `R0612`.

## Weapon spells on buildings and kill credit

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-516 | A mage with a castSpell weapon attacking a Building converts action 3 to a cast with no mana charged; `R0002` calls `R0003` except for id 14; a direct-damage payload reaching a Building takes the Building rule. | Medium | ● active (amended) | [EXP-0671](../experiments/EXP-0671-rom1-battle-xp/), **[EXP-0673](../experiments/EXP-0673-rom1-open-unknowns/)** |
| MAGIC-517 | The PointEffect tail copies `[[PointEffect+0x48]+0xc]` to victim `+0x48`; the payload `R0003` builds holds the Spell's id at `+0xc`, so a kill credited after the tail pays the killing spell's own Sphere (Medium). | Medium | ● active | [EXP-0671](../experiments/EXP-0671-rom1-battle-xp/) |

### MAGIC-516

The wrapper `R0002` (23 instructions, whole, `evidence/p1/windows.tsv`) takes the Spell as its receiver (`ecx`) and reads its id byte `+8`; the load of `receiver+4` at `L16088` is stored to a local and not used. It compares the id byte with 0xe (`L06167`, `je` at `L17699` over the call) and otherwise pushes 0, 0, the victim and the attacker and calls `R0003` (`L03044`). The rel32 census of `evidence/p2/callers.tsv` finds two direct rel32 call sites of `R0002`, `L00007` (the action 0xd release) and `L03045` (the fighter strike), and three of `R0003`: `L00008`, `L03043` and `L03044`. Id 14 is applied from the admission `R0268` through `L03027` and `R0269` over the collector list, not from the wrapper (`MAGIC-450`, `MAGIC-403`, `MAGIC-475`); what that list holds for a Building target is unread.

- Conversion. The four-part test at tick phase 0 and phase 5 reads action, weapon, the weapon's Spell and the mage bit; it names no target class (`MAGIC-AUTOCAST-020`, `MAGIC-378`, `MAGIC-409`). An attack order whose target is a Building keeps the Building pointer and copies it to `actor+0x5c` on entering action 3 (`UNIT-STRUCTORDER-062`, Medium for end-to-end admission).
- Mana. The admission `R0268` skips the cost when `actor+0x68` is nonzero, so a weapon cast spends none (`MAGIC-CAST-003`).
- Damage. A direct-damage payload reaching a Building calls `R0653`: with a positive spread `S` and a nonzero building `+44` it returns `B + R(S) - 5`, floored at zero, and reads no kind or resistance (`MAGIC-301`, `UNIT-STRUCTDAMAGE-064`).
- The window of `R0003` (`evidence/p1/listings/w-R0003.txt`, 256 instructions, capped) reaches the build of the 0x60-byte payload at `L19084..L19085` for a Spell whose damage pair sums above 0 (`L05186`) and whose id is not 6 or 0xb (`L05083`, `L05084`), the five-way setter switch at `L19086` and the jump to `L14298` at `L14299`; it ends at the cap in the next arm (`L19087`). Its only test of the target is the compare with zero at `L06172` and the `vt+0x1c` size call at `L06145` (`MAGIC-449`); no class test appears in it.
- Older reads. A non-null target of a Distribution 1 spell reaches the PointEffect constructor `R1046` from the suffix `L14298` with no class test in the target operand census of `R0003` (24 operands: 7 in the prelude, 15 in arms, 2 in the suffix; `MAGIC-450`). The PointEffect tick has a Building-capable arm: for a target whose `vt+0x2c` is false and `vt+0x34` true it calls the child's `vt+0x3c` at `L05868` with no owner test (`MAGIC-483`, `MAGIC-404`), and the child's slot is `R0564`, which reaches `R0653` and clamps and notifies only for positive damage (`UNIT-STRUCTDELIVERY-065`). The payload holds the Spell's id at `+0xc` and the caster at `+0x44` (`MAGIC-DMG-005`, `MAGIC-300`).

**Extends.** `MAGIC-450`, `MAGIC-483`, `MAGIC-403`: those cards read the three callers, the target operand census of `R0003` and the PointEffect tick arm for a `vt+0x34` target; this card adds the wrapper window, the two direct call sites by census, and the weapon-cast conversion for a Building target.

**Confidence.** High for the wrapper body and the two direct rel32 call sites (whole window, rel32 census; a register-held call is outside the census, `MAGIC-450`). Medium for the composed chain: no cell of the chain was read for a Building target end to end, the weapon's Spell id for shipped mage weapons is not read here, and a non-damage Spell has other effects.

**Unknown.** Which target classes return true from `vt+0x2c` and `vt+0x34` (`MAGIC-483`), and whether a Building does; whether the arms of the single-target ids read the target class. Settle with the original: a mage with a Staff strikes a Building; record the building health word and the mage's mana word `+0x9a` before and after one cast.

**Amended.** `MAGIC-528` reads the `vt+0x2c` and `vt+0x34` targets of the four Building vtables, and `MAGIC-531` composes the four shipped weapon spell ids against a Building; the targets of `+0x2c` and `+0x34` are equal to the targets `UNIT-STRUCTREACH-063` reads as false and true for `R0492` (Medium).

### MAGIC-517

The PointEffect tail at `L19088..L19083` stores the recorded caster at victim `+0x40` and a byte read from `[[effect+0x48]+0xc]` at victim `+0x48` (listing of the older read, cited by `MAGIC-ATTRGATE-118`). `PointEffect+0x48` is its inner Effect (`MAGIC-213`). The store census of `evidence/p2/dispstores.tsv` (zone `L05293..L06644`, 9 stores of displacement 0x48) and `evidence/p4/dispstores.tsv` (zone `L06644..L17261`, 9 stores) lists a register-valued byte store at `L19083` and one at `L05470` (the AreaEffect tail, `MAGIC-ATTRGATE-118`); the resolver kind store of `MAGIC-473` is `L19082`. Outside both zones the census counts 143 further hits (161 in the section, 18 inside the two zones), not classified.

- The byte. The payload `R0003` builds holds the Spell's id at `+0xc` and the caster at `+0x44` (`MAGIC-DMG-005`; the committed window of `MAGIC-516` shows the stores `L19089..L19090` and `L19085`). `MAGIC-483` calls that object the PointEffect's DirectDamage child; the tick reads `[[this+0x48]+0x44]` for the caster and copies `[[this+0x48]+0xc]` to `victim+0x48` (`MAGIC-217`, `MAGIC-483`). The AreaEffect tail's `L05470` copies `unit+0x48 = inner+0x0c`, read as the inner Token id (`MAGIC-445`, `MAGIC-AREASOURCE-161`, `MAGIC-LIGHTDARK-044`). `MAGIC-ATTRGATE-118` names the write "actual-id" and states that the overwrite is normally reached for shipped direct-damage PointEffects.
- Reach. The PointEffect tail is entered only for a recorded caster and `PointEffect+0x41 != 0` (`MAGIC-ATTRGATE-118`), after the credit block of `MAGIC-483`. Whether a Building victim has `vt+0x2c` true, and so whether it gets a tail write, is unread (`MAGIC-516`).
- Kill. The kill award reads the victim byte as a Spells row id and pays that row's Sphere (`MAGIC-473`). A kill whose last write to `victim+0x48` is the resolver store `L19082` pays Sphere 1 for kinds 1..5; a kill credited after the tail store `L19083` or `L05470` pays the Sphere of the Spells row whose id the effect holds, the killing spell's own row.

**Amends.** `MAGIC-473`: its sentence "kinds 1..5 pay the Fire slot" holds for a kill whose last write to `victim+0x48` is the resolver store `L19082`; the tail store `L19083` or `L05470` replaces it with the spell id when it runs.

**Confidence.** High for the census rows and the tail's copy from the earlier listing. Medium for the byte being the spell id: it composes High and High / Medium reads (`MAGIC-DMG-005`, `MAGIC-483`, `MAGIC-ATTRGATE-118`, `MAGIC-445`); the object stored at `PointEffect+0x48` is identified by `MAGIC-483` and `MAGIC-TARGETID-182` and not by a listing of the PointEffect constructor `R1046` path.

**Unknown.** Settle with the original: a mage with known Fire and Water experience kills a unit with a Water point spell; record both schools' experience before and after the kill.

## Cast approach, spell-weapon release and the dead list

Evidence is a static read of `rom.exe` (one image, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` on both roots) in committed listings of earlier experiments and in the windows of `experiments/EXP-0675-rom1-magic-revisits/evidence/`. No original run was made.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-538 | A kind-8 cast approaches through R0042 and R0043 toward target ord+0x28, a kind-9 cast through R0087 and R0178 toward cell ord+0x3c, both with reach ord+0x14; only the actor path's four bodies store mover+0x7c. | High / Medium | ● active | [EXP-0675](../experiments/EXP-0675-rom1-magic-revisits/) |
| MAGIC-539 | Control Spirit walks its corpse list from [list+4] along next links, taking the first stage-2 actor whose Position word +2 equals the target cell's; no match returns with no store; radius 0 fails on a blocked or held cell. | High / Medium | ● active (amended) | [EXP-0675](../experiments/EXP-0675-rom1-magic-revisits/) |
| MAGIC-540 | A spell-weapon release tests the weapon and caster only; its return is ignored and every path enters recovery; phase 5 and 7 hold progress until recovery ends; a dead, removed or distant target is passed as is. | High / Medium | ● active | [EXP-0675](../experiments/EXP-0675-rom1-magic-revisits/) |
| MAGIC-541 | A kind-8 cast at a dead or off-map target proceeds, a distant one is approached; a blocked Teleport cell leaves the caster in place; a mana refusal retries until ord+0x15 > 2 with completion 1. | Medium | ● active (amended) | [EXP-0675](../experiments/EXP-0675-rom1-magic-revisits/) |

### MAGIC-538

The executor `R0016` (committed listing `EXP-0385` `order-machine-R0016-body.txt`) passes the aim as follows.

- Kind 8: `L00108` loads `ord+0x28`; `cmp esi, ecx` at `L06104` with `je L06105` sends a self target to the install. Otherwise the gate `R0041(actor, ord+0x28, ord+0x14)` runs at `L00742`; on a zero result (`test eax, eax`, `jne L06105` not taken) `L19323` reloads `ord+0x28` and `L06107` calls `R0042(actor, ord+0x28)`.
- Kind 9: `L05042` loads the reach byte `ord+0x14` and `L19324` the cell word `ord+0x3c` for the gate `R0086(actor, cell, reach)` at `L06108`; on zero (`je L19325`) `L19326`/`L19327` reload the same two fields, `L19328` jumps to `L14189`, and `L06112` calls `R0087(actor, ord+0x3c, ord+0x14)`. `L04577` then stores `actor+0x54 = 1`.

`R0042` (whole body to `ret 8` at `L19329`, `EXP-0386` `pursue-oop-R0042-body.txt`) loads the reach byte from `ord+0x14` at `L00579` and calls `R0043(actor, target, reach)` at `L06113`. `R0087` (`EXP-0498` `disasm-walk-face-helpers-R0087.txt`, `R0087..L15098`) stores `mover+0x6c = 1` at `L19330`, compares `mover+0x74` with the cell at `L19331` (`je L19332`) and on a difference stores `mover+9 = 0xff` at `L05754`, then calls `R0178(actor, cell, reach)` at `L06117`. Here mover is `[actor+0x154]` and the order record `[actor+0x158]`.

Stores of the four bodies (`evidence/q1/stores.tsv`, generated by `stores.awk` with the last load of each base register):

| body | mover `[actor+0x154]` stores | other stores |
|---|---|---|
| `R0042` | none | `ord+9 = 3`, `ord+0x15` (al) off centre; `actor+0x54 = 1` |
| `R0087` | `+0x6c = 1`; `+9 = 0xff` when `+0x74` differs from the cell | `ord+9 = 3`, `ord+0x15` (al) off centre; `actor+0x54 = 1` |
| `R0178` (to `ret 0xc` at `L19333`) | `+0x78` (`L02022`, `L19334` = 0), `+0x90` (`L06947`, `L00457` = 1), `+0x74` word (`L06998`), `+0x76` word (`L06957`, `L01721`), `+0x98 = 1` (`L01720`), `+9` (`L14688` = 0, `L02021`) | actor dwords `+0x17c..+0x18c` (`L19335..L19336`); `ord+8` = 0xa or 0 (`L13340`, `L13496`) |
| `R0043` (to `ret 0xc` at `L19337`) | `+0x78` (`L13303`, `L01906`), `+9` (`L01892` = 0xff, `L01900`, `L02020`, `L01919`), `+0x8a` word (`L13285` = 0xff, `L13287`), `+0x76` (`L16420`, `L16421`, `L13297`), `+0x8c` (`L01893`, `L19338`, `L13299`), `+0x74` word (`L13298`), `+0x98 = 1` (`L00161`), `+0x7c` (`L01899`, `L18283`), `+0x94` and `+0x96` words (`L01905`, `L19339`), `+8` word (`L08471`) | actor dwords `+0x160..+0x170` and `+0x17c..+0x18c`; list nodes through `actor+0x15c` (`L19340..L19341`) |

The point path stores no `mover+0x7c`; the actor path stores no `mover+0x6c` in these bodies. The meaning of the stored values is the older claims': `mover+0x7c` is the target pointer (`MAGIC-239`, `AI-413`), `+0x8a` the route count (`AI-413`), `+0x78` and `+9` the refresh counters (`AI-417`), `+0x90` the walk flag (`MOVE-182`, `MOVE-183`), `+0x98` the route-failure flag (`AI-543`).

**Confidence.** High for the operands each arm passes and for each listed store with its base: whole committed bodies, base registers taken from the last load in the same listing. Medium for "only the actor path's four bodies store `mover+0x7c`" as a statement about the approach as a whole: stores in the callees (`R0053`, `R0055`, `R0039`, `R0040`, `R0056`) are outside the four bodies, and which branch runs on a given pass is not traced.

**Unknown.** The values of the register-sourced stores beyond the older claims' readings. Settle with the original: order a book cast at a distant cell and one at a distant creature, and record `mover+0x6c`, `+0x74`, `+0x7c`, `+9` and `+0x90` on the first approach sub-tick.

### MAGIC-539

The Control Spirit arm `L05128` (window `w-L05128-multi`, `evidence/n1/`) searches as follows.

- List. `L19342..L07736`: with `[[L00285]+0x14]+0xc` nonzero the list passed is that value + 4, else 0. `R0028` (`w-518160`, `evidence/n2/`) stores the list, takes `[list+4]` through `L08089` (`w-L08089`) as the cursor, and on a nonzero cursor calls `R1334`, which advances the cursor to the node's next link before returning the node's element (`SAV-GRPMUTATE-569`). `R0029` (`w-R0029`) repeats `R1334` while the cursor is nonzero and returns 0 at the end. The walk starts at the node `[list+4]` (the head word of the list layout `ITEM-CONT-004` describes) and follows the next links. With the container word zero, `L08089` loads from address 4; whether that word is ever zero during a cast was not read.
- Test. Per element (`L19343..L19344`): `cmp edx, 2` on stage byte `+0x13c` with `jne L19345`; then `R1146` (`w-544680`) compares word `+2` of the target cell key with word `+2` of the element's Position `[elem+0x10]` (`cmp ax, word ptr [edx+2]`, `sete cl`); a zero result (`je L19345`) continues. The first element passing both tests is kept (`L19346`) and the walk stops (`jmp L19347`). Health is not tested.
- No corpse. `cmp dword ptr [ebp-0x68], 0` at `L19347` with `jne L19348`; a zero result reaches `jmp L05879` at `L19349`. `L05879` (`w-L05879`) restores the exception frame and returns `ret 0x10`. Between the loop and the exit the arm stores nothing but frame locals. The mana paid at admission is not refunded there (`MAGIC-406`).
- Radius zero. Placement `R1145(x, y, 0)` makes one exact-cell test with `R1287` against the block byte and occupancy (`TRIG-MAPORD-110`, `TERR-228`, `MOVE-120`). A stage-2 corpse has released its cells (`HERO-DEATH-026`), so a living actor on the corpse's cell, or a block bit the new actor's mask shares, fails the placement, which deletes the new actor with the corpse already consumed (`MAGIC-251`).

**Confidence.** High for the walk starting at `[list+4]` and following `R1334`'s link, the two tests, the first-match stop and the no-corpse exit: whole bodies of the iterator, the compare and the exit, and the arm window. Medium for the radius-zero blockers, which compose `TRIG-MAPORD-110`, `TERR-228` and `MOVE-120` (High / Medium each) without a re-read of `R1287`, for `+4` being the head word, and for the list identity as the dead list, which is `MAGIC-251`'s.

**Unknown.** Whether the container word is ever zero during a cast. Settle with the original: cast Control Spirit from a scroll at a cell holding two stage-2 corpses whose Position words match, and at a cell where a living unit stands on a corpse; record which corpse becomes stage 5 and whether the Ghost appears.

**Amends.** `AI-948` and `AI-983`: `L08089`, `R0027`, `R0028` and `R0029` are read (`w-L08089`, `w-518150`, `w-518160`, `w-R0029`); `MAGIC-251`: its Unknown on placement at radius zero is narrowed at Medium. **Extends.** `MAGIC-251`.

**Amended.** `UNIT-260` narrows the Unknown on the container word: the game data load stores the list object built by `R0120`, or 0 on the arm that skips the constructor (condition unread), at `L22079` (that the stored-to object is the session object's `+0x14` target is not read), and the phase-12 pass `R0860` tests the same word for zero (`L22080`) before it walks the list (Medium).

### MAGIC-540

Committed listing `EXP-0595` `generated/run1/actor-tick.txt` (`L19350`..`L04544`). No window of this experiment.

- Spell-weapon release. At a blow countdown reaching zero (`L13484`..`L05338`: `sub` 1 from byte `actor+0x6c`, `movsx`, `test` / `jne L05339`), action 3 (`cmp [actor+0x54], 3` / `jne L05242`) tests three things only: a worn weapon `actor+0x74` nonzero (`L18547`, `je L05241`), `R0408(weapon)` nonzero (`L18548`, `je L05241`) and `R0442(actor)` nonzero (`L18549`, `je L05241`). All three take the conversion: `actor+0x64` = weapon `+0x80`, `actor+0x68` set and action 0xd (`L19351`..`L15270`). Any failure is the melee call `R0001(actor, actor+0x5c)` (`L00006`). Action 0xd then calls `R0002(Spell, actor, actor+0x5c)` (`L14302`..`L00007`) and action 0xe `R0003` with the cell bytes `+0x60`/`+0x61` (`L19352`..`L00008`). None of these instructions reads the target's health, owner, map bit or distance.
- The application's result is not tested. Both calls continue at `L06168`, which tests only `actor+0x68` for the item cleanup, and every path reaches `mov [actor+0x58], 7` at `L05340`. A refused application (a null target for unit distribution, a Heal target at or below -10, `MAGIC-404`) therefore enters recovery exactly as a delivered one.
- Busy and recovery. Admission `R0268` returning 0 jumps to `L14659` with no phase store (`L19353`..`L04576`); a nonzero return stores `actor+0x136` = 0, phase 5 and the countdown from `actor+0x134` (`L14660`..`L04379`; the second install at `L14666`..`L04380` adds a frame term). Recovery decrements `actor+0x6c` (`L04543`..`L04384`); `test` / `jne L14659` (`L19354`, `L19355`) waits until zero, then stores phase 0 (`L08584`) and `actor+0x136` = 1 (`L04544`). The executor's progress 1 and 2 slot clears progress only when `ord+0x15` > 2 and `actor+0x136` is nonzero (`AI-350`, `AI-666`), so phase 5 and phase 7 both hold progress and keep the executor from loading a new pending order (`AI-356`); an admission refusal leaves `actor+0x136` as it was and the progress exit follows the counter (`MAGIC-340`'s retry).
- Target states, composed. Killed: no read route clears the caster's `actor+0x5c` when the victim dies (`AI-636`) and a dead actor keeps its owner (`AI-640`), so the release passes the corpse to `R0002`; the per-spell predicates then decide (`MAGIC-404`: unit virtual `+0x2c` returns 1 without testing health). Removed from the map: departure `R0121` unlinks the actor and sets off-map bit 8 without a reference sweep (`MOVE-136`, `AI-666`), so the pointer stays in `actor+0x5c`. Out of reach: no distance test lies between the approach stop and the release (`MAGIC-410`), and `R0003` uses the target's current Position (`MAGIC-404`), so the effect is placed at the target wherever it stands.
- The two callees left unread elsewhere: `R0930` lies under the loaded-cast helper `R0014` (`R0929(actor+0x7c, item)`, `MAGIC-405`), the container insertion of `ITEM-CONT-004` and `ITEM-WHOLE-128`, so a cut scroll cast puts the item back into the caster's container; `R1133` is named unread by `MAGIC-404`; this card did not read it, no call of it lies in the arm window of `MAGIC-539`, and `MAGIC-251` finds no call of it in the arm's callee closures. `R0930` is read as an `AddTail` of the item by `ITEM-CONT-004`; that it lies under `R0014` is `MAGIC-405`'s reading (Medium).

**Confidence.** High for the tick instructions, compares and jumps cited. Medium for the target-state outcomes: they compose `AI-636`, `AI-640`, `MOVE-136` and `MAGIC-404` (High / Medium each), the per-spell application bodies are not all read, and whether a removed actor's object is freed while a caster still holds it was not read.

**Unknown.** Settle with the original: a hero with a spell weapon attacks a monster; during the wind-up (a) another unit kills the target, (b) a script removes it, (c) it walks out of reach; record `actor+0x54`, `+0x58`, `+0x5c`, `+0x6c`, `+0x136`, `ord+0x08`, `ord+0x09` and the target's health and map bit at the release tick and the next three ticks.

**Amends.** None. **Extends.** `MAGIC-403` (the release's ignored return), `MAGIC-404` and `MAGIC-405` (their unread callees), `AI-666`, `AI-667`, `AI-678`, `MAGIC-406`, `MAGIC-407`, `MAGIC-409`, `MAGIC-410`.

### MAGIC-541

Composed from published claims and the tick lines `MAGIC-540` cites; no window of this experiment.

- Executor. Row 8 (kind 8) tests position against `ord+0x28` at distance `ord+0x14`, casts when in position and otherwise approaches through `R0042` (`AI-350`, `MAGIC-538`); a kind-8 repeat calls the range gate at progress 0 and no HP or sight test gates it (`MAGIC-428`). A dead target is therefore cast at like a living one; an out-of-range target is approached, the order staying (`MAGIC-340`); a target removed from the map keeps its pointer in the order and actor fields, since departure sweeps no references (`MOVE-136`). The admission callees test no range or sight (`MAGIC-348`, Medium).
- Application. The release ignores the application's return and every path enters recovery (`MAGIC-540`); per-spell predicates decide delivery: Heal skips a target at or below -10 health, the unit virtual `+0x2c` returns 1 without testing health, a null target with unit distribution reports and exits (`MAGIC-404`). Mana was paid at admission and no release path refunds it (`MAGIC-406`).
- Blocked landing cell. The Teleport arm of `R0003` calls `R1055` at `L16009` and ignores its result; `R1055` returns before any Position store when the destination footprint test in plane `+0x20000` or `R0048` with flag 1 vetoes, so the caster stays where it stood, and the arm still requests the 0x20 update `R0059(actor, 0, 0x20)` (`MAGIC-TELEPORT-356`). The cell chosen at the menu: no occupancy test was found in the read hover gate (a fog aggregate, `TERR-CLICK-262`), the click body (`MENU-CAST-153`) or the coordinate builder (`MAGIC-TELEPORT-365`).
- End of the mana retry. Admission `R0268` refusing jumps to `L14659` with no phase store (`L19353`..`L04576`), so phase stays 0 and the cast arm re-runs admission on every actor tick while action 0xd or 0xe stays. The executor's progress 2 slot counts `ord+0x15` and clears progress when `ord+0x15` > 2 and `actor+0x136` is nonzero (`AI-350`, `MAGIC-340`). The byte is 0 from an admitted pass (`L14660`) and is set to 1 at the end of recovery (`L08584`, `L04544`; read earlier in `AI-354`, `AI-890`, `MAGIC-311`) and by the cancel routine `R1380` (`L16092`, `L16093`, `MAGIC-378`, `AI-503`). So after a completed earlier cast the retry ends on the third executor pass and a manual order is not kept (`MAGIC-340`); with `ord+0x60` nonzero a creature's order stays armed and is installed again (`MAGIC-240`).

**Confidence.** Medium: composed from `MAGIC-340`, `MAGIC-428`, `MAGIC-404`, `MAGIC-406`, `MAGIC-TELEPORT-356` (High / Medium each), `MOVE-136` and the tick lines of `MAGIC-540` (High). The per-spell application bodies are not all read, and no native pass was observed. Whether the target object is freed while the caster holds its pointer after a kill or removal is not read (`MAGIC-428`, `MAGIC-540`); a repeat at a torn-down target is Unknown.

**Unknown.** Whether the target object is freed while the caster holds its pointer after a kill or removal is not read (`MAGIC-428`, `MAGIC-540`); a repeat at a torn-down target is Unknown. Settle with the original: book casts at (a) a unit that dies during the wind-up, (b) a Teleport cell a unit then occupies, (c) with mana one below the cost; record `ord+0x08`, `ord+0x09`, `ord+0x15`, `actor+0x54`, `+0x58`, `+0x136`, Position and mana per tick until the order changes.

**Amends.** `MAGIC-340`: the completion byte `actor+0x136` is set to 1 at the end of recovery (`L08584`, `L04544`, as `AI-890` reads), which the clause "set at phase 7" abbreviates; the cancel routine also stores 1; the retry clause otherwise stands. **Extends.** `AI-527`, `AI-617`, `MAGIC-348`, `MAGIC-428`, `MAGIC-TELEPORT-356`, `MAGIC-TELEPORT-365`, `MENU-CAST-153`, `TERR-CLICK-262`.

**Amended.** By `MAGIC-660`: the Unknown on whether the target object is freed while the caster holds its pointer is narrowed: the death and departure routines cited free nothing; the deleting wrapper `R1388` deletes the object through slot `+4` with flag 1 and calls the free, which reaches `HeapFree` or an unread branch.

## A kind-8 cast whose target dies, departs or is deleted (EXP-0699)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-660 | `R1388` deletes an actor through slot `+4` with flag 1, which reaches `HeapFree` or an unread branch; the death and departure bodies read free nothing (Medium: no call census). | High / Medium | ● active | [EXP-0699](../experiments/EXP-0699-rom1-div-fresh3-b/) |

### MAGIC-660

Listings `evidence/n1/listings/w-R1388.txt`, `w-R2195.txt`, `w-R1121.txt`, `evidence/n2/listings/w-R2201.txt`,
`w-L21459.txt`, `w-L11036.txt`; tables `evidence/n1/tables.tsv` (slots 0 to 2 of the three actor vtables as decoded
target addresses) and `evidence/n3/iat.tsv`. Older claims used (`older-claims.tsv`): `MAGIC-541`, `MAGIC-569`,
`MAGIC-540`, `AI-640`, `AI-1291`, `AI-1114`, `AI-1111`, `PARTY-038`, `AI-573`, `SAV-1238`, `PARTY-ENDCULL-026`,
`PARTY-042`, `SAV-1387`, `HERO-DEATH-026`, `HERO-DECAY-069`.

- Wrapper. `R1388(actor)` calls `R2059` with its argument (`L21460..L19389`). When the argument is not null
  (`cmp dword ptr [ebp - 4], 0` / `je L21461`, `L21462`, `L21463`) it pushes 1 and calls the object's slot `+4`
  (`L21464..L21465`); it ends with `ret 4` at `L21466`.
- Slot `+4`. Index 1 of the three vtables `L00001`, `L00003`, `L00002` is `R2201`, `R2195` and
  `L21459` (`tables.tsv`); other classes reaching `R1388` are not enumerated. Each calls a destructor body (`R1136` at `L21467`, `R2196` at `L21468`,
  `R0982` at `L21469`), tests bit 0 of its argument (`and eax, 1` / `test eax, eax` / `je` at `L21470..L21471`,
  `L21472..L21473`, `L21474..L21475`) and, when it is set, calls `R1121(this)` (`L21476`, `L21477`,
  `L21478`).
- Free. `R1121` pushes its argument and calls `R0525` (`L21479`, `L21480`), the one-call wrapper of
  `L11036` (`AI-573`). `L11036` returns at once for a null block (`test esi, esi` / `je L21481`, `L21482`,
  `L21483`). Otherwise, after `L11040(9)` (`L11041`), it calls `L21484` (`L21485`): a nonzero result passes
  the block to `L21486` (`L21487`); zero calls the import slot `[L21488]` with `([L21489], 0, block)`
  (`L21490..L21491`), which `iat.tsv` names `KERNEL32.dll` `HeapFree`. `L21484`, `L21486`, `L11040` and
  `L21492` are not read.
- Composition. The death path stores action 0x10 at the teardown, and the reap appends the actor to the dead list
  without calling `R1388` (`AI-640`); its stay there until a SAVE is `SAV-1238` (Medium / Unknown). The departure
  `R0121` unlinks the actor and sets bit 8 of its `+0x4c` (`AI-1291`). `R1388` has two rel32 sites, the
  mission-end discard and the group conversion (`AI-1114`, `AI-1291`); the Group destructor (`AI-1111`) and the
  session teardown (`SAV-1387`) also delete actors and are not censused. A kind-8 order keeps `ord+0x28`, the release
  reads `actor+0x5c` as it stands (`MAGIC-569`, `MAGIC-540`), and no read routine sweeps either (`AI-1291`). In the
  bodies read, a target that dies or departs is therefore not freed while the caster holds it, and the armed cast
  proceeds at it as `MAGIC-541` composes (Medium: no call census; the reap's other callees are not followed); a target
  deleted through `R1388` reaches `HeapFree` or an unread branch (`L21484`, `L21486`) while the caster's pointer
  stays.

**Confidence.** High (bodies, import) for the instructions of the six bodies, the three slot targets and the import
name. Medium (composition): the branch through `L21484` and `L21486` is unread; deletions outside `R1388` (the
Group destructor `R2061`, `AI-1111`; the session teardown, `SAV-1387`) and calls of slot `+4` not through `R1388` are not
censused; the dead-list stay is `SAV-1238`'s Medium / Unknown.

**Unknown.** What the caster does on a pass after its target's block is freed. Settle with the original: a computer
mage casting a kind-8 spell at a unit of a group that a script converts (`R0067`), and separately at a unit killed
during the approach and at one a script takes off the map; log `ord+0x08`, `ord+0x28`, `actor+0x54` and `actor+0x5c`
per tick from the order to the first pass after the event.

**Amends.** `MAGIC-541` and `AI-1291`: their Unknown on whether the target object is freed while the caster holds its
pointer is narrowed: the death and departure routines they cite free nothing, and the deleting wrapper frees the
object through slot `+4` with flag 1. **Extends.** `PARTY-038`, `AI-573`, `AI-1114`, `PARTY-ENDCULL-026`,
`PARTY-042`, `SAV-1387`, `AI-1111`; the dead-list stay is `SAV-1238` (with `HERO-DEATH-026`, `HERO-DECAY-069`).

## Staged stage timing, poison on a body and Heal at a hostile unit

Evidence is a static read of `rom.exe` (one image, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` on both roots) in the windows of `experiments/EXP-0650-rom1-fidelity-unknowns/evidence/nav/` and in committed listings of earlier experiments. No original run was made.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-463 | A staged AreaEffect built in a world step's actor pass is first driven in a later step's area pass: stage k on relative step 1 + 3k (Medium); a DirectDamage occupant loses health in the stage call (Medium). | High / Medium | ● active (amended) | [EXP-0650](../experiments/EXP-0650-rom1-fidelity-unknowns/) |
| MAGIC-464 | A body's attachments tick before the health branch, so poison keeps lowering a fallen unit's health; health at or below -10 sets action 0x10 only after the death countdown ends. | High / Medium | ● active | [EXP-0650](../experiments/EXP-0650-rom1-fidelity-unknowns/) |
| MAGIC-465 | A hero mage's book Heal at a hostile Player's unit has paid mana at admission and, when `ebp-0x10` is 0, trains the school before the per-id dispatch; the Heal arm's diplomacy test then skips the heal (Medium). | High / Medium | ● active (amended) | [EXP-0650](../experiments/EXP-0650-rom1-fidelity-unknowns/) |

### MAGIC-463

Listings `evidence/nav/p1/q2-world-step-R0193.txt`, `evidence/nav/p1/q2-area-ctor-R0652.txt`, `evidence/nav/p3/q2-area-register-L06148.txt`, `evidence/nav/p4/q2-area-register-L17873.txt`; the area pass, list and occupant apply rows are EXP-0332 `evidence/world-entities.txt`, `evidence/area-list-tick.txt`, `evidence/area-list-append.txt` and `evidence/area-apply.txt`.

- World step `R0193` increments its counter `+4`, calls `R0191`, the area pass `R0426` (`L01866`), the actor pass `R0427` (`L01867`) and `R0611` with the counter. `R0426` walks the entity list and then calls `R0641` (`L03066`), which calls each area entry's `vt+0x18` (`L03082`); EXP-0332 `area-list-tick.txt`, `area-list-append.txt`.
- The cast applies inside the actor pass: the actor tick calls `R0003` (`MAGIC-TELEPORT-370`, `MAGIC-450`). Its AreaEffect constructor `R0652` (called at `L03047`) calls `L05979`, stores `+0x44`, `+0x48` = 0, `+0x49`, `+0x4b` = 0 and `+0x4c` = 0, and returns (`L17874`) without a driver call. The rows `L03047..L17875` hold no `vt+0x18` call. The list append is `R0647` (EXP-0332); its caller for this spell is not read.
- The driver at `R0629` calls `R0639` when `R0631` is nonzero (`L17876..L05351`). Stages run on driver calls 0, 3, 6, ... (`MAGIC-AREAPULSE-037`). Counting the applying step as 0, stage k runs on step 1 + 3k (Medium).
- Each accepted cell's occupant goes to `R0267`. For effect byte `+0xc` = 2 it calls `R0564` at `L16318` on a scaled copy; for other ids, Fire Sacrifice (4) among them, it calls the effect object's `vt+0x3c` at `L05413` (EXP-0332 `area-apply.txt`, `L17877..L05419`). Fire Sacrifice builds a DirectDamage (`MAGIC-302`); that its `vt+0x3c` writes health in the stage call is not read. Acid Stream's stage 0 is the target cell (`MAGIC-RING-048`). Meteor Storm's first accepted stage is the first whose cell passes the interior gate (`MAGIC-093`). Consecutive stages, accepted or not, run 3 steps apart; accepted stages need not be consecutive.

**Confidence.** High for the step order, the constructor and the driver branch read whole. Medium for step 1: the caller of the list append `R0647` for this spell is not read, so a registration that drives the entry at once is not excluded. Medium that a Fire Sacrifice occupant loses health in the stage call: the `vt+0x3c` body of the DirectDamage object is not read. Medium for Meteor Storm and Acid Stream health writes: their inner Effect classes are not read.

**Amends.** `MAGIC-AREAPULSE-037`, `MAGIC-RING-048`: stage 0 runs on the step after the applying step, not on it (Medium).

**Amended.** By `AI-870`: the caller of the list append `R0647` for this arm is `R1113` at `L05395`, a list append with no drive call in the instructions read (the callees `L18244`, `R0540`, `R2248` and the arm at `L03053` are unread); the DirectDamage `vt+0x3c` body `R0564` is read and subtracts health in the stage call, with the slot identity taken from `UNIT-AREADIRECT-072`.

**Unknown.** Settle with the original: cast Fire Sacrifice beside a unit and record the world counter (`+4` of the step object) on the step whose actor pass applies the cast and on each step the unit's health word changes; repeat with Acid Stream and Meteor Storm.

**Amended.** By `AI-922`: the registration at `L05395` only appends a node (callees of `R0651` read); the drive by `vt+0x18` is the area pass `R0426` in the next world step. That the registration list is the walked list is Medium.

### MAGIC-464

Actor tick rows of EXP-0163 `evidence/listing-actor-tick.txt` (`L17878..L04388`).

- Action 0x10 skips the whole tick (`L05756..L09290`). Otherwise the attachment loop calls each attachment's `vt+0x38` (`L16462`) before the health load at `L04397`.
- Health at or below 0 (`L04385`): `actor+0x50` = 0 and `actor+0x54` = 0. On the first such tick (corpse byte `+0x13c` zero) it sets `+0x13c` = 1, calls `R0014`, halves `+0xbe`, stores `+0x6c` = `vt+0x6c()` - 1 and notifies with 0x409, then leaves (`L17879..L04560`). On later ticks it decrements a positive `+0x6c` and leaves (`L16842..L04561`).
- With `+0x6c` at or below 0: byte `+0x4a` above 1 stores health -1000 (`L04398`); then health at or below -10 stores `actor+0x54` = 0x10 and calls `R0208` (`L04387..L01924`). Above -10 nothing is stored.
- Composed with Poison Cloud: id 8 subtracts its scaled magnitude with no health floor on admitted timer calls, admitted by the old counter modulo 8 (`MAGIC-302`, `MAGIC-304`). For an attachment whose counter is at least 30 at the first call and that no cloud pulse refreshes, 3 or 4 of 30 calls lower health (phase of the counter), by the same amount each, and the count stays 1; a smaller counter or a refresh changes both (Medium). At the call where health first reaches -10 or below, under the same conditions, the attachment count is still 1. Action 0x10 follows on the first tick after the countdown ends with health at or below -10; the terminal loop then stores 1 into each attachment's counter and calls its timer (`MAGIC-399`), which marks it for retirement; its removal after action 0x10 is unread.

**Confidence.** High for the listed branches (one committed body read in this range, one image). Medium for the per-call values: the counter phase and remaining count, cloud refreshes, the magnitude after power and resistance, the countdown from `vt+0x6c`, the byte `+0x4a` and the body of `R0208` are not read here.

**Unknown.** Settle with the original: poison a unit with Poison Cloud, bring it to -3 health with a blow outside the cloud, and record its health word, the attachment count and `+0x6c` after each of the next 30 timer calls and on the tick its action becomes 0x10.

### MAGIC-465

Listings `evidence/nav/p1/q4-apply-prelude-R0003.txt` and `evidence/nav/p1/q4-heal-arm-L17705.txt`.

- Prelude. `R0003..L02776` has no branch to the epilogue. With `ebp-0x10` zero and caster `+0x68` zero (`L05223..L17880`) it calls the caster's `vt+0x68` at `L02776`, the book-cast training call (`MAGIC-TRAIN-018`; it trains only a hero), before the per-id dispatch. The value of `ebp-0x10` is not read.
- Heal arm `L17705`. With target `+0x14` set it reads the diplomacy byte at `session+0xa9c4` + 0x32 × the caster's Player word + the target's Player word (`L17881..L17882`). Low bit 1 stores `ebp-0x48` = 0, and `L17883` then jumps to the epilogue `L05879`. Target health at or below -10, or word `+0x98` zero, also leaves (`L17369..L17884`).
- Otherwise the amount is byte `+0xe` plus `R1715(byte +0xf)`, capped at maximum minus current health (`L17885..L17886`). It stores target `+0x150` = 0, calls `R0671(amount)` (`L03248`) and `R0059(target, 0, +0x150)` (`L03249`). An amount of 0 runs the same two calls.
- Composed with `MAGIC-406` (mana paid at `L05055` on admission; no refund branch read, High / Medium there): a hero mage's book Heal applied at a hostile unit leaves mana lowered by the cost and, when `ebp-0x10` is 0, the school raised by the training award; the target is unchanged (Medium).

**Confidence.** High for the prelude and arm branches read whole. Medium that the hostile case reaches the apply: the order interface and the admission's target tests are not read here, and that a hostile Player's byte has low bit 1 rests on `AI-FILTER-001`'s polarity. The initial value of `ebp-0x48` and the value of `ebp-0x10` are not read.

**Amends.** `MAGIC-302`: the Heal arm's diplomacy test exits on low bit 1 (Medium).

**Unknown.** Settle with the original: a hero mage orders Heal at a living unit of a hostile Player; record the mana word `+0x9a` and the Heal school's experience before the order and after recovery, and the target's health.

**Amended.** `MAGIC-682`: `[ebp-0x10]` is stored 0 for a caster whose `+0x4c` bit 2 is set (`L05222..L21837`), so a book caster with `+0x68` zero makes the training call; the span `L21838..L05223` is this claim's read (with `MAGIC-TRAIN-018`), not windowed in `MAGIC-682`, and the link from the id-6 table entry to the arm is Medium (`MAGIC-404` gives `L03244`).
## EXP-0680 Q1 claims

Evidence is a static read of the EN `rom.exe` (the RU image has the same SHA-256, `evidence/images.tsv`) in the windows of EXP-0680 passes N1 to N3 (`evidence/n1`, `evidence/n2`, `evidence/n3`), with published bodies cited at their grades.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-568 | In R0393 an empty kept list is not tested: the pick falls to the id-28 lookup, so a mage whose kept list is empty casts book id 28 when the book holds it, else the routine returns 0 and engage stores pending 5. | High / Medium | ● active | [EXP-0680](../experiments/EXP-0680-rom1-ai-magic-reads/) |

### MAGIC-568

Listings `evidence/n1/listings/w-R0009.txt` (`R0009..L20078`, 122 instructions, to `ret 8` at `L20079`), `w-R0393.txt` (`R0393..L20080`, 142 instructions, to `ret 8` at `L20081`), `evidence/n1/listings/w-R0394.txt` (`R0394..L20045`, 206 instructions, the window ends at its range end before the routine returns) and `evidence/n3/listings/w-500a4a2.txt` (`R0017..R0903`, 32 instructions to `ret 4`), `w-R0030.txt`, `w-R0031.txt`. Older reads: `MAGIC-AI-012`, `AI-678`, `AI-886`, `AI-1111`, `AI-1094`, `AI-862`, `AI-786`, `AI-785`, `AI-962`, `AI-966`.

- Engage for a member in state 3 (`AI-1111`). `R0009` stores no `actor+0x50`; its own stores are `ord+8` = 5 (`L00018`), `ord+0x0c` = victim (`L00019`) and `ord+0x14` = `actor+0x12c` (`L00159`). Routes: mage bit (`test al, 4` at `L01996`), reach below 2 (`cmp byte [ebp+0x12c], 2` / `jae` at `L20082`, `L20083`) and `[Player+0x28]` zero (`L00660..L05145`) tail-call `R0022` (`L01737`); otherwise the three-slot draw over `ord+0x78`, `+0x7c`, `+0x80` (`L01738..L00611`) calls `R0209` for a hit (`L01739`); otherwise, with the mage bit and `[Player+0x28]` nonzero (`L01740..L20084`), `R0393(actor, victim)` runs (`L05133`) and a nonzero return exits (`test eax, eax` at `L20085`, `jne L20086`); a zero return or no call stores the pending 5 above.
- The chooser. `R0393` stores only `ord+0x60` = 1 (`L06138`). A Mind word above 0x3b (`cmp word [ebx+0x88], 0x3b` / `jle` at `L01768`, `L20087`) and a roll `rand * 100 / [this]` below 0x1e (`L05135`, `jge L05146`) re-enter `R0009` and return 0 (`L01992`, `L20088`). Otherwise ids 1 to 28 (`edi` from 1, `cmp edi, 0x1d` / `jl` at `L05137`, `L14938`) go through `R0017(book, id)` (`L05136`, book `[actor+0x140]`); a null result skips (`L20089`, `je L20090`); a spell whose word `+0x0c` exceeds the actor's word `+0x9a` skips (`L05138`, `jg L20090`); a nonzero byte `+0x0a` skips (`L05139`, `jne L20090`). Each kept spell is appended by `R2213`, which increments the list count at list `+0xc` (`L20091`, `L20092`; `evidence/n2/listings/w-R2213.txt`, 37 instructions to `ret 8`). The count is read at `L20093` and the index is `rand * count / [this]` (`L05140`, `L20094`).
- The empty list. After the loop `esi` still holds the id-28 lookup (`L14940`, the last assignment before `L20095`; the calls that can intervene are `R2213`, which saves and restores `esi` (`L20096`, `L20097`), and the C runtime `rand` at `R0179` (`L17373`), read as `AI-RAND-058`'s `rand`, whose own use of `esi` is not read here). With no kept spell the list head is 0 (`mov ebp, [esp+0x18]` at `L20098`), `cmp ebp, edi` with `edi` = 0 and `je L05149` skip the walk (`L14939`, `L05148`), and `cmp esi, edi` / `je L14943` at `L05149`, `L20099` tests the id-28 result: zero returns 0 (`L20088`), nonzero stores `ord+0x60` = 1 and calls `R0018(actor, victim, esi)` (`L05147`), returning 1. The cost and Defensive tests are not applied to that spell.
- The lookup. `R0017` returns 0 when the id is not below the array count read through `R0030` (`cmp [ebp+8], eax` / `jl` at `L20100`, `L20101`; `R0030` returns `[this+8]`) or when the element's first dword is 0 (`cmp dword [eax], 0` at `L20102`), else it stores the id at `this+0x18` and returns `[element]` (`L20103`). The element address is the result of `R0031` (`L20104`, `L20105`), whose own callee `R2247` was not read.
- The sister chooser. `R0394` keeps a spell with the byte `+0x0a` nonzero (`L20049`, `test al, al` / `je L20106`), cost at most mana (`L17528`) and id other than 6 (`cmp byte [esi+8], 6` at `L17530`), and ends in the same pick (`L17533`, `cmp esi, edi`). Id 6 is looked up first for a damaged actor (`L17518..L18499`) and for a damaged ally (`L17524..L18500`).
- Book of the described member. A book with a restorative spell and no damaging spell keeps nothing in `R0393` if every restorative spell has the byte `+0x0a` nonzero, the reading `R0394`'s opposite test gives; the byte's value for each spell was not read here (`MAGIC-AI-012` reads it as the `Defensive` column). Then the result is the id-28 case above. Id 28 is Slow in the EN spell table (`EXP-0535` `en-spells.tsv`, row 28).

**Confidence.** High for the instructions, compares and jumps cited. Medium for the composed outcome: the Spell byte `+0x0a` per spell, whether the member's book holds id 28 (the Spellbook layout is `SAV-SPELLBK-041`'s), the callee `R2247` and the admission after `R0018` are not read here.

**Unknown.** Settle with the original: a computer-owned mage with a book of Heal only, then Heal and Slow, in combat with Mind above 59; record `actor+0x50`, `ord+8`, `ord+0x60`, `ord+0x14`, `ord+0x28`.

**Amends.** None. **Extends.** `MAGIC-AI-012` (the walk and pick: this card adds the empty-list case), `AI-678`, `AI-886`, `AI-1111` (arm 3, engage), `AI-1094`, `AI-786`, `AI-785`, `AI-962`, `AI-966`.

## EXP-0680 Q3 claims

Evidence is a static read of the EN `rom.exe` (the RU image has the same SHA-256, `evidence/images.tsv`) in the windows of EXP-0680 passes N5, N6 and N8 (`evidence/n5`, `evidence/n6`, `evidence/n8`), with published bodies cited at their grades.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-569 | On the first distant approach pass a kind-8 order is ord+8 = 8, ord+0x28 = target, ord+0x14 = Spell+9 and a kind-9 order is ord+8 = 9, ord+0x3c = cell, ord+0x14 = Spell+9; the mover stores that follow are listed per kind. | High / Medium | ● active (amended) | [EXP-0680](../experiments/EXP-0680-rom1-ai-magic-reads/) |

### MAGIC-569

Listings `evidence/n5/listings/w-R0018.txt` (`R0018..L20107`, 73 instructions to `ret 0xc`), `w-R0209-multi.txt` (`R0209..R0009`, 197 instructions, a jump table inside, window to the end of the routine's range), `w-L15396.txt` (13 instructions to `ret 0xc`), `w-L20058-0.txt`, `w-L20058-1.txt` (the executor from `L20058`; that address lies inside an instruction, so its first lines up to `L20108` are misdecoded and not cited, and decoding is in step from `L20109`; the first window is capped at 256 instructions), `w-R0041.txt` (gate, to `ret 0xc` at `L20110`), `evidence/n6/listings/w-R0086.txt` (gate, `ret 0xc` at `L20111`), `w-R0087.txt`, `w-R0042.txt`, `w-R0043.txt` (247 instructions to `ret 0xc` at `L19337`), `w-R0178.txt` (256, capped) with `evidence/n6/listings/w-548f70b.txt` (`L02021..L20112`, to `ret 0xc` at `L19333`), `evidence/n5/listings/w-R0053-0..4`, `w-R0055.txt`, `w-R0039.txt`, `w-R0040.txt`, `w-R0056.txt`. Older reads: `MAGIC-538` (operands each arm passes and the stores of the four bodies), `MAGIC-240`, `MAGIC-221`, `AI-1091`, `AI-509`, `AI-776`, `AI-543`, `AI-885`, `MOVE-182`, `MOVE-241`, `AI-1049`, `MOVE-SEARCH-001`, `MOVE-TURN-044`, `MOVE-STEP-040`.

Order fields at the executor pass, as the writers leave them.

| field | kind 8 (creature) | kind 9 (cell) |
|---|---|---|
| `ord+8` (pending kind) | 8 (`L00071`) | 9 (`L15272` Fire Ball arm; `L15262` setter) |
| `ord+0x28` | the target object pointer (`L00072`); for a null target the writer calls `R0022` instead (`L00076`) and `ord+0x28` is not stored | not stored by the kind-9 arm or the setter |
| `ord+0x3c` (word) | not stored | the packed cell word `R0019` returns for the victim's position block (`L06081`, `L06082`); the setter stores its stack word (`L20113`, `L20114`) |
| `ord+0x30` | the Spell (`L00073`) | the Spell (`L06097`; setter `L20115`) |
| `ord+0x14` | first the actor's `+0x12c` (`L05169`, `L00074`), then in the shared tail the Spell byte `+9` (`L05040`, `L00075`) | the Spell byte `+9` (`L20116`, `L06084`; setter `L20117`, `L20118`) |
| `ord+0x60` | stored 1 by the callers before the writer (`L06138`, `L06098`) | 1 at `L06098` in the table arms |

Executor and gate. Kind 8 reads `ord+0x28` (`L00108`); a self target takes the install (`cmp esi, ecx` / `je L06105`, `L06104`, `L05041`); otherwise the gate `R0041(actor, target, reach = ord+0x14)` (`L00742`): it turns `R0051` and compares the result with mover byte 0 (`L00577`, `jne` to the zero return), then compares the edge distance `R0036` with the reach (`L00578`, `ja` to the zero return), so a distant target or a wrong facing returns 0 and the pass calls `R0042(actor, ord+0x28)` (`L06107`). Kind 9 passes the cell word `ord+0x3c` and `ord+0x14` to `R0086` (`L06108`): heading `R0089` against mover byte 0 (`L06109`, `jne L20119`), then the byte-pair Chebyshev distance between the actor's position word `[pos+2]` and the cell against the reach (`L20120..L06111`); a distant cell returns 0 and the pass jumps to `L14189`, which calls `R0087(actor, ord+0x3c, ord+0x14)` (`L06112`).

Values after the first distant pass, for an actor standing at a cell centre, an edge distance above the reach and a mover holding its constructor zeros (`MOVE-199`). The context words `ctx+0x585bc`, `+0x585c0` and `+0x585c8` enter only as compares (`AI-1091`) and are not observed. Two cases follow from the route the search returns: R0, an empty route (node count `actor+0x168` = 0), and R1, a non-empty route.

| field | kind 8 at a distant creature (`R0042`, `R0043`) | kind 9 at a distant cell (`R0087`, `R0178`) |
|---|---|---|
| `mover+0x6c` | not stored | 1 (`L19330`) |
| `mover+0x74` (word) | the target's cell word (`L13298`) | the cell word (`L06998`) |
| `mover+0x7c` | R1: the target pointer (`L01899`). R0: the pointer is stored at `L01899` and cleared again at `L18283` after `mover+9` is incremented (`L06963..L18283`, taken when `[pos+2]` equals `mover+0x76` and `mover+0x8c` equals the cell word) | not stored |
| `mover+9` | `0xff` (`L01892`), then 0 (`L01900`); then 1 on R0 (`L02020`) or on R1 when the planner runs (below, `L01919`) | `0xff` (`L05754`) when `+0x74` differs from the cell; 0 after the static search (`L14688`); then 1 on R1 when the planner runs (`L20121..L02021`). R0 returns at `L00457` with `mover+9` = 0 |
| `mover+0x90` | not stored | 0 (`L06947`); 1 (`L00457`) when the actor's position word equals `mover+0x76`, which is R0 |
| `mover+0x78` | incremented (`L13303`); 0 when the planner runs (`L01906`) | incremented (`L02022`); 0 when the planner runs (`L19334`) |
| `mover+0x76` (word) | the first node's word (R1, `L13297`) or the actor's position word (R0, `L16421`) | the same (`L01721`, `L06957`) |
| `mover+0x8a`, `+0x8c` | `+0x8a` 0xff (`L13285`) then the node count (`L13287`); `+0x8c` the cell word (`L01893`, `L19338`, `L13299`) | not stored |
| `mover+0x94`, `+0x96` | cell word and actor position word when the planner runs (`L01905`, `L19339`) | not stored |
| `mover+0x98` | 1 on R0 (`L00161`) | 1 on R0 (`L01720`) |

- The victim-change block of `R0043` (`L01892..L19310`) runs when `mover+0x7c` is not the target pointer (`cmp [mover+0x7c], edi` / `je L19308`, `L13286`, `L19309`); with `mover+0x7c` = 0 it runs. The search then takes the full branch `R0053` (`L01894`) when the word `mover+0x8a` (0xff after the block) is above `ctx+0x585c8` (`cmp edx, eax` / `jg L19316`, `L01896`) and the one-node rebuild through `R0052` (`L13295`) otherwise.
- The planner branch of `R0043` (`L01901`, `R0055(actor, target)`) runs on R1 when the actor's dynamic list `+0x184` is empty or `mover+0x78` exceeds `ctx+0x585c0` (`L20072..L18285`) and mover bytes 0 and 1 are equal (`cmp dl, cl` / `jne L20122`, `L20123`, `L01904`); it is followed by `R0054` (`L01907`, unread here). The point walk's planner call is `L01717` (`L16408` after the dynamic-list block).
- The point walk runs the static search `R0053` (`L06802`) when `mover+0x74` differs from the cell or `mover+9` exceeds `ctx+0x585bc` (`L02023`, `L15400`, `L18828`, `L02024`); the first pass differs.
- A pass at a non-centred position takes none of this: `L01890..L06960` and `L06897..L07002` call `R0039` and return.
- Not tested here: which side of the `ctx+0x585..` compares a given map takes, the node counts the searches return, and the bodies of `R0054` and `R0055`'s callees beyond the stores and calls listed in `AI-1163`.

**Confidence.** High for each stated store, compare and jump (listed instructions in whole windows; `R0178` is the 256-instruction window plus the tail window). Medium for the values on a particular pass: they assume a centred actor, a distant target, constructor-zero mover fields and the branch of the `ctx` compares, none observed.

**Unknown.** Settle with the original: order a book cast at a distant cell and at a distant creature; record `ord+0x14`, `+0x28`, `+0x3c` and the mover words `+0x6c`, `+0x74`, `+0x7c`, `+9`, `+0x90` on the first approach sub-tick.

**Amends.** None. **Extends.** `MAGIC-538` (its Unknown on the values of the register-sourced stores is answered for the listed branches), `MAGIC-240`, `MAGIC-221`, `AI-1091`, `AI-509`, `AI-543`, `AI-885`, `MOVE-182`, `MOVE-241`, `AI-1049`, `MOVE-SEARCH-001`, `MOVE-TURN-044`, `MOVE-STEP-040`.

**Amended.** By `MAGIC-725`: in one EN run a Fire Ball order on a cell 22 cells away gave on its first sub-tick
`ord+8` 9, `ord+0x14` 13, `ord+0x3c` the cell, mover `+0x6c` 1, `+0x74` the previous goal cell word, `+0x7c` 0, `+9` 13
and `+0x90` 0. The distant creature stays Unknown.

## EXP-0680 Q4 claims

Evidence is a static read of the EN `rom.exe` (the RU image has the same SHA-256, `evidence/images.tsv`) in the window of EXP-0680 pass N10 (`evidence/n10/listings/w-L05128-0.txt`, `w-L05128-1.txt`), with published bodies cited at their grades.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-570 | Control Spirit arm: the corpse's health maximum halved toward zero goes to Ghost `+0x96`, `+0x94` with no test or floor in the 209 instructions read, `L05128..L20124` (tail `L05879`, nine callees unread); 0, 1 or -1 gives 0. | High / Medium | ● active (amended) | [EXP-0680](../experiments/EXP-0680-rom1-ai-magic-reads/) |

### MAGIC-570

Listing `evidence/n10/listings/w-L05128-0.txt` (`L05128..L20125`, 209 decoded instructions; the read ends at `jmp L05879` at `L20124` and the three lines after it are not cited). The arm's tail at `L05879` is not in the listing.

- Computation. `movsx eax, word ptr [ecx+0x96]` on the corpse (`L20126`), `cdq`, `sub eax, edx`, `sar eax, 1` (`L20127..L20128`): the signed halving that rounds toward zero. The word goes to the new actor's `+0x96` (`L20129`), and `L16322` copies the new `+0x96` into `+0x94`. The reaction store (`+0x86`) uses the same halving then adds 1 (`L20130..L20131`).
- No test. Between the placement result test (`cmp [ebp-0x78], 0` at `L20132`) and the jump at `L20124` (the instructions read) the only compares are the allocation test `L20133` and none touches the halved value; no store follows to `+0x94` or `+0x96`. The corpse's own `+0x94` (set to `0xd8ef` at `L06173`) is not read.
- Zero case. A corpse maximum of 0, 1 or -1 gives 0 (the halving rounds toward zero) and the Ghost enters play with health 0 and maximum 0. The Ghost row's `+0x4a` cell (slot 0x20) is 2 for Ghost (`MOVE-DOM-028`), the byte `HERO-ZERO-070` reads at `L04425..L04427`; by that claim health exactly 0 is a fixed point of the tick for such a unit (the dying arm is entered and stores nothing). That composition was not re-read here.
- Positive maxima give `floor(max/2)`, so a maximum of 2 or 3 gives 1.

**Confidence.** High for the arithmetic, the stores and the absence of a compare on the value in the 209 instructions read, `L05128..L20124`. Medium for the rest of the arm: its tail at `L05879` and the callees `R0411`, `R0032`, `R0747`, `R0149`, `R0198`, `R0152`, `R0044`, `R0063` and `R0059` are unread, so a later test or floor of the new actor's health is not excluded. Medium for the Ghost's later life at health 0: it composes `HERO-ZERO-070` (High) with the `+0x4a` cell and was not read in the tick.

**Unknown.** Whether a Ghost at health 0 is targetable, acts or counts as alive in any caller (the tick, the targeting filters). Settle with the original: raise a ghost from a corpse of maximum health 1 and record its health, its action and whether it can be attacked over several ticks.

**Amends.** None. **Extends.** `MAGIC-249` (the halving is signed and rounds toward zero; its seven stores are re-read), `MAGIC-250`, `MAGIC-251`, `MAGIC-539`, `HERO-ZERO-070`, `MOVE-DOM-028`.

**Amended.** `UNIT-224` ([EXP-0698](../experiments/EXP-0698-rom1-div-fresh3-a/)): the zero-case sentence (the dying arm stores nothing) holds for movement byte 0 or 1 only; for byte 2 the arm stores health -1000 at the count's end.

## EXP-0680 Q5 claims

Evidence is a static read of the EN `rom.exe` (the RU image has the same SHA-256, `evidence/images.tsv`) in the windows of EXP-0680 passes N13 and N14 (`evidence/n13`, `evidence/n14`), with published bodies cited at their grades.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-571 | A weapon-borne release of a Distribution-not-1 spell is centred on a copy of the victim's Position record, and its facing is the direction from the caster's cell to it; x, y of 0, 0 reach only a null victim. | High / Medium | ● active | [EXP-0680](../experiments/EXP-0680-rom1-ai-magic-reads/) |

### MAGIC-571

Listings `evidence/n13/listings/w-R0002.txt` (`R0002..L20134`, 23 instructions to `ret 8`), `w-R0003-0.txt` (`R0003..L20135`, 176 instructions, the prologue and the point prelude; the window ends inside the bytes after an unconditional jump and the line at `L20136` is not cited), `w-L14298-0.txt` (`L14298..L05874`, 188 instructions; the window stops at the range end, before the arm returns), `w-R0089.txt` (`R0089..L20137`, 70 instructions, the range end) with `evidence/n14/listings/w-54a7d0b.txt` (`L20138..L20139`, to `ret 8`), `w-R0019.txt` (to `ret` at `L20140`) and `w-R0289.txt` (to `ret 0xc` at `L20141`).

- Arguments. The wrapper takes the Spell as receiver and its two stack arguments (attacker, victim) and pushes, in this order, 0, 0, the victim and the attacker (`L20142..L03044`, `push 0`, `push 0`, `push [ebp+0xc]`, `push [ebp+8]`); inside `R0003` they are `[ebp+8]` caster, `[ebp+0xc]` target, `[ebp+0x10]` byte x and `[ebp+0x14]` byte y.
- Point. `L17691..L20143` builds an empty record at `ebp-0x20` (`R0287`). The compare of the target with 0 at `L06172` (`cmp dword ptr [ebp+0xc], 0`, `jne L16485`) selects the branch. For a non-null target the record is the copy of the Position record that `[target+0x10]` designates (`L17695..L20144`; `MAGIC-449`), and for a body size above 1 each axis word is replaced by the size-adjusted word (`L06145..L06146`; `MAGIC-449`). For a null target `R0289(record, x, y, [L04624])` is called with the two bytes (`L20145..L18408`): it stores x at `+0`, y at `+1`, the word `y*256 + x` at `+2`, 0x80 at `+4` and `+5`, and the map dword at `+8` (`R0289..L20141`). The wrapper's 0 and 0 therefore give cell (0, 0) with fine 0x80 on both axes, only for a null victim.
- Area branch. At `L14298` the test of the Distribution column (`push 8`, `cmp dword ptr [eax], 1`, `jne L05354`, `L05102..L17702`) sends every Distribution other than 1 to the area build, which calls `R0652(inner, &record, radius)` (`push [row col 9]`, `lea edx, [ebp-0x20]`, `call R0652` at `L03047`) with the record built above. No instruction between `L17692` and `L03047` stores to `ebp-0x20` (the census of `MAGIC-450`: four builders, five readers).
- Facing. `R0019` returns the word at `+2` of the record (`mov ax, [ecx+2]`, the cell y*256 + x, fine bytes excluded). `L14199` calls `R0089(caster, word)` on `[L04624]` and stores `(eax & 0xff) >> 5` at AreaEffect `+0x4a` (`L20146..L05428`). The helper reads the caster's Position record (`[caster+0x10]`, bytes 0 and 1: cell x and y) and subtracts: dx = target x - caster x and dy = target y - caster y (`L20147`, `L14196`). The sector v: for dx > 0 and dy > 0, `|dx| > |dy|` gives 4 + (|dx| <= 2|dy|), otherwise 6 + (|dy| > 2|dx|); for dx > 0 and dy <= 0, `|dx| > |dy|` gives 2 + (|dx| > 2|dy|), otherwise (|dy| <= 2|dx|); for dx <= 0 and dy > 0, `|dx| > |dy|` gives 0xa + (|dx| > 2|dy|), otherwise 8 + (|dy| <= 2|dx|); for dx <= 0 and dy <= 0, `|dx| > |dy|` gives 0xc + (|dx| <= 2|dy|), otherwise 0xe + (|dy| > 2|dx|) (`L20148..L20149`; the magnitudes are compared as 16-bit values). The tail adds 1 when v is not 0, clears bit 0 and shifts left 4 (`L20150..L14198`), so the byte stored is `((v + (v != 0)) & 0xfe) << 4` and `+0x4a` is `((v + (v != 0)) & 0xe) >> 1`, which is 0, 1, 1, 2, 2, 3, 3, 4, 4, 5, 5, 6, 6, 7, 7, 0 for v = 0..15. The landing cell on the caster's own cell gives v = 0xe and direction 7.
- What it does not do. The caster's cell is not a landing operand; the facing byte is the only use of the caster's Position here. A Distribution 1 spell takes the other branch (`R1046` with the target pointer), and the arms of ids 0, 6, 11, 25 and 26 do not reach `L14298` (`MAGIC-450`).

**Confidence.** High for the wrapper's pushes, the null test, the null-target record, the area branch and the facing arithmetic: each is a listed instruction in whole windows, and the helper is read to its return. Medium for the non-null record's size adjustment and fine bytes, which `MAGIC-449` read (`R0862`, `R0863`, `R1010`, `L05872`, `L06144` not re-read here), and for the claim that a weapon strike's victim is non-null (the callers' null cases were not enumerated; `MAGIC-540` records that a dead, removed or distant target is passed as is). The effect of `+0x4a` on a spell that is not a wall was not read.

**Unknown.** Which shipped weapon spells have a Distribution other than 1 (`MAGIC-531` composes the four shipped weapon spell ids against a Building). Settle with the original: a mage whose weapon casts Fire Ball strikes a unit at several cells' distance and one whose body size is 2; record the cell where the blast is centred and the effect's `+0x4a`.

**Amends.** None. **Extends.** `MAGIC-516` (its Unknown on the cell `R0003` derives for the landing), `MAGIC-449`, `MAGIC-450`, `MAGIC-441`, `MAGIC-251`, `MAGIC-AREACELL-039`.

## EXP-0680 Q6 claims

Evidence is a static read of the EN `rom.exe` (the RU image has the same SHA-256, `evidence/images.tsv`) in the windows and censuses of EXP-0680 passes N15, N16 and N17 (`evidence/n15`, `evidence/n16`, `evidence/n17`; counts in `evidence/n15/mnem-counts.tsv` and `call-site-counts.tsv`, generator `regen.sh` stages `n15` and `derived6`), with published bodies cited at their grades. The loader and the libraries run code outside the image and are not read.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-572 | Startup requests 53-bit precision (`fldcw` at `L20151`). Read: setter, three 0x27F reloads, merge helper, chop pair, `fninit` entry; 4 of 20 merge sites hold 64-bit with restore; 2 `fldenv`, 2 `frstor`, other `fldcw`, 16 sites unread. | Medium | ● active | [EXP-0680](../experiments/EXP-0680-rom1-ai-magic-reads/) |

### MAGIC-572

Listings `evidence/n17/listings/w-L03695-0.txt` (`L03695..L20152`, 233 instructions, the PE entry prefix), `evidence/n15/listings/w-R0803.txt` (to `ret` at `L20153`), `w-L03697.txt` (to `ret` at `L20154`), `w-L03714.txt`, `w-L03715.txt`, `w-L03716.txt` (to `ret` at `L20155`), `w-L03753.txt` (to `ret` at `L20156`), `w-R0812.txt`, `w-L03746.txt`, `w-L03748.txt` (each 20 to 30 instructions, windows that end at the range end inside the routine), `evidence/n16/listings/w-L13439-0.txt`, `w-L13439-1.txt` (`L13439..L20157`), `evidence/n17/listings/w-L20158-0.txt`, `w-L20158-1.txt`, `w-L20159-0.txt`. The windows `w-556600`, `w-L20160`, `w-L20161` and `w-L20162` of N15 began inside instructions and are not cited. Older reads: `FAME-025` (the entry call and the setter chain, High / Unknown) and `FAME-027` (the setter chain, the reloads, the merge helper and its 16 unaudited callers, High / Unknown); the census and the chain below restate those two claims at their grades and add the listed windows.

- Census. The census is a linear decode that decodes data as code (the jump-table word at `L03741` below is one case). The sweep of `.text` (554587 decoded instructions) lists 41 instructions among `fldcw`, `fldenv`, `frstor`, `fninit`, `finit`, `fxrstor` and `ldmxcsr`: 36 `fldcw`, 2 `fldenv`, 2 `frstor` and 1 `fninit` (`evidence/n15/mnem.tsv`, `mnem-counts.tsv`). One `fldcw`, at `L03741`, is a jump-table word decoded as an instruction (`FAME-027`); the other 40 are at or above `L20163`, in the C runtime range of `FAME-027`. No game-code instruction below `R0544` writes the control word. There is no `finit`, `fxrstor` or `ldmxcsr`.
- Startup path. The PE entry prefix calls `R0803` at `L20164`. The dispatcher loads the dword at `L03696`, tests it and calls it when nonzero (`R0803..L20165`). The only dword reference to `L03697` in the image is that cell (`evidence/n15/dwordrefs.tsv`, `.data`), and the only reference to `L03696` encoded in any section is the load at `L20166` (`evidence/n17/dwordrefs.tsv`), so no code writes the cell through an absolute operand. `L03697` calls `L20167` and `L20168`, stores the result at `[L20169]`, calls `L03714` (`L03761`) and ends with `fnclex`. `L03714` pushes `0x10000` and mask `0x30000` and calls `L03715` (`L03714..L20170`), which clears bit `0x80000` of the mask and calls `L03716`. `L03716` stores the hardware word with `fnstcw` (`L20171`), converts it (`L20172`), merges `(value & mask) | (old & ~mask)` (`L20173..L03759`), converts back (`L20174`) and loads the result with `fldcw` (`L20151`). The conversion pair maps this request to 53-bit precision and keeps the rounding bits (`FAME-025`; the converters `L20172` and `L20174` are not re-read here).
- The one-off entry. `L03762` holds the `fninit` at `L03717` and calls `L03714` (`L03763`). No `call` to `L03762` and no dword reference to it exists in the sweep or the dword census (`evidence/n15/callers.tsv`, `dwordrefs.tsv` for `L03762`: none). Calls through a register are outside both.
- Reloads of 0x27F. `R0812` (it runs `fptan`), `L03746` (`fldlg2`, `fyl2x`) and `L03748` (`fldln2`, `fyl2x`) each store the control word, compare it with `0x27f` and load `[L03744]` at `L03745`, `L03751`, `L03752` only when it differs; in the listed instructions (the windows end inside each routine) none loads the old word back (`w-R0812.txt`, `w-L03746.txt`, `w-L03748.txt`). Their callers are 2, 1 and 12 direct call sites (`call-site-counts.tsv`: `L03742`, `L03743`, `L03747`, `L03749`, `L03750` and ten more). `[L03744]` holds `0x27f` (`FAME-027`, 53-bit precision, round to nearest, all exceptions masked).
- The merge helper. `L03753(value, mask)` stores the word, forms `(value & mask) | (old & ~mask)`, loads it and returns the old word (`L20175..L20176`). It has 20 direct call sites (`call-site-counts.tsv`). Four push `0x133f` under mask `0xffff` at routine entry (`L03754`, `L03755`, `L03756`, `L03757`; 64-bit precision) and keep the returned word in `ebx` or `esi`; each of those routines has a later site that pushes the kept word with mask `0xffff` (`L20177`, `L20178`, `L20179`; `L20180`, `L20181`, `L20182`; `L20183`, `L20184`). Whether every `ret` of those four routines follows a restore was not audited; the other sixteen sites were not read.
- Chop. `L20163` and `L03766` store and reload the word around a conversion that sets the rounding field and keep the precision (`FAME-027`).
- Executed set. From the PE entry to `R0625` the stores executed are the setter's `L20151` first, then any of: the reloads above (53-bit), the merge helper at the sites above (64-bit between an entry site and its restore site), the chop pair, and the runtime stores elsewhere in the 40 that no listed caller was read to reach. Which of these ran before a given `R0625` is a property of the play, not of the image.

**Confidence.** High for the census, the startup chain instructions and the reads of the cell. Medium for the claim that the precision at `R0625` is 53-bit: the setter request rests on `FAME-025`'s mapping (High) and the three 0x27F reloads, but code of the loader and of the fourteen imported libraries (`FAME-027`) and of libraries loaded at run time runs outside the image, the restore on every exit of the `0x133f` routines was not audited, and a call through a register to `L03762` is not excluded.

**Unknown.** The control word as the process starts and after a runtime-loaded library. Settle with the original: break at `R0625` for a Lightning cast of power 20 and read the control word, or compare the largest health loss over many casts (`MAGIC-481`: 24 under 53-bit, 25 under 64-bit).

**Confidence note.** Read here: the setter, three reloads of 0x27F, the merge helper, the chop pair and the `fninit` entry. Unread: 2 `fldenv`, 2 `frstor`, most other `fldcw` of the 40 runtime-range instructions and 16 of the 20 merge-helper sites.

**Amends.** `MAGIC-481`: its Unknown on the precision in force and its remark that the caller of `L03697` is unread. **Extends.** `FAME-025`, `FAME-027`, `MOVE-230`.

## EXP-0680 Q7 claims

Evidence is a static read of the EN `rom.exe` (the RU image has the same SHA-256, `evidence/images.tsv`) in the windows of EXP-0680 passes N18 and N19 (`evidence/n18`, `evidence/n19`), with published bodies cited at their grades.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-573 | The blast arm `R0630` calls `R1080` (bit `0x10` in two cell planes) on every cell only when its flag is nonzero, which needs spread byte `+0x5c` above 0; a spread-0 blast never reaches it. | High / Medium | ● active (amended) | [EXP-0680](../experiments/EXP-0680-rom1-ai-magic-reads/) |

### MAGIC-573

Listings `evidence/n18/listings/w-R0630-0.txt` (`R0630..L20185`, 231 instructions; the arm `R0630..L20186` to `ret` at `L20186`, then the routine `R0636` from its entry), `evidence/n19/listings/w-L20187.txt` (`L20188..L20189`, to `ret 8` at `L20190`) and `evidence/n18/listings/w-R1080.txt` (`R1080..L20191`, to `ret 8` at `L20192`). The branch `R0636` in the question is a routine the arm calls, not a branch inside it.

- Flag. The arm pushes `L08689` and calls `R0214` on `[this+0x44]` (the inner effect, `L20193..L20194`); a zero result jumps to the flag-0 store (`test eax, eax` / `je L20195`, `L20196`, `L20197`). Otherwise it loads the byte at `[inner+0x5c]` (`xor ecx, ecx` / `mov cl, [eax+0x5c]`, `L20198`, `L20199`), tests it and jumps to the flag-0 store when it is not above 0 (`test ecx, ecx` / `jle L20195`, `L20200`, `L20201`); the flag is 1 only after both. It is kept in `[ebp-4]` (`L20202`). `R0214` is read as the kind test of `MAGIC-490` and was not read here.
- Square. x runs from the low byte of `R0299` of the position at `[this+0x10]` minus the byte `[this+0x49]` to the same plus that byte, inclusive (`L20203..L20204`), and for each x, y runs the same way over `R0300` (`L20205..L20206`). The cell words go to three occupant accessors (`R1071`, `R1072`, `R1073`) whose results go to the per-unit apply `R0267` (`L20207..L05409`). No compare with a map bound occurs in the arm.
- Condition. `cmp dword ptr [ebp-4], 0` / `je L18676` (`L20208`, `L18675`): a zero flag skips the two calls that follow. With the flag nonzero the arm calls `R0636(this, x, y)` (`L18677`) and `R1080(map, x, y)` (`L05459`) with the low bytes of the loop counters (`mov dl, [ebp-0xc]`, `mov al, [ebp-8]`, `L20209..L20210`; `L20211..L20212`). After the loop the arm stores 1 at `[this+0x40]` (`L03056`).
- Spread 0. A byte `[inner+0x5c]` of 0 makes `jle L20195` taken, so the flag is 0 and neither call is reached for any cell of the blast. The scorch write has no condition of its own: `R1080` ORs `0x10` into the byte at `map+0x10000 + y*256 + x` and into the byte at `map+0x20000 + y*256 + x` (`L20213..L07988`, with x and y masked to a byte at `L20214` and `L20215`), and returns.
- Other routines. `R0636` takes the cell record at `x + y*256` through `R1083`, returns when none exists (`L20216`, `jne L18659`; `L20217`), and otherwise acts on the effect id by a byte table and a jump table (`L20218..L18660`) with calls to `R1077` and `R0635` only; no `R1080` call is among its listed instructions (`R0636..L20190`, whole). The rel32 census of the whole `.text` (554587 decoded instructions) finds two call sites of `R1080` (`L05458`, `L05459`) and two of `R0636` (`L20219`, `L18677`) (`evidence/n19/callers.tsv`).

**Confidence.** High for the flag computation, the square, the skip and the body of `R1080`: each is a listed instruction in whole windows, and the census agrees with `TERR-PASS-148`. Medium for a blast of spread 0 occurring in play (`MAGIC-490`: no shipped book cast produces one, an item cast's power was not traced) and for the jump-table target of `R0636` for a given effect id, which was not resolved here. The meaning of the bit is `TERR-PASS-148`'s (a cell marked by a damaging area effect, serialized, not consulted by movement); no display of a scorch was read.

**Unknown.** Whether the bit draws a mark on the receiving side. Settle with the original: cast a Fire Ball of spread above 0 and one of spread 0 (an item with a low power) at a clear cell and inspect the tile planes or save the map and compare the encoded plane.

**Amends.** None. **Extends.** `MAGIC-490` (the call site and the arguments are read as one listing), `TERR-PASS-148` (it reads both call sites, `L05458` in `R1079` under the same predicate computed at `L10910..L10911`, and `L05459` here; this card reads the arm whole), `MAGIC-AREACELL-039`, `MAGIC-AREATICK-036`.

**Amended.** By `MAGIC-629`: the Unknown on a drawn mark is answered (Medium). No draw routine reading the bit was found in the searched operand census; it is saved by `R1360` and sent as the `0x9b` message when `R0131` runs (`SAV-948`, delivery Unknown), and the client draws its copy in tile bit `0x2000`.

## Book-cast award column getter (EXP-0685)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-608 | Re-reads the getter bodies `MAGIC-574` reads: `R0476` forwards to `L09150`, which returns `[this+4] + 4 * index`; the award's index 1 selects the row's column 1 (`Mana Cost`), the column cached into `Spell+0x0c`. | High / Medium | ● active (branch candidate) | [EXP-0685](../experiments/EXP-0685-rom1-div-ready/) |

### MAGIC-608

Windows `evidence/n16/listings/fwd R0476.txt` (11 instructions, to `RET 4`) and `body L09150.txt` (11 instructions, to
`RET 4`); counts `evidence/derived/d9-counts.tsv`.

- `R0476` stores `ECX`, pushes its one stack argument and calls `L09150` with the same `ECX` (`L20584`..
  `L20228`); nothing else.
- `L09150` loads `[this+4]` (`L20585`) and returns `EAX = [this+4] + 4 * index` (`L20229`): the address of dword
  element `index` of the array whose base is at `this+4`. No bound test.
- The award `R1053` calls it with `this` = the Spells row of the spell id plus 8 and index 1 for the amount, index 2
  for the skill slot (`MAGIC-501`), so the amount is element 1 of that row's parameter array, the column the Spell
  resolve caches with `getParam(row, 1)` at `L05047` into `Spell+0x0c` (`MAGIC-SPELL-001`); the call `push 1` at
  `L05047..L20233` is read by `MAGIC-574`.
- The award reads no field of a Spell object (`MAGIC-501`, High); the two bodies here read only `this+4` and the
  argument. So `Spell+0x0c` is not read on the award path.

**Confidence.** High for both bodies (decoded to their returns) and for the element arithmetic. Medium for the name
`Mana Cost`: it rests on column index 1 as `MAGIC-SPELL-001` and `MAGIC-TRAIN-018` name it. A loaded book whose saved
`Spell+0x0c` differs from the table still gets the table value (composition, Medium as `MAGIC-501`).

**Unknown.** None for the getter; the cost source after LOAD is `MAGIC-574`'s. The run `MAGIC-501` names (school
experience after one book cast against half the table `Mana Cost`) still observes the runtime value.

**Amends.** None. **Extends.** `MAGIC-574` (second read of both getter bodies), `MAGIC-501` (its Medium on the unread
body of `R0476`).

## Cell capacity and the occupants an area effect reaches (EXP-0686)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-616 | A cell holds one ground actor (slot `+4`), one flier (`+8`), one structure (`+0xc`) and one sack; a cloud reaches slot `+4` only, while the staged and blast area loops pass slots `+4`, `+8` and `+0xc` of each cell in that order. | High / Medium | ● active (branch candidate) | [EXP-0686](../experiments/EXP-0686-rom1-owner14/) |

### MAGIC-616

Composed from published bodies and the committed EXP-0656 listings `evidence/nav3/listings/h-R0629.txt`,
`h-R0639.txt` and `h-R0630.txt`; no new window.

- Capacity. The cell record has one slot per occupant kind: `+4` an actor of movement domain 1 or 2, `+8` an actor of
  domain 3, `+0xc` a structure, `+0x10` a sack, and six area-layer slots `+0x14..+0x28`, one per spell layer. Each
  actor slot holds at most one actor: the occupy routine returns without a store when the slot is taken
  (`TERR-CELLREC-146`). So two ground actors never share a cell record; a ground actor and a flier can. An actor whose
  footprint covers n×n cells is entered in every covered cell (`AI-697`).
- The cloud loop. The per-tick entry `R0629` runs the cloud body itself: for each covered cell with a nonzero
  spell-layer query it reads slot `+4` through `R0035` and calls the tail `R0267` (`L05435`, `L05403`);
  no other slot is read (`MAGIC-CLOUDVISIT-156`, `MAGIC-442`). A flier or structure in a cloud cell is not reached.
- The staged and blast loops. The same entry calls `R0639` and `R0630` (`L05351`, `L03079`). In each, per
  covered cell, three calls follow with no branch between them: `R1071` (slot `+4`) then the tail
  (`L05436`, `L05404`; `L05439`, `L05407`), `R1072` (slot `+8`) then the tail (`L05437`, `L05405`;
  `L05440`, `L05408`), `R1073` (slot `+0xc`) then the tail (`L05438`, `L05406`; `L05441`, `L05409`)
  (`AI-867` for the slot each accessor returns). The tail exits for a null occupant (`MAGIC-442`). In the staged loop
  the three calls sit behind one cell test (`L20751`, `je L20752` at `L20753`); in the blast loop behind the
  bound compare (`jg L20754` at `L20206`).
- Which spells. Fire Ball is a blast over `-size..+size`, 3×3 at its size 1 (`MAGIC-246`); the staged arm serves
  spells 4, 9 and 21 (`ANIM-148`); Fire Wall and Poison Cloud pulse as clouds (`MAGIC-CLOUDVISIT-156`).
- No tick routine reads the diplomacy table, so every occupant reached is applied to, the caster's side included
  (`MAGIC-AREATARGET-043`).

**Confidence.** High for the slot rule, the three calls per cell and their order, and the cloud's single slot
(instructions in the committed listings and the cited claims). Medium for the slot meanings named by kind
(`TERR-CELLREC-146` is Medium on the sack name) and for what the tail does to a structure, which this claim does not
read.

**Unknown.** The run that settles the flier case: in the original, a Fire Ball (blast) and a Poison Cloud (cloud) on a
cell where a ground unit stands under a Bat_Sonic; compare the health of both after one blast and after one pulse.

## A spell weapon ordered against a Building (EXP-0686)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-617 | A mage with a weapon Spell is not refused an attack on a Building; the strike is a weapon cast; Fire Arrow or Lightning takes max(B+r-5, 0) hit points; 11 of the 22 Humans-table Fire Arrow cells can deal 0 (Generator: 4 more, 2 with 0). | Medium | ● active (branch candidate) | [EXP-0686](../experiments/EXP-0686-rom1-owner14/) |

### MAGIC-617

Composed from published bodies and the committed EXP-0664 listings `q3-pointeffect-tick.txt` and
`q3-directdamage.txt`; no new window. Per-cell figures in `evidence/derived/d11-building-damage.tsv`, generated from
the committed EXP-0597 tables `en/spell-weapon-cells.tsv`, `ru/spell-weapon-cells.tsv` and the EXP-0535 table
`en-spells.tsv`.

- Accepted. A received attack order resolves a Building id through the structure list and the attack setter
  `R0006` stores state 3 with the Building as target (`UNIT-STRUCTORDER-062`). Its guard refuses a member only when
  the scorer returns `0xffffff`, which only matrix byte 0 yields; for a member whose reach is above 1 the byte is row 0,
  which has no zero (`AI-1161`, `AI-COST-071`). Shipped mage staffs give reach 5 or 4 (`MAGIC-411`), and the Building
  vtable's `vt+0x20` returns 0, so the scorer reads no field past the Building (`UNIT-STRUCTREACH-063`).
- Reach and start. The mage stops at its weapon reach by the edge distance, with the Building measured as a one-cell
  token at its position record (`MAGIC-409`, `UNIT-STRUCTREACH-063`, `AI-445`). Tick phase 0 turns action 3 into the
  cast for a worn weapon with a Spell and the mage bit and tests no target class; the admission charges no mana for a
  weapon cast (`MAGIC-516`).
- Release. The wrapper `R0002` calls `R0003` for every id but 14 (`MAGIC-516`). Fire Arrow (id 1) and Lightning
  (id 13) reach the PointEffect (`MAGIC-531`). Its tick calls the target's `vt+0x34` when `vt+0x2c` is false
  (`L18632`) and, when that is true, the DirectDamage child's `vt+0x3c` with the target (`L05868`), then stores 1
  into the effect's own byte `+0x40` (`L16491`) and returns; that arm stores nothing into the target (EXP-0664
  listing). For the Building vtable `vt+0x2c` is false and `vt+0x34` true (`UNIT-STRUCTREACH-063`, `MAGIC-528`).
- Damage. The child `R0564` takes the same `vt+0x34` arm (`L20755`) and calls `R0653(Building, child+0x48,
  caster)` (`L20756..L08898`), then subtracts the result from the Building word `+0x42` (`L20757..L20758`). The
  child block's bytes `+0x13` and `+0x14` (`child+0x5b`, `child+0x5c`) are the base B and spread S that the damage
  setters store (`MAGIC-301`). The Building rule returns `max(B + r - 5, 0)` with r drawn from 0..S, and 0 for S = 0 or
  a zero maximum (`UNIT-STRUCTDAMAGE-064`). B and S are the Spells pair scaled by `f = power/30 + 1` and truncated
  (`MAGIC-481`); the weapon Spell's power is its `castSpell` Effect value (`MAGIC-486`).
- Shipped cells, EN = RU (d11, the 46 Humans cells with the mage bit). Fire Arrow: 22 cells of the Humans table with
  the mage bit (the Generator table holds 4 more Fire Arrow cells, 2 of them with minimum 0; 13 of 26 over both
  tables). Of the 22 Humans cells, the 11 with power at most
  10 have B at most 5, so a cast can take 0 (at power 1, B 4 and S 4, 2 of the 5 draws give 0); the others always
  take at least 1. Lightning 14 cells: 1 (power 5) can take 0. Prismatic Spray (8 cells) skips `R0003` and takes the
  arm of `MAGIC-529`, which stores through `[primary+0x158]` past the 0x6c-byte Building; Stone Curse (2 cells) takes
  the arm of `MAGIC-530`, which also writes past it. Their effect on the Building is not read.

**Extends.** `MAGIC-516`, `MAGIC-531` (the shipped damage per cell), `UNIT-STRUCTORDER-062` (the guard cannot refuse a
reach-above-1 member).

**Amends.** `MAGIC-531`: its unread clause on the PointEffect tail for a `vt+0x34` target (read: the arm stores only
the effect's own byte `+0x40`).

**Confidence.** Medium. Each link is a High or High / Medium read, but the chain is composed: the client's hover and
cursor for an attack on a Building are not read, the payload build of `R0003` is read to its cap (`MAGIC-516`),
the R draw is `MAGIC-301`'s, and the weapon power as the Effect value is
`MAGIC-486`'s reading.

**Unknown.** The run that settles it: in the original, a hero with a Wood Staff (Fire Arrow, power 5) attacks a
Building; record whether the client offers the attack cursor on it, the Building's hit-point word before and after
ten casts, and the hero's mana word.

**Amended.** `MAGIC-622` (EXP-0687, Medium): in runs of the EN original, at one Tower with one hero, the client
offered the attack cursor on the Tower, a main-view click under it built the move order (`AI-1232`) and two minimap
clicks built no order (`AI-1233`), so no attack order on a Building was received in those runs; the Tower's `+0x42`
stayed 30000. Group and script orders and other Buildings were not tried.

## A mage's attack on a Building in the original (EXP-0687)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-622 | In the EN original, at one Tower with one hero, a main-view attack click built a move and two minimap clicks built no order; no attack order on a Building was received and the weapon Spell did not strike it (group, script orders untried). | Medium | ● active (branch candidate) | [EXP-0687](../experiments/EXP-0687-rom1-runs/) |

### MAGIC-622

Composed from `AI-1232` and `AI-1233` and the L1 counts of `evidence/derived/counts.tsv`, `fields.tsv` and
`buildings.tsv`. Setup: the owner save `game0021.sav` (means 1); the hero holds a Weapon whose Spell has id 1 (Fire
Arrow) and whose castSpell Effect value word is 10.

- The order. At one Tower with one hero, two main-view clicks under the attack cursor (one after A, one with Ctrl)
  built the move order (`AI-1232`), and two minimap clicks built no order (`AI-1233`). No input of these runs
  produced the attack order on a Building that `MAGIC-617`'s chain starts from. `AI-SURFACE-063` bounds the player
  surfaces to the map click, the command panel and the small-cursor surface; the panel's attack button was read as a
  cursor only, and no Tower click followed it. Untried: other Building kinds, other heroes, a group or marquee
  selection, a script order, and a click after the panel's attack button.
- The Building. The Tower's `+0x42` stayed 30000 to the end of L1; the Building rule `R0653` counted 0 from
  `counts1-00` to `counts-final`, with no positive control.
- The weapon Spell elsewhere. In L1, between dumps `counts1-05` and `counts2-01`, the weapon wrapper `R0002`
  counted 3, all from the release site `L20802`; the admission `R0268` counted 4 in all (3 from `L16083`, 1 from
  `L19353` after the walk, not identified; the fourth appears between `counts2-04` and `counts2-05`) and the child
  apply `R0564` 3 (three keys, return `L18628`). The mana word `+0x9a` read 145 at 20:17:11Z, 20:17:33Z and
  20:22:26Z and was not read between; a later cast (the Fire Wall from the scroll) lies between the last two reads.
  No input of the run ordered an attack in that span; the source of the three releases and their target were not
  identified. `MAGIC-516` already reads that a weapon cast spends no mana, and `MAGIC-CAST-003` that the admission
  skips the cost when `actor+0x68` is nonzero, so this run neither adds to nor contradicts that read. The side panel
  showed the Fire skill at 0 before and 1 after (capture, not committed).
- Answer. In these runs an attack on a Building was not turned into the weapon's spell, because no attack order on a
  Building was received: a main-view click under the attack cursor built a move, and two minimap clicks built no
  order (the minimap's cause is unread, `AI-1233`). What a received attack order on a Building does (`MAGIC-617`) was
  not reachable from these clicks.

**Confidence.** Medium: composed from one hero, one Tower and one save; the minimap's reading is Medium and its cause
is unread (`AI-1233`); the source of the three releases was not identified. The zero counts had no positive control;
`counts.tsv` names the dump of each row and has no time column.

**Amends.** `MAGIC-617`: its unread client step is read in a run, at one Tower with one hero. The cursor offered on a
Tower is the attack cursor, a main-view click under it builds a move, and two minimap clicks built no order, so the
order its chain starts from was not produced by these clicks.

**Unknown.** Whether another surface (a group order, a script order) builds `0x19` on a Building, and whether other
Buildings, heroes or a click after the panel's attack button do. Ten casts at a Building were not made. The mana word
between the reads and the source of the three releases were not read.

## Scorch bit `0x10`: readers and the drawn mark (EXP-0691)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-629 | Cell-plane bit 0x10 is read by the encoder R1655 (message 0x9b, client tile bit 0x2000), the save serializer R1360 and three recompute preservers; no other reader appears in the searched operand census (Medium for every reader). | High / Medium | ● active | [EXP-0691](../experiments/EXP-0691-rom1-magic-move-save/) |

### MAGIC-629

Passes `evidence/n2`, `n3` (census), `n4`, `n5` (7 windows); counts in `evidence/derived/d2-counts.tsv`. The
`R0131` instructions are read in the committed `EXP-0283` listing `evidence/functions.txt` (`older-claims.tsv`).

- Population. Every decoded instruction with a base-register memory operand whose displacement lies in
  `0x10000..0x2ffff` (232 rows: 98 at `0x10000`, 71 at `0x20000`) or in `-0x30000..-0x10000` (2 rows), and every
  immediate `0x10000` or `0x20000` (47 rows). No row of the 232 carries an immediate `0x10` in the same instruction.
- Owners outside `0054xxxx` (19 rows): `L21025`, `L21026` and `L21027` return a sum of size getters plus a
  constant (`w L21028`, `w L21029`, `w L21030`); `L21031` is the address helper `R1349`, whose one rel32 caller
  `L18672` tests value 4 (`MAGIC-489`); the `+0x2a008` rows in `0052d..00536` are a byte grid of another object.
  `L21032` was not read.
- Non-exact displacements in `0054xxxx`: `+0x10808` is the encoder `R1655`; `+0x20807` and `-0x10000`
  (`L21033`) are the save serializer `R1360` (`TERR-PASS-053`); `+0x1ff00` is the edge fill `R0470`, a writer;
  `+0x2183e` with `-0x10000` is `L21034`, which adds 5 to one byte and ORs 5 into another over a fixed 4 by 3 block
  (`L21035`, `L21036`; one rel32 caller `L21037`, no dword reference; its base is not identified), a writer;
  `+0x20a28`, `+0x22xxx`, `+0x24000`, `+0x25450` and `+0x2a00x` (`R1847..L21038`) are word distance tables,
  dword buffers and byte counters (`w L21039`, `w L21040`, `w L21041-multi`): no `0x10` test.
- Exact displacements `0x10000` and `0x20000`: the classification of `TERR-PASS-148` (preservers `R0453`,
  `R0057`, `R1358`; encoder `R1655`; no mover mask holds bit 4) is taken at its grade. The 169 rows (98 + 71)
  are not re-read and not matched to `TERR-PASS-148`'s owner set (its instrument counted 78 and 60 hits in 33 and 19
  owners).
- Encoder path. `R1655` has one rel32 caller, `L09244` in `R0131`. There the routine stores byte `0x9b` at
  message `L07299+9` (`L21042`), the player's word `+4` at `+7`, copies twice the element count of bytes of the
  encoded array to `+0xe` (`R0544`, `L21043`), stores the count at `+0xa` and sends the message through
  `R0217` (`L21044`). The block is entered when `cmp dword ptr [ebp-0x1c], 0` / `jz L21045` (`L21046`,
  `L21047`) ends the effect walk; the only branch from below `L21045` to above it is `L16792 jmp L21048`, after
  the no-hero rejection call `R0443`, and the routine has one `ret` (`d2-counts.tsv`). `R0131` is reached through
  opcode 4 (`SAV-948`, `PARTY-GATE-013`; delivery Unknown).
- Save path. `R1360` (rel32 callers `L08310`, `L07068`) stores, for each cell of `[0x807, 0x807+0xe5e7)` whose
  dynamic byte is above `0x0f`, both plane bytes, and the load writes both back (`TERR-PASS-053`, `SAV-BLOCK-011`).
  The writer `R1080` sets `0x10` in both planes (`MAGIC-573`), so a scorched cell's dynamic byte is above `0x0f` and
  its bit `0x10` is saved and restored.
- Client. The `0x9b` arm `R1656` rewrites tile-word bit `0x2000` over the interior from (8, 8) as
  `(w & 0xdfff) | flag` in alternating runs (`TERR-RLEBIT-168`, `SAV-1150`). The terrain pass draws bit `0x2000` as
  the dirt composite and the object pass swaps in the dead object (`TERR-TILE-044`). The burst driver arm ORs `0x2000`
  over its 3 by 3 block at phase 8 with no server bit read (`ANIM-103`).
- Answer to the alternatives: other. No instruction of the searched operand population (base-register operands at
  displacements `0x10000..0x2ffff` and `-0x30000..-0x10000`, immediates `0x10000`, `0x20000`) outside the readers
  listed tests the bit; draw routines were not enumerated and the exact-displacement rows are classified by
  `TERR-PASS-148`, not re-read. The bit is saved, and when `R0131` runs (`SAV-948`: opcode 4, delivery Unknown) sent
  as `0x9b`; the client draws its copy in tile bit `0x2000`.

**Confidence.** High for the census counts, the seven windows and the `0x9b` message build and its branches
(committed listings). High at `TERR-PASS-053`'s grade for the save serializer's selection and stores. Medium for
"every reader": the exact-displacement rows are classified by `TERR-PASS-148`, a byte loaded into a register and
tested later is not traced by this census, a plane pointer built by other arithmetic or a block copy is not seen, and
`L21032` and the base of `L21034` are not read. Medium for the drawn mark: it composes `SAV-1150`'s statement of
the `0x9b` arm, `TERR-TILE-044` and the delivery of opcode 4 on resume, which `SAV-948` leaves Unknown; that the
`0x9b` rewrite clears a spread-0 blast's 3 by 3 marks (no server bit, `MAGIC-573`) is Medium on the same links.

**Unknown.** Settle with the original: `rom.exe` EN, cast a Fire Ball of spread above 0 and one of spread 0 (an item
of low power) on clear ground, save, reload, and compare the ground drawn at both blast cells with the save's block
array records for those cells.

**Amends.** `TERR-PASS-148`: its reader list ("one serializer reads it") is narrowed: the save serializer `R1360`
also stores and restores the bit, read through `+0x20807` and `-0x10000`, which its exact-displacement census could not
see, and the encoder's output is the `0x9b` message of `R0131`. `MAGIC-573`: its Unknown on a drawn mark is
answered as above (Medium). **Extends.** `TERR-PASS-053`, `SAV-BLOCK-011`, `SAV-1150`, `TERR-RLEBIT-168`,
`TERR-TILE-044`, `ANIM-103`, `SAV-948`, `PARTY-GATE-013`, `MAGIC-489`.

## The school a hero mage's kill trains, per killing path (EXP-0693)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-637 | A hero mage's Lightning kill trains Air (Sphere 3) alone when the award is paid (victim owner, live-source and recipient gates, HERO-XPKILL-203): the PointEffect tick stores id 13 in victim +0x48 after the damage (Medium in play). | High / Medium | ● active | [EXP-0693](../experiments/EXP-0693-rom1-combat-remainder/) |
| MAGIC-638 | The 28 Spells rows of the EN and RU tables name no Blizzard, nor do the raw bytes of 139 EN and 42 RU installed files (ASCII and four cp1251 words; compressed members unseen); an area kill pays the Sphere of the id at inner +0xc. | High / Medium | ● active | [EXP-0693](../experiments/EXP-0693-rom1-combat-remainder/) |
| MAGIC-639 | A hero mage's strike kill (R0246; a mage whose weapon has a castSpell casts instead, MAGIC-AUTOCAST-020) pays the attacker's live kind +0xbb as a Spells id: 0 trains nothing, a worn kind 1..5 trains Fire (Medium in play). | High / Medium | ● active | [EXP-0693](../experiments/EXP-0693-rom1-combat-remainder/) |

### MAGIC-637

Composed from committed listings; no new window. Listings: EXP-0664 `evidence/code-en/listings/q3-pointeffect-tick.txt`
(PointEffect tick `R0266`), EXP-0535 `evidence/direct-damage.txt` (DirectDamage `R0564`), EXP-0651
`evidence/nav/p1/q3-resolver-stores-L16253.txt`, `q3-kill-award-R1054.txt`, `q6-sink-a-R0810.txt`, EXP-0647
`evidence/listings.txt` L4 (`R0870`); Spells rows EXP-0535 `evidence/en-spells.tsv`, `ru-spells.tsv`.

- The byte. Lightning is Spells row 13, Sphere 3, delivery 2, distribution 1, damage 5..15 (EN and RU rows equal). In
  one call of the PointEffect tick the child's `vt+0x3c` runs first (`L05993`); for a DirectDamage child that is
  `R0564` (`MAGIC-483`), which calls the victim's `vt+0x4c` (`L05510`), where the resolver stores victim `+0x48` =
  block `+0x15`, the damage kind, for a caster with `R0442` true (`L19082`, `MAGIC-473`). Then the tail runs: when
  `PointEffect+0x3c` (caster) is nonzero (`L05994`), `+0x41` is nonzero (`L16825..L21194`), `R0416(caster)`
  returns 0 (`L05997..L21195`) and caster `+0x14` is nonzero (`L06000`), it stores victim `+0x40` = caster
  (`L19088`) and victim `+0x48` = child `+0xc` (`L21196..L19083`). The child `+0xc` is the byte `R0564` also
  passes as the spell id to the caster's `vt+0x64` (`L21197..L21198`); `MAGIC-517` reads it as the Spell's id.
  When `R0416` returns nonzero the tail stores victim `+0x40` = 0 (`L21199`) and leaves `+0x48`.
- The award. The death processor passes `(i8)victim+0x48` to the killer's `vt+0x60` (`HERO-XPKILL-203`), the kill
  award `R1054`: for a nonzero byte and `R0442` true it takes parameter 2 (Sphere) of Spells row byte
  (`L21200..L21201`), else slot 0; it pushes `ftol(victim+0x1c * 0.5)` (`L18678..L21202`), the victim and the
  slot to `vt+0x5c` (`L21203..L21204`).
- The sink `R0810` (hero `vt+0x5c`, `AI-646`): it returns for a recipient word `+0xe` outside `0x21..0x3f`
  (`L03735..L21205`), scales the amount to `ftol(amount * (Mind/30.0 + 0.25))` (`L21206..L21207`, `HERO-209`),
  and for `R0442` true (`L04498`) refuses a slot at most 0 (`L21208..L21209`, `jle`) and a slot level of 100 or
  more (`L04464`, `jge`); else it caps the amount with `R2313(amount, level)` and adds it to `+0x1cc + 4*slot`
  (`L08071..L08072`) and to `+0x130` (`L03943..L03945`). No other slot is written on this arm.
- So a Lightning kill credited after the tail pays Sphere 3: `xp[3]` and `+0x130` each rise by
  `min(ftol(ftol(XPvalue*0.5) * (Mind/30.0 + 0.25)), S(L+1) - S(L))` (divided by 5 in the multi-participant mode),
  with `L` the current Air level. A kill credited by the resolver store alone (tail not reached) pays the Sphere of row
  `kind`: rows 1..5 are all Sphere 1, so Fire.
- Other awards of the same kill, through the same sink and slot rule: each damaging application calls `vt+0x64`
  with id 13 (`L21197..L21198`, when damage is above 0 and the caster pointer is set), which pays Air
  `ftol(XPvalue*0.5*damage/healthMax + 1)` before scaling (`HERO-209`, listing L4); the book cast pays Air at
  application (`MAGIC-TRAIN-018`).

**Confidence.** High for each listed instruction and the order child call, then tail store, inside one tick call.
Medium in play: the tail's admission depends on `+0x41` (`MAGIC-ATTRGATE-118`: non-Defensive direct-damage spells,
High / Medium) and on the caster surviving with an owner; Lightning reaching a PointEffect is `MAGIC-293` and
`MAGIC-483`'s reading of distribution 1; the death processor runs on a later tick (`HERO-XPKILL-203`), and a writer of
`+0x48` between the tail and the award (another hit) replaces the byte. The award is paid only when the child call
passes the target gate (target nonnull, owner `+0x14` nonzero, `L05863..L18631`, `MAGIC-483`), the victim has a
Player (`L17686`), the multiplayer refusal on owner `+0x5c` does not hold (`L17687..L17688`) and a live
same-owner or treaty-protected victim is not the source (`L17654..L17667`; a dead victim bypasses it); these are
`HERO-XPKILL-203`'s reads (High / Medium), not re-read here. The N1 store census of `evidence/n1` lists 32
byte stores of displacement `0x48` (`evidence/derived/d1-counts.tsv`); besides the three resolver and tail stores the
other non-frame ones lie in routines the registry names actor constructors, area-object and structure-definition
routines (`evidence/n2/entries.tsv`), not read here.

**Unknown.** Settle with the original: a hero mage with known Fire and Air experience kills a unit with one Lightning
whose damage alone kills it; save before the cast and after the death, and compare `+0x1cc..+0x1e0` and `+0x130`.

**Extends.** `MAGIC-517` (the tail order inside the tick), `MAGIC-473`, `HERO-SKILLGATE-074`, `HERO-209`, `MAGIC-483`,
`MAGIC-ATTRGATE-118`, `HERO-XPKILL-203`.

### MAGIC-638

Passes S1 (`evidence/s1/names.tsv`); listing EXP-0549 `evidence/listings/c05-fn-R0267.txt` (`R0267`); Spells rows
EXP-0535 `evidence/en-spells.tsv`, `ru-spells.tsv`.

- No Blizzard. The 28 Spells rows (EN and RU equal) name no Blizzard. `namescan.py` over every file of both roots (139
  EN files, 42 RU files) finds 0 occurrences of ASCII `blizzard` (case-insensitive) and 0 of the cp1251 words буран,
  вьюга, метель, пурга; `freezing cloud` occurs 7 times in EN files and once in RU `WORLD.RES`. Text inside compressed
  archive members is not seen. The search matched ASCII `blizzard` in any case and the cp1251 words буран, вьюга,
  метель, пурга in lower, capitalised and upper case; it did not match other spellings, other encodings (UTF-16) or the
  contents of compressed or encoded archive members. The list of the 181 files searched is not committed;
  `names.tsv` holds the totals and the hit rows.
- The Water-sphere area rows (distribution 3) are Freezing Cloud (id 7: damage columns -1, effect `speed=-3`, duration
  20) and Poison Cloud (id 8: effect `health=-2`, continuous 8); Acid Stream (id 9, Water) is distribution 5, damage
  10..14. Freezing Cloud's row carries no damage, so its own application is not a killing blow on this reading.
- The area path. Per occupant, `R0267` first applies: for area id 2 (Fire Ball) it copies the inner DirectDamage
  (`R1068`), divides base `+0x5b` and spread `+0x5c` by the square of the target's `vt+0x1c` byte and calls
  `R0564` on the copy (`L05419..L16318`); for other ids it calls the inner's `vt+0x3c` (`L05412..L05413`).
  Then, unless the id is `0xc` (`L05421`), when the target's `vt+0x20` byte is nonzero (`L21210..L05461`, `and
  0xff`, `jle`), `area+0x3c` is nonzero, `R0416(caster)` returns 0 and caster `+0x14` is nonzero, it stores
  `+0x40` = caster (`L05469`) and `+0x48` = `[area+0x44]+0xc` (`L21211..L05470`). Id `0x13` returns at entry
  (`L05411`).
- So an area kill credited after this store pays the Sphere of the Spells row whose id the inner effect holds at
  `+0xc` (the spell id, `MAGIC-517`, Medium): Fire Ball (2) pays Fire, Acid Stream (9) and Poison Cloud (8) pay Water,
  Meteor Storm (21) pays Earth, by the sink rule of `MAGIC-637`. A unit standing in a Freezing Cloud receives
  `+0x48` = the inner's `+0xc` on each pulse that reaches it.

**Confidence.** High for the absence over the stated population (the Spells rows and the uncompressed bytes of the 181
files) and for the tail's order and gates. Medium for the inner `+0xc` being the spell id for each area spell, and for
a kill being credited by this store: a later write (Poison ticks do not refresh it, `MAGIC-ITEMKILL-117`) or another
damage source replaces it.

**Unknown.** Which ROM1 spell the owner's "Blizzard" names; settle with the owner's naming. Settle the area kill with
the original: a hero mage with known Fire and Water experience kills a unit with one Acid Stream; save before and
after, compare `+0x1cc..+0x1e0`.

**Extends.** `MAGIC-445`, `MAGIC-517`, `MAGIC-616`, `MAGIC-ITEMKILL-117`.

### MAGIC-639

Composed from committed listings and pass N1 (`evidence/n1/dispstores.tsv`, `evidence/derived/d1-counts.tsv`).
Listings: EXP-0651 `q8-strike-R0246.txt`, `q3-resolver-stores-L16253.txt`, `q3-kill-award-R1054.txt`,
`q6-sink-a-R0810.txt`; EXP-0649 `evidence/nav/p1/fold.txt`; EXP-0277 `evidence/instructions.tsv` (`R0265`).

- The byte. The strike `R0246` pushes the attacker and the attacker's `+0xa6` block (`L21212..L21213`) to the
  victim's `vt+0x4c`, `R0265` for all three actor vtables (`AI-646`). In the resolver tail the block argument is
  `[ebp+8]` and the stored byte is block `+0x15` (`L21214..L19082`), so victim `+0x48` = attacker `+0xbb` for an
  attacker with `R0442` true, else 0 (`L04125`). In the 424 rows of `R0265` in the EXP-0277 table, `[ebp+8]`
  appears 18 times, none as a store destination, and no store has displacement `0x15` (`d1-counts.tsv`).
- What `+0xbb` holds. The fold `R0846` assigns live `+0x15` = modifier `+0x15` (`L21215..L21216`), which on the
  Human blocks is `+0xbb` = `+0xfb` (`ITEM-255`); `+0xfb` is the worn-element kind the equip arms assign (`ITEM-253`,
  `ITEM-254`, `ITEM-310`). The N1 census of the swept `.text` finds no store with displacement `0xbb`, two at `0xb9`
  and two at `0xba` (`L12649`, `L12650`, `L17774`, `L21217`) and 61 at `0xb8`, of which the game-object region
  holds two byte stores (`L04137`, `L21218`) and four dword stores in connection-object routines
  (`evidence/n2/entries.tsv`; registry names, not read).
- The award. With no worn element `+0xbb` is 0, the kill award passes slot 0 (`L21219`, `je`), and the mage arm of
  the sink refuses it (`L21209`, `jle`): no skill and not `+0x130` changes. With a worn kind k in 1..5, the award
  pays parameter 2 of Spells row k, Sphere 1 for every k, so Fire experience rises as in `MAGIC-637`.
- The blow awards. The strike calls `vt+0x64` with id 0 (`L21220`), so each blow's award for a mage also reaches the
  sink with slot 0 and is refused.

**Confidence.** High for the strike, the resolver copy, the absent stores in `R0265`, the award and the sink arm.
Medium for what `+0xbb` holds at the blow: the fold is the one writer read; the census does not see block-relative
stores at `+0x15` or block copies, and the four connection-object dword stores at `+0xb8` are classified by registry
name only. Medium for the kind bytes of the weapon an actor holds: `ITEM-310` does not count the shipped weapons' bytes.

- Scope. A mage whose weapon has a castSpell (every shipped mage Staff and Shaman Staff, `MAGIC-411`,
  `MAGIC-STAFF-022`) starts a cast and never calls the strike (`MAGIC-AUTOCAST-020`, `MAGIC-AUTOCAST-021`); its kill is
  paid by the tail store of `MAGIC-517` (Medium). This claim covers a mage whose weapon has no castSpell (unarmed, or a
  weapon with none). No weapon row was read here.

**Unknown.** Settle with the original: a hero mage with known Fire experience and no castSpell weapon, no worn element,
kills a unit with a blow; then the same with an armour of keys 44..48 worn last; save before and after each kill and
compare `+0x1cc..+0x1e0` and `+0x130`.

**Amends.** `MAGIC-473`: the byte a mage's blow stores is the attacker's live kind `+0xbb`, read here. `MAGIC-TRAIN-018`:
"a book carrier's melee kill arrives with spell id 0" holds only when `+0xbb` is 0; with a worn element the kill pays
Fire. `HERO-SKILLGATE-074`: its sentence "otherwise the active weapon skill must be positive" does not apply to a mage
whose slot is 0: the mage arm of the sink refuses it (`L21208..L21209`).

## One Fire Ball blast on a cell with a ground unit, a flier and a wide neighbour (EXP-0693)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-640 | One Fire Ball blast applies to the ground unit and the flier of the target cell, each once at full divided-by-1 magnitude, and to a two-cell-wide unit once per covered cell inside the 3x3 square, each time at a quarter of base and spread. | High / Medium | ● active | [EXP-0693](../experiments/EXP-0693-rom1-combat-remainder/) |

### MAGIC-640

Composed from committed listings; no new window. Listings: EXP-0656 `evidence/nav3/listings/h-R0630.txt` (blast
`R0630`), EXP-0549 `evidence/listings/c05-fn-R0267.txt` (tail `R0267`), EXP-0535 `evidence/direct-damage.txt`
(`R0564`).

- The walk. X runs from `cx - r` to `cx + r` (`L21221..L20204`, signed `jg L21222`) and, inside it, Y from
  `cy - r` to `cy + r` (`L21223..L20206`, `jg L20754`), with `cx`, `cy` the low bytes of the area position
  (`R0299`, `R0300`) and `r` the byte `area+0x49`, 1 for Fire Ball (`MAGIC-293`). Per cell, with key `y<<8 + x`,
  three calls follow in this order: slot `+4` (`R1071`) then `R0267` (`L05439`, `L05407`), slot `+8`
  (`R1072`) then `R0267` (`L05440`, `L05408`), the structure (`R1073`) then `R0267` (`L05441`,
  `L05409`); when the inner effect is a DirectDamage with spread above 0 two more calls follow on every cell,
  `R0636` and `R1080` (`L20208..L05459`), a layer conflict rule and a tile-plane bit that apply no damage
  (`MAGIC-490`, `MAGIC-573`). No visited pointer is recorded (`UNIT-AREAVISIT-071`).
- The tail. A null occupant returns at once (`L05410..L21224`). For area id 2 it copies the inner DirectDamage
  (`R1068`), reads the target's `vt+0x1c` byte twice, multiplies them and divides base `+0x5b` and spread `+0x5c` of
  the copy by the product with `idiv` on the zero-extended bytes (`L21225..L21226`), then calls `R0564` on the
  copy (`L16318`). No movement-domain or class test precedes this application; the domain test `vt+0x20`
  (`L21210`) gates only the credit stores (`MAGIC-638`). `R0564` tests the target's `vt+0x2c` (`L05509`), which
  returns 1 for the Unit and Human classes (`AI-646`), computes the damage through the target's `vt+0x4c`
  (`L05510`) and subtracts it from `+0x94` (`L18246..L05511`) on every call.
- The cell. Slot `+4` holds one actor of movement domain 1 or 2 and slot `+8` one of domain 3, so a ground unit and a
  flier share one cell record (`TERR-CELLREC-146`, `MAGIC-616`). Both are applied to: the ground unit first, then the
  flier, each with divisor 1 for a side-1 unit.
- The wide unit. A unit of side n is entered in each of the n x n cell records of its footprint (`R0050`,
  `TERR-FOOTPRINT-147`, `AI-697`), so a side-2 ground unit whose footprint touches the target cell is found once in each of its cells
  that lies in the 3x3 square: 2 for a neighbour along an edge, 1 for a diagonal neighbour (its footprint cannot hold
  the target cell, whose ground slot is taken), each time with base and spread divided by 4 (rounded down) and its own
  damage roll in `vt+0x4c`
  (`MAGIC-294`, `MAGIC-FIREDIV-047`). A footprint cell whose slot was taken when the unit entered does not list it
  (`TERR-FOOTPRINT-147`).

**Confidence.** High for the walk, the order, the division and the absence of a domain test before the application,
each an instruction of the committed listings. Medium for which actors a shipped flier and a shipped wide unit are
(vtable class, domain 3, side 2) and for the damage roll per call, read in the cited claims, not here.

**Unknown.** Settle with the original: a Fire Ball cast on a cell where a ground unit stands under a flier, with a
side-2 unit in the adjacent cells; save before and after the blast and compare the health words `+0x94` of the three.

**Extends.** `MAGIC-616` (its flier case, statically), `MAGIC-293`, `MAGIC-FIREDIV-047`, `MAGIC-AREACELL-039`,
`TERR-CELLREC-146`, `MAGIC-490`, `MAGIC-573`, `MAGIC-AREAAPPLY-038`, `UNIT-AREAHP-073`, `UNIT-AREAVISIT-071`.

## Order-block spell slots: writer census (EXP-0692)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-633 | Of 870 non-esp .text stores at displacement 0x75..0x8f only R0184's two chase to an actor+0x158 base; R0286 builds the block zeroed at 4 sites (construction, carry import, join walk, repair) and LOAD copies it (Medium: other writers). | High / Medium | ● active | [EXP-0692](../experiments/EXP-0692-rom1-mage-outpost/) |

### MAGIC-633

Passes `evidence/n3` (`dispstores.tsv`), `n4` (`regdefs.tsv`), `n5` (`chase.tsv`), `n6`, `n7` (window
`w L21158-multi`, `chase.tsv`); inputs `evidence/derived/d1-regdefs-input.tsv`, `d3-chase-input.tsv`; counts in
`d2-counts.tsv` and `d4-counts.tsv`. The chase (`probe.py --chase`) follows the base register backward in address
order from the store to the nearest call target, through register copies and `ebp`-negative locals, and does not
follow branches.

- Store census. `.text` holds 1058 stores (the 28 mnemonics of `probe.py` `STORE_MN`) with a base register and a
  displacement in `0x75..0x8f`; 188 use `esp` and were not chased. Of the other 870 the chase ends at a load from `+0x158` for 2, from `+0x154` for 100 and from another displacement
  for 66; at the routine entry for 443 (in 159 routines, none in `L15031..L09292`); at an argument for 24, an
  `esp` slot for 51, a global for 10, a local stored from a non-register for 44, an unwritten local for 37, a `pop`
  for 36, another form for 54; 3 are not decodable.
- The two `+0x158` rows are the class setup `R0184`: `L12607` stores the spell id at `[base+4i+0x78]` with the
  base loaded at `L21159`, and `L12609` the threshold at `[base+4i+0x84]` with the base loaded at `L21160`
  (`UNIT-SPELL-007`).
- In `L15031..L09292` five rows end elsewhere than `+0x154`: `L01770`, `L01771` (an `esp` slot, in
  `R0262`), `L21161`, `L12430` (a load from `+0x30`) and `L01769` (`TRIG-ACTIONWRITE-135`'s payload store,
  whose payload is called through its own virtual slot `+0x38`; the order block's `+0x00` is zeroed by `R0286`).
- Block re-creation (the same four sites as `AI-449`). `R0286` has 4 rel32 sites and no dword: `L14228` (the carry importer,
  `PARTY-LOSS-006`), `L14159` (the join walk, `MOVE-122`), `L14229` (the actor constructor `R0185`) and
  `L14230` (in `R0825`, the repair of `HERO-DEFEAT-136`). `.text` holds 29 stores at displacement `0x158`, 5 on
  `esp`; of the 24 others, `L21162`, `L14160`, `L16780` and `L14131` store the new block after those calls,
  and `L14309` in the teardown `R1136` stores 0. The other 19 lie in 15 further routines whose bases chase to
  their entry, a local, a global or an `esp` slot; they are not read here.
- Order at construction. In window `w L21158-multi` (aligned from `L21163`; the bytes before decode misaligned)
  `L16780` stores the new block into `this+0x158`; the branches up to `L00493` go forward only (`L21164`,
  `L21165`, `L17388`), and `L00493` calls `R0184` when `L04697` of the class name is positive.
- Events. The class setup runs at each actor construction through `R0185` with a non-empty class name
  (`UNIT-168`, `AI-844`): the `.alm` spawner, the Outpost build's `R0501` site `L09223` and the other spawners
  `UNIT-168` lists. LOAD copies the `0x94`-byte block raw (`SAV-1066`). The carry importer, the join walk and the
  repair replace the block with a zeroed one.

**Confidence.** High for the census counts, the two `+0x158` rows, the four `R0286` sites and the window. Medium
for "no other writer": a store through an index register with no displacement, a block copy other than `SAV-1066`'s, a
store by a mnemonic outside the list (x87 stores, `rcl`, `rcr`, `bts`, `btr`, `btc`, `shld`, `shrd`, other `setcc`), a
base passed in from a caller (443 entry rows outside the AI module), the 325 chased rows that end without a base
identity, the 19 stores at displacement `0x158` in 15 routines not read here, and a path the linear chase does not
follow are not excluded.

**Unknown.** Run that settles the writer set: `rom.exe` EN, write watchpoints on the six dwords
`[actor+0x158]+0x78..+0x8c` of an actor of a class with `Spell 1 > 0` from its spawn through an engagement to its
victim's death, then through a SAV STORE and LOAD, recording each writing instruction.

**Amends.** `AI-341`: its store census over the AI module is extended to all of `.text` with a base chase; two rows,
both in `R0184`, chase to an `actor+0x158` base. Its sentence "No writer other than `R0184`'s spawn setup and
`Order::Serialize`'s raw LOAD copy was found" is incomplete: the carry importer, the join walk and the repair each
replace the block with a zeroed one through `R0286` (the four sites are also read in `AI-449`). "No other writer"
stays Medium for the forms above.

## EXP-0680 Q8 claims

Evidence is a static read of the EN `rom.exe` (the RU image has the same SHA-256, `evidence/images.tsv`) in the windows of EXP-0680 passes N11 and N20 (`evidence/n11`, `evidence/n20`), with published bodies cited at their grades.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-574 | The resolver `R0624` stores the low word of element 1 of the Spells row in `Spell+0x0c`; the load arm of `R1013` keeps the saved word, no refresh found (Medium), and the admission charges it. | High / Medium | ● active | [EXP-0680](../experiments/EXP-0680-rom1-ai-magic-reads/) |

### MAGIC-574

Listings `evidence/n11/listings/w-R0476.txt` (`R0476..L20220`, to `ret 4`), `w-L09150.txt` (`L09150..L20221`, to `ret 4`), `evidence/n20/listings/w-R0624-0.txt` (`R0624..L20222`, 230 instructions, the resolver to its `ret` at `L20223` and the routines after it), `w-L16239.txt` (to `ret 4` at `L20224`), `w-L16441.txt` (to `ret 4` at `L20225`), `w-R1013.txt` (`R1013..L20226`, 59 instructions, the window ends at its range end inside the routine) and `w-R0268.txt` (`R0268..L20227`, 44 instructions).

- The getter. `R0476(index)` forwards its argument to `L09150` (`L20228`), which loads `[this+4]` and returns that plus `index*4` (`lea eax, [ecx+edx*4]`, `L20229`): the address of element `index` of the array object's data. Index 1 is the second element; the array is the parameter array at entry + 8.
- The row. `L16239(id)` on `L05046` calls `L16441`, which returns `[collection+4] + (id << 5)` (`L20230`, `L20231`): a 32-byte stride. The resolver calls it with the id byte `[this+8]` and stores the result at `[this+4]` (`L20232..L16440`).
- The cost. `push 1`, `ecx = [this+4] + 8`, `call R0476` (`L05047..L20233`) returns the address of element 1; `mov dx, [eax]` and `mov [ecx+0xc], dx` (`L20234`, `L20235`) store its low word at `Spell+0x0c`. Element 1 is column 1 of the Spells row, `Mana Cost` (`MAGIC-SPELL-001`; the column title is that claim's reading of Data.bin, not re-read here). The same resolver reads columns 6 and 0x12 into `+0x09` and `+0x0a` (`L20236..L20237`). A zero id byte takes the error report instead (`L08864`, `L08865`).
- The saved record. The load arm of `R1013` (taken when `R1123` of the archive returns 0: `test eax, eax` / `je L16960`, `L20238`, `L20239`) reads `+8`, `+9`, `+0xa` through `R1581` and `+0xc` as a word through `L08107` into the object's own fields (`L16960..L20240`); `MAGIC-420` records no refresh after it, and `SAV-SPELL-044` reads the rest of the routine. After LOAD the first sub-tick book walk (`R0903` -> `R0904` -> `R0625`) rewrites `+9`, `+0xe`, `+0xf` and `+0x10` of the loaded Spell (`MAGIC-420`); `R0625` is read for those fields only (`TEXT-096`) and its stores to `+0xc` were not censused. The other arm writes the same four fields to the archive (`L20241..L20242`).
- Who refreshes. The rel32 census of the whole `.text` (554587 decoded instructions) finds two call sites of `R0624`, `L20243` and `L20244`, inside the constructors by id (`R0463`, 41 call sites) and by name (`R1040`, 1 call site); no dword in any section holds `R0624` (`evidence/n20/callers.tsv`, `dwordrefs.tsv`). The load path builds the object through the descriptor and `L08328` (`SAV-SPELL-044`) and does not call the resolver by a direct call.
- The charge. `R0268` compares `movsx [spell+0xc]` with `movsx [caster+0x9a]` and refuses when the cost is the larger (`L05056..L20245`), else subtracts `[spell+0xc]` from the caster's word (`L20246..L20247`); the item and non-mage paths skip it (`L01998..L05053`; `MAGIC-CAST-003`).
- The answer. A fresh Spell carries the table's low word. A Spell loaded from a save carries the word the save holds, whether or not it equals the table, and is charged by it. The hero award `R1053` reads the table's column 1 and not the Spell (`MAGIC-501`), so the two can differ for a loaded Spell.

**Confidence.** High for the getter, the stride, the resolver stores, the load arm's direct stores and the admission's source of the cost: listed instructions in whole routines (the load arm's tail past `L20226` is `MAGIC-420`'s and `SAV-SPELL-044`'s read). Medium that nothing else refreshes `+0xc` after a load: no store census of `Spell+0x0c` was run (`n20/dispstores.tsv` is empty); the absence of a refresh rests on 2 rel32 call sites and no dword reference of the resolver, and on `TEXT-096`'s field list for `R0625` (Medium). The book walk that rewrites `+9` after LOAD (`MAGIC-420`) is not shown to leave `+0x0c` alone. The census covers direct calls and dword references only, and a call through a register is not excluded. Medium for the column's name (`MAGIC-SPELL-001`). No save was read, so whether any save holds a word that differs from the table is Unknown.

**Unknown.** Whether a real save carries a differing word. Settle with the original: load a save whose hero knows a spell, cast it and compare the mana taken with the table column; a save edited in the four bytes of one record would separate the two sources.

**Amends.** None. **Extends.** `MAGIC-SPELL-001`, `SAV-SPELL-044`, `MAGIC-420`, `MAGIC-501` (its Medium on a loaded `Spell+0x0c` that differs from the table: the load arm keeps the saved word), `MAGIC-CAST-003`, `UNIT-154`, `TEXT-096`.
## PointEffect +0x41, a removed target at release, weapon-spell target reads (EXP-0694)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-643 | PointEffect +0x41: 1 from the base constructors, (Spell+0x0a == 0) from builder L06026, saved by R1600; 0 skips the tick's credit stores and hook call (the child's resolver path is separate). | High / Medium | ● active | [EXP-0694](../experiments/EXP-0694-rom1-div-fresh/) |
| MAGIC-644 | A release passes actor+0x5c as is; the prelude of R0003 tests it only against null (L06172), no lookup by id; the id-20 and other arms read it further (MAGIC-450, MAGIC-482); a deleted target's outcome is Unknown. | High / Medium | ● active | [EXP-0694](../experiments/EXP-0694-rom1-div-fresh/) |
| MAGIC-645 | Weapon spells 1, 13, 20 read the target's vt+0x2c, vt+0x34, owner and (20) Earth word +0xca, no distance or sight in the bodies read; the transport flight and vt bodies are unread; Prismatic Spray's selector reads both. | Medium | ● active | [EXP-0694](../experiments/EXP-0694-rom1-div-fresh/) |

### MAGIC-643

Listings: committed EXP-0664 `evidence/code-en/listings/q3-pointeffect-tick.txt` (`R0266`, whole), EXP-0595
`run1/release-application.txt` (`R0002..R0674`), this experiment's `evidence/n2/listings/w-R1600.txt` (36
instructions, whole) and the N1 store census `evidence/n1/dispstores.tsv`; counts in `evidence/derived/d1-counts.tsv`.

- Writers. The SpellEffect base constructors store byte `+0x41` = 1 (`L09053` in `L08020`, `L09055` in
  `L05979`). The apply suffix builds the one PointEffect (`R1046` called at `L05875` for Distribution 1 and a
  non-null target) and stores `+0x41` from the Spell's byte `+0x0a`: `mov al, [edx+0xa]`, `neg`, `sbb`, `inc`
  (`L21234..L21235`), so 1 when that byte is 0 and 0 otherwise, at `L06026`. The same block stores the caster at
  `+0x3c` only when `R0416(caster)` returns 0 (`L21236..L08775`) and the Spell id at `+0xc` (`L06025`).
- Save. `SpellEffect::Serialize` `R1600` writes bytes `+0x40` and `+0x41` through `L08298` when `R1123` is
  nonzero (`L21237..L21238`) and otherwise reads both through `R1581` into `this+0x40` and `this+0x41`, whose
  addresses it forms with `add` (`L21239..L21240`), so a loaded PointEffect keeps the saved byte.
- Census. In `L05293..L21241` the byte stores at displacement `0x41` are exactly these three (`L09053`,
  `L09055`, `L06026`); no store at `0x3e` or `0x3f`; 21 word or dword stores at `0x40` overlap the byte by width.
  Two of them, `L21199` and `L19088`, store through the PointEffect's target (`[ebp-4]`), not the effect; the other
  19 are not classified by base here. Outside the zone the sweep counts 6 stores at `0x41`, 5 at `0x3e`, 7 at `0x3f` and
  218 at `0x40`, not classified.
- Reader. The tick `R0266` reads it once at `L16825`; this is the only read of a PointEffect's byte read here: no census of
  loads ran, and the slot `+0x48` listing holds five loads at displacement `0x41` of another object (`L17756`,
  `L21242`, `L21243`, `L21244`, `L21245`). The read is `mov al, [edx+0x41]` at `L16825`, `test`, `je L21246` at
  `L21194` (`MAGIC-637`).
  With 0 the tick skips the credit stores `victim+0x40` (`L21199`, `L19088`) and `victim+0x48` (`L19083`) and the
  struck-hook call `L00876`; the child's `vt+0x3c` damage at `L05993` comes before the test and runs either way.
- Meaning. `MAGIC-ATTRGATE-118` reads the Spell's cached byte `+0x0a` as 1 exactly for the Spells column Defensive = 1.
  So `+0x41` = 1 marks a non-Defensive point spell: its damage is credited to the caster and the victim's struck hook
  runs; a Defensive point spell applies its child and skips those two credit stores and the hook call; the child's
  DirectDamage reaches the resolver, which records the attacker itself (`AI-650`, `MAGIC-637`).

**Confidence.** High for the instructions, the `0x41` byte-store census in the zone (linear Capstone sweep of `.text`,
554587 instructions) and the Serialize body. Medium that no other routine writes a PointEffect's `+0x41`: the 19
unclassified zone stores at `0x40`, the 6 stores at `0x41`, 5 at `0x3e`, 7 at `0x3f` and 218 at `0x40` outside the zone (236), block copies and stores through computed addresses (as in
the Serialize LOAD arm) are not excluded. The column identity is `MAGIC-ATTRGATE-118`'s (High / Medium).

**Unknown.** None for the static read. A save edited to flip `+0x41` of a live PointEffect, loaded in the original, would
show whether any other writer resets it.

**Amends.** None. **Extends.** `MAGIC-ATTRGATE-118` (the constructors' 1 and the load path), `AI-650` (its point-spell row:
`+0x41` is the Defensive test), `SAV-CLASSSER-172` (the fields of slot-2 target `R1600`). **Builds on.** `MAGIC-225`,
`MAGIC-637`, `AI-706`, `SAV-CLASSSER-173`, `SAV-CLASSSER-174`, `SAV-1011`; the save of both bytes by `R1600` restates
`SAV-CLASSSER-173` and `-174`.

### MAGIC-644

Composed from committed listings; no new window. Listings: EXP-0595 `run1/actor-tick.txt` (`L19350..L04544`) and
`run1/release-application.txt` (`R0002..R0674`), EXP-0664 `q3-pointeffect-tick.txt`.

- The pointer. Action `0xd` pushes `actor+0x5c` and calls `R0002` (`L14302..L00007`, `MAGIC-540`), which calls
  `R0003(spell, caster, target, 0, 0)` at `L03044` except for id 14 (`MAGIC-516`). No read route clears
  `actor+0x5c` when its target dies or leaves (`AI-636`, `AI-1114`); the executor tail can replace the active fields
  (`AI-354`), which installs another target, not a re-resolved one.
- The deciding instruction. In `R0003` the target argument `[ebp+0xc]` appears 7 times in the prelude (`MAGIC-450`'s count; listed here: `L21247` (wrapper), `L17704` (the argument of the caster's `vt+0x68`, called only when `[ebp-0x10]` is 0
  and `caster+0x68` is 0: `cmp` at `L05223` and `L05224`, `jne L20455` at `L21248` and `L17880`), the test
  `cmp [ebp+0xc], 0` at `L06172` with `jne L16485` at `L06147`, the Position copy from `target+0x10` (`L16485`)
  and the size `vt+0x1c` (`L21249..L21250`), which are the seven sites read here, before the point record is complete. The suffix tests it against 0 again (`L05217`) and passes it to the
  PointEffect constructor (`L17709`). In the prelude no operand reads an id of the target and no call looks it up; the arms read it further (id 20: `vt+0x2c`
  at `L21251..L21252`, `je L21253`, `MAGIC-482`; ids 6, 11, 23, 24, 27, 28: `MAGIC-450`).
- Release. A non-null pointer releases (`MAGIC-540`): the application runs, its result is ignored and the tick stores
  phase 7. A target removed from the map but still an object keeps its owner by the read bodies (Medium); the pointer of
  a deleted object is not read. For the PointEffect ids the first liveness-like test is the tick's: target `vt+0x2c`
  (`L21254`), then owner `+0x14` (`L05864`, `je L18628` at `L18631`) before the child's damage.
- Removed targets. The departure `R0121` unlinks the actor and sets the off-map bit (`MOVE-136`, `MAGIC-540`); no read
  claim names a store of `+0x14` in it (`AI-1114` leaves 76 hits of its `mov [reg+0x14], 0` scan unclassified), so a
  removed actor is expected to keep its owner, pass and be damaged (Medium). The participant drop `R1132` stores `+0x14` = 0 (`AI-1114`), so the release still happens but the
  PointEffect skips the child's damage and retires (`L16491`).

**Confidence.** High for the instructions and the operand list of the prelude. Medium for the outcomes, which compose
`MAGIC-540`, `AI-1114`, `MOVE-136` and `MAGIC-404`; the caster `vt+0x68` callee is unread (it is skipped for a weapon or
item cast, `caster+0x68` set).

**Unknown.** The result for a deleted target. Settle with the original: a hero with Fire Arrow on its weapon attacks a
monster that a script removes during the wind-up; record the caster's `+0x54`, `+0x58`, `+0x5c` and the target's
`+0x14`, `+0x94` at the release tick and the next three ticks.

**Amends.** None. **Extends.** `MAGIC-540` (the instruction that decides it), `MAGIC-404`, `MAGIC-450`. **Builds on.**
`MAGIC-450`, `MAGIC-482`, `MAGIC-571` (which already reads the `L06172` compare).

### MAGIC-645

Composed from committed listings and tables; no new window. EXP-0595 `run1/release-application.txt`, EXP-0648
`evidence/generated/databin-spells-en.tsv` (Spells parameters 5 and 8), EXP-0664 `q3-pointeffect-tick.txt`.

| id | route at release | target reads | delivery (parameter 5) |
|---|---|---|---|
| 1 Fire Arrow, 13 Lightning | `R0003` prelude, damage half, suffix PointEffect (Distribution 1) | null test, Position copy and size (the point is not read, `MAGIC-450`); tick: `vt+0x2c`, owner `+0x14`, `vt+0x34` | 2: SpellTransport `R0633` built from the caster's `+0x10` and parameter 7 (`L05109..L03052`) |
| 20 Stone Curse | prelude, arm `L17707`, suffix PointEffect | as above, plus `vt+0x2c` (`L14925`, `je L21253`) and the word `+0xca` scaling the counter `+0x42` by (100 - it)/100 (`L05230..L14921`) | 1: queued at once (`L05877..L05395`) |
| 14 Prismatic Spray | not from the release (`R0002` skips it); admission `R0268`, selector `R0109`, then `R0003` per entry | the selector's distance ranking and the secondaries' visibility gate (`AI-863`, `AI-SPRAY-267`) | 2 |

- In the bodies read, no arm of ids 1, 13 and 20 reads the target's position for its own effect, a distance or a sight word; the
  prelude's Position record is consumed only by the area ids, Teleport and Control Spirit (`MAGIC-450`).
- Whether the SpellTransport of ids 1 and 13 reads the target's position or distance during its flight is not read.

**Confidence.** Medium: High for each cited instruction and table value; the transport body, the target `vt+0x2c` and
`vt+0x34` bodies of every class and the selector's callees are not read here.

**Unknown.** Settle with the original: a mage with a Lightning staff attacks a monster that walks away during the
flight; record whether the damage lands and the transport's position each tick.

**Amends.** None. **Extends.** `MAGIC-450`, `MAGIC-531` (the target reads of the four shipped weapon ids), `MAGIC-516`.
**Builds on.** `MAGIC-482` (the Stone Curse and Drain Life arms read `vt+0x2c`), `MAGIC-453` (the kind-4 resistance word),
`MAGIC-483`. `vt+0x2c` and `vt+0x34` are virtual predicates whose bodies are not read; "class" is a reading.
## Darkness from an AI caster on a unit of its own (EXP-0697)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-653 | Under the tail's tests a Darkness tail reaching a unit of the caster's owner stores `+0x40` = caster, `+0x48` and the hook fields; the flip writes nothing for a map-loaded player; no hostile candidate. Cadence Unknown. | Medium | ● active | [EXP-0697](../experiments/EXP-0697-rom1-div-fresh2-b/) |

### MAGIC-653

Composed from published bodies; no new window. Older claims used: `AI-829`, `AI-984`, `AI-867`, `AI-707`, `AI-983`,
`MAGIC-441`, `MAGIC-445`, `AI-523`, `AI-641`, `AI-765`, `AI-1218`.

Statement in full: when the Darkness tail reaches a unit of the caster's owner (the caster itself or another unit;
domain above 0, area id not `0xc`/`0x13`, nonzero `area+0x3c`, both owners nonzero), it stores `unit+0x40` = caster
(with the caster's `+0x3c` nonzero), `+0x48`, `ord+0x54` = 1, `ord+0x58` = caster's cell, `ord+0x5a` = 0; the flip
writes nothing for a player loaded from the map; the group gets no hostile candidate. Per-tick cadence Unknown.

- The tail `R0267`, called from the three area loops with the loop's own area object (`AI-867`), for a unit with
  movement domain above 0, an area id other than 0xc and 0x13 and a nonzero caster `area+0x3c`: when the caster's
  `+0x3c` is nonzero and its owner `+0x14` is nonzero it stores `unit+0x40` = caster and `unit+0x48` = the inner
  effect's byte `+0xc`; with both owners nonzero it calls the hook with the caster and the unit; it compares no caster
  with the unit (`AI-829`). A unit of the caster's own owner standing in the cloud is therefore treated as any unit.
- The hook `R0226(caster, unit)` stores `ord+0x54` = 1, `ord+0x58` = the caster's cell word and `ord+0x5a` = 0 in
  the unit's order record, with no compare first, and calls the flip `R0126` (`AI-984`; the hook stores no pending
  kind or target, `AI-523`, `AI-765`; the resolver reaches it when both owners are set, `AI-641`). For one owner the
  flip reads the diagonal cell, which has bit 1 set from the map load, and writes nothing (`AI-829`); the flip tests
  the two cells on their own (`AI-1218`). This holds for a player loaded from the map; a joined player and other
  writers of the diagonal during play are Medium (`AI-984`).
- The answer. The remembered cell adds a candidate only through the standing scan, which keeps hostile candidates only
  (`AI-983`); the caster is of the unit's own owner and the flip left the diagonal unchanged, so the unit's group gets no
  candidate from it (`AI-984` for the caster itself; the same filter for a second unit of the owner). A Darkness hit
  writes no pursuit (`AI-707`).

Ticks. The values above hold after the first tail call that reaches the unit and are rewritten by every later one with
the same caster. On which ticks the area loops call the tail for a unit that stays in the cloud, and which routine
changes `ord+0x5a` or clears `unit+0x40` between calls, are not read here (the area counter `+0x42` = 16 of
`MAGIC-441` is the inner effect's, not a tested call cadence).

**Confidence.** Medium: a composition of `AI-829` (Medium), `AI-984` and `AI-983` (High / Medium); the second unit's
case is extended from the caster's own (`AI-984`), which is Medium for it. The diagonal is High only for a player
loaded from the map and Medium for a joined player and other writers during play (`AI-984`); `AI-1218` reads the
flip's two tests. Every store above holds only under the tail's conditions stated in the first bullet.

**Unknown.** Settle with the original: on a map with an AI Daemon or Dragon face beside one unit of its owner, cast
Darkness centred on the caster; save on ticks 1, 2 and 16 after the cast and compare the unit's `+0x40`, `+0x48`,
`ord+0x54`, `ord+0x58`, `ord+0x5a`, `ord+0x08` and the group's order byte.

**Amends.** None. **Extends.** `AI-829`, `AI-984`.
## Victim pointers, a player's first approach pass and a Teleport scroll in melee (EXP-0698)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-657 | The attack and cast paths hold the victim as an object pointer (`ord+0xc`, `ord+0x28`, `actor+0x5c`), not an id or index; no read body re-resolves or clears it; the id-release routine is unread; Control Spirit's container word is Unknown. | Medium / Unknown | ● active (amended) | [EXP-0698](../experiments/EXP-0698-rom1-div-fresh3-a/) |
| MAGIC-658 | A player's book cast stores `mover+0x7c` = 0 and mover byte 1 through the reset `R0007`; the setters and state arm hold no store at `+0x6c`, `+0x74`, `+9` or `+0x90`; two further `+0x7c` stores (`L21493`, `L21494`) are unclassified. | Medium | ● active | [EXP-0698](../experiments/EXP-0698-rom1-div-fresh3-a/) |
| MAGIC-659 | A Teleport scroll used in melee stops the strike action at the use (`+0x54` = 0, phase `+0x58` kept); after relocation `R0044` leaves `+0x54` = 0, state 0xc, pending 0, progress 2, and the arm stores `+0x58` = 7. | Medium | ● active | [EXP-0698](../experiments/EXP-0698-rom1-div-fresh3-a/) |

### MAGIC-657

Composed from published bodies; no window of this experiment. Older claims used: `MAGIC-539`, `AI-1111`, `AI-511`,
`AI-328`, `AI-1259`, `MAGIC-541`.

- Form. The attack setter stores the resolved target pointer at `ord+0xc` (`AI-1111`); the reacquisition stores its
  candidate pointer there (`L00121`, `AI-328`) and the strike install copies it to `actor+0x5c` (`R0005`,
  `AI-511`); the heal and cast store `R0018` writes the target pointer at `ord+0x28`, which the install copies to
  `actor+0x5c` (`AI-1259`). The order prologue resolves ids to pointers once (`AI-1111`); none of these routines reads an
  id or index back.
- Release. A refused or failed pass changes the pending kind and leaves `ord+0xc` (`AI-328`), and a target removed from
  the map keeps its pointer in the order and actor fields (`MAGIC-541`). No read body of the attack or cast paths
  re-resolves or clears the victim pointer; the id-release routine is unread.
- Container word. Control Spirit passes `[[L00285]+0x14]+0xc` + 4 as its list, or 0 when that word is 0, and the
  iterator then loads from address 4 (`MAGIC-539`). The writers of that word are not enumerated here.

**Confidence.** Medium for the pointer form and its persistence, a composition of High and High / Medium bodies; the
id-release routine and any sweep of references at deletion are not read. Unknown for the container word.

**Unknown.** Settle with the original: cast Control Spirit from a scroll at a cell with one stage-2 corpse, and at the
start of a mission before any death; break on `L19342` and record `[[L00285]+0x14]+0xc`. For the pointer, give an
attack order at a unit that dies and decays to stage 5, and record the attacker's `ord+0xc` and `actor+0x5c` after the
release.

**Amends.** None. **Extends.** `MAGIC-539`, `AI-328`, `MAGIC-541`.

**Amended.** `UNIT-260` finds one writer of the container word, `L22079` in the game data load `R0119` (that the stored-to object is the session object's `+0x14` target is not read; it stores a list or 0 on the arm that skips the constructor, condition unread), in a census of displacement-0xc stores over four zones (Medium).

### MAGIC-658

Store censuses `evidence/n1/dispstores.tsv` and `evidence/n2/dispstores.tsv` (counts
`evidence/derived/d1-n1-dispstores.tsv`, `d1-n2-dispstores.tsv`). Older claims used: `MAGIC-569`, `AI-527`,
`AI-1293`, `MAGIC-253`, `MOVE-250`, `AI-1163`.

A player's book cast stores `mover+0x7c` = 0 and mover byte 1 through the reset `R0007` (`AI-527`);
`R0011..L21495` and the state arm hold no store at `+0x6c`, `+0x74`, `+9` or `+0x90` (census, Medium); two further
dword stores at `+0x7c` (`L21493`, `L21494`) are unclassified; the first centred approach pass then stores the
`MAGIC-569` words. `R0045` clears mover `+0x80`, `+0xa6` and `+0x76` (not re-read here).

- The setters. The book's unit cast `R0011` and cell cast `R0012` call the member reset `R0007`, which stores
  `mover+0x7c` := 0 and mover byte 1 (`AI-527`); the range `R0011..L21495` holds two further dword stores at
  displacement 0x7c (`L21493`, `L21494`, unclassified) and none at 0x6c, 0x74, 9 or 0x90. The state arm `R0008..R0138`, which re-issues kind 8 or 9
  (`MAGIC-253`, `AI-1293`), holds no store at those four displacements.
- So at the first approach pass `mover+0x6c`, `+0x74`, `+9` and `+0x90` hold what the caster's last walk left (a walk
  stores `+0x6c` = 1 and only the constructor and serializer write it otherwise, `MOVE-250`), `mover+0x7c` is 0 unless an
  unclassified setter store wrote it, and mover byte 1 is the reset's.
- Kind 8 at a distant creature, centred (`MAGIC-569`): `mover+0x7c` (0) differs from the target, so the victim-change
  block runs: `+9` = 0xff then 0, `+0x74` = the target's cell word, `+0x7c` = the target; on an empty route `+0x7c` is
  cleared again and `+9` = 1. `+0x6c` and `+0x90` are not stored.
- Kind 9 at a distant cell, centred: `+0x6c` = 1, `+9` = 0xff when `+0x74` differs from the cell, `+0x90` = 0, `+0x74`
  = the cell, `+9` = 0 after the static search, `+0x90` = 1 on an empty route; `+0x7c` stays 0.
- Off centre neither walk stores these words; the step runs and the pass returns (`MAGIC-569`).

**Confidence.** Medium: the stores are older claims' (High / Medium), the censuses cover displacements in three ranges
only (callees outside them are not swept, and the bases of the two setter stores at 0x7c are not classified), and which
branch the `ctx+0x585..` compares take is not observed.

**Unknown.** Settle with the original: as `MAGIC-569`, a player's mage that has walked once book-casts at a distant
creature and at a distant cell; record `mover+0x6c`, `+0x74`, `+0x7c`, `+9`, `+0x90` before the order and on the first
approach sub-tick.

**Amends.** None. **Extends.** `MAGIC-569`, `AI-527`.

### MAGIC-659

Composed from published bodies and the store census `evidence/n1/dispstores.tsv` (`+0x58` and `+0x54` in
`L18324..L21496`, `L06931..L18337`, `L21497..L21498`). Older claims used: `AI-799`, `AI-527`, `AI-1261`,
`MAGIC-TELEPORT-370`, `AI-890`, `AI-535`, `AI-1259`, `MAGIC-541`, `MAGIC-421`.

- Use. Command 0x26 calls the cell setter `R0012`; its member reset stores `actor+0x54` = 0, and the setter stores
  state 0xe, `ord+0x3c`, `ord+0x30`, `ord+0x14` and pending 0 (`AI-527`, `AI-1261`). The range `R0011..L21495` holds no store at
  displacement 0x58 (the AI range holds five word stores at 0x58, `L00653` being `ord+0x58`, `AI-641`), so the
  strike's phase `+0x58` (5 or 7) and progress 1
  stay.
- Install. The strike runs out under progress 1; the group-pass arm of state 0xe stores kind 9 and row 9 installs:
  progress 2, action 0xe, the cell at `+0x60`/`+0x61`, the Spell at `+0x64`, then state 0xc and pending 0 (`AI-799`,
  `AI-1261`).
- Release. Phase 0 admits and stores `+0x136` = 0, `+0x58` = 5 and the charge; at phase 5's zero `R0003` runs the
  Teleport arm, whose `R1055` relocates and calls `R0044` (`MAGIC-TELEPORT-370`, `AI-799`). `R0044` stores
  `actor+0x54` = 0, `actor+0x50` = 0xc, `ord+8` = 0, `ord+0x60` = 0, `ord+0x50` = 0, `mover+0x7c` = 0, `ord+0x14` and
  the post, and no progress (`AI-535`). The arm then stores `+0x58` = 7 and a new count (`L05340`, `AI-890`). The
  relocation range `L21497..L21498` holds no store at displacement 0x54 or 0x58.
- After arrival. Progress 2 re-stores action 0xd or 0xe each executor pass and counts `ord+0x15` (`AI-1259`), so phase 7
  counts down and ends with `+0x58` = 0 and `+0x136` = 1 (`AI-890`); the next pass with `ord+0x15` above 2 stores
  progress 0 and action 0. With pending 0 the unit strikes again only after an acquisition (`AI-799`).

**Confidence.** Medium: every step is an older claim's body or a census row, but the executor's re-store of the action
word during progress 1 and 2 after a stop, the value of `ord+0x5c` for a scroll cast, and the pass order are not observed.
Scope: the first game's `rom.exe` only.

**Unknown.** Settle with the original: a mage hero in melee with one hostile uses a Teleport scroll on a free cell 3
away; save at the use and after arrival and read `+0x50`, `+0x54`, `+0x58`, `+0x6c`, `+0x136`, `ord+8`, `ord+9`,
`ord+0x15` in both saves.

**Amends.** None. **Extends.** `AI-799`, `AI-890`, `AI-535`, `HERO-196`.
## The training call against the Heal arm's refusal (EXP-0705)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-682 | A book caster (`+0x4c` bit 2 set, `+0x68` zero) makes the training call `L02776`; Heal (id 6) then reaches the jump `L03243`, so the arm's exits come after the call if its table entry is the arm `MAGIC-465` read (Medium). | High / Medium | ● active | [EXP-0705](../experiments/EXP-0705-rom1-magic-2/) |

### MAGIC-682

Listings `evidence/n1/listings/w-R0003.txt` (`R0003..L21838`, 17 instructions; the window stops at its range end)
and `w-L05223.txt` (`L05223..L21850`, 175 instructions; the range end, before the routine returns). Older claims:
`MAGIC-465`, `HERO-256`, `MAGIC-TRAIN-018`, `MAGIC-ARM-014`, `MAGIC-571`, `MAGIC-644`, `MAGIC-404`, `MAGIC-428`,
`MAGIC-450` (`older-claims.tsv`). The span `L21838..L05223` lies between the two windows and is not read in this
experiment: that `[ebp-0x10]` keeps its value to the compare at `L05223`, and that the call is made on every apply,
rest on `MAGIC-TRAIN-018` ("every apply from a book", High) and `MAGIC-465` (the prelude read with no branch to the
epilogue).

- The local. `L05222` calls `R1051` with the caster (`[ebp+8]`) in `ecx`; `L21851..L21837` (`neg eax`,
  `sbb eax, eax`, `inc eax`, `mov [ebp-0x10], eax`) store 1 when the result is 0 and 0 when it is not. `R1051` returns
  caster `+0x4c` masked with 2, the spellbook bit (`MAGIC-TRAIN-018`; its body is not windowed here). So `[ebp-0x10]` is
  0 for a caster with the book bit set and 1 without it.
- The call. `L05223 cmp [ebp-0x10], 0` / `jne L20455` and `L05224 cmp [caster+0x68], 0` / `jne L20455` guard
  the call through the caster's vtable slot `+0x68` at `L02776` with the target and the spell id byte `+8`. With the
  book bit set and no item cast (`+0x68` zero) the call is made. Its body is `MAGIC-TRAIN-018`'s: `R1053` on the two
  hero vtables (round(Mana Cost / 2) to the Sphere school, mage predicate), a stub on the plain actor vtable.
- From the call to the arm. From `L20455` to `L03243` the window's branches are local or leave for the area path:
  `jne L16485` (`L06147`), `jmp L17692` (`L21852`), `jle L17692` (`L09266`), then `jle L21853` when
  spell bytes `+0xe` + `+0xf` are not positive (`L21854..L05186`), `cmp edx, 6` / `je L21853` on the id byte
  (`L05083..L21855`), `cmp ecx, 0xb` / `je L21853` (`L05084..L21856`). The fall-through builds a 0x60-byte
  object and reaches the switch `jmp [ecx*4 + L05081]` at `L19086` on `[ebp-0x14]` - 1 (bounded by `ja L21857` at
  `L21858`) and `jmp L14298` at `L14299`. At `L21853` the id byte is bounded by `cmp [ebp-0x170], 0x1c` / `ja
  L03046` (`L05182..L21859`) and `L03243 jmp [ecx*4 + L03242]` selects the arm by spell id (`MAGIC-ARM-014`).
  No branch in the window targets the epilogue; `MAGIC-465` reads `R0003..L02776` with no branch to the epilogue.
- The arm. `MAGIC-465` reads the Heal arm `L17705`: target health at or below -10 or word `+0x98` zero leaves for the
  epilogue (`L17369..L17884`), and the diplomacy test before them. `MAGIC-404` reads the table entry of id 6 as
  `L03244`, a different entry address from `L17705`; the link from the table to the arm read is Medium and the
  table is not read here. If the entry is that arm, its exits lie after `L03243`, so a call made for a book caster
  precedes them; the arm calls no award (`HERO-256`). Whether a target at -10 or below reaches the apply at all is
  unread.

**Confidence.** High for the local's polarity, the guards, the call and the branches from the call to `L03243`, each a
listed instruction in this experiment's windows. Medium for the span `L21838..L05223` (`MAGIC-TRAIN-018` and
`MAGIC-465`'s reads, not windowed here), for the link from the table entry for id 6 to `L17705` (the table contents
are not read here; `MAGIC-465`, `HERO-256`; `MAGIC-404` gives `L03244`) and for the helper `R1051`, whose body is
`MAGIC-TRAIN-018`'s read, not this experiment's. Whether the target reaches the apply at all (the caller's tests in
the actor tick) is not read here.

**Unknown.** Settle with the original: a hero mage casts Heal from the book at a unit whose health is -10 or below;
record the mana word `+0x9a` and the Heal school's experience before the order and after recovery.

**Amends.** `HERO-256`: the jump at `L19086` is a five-way switch on `[ebp-0x14]` on the path to `L14298`; the
per-spell arm is selected at `L03243`; and `[ebp-0x10]` is 0 for a caster with the book bit. `MAGIC-465`:
`[ebp-0x10]` is read. **Extends.** `MAGIC-TRAIN-018`, `MAGIC-ARM-014`.
## Cast producer distance, cue class record, admission target reads, scroll Teleport message (EXP-0706)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-692 | Producer `R0620` segments: trunc(sqrt(dx²+dy²)) from caster `+8/+0xc` to target `+0x58/+0x5c` (caster `+0x88/+0x8c` with no target word), divided by 200 or 384 toward zero. | High / Medium | ● active | [EXP-0706](../experiments/EXP-0706-rom1-magic-3/) |
| MAGIC-693 | `R0548` loads the class record `[L02113][drawable+0x20]` at entry; its action-8 arm (table index 7, `L02712`) compares clock `+0x94` with that record's `+0x100` before cue slot `+0x60`. | High / Medium | ● active | [EXP-0706](../experiments/EXP-0706-rom1-magic-3/) |
| MAGIC-694 | Admission R0268: no health operand on the target in its window; its one return of 0 (L15295) is the mana refusal; the target also goes to R0269 and R0617, unread. | High / Medium | ● active (amended) | [EXP-0706](../experiments/EXP-0706-rom1-magic-3/) |
| MAGIC-695 | A scroll Teleport (`actor+0x68` set) skips the mana step of `R0268` and sends the cell message `R0618` in that admission unless `caster+0x3c` is 0; the client's first record starts at the caster, the second at the aim point. | High / Medium | ● active | [EXP-0706](../experiments/EXP-0706-rom1-magic-3/) |

### MAGIC-692

Listings `evidence/n1/listings/w-R0620-0.txt` (`R0620..L21900`, 256 instructions, capped) and
`w-R0620-1.txt` (to `L05382`, 121, the range end). Older claims: `ANIM-147`, `SAV-1130`, `SAV-1142`, `AI-LOS-088`,
`ANIM-TELEPORT-167`, `MAGIC-288` (`older-claims.tsv`).

- Target point. `L21901` loads the caster's word `+0x86`; a non-zero word is looked up through `L05558` in the
  hash at `[caster+0xe0]+0x9b8` (`L21902`); a miss jumps to `L21903` (`je` at `L21904`), a hit sets
  `ebx = node+0xc` (`L21905`). `cmp word [caster+0x86], 0` / `je L16993` (`L13632`, `L21906`): with the word
  set the record's `+0x88`, `+0x8c`, `+0x90` take the target's `+0x58`, `+0x5c`, `+0x10` (`L16995..L16479`);
  with it zero they take the caster's own `+0x88`, `+0x8c`, `+0x90` (`L16993..L16994`). `ANIM-TELEPORT-167` reads
  `+0x58/+0x5c` as the footprint centre (cached position plus 128 × (tile extent − 1)).
- Caster point. `L21907` and `L21908` read the caster's `+8` and `+0xc`, its raw point, not the cache and not the
  footprint centre.
- Arithmetic. dx = record `+0x88` − caster `+8` (`L21909..L21910`), dy = record `+0x8c` − caster `+0xc`
  (`L21911..L21912`); each is squared by a 32-bit `imul` (`L21913`, `L21914`), loaded by `fild`, summed by
  `faddp`, rooted by `fsqrt` (`L21915`) and converted by `R0279` (`L21916`), which `AI-LOS-088` reads as
  `__ftol` with truncation toward zero. The squares are 32-bit products: a difference above 46340 fine units would
  wrap; no test guards it in the window.
- Division. The picture `+0x20` minus 10, bounded by `cmp eax, 0x32` / `ja L03010` (segments 0), indexes the byte
  table `L05380` and the dword table `L05382` (`L05379`, `L05381`; their contents are `ANIM-147`'s read, not
  this experiment's). Arm `L21917` multiplies by `0x51eb851f`, shifts `edx` right by 6 and adds the sign bit: a
  signed division by 200 truncated toward zero. Arm `L21918` does the same with `0x2aaaaaab`: a division by 384.
  Both store record `+0xa0` (`L21919`, `L21920`); the other arms store 13, 1, 21 or 0.

**Confidence.** High for the operands, the order of operations and the two divisions: listed instructions. Medium for
the unit (the fine coordinate of `SAV-1130`, 256 per cell and 8 per pixel, inferred there), for `+0x58/+0x5c` being
the footprint centre (`ANIM-TELEPORT-167`) and for the picture-to-arm mapping (`ANIM-147`'s table read).

**Unknown.** Settle with the original: cast Fire Arrow (picture 10) and Fire Ball (picture 12) at a unit and at a cell
and record, on the client, the caster's `+8`, `+0xc`, the target's `+0x58`, `+0x5c` and the new record's `+0xa0`.

**Amends.** None. **Extends.** `ANIM-147`, `SAV-1142`.

### MAGIC-693

Listings `evidence/n1/listings/w-R0548-0.txt`, `w-R0548-1.txt`, `w-R0548-2.txt` (`R0548..L21921`, 256, 256 and
33 instructions) and `evidence/n2/tables.tsv` (`t L02482`, 8 targets). Older claims: `MAGIC-TELEPORT-371`,
`MAGIC-TELEPORT-359`, `MAGIC-CASTANIM-029`, `ANIM-STATE-002`, `ANIM-107`, `ANIM-106`, `ANIM-117`, `ANIM-118`,
`HERO-190`, `MAGIC-426` (`older-claims.tsv`).

- Load. `L02636 mov eax, [esi+0x20]`, `L05327 mov ecx, [L02113]`, `L02637 mov edi, [ecx+eax*4]`: `edi` is the
  class record of the drawable's `+0x20` at the call's entry. `L21922` loads the vtable into `ebx`; the virtual
  `+0x50` call at `L02575` follows the load, so a class change inside it is not seen by `edi` in this call.
- Dispatch. With run counter `+0xa0` non-zero (`L02548`, `jne L21923`), the action byte `+0x84` minus 1, bounded
  by `cmp eax, 7` / `ja L02707`, indexes the table `L02482` (`L21924`); entry 7 (action 8) is `L02712`. No
  instruction between `L02637` and `L21924` writes `edi`; the writes of `edi` in the listings lie in other arms.
- Arm. `L02712 mov ecx, [esi+0x94]`, `L21925 mov eax, [edi+0x100]`, `cmp` / `jne L02720`, `L02719 call [ebx+0x60]`:
  the cue slot (`MAGIC-TELEPORT-359`: `L13062`) runs when the clock equals the class record's `+0x100`, the
  AttackDelay of `MAGIC-TELEPORT-371`.
- So the AttackDelay is the drawn class's: the record indexed by the drawable's `+0x20`, which the client derives from
  equipment (`ANIM-106`, `ANIM-107`); a map-placed hero before his first equipment message holds 1 or 23
  (`MAGIC-426`).

**Confidence.** High for the load, the table entry and the compare. Medium for `+0x20` being the drawn class index
(`ANIM-106`, `ANIM-107`) and for its value on a given frame (`MAGIC-426`, `ANIM-117`).

**Unknown.** Settle with the original: a hero mage casts Teleport after a weapon change; record the drawable's `+0x20`
and the clock at which the cue starts.

**Amends.** None. **Extends.** `MAGIC-TELEPORT-371`, `MAGIC-TELEPORT-359`, `ANIM-118`.

### MAGIC-694

Listing `evidence/n2/listings/w-R0268.txt` (`R0268..R0269`, 201 instructions, to `ret 0x10`); derived
`evidence/derived/d1-counts.tsv` (`n2_w-R0268_target_health_operands` 0). Older claims: `MAGIC-CAST-003`,
`MAGIC-TELEPORT-371`, `MAGIC-316`, `MAGIC-340`, `MAGIC-376`, `MAGIC-310`, `MAGIC-485`, `MAGIC-287`, `MAGIC-406`,
`MENU-CAST-153` (`older-claims.tsv`).

- Arguments. `[ebp+8]` is the caster (`R0442` at `L01998`), `[ebp+0xc]` the target.
- Mana. With `R0442` non-zero and caster `+0x68` zero (`L21926..L14736`), cost word `+0xc` is compared with
  mana `+0x9a` (`L05054`, `jle L21927`); a larger cost returns 0 (`L15295`), else the cost is subtracted
  (`L05055`, `L05057`). `L15295` is the routine's only return of 0; the others return 1 (`L14662`,
  `L06150`, `L14663`, `L14664`).
- Target reads. `cmp [ebp+0xc], 0` (`L21928`); the position record and the size slot `vt+0x1c` (`L18235`, size
  above 1 adds the axes of `R0863` and `R0862`); identity with the caster (`L18587`, `je L18588`). No
  instruction in the window has an operand at `+0x94` or `+0x96`. The target pointer also goes on to `R0269`
  (`L16971..L03027`) and to the target sender `R0617` (`L21929..L03024`); neither is read here
  (`MAGIC-287` reads their senders' effects, not a health test).
- Heal at a full target. In the admission window the target is not tested for health, so the admission admits it and
  charges mana (`MAGIC-406`); the Heal arm caps the amount at maximum minus current, 0 for a full target
  (`MAGIC-485`).
- Click and hover gates. Not read here. `MENU-CAST-153` reads cursor replacement and a click body with no repeated fog
  test; it leaves the cursor adapter, the move builder, the panel helpers and the input dispatcher unread and says
  nothing of health.

**Confidence.** High for the body's compares and target operands in the window. Medium for the helpers called on the
target (`R0287`, `R0289`, `R1010`, `L05872`, `R0863`, `R0862`, `L06144`), whose bodies are not read
here, and for the two routines the target pointer reaches (`R0269`, `R0617`). Unknown for the click and hover
gates.

**Unknown.** Whether a click or hover gate refuses Heal at a full target. Settle with the original: cast Heal from
the book at a unit at maximum health, by click and by hover; record mana `+0x9a` before and after and whether message
`0x86` is sent.

**Amends.** None. **Extends.** `MAGIC-CAST-003`, `MAGIC-340`, `MAGIC-485`, `MAGIC-287`.

**Amended.** By `MAGIC-722`: in one EN run a click with Heal on a unit at maximum health reached this admission, took `L21927` and lowered the caster's mana by the cost 5 at `L21928` (no refund seen, Medium); the hover gate stays Unknown.

### MAGIC-695

Listings `evidence/n2/listings/w-R0268.txt` and `evidence/n1/listings/w-R0620-0.txt`, `w-R0620-1.txt`. Older claims:
`MAGIC-317`, `AI-617`, `AI-610`, `MAGIC-TELEPORT-371`, `MAGIC-TELEPORT-358`, `MAGIC-376`, `MAGIC-DELIVERY-170`,
`ANIM-147`, `ANIM-TELEPORT-167`, `MAGIC-288`, `MAGIC-287`, `AI-829` (`older-claims.tsv`). `MAGIC-TELEPORT-371` already
read `R0268` whole with the same branches; this claim adds the scroll skip and the client records.

- Server. The scroll arm stores the scroll in `actor+0x68` (`AI-617`); `L05053 cmp [caster+0x68], 0` / `jne L14665`
  skips the mana block. A non-mage whose `+0x74` is non-zero and equal to `+0x68` returns 1 at `L14662` with no
  send (`L18588..L21930`, `MAGIC-376`). For a Spell whose parameter 5 is not 2 (`L03034`, `jne L18656`),
  `R0416(caster)` returns 1 when the caster's `+0x3c` is 0 and the routine returns 1 at `L06150` with no send.
  Otherwise the Spell Target test `R0621` (`L05216`) zero sends the cell message `R0618` on `L00522` with
  the point built at `[ebp-0xc]` (`L21931..L03025`). The branches are `L03034 cmp [eax], 2` / `jne L18656`,
  `L03033 call R0416` / `je L21932`, `L05216 call R0621` / `je L21931`. Teleport reaches `R0618`
  only when its Spell Target is not 1 and its Delivery is not 2: those two values are data (`MAGIC-287`: parameter 4 is
  the Spell Target, parameter 5 the Delivery; `MAGIC-DELIVERY-170`), not read in this experiment. `R0416` is read by
  `AI-829` (returns nonzero when `caster+0x3c` is zero). The admission is called from the actor tick (`L01994`,
  `L01995`, `AI-610`), so the message leaves in the admission's tick; the send sub-tick goes to `actor+0x138`
  (`MAGIC-TELEPORT-371`).
- Client start records. Picture 60 skips the ShootOffset branch (`L21933 cmp [ebp+0xa4], 0x3c` / `je L05375`): the
  first record's `+8` is caster `+0x58` + (class `+0x8c` − class `+0x84`) / 2 − class `+0x34` (`cdq`, `sub`, `sar`:
  halving toward zero) and `+0xc` the same with `+0x5c`, `+0x90`, `+0x88`, `+0x38` (`L05375..L16482`). For picture
  60 (`L21934`) a copy is built by `L03008` (`L03009`); its `+8` and `+0xc` take the copy's `+0x88`, `+0x8c` plus
  the same half extents minus class `+0x34`, `+0x38` (`L21935..L13399`), and `+0x10` its `+0x90`: the aim point.

**Confidence.** High for the branches and stores listed. Medium for which actors hold `+0x3c` zero (the executor gate
`L01796` of the older claims; no writer census here), for `+0x74` (`MAGIC-376`), for the scroll's Spell parameter 5
(`MAGIC-DELIVERY-170`) and for `+0x88/+0x8c` being the aim point of a cell message (`MAGIC-288`).

**Unknown.** Settle with the original: read a Teleport scroll from the pack of a hero and record the sub-tick of the
`0x86` message, `actor+0x138`, and the two records' `+8`, `+0xc` on the first client frame.

**Amends.** None. **Extends.** `MAGIC-317`, `MAGIC-TELEPORT-371`, `MAGIC-TELEPORT-358`, `MAGIC-287`, `AI-829`.
## Fire Sacrifice first stage step, trail sheet and bolt tag, projectile screen point (EXP-0707)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-702 | On the scheduler path a Fire Sacrifice area object applied in step c's actor pass is first driven in step c+1's area pass, before that step's actor pass; the same world object at both is Medium (PARTY-SESSION-008); health write Medium. | High / Medium | ● active | [EXP-0707](../experiments/EXP-0707-rom1-magic-4/) |
| MAGIC-703 | Draw `R0556`'s trail loop stamps frame i of sheet `[L02869+4k]`: k 0 for code 10, 1 for code 12, else the draw's third argument; `R1089` pushes tag i mod 7 per victim for code 0x24, 0x22 for code 0x22. | High / Medium | ● active | [EXP-0707](../experiments/EXP-0707-rom1-magic-4/) |
| MAGIC-704 | The screen point the projectile draw R0556 reads is +0x50/+0x54, which R0614 stores as sar(cache x, 3) − 32·view x (ANIM-TELEPORT-167, ANIM-177): 8 fine units per map pixel; which call precedes the first drawn frame is not read. | High / Medium | ● active (amended) | [EXP-0707](../experiments/EXP-0707-rom1-magic-4/) |

### MAGIC-702

Listings `evidence/n3/listings/w-R0147.txt`, `w-R0075-0.txt`; `evidence/n5/listings/w-R0260.txt`, `w-R0454.txt`,
`w-R0455.txt`, `w-R0099-0.txt`, `w-R1540-0.txt`; counts `evidence/derived/d1-counts.tsv`. Older claims:
`MAGIC-463`, `AI-870`, `AI-922`, `MAGIC-187`, `MAGIC-197`, `SAV-1427`, `PARTY-SESSION-008`, `UNIT-GATE-012` (`older-claims.tsv`), with their committed listings
(EXP-0650 `q2-world-step-R0193.txt`, EXP-0656 `h-L18215.txt`, EXP-0659 `a-R0426.txt`, `a-L21963.txt`).

- Registration. Both registrar calls of the cast arm (`L05395`, `L03053`) pass the list
  `*(*(X+0x14)+4)+4` with `X = [L00285]` loaded at the call (`MAGIC-197`, High; EXP-0656 and EXP-0659 listings).
- World step. `R0193` has 2 rel32 call sites (`L01864` in `R0075`, `L01863` in `R0147`). Each passes
  the routine's own `this`: `L21964 mov [ebp-8], ecx` and `L20360 mov ecx, [ebp-8]`; `L21965 mov [ebp-0x74],
  ecx` and `L21966 mov ecx, [ebp-0x74]`, with no other store to either slot in the windows.
- Scheduler tick. `R0147` has 4 rel32 call sites; each loads `ecx` from `[L00285]` just before the call
  (`L21967`, `L21968`, `L21969`, `L21970`). So on this path the world-step object is `X`.
- Area pass. `R0193` increments `X+4`, calls `R0191`, then `R0426` with `ecx = [X+0x14]` (`L21971`), then
  the actor pass `R0427` (`L01867`). `R0426` ends with `ecx = [[X+0x14]+4]` and `call R0641`
  (`L21972..L03066`), which walks the list at `ecx+4` and calls each entry's `vt+0x18` (`AI-922`). That list is
  `*(*(X+0x14)+4)+4`, the registration list.
- Order. The cast applies in the actor pass of the step whose counter is c (`MAGIC-463`). The next step increments
  the counter to c+1 and runs the area pass before its actor pass, so the area object's first driver call, stage 0
  (`MAGIC-463`: stages on driver calls 0, 3, 6), is in step c+1. Its occupant call reaches `vt+0x3c`; for a
  DirectDamage that slot is `R0564`, which subtracts the returned word from victim `+0x94` in the stage call
  (`AI-870`).

**Confidence.** High that the world-step object on the scheduler-tick path is the dword at `L00285` read at each
call, and that the area pass walks the registration list: every load named is a listed instruction. Medium for the
health write in step c+1: the DirectDamage slot identity is `UNIT-AREADIRECT-072`'s table read, and the stage gate
`R0631` on driver call 0 is `MAGIC-463`'s read. Medium for the turn-loop path: `R0075` is called once
(`L16817`) with `ecx = [ebp+8]` of `R0261`, whose argument is not traced. That registration and the next step use one world object rests on `PARTY-SESSION-008`'s census of the writers of `[L00285]` (the allocator `L07321`, `L07322` in `R0119`, the teardown `L07323`); that card grades its writer-set clause Medium and the census was not rerun here. `SAV-1427` (High / Medium) reads one `R0147` call: `R0193` is its last call, and `UNIT-GATE-012` (High / Medium) reads the same dword as the server singleton. Read in the EN `rom.exe`; the RU `rom.exe` has the same SHA-256 (`d1-counts.tsv`, `rom_exe_ru_equals_en`), which is not a second witness.

**Unknown.** Settle with the original: cast Fire Sacrifice beside a unit and record the world counter (`X+4`) on the
step whose actor pass applies the cast and on the step the unit's health word changes.

**Amends.** `AI-922`, `MAGIC-187`: their Medium on the identity of the registration list and the list the area pass walks is answered for the four scheduler-tick sites, at Medium for the cross-step object. **Extends.** `MAGIC-463`, `AI-870`, `MAGIC-197`, `SAV-1427`, `PARTY-SESSION-008`.

### MAGIC-703

Listings `evidence/n3/listings/w-R0556-0.txt`, `w-R0556-1.txt`, `w-R1089-0.txt`; tables `evidence/n1/tables.tsv`,
`evidence/n2/pushes.tsv`. Older claims: `ANIM-142`, `ANIM-BOLTDRAW-034`, `ANIM-PROJ-026`, `ANIM-140`, `MAGIC-280`,
`MAGIC-275`, `MAGIC-BOLTLIST-071`, `ANIM-109` (`older-claims.tsv`).

- Trail sheet. In the default draw arm's trail loop (`ANIM-142`: frame = i for point i, oldest first, through slot
  `R1785`), the sheet index is chosen at `L13615..L13616`: `[esi+0x20]` minus 10 is zero → `ebp = 0`
  (`L21973 je L21974`); minus 2 more is zero → `ebp = 1` (`L21975 jne L13447` not taken); otherwise
  `ebp = [esp+0x3c]` (`L13447`). The routine returns with `ret 0xc` after `add esp, 0x20` and four pushes, so at
  that point `[esp+0x3c]` is its third stack argument; the windows hold no store to it. The sheet is
  `[L02869 + 4*ebp]` (`L13616`). The loop runs only when `+0x140` is nonzero (`L21976 test`, `je L13614`).
- Arm choice. The draw indexes the type table `[L02822]` by `+0x20` (`L02842`) and dispatches through the jump
  table at `L05529` (`L21977`); arm choice reads no producer field.
- Bolt tag. `R1089` (`vtL02587` slot `+0x50`) tests `+0x20`: minus 0x22 zero → `L05523` (`L05522`); minus 2
  more nonzero → exit (`L05525 jne L05526`). For code 0x24 it loops over the victim key array `+0xac`, count
  `+0xb0` (`L21978..L21979`, `cmp ebx, eax` / `jl`), and for loop index ebx computes `edx = ebx mod 7`
  (`L05565 mov esi, 7`, `cdq`, `idiv esi`) and pushes edx first (`L05566`) before four doubles and
  `call R1090` (`L05527`). For code 0x22 the first push is the immediate 0x22 (`L05559`, call `L05528`). The
  generator stores that argument as the tag byte at record offset 6 (`ANIM-BOLTDRAW-034`), and the 0x24 arm draws
  frame phase + 5·tag (`ANIM-BOLTDRAW-034`).

**Confidence.** High for the sheet selection, the dispatch on `+0x20` and the two tag pushes: listed instructions in
whole windows. Medium for a weapon-borne picture-36 release: it takes the code-0x24 arm and the `i mod 7` tags only if
its client record carries code 0x24; which message builds that record for a weapon strike is not read
(`ANIM-109` lists the code-36 builders). The `[L02869+4k]` read for codes other than 10 and 12 is reached only when
`+0x140` is nonzero; `ANIM-140` finds appends for pictures 10 and 12 only and did not search other writers. Read in the EN `rom.exe`; the RU `rom.exe` has the same SHA-256 (`d1-counts.tsv`, `rom_exe_ru_equals_en`), which is not a second witness.

**Unknown.** Settle with the original: a hero whose weapon casts Lightning strikes two units; record the client
record's `+0x20`, `+0xac` count and the tag bytes of its points on the first frames.

**Amends.** None. **Extends.** `ANIM-142`, `ANIM-BOLTDRAW-034`, `MAGIC-275`, `MAGIC-BOLTLIST-071`.

### MAGIC-704

Listing `evidence/n3/listings/w-R0556-0.txt`; entries `evidence/n4/entries.tsv`; stores
`evidence/n3/dispstores.tsv`. Older claims: `ANIM-TELEPORT-167`, `ANIM-PROJ-026`, `ANIM-BOLTDRAW-034`, `ANIM-177`, `SAV-1203`, `SAV-1323`
(`older-claims.tsv`).

- Conversion. `ANIM-TELEPORT-167` (High for the arithmetic) reads `R0614`: screen `+0x50` = arithmetic shift right
  of cache x `+0x28` by 3 minus 32 times the view origin x, `+0x54` alike from `+0x2c`. The stores sit at `L21980`
  and `L21981` (`dispstores.tsv`), whose nearest call target at or below is `R0614` (`entries.tsv`). The shift is
  a floor division by 8, so one map pixel is 8 fine units.
- Draw. `R0556` reads `+0x50` (`L21982`) and `+0x54` (`L21983`) and no other position: x = `+0x50` −
  trunc(entry `+0x1c` / 2) (`cdq`, `sub eax, edx`, `sar eax, 1`, `L02895..L02846`); y = `+0x54` − trunc(entry
  `+0x20` / 2) − `+0x10` − `+0x68` (`L02847..L02851`). The bolt arms then subtract 8 from each point
  (`ANIM-BOLTDRAW-034`).

**Confidence.** High for the draw's operands and the shift (the latter at `ANIM-TELEPORT-167`'s grade). Which call of `R0614` precedes the first paint is Medium: `ANIM-177` (High) binds `R0614` to the projectile table; `SAV-1203` reads that the driver `R0558` does not call it and the view rebuild does; `SAV-1323` reads the state arm's one call at `L16513`, skipped while client world `+0x80` is 0. Also unread: the other screen-field stores (`L21984`, `L21985` in `R2159`; 320 and 255
stores of displacements 0x50 and 0x54 outside the zone) are not read. Read in the EN `rom.exe`; the RU `rom.exe` has the same SHA-256 (`d1-counts.tsv`, `rom_exe_ru_equals_en`), which is not a second witness.

**Unknown.** Settle with the original: fire a projectile and record its `+0x08`, `+0x28`, `+0x50` and the view origin
on its first drawn frame.

**Amends.** None. **Extends.** `ANIM-TELEPORT-167`, `ANIM-PROJ-026`, `ANIM-177`, `SAV-1203`, `SAV-1323`.
**Amended.** By `MAGIC-726`: in one EN run the first drawn frame of each of two Fire Ball projectiles read the `+0x50` stored by the `R0614` call of the same frame (at `L21980`), not the creation-time store.
## Readers of the modifier protection words and the fold's reach (EXP-0708)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-712 | No routine refolds Unit modifier protections `+0x102..+0x10c`: `R0840` has 2 rel32 sites, `L17042` none; 18 word operands outside `L13163..L15278` in routines whose nearest rel32 target at or below is a client routine (Medium). | Medium | ● active | [EXP-0708](../experiments/EXP-0708-rom1-magic-5/) |

### MAGIC-712

Census `evidence/n1/disprange.tsv` (every base-register operand with displacement in `[0x102, 0x10e)` over `.text`),
`evidence/n1/callers.tsv`, `evidence/n1/dwordrefs.tsv`, `evidence/n2/entries.tsv`; counts
`evidence/derived/d1-counts.tsv`. Older claims: `MAGIC-484`, `MAGIC-476` (`older-claims.tsv`).

- Operands: 254 over `.text`; 25 in `L13163..L15278`: 24 in `L22031..L22032`, the kind 20..25 arms of the
  dispatcher `R0843` (`MAGIC-476`), and `L16297`, the indexed store of the `#modify` setter `R1562`.
- Reduction outside that range over `+0x102..+0x10e`: dropping dword, byte and qword operands, `lea`, `esp`- and
  `ebp`-based operands and odd displacements leaves 18 word operands. Each operand's nearest rel32 target at or below is
  an entry candidate, not a proven owner (`entries.tsv`): `R0509` 4 times (the client message dispatcher of
  `SAV-1323`), 10 in `L17152..L22033` (`R1652`, `R2159`, `R1015`, `L02828`, `R0893`, `R0590`), and
  4 others (`R0284`, `R0808` three times).
- Fold reach: `R0840` has 2 rel32 sites, `L04002` (in the creation routine `R0184`) and `L03969` (Human
  derive); `L17042` has none; neither address occurs as an image dword. `MAGIC-484` reads that the fold adds the
  0x16-byte block at actor `+0xfe`, which spans `+0x102..+0x10c`, into the live block at `+0xbe`, and that the Unit
  family's `vt+0x50` (`R0836`) reads no modifier word.
- Composed: in the server code the words are read by the dispatcher arms (add, floor at 0), written by the setter, and
  folded into the live protections by block only at creation and in the Human derive. A monster Unit that takes a
  Protection effect after creation changes only its modifier words.

**Confidence.** High for the census counts and the rel32 and dword censuses. Medium for the composition: the bases of
the 18 word operands are not traced, so their object is inferred from the routines' address family only; the dropped
dword operands are not read one by one; a call through a register or a table to a routine holding a block copy is
outside the censuses; the nearest rel32 target is an entry candidate, not a proven owner. Read in the EN `rom.exe`;
the RU `rom.exe` has the same SHA-256 (`d1-counts.tsv`), which is not a second witness.

**Unknown.** Settle with the original: cast Protection from Fire on a monster, then strike it with Fire Arrow beside an
unprotected twin, and record its `+0x102` and `+0xc4` before and after.

**Amends.** `MAGIC-484`: its 86 owners of operands at `+0x102..+0x10d` outside `L13163..L15278` are a different
population from this census over `+0x102..+0x10e` (254 operands over `.text`, 25 inside, 18 word operands outside after
dropping dword, byte, qword, `lea`, `esp`/`ebp`-based and odd-displacement operands, each in a routine whose nearest
rel32 target at or below is a client routine, Medium); the two counts are both stated and not reduced one to the other.
**Extends.** `MAGIC-476`.
## Target height at the cast producer and the driver; kind-9 cell at the map edge (EXP-0708)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-713 | Resolving driver calls copy `+0x58`, `+0x5c`, height `+0x10` into aim `+0x88`, `+0x8c`, `+0x90` (`L16519..L02826`); constructor `R1652` stores `ebx` at `+0x10`, zeroed at `L16992` before unread call `L05586` (value 0 Medium). | High / Medium | ● active | [EXP-0708](../experiments/EXP-0708-rom1-magic-5/) |
| MAGIC-714 | Kind-9 step cell is two 8-bit adds (`L22029`, `L22030`): cell 0 with step −1 gives 255 and step −n gives 256 − n; no compare sits between the adds and the store `L05168`; accepted orders apply only cells in 8..width−9 and 8..height−9. | High / Medium | ● active | [EXP-0708](../experiments/EXP-0708-rom1-magic-5/) |

### MAGIC-713

Listings `evidence/n2/listings/w-L02817.txt` (78 instructions, `L02817..L22034`),
`evidence/n3/listings/w-R1652.txt` (42 instructions, `R1652..L22035`; the `ret` at `L17337` is not in the
window), `evidence/n3/listings/w-R1015.txt` (11, whole);
stores `evidence/n2/dispstores.tsv`; counts `evidence/derived/d1-counts.tsv`, `d2-counts.tsv`. Older claims:
`SAV-1323`, `AI-675`, `ANIM-139`, `ANIM-143`, `ANIM-PROJ-025`, `ANIM-CATEGORY-084`, `ANIM-177` (`older-claims.tsv`).

- Driver `R0558`, with action byte `+0x84` = 1 (`dec eax`, `jne L05517` at `L05515`, `L05516`), target ID
  `+0x86` nonzero (`cmp cx, di`, `je L02829` at `L16520`, `L16521`) and the ID found in the hash `+0x9bc/+0x9c0`
  (`je L13254` at `L13442` on a miss): it loads the target `[entry+0xc]` and stores aim x `+0x88` = target
  `+0x58` (`L02824`), aim y `+0x8c` = `+0x5c` (`L02825`) and aim height `+0x90` = target `+0x10` (`L22036`,
  `L02826`), then sets `+0x85` from `L02828` (`L13444`). This is the driver's one `+0x90` store
  (`d1-counts.tsv`: 1 in `R0558..L03000`).
- Producer: `R0620` copies target `+0x10` to the new record's `+0x90` at the cast frame (`L16479`, `AI-675`).
- Writers of a drawable's `+0x10` read here: the constructor `R1652` stores `ebx` at `L22037`; `ebx` is zeroed at
  `L16992` and not written again in the window, and the call `L05586` at `L22038` lies between (body not read, so
  the stored value 0 is Medium); `R1015` stores its fifth stack dword (`[esp+0x14]` at `L22039`,
  store `L22040`); `ANIM-CATEGORY-084`: CAirUnit construction stores 16. Not read: 21 non-stack `+0x10` stores in
  the client state arms `L17150..L17151`, the store `L22041` (after the `ret` that ends `w-R0893`) and 2259
  stores outside the zones (`d2-counts.tsv`).
- Composed: the producer and every resolving driver call read the target's `+0x10` as it stands at that call; the first
  driver call (in the record's creation tick when the sweep reaches it, `ANIM-113`) overwrites the producer's copy with
  the same field. A ground drawable built by `R1652` holds 0 until another writer runs; the terrain height `+0x68`
  that `R0614` derives (`ANIM-177`) is not copied into the aim.

**Confidence.** High for the driver's conditions and stores and the two routine stores, read as instructions. Medium for
the value at a given call: the client-arm writers and the callers of `R1015` are not read, so a per-message rewrite
of `+0x10` between the producer and the first driver call is not excluded. Medium for the value 0 the constructor
stores, which rests on `L05586` preserving `ebx` (body not read). Read in the EN `rom.exe`; the RU `rom.exe`
has the same SHA-256 (`d1-counts.tsv`), which is not a second witness.

**Unknown.** Settle with the original: cast Fire Arrow at a flying unit and at a ground unit; record the target's
`+0x10` and the record's `+0x90` at the producer and at each driver call.

**Amends.** `SAV-1323`: the driver's copy under its four conditions also stores aim height `+0x90` from the target's
`+0x10` (`L22036`, `L02826`). **Extends.** `AI-675`, `ANIM-139`.

### MAGIC-714

Listing `evidence/n3/listings/w-L05161.txt` (35 instructions, `L05161..L05163`); counts
`evidence/derived/d2-counts.tsv`. Older claims: `MAGIC-238`, `MAGIC-237`, `MAGIC-221`, `AI-1261`, `MAGIC-REACH-180`,
`MAGIC-450`, `MAGIC-RING-048` (`older-claims.tsv`).

- Step: `al` = cell x (`R0299`, `L22042`), `dl` = `plane+0x58eb0+dir` (`L06094`), `add al, dl` (`L22029`);
  `al` = cell y (`R0300`, `L22043`), `bl` = `plane+0x58eb8+dir` (`L06095`), `add al, bl` (`L22030`). Both adds
  are 8-bit (`d2-counts.tsv`: 2): cell 0 with step −1 gives 255 and step −n from cell 0 gives 256 − n. The word
  `(y << 8) + x` is formed by `shl edx, 8` and `add edx, eax` and stored at `ord+0x3c` (`L05168`) after kind 9 at
  `ord+0x08` (`L06096`). No compare or clamp instruction sits between the adds and the store in the listing; the
  bodies of `R0051`, `R0299` and `R0300` are not read here.
- Composed with older claims: the executor's gate `R0086` requires the facing to match and the larger cell distance
  from the caster to be at most the reach (`MAGIC-REACH-180`), so a step cell one cell off the caster's edge passes it,
  and a wrapped cell (255) fails it and is approached (`AI-1261`: zero goes to the approach with the stored cell); the
  install copies the cell bytes to `actor+0x60/+0x61` (`AI-1261`); action 0xe passes them to `R0003` with no
  adjustment (`MAGIC-450`); the area generator applies a stage cell only when `8 <= x <= width-9` and
  `8 <= y <= height-9` and skips the others (`MAGIC-RING-048`). For Acid Stream every stage cell lies on the far side
  of the step cell from the caster, so an order whose step cell is outside that range applies no cell.

**Confidence.** High for the two 8-bit adds and for the absence of a compare or clamp instruction between the adds and
the store in the listing. Medium for the cell values the called helpers return (`R0051`, `R0299`, `R0300` not
read here), and for the composition: whether a caster can stand at cell 0 or at width−1/height−1 (so whether the wrap is
reachable), the approach to a wrapped cell, and the cast's cost when no cell applies are not read. Read in the EN
`rom.exe`; the RU `rom.exe` has the same SHA-256 (`d1-counts.tsv`), which is not a second witness.

**Unknown.** Settle with the original: a creature that casts Acid Stream standing on the first playable row with its
victim along the edge; record `ord+0x3c`, `actor+0x60/+0x61`, its mana and the cells hit.

**Amends.** `MAGIC-238`: its open edge clause is read: the adds wrap at 8 bits and no compare or clamp instruction sits
between the adds and the store in the listing (the bodies of `R0051`, `R0299` and `R0300` are not read here).
**Extends.** `AI-1261`, `MAGIC-REACH-180`, `MAGIC-450`, `MAGIC-RING-048`.
## Fire Ball and Lightning casts by click in a run of the original (EXP-0709)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-723 | EN run: 4 book Fire Ball clicks reach `R0003` with a null target and the clicked cell; record = that cell; `+0x4a` 6, 6, 2, 0. | High / Medium | ● active | [EXP-0709](../experiments/EXP-0709-rom1-runs-magic/) |
| MAGIC-724 | EN run: transport `+0x4c` starts 2, 3, 5, 9 for Fire Ball (client length equal) and 10 for 45 Lightning casts; falls 1 per hit. | High / Medium | ● active | [EXP-0709](../experiments/EXP-0709-rom1-runs-magic/) |
| MAGIC-725 | EN run: Fire Ball at a cell 22 cells off: first approach sub-tick ord+8 9, ord+0x14 13, ord+0x3c the cell; mover `+0x6c` 1, `+9` 13. | High / Medium | ● active | [EXP-0709](../experiments/EXP-0709-rom1-runs-magic/) |

### MAGIC-723

Run: EXP-0709 launch 3, the EN `rom.exe` under `tools/origrun` live mode. Setup means 1: the owner save `game0069.sav`
(label "recasted", map `141.alm`, written by the EN original), loaded from the main-menu LOAD screen. Means 3: clicks
on the original's own window (the Fire Ball button of the selected mage's spell bar, then a cell). No poke, no table
change. Derived tables `evidence/derived/l3/apply.tsv`, `area.tsv`, `counts.tsv` (generator
`evidence/scripts/cast.py`); probes break and continue at once and hold nothing.

- Caster: the party mage, run id 4, type 35, the only caster of these casts. The tooltip of the button gave cost 30 and
  range 13.
- Entry. Four casts, four hits of `R0003` with return address `L06168`: caster as first argument, target 0, byte
  arguments equal to the clicked cell: (38, 33) and (36, 32) from (41, 33), (44, 33) from (36, 32), (31, 24) from
  (37, 37). The first click was on a party unit standing on (38, 33); the target argument was 0 there too.
- Record. At the call `L03047` the record passed to `R0652` held each clicked cell, fine bytes 128 and 128, the
  cell word y*256 + x, and the radius byte 1.
- Facing. The value stored at `L05428` was 6, 6, 2 and 0. The sector rule of `MAGIC-571` gives 6, 6, 2 and 0 for
  these caster and cell pairs.
- Other entries of the same routine in the run: one Heal autocast by the same mage on a damaged party unit (target set,
  byte arguments 0, 0, return `L20965`), 45 casts of the spell the tooltip names Lightning (target a party unit,
  byte arguments 0, 0, return `L22076`; the routine holding that return was not read) and, after a second LOAD, one
  self-target cast (return `L20965`).

**Confidence.** High for the arguments, the record and the stored facing of these four casts: probe reads at listed
instruction addresses (`R0003` entry, `L03047`, `L05428`). Medium as a rule for every book point cast: one
caster, one spell, four cells, all targets on fine 128.

**Unknown.** A weapon-borne release of Fire Ball (no party unit wore a staff that casts it) and a target of body size 2
(no such unit within reach): the points `MAGIC-571` and `MAGIC-449` derive for a non-null victim stay unobserved. Whether
a Fire Ball click on an enemy unit also passes a null target was not run.

**Amends.** None. **Extends.** `MAGIC-571` (its facing rule observed on point casts), `MAGIC-540` (the action 0xe call
of `R0003` with the cell bytes, return `L06168`).

### MAGIC-724

Run and setup as for the Fire Ball casts above (EXP-0709 launch 3; means 1 and 3; the Lightning casts were ordered by a Ctrl+click on a
party unit, which repeated the cast until that unit died). Derived tables `evidence/derived/l3/transport.tsv`,
`client.tsv`, `apply.tsv` (generator `evidence/scripts/cast.py`).

- Transport. Each cast built one object through `R0633`. Its third stack argument (low word) was 384 for each Fire
  Ball and 60 for each Lightning cast. The word `+0x4c` read at entry to `R0634` was, per hit: 2, 1; 3, 2, 1;
  5, 4, 3, 2, 1; 9, 8, ..., 1 for the four Fire Ball casts, and 10, 9, ..., 1 for each of 45 Lightning casts. No hit
  followed the hit that read 1. Successive hits of one transport lay about 31 ms apart in the harness clock (no tick
  number was read at these probes).
- Client. The cast spawner read at `L05381` a client distance of 768, 1305, 2063 and 3665 for the Fire Ball casts
  (256 per cell of straight-line distance between the caster's and the clicked cell) and stored at `L22077` the
  flight length `+0xa0` 2, 3, 5 and 9, picture 12. Each Lightning cast gave distance 1055, picture 36 and length 13.
- So for these four Fire Ball casts the first transport count and the client length were equal, each the client
  distance divided by 384 and truncated. For Lightning the transport count was 10 with distance 1055 and divisor 60.

**Confidence.** High for the values of this run (probe reads at `R0633`, `R0634`, `L05381`, `L22077`).
Medium that the 384 argument is the spell table's parameter 7 (the table was not read here) and that the equal counts
hold at other distances. The picture 36 for the spell the tooltip names Lightning is id 14 by `ANIM-110` and the picture rule
`2*id + 8` (Medium; not re-read here).

**Unknown.** The client flight counter `+0x94` per tick (no client tick routine was broken on). Lightning at a second
distance (two Ctrl+clicks from about 8 cells gave no cast). The tick numbers of the transport hits.

**Amends.** None. **Extends.** `MAGIC-DELIVER-035`, `MAGIC-DELIVERY-170`, `MAGIC-CASTCLOCK-171` (the override to 10
observed for this spell), `ANIM-110` (spell 14, picture 36), `SAV-CASTCONT-1006` (`+4c` is the delivery counter).

### MAGIC-725

Run and setup as for the Fire Ball casts above (EXP-0709 launch 3; means 1 and 3). Derived tables `evidence/derived/l3/orders.tsv`,
`apply.tsv` (generator `evidence/scripts/cast.py`), from the sub-tick trace of `R0193` (`all`, raw order and mover
bytes) with the caster tracked from the first LOAD to the end of play before the second LOAD.

- Distant cell. With the caster on (53, 34) a Fire Ball click on cell (31, 24) (22 cells along x, range 13) gave, on the
  first sub-tick of the order (sub-tick 76742): command state 14, action 0, `ord+8` 9, `ord+0x14` 13, `ord+0x3c` the
  cell (31, 24), `ord+0x28` the party unit of the previous Heal order (not cleared), mover `+0x6c` 1, `+0x74` 8500 (the
  cell word of the previous move goal), `+0x7c` 0, `+9` 13, `+0x90` 0. The caster then walked (action 1) under the same
  order and the cast was released with the caster on (37, 37): 6 cells along x and 13 along y from the cell.
- Cells in range. The three Fire Ball orders on cells within range gave on their first sub-tick `ord+8` 9, `ord+0x14`
  13 and `ord+0x3c` the cell, then action 14 for 28 sub-ticks in the first cast.
- The Heal autocast gave `ord+8` 8 with `ord+0x14` 9 and `ord+0x28` the target.

**Confidence.** High for the values of these sub-ticks of this run (trace lines at `R0193` with raw order and mover
bytes). Medium as a rule: one caster, one distant cell; that the release distance is the larger axis difference is an
inference from one release.

**Unknown.** A book cast at a distant creature (none was within the view in this run). A click beyond range after the
Fire Ball button gave a move order (kind 1) once; whether the button was still armed then was not captured.

**Amends.** `MAGIC-569`: its Unknown on the first approach sub-tick is answered for a kind-9 order on a distant cell in
one run; the distant creature stays Unknown.

## Heal at a full target by click in a run of the original (EXP-0709)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-722 | EN run: a Heal click on a full-health unit enters `R0268`, takes `L21927`; mana drops by the cost 5 at `L21928`; no refund seen (Medium). | High / Medium | ● active | [EXP-0709](../experiments/EXP-0709-rom1-runs-magic/) |

### MAGIC-722

Run: EXP-0709 launch 2, the EN `rom.exe` under `tools/origrun` live mode. Setup means 1: the owner save `game0069.sav`
(label "recasted", map `141.alm`, written by the EN original), loaded from the main-menu LOAD screen. Means 3: clicks
on the original's own window (the Heal button of the selected mage's spell bar, then the target). Means 4: one poke,
caster mana `actor+0x9a` from 342 to 200 before the third probed cast. Derived tables
`evidence/derived/l2/admissions.tsv`, `probes.tsv`, `mana.tsv`, `counts.tsv` (generator `evidence/scripts/heal.py`).

- Units (dump after LOAD, 36 units, none with owner 0): caster type 35, health 205/205, mana 342/342; target type 34,
  health 387/387. The tooltip of the spell bar button gave Heal a mana cost of 5.
- Admission. Six hits of `R0268`, each with return address `L16083` and the caster as first argument; five with
  the target, one with the caster itself (a click on the caster while Heal was armed). Returns traced after the
  second: 5 of 5 with eax 1.
- Paid branch. Probes at `L21927` and `L21928` hit on each of the three probed casts; `L15295` (the return of 0)
  had 0 hits. Mana at the two probes: 342 and 337, 342 and 337, 302 and 297.
- Target. Health read 387/387 before and after every cast (four reads).
- Mana after the cast. With the caster at maximum the value read 337 once and 342 0.19 s later. With the caster below
  maximum (third cast) the samples after the cast were 297, 304, 311, 318, 325, 332 at about 0.19 s spacing, each change
  +7; no +5 step appeared.

**Confidence.** High for the path and the mana values of this run: breakpoint and probe hits at listed instruction
addresses of `MAGIC-694`, memory reads at those hits, one caster and one target. Medium for the absence of a refund:
2.4 s of samples after one cast below maximum, and a writer that restores exactly 5 at maximum cannot be told apart from
the regeneration clamp.

**Unknown.** The hover gate. Whether message `0x86` is sent (its sender was not broken on). Whether the Heal arm runs
after the wind-up for a full target (the arm `MAGIC-485` names was not broken on).

**Amends.** `MAGIC-694`: its Unknown on the click gate is answered for one click path: the click reaches the admission
and the full target is admitted and charged the cost.

**Amends.** None. **Extends.** `ANIM-TELEPORT-167`, `ANIM-PROJ-026`, `ANIM-177`, `SAV-1203`, `SAV-1323`, `MAGIC-376`, `MAGIC-243`, `MAGIC-CAST-003`.

## Projectile first frame, Heal at a target at maximum, Lightning point effect at the target's death in a run of the original (EXP-0709)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-726 | EN run: a Fire Ball projectile's first draw read the `+0x50` its same-frame `R0614` call stored, sar(`+0x28`, 3) - 32 * view x. | High / Medium | ● active | [EXP-0709](../experiments/EXP-0709-rom1-runs-magic/) |
| MAGIC-727 | EN run: 4 Heal casts with the target at 380 at the apply (one cast after a poke to 380 in a hold) ran `R0003` and the id-6 experience call. | High / Medium | ● active | [EXP-0709](../experiments/EXP-0709-rom1-runs-magic/) |
| MAGIC-728 | EN run: 61 Lightning casts gave 61 `R1046` hits and 61 ticks; `+0x44` named the target on every tick, including one 18 sub-ticks after its death. | High / Medium | ● active | [EXP-0709](../experiments/EXP-0709-rom1-runs-magic/) |

### MAGIC-726

Run: EXP-0709 launch 4, the EN `rom.exe` under `tools/origrun` live mode. Setup means 1: the owner save `game0069.sav`
(map `141.alm`, written by the EN original), copied as `game7094.sav` and loaded from the main-menu LOAD screen. Means 3:
two Fire Ball casts by click from the mage (run 4, type 35) on (41, 33), at cell (47, 33) and at cell (41, 26). Derived
table `evidence/derived/l4/projectile.tsv` (generator `evidence/scripts/l4.py`). Probes: `L22077` (client projectile
creation), `L21980` (the `+0x50` store of `R0614`, filtered on picture 12) and `R0556` (the draw, filtered on
picture 12). The operands of `L21980` are those of the committed EXP-0428 listing of `R0614` (`[edi+0x5c]` shifted
left 5 subtracted from `[esi+0x28]` shifted right 3).

- Projectiles. Two picture-12 projectiles, flight length 4 and 3. Each had two `L21980` hits before its first draw:
  one at creation and one on the frame of the first draw; the first draw read the value of the second (532 and 471).
- Rule. In all 15 logged stores the stored `+0x50` equals sar(`+0x28`, 3) - 32 * `[edi+0x5c]`, with `[edi+0x5c]` 27 and
  `[edi+0x60]` 22 throughout (the view was not scrolled during the flights). In all 13 draws the drawn `+0x50` equals
  the last store for that projectile. `+0x08` equalled `+0x28` in every logged row.

**Confidence.** High for the values and the order of the hits of this run (probe lines with millisecond times). Medium
as a rule: two projectiles of one picture, one view position. That `[edi+0x5c]` is the view origin is the name
`MAGIC-704` uses; it is not re-derived here.

**Unknown.** A projectile drawn while the view scrolls; other pictures.

**Amends.** `MAGIC-704`: its Unknown on which call precedes the first drawn frame is answered in one run: the
`R0614` call of the same frame (the store at `L21980`), not the creation-time store. **Extends.** `MAGIC-703`, `ANIM-CAST-027`.

### MAGIC-727

Run and setup as for `MAGIC-726` (launch 4). Means 4: pokes of the target's health word `+0x94` (unit run 2, type 33,
maximum 380): 380 to 370 (twice), 380 to 360 (three times), and two pokes back to 380 while the process was held,
each logged with old, new and read-back value. Derived table `evidence/derived/l4/heal.tsv`. Probes: `R0003` (apply
entry), `L05223` (caster mana `+0x9a` through `[ebp+8]`), `L02776` (the experience call through the caster's
vtable `+0x68`), `R1053` (its target); trace breakpoint `R0268` (admission) with holds.

- Control (autocast, target below maximum). A poke to 370 was followed within 0.45 s by a Heal by the mage on that
  unit (apply return `L20965`); health 380 after. The second poke to 370 was followed by no apply; health read 380
  25 s later.
- Cast A (click on the unit at 380, admission held 18 s, health 380 at the hold). Apply, experience call with id 6,
  `R1053` with the same target, client projectile picture 20 length 1.
- Cast B (autocast after a poke to 360). Held at admission with health 360; a poke set 380; then apply, experience
  call, `R1053`, projectile. Mana 342 at the hold, at `L05223` and at reads 128 ms, 433 ms and 1.4 s after.
- Cast C (click; admission held with health 380; a poke set 360; held again at `L05224` inside the apply, where
  health read 380 with no Heal applied in between; cast C read 380 at the hold in the apply). Mana 342 at `L05223`, at the second hold and 0.1, 0.4 and 1.4 s
  after; then experience call, `R1053`, projectile.
- Cast D (clicks queued while the process was held for an earlier autocast) on the unit at 380: apply and experience
  call; mana 337 148 ms after the apply and 342 3 s later.
- Mana regenerates in steps (launch 2: +20 or +21 about every 0.55 s; `MAGIC-722`), so a charge of 5 can be hidden by
  a step between reads; the reads above do not bound the charge per cast.

**Confidence.** High that each of the four casts with the target at maximum at the apply reached `R0003` and the
experience call with id 6 (probe lines). Medium for the mana: no read inside the cast showed a charge except 337 after
cast D. The body of `R1053` was not read here; what it credits is `MAGIC-485`'s and was not read in memory.

**Unknown.** The school experience value before and after; the mana word at each sub-tick of the cast.

**Amends.** None. **Extends.** `MAGIC-722`.

### MAGIC-728

Run and setup as for `MAGIC-726` (launch 4). Means 3: Lightning by Ctrl+click at a party unit (run 3, type 34, health
387) from about 2 cells, once for 4 casts and once repeated until the unit died; its death ended the mission (the
original's Mission Failed panel). Derived tables `evidence/derived/l4/pointeffect.tsv`, `target-end.tsv`, `counts.tsv`.
Probes: `R1046` (registers and stack words 1 and 2), `R1065` (the PointEffect tick thunk, `ecx`, `+0x2c`,
`+0x44`, `+0x48`); sub-tick trace `R0193` (`all`) with the target tracked.

- Counts. From install (07:33:53Z) to the last `hits` (07:42:20Z): `R0003` 69 (2 Fire Ball, 6 Heal, 61 Lightning),
  `R1046` 61, `R1065` 61; Fire Ball and Heal built no point effect. `L02776` 8 hits among the 69 `R0003` hits
  (a count not tied to a spell).
- Construction. The first 30 `R1046` hits (probe limit) returned to `L22078`, with stack word 2 equal to the
  target; `ecx` the new object.
- Ticks. All 61 ticks read `+0x44` equal to the target and `+0x2c` 0. One tick per construction by count.
- Death. The traced health of the target was 17 at sub-tick 80617 and 0 with command state 0 from sub-tick 80619. One
  tick (sub-tick 80637, 18 sub-ticks after the death at 80619, the last traced sub-tick before the mission ended) read `+0x44` equal to the dead target. A
  read 19 s later gave health -60.

**Confidence.** High for the counts and the values read in this run. Medium that one construction is ticked once
(equal counts only; an object address reused by the allocator is not told apart). The tick body
`R0266` was not probed; whether its unguarded reads ran on that last tick is not shown.

**Unknown.** The body's removal and the ticks after it: the mission ended at the target's death, so the world stopped.
A monster target, whose death does not end the mission, would settle it.

**Amends.** None. **Extends.** `MAGIC-TARGETID-182`.
## Original AreaEffect caster after LOAD run (EXP-0710)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-730 | EN run: an AreaEffect ticked with caster `+0x3c` set; two reloaded AreaEffects ticked 186 times after LOAD with `+0x3c` null; no caster experience; the targets were the caster's own party, so no credit was due before SAVE either. | High / Medium | ● active | [EXP-0710](../experiments/EXP-0710-rom1-runs-stories/) |

### MAGIC-730

Setup: launch 2, save C of launch 1 (`SAV-1695`) loaded from the main menu; means 3: the run-4 Human (Fergard) casts
Poison Cloud (spell id 8 in its book; the icon picked from the bar) by clicks, once at the run-1 Human and once, by a
click meant to select it, at its own cell; SAVE while the clouds ran; in-game LOAD of that save. Tables
`evidence/derived/l2/effect.tsv` (probes on the AreaEffect constructor `R0652` and the per-tick entry `R0629`
with `+0x3c`, `+0x40`, `+0x41`, `+0x4c`) and `l2/xp.tsv` (health and experience total `+0x130` per trace segment).

- Before SAVE. The AreaEffect probed read caster `+0x3c` = the run-4 Human on all 40 ticks, `+0x40` 0, `+0x41` 1,
  `+0x4c` 400 at the first read and 362 at the last. The 40 ticks belong to one effect; the other two casts have a constructor hit and no tick rows.
- After LOAD. Two AreaEffects ticked: 61 and 125 hits, `+0x4c` 60 and 124 falling to 0; `+0x3c` was null on all 186,
  `+0x40` 0, `+0x41` 1. The run-1 Human's health kept falling (lowest 156).
- Experience. The run-4 Human's `+0x130` read 43998862 on every traced sub-tick before SAVE and after LOAD, while
  the run-1 Human lost health to the clouds in both.

**Confidence.** High for the values of this run. Medium as a rule: one run on EN. The targets were the caster's own
party, which gave no experience even before the SAVE, so the run does not discriminate experience credit after LOAD.
The Effect a cloud attaches to its victim was not read.

**Unknown.** Credit for damage to an enemy by an effect that survives LOAD; a PointEffect in flight at SAVE. Settle
with an original run that poisons an enemy, saves, loads and reads the caster's experience per tick.

**Amends.** None. **Confirms.** `SAV-1055` at run time for AreaEffect (null `+0x3c` after LOAD). **Consistent with.**
`SAV-1011`, `SAV-1054`, `SAV-1459`, `MAGIC-188`.
## Prismatic Spray edge gap of a multi-cell candidate (EXP-0712)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-736 | The Prismatic Spray selector's edge gap `R0036(esi, candidate)` measures a multi-cell footprint from its nearest cell: per axis the centre distance less `(n1+n2)<<7`, floored at 0; the larger axis `>>8` plus 1. | High / Medium | ● active | [EXP-0712](../experiments/EXP-0712-rom1-magic-6/EXP-0712.md) |

### MAGIC-736

Listings `evidence/n1/listings/w-R0036.txt` (`R0036..L22151`, 82 instructions, read to `ret 8`) and
`evidence/n2/listings/w-L18205-multi.txt` (`L18205..L22152`, 117 instructions); counts in `evidence/n1/windows.tsv`
and `evidence/n2/windows.tsv`. Older claims used: `MOVE-087`, `MAGIC-242`, `MAGIC-474`, `AI-863`, `AI-813`, `AI-700`, `AI-865`, `AI-815` (`older-claims.tsv`).

- Calls. In the selector `R0109` (`MAGIC-474`: its one caller is Prismatic Spray's `L06149`) both calls push
  `ebx`, then `esi`, and call `R0036` (`L22153..L22154` for list A, `L22155..L22156` for list B), so the
  first argument is `esi` and the second the candidate `ebx` = dword `[node+8]` of the walked node (`L22157`,
  `L22158`). `esi` is the object whose `[+0x154]` byte the turn term reads next (`L22159`, `L22160`), which
  `MAGIC-242` names the caster; its assignment lies before the window.
- Sizes. `L14946` and `L14947` call slot `+0x1c` of each argument; the low byte of each return is its footprint
  side `n` (`MOVE-087`).
- Axis values. For each argument and axis the routine forms `(n + 2*cell + 0x1ff) << 7` plus the sub-cell byte from
  the position record `+0x10` (cell bytes `+0`, `+1`, sub-cell bytes `+4`, `+5`; `L22161..L22162`) and masks it
  to 16 bits (`L07091`, `L18038`, `L18039`, `L18208`). Modulo 65536 that is `cell*256 + sub + (n-1)*128`,
  the footprint centre of `MOVE-087`.
- Gap. Per axis: the difference of the two masked values as a 32-bit signed number, its absolute value
  (`CDQ`, `XOR`, `SUB`), less `(n1 + n2) << 7` (`L22163..L07092` for x, `L22164` for y); `JNS` skips and
  otherwise `XOR` sets 0 (`L22165`/`L22166`, `L18041`/`L22167`). `CMP esi, eax` / `JLE` keeps the larger axis
  (`L18042..L22168`). The result is `(v >> 8) + 1` (`L22169..L02065`; the rounding add of `CDQ` is 0 for
  `v >= 0`), returned with `ret 8`.
- Measure. For objects at rest (sub-cell bytes 0x80, `MOVE-087`) an axis centre is `256*a + 128*n` for anchor cell
  `a`. When the candidate's cells `a2..a2+n2-1` lie beyond the first object's `a1..a1+n1-1`, the axis term is
  `256*(a2 - (a1+n1-1) - 1)`, so the axis contributes the cell distance between the nearest footprint cells; an axis
  on which the footprints overlap or touch contributes 0. The return is therefore max(1, Chebyshev distance between the
  nearest footprint cells). Example: caster of side 1 at x 10, candidate
  of side 2 anchored at x 6 (cells 6 and 7), equal rows: 3, the distance to cell 7; the anchor cell 6 is 4 away and the
  centre 6.5 is 3.5 away. A moving object enters with its live sub-cell bytes, so the gap is in fine units before the
  shift.

**Confidence.** High for the routine's arithmetic, its operands and the selector's argument order: each is a listed
instruction of the committed windows, and `R0036` is read to its return. High for the nearest-cell measure at rest:
it is algebra on the read formula. Medium that the first argument is the caster: `esi`'s assignment is outside the
window and rests on `MAGIC-242`. Medium that the slot `+0x1c` return is the footprint side for every candidate class:
the slot bodies are not read here (`MOVE-087`, `AI-863`).

**Unknown.** Which candidates in play have a side above 1 next to a Prismatic Spray caster. Settle with the original:
cast Prismatic Spray beside a side-2 unit and a side-1 unit at equal nearest-cell distance and record the strike order.

**Amends.** `MAGIC-242` (its Medium for the edge gap's footprint handling, "read only through its call", is answered:
the body is read and measures from the nearest footprint cell). **Extends.** `MOVE-087`, `MAGIC-474`, `AI-863`,
`AI-813` (per-axis gap, floor at 0, larger axis `>> 8` plus 1), `AI-700` (touching footprints give 1), `AI-865`,
`AI-815`. New here: the at-rest nearest-cell form and the selector's argument order.
Root: EN `rom.exe`; the RU image has the same SHA-256.

## Heal and Drain shower: owning list and draw pass (EXP-0712)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-737 | Arm `L05684` writes the Heal and Drain shower element into list `+0x124` of the drawable whose id equals the projectile's `+0x86` (taken as target; writer unread); that drawable's body draw `vt+0x28` draws it (`MAGIC-MARK-059`). | High / Medium | ● active | [EXP-0712](../experiments/EXP-0712-rom1-magic-6/EXP-0712.md) |

### MAGIC-737

Listings `evidence/n3/listings/w-R0558-multi.txt` (`R0558..L22170`, 147 instructions) and
`evidence/n2/listings/w-L05684-multi.txt` (`L05684..L22171`, 28 instructions); counts in the passes'
`windows.tsv`. Older claims used: `MAGIC-MARK-060`, `MAGIC-MARK-059`, `MAGIC-089`, `MAGIC-090`, `TERR-SPR-065`
(`older-claims.tsv`).

- Target object. In the projectile driver `R0558` (`esi` the projectile record, `ebp` the view), `L22172` stores
  0 (`edi`) to the stack slot `[esp+0x10]`. When the record's action byte `+0x84` is 1 (`DEC`, `JNE L05517` at
  `L05515`/`L05516`) and its word `+0x86` is nonzero (`JE L02829` at `L16521`), the driver hashes `+0x86`
  shifted right 4 modulo `[view+0x9c0]` and walks the chain of `[view+0x9bc]` for a node whose word `+8` equals
  `+0x86` (`L22173..L22174`). A found node's object `[node+0xc]` goes to `[esp+0x10]` (`L13443`, `L22175`)
  and its `+0x58`, `+0x5c`, `+0x10` become the record's aim `+0x88`, `+0x8c`, `+0x90`; no node stores 0
  (`L13254`). The arm table is entered with `picture - 13` at `L02833..L22170`.
- Arm. `L05684` loads `[esp+0x10]` and leaves when it is 0 (`TEST`, `JE L05588` at `L22176`/`L22177`).
  Otherwise `R0615` searches that object's list for the kind (`L05801`); found (`JL L22178` not taken at
  `L22179`) stores `(record+0x20 << 16) | 0x20` over the element in `[object+0x128]` (`L22180..L22181`); not
  found appends the same value to the list `object+0x124` through `L05595` (`L22178..L22182`). `record+0x20`
  is the picture, 20 or 30 for this arm (`MAGIC-MARK-060`).
- Draw. The element list `+0x124` is the one the mark rebuild turns into the mark array `+0x110`, and the unit draw
  `R0552` walks that array before its own sprite for records with depth above 0 and after it for depth 0 or below
  (`MAGIC-MARK-059`, `MAGIC-MARK-060`); a Heal or Drain particle's depth is `trunc(sin(a)*8T)`, so one cohort falls on
  both sides (`MAGIC-090`). `R0552` is slot `+0x28` of the CUnit and CAirUnit drawables, the unit body pass
  (`TERR-SPR-065`).

So this arm writes no projectile drawable and no separate collection; other writers of the list and the projectile's
own draw are not read. The element is drawn as part of the body draw of the drawable it was written to, split around
that sprite by particle depth, in whatever painter stage draws that body.

**Confidence.** High for the target lookup, the null exit and the two stores: listed instructions of the two
committed windows. High for the draw routine and its two depth passes (`MAGIC-MARK-059`). Medium for the painter
stage: a ground CUnit's body is reached through the earlier cell compositions that `TERR-SPR-065`'s narrowing names,
which are not read here. That `+0x86` is the target's id is inferred from
the lookup in the view's object table and the aim copy; the writer of `+0x86` is not read. That the table object is a
CUnit or CAirUnit is not read (Medium).

**Unknown.** Settle with the original: cast Heal on a unit standing south of another unit and record which particles
the northern unit's sprite covers.

**Amends.** None. **Extends.** `MAGIC-MARK-060` (which object's list the arm writes), `MAGIC-MARK-059`,
`TERR-SPR-065`, `MAGIC-089`, `MAGIC-090`, and the `sav.md` claim whose body says `L05684` "writes the target unit". Root: EN `rom.exe`; the RU image has the same SHA-256.

## Light-path selector bit and the bolt draw's framebuffer words (EXP-0712)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-738 | No direct writer of `L10964` sets bit 1: its 12 image dwords are in `.text` and the two writes store 0 and OR 1; three base loads of `L01509` and API pushes stay unread; the bolt's native framebuffer words stay Unknown. | Medium / Unknown | ● active | [EXP-0712](../experiments/EXP-0712-rom1-magic-6/EXP-0712.md) |

### MAGIC-738

Census tables `evidence/n1/dwordrefs.tsv`, `evidence/n2/imm.tsv`, `evidence/n3/imm.tsv`, `evidence/n3/dwordrefs.tsv`
(linear `.text` sweep and a whole-image dword scan of EN `rom.exe`). Older claims used: `TERR-FAMILY-187`,
`MAGIC-273`, `MAGIC-280`, `MAGIC-272`, `AI-847`, `TERR-LIGHT-288` (`older-claims.tsv`).

- Direct references. The image holds 12 dwords equal to `L10964`, all in `.text` (at `L22183`, `L22184`,
  `L22185`, `L22186`, `L22187`, `L22188`, `L22189`, `L22190`, `L22191`, `L22192`, `L22193`,
  `L22194`), the same 12 that `TERR-FAMILY-187` resolves to absolute operands; none is in a data section, so no
  pointer table holds the word's address. Of these, the writes are the two writes `TERR-FAMILY-187` names (`L22185` and `L22193` were not
  decoded here): `L10967` (`MOV [L10964], EBX`, EBX 0 by `TERR-FAMILY-187`; that card assumes the callees between
  the store and `R1691` preserve `EBX`) and `L10970` (`OR dword [L10964], 1`); neither sets bit 1, so the set branch selected at
  `L13425..L13426` (`MAGIC-273`) is not reached through a direct write.
- Base pointers near the word. No `.text` immediate equals any multiple of 4 from `L22195` to `L10964` except
  `L01458` (1 site), `L01451` (3), `L01509` (15) and `L01503` (1) (`evidence/n2/imm.tsv`; the control
  `0x408` gives 30 sites). Listed (`evidence/n3/imm.tsv`): `L01509` is loaded into `esi` at `L22196` and into
  `edi` at `L22197` and `L22198`, and pushed 12 times; the other three are pushed only. `L01509 + 0x80` is
  `L10964`, so a string or block store through `edi` from `L22198` or `L22197`, or a callee writing more than
  0x80 bytes at a pushed `L01509`, could reach the word. Those three sites and the pushed callees are not read.
- Bolt draw. The software stamp path writes, per stored bolt point, the 16 by 16 frame's literal source words into the
  buffer `L01168` with stride `L01511` inside the clip `L01503..L01506`, each word the table sum of
  `MAGIC-280`; which words a native frame holds is `MAGIC-280`'s Unknown and is not read here.

**Confidence.** Medium for "no routine takes the bit-set branch": the dword census is complete for absolute-address
references, but the three base loads of `L01509`, the pushed-callee writes, computed pointers and bulk copies are
open. Unknown for the native framebuffer words.

**Unknown.** Settle statically: read `L22196..L22199` and the callees that receive `L01509`. Settle with the
original: start a session, break on writes to `L10964`, and capture the frame buffer before and after one Lightning
bolt draw at a known point, under both Lighting states.

**Amends.** None. **Extends.** `TERR-FAMILY-187` (no data-section pointer; the base-pointer immediates near the
word), `MAGIC-273`. Root: EN `rom.exe`; the RU image has the same SHA-256.
## Teleport's sender choice (EXP-0721)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-798 | ROM1 Teleport (Spell Target 2, RU, EN data.bin) cast via dispatcher `L03033` goes to cell sender `R0618` (R0618); `R0621` (R0621) returns Spell Target == 1, the only case selecting `R0617` (R0617) there; unit aim cell: Medium. | High / Medium | ● active | [EXP-0721](../experiments/EXP-0721-rom1-ai-3/EXP-0721.md) |

### MAGIC-798

Windows `evidence/nav/r1-rom1/q4-win-R0621.txt`, `q4-win-L03033.txt`; Spells rows `evidence/data/data-ru.tsv`,
`data-en.tsv` (the EXP-0636 reader, `units --res`).

- `R0621`: `getParam(4)` of the Spell row through `R0476` (`L22470`), then `cmp dword ptr [eax], 1` and `sete`.
  Attribute n is Spells title n+1 after the name (title 0 Spell Name, `data-ru.tsv` header), so attribute 4 is
  title 5, Spell Target.
- `L05216 call R0621`, `je L21931`: nonzero calls `R0617` with caster, target, spell and segment word
  (`L03024`); zero builds the point at `[ebp-0xc]` and calls `R0618` (`L21931`..`L03025`, `MAGIC-695`).
- Spells row 26 Teleport, RU and EN alike: Spell Target 2, Delivery 1, Max Range 1, Distribution 1.
- So Teleport cast through `L03033` always reaches `R0618`, which writes message 0x86 (0x8b without a client id)
  with the point's cell bytes at `+0xd`/`+0xe` (`MAGIC-287`). A cast at a unit carries the cell of its order: the step
  cell toward the victim for a slot-drawn cast (`MAGIC-238`), the clicked point for a player cast
  (`MAGIC-TELEPORT-364`).
- Before the sender, Delivery 1 runs `R0416` (`L03033`): nonzero returns 1 with no message (`MAGIC-695`).
- Callers of `R0617` were not censused: another caller (a script or scripted cast) choosing the unit sender is not
  excluded.
- In the same rows Spell Target 2 with Distribution 1 occurs on three rows (Shield, Control Spirit, Teleport).

**Confidence.** High for the routine, the branch and the data value. Medium for the order cell of a cast at a unit,
cited from `MAGIC-238` and `MAGIC-TELEPORT-364`.

**Unknown.** Settle with the original: cast Teleport at a unit from the book, log the 0x86 record's `+0xd`/`+0xe`
against the caster's and the target's cells.

**Extends.** `MAGIC-287`, `MAGIC-TELEPORT-371`, `MAGIC-695`.

## Mark rebuild count and order, and the generator of the 20/30 particles (EXP-0723)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-818 | ROM1 rebuilds a drawable's mark list once per map tick, building each kind before its countdown drops; kinds 20 and 30 draw from the shared per-thread CRT `rand`, which three sites seed from a clock. | High / Medium | ● active | [EXP-0723](../experiments/EXP-0723-rom1-ai-5/EXP-0723.md) |

### MAGIC-818

Windows `evidence/nav/r1-rom1/q6-rebuild-a.txt`, `q6-rebuild-c.txt`, `q6-driver-head.txt`, `r2-rom1/q6-heal.txt`,
`q6-rand.txt`, `q6-seed.txt`, `r4-rom1/q6-seed-session.txt`, `q6-seed-ai.txt`, `q6-seed-clock.txt`; census
`r2-rom1/q6-srand.txt`.

- Count. The unit driver `R0548` calls the rebuild slot `+0x50` (`R0610`) once, at `L02575`. The sweep calls the
  driver once per 0x401 (`ANIM-113`), so each drawable gets one rebuild per map tick.
- Order inside a rebuild. The walk goes from element 0 up. For each kind and countdown pair it builds the records with
  the current countdown, then lowers the low word by 1 (`L05702`..`L22530`). At 0 the pair is removed and the index
  stays (`L22531`..`L22532`); else the index rises. After the walk `L18240` processes the new list and it replaces
  the one at `+0x114`.
- Admission. A pair from message 0x88 enters in the client dispatcher, which runs before the 0x401 of the same step, so
  its first rebuild is in that step. The record driver runs after the unit sweep, so a pair it admits is first rebuilt
  on the next tick.
- Draws. The kind-20 builder `R1103` calls `rand` once for the count, `rand()%3 + 3` (`L22533`), then once per particle for
  the angle, `rand()%360` (`L22534`), only while the countdown is 8 or more (`L22535`). Kind 30 uses
  `R1104`, not read here; its draws are `MAGIC-090` and `MAGIC-279`.
- Generator. `R0179`: `state = state*214013 + 2531011`; it returns bits 16..30. The state is at `+0x14` of
  the block `R0228` returns, one per thread, started at 1 (`MAGIC-279`, High; `R0228` is not read here).
- Seeds. `R0291` has three direct callers: `L12227` and `L12228` pass `timeGetTime()`; `L00376` passes the
  result of `L00980(0)`, read as `time(0)` (`SESS-090`). No seed belongs to the effect.

**Confidence.** High for the rebuild order, the kind-20 draws, the recurrence and the three seed sites; the thread scope
and the kind-30 draws stand at the grade of `MAGIC-279` and `MAGIC-090`. Medium for the first
rebuild of an admitted pair, which composes `ANIM-113`'s step order, and for "once" per tick: slot `+0x50` call sites
outside the driver were not censused.

**Unknown.** The state at a given cast: every other `rand` consumer on the thread advances it (`MAGIC-279`). Run: log
the thread block's `+0x14` at `L22533` and at every seed site from session start.

**Amends.** `MAGIC-090`: its "process-wide" and "seeded once from `time(0)`" fall; the rest stands.

**Extends.** `MAGIC-MARK-060`, `MAGIC-279`.

## Spellbook popup fold: class tests and the mage-class gate (EXP-0716)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-758 | Popup fold `R0082` compares each counted actor's class name through unread `R2080`: `CUnit` sets flag 1 and folds spell mask `+0x18` only for `+0x20` 0x17 or 0x18; `CAirUnit` sets flag 2, `CStructure` flag 0x20. | High / Medium | ● active | [EXP-0716](../experiments/EXP-0716-div-research-2/EXP-0716.md) |

### MAGIC-758

Windows `evidence/nav/p1/q3-fold-L22354.txt` (`L11193..L22355`), `evidence/nav/p3/q3-fold-tail-L22356.txt`
(`L22356..L22357`); strings `evidence/nav/p2/q3-str-L19747.txt`, `evidence/nav/p4/q3-str-L00701.txt`.

- After the `+0x3dc` gate of `TEXT-097`, `L20594..L19749` calls the actor's virtual slot 0 and compares the name the
  returned record points to with `CUnit` (`L19747`) through `R2080`.
- Equal: flags `|= 1` (`L00692`). When actor `+0x20` is 0x17 or 0x18 (`L00694`, `L00695`) and actor `+0x18` is
  nonzero (`L00696`), flags `|= 0x200` (`L00693`) and the loop `L22358..L22356` visits bits 0..23 of `+0x18`; a set
  bit i builds the record of spell byte `L00199[i*4]` (`L05262`). Otherwise the cell fold is skipped. Then actor
  `+0x18c` bit 0 sets flag 8 (`L22359..L22360`).
- Not equal: the jump goes to `L19750`, skipping the mask fold and the `+0x18c` test.
- Every counted actor then meets two more name tests: `CAirUnit` (`L00699`) sets flag 2 (`L00698`), `CStructure`
  (`L00701`) sets flag 0x20 (`L00700`).

**Confidence.** High for the branch structure, the two `+0x20` values, the names and the flag bits. Medium that `R2080`
is an exact string compare (body not read; the zero result taken as equal follows its use) and that `+0x20` is the
drawable's class number.

**Unknown.** Whether an actor of `+0x20` 0x17 or 0x18 other than a mage can carry a spell mask.

**Amends.** None. **Extends.** `TEXT-097`, `TEXT-081`.

## Area layer landings and Protection on a monster (rom1-ai-4)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MAGIC-808 | ROM1 tests no layer count on a landing: `R1075` overwrites the one slot of the spell, so a seventh layer cannot exist; in the per-cell paint `R1079` the conflict rule `R0636` runs after the store, and not for Wall of Earth. | High / Medium | ● active | [EXP-0722](../experiments/EXP-0722-rom1-ai-4/EXP-0722.md) |
| MAGIC-809 | Protection from Fire on a ROM1 creature of the plain Unit class was not found to change its resistance to Fire Arrow, before a save or after a load (Medium); a Humanoid or Human unit folds it in at its next derive. | High / Medium | ● active | [EXP-0722](../experiments/EXP-0722-rom1-ai-4/EXP-0722.md) |

### MAGIC-808

Windows `evidence/nav/r1-rom1/q2-R1079.txt`, `q2-R1075.txt`, `q2-R0636.txt`, `evidence/nav/r2-rom1/q2-R1084.txt`,
`q2-R1074.txt`.

- Slot. `R1074` maps the effect's spell byte to 0..5 and returns 0 for any other id after a log line. `R1075`
  stores the effect pointer at record `+0x14` + 4 x index (`L05445`, `L22536`). It does not read the slot first.
- Count. Only after the store does it zero record byte `+0x02` and count the nonzero slots of six
  (`L07028..L22537`). Nothing compares the count, and the routine returns 1 on both store paths.
- So a second landing of the same spell replaces the pointer and the count stays. The store alone would let six
  different spells fill all six slots; through the paint the conflict rule then removes opposed layers
  (`MAGIC-MAPLAYER-040`, `MAGIC-488`).
- Order. The per-cell paint `R1079` calls the store through `R1084` (`L22538`) and then `R0636`
  (`L20219`). Wall of Earth (0x13) takes its own arm: it stores only when `R0035` finds no occupant, and does not
  call the rule. The rule's other rel32 caller, `L18677` in the blast arm `R0630`, runs it with no layer store before
  it (`MAGIC-573`).
- Refusal. The paint returns before both when `R1073` finds a structure and the plane byte has bit 0x04 set
  (`L05634..L18673`).

**Confidence.** High for the missing test, the replacement and the order, read as instructions. Medium for the fate of
the replaced effect object, which stays registered with its area; its teardown was not read here.

**Unknown.** Run: cast Poison Cloud twice on one cell and log the slot pointer and record byte `+0x02` at each landing
and at the first cloud's end.

**Extends.** `MAGIC-MAPLAYER-040`, `MAGIC-488`, `MAGIC-573`.

### MAGIC-809

Census `evidence/nav/r3-rom1/q7-folds.txt`; window `q7-R0210.txt`; older claims `MAGIC-484`, `MAGIC-476`, `MAGIC-712`,
`MAGIC-RESIST-006`, `SAV-1398`.

- Effect. The dispatcher adds the power to modifier word `actor+0x102` and calls `vt+0x50` (`MAGIC-476`). Fire Arrow
  reads the live word `+0xc4` (`MAGIC-RESIST-006`).
- Fold. The only routine found that adds the modifier block to the live block, `R0840`, has two rel32 callers:
  `L04002` in the creation setup `R0184`, and `L03969` in the Human derive `R0280`.
- Class. `R0280` occurs as an aligned dword at `L03967` and `L03968`, slot `+0x50` of the vtables `L00002` and
  `L00003` (Humanoid and Human, `AI-1452`). The Unit vtable's slot is `R0836`, which stores only `+0xa0`
  (`MAGIC-476`, `UNIT-196`).
- Load. `Unit::Serialize` passes `+0xbe` to `R1630` and `+0xd4` to `R1570` (`L08880..L08885`): both blocks are
  carried as stored. `R0184` has one caller, `R0185`, which runs it only for a nonempty class name (`UNIT-168`).

**Confidence.** High for the fold's two rel32 callers and the two vtable slots that hold `R0280`. Medium for the
unchanged resistance before a save, the grade of `MAGIC-484` and `MAGIC-712`, whose untraced bases stay open. Medium
after a load: the zero
constructor's use by LOAD and the absence of a later fold are composed from cited claims (`SAV-1398` leaves the first
tick open).

**Unknown.** Run: cast Protection from Fire on a wolf, save, load; read `+0xc4` and `+0x102` before the save, after the
load and after one sub-tick, and compare one Fire Arrow with an unprotected twin.

**Extends.** `MAGIC-484`, `MAGIC-712`.
