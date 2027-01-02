# Claim registry — UNIT (the non-hero actor: its template, its instance, its combat inputs)

## Type 9 building casters

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-T9CTOR-110 | The building-associated type9 arm constructs a separate VirtualCaster and leaves two payload bytes without an initializer. | High / Unknown | ✔ promoted (amended) | [EXP-0354](../experiments/EXP-0354-type9-lifetime/), [EXP-0806](../experiments/EXP-0806-families-b/) |
| UNIT-T9LIFE-111 | VirtualCaster has a typed local deletion route, but the selected chain does not close activation or loaded-object lifetime. | High / Medium / Unknown | ✔ promoted (amended) | [EXP-0354](../experiments/EXP-0354-type9-lifetime/), [EXP-0806](../experiments/EXP-0806-families-b/) |

### UNIT-T9CTOR-110

**The building-associated type9 arm constructs a separate VirtualCaster and leaves two payload bytes without an initializer.** L02077 constructs a0x44-byte object with vtable L09291, a distinct12-byte Position and 6-byte payload at+40. Payload constructorL12555 only returns ECX. After constructionL12556..L12557 copies building Position fields throughL05872, writes caster+3c from low8(runtime record+0), payload0..3 from low8(spellRaw), byte2(spellRaw), low8(X), low8(Y), and caster+14 from building+14 owner. It appends the caster pointer to builder.this+24 pointee+10 viaL12558/L12559. This chain does not pass authored A to the constructor or store a continuing building object pointer. Two supplied allocation fills survive in payload4..5; Position padding6..7 is also not copied. | **High** for exact constructor/caller writes, distinct allocation and append operands: full bodies, two original-instruction fill controls and the complete14-slot class binding exclude zero initialization and shared Position. Native allocator contents, later payload writers and the builder container's published identity remain **Unknown**.

**Amended.** ROM1 RU and EN, High for the listed instructions. The payload entry supplies no default value.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L12555` | Return the receiver unchanged, without stores. | call L27755 |

### UNIT-T9LIFE-111

**VirtualCaster has a typed local deletion route, but the selected chain does not close activation or loaded-object lifetime.** InL12560 a nonnull candidate receives virtual+4(1) afterL12561; the latter's return is ignored. For the constructor's L09291 table this isL12562 ->L12563, releasing the 6-byte payload and Position and zeroing their pointers before optional object deletion. Global L05906 is published to session+14 and+68; selected session cleanup reaches its member+10. Building resolverR0653 can call the same removal wrapper for a positive computed damage value meeting/exceeding currentHP after a position comparison (UNIT-STRUCTSTOP-066). The selected builder.this+24 pointee is not proven identical to that global collection. Caster virtual+14/+18 are locally empty; its serializer and Position-rebind slot do not establish native activation or SAV reach (SAV-CLASSSER-173, SAV-PRODNOHIT-209). | **Medium** for the bounded lifetime relation; **High** for the exact deletion dispatch and ignored-return behavior, including two original-instruction controls. First list consumer, actual unlinkL12561, builder publication, callback order, successful native removal and complete save/load lifetime remain **Unknown**.

Level 2 ledger. Index: [registry.md](registry.md) · spec: [`formats/unit/format.md`](../formats/unit/format.md). Legend: `✔ promoted` (also in a spec) · `● active` · `✖ retracted`. IDs are permanent.

Not a file format. This ledger owns the **second arm** of actor creation: everything between a
`Data.bin` **Units** row and a live monster that can hit something.
[`claims/hero.md`](hero.md) owns the *human* arm — chargen, the derived-stat graph and the
combat loop's resolver — and the two arms share exactly one routine, the damage resolver
`R0265` (`HERO-DAMAGE-022`), which is why the split is by vtable rather than by topic:
`vt+0x50` is `R0280` on the two human classes and `R0836` on the base class every
non-hero actor uses, and the second body derives nothing. [`claims/databin.md`](databin.md) owns
the file the template lives in; [`claims/anim.md`](anim.md) owns the client drawable's *animation*. The two `UNIT-PANEL-*`
rows below sit on the boundary — they are about which of this ledger's values cross to the
drawable, so they are filed here rather than there.

**Amended.** ROM1 RU and EN, High for the listed instructions. L12563 supplies flag 1 for a non-null +40, clears that field and calls R1130. The outer flag is tested after this path.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L12562` | Table L09291 slot +4 calls L12563, then 401960 on bit 0. | pointer L27756 |
| `L27757` | For the payload call L27758, then 572860 on bit 0. | call L27759 |
| `L27758` | Return immediately, leaving deletion to the wrapper. | call L16909 |

## Non-hero units and structure interactions

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-STRUCTUSE-090 | The local use arm toggles switch state and notifies the client. | High / Unknown | ✔ promoted | [EXP-0325](../experiments/EXP-0325-structure-use/) |
| UNIT-STRUCTUSE-091 | The local fountain arm spends one positive charge on a named potion effect. | High / Unknown | ✔ promoted (amended) | [EXP-0325](../experiments/EXP-0325-structure-use/) |
| UNIT-STRUCTCONT-078 | The reached HP notification projects Building state; it does not select a death-specific message. | High / Unknown | ✔ promoted | [EXP-0295](../experiments/EXP-0295-structure-lifetime/) |
| UNIT-STRUCTNEXT-079 | A surviving Building reference and mask are not reinterpreted by HP at the next cell consumer. | High / Unknown | ✔ promoted | [EXP-0295](../experiments/EXP-0295-structure-lifetime/) |
| UNIT-STRUCTZERO-080 | Zero and negative Building HP differ in a separate local virtual. | High / Unknown | ✔ promoted (amended) | [EXP-0295](../experiments/EXP-0295-structure-lifetime/) |
| UNIT-STRUCTBOUND-081 | The bounded lifetime search does not establish an HP-to-removal boundary. | High / Medium / Unknown | ✔ promoted | [EXP-0295](../experiments/EXP-0295-structure-lifetime/) |
| UNIT-STRUCTCELL-070 | A Building registers aliases only in its mask-selected cells, in row-major order, and collision can leave a prefix attached. | High | ● active | [EXP-0271](../experiments/EXP-0271-multicell-area/) |
| UNIT-AREAVISIT-071 | The read ring and blast enumerate cell references, not unique Building objects. | High / Medium | ● active | [EXP-0271](../experiments/EXP-0271-multicell-area/) |
| UNIT-AREADIRECT-072 | Direct-damage area rings bypass the ordinary effect-attachment/non-stacking routine too. | High / Medium | ● active | [EXP-0271](../experiments/EXP-0271-multicell-area/) |
| UNIT-AREAHP-073 | Each reached Building direct-damage call independently computes and writes HP; its rectangle is not a normalization divisor. | High / Unknown | ● active | [EXP-0271](../experiments/EXP-0271-multicell-area/) |
| UNIT-STRUCTDETACH-074 | The reached Building destructor clears the current mask walk, not a saved list of successfully attached cells. | High / Unknown | ● active | [EXP-0271](../experiments/EXP-0271-multicell-area/) |
| UNIT-AREAPOP-075 | The preserved EN/RU placement populations are not interchangeable. | Medium / Unknown | ● active | [EXP-0271](../experiments/EXP-0271-multicell-area/) |
| UNIT-STRUCTORDER-062 | A received object-target attack command can retain a Building pointer through the shared unit order path; it does not create a separate structure action. | High / Medium | ● active | [EXP-0270](../experiments/EXP-0270-structure-attacks/) |
| UNIT-STRUCTREACH-063 | The read Building attack path measures a size-one token, not the rectangular registered footprint. | High / Medium | ● active | [EXP-0270](../experiments/EXP-0270-structure-attacks/) |
| UNIT-STRUCTDAMAGE-064 | A physical action against a Building does not use the ordinary physical damage pair. | High / Medium | ● active (amended) | [EXP-0270](../experiments/EXP-0270-structure-attacks/) |
| UNIT-STRUCTDELIVERY-065 | The shared physical attack's ranged presentation is not a second server projectile damage callback. | High / Medium | ● active | [EXP-0270](../experiments/EXP-0270-structure-attacks/) |
| UNIT-STRUCTSTOP-066 | ROM1 physical damage can lower a ruin's HP again. At old HP at most 0 and new signed HP at most -10 the strike skips notification after the subtraction. | High / Medium / Unknown | ✔ promoted (amended) | [EXP-0270](../experiments/EXP-0270-structure-attacks/), [EXP-0826](../experiments/EXP-0826-killed-target/EXP-0826.md) |
| UNIT-M10CELL-054 | Mission 10 authors two cell-entry spell records, not autonomous building casters. | High / Medium | ● active | [EXP-0269](../experiments/EXP-0269-m10-cell-damage/) |
| UNIT-M10ENTRY-055 | The cell cast is admitted on a ground-footprint attachment attempt, before occupancy acceptance, and targets that actor. | High / Unknown | ● active | [EXP-0269](../experiments/EXP-0269-m10-cell-damage/) |
| UNIT-M10CAST-056 | Mission 10's cell records create a temporary actor casting Lightning at power 1, using the ordinary spell damage path. | High / Medium / Unknown | ● active | [EXP-0269](../experiments/EXP-0269-m10-cell-damage/) |
| UNIT-M10LIFE-057 | The read cell-entry route has no once flag, cooldown or tower-life dependency. | High / Medium / Unknown | ● active | [EXP-0269](../experiments/EXP-0269-m10-cell-damage/) |
| UNIT-STREAM-001 | The units spawn streamer `R0180` reads 38 parameter slots in order, and the complete slot → actor-field map is published. | High / Medium | ● active (contested) | [EXP-0072](../experiments/EXP-0072-unit-stats/) |
| UNIT-DIFF-002 | What the Units arm writes that the Humans arm does not, and vice versa — the two streamers side by side. | High | ● active | [EXP-0072](../experiments/EXP-0072-unit-stats/) |
| UNIT-DERIVE-003 | A non-hero unit's `vt+0x50` exists, it is `R0836`, and it derives nothing: the template numbers *are* the stats. | High / Unknown | ● active | [EXP-0072](../experiments/EXP-0072-unit-stats/) |
| UNIT-CTOR-004 | What a non-hero has before its template is read, and the three modifier blocks it carries. | High | ● active | [EXP-0072](../experiments/EXP-0072-unit-stats/) |
| UNIT-EQUIP-005 | A unit class can carry equipment, 26 of the 56 shipped ones do, and the `EquipItem` cell is a `[tier ][material ]shape` name. | High / Medium | ● active | [EXP-0072](../experiments/EXP-0072-unit-stats/) |
| UNIT-COMBAT-006 | Every combat input EXP-0069 established, for a non-hero, with its source — and three of them a weapon moves. | High / Medium | ● active (partially retracted) | [EXP-0072](../experiments/EXP-0072-unit-stats/) |
| UNIT-SPELL-007 | A unit class's `Spell 1..3` / `Probability 1..3` columns build a real spellbook, and they are read by the setup routine, not by the streamer. | High | ● active | [EXP-0072](../experiments/EXP-0072-unit-stats/), [EXP-0387](../experiments/EXP-0387-creature-spellbook/EXP-0387.md) |
| UNIT-PROTO-008 | A second consumer of the Units schema exists and it is a prototype-actor cache keyed by `(typeID, face)`. | High / Medium | ● active | [EXP-0072](../experiments/EXP-0072-unit-stats/) |
| UNIT-OWNER-009 | actor+0x14 is the owning Player; Player+0x28 is a dword consumed by local control predicates. | High / Medium / Unknown | ● active (partially retracted, superseded) | [EXP-0072](../experiments/EXP-0072-unit-stats/), [EXP-0180](../experiments/EXP-0180-shade-select/), [EXP-0351](../experiments/EXP-0351-authored-player-control/) |
| UNIT-PANEL-010 | The values a unit's information display shows are a 25-store block copied off the prototype actor in one fixed order — and four of them are adjusted on the way out. | High / Medium / Unknown | ● active (superseded, partially retracted) | [EXP-0073](../experiments/EXP-0073-unit-panel/) |
| UNIT-PANEL-011 | What was deliberately not established, and why a displacement sweep cannot close it. | High / Unknown | ● active | [EXP-0073](../experiments/EXP-0073-unit-panel/) |
| UNIT-GATE-012 | The state `UNIT-PANEL-010` left Unknown is `[L00285]+0x84`, a dword on the server singleton, and its value set is exactly `{1, 2, 3}` — stated by the image, not inferred from the three compare arms. | High / Medium | ● active (amended) | [EXP-0075](../experiments/EXP-0075-state-gate/) |
| UNIT-GATE-013 | The panel is not lying: the same arithmetic is applied to the simulation actor, once, at spawn — and only to non-heroes. | High | ● active | [EXP-0075](../experiments/EXP-0075-state-gate/) |
| UNIT-GATE-014 | Where the value is chosen, and the one thing no instrument here can name. | High / Unknown | ● active (amended) | [EXP-0075](../experiments/EXP-0075-state-gate/), **[EXP-0076](../experiments/EXP-0076-session-lifecycle/)** |
| UNIT-COMBAT-015 | The shipped per-class combat columns of the `Units` collection, published — the values a consumer needs and could previously find only inside an experiment. | High | ● active | [EXP-0104](../experiments/EXP-0104-combat-columns/) |
| UNIT-WIDTH-016 | Every combat column's destination width, and the one store that truncates. | High | ● active | [EXP-0104](../experiments/EXP-0104-combat-columns/) |
| UNIT-ROOT-017 | The `Units` collection is byte-identical between the two shipped roots; the `Humans` collection is not. | High | ● active | [EXP-0104](../experiments/EXP-0104-combat-columns/) |
| UNIT-M10-018 | Mission 1's hostile placements resolve to exactly three `Units` classes and one `Humans` row, and what a blow does to each is published. | High / Medium / Unknown | ● active | [EXP-0104](../experiments/EXP-0104-combat-columns/) |
| UNIT-ABSORB-019 | What absorption does across the collection once the clamp is applied — the shape, not an anecdote. | High / Medium | ● active | [EXP-0104](../experiments/EXP-0104-combat-columns/) |
| UNIT-HOVER-020 | What the game decides about a unit while the pointer merely rests on it: a capability mask, and its class test is on the exact class NAME. | Medium | ● active (partially retracted) | [EXP-0109](../experiments/EXP-0109-attack-order/) |
| UNIT-VPLAYER-021 | The interface does not read the session's diplomacy matrix — it keeps its own 32-entry row on a view-side player record, and that record is NOT a `Player`. | High / Medium / Unknown | ● active (superseded, amended) | [EXP-0109](../experiments/EXP-0109-attack-order/) |
| UNIT-VPLAYER-022 | `L01780` is settled: `view+0x9b4` is a `CPlayer`, the object it is compared against is an interface object whose `+0x14` is also a `CPlayer`, and the comparison means MINE. | High / Unknown | ● active | [EXP-0110](../experiments/EXP-0110-order-gates/) |
| UNIT-CLASS-023 | Two disjoint object families share the displacements this repo has been reading, and telling them apart is what `+0x14` needed. | High | ● active | [EXP-0110](../experiments/EXP-0110-order-gates/) |
| UNIT-RTTI-024 | The image's whole `CRuntimeClass` table, published: 91 records, each with its class name, object size and base class. | High / Medium | ● active | [EXP-0110](../experiments/EXP-0110-order-gates/) |
| UNIT-APPEAR-030 | A map-placed actor's drawn class IS its `typeID`, and nothing derives it — the two creation paths differ, and this is the arm where the absence is the answer. | High / Medium | ● active | [EXP-0113](../experiments/EXP-0113-hero-appearance/) |
| UNIT-APPEAR-031 | A non-humanoid actor never ships visible equipment at all, so its appearance is entirely its `units.reg` class. | High | ● active | [EXP-0115](../experiments/EXP-0115-held-item/) |
| UNIT-FIGURE-032 | The figure compositor and the voice selector are NOT hero-only paths — both carry explicit map-placed-actor arms, so `UNIT-APPEAR-030`'s two-paths finding does not extend past the drawn class. | Unknown | ● active (amended) | [EXP-0119](../experiments/EXP-0119-figure-compositor/) |
| UNIT-GATE-033 | `UNIT-GATE-013`'s exempt set is not the hero — it is the whole `Humans` collection, 1422 of the EN root's 8094 shipped placements, and a human is exempt twice over. | High | ● active | [EXP-0133](../experiments/EXP-0133-person-health/) |
| UNIT-PLACE-034 | The placement record carries a per-actor stat block that the spawner applies *after* the constructor has finished, and then re-derives — so `ALM-UNIT-040`'s unnamed bytes are stat overrides. | High / Medium | ● active (amended) | [EXP-0133](../experiments/EXP-0133-person-health/) |

### UNIT-STRUCTUSE-090

**The local use arm toggles switch state and notifies the client.** After the separate class and selector66 branches, `L12564..L12565` tests the nearby resolved object's word `+0e` against28 and 29. Either selector changes word `+42`: any nonzero value becomes0; zero becomes1. It then calls `R0562(object,0,0)`. Lookup `L12566` adjusts an actor-relative Position before calling `L12567`; that complete latter body returns the first enumerated Building whose unexpanded distance helper `R0255` returns a low byte at most2. The use arm resolves nearby objects anew rather than reading order `+68`. | High for local selector, signed-width read, stores, notification call and lookup branches. Which nearby object wins under overlapping candidates, nested Position operations, complete scheduler timing and arbitrary-class eligibility remain Unknown. The shipped selector/name mapping is retained DAT-BLD-005 evidence, not a new map census.

### UNIT-STRUCTUSE-091

**The local fountain arm spends one positive charge on a named potion effect.** After a fresh `L12567(actor Position)` lookup, actor action15 tests object selector byte `+40`:15 uses literal `Potion Big Healing`,16 uses `Potion Big Mana`. Signed word `+42<=0` exits. A positive value is decremented before `R0562(object,0,0)` and before constructing the named Item with `R2076`, then actor vt+3c receives it. Both retained Human vtables bind vt+3c to complete `R0975`, which first calls vt+38 and returns any unconsumed Item to actor container `+7c`. ITEM-USE-113 establishes vt+38 potion application; MAGIC-CONSUME-142 establishes the shipped +100 health/mana effects and maximum clamps, including consumption without a stat increase. No current/max stat test precedes charge decrement in the fountain arm. | High for the reached static branch and Human call chain; existing potion data and class bindings retain their cited confidence. Allocation failure, non-Human virtual receivers, overlapping lookup candidates, recharge scheduler and real original-play completion remain Unknown. UNIT-STRUCTZERO-080 separately establishes the local selector15/16 recharge callback, not its elapsed runtime cadence.

**Amended.** The recharge scheduler is read in `UNIT-558`: one charge per 60 full ticks of the saved server counter.

### UNIT-STRUCTCONT-078

**The reached HP notification projects Building state; it does not select a death-specific message.** Physical `L03108` and positive direct-effect `L03109` call `R0561`, which passes object, null recipient and tag `0x73` to `R0562`. The admitted Building arm instead writes message tag `0x82`, requires nonzero object `+0x0e`, copies word HP `+0x42` to message `+0x12` when maximum HP is nonzero (otherwise literal 1000), and reaches `R0217`. This arm does not branch on HP sign and writes no footprint mask or cell slot. The client's admitted `0x82` arm at `L04899..L04900` finds or creates a drawable by object id and copies message `+0x12` to drawable `+0xfc` at `L06408`, without an HP-sign branch. The ordinary draw's existing ruin gate is `TERR-STRUCT-102`. | **High** for the named local stores, branches and call linkage. **Unknown** for end-to-end dispatch timing and synchronous side effects beyond `R0217`'s packet virtuals, send and flush calls. This is not a proof that the notifier's whole dynamic call tree cannot delete an object.

### UNIT-STRUCTNEXT-079

**A surviving Building reference and mask are not reinterpreted by HP at the next cell consumer.** Complete accessor `R1073` gates on static bit `0x20` and a matching map record, then returns payload `+0x0c` without reading the object. Complete recompute `R0453` reads the Building's Position, width and `+0x64` mask, not HP or class, and retains the set-bit blocking / clear-bit opening arms. `R1331` and `R0144` then test their plane against the mover mask; neither reads Building HP. Six synthetic original-instruction cases with one retained cell record, HP 1/0/-1 and mask 0/1 return the same pointer for every HP; terrain baseline 1 becomes plane `0x20` or `0x25`, with ground-mask `0x41` verdict free or blocked respectively. | **High**, conditional on the record, mask and other cell inputs surviving until the consumer. The map-find and mover-size stubs are explicit; notification, destruction and scheduler execution are not part of this probe. **Unknown** whether real lethal application preserves those inputs until the next lookup or movement query.

### UNIT-STRUCTZERO-080

**Zero and negative Building HP differ in a separate local virtual.** Building `R0492+0x14` and Tavern `L10143+0x14` target `R0538`; Outpost `L12568` calls that body first. It returns unless the session's leading counter is divisible by 60 and object selector byte `+0x40` is 15 or 16; if signed HP is below maximum but not negative, it increments word HP by one and calls `R0562`. Thus HP zero is admitted, negative HP is not. Twenty-four synthetic original-instruction cases cover selectors 14/15/16, counters 59/60 and HP -1/0/1/100 against maximum 100; masks remain unchanged, and only selector 15/16 at counter 60 increments 0 or 1. Shop `+0x14` instead calls through `R1724` to unexpanded `R1725`. | **High** for the four table targets, local callback and boundary cases. **Unknown** for a live scheduler's receiver membership, time unit and phase, attainable selector/lifetime combinations and whether a real zero-HP Building reaches this callback. The already-read empty `+0x18` virtual is a different slot; no universal irreversible-zero state follows from it.

**Amended.** The scheduler is read in `UNIT-558`: the structure walker at sub-tick phase 12 calls the body once per full tick, for every element of the Building list, a zero word `+0x42` included; on a fountain that word is the charge (`UNIT-STRUCTUSE-091`). The counter is the full-tick counter.

### UNIT-STRUCTBOUND-081

**The bounded lifetime search does not establish an HP-to-removal boundary.** Independent raw scans of each 1,977,344-byte executable and all 1,660,704 backed `.text` bytes find 13 direct candidates for `R1833` and one for `R1358`; fresh repaired instruction references attribute all of them. The 13 are three derived destructors, the Building deleting wrapper, and nine three-instruction stack-frame forwarding thunks. The deleting wrappers occupy the four Building-family `+0x04` slots. A separate decoded census of indirect calls through offset 0x14 has 168 sites in 96 owners; the nine selected scalar/string wrappers do not identify the Building scheduler. After three expansion rounds and 51 exported bodies, packet send/flush descendants, virtual deletion receivers, primary callback reach and external manager ordering remain unresolved. | **Medium** for the bounded reference population and its lifetime interpretation; **High** for the named local caller bodies. **Unknown** for synchronous versus deferred removal, permanent registration, later mask replacement, live partial teardown and class-specific lifetime. No global negative is promoted from the missing reached caller.

### UNIT-STRUCTCELL-070

**A Building registers aliases only in its mask-selected cells, in row-major order, and collision can leave a prefix attached.** `R0486` fills width/height `+60/+61` and presence mask `+68`; `R0488` loops y outside x, tests bit `(y*w+x)&31`, and passes the same object to `R1357`. The key is `low16((anchorY+y)*256+anchorX+x)`, with anchor bytes reached through the pointer at `+10`; neither registration body clips against map dimensions. Existing non-null payload `+0c` refuses the cell; the first refusal returns zero without rolling back earlier stores. The constructor does not test that return. A free `+0c` receives the pointer on both existing-record and new-record branches; the recompute difference in `TERR-STRUCT-076` survives. Zero width/height succeeds without stores. | **High** within these complete named bodies: instruction-level mask, addition, stores, early return and ignored result; seven original-instruction p-code cases distinguish a full rectangle, transactional rollback, clipping and five-bit mask wrapping. Cell helper allocation failures and other construction paths are not globally enumerated.

### UNIT-AREAVISIT-071

**The read ring and blast enumerate cell references, not unique Building objects.** Per admitted ring point, `R0639` reads payload `+4`, `+8`, `+0c` in that order and calls `R0267` immediately for each. Ring points are byte-truncated and rejected outside `[8,width-9] × [8,height-9]`. `R0630` instead walks x outside y over the inclusive radius square, with no such interior guard; its Building accessor receives independently truncated x/y bytes. Each later cell re-reads its current pointer through `R1073`; neither loop records previously seen objects. The persistent cloud pulse in `R0629` reads only `+4`, not the Building slot. A synthetic fully attached 3×3 object yields nine blast calls or eight first-stage fire-sacrifice calls to the same pointer. | **High** for these complete loops, accessor, ordering and scoped absence of a visited-object set; original-instruction p-code observations agree with a separate Go model and raw ring table. **Medium** for composed live multiplicity: each call depends on the reference still being present when revisited; no runtime witness or blanket all-spell assertion.

### UNIT-AREADIRECT-072

**Direct-damage area rings bypass the ordinary effect-attachment/non-stacking routine too.** The original `Effect_DirectDamage` constructor `R1042` overwrites the base vtable with `L02980`; its `+3c` slot is `R0564`, whereas base Effect `L02981+3c` is `R0612`. `R0003` carries the damage object into AreaEffect `+44`: positive scratch damage takes its generic damage arm; fire-sacrifice has a dedicated damage constructor. Therefore spell-2's explicit copy/divide/direct call is not the only way `R0267` reaches `R0564`: its ordinary virtual call does so for these damage objects, including the read spell-4/9/21 ring producers. No same-id attach/list test occurs on that route. | **High** for distinct vtable slots, constructor overwrite, producer-to-inner-pointer chain and dispatch; raw EN/RU table values and complete reached small routines discriminate the base-Effect-only rival. Per-spell mode binding is **Medium** on the independently read data columns; non-damage effects retain their own attachment rules.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

### UNIT-AREAHP-073

**Each reached Building direct-damage call independently computes and writes HP; its rectangle is not a normalization divisor.** `R0492+1c -> R1827` returns 1, so spell-2's two size calls divide its copied damage bytes by 1, regardless of `+60/+61` or attached-cell count. `R0564` takes the non-unit / Building virtual-predicate arm, calls `R0653` and subtracts the returned damage as a word from `+42`, then clamps negative signed HP to zero; positive damage notifies. The core retains `UNIT-STRUCTDAMAGE-064`'s spread-positive gate and `max(base+U[0,spread]-5,0)`, independently per call. Neither body refuses current HP zero. With a fixed nonempty slot and empty dependent collection, original-instruction probes give `100 -> 94,88,82,76,70,64,58,52,46` across nine calls (base10/spread1/roll1), and `10 -> 4,0,0,0` across four. | **High** for local dispatch, literal divisor, arithmetic/width/order and conditional repeated calls. Synthetic roll and collection stubs are explicit; the result is not a runtime witness. **Unknown** whether world processing or destruction removes aliases between real calls, and no multiplied expected-damage formula across arbitrary RNG draws is asserted.

### UNIT-STRUCTDETACH-074

**The reached Building destructor clears the current mask walk, not a saved list of successfully attached cells.** `R1833` calls `R1358` when world is non-null. Detach uses the same dimensions, mask and row-major keys; if a selected cell has no record it returns zero immediately. If the record exists it clears payload `+0c` without comparing that pointer with the destructed object, writes the record and recomputes; an otherwise empty payload can restore baseline planes and remove the record. Thus a partial registration does not itself supply rollback ownership: conditional on reaching an occupied collision cell during later detach, that slot is cleared even if it references another object. | **High** for the complete local loop, pointer-free unconditional clear and absent record exit. **Unknown** for a live partially registered object's destructor reach, the HP-to-destructor transition, and whether outer world ordering permits the conditional collision-clear case. No claim that lethal area damage immediately detaches or that structures persist forever.

### UNIT-AREAPOP-075

**The preserved EN/RU placement populations are not interchangeable.** A fresh raw walk finds 38 EN ALMs and 34 RU ALMs (top-level files plus every `.alm` member of `scenario.res`), with 3,141 and 1,681 fully decoded type-4 payload records respectively. Both Data.bin files independently yield 66 identical numeric Buildings rows. Row masks select 17,062 of 17,299 EN rectangle cells and 9,741 of 9,825 RU cells. Ordered empty-slot replay accepts 17,057 EN and 9,741 RU references; EN Cross index97 and Horror index134 collide on their first selected cell. No selected cell in this population lies outside its authored dimensions. RU root Horror declares 415 records but has no type-4 section: it contributes zero decoded placements, not 415 inferred objects. Runtime acceptance of that incomplete member is Unknown. | **Medium**: exact digests, section framing/EOF, raw records and independent numeric table reads establish this bounded corpus, but the attachment totals replay the code contract rather than observe a loaded original. The two EN collisions exercise first-cell refusal, not a live partial-prefix case. This is not a census of saves, loose replacement data or all possible maps.

### UNIT-STRUCTORDER-062

**A received object-target attack command can retain a Building pointer through the shared unit order path; it does not create a separate structure action.** In `R0061`, command type `+4 == 3` resolves signed-word id `+0e` first through `R1571`, then through the structure collection's `R2077`; both compare object `+4`, and failure of both exits. Opcode `0x19` calls `R0006` with that pointer. Per commanded member, a scorer result other than `0xffffff` and target not self permit `actor+50=3`, `ord+0c=target`, `ord+14=reach`, `ord+8=0`; rejected members return to acquisition. `R0009` can divert to a spell; its physical branch writes pending order 5. `R0016` then uses the shared facing/reach approach and copies that same pointer to `actor+5c` when entering action 3. No cell-to-building re-resolution occurs in these named order/strike bodies. | **High** for the received-command lookup, argument/pointer stores and shared action branch, checked by raw EN/RU table/call extraction and instructions. **Medium** for successful end-to-end structure admission: the scorer and AI retain actor-oriented field reads on the supplied object; their validity for every Building subclass/instance is not established. No original click/runtime witness or universal target-eligibility claim.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

### UNIT-STRUCTREACH-063

**The read Building attack path measures a size-one token, not the rectangular registered footprint.** The actual `Building` vtable `R0492` has `+1c -> R1827`, literal byte 1; `+20` returns 0, `+2c` returns 0 and `+34` returns 1. The shared `R0041` checks facing then `R0036 <= reach`; `R0043` turns inside stop distance and otherwise approaches the target's position. Application instead uses `R0247`, with the same virtual token sizes but different rounding (`HERO-REACH-025`, `AI-PURSUE-040`). Neither distance body reads Building `+60/+61`. Those fields are separately filled and passed to footprint registration (`TERR-STRUCT-068`, as amended). The attack start `R0245` requires non-null attacker/target, both `+14` links, and attacker HP>0, but only computes distance: it has no reach rejection. `R0563` does reject current distance greater than reach. | **High** for the named vtable, constant returns, field distinction and start/application guards; raw table extraction and complete small routines discriminate rectangle-size and start-rejection rivals. **Medium** for actual approach success around a multi-cell obstruction, and no claim that every derived structure overrides nothing.

### UNIT-STRUCTDAMAGE-064

**A physical action against a Building does not use the ordinary physical damage pair.** `R0001` tests target `vt+2c` first (unit -> `R0246`), then `vt+34` (Building -> `R0563`). The latter passes live combat block `A=attacker+a6` to `R0653(this=Building,A,attacker)`. This resolver returns 0 for null A or signed-word maximum HP `+44 == 0`. It initializes total to 0 and adds `u8(A+13)+U[0,u8(A+14)]` **only if A+14>0**, then returns `max(total-5,0)`. It does not read ordinary physical A+0e/+0f, to-hit, defence, absorption, protection or A+15. Thus even base 20 with spread 0 gives 0, not 15. These are the third combat component bytes that `HERO-EQUIP-017`/`HERO-FOLD-035` show supplied by melee elemental weapon fields or ranged weapon kinds 11/12 and folded to live +b9/+ba; the assertion is conditional on the live block, not a census of all attainable loadouts. | **High** for the local algorithm, field offsets and branch discrimination: complete assembly, raw operand extraction, and zero-spread/max-HP counterexamples. **Medium** for composed loadout reachability through the promoted equipment dependencies; no all-weapons or installed-target population is asserted.

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the complete assembly and the counterexamples.

### UNIT-STRUCTDELIVERY-065

**The shared physical attack's ranged presentation is not a second server projectile damage callback.** Start `R0245` adds `(distance*256+128)/200` when distance>1; `R0549` selects `0x71` below reach 2 or `0x72` otherwise. Both remain in action 3's countdown and reach `R0001` at phase-5 expiry. `R0563` rechecks attacker life/link and current range, subtracts damage as a word from Building `+42` without clamping, then notifies if old HP>0 or new signed HP>-10, including a zero-damage result when that predicate passes. The distinct effect consumer `R0564` also calls `R0653`, but clamps negative post-subtraction Building HP to zero and notifies only for positive damage. It is not the countdown call site. A retained, unredirected physical order shares charge+distanceExtra+relax+U[0,3]+HumanoidPenalty+2 actor ticks (`HERO-CADENCE-112/113`), subject to byte countdowns and renewed admission. | **High** for the two delivery bodies, countdown linkage, message split and unequal HP writes. Raw relative-call/whole-file dword scans and repaired Ghidra references agree: start/wrapper/Building strike have one direct caller each; the effect consumer has one direct caller plus one vtable slot. **Medium** for successful repeated attacks and visible physical projectiles; register-computed dispatch and runtime interruption are outside the enumeration. Spell replacement/riders are not collapsed into this physical path.

### UNIT-STRUCTSTOP-066

**The read physical Building strike does not itself stop on target HP zero or perform the Building destructor.** It rejects null target/attacker, dead attacker, missing attacker `+14`, or current range failure, but does not require target `+14` or positive target HP. Maximum HP zero makes its damage resolver return zero; that is damage immunity in this body, not an order cancellation. Before returning a positive damage value that meets/exceeds current HP, `R0653` removes entries from `[session+14]+10` whose position key equals the Building's position key (`R1146`); this is not a free of the Building. `~Building` independently calls footprint detach when world is non-null (`TERR-STRUCT-072`). Actor death cancels the action before dispatch (`HERO-CADENCE-115`); the shared AI target+54==16 test is an actor teardown test and is not demonstrated to represent Building death.

**High** for these complete local guards, same-cell cleanup and absence of destructor/cancel calls in the named strike/resolver bodies.

UNIT-616 identifies matching caster entries. The step that invalidates a held Building, any destruction override and the next choice after removal remain Unknown. A repeat is Medium with the reference and plan retained.
UNIT-649 covers mission LOAD. SAV-1163 and SAV-1164 bound persistence
to their samples. Obstruction release before another attack remains
Unknown. See R2-ENGINE-6446 for EN.

**Amended.** EXP-0826. The word store at L22083 precedes both notification
branches. Old HP at most zero sets the flag at L28118. With it
set, new signed HP at most -10 skips L03108 via L22086.
The resolver compares positive damage to HP at L22088 before
the store. High for the branch and its order. A second subtraction alone establishes only a repeat.

### UNIT-M10CELL-054

**Mission 10 authors two cell-entry spell records, not autonomous building casters.** Exact EN/RU `scenario.res::10.alm` members share SHA-256 and contain 11 type-9 records; only zero-based indices 0/1 have nonzero X/Y. Both have A=0 and spellRaw=65549. Loader `L12569/L12570/L12571/L12572` maps file X/Y, A/B/C and spellRaw to runtime +8/+c, +10..+15 and +16..+19. Builder `L12573..L12574` accepts X or Y nonzero and unsigned A<4, packs the low coordinate bytes as a cell key, and writes `{low8(spellRaw), low8(spellRaw>>16), low8(tail0.word0), low8(tail0.word1), low8(tail1.word0), low8(tail1.word1)}` through `R0227`. Result: cell (22,64), spell 13, power 1, source (23,65), last pair (22,64); cell (21,63), spell 13, power 1, source (19,61), last pair (21,63). No structure lookup occurs in this arm. The separate building-caster arm requires A bit 2 at `L12575`, resolves a building and copies its owner; neither record qualifies. The two type-4 kind-12 towers lie at fixed-point (6016,16768) and (4736,15744), explaining source proximity without a tower identity binding. The complete type-7 action population has no instant 21,24,25; all remaining type-9 records have X=Y=0. | **High** for the bounded population, field mapping and branch distinction: exact whole-file/section tiling, independent loader and consumer operands, and selectors that exclude the two rival arms. **Medium** as the explanation of the owner's report; the particular original event was not witnessed.

### UNIT-M10ENTRY-055

**The cell cast is admitted on a ground-footprint attachment attempt, before occupancy acceptance, and targets that actor.** `R0050` calls `R0458` per footprint cell. Its domain test admits 1/2 to the ground branch and gives domain 3 a separate air-slot branch without a cast. An existing cell record and spell byte `+2c != 0 && != 26` reach `L12576`, which indexes the Spell table, then directly calls `R2078`; that complete body returns literal 1. The taken call is therefore `L06049 -> R1137(sourceX,sourceY,actor,spell,power)`, not the cell-target fallback. The ground-slot nonzero test follows at `L02040`; a subsequently rejected attach can already have requested a cast. No allegiance, range, visibility, structure kind or structure-health test occurs in this admission body. `R0227` separately rejects initial writes where dynamic-plane bit 0 is set. | **High** for these local guards and ordering: full writer/consumer listings, constant-return callee and mutually exclusive domain branches. **Unknown** for successful original runtime admission, external callers' restrictions and actual attachment frequency.

### UNIT-M10CAST-056

**Mission 10's cell records create a temporary actor casting Lightning at power 1, using the ordinary spell damage path.** `R1137` calls `R0914`, then writes order 13 and the target actor. The constructor sets runtime id 0, source position, Mind=30, skill[Spell.Sphere]=the passed power and charge/recovery=1, and appends to the transient list. Both roots' Spell row 13 has Sphere=3 and Delivery System=2. The actor executor emits through `R0268`, enters phase 5, decrements its charge and calls `R0002`, whose spell-13 branch forwards to `R0003`. `MAGIC-ARM-014` and `MAGIC-RESIST-006` establish generic elemental damage and protection reduction, not a separate tower formula. `MAGIC-DELIVER-035` supplies the id-zero direct-client 0x8b route and Lightning's visual flight parameter 5; that parameter is not a cell repeat interval. Unlike instant 21's zero-power default, this source passes its byte power directly. | **High** for the source arguments, actor fields and local call chain; **Medium** for the composed mission damage/effect prediction without original execution. Exact HP loss and observed visual timing are **Unknown**.

### UNIT-M10LIFE-057

**The read cell-entry route has no once flag, cooldown or tower-life dependency.** `R0458` leaves the six-byte spell tail unchanged and can create another temporary actor on another qualifying attachment attempt; standing still is not itself an attachment call. Spell byte zero disables this arm, 26 selects a separate operation, and flight domain 3 bypasses it. Neither the six-byte data nor this consumer carries a tower reference or tests tower health. This is not a whole-image proof that destruction cannot indirectly clear the cell. The record tail belongs to the persisted cell payload (`SAV-CELLLOAD-111`), while the temporary actor's completed-cast removal and save exclusion are `TRIG-CAST-033`; the new entry source does not change those mechanisms. | **High** for no local once/timer/clear operation and the explicit disable/domain predicates; **Medium** for persistence after tower destruction and composed save behavior. Original mission-10 reentry cadence, save/load, damage completion and destruction outcome remain **Unknown**.

### UNIT-STREAM-001

**The units spawn streamer `R0180` reads 38 parameter slots in order, and the complete slot → actor-field map is published.** A cursor object `{CDWordArray* @+0, int @+4}` is built by `R2079(entry+8)`; four helpers consume one slot each — `R0662`/`R0663` store a `u16`, `R0281` a `u8`, `R0872` a `u32` — and **every one of them reads the value, compares it with `−1`, skips the store on a match, and advances the cursor either way** (`R0662` compares the value with `−1` and skips the store to `L12577` on a match, and the three siblings). Slots 0–37 land: `0..3 → +0x84/+0x86/+0x88/+0x8a` (body, reaction, mind, spirit); `4 → +0x96` then `+0x94 ← +0x96`; `5 → +0x98`; `6 → +0x9c` then `+0x9a ← +0x9c` then `+0xa0 ← +0x9a`; `7 → +0x9e`; `8 → +0x8c`; `9 → [+0x154]+0x0a`; `10 → +0xa5`; `11`/`12` to **locals**, `12 −= 11` making a spread; `13` to a local **pre-set to 0** at `L04076`, switching to `+0xb4/+0xb5` (`≤ 0`), `+0xb7/+0xb8` (`1`), `+0xb9/+0xba` negated (`2`), or `+0xb4/+0xb5` **plus `actor+0x4c \|= 0x10`** (`3`); `14 → +0xa6` then `+0xa8 ← +0xa6`; `15 → +0xbe`; `16 → +0xc0`; `17/18 → +0x134/+0x135`; `19..23 → +0xc4,+0xc6,+0xc8,+0xca,+0xcc` (one loop, destination offset `0xc2 + 2i`, `i = 1..5`); `24..28 → +0xcf..+0xd3` (destination offset `0xce + i`); `29 → +0x0e`; `30 → +0x4b`; `31 → +0x49`; `32 → +0x4a`; `33` to a local **never read again**; `34/35 → [+0x158]+0x40/+0x44`; `36 → [+0x158]+0x71`; `37 → +0x1c`. Slots 38–54 (treasure, Power, the spell pairs) are **not** streamed. Under `DAT-SCHEMA-004`'s law (slot `i` = title `i+1`) that is `body … XPvalue` of the shipped title list, in file order, with no gap. The numbering is fixed by four independent instruments, not by the titles: this order; `R0690`, which reads the same two slots as the **displacements** `+0x74`/`+0x78` (`0x1d·4`, `0x1e·4`, `L12578`/`L12579`); `R0691`, which fetches slot `0x21` on demand and lands on `dyingTime`; and `L12580`, which re-reads slot `0x25` into `+0x1c`, the field slot 37 already filled | High (the routine is read whole and each destination is a named store at a named address; the `−1` skip is the helper's own `CMP`/`JZ`; the numbering is carried by two displacement-bearing instructions that no title list could produce) / **Medium** on the tail slots 34–36, whose *meaning* rests on the shipped titles `Withdraw`/`Wimpy`/`See invisible` and one corroborating reader (`HERO-TARGET-024`'s `order+0x71`)

**Amended.** Status `contested` carried over from the table row; the body above states the contested point.

### UNIT-DIFF-002

**What the Units arm writes that the Humans arm does not, and vice versa — the two streamers side by side.** `R0657` consumes 23 slots (0–22) against `R0180`'s 38. **Units only:** the two regeneration periods `+0x98`/`+0x9e`; absorption `+0xc0`; the five elemental protections `+0xc4…+0xcc`; the five damage-kind resistances `+0xcf…+0xd3`; the damage pair through the `attackKind` switch; `+0xa8 ← +0xa6` (toHit copied *into* the skill slot, the reverse of the human direction); XP value `+0x1c`; and the three order-block bytes. **Humans only:** the six skills `+0xa8+2i` (`i = 0..5`, `L12581`), `+0xa6 ← +0xa8` so **toHit is `Skill.General`**, and the base-skill copies `+0x116+2i` for `i = 1..5` (`L12582`); plus a `gender` slot read into a local and dropped, which `R0656` re-reads to build `+0x0e`. **Both:** the four stats, `+0x94`/`+0x96`, `+0x9a`/`+0x9c`, `+0x8c`, the mover's `+0x0a`, `+0xa5`, `+0xbe`, `+0x0e`, `+0x4b`, `+0x134`/`+0x135`, `+0x49`/`+0x4a`. The consequence a consumer must not invert: a **hero's** five protections and six damage-kind resistances are `memset` to 0 and re-derived from Spirit every recompute (`HERO-RESIST-012`, `HERO-ORDER-014`), while a **unit's** are read once from its own columns and never recomputed — the two arms disagree about where the same eleven bytes come from | High (both routines read whole, both destination lists are named stores)

### UNIT-DERIVE-003

**A non-hero unit's `vt+0x50` exists, it is `R0836`, and it derives nothing: the template numbers *are* the stats.** `EnumRefs imm:L00001`, whole image on a repaired table, returns **6 hits / 6 owners / 0 orphan** — five constructors (`L00494`, `L00496`, `L00498`, `L00500`, `L00502`), each of which also builds the four blocks, and one more, `R1136` @`L12583`, which builds none of them and sits immediately after `R0160`, i.e. the destructor-shaped sixth; the human vtables are installed by three and two sites respectively (`imm:L00002`, `imm:L00003`), all in the `004f6d..`/`004f8e..` human module — and `L00507` is inside `R0497`, the routine `DAT-ACT-006` already records as the **Humans** arm's `new(0x1e8)` constructor, while `R0501` is the **Units** arm's `new(0x198)` one. So the two `Data.bin` collections and the two vtables line up by construction, not by inference. The instrument's blind spot: `imm:` excludes displacements, but a vptr store is a 32-bit immediate store through a register-addressed pointer and carries none, so the mode is the right one here; `EnumRefs vt:L00001:40` puts `R0836` in slot `+0x50` while the two human vtables `L00002`/`L00003` hold `R0280` there — each table is 34 slots (`+0x00..+0x84`), so slot 34 of one is slot 0 of the next and the three are contiguous. `R0836` is `R0836..L12584` **whole**: if `actor+0x14` is non-null it writes `actor+0xa0 = (u16)actor+0x9c × [actor+0x14]+0x58 / 100` (`L12585` MOVSX, `L08581` MOV, `L12586` IMUL, `L12587` IDIV by `0x64`, `L12588` store), else `actor+0xa0 = actor+0x9c` (`L12589`). It reads one field and writes one field. There is no cap pass, no experience term, no `memset(actor+0xbe, 0x16)`, no skill sum, no protection loop — **none of `HERO-HP-005`…`HERO-RESIST-012` has a counterpart on this arm**. It is reachable and does run: `EnumRefs callto:R0836` returns 1 hit, the `.rdata` slot `L12590`, 0 owners, 0 orphan — so like the hero's it is reached only virtually — and `R0451`, the load/encumbrance routine every equip path calls, invokes `this->vt+0x50()` at `L08234` whenever `load/capacity` changes bucket (`L12591` is the vptr load from the object pointer, so the `this` is the actor, not an argument). *(`actor+0x14` was Unknown when this row was published; it is the owning `Player` and is set by the ALM spawner for every placement — `UNIT-OWNER-009`. So the null arm is reached only by an actor with no owner yet, and a placed unit always takes the scaled arm with `Player+0x58`, which the Player constructor sets to `0x5f` = 95.)* | High (the slot and the body are both read at instruction level, and the enumeration states its instrument — a `.rdata`-slot sweep on a repaired table, which is the instrument that *can* see a virtual-only target; the "derives nothing" clause is the absence of any other store in a 26-instruction body read end to end, not an absence in a sweep) / **Unknown** (`actor+0x14`)

### UNIT-CTOR-004

**What a non-hero has before its template is read, and the three modifier blocks it carries.** `R0185` (reached from every family constructor) sets `+0x3c = 0`, `+0x0e = 0`, `+0x49 = 1`, `+0x4a = 1`, `+0x4b = 1`, `+0x4c = 0`, `+0x13c = 0`, allocates the `0xb4`-byte mover into `+0x154`, the `0x94`-byte order block into `+0x158` and a `0x24`-byte container into `+0x7c`, then calls `R0160`, whose whole body is the stat defaults: **body 30, reaction 30, mind 20, spirit 20** (`L12592`…`L12593`), **speed 10**, mover `+0x0a` **rotation 8**, **scanRange 5** (`L00260`), sight `+0xa4 = 0`, capacity `= body × 10` (the multiply by 0xa at `L08330`), **healthMax 30** and health 30, **health-regen period 100** (the 16-bit store of 0x64 to `+0x98` at `L04043`), manaMax 0, mana 0, `+0xa0 = manaMax`, **mana-regen period 50** (the value 0x32 at `L04044`), **attack charge 8 / relax 4** (`L05341`/`L05342`), **reach 1** (`L00325`). Every `−1` cell in a template leaves exactly these. The **three parallel `HERO-MOD-016` copies exist on a non-hero**: the unit constructor `R0501` builds them itself — `R1044(actor+0xa6)` live, `R0977(actor+0xbe)` live, `R0844(actor+0xd4)` the `0x40`-byte modifier block, `R1044(actor+0x114)` base — at `L12594`, `L12595`, `L12596`, `L12597`. And **the fold runs**, once: `EnumRefs callto:R0840` is 2 hits / 2 owners / 0 orphan, `L03969` inside the hero derive and `L04002` inside `R0184`, i.e. at the *end of creation* for a non-hero. The difference from the hero is the order, and it is load-bearing: the hero folds immediately after `memset(actor+0xbe, 0, 0x16)`, so that block holds equipment alone, whereas the unit folds **onto the streamed template values with no zeroing anywhere**, so a unit's live defence/absorption/protections are template + equipment and its modifier copy is equipment alone | High (every default is a named store with its immediate; the block set is the constructor's own four calls; the call-site enumeration states its instrument)

### UNIT-EQUIP-005

**A unit class can carry equipment, 26 of the 56 shipped ones do, and the `EquipItem` cell is a `[tier ][material ]shape` name.** After streaming, `R0184` loops the entry's **two** trailing CStrings (the loop bound 2 at `L12598`): a non-empty string is searched for the literal `"Shield"` at `L12599` (the literal pushed at `L12600`, the call to `R0996` at `L12601` and the comparison of its result with `−1`) and becomes a `0x68`-byte **Shield** through `R0973` (strings `"Invalid shield <"` / `"> created - discarded."`) or a `0x84`-byte **Weapon** through `R0665` (`"Invalid weapon "` / `" - no such ID"`), then goes to `actor->vt+0x3c` — `R0976` on this arm, which calls `item->vt+0x38(actor)` (the equip) and, when that returns non-null, hands the result to `R0929(actor+0x7c, r)` and calls `this->vt+0x54` (`L12602`…`L12603`). Corpus, both roots: **30 classes carry no string, 26 carry exactly one, 0 carry two, 0 contain `"Shield"`** — so the shield arm is shipped-dead the way `HERO-DMG2-029`'s `attackKind` arms are — and **2 carry a `{castSpell=…}` suffix** (Catapult, Ballista). Stripping any `{…}` and then the longest matching **Shapes** name and **Materials** name as a prefix leaves a name that is a **Weapons** row on **26 of 26**, residue 0 — i.e. `Uncommon Steel Long Sword` = tier `Uncommon` + material `Steel` + weapon `Long Sword`, the same `(tier, material, shape)` triple `SHOP-POOL-006` found the shop generator drawing and the same three factors `HERO-EQUIP-017`'s fill multiplies. 10 of the 26 are bare (`Boulder Thrower`, `Sonic Beam`, `Flame Thrower`) | High (the two constructors are fixed by the error strings they print, not by their addresses, and the split literal is dumped rather than inferred) / **Medium** on the name grammar, which is a corpus fit over 26 strings against three collections' names — `R0665`'s own parse was not read, so *how* the tier and material words are consumed is unshown; a shipped name that is a Weapons row **and** has a Shapes prefix would break the greedy strip and none exists

### UNIT-COMBAT-006

**Every combat input EXP-0069 established, for a non-hero, with its source — and three of them a weapon moves.** Damage `(base, spread)` `+0xb4`/`+0xb5` (`HERO-DAMAGE-022`): the `physicalMin` column and `physicalMax − physicalMin`, routed by `attackKind`, plus whatever `Weapon::Equip` adds to `+0xf4`/`+0xf5` and the fold carries over. Absorption `+0xc0` and `target+0xc6`: the `absorbtion` and `prot Water` columns — **not** derived, unlike the hero's. The five resistances `+0xc4…+0xcc`: the `prot Fire..Astral` columns, in the jump-table order `HERO-DMG2-029` names (1→`+0xc4`, 2→`+0xc6`, 3→`+0xc8`, 4→`+0xca`, 5→`+0xcc`). The six damage-kind bytes `+0xce…+0xd3` `HERO-DAMAGE-022` indexes with the attacker's `+0xb6`: slots 24–28 fill `+0xcf…+0xd3`, and **`+0xce` — index 0 — is filled by no column and zeroed by the constructor**, so an attacker with no melee weapon (`actor+0xb6 = 0`, the ctor value, and also what the *ranged* arm assigns at `L09280`) is reduced by nothing at all; only a melee weapon's `@.attackType` puts a nonzero index there (`L04008`). Reach `+0x12c`: **1** from the constructor, `+= @.range − 1` per equipped weapon (`L04088`…`L04091`, the weapon's `+0x50` being slot `0x0b` or 1 when that column is `−1`, `L04086`/`L04087`), **38 of 56** classes end at reach exactly 1 and the shipped armed range is 1…20 (histogram `{1:38, 4:8, 5:4, 8:4, 20:2}`, `evidence/unit-census.txt`) — *(corrected 2026-07-31: this row first published **30**, which is the count of classes carrying no `EquipItem` at all, not the count at reach 1. Eight armed classes also sit at 1 because their weapon's `@.range` cell is `−1`, and the fill's else arm stores `weapon+0x50 = 1` outright (`L04087`) rather than skipping, so `+= range − 1` adds zero: the four `Goblin_Pike` and four `Orc_Sword` variants, whose `Pike` and `Long Sword` rows both ship `−1`. retracted.md.)* **A melee weapon's length does not extend reach in this engine** — `Pike` and `Long Sword` are reach 1, exactly like bare hands — and the converse does not hold either: of the 18 classes above reach 1, **14 take the melee arm** (`@.attackType < 10`, `L07868 JL`) with a `Shooting` damage-kind of 5, and only the four `Dragon` rows take the projectile arm (`0xb`). Reach and the melee/projectile split are two independent columns. The attack period `+0x134`/`+0x135` (`HERO-CADENCE-023`): the two template columns, **assigned over** by `@.charge`/`@.relax` when the weapon supplies them (`L04639`, `L04640`, each `−1`-guarded) — which moves the pair on **16 of 56** classes, e.g. `Orc_Sword` 11/4 → 7/4 and `Goblin_Sling` 21/7 → 20/5, while `Catapult`/`Ballista`/`Bat_Sonic`/`Dragon` keep theirs because their weapon's columns are `−1`. Speed `+0x8c` (`HERO-SPEED-008`): the `speed` column, ctor default 10 — the hero's `reaction`-derived formula lives in `R0280` and has no counterpart here. Health maximum `+0x96` (`HERO-HP-005`): the `healthMax` column, ctor default 30, likewise underived. Full table in `evidence/unit-census.txt` | High for the field↔column bindings and the three weapon writes (each a named store, each `−1` guard an instruction) / **Medium** for the per-class post-equip figures, which re-execute the weapon's arithmetic over the shipped tables rather than observing it, and which the render this experiment names would witness. **The corrected reach figure is now printed by the probe as a histogram rather than narrated in prose** — the 30/38 slip was a sentence written beside a measurement, not a wrong measurement

**Amended.** The reach-1 count is corrected in [`retracted.md`](retracted.md); the status qualifier read `figure corrected` in the table row. The kind-to-word mapping of the five resistances (kinds 2 and 4) is corrected in [`retracted.md`](retracted.md) (`MAGIC-453`).

### UNIT-SPELL-007

**A unit class's `Spell 1..3` / `Probability 1..3` columns build a real spellbook, and they are read by the setup routine, not by the streamer.** `R0184` tests slot `0x30` (`Spell 1`) `> 0` at `L12604`; on that arm it sets `actor+0x4c \|= 2` (`L01772`), allocates the `0x1c`-byte `Spellbook` `MAGIC-BOOK-002` names (`R0462`) into `actor+0x140`, then loops `i = 0..2` over slot pairs `(0x30 + 2i, 0x31 + 2i)` — address computations `0x30 + 2i` and `0x31 + 2i` at `L12605`/`L12606` — building a `0x14`-byte `Spell` per nonzero id (`R0463`), adding it with `R0464`, and writing **`[actor+0x158] + 0x78 + 4i = spell id`** and **`[actor+0x158] + 0x84 + 4i = probability × 0x147`** (`L12607`, the multiply by 0x147 at `L12608`, `L12609`). That names the three slots `claims/magic.md`'s open list calls "the three alternative orders at `[actor+0x158] + 0x78..0x84`". Two further arms: `+0x4b == 4` (the top tier) sets the five live skill words `+0xa8+2i`, `i = 1..5`, to **30** (`L12610`), and `+0x0e ∈ {0x47, 0x48}` — Dragon and Daemon — ORs `+0x4c \|= 6` and forces a spellbook (`L01773`). Corpus, both roots: **12 of 56 classes carry a nonzero `Spell 1`**, all of them the `.4` tier plus Daemon and Dragon rows | High (the loop, both destinations and the multiplier are named instructions; the class sizes match the `CRuntimeClass` table EXP-0057 published) / High on `0x147` being a `rand()`-threshold scale — *closed by [EXP-0387]: the consumer is `R0009`'s own pointer loop (`L01738`…`L01764`), which calls `R0179` (`AI-RAND-058`'s CRT `rand()`, `0..0x7fff`) once per non-null slot and compares the raw draw directly against the stored `probability × 0x147` dword with no further scale or re-derivation (the 32-bit compare at `L01763` against the dword at offset 0xc of the indexed element); `100 × 0x147 = 32 700 ≈ 0x7fff` was arithmetic that fit, and the read confirms it rather than merely being consistent with it (`AI-341`)*

### UNIT-PROTO-008

**A second consumer of the Units schema exists and it is a prototype-actor cache keyed by `(typeID, face)`.** `R0690` walks the Units collection from index `0x3f` with the entry stride `0x30` (the start index 0x3f loaded at `L12611`, the start offset 0xbd0 = `0x3f × 0x30` at `L12612`, the stride 0x30 added at `L12613`), requires the param array's own length `≥ 0x1e` (a 32-bit compare of the length field at offset 0x10 with 0x1e at `L12614`) and `typeID ∈ [0x40, 0x50]`, allocates a **`0x198`-byte** actor through `R0901`, parks the definition at `+0x3c` and calls `R0180(entry+8)` **directly** — so the prototype is streamed without `R0184`, hence without equipment, spellbook, fold or `XPvalue` re-read. The table is `[L07204 + 4 × (face + 4 × typeID)]`, and `EnumRefs refto:L07204` returns **3 hits / 2 owners / 0 orphan**: this routine's test and store, and `L12615` in `R0590` — the **client drawable** module. Corpus, both roots: the gate admits **53 of 56** parameterised classes and excludes exactly `Catapult` (index 26), `Ballista` (27) and the unparameterised `Human` (typeID `−1`), with **0 `(typeID, face)` collisions**, so the key is injective on the shipped population and the two siege engines have no prototype | High (the gate, the key arithmetic and the stride are named instructions, and the reference enumeration states its instrument) / **Medium** on what the cache is *for* — `R0590` was located, not read

### UNIT-OWNER-009

**actor+0x14 is the owning Player; Player+0x28 is a dword consumed by local control predicates.** The placement owner word reaches manager lookupR0425 atL01836 and the resulting pointer is stored at actor+14 atL06024. Participant factoryR0913 allocates0x70 and calls Player constructorR0201; the matching +28/+38/+58 initializers retain the class identification. The named constructor writes 1, factory writes 0, and scenario producers write1 or 2. **Partially retracted:** these literals and the prior authored corpus do not bound accepted values to 0/1/2, prove that zero identifies human authorship on arbitrary maps, or establish that a loose-map faction stays nonzero after join. Authored transfer storesL02131/L02132 and serializer load preserve a complete dword (ALM-139, SESS-072, SESS-074). Factory reuse writes 0 as well. The earlier25 owner-chain locations remain valid local reads; their preceding-instruction filter is not complete (ALM-140). Retained effects are the whole-dword-zero route-budget eligibility test and the victim-zero experience exclusion; the footprint and other preconditions remain required. ALM-PLAYER-069 retains its prior corpus and colour/ordinal observations, with its separate scalar amendment. No universal runtime writer/alias closure follows from this row. | High for Player identification, named stores and local predicates; Medium for bounded population; native identity/order and full writer/alias coverage Unknown

**Amended.** The universal value-space and loose-map conclusions are narrowed in [`retracted.md`](retracted.md); the local ownership chain is retained, as the table row's status read.

### UNIT-PANEL-010

**The values a unit's information display shows are a 25-store block copied off the prototype actor in one fixed order — and four of them are adjusted on the way out.** `R0590` is a `CUnit` method with **one** caller (`EnumRefs callto:R0590`: 1 hit, 1 owner, 0 orphan — `L03117` in `R0509`, the only site that allocates a `0x1b0` drawable, `REG-UNITS-061`). It dispatches on `this+0x20`: codes `0x20..0x3f` and `< 0x1a` only set visibility bits and return; a code in **`[0x40, 0x49]`** subscripts `[L07204 + 4·(face + 4·code)]` (`L07202`/`L12615`), the **same key arithmetic** `R0690` builds the table with — so `UNIT-PROTO-008`'s key is now carried by two independent sites, with `this+0x20` the typeID and the argument (masked `& 0x7f` at `L12616`) the face. It then copies, in file order: `body, mind, reaction, spirit` → `+0x138/+0x139/+0x13b/+0x13a`; `health, healthMax` → `+0xfc/+0x100`; `mana, manaMax` → `+0x13c/+0x13e`; `toHit` → `+0x146`; `defence` → `+0x144`; `absorption` → `+0x142`; `damage base, spread` → `+0x148/+0x149`; `speed` → `+0x104`; `sight` → `+0x102`; the five `res.Blade…res.Shooting` → `+0x14b…+0x14f`; the five `prot Fire…prot Astral` → `+0x150…+0x154`; plus a derived byte `+0x14a = 2` when the typeID is `0x49` and `0` otherwise, decided on the flags of a comparison of the typeID with 0x49 carried **0x146 bytes** because every instruction between is a data move (`L12617` → `L12618`). Full map with widths and per-store addresses: [EXP-0073](../experiments/EXP-0073-unit-panel/)'s `evidence/panel-fields.csv`. **It reads no `units.reg` field at all** — the class array `L02113` has 20 reading owners (`EnumRefs refto:L02113`) and this is not one — so `REG-UNITS-049`'s `InfoPicture` (`class+0xd8`) and `DescText` (`class+0x10c`) do **not** reach the drawable by this path and a portrait or caption must come from somewhere else. **Not verbatim:** gated on `AfxGetApp()->vt+0x7c()`'s `+0x6bc == 2`, a non-null `[L00285]` and that object's `+0x84 != 2`, the tail either (`+0x84 == 1`) sets `healthMax = ftol(healthMax × 0.66)` or (`+0x84 == 3`, the only other value the save loader admits, `UNIT-GATE-012`) does `toHit += 50`, `defence += 50`, `healthMax = ftol(healthMax × 1.5)`; **both arms then assign current health := healthMax** (`L12619`/`L12620`). *(Amended by [EXP-0075]: this is **not** a display-only rule — the `.alm` spawner performs the same arithmetic on the actor's own `+0x96`/`+0x94`/`+0xa6`/`+0xbe` at spawn, `UNIT-GATE-013`.)* The two constants are read out of the PE through its own section table — `L12621 = 0.66`, `L12622 = 1.5`. A consumer that prints the template's `healthMax`, `toHit` or `defence` verbatim will disagree with the game on two of three modes. **No multi-selection arm**: one `this`, one code, one face, no loop and no container | High for the copy map, the key and the arithmetic (a straight-line block of named `MOV`s behind a 1-hit call enumeration; the two constants read from the image rather than off a listing; the `units.reg` negative is a reference enumeration over the class array, not an absence in a displacement sweep) / ~~**Unknown** what `[L00285]+0x84` selects~~ — *closed by [EXP-0075]*: it is the three-valued pre-create control, value set `{1,2,3}` (`UNIT-GATE-012`, `UNIT-GATE-014`) / **Medium** that this cache is what the display reads, which is bounded by `UNIT-PANEL-011`

**Amended.** The scope of the row is superseded in [`retracted.md`](retracted.md); the table row's status read `amended`. The code range `[0x40, 0x49]` is refuted there (EXP-0589): the copy runs for every code from 0x40 up.

### UNIT-PANEL-011

**What was deliberately not established, and why a displacement sweep cannot close it.** The same cache is filled by **three** routines — `R0590` from the prototype, `R0509` from a network message (`L12623`, `L12624`, `L12625`, `L12626`), and `R0808` in the character-screen module (`L12627`…`L12628`) — and read by `R0595`, which copies the whole run `+0x138 … +0x15c` to another object, by `R1106` (`+0x13e`), and by `R0082` at `L09202`, the byte load from base plus index plus `0x14a` — an **indexed** read, matching `R0808`'s indexed write at `L12628`. That is why `EnumRefs disp:14b` returns **4 hits, 0 orphan** with no reader at all among them: from `+0x14a` on, the block is addressed by computed index, so no displacement sweep can name a consumer of the five resistance or five protection bytes. **Consequence, stated rather than worked around: which cached value appears at which position, and whether the display has a multi-selection mode, cannot be settled without the index's own table and the drawing loop** — the interface layer this round was scoped out of. A consumer reproducing the panel therefore has the *value set* and its *arithmetic* on evidence, and its *layout* on nothing | High as a negative about the instrument (the indexed read and write are named instructions and the `disp:14b` result is quoted with its instrument) / the positive question is **Unknown** by construction

### UNIT-GATE-012

**The state `UNIT-PANEL-010` left Unknown is `[L00285]+0x84`, a dword on the server singleton, and its value set is exactly `{1, 2, 3}` — stated by the image, not inferred from the three compare arms.** The save's load arm assigns it only inside that range (`L08284` rejects a value below 1 and `L08285` a value above 3, both jumping to `L08873`; store at `L08429`), the constructor's default is `2` (`L12629`, a 32-bit store of 2 to `+0x84`, in `R0967`, the ctor of the 0x174-byte object `R1304` allocates and stores into the global two instructions later), and the only expression that computes it is `campaign+0x65c + 1` where `campaign+0x65c` is a three-valued control index. **Five write sites, four owners**: the ctor; `L08423` in `R0098`; `L12630` and `L08425` in `R0099` — all three the same sequence: load the singleton `[L00285]`, load `campaign+0x65c`, increment it and store it to `+0x84` of the singleton, each guarded on the singleton being non-null; and the save's load arm. `campaign+0x65c` itself has **7** accesses image-wide (`EnumRefs disp:65c`: 7 hits, 6 owners, 0 orphan): default `1` in `InitInstance` (`L09313`), `1` again on the new-campaign arm (`L12631`, the constant 1 loaded at `L12632`), `= precreate+0x1d0` when the pre-create screen reports (`L09354`), and the reverse store back into the screen at `L11291`. **Three readers**: the unit-information panel (`L12633`, `UNIT-PANEL-010`), the world `Serialize`'s store arm (`L12634`, so the setting is saved and restored), and the `.alm` spawner (`L12635`/`L12636`, `UNIT-GATE-013`) | High for the location, the value set, the writers and the readers (each a named instruction; the value set is the loader's own range test; the `Serialize`'s `this` is fixed both by EXP-0055 and by its streamed field set being exactly the ctor's) / **Medium** that the reader enumeration is exhaustive — instrument and blind spots in [EXP-0075](../experiments/EXP-0075-state-gate/)'s `evidence/rom-state-gate-excerpt.md` §G: whole-image `disp:84` is 578 hits / 273 owners / 2 orphan, intersected with `refto:L00285` (172 / 93 / 0) and closed one level by `callto:` over all 265 remaining owners, which cannot see a routine handed the pointer at depth 2 or a `memcpy` of the whole object

**Amended.** `SAV-1269` and `SAV-1270` narrow two clauses. Application `+0x65c` is campaign record `+0x114` (Medium; record at application `+0x548`), so it has two more accesses than the `disp:65c` census counts: the record load reads it through a pointer at `L08413` and the record store writes it at `L08409`. The world `Serialize` restores the head value into `+0x84` only until the resume arm (`L08425`) or the city path (`L08423`) of the same LOAD overwrites it with `+0x65c + 1`.

### UNIT-GATE-013

**The panel is not lying: the same arithmetic is applied to the simulation actor, once, at spawn — and only to non-heroes.** `R0151`, the `.alm` placement spawner, runs the identical three-way gate on the actor it has just constructed: nothing when `server+0x84 == 2`; `actor+0x96 = ftol(healthMax × 0.66)` when it is `1`; otherwise `actor+0xa6 += 50` (the 16-bit add of 0x32 at `L12637`), `actor+0xbe += 50` (`L12638`) and `actor+0x96 = ftol(healthMax × 1.5)`; both adjusting arms then assign `actor+0x94 := actor+0x96`. Those are the toHit the resolver reads as `A+0x00`, the defence it compares against and the health it subtracts damage from (`HERO-DAMAGE-022`). Two further guards: the spawner also requires `server+0x0c == 0`, the single-player condition (`SHOP-ENTRY-016`), where the panel's outer guard is `app+0x6bc == 2` instead; and the **humans arm jumps over the whole block** (the jump at `L12639` to `L12640`, past the `0x198` unit allocation at `L02115`), so a hero is never adjusted. **Consequence for an implementation:** the combat resolver never reads this state — a per-hit gate is not needed — but a **spawner** must carry it, or it ships map-placed monsters at the wrong health, to-hit and defence under two of the three settings. Ordering is a call chain, not an assumption: `L12630` writes the state and `L06688`, 47 bytes later, calls `R0512` → `R0128` → `R0151`. The two constants are the same two values as the panel's, at a second constant-pool pair `L12641`/`L12642`; `0.66` and `1.5` each occur **exactly twice as an f64 in the whole 1 977 344-byte file** and `EnumRefs refto:` gives each of the four addresses 1 hit / 1 owner / 0 orphan, so no third site expresses this arithmetic | High (both arms read at instruction level; the constants read out of the PE through its own section table and censused over the whole file rather than swept for in code; the humans/units split fixed by the allocation sizes `0x1e8` and `0x198` and an unconditional `JMP`)

### UNIT-GATE-014

**Where the value is chosen, and the one thing no instrument here can name.** `precreate+0x1d0` is the selected index of a **three-button radio group** on the character pre-create screen (`campaign+0x360`; `R0909`'s only string operand is `"music\chrgen.wav"`). `R1879` dispatches a control id through a byte table at `L12643` into a jump table at `L12644`; three of its arms store 0, 1 and 2 into `+0x1d0`, and that group's clear loop runs over exactly **3** dwords at `[this+0x14c]` (loop bound 0xc at `L12645`) against **4** at `[this+0x138]` for the sibling group that feeds `+0x1cc` (loop bound 0x10 at `L12646`). The draw routine `R1474` pairs the 3-wide array with the image container at `[this+0xd4]`, which `R1672` fills from `graphics\interface\chrgen\PreCreate\Levels\level0*.bmp`, `level1*`, `level2*`, and the 4-wide array with `[this+0xc0]`, filled from `Heroes\{mf,mm,ff,fm}*.bmp`. The shipped archive agrees and could have refuted it: `interface/chrgen/precreate/levels/` holds **9** nodes over exactly **3** base names, `heroes/` **12** over exactly **4**. **What the image cannot say is what the control is called.** The three bitmaps carry no text — 24-bpp DIBs of 60×74, 76×112 and 100×152 showing three chess pieces of increasing rank — so the function is fixed completely (which button, which value, which arithmetic, on which actors) and the caption is not. Naming it needs someone with the game in front of him; the render made for [EXP-0075](../experiments/EXP-0075-state-gate/) exists so that costs one second. *(extended by [EXP-0076]: **the sibling four-wide group is the campaign hero choice**, `precreate+0x1cc` — its four arms' stored values are the element subscripts of `[this+0x138]`, it reaches `campaign+0x494` through a 4-entry table and a `SHL …,0x6`, and bits 6 and 7 there are named by the image's own `-mage` and `-female` command-line literals; `SESS-HERO-013`. The four bitmaps this row cites as `Heroes\{mf,mm,ff,fm}` are stored into slots **0, 3, 1, 2** respectively, not in listing order, and read as gender-then-class they match the two bits 4/4.)* | High for the control's identity and the index mapping (two loop bounds, the draw pairing and a corpus count that would have broken on a fourth level) / ~~**Unknown** for what the control is captioned~~ — *Origin: the owner has since named it, "the difficulty level: pawn, bishop, queen, left to right" ([EXP-0076](../experiments/EXP-0076-session-lifecycle/)'s `evidence/owner-testimony.md`, verbatim). This is testimony, not a reading: it raises no grade and the image still cannot name a caption its bitmaps do not carry*

**Amended.** Status `amended` carried over from the table row; the added testimony is in the body above.

### UNIT-COMBAT-015

**The shipped per-class combat columns of the `Units` collection, published — the values a consumer needs and could previously find only inside an experiment.** `evidence/units-combat-columns.csv` (EXP-0104) carries all **56** parameterised classes × the 20 columns a blow consumes, and `units-combat-slots.csv` the slot → title → actor-field legend: `healthMax` slot 4 → `+0x96`; `physicalMin` / `physicalMax` 11 / 12 → the `attackKind`-routed pair (`+0xb4` = base, `+0xb5` = max − min, a **spread**); `attackKind` 13; `toHit` 14 → `+0xa6`; `defence` 15 → `+0xbe`; `absorbtion` 16 → `+0xc0`; `attackChargeTime` / `attackRelaxTime` 17 / 18 → `+0x134` / `+0x135`; `prot Fire..Astral` 19…23 → `+0xc4`…`+0xcc`; `res.Blade..res.Shooting` 24…28 → `+0xcf`…`+0xd3`; `XPvalue` 37 → `+0x1c`. Ranges over the collection: `healthMax` **10…2000** (43 distinct values), `physicalMin` **1…82**, `physicalMax` **2…164**, `toHit` **0…400**, `defence` **0…310**, `absorbtion` **0…39** (7 classes at 0, two at 39), `attackChargeTime` **2…21**, `attackRelaxTime` **2…50**, `XPvalue` **−1…541 090**. Every one of these columns is present on every row: the only `−1` cells among the twenty are `attackKind` (48/56, the arm-0 default) and `XPvalue` (3/56). Two absences a consumer trips over: **`res.Axe` is 0 on all 56**, so damage kind 2 is resisted by nothing on the shipped population; and `+0xce` — damage-kind index 0, the byte a **bare-handed** attacker indexes — is filled by no column at all and zeroed by the constructor, so an unarmed blow is reduced by no resistance whatever (`UNIT-COMBAT-006` records the mechanism; the values are here) | High — the values are a direct decode under `DAT-GRAM-003`'s grammar, which tiles `data.bin` exactly (88 327 / 88 327, 0 residue) and whose live rivals that row killed at instruction level; the slot → field binding is `UNIT-STREAM-001`'s ordered stores, re-read whole in this round, and is carried independently of the shipped title list by two displacement-bearing instructions (`R0690`'s `0x1d·4` / `0x1e·4`) and by `R0691`'s on-demand slot `0x21`

### UNIT-WIDTH-016

**Every combat column's destination width, and the one store that truncates.** The damage pair is written into **bytes** out of `u32` locals: the byte stores to `+0xb4` at `L12647` and `+0xb5` at `L12648` on arm 0, `L04136` / `L04137` on arm 1, `L12649` / `L12650` on arm 2 (both `NEG`ed first, `L12651` / `L12652`), `L12653` / `L12654` on arm 3 — and the truncation is the byte-wide load of the local at frame offset -0x10 before each store, i.e. by the read, not by a mask. `toHit`, `defence`, `absorbtion`, `healthMax`, the health/mana pairs and the five protections are `u16` stores (`R0662` / `R0663`, both literally a 16-bit store through the object pointer); the cadence pair, the five damage-kind bytes, `tokenSize` and `movementType` are `u8` (`R0281`, a byte store through the object pointer); `XPvalue` is `u32` (`R0872`). Measured against those widths on **both** roots, **nothing shipped truncates**: the widest values are `physicalMin` 82, the derived spread 82, `healthMax` 2000, `toHit` 400, `defence` 310 and `XPvalue` 541 090. The byte store is therefore a limit a consumer must implement rather than a fact about the shipped data — and it is a limit `G2` owes a class for, since raising a class's damage past 255 changes what the engine would read | High (each store is a named instruction carrying its own width, and the maxima are a census of both shipped roots)

### UNIT-ROOT-017

**The `Units` collection is byte-identical between the two shipped roots; the `Humans` collection is not.** The two `data.bin` payloads differ — `96a10beb…` (EN) against `3b65650d…` (RU), both 88 327 B — so the statement has to be made about a **span**, not about the file: walking both under `DAT-GRAM-003` and hashing the byte range each collection occupies, the `Units` span hashes **equal** and the `Humans` span does not. Over the 20 combat columns × 56 classes the differing-cell count is **0**; over the `Humans` streamed slots 0…22 it is not. This is the strong form of `DAT-SCHEMA-007`'s "differing params 0": that figure compared *parsed* values, so a difference in a name, an equipment string, a count, or any byte the walk does not surface would have escaped it — a span hash cannot. **A claim made on one root is not made**; for these columns it is now made on both | High (a hash equality over spans whose bounds are the same grammar's own cursor positions; there is no second reading of "these bytes are equal", and the negative half — `Humans` differing — is the control showing the comparison can fail)

### UNIT-M10-018

**Mission 1's hostile placements resolve to exactly three `Units` classes and one `Humans` row, and what a blow does to each is published.** The map's own type-5 block gives player 1's diplomacy row — `Self → Villagers 0`, `Rogues 1`, `Beasts 1`, `Nocturnal 1`, replayed through `AI-DIPLO-005`'s store — so **21 of the 35** type-6 placements are hostile: **19 through the `Units` arm** and **2 through the `Humans` arm**, exactly the split `MISSION-ARM-006` predicts. They are `Ghost` ×3 (typeID 69, Nocturnal), `Squirrel` ×5 (74, Beasts), `Bee` ×11 (73, Beasts) and `M10_Brigands` ×2 (Rogues, definition id 512 → the `Humans` row whose `serverID` is 512). Numbers: `Ghost` health 50, defence 50, absorption 2, damage `1 + U[0,7]`, all five `res.*` 0; `Squirrel` 20 / 0 / 0, `3 + U[0,3]`; `Bee` 10 / 10 / 0, `3 + U[0,2]` **and `attackKind` 3**, so a `Bee` never misses and ignores armour (`HERO-AUTOHIT-031`); `M10_Brigands` health 15, `Defence` column 4, Body 5, Reaction 20, equipment `Wood Club` + `Leather Boots`, and **no damage column of any kind** (`DAT-HUMANS-009`). The two Brigands are the win chain's gate: `MISSION-M10-009`'s trigger 2 requires group 1 to have zero live units. What the arithmetic says it takes, for a bare-handed hero at the chargen frontier of `HERO-BUY-003` / `HERO-COST-002` (all four stats 25, pool 100, bounds 15…45; `T(25) = 10`, `T(42) = 108`, `T(43) = 124`, so **body 42 is the ceiling** for 100 points): at the default 25 the pair is `ftol(1.1^25 / 20) = 0`, the roll is **0…0**, and `HERO-CLAMP-030`'s clamp makes every blow a no-op **against every class on the map, including the two whose absorption is 0**; at body 42 the roll is 2…4 and the minimum blow counts are `Bee` 3, `Squirrel` 5, `Ghost` 25, with P(hit) 0.512 / 0.562 / 0.313 over the 201 equiprobable values of `U[−100,100]`. So mission 1 is **not** winnable bare-handed at the default stat line, and at the frontier only slowly | High for the hostile set and the numbers (the placements are the map's own records, the hostility its own type-5 row through a store already read at instruction level, the class join `DAT-SCHEMA-007`'s key, the values `UNIT-COMBAT-015`'s census) / **Medium** for the blow counts, which assume bare hands and a hero alone — equipment and mercenaries move every term / **Unknown** whether a real starting party wins: that is this experiment's review prediction, not a measurement

### UNIT-ABSORB-019

**What absorption does across the collection once the clamp is applied — the shape, not an anecdote.** Over the **3 136** ordered (attacker, target) pairs of the 56 parameterised classes, template numbers only and no equipment: **448** pairs have an attacker whose `attackKind` is 3, and absorption does not apply to them at all (`HERO-AUTOHIT-031`); of the remaining **2 688**, the attacker's **whole** roll is absorbed to 0 on **308**, *some* rolls are absorbed to 0 on **626**, and absorption is a plain subtraction on **1 754**. Identical on both roots. So `HERO-CLAMP-030`'s clamp is not a corner case the shipped content happens to avoid: it decides the outcome on **934 of 2 688** template pairings, and on **308** of them a blow is a guaranteed no-op — a fight that never ends. Absorption histogram over the collection: `{0:7 1:6 2:3 3:6 4:5 5:8 7:6 9:1 10:1 12:5 14:1 16:1 18:2 22:1 25:1 39:2}` | High for the counts (a re-execution of `HERO-CLAMP-030`'s own instruction sequence over `UNIT-COMBAT-015`'s censused columns, reproduced identically on both roots) / **Medium** as a statement about play: every pairing moves once a weapon is equipped, since `Weapon::Equip` adds into `+0xf4` / `+0xf5` and the fold carries it into the live pair (`HERO-EQUIP-017`, `UNIT-COMBAT-006`)

### UNIT-HOVER-020

**What the game decides about a unit while the pointer merely rests on it: a capability mask, and its class test is on the exact class NAME.** `R0218` walks the visible objects, stores the hit in `view+0x98c` and its id in `view+0x990` (`L12655`/`L12656`, `0` when nothing is hit at `L12657`/`L12658`/`L12659`) and returns a bitmask that `AI-CURSOR-052` turns into a cursor. Read at instruction level: the object's `GetRuntimeClass` is fetched through MFC vslot 0 (the indirect call at `L12660`) and its name field `[rtc+0]` is `strcmp`-ed by `R2080` against three literals — `L12661` **`CUnit`** sets bit **`0x1`** (`L12662`), `L12663` **`CAirUnit`** sets bit **`0x2`** (`L12664`), and `L12665` **`CStructure`** sets no bit of its own but is the only class that reaches the cell block at `L12666`, where `[L01425][obj+0x20]` decides bit **`0x800`** when its `+0x8c` is non-zero (`L07909`) ~~and bit **`0x20`** otherwise (`L07910`)~~ *-- the `otherwise` is REFUTED by `AI-CURSOR-231` ([EXP-0218](../experiments/EXP-0218-hover-cursor-cascades/)): `L01587 eb 0e JMP L01588` lands the `+0x8c` non-zero case ON the `0x20` store rather than past it, so every hit `CStructure` carries `0x20` and carries `0x800` in addition when `+0x8c` is non-zero. The `+0x8c` zero arm reaches `0x20` through `L01586`-`L12667` unless `[frame-0x80]+0x64` is non-zero, in which case `L07912 JMP L01589` skips the object and sets neither bit*. Bit **`0x4`** is hostility and is set for every class (`L12668`…`L12669`) from `UNIT-VPLAYER-021`'s row. **This is an exact-name comparison, not a derivation test** — a subclass of `CUnit` would score neither bit — where the *click* one step later uses `CObject::IsKindOf`, which is a derivation test (`AI-CLICK-050`); the two are not the same predicate | High for the five bits above (each is a cited `OR` against a cited `strcmp` or `AND`, in one routine, with its literal dumped). ~~**Medium** that these are all the bits: the OR with 0x40 at `L12670` and the OR with 0x4 into the high byte at `L12671` set two more in a second block of the same routine that was **not read**, and both are consumed by `R0219` (`mask & 0x40` at `L12672`, `mask & 0x400` at `L12673`/`L12674`)~~ *-- the open item is closed by `AI-CURSOR-231` ([EXP-0218](../experiments/EXP-0218-hover-cursor-cascades/)), which reads `R0218` whole: the mask local is written at exactly eight addresses, one zero and seven `OR`s, so the five bits above plus `0x40` and `0x400` are the complete set. `0x400` is set when the hovered cell's four corners do not OR to `0xc000` and `0x40` when they do and the cell carries a drawable on the `CMapView+0x98` plane. Reading the first as no corner currently visible is `TERR-FOG-082`'s state mapping, and `AI-CURSOR-231` grades that reading Medium*

**Amended.** The clause that mask bits `0x20` and `0x800` are alternatives is retracted in [`retracted.md`](retracted.md) and replaced by `AI-CURSOR-231`; the rest stands.

### UNIT-VPLAYER-021

**The interface does not read the session's diplomacy matrix — it keeps its own 32-entry row on a view-side player record, and that record is NOT a `Player`.** `view+0x9b4` is one element of the array at `view+0x9a4`, built by `operator new(0x48)` + `R0510(index, colour)` (`L09575`…`L07230`). The constructor writes `[+0x04] = index`, `[+0x08] = colour`, `[+0x0c] = 0`, `[+0x30] = 0`, copies `"NoName"` into a buffer at `+0x10`, and constructs a **`CWordArray` at `+0x34`** — `R1549` zeroes `[+0x00]` vtable `L12675`, `m_pData +0x04`, `m_nSize +0x08`, `m_nMaxSize +0x0c`, `m_nGrowBy +0x10` — then `SetSize(0x20, -1)` through `R1622`, whose element stride is 2 (an address computation of base plus twice the index, and a shift left by one). So the row is **32 `u16` at `[record+0x38]`**, and `UNIT-HOVER-020`'s hostility bit is `word[[record+0x38] + hoveredOwnerIndex*2] & 1`, the owner index being `[actor+0x14]+0x04` — `UNIT-OWNER-009`'s own chain. `R0509` fills it through `CWordArray::SetAtGrow` (`R2081`) with exactly three values: `0xa` for the local player itself (`L12676`), `1` when the other record's `+0x30 & 1` (`L12677`), `0` otherwise (`L12678`) — so bit 0 is hostile and the self entry is deliberately not. ~~**The record is 0x48 bytes against `Player`'s 0x70**~~ — *[EXP-0110]: the `0x48` is right and confirmed twice, but no `0x70` exists anywhere in the image; the record is a **`CPlayer`**, `CRuntimeClass` `L02276`, and the simulation player is a different, unregistered class with vtable `L07944` (`UNIT-CLASS-023`).* Read as that other player, its `+0x38` would be the money field `R0449` increments and the shop debits, and the hover test would dereference an integer. ~~`R0212`'s compare of `actor+0x14` with `view+0x9b4` (`L01780`) nevertheless compares an actor's owner against it, so the two objects are held to be interchangeable at that site and this experiment did not resolve how~~ — *settled by [EXP-0110] (`UNIT-VPLAYER-022`): the object at that site is an interface `CGameObject`, not a simulation actor, so both operands are `CPlayer` and the test means **mine*** | High for the record's construction and for the row's shape, index and fill (allocation size, constructor, `SetSize` stride and all three `SetAtGrow` values are cited instructions), and for the negative — a `0x48` allocation cannot be a `0x70` class. **Medium** for the row's *semantics* being the session matrix's: the values `{0, 1, 0xa}` agree with `AI-DIPLO-005`'s `{0, 1, 2}` on bit 0 only, `0xa` is a value no shipped map's own row carries, and no instruction linking the two was read. ~~**Unknown**: the `L01780` comparison~~ — *closed by [EXP-0110], `UNIT-VPLAYER-022`*

**Amended.** The `0x70` figure, the headline and the Unknown on `L01780` are superseded in [`retracted.md`](retracted.md) and by `UNIT-VPLAYER-022`; the table row's status read `amended`.

**Amended.** `AI-1307` (EXP-0702): "exactly three values ... `0` otherwise" holds for the values; the `0` write at `L12678` is skipped when the announced record is the record held at `[view+0x9b4]` (`cmp` at `L21598`, `je` at `L21599`), and the `1` write has no such guard.

### UNIT-VPLAYER-022

**`L01780` is settled: `view+0x9b4` is a `CPlayer`, the object it is compared against is an interface object whose `+0x14` is also a `CPlayer`, and the comparison means MINE.** `UNIT-VPLAYER-021` left it `Unknown` because `actor+0x14` reads as `UNIT-OWNER-009`'s `Player` while `view+0x9b4` is a `0x48`-byte record. Both readings were right about different objects. The nine-step derivation is in `evidence/vplayer-derivation.md`; its load-bearing steps: `disp:9b4` gives the field exactly **two** stores over 123 hits / 78 owners / 0 orphan, the live one `L00188` storing either an element of `view+0x9a4` or a fresh `operator new(0x48)` plus `R0510`; `EnumRefs imm:L02276` returns **1 hit / 1 owner / 0 orphan** — `R0527`, a whole function that returns the constant `L02276`, which is what `GetRuntimeClass` compiles to — and `L02276 + 0x18` is `L02273`, the vptr `R0510` stores at `L07221`, class record and vtable adjacent as `IMPLEMENT_DYNAMIC` emits them; and `tools/ordergates` reads that record out of the PE on both roots as **`CPlayer`, object size `0x48`, base `CObject`** — the same `0x48` as the allocation, measured a second way. The other side of the comparison comes from the map at `view+0x9b8` and is a `CUnit`/`CAirUnit`/`CStructure`, all `CGameObject` subclasses (`UNIT-CLASS-023`). **So both operands are interface-side, the site is a plain identity test on the owning `CPlayer`, and it is not a visibility test** — visibility is the `CWordArray` row at `CPlayer+0x34`/`+0x38` that `UNIT-VPLAYER-021` already publishes, read from the same object. The same comparison appears three more times: `L12679`, `L12680`, and `L00706` where failing it sets `view+0x144` bit `0x4` and `R0093` then returns a mask of **0** (`AI-PANEL-061`) | High (the writer set is a displacement sweep over the form the field is actually written by; the class record, its size and its base are a PE read on both roots; the `GetRuntimeClass` enumeration is 1 hit with 0 orphan; and the record's fields tile `0x48` exactly — `+0x04` index, `+0x08` colour, `+0x0c` zero, `+0x10..0x2f` a 32-byte name whose last byte is forced to NUL at `L09577`, `+0x30` flags, `+0x34` a `0x14`-byte `CWordArray`). The last alternative ruled out is that the comparison simply never matches: it gates the entire command panel at `L00706`, which a never-true test could not do. **`UNIT-VPLAYER-021`'s `0x70` is retracted** — the figure appears nowhere in the image and no ledger row derives it
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

### UNIT-CLASS-023

**Two disjoint object families share the displacements this repo has been reading, and telling them apart is what `+0x14` needed.** The **interface** family is `CRuntimeClass`-registered: `CGameObject` (size `0x138`, base `CObject`) with subclasses `CUnit` `0x1b0`, `CAirUnit` `0x1b0` (base `CUnit`), `CStructure` `0x138`, `CBackPack` `0x138`, `CProjectile` `0x14c`, `CBridge` `0x140`. Their `GetRuntimeClass` bodies are `R2082` (returning the constant `L00620`) and `R2083` (returning the constant `L06401`), each reached from exactly one `.rdata` slot — `L02468` and `L10637`, the code-region vtable block — and their methods are the `L05122..L05123` range `AGENTS.md` already names. The **simulation** family is not registered at all: its vtables are `L00001` / `L00002` / `L00003` (`TERR-MOVE-054`), stored only by constructors at `R0901`, `R0501`, `L06022`, `L06020`, `L06021`, `R1136` / `R0902`, `L12681`, `R0982` / `L08215`, `R0497` — `imm:` sweeps of 6 / 3 / 2 hits, 0 orphan — and beside them sits the simulation **player**, vtable `L07944`, constructor `R0201`, which writes `+0x20` and `+0x24` as two freshly-allocated collections (`L07328`, `L07329` — `AI-GROUP-009`'s `player+0x24`), `+0x38 = 0` (the money `R0449` increments), `+0x58 = 0x5f` and `+0x68 = 0`, none of which fits in `CPlayer`'s `0x48`. **Consequence, and it is the point:** `+0x14` is an owning player pointer in **both** families and the two players are different classes, so `UNIT-OWNER-009` (`Player+0x28`, the human flag) and `UNIT-VPLAYER-022` (`CPlayer+0x34`, the visibility row) are about different objects and neither touches the other. A displacement is not an identity | High (every class size and base is read from its own `CRuntimeClass` record out of the PE on both roots; each `GetRuntimeClass` is a 1-hit `imm:` sweep resolving to one `.rdata` slot; each vptr store is a cited instruction from an `imm:` sweep with 0 orphan; and the simulation player's field writes are cited instructions that are arithmetically impossible inside `0x48` bytes). The alternative ruled out is the one this experiment started from — a single player class with one layout — which the two constructors' disjoint vptrs and disjoint field sets exclude outright
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

### UNIT-RTTI-024

**The image's whole `CRuntimeClass` table, published: 91 records, each with its class name, object size and base class.** `tools/ordergates` scans every non-`.text` section for records of the shape name-pointer, object size, schema, create-function, base-class, next-class whose name is printable ASCII beginning `C` and whose base is null or another such record, and prints the table on both roots (`evidence/order-gate-tables.txt`, bodies identical). It contains the game's own classes — `CGameObject` `0x138`, `CUnit` `0x1b0`, `CAirUnit` `0x1b0`, `CStructure` `0x138`, `CBridge` `0x140`, `CHorisontalWoodenBridge` and `CVerticalWoodenBridge` `0x140`, `CBackPack` `0x138`, `CProjectile` `0x14c`, `CPlayer` `0x48`, `CMainWindow` `0x6d0`, `CGameBitmap` `0x24` with `CSprite16` / `CSprite256` / `CBmp256` / `CBmp64k` / `CA16`, `CMousePointer` `0xa4`, `CDib` `0x38`, `CGamePalette` `0xc`, `CMultiShopTemplate` `0x98`, `CMultiShopInstance` `0xa0`, `CMultiShopShelf` `0x1c` — beside the MFC library classes the static link pulled in. **Why this is worth a row:** it is the only instrument in the repo that answers *what class is the object at this pointer, and how big is it* without tracing a constructor, and it is what settled `UNIT-VPLAYER-022` and `UNIT-CLASS-023`. The layout reading is self-checking: `CObject` reads size `0x4`, which is exactly a bare vptr, and `CPtrArray` / `CWordArray` / `CByteArray` read `0x14`, a vptr plus four fields | High for each record read — the field layout is confirmed by `CObject` = `0x4` and by `CPlayer`'s `0x48` matching an independent allocation size argument 0x48, and the whole table is a PE read through the image's own section table on both roots. **Medium** that **91 is all of them**: the scan is a shape heuristic, so a record whose name does not begin `C`, or whose base pointer does not resolve, is invisible to it. A class with no `IMPLEMENT_DYNAMIC` has no record at all and is correctly absent — the simulation actor family is exactly that (`UNIT-CLASS-023`), which is why an absence here is evidence of *no RTTI*, never of *no class*
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

### UNIT-APPEAR-030

**A map-placed actor's drawn class IS its `typeID`, and nothing derives it — the two creation paths differ, and this is the arm where the absence is the answer.** The `units.reg` class array `L02113` is subscripted by `drawable+0x20` (`L04221`/`L04222`), and `EnumRefs refto:L02113` returns **99 hits, 20 owners, 0 orphan**, every owner in the client/drawable module or in the loader `R0395` — the simulation module never reads the array, which is `REG-UNITS-061` reached from the other end. `drawable+0x20` is written from the wire class byte at `L02143`, and that byte is `word[actor+0xe]` unchanged (`HERO-APPEAR-040`). `R0590` then splits on it and the two arms that are **not** `[0x20,0x40)` — `>= 0x40` and `< 0x1a` — leave `+0x20` alone (`L03166`, `L03167`, both jumping to `L03170`), and `R0551`'s first test `+0x18c & 1` (`L03171`) returns immediately because no arm set that bit for them. So for a monster or a scenario-placed human the drawn class is the streamed `typeID` and there is no derivation at all. The shipped roster makes this exact rather than approximate: `units.reg`'s 34 classes occupy ids `1..27` and `64..80`, so both surviving arms are total on the shipped population and `[0x20,0x40)` is occupied by no class (`evidence/unit-classes.csv`, EXP-0039). **Consequence for a consumer:** one code path cannot serve both, and a reimplementation that derives a class for every actor is wrong for every unit a map places, while one that stores a class for every actor is wrong for every player character | High for the enumeration (its instrument, hit/owner/orphan counts and the corrected sweep mode are all stated) and for each branch, which is a named instruction; the negative is an exhaustive read of the only two routines that write the field in the drawable module, not an absence in a displacement sweep. **Medium** that no *other* module writes `+0x20` on one of these objects: `+0x20` is a common displacement (697 hits, 366 owners image-wide) and the enumeration was narrowed to the client module by address range, so a writer elsewhere would not have been read

### UNIT-APPEAR-031

**A non-humanoid actor never ships visible equipment at all, so its appearance is entirely its `units.reg` class.** The equipment sender `R0669` calls `actor->vt+0x30()` at `L04260` before either opcode arm and jumps to its epilogue at `L04259` when the result is false. That predicate is the one `ITEM-EQUIP-006` identifies by the engine's own string *"Trying to takeoff armor from non humanoid"*: `R0182`, three instructions returning 0, on the base actor class, and `R0183` returning 1 on both human classes. It also re-tests it inside the `0x76` arm at `L12682` before the slots-3..12 loop. So `UNIT-APPEAR-030`'s finding — that a map-placed actor's drawn class **is** its `typeID` with nothing derived — is complete for every non-humanoid class: the twelve slots stay null on the client because nothing ever fills them, and `R0551` would return at its own gate in any case | High (one named instruction pair, in a routine read end to end, over a predicate an existing claim already identifies by the engine's own diagnostic string)

### UNIT-FIGURE-032

**The figure compositor and the voice selector are NOT hero-only paths — both carry explicit map-placed-actor arms, so `UNIT-APPEAR-030`'s two-paths finding does not extend past the drawn class.** `R0745` is virtual slot `+0x80` of the drawable class and is gated on nothing: it composes and tags every drawable it is dispatched on. `R0577` is stronger evidence still, because two of its four arms exist **only** for a non-hero: the bit-0 test at `L12683` is the composed-figure bit, and when it is clear the routine goes on to load `+0x15c` at `L04326` — visible-equipment slot 0 — choosing the `f_merc` bank when it is occupied and `_peasant` when it is empty (`HERO-FIGURE-061`). Those two arms are unreachable for a player's character, which always carries the bit (`HERO-APPEAR-041` sets bits 0 and 3). So a map-placed humanoid **does** carry visible equipment that the client reads, exactly as `UNIT-APPEAR-031` implies for the humanoid half of the roster, and picking a weapon up changes what it says. What `UNIT-APPEAR-030` establishes remains true and is narrower than it reads: the **drawn class** is derived only for a player's character; the **figure**, the hit map and the voice are computed by shared code for both | High for the two arms and the gate (one routine read end to end, every immediate verified against raw bytes on both roots) / ~~**Unknown** which bank a given map-placed actor actually gets — `+0x18c` bits 1 and 2 are written only on the `[0x20,0x40)` path, and what leaves them at for a map-placed actor was not traced~~ — *the second clause is wrong and is [retracted](retracted.md): `R0590`'s `typeID < 0x1a` arm writes both bits (`L07797`, `L07800`) and sets bit 4 besides, so a map-placed humanoid carries the composed-figure bit through bit 4 rather than bit 0 (`UNIT-PICT-035`). Which bank it gets is still open, and now for the right reason: `R0577` tests bit 0, which that arm does not set*

**Amended.** The Unknown clause is narrowed in [`retracted.md`](retracted.md); the table row's status read `amended`.

### UNIT-GATE-033

**`UNIT-GATE-013`'s exempt set is not the hero — it is the whole `Humans` collection, 1422 of the EN root's 8094 shipped placements, and a human is exempt twice over.** The split is not the allocation size but the 32-bit compare of the placement record's own class key (offset 0x8) with 0x1a at `L03198` and the signed greater-or-equal jump to `L02115` at `L12684`: `>= 0x1a` reaches the 0x198-byte allocation and the `Units` constructor and falls into the three-way difficulty block, everything below reaches the 0x1e8-byte allocation and `R0497`. Below the line the routine nests **three** sub-arms — NPC (`rec+0x48 & 1`, ending in the jump to `L12639` at `L12685`), typeID (`rec+0x10` zero or `0xcdcdcdcd`, ending in the jump to `L12639` at `L12686`) and definition-id (fall-through) — and every one of them allocates `0x1e8`, calls `R0497` and lands on the jump at `L12639` to `L12640`, past `L06165`…`L06166` entire. So a brigand, a guard, a mercenary and a peasant are as exempt as the player's character. Corpus, all type-6 records of every map: EN 38 maps / 8094 records → **6672** units, **1422** humans, which is `MISSION-ARM-006`'s independently taken 1405 + 15 + 2 arm census to the record; RU 34 / 3991 → 3366 / 625, the gap being the four standalone maps that root does not ship. **And the `JMP` is not the only reason.** After the block, at `L04446`, the spawner calls `vt+0x50` a **second** time on both arms; on a human that is `R0280`, which overwrites `actor+0x96` unconditionally (`L04429`), `actor+0xa6` at `L04176` and `actor+0xbe` at `L12687` — the three quantities the block adjusts. Remove the `JMP` and the adjustment would still be erased. On the units arm the second call reaches `R0836`, whose 26 instructions touch `+0xa0` alone (`UNIT-DERIVE-003`), so there the scaling survives | High (the split is a `CMP`/`JGE` on a named field with an immediate operand; all three sub-arms are followed to one unconditional `JMP`; the record count reproduces an arm census taken by a different probe for a different question)

### UNIT-PLACE-034

**The placement record carries a per-actor stat block that the spawner applies *after* the constructor has finished, and then re-derives — so `ALM-UNIT-040`'s unnamed bytes are stat overrides.** Common to both arms, `R0151` at `L12688`…`L12689`: `if (rec+0x28 != 0) actor+0x84 = it` (Body, `L12690`), `rec+0x2b → actor+0x86` (Reaction, `L12691`), `rec+0x29 → actor+0x88` (Mind, `L12692`), `rec+0x2a → actor+0x8a` (Spirit, `L12693`) — each an unsigned byte guarded by a plain zero test, so **0 means absent**; then the virtual call through slot offset 0x50 at `L04446`, the derivation again, which on the humans arm recomputes the health maximum from the overridden Body; then `if ((s16)rec+0x20 != -1) actor+0x94 = it` (current health, `L12694`) and `if ((s16)rec+0x24 != -1) actor+0x9a = it` (current mana, `L12695`), whose `-1` guards make those the last word on the two live values; then `rec+0x2d → actor+0xbe` and `rec+0x2e → actor+0xc0` as bytes. The four stat bytes are runtime-record `+0x28`…`+0x2b`, which `R0478` case 6 fills from **nine consecutive single-byte file reads** landing at `rec+0x28`…`+0x30` (`L12696`…`L12697`, each `PUSH 1`), i.e. the nine-byte run at file `+0x2c` that `ALM-UNIT-040` publishes with its roles unnamed; `rec+0x20`/`+0x24` are the identity-mapped `u16` reads at `L12698`/`L12699`. **The shipped corpus barely uses it**: a nonzero Body override appears on **1** humans-arm record (`scn:141.alm`, value 15) and 2 units-arm records, and `rec+0x20` is set on 16 humans-arm records — the same counts on both roots, because every one of them is inside `scenario.res`, which the two roots ship alike. So the mechanism is authored-but-idle, and a consumer that omits it is right about 8091 of the EN root's placements and wrong about three | High (every destination and every guard is one of the spawner's own instructions, and the corpus counts are over every map of both roots) / Medium (the file-offset attribution — it rests on `R0478`'s sequential read order rather than on a shipped record that exercises each byte, and only one record exercises any of them)

**Amended.** `UNIT-323`: the `+0x2d` and `+0x2e` stores write the zero-extended byte as a 16-bit word (`L22477`, `L12689`), not a byte.

## Placement, regeneration and binding

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-PICT-035 | Whether an actor shows a composed doll or a flat portrait is one test — `drawable+0x18c & 0x11` — and the shipped human roster is on the DOLL side, through a bit `HERO-APPEAR-041` does not name. | High | ● active | [EXP-0138](../experiments/EXP-0138-actor-pictures/) |
| UNIT-PICT-036 | The flat portrait is `graphics\infowindow\<InfoPicture>.bmp`, and the game's two consumers of it disagree about the tier. | High / Medium | ● active | [EXP-0138](../experiments/EXP-0138-actor-pictures/) |
| UNIT-PICT-037 | A structure's portrait is the same leaf shape off a different array and a different field. | High / Medium | ● active | [EXP-0138](../experiments/EXP-0138-actor-pictures/) |
| UNIT-PICT-038 | (G2) What this decode limits, and what lifting each limit costs. | High / Medium | ● active | [EXP-0138](../experiments/EXP-0138-actor-pictures/) |

### UNIT-PICT-035

**Whether an actor shows a composed doll or a flat portrait is one test — `drawable+0x18c & 0x11` — and the shipped human roster is on the DOLL side, through a bit `HERO-APPEAR-041` does not name.** `R0590` splits on `this+0x20` three ways. `[0x20,0x40)` is `HERO-APPEAR-041`'s hero arm and sets bit **0** (OR with 0x9). **`typeID < 0x1a` is a second arm and sets bit 4**: `L03207` loads `+0x18c`, `L12700` keeps only bit 7 of it, and `L07801` ORs in 0x18 — bits 3 and 4 unconditionally — then the bit-7 test of the face byte at `L07796` with the OR of 0x4 at `L07797` puts the **face byte's bit 7** on bit 2, the mask 0x7f at `L12616` keeps the rest as `+0x24`, and the comparisons with 0x17 (`L07798`) and 0x18 (`L07799`) with the OR of 0x2 at `L07800` put **typeID in [0x17,0x18]** on bit 1. For `typeID >= 0x1a` the field is never written (the signed compare with 0x40 at `L03486`, branching below to `L12701`) and stays at the constructor's `0` (`R0664`, vtable slot `+0x54`, the 32-bit store of 0 to `+0x18c` at `L03487`). Both picture builders then test the same mask: the byte test of `+0x18c` against 0x11 at `L10186` (skipping on zero) and the masking with 0x11 and nonzero test at `L12702`. Set → compose; clear → load a flat BMP named by the class. The shipped roster is `1..27` and `64..80` (`UNIT-APPEAR-030`), so the partition is **total and exact: ids 1..24 compose, ids 26, 27 and 64..80 load a file**, and every id below `0x1a` is a human or a mage by its own `DescText`, 18 of 18. Consequence: the thirteen human classes' `InfoPicture` strings are **dead data** — twelve distinct names, none of which is a shipped node on either root — and two more (`Bee` on ids 1/2, `Mage` on ids 23/24) name another class's picture, which is what dead data looks like and not what a shipping omission looks like | High (every branch, mask and immediate is a named instruction, re-read out of the raw file through the PE section table — `L07801 0c18`, `L07797 0c04`, `L07798 83fa17`, `L07799 83fa18`, `L07800 0c02` — and the two arms are mutually exclusive by their own range tests; the dead-data half is an exact set comparison over both roots, not a sample)

### UNIT-PICT-036

**The flat portrait is `graphics\infowindow\<InfoPicture>.bmp`, and the game's two consumers of it disagree about the tier.** Both read `[L02113 + 4*typeID]` — the `units.reg` class array (`REG-KEY-044`) — and take `class+0xd8`, `REG-UNITS-049`'s `InfoPicture`. **The info panel `R0892`** (sole caller `R1804`, itself a vtable entry at `L11815`; `EnumRefs callto:R0892` = 3 hits / 1 owner / 0 orphan) formats `L09776` `"graphics\infowindow\%s.bmp"` with **three** arguments (`L12703` push, the 0xc-byte stack cleanup at `L12704`) — no tier reaches the leaf — and caches the last name at `panel+0x60`, comparing before rebuilding. **The dialogue panel `R0740`** (sole caller `R0711`, the routine `DLG-FACE-008` names; 1 hit / 1 owner / 0 orphan) formats `L09777` `"graphics\infowindow\%s%d"` with the class string **and `actor+0x24`**, the face/tier byte (`PAL-FACE-005`), then `L12705` (a 32-bit compare of `actor+0x24` with 1, skipping when unequal) — **when the tier is 1 the trailing digit is overwritten with NUL** (the `strlen` call at `L12706` and the byte store of 0 at `L12707`, whose address carries the displacement `0xfffffecb`) — and finally `strcat(".bmp")` (the literal `L12708` pushed at `L12709`). So the shipped naming `<name>`, `<name>2`, `<name>3`, `<name>4` with no `<name>1` is the truncation's own signature, and a tier-4 monster's dialogue portrait and its info-panel portrait are **different files** on every class that has four | High for both formatters and the truncation (named instructions with their immediates; the push sites were enumerated by a raw byte scan through the section table, which cannot be blinded by orphan code) / **Medium** that these are the only two consumers: a third builder assembling the same name from separate literals would not have been seen

### UNIT-PICT-037

**A structure's portrait is the same leaf shape off a different array and a different field.** `R0389` — reached only through the vtable slot at `L12710` — takes `actor+0x20` (`L12711`), subscripts `[L01425 + 4*typeID]`, the `structures.reg` class array (`REG-KEY-044`), reads **`class+0x54`** (offset 0x54 added at `L12712`), compares it against a cache at `panel+0x7c` and, when it differs, formats the same `L09776` `"graphics\infowindow\%s.bmp"` (`L12713`, and again at `L12714` on the routine's second entry). `class+0x54` is `Picture`: the structures loader `R1400` reads that key into exactly that offset for exactly `0x10` bytes — `L07517` takes the address of offset 0x54, `L07518` pushes 0x10, and `L12715` pushes the key string `L12716` `"Picture"`. **No tier reaches a structure's leaf either**, and a structure has no `Palette` tier axis to supply one | High (the array, the displacement, the key literal and the field width are each a named instruction in a loader read at the key; the leaf formatter is shared with `UNIT-PICT-036` and located by the same raw scan) / **Medium** on which window `R0389` paints — it is identified by its vtable slot and its array, not by a caller chain

### UNIT-PICT-038

**(G2) What this decode limits, and what lifting each limit costs.** (1) **Picture name ≤ 15 characters + NUL** — both fields are fixed inline arrays read as `0x10` bytes: `units.reg InfoPicture` at `class+0xd8` (`REG-UNITS-049`) and `structures.reg Picture` at `class+0x54` (the length 0x10 pushed at `L07518`). An **engine** limit; the longest shipped live name is `Catapult1` at 9. Widening it changes no shipped file's bytes. (2) **Tier digit: no limit in the formatter, four in the data.** `"%s%d"` admits any non-negative integer and the truncation tests only `== 1`, so the *name* is unbounded; the bound is `PAL-LIMIT-009`'s four-wide palette arrays and the shipped file set, and the two agree — `units.reg Palette` equals the number of shipped picture files on **16 of 16** classes the portrait arm can reach (`Palette 4` → four files on thirteen classes, `Palette 1` → one file on `Catapult1`, `Catap2`, `daemon`). Adding a fifth tier adds a `graphics.res` node, then modifies `units.reg`; it changes no existing file's bytes, but it also needs `PAL-LIMIT-009`'s struct widening, so the limit is **engine** and the corpus merely tracks it. (3) **Portrait geometry is compiled in**: the pushed pair 0xf0 and 0xa0 — 240 x 160 — at **twelve** sites (`L12717 L12718 L12719 L12720 L12721 L12722 L12723 L12724 L12725 L12726 L12727 L12728`), and all 86 shipped nodes are exactly 160x240 (`SPR256-PICT-043`). An **engine** limit at twelve places; a differently-sized portrait needs the image edited and every node replaced. (4) **Doll face index ≤ 127** on the human arm (the mask 0x7f at `L12616`) against 31/13/10/5 sheets shipped per figure (`SPR256-EQUIP-042`): the engine limit is 96 values wider than the corpus, and adding a face is a new `graphics.res` node and nothing else. (5) **Four figures, hard**: the jump table at `L04301` has seven entries over `flags & 6`, so a fifth figure directory needs a new table and a third flag bit | High (every limit is a named instruction, an immediate or an exact archive count; the `Palette == files` identity is carried at Medium where it is used as evidence rather than as a measurement)

## Open

Each narrow, each with what would settle it named.

1. ~~**`actor+0x14`**~~ — *closed by this experiment's addendum* (`UNIT-OWNER-009`): the owning
   `Player`, stored by the ALM spawner at `L06024` from the manager `[L00380]`. What is left
   of it is narrower: `Player+0x5c`, the second owner flag `R0870` gates experience on
   (`L12729`), and whether anything changes `Player+0x28` after setup.
2. **`R0146`** writes `actor+0xa5 = 5` **and** `actor+0x12c = 5` (`L00261`/`L00278`)
   when `actor+0x0e == 0x18` — the only instruction in the image that moves reach outside the
   equip pair. No shipped Units `typeID` is `0x18`, so which actor reaches it is Unknown.
3. **`R0665`'s parse** — the tier and material words of `UNIT-EQUIP-005`'s name grammar
   are a corpus fit; reading that routine would raise the row and say what `{castSpell=…}`
   becomes (`MAGIC-ITEM-007` has the consuming half already).
4. **The other six constructor call sites.** `EnumRefs callto:R0501` is 8 hits / 8 owners /
   0 orphan; only `R0151` (the ALM spawner) and `R0690` were read, so whether any
   path creates a unit **without** `R0184` — and therefore without the fold — is open.
5. **`R0305`**, the second reader of `+0xa0`, and `R0003`, a reader of `+0x98`.
6. ~~**`[L00285]+0x84`**~~ — *closed by EXP-0075* (`UNIT-GATE-012`…`014`). What is left of it
   is narrower and is not about this field: what the pre-create screen **captions** the three-button
   `Levels` group, which no reading of the image can reach — the bitmaps carry no text — and what the
   sibling 4-way `+0x1cc` feeds beyond `campaign+0x494 = [L09356 + 4·(+0x1cc)] << 6`.
7. **The display's layout** — `UNIT-PANEL-011` records why a displacement sweep cannot reach it and
   what would: `R0082`'s index table and its drawing loop, i.e. the interface layer.

## Later unit claims

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-NAME-039 | A non-hero actor *is* named on screen, and the name is a line of `main\text\unitname.txt` subscripted by the drawable's typeID — `units.reg`'s `DescText` is a second, entirely dead naming system. | High | ● active | [EXP-0143](../experiments/EXP-0143-actor-names/) |
| UNIT-NAMETAB-041 | `text/unitname.txt` is the class-name table, it is keyed by `ID` and not by section, it is fully localised, and it is 81 lines because the class array is 81 slots. | High / Medium | ● active | [EXP-0143](../experiments/EXP-0143-actor-names/) |
| UNIT-INSTNAME-040 | A name is an instance property, and two goblins on one map are not distinguishable by one — but the mechanism that would distinguish them exists and is authored, not computed. | Medium | ● active | [EXP-0143](../experiments/EXP-0143-actor-names/) |
| UNIT-SPRITE-042 | `drawable+0x194` and `+0x198` are two sheets drawn in sequence, not alternatives, and `drawable+0x18c` bit 0 chooses between that pair and a sprite from the global table `[L07265]`. | High / Unknown | ● active | [EXP-0181](../experiments/EXP-0181-owner-colour-rule/) |
| UNIT-VISBIT-044 | (rom.exe) Bit 3 of the `CWordArray` row at `CPlayer+0x34` marks the client's own player, and it is set on exactly one entry. | Medium | ● active (amended, partially retracted) | [EXP-0182](../experiments/EXP-0182-effect-at-actor/) |
| UNIT-PLACESKILL-086 | The placement record carries six skill bytes and the spawner applies five — the `Skill.General` byte is read from the file and never applied. | High / Medium | ● active | [EXP-0296](../experiments/EXP-0296-unit-placement-tail/) |
| UNIT-PLACERESIST-087 | The placement record's five-byte run at file `+0x3b` overrides the five elemental resistances, and it is applied after the spawner's re-derivation. | High / Medium | ● active | [EXP-0296](../experiments/EXP-0296-unit-placement-tail/) |
| UNIT-PLACEIDLE-088 | Two of the placement record's tail consumers are never exercised by any shipped map, and on 11 758 of 12 085 placements the whole tail changes nothing. | Medium | ● active | [EXP-0296](../experiments/EXP-0296-unit-placement-tail/) |
| UNIT-PLACEGEAR-098 | The ordinary Human placement mask reaches a constructor gate on definition equipment. | High / Unknown | ✔ promoted | [EXP-0347](../experiments/EXP-0347-unit-placement-flags/), byte-free instruction/decoder tables, call frontiers and synthetic vectors |
| UNIT-PLACEFRONTIER-099 | Spawner-return overrides are not an unconditional initialization or first-tick contract. | High / Medium / Unknown | ✔ promoted | [EXP-0347](../experiments/EXP-0347-unit-placement-flags/), byte-free instruction/decoder tables, call frontiers and synthetic vectors |
| UNIT-REGEN-130 | The pass `R0860` does not visit an actor that script instant 16 took off the map: it walks the on-map list the actor is unlinked from, and `R0654` holds no off-map test; the restore routine re-adds it. Other callers of a… | High / Medium / Unknown | ● active | [EXP-0438](../experiments/EXP-0438-resolver-regen-card/) |
| UNIT-BIND-131 | A script unit number below 10001 binds to a runtime actor through a map built on the stack of the script binder, keyed by `actor+0x08` (the placement record's unit number) and filled from three actor lists, one of them each player's own… | High / Medium | ● active | [EXP-0438](../experiments/EXP-0438-resolver-regen-card/) |

### UNIT-NAME-039

**A non-hero actor *is* named on screen, and the name is a line of `main\text\unitname.txt` subscripted by the drawable's typeID — `units.reg`'s `DescText` is a second, entirely dead naming system.** The information display `R0877` does, at `L12730`…`L11125`, the call of `R0668` with `drawable+0x20` as the argument and the table object `L11124` as the receiver, and hands the returned pointer straight into the same draw tail as the panel's other strings. That argument is `drawable+0x20`, the field `R0590` dispatches on and the subscript into the `units.reg` class array (`UNIT-PANEL-010`, `HERO-APPEAR-041`); `L11124` is the string-table object `R0326` loads `main\text\unitname.txt` into, the seventh of sixteen (`TEXT-STRTAB-023`); and `R0668(table, i)` returns that table's own line *i*. `EnumRefs imm:L11124` and `refto:L11124` each return **5 hits / 5 owners**, and outside the loader, a two-instruction getter and its destructor registration there is exactly **one** consumer — this one. `DescText` is the other system and it is dead: `disp:10c` (71 hits / 45 owners) puts its only class-loader hit on `L12731`, the address computation of offset 0x10c, the loader's own **write**, and `imm:10c` — the add-immediate form with 0x10c, which a displacement sweep cannot see — returns no hit belonging to any of the 20 owners of the class array the global at `L02113`. The two systems also **disagree in content**, which separates them without any sweep at all: ID 72 is `Death Star` in `DescText` and `Daemon` in `unitname`, ID 69 `Ghost` against `Spirit`, ID 64 `Goblin` against `Goblin Pikeman` (`evidence/unitname-roots.txt`) | **High.** The subscript, the table object and the accessor are three cited instructions in one window read as disassembly, not decompilation; the consumer count names its instrument; and the negative on `DescText` rests on two sweeps whose blind spots are complementary by construction *plus* a content disagreement the corpus supplies independently. What is **not** established: whether a *hero*'s panel takes this arm — `HERO-APPEAR-041` forces `drawable+0x20` to a `units.reg` id for a player's character, so the same read would yield a class label there, and no hero arm of `R0877` was traced

### UNIT-NAMETAB-041

**`text/unitname.txt` is the class-name table, it is keyed by `ID` and not by section, it is fully localised, and it is 81 lines because the class array is 81 slots.** Measured on both roots (`evidence/unitname-roots.txt`): the file has **81** lines and `units.reg`'s maximum `ID` is **80**, so `maxID + 1 = 81` is the same number arrived at twice — the array `REG-KEY-044` sizes at 81 slots for 34 classes and this table share one index space. **39** lines are non-empty and **42** are empty; **33 of the 34** classes have a non-empty line and **all 33 differ between the roots**, while all 42 empty lines are identical — so *every* line that carries a name is translated and nothing else is. The one class with an empty line is ID 2, `Unit33` `Unarmed Fighter with Shield`, which is also the single anomaly `REG-ROSTER-052` found in the sprite pairing. **Six** non-empty lines — 17, 18, 20, 67, 77, 78 — belong to no shipped class at all, so the table is authored ahead of the roster and a consumer must not infer that a class exists from a name being present. For G2: a class's displayed name is a **line of a text file**, changeable without touching code or `units.reg`, and its limit is the loader's rather than a field width (`TEXT-STRTAB-023`) | **High** for the corpus — both roots, the complete file, a complete registry walk, and the pairing done on the `ID` read out of each section rather than on section order — and for the 81/81 coincidence, which is two independently derived numbers meeting / **Medium** that the six unclaimed lines are authored ahead rather than left over: nothing dates them, and a class deleted from the registry would look exactly the same

### UNIT-INSTNAME-040

**A name is an instance property, and two goblins on one map are not distinguishable by one — but the mechanism that would distinguish them exists and is authored, not computed.** The field is `actor+0x80` and it belongs to the actor, not to the `units.reg` class or the `Data.bin` row (`HERO-NAME-079`). Two authoring paths reach a placed actor. The `.alm` spawner `R0151` assigns it at `L04513` from a local `CString` built earlier in the spawn, immediately after the call to `R0497` at `L02316` — the `Humans` arm's constructor — so the assignment is on the **humans** sub-arm, the same arm `UNIT-GATE-033` found jumping past the difficulty block. And `R0907` is a keyed-block parser whose key literals are `Name` (`L04515`), `Bag.`, `Armor`, `Weapon`, `Shield` and `Item`, under a section named `Humans.Hero` (`L12732`); on `Name` it assigns `arg0+0x80` directly (`L04514`), and it has one caller, `R0065`. **The section name `Humans.Hero` occurs in no file of either root**, so that parser is not reachable from shipped content either. A consumer therefore needs the field — it is written on the spawn path — but no shipped map can be shown to set it to anything a player would see, and the `Units` arm of the spawner does not write it at all | **Medium.** The two writers and the `Name` key are cited instructions and image literals, and the corpus absence of `Humans.Hero` is a whole-file byte scan of both roots. What is *not* established is where `R0151`'s `[frame-0x40]` `CString` comes from — whether the `.alm` placement record carries a name or the spawner composes one — because the routine was read only around the assignment, and that is exactly the question "can a map name a monster" turns on

### UNIT-SPRITE-042

**`drawable+0x194` and `+0x198` are two sheets drawn in sequence, not alternatives, and `drawable+0x18c` bit 0 chooses between that pair and a sprite from the global table `[L07265]`.** In `R0552`, the bit-0 test of the byte at `drawable+0x18c` at `L07262`, with the zero case jumping to `L07263` (`L07264`), splits the draw. On the set side the `+0x194` block ends at the jump to `L12733` at `L12734`, which is the head of the `+0x198` block (`L12735` loads `+0x198`, blit at `L07246`), so the second slot is drawn after the first rather than instead of it. On the clear side the routine indexes `[L07265]` by a value scaled `SHL 2` (`L12736`, `L12737`) and blits that, twice (`L07247`, `L07248`). `R0551` fills the pair: it releases both slots if set (`L12738`, `L12739`), branches on `+0x18c` bit 1 at `L12740`/`L04239`, and stores two separately built objects at `L04237` (`+0x194`) and `L04238` (`+0x198`). It has 10 call sites over 5 owners, 6 of them in `R0509`. `UNIT-PICT-035` puts a map-placed humanoid (`typeID < 0x1a`) on the arm that clears bit 0, so a map-placed humanoid is drawn on the `[L07265]` side | High (the fall-through target is pinned by its own branch displacement in the same listing; every cited store, read and call is re-read from raw image bytes on three roots with 0 mismatches; the `R0551` call-site count is a `callto:` enumeration with 0 orphan hits) / **Unknown** (what `[L07265]` holds and what indexes it — the index is computed before the branch, at an address this round did not read)

### UNIT-VISBIT-044

**(rom.exe) Bit 3 of the `CWordArray` row at `CPlayer+0x34` marks the client's own player, and it is set on exactly one entry.** `UNIT-VPLAYER-021` publishes the row: 32 `u16` at `[CPlayer + 0x38]`, indexed by another player's `CPlayer+0x04`, filled through `CWordArray::SetAtGrow` (`R2081`). `EnumRefs callto:R2081` returns 19 hits over 12 owners, of which four have `this = [session + 0x9b4] + 0x34`, all in `R0509`: `L12741` writes `0` at index 0; `L12676` writes `0xa` at `[[session + 0x9b4] + 0x4]`, the local record's own index, stored eleven instructions earlier at `L00188`; `L12677` writes `1` at the index of a record whose `+0x30` bit 0 is set; `L12678` writes `0` at any other record's index. `0xa` is the only value containing bit 3, and it is written at one index, so the bit identifies the local player's own entry. Twelve sites in the image test a bit of this row: eleven test `0x8` (`L12742`, `L10541`, `L12743`, `L05741`, `L05827`, `L05828`, `L05829`, `L05830`, `L12744`, `L12745`, `L12746`, `L12747`) and one tests `0x1` (`L12748`), which is `UNIT-VPLAYER-021`'s hostility bit. `R1504` corroborates the reading independently: `L12743` runs the identical test and, when set, writes `drawable+0x78 = 0` and returns, skipping the fog-of-war walk over `[[drawable+0xe0]+0x80]+0xc` that otherwise sets that field to 0, 1 or 2 -- a bypass that is correct only for the viewing client's own units. | **High** for the meaning of bit 3: the evidence discriminates rather than agrees, since the row's write population is three values at known indices and bit 3 occurs in one of them, and a second consumer uses the same test for an unrelated bypass whose correctness depends on the same meaning. **Medium** for the completeness of the writer set: `callto:R2081` covers one container entry point, and `SetAt`, `operator[]`, `Add` and a `CArchive` restore lie outside it, the last being invisible to any store-form search. The reader set was enumerated with an `EnumRefs re:` sweep for `[reg + reg*0x2]` operands, 675 hits over 253 owners, filtered to hits whose preceding instruction loads `+0x38`; a read that loads the data pointer more than one instruction earlier would be missed

**Amended.** `AI-1307` (EXP-0702): `L12678` writes `0` at every other record's index except the record held at `[view+0x9b4]`; a `cmp` at `L21598` and a `je` at `L21599` skip that write. The `0` write for the other records stands.

**Amended.** Partially retracted by EXP-0761 (`UNIT-673`). "Exactly one entry" and "marks the client's own player" hold for the client's own fill only. The server's message 0xb9 also sets bit 3 for each player who holds the recipient as an ally. The stores and the test sites stand.

### UNIT-PLACESKILL-086

**The placement record carries six skill bytes and the spawner applies five — the `Skill.General` byte is read from the file and never applied.** `R0151` `L12749`…`L12750`: the index `[frame-0x24]` is initialised to **1** (`L12749`), the loop runs while `≤ 5` (`L12751 CMP …,0x5` / `JG L12752`), each byte `rec+0x31 + i` is read behind a `TEST`/`JZ` zero guard (`L12753`, `L12754`) and stored into `actor+0xa8 + 2i` (the 16-bit indexed store at `L12755`). `actor+0xa8` is slot 0 of the six-word skill vector and is `Skill.General` (`HERO-GENERAL-086`), so an initialiser of 1 leaves General untouched — the same shape as all twelve base loops that row enumerates. The six bytes are file `+0x35`…`+0x3a` → `rec+0x31`…`+0x36` (`ALM-TAILMAP-079`), so file `+0x36`…`+0x3a` override the five non-General skills and file `+0x35` is stored at `rec+0x31` and read by nothing: `disp:31` returns 3 hits image-wide and its only two holder hits are this loop's own indexed reads. The block runs after the virtual call through slot offset 0x50 at `L04446`, the spawner's re-derivation, so within `R0151` nothing recomputes it. Corpus, both preserved roots: file `+0x35` is nonzero on 3 records per root (`scn:140` ×1, `scn:41` ×2) — the shipped campaign authors the byte the engine ignores — and `+0x36`…`+0x39` on 4 each, `+0x3a` on 119, the extra 115 being `scn:110` ×28 and `scn:120` ×87, all value 3 | **High** for the bound and the skipped slot: the initialiser and the compare are raw-byte assertions, and the live alternative — all six slots applied — is excluded by `L12749` and by `disp:31`'s only two holder hits being this loop's own reads / Medium for the corpus counts and for "nothing recomputes it", which is scoped to `R0151` and not to the rest of the load path

### UNIT-PLACERESIST-087

**The placement record's five-byte run at file `+0x3b` overrides the five elemental resistances, and it is applied after the spawner's re-derivation.** `R0151` `L12756`…`L12757`: the index `[frame-0x24]` is initialised to **0** (`L12756`), the loop runs while `< 5` (`L12758 CMP …,0x5` / `JGE L12749`), each byte `rec+0x37 + i` is read behind a `TEST`/`JZ` zero guard (`L12759`, `L12760`) and stored into `actor+0xc4 + 2i` (the 16-bit indexed store at `L12761`) — the five `u16` at `+0xc4`…`+0xcc` that `HERO-RESIST-012` and the `Units` slot map both name as `prot Fire..Astral`. All five bytes of the run are read; file `+0x3b`…`+0x3f` → `rec+0x37`…`+0x3b` (`ALM-TAILMAP-079`). The loop follows the virtual call through slot offset 0x50 at `L04446`, so within the spawner nothing re-derives the five words afterwards, and both of `HERO-RESIST-012`'s writers — the `spirit / 2` fill and the `+70` clamp — have already run during construction. Corpus, per-byte nonzero counts: 7, 6, 8, 26, 4 on EN and 4, 3, 4, 3, 3 on RU, values `{90, 95, 100}`; the EN-only `root:Cross.ALM` supplies 23 of the 26 in the fourth slot (`actor+0xca`) and `scn:140` ×2 with `scn:151` ×1 supply the other three; `scn:81` authors one record in the first and third slots only, and authors none in the fourth | **High** for the destinations and the bound — one loop body, five stores, and the initialiser and compare are raw-byte assertions that exclude a four- or six-slot reading / Medium for the ordering claim beyond `R0151`, which was not enumerated, and for the corpus counts

### UNIT-PLACEIDLE-088

**Two of the placement record's tail consumers are never exercised by any shipped map, and on 11 758 of 12 085 placements the whole tail changes nothing.** Population: 38 EN maps / 8094 records and 34 RU / 3991, every map reached by the `M7R\0` signature in the root directory and in `scenario.res`, all at `formatVersion 990`; `ru root:Horror.alm` declares 1815 records, ships a zero-byte type-6 section (`ALM-CORP-060`) and is excluded. The two idle consumers are `actor+0x9a` (current mana), whose source `+0x24` is `0xFFFF` on **12 085/12 085**, and `actor+0xbe`, whose source `+0x31` is `0` on **12 085/12 085**: no shipped record passes either store's guard. Every other consumer fires somewhere and all of them rarely — the four stat bytes on 3 records each (`scn:140` ×2, `scn:141` ×1), the health word on 30 over seven maps, `actor+0xc0` on exactly **one** (`scn:151`, value 240), the five applied skill bytes on 4, 4, 4, 4 and 119, the five resistance bytes on 7, 6, 8, 26 and 4 (EN) — so the busiest single field in the tail is the sixth skill byte at `+0x3a`, on 119 records, not the health word. Per record, over exactly the slots an instruction of `R0151` reads (which excludes all nine slots no instruction reads — `+0x1c`, `+0x22`, `+0x26`, `+0x28`, `+0x2a`, `+0x30`, `+0x33`, `+0x34` and the `Skill.General` byte at `+0x35`, `UNIT-PLACESKILL-086`), at least one of the spawner's guarded tail stores fires on **175 of 8094** EN records and **152 of 3991** RU; the 23-record difference is exactly `root:Cross.ALM`, which the RU root does not ship, and the two roots' `scenario.res` maps agree record for record. A consumer that implemented none of the type-6 tail would therefore reproduce 7919 EN placements and 3839 RU exactly. This extends `UNIT-PLACE-034`'s authored-but-idle finding from the stat block to the whole tail | **Medium** — every figure is a corpus census at one `formatVersion` over the two preserved roots, and the per-record union rests on `ALM-TAILHOLD-080`'s reachability closure rather than on a wider search. It bounds what a consumer can be shown to need and decides nothing about the engine

### UNIT-PLACEGEAR-098

**The ordinary Human placement mask reaches a constructor gate on definition equipment.** Constructor `R0497` forwards its third argument unchanged through the CString by-value setup into `R0656`. Instructions `L12762/L12763/L12764` form an inverse-zero local gate; `L03517` guards the ten equipment cells already established by ITEM-HUMEQ-030. With a matched ordinary definition, zero allows nonempty cells to construct/equip, while nonzero skips that loop. The special identifier-prefix branch can also clear the gate, so zero alone does not guarantee equipment. The separate Hero constructor mode is not this argument. The three item constructors and actor virtual +0x3c remain the earlier equipment dispatch; no direct actor store of this mask is identified in the complete initializer. Eight two-interval original-x86 cases discriminate zero versus 1/128/0xffffffff and empty versus nonempty supplied cells; definition/name work and item construction/equip services are explicit cuts. | **High** for exact forwarding, the inverse-zero guard and conditional loop; native gear outcomes and later lifetime remain Unknown.

### UNIT-PLACEFRONTIER-099

**Spawner-return overrides are not an unconditional initialization or first-tick contract.** The single direct caller `R0128` calls spawner `R0151` at `L00958`, then structure setup `R0067`, then loot setup `R0461` before returning. The loot path resolves an actor by its Unit ID and, for a constructed item with a nonzero equip selector, calls actor virtual +0x3c at `L04684`. A constructed Human binds that to `R0975`, which dispatches actor virtual +0x38 to `R0933`; it forwards the actor to item virtual +0x38. Weapon constructor `R0665` installs `L04583`; its +0x38 is `R0850`, whose site `L04009` directly invokes actor virtual +0x50 after installing the weapon. Human virtual +0x50 is `R0280`, capable of replacing skill/resistance values and clamping health/mana; Units bind `R0836` instead. The original local chain therefore admits a later derive when those item/actor conditions are reached. This does not prove that every placement, a particular installed placement, or the first native tick reaches it. The 336 selected spawner cases use explicit constructor, derive, placement and registration cuts; unchanged wire+0x1c controls only that synthetic route. A rival placement callback changing actor+0x94 after its override changes the spawner result, showing why cuts cannot prove native survival. | **Medium** for the initialization-survival conclusion; High for the named conditional original dispatch. First native tick, complete actor lifetime and later save persistence remain Unknown.

### UNIT-REGEN-130

**The pass `R0860` does not visit an actor that script instant 16 took off the map: it walks the on-map list the actor is unlinked from, and `R0654` holds no off-map test; the restore routine re-adds it. Other callers of a regeneration routine were not swept.** - The pass is `R0860` with `this = [L00240]`. Its first loop walks the list at `this+0x04` head to tail (`L12765`..`L12766`, `L12767`), and for each actor calls `vt+0x14` (the indirect call at `L04403`). It has two callers, `R0075` (`L12768`, after group policy `R0076`) and `R0147` (`L04423`, behind a counter test (mask 0xf, compare with 0xc) at `L04421`..`L04422`); both pass `[L00240]` (`L12769`, `L12770`). `EnumRefs callto:R0860` returns 2 hits over 2 owners, 0 orphan. `R0654` is the `vt+0x14` of three vtables: `EnumRefs callto:R0654` returns three RDATA slots, `L04033`, `L04034` and `L04035`, no direct call. `HERO-REGEN-021` and `SAV-REGENORDER-531` give its arithmetic: it exits on state `+0x54 == 0x10` (`L12771`), and the health arm needs health `+0x94` above 0 (`L04414`..`L04052`), a deficit against `+0x96` (`L12772`), a nonzero period `+0x98` (`L12773`) and the full counter `[L00285]` divisible by 4 (`L12774`..`L12775`). Per visited actor, each pass that meets these adds `2 * max * (100 + (+0xde)) * rate / period` hundredths of health, where `rate` is 1, or 3 when `R0547` exceeds `0x50` (`L12776`..`L12777`), and stores the remainder byte `+0xa2`. `R0654` was read whole (`R0654`..`L04417`): no instruction in it reads `actor+0x4c`, the byte whose bit 3 instant 16 sets. It tests no off-map state. Instant 16 reaches `R0121` (`TRIG-OFFMAP-041`). After the bit-3 test (`L12462`..`L12778`) it clears the footprint (`L07141`), sets bit 3 (`L12464`) and calls `R1133` on `[L00240] + 4` (`L12779`..`L12780`), which finds the node with `R0068` and removes it with `R0413`. That is the list the pass walks, so the actor is not visited. The second loop of `R0860` (`L12781`..`L12782`) walks a different list with `R0867`, which lowers health by 1 on even counter values and writes stage bytes at `+0x13c` (`L12783`..`L12784`); it holds no regeneration arithmetic and is not `R0654`. The restore routine `R0122` re-adds the actor with `R0032` on `[L00240]` (`L12785`..`L12786`) and clears bit 3 (`L12787`), so the actor is visited again from the next pass. Corpus: 29 opcode-16 action nodes, 17 named by a trigger, identical on both roots, over `scn:120` (6), `scn:131` (5), `scn:141`, `scn:150` (unit 188), `scn:60`, `scn:70`, `scn:80`, `scn:90` and `scn:91`; every referenced unit number is a placement in that map's type-6 records (`tools/groupresolve -inst16`). / **Confidence.** High for the exclusion: the walked list, the unlinked list and the absence of an off-map test in the routine are cited instructions, read whole, and they exclude a pass over a list that keeps off-map actors and an off-map flag test. Medium that the three vtables are the only classes that regenerate and that `vt+0x14` has no other caller: a sweep of indirect calls through offset 0x14 was not made. Medium for the corpus counts, which are a parse of the type-7 records. / **Unknown.** Whether an actor that is off the map at the moment of a SAV is written and restored (`SAV-1074`), and so whether it is visited after a load. | High for the pass / Medium

### UNIT-BIND-131

**A script unit number below 10001 binds to a runtime actor through a map built on the stack of the script binder, keyed by `actor+0x08` (the placement record's unit number) and filled from three actor lists, one of them each player's own list; a duplicate key keeps the last actor added, and a SAV load runs the same binder over the loaded players and actors.** - The binder `R0067` allocates three local maps. The unit map is the one `L09075` and `L09077` fill through `R0968` with the key `actor+0x08` and the value the actor (`L09075`..`L09076`, `L09077`..`L09078`, `L12788`..`L09080`). It is filled from three lists in order: the on-map list `[L00240]+4` (`L12789`..`L12790`), a list at `[[this+0x24] + 0x0c] + 4` (`L12791`..`L12792`) and, for each player, the list at `[Player+0x20] + 4` (`L12793`..`L12794`). The key is the placement record's unit number: the type-6 spawner stores `MOVSX word [rec+0x3c]` into `actor+0x08` (`L12795`..`L06792`), puts the actor on the world list with `R0411` (`L01792`), sets `actor+0x14 = Player` (`L06024`) and adds it to the Player's list with `R0032` (`L06603`). An actor that instant 16 unlinks leaves the world list and stays on its Player's list, so the third source still maps it. Resolution is `R0507(unitMap, id)` (`L12529`, `L12530`, `L12531`, `L12532`; `EnumRefs callto:R0507`, 4 hits, 1 owner). For `id < 0x2711` it indexes the map through `R0968` (`L12535`..`L12796`); `0x2711` and above are the hero ordinals and names of `TRIG-HEROBIND-077`. The unit arm `R2070` stores the result at node `+0x30` for the first unit parameter and `+0x3c` for the second, and a null result clears a local status dword (`L12458`..`L12797`). `R0968` is the same find-or-insert accessor as `R0420` (`AI-366`), so a repeated `actor+0x08` keeps the later actor. The binder has two callers: map load (`L00959`) and the load arm of `R0414` (`L01841`, `TRIG-HEROBIND-077`). The restore arm runs it after the players, actors and map records are loaded, so the lookup is by the loaded `actor+0x08` and not by a stored pointer. / **Confidence.** High for the key, the map and the last-write rule: instructions read whole, and `EnumRefs callto:R0507` has 0 orphan hits. Medium for the second list's identity (`[this+0x24]+0x0c` was not traced to a named object) and for the off-map actor being mapped after a load, which also depends on the SAV carrying the actor. / **Unknown.** Whether a shipped map gives two actors one unit number (a census of `rec+0x3c` per map was not made). Whether a SAV carries any resolved pointer besides the rebuilt maps (`TRIG-HEROBIND-077` Unknown).

`EXP-0387` was allocated ids `118`..`120` of `claims/unit.md` (3 ids) and spent
none. **`UNIT-118`..`UNIT-120` (3 ids) are returned unused**, never reissued: the
brief's Part 1 read-site question (which routines read the six slot dwords) is
answered by amending the existing `UNIT-SPELL-007` row in place — the same memory
that row already names, with its consumer now identified rather than left as an
unread `rand()`-threshold guess — not by a new row; the write side, class
reachability and read-site census are `claims/ai.md`'s own `AI-341`. A returned
range stays retired; the next free `unit.md` id is therefore past it, at
`UNIT-121`.

## Structure use and hover hit

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-STRUCTUSE-137 | In the local use arm `L00196`, a Shop-class object posts client message `0x83`, which posts `0x42a`; an object with word `+0xe` of `0x42` takes a mode-dependent branch; no branch of the arm tests `+0xe` of 39 or 40. | High / Medium / Unknown | ● active (amended) | [EXP-0455](../experiments/EXP-0455-mission-screen/), [EXP-0537](../experiments/EXP-0537-usable-structures/) |
| UNIT-STRUCTHIT-138 | A `Usable` structure is a hover hit through its class field `+0x8c`, whatever `+0x64` holds; the hover id then becomes the target of order `0x24`. | High / Medium / Unknown | ● active (amended) | [EXP-0455](../experiments/EXP-0455-mission-screen/), [EXP-0537](../experiments/EXP-0537-usable-structures/) |

### UNIT-STRUCTUSE-137

**Amended.** UNIT-154 proves at High that setup copies class byte +0x40
to selector word +0x0e, settling the former Medium class/selector join for
that setup path. AI-484 establishes the selector-66 local configuration
predicate, receiver gates, stores and named calls at High; the meaning of
configuration value 4, visible downstream effects and persistence remain
Unknown. AI-485 excludes grave-specific mutation/notification at High only in the
read local action and only when both nearby lookups resolve that Building.
Other receivers, lookup/helper effects and mission scripts remain Unknown.
The mission Shop-page interpretation remains Medium; click/cursor bounds,
exact firing time, recharge cadence and native use/SAVE/LOAD remain open.

- Population: the objects the arm resolves, that is the results of lookup `L12566` and, for the fountain branch, `L12567` (the first enumerated Building whose distance helper returns a low byte of at most 2, `UNIT-STRUCTUSE-090`). Other objects are outside the claim.
- The client builder `R2084` writes order `0x24` with the target id and reads no class field of the target (`evidence/disasm-order-0x24-builder-R2084.txt`).
- In the arm, the lookup result is tested with `R0214` against `L02107`, the `Shop` runtime class (size `0x74`, `R1702`; kinds `0x22` and `0x23` per `ALM-CLS-037`). A match calls `L03039(0x83, actor+0x14)`, whose message carries word `+4` of `[actor+0x14]`. The client arm `0x83` (`L12798`, table `L12799`) calls `PostMessageA([this+0x1c], 0x42a, 0, 0)`; `TOWN-475` gives `0x42a` as the town shop click.
- A word `+0xe` of `0x42` enters a branch that tests field `+0xb8` of the object `L12800` against 4. Equal: it calls `L08057`, `L12801` if found and `R2085`, and stores the first dword of the object at `[L00285]` at `[actor+0x14]+0x50`. Otherwise it calls `L12802(actor+0x14)`.
- Words `0x1c` and `0x1d` are `UNIT-STRUCTUSE-090`'s switches; byte `+0x40` of 15 and 16 are `UNIT-STRUCTUSE-091`'s fountains.
- The selector `+0xe` is `UNIT-STRUCTUSE-090`'s selector. Its values 28, 29 and 66 match the `structures.reg` IDs Switch 1, Switch 2 and Saving Place, and 15 and 16 match Well 2 and Well 3 (`DAT-BLD-005`); the arm names no value 39 or 40, the King's Graves.

**Confidence.** High for the arm's branches, the Shop class record and the `0x42a` post (listings read). Medium that `+0xe` equals the `structures.reg` ID for the classes named, and that the shop screen is what `0x42a` opens in a mission (`TOWN-475` is the town click). Medium for the absence of a 39 or 40 branch, bounded to this arm and these lookups.

**Unknown.** What the `0x42` branch does in either mode; what field `+0xb8` of `L12800` is; any use effect of classes 39 and 40 outside this arm or for an object the lookups do not return.

**Amended.** UNIT-547 adds the order side: opcode 0x24 tests no class of the target, and the arm acts on the first Building in range, which need not be the ordered one; the point it measures from is UNIT-322's.

### UNIT-STRUCTHIT-138

**Amended.** UNIT-153 and UNIT-155 establish the usable registry and
Buildings parameter-3 values on both installed ROM1 roots at High. Of the
seven usable Indestructible classes, 15/16 have maximum 3 and
34/35/39/40/66 have maximum 0; the latter conditionally project 1000/1000
through the existing notification/readout gates. RU coverage now includes
those measured registry/table populations, beyond executable identity.
This settles the former pool/table uncertainty. The Medium all-caller
hover-ID boundary and inherited click/cursor interpretation remain;
first-frame publication and native runtime behavior remain Unknown.

- The hit chain is `AI-CURSOR-231` (the class block of `R0218` sets `0x800` and `0x20` when `+0x8c` is non-zero, whatever `+0x64` holds) and `AI-CURSOR-209` (the `town` cursor condition). New here: `R0211` compares the current cursor with the `town` slot (`L01351`) and calls `R2084` with word `view+0x990` (`L12803`..`L12804`, `evidence/disasm-click-dispatch-town-L13157.txt`).
- Classes 15, 16, 34, 35, 39, 40 and 66 carry `Indestructible` and `Usable` in the `structures.reg` rows of `EXP-0037`; `Indestructible` is a class flag, not a measured health pool (`MENU-072`).

**Confidence.** High for the click chain at the cited addresses. Medium that the order's target is always the hover id: the other callers of `R2084` were not searched. Unknown for whether any of the seven classes has a non-zero table word (`MENU-072`); the RU `structures.reg` rows were not compared, so RU coverage is the image hash only.

**Amended.** `TAVERN-047` finds one rel32 caller of `R2084`, `L12804`, over a sweep of `.text`; the clause "the other callers were not searched" closes for direct calls; a computed or tail-call reference was not searched.

**Unknown.** The table word and so the pool, for the seven classes.

**Amended.** By `UNIT-523`: classes 39 and 40 (King's Grave) carry an empty rectangle, so by the documented `IntersectRect` rule (Medium) the intersection fails before the `Usable` test and they are no hover hit. The chain stands for the other usable classes.

## Unit creation and the hero flag

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-140 | Drawable `+0x18c` bit 0 is set on a unit only by the hero arm of `R0590` for ids in `[0x20,0x40)`, reached through a nonzero Humans constructor mode; no table row reaches the arm. | High / Medium / Unknown | ● active (amended) | [EXP-0458](../experiments/EXP-0458-shadow-writers/), [EXP-0820](../experiments/EXP-0820-rom1-runs-10/EXP-0820.md) |
| UNIT-141 | `CAirUnit` has one constructor site, guarded by the hero-id range and `Z`; the five `0x1b0` allocation sites build `CUnit` otherwise, and no other path fixes the shadow arm. | High / Medium | ● active | [EXP-0458](../experiments/EXP-0458-shadow-writers/) |

### UNIT-140

- Mechanism (`TERR-194`). Of the stores that set bit 0 on a drawable, the unit path has one, `L11017`, in the `[0x20,0x40)` arm of `R0590` (sole caller `L03117`, in the dispatcher's creation block). An id below `0x1a` takes the clearing arm; other ids make no store. The constructor, `Init` and the dispatcher's own stores never set it.
- Which ids reach the arm. The Humans constructor `R0497` takes a mode; a nonzero mode overwrites `typeID` with `gender + 0x21` or `+ 0x23`, inside `[0x20,0x40)`. The census of the Humans table (215 rows) and of the Units table finds no `typeID` in `[32,64)`, so a table-driven unit never reaches the arm. This is the same on both roots, which differ only in rows with `typeID` 3 against 4.
- Callers of the constructor (19 sites). Read: the four character-screen previews in `R0808` push 1 for the mode (the value 1 loaded at `L12805` and pushed at `L12806`, call `L12807`); the three tavern-hire sites push 0 for both extra arguments (`L03124`, `L03122`, `L03123`). The map spawner passes the placement's mode: 0 for the definition-id and type-key arms and the `Hero` flag's value for an npc arm (`PARTY-M20-031`); of 464 Humans-band placements in the shipped maps, 4 (npc arms carrying `Hero`) have mode 1 and 460 have mode 0. Not traced: the mode at the primary-hero command sites (`R0823`), at `L12808`/`L12809` (variable `[frame-0x58]`), at the `AddHero` sites (`L12810`, `L12811`, variable `[frame+0x10]`) and at `L12812`.
- Loaded units. 93 of 161 saved Humans records hold a type word in `0x21..0x24` (`ANIM-106`); a load that rebuilds the unit through the creation path would reach the arm for those. Not observed.

**Confidence.** High that the arm sets bit 0 only for an id in `[0x20,0x40)` and that no table row holds such an id. Medium for the modes read above. Unknown for the primary-hero and `AddHero` modes (not traced), for a summoned unit (no creation path was identified) and for a loaded unit (inferred from the saved type words). Inference, Medium: the speaker synthesizer's Hero store (`L11018`) and the character-screen stores build dialogue-speaker and preview drawables, which this experiment did not show are drawn by `R0553` or placed on the map, so they are not counted as units in play.

**Amended.** `HERO-252` (`EXP-0681`) reads the primary-hero modes (`R0823`, mode 1) and the `AddHero` caller modes (`L12810`, `L12811`) and the sites `L12808`, `L12809` and `L12812` that this card lists as not traced. `HERO-253` (Medium) reads the call chain for a loaded unit that this card left inferred.

**Amended.** By `UNIT-524`: a summoned body from the Units constructor, a raised Ghost included, does not reach the arm at creation.

**Amended.** EXP-0820: a placed hero was seen. Mission 100, map unit 245: the drawable is built with class 0x23 and has `+0x18c` 0x0b at the first paint, bit 0 set, before any order (`ANIM-797`).

### UNIT-141

- The dispatcher `R0509` allocates `0x1b0` bytes at `L09187` and `L09188`. `CAirUnit`'s constructor `R0594` has one caller, `L02811`, taken only when the creation mask lacks the hero range (`[EBP-0xcc]` is 0) and `[class+0x104]` is nonzero (`REG-UNITS-061`). `CUnit`'s constructor `R0593` has six call sites: `L02806` (a static scratch object), the dispatcher (`L02807`), `L02808`, `L02802` (the base call of the `CAirUnit` constructor), `L02809` and `L02810`.
- Allocation sites of `0x1b0` bytes: five, `L09187`, `L09188`, `L09191`, `L09192` and `L09193`, in four routines (the dispatcher twice, the dialogue-speaker synthesizer, the character screen and its helper). The two pushes of `0x1b0` at `L12813` and `L12814` are window-size arguments.
- None of the non-dispatcher sites builds a `CAirUnit`, so no path outside the dispatcher fixes a drawable's shadow arm (`TERR-193`). The class in the dispatcher is read from a global that the creation mask's `0x4000` bit refreshes; when the bit is absent the global is stale, an edge not traced.

**Confidence.** High for the constructor and allocation sites: whole-image sweep of calls and pushes, 0 orphan hits within the sweep. Medium for the dispatcher's class rule: the stale-global edge is untraced.

**Unknown.** Which messages reach the dispatcher without mask `0x4000`.

## Mission 120 bat placements and zero-health placements

Evidence is the installed `Data.bin` Units collection, the type-6 records of every shipped map resolved by `ALM-CLS-052`'s rule, and a static read of `rom.exe`; no process was run. `EXP-0481` was allocated ids `142`..`144` of `claims/unit.md` and spent all three.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-142 | `120.alm` holds six type-6 records of class 70, all `Bat_Sonic` variants of movement domain 3, owner slot 4: five in group 6 (records 32..36) and one in group 28 (record 95); EN and RU agree. | High | ● active | [EXP-0481](../experiments/EXP-0481-flier-melee/) |
| UNIT-143 | Of the 30 type-6 records that author a current health (`ALM-TAILU16-082`), 21 are 0 and 9 are -10; none is a bat, and `120.alm` holds one, a Troll at -10. | High | ● active | [EXP-0481](../experiments/EXP-0481-flier-melee/) |
| UNIT-144 | The placement streamer stores any current-health word other than `0xFFFF` into `actor+0x94` unclamped, so an authored 0 enters `HERO-DEATH-026`'s death arm and stays in stage 1; the frame-0 draw is Unknown. | High / Unknown | ● active | [EXP-0481](../experiments/EXP-0481-flier-melee/) |

### UNIT-142

- The Units collection rows `Bat_Sonic`, `.2`, `.3`, `.4` carry type id 70 and movement type 3 (collection indices 88..91); `Dragon` rows carry 71 and 3. Movement domain 3 is the value the Units cell stores; no class-70 row is domain 2.
- Records of `scn:120.alm` that resolve to class 70 (`evidence/map-placements.tsv`, 96 type-6 records on each root):

| record | cell X, Y | second key | variant | group | unit id |
|---|---|---|---|---|---|
| 32 | 29.5, 106.5 | 3 | `Bat_Sonic.3` | 6 | 109 |
| 33 | 27.5, 115.5 | 3 | `Bat_Sonic.3` | 6 | 110 |
| 34 | 24.5, 117.5 | 3 | `Bat_Sonic.3` | 6 | 111 |
| 35 | 32.5, 108.5 | 3 | `Bat_Sonic.3` | 6 | 112 |
| 36 | 26.5, 107.5 | 1 | `Bat_Sonic` | 6 | 113 |
| 95 | 55.5, 87.5 | 4 | `Bat_Sonic.4` | 28 | 177 |

- All six carry owner slot 4, facing 2 or 14, flags 0, template 0, and no authored health, mana or stat override (words `+0x20`..`+0x26` are `0xFFFF`, the override words 0).
- The movement domain of a bat is 3, not 2: domain 2 is the `Ghost` and `Bee` rows (`AI-FLIER-073`'s 40 / 8 / 8 split).

**Confidence.** High: the record bytes and the Units row are read directly on both installs, and the class resolution is `ALM-CLS-052`'s promoted rule.

**Unknown.** Which of the six the player meets first: no trigger or script of the map was resolved for this claim.

### UNIT-143

- `ALM-TAILU16-082` (`EXP-0296`) already fixes the population: 30 records per root carry a `+0x20` other than `0xFFFF`, in seven maps, with values in {0, 65526}, `+0x22` unread. This claim adds the split by value and arm and the identity of the mission 120 record. Input: 38 EN maps (8094 records) and 34 RU maps (3991 records); the two roots agree.
- Value 0, 21 records: `100.alm` 1, `131.alm` 5, `140.alm` 1, `30.alm` 4, `71.alm` 9, `81.alm` 1. Sixteen sit on the Humans arm and five on the Units arm (`131.alm` 4, `81.alm` 1).
- Value -10 (word `0xFFF6`), 9 records on the Units arm: `120.alm` record 83 (a `Troll.3`, group 14) and `140.alm` 8 (`Turtle.4`).
- No class-70 record authors a health. Mission 120's only authored health is the -10 Troll.
- The other authored counts of a record are absent in the installed maps: `+0x22` has no reader (`ALM-TAILU16-082`), `+0x24` is `0xFFFF` on every record, and the stat-override bytes `+0x2c`.. are 0 (`UNIT-PLACE-034`). The health word's absent sentinel is `0xFFFF`, so an authored 0 is a present value.

**Confidence.** High: a complete census of both installs by `tools/fliermap`, byte-identical on re-derivation.

### UNIT-144

- `R0151` compares the signed placement word `+0x20` with -1 (`L12815`..`L12816`) and otherwise stores it to `actor+0x94` (`L02256`..`L12694`), with no clamp and no skip for 0; `UNIT-PLACE-034` places this store after the derivation call, as the last word on current health.
- What a stored value does is `HERO-DEATH-026`'s death arm, entered at signed `+0x94 <= 0` (`R0864`): stage byte `+0x13c` to 1 and cast interrupt on the first tick, a countdown on later ticks, the -1000 store above domain 1, teardown (`R0208`) only at -10 or below, and occupancy released nowhere earlier.
- So a domain-1 placement authored at 0 is created, takes the first-tick arm, and stays in stage 1 holding its cells, because 0 is above -10. A domain-1 placement authored at -10 is torn down once the countdown expires. A flier (domain 3) authored at 0 or below reaches the -1000 store and the teardown.
- Mission 120's one authored health is the -10 Troll of `UNIT-143`; it holds no health-0 placement.

**Confidence.** High for the store and the compare, each a cited instruction, and for the consequence on `HERO-DEATH-026`'s evidence.

**Unknown.** Whether the original draws a stage-1 actor at mission start: no frame was observed and the draw path was not read.

## Enemy card knowledge

Evidence is `rom.exe` static analysis and the installed Data.bin Units collection; no process was run.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-145 | The mission card and tooltip draw field groups by knowledge level L, an unclamped nibble: Health and Mana at 1, Sight and Speed 2, attack and damage 3, armour and defence 4, primary statistics 5, resistances 6, skills 7. | High | ● active (amended) | [EXP-0491](../experiments/EXP-0491-enemy-card-knowledge/) |
| UNIT-146 | L is 7 for the local player's own units, or for any unit when global `L01661` is set; else it is the client table nibble for the unit's (type, face), 0 when none. Human and hero numbers come only from packets. | High / Medium | ● active | [EXP-0491](../experiments/EXP-0491-enemy-card-knowledge/) |
| UNIT-147 | The table nibble is `min(kills>>1, 7)` of the killing Player's Diary count for one Units row, so it rises only by hero-typed kills, per killing Player and (typeID, face), not per instance; debug paths set every nibble to 15. | High / Medium | ● active (amended) | [EXP-0491](../experiments/EXP-0491-enemy-card-knowledge/) |
| UNIT-148 | Single-player mission entry keeps the human Player and its Diary; a new campaign zeroes it; the client table is rebuilt from the Diary and is empty until a packet arrives. | Medium / Unknown | ● active (amended) | [EXP-0491](../experiments/EXP-0491-enemy-card-knowledge/) |

### UNIT-145

- `R0877` (card) and `R0916` (tooltip) read one local level L and gate by compares against it. The per-field gate values below are read from the listing of `R0877`; `evidence/static-facts.tsv` does not tabulate them by address.
- Always drawn: the name and the hostile or ally label. L at least 1: Health and Mana. At least 2: Sight and Speed. At least 3: attack and damage. At least 4: armour and defence. At least 5: the four primary statistics. At least 6: resistances (`+0x150`..`+0x154`). At least 7: skills (`+0x14b`..`+0x14f`) and the items the reader tests for exactly 7.
- `TEXT-UI-036` states "skills/resistances above 6". The resistances gate is 6 (drawn at 6), the skills gate 7. Its primary statistics, Sight/Speed, attack/damage and defence/absorption thresholds agree with the levels above. See `claims/retracted.md`.
- L is the nibble value and is not clamped (`SAV-996`): 0..7 from the Diary path, 7 from the owner and global rules, 15 from the `0xffff` send. At 15 every gate 1..7 passes, but the items tested for exactly 7 are not drawn.
- The two readers carry the same gates, so a tooltip and a card agree for one unit.

**Confidence.** High: the comparisons are instructions in the listing of `R0877`; the tooltip reader repeats them.

**Unknown.** Which fields the per-class variants (structures, items) draw at each level: only the unit arm was read.

**Amended.** The level-3 group is attack and damage only for a drawable without the mage bit. A mage-bit drawable (`+0x18c & 2`, tested at `L16531`) draws one damage row, the spell damage of its slot-0 weapon element, and no attack row (HERO-172).

### UNIT-146

- L is 0 unless a rule below raises it. L is 7 when the unit's owner CPlayer index `[[U+0x14]+4]` is 0, or when the owner's entry in the row `[[R+0x9b4]+0x38]` (32 u16 entries) has bit 8 (the local player's own entry; bit 1 is hostile). Global `L01661` nonzero forces 7; its initial value is 0.
- When `U+0x20` is at least 64 (a monster row), L is the nibble `WORD[[R+0x3f5c]+2*(U+0x20-64)] >> 4*(U+0x24-1)`, bounded by the table length `[R+0x3f60]`. `U+0x20` is the Units type id and `U+0x24` the face. A Human (below `0x1a`) or hero (`0x20`..`0x3f`) reads no table nibble.
- Values: `R0590` fills a monster drawable's stats from a client prototype table; for a Human or hero it sets class and flag bits only, so their numbers come from packets alone (`SAV-1125`, `SAV-1126`).
- Mechanisms that set `L01661`: opcode 170 sent by `#show map` and `#hide map` (`R0430`). Other writers were not searched beyond the listings read.

**Confidence.** High: each read is a cited instruction. Medium for completeness of the `L01661` writers.

**Unknown.** The first draw after LOAD; see `SAV-1172`.

### UNIT-147

- Writer `R1484`, called from the teardown at `R0427`: when the killer's type word `+0x0e` is in 33..63 and killer health is at least 0, it increments the killer Player's Diary dword for the victim's row and decrements the word remainder. The count caps at 17. A victim is rejected only when `vtable+0x30` is nonzero and its row is above 63 (`SAV-668` correction).
- Builder `L08064` sends opcode 186 with 17 words when `(new>>1) != (old>>1)` and `Diary+0x2c` is nonnull: at counts 2, 4, ..., 16 for each (typeID, face). Quantity `q = min(count>>1, 7)` is placed at word `typeID-64`, shift `4*(face-1)`. If `Player+0x68` is above 10 the builder sends `0xffff`.
- Rows 64..116 of Data.bin Units with typeID 64..80 are admitted: 53 rows, 14 typeIDs, no (typeID, face) collision (`evidence/keys.tsv`); EN and RU agree row by row (`evidence/units-rows-*.tsv`, which differ only in the file digest header). Rows 26, 27 and 118 are not admitted.
- Direction: the Diary level rises only. Scope: the killing Player (the campaign participant, `UNIT-148`) and one (typeID, face); not one instance, and no separate mission or profile record was found. Debug and cheat producers: `#Chicken` sets `Player+0x68` to `0xff`, so the next send is `0xffff` and every nibble is 15; `#modify +knowledge` re-sends the Diary.
- Census: 58 of 376 Diaries in 68 distinct save files hold a nonzero count, all on Player-owned Diaries; all nonzero indices are 64..114 and the highest count is 17 (`evidence/diary-census.tsv`).

**Confidence.** High for the writer, builder, caps and data. Medium for completeness of the writers: the census of callers of `R1484` was bounded to the image's direct calls, and the `#modify` arm was not shown to be unprivileged.

**Unknown.** Whether another producer writes the Diary indirectly.

**Amended.** `#modify +knowledge` is not privilege-gated: the `#modify` arm has no call to the privilege test and the arm is reached on any map whose participant flag is 0 (`MENU-101`, `MENU-105`). The all-15 send needs `Player+0x68` above 10, which `#Chicken` sets (`MENU-102`); `#modify +knowledge` alone sends the real counts.

### UNIT-148

- The map loader `R0423` reuses the campaign participant Player for roster slot 1 in single-player; the cull `R0809` keeps the human Player and does not touch its Diary. A new campaign creates a fresh participant (`R0913`) with a zero Diary. The Diary is serialized with the Player (`SAV-847`).
- The client table at `R+0x3f58` exists only on the client receiver (constructor `R0391`, 0x3f78 bytes), starts empty and is written only by the opcode 186 handler `L08062`.
- So the Diary carries across mission entry within one campaign, and the card level of a new map is the nibble last sent. The join arm `L08063` sends the Diary to a joining client.

**Confidence.** Medium: loader reuse and cull are cited reads, but the path of every mission entry was not traced.

**Unknown.** Whether town entry and exit rebuild the Player; the first send after mission entry (the send is gated on a change of `count>>1`, so an unchanged Diary may send nothing).

**Amended.** `UNIT-417` finds no rebuild of the Player on town entry or exit. `UNIT-416` withdraws the bracket of the Unknown: mission entry sends the Diary at `L08063` without comparing counts.

## Mission-load bounds

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-LOAD-159 | The ROM1 unit walker skips a missing owner, zero actor id or failed placement result. | High / Medium | ● active (amended) | [EXP-0568](../experiments/EXP-0568-map-load-bounds/) |

### UNIT-LOAD-159

R0151 tests owner lookup R0425 before construction. Zero reports through R0422 and skips the placement. After construction, actor word +0x0e == 0 reports, deletes the object through virtual +4 and skips. A zero return from R1145 likewise reports, deletes and skips; each branch continues the placement walk rather than returning a map error.

The walker splits signed class <26 versus the other band, while type lookup R0495 receives low-byte keys. That lookup searches Humans parameter16 for primary below 64 except 26/27, otherwise Units parameters29/30, starts at 1 and returns 0 on a miss. Definition lookup R0498 searches Humans backwards above 0 and returns 0 on a miss. The walker passes the returned row to table accessors; completed fallback through row0 depends on unread accessors/constructors. The NPC arm forwards low8 secondary through R1285 to unread R2246 and dereferences the result. The whole wrapper proves no table-bound semantics.

Coordinates are shifted arithmetically by 8; R1145 keeps low8 x/y/r. The radius0 path attempts twice through RNG R0861 and setters before predicate R1287 and commit R0050. Predicate admission and RNG behavior are not newly established. The walker compares raw group dwords for equality and requests a new group on no match.

**Confidence.** High for these local tests, branches, key narrowing and lookup miss returns in complete bodies. Medium for absence of a class/group/coordinate bound in the selected walker and lookups, and for completed skipped/fallback mission outcomes. Zero section scans; callees, computed offsets, copied pointers and indirect calls bound the negative.

**Unknown.** Arbitrary invalid class/NPC/definition admission, row0 content, group allocation, R1287's out-of-map rule, message receiver and actual running mission. No global clamp or universal refusal is established.

**Amended.** `UNIT-773`, as `UNIT-795`: row 0 has no name, so for a class that no Units row has the constructor takes no row, `+0x0e` stays 0 and the walker's zero-id branch
deletes the unit.

**Amended.** `UNIT-795`: row 0 is an empty row. A creature that misses is reported and skipped; a person that misses makes the constructor or the id lookup read through a null pointer.

## Difficulty-derived values across LOAD

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-163 | Unit LOAD restores health `+0x94` and maximum `+0x96` as stored and SAVE writes them as held; no LOAD step read rescales them. Both Troll.3 of the inputs keep maximum 1152 through the original's LOAD and SAVE. | High | ● active (branch candidate) | [EXP-0576](../experiments/EXP-0576-difficulty-weapon-spell/) |
| UNIT-164 | The drawable fill scales the prototype maximum by `+0x84`, which holds the head value while LOAD's client loop runs; Medium that the card shows the fill built there. Troll.3 (prototype 768): 1152 under head 3, 768 under head 2. | High / Medium | ● active (amended, branch candidate) | [EXP-0576](../experiments/EXP-0576-difficulty-weapon-spell/), [EXP-0768](../experiments/EXP-0768-rom1-runs-4/EXP-0768.md) |

### UNIT-163

Inputs: EN window x23 (Unit::Serialize `R0210`) in `out/native/`; the
inputs decoded in `out/fields/named-records.txt`.

- Store arm: `+0x92`, `+0x94`, `+0x96`, `+0x98` written as 16-bit values from the
  actor (`L16122`..`L16123`).
- Load arm: 16-bit reads straight into `+0x84`..`+0x9e`; `+0x94` at
  `L16124`..`L16125`, `+0x96` at `L16126`..`L16127`. The window reads no
  prototype and no `[L00285]`.
- Decoded Troll.3 records (objects 158 and 159 of each file), by token id:

| file | head | Troll.3 health / max |
|---|---:|---|
| `againrom-quick-save-2.sav` | 3 | 0xbd 1152 / 1152; 0xc1 1152 / 1152 |
| `againrom-quick-save-3.sav` | 3 | 0xba 1152 / 1152; 0xbd 1143 / 1152 |
| `game0031-original-resave.sav` | 2 | 0xba 1152 / 1152; 0xbd 1152 / 1152 |

**Confidence.** High: the load arm is read whole, and the original's resave
keeps 1152 under a session difficulty of 2, where the spawner rule
(UNIT-GATE-013) gives 768.

**Unknown.** Why troll 0xbd went from 1143 to 1152 between the second stimulus
and the resave.

### UNIT-164

Inputs: EN windows x02, x04 and x22 in `out/native/`; UNIT-PANEL-010; Troll.3's
prototype maximum 768 from UNIT-COMBAT-015's table.

- `R0590` (x04), called at `L03117` in the client dispatcher
  `R0509` (x22), copies prototype health and maximum
  (`[L07204 + 4·(face + 4·type)]` `+0x94`/`+0x96`) to drawable `+0xfc`/`+0x100`.
- When application `+0x6bc` is 2 and `+0x84` is not 2, it multiplies the
  maximum by 0.66 for `+0x84` = 1 and by 1.5 (to-hit and defence +50) for any
  other value, then sets health to the maximum (`L12619`/`L12620`).
- LOAD's `R0099(1)` runs `R0509` in its client loop
  (`L09145`..`L16121`) before the resume arm stores `+0x84` at `L08425`
  (SAV-1270), so `+0x84` then holds the head value.
- The fill reads no Unit word saved in the document.
- Troll.3: 768 × 1.5 = 1152 under head 3; 768 under head 2.

**Inference.** The owner's 1152 after the stimulus LOAD and 768 after the
`game0031` LOAD match head 3 and head 2. The stored maxima are 1152 in both
files, so the figure does not follow them.

**Confidence.** High for the fill arithmetic and the order inside
`R0099`. Medium for the card figure: that the card shows this cache
(UNIT-PANEL-010, UNIT-PANEL-011, which records that `R0509` also fills the
same cache from a network message) and that each loaded unit's drawable is built
inside the client loop. The creation arm is read only as x22, a fragment that
starts mid-function at `L16128`; the dispatch arm that reaches `L03117`, its
guard and whether each loaded unit passes it are not read. The owner's two
figures separate the readings only together: 768 after `game0031` rules out the
stored words (1152), and 1152 after the stimulus LOAD rules out a fill after the
overwrite (768). They do not say which troll the owner looked at.

**Unknown.** Whether a later server message replaces the drawable's figure with
the actor's own words (UNIT-PANEL-011); the dispatch arm that reaches `L03117`
and the caller chain that creates each loaded unit's drawable.

**Amended.** `EXP-0768`, EN run (`readings-d.tsv`, Q14): a Troll.3 entered with the words `campaign+0x65c` and server `+0x84` written to 0 and 1 (Easy) has 506
of 506. The words written to 2 and 3 before the LOAD read 0 and 1 after it (`SAV-1270`), and the card says 506/506 before the SAVE and after the LOAD. Words
written between SAVE and LOAD therefore did not reach the card: the LOAD restored 0 and 1 (Medium; no change through the game's own control was tried). The
mission was entered by writing the mission word and start cell.

## Installed usable structure pools and saved use state

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-153 | Both installed ROM1 registries mark classes 15, 16, 28, 29, 34, 35, 39, 40 and 66 usable; seven also carry Indestructible, while 28/29 omit that key and use its zero default. | High | ✔ promoted | [EXP-0537](../experiments/EXP-0537-usable-structures/) |
| UNIT-154 | Building setup copies the low word of Buildings parameter 3 into maximum and current state; non-Shop placement zero can clear current, and LOAD restores both words without rerunning setup. | High | ✔ promoted | [EXP-0537](../experiments/EXP-0537-usable-structures/) |
| UNIT-155 | In both installed ROM1 Buildings tables, usable classes 15/16 have maximum 3, 28/29 have 1 and 34/35/39/40/66 have 0; the last five project 1000/1000 through the established structure readout route. | High | ✔ promoted | [EXP-0537](../experiments/EXP-0537-usable-structures/) |
| UNIT-156 | Local well-charge and switch-state mutations share Building word +0x42, serialized at body bytes 60..61; maximum +0x44 occupies 62..63, and the local LOAD arm preserves both restored words. | High / Unknown | ✔ promoted | [EXP-0537](../experiments/EXP-0537-usable-structures/) |

### UNIT-153

The complete installed EN and RU structures.reg payloads are hash-identical.
The parser visits all 66 declared Structure sections per root with no missing
section or trailing bytes. Exactly nine have a nonzero integer Usable key:
15, 16, 28, 29, 34, 35, 39, 40 and 66. Seven of those have Indestructible=1;
28/29 have no Indestructible key. REG-STR-080 establishes its loader default 0.
The per-record values and payload-relative offsets are in
evidence/generated/registry.tsv of the linked experiment.

**Confidence.** High over these two pinned installed registry payloads. The
pure parser retains absent keys and visits every declared section rather than
searching names or selected classes. The default comes from the established
loader claim, not from treating an absent field as a measured zero. This
does not enumerate all possible runtime classes or every authored mission.

### UNIT-154

DAT-OBJ-002 identifies the collection at L02102 as Buildings.
R2304 forwards to R2305, which returns pData + ID*0x1c.
R0476 forwards to L09150, which returns params.pData + index*4.
R0486 validates class byte +0x40, copies it to word +0x0e and binds
the corresponding definition at +0x3c. At L16452..L16453 it reads
parameter index 3, stores its low word into +0x44 and copies that to +0x42.
R0485 calls this setup; Shop constructor R0490 calls that
Building constructor before installing its own table.

R0489 selects Shop for placement classes 34/35. Other classes use
Building. Only a zero placement word +6 replaces current +0x42 with zero;
nonzero leaves the initialized word. Shop uses the separate signed-word
times-1000 cap route. This retains ALM-128's bounded placement law.
R1585 restores current and maximum and then binds +0x3c from the
restored selector without invoking setup.

**Confidence.** High for the local data flow. The linked experiment commits
the complete constructor, setup, placement and serializer bodies and the
four accessor bodies. This excludes a graphics-registry source or a
placement-proportional current value in these paths. DAT-BLD-005 supplies
the installed ID join. It does not exclude later script writes or other
constructors outside this named route.

### UNIT-155

The complete EN and RU Data.bin parsers consume 88,327 bytes each with no
residue and return 66 Buildings entries plus the skipped slot 0. Every usable
class in UNIT-153 joins one entry and has six parameters. Parameter 3 is
3 for 15/16, 1 for 28/29 and 0 for 34/35/39/40/66. Both signed-dword and
signed-low-word readings agree on these values. The selected rows, offsets
and source hashes are in evidence/generated/buildings.tsv and assets.tsv.
The Data.bin payloads differ overall; these selected values agree.

UNIT-154 supplies the simulation stores. UNIT-STRUCTCONT-078 supplies
current when maximum is nonzero and literal 1000 otherwise in message 0x82.
MENU-072 supplies the drawable maximum from Buildings parameter 3 and its
zero-to-1000 substitute. MENU-071 supplies the signed current/maximum text.
Thus wells display current/3, switches current/1 and the five zero-maximum
classes 1000/1000 on that route. Indestructible is independent: wells have
that flag but a nonzero maximum.

**Confidence.** High for the pinned values, local stores and conditional
readout composition. The complete framing and per-field offsets exclude a
neighboring parameter or section-index join. The maximum of 1000 is a client
substitute, not a simulation pool. No rendered frame, first publication
after LOAD or all-source readout invariant is asserted.

**Unknown.** Literal localized building.txt labels for classes 15, 16, 28
and 29 were not measured here. Their Data.bin definition names are not a
substitute for the UI text. Extracting building.txt rows 14, 15, 27 and 28
through the established text resolver on both roots would settle them.

### UNIT-156

UNIT-STRUCTUSE-090's switch toggle and UNIT-STRUCTUSE-091's positive fountain
charge decrement both write Building word +0x42; the linked experiment
re-reads that complete local action. Its complete R1585 serializer
writes u8 +0x40, u16 +0x42, u16 +0x44, u16 +0x46 after the inherited Token
and embedded-data programmes. SAV-BLDG-037 establishes their extents as
37 and 22 bytes. Therefore +0x42 occupies zero-based body offsets 60..61
and +0x44 occupies 62..63, little-endian, excluding the archive tag/class
descriptor. These are decoded body offsets, not compressed-file offsets.
The LOAD arm restores these words and rebinds +0x3c without setup.

**Confidence.** High for this static mutation-to-serializer join and the
body-offset arithmetic. Unknown for a native use/SAVE/cold-LOAD result,
which was prohibited. No owner save was read. Root reachability at save
time, later script changes, first client publication and replay timing
are not established by a class serializer.

**Unknown.** To settle replay, use a verified class-15/16 or class-28/29
placement, mutate it, save, cold-load and compare decoded body bytes 60..63
and the next use. Selector-66 receiver and collection persistence are
separate from these Building bytes.

## Dragon and Daemon spellbooks

Evidence is a static read of `rom.exe` (one image on both lawful installs) and of `data/data.bin` in both `world.res` files (the rows read, `data-en.tsv` and `data-ru.tsv`, are equal and only the hash line differs; the two files have different hashes, so other rows may differ); no process was run. `EXP-0636` was allocated `UNIT-167` and `UNIT-168` and spent both. Skill word `i` is `actor+0xa8 + 2i`: 1 Fire, 2 Water, 3 Air, 4 Earth, 5 Astral.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-167 | Class setup `R0184` builds Dragon and Daemon books from `rom.exe` immediates, not Data.bin (Spell −1): Dragon faces 1-4 ids 2,3,13 / 2,3,13,11,27 / 2,8,11,14,27 / 2,8,11,14,17,20; Daemon 2,8,11,14,17,20; with fixed skill words. | High | ✔ promoted (branch candidate) | [EXP-0636](../experiments/EXP-0636-dragon-casts/) |
| UNIT-168 | The class arms run only inside `R0185` for a non-empty class name; after them `R0903` sets each book spell's power to skill + Mind − 30 (0..100) before the fold and placement overrides, and release recomputes it. | High / Medium / Unknown | ✔ promoted (branch candidate) | [EXP-0636](../experiments/EXP-0636-dragon-casts/) |

### UNIT-167

- `L17374..L17375`: typeID word `actor+0x0e` 0x47 or 0x48 enters the arm; any other class jumps to `L17376`. The arm ORs `actor+0x4c |= 6` (`L01773`) and allocates a book (`R0462`) when `actor+0x140` is null (`L17377..L17378`).
- 0x47 switches on face byte `actor+0x4b` − 1 through the table at `L17379` (faces 1..4 to `L17380`, `L17381`, `L17382`, `L17383`; others to `L17384`, no spell). 0x48 runs `L17385`. Each spell is built by `R0463(id)` and added by `R0464` with the same id.

| class row | face | spell ids (names) | skill words stored |
|---|---|---|---|
| Dragon | 1 | 2 Fire Ball, 3 Wall of Fire, 13 Lightning | Fire 30, Air 30 |
| Dragon.2 | 2 | 2, 3, 13, 11 Drain Life, 27 Curse | Fire 50, Air 50, Water 60, Astral 20 |
| Dragon.3 | 3 | 2, 8 Poison Cloud, 11, 14 Prismatic Spray, 27 | Fire 50, Water 50, Air 50, Astral 50 |
| Dragon.4 | 4 | 2, 8, 11, 14, 17 Darkness, 20 Stone Curse | Fire 90, Water 90, Air 90, Earth 0; Astral 30 from the face-4 loop |
| Daemon | 1 | 2, 8, 11, 14, 17, 20 | Fire 99, Water 99, Air 99, Earth 20 |

- The face-4 loop (`L17386..L17387`) stores 30 into skill words 1..5 before the class arm, so Dragon.4's Astral word is 30.
- Data.bin Units rows 112..116 carry Spell 1..3 and Probability 1..3 = −1, so no class slot `ord+0x78..+0x8c` is filled (`UNIT-SPELL-007`). The Spells rows of all nine ids have Defensive −1. Mana costs: 2 and 3 cost 30, 13 costs 10, 11 costs 20, 27 costs 10, 8 costs 30, 14 costs 80, 17 costs 5, 20 costs 40.
- Mind 75, 83, 91, 99 (Dragon faces 1..4) and 99 (Daemon); manaMax 500, 750, 1125, 1688 and 2000.

**Confidence.** High: the immediates and stores are listed instructions of the one image, the face mapping is the jump table's own dwords, and the Data.bin rows read (Units rows with a positive spell slot or typeID 0x47 or 0x48, the Flame Thrower row, all 28 Spells rows) are equal in both roots. The claim is confined to the class setup: the registry key `units.reg` and the map records were not read and are not excluded as other sources of a book. This claim is the book and skill words at class setup; later writers are `UNIT-168`'s.

### UNIT-168

- `R0184` has one caller, `L00493` in `R0185`, taken when the length `L04697` of the class-name argument is positive (`L14143..L17388`). `R0185` has five callers, one in each family constructor (`L00495`, `L00497`, `L00499`, `L00501`, `L00503`).
- `R0501` passes its own argument and has eight call sites: `L09220`, `L09221`, `L02317` (the `.alm` spawner `R0151`), `L09222`, `L03125` (the application `R0003`), `L09223`, `L09218`, `L09219`. `R0901` passes `L06853` (`L13982 push L06853`), a `.data` address beyond the section's raw size, which is zero-filled at load, so it holds an empty string until something writes it; writes to the address were not searched (Unknown), and the class setup is skipped for `R0901` callers if it is never written. Its callers are `L17389`, `L06031`, `L17390`, `L00504`.
- All five Dragon and Daemon arms reach `L17391`, which calls `R0903(actor)` on the book (`L16969`). It runs `R0904(caster)` for each book index from 1, which stores power = skill[Sphere] + Mind − 30 clamped to 0..100 (`MAGIC-348`, `MAGIC-REACH-178`). Other classes skip the call. The fold `R0840` and the `.alm` placement overrides (Mind, current mana, skill words 1..5) run after it.
- Power at the fill from the Data.bin Mind and the stored skill words: Dragon face 1 all 75; face 2 100, Curse 73; face 3 all 100; face 4 100, Stone Curse 69; Daemon 100, Stone Curse 89.
- At release the application recomputes power from the caster's current skill word and Mind (`L05065..L14398`, then `R0625`) unless the cast comes from an item, which uses the item's `+0x42`.
- LOAD restores the book through `Spellbook::Serialize` (`SAV-SPELLBK-041`) and the order block raw (`SAV-1066`).

**Confidence.** High for the call chain, the fill call and the release recompute, as listed instructions. Medium for the fill values, which apply `MAGIC-348`'s formula to the Data.bin Mind before the fold. Unknown which construction routes pass a non-empty class name, and whether LOAD reruns the arm.

**Unknown.** Which of the eight `R0501` sites and the four `R0901` sites carry a Dragon class name, whether any instruction stores a class name at `L06853` (a static scan of stores to that address, or of each site's pushed argument, would also settle the routes), and whether shipped placements override a Dragon's Mind or skill words. Settle with the original: place a Dragon by map, by script and by LOAD of a save holding one; record `actor+0x140`'s spell ids, skill words `+0xaa..+0xb2` and each spell's power after creation.

## Attack kind above 3

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-176 | The Units streamer `R0180` stores a damage pair only for attack kind 3 and below; above 3 it stores no pair and no auto-hit bit, leaving the constructor default; no parameterised Units row of the shipped `Data.bin` has such a kind. | High / Medium | ● active | [EXP-0671](../experiments/EXP-0671-rom1-battle-xp/) |

### UNIT-176

The streamer reads three values in order into `ebp-0x10`, `ebp-4` and `ebp-0x14` through `R0872` (`L19138`, `L19139`, `L19140`) with `ebp-0x14` preset to 0 at `L04076`; the second becomes `max - min` (`L19141`). Window `evidence/p1/listings/w-R0180.txt`, 219 instructions, ends at the range limit `L19142` inside the routine, not at a return (`evidence/p1/windows.tsv`, `ranges1.tsv`); the later slots and the return are read in `UNIT-STREAM-001`. The shipped `-1` reaches arm 0 by the helper's skip and the preset 0 at `L04076`, not by the signed `jg` (`HERO-DMG2-029`, `UNIT-STREAM-001`); only a stored value of 0 or below takes `jg`.

| kind `ebp-0x14` | comparison and jump | stores |
|---|---|---|
| 0 or below | `cmp 0` then `jg` at `L19143` | `+0xb4` = min, `+0xb5` = max - min |
| 1 | `cmp 1`, `jne` at `L19144` | `+0xb7` = min, `+0xb8` = max - min |
| 2 | `cmp 2`, `jne` at `L19145` | `+0xb9` = -min, `+0xba` = -(max - min) |
| 3 | `cmp 3`, `jne` at `L19146` | `actor+0x4c` bit 0x10, `+0xb4`, `+0xb5` |
| 4 and above | `jg` at `L19143` taken, then `jne` at `L19144`, `L19145` and `L19146` taken | none in the window; control reaches `L19147` |

- The constructor body at `R0876` stores 1 at `+0xb4` (`L19148`) and writes `+0xb5` from the value read back (`L19149..L19150`; window `evidence/p3/listings/w-R0876.txt`, which ends at its range limit, not at a return). `HERO-FOLD-035` names it as the constructor default writer.
- The tail `L19147` copies the combat blocks at `+0xa6` and `+0xbe` and does not read the kind again.
- So a creature row with kind 4 or above fights with the ordinary physical pair (`+0xb4`, `+0xb5` = 1, 1 if nothing else writes them), reduced by absorption and, through the attacker's `actor+0xb6` (the live attack kind, not folded; 0 unless a melee weapon sets it), the word `+0xce`, which no Units column fills (`HERO-DAMAGE-022`, `HERO-FOLD-035`, `UNIT-STREAM-001`).
- Shipped population: the 56 parameterised Units rows of 118 stored rows carry kind -1 on 48 and 3 on eight, 1 and 2 on none, identical in EN and RU (`EXP-0072` `unit-census.txt`; `HERO-DMG2-029`).

**Extends.** `HERO-DMG2-029`, `UNIT-STREAM-001`, `MAGIC-453`: those cards read the arms for kinds 0..3 and the preset; this card reads the fall-through for 4 and above.

**Confidence.** High for the compare chain and the stores of the streamer window `R0180..L19142`. That no later store reaches `+0xb4`/`+0xb5` rests on `HERO-FOLD-035` (the byte-wide writers of those fields are `R0280`, `R0180`, `R0876`) and `UNIT-STREAM-001` (whole routine; slots 34..37 land at `[+0x158]+0x40/+0x44/+0x71` and `+0x1c`). Medium for the blow: the order of constructor and streamer, other writers of `+0xb4`/`+0xb5` through a rebased pointer (`HERO-FOLD-035`) and the resolver's use of `actor+0xb6` are taken from older claims.

**Unknown.** No unit with such a kind exists in the installs; settle with the original only by authoring one (outside this population).

## Cell trap caster lifetime

Evidence is a static read of `rom.exe` (one image on both lawful installs; EN and RU byte-equal); no process was run. `EXP-0639` was allocated `UNIT-169`..`UNIT-175` and spent `UNIT-169`; `UNIT-170`..`UNIT-175` are unused.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-169 | A cell trap's temporary caster is built inside the step's ordinary-pass tick and appended only to receiver list `+0x2c`, which the next sub-tick walks first, so its first tick is c+1; it starts with HP 30 and charge and recovery 1. | High / Medium | ✔ promoted (branch candidate) | [EXP-0639](../experiments/EXP-0639-rom1-trap-order/) |

### UNIT-169

- Builder `R0914` (`w11`): `new(0x198)`, constructor `R0901`, `+4` = 0, append to `this+0x2c` through `R0292` (`L06032`), Position from the source bytes (`R0289`), Spell object, power in the sphere skill word, then `+0x134` = `+0x135` = 1 (`L17478`, `L17479`). Wrapper `R1137` stores action `+0x54` = 0xd and target `+0x5c` = the entering actor.
- Initialiser `R0185` (`w13`) stores `+0x3c` = 0, `+0x0e` = 0, `+0x4c` = 0, `+0x58` = 0, `+0x136` = 1, then calls `R0160` unconditionally (`L06971`), which stores HP `+0x94` = 30, `+0x96` = 30, `+0x134` = 8 and `+0x135` = 4 (`w14`, `L06152`), later overwritten to 1 and 1 by the builder. Class setup `R0184` runs only for a non-empty class name (`UNIT-168`), and its listing (`w15`) holds no store to `+0x94`.
- The sub-tick walks the receiver list before the ordinary actor pass (`MAGIC-435`), and the step runs in that pass (`MOVE-CLOCK-032`), so a caster appended on c is first ticked on c+1. Its tick skips the executor because `+0x3c` is 0 (`R0416`, `AI-478`) and reaches the sub-phase machine through action 0xd (`w16`, `w17`, `w18`).
- None of the builder's or constructor's direct calls is the ordinary-list insert `R0411` or one of its six callers (`MOVE-187`).

**Confidence.** High for the builder, constructor and initialiser stores and the sub-tick call order. Medium that the caster is on no other tick list (transitive callees of the constructor were not read) and that HP is still 30 at its first tick (the class-name string and the callees of `R0184` were not read).

**Unknown.** An original run that dumps the receiver list and the caster's `+0x94`, `+0x58` and `+0x6c` per sub-tick after a trap admission would settle both.

## EXP-0680 Q4 claims

Evidence is a static read of the EN `rom.exe` (the RU image has the same SHA-256, `evidence/images.tsv`) in the windows of EXP-0680 passes N10, N11 and N12 (`evidence/n10`, `evidence/n11`, `evidence/n12`) and of the Units row of the install Data.bin (cells compared with `-1`; `evidence/n10/ghost-row-minus-one.tsv`, generator in `regen.sh`, stage `ghostrow`). Published bodies are cited at their grades.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-191 | The raise arm's Ghost actor takes Units row slots 0..37 through `R0180` (a `-1` cell skips its store); the builder adds slots 37 and 48..53, all `-1` but 37, so no spell pair or item array is created (item strings Medium). | High / Medium | ● active | [EXP-0680](../experiments/EXP-0680-rom1-ai-magic-reads/) |

### UNIT-191

Listings `evidence/n10/listings/w-R0180-0.txt` (`R0180..L20271`, 251 instructions, `ret 4` at `L20271`), `w-R0184-0.txt` to `w-R0184-3.txt` (`R0184..L20272`, to `ret 4` at `L18396`; the window runs on into the next routine's bytes and the lines after `L18396` are not cited), `evidence/n11/listings/w-R2079.txt`, `w-R0662.txt`, `w-R0281.txt`, `w-R0872.txt`, `w-R0663.txt`, `w-R0476.txt`, `w-L09150.txt`, `evidence/n12/listings/w-R0752.txt`.

- Cursor. `L16872` calls `R2079` with `entry+8` (the argument of `R0180`, which `R0184` passes as `[this+0x3c]+8`, `L20273..L10366`); the builder stores the array at cursor+0 and 0 at cursor+4 (`L20274`, `L20275`). Each of `R0662` (u16), `R0281` (u8), `R0872` (u32) and `R0663` (u16) calls `R0752(array, index)` (the dword `[array+4][index*4]`), compares the result with `-1` (`cmp eax, -1` / `je`: `L20276`, `L03510`, `L20277`, `L20278`), skips the store on equality and adds 1 to the cursor index on both paths.
- Slots in order, each with its store: 0 `+0x84`, 1 `+0x86`, 2 `+0x88`, 3 `+0x8a` (u16, `L20279..L20280`); 4 `+0x96` then `+0x94` from `+0x96` (`L20281`, `L20282`); 5 `+0x98`; 6 `+0x9c`, then `+0x9a` from `+0x9c` and `+0xa0` from `+0x9a` (`L14727`, `L18531`); 7 `+0x9e`; 8 `+0x8c`; 9 u8 at `[this+0x154]+0xa`; 10 u8 `+0xa5`; 11 and 12 u32 locals (`[ebp-0x10]`, `[ebp-4]`), the second reduced by the first (`L19141`); 13 u32 local `[ebp-0x14]`, set to 0 at `L04076` before the read. After slot 13 the local selects: at most 0 stores the low bytes of slot 11 and of the reduced slot 12 at `+0xb4`, `+0xb5` (`L20283..L12648`); 1 at `+0xb7`, `+0xb8`; 2 negated at `+0xb9`, `+0xba`; 3 at `+0xb4`, `+0xb5` with `+0x4c |= 0x10`; above 3 stores nothing (`jne L19147` at `L19146`). Then 14 `+0xa6` and `+0xa8` from `+0xa6` (`L20284`, `L20285`); 15 `+0xbe`; 16 `+0xc0` (u16); 17 u8 `+0x134`; 18 u8 `+0x135`; 19..23 u16 at `+0xc4`, `+0xc6`, `+0xc8`, `+0xca`, `+0xcc` (`lea [ecx+eax*2+0xc2]`, `L20286`); 24..28 u8 at `+0xcf..+0xd3` (`lea [edx+ecx+0xce]`, `L19992`); 29 u16 `+0xe`; 30 u8 `+0x4b`; 31 u8 `+0x49`; 32 u8 `+0x4a`; 33 u32 local `[ebp-0x18]`, not read again; 34 u32 `[this+0x158]+0x40`; 35 u32 `+0x44`; 36 u8 `+0x71`; 37 u32 `+0x1c`. This is the map of `UNIT-STREAM-001`, read again; it adds the no-store branch above 3 and the widths.
- Builder after the stream (`R0184`). The item loop (two entries) reads the row's string array through `R2148` and skips an entry whose string length is zero or less (`L20287` / `jle`). The array object is created when slot `0x30` (48) is above 0 (`L20288..L20289`), and each of three spell pairs reads slots `0x30+2i` and `0x31+2i` (`L20290..L20291`) and attaches the spell only when the first is above 0 (`L08845` / `jle`). Class byte (slot 30) 4 sets five 16-bit words to `0x1e` (`L20292..L17387`); a kind word (slot 29) of `0x47` or `0x48` takes the fixed-spell arms, any other value jumps to `L17376` (`L16836`, `L20293`). Common tail: fold `R0840` on `this+0xd4` (`L04002`), virtual slot `+0x54` (`L20294`), slot `0x25` (37) copied to `+0x1c` when above 0 (`L12580..L18413`), `R0471`, `R0181`. Slots 38..47 and 54 are read by neither `R0180` nor `R0184`.
- Row 92 (the first exact `Ghost` row, `MAGIC-249`). Its 55 cells are `-1` at slots 13, 38 to 46 and 48 to 54 (`evidence/n10/ghost-row-minus-one.tsv`, 17 slots; the `-1` pattern of the 55 cells is equal in EN and RU, `evidence/n10/ghost-row-en-ru.tsv`; whole-row equality is `MAGIC-249`'s, High). Slot 47 is not `-1` and is unread. Slots 29 and 30 and the item strings were read from `tools/controlspirit -values` output that is not committed (Medium); the committed table shows slots 48..54 are `-1`, so the item-array creation (slot 48) and the three spell pairs (slots 48..53) do not run. Slot 13 is `-1` and stays at its preset 0, which takes the first branch (`+0xb4`, `+0xb5`).
- Raise arm (`L05128`). The corpse stores of `MAGIC-249` run after the builder (`L20295..L20296`), so they replace the streamed values of `+0x86`, `+0x88`, `+0x8a`, `+0x96`, `+0x94`, `+0xa6` and `+0xbe` (slots 1, 2, 3, 4, 14, 15) and leave every other streamed offset at the row's value, including `+0x84` (slot 0), `+0xa8` (copied from `+0xa6` inside the streamer before the arm's store) and `+0x9a`, `+0xa0`. The fold `R0840` ran inside the builder, before these stores.
- Columns left at constructor values: slots 38..54 (never stored) and every offset that no slot above writes. The arm leaves every offset no slot writes to the constructor (`UNIT-CTOR-004`, for example sight `+0xa4`) and to the builder tail (`R0840`, virtual slot `+0x54`, `R0471`, `R0181`), which are unread (Medium). Which value each such offset holds was not re-read here.

**Confidence.** High for the slot order, offsets, widths, helper skip and the builder's reads (whole windows and helper bodies; the cursor's index is the array index through `R0752`). High / Medium for the Ghost row cells (slots 29 and 30 and the item strings Medium, from uncommitted tool output): the `-1` set comes from a parse of the install's Data.bin by an existing tool (`tools/controlspirit`), and its equality with the program's array index rests on `DAT-SCHEMA-004` (parameters in file order). Medium for constructor values of unwritten offsets, taken from `UNIT-CTOR-004` without a new read.

**Unknown.** The constructor value of each offset no slot writes (the skill words `+0xaa..+0xb2` among them). Settle with the original: raise a ghost and dump the actor block next to a freshly constructed one.

**Amends.** None. **Extends.** `UNIT-STREAM-001` (status contested; re-read whole with its four helpers and the getter, same map), `MAGIC-249` (its Medium on "every other stat comes from the row" is checked slot by slot), `UNIT-CTOR-004`, `UNIT-168`, `UNIT-PROTO-008`.

## A felled body from death to stage 5 (EXP-0692)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-214 | A felled ground body is torn down dyingTime sub-ticks after death if health is at or below -10, else when the 1-per-4-full-tick decay reaches -10; then it loses 1 per even full tick: stages 2..5 at -11, -21, -41, -601. | High / Medium | ● active | [EXP-0692](../experiments/EXP-0692-rom1-mage-outpost/) |

### UNIT-214

Committed listing `EXP-0385` `evidence/dying-tick-R0037-body.txt` (`R0864..L04387`), read here; the rest cites
older claims. No window of this experiment.

- Death sub-tick `s0`. The actor's sub-tick slot `+0x18` (`HERO-DYETICK-067`) enters the death arm when the signed
  health `+0x94` is at or below 0 (`R0864..L04385`) and stores `+0x50` = 0 and `+0x54` = 0. On the first such
  sub-tick (`+0x13c` = 0) it stores `+0x13c` = 1 and the byte `+0x6c` = the class's `dyingTime` minus 1
  (`L04478`, `L12853..L04377`; 8 for a Human whose column is -1, `HERO-DEATH-026`).
- Countdown. On each later sub-tick a positive `+0x6c` is decremented and the arm ends (`L04375..L04561`). The first
  sub-tick that finds it at or below 0 is `s0 + dyingTime` (`s0 + 1` when `dyingTime` is at most 1). There a
  `movementType` above 1 sets health -1000 (`L04425..L04398`), and health at or below -10 starts the teardown
  (`HERO-DEATH-026`).
- Health above -10. Each later sub-tick repeats the test. The regeneration slot removes 1 point at the phase-12 step of
  each full tick whose counter `& 3` is 0 while health is negative (`HERO-DECAY-069`), so a body at `-h` (1..9) is torn
  down at the later of `s0 + dyingTime` and the actor pass of the `R0147` call whose phase-12 step brings it to -10
  (at most `(10 - h) * 4` full ticks after death). Health exactly 0 is never torn down (`HERO-ZERO-070`).
- Teardown sub-tick. The cells are released (`HERO-DEATH-026`), the actor leaves its group (`TRIG-REAP-017`) and the
  live list in that pass (`AI-719`), and the decay machine runs once: -1 when the full-tick counter is even, then the
  stage from health (`HERO-207`).
- Dead list. At each phase-12 step `R0860` runs the machine `R0867` again: -1 when the full-tick counter is even,
  one point per two full ticks. Stage 2 starts below -10, 3 below -20, 4 below -40 and 5 below -600; stage 5 stores
  health -10001, releases the runtime id and zeroes `+0x4` (`HERO-207`). The client deletes the drawable at stage 5
  (`ANIM-163`).
- Ticks. From a teardown at -10, stage 2 comes with the 1st decrement, 3 with the 11th, 4 with the 31st and 5 with the
  591st; each decrement waits for an even full tick (the teardown's call and the same full tick's phase-12 call can both
  decrement). A body torn down at `-H` below -10 needs `H - 10` fewer. A flier (`movementType` above 1) is torn down at
  -1000 at `s0 + dyingTime` and enters stage 5 there. A Player's primary hero is set to -50 at teardown and enters at
  stage 4 (`HERO-207`); the counts above are for other bodies.
- So a body leaves its cells at its teardown and the screen at stage 5; members of one group felled at one sub-tick
  part when their `dyingTime` or health differ.

**Confidence.** High for the death arm (committed listing) and for the cited machine, decay and teardown claims. Medium
for the screen removal (`ANIM-163`'s client arm) and for the full-tick parity at a given teardown, which depends on the
counter's value, not read here. Medium for one point per two full ticks (`HERO-207`: the counter's identity is
`HERO-DECAY-069`'s, nothing run). The clause "if health is at or below -10" rests on `HERO-ZERO-070` and the retraction
entry of `HERO-DEATH-026` (the countdown is a floor of the dwell).

**Unknown.** Run that settles the per-body ticks: `rom.exe` EN, several units of different `dyingTime` and one flier
killed at one tick, recording per sub-tick each actor's `+0x13c`, `+0x94`, `+0x6c`, its cells and its drawable until
stage 5.

**Extends.** `HERO-DEATH-026` (and its retraction entry), `HERO-207`, `HERO-ZERO-070`: the teardown sub-tick as `s0 + dyingTime` and the decrement counts per stage.

## Creature defence bytes at construction

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-196 | Defence byte +0xce of a Units creature is zeroed by the constructor and not streamed; the one later store found by the displacement census is the fold add of +0x10e; L17042, R0657, R0210 and equip are not excluded. | Medium | ● active | [EXP-0682](../experiments/EXP-0682-rom1-combat-magic/) |
| UNIT-197 | The six protection bytes +0x10e..+0x113 are the last six bytes of the modifier block (+0xfe, 0x16 bytes): zeroed by R0844; the only direct store to +0x10e is R1562 (100), called from three routines (R0823, R0065, R0430). | Medium | ● active | [EXP-0682](../experiments/EXP-0682-rom1-combat-magic/) |

### UNIT-196

- Older claims used: `UNIT-STREAM-001` (slot map), `UNIT-CTOR-004` (constructor order, fold at the end of creation), `UNIT-DIFF-002`, `HERO-DAMAGE-022` (the strike reduction reads `target[0xce + A+0x10]`), `HERO-MODDK-161`, `HERO-DKIDX-162`, `ITEM-ARMFOLD-033`, `ITEM-EFFARM-146`, `HERO-FOLD-033`, `HERO-MOD-016`, `MAGIC-484`, `SAV-1380`, `SAV-1386`. The new reads are the stores to +0xce.
- Amends. None. It restates for `+0xce` the block routines of `MAGIC-484` and `HERO-FOLD-033` and narrows nothing in them.
- Constructor `R0501` calls `R0977` on actor+0xbe (`L19986`, `L12595`). Its inner routine `R0839` pushes 0x16, 0 and the block pointer and calls `L02418` (`L19987`..`L19988`). The block +0xbe..+0xd3 holds the damage-kind bytes at +0xce..+0xd3 (block bytes 0x10..0x15, `R0845` loop two). `R0977` has 22 direct callers, five of them the constructors `R0901`, `R0501`, `L06022`, `L06020`, `L06021`.
- Streamer `R0180`: the loop for slots 24 to 28 starts at i = 1 (`L19989` stores 1) and ends after i = 5 (`L19990` CMP 5, `L19991` JG); its destination is actor + i + 0xce (`L19992`), so +0xcf..+0xd3 are written and +0xce is not.
- Fold `R0840`, called once from `R0184` (`L04002`) and once from `R0280`: it passes modifier block + 0x2a to `R0875`, which calls `R0845`; that adds six bytes at source +0x10..+0x15 onto the destination block. For +0xce the source byte is the modifier byte at +0x10e (see `UNIT-197`).
- Disp census over the image (`disp:ce`, five hits): `L19993`, `R0734`, `R0332` (LEA, owner structs not identified here), `R0180` (the loop above) and `R0265` (the read in the strike reduction). No other displacement store to +0xce. The class virtual +0x50 of vtable L00001 is `R0836`; its window (`R0836`..`L12584`) writes only +0xa0, so it does not rewrite +0xce for this class.
- Later stores. The one later store found by the displacement census is the end-of-creation fold add of `+0x10e`. `L17042` copies an object block into `+0xbe` through `L17264` and has no direct caller (`SAV-1380`); `MAGIC-484` names `R0657`, `R0210` and the equip routines as writers of the `+0xbe` block. None of these is excluded here.
- Value at the first tick: 0 plus the modifier byte +0x10e added by the fold. Item attachments of `R0184` run before the fold; equipment routines `R0848` and `R0849` add into the block at +0xfe (`ADD ECX,0xfe` at `L19994` and `L19995`, each followed by a `R0845` call). Shipped Armor and Shield blocks add zero to these bytes (`ITEM-ARMFOLD-033`), no effect arm stores into them (`ITEM-EFFARM-146`) and weapon equip stores none (`HERO-MODDK-161`); the attach slot `+0x3c` of a Units creature, a block loaded from a save and the callees of `vt+0x50` are unread.

**Confidence.** Medium. The clear, the streamer loop bounds, the fold and the census are read in listings. Not read: `L02418` (taken as a clear from its argument shape: pointer, 0, 0x16), the bodies of the item routines and the attach slot, the allocation of the actor, and callers of the five constructors other than `R0501`.

**Unknown.** An original run that reads actor+0xce of a creature with no listed items, then of one with a listed weapon, after creation would settle the item contribution.

### UNIT-197

- Older claims used: `HERO-MODDK-161`, `HERO-DKIDX-162`, `ITEM-ARMFOLD-033`, `ITEM-EFFARM-146`, `HERO-FOLD-033`, `HERO-MOD-016`, `MAGIC-484`, `UNIT-196`. Restates for `+0x10e..+0x113` the sweep of `HERO-MODDK-161` (Medium); adds the constructor clear, the block layout and the displacement census of this experiment.
- Amends. None.
- The block at +0xfe is 0x16 bytes (two words, six words at +0x102..+0x10c, six bytes at +0x10e..+0x113), because the modifier block at +0xd4 is 0x40 bytes and `R0844` builds a six-word block at +0xe6 (`L19996`) and a 0x16 block at +0xfe (`L19997`..`L19998`), then clears 0x40 bytes from its base (`L03992`..`L19999`). The constructors call `R0844` on actor+0xd4 (`L03994`..`L12596` for `R0501`); five callers in all.
- `R1562` (`setSixWordsToHundred` in the registry) stores 0x64 to words at +0x102 + 2i (`L16297`) and bytes at +0x10e + i (`L09270`) for i = 0..5, then calls virtual +0x50 (`L08131`). Its four call sites are `L09275` (in `R0823`), `L09276` (in `R0065`), `L09271` and `L09272` (both in `R0430`): three routines, four call sites. `HERO-MODDK-161` names them as the chargen and fresh-hero routine, the `.ini` Humans arm and the `+god` order arm. The join `R0064` is not a caller. None is in `R0184`, `R0180` or `R0149`.
- `R0149` has 13 direct callers and no store to these bytes in its body (decoded in full, R0149..R2061).
- Disp census: 0x10e has one hit (`L09270`); 0x10f has one hit in `R1747` (LEA, another structure); 0x111..0x113 have none; 0x110 has 50 hits in 36 owners, of which the only one between L17286 and L07160 is a stack read at `L00892`. The census lists dword stores at `+0x110` in routines below `L17286` (for example `L16611`, `L16615`, `L16616`); their owners were not read and are classed by address only. `HERO-MODDK-161` records the same population (44 dword stores at `+0x10c` or `+0x110` in 32 functions, none storing an actor vtable). Displacement `0xfe` word accesses occur in `R2159`, `R0843`, `R0850`, `R0853` (copies, not read here).
- Values: 0 after construction; 100 after one of the three routines runs on the actor. Shipped Armor and Shield blocks add zero to these bytes (`ITEM-ARMFOLD-033`), no effect arm stores into them (`ITEM-EFFARM-146`) and weapon equip stores none (`HERO-MODDK-161`); the attach slot `+0x3c` of a Units creature, a block loaded from a save and the callees of `vt+0x50` are unread.

**Confidence.** Medium. The census is by displacement and by `ADD reg,0xfe`; a store through a pointer that does not encode these offsets (a block copy from another record) is not excluded, and the item routines were enumerated, not read.

**Unknown.** The same original run as `UNIT-196`, reading actor+0x10e..+0x113.

## A Ghost raised at health 0, and a blow that misses (EXP-0698)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-224 | In `R0037` health 0 takes the wind-down arm: action and state 0; with `+0x13c` = 0 it sets stage 1 and a count; at its end a movement byte above 1 sets health -1000 and, at -10 or below, action 0x10; no executor call lies on that path. | High / Medium | ● active (amended) | [EXP-0698](../experiments/EXP-0698-rom1-div-fresh3-a/), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |
| UNIT-225 | A unit's blow that misses or deals 0 still stores victim `+0x40` = attacker (attacker `+0x3c` its row, `+0x14` its Player); no store at `+0x44` lies in `L21534..L21535`. | High / Medium | ● active | [EXP-0698](../experiments/EXP-0698-rom1-div-fresh3-a/) |

### UNIT-224

Listing `evidence/n3/listings/w-R0037-0.txt` (`R0037..L21536`, 109 instructions). Older claims used:
`MAGIC-570`, `HERO-ZERO-070`, `MAGIC-TELEPORT-370`, `UNIT-214`, `MAGIC-464`, `AI-801`, `AI-641`, `AI-360`,
`UNIT-191`.

In `R0037`, health 0 takes the wind-down arm: action and state 0; with `+0x13c` = 0 it sets stage 1 and a count, and
at the count's end a movement byte above 1 sets health -1000 and, at -10 or below, action 0x10; no executor call lies on
that path. Whether a raised Ghost starts with `+0x13c` = 0 and on which tick the routine first runs are unread (Medium).

- The raise. A corpse of maximum health 1 gives the Ghost `+0x96` = `+0x94` = 0 (`MAGIC-570`); its Units row gives
  movement byte `+0x4a` = 2 (`MAGIC-570`, `UNIT-191`).
- The tick. `L04397` loads the signed word `+0x94`; `test`, `jg L04563` at `L04385` sends health above 0 to the
  rest of the tick, where the executor is called (`MAGIC-TELEPORT-370`). Health 0 falls through: `+0x50` = 0
  (`L04557`), action `+0x54` = 0 (`L04558`). With stage byte `+0x13c` = 0 (`jne L16842` at `L04559`) it stores
  `+0x13c` = 1, calls `R0014`, halves `+0xbe`, loads `+0x6c` with the virtual `+0x6c` result minus 1 and sends
  `R0059(actor, 0, 0x409)`. Later ticks decrement `+0x6c` while it is above 0 (`jle L04102` at `L04101`).
- The count's end. With `+0x4a` above 1 (`cmp eax, 1`, `jle L13483` at `L04426..L04427`) it stores health
  0xfc18 (-1000, `L04398`); health at or below -10 (`cmp eax, -0xa`, `jg L04388`) then stores action 0x10
  (`L01710`) and calls `R0208`. Health 0 is a fixed point only for movement byte 0 or 1 (`HERO-ZERO-070`).
- Attack. The strike `R0246` tests the victim pointer, the attacker and reach, not the victim's health, and the
  resolver runs at any health (`AI-801`, `AI-641`); the reacquisition `R0004` partitions its candidates by signed health
  (`AI-360`). So until action 0x10 an ordered blow on the Ghost lands if the victim's `vt+0x2c` is nonzero (unread);
  whether an automatic pick takes it is not read
  here.

**Confidence.** High for the tick's branches and stores (window read whole to `L21536`). Medium for the first-tick
statement and the ordered-blow statement. Medium for the Ghost: the
movement byte 2 and the raise values are older claims' (High / Medium), the raise arm's tail and the stores of
`R0063` and `R0044` that run before the first tick are not re-read, and the count's length (the virtual `+0x6c`)
is not read. Medium for attack: the victim's `vt+0x2c` test in `R0001` is not read.

**Amends.** `MAGIC-570`: its zero-case sentence (the dying arm stores nothing) holds for movement byte 0 or 1 only; for
byte 2 the arm stores health -1000 at the count's end. **Extends.** `MAGIC-570`, `HERO-ZERO-070`, `UNIT-191`,
`HERO-196`.

**Amended.** EXP-0809. The Ghost of a body with maximum 1 takes this arm: row slot 33 is 12, so the first tick stores 11, eleven ticks count it to 0 and the thirteenth stores health -1000. The teardown called there runs `R0867`, which sets stage 5 at once.

### UNIT-225

Store census `evidence/n2/dispstores.tsv` over three zones (counts `evidence/derived/d1-n2-dispstores.tsv`): 2 stores at
`+0x40`, both in `L21534..L21535`; 2 at `+0x44`, both in the setters `R0011..L21495` (`L19559`, `L20872`),
none in `L21534..L21535`. Older claims used: `AI-801`, `AI-641`, `MAGIC-473`, `MAGIC-249`, `AI-869`.

- Path. A unit's blow reaches the resolver `R0265` through `R0246` with no roll before it; inside the resolver
  every branch after the null-block test reaches the tail at `L16253`, the roll changing only the damage terms
  (`AI-801`). A miss and a blow whose damage resolves to 0 take the same tail; the strike then subtracts the result, 0
  for such a blow (`AI-641`).
- Attacker fields. `R0416` returns 0 when the attacker's `+0x3c` is nonzero (`MAGIC-473`); a unit's `+0x3c` holds
  its Units row, stored by the builder (`MAGIC-249`), and `+0x14` its owning Player.
- Victim fields. With `R0416` 0 and attacker `+0x14` nonzero, the tail stores victim `+0x40` = attacker (`L04123`),
  and with attacker `+0x14` 0 it stores 0 (`L15021`); these are the census's two `+0x40` stores in the range. The
  range holds no store with displacement `+0x44`, so the victim's `+0x44` keeps its value.

**Confidence.** High for the census rows; the resolver's branches are `AI-801`'s read (listings of EXP-0650 and
EXP-0588), not re-read here. Medium for `+0x44` beyond the
range: the resolver's callees (`R0254`, `R1050`, `R0861`, `R0279`, `R0126`, `R0226`) lie outside it,
stores at displacements overlapping `+0x44` were not swept, and a whole-image `+0x40` census is `AI-869`'s, not
re-run. Scope: the first game's `rom.exe` only.

**Unknown.** Settle with the original: a unit strikes a high-defence victim; on a blow that leaves health unchanged,
record the attacker's `+0x3c`, `+0x14` and the victim's `+0x40`, `+0x44` before and after.

**Amends.** None. **Extends.** `AI-801`, `MAGIC-473`, `AI-546`, `HERO-205`, `MAGIC-455`, `AI-869`.

## Weapon removal residue in the attack modifier (EXP-0700)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-230 | Removal: +0xe6 -= +0x52 always; class 10+ equip set +0xe6 = +0xa8, +0xa8 - +0x52 stays; +0xf4/+0xf5 restore if class, +0x60/+0x61 match. | High / Medium | ● active | [EXP-0700](../experiments/EXP-0700-rom1-div-fresh3-c/) |

### UNIT-230

Composed from committed listings and two store censuses. Listings: EXP-0495 `evidence/equipment.txt` (`Weapon::Equip`
`R0850` and the removal `R0853` to `ret 4` at `L21537`, whole), EXP-0375 `evidence/disasm-spellbook.txt` (the
effect arms of `R0843` holding `L21538`, `L21539`, `L21540`). Censuses: `evidence/n1/dispstores.tsv`,
`evidence/n2/dispstores.tsv`; counts `evidence/derived/d1-counts.tsv`. Older claims used (`older-claims.tsv`):
`SAV-HUMEQUIP-447`, `ITEM-254`, `ITEM-WEAPCOL-021`, `SAV-EQUIPORDER-552`, `ITEM-310`, `ITEM-EFFKEY-147`,
`ITEM-EFFARM-146`, `UNIT-197`, `SAV-HUMFOLD-446`.

- Class read. Equip and removal each read the weapon's class as the dword that `R0476(5)` returns for the object
  at `weapon+0x3c+8` (equip: compare at `L17762`; removal: call `L21541`, compare at `L21542`).
- Equip, `+0xe6`. `cmp [ebp-4], 0xa` at `L17762` with `jl L17770` at `L07868`: class below 10 adds the word
  `weapon+0x52` (`L21543..L21544`). Classes 11 (`jne L17767` at `L17763` not taken, then `jmp L17769` at
  `L21545`), 12 and every other class from 10 up (`cmp [ebp-4], 0xc` at `L17767`, `jne L17769` at `L21546`)
  reach `L17769`, which loads the word at actor `+0xa8` (`L04522`, actor = `[ebp+8]`) and stores it into actor
  `+0xe6` (`L04523`), then `+0xb6` = 0 (`L09280`).
- Removal, `+0xe6`. Every arm reaches `L21547`: `+0xe6` = `+0xe6` - word `weapon+0x52` (`L21548..L21549`, 16-bit
  wrap), `+0xb6` = 0 (`L04199`), as `SAV-HUMEQUIP-447` reads.
- Removal, damage. `cmp [ebp-4], 0xa` at `L21542` with `jl L21550` at `L21551`: class below 10 subtracts byte
  `weapon+0x60` from `+0xf4` (`L21552..L21553`) and `weapon+0x61` from `+0xf5` (`L21554..L21555`), the word
  `weapon+0x6a` from `+0xfe` (`L21556..L21557`), and stores 0 into `+0xfb`, `+0xf9`, `+0xfa`
  (`L21558`, `L21559`, `L21560`). Class 11 (`cmp [ebp-4], 0xb` at `L21561`, `jne L21562` not taken) and class
  12 (`cmp [ebp-4], 0xc` at `L21562`, `jne L21563` not taken) subtract `weapon+0x60`/`+0x61` from `+0xf9`/`+0xfa`
  and store `+0xfb` = 0; class 10 and above 12 store no damage byte. Equip adds the same two bytes into `+0xf4`/`+0xf5`
  only for class below 10 (`ITEM-254`), so the pair returns to its value before equip (8-bit wrap both ways) when the
  weapon bytes and the class read the same at both times.
- Residue. For class 10 and up, the value of `+0xe6` before equip is lost at equip, and after removal `+0xe6` holds the
  actor's `+0xa8` word at equip time minus `weapon+0x52`, plus whatever effect arms added between the two calls. For
  class below 10 `+0xe6` is restored. The element triple `+0xf9..+0xfb` is zeroed whatever an armour had set (class
  below 10; `ITEM-310`) or `+0xfb` is zeroed and `+0xf9/+0xfa` are reduced by the weapon bytes (class 11 and 12).
  `+0xf4`/`+0xf5` restore when the class and weapon bytes `+0x60`/`+0x61` read the same at equip and removal.
- Other direct writers (census of stores at every start that overlaps the fields: `0xe3..0xe7`, `0xf1..0xf5`).
  In `L06029..L15031` (N1): `+0xe6` at `L21538`, `L04523`, `L21544`, `L21549`; `+0xf4` at `L21539`,
  `L21564`, `L21553`; `+0xf5` at `L21540`, `L21565`, `L21555` (4, 3, 3 in `d1-counts.tsv`); no store at
  `0xe3`, `0xe5`, `0xe7`, `0xf1..0xf3`; the word stores at `0xe4` and `0xf2` there cover `+0xe4..+0xe5` and
  `+0xf2..+0xf3` only. Outside it (N2): three byte stores of constants at `+0xe5`, `+0xe6`, `+0xe7` in `L21566..`
  (`L21567`, `L21568`, `L21569`), whose object is then zero-filled with 0x271 dwords from `+0xe8` (`rep stosd`
  at `L13674`, EXP-0553 `fL21570.txt`), a larger object than an actor block at these offsets, classed by that
  shape; 24 dword stores at `+0xe4` and 20 at `+0xf4`, all below `L17286` (screen and view code by address), none
  read; a dword at `+0xe4` covers `+0xe6` and a dword at `+0xf4` covers `+0xf4/+0xf5`, so the exclusion rests on the
  address only (Medium); and one
  byte store at `+0xf4` in the allocator `R1568` (`L21571`).
- The effect arms. `L21538`, `L21539`, `L21540` add the scaled amount `[ebp-0x10]` with a plain `ADD` (word for
  `+0xe6`, byte for `+0xf4`/`+0xf5`), no clamp (EXP-0375 listing); apply passes multiplier +1 and removal -1
  (`ITEM-EFFARM-146`), so an effect removed with the amount it was applied with leaves no residue.

**Confidence.** High for the arms, operands and branches cited, read from whole committed bodies, and for the census
rows (linear decode of `.text`, 554587 instructions; EN and RU are one image, `d1-counts.tsv`). Medium for "no other
writer": the census sees only encoded displacements; the block builder `R0844` reaches `+0xe6` through a `lea`
(`UNIT-197`), the serializer and block copies do not encode the offsets, the owners below `L17286` are classed by
address, and the scaling of the effect amount between apply and removal is not read.

**Unknown.** Settle with the original: equip a class-11 weapon (the `Flame Thrower`, `ITEM-WEAPCOL-021`) on a hero,
read `+0xa8` and `+0xe6`, remove it and read `+0xe6` again; repeat with a sword and compare `+0xe6`, `+0xf4`, `+0xf5`
before equip and after removal.

**Amends.** None. **Extends.** `SAV-HUMEQUIP-447` (the residue value and the damage arms of the removal), `ITEM-254`,
`ITEM-EFFARM-146`.

## The book mask on a creature's and a person's drawable (EXP-0700)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-231 | Drawable +0x1c: book mask only with a book (+0x140), bit 0x400000; creature keeps 0; 25/51 sender sites push the bit among 8 prior instructions. | Medium | ● active (amended) | [EXP-0700](../experiments/EXP-0700-rom1-div-fresh3-c/) |

### UNIT-231

Listings: EXP-0402 `evidence/static/d-server.txt` (the sender `R0059`) and `evidence/static/r-client-state.txt`
(the client receiver in `R0509`). Census: `evidence/n1/pushes.tsv` (push immediates of the 8 instructions before
each rel32 call of `R0059`); counts `evidence/derived/d1-counts.tsv`. Older claims used (`older-claims.tsv`):
`TAVERN-035`.

- Sender. `cmp dword ptr [edx + 0x140], 0` at `L21572` with `jz L21573` at `L21574`: an actor whose `+0x140` is
  0 skips the arm. Otherwise `and eax, 0x400000` on the mask argument `[ebp+0x10]` (`L21575..L21576`) with
  `jz L21573` at `L21577`; with the bit, `R2254` runs on the book (`L21578..L17072`) and its result is
  pushed with `0x400000` to `L03694` (`L21579..L17073`). The book-mask routine ORs `1 << id` for occupied slots
  (`TAVERN-035`).
- Receiver. `and edx, 0x400000` on the record word `[ecx+0x14]` (`L21580..L21581`) with `jz L21582` at
  `L21583`; with the bit, the next record dword is stored to drawable `+0x1c` (`L21584..L17074`). The base
  constructor `L17075` stores 0 (`TAVERN-035`).
- Creature. Unit initialization stores `actor+0x140` = 0 (`L17057`, `TAVERN-035`), so a creature with no book never
  takes the arm and its drawable `+0x1c` keeps 0. Person: a person's drawable can follow the book after a teaching or
  a LOAD in an update that carries the bit (inferred from `TAVERN-035`'s teach arm; not read here).
- Which calls carry the bit. The 51 rel32 sites of `R0059` split by the immediates pushed among the 8 preceding
  instructions (not matched to the mask argument): 25 sender call sites push an immediate holding bit `0x400000`
  (`0xffffffff` or `0xbf7fff7f`), 17 push only immediates without it (`0x1f001304`, `0xa08000`, `0x409`, `0x80`,
  `0x20`, `9`, `4`, `2`, `1`); the mask may come from a register; and 9 push no immediate other than 0 (`L03270`,
  `L03228`, `L03249`, `L03261`, `L03262`, `L03263`, `L03264`, `L12994`, `L12995`), their mask coming
  from a register.

**Confidence.** High for the two arms (branches and stores cited from committed listings). Medium for the writer set
(`TAVERN-035`: constructor and receiver only, aliases and bulk copies open), for "a creature keeps 0" (no census of
`+0x140` writers for creatures here, and the record bit set by `L03694` is not read), and for the split of call
sites: a pushed immediate is taken as the mask argument by its position, which is not checked against each call's
argument order, and the 9 register masks are not traced.

**Unknown.** Settle with the original: open the inspection card of a creature and of a mage hero after a LOAD and after
a teaching, and read drawable `+0x1c` of each with a memory read of the client object.

**Amends.** None (the clause "a creature keeps 0" is narrowed by UNIT-312). **Extends.** `TAVERN-035` (the arm skipped without a book; the call-site split).

**Amended.** UNIT-312: a creature built with its class name whose Units entry lists Spell 1, or of type 0x47 or
0x48, holds a book at `+0x140`; "a creature keeps 0" holds only for a creature without one.

## The script cast actor's `+0x1c` and `+0x3c` (EXP-0704)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-236 | A script cast actor (`R0914`) gets `+0x1c` = 0 from `R1624`, which the base constructor `R0923` calls, and `+0x3c` = 0 at `L06151` (Medium: `R0185` unread here); no other such store was found. | High / Medium / Unknown | ● active | [EXP-0704](../experiments/EXP-0704-rom1-magic-1/) |

### UNIT-236

Listings `experiments/EXP-0704-rom1-magic-1/evidence/n1/listings/w-R0914.txt` (the builder to `ret 0x10` at
`L21820`), `evidence/n2/listings/w-R0923-0.txt` to `w-R0923-2.txt` (the chain `R0923..R0901`),
`evidence/n3/listings/w-R0901.txt` (the Unit constructor to `ret` at `L21821`); tables `evidence/n1/dispstores.tsv`,
`evidence/n2/entries.tsv`, `evidence/n2/rets.tsv`, `evidence/n3/callers.tsv`; counts in `evidence/derived/d1-counts.tsv`.
Root: EN `rom.exe`, SHA-256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`; the RU file is the same
image (`rom_exe_ru_equals_en` 1), so EN/RU agreement is not a second witness. Older claims used: `AI-927`, `AI-926`,
`MAGIC-235`, `MAGIC-241`, `UNIT-169`, `ITEM-162`, `ITEM-EQUIP-006`, `HERO-216`, `AI-925`.

- Chain. The builder allocates the object (`L21822`) and calls the Unit constructor `R0901` (`L06031`), which
  calls the base constructor `R0923` (`L06038`) and the initialiser `R0185` (`L00495`). `R0923` keeps
  `this` in `[ebp-0x18]` (`L21823`), reloads it into `ecx` (`L21824`) and calls `R1624` (`L18104`) before its
  `ret` at `L21825`. `R1624` stores word `[this+0x18]` = 0 (`L21826`), dword `[this+0x1c]` = 0 (`L21827`) and
  `[this+4]` = 0 (`L21828`) and returns at `L21829`. The initialiser stores `[eax+0x3c]` = 0 at `L06151`
  (`MAGIC-241`); the initialiser `R0185` is in no window of this experiment, so that store is one row of
  `evidence/n1/dispstores.tsv` and its base register and call path come from `MAGIC-241` (Medium / Unknown).
- Census. Over the zones `R0914..R0075` and `R0923..L21830` the displacement sweep lists two stores at
  `0x1c` (`L21827`; `L21831`, a copy `mov eax, [edx+0x1c]` / `mov [ecx+0x1c], eax` in `R1134`) and two at
  `0x3c` (`L21832`, a byte store in `L02077`; `L06151`). `R1134` has two rel32 sites, `L09035` and
  `L21833`, neither in the builder or in `R0901`. The builder's own `0x1c` operands are frame locals
  (`[ebp-0x1c]`).
- After construction. The builder's other calls are `R0292`, `R0289`, `R0462`, `R0463`, `R0915` and
  `R0464`; `R0901` also calls `L18410`, `R1044` (twice), `R0977`, `R0844`, `R1545` (twice),
  `R0473` and `R1687`. The Unit `vt+0x54` target only returns (`ITEM-EQUIP-006`); the humanoid `vt+0x54`
  `R0978` is the `+0x1c` writer `HERO-216` reads, on another vtable. `AI-927`'s store at `L18413` lies in the
  class setup `R0184`, which the builder does not call.

So a script cast actor holds `+0x1c` = 0 (High / Medium) and `+0x3c` = 0 (Medium) when the builder returns, unless a callee listed above
writes either through a form the displacement sweep does not see.

**Confidence.** High for the chain, the `+0x1c` store and its base register (named instructions in the whole window
`w-R0923-0`, `L21824..L21829`) and for the census over the two zones. Medium for the `+0x3c` store at `L06151`
(`R0185` is not read here; its base register and call come from `MAGIC-241`, Medium / Unknown). Medium for "no other store reaching it": the callees listed under "After construction"
are not read, and a store through a register-indexed or block-copy form is outside the sweep.

**Unknown.** Whether any of the five cast entries of `AI-925` runs in a mission with computer casters: this experiment did not search for them; the
population searched is `AI-925`'s (rel32 sites and image dwords). Settle with the original as `AI-925` and `AI-927` name: break at `L14677`, `L18397`,
`L14681` and `L14679` in a mission with computer casters, and read `actor+0x3c` and `actor+0x1c` of a script cast
actor after `R0914` returns.

**Amends.** `AI-927`: its Unknown on `actor+0x3c` and `actor+0x1c` of a script cast actor is answered for the
builder's return (`+0x1c` High / Medium; `+0x3c` Medium); its store at `L18413` is not on the builder's path (an Amended line there).
**Extends.** `MAGIC-235`, `UNIT-169`.

## The mana floor of a map-placed unit at placement (EXP-0705)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-239 | The type-6 spawner calls the derive (`L04446`) before it stores the owner (`L06024`); with `+0x14` = 0 the floor `+0xa0` is maximum mana `+0x9c` at that call. The loader's loot setup can derive again with the owner set (Medium). | High / Medium | ● active | [EXP-0705](../experiments/EXP-0705-rom1-magic-2/) |

### UNIT-239

Listings `evidence/n3/listings/w-L15909.txt`, `w-L21875.txt`, `w-L21876.txt`, `w-R0501.txt`, `w-R0497.txt`;
`evidence/n4/listings/w-R0923.txt`, `w-R0901.txt`, `w-R0902.txt`, `w-L21877-0.txt`, `w-L21877-1.txt`
(`L21877..L21878`, 279 instructions; the chain stops at the range end). Censuses `evidence/n2/callvt.tsv`,
`evidence/n2/dispstores.tsv`, `evidence/n3/dispstores.tsv`, `evidence/n4/dispstores.tsv`. Older claims: `MOVE-120`,
`UNIT-PLACE-034`, `UNIT-PLACEFRONTIER-099`, `UNIT-DERIVE-003`, `HERO-MP-006`, `HERO-194`, `AI-968`, `MOVE-142`,
`SAV-726`, `UNIT-236`, `HERO-HP-072`, `UNIT-PLACERESIST-087` (`older-claims.tsv`). The spawner's extent
`R0151..L14132` is `MOVE-120`'s read (it read the spawner whole); the order below is by address, and the span
`L21878..L21876` is not windowed in this experiment.

- Owner. The spawner reads the element's word `+0x14`, calls `R0425` on `[L00380]` and keeps the result in
  `[ebp-0x14]` (`L02121..L21879`); a zero result takes the warning path (`cmp [ebp-0x14], 0` / `jne L13864`).
- Construction. The Unit path calls `R0501` (`L02317`), whose head calls the base constructor `R0923`
  (`L21880`). The Human path calls `R0497` (`L02316`, `L02314`, `L02315`), which calls `R0902`
  (`L00506`), which calls `R0901` (`L00504`), which calls `R0923` (`L06038`). `R0923` stores
  `[this+0x14]` = 0 at `L06039` after installing its vtable (`L09024`). The displacement census finds no store at
  `0x14` in `R0501..L21881`, `R0497..L21882` or `R0902..R0876`; in `R0923..R0501` it lists
  `L06039` and three stores in other routines of that range (`L09026`, `L09030`, `L09028`, not attributed here).
- Between construction and the derive. The chain window `L21877..L21878` holds no operand at displacement `0x14`
  with an actor base; its calls are the constructors, allocation `R1147`, the element helpers `R0496`,
  `R0500`, the name routine `R0498`, `__ftol` `R0279`, string helpers `L18410`, `R0906`, `R1687`,
  `R0567`, the warning `R0422` and the deleting call `vt+4` at `L21883`. The census of `R0128..L16573`
  lists one call through a `+0x50` slot, `L04446`, whose receiver is `[ebp-0x18]`, the constructed actor
  (`L21875..L04446`).
- After the derive. `L06024` stores `[ebp-0x14]` at `[actor+0x14]` after the global-list call `L01792`
  (`L21876..L06024`); the census lists no other `0x14` store in the spawner.
- The derive. `vt+0x50` is `R0836` for a Unit and `R0280` for a Human (`MOVE-120`). With `actor+0x14` zero,
  `R0836` stores `+0xa0` = `+0x9c` (`L12589`) and with it non-zero `+0x9c` x `[+0x14]+0x58` / 100 (`L12588`)
  (`UNIT-DERIVE-003`); the Human derive has the same two arms (`HERO-MP-006`, `L03906..L18533`, `AI-968`). The
  fields read are maximum mana `+0x9c` and, through `+0x14`, `Player+0x58`; no roster record or class field.
- So at the spawner's derive call a placed unit's floor is its maximum mana. The loader runs further steps after the
  spawner returns: the structure setup and the loot setup `R0461`, which calls the actor's `vt+0x3c` at `L04684`
  for an item with a nonzero equip selector; a Human's chain reaches the weapon's `R0850`, which calls `vt+0x50` at
  `L04009` (`UNIT-PLACEFRONTIER-099`, Medium). The owner is stored by then, so such a derive takes the scaled arm.
  `HERO-HP-072` already read the derive running inside the template build and again at `L04446`, and
  `UNIT-PLACERESIST-087` places the resistance overrides after the re-derivation. The floor of a unit with an equipped
  weapon after load is therefore not shown to be maximum mana. Other later derives: the start's `0x46` subtype-3
  command runs `vt+0x50` for the sending player's list (`MOVE-142`, `SAV-726`) and a load bucket change in `R0451`
  (`L08234`) calls it (`UNIT-DERIVE-003`). A computer Player sends no such command in the read paths.

**Confidence.** High for the spawner's order (owner lookup, construction, the derive call, the owner store) and the
base constructor's zero store, each a listed instruction. Medium for the derive's null arm (`L12589`,
`UNIT-DERIVE-003`'s read) and the Human arm (`HERO-MP-006`'s read), for the absence of a `+0x14` store in callees not
covered by the census (`R0184` reached from `L00493`, `R0656` past `L21882`, `R0498`), for the span
`L21878..L21876` (unread here; `MOVE-120` read the spawner whole) and for every later derive (older claims' reads);
the floor after load for a unit with an equipped weapon is Medium at best.

**Unknown.** Settle with the original: load an installed map with a computer-owned unit that has maximum mana above 1;
record `actor+0xa0`, `+0x9c` and `+0x14` after load and after the first group pass, for a unit with no equipped item
and for one with a weapon, and the same for a unit of the human Player after the start command.

**Amends.** `AI-968`: the derive at the spawner's call runs with `+0x14` zero, so its floor there is maximum mana, not
the constructor default 95 percent; the loader's loot setup can derive again with the owner set
(`UNIT-PLACEFRONTIER-099`, Medium), so the floor of a unit with an equipped weapon after load is not shown to be
maximum mana.
**Extends.** `MOVE-120`, `UNIT-DERIVE-003`, `HERO-194`.

## Client caster facing and class field during a cast (EXP-0707)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-245 | Arm 0x86 (`L03098..L07982`) and action-8 arm `L02712` of `R0548` store no `+0x6c`, and the virtual slots they call are unread; four other driver arms set it. A client caster in a cast keeps its prior `+0x6c` in the code read. | Medium | ● active (amended) | [EXP-0707](../experiments/EXP-0707-rom1-magic-4/) |
| UNIT-246 | The `+0x20` store `L03226` in arm 0x86 writes the new 0x14c-byte record built by `R0609` (message byte `+0xc`), not the caster; HERO-188 already lists it among the projectile-record stores; the caster value at ShootDelay is Unknown. | High / Unknown | ● active | [EXP-0707](../experiments/EXP-0707-rom1-magic-4/) |

### UNIT-245

Stores `evidence/n2/dispstores.tsv`, `evidence/n3/dispstores.tsv`; counts `evidence/derived/d1-counts.tsv`. Older
claims and their committed listings: `MAGIC-693` (EXP-0706 `w-R0548-0.txt`, `-1.txt`, `-2.txt`), `MAGIC-262`
(EXP-0502 `cast-message.txt`), `MAGIC-261`, `ANIM-109` (EXP-0432 arm-0x86 listing).

- Census. Displacement-0x6c stores in `L17150..L17151`: 1 (`L02537`), outside arm 0x86. In
  `L21999..L13700`: 8, of which four in `R0548` (`L02533`, `L02534`, `L02535`, `L02536`); `L13631`
  writes the new record of the producer `R0620` from caster `+0x6c`; three in `R0558`
  (`L13256`, `L13622`, `L13445`). Displacement-0x85 stores in `L17150..L17151`: 6, none in
  `L03098..L07982`.
- Action 8. `MAGIC-693` reads the arm at `L02712` (table index 7). Its instructions `L02712..L22000` hold no
  `+0x6c` store and leave by `L22001 jmp L22002`, `L22000 jmp L22002` or `jne L02500`; `L02500..L22003`
  stores `+0x70` and jumps to `L22002`, past the store at `L02536`. The tail from `L22002` holds no `+0x6c` store
  (EXP-0706 `w-R0548-1.txt`, `w-R0548-2.txt`).
- So in the arms read the drawn facing keeps the value the previous action's arm wrote (byte `+0x85` at `L02534`
  or `L02535`, `+0xbc >> 4` at `L02536`, `+0x85` at `L02533`).

**Confidence.** Medium: the arms read hold no store, but 148 displacement-0x6c stores outside the zones are not classified, base registers are not traced, the action-8 arm calls three virtual slots whose bodies are unread (`L02719` `vt+0x60`, `L02722` and `L22004` `vt+0x5c`) as does the driver entry (`vt+0x50`, `L02575`, `MAGIC-693`), so a `+0x6c` store inside them is not excluded, no arm read tests for a target, and whether the server sends a facing message before a no-target cast is
not read. Read in the EN `rom.exe`; the RU `rom.exe` has the same SHA-256 (`d1-counts.tsv`, `rom_exe_ru_equals_en`), which is not a second witness.

**Unknown.** Settle with the original: cast a no-target spell from a client caster facing a known direction and record
`+0x6c` and `+0x85` on each frame from the `0x86` message to the end of action 8.

**Amends.** None. **Extends.** `MAGIC-693`, `MAGIC-262`, `MAGIC-261`.

**Amended.** By `UNIT-251`: in one EN run the client caster kept `+0x6c` and `+0x85` from the 0x86 arm hit to the end of action 8 in 2 Fire Ball and 6 Heal casts and for 204 logged frames of Lightning (probe limit reached); a turn before the hit in one Fire Ball cast changed both.

### UNIT-246

Listing `evidence/n3/listings/w-L03098.txt`; stores `evidence/n2/dispstores.tsv`; counts
`evidence/derived/d1-counts.tsv`. Older claims: `MAGIC-262`, `MAGIC-261`, `HERO-188`, `HERO-190`, `ANIM-117`, `ITEM-136`, `ALM-CLS-054` (`older-claims.tsv`).

- `L05319 push 0x14c`, `call R0747` allocates; a nonzero result is constructed by `R0609` (`L03002`) and
  kept at `[ebp-0xa44]` (`L22005..L22006`). `L03226 mov [ecx+0x20], eax` stores the zero-extended byte
  `+0xc` of the message record `[ebp-0xa3c]` (`L22007..L22008`) into that new object. The arm is entered only when
  the type table `[L02822]` holds an entry for that byte (`L05318..L03012`).
- Census. Displacement-0x20 stores: 85 in the zones of pass N2 and 680 outside them. `L02143` (hero creation,
  `MAGIC-262`) and `L05372` (the producer's new record, `MAGIC-261`'s window) are among the 85.

**Confidence.** High for the `L03226` store and its object. The caster `+0x20` writers are listed at `HERO-188` (High / Medium: creation, force, the 17 arms of `R0551`, virtual init, base copy; 10 call sites of `R0551`); the 85 and 680 are stores of displacement 0x20 of any object and are not reduced by base register. Unknown: the value at ShootDelay after an equipment change (`ANIM-117`: equipment does not re-select a placed human's class when no `+0x18c` bit 0 is set; `HERO-190`). Read in the EN `rom.exe`; the RU `rom.exe` has the same SHA-256 (`d1-counts.tsv`, `rom_exe_ru_equals_en`), which is not a second witness.

**Unknown.** Settle with the original: change a mage's weapon, then cast; record the drawable's `+0x20` at the
equipment message, at the cast message and at ShootDelay.

**Amends.** None. **Extends.** `MAGIC-262`, `HERO-188` (this card re-reads its `L03226` entry).

## Status-bar pass cell walk and its admission tests (EXP-0708)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-248 | Bar pass reads grids `+0x94`, `+0x8c`, `+0x90`; in loop `L22054..L22055` tests only non-null, `+0x7c`, and `+0xaa0`/`+0x78` for `+0x8c`/`+0x90`; they draw when selected or Show Health with `+0x78` = 0. Corpse/hidden CUnits sit `+0x9c`. | High / Medium | ● active | [EXP-0708](../experiments/EXP-0708-rom1-magic-5/) |

### UNIT-248

Listings `evidence/n3/listings/w-L22054-multi.txt` (57 instructions, `L22054..L22056`) and
`evidence/n2/listings/w-L22057.txt` (69, `L22057..L22055`); stores `evidence/n3/dispstores.tsv`; counts
`evidence/derived/d2-counts.tsv`. Older claims: `TERR-225`, `TERR-SPR-048`, `ANIM-REGISTER-083`, `ANIM-CATEGORY-084`,
`ANIM-157`, `AI-773` (`older-claims.tsv`).

- Cell walk in `R0379`: the row local `[ebp-0x88]` is incremented and the pass leaves at `jge L22058`
  (`L22059`) once it reaches view `+0x68` + 7; for each row the column `[ebp-0x74]` runs from view `+0x64` + 2 down
  while not below −3 (`cmp dword ptr [ebp - 0x74], -3`, `jl L22060` at `L22061`, `L10859`). The cell index is
  (row + 3) × (`+0x64` + 6) + column + 3 (`L22062..L22063`); the pass loads that cell of `+0x8c`, `+0x90` and
  `+0x94` (3 loads, `d2-counts.tsv`) and a dword from grid `+0xc0` at index (row + 4) × (`+0x64` + 8) + column + 4
  (not read further). The row's start value is set before the window.
- Tests, in order, for each cell: `+0x94` object non-null (`L22064`, `je L22065`) and `+0x7c` nonzero
  (`L22066`, `je L22065`), then `vt+0x30` (`L07856`); `+0x8c` object non-null (`L22065`, `je L22067`), then
  `+0x7c` nonzero (`jne L22068` at `L13348`) or view `+0xaa0` nonzero (`L22069`, `je L22067`) and `+0x78`
  zero (`L22070`, `jne L22067` at `L13349`), then `vt+0x30` (`L10323`); `+0x90` the same (`L22067..L13351`,
  call `L10324`). No other compare sits between the loads and the calls in these two windows; the setup
  `R0379..L22054`, the draw `vt+0x30` and the call `R0373` are not read.
- Composed with registration (`ANIM-REGISTER-083`, `ANIM-CATEGORY-084`, High): a CUnit enters `+0x8c` only while its
  stage byte `+0x15a` is below 2 and bit 0x80 of `+0x18c` is clear, else `+0x9c`, which this pass does not read; a
  CAirUnit enters `+0x90` with neither test; registration needs `+0x4c` nonzero. A corpse CUnit (stage 2 or more) and a
  CUnit hidden by client opcode 0x74 (`ANIM-157`) get no bar, selected or not. An air unit's stage and hidden bit do not
  keep it out of `+0x90`.
- `+0x78` writers: 7 non-stack stores in `L17150..L17151` and `L17152..L21999` (constants 0, 2, 1, 0 at
  `L10312`, `L22071`, `L22072`, `L22073`; registers at `L22074`, `L22075`, `L10597`) and 128 outside;
  their routines are not read.

**Confidence.** High for the walk, the order of the tests and their branches, read as instructions, and for the
registration tests at `ANIM-CATEGORY-084`'s grade. Medium for what `+0x78` means: its writers are listed and not read,
so which units are hidden from Show Health by it (fog, garrison) stays open; `AI-773` holds the same Medium. Medium
for the absence of a fog, owner or class test outside the two windows (the setup `R0379..L22054`, `vt+0x30` and
`R0373` are not read). Unknown
whether a garrisoned unit stays registered. Read in the EN `rom.exe`; the RU `rom.exe` has the same SHA-256
(`d1-counts.tsv`), which is not a second witness.

**Unknown.** Settle with the original: with Show Health on, record which bars draw for a dying CUnit, a corpse, a unit
under fog, a unit inside a structure and a flying unit, with each one's `+0x78`, `+0x15a` and `+0x18c`.

**Amends.** None. **Extends.** `TERR-225` (the cell walk and the `+0x94` test), `ANIM-CATEGORY-084`, `AI-773`.

## Client caster `+0x6c` and `+0x85` through a cast in a run of the original (EXP-0709)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-251 | EN run: client caster `+0x6c`, `+0x85` constant from the 0x86 hit to the end of action 8 in 2 Fire Ball and 6 Heal casts; Lightning for 204 logged frames; a turn before the hit changed both once. | High / Medium | ● active | [EXP-0709](../experiments/EXP-0709-rom1-runs-magic/) |

### UNIT-251

Run: EXP-0709 launch 4 (setup as `MAGIC-726`: owner save `game0069.sav` copied as `game7094.sav`, main-menu LOAD,
casts by click). Derived table `evidence/derived/l4/client.tsv` (generator `evidence/scripts/l4.py`). Probes: arm 0x86
`L03098` (a hit marks the message), action-8 arm `L02712` (`esi`, `+0x6c`, `+0x85`, `+0x94`, `+0xa4`), and for the
second Fire Ball the driver entry `R0548` filtered on `ecx` equal to the caster's client object (one object, C1,
was the only one seen at `L02712`).

- Fire Ball 1, cell (47, 33) from (41, 33), the same direction as the caster's previous facing: `+0x6c` 20 and `+0x85`
  4 on all 12 action-8 frames (`+0x94` 0 to 11, `+0xa4` 12).
- Fire Ball 2, cell (41, 26): at the driver, `+0x6c` 20 and `+0x85` 4 before the click; then `+0x85` 0 and `+0x6c` 19,
  18, 17, 16 on four frames with `+0x94` 1 to 4; then the 0x86 hit, and on all 12 action-8 frames `+0x6c` 16, `+0x85`
  0. Driver frames after action 8 kept 16.
- Heal (6 casts at a unit to the west): `+0x6c` 12, `+0x85` 12, `+0xa4` 20 on all 72 action-8 frames. Lightning (at a
  unit to the west): `+0x6c` 12, `+0x85` 12, `+0xa4` 36 on the 204 frames logged (probe limit 300 reached).

**Confidence.** High for the values on the frames logged in this run. Medium as a rule: one caster, three directions,
no-target casts only for Fire Ball. That `+0x6c` is a facing is suggested by 20, 16 and 12 for east, north and west
targets; the meaning is not read from code here.

**Unknown.** The `vt+0x5c`/`vt+0x60` bodies named by `UNIT-245`; a cast whose 0x86 message arrives during the turn.

**Amends.** `UNIT-245`: its run Unknown is answered for one client caster: no change of `+0x6c` or `+0x85` from the
0x86 hit to the end of action 8; in one Fire Ball cast the turn before the message changed both.

## Building at the HP threshold, structure construction routes and the dead-list container word (EXP-0711)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-258 | Strike `R0563` stores only Building `+0x42` after `R0653` returns; when damage reaches HP the resolver first releases the world `+0x10` entries whose Position word `+2` matches (`R1146`), unread callees apart | High / Medium | ● active | [EXP-0711](../experiments/EXP-0711-rom1-sim-static/EXP-0711.md) |
| UNIT-259 | Rel32 sites of the Building constructors (`MAGIC-528`) lie in routines reached from four load-time start routines by nearest-call-target heuristic; the three wrappers occur as image dwords only in `.data`; no play-time route found | Medium / Unknown | ● active | [EXP-0711](../experiments/EXP-0711-rom1-sim-static/EXP-0711.md) |
| UNIT-260 | Dead-list word `[[L00285]+0x14]+0xc`: the game data load stores a list or 0 at `L22079` (base register not read to be the session object); phase 12 tests it; Ghost differences are as published | Medium | ● active | [EXP-0711](../experiments/EXP-0711-rom1-sim-static/EXP-0711.md) |

### UNIT-258

Listings `evidence/n3/listings/w-R0563.txt` (70 instructions, `R0563..L22082`, to `ret`) and
`evidence/n2/listings/w-R0653.txt` (81, `R0653..L22081`, to `ret 8`); counts `evidence/derived/d1-counts.tsv`.
Older claims: `UNIT-STRUCTDAMAGE-064`, `UNIT-STRUCTSTOP-066`, `UNIT-STRUCTDELIVERY-065`, `UNIT-AREAHP-073`,
`UNIT-T9LIFE-111`, `SAV-1458`, `SAV-1163`, `SAV-1164`, `MAGIC-539` (`older-claims.tsv`).

- Strike body. The one store whose base is not `ebp` or `esp` is `mov word ptr [ecx + 0x42], ax` at `L22083`
  (`n3_w R0563_stores_not_ebp_esp_based` = 1). It follows the resolver call `L22084` and precedes the notify call
  `L03108` (`R0561`), taken unless `[ebp-8]` is nonzero and the new HP word is -10 or below
  (`L22085..L22086`). The body's other call is `R0247` (`L07094`). No call in the body reaches a destructor
  or a Player routine by its target address; `R0247` and `R0561` are not read here.
- Resolver body. No store with a base other than `ebp` or `esp` (`n2_w R0653_stores_not_ebp_esp_based` = 0). After
  the damage `d` is formed and `cmp dword ptr [ebp - 4], 0` / `jg` at `L22087` keeps a positive `d`, the signed
  word `this+0x42` is compared (`cmp dword ptr [ebp - 4], edx` at `L22088`, `jl L22089`): `d` below HP returns
  `d` with no further call. Otherwise `L19179` and `L19180` start a walk over `[[L00285]+0x14] + 0x10`
  (`add ecx, 0x10` at `L22090`); for each entry, `R1146` is called on `this+0x10` with the entry's `+0x10`
  (`L22091..L22092`), and a nonzero result calls `L12560(entry)` on the same list (`L19177`); `L19181`
  advances (`L19184`). The function returns `d` (`L22089`).
- Order on a physical strike whose damage reaches HP: the release of the matching list entries, then the HP word
  store `HP - d` (no clamp, `UNIT-STRUCTDELIVERY-065`), then the conditional notify. The effect consumer `R0564` clamps a
  negative HP to 0 instead (`UNIT-AREAHP-073`, not re-read). The Building record is not freed in these bodies
  (`UNIT-STRUCTSTOP-066`), and a destroyed structure persists in saves with HP 0 and its footprint cell's block rows
  (`SAV-1163` High / Unknown, `SAV-1164` Medium).

**Confidence.** High for the stores, compares and call order of the two bodies, each read to its return. Medium for
"no other field changes" as a statement about the whole hit: the callees `R0247`, `R0561`, `L19179`,
`L19180`, `L19181`, `L12560` and `R1146` are not read here (`R1146` is `MAGIC-539`'s compare), so an owner
count changed inside a callee is not excluded.

**Unknown.** Whether any count of the owning Player changes when a Building reaches HP 0. Settle with the original:
destroy one Building of a computer Player in a mission and compare the Player's structure count fields and the result of a
script owner-count check before and after.

**Extends.** `UNIT-STRUCTSTOP-066`, `UNIT-STRUCTDELIVERY-065`, `UNIT-STRUCTDAMAGE-064`. **Amends.** `SAV-1458`: the
release loop it read only at its calls is read whole here; its key compare is `R1146`, one word. Root: EN
`rom.exe`; the RU image has the same SHA-256.

### UNIT-259

Census `evidence/n1/callers.tsv`, `evidence/n2/callers.tsv`, `evidence/n2/dwordrefs.tsv`, `evidence/n3/entries.tsv`;
counts `evidence/derived/d1-counts.tsv`. Older claims: `TERR-240`, `MOVE-184`, `TERR-STRUCT-211`, `MAGIC-528`.

- rel32 sites of the Building constructors (`MAGIC-528`): `R1834` from `L19163`, `L19162`, `L19159`,
  `L19160`; `L14461` from `L14466`; `L14463` from `L19161`; `R0485` from `L02201`, `L02198`.
- Routes (`TERR-240`) and the entries this census adds: `L14269` has three sites, `L14467` (entry `R0431`),
  `L14439` (entry `R0067`) and `L14468` (entry `R0474`); `R0489` has one, `L09682` (entry
  `R0128`); `R0431` has one, `L19036` (entry `R1603`); `R0474` has one, `L19043` (entry `R0512`).
- The allocating wrappers `R1703`, `L18932` and `R1702` occur as image dwords only in `.data`
  (`L22093`, `L18933`, `L22094`; `n2_dwordrefs_structure_factories_in_data` = 3); their rel32 sites were not
  censused here. The startup thunk `L22095` occurs as no image dword. `evidence/n2/callers.tsv` has 6 rows.
- Not censused: the rel32 sites of `R1703`, `L18932` and `R1702` and the callers of `L02201` and
  `L02198`; no rel32 caller of the three wrappers is censused here. `TERR-240` read `L14463` at `L14465` and
  `R0490`; this census lists `L14463` from `L19161`. Both readings are cited; the listings here do not settle
  how they relate.
- Initial values: a fresh-map structure gets an anchor-cell-centred Position and heading token size 1
  (`MOVE-184`), and a type-4 placement word of 0 starts it at HP 0 (`TERR-STRUCT-211`).

**Confidence.** Medium. The entries are the nearest rel32 call targets at or below each site, not read bodies; that
`R0128`, `R1603`, `R0067` and `R0512` run only at map load is `TERR-240`'s reading plus the mission start
order (`formats/mission`), not re-read; the `.data` references are reachable by name-based or archive creation, which
is not traced; computed calls are outside the census.

**Unknown.** Whether any play-time path creates a Building through the `.data` references. Settle with the original:
log `R1834`, `L14461`, `L14463` and `R0485` from a mission's first tick to its end, with LOAD excluded.

**Extends.** `TERR-240`, `MAGIC-528`. **Amends.** None. Root: EN `rom.exe`; the RU image has the same SHA-256.

### UNIT-260

Listings `evidence/n2/listings/w-R0860.txt` (59 instructions, whole, to `ret` at `L22096`) and
`evidence/n4/listings/w-L07336-multi.txt` (15, `L07336..L22097`); census `evidence/n2/dispstores.tsv`,
`evidence/n3/regdefs.tsv`; counts `evidence/derived/d1-counts.tsv`. Older claims: `MAGIC-539`, `MAGIC-657`,
`MAGIC-249`, `MAGIC-250`, `MAGIC-570`, `HERO-DEATH-026`, `HERO-DECAY-069`, `MOVE-TICK-015`, `PARTY-ORIGIN-010`.

- Phase-12 pass `R0860`. After the first loop (slot `+0x14` of each element of the list passed in `ecx`), it loads
  `[L00285]`, then `+0x14`, and tests `cmp dword ptr [ecx + 0xc], 0` (`L22080`, `je L22098`): nonzero passes the
  word plus 4, zero passes 0 to `R0028` (`L22099..L22100`); each element then goes to `R0867` (`L04405`).
  The body stores no field (`n2_w R0860_stores_not_ebp_esp_based` = 0). Control Spirit forms its list the same way
  (`MAGIC-539`), and by `MAGIC-539` a list address of 0 makes `L08089` load from address 4.
- Writer. In the game data load `R0119`, `L07336` calls the list constructor `R0120`; its result, or 0 on the
  arm `L22101` that skips the constructor (the arm stores 0; its condition is outside the window), goes through `[ebp-0x154]` and `[ebp-0x134]` and is stored by
  `mov dword ptr [eax + 0xc], ecx` at `L22079`, with `eax` loaded from `[edx + 0x14]` at `L22102` and `edx` from
  `[ebp-0x140]` at `L22103`.
- Census: the displacement-0xc stores in four zones (`L22104-L22105`, `R0119-L22106`, `R0124-L22107`,
  `R1302-L22108`) are 4 (`n2_stores_0xc_in_zones`): `L22079`; `L06610`, which stores a `setl` result at
  `[ebp-0x140]+0xc`; and two stack stores. 1,779 such stores outside the zones are not classified.
- Ghost differences from the published bodies: the raised actor is the first Units row `Ghost` plus seven corpse
  stores and the caster's owner (`MAGIC-249`); the arm applies no mission difficulty (`MAGIC-250`); the halved health
  maximum can be 0 (`MAGIC-570`); its Units row movement type is 2, so at the end of its dying countdown its health
  is set to -1000 (`HERO-DEATH-026`).

**Confidence.** Medium. The test and the `L22079` store are read instructions (High). That `[ebp-0x140]` in
`R0119` holds `[L00285]` is not read (the routine's head is outside the windows); `L06610`'s store at
`[ebp-0x140]+0xc` matches the published hosted-session word `[L00285]+0xc` but is not a proof. The writer set is
zone-bounded, so a later writer that clears the word during a mission is not excluded. The Ghost list composes
`MAGIC-249` (High / Medium), `MAGIC-250` (Medium), `MAGIC-570` (High / Medium) and `HERO-DEATH-026` (High).

**Unknown.** Whether the container word is ever 0 while a mission runs. Settle with the original: break on writes of
`[[L00285]+0x14]+0xc` from the main menu through one mission start, one Control Spirit cast and the mission end.

**Extends.** `PARTY-ORIGIN-010` (its two list globals are not reconciled here). That the stored-to object is the
session object's `+0x14` target is not read. Root: EN `rom.exe`; the RU image has the same SHA-256.

**Amends.** `MAGIC-539` (container word Unknown narrowed: one writer and the phase-12 test) and `MAGIC-657` (one writer
of the container word found).

## Unit health and mana bar destination (EXP-0714)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-268 | Bar caller `R1106`: L = unit+0x60 + class+0x84 - class+0x34, R the same with +0x8c, Y = unit+0x64 + class+0x88 - class+0x38 - unit+0x10 - unit+0x68; caps at Y-2; mana Y = Y+4; no TileSize term. | High | ● active | [EXP-0714](../experiments/EXP-0714-rom1-ai-2/EXP-0714.md) |

### UNIT-268

Listings `evidence/n1/listings/w-R1106-0.txt` (`R1106..L22275`, 256 instructions, capped) and
`w-R1106-1.txt` (`L22275..L22276`, 111), `evidence/n1/windows.tsv`; image dwords `evidence/n1/dwordrefs.tsv`.
Older claims used: `TERR-224`, `TERR-225`, `TERR-226`, `TERR-227`, `TERR-SPR-067`, `TERR-SPR-048` (`older-claims.tsv`).

- Class record. `mov ecx, [esi + 0x20]`, `mov edx, [L02113]`, `mov eax, [edx + ecx*4]` (`L22277..L22278`): the
  dword table at `[L02113]` indexed by unit `+0x20`.
- Left and right. `edx` = class `+0x84` + unit `+0x60` - class `+0x34` and `edi` = class `+0x8c` + unit `+0x60` -
  class `+0x34` (`L22279..L22280`).
- Top. `ebp` = unit `+0x64` + class `+0x88` - class `+0x38` - unit `+0x10` - unit `+0x68` (`L22281`, `L22282`,
  `L22283`, `L22284`, `L22285`). No later instruction in the two windows writes `ebp` except `add ebp, 4`.
- Health row. Surface slot `+0x38` of `[L13389]` draws two caps, at `L22286` with pushed arguments (L, Y-2, 0, 0,
  4, 4) and at `L22287` with (R-4, Y-2, 0, 0, 4, 4) (`lea ebx, [ebp - 2]`, `add edi, -4`). The helper `R1824`
  is called at `L22288` with (L, R, Y, N, three colour words), L and R reloaded from the frame slots stored at
  `L22289` and `L22290`; this is `TERR-225`'s `(L,R,Y,N,bright,middle,dark)`.
- Mana row. `add ebp, 4` at `L22291`; the two mana caps are drawn at (L, Y+2) and (R-4, Y+2) (`lea eax, [ebp -
  2]` at `L22292` and `L22293`). The mana helper call `L22294` lies past the window end; its Y = health Y + 4
  is `TERR-226`'s.
- Terms absent. The absolute operands in the two windows are `L02113`, `L13389`, `L06471`, `L07813` and
  `L10234..L06282`; the last four groups are read inside the colour blocks after the position arithmetic and are
  never combined with L, R or Y. No TileSize global, no view or scroll offset and no class `+0x90` enter the
  destination. The body (`TERR-SPR-067`) uses the same unit `+0x64`, `+0x10` and `+0x68` terms; the bar adds the
  class box top `+0x88` and puts the box's left and right `+0x84`/`+0x8c` on unit `+0x60`.

**Confidence.** High for the pushed arguments of the cap and row draws: instructions in one decoded run from the entry
to the mana caps. The calls `R1824` and surface slot `+0x38` are unread, so no offset added inside them is
excluded. The mana offset is `TERR-226`'s, High. The meaning of unit `+0x60`/`+0x64` (a screen position), of class `+0x34`/`+0x38` (anchor) and of the
cap arguments 0, 0, 4, 4 are not read here. The mana helper call itself is outside the windows.

**Unknown.** None for the arithmetic. Pixel placement on a native frame is not measured.

**Amends.** None. **Extends.** `TERR-227` (the "same screen offset" of L and R is unit `+0x60` - class `+0x34`),
`TERR-226`. Root: EN `rom.exe`; RU/EN identity in `evidence/derived/d1-counts.tsv`.

## Structures as shooters, and the unit shot's creation phase per class (EXP-0714)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-269 | `R0603` sits at `+0x58` of two unit vtables only; the two structure vtables end at `+0x54`; the 24 other `+0x58` call sites were not classified, so no structure drawable of the client reaches `R0603` is Medium. | High / Medium | ● active | [EXP-0714](../experiments/EXP-0714-rom1-ai-2/EXP-0714.md) |
| UNIT-270 | Arm 7 of `R0548` has no class test, so a class whose `+0x100` is not below its ShootDelay has its shot created at swing start plus its ShootDelay; the five classes `SAV-1157` leaves unobserved are not read for these values. | High / Medium | ● active (amended) | [EXP-0714](../experiments/EXP-0714-rom1-ai-2/EXP-0714.md) |

### UNIT-269

Tables `evidence/n2/tables.tsv` (the nine drawable vtables of `TERR-LIGHT-290`, 24 dwords each); image dwords
`evidence/n2/dwordrefs.tsv`; census `evidence/n2/callvt.tsv` (25 calls through a base register plus 0x58 over 554,587
decoded instructions) and `evidence/n2/callers.tsv` (0 rel32 sites of `R0603` and of `R0548`). Older claims
used: `TERR-LIGHT-290`, `SAV-1129`, `SAV-1197`, `SAV-1198`, `SAV-1199`, `AI-721`, `MAGIC-247` (`older-claims.tsv`).

- Where the builder sits. The image holds `R0603` as two dwords, `L09204` and `L09205`, slot 22 (`+0x58`) of
  `L02468` and `L02585`; it holds the driver `R0548` as two dwords, `L03070` and `L03071`, slot 15
  (`+0x3c`) of the same two tables.
- Structure tables. Slot 22 of `L10637` is `L22295`, which is slot 0 of `L16237`, and slot 22 of `L16237` is
  `R2082`, slot 0 of `L02468`; slots 23 continue the next table the same way. The two structure tables therefore
  end at slot 21 (`+0x54`) and have no `+0x58` slot. Their slot 15 is `R1839`, also the bridges' slot 15; the
  other two unit tables `L16171` and `L10100` hold `L22296` there. Slot 16 (`+0x40`) of both structure tables
  is `R2310`, as `TERR-LIGHT-290` reads.
- Call sites. Of the 25 calls through `[reg + 0x58]`, the one in `L17152..L13700` is `L02716` inside arm 7 of
  `R0548` (`UNIT-270`); the other 24 lie at `L22297`, `L22298` and `L22299..L22300`, and their receivers
  are not read.
- Catapult and Ballista are rows of the Units table (`AI-721`), and their weapon spell is Fire_Ball (`MAGIC-247`):
  they shoot as units. A structure as a ranged target builds an ordinary unit shot from the shooter's slot
  (`SAV-1197`). Records built without `R0603` come from client arms 0x8b and 0x8c (`SAV-1199`), whose sources
  with no client ID are Unknown there.

**Confidence.** High for the table contents, the two dword occurrences and the slot boundaries. Medium for "no
structure drawable of the client reaches `R0603`": the 24 other `+0x58` call
sites were not classified, the meaning of `R1839` comes from the registry and was not read, and a server Building
that sends a message read by arm 0x8b is not excluded (`SAV-1199`). Picture: a unit shot copies the class Projectile
(`SAV-1198`); no structure picture enters this path.

**Unknown.** Settle with the original: in a map with an authored "Cast from structure" entry, log every record the
client builds with its builder (`R0603`, arm 0x8b, arm 0x8c) and picture over 100 sub-ticks.

**Amends.** `SAV-1129`: its Unknown "a structure as shooter" is narrowed to the client's `+0x58` path. Root:
EN `rom.exe`; RU/EN identity in `evidence/derived/d1-counts.tsv`.

### UNIT-270

Listing `evidence/n2/listings/w-L02693-0.txt` (`L02693..L22301`, 116 instructions, `evidence/n2/windows.tsv`;
pieces `-1`, `-2` and `-3` decode bytes after the routine's last return and are not read). Older claims used:
`SAV-1153`, `SAV-1157`, `SAV-1129`, `ANIM-113` (`older-claims.tsv`).

- Arm 7 from `L02711`: `mov eax, [esi + 0x94]`, `mov ecx, [edi + 0xfc]`, `cmp eax, ecx`, `jne L22302`; then
  `mov eax, [edi + 0xd4]`, `test eax, eax`, `je L22302`; then `mov ecx, esi`, `call [ebx + 0x58]` (`L02716`).
- Next: `mov ecx, [esi + 0x94]`, `mov eax, [edi + 0x100]`, `cmp ecx, eax`, `jne L22303`, else `call [ebx + 0x64]`
  (`L02694`); then `+0x6c` = byte `+0x85`, `+0x70` = phase, and at `L22002` the phase plus 1 goes to `+0x94`.
- No instruction of the arm reads the drawable's class word `+0x20` or compares a type: the shot phase is the class
  record's `+0xfc` (ShootDelay in `SAV-1157`), the gate is its `+0xd4` (Projectile in `SAV-1198`). Where `edi` and
  `ebx` are loaded lies before the window; `SAV-1157`'s listing `disasm-driver-arm7-L02693.txt` names the class record.
- Composed with `SAV-1153` and `SAV-1157`: the shot is created at swing start S plus ShootDelay for a class whose
  `+0x100` is not below its ShootDelay, and the offset to damage is charge - ShootDelay + floor((d * 256 + 128) / 200)
  for d above 1. The same compare decides the five classes `SAV-1157` leaves unobserved; their `+0xfc`, `+0xd4` and
  `+0x100` values are not read here.
- A class whose `+0x100` equals its ShootDelay still builds the shot (the shot compare precedes the end compare in the
  same call). A class whose `+0x100` is below its ShootDelay reaches `call [ebx + 0x64]` first; that body is not read,
  so whether the shot is then never built is open.

**Confidence.** High for the arm's compares and their order (listed instructions). Medium for the per-class creation
tick: the start tick S and same-step delivery are `SAV-1153`'s and `ANIM-113`'s (Medium there), the `edi` load is
outside the window, and the class values of `+0xfc`, `+0xd4` and `+0x100` for the five classes were not read here.

**Unknown.** Settle with the original: for each of the five classes, log the swing message tick, the arm-7 phase and
the `R0603` entry tick for one shot at d = 1 and d = 5.

**Amends.** None. **Extends.** `SAV-1157` (one class-independent compare decides all classes), `SAV-1129` (the compare
is already there; only "no class test" is new). Root: EN `rom.exe`;
RU/EN identity in `evidence/derived/d1-counts.tsv`.

**Amended.** `UNIT-388` gives the class words and shows that a `+0x100` below ShootDelay does not drop the shot.

## A raised Ghost's stage byte and its count source; the `#summon` arm's mode (EXP-0716)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-281 | A raised Ghost is built by `R0501` (vtable `L00001`), whose initialiser stores `+0x13c` = 0; the raise arm writes `+0x13c` = 5 only on the corpse; vt+0x6c returns, if `R0476` gives the element address, slot 33 (Ghost: 12). | High / Medium | ● active (amended) | [EXP-0716](../experiments/EXP-0716-div-research-2/EXP-0716.md), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |
| UNIT-282 | The untraced caller `L19732` of `R0066` is the `#summon ` chat command of `R0430`: it passes mode 1 and count 1 when the rest of the line starts with `hero`, else mode 0 and the parsed count. | High / Medium | ● active (amended) | [EXP-0716](../experiments/EXP-0716-div-research-2/EXP-0716.md), [EXP-0815](../experiments/EXP-0815-cited-asks-1c/EXP-0815.md) |

### UNIT-281

Windows `evidence/nav/p3/q10-raise-L22376.txt`, `q10-ctor-R0501.txt`, `q10-init-R0185.txt`,
`q10-vt6c-R0691.txt`, `evidence/nav/p4/q10-ctor-tail-L22377.txt`, `q10-rowget-R0476.txt`; dwords
`evidence/nav/p2/q10-vt6c-*.txt`; census `evidence/nav/p2/q10-disp13c.txt`. Row values: `tools/controlspirit -values` on
both roots (owner directory, not committed).

- The raise arm (`MAGIC-249`) stores corpse `+0x94` = -10001 (`L06173`) and corpse `+0x13c` = 5 (`L06174`), sends
  the corpse, allocates 0x198 bytes and calls `R0501` with the name `Ghost` (`L05127`, `L03125`).
- `R0501` sets the vtable `L00001` (`L00496`) and calls `R0185` (`L00497`), which stores byte `+0x13c` = 0
  (`L22378`).
- The displacement census over `.text` lists 37 stores at `+0x13c`. Those in the unit range `L02478..L13259` are
  `L22378` (0), `L04478` (1, the tick), `L03255` (0, `R0672`), `L18610..L12784` (2..5, `R0867`) and
  `L06174` (5, the corpse). None stores to the new Ghost between its construction and its first tick.
- Slot `+0x6c` of `L00001` is `R0691`: it calls `R0476` on `[this+0x3c]+8` (the row's slot array) with 0x21 and
  returns the dword it points to. Slot 33 of the first `Ghost` row (row 92) is 12 on EN and RU.

**Confidence.** High for the stores, the vtable slot, the census and the row value. Medium that `R0476` returns the
address of element 0x21: it forwards to `L09150`, which was not read. The row value 12 is read from the owner-directory
output of `tools/controlspirit -values`, which is not committed; reproduce with the command in EXP-0716.md.

**Amends.** None. **Extends.** `MAGIC-249`, `UNIT-191`.

**Amended.** EXP-0809. The Ghost is appended to the live list by the raise arm, so the next actor walk ticks it. With health 0 that tick sets stage 1 (UNIT-224).

### UNIT-282

Windows `evidence/nav/p2/q20-cheat-pre-L22379.txt`, `evidence/nav/p1/q20-cheat-L22380.txt`,
`evidence/nav/p3/q20-cheat-cmd-L22373.txt`; strings `evidence/nav/p2/q20-str-L22381.txt`,
`evidence/nav/p4/q19-str-L22374.txt`.

- `L13200..L22382` searches the chat line for `#summon ` (`L22383`); a nonzero offset leaves the arm. The arm
  needs a unit at sender `+0x34` (`L22384`).
- `L22385` parses the leading number (`L13235`) into the count `[ebp-0x38]`; `L22386` stores mode `[ebp-0x40]` = 0.
- `L22387..L22388`: when `hero` (`L22381`) is found at offset 0, mode = 1 and count = 1 (`L22389`, `L22390`)
  and five characters are cut from the line (`L22391..L22392`).
- `L22393..L22394` calls `R0066` count times with the line, sender `+0x34` and the mode.
- `HERO-252` gives `R0066`'s use of a nonzero mode.

**Confidence.** High for the command string, the two mode values and the loop. Medium for the helpers' semantics:
`R0996` (substring offset) and `L13235` (leading number) were not read.

**Unknown.** Whether any summon spell's creation path reaches a mode-1 construction; no spell path was searched here.

**Amends.** None. **Extends.** `HERO-252`, `UNIT-140`.

**Amended.** EXP-0815. The words are read in the order count, hero, name. `L13235` takes the part before the first space as a number; without a space, or not above 0, the count is 1 and the text stays whole. Then "hero" at the start makes the count 1. So `#summon 5 hero X` makes one X, and `#summon hero 5 X` looks for the name "5 X". High. `L13235` is read here, so the Medium above on it ends. `R0996` is read too: it returns the place that the search `L12522` found, counted from the start of the text, or -1. That search stays unread.

## Spawner overrides after the derive; nearby-Building lookups of the use and fountain arms (EXP-0721)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-321 | ROM1 spawner `R0151` stores authored defence, absorption, protections, skills after its `vt+0x50` call; when a Human derive `R0280` next runs it zeroes and recomputes `+0xbe`..`+0xd3`; skill words are `UNIT-352`'s. | High / Medium | ● active (partially retracted, amended) | [EXP-0721](../experiments/EXP-0721-rom1-ai-3/EXP-0721.md) |
| UNIT-322 | ROM1 use arm (`L18911`, point shifted by -1, -1 in `L12566`) and fountain arm (`L22478`) take the first Building of the server structure list, head to tail, whose cell bytes lie within max(abs dx, abs dy) <= 2. | High / Medium | ● active | [EXP-0721](../experiments/EXP-0721-rom1-ai-3/EXP-0721.md) |
| UNIT-323 | ROM1 spawner stores placement byte `+0x2d` to `actor+0xbe` and `+0x2e` to `actor+0xc0` as 16-bit words (`movzx`, then `mov word`) at `L22477` and `L12689`, each only when the byte is nonzero. | High | ● active | [EXP-0721](../experiments/EXP-0721-rom1-ai-3/EXP-0721.md) |

### UNIT-321

Windows `evidence/nav/r1-rom1/q9-win-L12688.txt`, `evidence/nav/r7-rom1/q9-win-L22479.txt`; census
`evidence/nav/r7-rom1/q9-disp-be-c0.txt` (every `+0xbe`/`+0xc0` operand of one linear decode); placement counts from
`tools/almtail` (EXP-0296) over both roots.

- Spawner order: `vt+0x50` at `L04446`; health and mana words (`L12694`, `L12695`); `+0xbe` and `+0xc0`
  (`UNIT-323`); protections, record `+0x37+i` to word `+0xc4+2i` for i = 0..4 (`L12761`); skills, record `+0x31+i`
  to word `+0xa8+2i` for i = 1..5 (`L12755`); each store only for a nonzero byte; then the placement `R1145`.
- Human derive `R0280`: `R0839` zeroes the 22 bytes at `+0xbe` (`L22480`), `+0xbe` = Reaction `+0x86` / 3
  (`L12687`), `+0xc2+2i` = Spirit `+0x8a` / 2 for i = 1..5 (`L17799`), the fold from `+0xd4` (`L03969`), and
  further stores to `+0xbe` (`L22481`) and `+0xc0` (`L22482`). Skill words are not in the zeroed block; the
  derive overwrites them earlier (`UNIT-352`).
- The Unit class `vt+0x50` `R0836` writes only `+0xa0` (`UNIT-196`), so a Unit keeps the authored words.
- Placements, RU `151.alm` (EN alike): record `+0x2d` (defence) is 0 on every record; record `+0x2e` (absorption) is
  240 on one record; the five protection bytes are nonzero on one record; no record carries a skill byte.

**Confidence.** High for the store order and the derive's reset. Medium for the NPC Lord: the record carrying
absorption 240 was not tied to a unit id, and the first `vt+0x50` call after the spawn for that Human was not
identified (equipment, effect tail `L06977` and level paths call it, `SAV-1128`).

**Unknown.** Settle with the original: start mission 151, read the NPC Lord's `+0xbe`, `+0xc0` and `+0xc4..+0xcc`
at the first sub-tick and after each script action that gives it an item.

**Extends.** `UNIT-196`, `SAV-1128`.

**Amended.** By `UNIT-352`: the clause that skills lie outside the derive is withdrawn. `R0280` copies the base words
`+0x116+2i` over `+0xa8+2i` (`L22709`), an indexed operand the window from `L22479` did not cover.
`UNIT-389` ties absorption 240 to map unit 205 and names the caller of its first derive after the spawn.

### UNIT-322

Windows `evidence/nav/r1-rom1/q10-win-L12567.txt`, `q10-win-L12566.txt`, `q10-win-R0255.txt`,
`evidence/nav/r5-rom1/q10-win-L17217.txt`, `evidence/nav/r1-rom1/q10-win-L22483.txt`; census `q10-callers.txt`.

- Both arms pass `actor+0x10` and the list `[[L00285]+0x14]+0`: `L18911` to `L12566`, `L22478` to `L12567`.
- `L12566` builds a Position at (x - 1, y - 1) from `R0299`/`R0300` through `R0289` and calls `L12567`.
- `L12567` walks the list from its head (`L14621`, then `L14622`) and returns the first element whose Position
  `+0x10` gives `R0255` a result with `and eax, 0xff` / `cmp eax, 2` / `jg` not taken (`L22484`..`L22485`), or 0.
- `R0255` returns the larger of abs(dx) and abs(dy) over bytes 0 and 1 of the two Positions, each difference taken
  in 32 bits from zero-extended bytes (`cdq`, `xor`, `sub`), the larger chosen by `cmp bl, al` / `jbe`.
- With two Buildings within 2, the earlier list element wins; the anchor cell is compared, not the footprint.

**Confidence.** High for the lookups, the order and the compare. Medium that the list order is the map's type-4 order:
the insertion routine was not read here.

**Unknown.** Settle with the original: on a map with a fountain and a lever both within two cells of a unit, use each
and log the Building `L12567` returns.

**Extends.** `UNIT-STRUCTUSE-090`, `UNIT-STRUCTUSE-091`.

### UNIT-323

Window `evidence/nav/r1-rom1/q9-win-L12688.txt`.

- `L22486 mov al, byte ptr [edx+0x2d]`, `test eax, eax`, `je L22487`; `L22488 movzx dx, byte ptr [ecx+0x2d]`;
  `L22477 mov word ptr [eax+0xbe], dx`.
- `L22489 mov dl, byte ptr [ecx+0x2e]`, `test edx, edx`, `je L12756`; `L22490 movzx cx, byte ptr [eax+0x2e]`;
  `L12689 mov word ptr [edx+0xc0], cx`.
- A zero byte leaves the word as the derive at `L04446` set it; a nonzero byte stores 1..255 with the high byte 0.

**Amends.** `UNIT-PLACE-034`'s "as bytes" for these two stores: the reads are bytes, the stores are words.

## Structure at HP 0, map unit numbers, health words, `#create` names, structure points and the double click (EXP-0723)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-341 | No ROM1 structure destruction at HP 0 was found (Medium): the phase-12 walker itself tests no HP, and the container's one delete path is its teardown drain `L22541`. | High / Medium | ● active | [EXP-0723](../experiments/EXP-0723-rom1-ai-5/EXP-0723.md) |
| UNIT-342 | No shipped ROM1 standalone or scenario map of the RU and EN installs repeats a type-6 unit number within one map; LOAD runs the script binder `R0067` again over the loaded actors. | High / Medium | ● active (amended) | [EXP-0723](../experiments/EXP-0723-rom1-ai-5/EXP-0723.md) |
| UNIT-343 | ROM1 health readouts read the client drawable's words `+0xfc` and `+0x100`; a LOAD state message overwrites the prototype fill with the actor's own `+0x94` when mask bit 0 is set. | High / Medium | ● active (amended) | [EXP-0723](../experiments/EXP-0723-rom1-ai-5/EXP-0723.md) |
| UNIT-344 | ROM1 `#create` cuts a leading Shapes and Materials word, prefixes Armors and Shields names by material, then matches case-sensitively in Armors, Weapons, Shields, MagicItems, last row first; the count is stored as 16 bits. | High / Medium | ● active | [EXP-0723](../experiments/EXP-0723-rom1-ai-5/EXP-0723.md) |
| UNIT-345 | A ROM1 client structure holds the centre of its anchor (least x, least y) footprint cell at `+0x08`/`+0x0c` and the centre of the whole footprint at `+0x58`/`+0x5c`; they agree only for an extent of 1. | High / Medium | ● active | [EXP-0723](../experiments/EXP-0723-rom1-ai-5/EXP-0723.md) |
| UNIT-346 | ROM1 pack double click uses the item under the second point only: no routine read compares it with the first press; a worn-box double click takes the piece off into the pack at the first visible slot. | High / Medium | ● active (amended) | [EXP-0723](../experiments/EXP-0723-rom1-ai-5/EXP-0723.md) |

### UNIT-341

Windows `evidence/nav/r1-rom1/q1-dtor.txt`, `q1-detach.txt`, `r2-rom1/q1-listtick.txt`, `r3-rom1/q1-phase.txt`,
`r5-rom1/q1-drain.txt`, `q1-element.txt`, `q1-teardown-a.txt`, `q1-teardown-b.txt`; rel32 and aligned-dword censuses
`r1-rom1/q1-dtor-callers.txt`, `r2-rom1/q1-tick-callers.txt`, `r5-rom1/q1-drain-callers.txt`,
`r6-rom1/q1-unlink-callers.txt`.

- Per-tick pass. `R0147` tests the old sub-tick counter modulo 16 (`L04421`..`L04422`); at 12 it calls
  `L18977` on `[server+0x14]` (`L18978`), which runs `L18971` on the structure container (`SAV-1429`).
  `L18971` calls slot `+0x14` of every element (`L18979`). A second caller of `L18977` is `L18980` (`SAV-1409`).
  The walker reads no HP word and unlinks nothing. The slot bodies are not read here; by `UNIT-STRUCTZERO-080` the body
  `R0538` tests HP and raises 0 by 1 for kinds 15 and 16.
- Removal. `L22542(element)` unlinks an element (`L22543`) and calls its slot `+4` with 1 (`L22544`). Its one
  direct caller is the drain `L22541` (`L22545`), which empties the container. `L22543` has the one caller
  `L22542`.
- The drain has two direct callers: `L17266` (`L22546`) and `L09062` (`L22547`). Each then deletes the container
  itself (`L22548`). Their direct callers are `R1540`, `L08537` and `R0826`, the session teardown
  (`SAV-1387`).
- Obstruction. The footprint release `R1358` has one direct caller, `L10489` in the Building destructor
  `R1833`. So the footprint stays while the object stays.
- Targets. The destructor and the drain are the only removal found, so no detach of an order's target at HP 0 was
  found. The state-3 prologue tests Building `+0x54` against 0x10, not HP (`AI-1451`).
- Saves. In 8 save files a destroyed structure is still present with HP 0 (`SAV-1163`), and its one cell keeps its block
  rows (`SAV-1164`, Medium).

**Confidence.** High for the walker, the drain, its call sites and the one direct caller of the footprint release.
Medium for the absence of a scheduled destruction: a delete through a computed slot `+4` on a structure pointer is
outside the direct-call census, the slot `+0x14` bodies and their callees were not read here, and the script instants
were not enumerated for one.

**Unknown.** Settle with the original: on a standalone map with a destructible Building, order an attack until its HP
word `+0x42` is 0 or below; break on `R1833`, `R1358` and `L22543` for 64 full ticks; then order a unit across
the former footprint. Read the hits, the footprint cell bytes and the attacker's `actor+0x50` and `ord+0x0c`.

**Extends.** `UNIT-258`, `UNIT-STRUCTSTOP-066`, `UNIT-STRUCTBOUND-081`, `UNIT-STRUCTZERO-080`, `SAV-1409`,
`SAV-1163`, `SAV-1164`.

### UNIT-342

Tables `evidence/data/units-ru.tsv`, `units-en.tsv` (`corpus.py units`); windows
`evidence/nav/r3-rom1/q3-binder-lists.txt`, `q3-start-binder.txt`, `evidence/nav/r4-rom1/q3-load-call.txt`.

- Population. Standalone maps in the install root: RU 6, EN 10. Scenario maps in `scenario.res`: 28 in each install.
  The unit number is the u16 at `+0x40` of a type-6 placement record (`ALM-UNIT-048`).
- Result. Distinct numbers equal records on every map; 0 repeats. The RU `Horror.alm` holds sections 0..3 only, so it
  has no placement record; the EN file of that name holds 1815.
- Binder. `R0067` fills a local map keyed by `actor+0x08` from the actor list `[L00240]` (`L22549`..`L12790`),
  from the list at `[X+0x24]+0x0c` (`L22550`..`L12792`) and from each player's list (`UNIT-BIND-131`). A repeated
  key keeps the last actor added.
- Calls. The map start calls it at `L00959`, the LOAD arm at `L01841`. Both build the references from the actors
  present at that call. No stored pointer is read for them.

**Confidence.** High for the counts over the named files and for the two calls. Medium for the record offset
(`ALM-UNIT-048`) and for the binder's third list, cited from `UNIT-BIND-131`.

**Unknown.** The binding of a script reference whose actor died before the SAVE. Run: save a mission after a
script-named unit has died, load, break on `R0067` and read the map entry for that number.

**Extends.** `UNIT-BIND-131`.

**Amended.** `UNIT-387` answers the run line for a body still present.

### UNIT-343

Windows `evidence/nav/r1-rom1/q4-bars.txt`, `q4-arm.txt`, `q4-pump.txt`, `r2-rom1/q4-alloc.txt`, `q4-proto.txt`,
`r4-rom1/q4-send-word.txt`; censuses `r2-rom1/q4-fields.txt`, `r3-rom1/q4-drawable-ctors.txt`.

- Readers. The map bars `R1106` read `+0x100` at `L22551` and `+0xfc` at `L22552`. The card `R0877` reads the
  same two words at `L22553` and `L22554`. Both loads are from the drawable (`q4-fields.txt`); the card's body past
  `L22555` was not read here.
- Fill order in the client state arm. A missing drawable is allocated and constructed (`L09188`..`L22556`). For it
  alone the arm calls the prototype fill `R0590` (`L03117`): the test at `L03712` skips the call for a drawable
  already in the client map. `R0590` stores template `+0x94` in `+0xfc` and `+0x96` in `+0x100` for class `+0x20` of
  0x40 and above (`L22557`..`L22558`). In phase 2 with a server object and `[server+0x84]` other than 2, `+0x100` is
  then multiplied by a constant and the result is stored in both words (`L22559`..`L12620`).
- After that, in the same arm, message mask bit 0 stores the message word in `+0xfc` (`L22560`..`L22561`) and mask
  0x1000 stores `+0x100` (`L22562`).
- Sender. `R0059` writes actor word `+0x94` when mask bit 0 is set (`L22563`..`L22564`). For an actor the
  receiver does not own, the sender may clear 0x1000 (`L09180`); then `+0x100` keeps the filled,
  possibly rescaled, maximum.
- LOAD. The pump `L12825`..`L12826` runs the dispatcher `R0509` until client world `+0x80` is nonzero.
  `R0590` has one direct caller, the state arm. So after the pump a drawable is built only by a later state message
  for an id the client map lacks.

**Confidence.** High for the readers, the store order and the sender's word. Medium for "not rebuilt after the pump":
the other callers of the base constructor `R0593` (`L22565`, `R0743`, `R0592`, `R1553`) were not read as
LOAD paths, and no save was loaded.

**Unknown.** Run: save a mission with a wounded hostile creature and a wounded own unit, load, break on `L22561` and
`L22562`, and read `+0xfc` and `+0x100` of both drawables before the first frame.

**Extends.** `SAV-1126`, `SAV-1323`, `UNIT-268`, `UNIT-145`.

**Amended.** `UNIT-385` observes the two words at a LOAD.

### UNIT-344

Windows `evidence/nav/r1-rom1/q10-*.txt`, `r2-rom1/q10-*.txt`, `r3-rom1/q10-create-key.txt`; tables
`evidence/data/names-ru.tsv`, `names-en.tsv` (equal); string helpers `r7-rom1/q10-mid.txt`, `q10-left.txt`.

- Head. The line must begin with `#create ` (`L22566`..`L22567`: the search returns 0). The text from offset 8 is
  trimmed (`L22568`..`L22569`).
- Count. `L13235` takes the text before the first space through `atoi` (`L19726`). A value above 0 is the count and
  is cut off; else the count is 1 and the text stays whole.
- Quantity. No upper test. The item branch stores the low 16 bits at `item+0x42` (`L16591`), so 65536 gives 0. The
  stack merge `R0930` adds the two words modulo 65536 (`L22570`..`L04882`); it tests no aggregate limit. The
  `Gold` branch passes the whole dword to `R0449`.
- Tail. `R0991` cuts a `{...}` tail before the name is parsed.
- Words. `R0956` (Shapes) and `R0957` (Materials) search each row name in the text with `R0996`, a substring
  search, from the last row to row 0. The first hit at offset `pos` leaves `Left(pos) + Mid(length + 1)`
  (`L22571`..`L22572`; `R1257`, `L22573`), so a word is removed cleanly only at the start of the text: "Iron Long
  Sword" gives "Long Sword", "Long Sword Iron" gives "Long Sword Sword Iron". With no hit the shape is 0 and the
  material 15.
- Prefix. For Armors (`L22574`) and Shields (`L22575`) only, `R1858` puts `Soft ` before the residue when the
  material name contains `Leather`, else `Wooden ` when it contains `Wood`.
- Compare. `R0666` compares the residue (for Armors and Shields with that prefix) with each row name from the last row down to 1 through `R0750`, which
  compares bytes with no case folding (`R0751`, single-byte path). The first hit ends the search, so the highest row
  index wins. Row 0 is never compared.
- Table order. Armors `L04589`, Weapons `L04593`, Shields `L04591` (after the suffix ` Shield` is cut), then
  MagicItems `L04587`.
- Shipped data. No table repeats a name and no two item tables share one, so no collision arises. Four pairs of rows
  contain one another's name (one in Shapes, three in Materials); the longer has the higher index and is found first.

**Confidence.** High for the order, the directions, the compare and the 16-bit store. Medium for a text with no space,
where the blank search `L22576` is not read: a return of -1 gives an empty count text (`R1257`), so count 1 and the
whole text as the name. Medium for the multibyte path of the compare.

**Unknown.** Run: on a standalone map type `#create 65536 ` and `#create 65535 ` with one item name, then the second
line again; read the item's `+0x42` and the pack.

**Extends.** `MENU-104`, `MENU-CREATELINE-159`, `ITEM-NAMEPARSE-040`: the name grammar they leave open.

### UNIT-345

Windows `evidence/nav/r1-rom1/q11-arm.txt`, `q11-geom.txt`, `r2-rom1/q11-geomtail.txt`, `q11-ext-a.txt`, `q11-ext-b.txt`,
`q1-send.txt`, `r3-rom1/q11-bridge-ext.txt`; tables `r1-rom1/q11-vt-a.txt`, `q11-vt-b.txt`.

- Sender. The 0x82 arm writes the high bytes of the Building's Position words to message `+0xd` and `+0xe`
  (`L22577`..`L22578`).
- Client arm. It stores `cell*256 + 0x80` at `+0x08` and `+0x0c` (`L17340`..`L09199`), copies both to `+0x28` and
  `+0x2c` (`L22579`..`L17341`) and zeroes `+0x10`.
- Geometry `R0614`. `+0x58 = +0x28 + (W << 7) - 0x80` and `+0x5c = +0x2c + (H << 7) - 0x80` (`L22580`..`L16476`),
  W and H from slots `+0x20` and `+0x24`.
- Extents. An ordinary structure reads its class record `+0x10` and `+0x14` (`R2204`, `R2205`). The class of
  vtable `L16237` reads its own `+0x138` and `+0x13c` (`R2206`, `R2207`), filled from the message bytes `+0xf`
  and `+0x10` (`L16307`..`L22581`).
- Unit: 256 per cell. A 3 by 2 structure at cell (x, y) holds (256x+128, 256y+128) and (256x+384, 256y+256).

**Confidence.** High for the stores and the arithmetic. Medium that the Position cell is the least corner for every
class: that is read from `TERR-STRUCT-106` and `TERR-STRUCT-100`, not measured here per class.

**Extends.** `TERR-STRUCT-106`, `SAV-1197`.

### UNIT-346

Windows `evidence/nav/r1-rom1/q12-*.txt`, `r2-rom1/q12-routearms.txt`, `q12-paneluse.txt`,
`r7-rom1/q12-pack-press.txt`, `q12-pack-release.txt`; tables
`r2-rom1/q12-routetable.txt`, `q12-panelvt.txt`, `q12-gridvt.txt`.

- Delivery. Windows forms the double click (`MENU-143`); the router `R0390` sends 0x203 to slot `+0x5c` of the
  control under the point (`L22582`..`L22583`).
- Pack (`R1243`). It asks slot `+0x88` for the index under the point; -1 does nothing. It reads no stored index, item
  pointer or time of the first press. When the first press hit another cell, the cell under the second point is used.
- A gold entry (word `+6` = 0xffff) opens the drop-gold dialog when the purse is above 0 (`L22584`..`L21757`).
- Any other entry goes through `R1264(index, 1)`: one item is taken in hand. It is refused when an item is already in
  hand, when the selected unit's owner is not the client's player, or, for item class 0 and 1, when the unit's action
  is 3, 7 or 8. Then the character panel's `R0240` receives slot `class - 1` and equips or uses it, or returns it
  to the pack.
- Worn box (`R2028`). A stencil byte gives the slot; 0 does nothing. It needs exactly one selected unit and drawable
  `+0x18c` bit 0. Slot `+0x78` (`R0339`) takes the piece in hand, then the pack grid's `+0xa4` (`R0242`) inserts
  it at the index of the first visible cell (`L22585`..`L11905`).

**Confidence.** High for the two double-click routines read whole. Medium for "no routine read compares": the bodies of the
press, move and release slots `L10015`, `L22586` and `L18866` store no cell that `R1243` reads, but a store in
their callees or in an unread caller is not excluded.

**Unknown.** Run: with the pack open, press on one cell and make the second press on its neighbour inside the system's
double-click rectangle; note which item is used. Double click a worn piece with the pack scrolled by three cells.

**Extends.** `MENU-143`, `MENU-145`, `TOWN-349`.

**Amended.** `UNIT-386` answers the run line.

## Derive calls on a placed Human and the fate of its authored skills (EXP-0724)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-351 | ROM1 placed Human is derived again (`vt+0x50`) by load change `R0451`, weapon attach and removal, revive `R0672`, training `R0838`, effect tail `L06977`, walks over its Player's units; class 0x21..0x3f also by skill gain. | High / Medium | ● active (amended) | [EXP-0724](../experiments/EXP-0724-rom1-ai-6/EXP-0724.md), [EXP-0819](../experiments/EXP-0819-last-readings/EXP-0819.md) |
| UNIT-352 | ROM1 spawner stores each nonzero skill byte 1..5, with no test of the others, only in `+0xa8+2i`; the next Human derive, or for class 0x21..0x3f an experience call `R0810`, copies the base words `+0x116+2i` over all five. | High / Medium | ● active (amended) | [EXP-0724](../experiments/EXP-0724-rom1-ai-6/EXP-0724.md), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md), [EXP-0837](../experiments/EXP-0837-mage-skill-swap/) |

### UNIT-351

Census `evidence/nav/r2-rom1/q7-disp-50.txt` (every operand with displacement 0x50; the rows whose instruction is a call);
windows `evidence/nav/r3-rom1/q7-win-*.txt`, `evidence/nav/r5-rom1/q7-win-*.txt`; dwords `q7-dw-L03967.txt`,
`q7-dw-L03968.txt` (`R0280` in both Human-side tables); callers `evidence/nav/r3-rom1/q7-callers.txt`; the Player
routines `evidence/nav/r6-rom1/q7-*.txt`, `evidence/nav/r7-rom1/q7-win-R0823-0.txt`, `-1.txt`.

| Site | Routine | Condition read |
|---|---|---|
| `L04444` | Human constructor `R0656` | at the end of the build |
| `L04446` | placement spawner `R0151` | before the authored overrides (`UNIT-321`) |
| `L08234` | load change `R0451` | only when load / capacity (`+0x90` / `+0x92`, integer) changes |
| `L04009`, `L04200` | weapon attach `R0850`, removal `R0853` | after the store of `+0xb6` |
| `L14422` | revive `R0672` | always |
| `L04468` | skill experience `R0810` | class word `+0xe` in 0x21..0x3f and the level flag set; not an ordinary placed Human (`UNIT-352`) |
| `L08238` | training `R0838` | always |
| `L06977` | effect dispatch `R0843` | common tail |
| `L08131` | `R1562`, called from `R0823`, `R0065`, `R0430` | always inside `R1562`; its callers gate it: a dword of the calling object in `R0823` and `R0065`, the typed text `+god` in `R0430` |
| `L13986` | Player routine `R0823` | the Human that routine builds, not a placed one |
| `L08636` | dispatcher `R0061` | each element of the list `Player+0x20`; the arm's own gate is not read |

Gates of `R1562`: `+0x12c` or `+0x134` nonzero at `L09275` (`L22869..L22870`), on the Human just built; `+0x134`
nonzero at `L09276` (`L22871..L22872`). Behind `+god` (`L09273`, `L09274..L22873`), `L09271` takes
`Player+0x34` and `L09272` walks the list `Player+0x20`. So a placed Human is reached by the walks at `L09272` and
`L08636`, when it is in its Player's list.

An armour attach `R0848` reaches the derive only through `R0451` (`L17276`).

The identifier prefix that clears the equipment gate of the constructor is `Hero` (`UNIT-313`; the text at
`L09562`).

**Confidence.** High for the sites and conditions in the table. Medium for the list as complete: the other calls
through slot `+0x50` in the census were assigned to other classes by their owner's address or a tested result, not
read one by one, and a jump through the slot or a computed offset is outside the census.

**Unknown.** Which of these runs first for a given placed Human after mission start.

**Extends.** `HERO-HP-072`, `UNIT-313`.

**Amended.** [EXP-0819](../experiments/EXP-0819-last-readings/EXP-0819.md) question 5: for the party the order of the mission start computes every unit of the player (High), with the first step (Medium; `UNIT-1005`). `MOVE-142` had read this arm (subtype 3, gate `[L00004]`); the words "the arm's own gate is not read" in the table no longer hold.

### UNIT-352

Windows `evidence/nav/r1-rom1/q9-win-L22874.txt`, `evidence/nav/r2-rom1/q9-win-L22875.txt`,
`evidence/nav/r3-rom1/q9-win-R0280-0.txt` .. `-3.txt`, `q9-win-R0899.txt`, `evidence/nav/r6-rom1/q9-win-R0810-0.txt`,
`-1.txt`, `evidence/nav/r7-rom1/q9-win-R0151-0.txt`, `q9-win-L03163.txt`; census
`evidence/nav/r3-rom1/q9-disp-a8.txt`.

- Store. The loop runs i = 1..5 (`L12749..L12750`). Its one condition is the byte `record+0x31+i` nonzero. The fifth
  byte (i = 5, word `+0xb2`) is stored like the others. No later instruction of the spawner stores a skill word.
- Base. The derive reads the words `+0x118..+0x120` (`+0x116+2i`, i = 1..5). Displacement stores to them stand in
  `R0810`, `R0825`, `R0899`, `R0838` and `R0657`; the spawner holds none. The constructor filled them
  from the Humans row before the spawner's stores (`L12582`, `L22876`).
- Overwrite. `R0280` copies `+0x116+2i` to `+0xa8+2i` for i = 1..5 (`L22708..L22709`), adds the modifier word
  `+0xe8+2i` with a cap of 100 (`L03933..L22877`) and clamps to 0..100 (`L03934..L22878`). No skill byte
  conditions the copy of another.
- Experience call. `R0810` makes the same copy at `L22879..L22880` before its level test, so a call that gains no
  level also removes the authored words. Its tail then adds only `+0xe8+2i` (`L22881..L04471`), with no derive call.
- Class gate of that call. `R0810` returns at once unless the class word `+0xe` lies in 0x21..0x3f
  (`L22882..L21205`); the exits on the source's owner and relation follow (`L17654..L17667`). An ordinary
  placed Human holds its Humans row's `typeID` (`ANIM-106`), at most 24 over the 215 rows of either root
  (`experiments/EXP-0431-*/evidence/humans-rows-en.txt`, `-ru.txt`), so the call does not copy for it. Only a Human the constructor builds in nonzero mode gets 0x21..0x24 (`L03163..L03165`); the
  spawner passes a computed mode only in its npc arm (`L22883`, the `Hero` flag, `PARTY-M20-031`) and passes 0 in
  the other two (`L22884`, `L22885`).

So the record holding one or several nonzero bytes makes no difference. A Human loses every authored skill at its first
derive (`UNIT-351`) or, with a class word in 0x21..0x3f, at its first experience call that reaches `L22886`, whichever
comes first after the spawn. A Unit-class actor keeps them: its slot `+0x50`, `R0836`, writes only `+0xa0`
(`UNIT-196`).

**Confidence.** High for the loop, the base words, both copies and the class test. Medium that an ordinary placed Human
stays outside the class range: `ANIM-106` grades "nothing rewrites the class during play" Medium. Medium that a given
placed Human is derived before it is observed: no run or save was read.

**Amends.** `UNIT-321`: the clause that skills lie outside the derive is withdrawn.

**Extends.** `UNIT-PLACESKILL-086`, `UNIT-PLACEFRONTIER-099`, `HERO-SKILL-009`, `HERO-SKILLUP-073`.

**Amended.** `UNIT-787`: two original-authored files of mission 41 hold the spawner's store before any derive, 70 and 50 in all five live words over base words 20, 20, 0, 0, 0.

EXP-0809. A creature keeps the authored byte: `UNIT-787`. A person loses it at his first derive, whatever other bytes the record holds.

**Amended.** `HERO-460`: the constructor does not always leave the row's skills in the base words. When the row's own things add to a skill, it stores the base again from the live word after they are on, so the base holds the addition too. One shipped row has such a thing, and it stands on no campaign map.

## Actor construction facts for three divergence questions (EXP-0719)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-311 | ROM1: a script cast actor leaves its constructor with +0x3c = 0: `R0901` passes its object to `R0185`, which stores 0 at `L06151`; the class setup that writes +0x3c needs a nonempty name, and `R0901` pushes the empty `L06853`. | High / Medium | ● active | [EXP-0719](../experiments/EXP-0719-div-research-5/EXP-0719.md) |
| UNIT-312 | ROM1: a creature can hold a spellbook: class setup `R0184` stores a new Spellbook at actor+0x140 when its Units entry slot 0x30 is above 0 (`L21960`), and for type 0x47 or 0x48 without one (`L17378`). | High / Medium | ● active | [EXP-0719](../experiments/EXP-0719-div-research-5/EXP-0719.md) |
| UNIT-313 | ROM1 `R0656`: a name beginning `Hero` clears the equipment gate whatever the mask, sets argument 2 to 1, drops 5 characters and prefixes `Man_` unless the rest begins `Man`; the ten definition equipment cells are skipped. | High / Medium | ● active | [EXP-0719](../experiments/EXP-0719-div-research-5/EXP-0719.md) |

### UNIT-311

Windows `evidence/nav/r2-rom1/q7-win-L22430.txt` (`R0901..L22431`), `evidence/nav/r1-rom1/q7-win-R0185.txt`,
`evidence/nav/r2-rom1/q14-win-L17057.txt`; censuses `evidence/nav/r1-rom1/q7-callers-R0185.txt`,
`evidence/nav/r3-rom1/q7-abs-L06853.txt`.

- `R0901` keeps its `ecx` in `[ebp-0x14]` (`L22432`), stores the vtable `L00001`, builds a string from
  `L06853` (`L13982..L22433`), pushes it and calls `R0185` with `ecx = [ebp-0x14]` (`L22434..L00495`).
- `R0185` keeps `ecx` in `[ebp-0x28]` and stores dword `[[ebp-0x28]+0x3c]` = 0 at `L06151`. Its call of the class
  setup `R0184` (`L00493`) runs only when `L04697` on the name returns above 0 (`L22435`, `jle`).
- `R0185` has five rel32 callers, the constructors `R0901`, `R0501`, `L06022`, `L06020`, `L06021`.
- `L06853` appears as an immediate or absolute operand once in the decoded `.text`, the push at `L13982`; it lies
  past the file bytes of `.data`, so it is zero at load. UNIT-169 states the empty-name skip.

**Confidence.** High for the stores, the base registers and the gate. Medium that `L06853` is empty when the
constructor runs: a store through a base register or a block copy into it is outside the census.

**Unknown.** Whether any of the never-referenced cast entries reads this actor: a run that breaks on them in a mission
with computer casters.

### UNIT-312

Windows `evidence/nav/r2-rom1/q14-win-L12604.txt` (`L12604..L22436`), `q14-win-L17057.txt`; censuses
`evidence/nav/r1-rom1/q14-disp140.txt` (149 operands with displacement 0x140, 28 stores),
`q14-callers-R0184.txt` (one rel32 site, `L00493` in `R0185`).

- `L12604..L21960`: when the Units entry value at slot 0x30 is above 0, the setup ORs 2 into actor byte +0x4c,
  allocates 0x1c bytes, constructs them with `R0462` and stores the object at actor+0x140. The loop at `L22437`
  then reads slots 0x30 + 2i for i = 0..2 (UNIT-SPELL-007).
- `L16836..L17378`: for actor word +0xe equal to 0x47 or 0x48 it ORs 6 into +0x4c and, when +0x140 is 0, stores
  a new 0x1c object built by `R0462` at +0x140.
- The shared initialiser `R0185` stores +0x140 = 0 (`L17057`) and calls the setup for a name of nonzero length
  (UNIT-311), for every constructor that passes one.

So a creature built with its class name whose entry lists Spell 1, or of type 0x47 or 0x48, holds a book at +0x140,
and the sender arm of UNIT-231 then writes its drawable +0x1c when an update carries bit 0x400000.

**Confidence.** High for the two stores and their gates. Medium that map creatures pass their class name: the
constructors' callers are not read here. The other 26 stores are not typed here;
the census lists their owners.

**Unknown.** Whether the information card's spellcaster caption shows for such a creature: a run that opens the card
of a spell-casting creature.

**Amends.** UNIT-231: "a creature keeps 0" holds only for a creature without a book.

### UNIT-313

Window `evidence/nav/r1-rom1/q12-win-R0656.txt` (`R0656..L21882`, 256 instructions); texts
`evidence/nav/r1-rom1/q12-asc-L09562.txt` (`Hero`), `evidence/nav/r2-rom1/q12-asc-L22438.txt` (`Man`),
`q12-asc-L09564.txt` (`Man_`), `q12-asc-L04508.txt` (`Unknown`).

- The gate local `[ebp-0x1c]` = (argument 3 == 0) (`L12762..L12764`).
- After the optional '.' split, `R0996` (Find) of `Hero` in the name returning 0, that is a name beginning with
  `Hero`, enters the arm `L13875`: argument 2 = 1, the gate = 0, the name = its tail from offset 5. When Find of
  `Man` in that tail is not 0, the name becomes `Man_` + tail (`L22439..L22440`).
- Every path then stores `Unknown` in actor +0x80 and, by the flag `[ebp-0x18]` and the number `[ebp-0x10]`, may
  replace it with an entry of the table `L07955` (number below 7) or `L07956` (below 10), then searches the
  Humans collection `L02111` from index 1 by the name.
- At `L03517` a zero gate jumps to `L13963`, past the ten-cell equipment loop (UNIT-PLACEGEAR-098).

So a definition reached through a `Hero` name gets no definition equipment from this constructor, for any mask. This
names the special identifier-prefix branch of UNIT-PLACEGEAR-098.

**Confidence.** High for the tests, stores and the jump. Medium for the equipment the actor ends with: callers may
equip it after the constructor returns, and the code after `L13963` is not read.

**Unknown.** Which placements carry a `Hero` name.

## The tavern client list, the first Diary send and the Player across the town (EXP-0733)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-415 | At the end of a won mission the client list keeps only the local player's own hero-band units above -10 HP; tavern entry adds the stock units. No actor in the chapter-140 tavern answers `npc62` on that route (Medium). | High / Medium | ● active (amended) | [EXP-0733](../experiments/EXP-0733-rom1-client-3/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| UNIT-416 | After a LOAD the first opcode 186 is sent at mission entry (first: Medium): its server arm sends the Diary at `L08063` with no comparison of counts. Later kill sends compare `count>>1` before and after one increment. | High / Medium | ● active | [EXP-0733](../experiments/EXP-0733-rom1-client-3/) |
| UNIT-417 | Town entry, town exit and the next mission keep the single-player Player and never reset its Diary (Medium: no Diary writer census). A mission left without a win ends in the main menu or a LOAD; both free them. | High / Medium | ● active | [EXP-0733](../experiments/EXP-0733-rom1-client-3/) |

### UNIT-415

Windows `evidence/nav/r1-rom1/q5-win-*.txt`, `r2-rom1/q5-win-*.txt`, `r3-rom1/q5-win-R1318.txt`,
`r6-rom1/q5-win-*.txt`; callers
`q5-callers.txt`, `r4-rom1/q8-callers-2.txt`.

- The win arm of mission end calls the client cull `R0809` (`L07290`, its only call) before the town opens; with
  `campaign+0x3bc` = 0 the arm leaves before it (`SESS-END-011`). It walks the
  client map `+0x9b8` and keeps a unit only with bit 0 of `+0x18c` set, health word `+0xfc` above -10 and `+0x14` equal
  to the local player `view+0x9b4`. Units of other players, mercenaries, creatures and structures go:
  each collected key is looked up, its object deleted and its node taken out of the map (`L23518`..`L23519`).
- Tavern entry `R1318` calls `R0645` (`L09216`): it removes the units whose byte `+0x15b` is nonzero (removal
  `L23520`..`L23521`), sends command 0x37, for which the server rebuilds the stock units (`MERC-CMD-007`, `SAV-926`), and drains the dispatcher.
- So the list in the tavern is the party's heroes and the stock units (Medium: what else adds to the list between the cull
  and the tavern was not enumerated). The placements of `scn:140.alm`, or of the mission before, are not in it.
- `npc62` is Human, Mage, Female, Face 4. The resolver `R0741` takes the first actor for which `R0742` passes
  (`DLG-SPEAKER-023`). `DLG-SPEAKER-041` gives the terms: a hero has no bit 0x10, and the stock mages have faces 2, 2
  and 1. None passes, and the drawable is synthesised: `graphics\equipment\fmage\4.256`.

**Confidence.** High for the cull's three conditions and the tavern call. Medium for the answer: the facts of the stock
units and of the hero bits are `DLG-SPEAKER-041`'s, and a town opened by LOAD does not pass the cull; what its client list
holds was not read.

**Amends.** `DLG-SPEAKER-041` (its assumption that the client holds the placements of `scn:140.alm`).
**Extends.** `DLG-SPEAKER-023`, `MERC-CMD-007`.

**Amended.** EXP-0810. After a LOAD in the town the answer is the same: no unit answers `npc62` and the speaker is built new. The town LOAD (`L27955`, `L03782`) brings the Player's own actors. The two original-written town files (`89cfca4c14e2`, `b4e5ceb73018`) hold one Player and two actors, both of hero types 0x21 and 0x24, which never carry bit 0x10. Entering the inn first removes every unit with a stock type (`L27956`) and then adds the stock, whose mages have faces 2, 2 and 1. High for the routines, Medium for chapter 140: no save of it is at hand.

### UNIT-416

Windows `evidence/nav/r1-rom1/q7-win-*.txt`, `r2-rom1/q7-win-*.txt`, `r6-rom1/q7-win-L23522.txt`; callers
`q7-callers.txt`, `r6-rom1/q7-callers-L08064.txt`.

- `R0099` opens a mission for a start and for a resume; the LOAD path `R1284` calls it (`L06711`). After the
  session start it calls `R0545` (`L03843`) unless `+0x6bc` is 3 (`L23203`..`L23204`). That routine sends opcode 4 with the resume argument in dword `+0xa`.
- The server arm `L06671` finds the Player by the word `+5` and calls `R0131(player, +0xa == 0)`. In single
  player a resume skips the placement `R0065` only. With the server's `+0xc` nonzero the same argument also guards a copy
  of diplomacy bytes (`L23522`..`L23523`), which sends nothing. With `Player+0x34` nonzero the routine reaches `L08063` and calls the sender `L08064`
  for the Diary. No count is tested. With `Player+0x34` equal to 0 it logs and returns without the send.
- So in single player the levels are sent at each mission entry, a LOAD inside a mission included.
- After a kill, `L08149` calls `R1484`: it reads the count into a local, raises it by one while it is at most 16, and
  sends when the Diary's `+0x2c` is nonzero and the new `count>>1` differs from the old one. The kill path reads
  no last-sent value; its gate depends only on the count and the increment.

**Confidence.** High for the two send sites and their conditions. Medium that the entry send is the first: `L08064` has
three callers (`SAV-1718`); the other two are a kill and a chat command, and the queue before opcode 4 was not read. Medium
for the packet's arrival at the client: the local
transport after a LOAD was not read, and `SAV-948` leaves delivery Unknown.

**Unknown.** The sub-tick of the first draw with the refilled table. Run: EN original, LOAD a mission save with nonzero
Diary counts, log `L08064` and `L08062` with the sub-tick and point at a creature of a counted row at once.

**Amends.** `UNIT-148`, `SAV-1172` (the first send after entry or LOAD). **Extends.** `UNIT-145`, `SAV-997`,
`SAV-1718`.

### UNIT-417

Windows `evidence/nav/r1-rom1/q8-win-*.txt`, `r2-rom1/q8-win-*.txt`, `r3-rom1/q8-win-*.txt`, `r4-rom1/q8-*.txt`,
`r6-rom1/q8-win-*.txt`; callers `q8-callers.txt`, `r4-rom1/q8-callers-2.txt`, `r6-rom1/q8-callers-R1566.txt`.

- The constructor `R0201` has six call sites: `L13228`, `L13229` (join), `L13230` (map loader), `L13231` and
  `L13232` (named script players) and `L23524` (class factory for LOAD). The Diary constructor with an
  owner, `R1565`, is called only from it (`L08333`). A second one, `R1566`, clears the owner `+0x2c` and has two
  callers: the class factory `L23525`, which serves the archive read, and `R0656`, which stores the new object at
  `actor+0x1e4` (`L23131`..`L13974`), the actor's own Diary (`SAV-982`), not at `Player+0x40`. That no other code replaces
  the pointer `Player+0x40` was not searched (Medium).
- Win: the arm of message 0x41d calls the client cull and the server cull `R0826`, then opens the town. The server cull keeps a Player
  only when `+0x28` is 0 and the name is not `Self` (`L07386`..`L16791`, `SAV-1358`). For a kept Player it clears
  byte `+0x3d`, deletes its units outside the class band 0x21..0x3f and refills the
  heroes' health and mana. It does not write `+0x40`. The other Players are deleted. The teardown `R1303` does not run.
- Next mission: `R0423` (one caller, in `R0128`) takes the first Player of the list for roster entry 1 when the
  session is single-player and the list holds one Player, and writes `+0x28` and `+0x44`. The join `R0913` and
  `R1575` look a Player up by name first and build one only when none is found; `R0474` does so for `Outposts`.
- No win: `campaign+0x3bc` is 0, `L07930` runs the cull, then posts 0x421. The main menu `R0816` calls `R1303`
  (`L23072`), which frees the server object with its Players. A new campaign builds an empty Diary. Load Game
  from the failure panel reaches the arm `L06707` (`VIDEO-MUSIC-063`), which calls the same `R1303` (`L14112`) and
  then the LOAD path `R1284`; that builds the Player from the file, Diary included (`SAV-847`).

**Confidence.** High for the constructor census, the cull and the loader arm. Medium for "never reset": the routines on
the route were read, but writers of the Diary's arrays and of `Player+0x40` were not enumerated across the image.

**Amends.** `UNIT-148` (its Unknown on town entry and exit). **Extends.** `PARTY-PERSIST-014`, `PARTY-PERSIST-028`,
`SESS-END-011`, `VIDEO-MUSIC-063`, `AI-1472`, `SAV-1358`.

## Placed and hired persons, a dead hero's sack order, the Diary row of a created victim (EXP-0726)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-361 | A ROM1 placed or hired person of a class below 0x1a is drawn by its type word, not its equipment; a speaker is sought in the client's actor map, else built (Medium); three lists bound the hire offer, the spawn body only a nonzero count. | High / Medium | ● active | [EXP-0726](../experiments/EXP-0726-rom1-client-1/EXP-0726.md) |
| UNIT-362 | A dead ROM1 hero's shield, weapon and worn 1..12 follow the carried items while the insert index is 10000; after an equip or pickup left index i they go in reverse before the item then at i (no reset found, Medium); a hero adds no gold. | High / Medium | ● active | [EXP-0726](../experiments/EXP-0726-rom1-client-1/EXP-0726.md) |
| UNIT-363 | The ROM1 Diary writer counts a victim under its own row byte `+0x0c` and never looks up a creator: a summoned Unit under its Units row, a body built from a Humans row under that row number up to 63, and not at all above. | High / Medium | ● active | [EXP-0726](../experiments/EXP-0726-rom1-client-1/EXP-0726.md) |

### UNIT-361

Windows `evidence/nav/r2/q6-force.txt`, `q6-derive-gate.txt`, `q6-client-create.txt`, `q6-spawn.txt`, `q6-tier.txt`,
`q6-offer-*.txt`, `q6-walk.txt`.

- Sprite. The client stores the wire class in drawable `+0x20` (`L02143`), then calls `R0590` and `R0551`. For a
  class below 0x1a, `R0590` keeps `+0x20` and sets flag bits 0x18, without bit 0 (`L03207`..`L03524`). `R0551`
  derives a class from equipment only when bit 0 is set. So the drawn class stays the type word. A type word in
  0x20..0x3f gets class 1 and bit 0 and is derived from equipment (`L04223`..`L03169`): a person placed in hero mode is
  outside this rule (`DLG-SPEAKER-041`).
- Hired. `R1142` builds types 1 and 2 from a Units name and types 3..15 from the Humans name `NPC%02d_%d`
  (`L03123`), the constructor a placed person uses. The second number is the tier 1..4 of the mission (`R1802`).
- Cast. A conversation seeks a speaker in the client's actor map and else builds one (`DLG-SPEAKER-022`, `DLG-SPEAKER-023`). In the
  tavern that map holds the party's heroes and the stock units of the tier (`DLG-SPEAKER-041`, Medium).
- Bounds of the offer. The inn view keeps a type of the mission's `Mercenaries` list that is in the unlock list (`L08439`..`L08438`);
  the walk `R0746` drops a type with an empty pool. A hire takes the whole pool of its type (`MERC-HIRE-003`).
  The hire also compares the money with the price (`TAVERN-LIMIT-040`).
- The server's loop `L22887`..`L22888` runs over the command's elements and skips a zero count. It tests neither shelf,
  unlock nor a head limit.

**Confidence.** High for the class path, the offer and the spawn loop. Medium for the cast, which composes older claims.

**Unknown.** The actor map during a town conversation outside the tavern. Run: open the inn at mission 100, break on
`R0742` and list the map at `+0x9b8`.

**Extends.** `HERO-188`, `UNIT-APPEAR-030`, `DLG-PARTY-087`, `MERC-SHELF-002`, `TAVERN-LIMIT-040`.

### UNIT-362

Windows `evidence/nav/r1/q7-*.txt`; census `q7-index-1c.txt`.

- Index. The container constructor stores 10000 at `+0x1c` (`L08609`). Order 0x21 (`L17212`), the pick-up source of
  command 0x22 (`L04608`) and its equip destination (`L04609`) store a cell index there. The equip arm stores the
  source index before the equip and puts a displaced piece back at that index (`L04616`). Using a potion is the same arm. Order 0x21 stores the
  index the client sent and leaves it set (`ITEM-248`).
- Death. `R0208` adds the shield, the weapon when its parameter 15 is nonzero, and worn cells 1..12, each through
  `R0929`, which inserts at `+0x1c`. `R0930` skips a null item, merges an equal stackable one, appends when the index
  is at or above the count and else inserts before that place. The order reaches a sack only when the container survives the
  suppression of `ITEM-DEATH-012`.
- Index 10000, with neither an equip nor a pickup since the pack was built. Pack potions, ring gives: potions, ring, shield, weapon, worn 1..12.
- Index i, with i at most the count left in the pack: items 0..i-1, worn 12..1, weapon, shield, then the item at i at
  death and the rest. After an equip that item can be the displaced piece.
- Sack. With a sack on the cell, `R0472` drains the pack from its head, one unit at a time, into the sack's own container
  through `R0929` (`R0450`). A gold-only sack built with no container of its own has a new one with index 10000, so
  the order above is the opened sack's order; the potion units merge again into one stack.
- Gold. The sack's `+0x3c` grows by the teardown's local (`L02142`). That is 0 for a type word of 0x40 or less, so a hero
  adds none and the purse is not touched.

**Confidence.** High for the stores, the insertion and the two sack branches. Medium for the order in play after an equip or a pickup:
the census finds no reset of `+0x1c`, but it is by displacement and a copy or a load can also set the word.

**Unknown.** Run: with potions, a ring and three spare pieces in the pack, equip the second cell, die on a cell with gold,
open the sack and record order and gold; repeat with no equip and no pickup since the pack was built.

**Amends.** `ITEM-256` (whether a lower index can remain at death). **Extends.** `ITEM-248`, `ITEM-CONT-004`, `ITEM-DEATH-012`.

### UNIT-363

Windows `evidence/nav/r2/q11-*.txt`, `r4/q11-create.txt`; census `r2/q11-ctors.txt`.

- Caller. The accounting at `L22889`..`L08149` needs a killer `[victim+0x40]` with a type word 0x21..0x3f for which
  `R1561` returns 0. It passes the victim to `R1484` on the Diary of the killer's Player.
- Row. `R1484` indexes by the victim's byte `+0x0c`. It skips the victim only when class slot `+0x30` returns nonzero and
  the byte is above 63. That slot returns 0 for vtable `L00001` (`R0182`) and 1 for `L00002` and `L00003`
  (`R0183`). No creator, summoner or script field is read. The count stops at 17
  (`L22890`, `UNIT-147`, `SAV-842`).
- Writers of the byte. `L08150` stores the Units row whose name matches; `L08151` stores the Humans row whose name
  matches.
- Summon. The spell arm builds its creature at `L03125` with the Units constructor `R0501`.
- Created bodies. The two constructors have 27 direct call sites: the map spawner `R0151`, the map-section group loader
  `R0062`, the console creator `R0066`, the join and tavern routines and the summon. The constructors take a name, so each
  body takes the row of its own name. A Humans body with a row of 63 or less raises the array element of that number, which is
  also a Units row's element.

**Confidence.** High for the writer, the gate, the slots and the two row stores. Medium for a script-created
body: which of the sites a script instant reaches was not read, and the census sees direct calls only.

**Unknown.** Run: let a hero kill a script-created person and read the Diary array before and after `R1484`.

**Extends.** `UNIT-147`, `SAV-842`.

## Order, occupancy, step-cost word and regeneration stamp writers (EXP-0734)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-427 | None of the row 5 callees `AI-350` left unread writes the order's stage, victim or progress (Medium, direct calls); the approach `R0042` stores progress 3; the pursuit pass runs only with progress 0 | High / Medium | ● active | [EXP-0734](../experiments/EXP-0734-rom1-saves-3/EXP-0734.md) |
| UNIT-428 | ROM1 occupy `R0050` has 6 call sites: placement, teleport, script relocation, the stepper on a cell change, 2 in bodies nothing found calls; it sets mover `+0x82..+0x85`, which the join walk's new mover returns to 0 | High / Medium | ● active | [EXP-0734](../experiments/EXP-0734-rom1-saves-3/EXP-0734.md) |
| UNIT-429 | No live reader of ROM1 mover `+0x72` was found but the raw SAVE copy (Medium): its 2 loads lie in the body `L07128`, which nothing found calls; a changed speed or cell cost acts at the next transit start, which reads both | High / Medium | ● active | [EXP-0734](../experiments/EXP-0734-rom1-saves-3/EXP-0734.md) |
| UNIT-430 | ROM1 actor `+0x138` is stamped at the start of a swing or cast, by turn and step messages and by the constructor; no cancel writes it, so a cancelled action keeps its stamp, which after a swing, turn or step can lie in the future | High / Medium | ● active (amended) | [EXP-0734](../experiments/EXP-0734-rom1-saves-3/EXP-0734.md) |

### UNIT-427

Direct-call closure `evidence/data/row5-closure.txt`; windows `evidence/nav/r6-rom1/q4-win-*.txt`; census
`evidence/nav/r9-rom1/q4-callers-4.txt`; window `evidence/nav/r10-rom1/c-win-R0042.txt`; reference search
`evidence/data/into-L23526.txt`.

- Closure. The direct calls of `R0051`, `R0036`, `R0052`, `R0053`, `R0054`, `R0055`, `R0056`,
  `R0057`, `R0058` and the callees of `R0050`, followed to depth 6, are 169 functions. The hits at
  displacements 0x158 and 0x5c are the Unit constructor (`L16780`, `L13246`), the class initializer `R0184` and
  `L16210`, all on a trigger's temporary caster, a different actor.
- Writers. The approach `R0042`, which the executor calls for rows 5 and 8, runs the pursuit pass and then, when the
  actor is off a cell centre, stores progress `ord+0x09` = 3 (`L00107`) and `ord+0x15` = 0 (`L16196`), as `AI-350`
  reads. The other writers are the executor and the order setters (`AI-350`, `AI-1512`).
- Tail replacement. The pursuit pass `R0043` rebuilds or shortens the static route at actor `+0x15c`. Its direct
  callers are the executor (`L06939`), `R0042` (called by the executor at `L06107` and `L00106`) and two
  sites in bodies that have no direct call and no address reference (`L14182`, `L14183`).
- Reach. The executor tests `ord+0x09` first (`L00572..L00547`). Progress 1 (strike) and 2 (cast) take the switch
  arms `L00092` and `L00093`, which end at the tail `L00010`; the pass that clears the progress also ends
  there. The kind dispatch, and with it the pursuit pass, runs only with progress 0. Other
  writers of the list at `+0x15c` were not searched.

**Confidence.** High for the reach: the test, both arms and the callers are listed. Medium for the closure's absence:
it follows direct calls only, it is cut at depth 6, where 40 of the 169 functions lie with their callees not followed,
and the virtual slots `+0x1c`, `+0x20` and `+0x24` called inside it were not expanded.

**Amends.** `AI-350` (its Unknown on the unread callees). **Extends.** `AI-1512`.

### UNIT-428

Census `evidence/nav/r2-rom1/q5-callers-R0050.txt`, `evidence/nav/r3-rom1/q5-callers-2.txt`; windows
`evidence/nav/r3-rom1/q5-win-*.txt`; reference searches `evidence/data/into-L23527.txt`,
`into-L07101.txt`; review windows `evidence/nav/r10-rom1/c-win-L23528.txt`, `c-win-L14219.txt`, `c-dw-L23529.txt`,
`c-win-L23530.txt`.

| Site | Routine | When |
|---|---|---|
| `L06653` | placement `R1145` | an actor is put on the map |
| `L02042` | stepper `R0047` | the Position's cell word changed in this step |
| `L07169` | `R0039`, operation 0x1a | the arrival cell's record relocates the actor (`UNIT-374`) |
| `L17470` | teleport `R1055` | a teleport lands |
| `L17469` | body at `L07101` | called once, at `L17477`, from a body with no call from outside `L07101..L23531`; 12 dword matches, none equal to the body's start |
| `L07127` | body at `L07128` | no call; one dword match is the operand of the jump in `R0469`, whose table `L23529` holds targets inside `R0469`; the other falls inside another instruction |

- A step inside one cell jumps past the call to `L02043`. The occupy runs once per cell entry, not once per step.
- `+0x82..+0x85` are Position bytes copied at that call (`MOVE-240`), so between two entries they hold the cell and
  sub-cell of the last entry, not the current one.
- Exception: the join walk `R0065` places the member (`L06656`, `L06655`) and then replaces its mover by a new one
  from `R0206`, which clears all 180 bytes (`L23532..L14157`). A carried member holds 0 there until its first cell
  entry (`SAV-1213`, `SAV-1761`).

**Confidence.** High for the six sites, each read around its call, for the join walk's replacement and for "no call or
reference found". Medium that the two bodies never run: a computed target is outside a rel32 and a dword scan.

**Extends.** `MOVE-121`, `MOVE-240`, `SAV-1213`, `SAV-1761`, `UNIT-374`.

### UNIT-429

Census `evidence/nav/r3-rom1/q6-disp-72.txt`, `evidence/nav/r2-rom1/q6-callers-R1345.txt`; window
`evidence/nav/r9-rom1/q6-win-R1088.txt`.

- Loads. `L07147` and `L07148`, both in the body at `L07128`, for which no call or reference was found (`UNIT-428`).
- Stores. `L07161` at the occupy, `L07162`, `L07163` and `L07164` in `R0039`, and `L07156` in the uncalled
  body. The serializer copies the byte range raw (`SAV-TURNLOAD-822`).
- Transit start. `R1088`, called once (`L06858`), reads actor `+0x8c`, or the Group's speed byte when it is
  nonzero, and in domain 1 the height difference and the mean of the two cells' cost bytes (`R1087`). It uses no
  saved `+0x72`.
- Consequence. A speed or cost change between two crossings changes the duration of the next transit started after it. It
  does not change the running one, and `+0x72` plays no part in either.

**Confidence.** High for the two loads, the missing call or reference of their body and the transit start's sources.
Medium for the reader negative: a read through a computed pointer is outside a displacement census, and a computed
call of the body is outside both scans.

**Amends.** `MOVE-240` (its two loads are not live). **Extends.** `MOVE-426`.

### UNIT-430

Census `evidence/nav/r2-rom1/q7-disp-138.txt`; windows `evidence/nav/r3-rom1/q7-win-*.txt`,
`evidence/nav/r4-rom1/q7-win-*.txt`, `evidence/nav/r5-rom1/q7-*.txt`,
`evidence/nav/r10-rom1/c-win-R1380.txt`.

| Store | Value | Reached from |
|---|---|---|
| `L16781` | 0 | the Unit constructor |
| `L02470` | clock + argument | turn and step messages (`R0550`), and the swing start (`L05237`, `R0245`, `R0549`) with reach 1 or less |
| `L02469` | clock + delay | `R1064`, from the swing start `R0549` when the reach byte is above 1 (`AI-561`) |
| `L23533`, `L16038` | clock + delay | cast admission `R0268`, at the start of a cast |
| `L23534` | clock | `R0619`, from `R0269` |

- The LOAD arm reads the dword raw (`L23535`).
- The swing's stamp is set at phase 0 with the clock plus actor `+0x134` and `+0x135`, not at the release of the strike.
- Cancel. The interrupt `R0014` and the cut routine `R1380`, both read whole, have no store there, and the census
  shows no other actor store. `SAV-1771` lists what the two routines do store. A cancelled
  strike or cast keeps the stamp of its start.
- Effect. `R0654` compares clock minus stamp with 0x50 as signed numbers (`L23536`), so a stamp in the future gives
  rate 1.
- After LOAD. No post-load callback writes the stamp. They all run before the first stepper call (`SESSION-223`); the
  first regeneration is at that stepper's phase 12 of 16.

**Confidence.** High for the stores, the constructor and the cancel body. Medium for the caller lists, direct calls only.

**Amends.** `SAV-1355` (stamps also come from turns, steps and casts, and a swing stamps at its start), `AI-561` (the call
it names the release runs at phase 0, `L05237`, before phase 5). **Extends.**
`SESSION-223`.

**Amended.** By `UNIT-535`: the cast stores `L23533` and `L16038` write the clock alone, with no delay added. A cast leaves no stamp in the
future; only a swing, a turn or a step does.

## General resistance, attack types 6 to 9 and a hero without its row (rom1-ai-4)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-331 | The ROM1 Unit constructors store 0 at the General resistance byte `actor+0xce`: a byte fill clears the 22-byte block at `+0xbe`; the General protection word `+0xc2` lies in the same block. | High | ● active | [EXP-0722](../experiments/EXP-0722-rom1-ai-4/EXP-0722.md) |
| UNIT-332 | ROM1 attack types 6 to 9 take the melee arm: `actor+0xb6` stores the type and the strike reads target byte `+0xce` + type, `+0xd4..+0xd7`, the first dword of the modifier object; no shipped Weapons row has such a type. | High / Medium | ● active | [EXP-0722](../experiments/EXP-0722-rom1-ai-4/EXP-0722.md) |
| UNIT-333 | A ROM1 hero built without its Humans row reaches the client as class 0x21 or 0x22, a fighter figure of the chosen sex drawn from worn items; no store to `actor+0x0c` was found on the path, so it appears to keep what the heap block held. | Medium | ● active | [EXP-0722](../experiments/EXP-0722-rom1-ai-4/EXP-0722.md) |

### UNIT-331

Windows `evidence/nav/r1-rom1/q3-R0901.txt`, `q3-R0977.txt`, `q3-L02418.txt`, `evidence/nav/r2-rom1/q4-R0844.txt`.

- `R0901` calls `R0977` on `actor+0xbe` (`L22587..L22588`). It calls `R0839`, which passes the block, 0 and
  0x16 to `L02418`.
- `L02418` is read whole: it fills the given count of bytes with the given byte and returns the pointer. The block
  is `+0xbe..+0xd3`, so `+0xce` (block byte 0x10) and the word `+0xc2` become 0.
- The same constructor clears the modifier object `+0xd4` with a 0x40-byte fill (`R0844`), which covers the
  modifier byte `+0x10e` that the creation fold adds to `+0xce`.
- The named constructor `R0501` makes the same call (`UNIT-196`). The row streamer writes `+0xcf..+0xd3` and leaves
  `+0xce` (`UNIT-196`).

**Confidence.** High: each step is an instruction read here for `R0901`; for `R0501` the call is `UNIT-196`'s.

**Unknown.** Later writers of the block are `UNIT-196`'s and `MAGIC-484`'s subject.

**Extends.** `UNIT-196`: the fill `L02418`, which that card takes from its argument shape, is read.

### UNIT-332

Windows `evidence/nav/r2-rom1/q4-R0850.txt`, `q4-L22589.txt`, `q4-R0844.txt`, `evidence/nav/r1-rom1/q4-L17738.txt`.

- Store. Weapon equip loads parameter 5 and jumps to the melee arm when it is below 10, signed (`L17762`,
  `L07868`). The arm stores the low byte in `actor+0xb6` with no other range test (`L04007..L04008`).
- Skill read. The Human derive tests `+0xb6` above 0 only (`L22590..L04177`). It reads the signed word at
  `actor+0xa8` + 2 x type, adds three times it to to-hit `+0xa6` and a fifth of it to `+0xb4`. The six skill words end
  at `+0xb3`, so types 6, 7, 8 and 9 read `+0xb4`, `+0xb6`, `+0xb8` and `+0xba`.
- Resistance read. The strike loads the target byte at `+0xce` + type (`L09277..L04147`): `+0xd4`, `+0xd5`, `+0xd6`
  and `+0xd7`. A zero byte skips the reduction (`L04153`). The constructors clear that dword (`R0844`).
- Rows. The Weapons column holds 1, 2, 3, 4, 5, 11 and -1 over 27 rows per root, equal in EN and RU (`HERO-DKIDX-162`).
  The -1 row also passes the signed test and would store 0xff.

**Confidence.** High for the arm, the store and both reads. Medium for the row population, cited and not recounted, and
for the value of `+0xd4..+0xd7` in play, whose later writers were not searched.

**Unknown.** Which skill such a blow trains. No shipped row reaches the case; an authored row would show it.

**Extends.** `HERO-DKIDX-162`, `ITEM-WEAPCOL-021`.

### UNIT-333

Windows `evidence/nav/r1-rom1/q12-R0590.txt`, `evidence/nav/r2-rom1/q12-L22591.txt`, `q12-R0923.txt`, `q12-R0747.txt`,
`q12-R1147.txt`, `evidence/nav/r3-rom1/q12-L08171.txt`, `q12-L09050.txt`, `q12-R1624.txt`, `q12-R0160.txt`,
`q12-R0722.txt`, `q12-R0442.txt`, `evidence/nav/r1-rom1/q3-R0901.txt`.

- Class word. With a nonzero mode the constructor tail tests `actor+0x4c` bit 4 through `R0442`. Clear, it stores
  gender + 0x21 in `actor+0x0e` (`L13973..L03165`). The bit stays clear without a row (`HERO-163`, Medium), so a
  mage also becomes 0x21 (male) or 0x22 (female).
- Client. `R0590` takes classes 0x20..0x3f to the hero arm. It ORs 9 into drawable `+0x18c`, ORs 4 when class - 0x21
  has bit 0 (female), ORs 2 when it has bit 1 (mage, not here) and stores figure class 1. The equipment chain then
  picks the body from the worn items; with an empty weapon slot it stays 1, or 2 with a shield (`HERO-190`).
- `actor+0x0c`. The Humans ordinal is stored only on the match path (`L08151`, `HERO-163`). `R0901`, `R0923`,
  `L08171`, `R1624` and `R0160` hold no store at `+0x0c`. `L09050` runs on `actor+0x20`. `R0902`,
  `R0876` and `R0185` are `HERO-163`'s reads; that card states the missing store for all but `R0876`.
- Allocation. `R1147` calls `R0747`, which returns the block of `R0722`. The part of the allocator read holds
  no fill; it pushes flags 0 for its large-block call and ends before the call (`L22592`). No instruction read here
  fixes the value; what `R1568` or a fresh heap page leaves there was not read.

**Confidence.** High for the class store, the client arm and the absent stores in the bodies listed. Medium for the
whole: the clear mage bit is `HERO-163`'s inference, and `R1568` and the remaining constructor callees were not read.

**Unknown.** No shipped root reaches the path (`HERO-164`). Run: with a `Data.bin` whose `PC_*` rows are renamed, create
a hero and read `actor+0x0c`, `actor+0x0e` and drawable `+0x20`, `+0x18c`.

**Extends.** `HERO-163`, `HERO-164`, `HERO-253`.

## The weight word of an item whose weight column is negative (EXP-0742)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-487 | The armour, shield and weapon constructors do not test the weight column's sign: -1 stores 0 at `+0x4a` when the factor product is below 1.5 and a negative word otherwise. One shipped row, weapon `rem`, holds -1. | High / Medium | ● active | [EXP-0742](../experiments/EXP-0742-rom1-client-6/) |

### UNIT-487

Listings `evidence/nav/r3-rom1/q10-*.txt`; table counts from `tools/weightcols` on both roots.

- The base constructors store 1 at item `+0x4a` (`L23538`, `L23539`, `L23540`).
- The fills replace it: armour at `L04728`, shield at `L04729`, weapon at `L23541`. Each computes column 3 times the
  material's `+0x38` times the shape's `+0x38` plus 0.5, truncates toward zero and stores the low 16 bits.
- None of the three compares column 3 with anything. The weapon fill does compare column 11 with -1 and then stores a
  default (`L23542`), so the missing test is particular to the weight.
- With column -1 the sum is 0.5 minus the factor product. A product below 1.5 gives 0, because -0.99 is cut to 0. From
  1.5 it gives -1, from 2.5 it gives -2. The load sum reads the word as signed (`ITEM-STACK-003`), so such an item would
  lighten its owner.
- A magic item (class 14) keeps the 1 of its base constructor (`ITEM-MAGROW-177`).
- Shipped tables, equal in EN and RU: column 3 is negative in one of 66 rows, weapon row 23, named `rem`, with -1. It is
  0 in one row, `BareHands`. Armour runs from 3 to 100, shields from 10 to 100.
- The shape factors run from 1 to 1.3 and the material factors from 0.2 to 2. Over all 80 pairs -1 gives 0 in 68, -1 in 11
  and -2 in one.

**Confidence.** High for the three stores, the missing test, the arithmetic and the counts. Medium that no shipped object uses
row `rem`: its name reads as a remark, and the maps and shop lists were not searched for it.

**Extends.** `ITEM-STACK-003`.

## Voice reply clock and the idle group member (EXP-0739)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-475 | A ROM1 unit with no reply yet (stamp 0, Medium) gets no command reply, stamp or random draw while the clock is below 3000 ms (2000 for selection), at system start and after the 32-bit wrap; a stamped unit is unaffected by the wrap. | High / Medium | ✔ promoted | [EXP-0739](../experiments/EXP-0739-rom1-saves-5/EXP-0739.md) |
| UNIT-476 | An idle ROM1 group member at its post seeks a target each turn; on equal distance and turn the later scanned one wins. In the bodies read only an AI mage draws `rand`, once or twice, to pick a unit and a Defensive spell (Medium). | High / Medium | ✔ promoted | [EXP-0739](../experiments/EXP-0739-rom1-saves-5/EXP-0739.md) |

### UNIT-475

Windows `evidence/nav/r1-rom1/q10-v6c.txt`, `q10-v70.txt`, `q10-v74.txt`, `q10-v78.txt`, `q10-v7c.txt`, `evidence/nav/r2-rom1/q10-imp.txt`, `q10-stamp.txt`.

- The five reply readers `R0578`, `R0579`, `R0580`, `R0581` and `R0582` call `timeGetTime` (`L00849`), subtract the stamp
  `+0x190` in 32 bits and compare the difference unsigned with 3000 (selection `R0579`: 2000).
- When the difference is smaller the routine leaves before it stores the stamp and before it calls `rand`.
- The stamp of a new drawable is 0 (`ANIM-120`). The difference is then the clock itself: the reply is refused while the clock is 0..2999 and
  accepted from 3000.
- The clock starts with Windows, not with the game. It wraps after 2^32 ms, about 49.7 days. In the first 3000 ms after the wrap a
  drawable that never spoke is refused again.
- A drawable that spoke before the wrap keeps the right difference, because the subtraction wraps too. It is refused only when less than
  the limit has passed, or when the time since its last reply is within the limit of a multiple of 2^32 ms.
- The hurt reply stores the same stamp under its own limit of 1500 ms (`ANIM-120`), so a drawable that already gave one is a stamped one.
- A refused click does not start the pause. The next click at 3000 ms or later speaks.

**Confidence.** High for the comparison: the five bodies are short and read whole, and the import is named. Medium that every drawable starts
with stamp 0 (`ANIM-120`).

**Unknown.** None for these readers. The stamp of a drawable made by a bulk copy stays open in `ANIM-120`.

**Amends.** `ANIM-120`: the result it left Unknown in the first 3000 ms and at the wrap is read.

### UNIT-476

Windows `evidence/nav/r1-rom1/q12-patrol.txt`, `q12-guard.txt`, `q12-acquire.txt`, `q12-gap.txt`, `q12-filter.txt`, `q12-turn.txt`, `q12-heading.txt`, `q12-mage.txt`,
`q12-heal.txt`, `q12-buff.txt`.

- Patrol `R0159`: when the current cell equals the waypoint `ord+2`, the next ring node becomes `ord+2` (the head after the tail), then the member
  gets a move there (`ord+8` = 1). The change happens in the turn of arrival, without a wait.
- Guard `R0137`: on the first run it stores its cell as post. Farther from the post than sight `+0xa5` it walks home. With a candidate
  near the post it calls the engage `R0009` (`AI-GUARD-007`). Otherwise it calls the standing acquire `R0022` (`L00335`).
- Patrol calls the guard (`L00345`), so a patrol member and a guard member both reach the acquire and, for an AI mage without a target, the
  draws below.
- Acquire `R0022`: it starts with distance reach + 1 and turn 0xff. A nearer candidate wins. At equal distance within reach a
  candidate wins when its turn is less than or equal to the best. So of two targets with equal distance and equal turn the later in the
  list wins. A flier counts one cell farther unless the member flies.
- Found: `ord+8` = 6 with the target. Not found: an AI member gets `ord+8` = 0x0b; a mage first tries `R0113`. A member of a human player goes to
  `R0015`.
- When the member stands in the middle of its cell and still claims another, the claim is cleared.
- Random numbers: none in the scans and compares. The AI mage path can call `R0394`, which draws once at `L01758`, and again at
  `L01759` when the unit drawn is of the same Player, needs no healing and the mage has full mana. It is reached only by a mage with a book, more than 10
  mana, the spell Heal, full health and no hurt ally.
- An idle fighter or beast draws nothing in these bodies.

**Confidence.** High for the arms, the tie rule and the two draws. Medium that no further helper of the idle turn draws: the callees of
the mage path were followed only through the bodies named here.

**Unknown.** The name `group_move_setter` of the question is not in the function registry, so no address was matched to it. Run for the draws:
map 10, one AI mage with Heal at rest, breakpoint on `rand`, 32 turns.

**Extends.** `AI-ACQUIRE-002`, `AI-340`, `AI-786`, `AI-GUARD-007`.

## A dead hero's class after LOAD; stride boundary and refused step (EXP-0736)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-451 | After a ROM1 LOAD a party hero dead at stage 2 to 4 is drawn with the class derived from the body's slots (Medium): the drawable is built with class byte 0, and none of the four register stores left open writes 6 to it on LOAD. | High / Medium | ✔ promoted (amended) | [EXP-0736](../experiments/EXP-0736-rom1-saves-4/EXP-0736.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| UNIT-452 | At a stride boundary ROM1 calls fixed routines only: the step frees the claim, clears the dynamic route list and stride counters and ends the order step; a step refused for facing keeps the next cell, the claim and the order step. | High / Medium | ✔ promoted (amended) | [EXP-0736](../experiments/EXP-0736-rom1-saves-4/EXP-0736.md), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |

### UNIT-451

Windows `evidence/nav/r4-rom1/q5-basector.txt`, `evidence/nav/r2-rom1/q5-ctorcopy.txt`, `q5-loader84.txt`, `q5-occupy.txt`, `evidence/nav/r3-rom1/q5-creation.txt`,
`q5-arm76.txt`; censuses `evidence/nav/r4-rom1/q5-copycallers.txt`, `q5-overlap.txt`.

The four stores to a byte `+0x84` that `ANIM-209` left open:

| store | object | value |
|---|---|---|
| `L02485` | drawable, base constructor | 0 |
| `L02486` | drawable, copy constructor | the source's byte |
| `L02487` | a record of the saved Projectiles section, not an actor | from the file |
| `L02488` | the ground mover `[actor+0x154]` | a cell byte |

- The copy constructor's callers are the copy routines `R0595` and `L03008` and the routine at `L23537`; the LOAD path found does not
  call them.
- Stores of any width at `+0x81` to `+0x83` that could overlap the byte: two, both byte stores of the mover (`L02490`, `L02491`).
- On LOAD the entry state creates the drawable (`L09188`) and derives its class from its items through `R0551` (`L03209`). The item message `0x76`
  derives it again (`L03214`).
- The stage arms that store 6 take only stage 0 or 1 to stage 1 (`ANIM-209`). A body at stage 2 to 4 does not enter them.
- The save holds no drawn class of an actor; the class is the client's own.

**Confidence.** High for the four stores and the overlap census. Medium for the result on screen: no original run was made.

**Amends.** `ANIM-209`: the four untraced stores are traced. **Extends.** `HERO-191`.

**Amended.** EXP-0810. The class and the picture are answered by `UNIT-794`: fighter class 1 with bones, mage class 23 with nothing drawn.

### UNIT-452

Windows `evidence/nav/r3-rom1/q11-stepper.txt`, `q11-executor.txt`, `q11-stepstart.txt`, `q11-turn.txt`, `q11-turnstep.txt`, `q11-release.txt`,
`evidence/nav/r1-rom1/q9-div-a.txt`, `evidence/nav/r4-rom1/q11-claim.txt`.

Offsets are in the mover `[actor+0x154]` unless named.

- Each step `R0047` raises `+0xac` and adds `+0xb0` and `+0xb1` to the position. On a new cell it releases the old cells (`R0057`), stores the cell
  and its cost, and occupies the new ones (`R0050`). When `+0xac` reaches `+0xaa` it centres the position.
- Boundary, `R0039` at the centre: `+0xaa`, `+0xac` and `+0xa8` become 0; the claim of the cell at `+0x70` is released (`R0046`); `+0x80` and
  `+0xa6` become 0; the dynamic route list `actor+0x17c` to `+0x18c` is emptied (the static route at `actor+0x15c` is not touched here); then the special cell record of type `0x1a` is handled.
- The executor (`L00096`) sets `actor+0x54` to 1 after each step. At the centre it clears the order's progress byte `+0x09` and
  `actor+0x54`, so the next tick chooses again.
- Start of a step, `R0054`: with no route it only turns (`R0249`). Else it stores the next cell `+0x06` and its own cell `+0x70`, moves the claim to
  the next cell (`R0257`: `+0xa6`, plane bits `0x80` or `0x40` by domain) and compares the current direction with the wanted one.
- Equal: it plans the stride (`R1088`) and makes the first step at once.
- Not equal: the refusal. `R0056` turns and returns nothing. `+0x06`, `+0x70`, `+0x80` and the claim stay, the order's
  progress stays, and no stride counter is set. The next tick enters again.
- Turn `R0056`: the wanted byte is stored; an arc below `0x21` at rest (`+0xa0` = 0) snaps and gives turn length 1; else the direction moves by the turn
  rate `+0x0a`, `+0xa4` gets the arc divided by the rate, rounded up, `+0xa0` = 1 until the two are equal, and `+0x9d` counts the steps.
- Virtual calls in these bodies are the size and domain getters (`+0x1c`, `+0x20`). No callback slot is called. A rate of 0 has no guard before the divide.

**Confidence.** High for the bodies and their stores. Medium that nothing else runs: the callees' own calls were not all followed.

**Amends.** None. **Extends.** `UNIT-374`.

**Amended.** EXP-0809. The kept claim sets bit 0x40 of the cell. A unit that makes its near search later avoids the cell; one that already has the cell in its list does not look and enters it (`MOVE-618`).

## Cast reference, relocation cell, dead records and Building slots (EXP-0727)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-373 | No test ends a ROM1 book cast's hold on the Spell in +0x64: after the release the tick clears it only with a nonzero item +0x68; it stays past recovery until a cast install, a mage's weapon cast or the cut R1380 (others: Medium). | High / Medium | ● active | [EXP-0727](../experiments/EXP-0727-rom1-saves-1/EXP-0727.md) |
| UNIT-374 | A ROM1 actor arriving centred on a cell whose record has type 0x1a moves to the record's target cell when its footprint is free there; only the cell occupancy records change slots in the bodies read (no other registry: Medium). | High / Medium | ● active (amended) | [EXP-0727](../experiments/EXP-0727-rom1-saves-1/EXP-0727.md), [EXP-0807](../experiments/EXP-0807-gaps-fight/EXP-0807.md) |
| UNIT-375 | A ROM1 dead record below stage 5 with health under -10000 never advances: the stage routine returns at once; its own path writes -10001 only with stage 5; that the client keeps drawing its corpse or bone frame is Medium. | High / Medium / Unknown | ● active | [EXP-0727](../experiments/EXP-0727-rom1-saves-1/EXP-0727.md) |
| UNIT-376 | A saved ROM1 Building's +0x46 is a word no code found sets (nonzero in 62 of 601 records), +0x48 is scanRange, read only by the serializer (Medium), +0x60/+0x61 size, +0x64/+0x68 masks; subclasses change tick, Serialize and one test. | High / Medium | ● active | [EXP-0727](../experiments/EXP-0727-rom1-saves-1/EXP-0727.md) |

### UNIT-373

Listings `evidence/nav/r1-rom1/q1-phase5.txt`, `q1-dtor.txt`, `evidence/nav/r6-rom1/q1-teardown.txt`, `q1-cancel.txt`, `q1-strike.txt`,
`q1-load-*.txt`, `evidence/nav/r7-rom1/q1-*.txt`; census `evidence/nav/r1-rom1/q1-disp64.txt`, `q1-cancel-callers.txt`.

- The release runs when the sub-phase 5 countdown `+0x6c` reaches 0 (`L05336..L05338`). State 13 calls `R0002` with the
  target, state 14 `R0003` with the cell, both on the Spell in `+0x64`.
- The next instruction pair tests the item: `cmp [actor+0x68], 0` and `je L19321` (`L16089..L19322`). With an item, `+0x68` and
  `+0x64` become 0 (`L04547..L00044`); an item of class 0x0e and the Spell are deleted first. Without one, nothing is cleared.
- The sub-phase becomes 7 and the recovery countdown is set. For states 13 and 14 with `+0x64` nonzero the Spell row's first
  value is added to it (`L17631..L04383`). So the reference is still read after the release.
- Later changes for a book cast: the next cast install or a mage's weapon conversion replaces the reference (`MAGIC-378`), and
  `R1380` stores 0 on every path (`L22891..L16093`).
- `R0014` returns at once when `+0x68` is null (`L22892..L22893`, `MAGIC-405`), so it does not touch a book cast.
- The strike `R0246` has a weapon arm that stores the weapon's Spell and then 0 (`L00049`, `L15277`). It runs only for a
  weapon with `+0x80` nonzero (`R0408`) on an actor whose mage bit, `+0x4c` bit 4, is clear (`R0859`, `L22894..L22895`). A
  mage never takes it: with such a weapon the tick turns action 3 into state 13 before the strike (`L15299..L15270`).
- Load census at displacement 0x64 in actor code: destructor `R1136`, tick `R0037`, cancel `R1380`, `R0014`, strike
  `R0246` and the serializer `R0210`. The destructor frees the Spell only when `+0x68` is an item of class 0x0e.
- Four more loads are not of an actor. `L22620`, `L22621` and `L22622` pass the word to WSOCK32 ordinals 1, 2 and 13; the
  object holds a socket there, made by ordinal 23 (`L22896`). `L22623` loads a function address from the record that
  `R0228` returns and calls it (`L22897`).
- Saves: the 31 labelled files hold no set `+0x64`. The five files of `SAV-1254` hold two more actors, with action 0 and 16,
  sub-phase 0, `+0x64` set and `+0x68` null. This fits a kept reference and is not needed for the claim.

**Confidence.** High for the test and its place, and for the early return and the strike's mage test. Medium that no other
routine ends the hold: the census misses computed offsets and bulk copies.

**Unknown.** Run: in a new game of the original, let a mage cast from the book once, save after recovery and read `+0x64`.

**Amends.** `MAGIC-378`: its missing load census is run; the readers beyond the tick are the five routines above.
**Extends.** `MAGIC-377`, `MAGIC-405`.

### UNIT-374

Listings `evidence/nav/r1-rom1/q8-arrival.txt`, `q8-lookup.txt`, `evidence/nav/r2-rom1/q8-release.txt`, `q8-occupy.txt`,
`q8-occupy2.txt`, `evidence/nav/r3-rom1/q9-stand.txt`.

- `R0039`, on a centred arrival, looks the packed cell up in the hash at `manager+0x540b8` and copies the 13-dword record to
  `manager+0x5402c`. Record byte `+0x2c` equal to 0x1a selects the relocation (`L00160`). Target x and y are record bytes
  `+0x30` and `+0x31` (`L22898..L22899`).
- `R0048` tests the footprint at the target twice, once per block plane. A failure leaves the actor where it is.
- The old cells are released by `R0049`: per cell `R0057` clears record slot `+0x04` (domains 1 and 2) or `+0x08` (domain 3)
  and drops an empty record. A claim on another cell is cleared, and mover words `+0xa6`, `+0x80`, `+0x76` become 0.
- Position gets the target cell with sub-cell 0x80, 0x80 (`L20066..L00974`). `R0050` and `R0458` write the actor into the
  same slots of the new cells. `R0044` puts the actor into the standing state, and `R0059(actor, 0, -1)` sends it.
- The registry that is rebound is thus the cell-record hash, by the actor's pointer. In these bodies there is no access to the
  runtime-id bitmap, the server actor list, the identity map at `world+0x88` or the Position terrain word `+0x08`.
- Entering the new cell can start a cell cast for a record byte `+0x2c` other than 0 and 0x1a.

**Confidence.** High for the order of steps and the stores. Medium for the absence of another registry: `R0059` and the
claim routine `R0046` were not read whole. Medium that 0x1a is the map's relocation operation 26 (`MOVE-149`).

**Unknown.** Damage to the dynamic plane could remove this veto.

**Amends.** None. **Extends.** `MOVE-149`, `MOVE-156`.

**Amended.** EXP-0807. High with intact plane bits. Before release, R0048 rejects any target cell sharing a mask bit. For domains 1, 2 and 3, R0471 sets masks 0x41, 0x44 and 0x82. At R0453 the occupied ground slot sets dynamic bit 0x40 and air sets 0x80. Even one shared cell blocks a size-two shift.

### UNIT-375

Listings `evidence/nav/r1-rom1/q10-decay.txt`, `q10-teardown.txt`, `evidence/nav/r2-rom1/q10-teardown2.txt`, `q10-death.txt`,
`q10-resume.txt`, `q10-clientstage.txt`, `evidence/nav/r3-rom1/q10-decaypass.txt`; census `evidence/saves/dead.tsv`.

- `R0867` reads the health word first and returns when it is below -10000 (`L22900..L22901`). No stage, id or message
  changes. The pass `R0860` calls it over the dead list each 16 sub-ticks, so such a record stays as it is.
- The stage 5 arm stores stage 5, health -10001 and id 0 together. So the routine itself makes no record below stage 5 with -10001.
- The death arm `R0864` passes to teardown `R0208` when health is -10 or less, whatever its size. A blow that takes
  health under -10000 before the teardown, or a loaded file, would give the record. No such blow was found or excluded.
  Something does lower health after the terminal store: 20 of the 25 stage-5 records stand below -10001 (`SAV-DEADLOAD-129`).
- Client. The resume `L03114` sends every dead-list actor with a stage below 5 (`L03790`). The client chooses by the stage
  byte `+0x15a`, not by health: stage 1 the fall, 2 to 4 the bone frames, 5 the removal (`ANIM-163`). The record would
  therefore stay drawn for the whole mission at its stage's last frame.
- Saves: 98 dead records in the 30 files of the 31 labelled original that the dead-list reader walks. Stage 3 holds 5, stage 4 holds 68, both at health above -600. Stage 5
  holds 25, all at -10001 or below with id 0. These are repeated observations; the 25 stage-5 records are six authored units
  (`SAV-DEADLOAD-127`).

**Confidence.** High for the early return, the joint store and the census. Medium for the drawing: it joins the send test and
the stage dispatch by reading. Unknown whether play can produce the record.

**Unknown.** Run: load, in the original, a save with one dead record set to stage 3 and health -10001, watch the corpse for
some minutes of play and save again; read its stage and health.

**Amends.** None. **Extends.** `SAV-DEADLOAD-127`, `ANIM-163`.

### UNIT-376

Listings `evidence/nav/r1-rom1/q11-ctor-*.txt`, `q11-ser.txt`, `q11-tick.txt`, `q11-vt.txt`, `evidence/nav/r2-rom1/q11-*.txt`,
`evidence/nav/r3-rom1/q11-*.txt`; censuses `q11-disp46.txt`, `q11-disp60.txt`; `evidence/saves/buildings.tsv`.

- Fill `R0486` from the Buildings row: `+0x0e` row index, `+0x3c` row pointer, `+0x60` and `+0x61` width and height (columns 0 and 1,
  or the constructor's arguments), `+0x48` column 2 (`scanRange`, `TERR-FOG-276`), `+0x44` and `+0x42` maximum and current HP (column 3), `+0x64` and `+0x68` the
  two cell masks (columns 4 and 5; 0 and all ones when the size comes from the arguments). `+0x40` is the type.
- `+0x64` has a reader: `R0453` tests the cell's bit and sets or clears the block bits of that cell.
- `+0x46`: the serializer reads it (`L22902`) and loads it. No Building constructor or fill stores it. In the 601 Building
  records of the labelled original files it is 0 in 539 and nonzero in 62; the records repeat the same buildings over
  successive saves. The values include words that read as text. That fits memory left by an
  earlier owner of the block.
- `+0x48`: stored by the name constructor (0) and by the fill; the serializer is the only reader found.
- Class slots (Building `R0492`, Outpost `L17267`, Tavern `L10143`, Shop `R0491`): `+0x00` name, `+0x04` delete, `+0x08`
  Serialize, `+0x14` tick, `+0x1c` size 1, `+0x20` domain 0, `+0x24` rebinds the Position terrain word through the LOAD identity map,
  `+0x28`, `+0x2c`, `+0x30` return 0, `+0x34` returns 1 and makes the state sender use message 0x82, `+0x38` returns 0, `+0x0c`,
  `+0x10` and `+0x18` do nothing.
- Subclass differences. Tavern Serialize `L08391` adds dword `+0x9c`. Shop `R1726` adds dword `+0x70`, and its tick `R1724`
  runs `R1725` on `[+0x6c]`. Outpost `L08390` adds `+0x84`, `+0x88`, `+0x80`, `+0x8c` (`SAV-1410`), has its own tick `L12568`, and its slot
  `+0x38` returns 1. All 601 saved records are of the base class.
- Base tick `R0538`: types 15 and 16 regain 1 HP each 60 full ticks (`UNIT-STRUCTZERO-080`).

**Confidence.** High for the fill, the slots, the Serialize additions and the counts. Medium that `+0x46` has no writer and
`+0x48` no other reader: computed addresses and bulk copies are outside the census, and displacement matches in other
classes were set aside by their routine.

**Unknown.** Whether the server uses `+0x48` at all: the client takes the range from the row (`TERR-FOG-276`).

**Amends.** None. **Extends.** `SAV-1385`, `SAV-1410`, `UNIT-STRUCTZERO-080`.

## Empty structure rectangles, and a body from the Units constructor (EXP-0746)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-523 | Usable indestructible classes 39 and 40 (King's Grave) store the rectangle 0,0,0,0 and enter the hover list with it; by the documented `IntersectRect` rule the pointer never hits them. The other seven usable classes have a non-empty one. | High / Medium | ● active (amended) | [EXP-0746](../experiments/EXP-0746-rom1-client-8/) |
| UNIT-524 | A body from the Units constructor (raised Ghost, `#summon`) draws from the class sprite table: creation leaves drawable `+0x18c` bit 0 clear. A Ghost stands there at once as class 69; the raise arm itself sends no appear effect. | High / Medium | ● active | [EXP-0746](../experiments/EXP-0746-rom1-client-8/) |

### UNIT-523

Listings `evidence/nav/r3-rom1/q8-*.txt`; values from `tools/regvalues` on `structures.reg` of both installs, which are equal.

| Classes | X1,Y1,X2,Y2 | Usable | Indestructible |
|---|---|---|---|
| 15 | 0,0,48,48 | yes | yes |
| 16 | 0,0,96,96 | yes | yes |
| 28, 29 | 0,0,32,64 | yes | no |
| 34, 35 | 0,56,96,160 | yes | yes |
| 39, 40 | 0,0,0,0 | yes | yes |
| 66 | 18,34,112,144 | yes | yes |

- The loader copies the four keys to class `+0x20..+0x2c` and uses -1 for a missing key (`L24003..L24004`). No class
  above lacks a key, so the zeros are stored values.
- The painter offsets the class rectangle by the structure's position and appends it to the hover list (`L17453`,
  `L17454`) without testing its size. No routine derives a rectangle from the art or the footprint instead.
- The hover routine normalises each listed rectangle and calls `IntersectRect` with a 2 by 2 pointer box
  (`L24005..L24006`). A failed intersection skips the entry before the `Usable` test. An empty rectangle never
  intersects, so 39 and 40 never become the hovered structure.
- No usable class with a nonzero hit-point maximum has an empty rectangle: 15 and 16 have 3 points, 28 and 29 have 1, and the
  maximum of 39 and 40 is 0 (`UNIT-155`, which covers the nine usable classes only). Class 56, Mage's tower, has an empty rectangle and neither flag.
- Indestructible classes that are not usable also hold 0,0,0,0: 33, 37, 38, 41, 42 and 52 to 55.

**Confidence.** High for the values, the copy and the missing size test. Medium for the outcome in play: it uses the
documented result of `IntersectRect` for an empty rectangle.

**Unknown.** Run: EN original, a map with a King's Grave; hold the pointer on it and read the hovered id at view `+0x990`.

**Amends.** `UNIT-STRUCTHIT-138` (classes 39 and 40). **Extends.** `UNIT-153`.

**Amended.** `UNIT-605` answers the run line.

### UNIT-524

Listings `evidence/nav/r3-rom1/q10-*.txt`, `evidence/nav/r4-rom1/q10-*.txt`, `evidence/nav/r5-rom1/q10-class-rest.txt`.

- Drawing mode here is drawable `+0x18c` bit 0: set, the unit is composed from two hero sheets; clear, it is drawn from the
  table `[L07265]` by class (`UNIT-SPRITE-042`).
- The Units constructor `R0501` matches the row name (`R0184`) and streams the row, class id included, to actor `+0xe`
  (`L16834`). It has no argument for a mode. No Units row has a class id in 32..63 (`UNIT-140`).
- The client builds the drawable with `+0x18c` = 0 (`L11020`), stores the class from the message (`L24007`) and calls
  `R0590`. Only an id in 32..63 sets bit 0 there. An id below 26 clears it; an id of 64 or more leaves it 0.
  The rest of the routine (`L24008..L24009`) holds no `+0x18c` store.
- Raise arm (Control Spirit): it removes the corpse, builds `Ghost` (row class id 69), places it on the corpse's cell and
  sends it with mask `0xbf7fff7f` (`L24010`). The mask lacks bits `0x80`, `0x800000` and `0x40000000`, so the
  two follow-up messages (`R0669`, `R0670`) and the byte of actor `+0x14c` stay out. The
  arm makes no other direct call of the sender `R0059` for the new body; the callees `R0044` and `R0063` were not
  read.
- `#summon` (`L19732`, `R0066`) tries the Units rows first. Only when no row matches does it build a Humans body, with the
  mode from the word `hero`; a nonzero mode leads to the composed hero.
- First picture: stage `+0x15a` is 0, so the unit is registered in the ordinary ground plane, stands in a frame of its
  idle run, faces as the message says and gets a bar by the ordinary rule (`UNIT-248`). Class 69 always gets the half-colour boundary
  overlay (`L23927`). There is no fade, no rise from the ground and no hidden interval.

**Confidence.** High that creation leaves bit 0 clear and for the raise arm's own direct sends. Medium that no later store
sets it (`TERR-194`, `PARTY-072`). Medium for the first picture: it composes the
creation arm with the painter, and the visual of the spell itself, sent by the cast, is not read here.

**Unknown.** Run: EN original, raise a Ghost; record the drawable's `+0x18c`, `+0x15a` and `+0x74` in the first frame.

**Amends.** `UNIT-140` (the summoned unit), `HERO-253` (its Unknown on a summon). **Extends.** `UNIT-282`.

## State word and order pointer of dead actors, and the Light and Darkness attachment (EXP-0732)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-403 | In a SAVE a dying actor's Unit `+0x50` is 0 and an actor past teardown has 0x10 (Medium: `SAV-1169` leaves order setters open); Order `+0x90` holds the address of the order's word list in every stage and names no record of the file. | High / Medium | ● active | [EXP-0732](../experiments/EXP-0732-rom1-saves-2/) |
| UNIT-404 | Light and Darkness areas attach an Effect with id 12 or 17 to each actor they reach (timed mode Medium); on a plain Unit Light lowers sight `+0xa4`, on a Humanoid Darkness lowers `+0xe4` and `+0xa4`; no save or run read here shows it. | High / Medium / Unknown | ● active | [EXP-0732](../experiments/EXP-0732-rom1-saves-2/) |

### UNIT-403

Windows `evidence/nav/r2-rom1/q6-win-L04385.txt`, `q6-win-R0208.txt`; census `evidence/census/`; inputs
`evidence/inputs.tsv`.

- Dying. Every actor tick with health at or below 0 stores 0 at `+0x50` and `+0x54` (`L04557`, `L04558`), before the stage
  byte `+0x13c` is tested.
- Teardown `R0208` stores 0x10 at both (`L00609`, `L00607`). The decay routines hold no store to `+0x50`
  by `SAV-1169`; they were not read here.
- Exceptions. `SAV-1170` holds one record in each group, dying and dead list, with 0xb at `+0x50`; the producer is not recorded.
- `Order+0x90` is the pointer of the order's own word list (`SAV-1113`). Neither window stores it. SAVE writes the order's 148
  bytes raw and LOAD replaces the pointer with a new list without reading it.

| stage `+0x13c` | where | records in the 9 named files | records in all 31 files | `+0x50`, `+0x54` |
|---|---|---|---|---|
| 1 | in a Group | 4 | 4 | 0, 0 |
| 3 | dead list | 2 | 8 | 0x10, 0x10 |
| 4 | dead list | 1 | 84 | 0x10, 0x10 |
| 5 | dead list | 0 | 26 | 0x10, 0x10 |

- "Every stage" means the stages 0, 1, 3, 4 and 5 of this census; stage 2 occurs in no file.
- `Order+0x90` is nonzero in all 304 Units of the 9 files and in all 1,274 of the 31, dead ones included, and equals the
  identity key of no object record in the same file. The dead records also keep their last `ord+0x08` and `ord+0x09`.

**Confidence.** High for the stores and for the pointer. Medium that no order setter changes `+0x50` of a dying or dead
actor (`SAV-1169`). Medium for stages 4 and 5: 83 of 84 and all 26 records lie in files whose authorship rests on the class
of `SAV-796` only.

**Extends.** `SAV-1169`, `SAV-1170`, `SAV-1113`.

### UNIT-404

Windows `evidence/nav/r1-rom1/q8-win-L05462.txt`, `q8-win-R0267.txt`, `q8-win-R0612.txt`;
`evidence/nav/r2-rom1/q8-win-L14298.txt`, `q8-win-R0674.txt`, `q8-win-L23543.txt`, `q8-win-R0565.txt`.

- Build. The Light arm `L05462` and the Darkness arm `L05463` create an inner Effect with the Spell's id at `+0x0c` and
  `p/30 + 1` or `-1 - p/30` at `+0x40`; `L14298` puts it into the area object.
- Contact. The area's per-actor step `R0267` calls slot `+0x3c` of the inner Effect for every id except 2 and 0x13.
- Attach. That slot, `R0612`, asks `R0674` whether the mode byte `+0x3d` has the duration or the continuous bit. If
  so, an Effect of the same id on the actor is renewed; without one a copy of 0x48 bytes is made (`L23544`), applied
  through slot `+0x40` and appended to the actor's list `+0x20` (`L05845`). Without either bit it applies the Effect and
  attaches nothing. `MAGIC-400` gives the two Spells a timed mode. For one stationary target on a single cell it ends the
  attachment 14 ticks after the area's teardown (Medium); whether it outlives the teardown in play is Unknown there.
- Apply `R0565`. Id 12 lowers `+0xa4` by the magnitude times 256 only when the actor's slot `+0x30` returns 0, a plain
  Unit (`L17546..L17547`). Id 17 changes `+0xe4` and `+0xa4` only when it returns nonzero (`L17549..L17552`); its
  magnitude is negative, so sight falls (`MAGIC-443`). On the other class the attachment exists and changes nothing.
- SAVE. The Unit's Effect list is saved with the actor (`ITEM-SAVE-014`), so a SAVE during the attachment holds an Effect
  with id 12 or 17 and the lowered word.
- Witness. The Units and items of the 31 files hold 98 Effect records: 97 of id 0 and one of id 1; the 9 named files 42 and one.
  None has id 12 or 17.

**Confidence.** High for the attach path and the two apply arms. Medium for the timed mode of both Spells (`MAGIC-400`).
Unknown for the sight an actor shows in play.

**Unknown.** The Sight witness. Run: original, mission 10, cast Light at power 30 on a plain creature's cell; log
`actor+0xa4`, `+0xa5` and the list `+0x20` before the first pulse, after it, and 15 ticks after the area ends; save once during
the attachment. Darkness on the hero is the second case, `+0xe4` included.

**Extends.** `MAGIC-443`, `MAGIC-400`, `MAGIC-ATTACH-016`.

## First cell boundary, fountain clock, a shot at a removed target, a loaded Building (EXP-0750)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-557 | At each cell centre ROM1's step empties the dynamic route; none of 12 callees read stores into a route list. In the bodies read only a cell record of type 0x1a ends the walk: unit moved, `ord+0x08` = 0, state 0xc (calls below: Medium). | High / Medium | ● active | [EXP-0750](../experiments/EXP-0750-rom1-saves-8/EXP-0750.md) |
| UNIT-558 | A ROM1 fountain regains one charge when the server's full-tick counter is a multiple of 60: the phase-12 walker tests it once per full tick, so once per 960 sub-ticks. The counter is saved, so the phase survives a LOAD. | High | ● active | [EXP-0750](../experiments/EXP-0750-rom1-saves-8/EXP-0750.md) |
| UNIT-559 | A ROM1 projectile whose target id is gone keeps its last aim and runs out its step count, with no fault; 13 effect pictures stay at their place instead. The server strike does nothing to a target with no owner (not run: Medium). | High / Medium | ● active | [EXP-0750](../experiments/EXP-0750-rom1-saves-8/EXP-0750.md) |
| UNIT-560 | ROM1 LOAD appends each Building without a placement or post-load call; session entry sends it whole; the phase-12 walkers serve it. Its destructor frees the id, takes the footprint off the map if there is one (more services: Medium). | High / Medium | ● active | [EXP-0750](../experiments/EXP-0750-rom1-saves-8/EXP-0750.md) |

### UNIT-557

Windows `evidence/nav/r3-rom1/q4-step.txt`, `q4-start.txt`, `q4-free.txt`, `q4-claim.txt`, `q4-speed.txt`, `q4-turn.txt`, `q4-rel.txt`, `q4-occ.txt`, `q4-val.txt`, `q4-clear.txt`, `q4-slot.txt`,
`evidence/nav/r4-rom1/q4-dir.txt`, `q4-diff.txt`, `q4-reset.txt`, `evidence/nav/r7-rom1/q4-log1.txt`, `q4-log2.txt`.

- The step `R0039`. At the cell centre it clears the stride words `+0xa8`, `+0xaa`, `+0xac`, releases the claim, clears `+0x80` and `+0xa6`, and empties the dynamic
  route list `actor+0x17c..+0x18c` (`L14744..L00157`). A restored dynamic route therefore lives to the first centre at most. The static route at `actor+0x15c` is not touched.
- The callees and what they store: claim release `R0046` and claim `R0257` (plane bits, `+0xa6`); stride plan `R1088` (`+0xa8`, `+0xaa`, `+0xae`, `+0xb0`, `+0xb1`); turn
  `R0249` and `R0056` (`+0x00`, `+0x01`, `+0x9d`, `+0xa0`, `+0xa4`); direction `R1356`, stride value `R1345` and footprint test `R1287` (nothing); cell release `R0057` (record slot); cell
  occupy `R0050` (`+0x72`, `+0x82..+0x85`) with its per-cell body `R0458`.
- `R0458` has a side effect outside the route: for a unit of domain 1 or 2, when the entered cell's record has a nonzero byte `+0x2c` other than 0x1a, it starts that spell on the unit or on its cell
  (`R1137`, `R1138`). The arm for domain 3 (`L07119..L24011`) has no such test. A spell started this way can move the unit and reset its order itself (`MOVE-197`).
- When the footprint test fails on an unclaimed cell, `R0050` calls `R1361` and `R0459`; both only return.
- Relocation. At a centre on a record of type 0x1a with a free target, the step releases the cells, writes the target cell into the position, occupies it, calls `R0044` and sends the
  actor. `R0044` stops the member, sets its state `actor+0x50` to 0xc, its post to the new cell and `ord+0x08` to 0 (`L24012..L00118`). The old walk does not go on.
- Without that record nothing here changes the order's goal: the next pass plans from the static route or the goal again.

**Confidence.** High for the named stores. Medium for "none": calls inside `R0057` and `R0458` (the plane recompute, the spell starts) and the state sender were not followed here.

**Unknown.** The first planned cell after a LOAD in mid-route. Run: map 10, SAVE while a unit walks a long route, LOAD, log `actor+0x15c..+0x18c`, `ord+0x08`, `ord+0x0a` and the cell
per sub-tick until the second centre; compare with the session that was not reloaded.

**Extends.** `UNIT-374`, `UNIT-452`, `MOVE-128`, `MOVE-129`, `MOVE-197`.

### UNIT-558

Windows `evidence/nav/r1-rom1/q5-tick.txt`, `q5-drive.txt`, `q5-stepper.txt`, `evidence/nav/r8-rom1/c-walk.txt`, `c-elem.txt`, `c-tabb.txt`, `c-tabt.txt`.

- The body `R0538` divides the dword at `[L00285]+0x00` by 60 (`L24013..L24014`). A remainder ends it. Else, for selector byte `+0x40` = 15 or 16 and `0 <= +0x42 < +0x44`, it adds 1 to
  `+0x42` and sends the object with a null recipient, that is to every participant. `+0x42` and `+0x44` are the words that hold current and maximum hit points on other Buildings
  (`UNIT-376`); on a fountain they serve as charges.
- `+0x00` is the full-tick counter: `L04049` adds 1 to it when the sub-tick counter `+0x04` reaches 15 mod 16.
- Caller. `R0147` runs the structure walker at old counter 12 mod 16 (`L04422..L18978`), so each Building is tested once per full tick. The second stepping route has the same
  call (`L18980`). `L18977` runs `L18971`, which calls slot `+0x14` of each element (`L18979`); for Building and Tavern that slot is `R0538` (`L24015`, `L24016`), and the
  Outpost body calls it first (`UNIT-341`, `SAV-1457`, `UNIT-STRUCTZERO-080`).
- So the period is 60 full ticks, 960 sub-ticks, and one clock serves all fountains: they recharge in the same sub-tick, whatever the time of the last use. At counter 0 the first
  pass recharges as well.
- Elapsed time follows the game speed, since no wall clock is read.
- LOAD. The document reader restores both counters (`L14087`, `L14088`), and the charge word is in the Building's record. No field of the Building holds a time.

**Confidence.** High: the test, the increment and the caller were read, and a sub-tick, Building or wall clock is excluded by the operand.

**Unknown.** None.

**Amends.** `UNIT-STRUCTUSE-091`, `UNIT-STRUCTZERO-080`.

**Extends.** `UNIT-341`, `UNIT-376`, `SAV-1457`, `SAV-1409`.

### UNIT-559

Windows `evidence/nav/r1-rom1/q6-driver.txt`, `q6-driver-2.txt`, `q6-damage.txt`, `q6-attack.txt`, `evidence/nav/r2-rom1/q6-drvend.txt`, `q6-table.txt`, `evidence/nav/r3-rom1/q6-bytes.txt`, `q6-walk.txt`, `q6-detach.txt`,
`evidence/nav/r4-rom1/q6-stage.txt`.

- Lookup. The driver `R0558` looks the target id `+0x86` up in the unit table on each call. On a hit it copies the target's place to the aim `+0x88`, `+0x8c`, `+0x90`. On a miss the target is null and
  the aim keeps its last value (`L02823..L02829`). The id is not cleared.
- Default arm `L05578` (all pictures without an arm of their own, 0 to 12 among them): it adds (aim - place) / steps left, so the shot reaches the last aim.
- Own arms, by picture - 13 through `L02879`: the arm `L05684` (pictures 20, 30) and the arm `L05687` (18, 24, 28, 40, 44, 48, 52, 54, 56, 62, 64) copy the aim and mark the
  target. Both skip this without a target and go to the common end, so the picture stays where it was. The arms of pictures 13, 34, 36, 51 and 60 do not use the target.
- The common end takes 1 from the step count `+0xa0` (`L05583`); at 0 the driver returns 0. A lost target does not end the shot early.
- Server. The strike `R0246` returns without damage for a null target, a target whose owner `+0x14` is 0, an attacker without owner or health, or a target out of reach
  (`L16249..L17869`). A dead target that still has its owner loses health again (`SAV-1132`).
- Death does not clear the owner: the walk's detach `R2059` removes the actor from its Group and the Player's list, and the decay `R0867` changes health, stage and id only. So a strike
  on a corpse in reach passes the first tests until the attacker changes its target.

**Confidence.** High for the arms and the tests. Medium for the picture on screen and for the corpse case: composed from bodies, not run.

**Unknown.** None for the driver. Run for the corpse case: two archers on one weak enemy, log the victim's health and `+0x14` at each strike after its death.

**Extends.** `ANIM-155`, `ANIM-156`, `ANIM-164` (a reused id gives a new aim), `SAV-1132`, `SAV-1141`, `AI-409`, `AI-FACE-066`, `AI-1114`.

### UNIT-560

Windows `evidence/nav/r1-rom1/q9-state.txt`, `q9-state-2.txt`, `q9-state-3.txt`, `q9-dtor.txt`, `q9-freefoot.txt`, `q9-entry.txt`, `evidence/nav/r2-rom1/q9-list.txt`, `q9-body.txt`, `q9-token.txt`, `q9-pos.txt`, `q9-cellptr.txt`,
`q9-tear1.txt`, `q9-tear2.txt`, `evidence/nav/r3-rom1/q9-down.txt`, `q9-world.txt`, `evidence/nav/r8-rom1/c-clear.txt`.

- LOAD. The list reader `R1591` reads a count, then an object with `L19113`, and appends it with `L18982`. The Building's own reader marks its id as used, registers its saved address and
  finds its class row (`R2304`). It places no footprint; the cells come from the saved cell records.
- After the lists the document reader calls post-load steps for the live actors, the dead list, the cell records (`R1597`, which turns saved addresses into pointers), the AI manager and the effect list
  (`L16368..L08759`). It has no call for the Building list, so the slot `+0x24` of a Building is not run there.
- Session entry `L03114` sends every Building to the entering Player through `R0562` (`L24017..L24018`), without a test of its mask.
- After that the regular work: the structure walker once per full tick (`UNIT-558`), and the lookups by cell record when an actor uses it.
- Destructor `R1833`: (1) an id that is not 0 goes back with `R0868`; (2) if the map object `[L04624]` exists, `R1358` takes the Building out of the record of each
  footprint cell, recomputes the cell, and deletes a record left empty; (3) the base destructor `R1130`.
- Shutdown `R1540` deletes the map object and zeroes `[L04624]` (`L24019`) before it empties the lists with `L17266` (`L24020`). There step 2 is skipped.
- `L17266` empties sacks, dead actors, effects, then Buildings.

**Confidence.** High for the reader, the calls of the suffix, the entry send and the destructor. Medium that nothing else serves a loaded Building: calls through its virtual slots were followed only from the
walkers named. The clear routine `R0826` also stores 0 in `[L04624]` (`L17321`); the teardown call `L09061` comes before it, so the footprint step can run there.

**Unknown.** None for this question.

**Extends.** `SAV-1439`, `SAV-1118`, `SAV-1387`, `SAV-1832`, `SAV-1836`, `UNIT-341`.

## Producers of the action stamp +0x138 (EXP-0747)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-535 | Seven stores write actor `+0x138`: constructor (0), LOAD (saved dword), turn/step/near swing, far swing and three cast senders. Turn, step and swing add a duration to the sub-tick clock; a cast stores the clock alone. | High / Medium | ● active | [EXP-0747](../experiments/EXP-0747-rom1-saves-7/EXP-0747.md) |

### UNIT-535

Windows `evidence/nav/r2-rom1/q12-a.txt` to `q12-f.txt`, `q12-callers.txt`, `r3-rom1/q12-turn.txt`, `q12-swing.txt`, `r5-rom1/q12-load.txt`,
`q12-reader.txt`, `q12-reach.txt`, `r6-rom1/q12-read4.txt`, `q12-start.txt`; census `r1-rom1/q12-disp.txt` (144 rows of
displacement `0x138`; 8 lie at or above `L13163`, and 6 of those are stores) and
`r5-rom1/q12-imm.txt` (immediate `0x138`; `L23535` is the one that forms an actor address).

| Store | Routine | Value | Reached from |
|---|---|---|---|
| `L16781` | actor constructor `R0185` | 0 | creation |
| `L02470` | `R0622` | clock + its duration argument | turn `L03037`, step `L03038`, swing at reach 1 or less `L03036` |
| `L02469` | `R1064` | clock + `+0x134` + `+0x135` | swing at reach above 1 `L24021` |
| `L23533` | `R0617` | clock | unit-target cast `L03024` |
| `L16038` | `R0618` | clock | cell-target cast `L03025` |
| `L23534` | `R0619` | clock | list cast `L03026` |
| `L23535`, address passed to the four-byte reader `R0686` | `R0210`, LOAD arm | saved dword | LOAD |

- The clock is `[[L00285]+4]`, the sub-tick.
- Reach. `R0549` compares the reach byte `+0x12c` with 1 (`jle`, `L24022`). Both arms store clock + `+0x134` + `+0x135`. The attack action calls it through
  `R0245` (`L05237`), at the start of the swing (`UNIT-430`), not at the release of the shot.
- In the three cast senders the load of the clock and the store are adjacent instructions, with no addition between them. The store runs only when the caster's `vt+0x2c` is true.
- Besides the SAVE read `L24023`, the one read in the server range is `R0547`, which returns clock minus stamp. So after a cast the stamp is a
  start time, not a deadline. A cast also replaces an older stamp that lay in the future.

**Confidence.** High for the bodies. Medium that there is no other store: a store through a computed address is outside the census.

**Unknown.** The stores below `L13163` are taken as fields of client classes by their owners' addresses, not by reading them.

**Amends.** `SAV-1355`: LOAD writes the saved dword (`L23535`), so the value crosses unchanged because it is restored, not because nothing
writes it. `UNIT-430`: the cast stores `L23533` and `L16038` hold the clock alone. **Extends.** `AI-561`, `MAGIC-TELEPORT-371`.

## Off-map actors in regeneration and saves; the equip word of owned map items (EXP-0730)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-391 | ROM1 regeneration `R0654` is called by the pass `R0860` over the on-map list; no other caller was found (Medium). An off-map actor is saved with `+0x4c` bit 0x8; LOAD leaves it off that list, so it does not regenerate until placed. | High / Medium | ● active | [EXP-0730](../experiments/EXP-0730-rom1-client-2/EXP-0730.md) |
| UNIT-392 | A nonzero word of an owned type-8 element makes the ROM1 map loader equip the item, not pack it; 5 of 25 owned elements hold it. Runtime outcome Unknown: saves of unrecorded writers show it packed on map 110 and worn on map 111. | High / Medium / Unknown | ● active (amended) | [EXP-0730](../experiments/EXP-0730-rom1-client-2/EXP-0730.md) |

### UNIT-391

Windows `evidence/nav/r1-rom1/q4-*.txt`, `evidence/nav/r3-rom1/q4-*.txt`; censuses `q4-callers-*.txt`.

- Callers. `R0654` has no direct call. Its address stands in three tables, slot `+0x14` of the Unit, Human and
  Humanoid classes. The pass `R0860` calls that slot (`L04403`) for each entry of the list of `[L00240]`. The pass
  has two direct callers, `L12768` and `L04423` (`UNIT-REGEN-130`).
- Removal. `R0121` sets bit 0x8 of `+0x4c` and unlinks the actor from that list only. `R0122` and `R0123` put it
  back.
- SAVE. The Unit serializer `R0210` writes the byte `+0x4c` (`L12542`). It is reached through the Player's groups
  (`MOVE-TICK-017`), so an off-map actor is written.
- LOAD. The serializer reads the byte back to `+0x4c` (`L12544..L23545`). `R0414` then tests bit 0x8
  (`L23546..L01793`) and, when it is set, skips `R0032`, the append to the on-map list. The actor returns in its
  group, off the map, and the pass does not visit it.

**Confidence.** High for the callers, the bit, its save and load, and the skipped append. Medium that no other route
regenerates: a virtual call of slot `+0x14` through another base type is outside the census.

**Unknown.** The observed health of such an actor. Run: a mission in which a script takes a wounded unit off the map;
SAVE, LOAD, wait 1,000 ticks and let the script return it; read `+0x94` before and after.

**Extends.** `UNIT-REGEN-130`, `HERO-REGEN-021`, `MOVE-TICK-017` (which states that LOAD skips these actors).

### UNIT-392

Windows `evidence/nav/r2-rom1/q8-*.txt`; `evidence/data/owned-elements.tsv` (`tools/almsack` on both roots),
`unit46-saves.txt`, `unit91-saves.txt`, `save-missions.txt`, `lineage-marker.tsv`.

- The word. The loader reads an element as item code (4 bytes), a word (2) and a type-9 link (4), and appends the word to
  `record+0x28` (`L23547..L23548`). It is a separate field from the link of `ALM-EFFLINK-072`.
- The use. For a record with an owner `R0461` tests the word of the same element (`L02223..L23549`). Zero appends
  the item to the pack `actor+0x7c`. Any other value calls the actor's slot `+0x3c` with the item (`L04684`). The value
  itself is not used.
- The slot. For a Human (`R0975`) and for a Unit (`R0976`) it calls the item's slot `+0x38` with the actor and packs
  whatever comes back. Weapon `R0850` puts itself in the hand and returns the old weapon. Armor `R0848` puts
  itself on and returns the old piece of that slot. It returns itself, unworn, when its slot byte `+0x50` is 0
    (`L08833..L08836`) or the class cannot wear armour. Class-14 item
  `R0935` applies its effects to an actor with health above 0, deletes itself and returns nothing.
- Shipped values. 38 EN and 34 RU maps hold 25 owned elements each, 5 of them with a nonzero word, always 1. Ownerless
  elements hold 0. Map 110, unit 46: Chain Helm 0x5648, Pike 0x212f, Cuirass 0x2832. Map 111, unit 91: Two Handed Axe
  0x7173 and Potion Big Healing 0x0e08. Names are those of `ALM-EFFPOP-073`'s corpus.
- So by the code unit 46 starts with the pike in hand and its template bow in the pack (Medium: the template is worn in the
  constructor, `ITEM-HUMEQ-030`, before the loader reaches the elements), and unit 91 drinks its potion while the map loads
  and does not carry it.
- Saves. 180 stored saves were read; 5 are in map 110 and 1 in map 111. In the 5, unit 46 wears its template
  set, bow included, and carries the three flagged items in the pack, in file order. That is the outcome of the other branch.
  All 14 Building records of each of the 5 hold nonzero raw bytes, which `SAV-1386` finds only in files not recorded as
  original-written. The writer of the 5 is not recorded, so they are not evidence of an original start. `SAV-1254` reads its
  Teleport timing from the same five files.
- In the map-111 save (`ca6f2980...`, full tick 105) unit 91 has the flagged axe in hand, another weapon (0x2133) in the pack
  and no potion, and all 44 Building records have zero raw bytes. That is the outcome of the equip branch. Its writer is not
  recorded either.

**Confidence.** High for the word, the branch and the shipped values. Medium for the potion: that unit 91's health is above
0 when the loader reaches it is composed from the spawn order. Medium that the template is worn before the elements are
reached, so that the bow is what the pike displaces. The runtime outcome is Unknown: the saves point both ways and none has a
recorded writer.

**Unknown.** What an original start shows. Run: the original from a clean install, a campaign at mission 110 and one at
mission 111, SAVE on the first tick; read unit 46's `+0x74`, worn array `+0x198` and pack `+0x7c`, and unit 91's weapon and
pack. Pike worn and no potion confirm this claim; the template bow worn and the items in the pack refute it.

**Amends.** `ITEM-OWNED-028` (what the nonzero word does), `ALM-OWNGOLD-343` (its clause that unit 91 receives both items).

**Amended.** By `ITEM-364`: the Human slot `R0975` calls the actor's own slot `+0x38` (`R0933`), which calls the item's. What is worn or packed does not change.

## Formation read with a bad owner, and the picture of a dead hero after LOAD (EXP-0743)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-499 | Two ROM1 group move setters read byte `+1f` of the record at `[Group+44]+30` with no null test: a null owner faults at address 0x30 after members were stopped. A trigger naming a `+08` two Players share changes the last in list order only. | High / Medium | ✔ promoted (amended) | [EXP-0743](../experiments/EXP-0743-rom1-saves-6/EXP-0743.md) |
| UNIT-500 | A hero loaded dead in stage 2 to 4 is drawn from the `Dying` row of its drawn class, at bone frame stage - 2 when that row has bone phases. The class comes from its weapon, shield and armour, not from the save (Medium: message order). | High / Medium | ✔ promoted (amended) | [EXP-0743](../experiments/EXP-0743-rom1-saves-6/EXP-0743.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |

### UNIT-499

Windows `evidence/nav/r1-rom1/q2-setter4.txt`, `q2-setter5.txt`, `q2-index.txt`, `q2-instants.txt`, `q2-resolve.txt`, `q2-setmode.txt`, `evidence/nav/r2-rom1/q2-insert.txt`,
`q2-lookup.txt`.

- Null owner. `R0108` first walks the members: `R0007` stops each one and two order fields are cleared. It then stores 0 at `+0x20` of the Group's
  AI block (`L00511`) and loads `[Group+0x44]` and `[owner+0x30]` (`L00166`, `L24024`). With an owner of 0 the second load reads address 0x30.
  `R0157` does the same (`L00168..L00169`). There is no skip and no default.
- Two triggers with the same parameter each hold their own resolved pointer; both write the same Player.
- Two Players with the same `+0x08`. The index rebuild stores Players in list order under that key and an equal key overwrites
  (`SAV-1821`). Instant 7 (`L00554`) hands the resolved Player to `R0080`, which writes byte `+0x1f` of the record at that Player's `+0x30`. The earlier
  Player's record keeps its value, and a Group reads the byte through its own owner pointer, not through the key.

**Confidence.** High for the reads, the missing test and the overwrite. Medium that a null owner ends the program: an exception handler above this frame was not looked for,
and whether any document the original writes holds such a Group was not counted.

**Unknown.** A document with a null owner in the original. Run: LOAD one with `Group+44` naming no saved Player, give the Group a scripted move, and
record the fault address.

**Amended.** `SAV-2233` counted: no save read, of the original or of another program, holds a null owner.

**Amends.** `AI-FORMTRIGGER-316`, `AI-FORMOWNER-314`.

**Extends.** `AI-366`, `AI-FORM-037`.

### UNIT-500

Windows `evidence/nav/r1-rom1/q8-draw.txt`, `q8-draw-2.txt`, `q8-body.txt`, `q8-body-2.txt`, `q8-pick.txt`, `q8-pick-2.txt`, `q8-fill.txt`, `evidence/nav/r3-rom1/q8-arm.txt`,
`evidence/nav/r10-rom1/q8-ctor.txt`.

- Row. The draw `R0553` and the body draw `R0552` index the class table with drawable `+0x20`. In draw state `+0x74` = 0 (`L10315`), stage 1 (`L24025`) and stages
  above 1 (`L24026`) go to the row that the class names at `+0x94`, `Dying`.
- Frame. Above stage 1 the arm needs bone phases at row `+0x24` (`L02547`). It takes the frame after the standing, moving and dying
  frames, at direction times bone phases plus stage - 2 (`L24027..L24028`). With 0 bone phases it falls to the standing frame of the drawn class.
- Hero sheets. For a drawable with `+0x18c` bit 0 the same frame index is then used on its own sheets `+0x194` and `+0x198` when they hold that many
  frames (`L04327`, `L07262`).
- Class. The create arm stores the wire type at `+0x20` (`L02143`), then `R0590` replaces it by 1 for the hero range and `R0551` derives the class
  from slot 0 (`+0x15c`), slot 1 (`+0x160`) and the armour `+0x178`. With action 6 it takes the unarmed or staff name instead (`L04231`); a
  hero loaded in stage 2 to 4 has action 0 (`HERO-191`; `+0x84`; the draw state `+0x74` is another field, and the constructor sets both to 0,
  `L24029`, `L02485`), so the worn items decide.
- The document holds the type word of the actor and its worn items. It holds no drawn class.

**Confidence.** High for the draw arms, the frame index and the derive. Medium for the message order after LOAD, taken from `HERO-191`, and for the picture, which was not
run. Medium that `+0x74` is still 0 at the draw after LOAD.

**Extends.** `HERO-191`, `HERO-APPEAR-041`.

**Amended.** `UNIT-604` gives the fields for a hired man; the hero's case stays open, because the one hero's death tried
ended the mission (Medium).

**Amended.** `UNIT-794`: the armour picks the folder of the sheet, not the class; the death empties all slots, so a loaded fighter is class 1 and a loaded mage class 23, whose sheet is shorter than the bone frames.
EXP-0810. Closed by `UNIT-794`. The two guards were read again: `L25045` and `L25046` draw nothing when the frame is not below the count of the own sheet, 144 for the mage against bone frames 192 to 215.

## Reacquire filter order and the selected flag (EXP-0735)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-439 | In the reacquire pick `R0004` the relation, invisibility and dead-body tests run after the whole nearest pass, so a nearer invisible, non-hostile or dead candidate still keeps out farther valid ones met after it. | High | ● active | [EXP-0735](../experiments/EXP-0735-rom1-client-4/) |
| UNIT-440 | Drawable `+0x7c` is the selected flag, the voice chooser's first per-object test; the primary is the first flagged object in the walk of map `view+0x9b8`, with no hero preference. Phase 2 is the campaign, 1 a created network game (Medium). | High / Medium | ● active (amended) | [EXP-0735](../experiments/EXP-0735-rom1-client-4/) |

### UNIT-439

Listings `evidence/nav/r1-rom1/q4-*.txt`.

- Per candidate, in order: distance; skip above the reach byte `+0x12c` (`L00616`); skip above the running nearest
  (`L00800`, start value 0xff); skip itself (`L00799`); append (`L23550`); running nearest = distance
  (`L00802`). An equal distance is kept.
- After the loop `R0021` (`L00803`) drops a candidate whose relation bit is 0, and one with flag `0x8000` of
  `+0x144` unless some member of the pursuer's group has a sight byte `[+0x158]+0x71` at or above its distance
  (`L00220..L18054`).
- Then a candidate with health `+0x94` below 1 moves to a second list (`L00804`), which is used only when the first is empty (`L00807..L23551`).
- Consequence. A candidate that any later test rejects has already lowered the bound. If the nearest body is invisible,
  every farther enemy met after it is absent, and the pick can end empty with a valid enemy in reach. Candidates met
  before it stay.

**Confidence.** High: both bodies read; the bound has one store and it precedes the filter call.

**Amends.** `AI-360` (its Unknown on invisibility paths). **Extends.** `AI-327`.

### UNIT-440

Listings `evidence/nav/r2-rom1/q6-*.txt`, `r5-rom1/q6-*.txt`.

- Setter, class slot `+0x14`. The unit form `L13346` stores its argument in `+0x7c` and 1 in the redraw word `+0x10c`;
  it stands in the class tables at `L23338` and `L23339`. Clearing the flag of the primary while an item is held also
  returns the item. The base form `R1306`, which stores the two words only, stands in seven tables, among them the
  structures' (`L23552`).
- What makes it "selected". The selection routine `R0212` calls the slot with 0 on the objects of the map
  (`L23553`), and with 1 on the objects it takes: the player's own non-structures (`L23554`) or the hit object
  (`L23555`, `L23556`). With Shift it passes the negated flag of the player's own object (`L23557`), a toggle.
- The summary counts exactly the flagged objects in `view+0x140` and takes its primary from them
  (`L11192..L07750`); the order builders send only flagged objects (`AI-SELECT-065`).
- `R1505` (units) and `R1504` (structures) clear it when the object becomes hidden (`+0x78` nonzero).
- The voice chooser `R2089` skips an object with the flag 0 (`L12862`), so a voice needs a selected object, not a
  voice object.
- The selection summary walks the object map from its first bucket (`L20596..L23558`) and takes the first flagged
  object as primary (`L20592..L07750`). No class, owner or hero test stands before that store.
- Phase `campaign+0x6bc`: 2 campaign start and load; 1 stored at `L09321`, called for result `0x44e` of the connection
  page; 0 for `0x44f`; 3 the server. The button that returns `0x44e` has text `dialogs.txt` 86 "Create", `0x44f` text 87
  "Join" (`L17957..L17958`). So phase 1 runs the map chosen for a created network game.

**Confidence.** High for the meaning: the selection routine clears, sets and toggles the flag, and the count, the primary
and the orders follow it; a visibility or activity flag fits none of these. High for the chooser's test and the primary.
Medium for the two phases as the
player names them: the link from the connection page to this button builder follows `MENU-170`.

**Unknown.** Whether every map can run in phase 1. Run: EN original, Multiplayer, Create, any map; read
`campaign+0x6bc` in the mission.

**Amends.** `VIDEO-068`, `AI-SELECT-065` (their inferred meaning of `+0x7c`), `MENU-170` (the two captions).

**Amended.** `UNIT-603` observes the return of a held item.

**Amended.** `UNIT-1010`: with two or more units selected the panel, the pack strip and the voice do not use the primary. `UNIT-1011` gives the order of the walk of a party.

## Structure use: admission, object used and successor state (EXP-0749)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-547 | First game structure use: order 0x24 tests no class. The use arm ignores the ordered Building: it takes the first within 2 of the cell up-left of the actor (fountains: of the actor), then the order leaves command state 0xc. | High / Medium | ● active (branch candidate) | [EXP-0749](../experiments/EXP-0749-both-ai-1/EXP-0749.md) |

### UNIT-547

RU `rom.exe`.

1. **Admission.** The arm for order 0x24 (`R2303`) looks up the message word `+0xe` in the session's Building list with `R2077`. A miss logs a line and ends. A hit goes to the setter `R0085`, whose only direct caller is
   this arm. This arm of the dispatcher tests no class, owner, health or distance.
2. **Order.** The setter stores command state 0xf, the Building in `ord+0x68`, pending 0 and the cell `ord+0xa`: widths 1 and 2 give the Building's own cell with reach 1, widths 3 and 4 the cell one further on both axes with reach 2, any other width two further with reach 3 (table `L15195`).
3. **Approach.** Row `L00195` walks to that cell until the gate `R0086` accepts facing and distance. The first accepted pass stores action 0xf. The next pass, with the action already 0xf, resets the action and calls `R0088`.
4. **Successor.** `R0088` stores command state 0xc, the own cell in `ord+0` and pending 0 (`L01859..L21445`); the row then stores `ord+0x50` = 1 (`L16344`). So the unit stands with acquisition on after one use.
5. **Effect.** The use arm `L00196` does not read `ord+0x68`. It takes the first Building of the list whose distance from the cell (x-1, y-1), one left of and one above the actor, is at most 2 (`L12566`, `L12567`). Distance is to the Building's anchor cell, not its footprint (UNIT-322). A Shop-class object posts message 0x83 and ends the arm. Word `+0xe` 0x42 takes
   its mode branch and ends the arm. Words 0x1c and 0x1d toggle `+0x42` between 0 and 1 and send a notice; this arm does not end the action (`L24030` runs into `L12565`).
6. **Fountains.** Unless the arm ended, a second lookup takes the first Building of the list within 2 of the actor's own cell and tests its class byte `+0x40`: 0xf gives "Potion Big Healing" and 0x10 "Potion Big Mana", each only with `+0x42` above 0, which falls by 1.

Each lookup takes the earlier Building of the list in its own range, whichever was ordered (UNIT-322). The two ranges differ, so one use can toggle a switch and also draw on a fountain (Medium, composed).

**Confidence.** High for the bodies. Medium for the results with two Buildings, which are composed and were not run.

**Unknown.** Run: RU `rom.exe`, a map with a fountain and a lever-type Building (word 0x1c) within 2 cells of one point; order the use of the later one in the list and read both `+0x42` words.

**Amends.** AI-STRUCTUSE-306 (the state after the use), UNIT-STRUCTUSE-137 (the order's admission and the object used).

**Builds on.** UNIT-322 (the two lookups, read again here), UNIT-STRUCTUSE-090, AI-446, AI-484, AI-485, AI-487.

**Evidence.** `experiments/EXP-0749-both-ai-1/evidence/native/q08-rom1/`.

## Runs of the original: hired men, the Drop Gold and document panels (EXP-0755)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-603 | EN run: the group key that selected a hired man emptied the hero's hand: the held axe went to the front cell of the hero pack, and the release over the hired man's figure did nothing. Other items and other ways to select were not tried. | High / Medium | ✔ promoted (amended) | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |
| UNIT-604 | EN run: a hired clubman saved dead in stage 3 comes back from LOAD with class 10, the class he had alive, stage 3 and the same bones picture. Drawable `+0x84` is 6 before the SAVE and 0 after the LOAD. | High / Medium | ✔ promoted (amended) | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |

### UNIT-603

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 6, mission 31 from a town save the original wrote, two heroes
and three hired clubmen. Pictures and reads of map view `+0x138`. Items came from the game's own typed `#create`.

- A hired clubman has group key 1. Hero selected; the axe is dragged from pack cell 2 over the map and drawn at the
  pointer.
- Key 1: the primary `+0x138` changes from the hero to the clubman, and the axe is gone from the pointer in the next
  picture.
- Release over the clubman's figure: his figure and all lines of his sheet are the same.
- Hero selected again: the axe lies in pack cell 0, the other items after it.
- The return on a cleared selection flag is the arm `UNIT-440` reads in the setter `L13346`.

**Confidence.** High for the pictures. Medium for other items and other ways to select.

**Extends.** `UNIT-440`.

**Amended.** EXP-0809. The return holds for every item: `L13346` and `R0242` test no kind (`PARTY-072`).

### UNIT-604

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 6, mission 31 from a town save the original wrote, two heroes
and three hired clubmen. Table `evidence/derived/corpse.tsv`; probe at the draw `R0553`.

| Moment | class `+0x20` | `+0x74` | `+0x84` | stage, byte `+0x15a` |
|---|---|---|---|---|
| alive | 10 | 0 | 0 | 0 |
| dying | 10 | 6 | 6 | 1 |
| 0.16 s later | 10 | 0 | 6 | 1 |
| 0.24 s | 10 | 0 | 6 | 2 |
| 0.53 s, saved here | 10 | 0 | 6 | 3 |
| after LOAD | 10 | 0 | 0 | 3 |

- A second clubman, saved in stage 4, came back in stage 4 with class 10.
- The hired man has `+0x18c` bit 0 clear, so his class is not taken from worn items. This run does not test the derive
  of `UNIT-500`.
- In launch 4 the death of one party hero on map 141 opened the Mission Failed panel at once, with Exit to Main Menu
  and Load Game only, so he could not be saved dead there.

**Confidence.** High for the fields of the two men. Medium that a hero's corpse behaves alike.

**Unknown.** A dead hero that is not the player's was not looked for.

**Amends.** `UNIT-500`.

**Amended.** EXP-0810. The drawn class of a dead hero after LOAD is in `UNIT-794`.

## Structure sight gate, zero load capacity and departed bodies (EXP-0752)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-579 | A structure's sight gate `R1504` reads tile words at the four corners of every cell of its lowest `FullHeight` rows, bottom row included, column by column; the last column that is not black decides hidden, explored or seen. | High | ● active | [EXP-0752](../experiments/EXP-0752-rom1-saves-9/EXP-0752.md) |
| UNIT-580 | A Unit with capacity word `+0x92` 0 keeps it through LOAD and SAVE; the first change of its load divides by it at `L19706`, before any store, with no test. A Human's derive step rewrites the word and cannot make 0. | High / Medium | ● active | [EXP-0752](../experiments/EXP-0752-rom1-saves-9/EXP-0752.md) |
| UNIT-581 | A departed actor gets no mover search off the map; after its return the tick resumes. A body healed above 0 before teardown regains it; one at action 0x10 does not in a campaign (Medium), a network hero does when placed again. | High / Medium | ● active (amended) | [EXP-0752](../experiments/EXP-0752-rom1-saves-9/EXP-0752.md), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |

### UNIT-579

Windows `evidence/nav/r1-rom1/q1-gate.txt`, `q1-getw.txt`, `q1-geth.txt`, `q1-getw2.txt`, `q1-geth2.txt`; census rows `r1-rom1/q1-callers.txt`, `r2-rom1/q1-vis.txt`.

- When bit 3 of the owner's word in the local Player's permission row is set, `+0x78` becomes 0 (seen) and no cell is read.
- Otherwise `+0x78` starts at 2 (black). The columns run from 0 to W-1 (slot `+0x20`). The rows run from H - `FullHeight` to H-1 (slot `+0x24`; `FullHeight` is class
  `+0x18`, `REG-STR-080`), added to the cell `+0x34/+0x38`. With `FullHeight` above the footprint height the rows above the footprint are read too.
- For each cell the tile words of `[view+0x80]+0x0c` at (x, y), (x+1, y), (x, y+1) and (x+1, y+1) are ORed and masked with 0xc000.
- 0x8000 stores 1 (explored). 0xc000 stores 0 (seen) and ends the column. Any other value stores nothing.
- There is no end across columns. A seen left column followed by an explored right column leaves 1; the mirror case leaves 0. A black right column keeps the state of the column
  before it.
- No bound is tested, so a row above the map's first row is read before the plane.
- Neither health, the anchor cell alone nor the cell records are read.
- Leaving with `+0x78` not 0 while `+0x7c` (selected) is set clears `+0x7c`, stores 1 in `+0x10c` and returns 1.
- The routine is slot `+0x4c` of the four tables that hold it (`L24031`, `L24032`, `L24033`, `L24034`) and has no direct caller.

**Confidence.** High: the body is read whole. The column rule follows from the one store of 2 before both loops.

**Extends.** `TERR-DRAWGATE-171` (the 1 x 1 case), `TERR-STRUCT-102`, `UNIT-440`, `UNIT-VISBIT-044`.

### UNIT-580

Windows `evidence/nav/r1-rom1/q4-weight.txt`, `r2-rom1/q4-derive.txt`, `q4-unitderive.txt`, `q4-ctorcap.txt`; census rows `r1-rom1/q4-disp.txt`, `r2-rom1/q4-callers.txt`.

- Load helper `R0451`: `idiv` of the counted load `+0x90` by the word `+0x92` at `L19706`, then the add to `+0x8e`, the new `+0x90` with half of the pack's money
  (cap 0x7d00), and a second `idiv` at `L19709`. The quotient is the load class; slot `+0x50` runs when it changes. A divisor of 0 raises the integer divide
  exception at the first `idiv`. Nothing has been stored then.
- Its 13 direct callers are pick-up, drop, transfer and equipment routines, for example the pickup `R0448` at `L17215`. None is the Unit serializer `R0210` or the document LOAD
  `R0414`, so the word 0 alone does not stop a LOAD.
- All sites of `+0x92` in the image: stores in the constructor (`L24035`), two setters (`L24036`, `L24037`) and the Human derive step (`L24038`); loads in the helper,
  a setter (`L24039`), the derive step (`L24040`, `L24041`) and the serializer (`L16122`).
- The Unit derive step `R0836` neither reads nor writes the word, so a Unit does not repair it.
- The Human derive step stores body × 10 + 1 before its own division at `L03929`. The 16-bit value is odd for every body, so it is never 0.
- A Unit that never changes its load moves, fights and dies without reading the word.

**Confidence.** High for the instructions and the site list. Medium that no other access exists: a store through a computed address is outside the displacement census.

**Unknown.** What the program does after the exception. Run: EN original, a mission save with one Unit whose word `+0x92` is 0; LOAD, let it pick up a sack; read the exception code and
address.

**Extends.** `SAV-CITYSALE-513`, `SAV-UNITFLD-049`.

### UNIT-581

Windows `evidence/nav/r2-rom1/q7-tick.txt`, `q7-return.txt`, `q7-return2.txt`, `q3-walk.txt`, `r3-rom1/q7-revive.txt`, `q7-heal.txt`, `q7-hero.txt`, `q7-teardown.txt`; census
rows `r2-rom1/q7-callers.txt`, `r3-rom1/q7-action.txt`.

- Way to a search. `R0053` has three owned direct callers, the movement steps `R0178`, `R0043` and `R0055`; the executor `R0016` is above them (`AI-868`). Three more calls of
  `R0178`, at `L14756`, `L14757` and `L14758`, lie in unindexed code and were not placed. The executor is called from the actor tick
  `R0037` (`L00086`) and from `L00087`, whose routine has no direct caller. The tick is called by the walker `R0427` over `[L00240]`.
- Departed (bit 3 of `+0x4c`). `R0121` takes the actor off that list, so no tick and no search. The return entries `R0122` and `R0123` place it, add it to the list again and clear
  the bit. They store nothing in the action, strike or order fields, so the kept order goes on at the next tick. LOAD leaves an actor with the bit off the list.
- Dying (health 0 or below, action not 0x10). The tick takes its dying arm and leaves before the executor. A heal that brings health above 0 calls `R0672`: strike phase 0, corpse stage 0,
  health at least 1, and the stand order `R0044`. The next tick runs the executor. The old order is gone. The second caller of
  `R0672`, at `L14706` in `R0825`, was not read.
- Torn down (action 0x10, `R0208`). The walker skips the tick, moves the actor to the dead list and never sees it again. The heal route stores no action word and adds to no list, so healing such a
  body does not bring the search back.
- One more route is for network games: `R0132` with `[server+0xc]` not 0 and a hero's health below -53 takes the body off the dead list, runs `R0823` and the placement `R0065`.
  In a campaign that arm is not taken.

**Confidence.** High for the walker, the tick, the return entries and the heal route. Medium for "does not": the 0x54 stores in the routines after `L00339` were listed, not read, and a tick call
through another pointer was not searched.

**Extends.** `MOVE-136`, `SAV-1194`, `HERO-REVIVE-068`, `AI-1260`.

**Amended.** EXP-0809. The hero placed again in a network game has action 0, order state 12, stage 0, strike phase 0, health `+0x96` and mana `+0x9c`. `R0823` calls `R0825`, which replaces mover and order and calls the revive `R0672`; its last call `R0044` clears action 0x10. Then `R0823` stores both maxima. `R0065` and `R1145` store neither field. His first tick finds health above 0 and calls the executor.

## EXP-0745: the serializer call of the equipment bit

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-511 | An equip, an unequip, a drop from the body and a swap that reach the end of the item-move arm each send the equipment bit 0x80 in its one serializer call `L03270`. A swap is one command: the old item goes to the pack before that call. | High | ● active | [EXP-0745](../experiments/EXP-0745-rom1-client-7/) |

### UNIT-511

Windows and tables `evidence/nav/r3-rom1/q8-*.txt`.

- The item-move arm `L17163`..`L03270` clears a local mask and actor `+0x150`. Every move that reaches the end of the
  arm makes one call of `R0059` with `local | actor+0x150`, to all players.
- The bits, by source and destination:

| Move | Local mask |
|---|---|
| pack to body (equip or swap) | 0xa08080 |
| other container to body | 0x208080 |
| body to pack | 0xa08080 |
| body to ground or to another container | 0x208080 |
| pack to pack | 0xa08000 |
| pack to ground or to another container | 0xa08000 |
| other container to pack | 0xa08000 |
| other container to ground or container | 0x208000 |

- Swap. The actor's slot `+0x38` returns the item it could not wear or the one it replaced (`ITEM-HUMEQ-030`). The arm
  puts a returned item into the pack at the source index of the new one (`L24042`..`L04616`) and goes on to the same
  call. So one call covers both items when the new one came from the pack: the equipment sender and the pack sender each
  send. For an equip from another container the mask has no pack bit, so unless actor `+0x150` holds it this call does
  not send the pack that got the old item. A refused equip sends 0x80 too.
- A move that takes no item out of its source leaves the arm before the call (`L18859`..`L23331`). A move to a
  container that is not found leaves before the call too (`L24043`..`L24044`), with the item already taken out.
- In the serializer bit 0x80 calls the equipment sender `R0669` (`L03240`) and bit 0x800000 the pack sender
  `R0670`, for the owner only (`L03241`).
- Outside this arm the death teardown sends 0x80 alone (`L03277`) when the actor is its player's Player `+0x34`.

**Confidence.** High: the arm is read whole and each mask is an immediate on its branch.

**Unknown.** The register masks at `L03249` and the four calls in `R0674` (`HERO-189`) were not read.

**Extends.** `HERO-189`, `ITEM-HUMEQ-030`.

## Card level of an unfought creature (EXP-0753)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-591 | ROM1 hover card of a creature of type 0x40+ inside the Diary table: level 0, and 1 after two credited kills of that type and face, which adds Health and Mana. Owner index 0 and relation bit 8 do not raise it; the reveal word shows 7. | High | ✔ promoted | [EXP-0753](../experiments/EXP-0753-both-misc-1/) |

### UNIT-591

`rom.exe`, windows `r1-rom1/q1-card-head.txt`, `q1-diary-count.txt`, `q1-level-builder.txt`.

- The card `R0877` starts at level 0. An owner index of 0, or relation byte bit 8 of the owner, stores 7.
- For a type of 0x40 or above, below the row count, the level becomes the nibble of `face - 1` in the word
  `R + 0x3f5c + 2 * (type - 64)`, where R is the local player's record (`L24045..L17090`). This replaces the 7 above, so that 7 stays only for a type the table does not cover.
- A nonzero word at `[L01661]` then forces 7.
- The nibble is `min(count >> 1, 7)` (`L08064`); the count is the Diary count of the killed row (`R1484`).
  The credit goes to the Player of a hero-typed killer (`UNIT-147`).

| credited kills of the row | level | rows on the card (`UNIT-145`) |
|---:|---:|---|
| 0, 1 | 0 | name and relation only |
| 2, 3 | 1 | also Health and Mana |
| 14 and more | 7 | all |

So the first change comes with the second kill, not with the first.

**Confidence.** High: the three bodies are read, and the order of the stores decides the level.

**Unknown.** The picture on screen after the second kill: no run was made. Run: EN original, a new campaign, mission 10;
hover one wild creature kind before any kill and after the second credited kill of the same kind and face.

**Extends.** `UNIT-145`, `UNIT-146`, `UNIT-147`, `SAV-842`.

## Runs of the original: graves, a sack of value 0, the damage rectangle and the tips at 800x600 (EXP-0755)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-605 | EN run, mission 20: the pointer held on the picture of two King's Graves at seven points gives hovered id 0. A well and three ghosts under the pointer give their ids. | High / Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |

### UNIT-605

EN `rom.exe`, 800x600, run by `tools/origrun`; launch 7. The map was shown by the typed `#show map`; the view was
moved by the minimap.

- Graves, kind 40, at cells 111,51 and 114,52: low word of view `+0x990` is 0 at four points on the first and three on
  the second. The cell words `+0x994` and `+0x998` follow the pointer, so the routine ran.
- Ghosts beside them: ids 0x64, 0x65, 0x66. The well, kind 15 at cell 17,114: id 0x42 at two points.

**Confidence.** High for these points. Medium for class 39, which was not tried.

**Amends.** `UNIT-523`.

## Runs of the original: readout after LOAD, pack clicks, shots, the Lord of mission 151 (EXP-0728)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-385 | EN run, health words poked before the SAVE: in the LOAD's state message the drawable's `+0xfc` went from 0 to 90 (own hero, maximum 145) and from 30 to 12 (hostile goblin, maximum 30), each the actor's own `+0x94`. | High / Medium | ✔ promoted | [EXP-0728](../experiments/EXP-0728-rom1-runs-ai-1/EXP-0728.md) |
| UNIT-386 | EN runs: two double clicks across the edge of two pack cells took the index under the second point (one was followed by a use); a worn piece double-clicked with the pack scrolled by 1 and by 3 went into the first visible slot. | High / Medium | ✔ promoted | [EXP-0728](../experiments/EXP-0728-rom1-runs-ai-1/EXP-0728.md) |
| UNIT-387 | EN run: after LOAD the script lookup `R0507` of number 51 returned the map unit that a health poke had brought below 0 before the SAVE (health -6, body still present). | Medium / Unknown | ✔ promoted (amended) | [EXP-0728](../experiments/EXP-0728-rom1-runs-ai-1/EXP-0728.md), [EXP-0768](../experiments/EXP-0768-rom1-runs-4/EXP-0768.md) |
| UNIT-388 | EN run: orc archers (class 65: ShootDelay 22, `+0x100` 20) built 152 of 152 paired shots at phase 22, Goblin_Sling (79: 10, 6) 33 of 33 at phase 10, so a `+0x100` below ShootDelay does not drop the shot. | High / Medium | ✔ promoted | [EXP-0728](../experiments/EXP-0728-rom1-runs-ai-1/EXP-0728.md) |
| UNIT-389 | EN runs, mission 151: unit 205, target of the script's Stone Curse and Bless, starts with authored `+0xc0` 240 and protections 100; the first effect applied to it, by sub-tick 11, runs the derive; then they read 0 and five times 8. | High / Medium | ✔ promoted (amended) | [EXP-0728](../experiments/EXP-0728-rom1-runs-ai-1/EXP-0728.md), [EXP-0817](../experiments/EXP-0817-rom1-runs-8/EXP-0817.md) |

### UNIT-385

Run: EXP-0728, the EN `rom.exe` under `tools/origrun` live mode, launch 4: SAVE with a hero at health 90 of 145
and a goblin (run id 76) at 12 of 30, then LOAD. The two health words were set by pokes of `actor+0x94` before the SAVE.
Table `evidence/derived/health.tsv`.

- Hero: `+0xfc` 0 before the health store of the state message, 90 after it; `+0x100` 0, then 145. The source of the 0
  was not read; `UNIT-343` reads the prototype fill for class 0x40 and above, and the hero is of type 33.
- Goblin: `+0xfc` 30, the prototype's value, before the store, 12 after it; `+0x100` 30 before and after.
- The next state message (sub-tick 8845) stored 98 and 13.

**Confidence.** High for the values of this run. Medium for other classes and for a unit out of sight.

**Extends.** `UNIT-343`, `SAV-1323`.

### UNIT-386

Run: EXP-0728, the EN `rom.exe` under `tools/origrun` live mode, launches 3 (pack, mission 10) and 4 (worn
pieces, map 141, another hero, read from screenshots, no probe). Probes of launch 3 on the press, double-click and take
routines (`L10015`, `R1243`, `L24046`, `R1264`). Table `evidence/derived/pack.tsv`.

- The cell edge lies between x 143 (index 0) and x 144 (index 1). Points one pixel apart: 143 then 144 gave index 1 at
  `L24046`, 144 then 143 gave index 0. Only the second was followed by a take of one item from the double-click routine
  (return `L24047`).
- Points 144 and 145, both in one cell, gave index 1.
- Helmet with the pack scrolled by 1, leg armour with the pack scrolled by 3: each piece was inserted at the pack index
  equal to the scroll offset.
- Two pairs gave no double click: 143 then 145, and one time 143 then 144.

**Confidence.** High for the logged indices. Medium for the worn pieces, for other widgets and for the system's
double-click rectangle. The probes `L10015`, `R1243` and `L24046` were added without a plan commit.

**Extends.** `UNIT-346`, `MENU-145`.

### UNIT-387

Run: EXP-0728, the EN `rom.exe` under `tools/origrun` live mode, launch 3, mission 10. Unit 51 was brought to
health below 0 by a poke of its health word (42 to -1) and lay on the ground at the SAVE. After the LOAD probes on the
resolver `R0507` and its return `L24048` logged number 51 and the actor. The probe on `L24048` is not in the plan.
Table `evidence/derived/resolver.tsv`.

- The lookup of 51 returned an actor with run id 52 and health -6. After a LOAD of an earlier save, with the unit
  alive, the same number returned run id 52 with health 42.
- The dead-list case, a unit whose body is gone before the SAVE, was not set up.

**Confidence.** Medium: one unit, one LOAD, death by a poked health value. Unknown for a removed body.

**Unknown.** The binding of a number whose actor has left the unit list.

**Extends.** `UNIT-342`, `UNIT-BIND-131`.

**Amended.** By `SAV-1968`: a unit whose body was gone before the SAVE (death by a write) is found by its number after the LOAD, though it is not in the actor
list.

### UNIT-388

Run: EXP-0728, the EN `rom.exe` under `tools/origrun` live mode, launch 5: map 141 and the owner save
`runforyourlife-game0077.sav`. Probes on arm 7 (`L02711`: type, phase `+0x94`, class words `+0xd4`, `+0xfc`, `+0x100`)
and on the shot builder `R0603` (return `L22302`). Table `evidence/derived/shots.tsv`.

- Class 65: projectile 3, ShootDelay 22, `+0x100` 20; 152 shots at phase 22. 140 more shots had no arm 7 line, the
  probe's limit being reached. One archer's phases ran 0 to 27 without a gap, then started again at 0.
- Class 79: projectile 4, ShootDelay 10, `+0x100` 6; 33 shots at phase 10.
- Class table words read in the same launch (`evidence/derived/classes.tsv`; projectile / ShootDelay / `+0x100`): 14: 1/21/19; 15: 2/9/7; 24: 10/8/8;
  26: 5/0/4; 27: 6/0/4; 70: 7/2/2; 71: 12/8/8; 100: 3/0/16.

**Confidence.** High for the two classes and the table words. Medium for the other classes, whose shots were not seen,
and for damage timing, which was not measured.

**Unknown.** The other classes in a shot; a second speed setting.

**Extends.** `UNIT-270`, `SAV-1157`.

### UNIT-389

Run: EXP-0728, the EN `rom.exe` under `tools/origrun` live mode, launches 6, 7 and 10, mission 151 entered
through a poke of `session+0x660` (10 to 151). Static: in the EN `151.alm` only the record with unit id 205 has nonzero
absorption or protection bytes (`evidence/derived/cells.tsv`), and the script casts spell 20 (Stone Curse) and spell 23
(Bless) at 205 (EXP-0593, `evidence/nodes.tsv`).
Table `evidence/derived/lord.tsv`.

- Spawn: `L12689` stored 240 and `L12761` stored 100 five times for this unit.
- Sub-tick 6 of launch 7: `+0xbe` 15, `+0xc0` 240, `+0xc4..+0xcc` 100 each.
- First entry of the derive's reset `L22480` (launch 10): the authored words were still there; return addresses
  `L24049`, `L02977`, `L24050`, `L18628`, the effect apply. Every later entry found 15, 0 or 5, and 8 each. The
  polled words changed between sub-ticks 0 and 11 and then stayed at 15, 0 and 8 in the polls.
- The stores were not logged. The words were 240 and 100 at the first entry of `L22480` and 0 and 8 at the second; that
  the derive zeroes the block and stores Spirit / 2 is `UNIT-321`'s read. Spirit was not read here.

**Confidence.** High for the spawner's stores, the values and the caller of the first derive. Medium for what overwrites
them, for a campaign party, and that the first effect is the scripted Stone Curse (spell id 20), which was not logged by
id.

**Extends.** `UNIT-321`, `SAV-1128`.

**Amended.** `UNIT-997`: a SAVE holds 0 and 8 for this unit and a LOAD keeps them.

## EXP-0757: queued victim and the cast message

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-625 | ROM1: only at order progress 0 (no strike, cast or step) does the executor copy the queued victim into the active one: pending 5 and 6 when it is in reach, pending 2 with no test. LOAD keeps both words if both victims are in the file. | High / Unknown | ● active (amended) | [EXP-0757](../experiments/EXP-0757-rom1-client-9/EXP-0757.md) |
| UNIT-626 | ROM1: a scroll, a mage's weapon spell and a book spell send the client cast message in the first update of the cast action, once admitted, before the wind-up. A fighter's weapon spell reaches none of the three cast senders. | High | ● active | [EXP-0757](../experiments/EXP-0757-rom1-client-9/EXP-0757.md) |

### UNIT-625

Windows `evidence/nav/r1-rom1/q2-*.txt`. The queued victim is dword `+0x0c` of the order record `actor+0x158`; the active one is
`actor+0x5c`. Progress is record byte `+9`, the pending order byte `+8`.

- Reader. The executor `R0016` looks at progress first. While it is nonzero only the progress arm runs. The strike arm
  `L00092` stores 0 there when the strike's completion byte `actor+0x136` is set and the record's age byte `+0x15` is above 2
  (`L00094..L00095`).
- Copy. At progress 0 the pending order picks the arm:

  | Pending | Condition | Copy |
  |---|---|---|
  | 5, pursue | the queued victim is within reach `actor+0x12c` (`R0041`) | `L00104` |
  | 6, stand | the same test | `L04073` |
  | 2 | none | `L04072` |

  With the copy the arm stores progress 1, age 0 and action 3, so the new strike begins. Out of reach, 5 walks toward the
  queued victim (`R0042`) and 6 turns to it; the active word stays.
- So a new victim chosen during a swing waits. The swing ends on the old victim, and the next executor pass reads the
  queued one.
- Route failure. When mover word `+0x98` is nonzero at the tail and command state `actor+0x50` is not 1, 0xa or 0x17, the
  tail calls the picker `R0004` (`L00011`). The picker replaces the queued victim by its own pick (`L00121`), with
  pending 6, and in reach installs that pick through `R0005`: progress 1, age 0, action 3; phase and countdown stay. The
  setters of `+0x98` found (`AI-532`, `AI-545`) run from progress 0 arms, so in a running strike the tail was found to act
  only when a save holds the word nonzero (`AI-1050`, Medium).
- `L13263` and `L13265` hold the same copy. They have no direct call and no aligned pointer in the image.
- LOAD. Both words are saved. The active one is looked up and becomes 0 when it names no record; a living actor's queued
  word is resolved as an object reference; on a miss, or in a dead body, the saved number stays (`SAV-1867`). Both survive when
  both victims are in the file.

**Confidence.** High for the executor, the picker and the copy sites. Unknown whether the tail meets a running strike in play
(`AI-354`, `AI-365`).

**Unknown.** Whether mover `+0x98` is ever nonzero when a pass begins inside a running strike.

**Extends.** `AI-350`, `AI-354`, `AI-355`, `AI-365`, `AI-532`, `AI-1050`, `AI-1251`, `SAV-1867`.

**Amended.** By `AI-1600`: the Unknown is narrowed. In play every store of mover `+0x98` found runs at progress 0 and is cleared in the same pass, so a pass inside a running strike begins with 0 (Medium). By `AI-1598`: pending 2 has no found way to be given.

### UNIT-626

Windows `evidence/nav/r1-rom1/q3-*.txt`; census `q3-callers.txt`.

- Senders. `R0617` (unit), `R0618` (cell) and `R0619` (list, Prismatic Spray) have one call each, all inside the
  admission `R0268` with its area part `R0269`. The admission has two calls, `L01994` and `L01995`, both in the cast
  arm of the actor tick at phase 0.
- One tick. The same update then stores phase 5 and countdown = byte `+0x134` (`L15296..L04379`). Phase 5 counts down in
  the later updates, and the release `R0002` or `R0003` runs when the countdown reaches 0 (`L13484..L00008`). So
  the message leaves `+0x134` updates before the effect.

  | Cast | Route to phase 0 | Message |
  |---|---|---|
  | book spell | action 0xd from the order | first update |
  | scroll | action 0xd with the item in `+0x68` | first update; no mana test |
  | mage with a spell weapon | the attack arm swaps action 3 for 0xd with weapon and Spell (`L17629..L13664`) and goes on in the same update | first update |
  | fighter with a spell weapon | a rider inside the strike (`L22894..L00050`) | none of the three senders; the effect sends its own messages (for a Fire Ball a later 0x86, `ANIM-115`) and the damage message follows the strike |

- Transport. The message is queued for each peer (`R0646`). The end of the same sub-tick flushes the queues (`L09336`).
- No message at all: a book spell refused for mana (`L15295`), a non-mage who casts the Spell of the weapon he wears
  (`L14662`), a caster without a definition row when Spell parameter 5 is not 2 (`L06150`), and a mage's strike that
  becomes a weapon cast only at the end of the wind-up (`L15299..L15270`, `HERO-196`), because it skips the admission.

**Confidence.** High: the caller census leaves one admission, and its two calls stand in the phase 0 arm. The negative covers
direct calls and aligned pointers to the three senders. That no other routine sends a cast message is Medium (`ANIM-110`,
`ANIM-122`).

**Unknown.** The frame in which a client shows the message.

**Extends.** `UNIT-535`, `HERO-196`, `ANIM-110`.

## Structures that cast: after LOAD and at the end (EXP-0756)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-615 | First game: after a LOAD of a mission save the caster list is empty. The type-9 builder `R0461` runs only on a map start, so a structure that cast before the SAVE casts no more (seen after one LOAD each on missions 120 and 140). | High / Medium | ● active (amended) | [EXP-0756](../experiments/EXP-0756-rom1-casters-1/EXP-0756.md), [EXP-0758](../experiments/EXP-0758-rom1-runs-3/EXP-0758.md) |
| UNIT-616 | First game: a hit whose damage less 5 reaches a structure's health releases its casters; health 0 stored by a script does not. No other end and no later writer of the casters' owner was found (both Medium). | High / Medium | ● active | [EXP-0756](../experiments/EXP-0756-rom1-casters-1/EXP-0756.md) |

### UNIT-615

Windows `evidence/nav/r1-rom1/q8-*.txt`, `evidence/nav/r2-rom1/q8-wctor.txt`, `evidence/nav/r5-rom1/q8-gate.txt`; censuses `evidence/nav/r1-rom1/q8-callers.txt`, `q8-append.txt`,
`q8-list.txt`, `evidence/nav/r2-rom1/q8-listser-c.txt`, `evidence/census/wlist.txt`.

- One builder. `R0461` has one direct caller, `L02208` in the map loader `R0128`, and no dword names it. `R0128` has one, `L07873`, on the arm
  of `R0512` where `server+0x154` is 0. The other arm calls the document loader `R1305`.
- What the builder takes. An entry makes a caster when its kind has bit 2, its cell is not 0,0, its back pointer is 0 and a structure has its id. Its
  range, spell, power, cell and that structure's owner are copied once (`L23657..L12557`).
- The LOAD click. `R1284` builds a new server and calls `R1305`, which calls the deserialiser `R0414`. The mission entry `R0099(1)`
  then skips `R0512` (`L13682..L17319`; `SESS-087`). Neither before nor after `R0414` is `R0461` called.
- `R0414` read whole. It builds the map object from the map file, the world, the Building, SpellEffect and Sack lists, and calls the binder
  `R0067`. It has no call of the append `L12558` and no access to the list at `L05906+0x10`.
- The old list is gone. Deleting the server (`R1303`, `R1540`) runs `L17266`, which drains `+0x10` through `L24089`; the mission end runs
  `L09062`, which does the same. A program just started has the list empty from its constructor `R1615`.
- The class of the list has a serializer, `L24090`, in its vtable. No direct call names it.
- The nine accessor sites of `SAV-1458` do not touch this list. `L02158`, `L02159`, `L19187` (map reader `R0478`) and `L19188`, `L19189`, `L19190`,
  `L19191` (its teardown `R0522`) work on the map reader's arrays `+0x2dc` and `+0x2f0`. `L19192` and `L19165` read the element array `+0x1a` of one type-9 record in a copy routine.
- Result. A structure that cast before the SAVE stands after the LOAD with its saved health and does nothing. A new start of the map brings the
  casters back. A restart of a lost mission that loads `game9999.sav` is a LOAD too (`SESS-087`, Medium).
- Pass, stated alike in the eight cards of this set. It runs in the sub-tick whose counter modulo 16 is 6 and takes the casters in the order of
  their entries in the map file. Candidates are the units of the world list, in the order they joined it, for which three things hold: the larger
  of |dx| and |dy| from the entry's cell to the unit's Position cell is at most the range byte; bit 0 of the relation cell in the row of the
  structure's owner and the column of the unit's owner is 0 for a Defensive spell and 1 for any other; the unit is not invisible. Each caster
  makes one target draw r (0 to 32767) per pass, with an empty list too, and takes candidate floor(r * n / 32768), counted from 0. With n = 0 it
  casts nothing and the pass goes on to the next caster. A cast draws once more, for the facing of its temporary actor, before the next caster
  draws (`AI-1578`, `AI-1579`, `AI-1580`, with their grades). After a LOAD the pass finds no caster: it makes no cast and no draw.

**Confidence.** High for the callers, the two arms, the drains and the nine sites. Medium for the outcome: the append was searched by direct calls,
dwords and the list census; a computed address is outside them, and no run was made.

**Unknown.** The outcome on screen. Run: EN original, mission 120, enter 9 cells of cell 88,82 until the structure casts, SAVE, LOAD, wait 32 sub-ticks in
range; read the head `[L24091]` before and after and log `R1137`.

**Amends.** `SAV-1439` and `SAV-1458` (their Unknown on the caster after LOAD), `SAV-1458` and `ALM-362` (the nine accessor sites).
**Extends.** `SAV-1860`, `UNIT-T9LIFE-111`, `SESS-087`, `SAV-1643`.

**Amended.** Runs of the EN original, one LOAD on each of two missions; tables `casterlist.tsv`, `spans.tsv`. Mission
120: the list held 1 caster before SAVE and after it, and a null head and count 0 after LOAD; no cast came in the 625
sub-ticks logged after it; two units stood in range for about the first 390 (run notes). Mission 140: 13 casters before
SAVE, 0 after LOAD, no cast in 66 sub-ticks, four passes, with the party in range of four structures. A bolt in flight
at the SAVE still hit after the LOAD, and Poison Cloud cells laid before the SAVE went on hurting. The start cells, the
mission number of 120 and the health in 140 were written in memory.

### UNIT-616

Windows `evidence/nav/r2-rom1/q7-strike.txt`, `q7-arm.txt`, `evidence/nav/r3-rom1/q7-iter.txt`, `q7-key.txt`, `evidence/nav/r4-rom1/q7-owner.txt`; census `evidence/census/wlist.txt`.

- Damage. When a hit's damage less 5 is above 0 and at least the word `+0x42`, and the word `+0x44` is not 0, `R0653` walks the caster list and
  deletes each caster whose cell word equals the Building's (`L22088..L24092`). The two words compared are Position cells, not the payload cell. The
  iterator holds the next node before it returns one, so all casters of the structure go. The damage before the 5 is taken off is byte `+0x13` of the
  hit plus a draw of 0 to byte `+0x14`; it is 0 when byte `+0x14` is 0 (`L24093..L24094`). A blow and a spell effect both come through this
  resolver (`UNIT-STRUCTDELIVERY-065`).
- The pass `R1139` never reads the Building: no health, no owner, no switch. Script action 26 stores `+0x42` and calls nothing
  (`TRIG-CHECK-053`). So health 0 from a script leaves the casters in the list. A later hit with damage above 5 releases them.
- Return. Only the builder of the map start appends a caster (`UNIT-615`). A structure whose health rises again after the release gets none back.
- Owner. The builder copies the pointer `Building+0x14` into caster `+0x14` (`L24095..L24096`). The pass reads that copy. The three routines found
  with access to the list, `R0461`, `R0653` and `R1139`, store no owner after that. A structure given to another Player would go on casting
  for the first one.
- The owner change `R0064` of script actions 19 and 22 takes an actor and changes `actor+0x14`, its list and its Group. It reads no Building and no caster.
- The relation of the owner is read at each pass, so a change of diplomacy turns the structure at once (`AI-1578`).
- No other switch was found.
- Pass, stated alike in the eight cards of this set. It runs in the sub-tick whose counter modulo 16 is 6 and takes the casters in the order of
  their entries in the map file. Candidates are the units of the world list, in the order they joined it, for which three things hold: the larger
  of |dx| and |dy| from the entry's cell to the unit's Position cell is at most the range byte; bit 0 of the relation cell in the row of the
  structure's owner and the column of the unit's owner is 0 for a Defensive spell and 1 for any other; the unit is not invisible. Each caster
  makes one target draw r (0 to 32767) per pass, with an empty list too, and takes candidate floor(r * n / 32768), counted from 0. With n = 0 it
  casts nothing and the pass goes on to the next caster. A cast draws once more, for the facing of its temporary actor, before the next caster
  draws (`AI-1578`, `AI-1579`, `AI-1580`, with their grades). A released caster is no longer in the list and makes no draw.

**Confidence.** High for the release, the copy and what the pass reads. Medium for "only" and for the owner: the census of the list does
not see computed addresses, and the writers of `Building+0x14` were not searched.

**Unknown.** Whether any routine gives a standing structure another owner. Run: none is known that would do it.

**Extends.** `UNIT-258`, `SAV-1860`, `TRIG-CHECK-053`, `PARTY-039`.

## Runs of the original: a victim no 2x2 unit can reach (EXP-0758)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-637 | EN run, targets and barred cells written in memory: a 2x2 troll left a written victim it could not get to and was back on the unit beside it within 13 sub-ticks; with no unit in reach it kept its victim and stood for 650 sub-ticks. | Medium | ✔ promoted (amended) | [EXP-0758](../experiments/EXP-0758-rom1-runs-3/EXP-0758.md), [EXP-0807](../experiments/EXP-0807-gaps-fight/EXP-0807.md) |

### UNIT-637

EN `rom.exe`, mission 121, run by `tools/origrun`; launches 2 and 4. Table `evidence/derived/troll.tsv`: troll id 68, order kind byte `+8` and target
`+0xc` of the record `actor+0x158`, read at every sub-tick.

- A victim others stand around, launch 2. The party held four cells of the bridge. The troll at 34,15 struck the unit at
  36,15. Its target was written to the unit at 37,15 or 37,16, behind the first row, four times. It was back on the unit
  at 36,15 after 3, 2, at most 1 and 13 sub-ticks; the longest wait was the rest of a strike.
- No free cell at all, launch 4. The unit at 37,15 had three water cells on its north side, two units beside it and
  three cells barred by a memory write. The target written to it was gone after 3 and 1 sub-ticks; the troll went on
  with the unit next to it.
- No victim in reach, launch 4. Both cells of the bridge's west end were barred by a memory write, one unit stood at
  36,15 and the rest out of the fight. The troll walked from 32,15 to 33,15 and stopped there. For 650 sub-ticks its
  target stayed the unit at 36,15. Its order kind was 5 (pursue) at counter 6 modulo 16 and 11 one sub-tick later, in
  every pass but one (counter 1110: ten sub-ticks later). It did not go round, back or away.
- The two cells were then set free. The next pass sent it to 34,15 and it fought on.
- Not written: launch 4, counters 218 to 700. The troll stood at 32,17 and kept the mage, two or more cells off, as its
  target, with kind 5 in each of 30 passes and 11 after it in 17; in the other 13 its action was 0x1a. Two other units
  stood at the west end of the bridge and were not taken. Whether they could be reached was not tested.
- Kind 11 with the target kept is the refused search of `AI-864`.

**Confidence.** Medium: the troll, the cells and the health were set up by memory writes (start cell, health of party
and troll, order target, plane bytes), and one map was used. No reachable, distant victim was written as a control. The
alternatives of the question, dropping the order and walking away, were not seen.

**Unknown.** Candidate order at first refusal, a victim surrounded by units alone and waits beyond 650 sub-ticks.

**Extends.** `AI-864`, `UNIT-625`, `TERR-PASS-073`.

**Amended.** EXP-0807. Reach alone is insufficient. R0004 keeps candidates within the running distance cutoff before filtering, then picks by facing before the footprint test (AI-327, AI-360). Medium for this mechanism in the run.

## Structure victims and the life of a body (EXP-0759)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-649 | ROM1: an attack on a structure keeps the Building's address in the same two words as a unit victim, with no kind mark; the strike asks the object's class. SAVE writes both words; LOAD maps both to the Building, and the swing goes on. | High | ✔ promoted (amended) | [EXP-0759](../experiments/EXP-0759-rom1-orders-1/EXP-0759.md), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |
| UNIT-650 | ROM1: with its countdown out and health -10 or less a body is torn down, then loses 1 health per 2 full ticks (Medium): stage 4 below -40, stage 5 below -600 with health -10001 and id 0. LOAD changes neither health nor stage. | High / Medium | ✔ promoted | [EXP-0759](../experiments/EXP-0759-rom1-orders-1/EXP-0759.md) |

### UNIT-649

Windows `evidence/nav/r1-rom1/q2-*.txt`; census `evidence/census/q5-ordc.txt`; save census `evidence/saves/victims.tsv`.

- Pending part. The setter `R0006` (command 0x19) stores the victim in order `+0xc`, command state 3 and pending 0. The engage routine
  `R0009` then stores pending 5. Active part: `actor+0x5c`, copied from the queued word at the strike install.
- Class. The strike `R0001` calls the victim's virtual slot `+0x2c` (Unit `L16247` returns 1, Building `L04905` returns 0), then slot
  `+0x34` (Building `L19155` returns 1, Unit `L16248` returns 0). A unit goes to `R0246`, a structure to `R0563`, which lowers
  `Building+0x42`.
- The reach test `R0041` and the policy make no class test. The policy reads dword `+0x54` of the victim (`L01154`). In a Building that
  offset lies in the raw block `+0x4a..+0x5f`, so a value 0x10 there would stand the attacker down.
- The use order 0x24 names its structure in another word, order `+0x68` (`UNIT-547`, `AI-STRUCTUSE-306`).
- SAVE writes `+0x5c` raw (`L24161`) and the order raw.
- LOAD. Every Token binds its saved key to its new address (`L08195`), a Building too. Buildings are read (`L16649`) before the two walks that
  map the actors' words (`L08763`, `L08757`). `R1108` maps the active word; a miss gives 0. `R0170` maps the queued word and
  order `+0x68` (`L24176..L19529`) at stage 0 only; a miss keeps the number. So both victim words of a living unit should name the same
  structure after a LOAD with the world half (High by reading, see Amended; no run); without it the active word becomes 0 (`L08277`).
- In the 31 original-authored files no victim word names one of their 601 structures.

**Confidence.** High for the setter, the class test, the damage arms, SAVE, the bind order and the LOAD path to the strike (read, EXP-0809; no run).

**Extends.** `UNIT-625`, `UNIT-547`, `SAV-1867`.

**Amended.** EXP-0809. Both words name the Building after the LOAD of a mission. The Buildings are read before the actors, each binds its saved key (`L08195`), and `R1482` maps `actor+0x5c` and calls `R0170` for the order of an actor in stage 0. Action 3, phase 5 and the counter `+0x6c` are saved raw and nothing in the LOAD resets them, so the counter goes on. At 0 the strike `R0001` takes the structure arm `R0563`: with an attacker of positive health who has a Player and reaches the Building, `Building+0x42` falls by max(0, base + R(spread) - 5). There is no roll to miss.

### UNIT-650

Windows `evidence/nav/r1-rom1/q6-*.txt`; save census `evidence/saves/bodies.tsv`. A full tick is 16 sub-ticks.

| Step | Routine | Condition |
|---|---|---|
| 0 to 1 | actor tick `R0037` | health 0 or less; the countdown becomes the value of slot `+0x6c` less 1 |
| wait | regeneration `R0654` | below 0 health falls by 1 every 4th full tick; exactly 0 stays |
| teardown | `R0208` | countdown 0 or less and health -10 or less; the primary hero gets -50 first (`L16827`) |
| 2, 3, 4, 5 | decay `R0867` | health below -10, -20, -40, -600, strict, all tested in one call |

- With domain byte `+0x4a` above 1 the end of the countdown stores health -1000, so that body goes to stage 5 in the teardown itself.
- Teardown calls the decay once. After it the dead-list walk `R0860` calls it once per full tick. It takes 1 when the full-tick counter is
  even. From -50 to stage 5 this is about 1,100 full ticks (`AI-1001`, Medium).
- Stage 5 stores health -10001, releases the runtime id, stores 0 in `+4` and sends message 9 once. Below -10000 the decay returns at once.
- Deletion. Stage 5 deletes nothing. No unlink of a stage 5 record was found, so it stays on the dead list until the list is destroyed at the end
  of the session or at a LOAD (`SAV-1387`; Medium: other deletions in play were not excluded). Two other routes are the Group destructor and the removal of a hired unit (`SAV-1787`). Control Spirit
  stores stage 5 in the corpse it uses (`MAGIC-251`).
- LOAD writes neither health, stage nor countdown.
- Loaded stage 1 on the live list with health -10000 to -601 when its saved countdown runs out: teardown, stage 5, -10001 and id 0 come in one
  tick. The primary hero gets -50 there, takes stage 4 and then decays to stage 5 like any body, about 1,100 full ticks later (`AI-1001`, Medium).
- Loaded stage 1 on the dead list, or stage 4, with health -10000 to -601: stage 5 at the first dead-list walk.
- Below -10000 the decay changes no stage (`UNIT-375`). A stage 1 record of the live list still leaves that range when the tick or the teardown first
  writes a health: -1000 with domain byte above 1 (`L04398`), -50 for the primary hero (`L16827`).
- The 31 original-authored files hold 4 stage 1 records, all at health 0; stages 3 and 4 between -26 and -439; 26 stage 5 records with id 0 and
  health -10001 to -10017. One stage 3 record stands at -57: the stage is the one of the last decay call, and a later blow can lower health under it.
  What lowers a stage 5 record below -10001 was not read (`UNIT-375`).

**Confidence.** High for the routines, the thresholds and the counts. Medium for the outcomes after LOAD, which are composed from the code, and for
the tick total. Medium for the rate (`HERO-207`, one run in `HERO-283`) and for the retention.

**Unknown.** A run of a file with such a record. EN original: a stage 1 record written to health -650; read stage, health and id per tick after LOAD.

**Extends.** `HERO-207`, `HERO-283`, `HERO-DECAY-069`, `HERO-DEATH-026`, `UNIT-375`, `SAV-1238`, `AI-1001`.

## The clock of a cast and the experience row (EXP-0760)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-661 | ROM1: the three cast senders run in the actor pass of a server sub-tick, after the sub-tick number is raised; a unit's `actor+0x138` gets the raised number, the one the clock message of that sub-tick carries. | High | ✔ promoted | [EXP-0760](../experiments/EXP-0760-rom1-misc-2/EXP-0760.md) |
| UNIT-662 | ROM1 sheet: the experience number is the total `actor+0x130`, for hero and mage the sum of the six skill experiences, printed by `R0877` without a limit. A hired unit has no such row (Medium). | High / Medium | ✔ promoted | [EXP-0760](../experiments/EXP-0760-rom1-misc-2/EXP-0760.md) |

### UNIT-661

Windows `evidence/nav/r5-rom1/q8-subtick.txt`, `r8-rom1/q8-*.txt`, `r10-rom1/q8-flush.txt`.

The sub-tick `R0193` runs five steps:

1. add 1 to the sub-tick number, `server+0x04` (`L09324`..`L05394`);
2. the request drain `R0191`;
3. the area pass `R0426`;
4. the actor pass `R0427`, which calls slot `+0x18` of each actor whose action is not `0x10` (`L16843`, `L01868`);
5. the clock message `R0611` with the number of step 1 (`L09336`), and then the flush of the queues (`L24215`, `UNIT-626`).

- The three cast senders are reached only from the cast admission, in the phase 0 arm of the actor's slot `+0x18` (`UNIT-626`). So a scroll and a
  mage's weapon spell queue their record in step 4, in the first update of the cast action; step 5 sends it.
- The sender `R0617` loads `[[L00285]+4]` and stores it at `actor+0x138` (`L24216`..`L23533`). Step 1 of the same sub-tick has already
  raised it. The full-tick counter `server+0x00` is not read. The store runs only when the caster's slot `+0x2c` returns nonzero
  (`L24217`..`L24218`). The other two senders store the same number (`UNIT-535`).
- The elapsed time `R0547`, number minus stamp, is therefore 0 until the next sub-tick begins, and 1 in the next actor pass.
- A fighter's weapon spell reaches none of the senders and does not write the stamp; his swing wrote it, with a duration (`UNIT-535`).

**Confidence.** High for the order, the store and the caller census (one call per sender, one of the actor pass). The phase 0 clause and
the queue are `UNIT-626`'s.

**Extends.** `UNIT-535`, `UNIT-626`.

### UNIT-662

Windows `evidence/nav/r4-rom1/q9-sheet-*.txt`, `r5-rom1/q9-gate.txt`, `r6-rom1/q9-*.txt`, `r8-rom1/q9-chargen.txt`, `r10-rom1/q9-unit-award.txt`,
`r11-rom1/q9-*.txt`; census `r5-rom1/q9-disp-108.txt`.

- Row. `R0877` prints drawable dword `+0x108` with `%d` (`L24219`..`L24220`) beside caption `main[46]`. It compares, clamps and scales nothing.
- Gate. The weight and experience rows need drawable `+0x18c` bit 0 and sheet level exactly 7 (`L17079`..`L24221`).
- Source. The one store from the server is `L03711`, bit 4 of the actor state message. The sender `R0059` fills it from `actor+0x130`
  (`L03730`), the running sum of the six skill experiences, General included (`HERO-XP-077`), for the human classes.
- Plain unit class. Its award `R1495`, slot `+0x5c` of table `L00001` (`L24222`), adds to the total and stores in no skill slot
  (`L07826`..`L24223`), so there the total is no sum of skills. The gate above keeps the row off a sheet with a class id outside
  `0x20`..`0x3f`.
- Hero and mage. The mage bit is not tested on this path, so both show the same sum. The sheet in character generation holds 0
  (`L24224`..`L04532`).
- Hired unit. Bit 0 is set only for a class id from `0x20` to `0x3f` (`L03484`..`L11017`). The tavern builds hired units with other ids (`UNIT-140`),
  so their sheet has neither row. The award routine refuses kinds outside `0x21`..`0x3f` as well (`L03735`..`L21205`).
- Skill parts. No row shows the experience of one skill. The five skill rows print the level bytes `+0x14b`..`+0x14f`; General has no row.
- Limits. None on the number. The award limits what enters a slot: a skill at level 100 or above receives nothing (`L04464`), and one award is cut to one level's
  worth (`HERO-SKILLGATE-074`).

**Confidence.** High for the row, its gate, the source and the award's refusals. Medium that no other text shows the number: the census holds one more reader of a
drawable's `+0x108`, the score `L03721` (`FAME-026`), and the base registers of the other rows were not traced. Medium for hired units: `UNIT-140` read the
tavern's creation sites, not a run.

**Extends.** `HERO-XP-077`, `TEXT-UI-035`, `HERO-254`.

## Selection at a mission start and the name after a LOAD (EXP-0762)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-685 | ROM1 entry of a new mission selects nobody. After a new game the hero is unselected at the first save; later he enters with the flag the last map's end gave him, unless something in between changed it (Medium). | High / Medium | ✔ promoted (amended) | [EXP-0762](../experiments/EXP-0762-rom1-client-10/EXP-0762.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| UNIT-686 | ROM1 mission LOAD: the join name "Self" stands in frame `+0x430` only until the save is read; `R0099` overwrites it with the save's `Character`/`Name`, or "No name" when the key is missing. | High | ✔ promoted | [EXP-0762](../experiments/EXP-0762-rom1-client-10/EXP-0762.md) |

### UNIT-685

Windows `evidence/nav/r1-rom1/q4-*.txt`, `r2-rom1/q4-*.txt`, `r3-rom1/q4-*.txt`; censuses `evidence/census/slot14.tsv`, `evidence/saves/selection.tsv`. The flag is
drawable `+0x7c`, set by class slot `+0x14` (`L13346`).

- A new drawable starts at 0: the base constructor `R1652` stores 0 (`L24335`).
- Arrival. The client message routine `R0509` builds the drawable, registers it and caches the first one at `view+0x3f54` (`L03713`). It calls slot
  `+0x14` at two places, both with 0 (`L24336`, `L24337`).
- Entry. `R0099` calls the slot with 1 at one place, `L22662`, inside the LOAD part, which a start with argument 0 skips (`L24338`, `SAV-1360`).
- Setters. 16 calls in the image pass a literal 1 through a slot `+0x14`. Those on map drawables are the click routine `R0212`, the group keys, the two LOAD
  readers, the character pages, the tavern and school pickers, and the end of a map; one more call is library code.
- Hiding. Slot `+0x4c` `R1505` stores 0 in `+0x7c` of a drawable that it hides (`L24339`, `UNIT-440`).
- End of a map. `R0809` clears the flag on each kept hero drawable (`L24340..L07295`), then calls the slot of the drawable at
  `view+0x3f54` with 1 (`L24341..L24342`). That drawable goes on to the next mission.
- Saves. `game9999.sav` is written right after a new mission starts (`TEXT-314`). In six original-authored files `Objects/Selection` is empty in the three of
  mission 10, `[1]` in those of missions 20 and 41, and empty in the one of mission 30.

| SHA-256 (12) | mission | selection |
|---|---|---|
| `1845fff72da5`, `48a2a2669b7d`, `f7bc275c0eca` | 10 | empty |
| `5822c37e8fa5` | 20 | 1 |
| `d954bd394473` | 30 | empty |
| `e0515abeb683` | 41 | 1 |

**Confidence.** High for the constructor, the arrival calls, the entry and the map end, and for the six files. Medium for what a
later mission shows: the town pickers, a town LOAD and the hide slot `R1505` (`UNIT-440`) can change the flag, and no path was followed through them. The order of the save and the opening dialogue is
the order of the messages: the save is posted by the start itself.

**Unknown.** What emptied the selection before mission 30 in the one file (`d954bd394473`): no town room read does it. Run: EN original, win mission 20, visit each town room in turn, start mission 30, and read `view+0x140` after each step.

**Extends.** `UNIT-440`, `SAV-1360`, `SAV-1822`, `SESS-308`, `FAME-026`.

**Amended.** EXP-0810. No town room leaves the hero unselected. Shop (`L23335`), inn (`L27957`) and school (`L27958`) send 0x405, which clears all flags (`R0318`), and then set one hero: the first with bit 0x20, that is the player's primary hero. Their arrows do the same with the next hero. The way from the town to the mission (message 0x42f, `R0099`) deletes no drawable and clears no flag. The autosave is asked for at the end of that routine (0x442), before the first step, so the hide slot cannot have acted. The town file of mission 30 (`89cfca4c14e2`) holds one selected id. High for the rooms; the empty file is not explained.

### UNIT-686

Windows `evidence/nav/r1-rom1/q15-*.txt`, `q1-writer-1.txt`, `r3-rom1/q15-getter.txt`, `r3-rom1/q15-getmiss.txt`; census `q15-name.txt`.

- LOAD driver `R1284` copies `Self` (`L23147`) to `frame+0x430` (`L24343..L24344`), joins, then calls `R0099` with 1 (`L06711`).
- `R0099`, LOAD part: `L24345..L24305` reads section `Character`, key `Name`, default `No name`, into `frame+0x430` with the limit 32, and
  `L24346` ends the text at byte 31.
- The save driver `R0084` writes the same key from `frame+0x430` (`L19404`), so the name goes round unchanged.
- The hero's own record is another string: the join gives the client the first saved Player and the server keeps that record's name.
  "Self" is compared there and replaced; it is written to no Player.
- References. The census of displacement `+0x430` shows no other use of the frame's field on this path. Its other sites are the town LOAD `R0098`, the
  new-game routine `R1382`, the character page (`R0909`, `L24347`), the network routines `R1664`, `R1665`, `R1666` and `R1667`,
  and the server start arm of the frame (`L24348..L24349`).

**Confidence.** High for the copy, the overwrite, the default and the writer. The string getter copies its third argument for a missing key
(`L24307..L24308`).

**Unknown.** What a network page shows between the join and the read.

**Extends.** `SAV-1796`. **Amends.** `SAV-1485`: its unread `Character`/`Name` on the mission route and its unread miss path of the string getter.

## Shared sight bit, the hero's loss tick, experience without an owner (EXP-0761)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-673 | ROM1: the fog trigger and stamp of a unit test only bit 3 of the local player's word for its owner, then its sight word. The bit stands for the local player and for each player who holds him as an ally, so several entries can hold it. | High / Medium | ✔ promoted | [EXP-0761](../experiments/EXP-0761-rom1-orders-2/EXP-0761.md) |
| UNIT-674 | ROM1: the starting hero is torn down at decay stage 1. With health -10 or less that is 8 sub-ticks after the death sub-tick for a fighter, 12 for a mage. The full tick's reporter can send the loss message before that. | High / Medium | ✔ promoted (amended) | [EXP-0761](../experiments/EXP-0761-rom1-orders-2/EXP-0761.md), [EXP-0815](../experiments/EXP-0815-cited-asks-1c/EXP-0815.md) |
| UNIT-675 | ROM1: Player `+0x5c` is 1 when his relation to the map's Player "Self" has bits 0..2 clear at map load, in multiplayer only. Then the kill and blow awards for that Player's units pay nothing; the cast award does not read it. | High / Medium | ✔ promoted | [EXP-0761](../experiments/EXP-0761-rom1-orders-2/EXP-0761.md) |
| UNIT-676 | ROM1: an attacker without an owner earns nothing by a melee or missile strike, because the strike itself refuses him. The experience sink has no such test and would read through the null owner; no way there was shown (Medium). | High / Medium | ✔ promoted | [EXP-0761](../experiments/EXP-0761-rom1-orders-2/EXP-0761.md) |

### UNIT-673

Windows `evidence/nav/r1-rom1/q1-*.txt`, `r2-rom1/q1-row-builder.txt`, `r3-rom1/q1-client.txt`, `r4-rom1/q1-*.txt`, `r5-rom1/q1-own-cell.txt`,
`r7-rom1/q1-dispatch.txt`, `r7-rom1/q1-case-*.txt`.

- Trigger `L14409`: mask 8 (bit 3) of `[[view+0x9b4]+0x38][owner+4]` (`L12742`), sight word `+0x102` not 0, the unit centred in its cell, and the cell
  changed. Stamp `L02578`: the same bit (`L10541`), then `+0x102`. The unit wrapper `R0554` returns first at decay byte `+0x15a` of 3 or
  more. No compare of the owner with the local player stands there.
- Who sets the bit. The server builds message 0xb9 for a recipient in `R0127`. For every player it copies the matrix byte recipient to player and
  adds 8 when the byte player to recipient has bit 1 (`L24350..L24351`). Bit 1 is the ally bit (`AI-1611`).
- The own entry. The loader stores 2 in the own cell of each Player (`L00255`), so the message gives 2 with 8, 0xa: the value the client also
  stores by itself.
- The message number. The dispatcher takes a byte from `L02523 + number - 3` and jumps through `L02524` by it (`L02521..L10600`). For 0xb9 the byte
  is 42, the entry of `L07805`. The one-entry writer `L07808` is entry 30 and belongs to message 0x97.
- The client's arm `L07805` reports each non-computer player from index 0x10 whose bit 3 or bit 0 differs, then copies the whole row.
- So a player sees the ground around the units of every player who made him an ally. His own alliance with the other gives him nothing.

**Confidence.** High for the two gates and the message. Medium for the picture in a game of several players: no run.

**Unknown.** The run: two EN machines, one map; player A ticks alliance with B, B does not. Read the ground round A's units on B's screen.

**Amends.** `UNIT-VISBIT-044`: "exactly one entry" holds for the client's own fill only. `TERR-FOG-089`: the sense of bit 3 and the two message numbers.
`MAGIC-INVISOWN-085`, `TERR-191`, `MENU-271`: what they conclude from one entry. `AI-1307`: its Unknown on another writer of the row.
**Extends.** `SESS-DIPLO-025` (its Unknown on the client arm).

### UNIT-674

Windows `evidence/nav/r2-rom1/q9-*.txt`, `r3-rom1/q9-*.txt`, `r4-rom1/q9-fall.txt`, `r7-rom1/q9-reporter-gates.txt`; table read `evidence/census/q9-dying-time.tsv`.

- Death sub-tick. The first actor tick `R0037` that finds health 0 or less stores stage 1 and the countdown `dyingTime - 1` in byte `+0x6c`
  (`L04478`, `L12853..L04377`).
- Then each sub-tick lowers the countdown by 1 while it is above 0 (`L04375..L04378`). The next one tests health: at -10 or less it runs the
  teardown `R0208` (`L01925..L01924`). At -9 to 0 it waits and tests again each sub-tick.
- `dyingTime` is column 23 of the Humans row; -1 or no row gives 8 (`R0692`). The rows of the starting hero (`HERO-START-081`) hold -1 for `PC_Danath` and `PC_Naira`
  and 12 for `PC_Fergard` and `PC_Reniesta`, in EN and RU. So the count is 8 for a fighter and 12 for a mage.
- The teardown sends 0xb4 at its end (`L23097`). The stage is still 1 when it starts; it leaves the primary hero at stage 4 (`AI-1001`).
- The reporter `R0132` runs once a full tick. It does nothing unless `Player+0x3d` is not 0 and `+0x28` is 0 (`L16794..L24352`,
  `MISSION-DEFEAT-045`). When it meets the primary with a stage above 0 and the latch `Player+0x3c` below 2, it stores 2,
  sends 0xb4 in mode 0 if `Player+0x3e` is not 0, and sets the health of every unit of the Player to -50 (`L24353..L24354`, `L16828`). So the wait
  above ends at the first full tick after the death, and the player may see the loss there.

**Confidence.** High for the tick, the row values and the reporter's branch. Medium for the count from the blow: whether the blow comes before or after
the hero's own actor tick in that sub-tick was not read, which can add 1. Medium that a tier change of the hero keeps the row.

**Unknown.** Which of the two sends is first in a normal game. Run: EN, new campaign, both classes, killed in mission 1; log `L23097` and
`L24355` with the sub-tick clock.

**Extends.** `MISSION-184`, `HERO-DYETICK-067`, `AI-1001`, `UNIT-214`.

**Amended.** EXP-0815. After a LOAD a mage hero's count is 8, not 12 (`SAV-2198`).

### UNIT-675

Windows `evidence/nav/r3-rom1/q21-*.txt`, `r2-rom1/q21-kill.txt`, `q21-blow.txt`; censuses `evidence/census/q21-stores5c.txt` (39 dword stores at `+0x5c` in
`L24141..L13260`), `q21-load5c.txt`, `q21-lea5c.txt` (0 rows);
`evidence/nav/r7-rom1/q21-cast-award.txt`.

- Writers. The Player constructor stores 0 (`L13245`). The map loader stores 1 (`L24356`) after three tests: a Player named "Self" exists
  (`L24357..L24358`), `[L00285]+0xc` is not 0 (multiplayer), and the relation byte of the Player toward "Self" has bits 0..2 clear
  (`L24359..L24360`). No other of the 39 stores was found to address a Player.
- Readers. The kill award `R1054` and the blow award `R0870` end when the victim's Player has the word and the game is multiplayer
  (`L17687`, `L12729`). The teardown reads it too (`L24361`): then the body leaves nothing of its pack.
- The cast award `R1053` has no such test (`MAGIC-TRAIN-018`): a mage who casts at such a unit is paid for the cast.
- In a campaign the word is always 0 and changes nothing.
- The word is not among the fields `SAV-PLAYER-028` lists for the Player record, so a LOAD leaves 0 (Medium).

**Confidence.** High for the two stores with their tests and the three readers. Medium for "no other writer": a block copy or a computed displacement is
outside the census.

**Unknown.** Nothing the question asks.

**Extends.** `HERO-209`, `ITEM-DEATH-012` (both read the word without its meaning).

### UNIT-676

Windows `evidence/nav/r2-rom1/q22-*.txt`.

- Strike. `R0246` returns at once when the victim's or the attacker's owner `+0x14` is null (`L24362`, `L24363`): no damage and no award.
- Later death. The world step clears the victim's `+0x40` when that attacker has no owner (`L24364..L17684`), so the kill award finds
  no attacker.
- Sink. `R0810` (types 0x21..0x3f) has no test of the receiver's owner. For a victim it does not count as fallen, whose owner is another
  one, it reads `[receiver+0x14]+4` (`L17664..L17665`). With a null owner that is a read near address 4.
- The plain sink `R1495` adds the amount to `+0x130` without the owner, but for a fallen victim it reads `[receiver+0x14]+0x48` (`L24365`).
- The award callers of spells do not pass through the strike (`MAGIC-ATTRGATE-118`). An ownerless caster of a human type would be needed.

**Confidence.** High for the refusal, the cleared link and the two sinks. Medium that no ownerless attacker reaches a sink in play.

**Unknown.** Whether a map can hold an ownerless human caster. A run needs an edited map: a mage whose owner id names no Player, next to a unit of the
player; watch the program at `L17665`.

**Extends.** `MAGIC-ATTRGATE-118`.

## Kill notice, speaker array, chat mute and world-map route (EXP-0765)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-721 | ROM1 `#kill <name>` with a name that no Player has does nothing and sends no notice, neither 6 nor 7. When it kills, notice 7 carries the killed Player's number, not that of the Player who typed it. | High | ✔ promoted | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| UNIT-722 | ROM1 speaker chooser: a draw of 32767 reads one past the array (past the block at 1, 5, 9, 13 and so on) and uses the word as a unit untested. With one unit it was 0 or an address near the list (Medium, `UNIT-987`). | High / Medium / Unknown | ✔ promoted (amended) | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md), [EXP-0814](../experiments/EXP-0814-rom1-runs-7/EXP-0814.md), [EXP-0818](../experiments/EXP-0818-rom1-runs-9/EXP-0818.md) |
| UNIT-723 | ROM1 diplomacy bit 2 (value 4) mutes one player's chat: the client drops his text lines and their sound. No other reader of the bit alone was found; the server stores it and sends it back. | High | ✔ promoted | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| UNIT-724 | ROM1 world-map route: the pixel list holds start node, corridor pixels and end node. The walk tries neighbours x-1, x, x+1, inside each y-1, y, y+1. Only a node pixel ends it; a side branch without a node leaves its pixels in the list. | High | ✔ promoted (amended, partially retracted) | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |

### UNIT-721

Windows `evidence/nav/r1-rom1/q8-*.txt`.

- The search `L13236` returns 0 and `L24452` jumps to the common exit.
- Success: `L06591` kills the actors, then `R1343(7, word at found Player +4, 0)` at `L24453`.

**Confidence.** High: the arm is read to its exit.

**Amends.** `MENU-111` (whom notice 7 names after `#kill <name>`).

**Extends.** `MENU-107`.

### UNIT-722

Windows `evidence/nav/r2-rom1/q14-*.txt`. Chooser `R2089`, append `L24454`.

- The three lists are arrays on the stack with size, capacity and growth 0.
- Append: the first element makes a block of 1 cell. A full block grows by size/8 cells, at least 4 and at most 1024. The capacities are 1, 5, 9, 13 and so on.
- The new block is not cleared. Only the cells up to the new size are.

**Confidence.** High for the allocation and the missing test. The value is what the heap held: with one unit selected see `UNIT-987` (Medium); other sizes: `UNIT-1001` (Medium).

**Unknown.** The share of each kind of word in a long play, and the RU edition.

**Extends.** `VIDEO-068`.

**Amended.** By `UNIT-734`: a cell past a full block of up to 41 members lies in the spare bytes of the same 16-byte paragraph, not in another
block. What it holds stays Unknown.

EXP-0809. The command itself is safe in every case: the order record goes to the server before the speaker is chosen (`L21302`, `L12836`). Then a word of 0 gives no reply. Any other word is used as a unit with no test that it is one: its `+0x74` is read and, unless that is 1, its virtual slot `+0x6c` is called (`L27959..L27960`). A word that is no readable address ends the program; other leftovers can end it or pass without a reply (by reading; no run).

**Amended.** EXP-0814: the word was read in ten answers and the draw was forced twice (`UNIT-987`).

**Amended.** `UNIT-1001`: words read with 4 to 13 units selected; 0 in 13 of 32.

### UNIT-723

Windows and censuses `evidence/nav/r3-rom1/q26-*.txt`.

- The text arm of message `0x91` tests the bit in the local row at the sender's number (`L24455`). Set: no line and no sound of slot 15; message `0x45f` still goes
  to the frame. A sender of 0 or an unknown one is not tested.
- The diplomacy panel shows it as the silence column, for the local Player too. `L24234` sends it with request `0x45`; the server arm stores the word & 7.
- Of the server's matrix readers found, none tests 4 alone: they test 1, 2, 3 or 7. In the client's row the census finds tests of 1, 8 and one of 4.

**Confidence.** High within the two censuses by displacement.

**Extends.** `ANIM-439`.

### UNIT-724

Windows `evidence/nav/r1-rom1/q5-*.txt`. Routines `R1531`, `R1943`, `R1532`; map `PathMap.bmp`, index 1 corridor, index 2 node.

- Both end nodes are in the list. The entry for the opposite direction holds the same list reversed.
- `R1532` calls itself for each unmarked pixel of index 1, marks the pixel at once and appends it. No code removes a mark or an appended pixel. When a branch meets
  no node, the loop goes on with the next neighbour of the earlier pixel.
- The first pixel of index 2 other than the start is appended and ends the walk. No other pixel splits a corridor.

**Confidence.** High: the three routines are read to their ends.

**Extends.** `TOWN-116`.

**Amended.** By `UNIT-733`: the walk returns after its first deeper call, so no earlier pixel is looked at again, and a walk can also end
without a node. The end nodes, the neighbour order, the marks and the kept pixels stand. See `retracted.md`.

## Structures, hidden units and a fallen hero

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-709 | ROM1: a hero lying fallen at the victory keeps halved defence `+0xbe` into town and SAVE unless an item, load step, training or effect derives him (Medium for no other derive). The next mission entry derives him (Medium). | High / Medium | ✔ promoted (amended) | [EXP-0764](../experiments/EXP-0764-rom1-misc-3/EXP-0764.md), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md), [EXP-0813](../experiments/EXP-0813-cited-asks-1b/EXP-0813.md) |
| UNIT-711 | ROM1: a mission start gives the map's structures their runtime ids in file order and inserts them in the client's object map in the same order. In one bucket the later file record is therefore visited first. | High / Medium | ✔ promoted | [EXP-0764](../experiments/EXP-0764-rom1-misc-3/EXP-0764.md) |
| UNIT-712 | ROM1: message 0x74 sets drawable `+0x18c` bit 0x80 for an actor taken off the map and clears it on return; the owner's client is cleared at once. Scripts do this by instants 16, 18, 32; entering a structure does it too. | High / Medium | ✔ promoted | [EXP-0764](../experiments/EXP-0764-rom1-misc-3/EXP-0764.md) |

### UNIT-709

Windows `evidence/nav/r12-rom1/q9-cull.txt`, `r17-rom1/q8-*.txt`, `r28-rom1/q8-*.txt`.

- The first fall halves `+0xbe` toward zero (`AI-1000`).
- The mission-end cull `R0826` treats a kept actor at `L07391..L07392`: health and mana to their maxima, stage `+0x13c` = 0, the reset `R1380`, and
  zero in `+0x5c`, `+0x64`, `+0x44`, `+0x68` and `+0x40`. It reads no stage first. It neither doubles `+0xbe` nor calls slot `+0x50`, and `R1380` writes no defence field.
- The doubling belongs to the revive `R0672` alone, and the cull clears the stage without it.
- In the town the derive `R0280` runs for him only through the sites of `UNIT-351`: a weapon attached or removed, a change of the load step (`R0451`),
  training, an effect. Without one of these the town SAVE holds the halved value.
- The next entry `R0099` posts three 0x46 records. The third (`L14419`, sender `R1192`, subcommand 3 at `L24456`) makes the server set the Player's
  autohealing number and call slot `+0x50` of every actor in his list `+0x20` (`L08635..L14421`). The derive clears and rebuilds `+0xbe`, so the full
  value is back. A LOAD of the town file ends at the same entry before the next mission.

**Confidence.** High for the cull arm, the reset and the subcommand. Medium for the time of the third record against the first server tick of the mission, and for
the absence of another derive in the town (a caller census of slot `+0x50`, `UNIT-351`).

**Extends.** `AI-1000`, `UNIT-351`, `PARTY-ENDCULL-026`.

**Amended.** EXP-0809. The town SAVE taken before any change of equipment or training holds the halved `+0xbe`. Two more ways that derive him are read. The second loop of the cull ends each effect he carries through its slot `+0x38`; an effect on a characteristic ends in a derive (`L06977`) before his stage is cleared. The settings panel, when its automatic-healing row is sent (`L21862`), makes the server derive every actor of the Player. The sender `R1192` has three callers: the key in a mission, that panel and the mission entry. Entry into the town is none of them.

**Amended.** EXP-0813. The settings panel derives nobody in a town. The server arm `L00565` starts with a test of `[L00004]` and leaves without any store when the word is 0. Five direct dword stores into that word exist: the constructor `L07318`, the mission end `L16383` and `L18252` store 0; the map load `L00978` and the LOAD of a session with a map (`L12540`) store the map. So with no map running the three records that OK sends (`L24411`, `L16845`, `L21862`) are dropped, and the panel leaves the halved `+0xbe` as it is. In a mission the same record derives every actor of the Player. High: the arm is read whole and the stores are counted.

### UNIT-711

Windows `evidence/nav/r29-rom1/q18-*.txt`.

- `R0489` walks the type-4 records from the first to the last. Each Building goes through `R1337`: it is added at the tail of the server's list (`L18981`, `L18982`) and gets the lowest free id
  (`R0936`). In a new session these ids follow one another (`SAV-ID-015`: 2 to 19 after the hero's 1).
- At the entry `L03114` announces the player's own actor, then the actors on the map, then those on the dead list, and last the structures. It walks the structure list from its head (`L14621`, `L14622`).
- The client puts a new structure at the head of its bucket (`L23726..L16313`). The buckets are visited in ascending order, each from its head (`ANIM-449`).
- So of two structures in one bucket the one that stands earlier in the file is visited last, and its light stays on a shared vertex.
- After a LOAD the order is that of the restored list; it was not read here.

**Confidence.** High for the loader, the list and the announcement. Medium that ids rise without a gap in a later mission of one session: ids freed earlier are used again.

**Unknown.** Nothing the question asks.

**Extends.** `ANIM-449`, `SAV-ID-015`, `TERR-LIGHT-288`.

### UNIT-712

Windows `evidence/nav/r20-rom1/q19-*.txt`, `r21-rom1/q19-send.txt`; censuses `r22-rom1/q19-2f6.txt`, `q19-4c.txt`; hydra bodies of `R0121`, `R0122`, `R0123` agree with `TRIG-OFFMAP-041`.

- Client arm `L24457`: a nonzero dword at record `+0x0e` sets the bit (`L03220`), 0 clears it (`L03221`).
- The sender is `R0623`. It is called with 0x74 in four places:

| Site | Value | Receiver |
|---|---|---|
| `R0121`, off the map | 1, then 0 | all, then the actor's owner |
| `R0122`, `R0123`, on the map again | 0 | all |
| `R0059`, full announcement, when `+0x4c` bit 3 is set (`L24458`) | 1 | the Player addressed |

- `R0121` is called by a unit that enters a structure (`R2071`), by the instant dispatcher `R0262` (instants 16 and 18) and by `R2073` (instant 32, a whole group).
- So the state is "off the map", not invisible and not dead. In the campaign it is every unit or group that a script removes: `TRIG-OFFMAP-041` and `TRIG-MAPGROUP-043` list the uses.
- The bit only moves the drawable to the lower plane (`ANIM-330`) and off the minimap (`ANIM-157`).

**Confidence.** High for the arm, the four sites and the callers. Medium for "every unit": the counts by mission are those of the two trigger claims and were not made again.

**Unknown.** Nothing the question asks.

**Extends.** `ANIM-157`, `ANIM-330`, `UNIT-248`, `TRIG-OFFMAP-041`, `TRIG-MAPGROUP-043`.

## Unit number of a made actor, #summon placement, a body raised by poison, two drawable fields (EXP-0763)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-697 | ROM1: the map spawner stores actor `+0x08`; heap and constructor leave it. 33 saved made heroes hold 0. That no other maker stores it, so hired and summoned actors keep leftovers, is Medium. A carried person keeps his number. | High / Medium | ✔ promoted (amended) | [EXP-0763](../experiments/EXP-0763-rom1-orders-3/EXP-0763.md) |
| UNIT-698 | ROM1: `#summon` places each creature by the hero: 6 random cells from -1 to +2 on each axis, then the 3 by 3 square. With no free cell the creature is deleted without a message (Medium). Mode 1 makes a Humans row a player character. | High / Medium | ✔ promoted | [EXP-0763](../experiments/EXP-0763-rom1-orders-3/EXP-0763.md) |
| UNIT-699 | ROM1: poison with a protection above 100 can raise a dying body above 0 without the reset of a heal. The body keeps its dying mark and halved speed; action and state are 0, the pending order stays, and the next tick runs it (Medium). | High / Medium | ✔ promoted | [EXP-0763](../experiments/EXP-0763-rom1-orders-3/EXP-0763.md) |
| UNIT-700 | ROM1: a structure drawable starts with phase `+0x70` 0 at mission start and after LOAD, because the client builds it from a server message each time. Only the step `R1839` writes it later; while `+0x78` is not 0 the phase waits. | High / Medium | ✔ promoted | [EXP-0763](../experiments/EXP-0763-rom1-orders-3/EXP-0763.md) |
| UNIT-701 | ROM1: a unit drawable's health maximum has no guard. Its creation message stores the actor's own value or the class row's. With 0 the bar pass divides by zero; below 0 the bar length is negative. No shipped case is known (Medium). | High / Medium | ✔ promoted | [EXP-0763](../experiments/EXP-0763-rom1-orders-3/EXP-0763.md) |

### UNIT-697

Windows `evidence/nav/r1/q2-*.txt`, `r2/q2-*.txt`, `r3/q2-token-ser.txt`; table `evidence/census/actor-number.tsv`.

- Constructor. The Token constructor `R0923` and its clear `R1624` store `+4`, `+0x14`, `+0x18` and `+0x1c`. They leave `+0x08`. The actor constructors
  add no store of it.
- Heap. `R1147` goes through `R0747`, `R0722` and `R0748` to the heap import with flags 0 (`L20387`). The block is not zeroed.
- Makers. The spawner stores the record's number (`L06792`, window `r6/q2-spawn.txt`). The `#summon` body `R0066` was read (`r3/q7-summon.txt`). The
  hero, join, hire and Ghost makers were not read in a window of this experiment.
- LOAD. The Token serializer `R0950` writes and reads the dword (`L09179`), so a save keeps it.
- Saves. 26 original-authored files (authorship by SHA-256, `EXP-0321`), 71 records of actors a human Player owns. Danath 22, Fergard 2, Naira 2 and
  Reniesta 7 records hold 0. Brian holds 6 (3 records), Witch 21 (4), Sarindar 136 and his three escorts 137 to 139 (7 each), three men of type 3
  hold 64 to 66.
- Result. A carried person can have the same number as a unit of the next map. This is one source of the equal numbers that `UNIT-BIND-131` resolves.

**Confidence.** High for the constructor, the allocator, the spawner's store and the saved values. Medium for "only the spawner": the makers above were not
read, and no census of `+0x08` stores was made. Medium for 0 as the usual value: it is what the heap gave in these saves, not a rule of the code.

**Unknown.** The value in a hired man and in a summoned creature: no record of one was identified. Run: any mission with a hire, SAVE, read the dword.

**Extends.** `MAGIC-413` (the same allocator), `AI-1601`, `TRIG-TARGETID-032`, `UNIT-BIND-131`.

**Amended.** By `UNIT-735`: equal numbers exist on ten campaign maps, and no trigger names one. By `SAV-1963`: 15 siege units of the human Player in
three saves (original authorship Medium), hired by their type (Medium), hold leftover numbers, 13 of them nonzero.

### UNIT-698

Windows `evidence/nav/r3/q7-*.txt`.

- Class. `R0066` builds a Units row by name. With type word 0 it builds a Humans row by name with the mode. If this fails too, it returns nothing.
- Placing. In a mission it calls `R1145` with the cell of the passed actor and size 3.
- Tries. The limit is 3 * 3 / 2 + 1 = 5 and the loop runs while the counter is not above it: 6 tries. Each cell is centre - 1 + a random 0..3 on both
  axes (`R0861` includes its argument). `R1287` tests whether the creature fits.
- Fallback. All cells from -1 to +1 on both axes, x outside, y inside. The first that fits is taken.
- No cell. `R1145` returns 0 and `R0066` deletes the creature. It sends nothing; the command goes on with the next one.
- Mode 1. It matters only for a Humans row. The type word becomes 0x21 plus the sex bit, or 0x23 plus the sex bit for a mage (`L03163..L24459`),
  and a 0x30-byte object goes to `+0x1e4`. Mode 0 keeps the row's type and stores the sex in bit 7 of `+0x4b`.
- The owner is the owner of the passed actor. A new Group with this one member is made.

**Confidence.** High for the placement and the mode. Medium for "without a message": the callees of the delete were not read for a send.

**Unknown.** What the object at `+0x1e4` is for.

**Extends.** `MENU-106` (its Unknown), `UNIT-282`, `HERO-252`.

### UNIT-699

Windows `evidence/nav/r4/q17-*.txt`, `r5/q17-resolve2.txt`; census `r4/c-q17-reset.txt`.

- The path. The applier `R0565` handles id 8 itself. It takes minus the magnitude times (100 - protection) / 100 and subtracts it from the health
  (`L24460..L16826`). A protection above 100 turns the sign. There is no cap at the maximum.
- No reset. The reset `R0672` has two callers: the health add `R0671`, which only the Heal and Drain arms of the cast use, and `R0825`. The
  applier calls neither.
- Direct damage cannot do it. The resolver sets each protected term below 0 to 0 and the sum to 0 at least (`R0265`), so `R0564` never adds health.
- Afterwards. The dying tick has stored 0 in state `+0x50` and action `+0x54`. The stage `+0x13c` stays 1, `+0xbe` stays halved, and the countdown
  `+0x6c` keeps its rest. The order object was not touched.
- The next tick tests only health above 0 (`L04385`) and runs the executor. If health falls to 0 again, the stage is already 1: no second
  start of the dying state, and the old countdown goes on.

**Confidence.** High for the applier, the resolver and the callers. Medium for the later state: it is composed from two routines and was not run, and the other
readers of the stage byte were only listed.

**Unknown.** Whether shipped equipment brings a protection above 100. Run: a unit with protection from Water above 100 at health -3 in a Poison Cloud; read `+0x94`,
`+0x13c`, `+0x54` and `+0xbe` on each tick.

**Extends.** `UNIT-581`, `ANIM-074`, `MAGIC-464`.

### UNIT-700

Windows `evidence/nav/r4/q23-*.txt`, `r5/q23-*.txt`, `r3/q14-ctor.txt`; censuses `r4/c-q23-70.txt`, `r4/c-q23-made.txt`.

- Constructors. `R1842` calls `L03225`, and that one calls the base `R1652`, which stores 0 (`L17354`).
- Creation. The three construction sites (`L22581`, `L24461`, `L16310`) are in one arm of the message dispatcher `R0509`. The arm fills number, health,
  maximum, position, owner and class. It does not touch `+0x70`.
- LOAD. The client file holds no structure phase. The structures come through the same messages.
- The step. `R1839` stores (phase + 1) mod the class's timeline length when that length is not 0 and `+0x78` is 0 (`L24462`).
- Other stores of `+0x70` in client drawable code belong to units, projectiles, the copy constructor and two ten-value setters. No call of them for a
  structure was found.

**Confidence.** High for the constructors, the creation arm and the step. Medium for "only": the census lists stores by offset, and the class of
each object was judged from its routine.

**Unknown.** Nothing the question asks.

**Extends.** `TERR-STRUCT-102`, `UNIT-560`.

### UNIT-701

Windows `evidence/nav/r4/q24-*.txt`, `r5/q24-*.txt`; censuses `r4/c-q24-100.txt`, `r4/c-q24-96.txt`.

- Bar pass. `R1106` divides (width x health) by the signed word `+0x100` with no test (`L24463`). The mana row below it is tested.
- Order at creation. The base constructor stores 0. For a class of 0x40 and above `R0590` stores the prototype's maximum. On difficulty 1 it multiplies
  by 0.66, on the third step by 1.5, and cuts to a whole number. Then message bit 0x1000 stores the actor's `+0x96` (`L22562`). All of it
  happens in one arm, before the unit can be drawn.
- Who sends the bit. The sender clears it for a monster of another Player, except types 0x1a, 0x1b and 0x45. A Human keeps it for every receiver.
- Server value. `R0280` computes the maximum of a person from Body and stores it with no lower limit. Body 0 gives 0 and skips the rest (`L03889`).
- A structure is guarded: a class maximum of 0 becomes 1000 (`L06412`).

**Confidence.** High for the division, the stores and the order. Medium that no shipped unit gets there: the rows and the equipment sums were not
computed here.

**Unknown.** Whether an item or a cheat can bring a living person's maximum to 0. Run: lower Body to 0 on a living unit, select it, and record the fault address.

**Extends.** `TERR-227` (its Unknown), `UNIT-343`, `UNIT-268`, `HERO-HP-005`.

## The dead end of a world-map route walk and the cell behind the speaker list (EXP-0766)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-733 | ROM1 world-map route: a walk always returns 0, so it follows one chain and never goes back to try another neighbour. A dead end keeps its pixels in the list and the next walk from the node appends to them. | High | ✔ promoted | [EXP-0766](../experiments/EXP-0766-rom1-route-leftovers/) |
| UNIT-734 | ROM1 speaker chooser: the cell read at a draw of 32767 lies in the spare bytes of the list's own heap paragraph (lists up to 41); chooser and pool never write it. Its value, left by an earlier owner, is Unknown. | High / Unknown | ✔ promoted (amended) | [EXP-0766](../experiments/EXP-0766-rom1-route-leftovers/), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |

### UNIT-733

Windows `evidence/nav/r1-rom1/q1-*.txt`, `evidence/nav/r2-rom1/q1-build-2.txt`; run on the shipped map `evidence/census/routewalk.txt` (`routewalk.py`).

- Walk `R1532`. All its paths meet at `L24474` and leave with 0 (`L24475`). The paths are: no free neighbour, a node pixel appended, and a deeper call that
  came back.
- The call inside the walk is followed by a test of that value and a jump to the same exit (`L24472..L24473`). The code that would go on with the next
  neighbour (`L24476..L24477`) stands behind the test and never runs.
- So one walk takes the first free pixel in the scan order at each step. It ends at a node pixel other than the start, or where no free neighbour is left.
- Builder `R1943` does not read the returned value. It takes the count of the list after the walk (`L24478..L24479`):

| Count and last point | What the builder does |
|---|---|
| 1 | goes to the next start node |
| above 1, last point is a node, its slot is empty | stores the segment and its reverse, resets the list to the start node, walks again from the start node |
| above 1, last point is no node, or the slot is filled | stores nothing, keeps the list, walks again from the start node |

- "Again" is the test `count > 1` at `L24480..L24481`, with the count taken before the reset. The list is reset only at `L24482`, behind a stored segment.
- Marks are never cleared between walks or start nodes. The pixels behind a junction of a dead end can be reached only by a later walk that starts elsewhere.
- A walk that adds nothing to a kept list would repeat without an end. It does not happen on the shipped map.
- Shipped `PathMap.bmp` (one file in RU and EN): 81 nodes, 173 walks, 90 segments, 2 dead ends. Both dead ends are followed by a walk that finds a node, so 2 stored
  segments hold a gap: node (180,193) to (183,212), 23 points, 3 of them from the dead end; node (210,170) to (240,163), 64 points, 31 of them from the dead end.

**Confidence.** High: the walk, the builder and its loop are read to their ends. The counts are those of a program that follows the instructions, not of a run of the
original; `EXP-0194` got the same two gaps with another program.

**Unknown.** Nothing the question asks.

**Amends.** `UNIT-724` (its clause that the walk goes on with the next neighbour). **Extends.** `TOWN-116`, `TOWN-141`, `TOWN-144`.

### UNIT-734

Windows `evidence/nav/r3-rom1/q2-*.txt`, `evidence/nav/r4-rom1/q2-*.txt`, `evidence/nav/r5-rom1/q2-release.txt`, `evidence/nav/r17-rom1/q2-*.txt`; append `L24454` read in `UNIT-722`.

- The value `UNIT-722` leaves open is the dword at `data + 4 * count`, returned as the speaking unit when `rand()` gives 32767 (1 of 32768 draws). At every other draw
  the cell is not read.
- The list block comes from `R0747`, `R0722`, `R0748` and `R1567`. The last rounds the size up to 16 bytes. A size of at most 0x1e0 goes to the small-block
  pool `R1568`.
- Capacities 1, 5, 9 and so on up to 41 need 16k + 4 bytes. The paragraph then holds 12 spare bytes, and the cell behind a full block is the first of them. So it
  does not reach another block. With free capacity the cell lies in the block itself.
- The append clears and writes only cells below the new count. The pool writes its page header on allocation and on release (`R1568..L24483`, `L08173..L24484`,
  `L21486..L24485`), its first 0x100 bytes, and no byte of the data.
- So the cell holds what an earlier owner of the same paragraph wrote at that offset, or 0 when no owner wrote there since the page came from the system.

**Confidence.** High for the place of the cell and for "not written". Unknown for the value: it depends on the allocations before the click.

**Unknown.** The leftover word. The history of the heap decides it. Run: EN original, mission 1, one selected hero; read the word behind the list at `L24486`.

**Amends.** `UNIT-722` ("outside the block" is outside the requested size, not outside the paragraph). **Extends.** `VIDEO-068`, `SAV-HUMALLOC-504`.

**Amended.** EXP-0809. What follows from each value is in `UNIT-722`.

## Numbers of carried persons on the campaign maps (EXP-0766)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-735 | ROM1 campaign maps: no trigger names a unit number that a person carried in could hold (6, 151, 245, 443; or 0). Only 120.alm has such nodes, two for unit 151, and no trigger uses them. Who is carried is Medium. | High / Medium | ✔ promoted | [EXP-0766](../experiments/EXP-0766-rom1-route-leftovers/) |

### UNIT-735

Table `evidence/census/carried-numbers.txt` (`corpus.py numbers`), both install roots. Population: the 28 maps of `scenario.res`, 2,333 unit records, all action and
condition nodes (1,465 in RU, 1,467 in EN), 415 and 417 triggers. The loose `.alm` files of the install directories are not campaign maps and were not read.

- Persons who can be carried, by `HERO-JOIN-120`: the person of 40.alm (number 6, Brian), of 70.alm (151), of 100.alm (245), of 140.alm (443), and the town companion of mission
  30, who has no map number. Numbers of a primary hero and of the town companion were 0 in every save read (`UNIT-697`).
- Map records with the same number on another map:

| Number | Later maps, owner slot of the map unit | Earlier maps |
|---|---|---|
| 6 | 80 (4), 101 (2), 110 (2) | 20 (2), 31 (3) |
| 151 | 90 (4), 100 (6), 120 (5), 131 (4), 140 (2), 150 (3), 151 (3) | 60 (3) |
| 245 | 131 (4), 151 (3) | 50 (2) |
| 443 | none | none |

- Nodes that name one of them outside the person's own map: 120.alm action 3 (instant 16) and action 9 (instant 17), both unit 151. No trigger holds either action.
- Every number below 10001 that a node names exists on its map, no map has a unit 0, no map has one number twice, and no node names unit 0. The EN 100.alm has two
  conditions and two triggers more than the RU one; among the nodes that name one of these numbers the only difference is EN condition 44, for unit 245, which no trigger
  uses.
- A script group reference holds a Group number, not a unit number. `SAV-1340` covers it.
- If a script did name one, the map unit would win. The binder reads each Player's list after the world list, in Player order, and the last entry stays
  (`UNIT-BIND-131`). The carried person is in Player 1's list; every map unit above has an owner slot of 2 or more.

**Confidence.** High for the counts. Medium for the list of carried persons, taken from `HERO-JOIN-120`, and for the numbers 151, 245 and 443: only 6 was seen in a save after
the join.

**Unknown.** The loot and spell records of a map also name units by number (`ALM-T9BIND-334`); they were not searched. A hired man can hold any number (`SAV-1963`).

**Amends.** `UNIT-697` (its Result: the equal numbers exist, no trigger uses one). **Extends.** `UNIT-BIND-131`, `HERO-JOIN-120`.

## Wide placement on a taken cell and a summoned hero (EXP-0767)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-740 | ROM1 wide unit placed on a taken cell: the cells before it in row order keep the unit; the taken cell and all later ones never get it. The occupy undoes nothing. The next cell crossing or removal clears them, up to the first empty slot. | High / Medium | ✔ promoted (amended) | [EXP-0767](../experiments/EXP-0767-rom1-client-routes/EXP-0767.md), [EXP-0807](../experiments/EXP-0807-gaps-fight/EXP-0807.md) |
| UNIT-741 | ROM1 `#summon hero <name>`: the creature of that name, else a Human in hero mode: class 0x21 or 0x22, for a mage 0x23 or 0x24, with his row's equipment. He belongs to the caller's Player and passes the end-of-mission cull. | High / Medium | ✔ promoted (amended) | [EXP-0767](../experiments/EXP-0767-rom1-client-routes/EXP-0767.md), [EXP-0815](../experiments/EXP-0815-cited-asks-1c/EXP-0815.md) |

### UNIT-740

Windows `evidence/nav/r2-rom1/q7-*.txt`.

- `R0050` calls `R0458` for each cell, rows from y, inside a row from x. The first refusal returns 0 (`L07114..L16731`) and no cell is released. The position and the mover's copy of it are already stored.
- `R0458` refuses when the slot of the unit's layer (`+4` ground, `+8` air) holds anything (`L02040`, `L02041`), its own pointer included.
- Release loops in the same order: the cell crossing `R0047` (`L07905..L07906`), the removal `R0865`, the relocation `R0049`. Each stops at the first cell whose slot is empty.
- `R0057` tests for nonzero only. So the loop clears the unit's cells, then also the slot of the unit that held the taken cell, and goes on through further taken cells.
- If another unit's release has emptied one of the unit's own cells first, the loop stops there and the later cells keep a stale pointer until some release covers them.

**Confidence.** High for the order, the refusal and the releases. Medium for the stale pointer, a composition of read branches with no run.

**Unknown.** Later cleanup by callers farther up the stack.

**Extends.** `AI-1298`, `MOVE-156`, `MOVE-088`, `MOVE-089`, `AI-387`.

**Amended.** EXP-0807. High for local failure handling at all six direct call sites. R1145 and the tail at L07127 return the result. L07101, R0047 and R0039 continue without testing it. R1055 records failure and still runs its standing and notification calls. Zero sites directly undo the prefix.

### UNIT-741

Windows `evidence/nav/r2-rom1/q11-*.txt`.

- The arm `L22387..L22394` sets the hero flag and the count 1 when the text begins with `hero`, cuts five characters and calls `R0066` with the caller's hero.
- `R0066` first tries the creature constructor `R0501`. Only when it leaves class word 0 it builds a Human by `R0497(name, 1, 0)`. Without `hero` the mode is 0 and the class is the row's `typeID`.
- Class in mode 1 (`L03163..L03165`): 0x21 plus the sex number, or 0x23 plus it when the unit has mana (`actor+0x4c` bit 2). He also gets the skill object `+0x1e4`.
- Equipment: the third argument is 0, so the ten equipment cells of his Humans row are worn. A name beginning with `Hero` wears nothing (`ITEM-203`). A name with no row keeps the constructor's defaults and no equipment (`HERO-163`).
- Owner: the Player of the caller's hero (`L24504..L24505`). He enters that Player's list and a new Group of his own with order Stand Ground. He stands on a free cell within 3 of the caller's hero. `Player+0x34`, the main hero, is not changed.
- Afterwards: `R0826` keeps classes 0x21 to 0x3f (`L07389..L24506`), and the client gives classes 0x20 to 0x3f the party bit (`L03166..L11017`). So he stays with the party on the next map. A figure built without `hero` is dropped by the same test.

**Confidence.** High for the constructor's arguments, the class, the owner and the two tests. Medium for the next map, a composition with no run.

**Unknown.** Closed by EXP-0815, below.

**Amends.** `HERO-253` (a creation path that reaches the hero arm). **Extends.** `MENU-106`, `HERO-252`, `PARTY-ENDCULL-026`, `ANIM-106`.

**Amended.** EXP-0815. A bare `#summon hero` has an empty name. No creature is built for it, so `R0656` compares it with the Humans rows, and row 2 of the installed table, empty in RU and EN, is equal. `R0657` then reads the numbers of that row through a null pointer, and the program ends (Medium: `UNIT-795`, no run). A name that no row has makes a person with the constructor's own values and no message.

## The coordinate check, the Outpost question and the unused sight stamps (EXP-0771)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-758 | ROM1 map-object check `L24687` has no call found, so no path that shows its report was found (Medium: indirect calls). The report is a message with number, X, Y, player and picture; that it is a modal box is Medium. | High / Medium | ● active | [EXP-0771](../experiments/EXP-0771-mission-screen/) |
| UNIT-759 | ROM1: "Outpost" (slot `+0x38`) is asked in one place found (Medium), instant 31: each Outpost of group p0 gets the countdown p1 for its Group's next return. No map among the 38 of the English install holds this instant. | High / Medium | ● active | [EXP-0771](../experiments/EXP-0771-mission-screen/) |
| UNIT-760 | ROM1: the stamps `R0409`, `R0410` put a Player's mask on a disc of the 256x256 grid at the start of the sight object. No live path reaches them, and no reader of that grid was found (both Medium). | High / Medium | ● active | [EXP-0771](../experiments/EXP-0771-mission-screen/) |

### UNIT-758

Windows `evidence/nav/q2-*.txt`; indirect calls `evidence/scan/slot-0c.tsv`.

- Gate. Bit 0 of `campaign+0x3dc` must be set: a mission runs. It is no debug switch.
- Limits, in 1/256 cells, W and H the map's sides from `[object+0xe0]+0x84/+0x88`:

| Field | Reported when |
|---|---|
| X `+0x08`, Y `+0x0c` | below 0x700, or at least (W-7) x 256, (H-7) x 256 |
| picture `+0x20` | below 0 or above 0x100 |
| offsets `+0x88`, `+0x8c` | below -0x100, or at least (W-8) x 256, (H-8) x 256 |

- One body stands in all nine tables, so the limits are the same for every class. The tables hold it at `L24688`, `L24689`, `L24690`, `L24691`, `L24692`, `L24693`,
  `L24694`, `L24695` and `L24696`.
- Report. A line in English at `L24697` with an oath, "Invalid GameObject", the number, X and Y in cells, the player and the picture. It goes to `R0517`, the program object's
  message slot `+0x94`. Then the routine returns, and nothing stops the mission.
- Calls. No direct call exists. 51 indirect calls use slot `+0x0c`. Seven push no argument within the 12 instructions before: five act on the object at `campaign+0x548`, two lie in library
  code. The others pass arguments, which this check does not take.

**Confidence.** High for the limits, the nine tables and the absence of a direct call. Medium that no path calls it (receivers by context, not by data flow) and that the report is a
modal box (the slot's body was not read).

**Unknown.** Nothing the question asks.

### UNIT-759

Windows `evidence/nav/q10-*.txt`; indirect calls `evidence/scan/slot-38.tsv`.

- The arm. Entry 31 of the instant table `L00566` is `L24698`, which calls `R0169`. This is its only direct call.
- The walk. It goes through the list at `[[L00285]+0x14]`, the container whose members get the structure pass (`SAV-1429`, `MISSION-113`). A member that answers 1 is an Outpost
  (`UNIT-376`). When its Group number `+0x80` equals p0, the dword p1 goes to `+0x88`. There is no owner test, no stop at the first hit and no bound on p1.
- Effect. `+0x88` is the countdown to the return of the Group (`MISSION-113`). It does not move while the Group has a member. So the value waits, and for p1 of 0 or more the next
  return comes p1 + 1 passes after the Group is empty (a negative p1 returns at the first empty pass); at a running countdown it replaces the rest. The return reloads `+0x88` from
  `+0x84` (120). So the instant changes one return.
- Other calls through `+0x38`. 122 indirect calls use the slot, ten of them without an argument. Of the other nine, seven act on file, stream, music and resource
  objects, one on a control (`L24699`) and one on a drawable of the client's map view (`L24700`). The
  slot of an actor (item equip) takes arguments. No draw, damage or save routine was found to ask a building.
- Who meets it. Map load makes Outposts only when `[L00285]+0x0c` is not 0 (`MISSION-112`). Instant 31 occurs in none of the 38 maps of the English install (`EXP-0080`,
  `evidence/vocab.txt`); the Russian maps were not counted.

**Confidence.** High for the arm, the walk and the store. Medium for the one place: receivers of the other calls were judged by their context. High for the delay as arithmetic of
`L12568`; no run observed it.

**Unknown.** Nothing the question asks. Run that shows it: a map with a trigger that fires instant 31 with (group, 10), hosted; kill the Group and count the passes to its return.

**Amends.** `TRIG-ACTIONWRITE-135` (its Unknown on the payload class and the call's target), `MISSION-113` (its Unknown on instant 31). **Extends.** `UNIT-376`, `MISSION-112`.

### UNIT-760

Windows `evidence/nav/q11-*.txt`. The subject is sight; the claim stands in this ledger because of the reserved range.

- Reach. `L24701` is called at `L24702`, inside `L24703`. `L24703`, `L24704` (which holds a copy of the same loop) and `L24705` have no direct call, and their addresses
  stand in no dword of the image. The four routines below them are called directly only from there: `L24706`, `L21041`, `R0409`, `R0410`.
- What it would write. The grid is the 256x256 plane of words at the start of the sight object (`+0x00000`, `TERR-SIGHT-115`), cleared first (128 KiB). For each actor the word
  `[Player]+0x2c` is OR-ed into every cell whose squared distance is below (radius+1) squared. The radius is the byte `+0x08` of `[actor+0x154]`, the centre the word `+0x02` of
  `[actor+0x10]`.
- `L24706` takes the plain stamp when the radius is below 8 or the disc lies inside the grid, and the clipped stamp otherwise.
- The flag. `actor+0x54` becomes 1 when `R0040` returns 0, that is when the actor does not stand at the centre of a cell. `+0x54` is the action word of the live order machine
  (`AI-982`), not a sight flag.
- Readers. The live users of the sight object are `R0114`, `R0172` and `R0110`. They use its byte map and its line-of-sight planes, not this plane.

**Confidence.** High for the bodies and for the absence of direct calls and whole-dword pointers. Medium for "no live path" (a computed address was not excluded) and for "no reader": an
access at offset 0 has no displacement to search for, so only the users of the object were followed.

**Unknown.** Nothing the question asks.

**Extends.** `TERR-SIGHT-115`. It closes the item on the two stamps in the list of open points of `claims/ai.md`.

## Authored words of a placed Human, and the list of a Player (EXP-0773)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-764 | ROM1 placed Human: stock record and gear, a derive, then the map's nonzero defence, absorption and skills replace them. The bag is last: a worn weapon derives and drops them; armour adds its block less the replaced one's, or derives too. | High | ✔ promoted | [EXP-0773](../experiments/EXP-0773-left-rows-1/) |
| UNIT-765 | ROM1: a leaving player takes every unit of his list off the map; only his hero is written to a file. A fallen unit leaves the list at the pass after its teardown; a raised Ghost joins its caster's list, and the raise gives it no timer. | High / Medium | ✔ promoted (amended) | [EXP-0773](../experiments/EXP-0773-left-rows-1/), [EXP-0830](../experiments/EXP-0830-leaves-price/EXP-0830.md) |

### UNIT-764

Windows `evidence/nav/r3-rom1/q14-*.txt` and `evidence/nav/r4-rom1/q14-*.txt`.

1. Constructor `R0656`. It finds the stock record by name, reads the attributes and skills from it (`L03160`) and puts on its up to ten items: item 0
   as weapon, item 1 as shield, the rest as armour, each through `vt+0x3c` (`L24787..L24788`). It ends with a derive (`L04444`).
2. Spawner `R0151`. The map's nonzero Body, Reaction, Mind and Spirit replace the words, then it derives again (`L04446`). After that come health and
   mana when they are not -1, and each nonzero byte of defence, absorption, the protections and the skills. These are stores, not sums, so they
   replace what the stock record and its gear gave.
3. The map's bags, `R0461`, after all units stand (`UNIT-PLACEFRONTIER-099`).

The bag entry has a unit id at `+0x3c`.

| Entry | Item's word at `+0x28` | What happens |
|---|---|---|
| no unit id | not read | the item goes to a new pack, and the pack with the gold `+0x48` becomes a sack on the entry's cell (`L24789..L24790`, `L17573..L02084`) |
| unit id | 0 | `R0929` puts the item into the unit's pack (`L04683`); no derive, so the authored words stay |
| unit id | not 0 | `vt+0x3c` puts it on (`L04684`); the piece it replaces goes to the pack (`L21848`) |

- A weapon put on derives the Human (`L04009`). The derive clears defence, absorption and the protections, counts them again and restores the base
  skills (`UNIT-321`, `UNIT-352`). The authored values are gone.
- Armour or a shield adds its block twice: to the modifier block `+0xfe`, which a derive counts from, and to the live block `+0xbe`, the word that stands (`L04732`,
  `L04734`; shield `L04733`, `L04735`). A piece already in the slot is removed first (`L04719`, `R0851`; shield `L17285`, `R0852`) and its block is
  subtracted from both, here from the authored value (`L24791`, `L24792`).
- Three things on this route derive, and then the authored values are dropped as a weapon drops them:
  - the whole number load / capacity changes when a piece goes on or off (`R0451`, `L08234`);
  - the piece put on or taken off carries an effect of its own: `R0855` and `R0854` run it, and `R0843` ends in the derive (`L06977`, `ITEM-EFFARM-146`). An
    effect of a bag entry has spell id 0 (`L24793`, `L19193..L05023`), so it goes there; the ids 8, 0xc and 0x11 have arms of their own when put on;
  - a shield takes a two-handed weapon off the hand (`L20723..L04713`), and the weapon's removal derives (`L04200`).

**Confidence.** High: each step is a named instruction, and the order of the three stages follows from the one caller.

**Unknown.** Whether a shipped map has a record with these bytes and a weapon in the bag of the same unit; the maps were not counted.

**Extends.** `UNIT-321`, `UNIT-351`, `UNIT-352`, `UNIT-PLACEFRONTIER-099`, `ITEM-ARMFOLD-033`, `ITEM-EFFARM-146`.

### UNIT-765

Windows `evidence/nav/r3-rom1/q23-*.txt`. The claim is about sessions but stands here with the list it describes.

- The list is `Player+0x20`. Two routines unlink from it: the retiring `R2059` (`L19931`) and the hand-over to another Player `R0064`
  (`L07375`), which appends to the new owner's list.
- Leaving. The end of the connection exports the hero (`L17931`) and stores the full tick in `Player+0x50` (`L16797`). The pass `R1132` takes a Player with
  `+0x3d` set at a later full tick. For each unit of the list it frees the cells, unlinks it from the list of units on the map, sets owner 0
  and health -50 (`L19936..L19937`). Then it empties the groups and deletes the Player with his list (`L24794`, `L24795`).
- So hired men and Ghosts vanish with him, and none becomes a body: no unit is put on the dead list there. The export writes one unit, the hero
  `Player+0x34`, with his things (`PARTY-CARRY-005`).
- A fallen unit. Until the teardown it stays in the list, so a leaving player takes it too. The pass after the teardown unlinks it from its group, from
  this list and from the map list and puts it on the dead list (`L12370..L01927`). A body therefore stays when its player leaves.
- Control Spirit. The Ghost gets the caster's Player as owner, goes to the tail of his list and into a new group of its own (`L16998..L16261`). The arm
  sets no time and gives no effect. The Ghost goes like any unit: by death, or with its player. The body it came from is on the dead list and in no
  Player's list.

**Confidence.** High for the pass, the retiring, the raise and the export. Medium that the list has no other unlinking: the calls of the unlink routine were
followed by the register that holds the list.

**Unknown.** Whether the memory of the units taken off is ever freed; no free was met in the pass. Whether the tick of a Ghost ends it: that tick was not read.

**Extends.** `SESS-248`, `MAGIC-219`, `MAGIC-249`, `AI-719`, `PARTY-CARRY-005`.

**Amended.** `AI-1896` closes the first Unknown. The pass and the Player's end free only list nodes (`R2282`, `R0251`); the objects of the units taken off are not freed there. An order or a missile that holds one therefore keeps a valid pointer.

## The rows that differ between the editions, and a class without a row (EXP-0774)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-772 | ROM1 EN and RU `data.bin` differ in 16 bytes, all in nine Humans rows: `typeID` in 8, `face` in 4, four skills of `M120_BrigandChief` (99 EN, 0 RU). By definition id they reach 5 units of mission 41 and 1 of mission 120. | High / Medium | ● active | [EXP-0774](../experiments/EXP-0774-rom1-runs-5/EXP-0774.md) |
| UNIT-773 | ROM1 class 200 falls back to empty row 0. The type-zero unit is skipped with a numbered warning sent to the map for 10000 ms at the head of the queue. | High / Unknown | ● active (amended) | [EXP-0774](../experiments/EXP-0774-rom1-runs-5/EXP-0774.md), [EXP-0812](../experiments/EXP-0812-rom1-runs-6/EXP-0812.md), [EXP-0822](../experiments/EXP-0822-unknown-rows/EXP-0822.md) |

### UNIT-772

Tables `evidence/tables/humans-en-ru.tsv`, `placed-en.tsv`, `placed-ru.tsv`; scripts `editions.py`, `placed.py`.

- Input. `world.res:data/data.bin` of both installs, 88,327 bytes each, SHA-256 `96a10beb...` (EN) and `3b65650d...` (RU), walked with the grammar of `DAT-GRAM-003`.
  The walk reads 215 Humans rows, 210 of them with numbers. 16 bytes differ and all 16 stand in the numbers listed here.
- Slot 16, `typeID`: 3 in EN and 4 in RU in rows 54, 67, 80, 93 (`NPC10_1..4`) and 159, 162, 165, 168 (`F_Kadagan1..4`).
- Slot 17, `face`: 1 in EN and 29 in RU in rows 159, 162, 165, 168.
- Row 215, `M120_BrigandChief`: slots 11, 13, 14 and 15 (Blade, Bludgeon, Pike, Shooting) are 99 in EN and 0 in RU. Slot 12, Axe, is 99 in both.
- Placed units. In the 28 maps of `scenario.res` a type-6 record names such a row by definition id six times, the same in both installs: mission 41, units 34 and 35
  (row 159) and 64, 65, 66 (row 54); mission 120, unit 133 (row 215).
- A placement by class key takes the first row with that `typeID`. For 3, 4 and 9 that is row 3, 4 and 9 in both installs.

**Confidence.** High for the numbers and the six records. Medium that no other placed unit gets a differing row: the arm for an authored person was not followed here.

**Unknown.** Whether the chief of mission 120 fights differently in RU: which weapon he carries was not read, and only his Axe skill is equal. Hired mercenaries of
type 10 are built from the same four `NPC10_` rows (`SAV-622`); what the player sees of a type 3 against a type 4, there and in mission 41, was not read.

**Amends.** `ANIM-127`: slot 16 differs in eight rows, not four.

**Extends.** `DAT-HUMANS-008`.

### UNIT-773

Windows `evidence/nav/q12-*.txt`; table `evidence/tables/class-200-en.txt`, the same for RU; script `classkeys.py`.

- Data. None of the 56 Units rows with numbers has 200 in the low byte of slot 29. The same holds in both installs.
- Lookup. `R0495` sends a class of 0x40 or more to Units, starts at row 1 and returns 0 when none fits (`L28011`, `L28012`, `L28013`).
- Constructor. `R0501` gets the name of row 0, which is empty (`UNIT-795`: the loader reads from row 1 on and row 0 is zeroed memory). The constructor clears
  `+0x0e` (`L03174`) and takes the class setup `R0184` only for a name longer than 0 (`L14143..L00493`).
- Spawner. It finds `+0x0e` equal to 0 (`L23587`), formats a text with the unit's number, gives it to `R0422`, deletes the actor and goes to the next record
  (`L28014..L14133`).

**Confidence.** High for the data, the lookup and the three branches. The empty name of row 0 and the deletion of the creature are High in `UNIT-795`.

**Unknown.** More than one run. The on-screen time beyond the one run (between 5 s and 15 s), which agrees with the 10000 ms read. Run: EN original, map 12 of EXP-0774, a second entry, timing the line until it leaves the screen.

**Amended.** EXP-0812. Seen in play (EN, one run, map 12 of `EXP-0774`): the mission opens, the creature is not there (a member of the party that entered there stands on its cell), 46 units are there instead of 47, and a warning line at the top of the screen names the unit's number.
The line stood 5 s after the entry and was gone 10 s later.

**Amends.** `UNIT-LOAD-159`. **Extends.** `UNIT-795`.

**Amended.** ROM1 single-player unit with zero type at L23587 sends a numbered invalid-unit loading warning. Its map entry expires after more than 10000 ms at the head of the queue or can be displaced by overflow. High for this reading. See EXP-0822, question 7b. The line is an English warning, in both programs read, that names the unit number as invalid during loading.

## Runs of the original, set 4 (EXP-0768)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-747 | EN run: `#summon hero` with `F_Kadagan` and with `M141_MageTooth` makes persons of drawn classes 0x22 and 0x24. SAVE and LOAD keep figure, class, place and health. | Medium | ✔ promoted | [EXP-0768](../experiments/EXP-0768-rom1-runs-4/EXP-0768.md) |
| UNIT-749 | EN run: the five skill words at `+0xaa` of two placed persons of mission 41 held 70 five times (unit 38) and 50 five times (unit 40) at the first tick and 9 s later; word 0 was 0x14. | Medium | ✔ promoted (amended) | [EXP-0768](../experiments/EXP-0768-rom1-runs-4/EXP-0768.md), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |
| UNIT-750 | EN run: a unit a script took off the map leaves nothing in its cell: no figure, no map dot, no pointer change, no id under the pointer. An attack order there goes out as a move and the hero walks onto the cell. | Medium | ✔ promoted | [EXP-0768](../experiments/EXP-0768-rom1-runs-4/EXP-0768.md) |

### UNIT-747

Launch 6, mission 10. Rows Q24 of `evidence/runs/readings-a.tsv`.

- Before the SAVE and after the LOAD: type 0x22 with health 70 at 16,67 and type 0x24 with health 163 at 18,66. The pictures of the two moments show the same figures.
- A creature is made by `#summon <count> <catalogue name>`: `Bat_Sonic.4` and `Squirrel.4` worked, `Squirrel.1`, `Bat_Sonic.1` and
  `Bat` made nothing.

**Confidence.** Medium: two of the persons, one run.

### UNIT-749

Launch 4, mission 41, both of drawn class 0x18 with maximum health 31. Row Q28 of `evidence/runs/readings-a.tsv`. The mission was entered by writing the mission
word and start cell.

- The six words at `+0xa8`: 0x14, then five times 0x46 for unit 38; 0x14, then five times 0x32 for unit 40. The five words after
  word 0 hold the value.

**Confidence.** Medium: two persons, one run.

**Amended.** EXP-0809. The lone 3 of mission 110: a creature keeps it, a person holds it until his first derive (`UNIT-787`).

### UNIT-750

Launch 4, mission 60, units 168 at 84,107 and 70 at 16,23. Rows Q35 of `evidence/runs/readings-a.tsv`. The mission was entered by writing the mission word and
start cell. Party from a save the original wrote after loading a save of another program; party values are not facts of the original.

- Neither unit is in the server's actor list after the start trigger.
- The cell in sight, and the cell explored but out of sight: nothing is drawn. The view's hovered id is 0 with the right cell under the pointer. The pointer is the one of empty ground.
- The click sends opcode 0x16 with the cell; the hero stood on 84,107 afterwards.
- The return: when the sacks were taken the unit was back at 16,23 with health 480 of 480, drawn, with bar, dot and card. The run did not have a hero on that cell then.

**Confidence.** Medium: one run. The client flag 0x80 for such a unit is read in `UNIT-712`.

**Unknown.** The return onto a cell where somebody stands.

**Extends.** `UNIT-712`.

## A script value of absorption; the skill words of a placed unit (EXP-0778)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-786 | ROM1: a script stores defence or absorption in the live word only. A person loses it at his next derive, as at a protection's start and end; a creature keeps it through a derive. A SAVE writes the live word and LOAD restores it. | High / Medium | ● active (amended, branch candidate) | [EXP-0778](../experiments/EXP-0778-last-reads-1/), [EXP-0817](../experiments/EXP-0817-rom1-runs-8/EXP-0817.md) |
| UNIT-787 | ROM1: no code read writes a creature's authored Shooting byte after placement (Medium: no block copy); a person loses it at his first derive. The two mission-110 files read that hold 0 have no recorded writer. | High / Medium / Unknown | ● active (amended, branch candidate) | [EXP-0778](../experiments/EXP-0778-last-reads-1/), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |

### UNIT-786

Windows `q1-*` of `evidence/windows.tsv`.

- **The store.** Script instant 34 (`R0873`), selector 16, stores the low word of its first parameter in live `actor+0xc0`; selector 15 stores in `+0xbe`. It then
  announces the unit. No modifier and no base word is written, and nothing marks the value as a script's.
- **Effects that derive.** The start (`R0565`) and the end (`R1004`) of an attached effect of any id but 8, 12 and 17 call the property routine `R0843` with plus 1 and
  minus 1; all its arms end in one tail (`L06977`, `ITEM-EFFARM-146`), which calls the derive slot `+0x50` of the target. Ids 8 (at its start), 12 and 17 (at both) return
  without that call. A continuous effect's expiry calls no inverse.
- **Person.** The derive `R0280` clears the 22 bytes from `+0xbe` (`L22480`), adds the modifiers from `+0xd4` on (`L03969`) and raises a negative absorption to 0
  (`L22482`). So the script's value is gone at the first run of the protection, stays gone after its end and after each later derive. What stands there is the
  modifier word `+0x100`: the worn items and the running effects.
- **Creature.** The derive `R0836` writes only `+0xa0`. The script's value stands after the laying, after the end and after a derive.
- **Which effect.** The five sphere protections (kinds 20 to 25) write the modifiers `+0x102..+0x10c` only. Kind 16, absorption, writes the modifier `+0x100` of a person, but adds
  its signed amount to the live word of a creature (`L24835`). A script store during such an effect is therefore lowered by the amount when the effect ends.

  | target | after the script | after the laying | after the end | after a later derive |
  |---|---|---|---|---|
  | person | V | modifier sum | modifier sum | modifier sum |
  | creature, sphere protection | V | V | V | V |
  | creature, absorption of amount A | V | V + A | V | V |

- **SAVE and LOAD.** One routine (`R1630`) carries the raw 22 bytes from `+0xbe` in both directions, so the value of the moment is written and comes back. No derive is called
  by the LOAD bodies (`SAV-HUMLOAD-445`); the file of `SAV-1128` that the original saved again holds 200.

**Confidence.** High for the store, the two derives, the tail and the save. Medium that no caller outside these windows derives a person between LOAD and his next effect or item change.

**Unknown.** Nothing the question asks.

**Extends.** `AI-999`, `TRIG-PROPERTY-036`, `SAV-1128`, `UNIT-321`, `UNIT-389`, `MAGIC-484`, `SAV-1031`, `SAV-HUMLOAD-445`, `ITEM-EFFARM-146`.

**Amended.** `UNIT-997`, seen in play on two of the four units the script names: the absorption stands for 2 sub-ticks of each 16, since the same script renews both the store and the Protections.

### UNIT-787

Windows `q6-*` of `evidence/windows.tsv`; `evidence/census/skills.tsv`; `evidence/saves/skills-*.tsv`.

- **Census of the maps.** 33 decoded RU maps with 3,991 units and 38 EN maps with 8,094 units (one RU map, `Horror.alm`, was not decoded). In each root 119 records hold a skill
  byte, and 115 of them hold only the Shooting byte, value 3: 28 on map 110 and 87 on map 120. On map 110 eleven are creatures (units 7, 9, 16, 47 to 54) and 17 persons.
- **Writers of live Shooting `+0xb2`**, from the census of the displacements `0xa8..0xb2` and of the addresses of the block:

  | Routine | When | Whom |
  |---|---|---|
  | constructors | before the placement | all: 0 |
  | `R0184` | class constants, before the authored bytes | classes with a shot |
  | `L12755` in the spawner | byte not 0 | placed units: the authored value |
  | `R0280`, `R0825`, `R0838` | derive and raise | persons |
  | `R0810` | experience | classes 0x21 to 0x3f |
  | `R0837` | build of a hero | heroes |
  | `L04521` | temporary caster | not a placed unit |
  | `R0210` | LOAD | the saved words |

  None of those after the spawner but LOAD takes a creature: no writer read after the spawner makes a creature's 0. So 3 stands in the first SAVE of a creature, and in that of a person until his first derive, which copies the base words
  `+0x116..+0x120`.
- **Witness.** In two original-authored files of mission 41 (`99168dca43e8`, `e0515abeb683`) persons 38 and 40, whose records hold 70 and 50 in every byte, hold 70 and 50 in all
  five live words, with base words 20, 20, 0, 0, 0. That is the spawner's store before any derive. An EN run saw the same ten values at
  the first tick and 9 s later (`UNIT-749`, Medium).
- **The zeros.** The only mission-110 saves known are the five files of `SAV-1254`. Two were read here; all eleven creatures hold 0. No mark or claim shows which program
  started that mission, and the Building records carry bytes that `UNIT-392` could not give to the original. They are no evidence of an original writer.

**Confidence.** High for the writers with a displacement and for the witness. Medium that no block copy through a computed address writes the words.

**Amends.** `UNIT-352`: its store has an original witness. **Extends.** `UNIT-392`, `SAV-1254`, `UNIT-749`.

**Amended.** EXP-0809. The first SAVE of a fresh mission 110 holds 3 in `+0xb2` of units 7, 9, 16 and 47 to 54. All eleven are creatures (classes 64 to 79) in both installed maps, with Shooting byte 3 and no other skill byte. `L12755` stores it, their slot `+0x50` is `R0836`, which writes only `+0xa0`, and `R0810` leaves at once for those classes.

## The body of a hero after a LOAD (EXP-0779)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-794 | ROM1: a hero loaded dead in stage 2 to 4 takes his class from slots 0 and 1; armour only picks the sheet folder. The death took all three off, so a fighter shows bones and a mage's body is not drawn (Medium). | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0779](../experiments/EXP-0779-last-reads-3/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |

### UNIT-794

Windows `q6-*` of `evidence/windows.tsv`. `evidence/corpse.tsv`: the bone frames of all 17 hero names against the installed sheets, EN and RU alike.

- **What he wears.** The teardown `R0208` moves the shield, the weapon (when its parameter 15 is not 0, so every weapon of a hero) and, through slot `+0x44` (`R0981`), all twelve armour slots into the sack. A hero in stage 2 to 4
  therefore wears nothing, in the save and after the LOAD.
- **Class.** `R0551` builds the name from slot 0, slot 1 and the mage bit. The armour slot `+0x178` gives no part of the name: for a fighter its picture code selects the folder of the sheet, and without armour the folder is `heroes_l`. With
  empty slots the class is 1, `unarmed`, or 23, `mage`. Before the SAVE a mage's body had class 24, `mage_st`, which action 6 forces (`HERO-191`); action is 0 after a LOAD.
- **Picture.** The bone arm `L24026` takes the row that the class names as `Dying` and computes a frame there. For a hero the draws `R0553` and `R0552` then compare the frame with the count of his own sheet and leave without drawing when it is
  not below (`L25045`, `L25046`).

  | Class after LOAD | `Dying` row | Bone frames | Own sheet | Drawn |
  |---|---|---|---|---|
  | 1, fighter, empty hands | 1 | 114 to 128 | 129 | yes, his bones |
  | 23, mage, empty hands | 24 | 192 to 215 | 144 | nothing |
  | 24, mage, before the SAVE | 24 | 192 to 215 | 216 | yes |
  | 3, 4, 5, 7, 8, 9, 12, 13, if a weapon stayed | 4 | 184 to 207 | 136 or 152 | nothing |
  | 2, 10, 11, 14, 15, if a weapon or shield stayed | 1 | 114 to 128 | 152 or 168 | a frame of the wrong block |

- **A class without bone phases.** Then the arm falls to `L25047`: the standing frame of the unit's own class. In the installed table five of 34 classes are so, 69 to 73, all monsters and none a hero.

**Confidence.** High for the teardown, the derive, the bound and the table. Medium for the picture on the screen: no run was made.

**Amends.** `UNIT-500`. **Extends.** `HERO-191`, `HERO-190`, `UNIT-451`, `UNIT-604`, `HERO-APPEAR-046`.

**Amended.** EXP-0810. The cell of a loaded dead mage shows no body: both picture guards (`L25045`, `L25046`) skip a frame that is not below the count of the sheet `+0x194`. High for the guards, Medium in play.

## A placed unit that no definition answers (EXP-0779)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-795 | ROM1: row 0 is an empty row that no file fills. A creature with an unknown class is logged and skipped. A person with an unknown class or definition id makes the loader read a null array, which ends the program (Medium). | High / Medium | ✔ promoted (branch candidate) | [EXP-0779](../experiments/EXP-0779-last-reads-3/) |

### UNIT-795

Windows `q7-*` of `evidence/windows.tsv`. `evidence/rows.tsv`: the installed rows and all lookups of the shipped maps.

- **Row 0.** The loader of `Data.bin` sizes the table to the file's count and reads from row 1 on. Row 0 is zeroed memory: an empty name and a parameter array with a null pointer. The file also has such rows: 62 of the 118 Units rows and
  the Humans rows 2, 6, 16, 22 and 25 of 215.
- **Creature, class word from 0x1a up.** `R0495` passes over rows with an empty name and returns 0 on a miss. The constructor gets the empty name of row 0, and `R0185` loads no row for an empty name, so the type word
  `+0x0e` stays 0. The spawner tests it (`L12640`), reports "WARNING! : Invalid unit %d during loading." with a number of the placement, deletes the object and goes on. The unit is not admitted and not drawn.
- **Person, class word below 0x1a, looked up by class.** The miss gives the same empty name, but `R0656` compares it with the names from row 1 on (`L25048`), and row 2 is equal. It then copies the parameters of row 2 (`R0657`) through a null pointer:
  a read at address 0.
- **Person with a definition id.** `R0498` compares parameter 0x18 of every row from the last down to 1 and tests no name. An id that no row above 25 holds makes it read address 0x60 in row 25. The return value 0 cannot be reached in the
  installed table.
- **Shipped maps.** Of 2,333 placed units in the campaign maps of each install 448 are looked up by id and 1,870 by class, with no miss. The lowest row that an id reaches is 50, above every empty row, as this reading demands.

**Confidence.** High for the row, the three lookups and the creature's arm. Medium that the read at a low address ends the program: the platform's rule and `AI-1403`, no run.

**Unknown.** The end of the program. Run: a copy of a map with one person's class set to 6 and his id to 0; start it and see whether the mission opens.

**Amends.** `UNIT-LOAD-159`. **Extends.** `DAT-GRAM-003`, `ALM-CLS-038`, `DAT-SCHEMA-004`.

## State record of a unit (EXP-0780)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-802 | ROM1 state record: unit number, mask, fields, 73 bytes at most. For another player's unit the mask is cut to 0x507b, with slot +0x30 nonzero (a person, Medium: HERO-260) to 0x50fb; classes 0x21 to 0x3f of these are not cut. | High / Medium | ● active (branch candidate) | [EXP-0780](../experiments/EXP-0780-unread-world/EXP-0780.md) |

### UNIT-802

Windows `q14-*` of `evidence/windows.tsv`.

- **Kinds.** 0x6e, 0x6f, 0x70 and 0x6c for a mask below 0x100, 0x10000, 0x1000000 and above.
- **Field lengths**, bit 0 to 31: 2 2 4 1 1 4 1 0, 2 2 2 1 4 2 2 2, 1 1 1 1 1 1 4 0, 1 1 1 1 1 4 3 12. The sum is 66.
- **Fields** (`R0059`). 0 health; 1 mana, only with a maximum above 0; 2 the experience word `+0x130`; 3 stage; 4 facing; 5 cell x and y; 6 owner; 8 `+0xa6`; 9 damage; 10 defence; 11 absorption, low byte; 12 maximum health and mana;
  13 `+0xa4`; 14 the class byte and `+0x4b`; 15 the load word; 16 to 20 the five resistances; 21 `+0x8c`; 22 the spell mask; 24 to 28 `+0xaa` to `+0xb2`; 29 the four words from `+0x84`; 30 three bytes of the table at `+0x14c`,
  not in a campaign; 31 the name, 11 characters and an end mark. Bits 7 and 23 send records of their own.
- **Moving unit.** Bit 5 gives the cell of the mover when the unit is between cells.
- **Other players' units.** The cut keeps health, mana, stage, facing, cell, owner, maximum health and mana and class. Defence, resistances, load, spells and name are not sent. A creature keeps the maxima only in classes 0x1a, 0x1b and 0x45.
- **Cut.** 0x507b for a unit whose slot `+0x30` returns 0; 0x50fb for a unit whose slot `+0x30` returns nonzero, except the classes 0x21 to 0x3f of these.
- **Receivers.** Without a named receiver the record goes to the unit's owner and to every other Player with byte `+0x3f` set, cut for each one.
- **Reader** (`L19400`). It reads the unit number and the mask by the kind, sums the field lengths of the set bits by the same table and reads that many bytes.

**Confidence.** High for the builder, the reader and the table. Medium that slot `+0x30` means a person (`HERO-260`).

**Unknown.** Nothing the question asks. The meaning of the fields given only by offset was not sought.

**Extends.** `ANIM-129`, `HERO-260`, `FAME-023`.

## Unread routines of the world, second part (EXP-0782)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-814 | ROM1: taking off an armour or shield is the exact inverse of putting it on for its modifier block, also when a byte wraps: 14 fields, plain adds and subtracts, no clamp. A second pair, not exact, is never called. | High / Medium | ● active (branch candidate) | [EXP-0782](../experiments/EXP-0782-unread-world-b/) |

### UNIT-814

Windows `q7-*`; census `q7-block-callers`.

- **The live pair.** `R0845` adds and `R0847` subtracts the same 14 fields: the words `+0` and `+2`, six words from `+4` and six bytes from `+0x10`. Both work in the field's own width. A byte that passes 255 or 0
  wraps, and the subtraction wraps it back.
- **Callers.** Armour and shield, on and off, each into two copies of the live block, and one more adder through `R0875`. The step that puts an item on and the step that takes it off pass the same block of the item. `R0847` is called from `L24791`, `L24792`,
  `L21813` and `L21814` (census `q7-sub-callers`).
- **The second pair.** `L25049` and `L25050` work on a block of 24 bytes and have no caller. It is not exact: `+0x15` is copied at the add and set to 0 at the subtract when `+0x13` + `+0x14` is not 0.
- **Between.** `R0846` adds a part of the fields and has a live caller, `R0840`. `L25051` copies a 24-byte block and is called from `L17042`.

**Confidence.** High for the arithmetic and the callers. Medium for a whole change of equipment: a write to the live block between the two steps by another routine is not a matter of this pair. Medium that the item's own block is not written while it is worn.

**Unknown.** Nothing the question asks.

**Extends.** `HERO-FOLD-033`, `HERO-EQUIP-017`.

## Unread routines at L02478 to L15278 (EXP-0787)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-841 | ROM1: emptying the world's unit list deletes no unit. A deleted Player's units go with his groups (Medium: each is in one); a mission end also deletes a kept Player's units outside types 0x21 to 0x3f. Elements of other lists are deleted. | High / Medium | ● active (branch candidate) | [EXP-0787](../experiments/EXP-0787-unread-e/) |
| UNIT-842 | ROM1 has a list class whose walk calls slot `+0x14` of each element, but it never makes such a list (Medium: direct calls and stored addresses): the walk `L25748` and the constructor `L25749` have no caller. | High / Medium | ● active (branch candidate) | [EXP-0787](../experiments/EXP-0787-unread-e/) |

### UNIT-841

Windows `q2-*` of `evidence/windows.tsv`; censuses `q2-callers`, `q2-group-callers`.

| | Mission end `R0826` | Session end `R1540` |
|---|---|---|
| First | units still in a shop of the map are taken out of it | the server's thread is ended |
| World lists | `L09062`: sacks, structures, effects, dead units, casters, temporary casters | after script and map: `L17266`: sacks, dead units, effects, structures, casters, temporary casters |
| List of dead units | emptied, the list object stays | emptied and deleted |
| Script, then map | deleted after the world lists | deleted before the world lists |
| World list of units `[L00240]` | emptied (`R0033`), no unit deleted | deleted last (`L25750`), no unit deleted |
| Players | those with `+0x28` not 0 or the name "Self" deleted (`PARTY-ENDCULL-026`) | all deleted, then their list |

- **Taking off and deleting.** `L16019`, `L22541`, `L24089`, `L25751` and `R1131` take the first element off (`R1133` and its siblings) and call its deleting slot `+4` with 1 until the list is empty. The clearing `R0251` of the unit list
  only frees the nodes; its step for an element, `R2249`, calls nothing.
- **Units of a deleted Player.** The destructor `L16017` first deletes his own list of units, again without the units, then deletes each of his groups (`R2284`, `R1582`). The destructor of a group, `R2061`, empties its member list with
  `L16019`, so each member is deleted.
- **Kept Player at a mission end.** The effects on his units are ended first; his units outside type words 0x21 to 0x3f are deleted one by one (`R1388`).
- **A sack** takes its item list with it (`L17000`).

**Confidence.** High for the order, the drains and the group destructor. Medium that every living unit stands in a group: a unit in none would leave the list and stay in memory until the program ends.

**Unknown.** Nothing the question asks.

**Extends.** `UNIT-341`, `PARTY-ENDCULL-026`, `SAV-1387`.

### UNIT-842

Windows `q10-*` of `evidence/windows.tsv`; censuses `q10-callers`, `q10-table`.

- **Class.** Table `L25752`; constructor `L25753` over `L25754`, archive slot `L25755`, destructor `L25756`. Elements are pointers. The walk finds each next element by a search for the present one (`L25757`, `L25758`, `L25759`), another
  form than the cursors of the world's lists (`MOVE-501`).
- **Not made.** The only store of the table's address is in `L25754`; it is called from `L25753`, that from `L25749`, and that from nowhere. No dword of the program holds the address of `L25749` or `L25748`.
- So neither sacks nor groups get a turn through this walk. The sacks have their own pass (`R0948`).

**Confidence.** High for the bodies and the counts. Medium that the class is unused, since an address made at run time is not seen by a count.

**Unknown.** Which objects the list was meant for.

## Unread routines of the client, third part (EXP-0785)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-831 | ROM1 reads unit records at the start (again in two message arms, sender unread), map objects, structures, shots at each mission. Pictures load at first use and go at mission end only (Medium); a missing file then ends the program. | High / Medium | ● active (branch candidate) | [EXP-0785](../experiments/EXP-0785-unread-c/) |

### UNIT-831

Windows `q3-*` of `evidence/windows.tsv` (plan r3).

| Kind | Records read | Pictures dropped | Records dropped |
|---|---|---|---|
| units | `R0395`, by `R2048` at the start of the program and in two message arms | mission end `L25288` | end of the program `R1367` |
| map objects | `R1395`, each mission start | mission end | mission end `L25289` |
| structures | `R1400`, each mission start | mission end | mission end `L25290` |
| shots | `R0606`, each mission start | mission end | mission end `R1366` |

- **Mission start.** `R0099` reads the three kinds (`L25760`, `L25761`, `L25762`) unless the session mode is 3, the server without a player.
- **Mission end.** `R1302`, seven calls, drops the pictures of all four kinds and the terrain tiles (`L25763`).
- **Pictures.** The four loaders `R2112`, `R1825`, `R0604` and `R1421` are called at the draw or at the first use of a record and keep the picture until the drop. So a kind of unit that first comes into view late is read from the
  archive then.
- **Missing file.** The picture reader `R0753` shows its fatal text with the name and aborts. All four loaders read through it. Because the load comes at the first use, this can happen in the middle of a mission.

**Confidence.** High for the calls and the drops. Medium that no picture is dropped during a mission: the callers of the four release routines are a census of direct calls and stored addresses.

**Unknown.** Who sends the two messages whose arms read the unit records again.

## Unread routines at L02478 to L15278, second part (EXP-0789)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-851 | ROM1: ending one of the lists, arrays or tables read here frees only its places; the caller must delete what they point to. Two kinds delete their elements: the spell book its spells, the Data.bin row arrays their rows. | High | ● active (branch candidate) | [EXP-0789](../experiments/EXP-0789-unread-g/) |

### UNIT-851

Windows `q7-*`; table `evidence/census/shapes.tsv` (groups `q7-*`, `q12-*`); census `q7-slots`. The subject is general; the claim stands in this ledger because of the reserved range.

- **Deleting slots.** 33 routines of one shape run the destructor and give the object back on request. Four more (`L25764` to `L25765`) end the lists of the cell planes.
- **Destructors.** 20 lists and tables of one shape set the class table, clear and end the base. Six arrays of one shape free the block of places.
- **Clears.** Nine lists of one shape and seven tables of one shape call a step routine for the elements of each node, then free the blocks of nodes.
- **The step.** 21 step routines have an empty loop: they count the elements and touch none. 19 are equal; the other two (`L25766`, `L25767`) differ only in the size of an element.
- **Exceptions.** The destructor of a spell book `R1041` calls the deleting slot of each spell, then frees the array. The row arrays of the
  `Data.bin` object delete their rows (`DAT-RUNTABLE-076`).
- **What follows.** A container that is cleared while a pointer in it is the last one loses that memory until the program ends. The mission end deletes the elements itself before (`UNIT-841`).

**Confidence.** High for the routines listed: their code is equal but for the addresses they name. It says nothing on containers outside the list.
**Extends.** `UNIT-841`.

## Unread routines of the client, fourth part (EXP-0788)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-846 | ROM1 map things share one operation table. Wooden bridges and shots have an empty shadow slot; sacks and shots have empty bar and mark slots. The paint never asks a sack for a bar. No other slot call draws these (UNIT-907). | High / Medium | ● active (amended, branch candidate) | [EXP-0788](../experiments/EXP-0788-unread-f/) |
| UNIT-847 | ROM1: a thing deleted from the map frees its own lists and children; a dressed unit also its worn-item records and its own two picture sheets, a shot its trail list. Pictures of the kind stay. No own memory left behind was found (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-0788](../experiments/EXP-0788-unread-f/) |
| UNIT-848 | ROM1: no size limit found for picture, record, palette and shot lists (Medium). A structure, or a unit of a type outside 0x20..0x3f, without a record is not made, told only under -trace. A map object code is read with no bound test. | High / Medium | ● active (branch candidate) | [EXP-0788](../experiments/EXP-0788-unread-f/) |

### UNIT-846

Windows `q1-*` of `evidence/windows.tsv` (plan r1). Nine class tables of 22 slots. "Nothing" means a body that returns at once.

| Slot | Operation | Structures, CBridge | Two wooden bridges | Sack | Units, flyers | Shot |
|---|---|---|---|---|---|---|
| `+0x14` | selection | sets two fields | same | same | own routine | same as structures |
| `+0x20`, `+0x24` | size in cells | from the record; bridges their own two fields | their own two fields | 1 and 1 | from the record | 1 and 1 |
| `+0x28` | draw | yes | yes | yes | yes | yes |
| `+0x2c` | shadow | yes | nothing | yes | yes | nothing |
| `+0x30` | bar over the thing | yes | yes | nothing | yes | nothing |
| `+0x34` | minimap mark | yes | yes | nothing | yes | nothing |
| `+0x38` | entry in the cell plane | structures | structures | sacks | units; flyers their own | nothing |
| `+0x3c` | step | yes | yes | sight only, no picture | yes | yes |
| `+0x40` | light | yes | yes | nothing | nothing | yes |

- **Base class.** `L16171` draws nothing, has size 0 and answers every drawing slot with nothing.
- **Bars.** The map paint asks `+0x30` of three planes: a structure only when it is selected (`L07856`), a unit (`L10323`) and a flyer (`L10324`) when selected, or when the view field `+0xaa0` is set and the thing is in sight. The sack
  plane is not asked, so the sack's empty slot is not reached there.
- **Numbers.** Slots `+0x18` and `+0x1c` give 0, or 0x30 and 0x50 for units and flyers. No call on a map thing was found in the map code 0x400000 to L25768 (Medium).
- **Slot `+0x54`** of the bridge tables stores the two size fields. No call on a bridge was found in the same range (Medium).

**Confidence.** High for the tables and the bodies. High for the three calls for bars. Medium that a wooden bridge and a shot show no shadow at all: another routine could draw one, and nothing was run. Medium that a sack and a shot have no minimap mark at all: another painter was not searched.

**Unknown.** The sight of a wooden bridge. Run: EN original, Shadows on, a map with a wooden bridge; look at the ground and the water beside it.

**Extends.** `ANIM-575`.

**Amended.** By `UNIT-907`: the slots' callers were searched in the whole program. No other slot call or sheared draw gives a wooden bridge or a shot a shadow, or a sack or a shot a bar or a minimap mark. The numbers of `+0x18` and `+0x1c` have no call.

### UNIT-847

Windows `q2-*` of `evidence/windows.tsv` (plan r2).

- **All kinds.** Every destructor ends in `R2302`. It deletes each child in the list `+0xcc` through its destructor and frees the four lists `+0x124`, `+0x110`, `+0xc8` and `+0xa8`. The list `+0x110` holds marks of 8 bytes.
  Bridges, structures and sacks free nothing more.
- **Units and flyers.** `R0893` runs first. It drops twelve worn-item records and deletes the two sheets `+0x194` and `+0x198`. `R0551` loads these for one dressed unit; a change of clothes deletes the old ones.
- **Shots.** `R2300` also frees the list `+0x138`.
- **What stays.** The picture record of the kind is shared and is not touched by these bodies.
- **Routes to the deletion.** A step that returns 0 makes the unit walk `R0334` delete the thing. If it was selected, the walk clears view `+0x99c`, empties the panel list and sends 0x40b. The unit message arm at `L02768` clears the
  selection, counts the group anew, takes the unit out of the table `+0x9b8` and deletes it.

**Confidence.** High for the four bodies and the two routes. Medium that nothing is left: the fields were compared with the bodies read, not with every writer of the class.

**Unknown.** Whether another thing that aims at the deleted one keeps its address. Run: EN original under a debugger; kill the target of a flying shot and of a following unit; look for the freed address in their fields.

**Extends.** `ANIM-163`, `ANIM-176`.

**Amended.** By `ANIM-725`: a shot refers to its target by number, selection is counted anew, the walk clears an armed command, a damage number keeps the address. The other holders stay Unknown.

### UNIT-848

Windows `q8-*` of `evidence/windows.tsv` (plan r8).

| List | Holds |
|---|---|
| `L25769`, `L10219` | picture files and records of map objects |
| `L10415`, `L05326` | picture files and records of units |
| `L25770` | palettes of units |
| `L16039` | shots |
| `L25771` | structures |

- Each list starts empty and grows to the highest number read. No upper limit was found (Medium).
- **Unit.** The unit message tests the number against the count and the entry against 0 (`L25772..L09185`). On failure it writes "Invalid unit type %d." and leaves; the unit is not made. Types 0x20 to 0x3f, the people who wear
  things, pass this test by.
- **Structure.** The same, with "Invalid building type %d." (`L25773..L25774`).
- **The text** goes to the message line for 5000 ms only when the switch `-trace` was given. Without it nothing is said.
- **Shot.** In the spell message the drawn shot is made only for a number with an entry (`L05317..L03012`). Without one there is no drawn shot and no launch sound; the arm goes on with the caster. The paint and the step of a shot test the entry too.
- **Map object.** Four routines take the cell code less 1 as the number and read the record without a test: `L25775`, `L25776`, `L02101`, `L02100`. For `ALM-CLS-051` this answers how a code past the array end is handled at these four sites: no bound is tested. Whether their loops reach rows 0..2, where its 64 cells lie, was not read.

**Confidence.** High for the tests, the texts and the four reads. Medium for shots made by other messages: only the arm of the spell message was read.

**Unknown.** What a wrong object code does on the screen. Run: a copy of a small map with one inner cell of the object layer set to 200, loaded in the EN original from the map list; look at the cell or note the fault.

**Extends.** `ALM-CLS-035`, `REG-KEY-044`, `MISSION-MSGPOST-058`.

**Amends.** `ALM-CLS-051`: how a code past the array end is handled.

## Unread routines of messages, connections and tables (EXP-0794)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-876 | ROM1: class names of game objects serve play too. The game has 29 calls that ask an object's class: for a Shop, a Sack, a laid area, a damage effect or Armor, and on the client for a unit, structure or flier. | High / Medium | ● active (branch candidate) | [EXP-0794](../experiments/EXP-0794-unread-l/) |

### UNIT-876

Windows `q1-*`. Table `evidence/census/classes.tsv`: 38 direct calls of `R0214`, of them 21 in the client, 8 in the server and 9 in the library.

- **Server.** A unit that arrives at a building gets message 0x83 if the building is a Shop (`L25777`). The visit order looks for a Shop by the same test (`R1707`). A Sack goes out as message 0x7a (`L03104`). A joining player gets a picture message
  for each effect that is an area and has its byte `+0x48` set (`L25778`).
- **Damage mark.** A wall, a diamond and a blast (`R1066`, `R1067`, `R0630`) mark their cells as damaging when the inner effect is a direct damage effect and its byte `+0x5c` is above 0.
- **Armor.** The routine `R0933` asks for Armor, and both answers make the same call. The test has no effect there.
- **Client.** The frame selection leaves structures out of the own units (`L25779`). A click with an order asks for a unit (`L25780`). Fliers are asked for in drawing.
- **Not asked for.** No call names Unit, Humanoid, Human, Diary, Player, Token, VirtualCaster, SpellEffect, PointEffect, Spell or SpellTransport. The class objects of these are used by their own class routines and by the reader of a save.

Class routines read (the slot that gives the class, the registration at the start, the maker for a save): `L25781`, `L25782`, `L25783`, `L25784`, `L25785`, `L25786`, `L25787`, `L25788`, `L25789`, `L25790`, `L25791`, `L25792`, `L25793`,
`L25794`, `L25795`, `L25796`, `L25797`, `L25798`, `L25799`, `L25800`, `L25801`, `L25802`, `L25803`, `L25804`, `L25805`, `L25806`, `L25807`, `L25808`, `L25809`, `L25810`, `L25811`, `L25812`, `L25813`, `L25814`, `L25815`,
`L25816`, `L25817`, `L25818`, `L25819`.

**Confidence.** High for the calls listed. Medium for "not asked for": a class compared by a computed address would not be found.

**Unknown.** Nothing the question asks.

## Unread routines at L13259 to L15278 (EXP-0795)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-881 | ROM1: at health 0 a map shop still sells and an outpost still sends out units: no health test stops them. A map inn has no use at any health; hiring is the town inn's. A map object is deleted only with the world (Medium: none other found). | High / Medium | ● active (amended, branch candidate) | [EXP-0795](../experiments/EXP-0795-unread-m/), [EXP-0807](../experiments/EXP-0807-gaps-fight/EXP-0807.md) |

### UNIT-881

Windows `q8-*` of `evidence/windows.tsv`; census `q8-callers`.

- **Shop.** The use arm of a unit's step (`R0037`) finds the building at the unit's cell and, when its class is Shop, sends record 0x83. The server's arms for entering and for a move or purchase (`R0061`) find the shop with `R1707` and go to `R2071` and `L25820`. None of them reads the building's
  health.
- **Inn.** The use arm has nothing for an inn on a map. The two server arms of the inn (the men for hire, the hire) take the town's inn at `L08104` and no building of a map. So a map inn has no use at any health.
- **Outpost.** The step `L12568` first calls `R0538`, which reads health only to repair (`UNIT-STRUCTZERO-080`); the sending of units tests the living units of its group and its countdown, not its health.
- **End.** The deleting slots are `L25821` with `L25822` for an outpost, `L25823` with `L18988` for an inn, `L25824` with `L25825` for a shop; the shop's goods go with `L25826` and `L25827`. The two emptiers of the world `L17266` and `L09062` reach them through the list of
  structures. The town's shop and inn are ended with the program.

**Confidence.** High for the arms, the steps and the ends named. Medium that nothing else deletes a structure: a call through the class table is not in a census of direct calls. `SAV-1163` agrees, since destroyed structures stay in the saves.

**Unknown.** Whether a destroyed network shop still supplies that drawable hit. Q8 separates hit from send.

**Extends.** `UNIT-547`, `SAV-1163`, `SAV-1370`, `UNIT-616`, `UNIT-STRUCTZERO-080`, `SHOP-213`.

**Amended.** EXP-0807. Medium. For a visible usable shop hit the cursor and click path through R0218, R0219 and R0211 can issue 0x24 without a health check (UNIT-STRUCTHIT-138).

## Unread routines at L26095 to L26096 (EXP-0797)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-891 | ROM1: pictures of map objects and units load once for each file, shared by all kinds that name it. Structures and shots load once for each kind. No file or parent number is tested: one past the list, or a later parent, reads wrong memory. | High | ● active (branch candidate) | [EXP-0797](../experiments/EXP-0797-unread-o/) |
| UNIT-892 | ROM1: units, shots and structures stand in their lists by `ID`: the later of two records with one ID wins, one without an ID is written before the list, a hole is an empty place. Map objects stand by their place in the file. | High | ● active (branch candidate) | [EXP-0797](../experiments/EXP-0797-unread-o/) |

### UNIT-891

Windows `q4-*` of `evidence/windows.tsv` (plan r3).

| Things | What holds the pictures | Two kinds, one file |
|---|---|---|
| map objects | one record for each `FileN` (`L26705`, loader `R2112`), list `L25769` | loaded once |
| units | one record for each `FileN` (`L26706`, loader `R1825`), list `L10415` | loaded once |
| structures | each kind its own (`L26707`, loader `R1421`) | loaded twice |
| shots | each kind its own (`R1422`, loader `R0604`) | loaded twice |

- **When.** A drawing routine takes the record by the kind's file number, looks at its "loaded" word `+0x10` and loads at the first use (`L10880`..`L26708`, `L07263`..`L26709`).
- **File number.** It is an index into the list of files. No user and no reader compares it with the number of files. A number past the end gives the memory behind the list. The default is the parent's number, or -1 without a parent: the dword before the list.
- **Parent number.** The reader takes the parent's record at once, by its place in the list of kinds, only when the number is not -1 (`L07413`, `L07412`). A parent that comes later in the file is past the list, or an empty place: the read goes through whatever stands there, or through address 0, in the middle of the
  loading. So parents must stand before their children.
- **Freeing.** All four kinds of records have one release routine that frees the sheets and clears the word: `L26710`, `L25288`, `L26711`, `L26712`. A unit's kind also frees up to four palettes and four colour tables when it has palettes of its own (`L26713`).

Ends of the records: `L26714`, `L26715` (object file); `L26716`, `L26717` (object kind); `L26718`, `L26719` (unit file); `L26713`, `L26720` (unit kind); `L26721`, `L26722` (structure); `L26723`, `L26724` (shot). `L26725` and `L26726` belong to a pointer picture, not to a unit.

**Confidence.** High. The four readers, the loaders, the releases and the users named were read.

**Unknown.** Nothing the question asks. The shipped files do not test it: their numbers are in range (`REG-KEY-045`).

**Extends.** `UNIT-831`, `REG-KEY-044`, `REG-KEY-045`.

### UNIT-892

Windows `q5-*` and the four readers `q4-*` of `evidence/windows.tsv` (plan r3); census `q5-callers`.

| List | Reader | Place of a record |
|---|---|---|
| map objects, `L10219` | `R1395` | the number of records read so far; the ID is kept in the record and not used for the place |
| units, `L05326` | `R0395` | `ID` |
| shots, `L16039` | `R0606` | `ID` |
| structures, `L25771` | `R1400` | `ID` |
| files of objects and of units, `L25769`, `L10415` | the same two readers | the place in the file |

- **Growing.** A list grows to ID + 1 places and the new places are 0. A **hole** stays 0. The clean-ups (`R1367`, `L25289`, `R1366`, `L25290`) and the routine that makes the colour tables anew (`R1368`) pass over it.
- **One ID twice.** For units, shots and structures the later record is stored over the earlier one. The earlier is in no list and is not freed until the program ends. Two map objects with one ID both stay.
- **A thing that names an empty place.** A structure, and a unit of a type outside 0x20..0x3f, is not made; a shot is not drawn (`UNIT-848`). A unit of the types 0x20..0x3f, a person who wears things, passes that test by (`L16293`..`L26727`). It is made (`R0593`, table `L02468`) and keeps the number (`L02143`).
  Its size (`R0586`, `L10957`) and its paint (`R0552`) take the record without a test, so they read through address 0.
- **Map objects have no holes.** Each record goes to the place after the last, so no place inside the list is empty. A cell of the map with a number past the end is `UNIT-848`'s matter.
- **Count too large.** A section that is not there gives the defaults of all keys, and the default of `ID` is -1. The comparison is signed, so the list does not grow and the record is written to the place before the list: the memory of the allocator. For map objects one more record is appended, with a file number of -1.
- **Count too small.** The rest of the file is not read.
- **Second reading.** The start step `R2048` reads the units each time it runs, without a clean-up before (`UNIT-831` names two message arms that run it). The list of files would then hold every file twice; the numbers of the file still point into the first half.
- **The lists.** Seven lists are made empty before the program's own start and registered for a clean-up: `L26728`, `L26729`, `L26730`, `L26731`, `L26732`, `L26733`, `L26734`, `L26735`, `L26736`, `L26737`, `L26738`, `L26739`, `L26740`, `L26741`. Their makers, ends and deleting ends are
  `L26742`, `L26743`, `L26744`, `L26745`, `L26746`, `L26747`, `L26748`, `L26749`, `L26750`, `L26751`, `L26752`, `L26753`, `L26754`, `L26755`, `L26756`, `L26757`, `L26758`, `L26759`, `L26760`, `L26761`, `L26762`; each frees only the block of addresses.

**Confidence.** High. All four readers, the growth and the clean-ups were read.

**Unknown.** Whether play runs the start step a second time (`UNIT-831`). What the player sees when a person's record is an empty place. Run: a copy of the install whose `units.reg` gives the record of one person type another free ID; a mission with a person of that type in sight; read what appears.

**Extends.** `UNIT-831`, `UNIT-848`, `SESSION-415`.

## Unread routines at L15031 to L15278 (EXP-0799)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-901 | ROM1: class slots answer what an object is: item, unit, humanoid, building, and for buildings outpost. Spells, effects and the sack answer no. No routine found asks a world object the item question (Medium). | High / Medium | ● active (branch candidate) | [EXP-0799](../experiments/EXP-0799-unread-q/) |

### UNIT-901

Windows `q6-*`; tables `evidence/census/kindslots.tsv` and `evidence/census/kindcalls.tsv`.

| Slot | Yes (1) | Routine | No (0) |
|---|---|---|---|
| `+0x28` item | the four item classes `L04580`, `L04581`, `L04582`, `L04583` | `L26763` | `L26764` |
| `+0x2c` unit | Unit `L00001`, Humanoid `L00002`, Human `L00003` | `L16247`, `L14949` | shared routine of the base |
| `+0x30` humanoid | Humanoid, Human | `R0183` | `R0182` for a Unit, `L26765` |
| `+0x34` building | Building `R0492`, Outpost `L17267`, Inn `L10143`, Shop `R0491` | `L19155` | `L16248` |
| `+0x38` outpost | Outpost | `L25285` | `L26766` for the three other buildings |

- **`+0x38` is a question only at buildings.** In the unit classes the same slot holds another routine.
- **A sack** (`L04622`) is neither item nor building: it answers 0 four times.
- **Who asks**, in the program part from `L23800` on: unit 15 places, humanoid 25, building 4 (`R0562`, `R0001`, `R0266`, `R0564`). The outpost question stands in `R0169`, which walks the list of buildings.
- **The item question.** The three calls of slot `+0x28` there (`L26767`, `L26768`, `L26769`) open a file: they pass three values to a stream. So no routine found asks an object whether it is an item.

**Confidence.** High for the answers: every class table was read. Medium for who asks: the census finds calls through a table loaded in the same routine, and tells the kind of object by the slot and the arguments.

**Unknown.** Nothing the question asks.

**Extends.** `AI-1452`, `MAGIC-528`, `UNIT-649`.

## Unread routines at L25859 to L25860 (EXP-0800)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-906 | ROM1: 14 routines that write a class name or description (pictures, unit, sack, shot, player, base control) are not asked by play, an error or a start option (computed call: Medium). The writer object they need is never made. | High / Medium | ● active (branch candidate) | [EXP-0800](../experiments/EXP-0800-unread-r/) |
| UNIT-907 | ROM1: one painter calls each of shadow, bar and minimap slot of map things. By no slot call or sheared draw does a wooden bridge get a shadow, or a shot a shadow, bar or mark; a sack has a shadow, no bar, no mark (sight: Medium). | High / Medium | ● active (branch candidate) | [EXP-0800](../experiments/EXP-0800-unread-r/) |

### UNIT-906

Windows `q1-*` of `evidence/windows.tsv` (plan r1); census `evidence/census/slot10.tsv`.

- **The routines.** `L26770`, `L26771`, `L26772`, `R2371`, `L26773`, `L26774`, `L26775`, `L26776`, `L26777`, `L26778`, `L26779`, `L26780`, `L06492` and `R0529`. Each stands at
  slot `+0x10` of its class table and hands its class name, such as "CGamePalette", to a writer object (`L26781`, `L26782`). The picture classes add counts and sizes. `L06492` writes "CVisualObject" and stands in 96 tables, the base of the controls.
- **Who asks.** One routine of the library, `L25724`, calls slot `+0x10` with a writer (`L25723`). Its only caller is `L25725`, which has no caller and stands in no table. The constructor of the writer, `L26783`, has no caller either.
- **Census.** 25 computed calls go through slot `+0x10` in the whole code. The other 24 are calls on sound, picture and network objects of the system and on streams.
- **Where a line would go.** `L26784` gives it to the system's debug output, or to a file when one is set. No line reaches the screen.

**Confidence.** High for the bodies, the direct calls (rel32), the stored addresses and the calls through slot `+0x10` of one linear decode. Medium that nothing else asks: a call through an address computed at run time is not excluded.

**Unknown.** Nothing the question asks.

**Extends.** `TEXT-371`.

### UNIT-907

Windows `q3-*` of `evidence/windows.tsv` (plans r5, r6); censuses `evidence/census/slotq3.tsv` and `slot3c.tsv` over the whole code (rows 0x18 to 0x50 and 0x3c).

| Slot | Calls on a map thing | Things asked |
|---|---|---|
| `+0x2c` shadow | five, all in the map paint `R0379`: `L22454`, `L02983`, `L02985`, `L02988`, `L02993` | structures, bodies, sacks, units, flyers; with the option Shadows on |
| `+0x30` bar | three, in the same paint: `L07856`, `L10323`, `L10324` | structures, units, flyers |
| `+0x34` minimap mark | one, `L26785` in the minimap painter `R0310` | every entry of the table `+0x9b8`: units, structures, sacks |
| `+0x18`, `+0x1c` numbers | none | none |
| `+0x50` | `R0548` and `R0558` | the unit's and the shot's own step |

- **Wooden bridges.** They stand in the plane of the structures and are asked for a shadow; their slot is empty. Their draw bodies `R1843` and `R1844` use the plain picture slots only.
- **Shots.** They stand in a table of their own, `+0x9d4`. No shadow plane holds one, and the minimap painter does not walk that table. Their draw body `R0556` does not call the picture's sheared draw.
- **The sheared draw.** Shadows use slot `+0x3c` of a picture. It is called in the map paint for objects of the map, and in the shadow bodies of the sack, the structure and the unit. No other routine of the client calls it.
- **Sack.** It has a shadow. It is asked for a minimap mark, and the slot is empty.
- **Numbers.** 0, 0x30 and 0x50 decide nothing.

**Confidence.** High for the callers, over the whole code. The receivers of the slot calls were told apart by reading; the census tables do not record them. Medium for the sight: nothing was run, and a call through a computed table is not excluded.
Drawing written into a painter without a slot call was not searched.

**Unknown.** Nothing the question asks beyond the sight named in `UNIT-846`.

**Amends.** `UNIT-846`: the callers of its slots are now searched in the whole program. **Extends.** `ANIM-575`, `SPR256-167`, `TERR-SHDW-130`.

## Unread routines at L06645 to L16114 (EXP-0802)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-916 | ROM1: at a mission's or session's end nothing is seen to end twice. A thing leaves its list before its end runs; ends that reach map or script test a global pointer that is set to 0 when these are gone (Medium: not every inner end read). | High / Medium | ● active (branch candidate) | [EXP-0802](../experiments/EXP-0802-unread-t/) |

### UNIT-916

Windows `q2-*` of `evidence/windows.tsv`. The order of the lists is `UNIT-841`.

- **Taking off first.** The drains `L16019`, `L22541`, `L24089`, `L25751` and `R1131` take the first element off its list and only then call its end. An end that looks through that list no longer finds itself.
- **What an end reaches.** A unit (`R1136`) ends its pack, weapon, shield and spell book. A caster (`L12563`), a spell in flight and an area spell (`L05905`, `L05962`, `R1062`) end the effect they own. A sack (`L17000`) gives its number back and ends its items.
- **Buildings.** `R1833` gives the number back and takes the cells off the map only when the global map pointer `[L04624]` is not 0. At a mission's end the map still lives and the cells are freed. At a session's end the map goes first, its pointer becomes 0 and the step is left out.
- **Players.** `L16017` calls the script only when `[L00004]` is not 0.
- **Spells with a caster.** At a mission's end the lasting effects on the kept units are ended after the world lists. `R0826` first writes 0 over the effect's pointer to its caster, so a deleted caster is not used. It also clears the pointers of kept units to targets and spells.
- **Units.** A unit not kept is taken out of its group and lists (`R2059`) before it is deleted. A dead unit stands in the list of dead only (`SAV-DEATH-051`).
- **Routines read for this.** Lists of units, dead, sacks, structures, casters and players: `L26786`, `L26787`, `L26788`, `L26789`, `L26790`, `L26791`, `L26792`, `L26793`, `L26794`, `L26795`, `L26796`, `L26797`, `L26798`, `L26799`, `L26800`, `L26801`, `L26802`, `L26803`, `L26804`, `L26805`, `L26806`, `L26807`, `L26808`, `L26809`, `L26810`, `L26811`.

**Confidence.** High for the drains, the order and the tests of the two globals. Medium for "nothing twice": the ends of items and of effects were read to their callees, not below.

**Unknown.** Nothing the question asks. A run would show a use of freed memory only by chance.

**Extends.** `UNIT-841`, `PARTY-ENDCULL-026`, `SAV-1387`.

## Typed list construction and teardown

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-936 | Five ROM1 list constructors set distinct tables with the same five cleared dwords from +4 through +0x14 and an argument at +0x18. Three wrappers supply ten. List end paths select different walkers. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### UNIT-936

Five ROM1 list constructors set distinct tables with the same five cleared dwords from +4 through +0x14 and an argument at +0x18. Three wrappers supply ten. List end paths select different walkers.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27760` | R1615 uses +10. Supply ten to L27761. | call L27762 |
| `L27763` | Run L27764, then 401960 on flag bit 0. Return receiver. | pointer L27765 |
| `L27764` | Restore L12360, call 518320 to walk nodes then 401940. | call L27766 |
| `L27761` | Call L08171, install L27767, initialize fields and return receiver. | call L27768 |
| `L27769` | Restore L27767, call 519070 to walk nodes then 401940. | call L27770 |
| `L27771` | L08537 uses +10. Call L27769 with no outer release. | call L27772 |
| `L27773` | Run R2267, then 401960 on flag bit 0. Return receiver. | pointer L27774 |
| `L27775` | Supply ten to 523780. | call L27776 |
| `L27777` | Call L08171, install L27778, initialize fields and return receiver. | call L27779 |
| `L27780` | Run L27781, then 401960 on flag bit 0. Return receiver. | pointer L27782 |
| `L27781` | Restore L27778, call L16638 to walk nodes then 401940. | call L27783 |
| `L27784` | Restore L25752, call L26161 to walk nodes then 401940. | call L27785 |
| `L27786` | Call L08171, install L27787, initialize fields and return receiver. | call L27788 |
| `L27789` | Run 527340, then 401960 on flag bit 0. Return receiver. | pointer L27790 |
| `L27791` | Restore L27787, call R2283 to walk nodes then 401940. | call L27792 |
| `L27793` | Call L08171, install L27794, initialize fields and return receiver. | call L27795 |
| `L27796` | Run 527560, then 401960 on flag bit 0. Return receiver. | pointer L27797 |
| `L27798` | Restore L27794, call L25345 to walk nodes then 401940. | call L27799 |
| `L27800` | Supply ten to 527820. | call L27801 |
| `L27802` | Call L08171, install L27803, initialize fields and return receiver. | call L27804 |
| `L27805` | Run 527950, then 401960 on flag bit 0. Return receiver. | pointer L27806 |

**Unknown.** Contents of the list elements beyond the offsets used in the walks.

## List cursors and payloads

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-937 | Five ROM1 helpers advance a supplied cursor to the next node without unlinking or releasing the old one. Two return its payload dword, three its payload address. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### UNIT-937

Five ROM1 helpers advance a supplied cursor to the next node without unlinking or releasing the old one. Two return its payload dword, three its payload address.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27807` | Return +4, copied to a cursor by the caller. | call L27808 |
| `L27809` | Advance the cursor field of the iterator. Return old node [+8]. | call L27810 |
| `L27811` | Return +4, copied to a cursor by the caller. | call 524274 |
| `L27812` | Advance the cursor field of the iterator. Return old node [+8]. | call 524294 |
| `L27813` | Forward to 527160, returning zero for zero count +c or the dword at head+8 otherwise. | call L27814 |
| `L27815` | Advance a local cursor. Return old node plus eight. | call L27816 |
| `L27817` | Return argument plus eight without advancing. | call L27818 |
| `L27819` | Return [+4] plus eight. | call L27820 |
| `L27821` | Compare two pointed dwords for equality in the 527100 search. | call 527143 |
| `L27822` | Advance a local cursor. Return old node plus eight. | call L27823 |
| `L27824` | Advance a local cursor. Return old node plus eight. | call L27825 |

## Map and effect deletion slots

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-938 | Three ROM1 deletion slots test the same flag. Slot L27826 calls the Token base destructor R1130, L27827 reaches it through L05960, and Building slot L27828 starts at R1833. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### UNIT-938

L08020 and L05979 store L27829. The distinct end body L05905 installs L05356 and joins the same base at L05960. A shared base does not identify a derived class.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27830` | Slot L27826 calls the Token base destructor R1130, which sets L05965 (SAV-1058). Release via 401960 on bit 0. | pointer L27826 |
| `L27831` | Slot L27827 calls L05960 which calls R1130. Release via 401960 on bit 0. | pointer L27827 |
| `L27832` | Slot L27828 (+4 of the Building table R0492, MAGIC-528) calls R1833, which sets R0492. Release via 401960 on bit 0. | pointer L27828 |

**Unknown.** The dynamic type at a particular dispatch through these tables.


## Contiguous list deletion

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-931 | In ROM1, six array destructors walk storage at +0x4 with count +0x8. Only the 0x24 stride calls a per-element cleanup in this set. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### UNIT-931

The six destructors free a nonnull buffer after the walk and install L00575. The wrappers test bit 0 after cleanup. Two additional wrappers converge on 459120 through distinct forwarding routines.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27833 | Table L27834, step 2 | 1 (426410) | - |
| L27835 | Table L27836, step 4 | 1 (426440) | - |
| L27837 | Table 597160, step 0x10 | 1 (426470) | - |
| L27838 | Table 597148, step 4 | 2 (L27839) | - |
| L27840 | Table 597100, step 0x24, call R0587 per element, inner delete flag constant zero | 1 (426530) | - |
| L27841 | Run L27842, then delete self on bit 0 | 0 | stored at L27843 |
| L27842 | Forward receiver to 459120 | 1 (L27841) | - |
| L27844 | Run L27845, then delete self on bit 0 | 0 | stored at L27846 |
| L27845 | Forward receiver to 459120 | 1 (L27844) | - |
| L27847 | Table L27848, step 4 | 10 (R2089) | - |
| L27849 | Run 423870, then delete self on bit 0 | 0 | L27834+0x4 |
| L27850 | Run L27835, then delete self on bit 0 | 0 | L27836+0x4 |
| L27851 | Run L27837, then delete self on bit 0 | 0 | 597160+0x4 |
| L27839 | Run 424520, then delete self on bit 0 | 0 | 597148+0x4 |
| L27852 | Run L27840, then delete self on bit 0 | 0 | 597100+0x4 |
| L27853 | Run 426000, then delete self on bit 0 | 0 | L27848+0x4 |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists. The cells marked “stored at” report separate dword checks.

**Confidence.** The loop strides and calls distinguish a pointer walk from nested destruction. The two forwarders pass the receiver unchanged.

**Unknown.** Element identities outside these paths.

## Word-key buckets

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-932 | In ROM1, two word lookups use (key >> 4) modulo the bucket count. One copies the value and the other returns the node. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### UNIT-932

Both lookups divide by +0x8 before testing the bucket array +0x4. Links are at node offset zero. Cleanup walks buckets and links, frees +0x4, clears +0x4/+0xc/+0x10, calls R1355 on +0x14 and clears +0x14.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27854 | Compare node word +0x8, copy +0xc on hit and return 1, else 0 | 0 | - |
| L27855 | Clear chains, retain table identity | 4 (L09211) | - |
| L27856 | Install 597130, clear chains, install L00575 | 1 (L27857) | - |
| L27858 | Clear chains, retain table identity | 3 (L09211) | - |
| L27859 | Install 597118, clear chains, install L00575 | 1 (426500) | - |
| L27857 | Run L27856, then delete self on bit 0 | 0 | 597130+0x4 |
| L27860 | Run 425480, then delete self on bit 0 | 0 | 597118+0x4 |
| L27861 | Read key through pointer, write bucket index even on miss, return matching node or null | 1 (R0483) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** The same shift, division and word comparisons lead to different output stores. The clearing loops retain the bucket count.

**Unknown.** Protection against a zero divisor upstream.

## Buffer sizing

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-933 | In ROM1, word append and two dword resizers preserve old entries on growth, while the independent replacement helper can store a count without allocating. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### UNIT-933

The word and dword growth paths use +0x4 data, +0x8 count, +0xc capacity and +0x10 increment. For an existing buffer with zero increment they clamp count/8 to 4..1024 and take the larger of capacity plus increment and the request. New elements are zeroed before use.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27862 | Fixed zero request, free nonnull +0x4 and clear +0x4/+0x8/+0xc. Larger-size arms bypassed | 0 | - |
| L27863 | Append low word at old count, stride 2, return old count | 0 | - |
| L27864 | Read dword +0x8 | 0 | - |
| L27865 | Resize stride 4, update increment unless −1 | 17 (R1783) | - |
| L27866 | Zero 0x10 bytes per record, walk addresses only | 4 (R0391) | - |
| L27867 | Second stride 4 resizer, same −1 rule | 4 (R0391) | - |
| L27868 | Release +0x4, allocate and zero 4n only if argument two is nonzero, always store n at +0x8 | 2 (R0483) | - |
| L27869 | Zero 0x24 bytes per record, then L25867 on nonnull addresses sets +0x14 to zero and +0x18 to one | 2 (L26275) | - |
| L27870 | Zero 4 bytes per record, then walk addresses | 0 | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** The fixed request, old-count store and conditional allocation separate clear, append and replacement. The 0x24 loop contains a second call.

**Unknown.** Use with negative sizes and overflow.

## ROM1 helper calls and world teardown

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-953 | ROM1: mission end and server shutdown end the map by one routine, `L27961`: its cell records and side lists, then the storage (High). The 13 other helpers listed here decide nothing in play by themselves (Medium). | High / Medium | ✔ promoted | [EXP-0808](../experiments/EXP-0808-gaps-town/) |

### UNIT-953

The table gives direct callers with sites, or stored addresses.
VIDEO-103 names one call to L20540. UNIT-260 uses L22107 as a
range endpoint. A dash means
no direct call, jump or stored pointer found by the searches below.

| Entry | Caller and site or pointer location | Operation |
|---|---|---|
| L27685 | L07745 at L27962 | Passes a holder and index to L27684 for a four-byte-slot text copy and returns the holder. |
| L27963 | — | Constructs three members of a message-lines object, stores a rectangle and sets +0x5c to one. |
| L20540 | R0509 at L27964 and L27965, R0620 at L27966 | Frees the old array, optionally allocates and clears count times four bytes, stores count. |
| L13172 | — | Default chat container construction and child setup. |
| L13173 | — | Two-argument chat container construction with the same child setup. |
| L27967 | — | Returns base at +4 plus four times the index without loading the element. |
| L13155 | pointer at L16171 | Returns the class descriptor address L10352 whose first pointer names CGameObject. |
| L27968 | L26804 at L27969 | Unlinks a node, repairs endpoints or neighbours and passes the node to L23162. |
| L27970 | pointer at L27971 | Runs list cleanup and releases the object if the low flag bit is set. |
| L27972 | R0067 at L27973 and L27974 | Returns the argument plus eight. |
| L13134 | L02449 at L27975 | Returns +0x104c. The packet pump branches on the value. |
| L27976 | L25365 at L27977 and L27978 | Transfers four times count bytes. Stream +0x14 bit 0 clear selects write, set selects read. |
| L22107 | — | Runs R0124 then clears +0x8b0, +0x8b4, +0xa48, +0xa49 and +0xa4c. |
| L27961 | L26805 at L27979 | Ends the server map members in the order below. |

The mission-end path R0826 at L27980 and shutdown R1540 at
L27981 each pass the non-null map from L04624 to L26805 with flag
one. Both clear the global afterwards. The wrapper runs L27961 first
and frees the outer block only when the flag's low bit is set.

1. Clear the scratch list of the search for a cast's cell at +0xa4538
   through R0439 and the list at +0xa451c through L26547. The second
   was found unused (SAV-2013).
2. Call L18486 on +0x585cc. Its body returns immediately.
3. Clear the cell records at +0x540b4 through L26544 (TERR-423).
4. Drain the word list +0x54098, then the two tables from cell to dword
   +0x5407c and +0x54060. All three were found unused (SAV-2013). For the
   latter two the bucket array is freed first. All three release pooled
   storage.
5. Call the list destructor L18485 on +0x5400c.

**Confidence.** High for the roles, order and explicit references. The
7,609 listings out of 7,653 registry entries give eleven direct calls to
the fourteen bodies and two to the wrapper. A separate .text scan for
relative calls and short and near unconditional jumps agrees, with no
jump hit. A dword search across raw PE sections gives the two pointers.
Medium for no play decision in those bodies. The branches inspected
choose storage, link, stream and cleanup operations.

**Unknown.** Runtime use through calculated addresses, including dispatch
through the two stored pointers. Missing listings and computed branches
prevent a complete caller claim.

## The word past the speaker list, in play (EXP-0814)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-987 | ROM1, one unit selected: the word past the speaker list was 0 in 7 of 10 answers, an address near the list in 3. One written draw of 32767 met 0 and play went on; another met base+0x10 and the program ended. | Medium | ● active (amended) | [EXP-0814](../experiments/EXP-0814-rom1-runs-7/EXP-0814.md), [EXP-0818](../experiments/EXP-0818-rom1-runs-9/EXP-0818.md) |

### UNIT-987

Readings `evidence/runs/readings.md`, "The word past the speaker list". EN, a new game, mission 10, the hero selected by a marquee; list of 1, capacity 1.

- Word at list base + 4, read at the draw `L12874`: 0 seven times, base + 0x10 twice, base + 0x18 once. It is the address of memory in the heap, not of a unit.
- The random state was written so that the draw was 0x7fff. In both answers the word past the list was taken at `L24486`.
- With 0 there the order went on, no unit was taken as the speaker, and play continued.
- With base + 0x10 there the program called address 0 (fault `c0000005`) and ended. No written draw met base + 0x18.

**Confidence.** Medium: ten answers of one session, one forced draw of each kind. The draw of 32767 was written, not waited for: one draw in 32,768.

**Unknown.** The share of 0 in a long play. Other list sizes: `UNIT-1001`.

**Amends.** `UNIT-722`. **Extends.** `UNIT-734`, `VIDEO-068`.

**Amended.** `UNIT-1001`: 37 answers with 1 to 13 units selected; a written draw that met a unit of the server ended the program too.

## The guards of mission 151 whose protections the script renews (EXP-0817)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-997 | ROM1, mission 151: the script lays four Protections on two mages and two axemen again every 16 sub-ticks. Those four words read 95 before a SAVE, in it and after its LOAD; Astral 25. Its absorption of 200 lasts 2 of each 16. | High / Medium | ● active | [EXP-0817](../experiments/EXP-0817-rom1-runs-8/EXP-0817.md) |

### UNIT-997

Table `evidence/runs/q8-each-tick.tsv`; readings `evidence/runs/readings.md`, "The protections of mission 151". EN, map units 250, 251 (type 24, mages), 252, 253 (type 9) and 205. The triggers of the four casts and the one named "Absorb Units" repeat
and their only check is a constant that is true.

| Moment | 250, 251: Fire, Water, Air, Earth, Astral | 252, 253 | 205 |
|---|---|---|---|
| first SAVE, sub-tick 1 | 55 55 55 50 25 | 55 55 54 56 25 | 100 each, absorption 240 |
| live, first reading after the entry and two later | 95 95 95 95 25 | 95 95 95 95 25 | 8 each, absorption 0 |
| SAVE of the original after that | the same; modifiers 80 80 80 75 0 | the same; modifiers 80 80 79 81 0 | 8 each, absorption 0 |
| live after the LOAD of it, twice | 95 95 95 95 25 | 95 95 95 95 25 | 8 each, absorption 0 |
| a second SAVE after the LOAD | the same | the same | 8 each, absorption 0 |

- The number. Each has Spirit / 2 = 25 and worn modifiers 25 to 31; the spell adds 50. The sum passes the bound Spirit / 2 + 70 of `MAGIC-908`, so 95 is stored.
- The effects. Each of the four has four effects of amount 50 in both saves. The remaining times are 5662 in the first and 5660 in the second, after 25 s more of play: the script lays them anew, and the protections of these guards do not run out.
- Absorption. In 285 sub-ticks watched for 250 and 252, `+0xc0` was 200 in 2 of every 16 and else 0 and 10. The script stores 200; two sub-ticks later the Protections land and their derive takes it away.
- 205 loses his authored 240 and 100 to the first effect, as `UNIT-389` says. A LOAD does not bring them back.
- Written by hand: the mission word before the entry, and the health of the party and of a few creatures.

**Confidence.** High for the words read. Medium that a blow in those 2 sub-ticks meets the 200: no blow was made.

**Unknown.** The sub-ticks between the first SAVE and the first reading.

**Extends.** `UNIT-786`, `UNIT-389`, `UNIT-321`, `MAGIC-908`, `SAV-1813`.

## Recompute at the start of a mission (EXP-0819)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-1005 | ROM1: the mission start order computes every hero and man of the player anew with his whole experience, so his maximum of health and mana may rise. Seen once: old maxima in the town, new ones in the restart save of sub-tick 1. | High / Medium | ● active (amended, branch candidate) | [EXP-0819](../experiments/EXP-0819-last-readings/EXP-0819.md), [EXP-0818](../experiments/EXP-0818-rom1-runs-9/EXP-0818.md) |

### UNIT-1005

RU and EN are one file.

- **Where.** The client's order 0x46, kind 3, at the start of a mission calls the recompute (class slot `+0x50`, `R0280`) for each unit in the player's list (`L07740..L14420`, the call at `L08636`). The arm returns when `[L00004]` is 0 (`L00565`). It comes with the first step, before the restart save (Medium, `MOVE-142`)
- **Which total.** The sum at `+0x130`. An award adds to it at once (`L03945`, `L03948`), but calls the recompute only when a level rises (`L04468`)
- **Before it.** The join of the mission `R0065` recomputes a member only when he is newly made, or when the server's flag `+0x134` gives him six full values (`L09276`). At the victory `R0826` a member under a spell is recomputed when the spell is ended (`L09066`)
- **Current points.** The victory fills health and mana to the old maximum. The recompute only cuts them to the new one (`L22047`), so a member may start a few points short of the full bar and regenerate them (Medium)
- **The second game differs**: `R2-ENGINE-7618`

**Confidence.** High for the call, its list and the total (`MOVE-142` read the call first). Medium for its time and for the few points short: no store of the current health was found on the way, and one member was compared once.

**Unknown.** The same for a warrior who earned experience, and for a member whose new level was reached in the same mission.

**Amended.** EXP-0818 saw it once (EN, mission 31 to mission 30). A mage earned 78 points of experience; the last recompute was at 1596 of 1671. Her maxima stayed 22 and 137 at the last sub-tick, after the victory, in the town and in a town
SAVE. The start order recomputed her, call `L08636`, with the clock at 0 when the step began; the call was logged at a second entry from the town SAVE, which then ended with the fault at `L28034`. The restart SAVE, sub-tick 1, holds health 22 of 23 and mana 137 of 139. So the maxima rise at the entry and the points stay as they were.

**Extends.** `MOVE-142`, `MOVE-122`, `UNIT-351`, `HERO-264`, `PARTY-ENDCULL-026`.

## The word past the speaker list with more units selected (EXP-0818)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-1001 | ROM1, 1 to 13 units selected, 37 answers: the word past the speaker list was 0 in 14, an address near the list in 10, else another word, four times a unit of the server. A written draw of 32767 met one and the program ended. | Medium | ● active | [EXP-0818](../experiments/EXP-0818-rom1-runs-9/EXP-0818.md) |

### UNIT-1001

Table `evidence/runs/q2-speakers.tsv` (`speakers.py`); readings `evidence/runs/readings.md`, "The word past the speaker list". EN, mission 121, persons called by a typed code.

- Lists of 1 (5 answers), 4 (6), 5 (2), 6 (4), 7 (2), 8 (2), 9 (4), 10 (4), 12 (5) and 13 (3) members. 0 stood in 14 answers, an address within 0x100 bytes of the list in 10, four printable bytes in 2.
- The other 11 words were addresses of three server units (4 answers), `L00575`, other addresses in the heap and 0x8080.
- The forced case. Six members, capacity 9, the draw written to 32767. The word was `0521d878`, the server's unit of a called person. It passed the test of the chooser, was called as a drawable, and the program ended with the fault
  `c0000005` at `L28035`.
- By `UNIT-722` a draw of 32767 is one in 32,768 answers.

**Confidence.** Medium: one session; the draw was written.

**Unknown.** The share of 0 in a long play, and the RU edition in play.

**Amends.** `UNIT-987`, `UNIT-722`. **Extends.** `UNIT-734`.

## A person called by the summon code (EXP-0820)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-1007 | ROM1, EN: `#summon hero F_Kadagan` names no `Humans` row, so that person has 0 at `+0x3c`; after health -12 was written to him the program ended with a fault at `L28035`, in two launches. | High / Medium | ● active (branch candidate) | [EXP-0820](../experiments/EXP-0820-rom1-runs-10/EXP-0820.md) |

### UNIT-1007

Readings `evidence/runs/readings.md`, "Persons called by `#summon hero`".

- `L28036` loads `[actor+0x3c]`, adds 8 and calls `L27568`, which reads the word at `+8`. With `+0x3c` 0 it reads address 0x10. The caller reads the length of the dying.
- The name has no row (the rows are `F_Kadagan1`..`4`), so `L13969` never stores `+0x3c` (`HERO-163`).
- Two launches ended so. Both deaths were made by health -12 written into memory. In a later launch the word was read: 0 for the called person, a pointer for a man of `#summon M71_VilliageClubmenNPC`. Such men die without the fault.
- A person of a name that has a row was not killed; by the read he has a row pointer (Medium). An ordinary game types no code.
- The same address faults for another reason in `UNIT-1001`.

**Confidence.** High that a 0 there faults and that a name with no row leaves 0 (`HERO-163`). Medium for the two faults: written health, `+0x3c` read in one later launch.

**Extends.** `UNIT-741`, `HERO-163`.

## The main unit of a selection (EXP-0821)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| UNIT-1010 | ROM1: with two or more units selected and no object under the pointer the panel shows only UNITS SELECTED and the count; the pack says NO HERO SELECTED. A hovered object is shown instead. The voice is drawn among heroes, if any. | High | ● active (branch candidate) | [EXP-0821](../experiments/EXP-0821-rom1-selection-main/) |
| UNIT-1011 | ROM1: in the selection walk the drawable made last is first in its bucket. At a mission start of a party never reordered by a LOAD, numbers 1 to 15, the companion who joined last is first and the hero last. | High / Medium | ● active (branch candidate) | [EXP-0821](../experiments/EXP-0821-rom1-selection-main/) |
| UNIT-1012 | ROM1: a SAVE and LOAD can change the main unit of the same selection. After one order to hero 1 and companions 2, 3, 4 it was 4 before the SAVE and 2 after the LOAD. | High / Medium | ● active (branch candidate) | [EXP-0821](../experiments/EXP-0821-rom1-selection-main/) |
| UNIT-1013 | ROM1: a unit keeps its place in the walk while its drawable lives; hiding only drops it from the selection; a new unit enters at the head of its bucket. A joined or dead unit: by code only (Medium). | High / Medium | ● active (branch candidate) | [EXP-0821](../experiments/EXP-0821-rom1-selection-main/) |

### UNIT-1010

Readings `evidence/runs/readings.md`, "What the panel shows"; addresses `evidence/windows.tsv`.

- Figure. The painter `R0389` takes the first selected unit `view+0x138` only when the count `view+0x140` is exactly 1 (`L28037..L28038`). Above 1 it draws two centred lines of `main.txt` and the count
  (`L28039..L28040`). A hovered object that resolves is drawn first, whatever the count (`L28041..L28042`, `MENU-070`).
- Card. `R0349` takes the hovered object first (`L20604..L28043`) and takes `view+0x138` only at count 1 (`L06400`, `MENU-070`, `MENU-207`).
- Pack. The strip gets a unit only when the count is 1 (`L11208..L28044`, `MENU-478`).
- Hover text of the figure: the same test (`L28045..L28046`).
- Seen, EN, mission 140, four heroes in a frame: "UNITS SELECTED: 4", an empty card, the strip "NO HERO SELECTED". The spell strip was drawn with its spells.
- Seen for four heroes only. By the code the count alone decides the figure and the card when no object is hovered; the strip also tests the class bit at count 1 (`MENU-478`).
- Voice. After a frame `R0212` asks `R2089` for a speaker (`L12846`), and that routine draws one of the selected heroes, and without a hero one of the other humans (`VIDEO-068`, `UNIT-722`). Seen: with unit 4 first in the walk, unit 3 spoke; after a LOAD, with 2 first, 2 spoke.
- So the figure, the card and the strip do not show the first unit of the walk (`UNIT-440`) while several are selected. It is the first id of an order (`AI-1019`).

**Confidence.** High for the figure, the strip and the hover text: the tests are read and the picture agrees. High for the empty card: `R0349` takes `view+0x138` only at count 1 (`L06400`, `MENU-070`) and the picture agrees. High for the speaker: read, and seen to differ from the first unit.

**Unknown.** What else reads `view+0x138` while several units are selected. The missing read: a census of the reads of `view+0x138` and `+0x140`.

**Amends.** `UNIT-440` (what the primary is for). **Extends.** `MENU-070`, `MENU-207`, `MENU-478`, `VIDEO-068`, `UNIT-722`, `AI-1019`.

### UNIT-1011

Readings `evidence/runs/readings.md`, "The walk"; model `walk.py`; addresses `evidence/windows.tsv`.

- Sends. The join `R0131` sends the hero `Player+0x34` first (`L03739`), then `L03114` sends the hero, the world list from its head (`L03789`) and the dead (`L03791`). No sight or owner test stands there.
- World list at a mission start: the map's units, then the party in the order in which it joined (`MOVE-472`).
- Map of the client. An unknown id makes a drawable, put at the head of its bucket (`L28047..L10178`). A known id keeps its place. So in one bucket the walk is the reverse of the first sends, a kept drawable keeps the place of its first send, and the hero, sent first, is last.
- Between missions. `R0809` keeps the drawables of the player's living heroes (`L28048..L28049`) and deletes the others, hired men among them. A companion added in town is sent at once (`L12986`), so he goes to the head.
- Ids. The hero has 1 and the companions 2, 3, 4 in the saves read. An id is the lowest free one (`SAV-ID-015`). Each opening of the hire list marks 15 (`TAVERN-077`), so by the allocator men hired after it have 16 or more; one set was seen, 18, 19, 20.
  Numbers 16 to 271 stand in buckets 1 to 16, behind the heroes. From 272 the buckets repeat (`AI-1828`) and such a man can stand in bucket 0.

| Selected (own ids) | Walk seen | Main |
|---|---|---|
| hero 1, companions 2, 3, 4 | 4, 3, 2, 1 | 4 |
| hero 1, companion 2 | 2, 1 | 2 |
| hero 1, companion 2, hired men 18, 19, 20 | 2, 1, 20, 19, 18 | 2 |
| the same and a person called in play, id 7 | 7, 2, 1, 20, 19, 18 | 7 |

Only the row of companions 2, 3, 4 was seen at a mission start; the rows of two heroes and of the hired men were seen after a LOAD; number 7 came from a typed code. Hired men after a hire in the same session were not seen.

- So the hero is main when he is alone, or when all others selected have numbers in later buckets, as with hired men of numbers 16 to 271 only.
- A frame and the digit key give the same main unit (seen). The order of picking plays no part (`AI-1828`).

**Confidence.** High for the sends, the insert and the walk: read, and four walks agree. Medium for the ids 1 to 4 as a rule of the campaign, and for hired men behind the heroes: an id freed by a corpse is used again, numbers from 272 on reach bucket 0, and only one hired set was seen.

**Unknown.** The id of a companion who joins after several openings of the hire list with no LOAD between; by the allocator it can be 16 or more, and then he stands behind the hero. Run: several openings of the hire list, a companion joins, no LOAD, read his number in `view+0x9bc`.

**Extends.** `UNIT-440`, `AI-1828`, `MOVE-472`, `TAVERN-077`.

### UNIT-1012

Readings `evidence/runs/readings.md`, "SAVE and LOAD"; model `walk.py`.

- Ids stay (`SAV-ID-015`). The client's map is emptied (`R1301`, called at `L13685` before the LOAD driver `R1284`), and the join sends all anew, hero first.
- The world list after a LOAD goes by the saved Groups and their members (`MOVE-472`, `SAV-1777`). An order puts the selected units into one new Group in the order of the walk (`AI-1019`). So that Group holds 4, 3, 2, 1, the sends come in that order,
  and the walk after the LOAD is 2, 3, 4, 1.
- With no order given between, the Groups were 1, 2, 3 and 4, and the walk after the LOAD was the same, 4, 3, 2, 1.
- The hero stays last of his bucket in every case.
- The selection and the digits come back with the LOAD (seen).
- While several units are selected the change shows in no figure, card or strip (`UNIT-1010`). What it changes is which number stands first in the next order record (`AI-1019`, `AI-1828`). No difference a player sees is known.

| State | Groups | Walk | Main |
|---|---|---|---|
| mission entry | 1 2 3, 4 | 4, 3, 2, 1 | 4 |
| SAVE and LOAD of that state | 1 2 3, 4 | 4, 3, 2, 1 | 4 |
| a move order to all four | 4 3 2 1 | 4, 3, 2, 1 | 4 |
| SAVE and LOAD of that state | 4 3 2 1 | 2, 3, 4, 1 | 2 |

**Confidence.** High for the mission: the parts are read, the result was derived before the LOAD and seen. Medium for a LOAD in a town: it refills the list the same way (`MOVE-472`); two towns were seen after a LOAD, none after an order.

**Unknown.** A LOAD in a town after an order. Run: in a town, SAVE after an order, LOAD, start the next mission, read the walk.

**Extends.** `MOVE-472`, `SAV-1777`, `AI-1019`, `UNIT-440`.

### UNIT-1013

Addresses `evidence/windows.tsv`; one reading in `evidence/runs/readings.md`, "The walk".

- Out of sight. `R1505` sets `+0x78` and clears the selected flag `+0x7c`; it removes nothing from the map. When the unit is seen again it stands at its old place, unselected. A unit of a Player with relation mask 8 (bit 3) is never hidden by sight,
  only by bit 0x80 of `+0x18c` (`L28050..L28051`). The local player's word for himself carries that bit (`UNIT-673`), so an own unit is not hidden by sight.
- A second full send of a known id finds the entry and moves nothing (`L28047`).
- A unit that joins from the map keeps its id and its place. `R0064` changes its owner and it is sent again (`SAV-1848`, `MOVE-472`).
- A unit made in play is new to the map: head of its bucket. Seen with a person of `#summon hero`, id 7: first of all.
- Dead. The drawable goes when its slot `+0x3c` returns 0 (`L02473..L28052`) or by message 0x6a. The others keep their order. The next flagged one of the walk is then the main one (`UNIT-440`).
- An id is freed at the last stage of a corpse and used again (`SAV-ID-015`). Its new owner enters at the head.

**Confidence.** High for the hiding, the insert and the known id. Medium for the join and the dead: no run, and the list of removals is that of the routines named here.

**Unknown.** A joined, a dead and a hidden unit were not seen. Run: in one mission, a unit joins by a script, one selected unit dies, one unit goes out of sight and returns; read `view+0x9bc` before and after each. Other removals from the map: a census of the callers that remove from `view+0x9b8` was not made.

**Extends.** `UNIT-440`, `UNIT-673`, `UNIT-685`, `PARTY-102`.
