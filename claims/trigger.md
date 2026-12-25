# Claim registry — TRIGGER (the runtime that evaluates a map's authored mission script)

Level 2 ledger. Index: [registry.md](registry.md) · spec: [`formats/trigger/format.md`](../formats/trigger/format.md). Legend: `✔ promoted` (also in the spec) · `● active` · `✖ retracted`. IDs are permanent.

This ledger is the **other half** of `claims/alm.md`'s type-7 rows. Those describe what a
map *stores*; these describe what `rom.exe` *does with it* — who evaluates the conditions,
on which clock, what can be tested, what a fired trigger can do, whether it fires again,
what survives a save, and what decides the mission is over. The map's bytes stay in
`claims/alm.md`; the clock and the session object are `claims/session.md`; the save
container is `claims/sav.md`.

Vocabulary note, because the engine's own words differ from the editor's: a condition is an
**instant**'s counterpart called a *check*, an action is an *instant*, and a trigger is a
*pattern* (`"Failed to create check %d %s"`, `"Failed to create instant %d %s"`,
`"Reference to suspicsious instant (%d) from pattern %d."`).


## Evaluation, storage and binding

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-EVAL-001 | One pass per full tick evaluates the whole script, and it runs on the full-tick clock, not the actor clock. | High | ● active (contested) | [EXP-0080](../experiments/EXP-0080-mission-triggers/) |
| TRIG-STORE-002 | The script compiles into three flat stores on the session and a 100-int register file, and both caps are stated twice. | High | ● active | [EXP-0080](../experiments/EXP-0080-mission-triggers/) |
| TRIG-COND-003 | The condition vocabulary is a 22-arm jump table at `L12295`, opcodes 1..22, and two of its arms are dead. | High / Medium | ● active (amended, partially retracted) | [EXP-0080](../experiments/EXP-0080-mission-triggers/) |
| TRIG-ACT-004 | The action vocabulary is a 34-arm jump table at `L00566`, opcodes 1..34, one arm dead, and an out-of-range opcode is a logged no-op. | High / Medium | ● active (amended) | [EXP-0080](../experiments/EXP-0080-mission-triggers/) |
| TRIG-GROUP-005 | Action opcode 6 is a second dispatch on its own first parameter, and the editor can author one form the engine does not implement. | High | ● active (amended) | [EXP-0080](../experiments/EXP-0080-mission-triggers/) |
| TRIG-CMP-006 | The six comparison codes are `==` `!=` `>` `<` `>=` `<=` in exactly that order, the three pairs are ANDed with short-circuit, and a code above 5 is permanently false. | High | ● active | [EXP-0080](../experiments/EXP-0080-mission-triggers/) |
| TRIG-FIRE-007 | Firing is latched per trigger by a byte on the session, and `ALM-TRIG-047`'s `+0xb4` word is the switch between fire-once and fire-every-tick. | High | ● active | [EXP-0080](../experiments/EXP-0080-mission-triggers/) |
| TRIG-SAVE-008 | The world-half session block is restored before the map trigger programme is rebuilt; the formerly published load order was reversed. | High / Medium / Unknown | ● active (partially retracted, amended) | [EXP-0080](../experiments/EXP-0080-mission-triggers/), [EXP-0086](../experiments/EXP-0086-saves/), [EXP-0252](../experiments/EXP-0252-sav-world-reconstruction/), [EXP-0254](../experiments/EXP-0254-sav-reconstruction-sufficiency/) |
| TRIG-END-009 | Script actions increment win/loss counters; reporting is ordered and mode-qualified. | High | ● active (partially retracted, amended, superseded) | [EXP-0080](../experiments/EXP-0080-mission-triggers/), [EXP-0101](../experiments/EXP-0101-mission-end/), [EXP-0274](../experiments/EXP-0274-defeat-modes/) |
| TRIG-BIND-010 | What the binder keeps, drops and never checks. | High | ● active (amended, partially retracted) | [EXP-0080](../experiments/EXP-0080-mission-triggers/) |
| TRIG-REC-011 | The three runtime records, and why the runtime's field offsets are four bytes below the file's. | High / Medium | ● active | [EXP-0080](../experiments/EXP-0080-mission-triggers/) |
| TRIG-INI-012 | `World\Mission\<n>.ini` is a mission-authoring text overlay, its absence costs nothing, and no part of the trigger machinery reads it. | High / Medium | ● active | [EXP-0080](../experiments/EXP-0080-mission-triggers/) |
| TRIG-DROP-013 | The one authored action the engine consumes at load time rather than at runtime is the drop table, and the two halves meet exactly. | High / Unknown | ● active (amended) | [EXP-0080](../experiments/EXP-0080-mission-triggers/), **[EXP-0096](../experiments/EXP-0096-campaign-mission/)** |
| TRIG-DIST-014 | Every distance a check computes is CHEBYSHEV, all five arms share one helper, and the editor's "circle" is a square. | High / Medium | ● active | [EXP-0101](../experiments/EXP-0101-mission-end/) |
| TRIG-COUNT-015 | Check opcode 1 — the editor's *"How many units contains this group"* — is FIVE instructions and walks nothing. | High | ● active | [EXP-0107](../experiments/EXP-0107-group-count/) |
| TRIG-GRPLIST-016 | `group+0x0c` is the group's own `CObList` element count, and the counted list is the group itself — not the embedded list at `group+0x20`. | High | ● active | [EXP-0107](../experiments/EXP-0107-group-count/) |
| TRIG-REAP-017 | Teardown takes an actor out of its group in the same sub-tick teardown itself fires, so the population checks are living-of-the-torn-down-only behaviourally while containing no health test. | High / Medium / Unknown | ● active (amended) | [EXP-0107](../experiments/EXP-0107-group-count/), [EXP-0385](../experiments/EXP-0385-dying-and-crossing-tick/EXP-0385.md), [EXP-0570](../experiments/EXP-0570-empty-groups/EXP-0570.md) |
| TRIG-EMPTY-018 | The shipped scripts of both roots author this check almost exclusively as *"is this group wiped out"*, and under a count-everything reading 81 of their 92 comparisons would be permanently false. | High | ● active | [EXP-0107](../experiments/EXP-0107-group-count/) |

### TRIG-EVAL-001

`R0147` computes `server+0x04 % 16` (`L12296`…`L12297`, the same signed modulo `SESS-TICK-004` reads) and on phase **6** (`L00848` compares the phase with 6) calls `R0076` on the object `[L00004]` — the session — and the player list `[L00380]` as its one argument (`L12298`…`L00279`). `R0076` calls `R0433` (`L08519`), which evaluates **every** check, then `R0428` (`L01869`), which evaluates **every** pattern and runs the instants of those that pass, and only then walks players → groups → units. By `SESS-CLOCK-005` a sub-tick is `1000/R` ms with `R` defaulting to 16, so at the shipped default the trigger pass runs **once per 992 ms** while an actor's `vt+0x18` runs sixteen times in the same span. The dedicated-server loop `R0075` states the same cadence independently: one `R0076`, then a 16-iteration `R0193` loop, then `Sleep` to a 1000 ms period. There is **no event dispatch and no queue**: nothing anywhere in the machinery is called from a unit, a command or a message **`R0076` has two halves and a parallel lane read the other one the same day.** `AI-*`'s EXP-0082 reached this routine from the actor side and derived the **same** cadence from the **same** instructions — `L00279` after the signed modulo at `L00280`…`L00281` — so the once-per-full-tick period is stated by two independent readings and this clause is published High rather than Medium on that ground alone. Division of labour inside the routine: the two calls named here (`L08519`, `L01869`) run **before** the walk of players → groups → units that EXP-0082 reads at `L00282`, so **the whole authored script is evaluated before any AI group acts in the same tick**, and a consumer must preserve that order.

**Confidence.** High (the modulo, the phase constant, the two calls and the `ECX` are named instructions in two routines read whole; the wall-clock statement in `R0075` is a second, independent derivation of the same period)

**Amended.** The former table marked this claim contested without a separate note; the readings are those in the claim text.

### TRIG-STORE-002

`R1289` allocates `session+0xc2ac` = the **check list** (`new 0x1c`, vtable `L12299`), `session+0xc2b0` = the **instant array** (`new 0x14`, vtable `L12300`), `session+0xc2b4` = the **pattern list** (`new 0x1c`, vtable `L00574`), and zeroes two fixed arrays: `REP STOSD ECX=0x64` at `session+0xbd34` — **100 signed int result slots** — and `REP STOSD ECX=0xfa` at `session+0xbec4` — **1000 latch bytes** (`L12301`…`L12302`). The serializer `R0270` states both again as `Write` lengths `0x190` and `0x3e8` (`L08308`, `L12303`). **A check owns exactly one slot**, its own subscript, and writes it once per pass; an instant writes a slot only through opcodes 3 and 8. **The builder `R0067` bounds-checks neither array**, so a map with more than 100 conditions overwrites the latch array and one with more than 1000 triggers runs off the end of it. Corpus maxima over 38 maps: **64** conditions and **36** built patterns (`evidence/census.csv`)

**Confidence.** High (the two `REP STOSD` counts and the three allocations are named instructions in one constructor; the serializer's two lengths are an independent statement of the same two numbers; the absence of a bounds check is a read of the builder's own loops)

### TRIG-COND-003

`R0433` copies the 80-byte check record out of the list node (a 0x14-dword block copy at `L12304`), reads the opcode at `rec+0x04`, bounds it (opcode − 1 compared with 0x15, above jumping to `L12305`) and dispatches (`L12306`). Table re-read out of the PE through its own section table: 22 entries, and the two dwords past it decode as code. **Arms 11 and 13 point at `L12305`** — the loop's own continue label — so those opcodes are dispatched and write nothing, leaving the slot at its previous value. Arm by arm, with what each writes into its slot: `evidence/rom-vocabulary.md`. Three of them are not value tests at all: **18 writes no slot and increments the lose counter `session+0xb3b4`** when its unit is dead (`R1288`), **22 moves an object** it finds at a cell before answering (`R1616` → `R1055`), and **19 just copies another slot** (`R2052`), which is how a mission variable is read. A check whose opcode is `0x10002` is never dispatched: `R0067` gives it a slot and presets that slot to the node's `value[0]` (`L07782`) — **that is the engine's entire notion of a mission variable**

**Confidence.** High for the table, its extent, the dead arms and the three structural oddities (the bound is the routine's own `CMP`, the table was read out of the PE, and each arm was read at instruction level) / **Medium** for the *meaning* of arms 4, 9 and 20, whose fields (`unit+0x94`, `unit+0x158`'s sub-object, `actor+0x42`) are located and not interpreted

**Amended.** TRIG-CHECKGEOM-130, TRIG-LISTREAD-131 and TRIG-CHECKCOUNT-132 state the bounded operations of checks 2/3/5/6/7, 8 and 20. The unconditional movement implication for check 22 is partially retracted: TRIG-CELLRESULT-133 proves that it attempts relocation and records lookup success even on a relocation refusal. The table, dead arms and other supported clauses stand.

### TRIG-ACT-004

`R0262` copies the 72-byte instant record (a 0x12-dword block copy at `L12307`), reads the opcode at `rec+0x04`, bounds it (opcode − 1 compared with 0x21, above jumping to `L12308`) and dispatches (`L12309`); the default arm formats `"Script: Bad instant %d"` (`L08498`) and returns. Table read out of the PE: 34 entries, the two dwords past it decode as code. **Arm 9 points at `L00892`**, the routine's own epilogue. The complete effect list is `evidence/rom-vocabulary.md`; the four a consumer cannot do without are **4 = `session+0xb3ac++` (win)**, **5 = `session+0xb3b4++` (lose)**, **3 = `slot[p0] = p1`** and **8 = `slot[p0]++`**. Two opcodes never reach this dispatch: `0x10002` (the drop table, `TRIG-DROP-013`) and `0x10003` are consumed by the builder; any other opcode `>= 0x10002` — the catalog declares `0x10004` — falls through the jump to `L12310` at `L12311` and is **silently discarded with no message at all**

**Confidence.** High for the table, its extent, the dead arm, the default arm and the four named effects (each is a named instruction; the table was read out of the PE) / **Medium** for arms 7, 21, 23, 24 and the four a routine in the same code region calls, whose callees were located and not read — arm 21 is *the* spawn call `R1138(p0,p1,p2,p3,p4, p5 ? p5 : 99)` and its six-argument order is **not** interpreted here

**Amended.** TRIG-ACTIONWRITE-135 adds the own-body effects of actions 1 and 31; the latter remains Medium through its unresolved virtual predicate. AI-SCRIPTGUARD-625 adds action 27 with a bounded relocation dependency. The original table and other grades stand.

### TRIG-GROUP-005

Arm 6 calls `R0156(rec)`, which switches on `p0 − 1` and returns without acting for any value outside its ten cases. Implemented `p0`: **1, 2, 3, 4, 5, 10, 11, 14, 15, 17** (`evidence/rom-vocabulary.md`). The shipped catalog declares **eleven** signatures sharing opcode 6 with `Par0` `Const` literals `1 2 3 4 5 10 11 14 15 17 18` — so literal **18 is authorable and inert**. Shipped maps use nine of the eleven (135 nodes; `evidence/sub6.txt`), never 17 and never 18, so the inert form is not exercised by anything that ships. This is the mechanism behind `ALM-TRIG-045`'s "the literal that selects among the eleven signatures sharing opcode 6": the literal is a **runtime** subscript, not only an editor label

**Confidence.** High for the sub-dispatch and its ten cases (one routine read whole; the fall-through is the switch's own missing case) / High for the 11-vs-10 difference (the catalog is a shipped file this repo did not author and the literals were parsed from it, `evidence/sub6.txt`)

**Amended.** TRIG-GROUPBOUNDS-136 fixes the compiled parameter widths and the empty-group path of subcommand 17. The eleven-versus-ten catalogue distinction remains; later movement is not established by this dispatch.

### TRIG-CMP-006

`R0428` reads a triple `(a, b, code)` from the pattern's condition list (`L12312`…`L12313`), bounds it (the code compared with 0x5, above jumping to `L12314`) and dispatches through the **6-entry** table at `L02136` (`L12315`). Each arm loads `session[0xbd34 + a*4]` and `session[0xbd34 + b*4]`, does one `CMP`, and takes one conditional jump: `JZ`, `JNZ`, `JG`, `JL`, `JGE`, `JLE` for codes 0..5 in table order. The accumulator starts at 1 (`L12316`), any failing arm zeroes it (`L12314`) and the loop leaves for the next pattern immediately (`L12317`, zero test), so the pairs are a **short-circuit AND** and there is no OR anywhere. This settles `ALM-TRIG-047`'s Unknown, which had the alphabet as a plausible reading only. Corpus, over the 550 bound pairs of the 38 shipped maps: codes 0/1/2/3/4/5 appear 276/38/27/96/7/105 times, and **one pair on `scn:131` (trigger 0, pair 0) carries `0xffffffff`** — a comparison that the `JA` sends to the false path on every pass (`evidence/bind.txt`)

**Confidence.** High (the table is 6 entries read out of the PE, each arm is two instructions, and the corpus contributes a value outside the alphabet whose behaviour the model predicts)

### TRIG-FIRE-007

The pattern object built by `R0067` carries the trigger's `+0xb4` at its own `+0x08` (the load of `+0xb4` at `L12318`) and the trigger's **position in the map's type-7 trigger array** at `+0x14` (`L12319`…`L12320`). In `R0428`: if `+0x08 != 0` **and** `byte[session + 0xbec4 + index] != 0`, the pattern is skipped entirely (`L12321`…`L12322`); otherwise the latch is cleared (`L12323`), the conditions are evaluated, and on success the latch is set to 1 (`L12324`). **So `+0xb4 = 1` means fire at most once per session and `+0xb4 = 0` means re-evaluate and re-fire every full tick** for as long as the conditions hold. Corpus: **387 of 421** triggers are one-shot, **34** repeat (`evidence/bind.txt`), and the 34 include every standalone map's single trigger, which is why `ALM-TRIG-047` saw `+0xb4 = 0` there and could not name it

**Confidence.** High (the flag's path from the file word to the gate is three named instructions in two routines, and the latch's clear/set pair brackets the evaluation)

### TRIG-SAVE-008

`R0270` is called by world `Serialize` `R0414` at `L07814` (store) and `L07069` (load). Its store arm writes, in order, `0x190` bytes from `session+0xbd34` (100 result slots), `0x3e8` bytes from `+0xbec4` (1000 fire-once latches), `0x30` from `+0x08`, `0x190` from `+0xa828`, `0x9cc` from `+0xa9bc` including the 50×50 diplomacy matrix, two bytes, one dword and outcome integers `+0xb3ac/+0xb3b0/+0xb3b4`; load mirrors it field for field. The complete world-load order is session read `L07069`, Sack read `L07781`, then map builder `R0067` at `L01841`. The builder reconstructs checks, instants and patterns around the already loaded arrays and its map-variable arm can preset an individual result slot at `L07782`; a consumer must not model builder-first followed by a blanket saved-slot overwrite. The block is conditional world-half state: the store call is inside the shape arm and the three current no-world-half paths / two digests carry none of it. A mid-mission implementation still needs the latch array or one-shot triggers can re-fire

**Confidence.** **High** for the field programme and exact call order — the two archive arms are mirrors and the three caller addresses belong to one complete load routine / **Medium** for the corrected 52/3 path distribution / a full post-builder slot differential and running-original trigger witness remain **Unknown**

**Amended.** Load order and corpus count amended.

### TRIG-END-009

Instant 4 increments `session+0xb3ac`; instant 5 and check 18 increment `+0xb3b4`. Reporter `R0132` tests loss `== 1` before win `== 1`, but only after the participant, latch and primary-fall gates. Counter announcements are `0xb4`/`0xb5`, latches 2/1. The old once-only claim remains withdrawn: win-to-loss can reach both arms. The later symmetric loss-to-win repair is also refuted: latch at least 2 cannot reach counters, and campaign mode skips recovery entirely. Constructor and `R0131` reset the latch; automatic recovery resets it only under extra gates (`MISSION-DEFEAT-045`). Primary fall concerns `player+0x34`, not every owned hero, and sends `0xb4` only with joined state and actual mode zero. Transport is `DLG-PATH-002`.

**Confidence.** High for the named instruction paths and discriminating branch/vtable counterexamples; no original runtime timing or GUI observation is claimed

**Amended.** Clauses amended, refuted or superseded; `claims/retracted.md` holds the entries (symmetric outcome-change repair, the "no other routine" clause, the "told once" clause).

### TRIG-BIND-010

`R0067` runs three passes over the map's own lists (`map+0x40` actions, `map+0x5c` checks, `map+0x78` triggers). A node is built only if every `Target_Group`/`Target_Player`/`Target_Unit`/`Target_Structure` parameter resolves; otherwise it logs `"Failed to create instant/check %d %s"`, consumes **no** slot and **no** array element. Node ids are mapped to subscripts through two `CMap<int,int>`s (`R2053`), so a trigger slot naming an id that was never built resolves to **slot 0** rather than to nothing. A trigger whose **first** condition pair's left id is zero is dropped whole before anything is built (`004e...`, the `if (trg+0x80 == 0)` arm) — **23 of the 421 shipped triggers** (`evidence/bind.txt`). Only the pairs with *both* ids non-zero become triples; the corpus has 550 such, 644 wholly empty and **0 half-empty**, which is `ALM-TRIG-047`'s pair structure seen from the consumer. Each of the four action slots is used only when non-zero; an id above **5000** additionally logs `"Reference to suspicsious instant (%d) from pattern %d."` (`L12325 CMP …,0x1388`), which no shipped map triggers. Whole-corpus re-check with `TRIG-REC-011`'s three `Target_Unit` bands honoured: **0 of 1304 buildable nodes would be rejected**, 0 unresolved unit/group/structure/player references (`evidence/resolve.csv`)

**Confidence.** High for the pass structure, the drop rule, the 5000 threshold and the `CMap` indirection (one routine read whole, every quoted test a named instruction) / High for the corpus figures (whole-corpus, 38/38, and the resolver's own three bands are what make the count exceptionless)

**Amended.** The unit clause of the corpus statement (0 unresolved unit references, exceptionless) holds for the three bands as a static count. A `Target_Unit` in the hero band is resolved from the roster at binding (`TRIG-HEROORD-075`, `TRIG-HEROBIND-077`), so whether a node naming one is built depends on the roster (`TRIG-HEROFAIL-078`); the 196 hero-band references of the published EN table are not covered by the exceptionless count. The slot-0 clause is narrowed (`retracted.md`): it holds for an action and for an unbuilt condition below opcode `0x10002`; a condition above `0x10002` is never built but keeps `map[id] = current register` (`L13841`, then `L13842` to `L13843`), so a pair naming it reads the next condition's register (`TRIG-BINDORDER-101`).

### TRIG-REC-011

`R0478` case 7 reads one 796-byte node in the order `0x40, 4, 4, 4, 0x28, 0x28, 0x280` into `+0x000, +0x040, +0x044, +0x318, +0x048, +0x070, +0x098` (`L12326`…`L12327`) — the file's **fourth** dword is stored **last**, so `ALM-TRIG-045`'s file framing is confirmed and the runtime record is a permutation of it, not a copy. Trigger records are read **verbatim**, 184 bytes each, into a typed array at `map+0x78` (the size 0xb8 pushed at `L02404`). The compiled records: an **instant is 72 bytes** — `+0x00` its own subscript, `+0x04` opcode, `+0x08..+0x2f` ten plain ints in *encounter* order, `+0x30` unit, `+0x34` group, `+0x38` player, `+0x3c` the second reference of whichever kind came second, `+0x40` a `short` item `= value + 0xe18`, `+0x44` structure; a **check is 80 bytes**, the same layout plus `+0x48`/`+0x4c`, zero-initialised by `R0506`; a **pattern is 24 bytes** — condition-triple list, instant-subscript list, the once flag, two unread dwords, the trigger's array index. **`Target_Unit` is three id spaces, not one**: `R0507` sends `value < 10001` to the map's own unit table, `10001..11000` to a hero ordinal (`R0508`, which returns 0 outright in multiplayer), and `> 11000` to a static name table at `L02135`; the two failure strings are `"Can't resolve unit %d."` and `"Can't resolve hero %d."`. Corpus: 196 of the shipped `Target_Unit` references are hero-band, 0 name-band

**Confidence.** High for the read order, the three sizes and the three bands (the loader's seven `Read` calls sum to exactly 796 and each is a named instruction; the resolver's two `CMP`s are its own; the record layouts are read from the builder's stores and the consumers' loads) / **Medium** for `+0x0c` and `+0x10` of the pattern record, which no read was found for

### TRIG-INI-012

`R0966` is a `CStdioFile` reader on the sub-object at `server+0x44`; it opens the path `modeRead\|typeText` (`0x4020`) and, on failure, destroys its locals and **returns 0 having done nothing** — and its one call site (`L07872`, in `R0512`) **discards the return value**, so a missing file produces no message, no fallback and no state. When present it is a sectioned `[Name]` file: each `[` line allocates a `0x1c` section object (`R2054`) filed under its name, every other non-`;` line is appended to the current section, and the load logs `"Mission description loaded from "`. The sections the engine looks for are its consumers' own literals: `Humans.Hero` with `Name`/`Bag.`/`Armor`/`Weapon`/`Shield`/`Item` (`R0907`), `Outposts` (`R0474`, `"Invalid outpost production!"`), `Patrol` and `StandGround` (`R0062`, with `R0163` parsing the path and reporting `"Patrol path in section [%s] not found"`), `Items` (`R0946`), and `Players`/`Mission`/`Monsters` (`R1575`). The section lookup `R2055` has **4 callers** and the line parser `R0475` **4 callers** (`EnumRefs callto:`, 0 orphan), and **none of the eight is in the trigger machinery** — `R0067`, `R0433`, `R0428` and `R0262` do not reach either. `EXP-0077`'s census stands: 0 `.ini` entries in 4 080 archive entries and no `World` directory on disk **Joined by `ITEM-SPAWN-013` the same day, from the other side of the same routine.** That row enumerates the makers of a sack and finds `R0946` — one of the four `R0475` callers named above — reading this file's `"Items"` section and dropping each entry as a sack at the coordinates it carries, so **map-authored loot is in the mission `.ini` and in no `.alm` record set at all**, and `R0945` is a fifth consumer of the same load. Two independent readings, both capped Medium on the section *semantics* for the same reason: no such file ships, so the per-entry shape is read and not matched.

**Confidence.** High for the absence behaviour and for the consumer set (the open, the failure return and the discarded call site are named instructions; both caller enumerations state their instrument and report 0 orphan) / **Medium** for the section *semantics*, which are read from literals and call sites rather than from a parsed example — **no such file exists to test against**

### TRIG-DROP-013

Action opcode `0x10002` never reaches the instant dispatch: `R0067` takes the node's `value[0]` and `value[1]` as **bytes** (byte loads of offsets 0x48 and 0x4c at `L12328` and `L12329`), packs them `(y << 8) \| x` and appends to a `CWordArray` at `this+0x28` where `this = server+0x44`, i.e. **`server+0x6c`**. `R0065` — the hero-placement path whose strings are `"Oops - player has no groups %-["`, `"Warning - no drop location in .alm - random used"` and `"Error - can't place hero from previous mission on map."` — reads that same array at `server+0x6c` (offset 0x6c added at `L12330`), unpacks `x = word & 0xff`, `y = word >> 8`, and **when `x * y == 0` substitutes a random cell for both coordinates** (`L12331`…`L12332`) and logs the warning. **⚠ Two clauses of this row are corrected by [EXP-0096] (`MISSION-DROP-002`, `retracted.md`).** The fallback is `R0861(0x46) + 0x1e` and `R0861(n)` is `(rand() * (n+1)) / 32768`, not a modulo — it is **inclusive of `n`**, so the range is **30..100**, not the 30..99 that `rand() % 0x46 + 0x1e` gives. And the array is not read at `[0]`: the index is `R0861(GetSize() - 1)`, a **uniform random pick**, with `player+0x60` consulted as a per-player override before the array is touched at all. Every shipped map carries exactly one such action (38 nodes over 38 maps, `evidence/vocab.txt`). Action `0x10003` is the builder's other special case and constructs an object from a group id and four parameters; opcode `0x10004`, which the catalog declares, matches neither test and is discarded (`TRIG-ACT-004`)

**Confidence.** High for the write, the read, the packing and the fallback (both ends are named instructions in two routines read independently, and `0x44 + 0x28 = 0x6c` is the check that could have failed) / **Unknown** what `0x10003` builds — the constructor was located, not read

**Amended.** The fallback range and the array read corrected by EXP-0096.

### TRIG-DIST-014

`TRIG-COND-003` published three arms as "computes a distance" without naming the metric; there are **five**, and the metric is one routine. `R0162(x1,y1,x2,y2)` masks each argument to a byte, subtracts, takes each difference's absolute value with the branchless `CDQ`/`XOR`/`SUB` idiom (`L12333`…`L12334`, `L12335`…`L12336`) and returns `max(\|dx\|,\|dy\|)` as its return value — the compare at `L12337`, the below-or-equal jump to `L12338` at `L12339` and the replacing move at `L12340`, then a return popping 0x10 argument bytes. There is **no multiply, no `FSQRT`, no `FILD` and no addition of the two terms anywhere in the routine**, which excludes Euclidean and Manhattan outright rather than by preference. Coordinates come from `R0299` (a byte load at offset 0, the cell **X**) and `R0300` (a byte load at offset 1, the cell **Y**) on the position object at `obj+0x10` (`TERR-STRUCT-075`'s pointer). Arm table read out of the PE at `L12295`, index `opcode−1`, bound 0x15 (`L12341`…`L12306`) — the five arms and what each writes into its slot: **3** *Is unit in a circle* → `L12342`, the only **boolean** one, `dist <= Par3` giving 1/0 (the compare at `L12343` with a less-or-equal branch) — so the authored "Circle radius" bounds a **square** of side `2r+1`; **6** *Distance between units* → `L12344`, writes the value, but **`0xff` when either unit's `+0x54 == 0x10`** (the dead state `R1288` tests), so a dead operand reads as maximally far rather than as absent (`L12345`/`L12346` → `L12347`); **7** *Distance from point to unit* → `L12348`, writes the value; **15** *Distance to nearest units of player* → `R2056`, the **minimum** over every member of every group of that player, seeded `0xff` (`L12349`; the compare against the running minimum at `L12350`); **16** *Item to point* → `R0405`, which first finds the named item in the unit's own container at `actor+0x7c` (`R2057`) and measures the **unit's** cell to the authored point. Arms 3, 6 and 7 are three sites in `R0433` (`L12351`, and `L12348`/`L12344` sharing the tail call at `L12352`); 15 and 16 are its only two callers of their helpers (`callto:R2056` and `callto:R0405`, 1 hit / 1 owner / 0 orphan each). **The three arms agree, and so do all five** — there is no second metric in the check machinery. Whole-image consumer set of the helper: `EnumRefs callto:R0162` = **10 hits / 9 owners / 0 orphan**, the other five owners being `R0016`, `R0137`, `R0138`, `R0139`, `R0146` and `R2058` — the order-progress and AI-acquisition routines — so the script and the AI measure distance the same way

**Confidence.** High for the metric and for the five arms' agreement (the helper is 15 instructions read whole, and it discriminates by *absence*: Euclidean needs a multiply or an `FSQRT` and Manhattan needs an `ADD`, and the routine contains neither, so the two rivals are excluded by the instruction set present rather than by inference; the arm→opcode map is the dispatch table re-read out of the PE with its bound quoted; the two helper call sites are `callto:` on the repaired table with 0 orphan) / **Medium** for the byte-width clause — the mask to 8 bits happens *before* the subtract, so a coordinate above 255 cannot arise from these accessors, but a caller that passed a wider value would have it truncated silently, and no shipped map can exercise that

### TRIG-COUNT-015

The arm is `table[0]` of `TRIG-COND-003`'s 22-entry table, **`L12353`**, taken from the table read out of the PE and **not** from listing order, which for this table is not the same thing: opcodes 6 and 7 sit in the opposite order in memory, so "the first block after the `JMP`" is a wrong rule that happens to be right here. Entire: `L12353` loads the compiled record's resolved `Target_Group` at `rec+0x34` (`TRIG-REC-011`); `L12354` loads `rec+0x00`, the check's own slot; `L12355` loads the 32-bit word at offset 0xc of the group; `L12356` stores it at `session[0xbd34 + slot*4]`; `L12357` jumps to `L12305`. **No comparison, no loop, no second dereference, no health test, and no null test** — so there is no *"group did not resolve"* value and no unwritten-slot hazard in this arm: every dispatch of it writes its slot, and a null group would fault reading linear address `0xc`. The binder is what makes that safe: a check whose `Target_Group` fails to resolve is never built (`TRIG-BIND-010`), and the trigger naming it then resolves to **slot 0** through the `CMap`, which is the hazard a consumer must carry instead. The **sibling** that answers the same question without a cached count is arm 8, *"How many units this player have"* (`L12358`): it walks every group of the player and every member of every group and its complete per-member body is an increment of the member counter (`L12359`) — **two implementations of a population count, no filter in either**, while the same routine's arms 5 and 6 do test `unit+0x54 == 0x10`, so the dead test exists in this vocabulary and these two arms simply do not use it

**Confidence.** High (five instructions read whole; the arm's identity is `table[0]` read out of the PE with the routine's own bound 0x15 quoted; all eleven cited sites re-read through the section table in **both** roots' `rom.exe`, which are byte-identical, sha256 `942e9b72…d367d03`)

### TRIG-GRPLIST-016

`AI-GROUP-009`'s `0x48`-byte group is a `CObList` subclass; its base constructor `R1333` installs vtable `L12360` and lays the object out head `+0x04` / tail `+0x08` / **count `+0x0c`** / free `+0x10` / blocks `+0x14` / growBy `+0x18`, zeroing the first five (`L12361`…`L12362`). Four instructions in four routines fix the field: the constructor writes `0` (`L12363`), the node allocator `R0302` writes `+1` (`L01037` increments, then `L01035`), the node freer `R0303` writes `−1` (`L01040` decrements, then `L01038`), and the class's own accessor `R1369` **returns exactly that dword** (`L12364`, a load of offset 0xc) — the accessor the group's own membership code consults at `L12365`. The `group+0x20` rival dies on one receiver: `AddMember` `R0152` passes the bare `this`, loaded from its saved local at frame offset -0x4, to `AddTail` (`L12366`/`L06064`), with no `+0x20` adjustment, while the constructor's second list at `+0x20` is `AI-GROUP-009`'s patrol path and is built by a different call (`L08750`/`L12367`). Membership operations: `AddMember` **15 sites / 11 owners / 0 orphan**, `RemoveMember` `R1140` **4 sites / 4 owners / 0 orphan** (`EnumRefs callto:` on the repaired table) — the latter being `AddMember`'s own reassignment, `Player::RemoveUnit`, the change-of-owner routine `R0064`, and `R1555`

**Confidence.** High (four named instructions in four routines, one of them the class's own accessor; the sibling-list rival excluded by the `ECX` at `L12366`; both caller enumerations state the instrument and report 0 orphan). Input: `AI-GROUP-009` for what a runtime group *is* — corroborated here, not depended on for the count

### TRIG-REAP-017

**Narrowed by [EXP-0385]:** a dying, corpse-stage actor (`actor+0x13c != 0`, not yet torn down — `HERO-DWELL-065`, `HERO-REVIVE-068`) is not removed by this sweep and remains a full group member — seen by both the population checks and the group's own order machinery (`AI-332`) — for the entire dying window; only a torn-down actor is excluded, so "no script pass can ever see a corpse in a group" does not hold for a merely dying one. The death routine `R0208` writes `actor+0x54 = 0x10` and `actor+0x50 = 0x10` in its first two stores (`L00609`, `L00607`) and touches no group. The removal is the **per-sub-tick** sweep `R0427`, whose one caller image-wide is the sub-tick body `R0193` (`L01867`, on the global on-map actor list `[L00240]`, `MOVE-TICK-013`): per actor it tests the dead byte, calls `a->vt+0x18` only if alive (`L12368`…`L01868`), **re-tests** (`L12369`), and on a dead one calls `Player::RemoveUnit` `R2059` (`L12370`) **before** it unlinks the actor from the world list (`L01926`) and appends it to the dead list (`L01927`). `R2059`'s first act is `RemoveMember` through the actor's own back-pointer (`L12371` loads the back-pointer at `+0x70`, then `L12372`), which is `TRIG-GRPLIST-016`'s decrement. **Ordering, and it is the whole timing answer:** `R0147` computes the phase from `server+0x04` **before** `R0193` increments it, so on the phase-6 iteration `TRIG-EVAL-001`'s whole script pass runs at `L00279` and the reap runs at `L01863`, later in the same iteration — a unit that dies during sub-tick 6 is off its group by the end of sub-tick 6, and the next script pass is sixteen sub-ticks away. **The empty group's fate splits:** `R2059` calls `GetCount` (`L12365`) and, only when the count is now 0 **and** the owning `Player+0x28` is 0, unlinks the group from `player+0x24` and **destroys** it (`L12373` → `R1582` → the scalar deleting destructor `R2060`, dtor `R2061` then `operator delete`); when `Player+0x28` is non-zero the arm is skipped and the **empty group object survives**, which is what lets a compiled check keep a valid pointer and read 0. Caller sets: `callto:R0427` 1 hit / 1 owner / 0 orphan, `callto:R0208` 1/1/0, `callto:R2059` 2/2/0

**Confidence.** High for the removal, the sub-tick placement and the ordering (three routines read whole, every quoted test a named instruction, each caller set a `callto:` sweep on the repaired table with 0 orphan) / **Medium** for the human-vs-scenario split, whose discriminating content is the *meaning* of `Player+0x28` — that is `UNIT-OWNER-009`'s and is cited, not re-derived; only the branch polarity at `L12374` is read here. **Not established:** whether a save can restore an actor already dead and still in a group — the `re:` sweep that found the two immediate writers of `+0x54 = 0x10` cannot see a deserialized value, and nothing above rests on that writer set being complete, because the reaper's test reads the field whoever wrote it

**Amended.** Narrowed; the living-only and no-corpse-in-group clause is recorded in `claims/retracted.md`.

**Amended.** EXP-0570 narrows the empty-Group lifetime clause through
PARTY-042 and AI-628. High applies to the zero member count, zero +28 on
the Player reached through Group+44, the reached cleanup call and teardown
ordering. Invoking R1582 -> R2060 -> R2061 does not prove
completed destruction. Skipping that explicit arm for nonzero Player+28
does not prove survival or pointer validity; flat-index removal still follows.
Composed lifetime effects are Medium. Final Group lifetime and post-callback
list identity remain Unknown pending the four Group-destructor callees
L16019/L16020/L08741/L16021, pool release R1355,
flat-index comparator/release R0072/R0303 and actor virtual targets.
The existing corpse-stage narrowing, timing, owner-meaning Medium and
corpse-stage retraction stand.

### TRIG-EMPTY-018

`tools/groupcount -mode census`, over every `M7R\0` map of both roots found by **signature** and not by filename — **EN 38 maps / 38 with a parseable type-7 script / 680 check nodes**, **RU 34 / 33 / 678** — finds **96** check nodes with opcode 1 on **24** maps of **each** root, bound into **92** condition pairs, and every figure in this row is identical between the roots. The pairs, cross-tabulated as the comparison code of `TRIG-CMP-006` against the `0x10002` constant node's `value[0]`: `== 0` **47**, `< 1` **31**, `<= 0` **3** — **81 that are true only when the count reaches zero** — against `!= 0` 4, `> 0` 2, `> 4` 2, `> 10` 1, `<= 4` 2. The check is the **left** operand in 92 of 92; **23** check-1 nodes are bound into no pair at all. The 81 gate triggers the maps' own authors named `Mission complet`, `Victory?`, `Win`, `We defeat Veglud`, `mission complit` — so the count-everything reading does not merely lose an edge case, it kills the win condition of shipped campaign missions on 24 of 38 maps. Two bounds a consumer needs: **0 of 96** nodes name a group id with any placement owned by roster slot 1, the player's (so `TRIG-REAP-017`'s destroy-the-empty-group arm is exercised by nothing that ships), and **4 of 96** name a group id shared by two type-5 owners, which is `claims/ai.md` open item 10 measured rather than settled

**Confidence.** High for the figures (a complete walk of both corpora, framing published, the probe's own output in `evidence/arm-and-census.txt`, reproducible) — the *inference* that this refutes the rival is carried by `TRIG-COUNT-015` and `TRIG-REAP-017`, not by the census

## Instant and check arms

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-DIPLO-019 | Action opcode 10 is the diplomacy write, it changes ONE direction, it is a read-modify-write with an `ADD`, and it overrides the very lock the engine's own route respects. | High | ● active | [EXP-0114](../experiments/EXP-0114-diplomacy-change/) |
| TRIG-DIPLO-020 | Check opcode 10 is the diplomacy read, and the script reads NARROWER than it writes. | High | ● active | [EXP-0114](../experiments/EXP-0114-diplomacy-change/) |
| TRIG-DIPLO-021 | Shipped scenarios do change diplomacy at run time, and they pay for the one-directionality by authoring PAIRED nodes — which is a confirmation neither side of was fitted to the other. | High / Medium | ● active | [EXP-0114](../experiments/EXP-0114-diplomacy-change/) |
| TRIG-SACK-022 | Check opcode 14 is a cell→sack EXISTENCE test, its two coordinates are read as BYTES, and it yields nothing — the editor's `Get sack` cannot get a sack. | High / Medium | ● active | [EXP-0124](../experiments/EXP-0124-script-arms/) |
| TRIG-MSG-023 | Instant opcode 2 writes no simulation state at all: it stamps one shared static packet and BROADCASTS it, and the arm opens nothing. | High / Medium | ● active | [EXP-0124](../experiments/EXP-0124-script-arms/) |
| TRIG-DROPALL-024 | Instant opcode 20 is `Drop all`, it MERGES into a sack already on the cell rather than making a second, it re-seats the unit with a fresh empty container — and no shipped trigger reaches it. | High / Medium | ● active (amended) | [EXP-0124](../experiments/EXP-0124-script-arms/) |
| TRIG-GIVEALL-025 | Instant opcode 28 is `Give All`, it moves the WHOLE container from `rec+0x30` to `rec+0x3c`, destroys the source and re-seats the giver, and it notifies the two owners SEPARATELY rather than broadcasting. | High / Medium | ● active | [EXP-0124](../experiments/EXP-0124-script-arms/) |
| TRIG-CAT-026 | The two `Description *.ini` catalogues are MAP EDITOR files that `rom.exe` never reads — and the labelling they carry reaches the runtime anyway, because every authored node holds its own copy. | High | ● active | [EXP-0124](../experiments/EXP-0124-script-arms/) |
| TRIG-ADDITEM-027 | Instant opcode 12 CREATES an item from its authored code and adds it to the referenced unit's own container — it moves nothing, and the notification runs whether or not an item was made. | High / Medium / Unknown | ● active (amended, partially retracted, superseded) | [EXP-0136](../experiments/EXP-0136-script-arms-item-money-nearest/); [EXP-0565](../experiments/EXP-0565-trigger-item/) |
| TRIG-MONEY-028 | Instant opcode 23 credits a player's purse by `p0` and tells that player alone, and the write is an accumulate with no clamp. | High / Medium | ● active | [EXP-0136](../experiments/EXP-0136-script-arms-item-money-nearest/) |
| TRIG-NEAREST-029 | Check opcode 15 answers the MINIMUM Chebyshev distance from an authored cell to the nearest unit a PLAYER owns — it names no unit, and it counts every actor that player holds, not the party. | High / Medium | ● active | [EXP-0136](../experiments/EXP-0136-script-arms-item-money-nearest/) |
| TRIG-PARAM-030 | Which authored slot an arm's `p0` reads is decided by the builder, not by the file, and the rule is one jump table and one counter. | High / Medium | ● active (amended) | [EXP-0136](../experiments/EXP-0136-script-arms-item-money-nearest/); [EXP-0565](../experiments/EXP-0565-trigger-item/) |
| TRIG-ESCORT-031 | `20.alm` is decided entirely by one escorted unit, and nine shipped maps carry a failure condition no trigger names. | High / Medium / Unknown | ● active | [EXP-0136](../experiments/EXP-0136-script-arms-item-money-nearest/) |
| TRIG-TARGETID-032 | Check opcode 9 returns the authored map id of the unit currently pursued by its subject, and otherwise returns zero. | High / Medium | ● active | [EXP-0155](../experiments/EXP-0155-trigger-closure/) |
| TRIG-CAST-033 | Instants 21 and 24 construct a temporary casting actor: 21 casts at a cell, 24 at a unit. | High / Medium | ● active | [EXP-0155](../experiments/EXP-0155-trigger-closure/) |
| TRIG-EFFECTTIME-034 | Instants 29 and 30 overwrite a 16-bit remaining-time field on every matching effect; neither stops after the first. | High | ● active (amended, superseded) | [EXP-0155](../experiments/EXP-0155-trigger-closure/), [EXP-0593](../experiments/EXP-0593-trigger-spell-domain/) |
| TRIG-CELLTAIL-035 | Instant 25 writes a six-byte actor-entry trigger, while operation 26 selects a distinct relocation reader. | High / Unknown | ● active (amended, partially retracted) | [EXP-0155](../experiments/EXP-0155-trigger-closure/), [EXP-0236](../experiments/EXP-0236-sav-cell-record-rebind/) |
| TRIG-PROPERTY-036 | Instant 34 is a word-wide property setter selected by `p0`, followed by a notification even when the selector is unsupported. | High / Medium | ● active | [EXP-0155](../experiments/EXP-0155-trigger-closure/) |
| TRIG-CLOSURE-037 | The shipped campaign exposes no trigger operation without a consumer-ready active claim. | High / Medium | ✔ promoted (amended, superseded) | [EXP-0155](../experiments/EXP-0155-trigger-closure/) |
| TRIG-TAKEITEM-038 | Instant opcode 13 removes ONE unit of an item from the referenced unit's own container by code and frees it; the take detaches the object before the free, and the notification runs whether or not anything was found. | High / Medium | ● active (amended, partially retracted) | [EXP-0160](../experiments/EXP-0160-item-instants/); [EXP-0565](../experiments/EXP-0565-trigger-item/) |
| TRIG-XFERITEM-039 | Instant opcode 11 moves ONE unit of an item from one referenced unit's container to another's, notifies the source BEFORE testing whether anything moved, and no shipped map authors it. | High / Medium / Unknown | ● active (amended, partially retracted) | [EXP-0160](../experiments/EXP-0160-item-instants/); [EXP-0565](../experiments/EXP-0565-trigger-item/) |
| TRIG-ITEMTEST-040 | Check opcodes 12 and 17 are the same 64 bytes emitted twice, and they are the non-destructive form of the lookup instants 11 and 13 consume. | High / Medium | ● active (amended) | [EXP-0160](../experiments/EXP-0160-item-instants/); [EXP-0565](../experiments/EXP-0565-trigger-item/) |
| TRIG-OFFMAP-041 | Instant opcode 16 takes the referenced unit off the global on-map actor list and sets one bit; it changes no other unit state and emits two packets. | High / Medium | ● active | [EXP-0169](../experiments/EXP-0169-instant-arms/) |
| TRIG-RETURN-042 | Instant opcode 17 puts the unit back at the cell it was removed from, through a bounded placement search that can fail; on failure the unit stays off the map and only a log line is written. | High / Medium / Unknown | ● active | [EXP-0169](../experiments/EXP-0169-instant-arms/) |
| TRIG-MAPGROUP-043 | Instants 32 and 33 are instants 16 and 17 applied to every member of a group, and instant 18 removes the FIRST referenced unit and places the SECOND at that unit's cell. | High / Medium | ● active | [EXP-0169](../experiments/EXP-0169-instant-arms/) |
| TRIG-CASTACTOR-044 | The temporary casting actor of instants 21 and 24 is built by one routine with exactly two callers, and every shipped instant-21 node leaves the power at zero. | High | ● active (amended, partially retracted) | [EXP-0169](../experiments/EXP-0169-instant-arms/), [EXP-0187](../experiments/EXP-0187-general-skill/), [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md) |
| TRIG-CELLEFFECT-045 | Instant 29's cell lookup is a 16-bit-keyed hash over the map's dynamic cell records, and the arm writes server state only — it sends nothing. | High / Medium | ● active | [EXP-0169](../experiments/EXP-0169-instant-arms/) |
| TRIG-INSTCENSUS-046 | These instants bind no string, item or building parameter, none reaches the hero-ordinal band, and every trigger that names one fires at most once. | High / Medium | ● active (partially retracted) | [EXP-0169](../experiments/EXP-0169-instant-arms/), [EXP-0813](../experiments/EXP-0813-cited-asks-1b/EXP-0813.md) |
| TRIG-GRPARM-047 | The three script group sub-commands the campaign still authors without a per-arm row, read end to end — and sub-command 10 refuses the order it was given whenever the target-preference matrix vetoes the pair. | High / Medium | ● active | [EXP-0170](../experiments/EXP-0170-last-arms/) |
| TRIG-GRPLIMIT-048 | What the three group-command arms let a consumer customise, and what each limit costs. | High / Medium | ● active | [EXP-0170](../experiments/EXP-0170-last-arms/) |
| TRIG-MSGCORPUS-049 | The whole shipped instant-2 corpus, resolved against the resources the client would open, on both roots. | High | ● active | [EXP-0171](../experiments/EXP-0171-script-message/) |
| TRIG-MSGLIMIT-050 | What a consumer may change about a script announcement, and what each limit costs. | High / Medium | ● active | [EXP-0171](../experiments/EXP-0171-script-message/) |
| TRIG-CHECK-051 | Check opcode 4 reads a unit's current health into its own trigger slot, gated by a literal parameter equal to 6, and the field is the same `unit+0x94` the melee and placement writers already use. | High | ● active | [EXP-0215](../experiments/EXP-0215-check-arms/) |
| TRIG-CHECK-052 | Check opcode 16 gates on whether an authored item resolves in the referenced unit's inventory, then measures a distance from the unit, not from the item as EXP-0080's own uncited vocabulary note reads it, with an `0xff` not-found sentinel. | High / Medium | ● active (amended) | [EXP-0215](../experiments/EXP-0215-check-arms/); [EXP-0565](../experiments/EXP-0565-trigger-item/) |
| TRIG-CHECK-053 | Check opcode 21 and instant opcode 26 are the unconditional getter and setter of `structure+0x42`, a 16-bit field `SAV-BLDG-037` reads as half of a save current/maximum pair; shipped script labels for it are not health. | High / Unknown | ● active | [EXP-0215](../experiments/EXP-0215-check-arms/) |
| TRIG-CHECK-054 | Corpus census and limits of check opcodes 4, 16 and 21: authored and reachable counts by root and map, and each limit the arms imply (an engine width, a call-site literal or a stored save-record field). | High / Medium | ● active | [EXP-0215](../experiments/EXP-0215-check-arms/) |

### TRIG-DIPLO-019

The arm is `table[9]` = **`L12375`** of `TRIG-ACT-004`'s table, read out of the PE by `tools/diplochange` rather than taken from listing order (`evidence/tables.txt`). Whole: it loads `p0` and `p1` from the frame and forms the index `50*p0 + p1` (a multiply by 5 twice, then twice that plus `p1`) — then `L12376` loads the byte at `matrix + index + 0xa9c4`, `L12377` keeps its low 2 bits, `L12378` subtracts them from the byte and `L12379` stores the result; then the same index recomputed, `L12380` loads `p2` from the frame, `L12381` re-reads what the first store left, `L12382` adds `p2` to it and `L12383` stores the byte; then `L00891` jumps to `L00892`, the routine's own epilogue. So `matrix[p0][p1] = (v &~ 3) + p2`, and five properties follow, each a named instruction: **(1)** one direction only — there is no second index expression, and no mirrored store; **(2)** bits 2..7 survive, so it is not an assignment; **(3)** the parameter is **`ADD`ed, not `OR`ed**, so `p2 >= 4` carries into the surviving bits and `p2 >= 0x100` truncates in the byte store, with nothing clamping `p2` anywhere on the path; **(4)** **bit 1 is not respected — it is cleared**, there being no bit test before either store, unlike `R0126`'s test of the low 2 bits at `L00251` (`AI-DIPLO-004`), so a scenario can un-ally a pair its own map declared permanently allied and the engine cannot; **(5)** the arm is **bare** — no notify, no re-scan, no order invalidation (`AI-DIPLO-086`). `TRIG-ACT-004` published four of the thirty-four arms by name and summarised this one only in EXP-0080's `evidence/rom-vocabulary.md`, where it reached no claim and no ledger grep could return it

**Confidence.** High (the arm is `table[9]` read out of the PE with the dispatcher's own bound 0x21 quoted; every instruction above is transcribed with its operands; and the live rival — that this is an assignment — is killed by the addition of `p2` rather than by inference, which matters because every value the corpus ships makes the two agree)

### TRIG-DIPLO-020

The arm is `table[9]` = **`L12384`** of `TRIG-COND-003`'s table; the next arm in address order is `L12385`, and the single call to `R1085` sits at `L12386`, inside it (`EnumRefs callto:R1085` = **1 hit / 1 owner / 0 orphan**; the table is read out of the PE and **sorted by address**, because for this table listing order is not table order — opcodes 6/7 and 11/13 sit out of order, the hazard `TRIG-COUNT-015` names). `R1085` is thirteen instructions: `L12387` and `L12388` load the reference at `rec+0x3c` and its sign-extended 16-bit word at offset 0x4, and give the **column** from the record's second resolved reference; `L12389` and `L12390` do the same for `rec+0x38` and give the **row** from the first; a multiply by 5 twice and the byte load at `L12391` from the matrix read `matrix[A][B]`; `L12392` keeps the low 2 bits; `L12393` stores the 32-bit result at `session[0xbd34 + slot*4]` and writes `TRIG-STORE-002`'s slot. So a script can test what it sets — but the check yields **`cell & 3`** while `TRIG-DIPLO-019`'s action can deposit a value with bits above 1 set, and the engine's own loader reads three bits (the mask 0x7 at `L00253`). The two references are the resolved-reference fields `rom-vocabulary.md` names as `player` (`+0x38`) and `second` (`+0x3c`), four bytes below the file's offsets per `TRIG-REC-011`

**Confidence.** High (the arm's identity is `table[9]` read out of the PE with the dispatcher's own bound 0x15 quoted, the containment is checked against the next arm in address order rather than assumed from listing position, the call-site enumeration is complete at 1 hit with 0 orphan, and the routine is thirteen instructions read whole)

### TRIG-DIPLO-021

`tools/diplochange -mode corpus`, walking the type-7 script of every shipped map on both roots: **11 action nodes over 7 maps** (`60 71 81 101 130 131 150`) and **5 check nodes over 5 maps** on EN (`81 90 100 130 151`), **4 over 4** on RU, which ships neither `100.alm` nor an intact `Horror.alm` (`ALM-CORP-060`); every other figure is identical on the two roots. The authors' own node labels are in the file and they name the mechanism: `71.alm` carries *"Alliance Self->Peasants"* `(p0,p1,p2) = (1,3,2)` **beside** *"Alliance Peasants->Self"* `(3,1,2)`, and `81.alm` carries *"Peace Ogres->Self"* `(2,1,0)` beside *"Peace Self->Ogres"* `(1,2,0)` and the same pairing again for a second faction `(5,1,0)`/`(1,5,0)`. **A mutual change costs two nodes**, which is what `TRIG-DIPLO-019`'s single index expression predicts and what a symmetric write would make redundant. The addend histogram over the eleven is exactly `0 x 4, 1 x 3, 2 x 4` — never above 2, so the carry hazard is not exercised by anything that ships — and it lines up with the bit semantics: every node labelled *Peace* carries **0**, every node labelled *Alliance* carries **2** (bit 1, the flip lock), and *"Monsters go mad"* `(3,2,1)`, *"D - veglud gonna agressive"* `(8,1,1)` and *"Change Mage diplomacy"* `(2,1,1)` carry **1** (bit 0, hostile). Nine distinct ordered `(p0,p1)` pairs are targeted. Two nodes are named by no trigger slot at all and can never be dispatched — `60.alm`'s action 11 and `90.alm`'s check 41 — the counting fact `AI-CENSUS-047` already records for opcode 6

**Confidence.** **Medium** — the counts are an exact census over both roots' shipped files, printed beside a control histogram of *every* action and check opcode so that a small number is a measurement rather than a broken walk, but what the labels mean is the map authors' word and not an instruction; the *directionality* itself is `TRIG-DIPLO-019`'s High and does not rest on this row

### TRIG-SACK-022

`R2062` reads `byte [rec+0x8]` and `byte [rec+0xc]` — the **low byte only** of each 32-bit parameter (`L12394`, `L12395`) — and calls `R0955` on `session+0xa50` (`L12396`). It then writes its slot `0x1` at `L12397` or `0x0` at `L12398`, on a zero test of the returned pointer alone: the returned pointer never reaches the slot, so no map can read a sack's contents, its gold or its owner. `R0955` packs `key = (Y<<8) \| X` (`L12399` shifts Y left by 8, `L12400` adds X), fast-rejects on bit `0x20` of a per-cell byte plane at `map+0x10000` (the byte test at `L12401`), then walks a hash — key shifted right by 4, unsigned division by the bucket count at `[map+0x540bc]`, buckets at `[map+0x540b8]`, a chain compare of the 16-bit word at node offset 0x8 with the key — and on a hit copies 13 dwords from `node+0xc` into a scratch at `map+0x5402c` and returns the pointer to the copy's field at +0x10 (= `node+0x1c`). **`session+0xa50` is the global map pointer `[L04624]`**: both call sites of the session constructor `R0077` push that global as the argument stored there (`L12402`/`L12403`/`L08510` and `L12404`/`L12405`/`L00977`; the store at `L12406` writes the value to `[this + 0xa50]` from `[stack+0x1c]`, the first stack argument at that frame depth — 3 SEH dwords plus three saved registers). Corpus, both roots: **28 nodes on 11 maps, reached by 33 trigger condition slots**, every authored coordinate ≤ 135, so the byte truncation is never exercised by shipped content

**Confidence.** High for the arm and the lookup (both read whole; the slot write, the byte-width loads and the packing are named instructions) / High for the map-pointer identity (two independent constructor call sites) / **Medium** for *sack*: the identification is the **caller set**, not the record. `R0955` and `R0446` are one lookup with two signatures — same `0x20` bit, same divisor, same bucket array, same returned field, differing only in whether the key is packed from two bytes or read from `arg+0x2` — and between them they have six callers (`EnumRefs callto:`, 2 hits / 2 owners and 4 hits / 4 owners, 0 orphan) of which **five are sack work**: `R0472` "is one already here", `R0944` re-finding the sack it just made, `R0037` at `L12407` — the pick-up arm `ITEM-PICK-009` had already read as *requiring a sack at the actor's own cell* — and `R0061` twice. The sixth is this arm. The rival model, *a generic cell-object index of which sacks are one user*, is excluded by that caller set and not by any label; the 52-byte record itself is not decoded

### TRIG-MSG-023

`L12408`…`L12409` loads `p0`, pushes `(0, p0, 0)` and calls `R0188` on the object `L00522`, then jumps straight to the dispatcher's epilogue `L00892`. `R0188` writes into the **shared static packet at `L02444`** — not a fresh object — `+0x9 = 0xb6` (`L12410`), `+0x7 = arg1 ? (i16)arg1+0x4 : 0` (`L12411`…`L12412`), `+0x0a = p0` (`L03532`), `+0x0e = arg3` (`L12413`), and calls the send `R0217`. Because the arm passes `arg1 = 0`, **the addressee word is 0**, and the send's very first test is that word: `L12414` loads the 16-bit addressee word at message offset 0x7, tests it, and a nonzero value jumps to `L12415` — zero takes the broadcast path over every entry of the map at `server+0x18b8` (`L12416` adds the offset 0x18b8, `R0542`/`R0543`), non-zero takes the single-recipient tail. So a script message goes to **every** client, and no slot, counter, latch, unit or player field is touched on the way. Corpus, both roots: **254 nodes**, the most-authored instant of the vocabulary, and `p0` is the only parameter any arm reads — `81.alm` leaves `35` in two unused parameter words and it costs nothing. What the arm does **not** do is open a file. Downstream is `DLG-PATH-002`, which had already read the client dispatcher `R0509` turning `0xb6` into `PostMessage(0x433, wParam = msg+0x0a)`; this row adds why that dispatch is **invisible to a search**: a whole-image `re:^(CMP\|MOV).*,0xb6$` returns **2 hits / 2 owners / 0 orphan** — this arm's own write and a drawing routine's layout bound — so no instruction in the image compares a packet type to `0xb6`, because the dispatch is `opcode−3` bounded by `0xbb` through two abutting tables. `MISSION-TEXT-005`'s file opener `R0701` is likewise reached by exactly **one** reference and it is an `RDATA-SLOT` (`EnumRefs callto:R0701`): a virtual dispatch, `docs/INSTRUMENT.md` rule 7's own tell. Two independent sweeps for the same hop both return what reads as absence, and neither is

**Confidence.** High for the arm, the packet fields and the broadcast decision (three routines read whole; every quoted field is a named instruction, and the addressee test is the send's own first branch) / High for the two sweeps, each with its instrument and its blind spot named — and both are *negative results that are not absences*, which is the point of recording them beside `DLG-PATH-002`'s positive / **Medium** for *"no simulation state"*: the instrument is those three routines, so it cannot see what a recipient does with the packet

### TRIG-DROPALL-024

The arm (`L12417`…`L12418`) calls `R0871([unit+0x7c], 0)` on the unit, then `operator new(0x24)` + `R0403` — `ITEM-CONT-004`'s container constructor — and stores the result at `unit+0x7c` (`L01770`), or `0` if the allocation fails (`L01771`). `R0871` forwards `(this+0x10, container, gold=0)` to `R0944` through `[L00285]+0x14+0x8`, and `this+0x10` is the unit's own cell — so the drop is always **at the unit's feet**, never at an authored coordinate. `R0944` calls `R0472`, which asks `R0446` whether a sack is already at that cell (`L12419`): **yes** → `R0450` pours ours into the existing sack's container at `sack+0x40` (`L12420`/`L04885`); **no** → `operator new(0x44)` and either `R2063(cell)` or, with a container, `R1008(cell, container)`, then `R0942` registers it. Either way `sack+0x3c += gold` (`L02220`…`L02221`) and `R0944` re-finds the sack with `R0446` (`L07699`) and announces it through `R0562` (`L04911`). The rebuild at `unit+0x7c` is **necessary, not cosmetic**: `R0450` deletes the source container (`L12421` → `R1574`, `L07774` → `R0943`) after moving it one quantity at a time. **The vocabulary's earlier reading of this arm — *"free `unit+0x7c`, allocate a fresh `0x24` object into it (spell book reset)"*, `EXP-0080` `evidence/rom-vocabulary.md` — is wrong twice over**: it missed the `R0871` call that does all the work, and `+0x7c` is the item container the base actor constructor parks there at `L04604`, not a spell book. Corpus, both roots: **3 nodes** — `10.alm` unit 21, `80.alm` unit 143, `131.alm` unit 25 — and **zero** triggers name any of their node ids. On `10.alm` and `80.alm` the very unit an orphaned instant-20 node names is the giver of a live instant-28 node

**Confidence.** High for the arm and the chain to the sack (four routines read whole, each cited effect a named instruction; the merge and the create are the two arms of one `JNZ` at `L07772`) / High for the corpus absence (an exhaustive walk over authored node ids on both roots, over a payload that tiles exactly on every script-bearing map of either root) / **Medium** for *"at the unit's feet"*, which rests on `this+0x10` being the cell — read from the call shape and from the sack maker's use of it, not from a separate reading of that field

**Amended.** The announce address: `L07699` is the call to `R0446`, and the call to `R0562` is at `L04911`, corrected in the text above ([`retracted.md`](retracted.md)). The arm, the merge and the corpus absence stand.

### TRIG-GIVEALL-025

`L12422`…`L12423` hands the record to `R0407`, which loads `unit = rec+0x30` and `second = rec+0x3c` (`L12424`, `L12425`) and calls `R0450` with `this = [second+0x7c]` and the argument `[unit+0x7c]` (`L12426`…`L12427`) — so the direction is **first reference → second reference**, which by `TRIG-REC-011` is `Par0 → Par1`. `R0450` loops `src->take(index 0, qty 1)` (`R0095`) into `dst->add` (`R0929`) until the source is empty, then **deletes the source container**; hence the `operator new(0x24)` + `R0403` at `L12428`…`L12429` and the store of the new container at `+0x7c` at `L12430`. It then calls `R0670(actor, actor+0x14)` **twice**, once per actor (`L12431`, `L12432`), and that routine addresses its packet to the owner's id rather than to 0 (`L12433`, a 16-bit store of the owner's id at message offset 0x7, type `0x76` at `L12434`) after serialising the actor's whole container into it — and it is **gated**: `L12435` / `L12436` require `(u16)actor+0x0e` in `[0x21,0x40)` or the routine returns having sent nothing. Corpus, both roots: **3 nodes, and every one gives from a map unit to `10001`** — the hero band of `TRIG-REC-011` — `10.alm` 21→10001, `50.alm` 5→10001, `80.alm` 143→10001. All three sit in `once=1` triggers, and on `50.alm` **the same trigger's action list carries instant 4**, the win (`trig11 acts{i2 i6 i28 i4}`); on `10.alm` it is the escort hand-back (`trig3 acts{i2 i19 i28 i8}`). The catalogue's `Giving Unit` / `Taking Unit` labels survive; what they do not say is that the giver keeps nothing and drops nothing

**Confidence.** High for the arm and the pour (three routines read whole; the two container pointers, the direction, the delete and the two notification calls are named instructions) / High for the corpus figures (exhaustive, both roots, node ids resolved against the trigger action lists) / **Medium** for the notification's reach, since the `+0x0e` band gate is located and not interpreted — what it excludes is not established here

### TRIG-CAT-026

The EN root ships `Description Checks.ini` (2 735 B, 22 groups), `Description Instants.ini` (6 487 B, 44 groups), `Templates.ini` and `Map Editor.exe`; the **RU root ships none of the four**. A literal search over the two EN binaries (`grep -a -c`) gives `rom.exe` **0** for each of `"Description Checks"`, `"Description Instants"`, `"Templates.ini"`, `"Total_Groups"` and `"Group%d"`, and `Map Editor.exe` **1** for each. So the vocabularies' names are authoring metadata: a shipped mission runs on a root where the file does not exist. The engine is not deprived of them, because the 796-byte node record carries a 64-byte parameter **name** at `+0x9c + 64*i` and a kind at `+0x74 + 4*i`, stamped by the editor at authoring time — `10.alm`'s instant-28 node reads `P0{Giving Unit,t=4,v=21} P1{Taking Unit,t=4,v=10001}` on **both** roots. This is `TRIG-INI-012`'s shape re-derived for two differently-named files in a different directory, and it lands on a **different** reason: `World\Mission\<n>.ini` has a reader in `rom.exe` that does nothing when the file is absent, while these two have no reader in `rom.exe` at all. Treat a catalogue name as a hypothesis about an arm and nothing more — `TRIG-SACK-022` is this ledger's second `AI-STAND-076`: `Get sack` names the right index and misdescribes the result

**Confidence.** High for the presence census and the literal search (both are file-level facts over two preserved roots, and the search's discriminating half is the editor binary matching every literal the game binary misses) / High for the in-node labelling (read out of the shipped bytes on both roots by a walker that tiles every script-bearing map exactly)

### TRIG-ADDITEM-027


`L07971`…`L12437`: the arm loads `rec+0x40` (the item field), calls `R0519` on the object `L02110` — `ITEM-CODE-029`'s decoder, which reaches `R0520`, an `operator new` per class — and, **only if that returns non-null** (`L07972`, a zero result jumping to `L07967`), calls `R0929(unit+0x7c, obj)`, the container **add** that `TRIG-GIVEALL-025` reads as the destination half of the `Give All` pour. It then falls into a tail at `L07967` that calls `R0670(unit, unit+0x14)` unconditionally, so a code that decodes to null still costs one inventory-resync packet and nothing else. *(Amended by EXP-0160: that tail is shared with arm **13**, not arm 11 — arm 11's only two exits are `L07968` and `L07970`, both to the epilogue `L00892`, and it carries its own two notification copies. `TRIG-XFERITEM-039`, `claims/retracted.md`.)* **Arm 11 is the transfer and arm 12 is the creation**: 11 *takes* from `unit+0x7c` by code (`R1522`) and adds to `rec+0x3c`; 12 never touches a source. The retained `EnumRefs callto:R0519` receipt reports **3 hits / 3 owners / 0 orphan**, a bounded instrument result rather than an image-wide census; one hit is the map's own type-8 loot loader `R0461` (`L12438`), so the factory is shared with authored loot rather than private to the script. Corpus, both roots identical: **7 nodes**, every one naming `Unit` **10001** — a hero ordinal (`TRIG-REC-011`) — and an `Item` value in {2,5,5,6,11,12,13}; the maps' own labels are "Give bracer", "Add Cure", "Add item35 to unit's 10001 inventory", "Add item Tooth(37) to unit's inventory"

**Confidence.** High for the arm, the creation-vs-transfer distinction and the unconditional notification (both routines read whole; the factory call, the null branch, the container add and the tail are named instructions; the callee is a claim of another experiment reached by a `callto:` sweep on the repaired table with 0 orphan hits) / **Medium** for what the added object *is* beyond its class and index — `ITEM-CODE-029` records the three constructor arguments as Unknown / **Medium** for the notification's reach, whose `(u16)actor+0x0e` in `[0x21,0x40)` gate is cited from `TRIG-GIVEALL-025` and not re-derived

**Amended.** The “tail shared with arm 11” clause remains superseded. The image-wide three-caller clause is partially retracted (`claims/retracted.md`): `L15952` also calls `R0519` in an out-of-line copy (`TRIG-ITEMREAD-123`). No replacement global caller census is claimed. EXP-0565 narrows the Medium object clause: the read initializer assigns `0x0e00|row` for an in-range class-14 row, but completed row binding and code persistence remain Medium because later callees and the factory/initializer tails are unread. The composed invalid-row result (code 0, no row, then the add path) is Medium; the add virtual and later row-less behavior remain unread (`ITEM-MAGROW-177`, `TRIG-ITEMKEY-124`). Dispatcher behavior and other grades stand. EXP-0601 reads the factory tail (`L04693`..`L16597`), the class-14 constructor and initializer to their returns, `R0992`, `[vtable+0x4c]` = `R1005` and the add `R0929` (`TRIG-ITEMGRANT-147`, `ITEM-GRANTLINE-215`); the container primitives the add calls stay unread. The grades stand.

### TRIG-MONEY-028

`L12439`…`L04974` calls `R0449(this = rec+0x38, p0, 0)`. That routine is fourteen instructions: `L12440` loads the 32-bit purse at `+0x38`, `L12441` adds the first argument and `L07371` stores the sum back at `+0x38` — its **only** store — then `R0623(0x67, [Player+0x38], 0, Player)`, which stamps the same shared static packet `TRIG-MSG-023` reads at `L02444`: `+0x09 = 0x67`, `+0x0a` = the **new balance**, and `+0x07 = (i16)Player+0x04`. Because that addressee word is the player's own id rather than `TRIG-MSG-023`'s zero, the send `R0217` takes its **single-recipient** tail instead of the broadcast — the two script arms that send a packet differ in exactly that word. `Player+0x38` is money on two independent readings this row cites rather than re-derives: `SHOP-BUY-009` compares it against `quantity × unitPrice`, `SAV-OBF-029` puts it through `x ^ 0x5c073f4d` on the way to disk. `EnumRefs callto:R0449` = **13 hits / 12 owners / 0 orphan**, and one owner is `SHOP-BUY-009`'s own commit `R1628` (`L04979`), so the script grant and a purchase move the purse through one routine. Corpus, both roots identical: **4 nodes**, `p0` = 500 / 1000 / 10000 / **1 500 000**, each with the map's own parameter named `Money` and the recipient named `Lucky Player` = 1

**Confidence.** High for the arm, the accumulate, the packet fields and the single-recipient decision (two routines read whole, every quoted field a named instruction, and the addressee branch is the send's own first test per `TRIG-MSG-023`) / High for the corpus figures (exhaustive, both roots, parameter names read out of the map rather than out of a catalogue) / **Medium** for *"the purse"*: the identification of `Player+0x38` is cited from two other experiments plus the shared call site, and no writer enumeration is offered — `EnumRefs disp:38` is not a usable instrument at that displacement

### TRIG-NEAREST-029

`R2056`, 33 instructions read whole and reached from exactly one caller (`EnumRefs callto:R2056` = 1 hit / 1 owner / 0 orphan, check arm 15 at `L12442`): `L12443` loads the **player** reference at `rec+0x38`, `L12444` its group list at `+0x24` (`AI-GROUP-009`), and the doubly nested walk visits every member of every group. Per member it reads `[member+0x10]`, the position object, through two one-instruction accessors — `R0300` = `byte[pos+1]`, `R0299` = `byte[pos+0]` — and calls `TRIG-DIST-014`'s metric `R0162` with `(x, y, p0, p1)`, where `p0`/`p1` are read as **bytes** out of `rec+0x08`/`rec+0x0c` (`L12445`, `L12446`). The running minimum starts at `0xff` (`L12349`) and the compare at `L12350` (skipping the replacement on greater-or-equal) keeps the **smaller**, each distance first masked to 8 bits; the answer is stored once, at the end, into the check's own slot (`L12447`). A player with no group, or with only empty groups, therefore answers **`0xff`** and not 0 — the two are opposite verdicts under a `<=` pattern. **It contains no liveness test, and neither does check 8's arm nor check 7's**; the population is living anyway because the per-sub-tick reaper unlinks a dead actor from its group before the next script pass, which this row cites from `TRIG-REAP-017` rather than re-deriving. There is **no null test on `[member+0x10]`**. Corpus, both roots identical: **123 nodes**, the most-authored check after opcode 1, and all 123 carry the same authored surface — `Player`, `X`, `Y` — with `Player` = 1 on every one

**Confidence.** High for the arm, the minimum, the byte reads, the `0xff` empty answer and the player-not-unit source (one routine read whole plus its three one- to fifteen-instruction callees; every quoted test is a named instruction; the caller set is a `callto:` sweep on the repaired table) / High for the corpus figures (exhaustive, both roots) / **Medium** for *"living population"*, which is `TRIG-REAP-017`'s result and not this round's: the instrument here is three arms read whole, and its blind spot is exactly this — an arm establishes what it does, never what the state it reads can contain

### TRIG-PARAM-030


`R0067` loops all ten `(value, type)` slots of a node (`L12448 CMP …,0xa`), computes `type − 2`, bounds it `L12449 CMP …,0x7` / `JA` and dispatches through the **8-entry** table at `L12450`, read out of the PE through its own section table: type **2** → group, **3** → player, **4** → unit, **8** → item, **9** → building; types **5, 6, 7** are wired to the default arm, as is everything outside the window — including type **0**, the editor's unused-`<None>` marker. Only the default arm `L12451` writes a plain int, and it uses a **separate** counter: the store at `L12452` into the 4-byte-entry array at offset 0x8, indexed by the counter incremented at `L12453`. So **`p_index(i) = i − (reference-typed slots before i)`**, and `ALM-TRIG-045`'s *"stored by `Par<i>` slot, not packed"* — true of the file — is the exact inverse of the runtime. The distinction is load-bearing rather than cosmetic: every shipped instant-23 node authors `Player` in `Par0` and `Money` in `Par1`, so under file order the arm would add a player index and discard the money. Reference targets: first unit → `rec+0x30`, group → `+0x34`, first player → `+0x38`, the **second** reference of whichever kind came second → `+0x3c`, item → `+0x40`, building → `+0x44`. The item arm is the odd one and it is not a code but an **offset**: the addition of 0xe18 at `L12454` then a 16-bit store, and `0xe18` decodes under `ITEM-CODE-029` as class **14**, index **24** — so for `V = 0..231` an authored `Item` value names class-14 index `24 + V`; generally `K = (V + 0xe18) mod 0x10000`, with class `(K >> 8) & 0xf` and class-14 row `K & 0xff` (`TRIG-ITEMKEY-124`); three shipped labels give in-range examples (`V = 11` → "Add item35", `12` → "36", `13` → "Tooth(37)"). Corpus over every used slot of all 1477 nodes, both roots: types 0/1/2/3/4/5/6/7/8/9 = 11888/753/267/170/431/505/505/155/80/16 EN, and type 7's 155 is exactly `ALM-TRIG-045`'s count of `Const` literals

**Confidence.** High for the table, its extent, the packing counter and the item offset (the table was read out of the PE; the bound is the routine's own `CMP`; the store and its counter are named instructions; the offset's decode is another experiment's High claim applied to a constant read here) / High for the slot census (exhaustive, both roots) / **Medium** for the reading that types 5 and 6 are an `X`/`Y` pair: they are equinumerous and are so named by every check-15 node, but the builder treats them exactly as it treats type 0 and nothing in the image distinguishes them

**Amended.** The check pass of the same binder has its own 8-entry table `L15955` with the same type mapping and its own item arm `L15956`; in both passes the item store is the low word of `value + 0xe18`, it never fails a build and it consumes no `p` slot (`TRIG-ITEMBIND-121`). The former unbounded class-14 row `24 + V` wording is narrowed to `V = 0..231`; `K = (V + 0xe18) mod 0x10000` is the general formula, and V = 232 begins class 15 (`TRIG-ITEMKEY-124`).

### TRIG-ESCORT-031

The map is 144×144 with 56 type-6 records. Its **only** path to the win counter is `trig7 "End"`, `once=1`, whose single pair is check opcode **7** — `dist(unit 136, (111,132)) <= 3`, the map's own label "Mechant comes to end" — firing instant 2, then instant 23 (500 to player 1), then instant 4. Unit **136** is in **group 16** at cell `(10,13)`, owner slot 5, with three companions (ids 137/138/139); `trig8 "Start"` has the tautological pair `Constant 3 <= Constant 3`, fires on the first pass and hands group 16 to player 1 through instant 22, labelled "Make merchant ours". The map's failure is **not a trigger**: check node `slot8`, opcode **18**, unit 136, labelled "VIP: merchant", is referenced by no trigger at all — and opcode 18 writes no slot and increments `session+0xb3b4` itself when its unit is dead (`TRIG-COND-003`), while `R0433` evaluates **every** check every pass (`TRIG-EVAL-001`). So both outcomes turn on the merchant and the party's own position decides nothing there: `20.alm`'s four check-15 nodes gate announcement messages only, and after `trig8` the merchant itself satisfies them. **A census of outcomes written against instants 4 and 5 is blind in the direction that reads as absence**: **10** check-18 nodes ship on EN and 9 on RU, and **5 of the 10 are named by no trigger at all** (`10.alm`'s are named by an actionless trigger instead, `MISSION-VIP-004`). Whole-corpus: 28 of 38 EN maps reach instant 4; the ten standalone maps reach neither counter. Check 15 is itself the deciding condition of three campaign maps — `80.alm` `< 3` of `(16,12)`, `101.alm` `<= 3` of `(39,42)`, `110.alm` `<= 6` of `(69,39)` — so *"the player's nearest unit reached a place"* is an authored win elsewhere, just not on `20.alm`

**Confidence.** High for `20.alm`'s decision structure and the corpus figures (an independent walk that refuses an inexact tiling, both roots, node ids resolved against the trigger lists, and the type-6 rows read at the offsets `ALM-UNIT-018` fixes) / **Medium** that unit 136 *is* the merchant and that the mission is an escort: the evidence is three of the map's own labels and the group transfer, which is authored text plus a consistent mechanism, not a discriminating instrument / **Unknown** whether `(111,132)` is at the edge of the playable area — it is 11 cells from the south border and 32 from the east, and no terrain read was made

### TRIG-TARGETID-032

The arm reads the subject's order object at `unit+0x158`, requires `ord+0x08 == 5`, then reads `ord+0x0c` and returns `target+0x08`; `AI-ORDER-039` identifies order 5 as pursue-and-attack and the target field, while `ALM-UNIT-018` and the loader store establish `actor+0x08` as the type-6 unit id. A non-5 order does not inspect the target. Order 5 with a null or stale target faults: the arm has no null branch. Both campaigns author three nodes, only one of which a trigger names; all three still execute because checks are evaluated as a flat list.

**Confidence.** High for the branch, field reads and zero result (the complete arm is seven instructions and its two outcomes discriminate the order-agnostic rival) / Medium for the field names, joined from active claims rather than re-derived here

### TRIG-CAST-033

After builder packing, 21 consumes `(fromX, fromY, toX, toY, spell, power)` and substitutes power 99 only when the authored value is zero; 24 consumes `(fromX, fromY, Target_Unit, spell, power)`. `R0914` allocates the actor, places it at the byte-truncated source cell, creates the spell, writes power into the spell's sphere slot, and appends the actor to `session+0x2c`. State `0xe` casts at the destination bytes; state `0xd` casts at the target. A cast returning zero retries on later actor ticks. Success enters phase 5, counts down the spell's cast time, applies the cell or unit effect, later sets `actor+0x136`, and the sole `session+0x2c` walker removes the completed actor. The transient actor is not one of `SAV-DOC-053`'s serialized top-level lists; resulting attached effects do serialize. A consumer must therefore hash the actor while it is live but cannot restore an in-flight cast from the original save format.

**Confidence.** High for the argument order, state machine, retry, countdown and removal (dispatcher, constructor, actor tick and sole list walker read end to end; cell and unit arms are discriminating controls) / Medium for the save exclusion, an exhaustive positive serializer programme rather than a pointer-wide absence proof

### TRIG-EFFECTTIME-034

Instant 29 uses the 16-bit addition key and full-dword comparison specified by `TRIG-CELLEFFECT-045`. It scans six area-effect pointers and writes `(u16)p3` to `effect+0x4c` on every matching non-null object. The corrected lifetime producer is retained in partially retracted `MAGIC-SHAPE-008`. Instant 30 walks the referenced unit's attached-effect list and compares its zero-extended byte `+0x0c` with full-dword `p0`, then writes `(u16)p1` to `effect+0x42` on every match (`TRIG-EFFECTDOMAIN-142`). The destination is the duration field used by `MAGIC-EFFMODE-009`. Missing cells, empty slots, absent matches and an empty unit-effect list are no-ops. Both mutations survive a mid-mission save through the effect serializers.

**Confidence.** High (both helpers read end to end; the all-matches loops and two different destination offsets exclude a shared first-match setter)

**Amended.** The two instant-29 operand-width clauses are superseded by TRIG-CELLEFFECT-045. EXP-0593 supersedes only the instant-30 `(u8)p0` comparison: `L16433` loads full-dword `p0`, `L16434`..`L16435` zero-extends the object's byte and compares them. The all-matches loop, destinations, no-op and persistence clauses stand. The correction is recorded in `retracted.md` and `TRIG-EFFECTDOMAIN-142`.

### TRIG-CELLTAIL-035

It takes `(spell, power, x, y)`, packs the addressed cell as `(u8(y) << 8) OR u8(x)`, and hands `R0227` the bytes `{spell, power, 0, y, 0, y}`; the helper creates or updates the cell's 52-byte dynamic record, rejects a cell whose dynamic-plane bit 0 is set, marks a new record for recomputation, and stores those six bytes at `+0x2c..+0x31`. The authored `x` is not copied into the tail. When an actor is attached, `R0458` accepts `+0x2c != 0 && +0x2c != 26`, indexes the spell table, and calls the temporary unit-target or cell-target caster: `+0x2c` supplies spell, `+0x2d` power, `+0x2e/+0x2f` source x/y, and the entering actor or its current cell supplies the target. The separate actor-arrival path `R0039` accepts `+0x2c == 26` and reads relocation x/y from `+0x30/+0x31`. The two shipped nodes store spell 3 or 9, so both qualify for actor-entry casting dispatch rather than the relocation arm; whether an actor enters either restored cell and the spell completes was not witnessed. The raw cell record is serialized (`SAV-CELLREC-017`).

**Confidence.** **High** for the writer, field-to-argument mapping and mutually exclusive consumer arms (all three routines are present as raw listings and every field read is a named instruction) / **Unknown** for shipped runtime activation and completed effect, because no controlled original load reached either cell

**Amended.** Former sole-reader and shipped no-effect clauses are refuted in `claims/retracted.md`.

### TRIG-PROPERTY-036

Selector 6 writes `(u16)p1` to `unit+0x94` (current health), 15 to `unit+0xbe` (defence), and 16 to `unit+0xc0` (absorption); any other selector performs no field store. All paths then call `R0562(unit, unit+0x14, 0)`. There is no clamp, sign test, maximum-health update or derived-stat recomputation before the notification. The campaigns author selector 6 once and selector 16 four times; selector 15 is implemented but absent.

**Confidence.** High for the selector and stores (one complete routine, with three distinct immediates and an unsupported-value fall-through) / Medium for the field names, joined from `HERO-HEALTH-032`, `HERO-FOLD-033` and `UNIT-PLACE-034`

### TRIG-CLOSURE-037

A parser that bounds the archive registry and requires every ALM and type-7 payload to tile exactly walks all 28 campaign maps on each preserved root, applies the builder's packed-parameter, reference-resolution and zero-left binding rules, and separates all authored checks, trigger-referenced actions, instant-6 subcommands, the build-time constant/drop nodes, dead dispatch arms and operations absent from campaign maps. The builder rejects zero nodes on either root. The audit finds 52 reachable operation rows on each root and zero partial or uncovered rows after `TRIG-TARGETID-032`…`036` and `AI-SCRIPTATTACK-120`. EN and RU have the same operation sets and reachability classes, but not identical authored counts: check 10 is 5 versus 4 and check 18 is 10 versus 9, so language agreement cannot be used as a count checksum. The supposed three remaining arms were instant 12, instant 23 and check 15; all are already active under `TRIG-ADDITEM-027`…`029` from EXP-0136.

**Confidence.** High for framing, vocabulary and reachability (all 56 ALM and type-7 payloads tile exactly; every fixture carries archive, map, type-7 and node offsets; deliberately removing the zero-left and packed-slot rules changes the matrix) / Medium for claim completeness, which is a cross-ledger judgement and not a property the bytes alone discriminate

**Amended.** Amended by `EXP-0160`; the completeness clause was false for instant 13, and `TRIG-TAKEITEM-038` closes it.

**Amended.** TRIG-ARMCOVER-129 is a wider editor/runtime vocabulary audit. Its 39 initially mixed or open effect rows are not the campaign reachability population counted here. The coverage judgement remains Medium; it does not mean every declared arm has an end-to-end High effect claim.

### TRIG-TAKEITEM-038


`L12455`…`L07967`: the arm loads `rec+0x30` (the unit) and `(u16)rec+0x40` (the item code), calls `R1522` on `unit+0x7c` — the container — and, **only if that returns non-null** (`L07974`, a zero result jumping to `L07967`), calls, at `L12456`…`L07975`, virtual slot `+0x04` of the returned object with argument 1. Slot `+0x04` of all four item vtables (`ITEM-CLASS-001`) is a scalar deleting destructor — `R2064` / `R2065` / `R2066` / `R2067`, each `this->~T()` then `AND arg,1` and a conditional one-argument `R1121`, all four read whole and all four slot values read out of the PE on both roots — so the argument `1` destructs **and frees**. It then falls into the tail at `L07967`, which calls `R0670(unit, unit+0x14)` unconditionally, so a code that matches nothing still costs one inventory-resync packet and nothing else. **That tail is shared with arm 12 and NOT with arm 11**: arms 12 and 13 reach `L07967` by `742d`, `eb1e`, `7409` and arm 13's fall-through, while arm 11's only two exits are `L07968 0f8486030000` and `L07970 e961030000`, both `L00892`, the dispatcher epilogue. **`R1522` detaches; it does not merely find.** It calls `R2057`, which walks the container comparing `R0885(element)` — `return (u16)element+0x40` — against the authored word, both masked to 16 bits; then on `(u16)item+0x42 <= 1` it unlinks the whole element through `R2068`, on `> 1` it splits one unit off through `vt+0x40` (`R2069` for `Item`: `+0x42 -= 1`, `new 0x50`, copy-construct, copy's `+0x42 = 1`), and either way reduces the container's running load `container+0x20 -= (i16)+0x4a × (u16)+0x42` at `L04599`, one of the four sites `ITEM-STACK-003` derived independently. So a stack of `n` loses exactly one and the caller owns the detached object. The retained `EnumRefs callto:R1522` receipt reports **2 hits / 1 owner / 0 orphan**, both inside `R0262`; this bounded instrument result is not the complete image-wide caller set. Corpus, both roots identical: **43 authored nodes over 8 maps, 41 trigger-referenced and runtime-reachable, 2 authored-unreachable**; every node binds exactly two slots `[0:Unit t=4][1:Item t=8]` with `p0..p3` all zero and every unit value in the `10001..11000` hero-ordinal band (`TRIG-REC-011`). 37 of the 43 labels read “Remove …” or “Take … back” and one more (“D - cut danath’s balls”) names a removal in other words; the five in `151.alm` read “Give Item N to Lord” and bind no second reference, so a transfer reading is excluded structurally rather than by majority

**Confidence.** High for the arm, the free, the detach and the tail membership (both routines read whole; the arm address read out of the PE on both roots; every quoted test a named instruction; tail membership fixed by branch displacements inside the same listing per `docs/INSTRUMENT.md` rule 6 rather than by a second decode; the destructive reading discriminated against a non-destructive find by an unlink, a split and a load subtraction another experiment derived independently) / **Medium** for the authored counts, which is agreement between two parsers sharing no code and nothing stronger / **Medium** for the notification's reach, cited from `TRIG-GIVEALL-025` and not re-derived
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

**Amended.** The image-wide caller clause is partially retracted (`claims/retracted.md`): `L15953` and `L15954` also call `R1522` in the out-of-line copies (`TRIG-ITEMREAD-123`, `TRIG-ITEMKEY-124`). The dispatcher behavior and its grades stand; no replacement global caller census is claimed. The historical Medium authored-count clause remains at its grade. `TRIG-ITEMCORPUS-125` separately establishes High for 43 instant-13 nodes, 41 reachable under fixed rule M3, over its named installed-map population.

### TRIG-XFERITEM-039


`L12457`…`L07970`: the result of `R1522(unit(rec+0x30)->+0x7c, (u16)rec+0x40)` is kept — `TRIG-TAKEITEM-038`'s detach — then the call to `R0670` at `L07977` on `(unit, unit+0x14)` **unconditionally**, then (`L07968`) a zero test of the kept result that jumps to `L00892`, then `R0929(ref(rec+0x3c)->+0x7c, <the kept detach result>)` and a second `R0670` on `(ref, ref+0x14)`. So the source's inventory-resync packet is emitted with the item already out of its container and **before** the destination is touched; a code that matches nothing costs exactly one packet, a match costs two. This is the mirror of `TRIG-ADDITEM-027`'s arm 12: 11 takes from `rec+0x30` and adds to `rec+0x3c`, 12 creates from a code and adds to `rec+0x30`, 13 takes from `rec+0x30` and frees. The three fields are the builder's, re-derived here at instruction level: the unit arm `R2070` stores its first resolved unit to `rec+0x30` (`L12458`) and its second to `rec+0x3c` (`L12459`), each followed by a null test that clears the build flag — so a node whose unit does not resolve is never built (`TRIG-BIND-010`) and at runtime neither reference is null. `rec+0x40` is `0xe18 + V` as a **word** (`L12454` adds 0xe18, `L12460` stores the 16-bit result at `rec+0x40`). **`rec+0x3c` is not type-checked.** The unit arm tests `[frame-0x18]`, the group arm `[frame-0x40]` and the player arm `[frame-0x20]` — three separate first/second flags storing to one shared field — so `rec+0x3c` holds a unit only when the node declares a second `Target_Unit` parameter. The editor's own declaration for the opcode does declare two (`From unit`, `To unit`, `Item`, all `Target_*`), which under `TRIG-PARAM-030`'s packing rule produces exactly the three fields the arm reads; that catalogue is not read by `rom.exe` (`TRIG-CAT-026`) and is used here only as an independent prediction of parameter count and type. Corpus: **0 authored nodes on either root**, over 38 EN and 33 RU script-bearing maps, 0 unparsed, by two parsers sharing no code. The shipped campaign never exposes this opcode, so the absence of a claim for it was not a gap in `TRIG-CLOSURE-037`

**Confidence.** High for the arm, its four field reads, the unconditional first notification and the conditional second (the arm read whole as one range with 0 undisassembled bytes; the arm address read out of the PE on both roots; every quoted test a named instruction; `EnumRefs callto:R1522` = 2 hits / 1 owner / **0 orphan** is only the retained instrument result, not a global caller census) / High for the builder's three stores (the two unit stores, their null tests and the item word are named instructions in `R0067`) / **Medium** for `rec+0x3c` holding a unit: no shipped node authors this opcode, so the binding rests on the builder's arm plus a non-authoritative editor declaration / **Unknown** for what the arm does when the node declares fewer than two `Target_Unit` parameters and `rec+0x3c` was never written
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

**Amended.** The complete-caller-set clause is partially retracted (`claims/retracted.md`): the retained listing also has calls to `R1522` at `L15953` and `L15954` (`TRIG-ITEMREAD-123`, `TRIG-ITEMKEY-124`). The dispatcher behavior and other grades stand. No replacement global caller census is claimed.

### TRIG-ITEMTEST-040


`R0404` (check 12) and `R0406` (check 17) are **21 instructions and 64 bytes each**, and the only differing bytes are the `CALL` displacement — `e8102ffdff` against `e8002dfdff` — which in both cases resolves to `R2057`. The `JZ` bytes are identical (`7412`); only the absolute target a disassembler prints differs, because the bodies sit at different addresses. Each reads `rec+0x30` and `(u16)rec+0x40`, calls `R2057` with `ECX = unit+0x7c`, and writes `1` or `0` to `session+0xbd34 + slot*4` — `TRIG-STORE-002`'s 100-int result file. `R2057` is the same finder `R1522` calls first, so the check is true exactly when instant 13 would free something from that unit and when instant 11 would reach its second half. Neither check writes any simulation state. This is the condition table's counterpart to instants 14 and 15, which `TRIG-ACT-004`'s effect list already records as byte-identical; the action table has 34 entries at **34 distinct addresses**, so both duplications are duplicated bodies rather than a repeated table entry. `EnumRefs callto:R2057` = **4 hits / 4 owners / 0 orphan**: `R1522`, `R0404`, `R0405` (check 16) and `R0406`. Those four are the named direct callers in that receipt; they do not bound every reachable item-by-code reader. Corpus, both roots identical: **check 12 authored 0 times, check 17 authored 23 times** over 38 EN and 33 RU script-bearing maps, all 23 binding `[0:Unit t=4][1:Item t=8]` with `p0..p3` zero. The live half of this duplicate pair is 17, as the live half of instants 11/13 is 13

**Confidence.** High for the byte identity, the two bodies' reads and the shared finder (two complete listings byte-compared with the one differing instruction named and both targets resolved; every read a named instruction; the 34 distinct table entries read out of the PE; the caller enumeration reports 0 orphan hits) / **Medium** for the authored counts, which is agreement between two parsers sharing no code and nothing stronger

**Amended.** The lookup population is bounded to the four named direct callers of `R2057`, not every reachable reader (`TRIG-ITEMREAD-123`). The historical Medium authored counts retain their grade. `TRIG-ITEMCORPUS-125` separately establishes High for its fixed-rule installed type-8 population: check 17 has 23 nodes, while check 12 has no type-8 node. It does not census check-12 nodes lacking type 8.

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the two bodies, their resolved targets and the table entries.

### TRIG-OFFMAP-041

The dispatcher `R0262` copies the 72-byte instant record onto its own stack at `stack+0x1c` (a 0x12-dword block copy at `L12307`), so `stack+0x24 + 4k` is `p_k` and `stack+0x4c`…`+0x60` are `rec+0x30`…`+0x44`; the same frame explains instant 3's `[stack+0x24]`/`[stack+0x28]` and instant 23's `[stack+0x24]`/`[stack+0x54]`. Arm `L12461` is three instructions: load `rec+0x30`, the resolved unit, from the frame at offset 0x4c, call `R0121`, jump to `L00892`. `R0121` is 26 instructions, read whole. `L12462` tests bit 3 of the byte at `+0x4c` (the zero case jumps to `L12463`) and returns immediately for an actor already carrying bit 3, so the arm is idempotent. Otherwise `[L04624]->R0865(actor)` clears the actor's n×n footprint from the map occupancy grid, n coming from the actor's own `vtable+0x1c`; `L12464` ORs in 0x8 and sets the bit; `([L00240]+4)->R1133(actor)` finds and unlinks the actor from the list. `AI-LIST-003` identifies `[L00240]` as the `CObList` that is `world+0xa4554`, the global on-map actor list every acquisition walk visits head to tail, and names this routine as its remover. Two calls to `R0623` follow: `(0x74, actor+0x04, 1, 0)` then `(0x74, actor+0x04, 0, actor+0x14)`. That helper stamps `TRIG-MSG-023`'s shared static packet at `L02444` — `+0x09` the type byte, `+0x0a` and `+0x0e` the two payload dwords, `+0x07` the addressee, taken as `(i16)word[arg4+0x04]` or **0 when the fourth argument is null** — so the first packet is a broadcast and the second is addressed to the unit's owner alone, exactly the distinction `TRIG-MONEY-028` reads on the same helper. **What the arm does not touch:** group membership, the item container `+0x7c`, the owner `+0x14`, the position object `+0x10` and health. A group whose members are all off the map therefore still answers its full count to check 1, because that arm is an unfiltered read of `group+0x0c` and only death unlinks a member (`TRIG-COUNT-015`, `TRIG-GRPLIST-016`, `TRIG-REAP-017`). `R0865`'s return value is discarded, so a footprint that fails to clear still sets the bit. `EnumRefs callto:R0121` = **4 hits / 3 distinct owners / 0 orphan**: this arm, instant 18's arm, instant 32's per-member loop and `R2071` outside the script. Corpus, both roots identical: **29 authored nodes over 9 maps, 17 trigger-referenced**, every node binding exactly one parameter — an editor kind-4 `Target_Unit` named `Unit`, nine `<None>` slots — and every unit value below 10001, the map's own type-6 id band

**Confidence.** High for the arm, the bit, the list removal, the two packets and the untouched state (three routines read whole; the stack frame fixed by the dispatcher's own record copy and cross-checked against two arms whose parameter use is already published; the list identity cited from `AI-LIST-003`, which names this routine from the other side; the caller enumeration reports 0 orphan hits on the repaired table) / **Medium** for the corpus counts, which is agreement between two parsers sharing no code

### TRIG-RETURN-042

Arm `L12465` loads the unit from the frame at offset 0x4c, calls `R0123` and jumps to `L00892`. `R0123`, 51 instructions read whole, reads the unit's **retained** cell through two one-instruction accessors on `[unit+0x10]` — `R0299` = `byte[pos+0]`, `R0300` = `byte[pos+1]`, the pair `TRIG-NEAREST-029` already reads — and calls `R1145(x, y, 0)`; on zero it calls `R1145(x, y, 3)`; on zero again it prints `"Unit can't return to map - no free place"` (`L12466`) and returns 0 with **nothing changed**, so the unit is still off the map and still carries bit 3. `R1145(x, y, r)` sets the position object to `(x, y)` through `R0289`, then attempts `(x − r/2 + rand(r), y − r/2 + rand(r))` repeatedly, each attempt storing the cell with `R0290` and asking `[L04624]->R1287(actor)` whether the actor fits; `rand` is `R0861(r)` = `(rand() × (r+1)) / 32768`, the inclusive helper `MISSION-DROP-002` reads. The counter starts at 0, is raised after a **failed** attempt and is then compared `JLE` against `(r × r)/2 + 1`, so the body runs `(r × r)/2 + 2` times: **2** attempts at `r = 0` and **6** at `r = 3`. If none succeeds and `r > 0` it then scans the whole square `[x − r/2, x + r/2] × [y − r/2, y + r/2]` in order. On success it calls `[L04624]->R0050(actor)` and returns 1. At `r = 0` the half-radius and `rand(0)` are both zero, so both attempts are the exact cell; the search is therefore the exact cell twice, then six random cells inside the 3 × 3 square around it, then that square exhaustively — and **the return cell is not authored anywhere**: no parameter of the node names a cell. On success `R0123` appends the actor back to the list at `[L00240]+4` through `R0032`, clears the bit (AND with 0xf7 at `L12467`), and emits three notifications in order: `R0811(actor)`, which walks the collection at `[L00380]` and sends once per element; `R0059(actor, 0, 0x20)`, the field-masked actor description, recursing over the same collection; and `R0623(0x74, actor+0x04, 0, 0)`, the same broadcast shape instant 16 emits with payload dword 1 instead of 0. `EnumRefs callto:R0123` = **4 hits / 4 owners / 0 orphan** — this arm, instant 33's per-member loop, `R0826` and `R2072`. Corpus, both roots identical: **27 authored nodes over 9 maps, 14 trigger-referenced**, one kind-4 `Target_Unit` named `Unit` on every node, every value below 10001

**Confidence.** High for the arm, the retained cell, the two-stage search, the failure path and the three notifications (four routines read whole; the log string read out of the image at the address the arm pushes; the random helper is another claim's already-read routine; the caller enumeration reports 0 orphan hits) / **Medium** for the corpus counts, which is agreement between two parsers sharing no code / **Unknown** what `R1287` rejects a cell for beyond occupancy: it was not read

### TRIG-MAPGROUP-043

`R2073` (arm 32) and `R2074` (arm 33) are the same 24-instruction body twice, differing only in the `CALL` displacement — `e8137dfbff` to `R0121` against `e8f27dfbff` to `R0123` — the same duplication shape `TRIG-ITEMTEST-040` reads on checks 12 and 17. Each takes `[rec+0x34]`, the resolved group, walks its `CObList` from `[group+0x04]` with the element at `node+0x08` and the successor at `node+0x00`, and calls its helper once per member with the member in `ECX`. Neither tests the member, neither emits anything of its own, and neither touches group membership, so a group emptied of map presence still has all its members. Arm `L12468` (instant 18) calls `R0121` on `rec+0x30`, reads that unit's retained cell bytes through the same two accessors, and calls `R0122` with `ECX = rec+0x3c` and `(x, y, 3)`. `R0122` is `R0123`'s placement half with the cell supplied by the caller: one `R1145(x, y, 3)`, and on failure `"Unit can't enter map - no free place"` (`L12469`) with no state change; on success the same list append, bit clear and three notifications. `rec+0x3c` is the builder's **second reference of any kind** (`TRIG-XFERITEM-039`, `TRIG-PARAM-030`), so instant 18 relocates a second unit only when the node declares two `Target_Unit` parameters — and every shipped node does: 3 per root on one map, each binding `[Unit t=4][Unit t=4]` and nothing else. EXP-0155's matrix note *"remove and place unit at cell"* is corrected on both halves: no cell is authored, and two different units are involved. `EnumRefs callto:R0122` = **1 hit / 1 owner / 0 orphan**, instant 18's arm alone. Corpus, both roots identical: instants **32 and 33 authored 11 times each over 4 maps, all 22 trigger-referenced**, each binding exactly one kind-2 `Target_Group` named `Group`

**Confidence.** High for the two group arms, the shared bodies, instant 18's two references and the corrected note (three routines read whole; the differing `CALL` displacements quoted as bytes and both resolved; the second-reference rule cited from two active claims and confirmed independently by every shipped node's declared parameter pair) / **Medium** for the corpus counts, which is agreement between two parsers sharing no code

### TRIG-CASTACTOR-044

This extends `TRIG-CAST-033` at field level and refutes none of it. Arm `L12470` reads `p5` at `[stack+0x38]` and calls `R1138(p0, p1, p2, p3, p4, p5)` when it is non-zero or `R1138(p0, p1, p2, p3, p4, 0x63)` when it is zero; the immediate is the literal 0x63 pushed at `L12471`, and `this` is `[[L00285]+0x14]`. `R1138` calls `R0914((u8)p0, (u8)p1, p4, power)` and then writes `dword[actor+0x54] = 0xe`, `byte[actor+0x60] = (u8)p2` and `byte[actor+0x61] = (u8)p3`. `R0914` allocates **0x198 bytes** (the size pushed at `L12472`), constructs through `R0901`, writes `actor+0x04 = 0` — no runtime id — appends the actor to `this+0x2c` with `R0292`, sets its cell with `[actor+0x10]->R0289(x, y, [L04624])`, allocates a 0x1c-byte object into `actor+0x140`, builds a 0x14-byte spell object from `(u8)spell` through `R0463`, writes `word[actor+0x88] = 0x1e`, stores `(u16)power` into `word[actor + 0xa8 + 2 × (R0915(spellObj) & 0xff)]`, calls `[actor+0x140]->R0464(spell, spellObj)`, and finishes with `actor+0x64 = spellObj` and `byte[actor+0x134] = byte[actor+0x135] = 1`. **The power is stored as a word and the spell id is truncated to a byte** where it reaches the spell constructor. `EnumRefs callto:R0914` = **2 hits / 2 owners / 0 orphan**, `R1138` and `R1137` — the helpers of instants 21 and 24 — but this does **not** imply script exclusivity: `R0458` reaches these helpers from actor-entry cells, including mission-10 type-9 data (`UNIT-M10CELL-054`, `UNIT-M10ENTRY-055`). The former no-non-script-path inference is **retracted by EXP-0269**; the constructor and caller census survive; `EnumRefs callto:R1138` = 4 hits / 3 owners / 0 orphan, the arm's two branches plus `R1139` and `R0458`. Corpus, both roots identical: **35 authored nodes over 6 maps, 28 trigger-referenced**, no reference field of any kind, six plain-int parameters, and the shipped maps' own names on all 35 nodes are `From X`, `From Y`, `To X`, `To Y`, `Spell`, `Power/skill` — an independent corroboration of the argument order `TRIG-CAST-033` derived from the code alone. **`Power/skill` is 0 on every one of the 70 nodes across both roots**, so the shipped campaign only ever takes the `0x63` branch. `Spell` values are 19 × 23, 21 × 5, 3 × 3, 8 × 3, 17 × 1. *EXP-0187 closes the accessor scope: the complete `R0915` body takes the Spell row at `+0x04`, pushes parameter index 2, calls the row accessor, and returns byte 0; the paired shipped title is `Sphere`. `L12473` then masks the result to a byte before the indexed store.*

**Confidence.** High for the constructor's field writes, the two-caller enumeration and the default branch (three routines read whole; every quoted store a named instruction; the allocation size and the default power are `PUSH` immediates; both enumerations state their instrument and report 0 orphan hits) / High for the corpus parameter names and the all-zero power, exhaustive over both roots and read out of the maps rather than out of a catalogue / High for the field identity after EXP-0187 (the persisted accessor body, parameter-index immediate, shipped title, caller mask, and indexed store form one continuous chain)

**Amended.** Exclusivity clause retracted.

**Amended.** The `EnumRefs callto:R1138` figure (4 hits, 3 owners, 0 orphan) is the enumeration of that instrument; the decoded rel32 scan of `AI-618` lists 6 sites into `R1138` and 4 into `R1137`, among them two sites into `R1138` and one into `R1137` in gap code outside any enumerated owner (`L06044`, `L06045`, `L06046`). The enumeration stands for the owners it saw.

**Amended.** EXP-0811: the test of `p5` is on the whole dword. Only exactly 0 takes 99. Any other value is cut to its low signed word, stored, and held to 0..100 when the spell is cast: 65536 gives power 0, not the default; 101 to 32767 give 100; a low word of 0x8000 or more gives 0. Prismatic Spray reads the low byte without the limit. The loader stores the constant unchanged. Instant 24 has no such test and no default. All 35 instant-21 nodes of each installed map set hold 0.

### TRIG-CELLEFFECT-045

Arm `L12474` passes `&rec` and the session object to `R1076`, which computes the key in **16-bit arithmetic** — the 16-bit value at `rec+0x0c` shifted left by 8 and added to the 16-bit value at `rec+0x08`, that is `(u16)(((u16)p1 << 8) + (u16)p0)` — and calls `R1083` on `session+0xa50`, the global map pointer `[L04624]` that `TRIG-SACK-022` settled. That lookup gates on `TEST byte[map + 0x10000 + key],0x20`, hashes `(key >> 4) % [map+0x540bc]` into the bucket array at `[map+0x540b8]`, walks the chain comparing `word[node+0x08] == key`, copies the matched record's **52 bytes** from `node+0x0c` into the scratch buffer at `map+0x5402c`, and returns `map+0x54040` — offset `0x14` into that copy. That 52-byte record is the one `TRIG-CELLTAIL-035`'s writer creates and `SAV-CELLREC-017` serializes, and it is the structure EXP-0124 left open. The arm then walks **six** consecutive dwords from the returned pointer (loop count 6, stride 4), and for each non-null pointer zero-extends the byte `[effect+0x0c]` and compares it with `dword[rec+0x10]`, the **full 32-bit `p2`**; on equality it writes `word[effect+0x4c] = word[rec+0x14]`. The six slots are copied pointers, so the write reaches the live effect object and not the copy. **No packet helper is called anywhere in the arm**, so instant 29 is invisible to a client until the effect's own tick changes what is drawn. Of the seven arms read this round, five (16, 17, 18, 32, 33) emit packets and two do not: instant 29, and instant 21, whose visibility arrives later through the temporary actor's own ticks. The arms that write only the session's register file or the two outcome counters — 3, 4, 5, 8 — send nothing either, so this is a property instant 29 shares with them while mutating an object outside the session. `EnumRefs callto:R1083` = **2 hits / 2 owners / 0 orphan**, this helper and `R0636`. This narrows `TRIG-EFFECTTIME-034` in two places: the key is an `ADD` in 16 bits and not an `OR`, so an authored `p0 > 255` carries into the y byte; and the effect-id test compares against the whole dword, not `(u8)p2`, so an authored `p2 >= 256` matches nothing. Both refinements are unobservable on shipped data — `p0 <= 130` and `p2 ∈ {3, 19}` on every shipped node — and both are recorded in `retracted.md`. Corpus, both roots identical: **23 authored nodes over 3 maps, all 23 trigger-referenced**, no reference field, four plain-int parameters named `X`, `Y`, `Spell`, `Duration` on all 23, `Duration` ∈ {1, 30000, 60000}, and every node's `(X, Y)` is the destination cell of an instant-21 cast on the same map

**Confidence.** High for the key arithmetic, the lookup, the six slots, the comparison width and the absence of any send (both routines read whole as complete listings; every quoted test a named instruction; the absence of a notification is a property of a 24-instruction body read end to end, not of a sweep) / High for the corpus parameter names and values, exhaustive over both roots / **Medium** that `effect+0x0c` is a spell id and `effect+0x4c` a lifetime, both cited from `MAGIC-ATTACH-016` and partially retracted `MAGIC-SHAPE-008` rather than re-derived

### TRIG-INSTCENSUS-046

A per-node walk of `scenario.res` on both preserved roots — 28 maps each, exact ALM and type-7 tiling required, the builder's reference gate, packed-parameter rule and zero-left binding rule applied, sharing no code with `trigclosure` or `trigdecide` — produces 279 rows in `evidence/node-census.csv`. Authored / trigger-referenced per root: instant 16 = **29 / 17**, 17 = **27 / 14**, 21 = **35 / 28**, 29 = **23 / 23**, and the corollary arms 18 = 3 / 3, 32 = 11 / 11, 33 = 11 / 11. The authored figures reproduce `TRIG-CLOSURE-037`'s matrix exactly, so a consumer planning against the authored counts is planning to build nodes no trigger can reach. **All 98 triggers that name a node of opcodes 16, 17, 21 or 29 carry `once = 1`**, so no shipped map re-fires a removal, a return, a cast or an effect-time write, although `TRIG-FIRE-007` permits it. Every census row is identical between EN and RU, the editor-stamped English parameter names included, which the RU campaign ships unchanged (`TRIG-CAT-026`). No node of any of these opcodes declares an `Item` (type 8) or `Building` (type 9) parameter and none declares a string — the builder has no string arm at all (`TRIG-PARAM-030`) — and the only parameter types present are 0, 1, 2, 4, 5 and 6. Every unit reference of instants 16, 17 and 18 is below 10001, the map's own type-6 band, so the multiplayer hero-ordinal question EXP-0136 and EXP-0160 left open does not reach these arms. **Limits the decodes imply.** The cell-record key is 16 bits with `x` in the low byte and its gate array at `map+0x10000` is 65536 entries, so the space instants 25 and 29 can address is **256 × 256**; the largest shipped campaign map is exactly **256 × 256** (`140.alm`, both roots), so the shipped data meets the limit and never exceeds it. `effect+0x4c` and the cast actor's power slot are words, so a duration or power above 65535 truncates; the largest shipped duration is 60000. Instant 17 tries the retained cell twice. Then instant 17, and instant 18 from its start around the removed unit's cell, draw up to six cells with radius 3, each axis -1, 0, +1 or +2 with the same chance, so the draws reach a 4 × 4 square; the last scan covers the 3 × 3 square. Every cell is clamped to 8..size-9. Every one of these limits is an engine width or an engine search bound rather than a stored field, so raising any of them changes no byte of any shipped file

**Confidence.** High for the widths, the search bounds and the map extents, which are named instructions, `PUSH` immediates and a header field read over the whole corpus / **Medium** for the counts, the once-flag universal, the parameter-type surface and the EN/RU identity, which are corpus agreement between two parsers sharing no code and nothing stronger

**Amended.** EXP-0813. The clause on the reach of instants 17 and 18 is retracted: it gave the 3 × 3 square of the last scan for the whole search. `MISSION-SCATTER-053` has the rule of the draw, 0 to r with both ends. `retracted.md` holds the wording.

### TRIG-GRPARM-047

`R0156` case 9 (`Par0 = 10`, the editor's `Group Command : Attack`, parameters `Victim` and `Group`) stops every member (`R0007`, `ord+0x50 = 0`, `ord+0x38 = 0`), sets `grpAI+0x20 = 0` (`L00435`), and then walks the group a **second** time calling `R0225(member, Victim)` — `AI-COST-071`'s target-cost routine — and comparing the result with `0xffffff` (`L01157`, the compare at `L01158`). That value is returned only from `L00781`, the arm taken when `AI-PREF-070`'s preference matrix cell is 0. **On the sentinel the arm does not call `R0309` at all**: it calls `R0088` (`L01159`), which sets `actor+0x50 = 0xc`, `ord+0x00 =` the member's own cell and `ord+0x08 = 0` — acquire with no leash, the disposition the *named* unit gets, not an attack on it. Off the sentinel, `R0309` gives the named unit itself the same three writes (`L12475`…`L12476`) and every other member `actor+0x50 = 3`, `ord+0x0c =` the named unit, `ord+0x14 = (u8)actor+0x12c`, `ord+0x08 = 0` (`L12477`…`L12478`). The gate is **not** script-specific: the player's attack order `0x19`, `R0006`, carries the same call and comparison at `L02054`/`L02052` with `R0088`'s body inlined at `L12479`, which is the half `AI-CMD-054` published. Cases 10 and 14 (`Par0 = 11` `Defend`, `Par0 = 15` `Follow`) reproduce `AI-FOLLOWSET-116` exactly: the named unit gets `0xc` and every other member the escort state — **8** for Defend (`L01116`), **`0x11`** for Follow (`L01119`) — with `ord+0x10 =` the named unit, `ord+0x08 = 0` and `ord+0x70 =` the third argument, or **3** when that argument is zero (`L01107`, `L01109`). Corpus, `tools/instcensus -mode sub6`, identical on both roots and reproducing `AI-GROUPCMD-020`'s nine per-subscript figures and `AI-FOLLOWRANGE-115`'s two range distributions from a probe that shares no code with either: **135** instant-6 nodes, of which sub-command 10 = **5 authored / 3 reachable** over 4 maps, 11 = **6 / 1** over 5, 15 = **10 / 5** over 4. Every trigger slot naming a node of these three carries `once = 1` (4, 1 and 5 slots), but that is **not** a property of group commands as a class: sub-command 4 has 4 `once = 0` slot bindings, 5 has 2 and 14 has 1. **The veto is authored-unreachable in the shipped campaign, established positively.** The matrix's only zero cells are `M[1][3]` and `M[2][3]`, so a zero needs a candidate of movement domain 3; all five shipped `Victim` references are Humans — three are unit `10001`, outside the map's own type-6 band, and the two in-band ones resolve through `ALM-CLS-052` to `Man_Sword2Handed` (`40.alm`) and `ManMage_Staff` (`71.alm`) — and the Humans collection ships no `MovementType` cell on either root, so every human actor is domain 1 (`AI-FLIER-073`). The candidate column is 1, or 0 after the routine's own `k := 0` remap, and neither column holds a zero in any row

**Confidence.** High for the arms, the gate, both dispositions and the escort writes (five routines read end to end, every cited effect a named instruction, the two branch targets the arms of one `JZ`, and `callto:` on each helper complete with 0 hits in orphan code) / High for the veto's shipped unreachability, which follows from the matrix's zero positions and a definition-level fact about the Humans collection rather than from a count / **Medium** for the census figures and the EN/RU identity, which are corpus agreement between two probes and nothing stronger

### TRIG-GRPLIMIT-048

The escort range of sub-commands 11 and 15 is a **32-bit authored field read through an 8-bit path**: both arms load the node's `+0x0c` int with a byte move (byte loads of offset 0xc at `L01132` and `L01128`) and both helpers compare and store one byte (`L12480`, `L12481`), so an authored 256 behaves as 0 and coerces to **3**. Shipped values are 1–6 (`AI-FOLLOWRANGE-115`), so no shipped byte is at the limit and widening the path changes no shipped file. The **player** road cannot author a range at all: order `0x1b` pushes a literal `0` (at `L12482`) into `R0190`, so a player-issued Defend is always range 3 while a script-issued one spans 1–255 — the script surface is strictly the wider of the two, which is the opposite of the usual direction. Sub-command 10 has **no** authored parameter beyond its two references: its four packed ints are 0 in all five shipped nodes, so the arm's whole customisable surface is which unit and which group, and its one behavioural gate is a **compile-time constant** — `AI-PREF-070`'s sixteen bytes are written by the AI manager constructor and appear in no shipped file, so changing which pairs may be ordered to attack is a code change and not a data change. The group walk itself is unbounded in both arms (`R0070` / `R0071` to exhaustion), so no member ceiling applies; the largest shipped group named by one of these nodes holds 9 members. Every limit here is an engine width, an engine constant or a call-site literal rather than a stored field, so lifting any of them changes no byte of any shipped file

**Confidence.** High (each limit is a named instruction or an immediate: two byte loads, two byte stores, one pushed zero, and a matrix whose sixteen stores `AI-PREF-070` cites in the constructor) / **Medium** for the shipped-range and member-count figures, which are this experiment's own census

### TRIG-MSGCORPUS-049

`tools/msgtext` re-implements the container walk and the type-7 array walk from `formats/alm/format.md` and walks every `.alm` on each preserved root — the 28 campaign maps inside `scenario.res` and the loose maps at the install root, which the campaign-only censuses do not read. Per root: **254** instant-2 nodes over the same 28 campaign maps, reducing to **242** distinct (map, message number) pairs. The gap of 12 is 11 pairs authored more than once, one of them three times (`90.alm` number 5); the others are `10.alm` 15 and 19, `150.alm` 6, `20.alm` 0, `40.alm` 8, `60.alm` 8 and 10, `80.alm` 3 and 6, and `90.alm` 9. Message numbers run **0..25**, so the path's `%02d` never widens, and one map raises **0** twice. The **10 EN and 6 RU loose maps carry no instant-2 node at all**, and all of them parse, so the operation is confined to the campaign in shipped data. Resolution against `main.res`: EN ships **225** `text/battle/m<N>/event<NN>.txt` nodes and **223** of the 242 pairs name one; RU ships **228** and **226** resolve. The 19 EN and 16 RU unresolved pairs differ by exactly the three files `DLG-LANG-010` names, `m100/event09`, `m130/event07` and `m150/event10`, which RU ships and EN does not. Two shipped files are raised by no node on **each** root: `m50/event11` and `m61/event06`, both one part, both tagging `npc=21`. The 28 event directories are exactly the 28 campaign map numbers in both directions, which is what `DLG-MISSION-026` requires of the shipped data. The EN 223/242 figure reproduces `MISSION-TEXT-005`'s, measured with a different tool, and the 254 reproduces `tools/instcensus -mode census -insts 2`, a different container walk

**Confidence.** High — two independent container walks agree on the node count and its per-map distribution, the resolution reproduces a figure published from a third tool, and the census is exhaustive over both roots rather than sampled; its blind spot is that it reads the archive registry, so a node the engine reaches by some other route would not appear

### TRIG-MSGLIMIT-050

Six limits, from `DLG-MSGNUM-025`, `DLG-MISSION-026`, `DLG-SOUND-028` and `DLG-TAGARM-027`. **(1) Reserved value:** message number **255** reaches the handler as the mission-lost sentinel `0xff` and produces the lose panel. Hard, in the image, at `L03537`; lifting it is a code change and touches no shipped bytes, since the corpus maximum is 25. **(2) Path shape:** the text is `main\text\battle\m<mission>\event<NN>.txt` inside `main.res`, with the mission number taken from `campaign+0x660` and never from the packet, so a map's announcements can only live in the directory its own number names. Hard, in the image; lifting it is a code change and no shipped bytes. **(3) Number space:** the mission number is validated against a data list of `0x4c`-byte entries, not a compiled table, so a new mission number costs a list entry, an `<n>.alm` and a matching text directory. Soft, in data. **(4) Absence:** a number naming no shipped file produces nothing — no window, no fallback, no sound (`DLG-ABSENT-003`), which is what 19 EN and 16 RU shipped raises already do. Soft, in data: shipping the file removes it. **(5) Concurrency:** a second announcement arriving while any dialog is open is dropped, not queued (`DLG-LIFE-005`), so an authored burst of announcements loses all but the first. Hard, in the image, at `L03312`; lifting it is a code change. **(6) Audio and conditionals:** the fifteen markup literals all apply on this surface, and `sound=`, `tune=`, `npcalive=` and `npcdead=` are unused by any shipped `text/battle` file, so all four are available in data with no code change. The one hazard a consumer must reproduce is the substring nesting of `DLG-TAGARM-027`, which is a property of the parser rather than of the data

**Confidence.** High for the five limits that rest on a named instruction, and High for the corpus figures behind (3), (4) and (6) / **Medium** for (6)'s completeness, since `DLG-MARKUP-007` grades the four npc-flag arms' effects Medium and this row does not improve on that

### TRIG-CHECK-051

Arm `L12483` compares `p0` (`[stack+0x1c]`) against 6 (the compare at `L12483`, with the unequal case jumping to `L12305` at `L12484`); off the literal the arm writes nothing to its own slot. On the literal it reads the sign-extended 16-bit word at `+0x94` (`L12485`) from the referenced unit and stores it into its slot at `session[0xbd34 + slot*4]`. `unit+0x94` is the field `HERO-HEALTH-032` reads at the melee strike write and `UNIT-PLACE-034` reads at placement. The shared instant-opcode-34 writer (`R0873`, three-way selector on its own `p0`) stores the identical offset unconditionally on `p0 == 6` (`L12486`…`L12487`, a 16-bit store to `+0x94`), and its other two selectors write `unit+0xbe`/`unit+0xc0` instead — a different site, sharing no code with the check-4 arm, agreeing on the same offset. The shipped campaign's own editor labels for all 10 authored check-4 nodes, both roots, name the field directly: `HorseMan 1's HP`, `HorseMan 2's HP`, `Orc Guard 1's HP`, `Orc Guard 2's HP`, `n-d Ogre's HP`, `D - Fergards health`, `D - 4th health`, `Skrakan alive?`, `D - trolls health`, `Get parameter Peasant`. Every node's own plain parameter (file slot `Par1`) is 6, matching the arm's own gate, min and max over the corpus

**Confidence.** High — three sites sharing no code (the check-4 read, the instant-34/selector-6 write, and the corpus's own editor naming) agree on the same offset and field, excluding the alternative that this is an unrelated or differently-scaled field at `unit+0x94`

### TRIG-CHECK-052


`R0405` calls the shared container finder `R2057` (`L12488`) with the unit's item container and the authored item code — the same linked-list-by-code search `TRIG-ITEMTEST-040` already reads for checks 12 and 17, confirmed independently at this call site. On a null return (`L12489` zero test, `L12490` branch) the arm stores `0xff` into its own slot and returns. The found branch never reads the finder's return value again — checked instruction by instruction over both branches, 21 instructions total — every position reference re-loads the unit reference at `rec+0x30`, the unit reference, three times (`L12491`, `L12492`, and the chain loaded from it), and the byte-truncated `p0`/`p1` pair (byte loads of `rec+0x8` and `rec+0xc`) is fed through the Chebyshev-distance helper chain `TRIG-DIST-014` reads elsewhere (`R0300`/`R0299`/`R0162`) against the unit's own position object (`[unit+0x10]`), then masked to 8 bits before the store. This refutes the reading in `EXP-0080`'s own uncited evidence note (`evidence/rom-vocabulary.md`), which reads this arm as `dist(item,(p0,p1))`: the distance target is the unit. The corpus's own parameter names (`X`, `Y` for file slots `Par2`/`Par3`) match the `p0`/`p1` pairing `TRIG-PARAM-030`'s packing rule predicts once the two reference-typed slots ahead of them (`Par0` Unit type 4, `Par1` Item type 8) are excluded from the plain-int count. The item reference is a stored code resolved by a live container search at every evaluation, not a build-time pointer (`TRIG-PARAM-030`), so it falls outside `TRIG-BIND-010`'s build-time resolution guarantee — the not-found branch is a designed fallback, not an unreachable hazard. Corpus, both roots identical: 7 authored nodes over 3 maps, 1 trigger-referenced

**Confidence.** High for the mechanism and the correction to `EXP-0080`'s note (the found branch's only use of the finder's return value is the null test, confirmed by reading both branches to their end; the position source is the unit reference, re-loaded three times) / **Medium** for the corpus counts, produced by this experiment's own single probe (`tools/trigcheckarms`) and not cross-checked against a second parser

**Amended.** The historical Medium corpus-count clause retains its grade. `TRIG-ITEMCORPUS-125` separately establishes High for seven check-16 type-8 nodes, one reachable under fixed rule M3, over its named installed-map population.

### TRIG-CHECK-053

Former headline: Check opcode 21 and instant opcode 26 are the unconditional getter/setter pair for `structure+0x42`, a 16-bit field `SAV-BLDG-037` separately reads as one half of a save-record current/maximum pair; the shipped script corpus's own labels for the field are switch/state names, not health. Arm `L12493` reads the sign-extended 16-bit word at `+0x42` (`L12494`) from the referenced structure unconditionally — no `p0`/`p1` test, no other parameter read — and stores the value into its own slot. The inline instant-26 arm (`L12495`, in the action dispatcher) writes the same offset unconditionally, the 16-bit store at `L12496` of the low 16 bits of `p0` to `+0x42`; unlike the shared instant-34 writer's three-way `p0` selector, there is no selector here and no notification call after the store (instant 34's tail calls `R0562`; this arm does not). `SAV-BLDG-037` independently reads the identical offset from `Building::Serialize` (`R1585`) as `u16 +0x42` paired with `u16 +0x44`, a third site sharing no code with either script arm, corroborating the 16-bit width. The shipped campaign's own editor labels for all 16 authored check-21 nodes, both roots, name a switch or puzzle-state concept exclusively: `D - switch state`, `_C1`, `_C2`, `_C3`, `_C4`, `_O11`, `_O12`, `_O21`, `_O22`, `_O31`, `_O32`, `_O41`, `_O42`, `D - lower switch state`, `D - upper switch state`, `D - dragons switch` — none names health, hit points or damage. The structure reference is inside `TRIG-BIND-010`'s exceptionless build-time guarantee, so no shipped node dispatches either arm against an unresolved reference, although neither arm carries a runtime null check. Corpus, both roots identical: 16 authored nodes over 4 maps, all 16 trigger-referenced, each carrying only the `Target_Structure` reference and no plain parameter

**Confidence.** High for the mechanical facts — offset, 16-bit width (cross-confirmed by the save serializer, a site sharing no code with either script arm), unconditional access on both sides, and the absence of a selector or notification call, each a named instruction / **Unknown** for the field's semantic label: the mechanical shape agrees with a health-like current/maximum pair, but the shipped script corpus's own naming for every authored consumption of this offset is switch/state, never health, and no claim in this repository names the field's meaning directly (`go run ./tools/claim -k` on `structure+0x42`, `0x42`, `structure health`, `siege`, `fortif`, `structure destr`, `structure capture`, `building destr` — `SAV-BLDG-037` the only hit, itself Unknown on this point). Both readings may be true of different Building subtypes; this claim does not choose between them

### TRIG-CHECK-054

Former headline: Corpus census and limit analysis for check opcodes 4, 16 and 21: authored/reachable counts by root and map, and every limit the three arms imply — an engine width or a call-site literal for two of them, a stored save-record field for the third. `tools/trigcheckarms`, sharing no code with `tools/scriptarm` or any other type-7 tool in this repository, walks the 28 `scenario.res` campaign maps and the standalone `.ALM`/`.alm` files on each preserved root (10 EN, 5 RU) and reproduces the check-4/16/21 population. Per root, identical: check 4 = **10** authored / **10** trigger-referenced over 5 maps; check 16 = **7** authored / **1** trigger-referenced over 3 maps; check 21 = **16** authored / **16** trigger-referenced over 4 maps. All authored nodes of all three opcodes are inside the 28 campaign maps; the standalone maps author none of the three on either root, so the campaign-only and full-corpus populations agree here. Widest authored value per slot (`evidence/limits.txt`): check 4's `Target_Unit` reference reaches 443; check 16's X/Y (file slots `Par2`/`Par3`) reach 116/130 against an 8-bit (0–255) runtime read width; check 21's `Target_Structure` reference reaches 317. **Limits.** Check 4's gate is a call-site literal (`CMP ...,0x6` at `L12483`), an engine constant rather than a stored field; raising it changes no shipped file, since the corpus's only authored `Par1` value is 6. Check 16's X/Y are read 8 bits wide (byte loads); no authored value approaches 255, so the limit is unreached in shipped data and lifting it changes no shipped file. Check 21 and instant 26's field is a stored 16-bit record member confirmed by the save serializer (`SAV-BLDG-037`), not an engine width or a call-site literal — lifting its width changes the save record's own bytes, unlike the other two arms' limits

**Confidence.** High for the widths and the gate literal, each a named instruction or an immediate read directly from the disassembly / **Medium** for the authored/reachable/maps counts and the campaign-vs-standalone population agreement, produced by this experiment's own single probe and not cross-checked against a second parser

## Binding

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-BIND-063 | The selected Trigger-binding block reads condition IDs at R+0x80/+0x84+8*i, comparison words at R+0xa8+4*i, action IDs at R+0x98+4*i and once at R+0xb4, then publishes separate compiled records. | High / Unknown | ✔ promoted | [EXP-0353](../experiments/EXP-0353-trigger-storage/) |
| TRIG-HEROORD-075 | A hero ordinal is a role test, not a roster position: `R0508` returns the first named actor of the first player's flat list, then of the actor registry, that passes a typeID, class-bit and face test. | High / Medium | ● active (amended) | [EXP-0427](../experiments/EXP-0427-hero-ordinals/) |
| TRIG-HEROTPL-076 | Ordinal k >= 1 applies the `Flags` tokens of registry section `npc(21+k)`, so 10002..10006 name five roles, not five roster slots; the template table is indexed by section number. | High / Medium | ● active | [EXP-0427](../experiments/EXP-0427-hero-ordinals/) |
| TRIG-HEROBIND-077 | A hero ordinal is resolved only in the script binder, once per node reference, at map load and again in the world serializer's restore arm after players and actors load, so a SAV load re-resolves from loaded state. | High / Medium | ● active (amended) | [EXP-0427](../experiments/EXP-0427-hero-ordinals/) |
| TRIG-HEROFAIL-078 | An ordinal with no qualifying actor resolves to 0, logs `Can't resolve hero %d.` and leaves its node unbuilt without stopping the load; a missing template record, an ordinal above 234 and an empty player list are unguarded. | High / Medium | ● active (amended) | [EXP-0427](../experiments/EXP-0427-hero-ordinals/) |

### TRIG-BIND-063

OriginalL12497 gates the first condition;L12498/L12499 address three pairs;L12318/L12500/L12501 read the tail controls;L12502 appends to session+0xc2b4. No direct access to R+0x40..0x7f is demonstrated in this local block.

**Confidence.** **High** for the byte-verified direct accesses and copies. **Unknown** for global non-use: key pointers reach unexpandedL12503 throughR2053, diagnostic/computed calls and record aliases remain frontiers. This static trace is not a compiler mutation or native gameplay witness.

### TRIG-HEROORD-075

`R0507` sends `value - 10001` to it (`L12504` subtracts 0x2711, `L12505`). Gates in order: the world flag `[L00285]+0xc` nonzero returns 0 (`L12506`); `P` is the first element of the player list `[L00380]` through `R2075` (`L12507`), not a search for the human; `X = P+0x34`, the primary character (`SAV-HERO-059`), and a null `X` returns 0 (`L12508`). The world flag is set at map load to `1 < map+0xd4`, the map's player capacity (`ALM-META-058`), and the server constructor also writes it as `arg0 < 2` (`PARTY-PERSIST-014`); on a map whose capacity is above 1 every ordinal resolves to 0.

Three accessors read an actor. The typeID test is `(u16)+0x0e` in `{0x22, 0x24}` (`R0841`, called sex below). The class bit is `+0x4c & 4` (`R0442`), which a positive mana column sets (`HERO-CLASS-013`). The face is `+0x4b & 0x3f` (`R1363`).

Scan one walks `[P+0x20]+4`, the player's flat actor index (`PARTY-ORIGIN-010`). Scan two walks `[L00240]+4`, the actor registry. Each walks head to tail, skips an actor whose `+0x80` `CString` has length 0 (`HERO-NAME-079`; `L04516`, `L04517`) and calls `R0908(X.sex, X.class, X.face, A.sex, A.class, A.face, ordinal)` (`L12509`, `L12510`). The first non-zero answer is the result. No answer returns 0 (`L12511`).

Nothing else is tested: not health, corpse stage, placement, owner or group, the `Hero` or `Human` flag, hire or join origin, or `AddHero`. For ordinal 0 the predicate is equality of all three values with `X` (`L12512`..`L12513`), so the first named actor in flat order that shares them wins, normally `X` itself.

The original instructions of `R0508`, `R0908`, the accessors and the iterator ran in emulation on synthetic lists (unicorn; only the string constructor and the token test `R1286` are replaced, see `TRIG-HEROTPL-076`). 16,800 exhaustive cases over ordinals 0..9 with the shipped templates, plus 6,000 random-list trials (2,000 each single-player, world flag set, null primary), matched a separately written model of this rule with 0 mismatches. Five wrong rules (k-th flat entry, no name test, no default-face rule, no registry scan, inverted `!MySex`) disagreed with the machine code in 801, 158, 310, 111 and 164 of 2,000 trials.

**Confidence.** **High** for the gates' branches, the accessors' bit tests, the scan order and the ordinal-0 predicate: the routines are read whole, and the emulation of the original instructions agrees with a separately written model of the rule, with five loss controls that each fail. **Medium** that the list head is the human player (insertion order read from `PARTY-PERSIST-014`, not from the list writer). **Medium** for the meaning of the world flag as a map capacity (set at map load and by the server constructor; whether the restore arm rewrites it before binding is not read). **Medium** for what typeID sex and the class bit mean for a shipped companion (their values at the binder are not read). **Medium** for the lists' contents on the new-mission path (not read; `TRIG-HEROBIND-077` covers the SAV restore path).

**Unknown.** Whether the list head is always the human player of a single-player session. What `Player+0x20` and the registry hold at the call on the new-mission path. Whether the restore arm rewrites the world flag `+0xc` before the binder runs. The typeID and class bit of the shipped companion rows at the binder.

**Amended.** EXP-0514 narrows the clause on the new-mission lists. The type-6 contribution to the registry is read: at map load the spawner inserts the placed actors of every owner in record order just before the binder (`TRIG-MAPORD-105`, at its grades), and among them only npc-arm placements are named (`TRIG-MAPNAME-106`). Two parts stay open: whether the registry still holds the previous mission's actors (Unknown) and whether a carried companion is in `Player+0x20` at binding (Medium, `TRIG-MAPORD-108`). The Medium for the lists' contents and the matching Unknown stand for those two parts. EXP-0515 closes the first: the mission-end cull empties the registry, so on the new-mission path the binder sees this map's type-6 placements and no actor of the previous map, unless an out-of-tick command inserted one (**Medium**, `MOVE-113`).

### TRIG-HEROTPL-076

`R0908` loads `[[L03415] + 0x54 + k*4]` (`L12514`..`L07544`), the record of `npc(21+k)`. `R0499` builds the table for sections 0..255 (`npc%d`, `L12515`; loop bound 0x100 at `L12516`). A record exists only when `Flags` is non-empty (`L12517`, the empty case jumping to `L12518`), with `Flags` at `+0x08` and `Face` at `+0x0c`. `InitInstance` `R0326` calls it (`L12519`).

The predicate ANDs nine tests, each active only when `R1286` finds the token in the `Flags` string and does not find `!` + token: `Mage` actor class bit set, `Female` actor sex, `MySex` same sex as `X`, `MyClass` same class as `X`, `!Mage`, `!Female`, `!MySex`, `!MyClass` their negations, and `Face` template face equals actor face (`L12520`..`L12521`). `Hero`, `Human`, `Me`, `Start` and `Platoon` are never queried.

`R1286` calls `R0996`, the `CString` find, which calls `L12522`. With `[L03507]` zero that routine runs the byte-compare substring search `R1282`; otherwise it compares byte by byte and steps over double-byte lead bytes through `L03683`. `L09565` builds `!` + token (`L12523` is `!`) through the `CString` copy `L12524`. The test is a case-sensitive substring match on the `Flags` string. The emulation replaces `R1286` with that behaviour, `token in Flags and "!" + token not in Flags`.

With no `Face` token the actor's face must equal the default face of its own class and sex (`L12525`..`L12526`): `[L07530 + (2*class + sex)*4]`, filled at `L12527`..`L12528` from the `Face` key of `[MaleFighter]`, `[FemaleFighter]`, `[MaleMage]`, `[FemaleMage]` (5, 1, 3, 1 in the shipped registry).

Shipped `npc21..npc26` are identical on both roots. For an actor whose typeID test and mana-derived class bit are the ones the accessors read: 10001 is the exact triple of `X`; 10002 (`Hero,Mage,!MySex,Start`) a mage of the other sex with its default face; 10003 (`Hero,!Mage,!MySex,Start`) a non-mage of the other sex with its default face; 10004 (`Hero,!MyClass,MySex,Start`) the other class, the same sex, default face; 10005 (`Hero,Face,!Female,!Mage`, face 1) a male non-mage with face 1; 10006 (`Hero,Face,Mage,!Female`, face 4) a male mage with face 4.

The same tokens choose the companion records the maps spawn (`HERO-JOIN-120`: npc23, npc24, npc25, npc26) and the town companion of `AddHero=22`, whose template is composed from the `npc22` tokens (`REG-SCN-098`: an existing male selects `PC_Reniesta`, a female `PC_Fergard`). The published Humans face column lists faces 1, 3 and 1 for `PC_Naira`, `PC_Fergard` and `PC_Reniesta`; those equal the default faces of their classes and sexes in the table above. Their typeID and mana column were not checked here.

Corpus: the published node table of the 38 EN maps (1,477 nodes). 5 rows are not parsed: message actions in `130.alm` (actions 4, 5, 6, 17) and `90.alm` (action 31) whose quoted text splits the row; each carries one message number from 3 to 11. In the parsed rows there are 196 hero-band `Target_Unit` references: 10001 x135 (23 maps), 10002 x22 (7), 10003 x11 (5), 10004 x4 (3), 10005 x13 (6), 10006 x11 (`151.alm` only). None is above 10006. `60.alm` uses 10001 x16, 10002 x7, 10005 x2.

Two ordinals can resolve to one actor: a male fighter primary with face 1 satisfies 10005 as well as 10001 (emulated).

**Confidence.** **High** for the index arithmetic, the nine tests, the token test as read through its callees and the default-face rule (instructions read whole; emulation agrees, see `TRIG-HEROORD-075`). **Medium** for the shipped `Flags`, `Face` and default-face values (published registry values, not re-read from `scenario.res` here). **Medium** for the role meaning of sex and class in a shipped companion (the typeID and class bit of those rows at the binder are not read). **Medium** for the corpus counts (one parser's table, EN root, 5 of 1,477 rows unparsed).

**Unknown.** The typeID and class bit of the shipped companion rows at the binder. The runtime value of `[L03507]` and so which search branch runs for a double-byte `Flags` string (the shipped `Flags` are ASCII). The RU maps' ordinal census. The template record of any `npc` section with empty `Flags`. The 5 unparsed node rows were read as message actions from the table, not from the maps.

### TRIG-HEROBIND-077

`R0508` has one caller, `R0507` (`L12505`). `R0507` has four callers (`L12529`, `L12530`, `L12531`, `L12532`), all inside `R0067`; the only standard frame-pointer prologue starts in `L12533`..`L12534` are `R0067` and `R0461`. The result is stored into the record being built (`L12459`). Each hero-band reference in a node is resolved on its own, so a script is resolved once per node reference (135 sites for 10001 in the published EN table, `TRIG-HEROTPL-076`).

Search bounds: in the EN `rom.exe`, the immediate `0x2711` occurs at three instructions and `0x2af8` at one, all in `R0507` (`L12535`, `L12536`, `L12504`, `L12537`); the raw dword scan of every section finds the same sites plus a call displacement at `L12538`. A raw dword scan finds no stored pointer to `R0508`, `R0507`, `R0067` or `R0128`, and the linear sweep of `.text` finds no other reference. No other routine in the linear `.text` sweep compares against 10001 or 11000, and no check or instant arm calls the resolver. A comparison that uses another constant was not swept.

`R0067` has two callers: `R0128`, map load, `L00959` with second argument 1, after the spawner `R0151`; and `R0414` in its load arm (`L08871`, the equal case jumping to `L05933`), `L01841` with second argument 0. The binder reads its second argument once, at `L00381` (a compare with zero), before the resolver call sites, and no other `[frame+0xc]` appears in the routine, so the argument 1 versus 0 difference between the two callers does not gate resolution.

In the restore arm the order is `R1372` on the player list (`L08155`), the actor-registry rebuild (`L12539`), the map record loader `R0478` (`L02287`), the session (`L12540`), and then the binder. The scan therefore reads the loaded `Player+0x34`, the flat index rebuilt from the loaded groups (`PARTY-ORIGIN-010`) and the loaded actors.

`Unit::Serialize` writes and reads the scan's inputs: `+0x4b` and `+0x4c` (`L12541`, `L12542`; load `L12543`, `L12544`), the `+0x80` `CString` (`L12545`; load `L12546`) and, through `R0950`, `(u16)+0x0e` (`L12547`; load `L12548`..`L08998`).

**Confidence.** **High** for the caller set and the restore-arm order (raw scan, linear sweep, immediate sweep, prologue scans, listing order of one function), bounded to the EN image and the linear `.text` sweep. **Medium** that the three inputs at binding equal the stored values (the unit arms are read, post-load derive code is not). **Medium** for the map-load arm's roster contents (not read).

**Unknown.** Whether the script state in a SAV carries resolved pointers or is rebuilt only by this binding. Whether any code between the unit load and the binder rewrites `+0x0e`, `+0x4b` or `+0x4c`. The lifetime of a resolved pointer after its actor is torn down.

**Amended.** EXP-0514 reads the map-load arm's roster: the spawner runs immediately before the binder, and the session start does not call the party placement walk (`TRIG-MAPORD-105`, High); that the party is placed after the binder is Medium there, against the party-first reading of `MOVE-TICK-014`. EXP-0515 places the members the join walk places after the binder (High) and keeps the whole party's order Medium, open to a companion inserted by AddHero between missions (`MOVE-114`). On the map-load path no routine between the Humans constructor and the binder stores to `+0x0e`, `+0x4b` or `+0x4c` at those exact displacements; wider overlapping stores are unswept (`TRIG-MAPNAME-106`). The restore-arm Unknown stands.

### TRIG-HEROFAIL-078

`R0507` tests the result (`L12549`, a compare of the result with zero), formats `L12550` for any value of 10001 or more (`L12551`, `Can't resolve unit %d.`, below it), passes the text to `R0422` (`L12552`, callee not read) and returns 0. `TRIG-BIND-010` states what 0 does next: the node is not built, takes no slot, and a trigger naming it resolves to slot 0. A one-Human roster produced `cant resolve hero 10002` and a loaded mission (`SAV-ORIGMISSION-400`); in emulation a roster of the primary alone returns 0 for 10002 (`npc22`).

Unguarded inputs, read not executed: `R0908` indexes the table without a bounds or null test. The table holds 256 entries, so `k > 234` reads past it, and a section with empty `Flags` leaves a null entry (`L12553`), after which `R1286` reads `[0 + 8]` for the first named actor that reaches the token tests. `npc27`..`npc30` have templates and no shipped map names an ordinal above 10006. With an empty player list `R2075` returns 0 and the load `[ECX+0x34]` at `L12554` faults.

A scan that finds the actor under one condition and not another, such as a primary of the other sex, is the same 0 result, so a script check that names a role absent from the roster is built or unbuilt by the roster alone.

**Confidence.** **High** for the 0 result, the world-flag and null-primary gates and the log format string (instructions read whole, emulated). **Medium** for the unbuilt-node and continued-load consequence (cited from `TRIG-BIND-010` and one owner-observed load; the log function is unread). **Medium** for the unguarded inputs (instruction reading only).

**Unknown.** What the log function does besides writing the text. The slot-0 value in any specific map.

**Amended.** ALM-OUTCOME-323 reads R0422: session+0x0c nonzero selects R1347 and the message0x471 sender; zero selects unread R0443. Visible text delivery and other logger behavior remain Unknown, so the composed consequence stays Medium.

## Hero ordinals over map-placed actors

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-MAPORD-105 | At map load the type-6 spawner puts every placed actor of every owner into the registry and its owner's flat list, in record order, just before the binder; the party placement walk is not called from the session start. | High / Medium | ● active (amended) | [EXP-0514](../experiments/EXP-0514-map-actor-ordinals/) |
| TRIG-MAPNAME-106 | A map-placed actor is named for the ordinal scan only on the npc arm, from a line of `text/npcnames.txt`; no shipped Humans row is named by its constructor, and the Units arm writes no name. | High / Medium | ● active | [EXP-0514](../experiments/EXP-0514-map-actor-ordinals/) |
| TRIG-MAPORD-107 | Of the npc placements `100.alm` 245, `30.alm` 56, `81.alm` 52 and `151.alm` 205 and 589, EN and RU, only unit 245 resolves an ordinal at map load, 10004 for every primary, if each placement and the registry hold as read. | High / Medium | ● active (amended) | [EXP-0514](../experiments/EXP-0514-map-actor-ordinals/) |
| TRIG-MAPORD-108 | A companion in player 1's flat list that satisfies an ordinal is taken before any map-placed actor that also satisfies it: the flat list is scanned before the registry, and the companion precedes player 1's map actors in it. | High / Medium | ● active | [EXP-0514](../experiments/EXP-0514-map-actor-ordinals/) |

### TRIG-MAPORD-105

- `R0128` calls the spawner `R0151` at `L00958` and the binder `R0067` at `L00959`; only argument pushes lie between.
- The spawner walks records 1..count. A record is dropped when its owner does not resolve (`L01836`, log `Can't resolve player %d for unit %d.`), when `[[L00285]+0x11c]` and `Player+0x28` are both nonzero (`L13864`..`L13865`), when the built actor's `+0x0e` is 0 (`L12640`, deleted) or when the cell placement `R1145` fails (`L13866`, deleted). Every other actor gets `actor+8` = the record's unit id (`L06792`), is appended to the registry `[L00240]` (`L01792`), gets its owner at `+0x14` (`L06024`) and is appended to the owner's `[Player+0x20]` (`L06603`). Health is not tested: an authored health of 0 is stored at `+0x94` and the actor is inserted.
- The placement walk `R0065` has three direct callers: `L06675` in `R0131`, the join that refuses a player without a primary (`You can't enter mission without Hero`), `L06590` (revive, `PARTY-INSTALL-012`) and `L13863` (not classified). `R0131` has one caller, `L06672` in the command executor `R0061`. The session start `R0512` calls `R0128` once (`L07873`) and then seven routines, none of them the walk.
- At binding no sub-tick has run, so neither instant 16 nor the dead sweep has removed a placed actor.

**Confidence.** **High** for the spawner's gates, inserts and record order, the spawner-then-binder sequence and the absence of a walk call in the session start (routines read whole at instruction level, windows `w01`, `w07`). **Medium** that the party is placed after the binder: two readings stand. (a) The walk runs when the join command executes, after the session start returns, so the party is not in the registry at binding. (b) The join command, or the unclassified caller `L13863`, runs before `R0512` loads the map, so the party is inserted first (`MOVE-TICK-014`). The direct-caller census misses computed calls, and the containing routines are located by `55 8b ec` prologue scans. Either way the scan reaches the party through player 1's flat list before the registry, so `TRIG-MAPORD-107` and `TRIG-MAPORD-108` do not depend on it.

**Unknown.** When the join command executes relative to `R0512` and what `L13863` is: searched were the direct callers of the walk and of `R0131`; reading the routine that holds `L13863` and the command queue's producer of the join command settles it. The value of `[[L00285]+0x11c]` in a campaign session: its writers were not enumerated; were it nonzero, the records of every player above slot 1 would be dropped on campaign maps (`ALM-PLAYER-069`); a `disp:0x11c` sweep of the server object's writers, or a campaign save holding type-6 actors of players above slot 1, settles it. Whether the registry still holds actors of the previous mission at the new map load: the registry's removals at the mission end were not read; reading the mission-end teardown of `[L00240]` settles it.

**Amended.** EXP-0515 closes the three Unknowns at these grades. Party order: the members the join walk places (the primary and carried members) enter the registry after the binder, reading (a), High through the stepper (`MOVE-114`); `L13863` is the watchdog arm behind `server+0x148`. The whole party's order stays **Medium**: the command drain `R0191` has a second caller, `R0192`, whose callers are not enumerated, and an AddHero command executed through it between missions, or through the thread loop, would insert a companion before the type-6 records. Gate word: two writers, the constructor's 0 and the restore, High; 0 in every campaign session is **Medium** on 71 of 71 saves (`TRIG-DROPGATE-109`). Registry leftovers: the mission-end cull empties the registry, High; no previous-map actor at the binder is **Medium**, open to an out-of-tick insert (`MOVE-113`). The **Medium** of the **Confidence.** paragraph stands for the whole party's order.

**Amended.** EXP-0684 (`HERO-255`) adds the exact guards of the third walk caller `L13863` in the watchdog `R1290` and counts 16 stores with displacement `0x11c`, one of them the singleton constructor's 0 (Medium); the Unknowns on `L13863` and on the writers by displacement are narrowed there.

**Amended.** `MOVE-472` closes the open case of a companion added between missions (Medium): AddHero makes no registry insert while the run flag `server+0x2c` is 0, so the whole party follows the
type-6 records.

### TRIG-MAPNAME-106

- The spawner writes `actor+0x80` at one site, `L04513`, on the npc arm (`rec+0x48 & 1` in the Humans band). The value is `R0918`'s output: the text `main\text\npcnames.txt` (`L13867`) with leading lines removed, cut at the next CR. For a fixed `DataBinID` it is line n of npc section n (`L13868`..`L13869`); for `DataBinID` 26 it is line `selector + 21` (`L13870`..`L13871`).
- The Humans constructor `R0656` writes `+0x80` only when the Humans row name begins `Hero` (`L09561`..`L13872`): `Unknown`, then a default-name element (`L13873`..`L13874`, `SESS-DEFNAME-032`). The same test forces the constructor mode to 1 (`L13875`).
- 0 of the 215 Humans rows begin `Hero` (EN and RU), so no definition-id or type-key placement is named. The Units arm writes no name in the spawner (`UNIT-INSTNAME-040`; `HERO-NAME-079`'s four writers).
- Between the constructor and the binder, `vt+0x50` `R0280`, `vt+0x54` `R0978`, `R0899`, `R1145` and the spawner's post-constructor block store nothing to `+0x0c`, `+0x0e`, `+0x4b`, `+0x4c` or `+0x80` at those exact displacements.
- The scan's other inputs on the npc arm: the constructor mode is the npc record's exact `Hero` token; a positive `ManaMax` sets class bit `+0x4c & 4`; the face is the Humans face column, replaced by a positive `.N` suffix of the row name; mode 1 writes `+0x0e = gender + 0x21/0x23`, mode 0 keeps the table typeID.

**Confidence.** **High** for the spawner and constructor name writes and the mode, face, class and type rules (routines read whole, `w01`..`w04`). **High** for the corpus count (every Humans row of both roots). **Medium** that Units actors are unnamed (the Units constructor `R0501` is not read; `HERO-NAME-079`'s writer census is Medium) and for the absence of other writers: the field-store search matches exact displacements only; overlapping wider stores (for example a dword at `+0x48` or `+0x7e`), `LEA reg, [reg+0x80]` and stores through an advanced pointer are unswept.

**Unknown.** The base `+0x4b` value when the face column is -1 and the row name has no face suffix; reading the base actor constructor's `+0x4b` store settles it. A Units-arm name writer; reading `R0501` settles it.

### TRIG-MAPORD-107

- Binding inputs (`tools/mapordinals`, EN and RU equal except name lengths): `30.alm` unit 56 (owner 2, `npc53`), `81.alm` unit 52 (owner 3, `npc69`), `151.alm` unit 205 (owner 2, `npc68`) are mode 0, typeID 1, no class bit, faces 28, 19 and 18. `151.alm` unit 589 (owner 1, `npc29`) is mode 0, typeID `0x18`, class bit set, face 5. `100.alm` unit 245 (owner 7, `npc24`, authored health 0) is mode 1, Humans row 36, 37, 34 or 35 for a male fighter, female fighter, male mage or female mage primary: typeID `0x23`, `0x24`, `0x21`, `0x22`, class bit set for the first two, faces 3, 1, 5, 1. All seven npc placements of the four maps have a non-empty name.
- The original `R0508` ran (unicorn, `EXP-0427` harness) on these actors in record order, with the primary in player 1's flat list and an unnamed control actor in both lists. With the primary alone and any primary face 0..63 (5,120 calls), 10004 returns unit 245 for all four primaries, and no map-placed actor is returned for any other ordinal 10002..10006. The primary itself takes 10005 when it is a male fighter with face 1 and 10006 when it is a male mage with face 4; every other ordinal returns 0. The control is never returned.
- Nodes naming 10002..10006 (identical on both roots): `30.alm` action 14; `81.alm` actions 21..23, 26..28 and checks 22..24, 28..30, 35..37, 39..41; `100.alm` actions 37..40; `151.alm` actions 42..46 and checks 6..11. With the primary alone, `100.alm` action 39 (opcode 13, item 11 from 10004) is built and bound to unit 245. A male fighter primary with face 1 also builds the 10005 nodes (`81.alm` actions 23, 28, checks 23, 29, 37, 41; `100.alm` action 40) bound to itself; a male mage primary with face 4 also builds the 10006 nodes of `151.alm`. The other nodes are unbuilt (`TRIG-HEROFAIL-078`).

**Confidence.** **High** that the original resolver returns these results on lists with these inputs (original instructions; the primary-face sweep covers the six bits the face accessor keeps). **Medium** for the headline as a statement about the running game, because four inputs are not read at binding: (a) a nonzero `[[L00285]+0x11c]` in a campaign session would drop unit 245 (owner 7, `Player+0x28 = 1`) and every other placement above slot 1 (`TRIG-MAPORD-105`); (b) a failed cell placement `R1145` at a placement's cell would delete it; (c) a named actor left in the registry from a previous mission would be scanned before unit 245 and could take 10004 or another ordinal; (d) the faces and class bits are derived by `TRIG-MAPNAME-106`'s rules, not read from a built actor, and unit 589's derived face 5 is all that keeps it from 10004 for a male fighter primary. **High** for the data inputs: npc sections, flags tokens, Humans rows.

**Unknown.** Settling (a) and (c) is as in `TRIG-MAPORD-105`; (b) is settled by evaluating `R1145` on the four maps' occupancy at load, or by a save written at mission start; (d) by reading the built actors' `+0x4b`, `+0x4c` and `+0x0e` in such a save. What becomes of unit 245 (health 0) at the first sub-tick: the binding precedes it; reading the sub-tick's health-0 handling settles it.

**Amended.** EXP-0515 narrows inputs (a), (b) and (c) and the health-0 Unknown, at these grades. (a) The gate word has two writers and is 0 in 71 of 71 saves; it dropped no placement in the observed mission-30 session (High), and is 0 in every campaign session at **Medium** (`TRIG-DROPGATE-109`). (b) The seven placements' cells are free, so each seat succeeds (High, `TRIG-MAPORD-110`). (c) The registry holds no actor of the previous map at the binder unless an out-of-tick command inserted one (**Medium**, `MOVE-113`). Unit 245 survives its health 0 (High) and stays placed and bound until its node runs at **Medium**: script actions, blows, spells and the writers of a node's bound actor are not enumerated (`TRIG-MAPORD-110`). Input (d) stands. The headline's **Medium** for the running game stands.

### TRIG-MAPORD-108

- `R0508` scans the head player's `[+0x20]+4` before `[L00240]+4` (`TRIG-HEROORD-075`). A map actor owned by player 1, such as `151.alm` unit 589, sits in the same flat list, but the spawner appends it with AddTail (`L06603`) after the party already in the list, so a companion precedes it.
- In emulation, a companion satisfying ordinal k in player 1's flat list is returned for ordinal k in all 80 companion cases per root (four maps, four default-face primaries, five ordinals), including 10004 on `100.alm`, where unit 245 also satisfies it.

**Confidence.** **High** for the precedence given the lists (original instructions). **Medium** that a carried companion is in player 1's flat list when the binder runs: it rests on the campaign memory carry (`PARTY-PERSIST-014`, `PARTY-PERSIST-028`), not on a read of the list at the binder, and on the list head being the human player (`TRIG-HEROORD-075`).

**Unknown.** Whether a companion that arrives only through the `0xbe` carry command, after the binder, is ever the companion at binding: searched were the carry arm's writes (`PARTY-INSTALL-012`), not when the command executes; reading the command's producer settles it.

## Drop gate and placement at a campaign binder

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-DROPGATE-109 | The server word `+0x11c` the type-6 spawner tests has two writers in `.text`, the constructor's 0 and the SAV restore; it is 0 in 71 of 71 original saves, and the gate dropped no placement in the observed mission-30 session. | High / Medium | ● active | [EXP-0515](../experiments/EXP-0515-map-load-registry/) |
| TRIG-MAPORD-110 | `100.alm` unit 245 (health 0) is seated at its cell (129,14) at map load, EN and RU, and stays in the registry and owner 7's flat list through every tick, so a node bound to it stays bound. | High / Medium | ● active | [EXP-0515](../experiments/EXP-0515-map-load-registry/) |

### TRIG-DROPGATE-109

- The spawner drops a record when `[[L00285]+0x11c]` and `Player+0x28` are both nonzero (`TRIG-MAPORD-105`).
- Writers of the dword: a store search over displacements `0x119`..`0x11f` of the whole `.text` (linear sweep and a raw re-decode at every dword in range, 16 and 17 hits; the extra raw hit is an instruction interior) finds one store to the server object, the constant 0 at `L08242` in the constructor `R0967`. `R1304` allocates the 0x174-byte object, constructs it at `L07364` and stores it to `[L00285]` at `L07321`. The other 15 stores lie outside the server's routines, on bases no window loads from `[L00285]`.
- References to the constant `0x11c` (50 linear, 73 raw; the 23 raw-only are instruction interiors) add one more server writer: the SAV restore arm passes `server+0x11c` to its field reader (`L13895`); the store arm reads it (`L13896`). The other immediate and LEA hits belong to UI, layout and campaign-record routines.
- The server object is not rebuilt between missions (`PARTY-PERSIST-014`, `PARTY-PERSIST-028`), and the new-mission path (`R0099` to `R0512`) writes nothing to the dword. In a session begun at campaign start it holds the constructor's 0; in a session begun from a SAV load it holds the restored value. While it is 0 the gate drops no record, and none of the seven npc placements of `30.alm`, `81.alm`, `100.alm` and `151.alm`.
- Save corpus (`tools/savflag`, 71 original saves in 13 directories, missions 0 to 141): the dword is 0 in all 71. The mission-30 save written at subtick 1 holds 13 actors of slot 2, whose `Player+0x28` is 1; `30.alm` gives ordinal 2 (type-5 `+0x04` = 1) exactly 13 type-6 records, so the gate kept that population.
- Induction: a saved value was stored from a live server whose swept writers are the constructor's 0 and the restore, so a chain of sessions that begins at campaign start carries 0 through every save.

**Confidence.** **High** for the swept writer population (the constructor's 0 and the restore copy) and for the observed mission-30 session. **Medium** that the word is 0 in every campaign session, including one begun at campaign start: it rests on the 71-save corpus and the induction, and both are bounded by what the sweeps cannot see, a write through an interior pointer into the world-head run `+0x11c..+0x148` or a bulk copy of it, and by the 15 non-server stores classified from six-instruction windows.

**Unknown.** Whether any original save holds a nonzero `+0x11c`, and what would set it.

### TRIG-MAPORD-110

- `100.alm` (EN and RU identical): unit 245 is type-6 record idx 112, owner 7, cell (129,14), tile `0x0131`, block byte 0. No type-4 structure footprint covers the cell and no earlier record stands on it; the nearest earlier record is idx 94, unit 168 (Humans, side 1) at (128,13).
- The spawner seats with `R1145(x, y, 0)` (`L11042`): one exact-cell test by `R1287` against `block & 0x41` and occupancy (`MISSION-SEAT-012`, `TERR-PLACE-208`). At (129,14) both are clear, so the seat succeeds and the actor is not deleted. The other six npc placements (`30.alm` 56, `81.alm` 52, `100.alm` 134 and 168, `151.alm` 205 and 589) are likewise on block-0 cells with no structure and no earlier record.
- The spawner stores health 0 at `+0x94` and inserts the actor (`TRIG-MAPORD-105`). Unit 245 is a ground Human, movementType 1 (`MOVE-DOM-028`), so the sub-tick's `0xfc18` store for movementType above 1 (`L04427`..`L04398`) does not apply. Health 0 is then a fixed point of both health arms of the actor tick (`HERO-ZERO-070`): `L04052 JLE` admits health <= 0 and `L04053 JGE` leaves at health >= 0; the sub-tick arm leaves at `L04103 JG` for health > -10. Neither reaches the teardown state `+0x54` = 0x10, the dead list or the unlink, so the actor stays in the registry and owner 7's flat list.
- The node `TRIG-MAPORD-107` binds to it keeps a live actor. That it keeps that actor rests on the actor's survival: the writers of a node's bound-actor field were not enumerated.

**Confidence.** **High** for the cell, block, structure and occupant values (both roots decoded) and for the health arms (`HERO-ZERO-070`; this experiment's read of `w11` agrees). **Medium** that unit 245 stays placed and bound until its node runs: a blow, a spell or a script action can change its health or position, the trigger actions of `100.alm` naming it were not enumerated, and neither were the writers of a node's bound actor.

**Unknown.** Whether a `100.alm` script action moves, kills or removes unit 245 before its node runs; whether anything rewrites a built node's bound actor.

## Original mission survey: dragon, bridge brigands and the interrogation

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-DRAGON-079 | In 90.alm trigger T13 fires once when hero ordinal 2 is within 6 of the dragon and holds item 10; no condition reads siege, defenders or victory; the item is kept. Ordinal 10002 is 0 when player capacity exceeds 1 (`TRIG-HEROORD-075`). | High / Medium | ● active | [EXP-0478](../experiments/EXP-0478-mission-scripts/) |
| TRIG-BRIGAND-080 | In 120.alm the bridge talk (message 3) fires once when a Self unit comes within 3 of (59,38); the brigands are hostile from load and no script orders them to attack. | High / Medium | ● active | [EXP-0478](../experiments/EXP-0478-mission-scripts/) |
| TRIG-VIP-081 | In 110.alm attacking the Talker (unit 57) has no trigger; his death is a loss through an authored check-18 node that no trigger references, and talking to him ends the mission. | High / Medium | ● active | [EXP-0478](../experiments/EXP-0478-mission-scripts/) |

### TRIG-DRAGON-079

Population: `90.alm` triggers, EN and RU. T13 "D - reniesta heals dragon", once per session, conditions:

- distance between unit 187 (the dragon, owner 9) and unit 10002 is at most 6. Ordinal 10002 resolves against the live roster (`TRIG-HEROBIND-077`) to a mage of the other sex than the primary hero, so Reniesta when the primary is male;
- the item check on that unit for item 10 equals 1. The word is 0xE22, class 14 row 34, the sack on the ground at (22,109).

Actions: `Unit Spell Duration(187, spell 20, duration 1)`, message 6, and a Swarm 2 order to (101,22) for group 44 (18 dragon-owner units). The only variable a check reads in 90 is slot 93, the per-tick counter (`SAV-650`). T10 casts spell 20 at power 99 on the dragon at start; T18 sets spell 20 duration 60000 once the tick counter exceeds 10. T04 and T19 (all three enemy groups dead, which is the win) remove item 10 from ordinals 1, 2, 3 and 5. T13 does not consume the item. When the conditions fail, nothing fires: the item stays where it is and T13 stays armed. T05 tests an absent sack at (22,113); no type-8 record exists there (`ALM-SACK-065`, EXP-0128 noted the same).

**Confidence.** **High** for the condition set and actions (decoded). Ordinal 10002 resolves to 0 on any map whose player capacity exceeds 1 (`TRIG-HEROORD-075`), and the unit it names depends on the party, so the identity of the item holder is **Medium** for a roster not examined; neither changes the decoded condition set.

### TRIG-BRIGAND-080

Population: `120.alm` triggers and matrix. T05 "1stBridge": distance of the nearest Self unit to (59,38) is below 3, then message 3, the exchange between NPC 66 and Brian (npc25). Players Brigands and Self hold relation 1 both ways at load; no diplomacy instant is authored in 120. The bridge brigand group 3 (leader unit 87 at (64,38), archers from x = 67) sits 5 to 9 cells from the trigger cell. No script command orders the Brigands; the scripted attacks (T00, T03) are Beasts. Brigands also hold 0 toward Orcs and Beasts, and Village holds 1 toward Orcs. A brigand can therefore act on standing hostility before the exchange once a Self unit is inside its acquisition range, which the static data does not bound.

**Confidence.** **High** for the trigger, the matrix and the absent order. **Medium** for the possibility of an earlier attack (acquisition range from `AI-ACQUIRE-002` was not run against this map). The order of events in a real run is **Unknown**.

### TRIG-VIP-081

Population: `110.alm`. The Talker is unit 57 (`F_BrigandLeader3`, (69,39), player 5 "Talker", Self relation 0/0). T00 sends the goblin (group 7, unit 25) to (69,38) when Self is within 6 of (19,55). T01: Self within 6 of (69,39) and unit 57 alive, then message 2 (the interrogation naming Fliver) and Mission Complete. Node #29, check 18 on unit 57, is authored and referenced by no trigger. By `MISSION-VIP-004` authorship arms it, and its death is the loss. T00 sends the goblin (unit 25) to (69,38), beside the Talker at (69,39), and event 1 of the mission has the heroes say the goblin ran for help; this is the reason for matching the bridge NPC the owner calls the rat to unit 57. The relation matrix of 110 holds 0 from the Talker toward every player and 0 from every player toward him, so no standing hostility targets him. T01 completes the mission when any Self unit is within 6 of (69,39) while he is alive, so a melee kill cannot precede completion; a loss by his death needs a ranged attacker or a relation flip, and when the loss counter (`+0xb3b4`) and the win counter (`+0xb3ac`) both stand the loss counter is read first (`MISSION-DEFEAT-045`). No trigger reads damage or an attack on unit 57; attacking the goblin or the Talker without killing him changes nothing in the script.

**Confidence.** **High** that no trigger reads an attack. **Medium** that the death loss comes from node #29 (the arming rule is Medium in `MISSION-VIP-004`; the loss was not run). The bridge NPC the owner calls the rat was matched to unit 57 by the lead on Fliver, an inference.

## Mission tips

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-TIPS-087 | A mission tip shows when a dialogue closes on its last page after its shown part set `tips=N`: it posts `0x45b`, and while `TipsMode` is set the campaign arm shows `m<mission>\tips<NN>.txt` in popup `0x10`, replacing an older one. | High | ✔ promoted (branch candidate) | [EXP-0506](../experiments/EXP-0506-tips-state-machine/) |
| TRIG-TIPS-088 | The shipped `tips=` tags are 12 blocks per locale, all in m10 and m20 event nodes; fire-once triggers post them, so each tip shows at most once per mission run, and LOAD restores the latch. | High / Medium | ✔ promoted (branch candidate) | [EXP-0506](../experiments/EXP-0506-tips-state-machine/), [EXP-0096](../experiments/EXP-0096-campaign-mission/), [EXP-0192](../experiments/EXP-0192-mission20-party-boundary/) |

### TRIG-TIPS-087

The dialogue part parser stores the `%d` value after `tips=` (`L13561`, pushed at `L03628`) in panel `+0x80`. Tags are lowercased first (`DLG-MARKUP-007`), so `Tips=3` counts. When the pager reports no further page, the handler `R0715` posts `0x45b` with wParam `+0x80` and lParam 0 at `L13562`, and then sends `0x445` (`DIALOGUE-050`). The raw byte scan finds `68 5b040000` only at `L13562`. The only other `5b040000` sequence, at `L13563`, is inside a `jmp` displacement.

The campaign window procedure `R0701` handles `0x45b` at `L03630`:

1. With `[L03631]` = 0 it does nothing.
2. Otherwise it formats `main\text\battle\m%d\tips%02d.txt` (`L13519`, its only reference) from `[campaign+0x660]` and wParam, and reads it (`L13525`).
3. It finds child `0x10` of `[campaign+0xd0]`. When one is present it removes and deletes it.
4. It constructs the popup with id `0x10` at (10,20)-(370,188), 360x168, and attaches it to `[campaign+0xd0]` (`MENU-137`).

The arm keeps no latch. Close deletes the popup through the `0x45a` arm `L12180` (`MENU-137`). This identifies the child `0x10` that TOWN-480 left open.

**Confidence.** High: the post site, the arm and the format string are read at instruction level and the raw scans bound the alternatives. A `0x45b` built by arithmetic or posted by another process is outside the scan.

### TRIG-TIPS-088

The tag census over every `text/` node of both roots:

| mission | node | block | NPC / Part | tip |
|---|---|---|---|---|
| m10 | `event01` | 3 | 51 / 3 | 5 |
| m10 | `event02` | 2 EN, 3 RU | 51 / 2 | 7 |
| m10 | `event04` | 1 | 21 / 1 | 1 |
| m10 | `event14` | 1 | 21 / 1 | 4 |
| m10 | `event15` | male and female | 21 / 1 | 2 |
| m10 | `event16` | 1 (`Tips=3`) | 21 / 1 | 3 |
| m10 | `event18` | male and female | 21 / 1 | 6 |
| m20 | `event01` | 2 | 52 / 2 | 1 |
| m20 | `event07` | male and female | 21 / 1 | 2 |

`instant 2` opens `event<NN>.txt` for message N (`MISSION-TEXT-005`). The m10 script posts these messages from fire-once triggers:

| trigger | condition | message | tip |
|---|---|---|---|
| T00 "Just Start" | mission start | 15 | 2 |
| T12 "Sack found" | hero at distance 0 from (20,65) | 16 | 3 |
| T06 "Kill: rogues" | group 1 count 0 | 4 | 1 |
| T02 "Woman found" | hero within 3 of (36,51) and group 1 count 0 | 1 | 5 |
| T03 "Thanx, woman" | npc51 within 3 of (56,21) | 2 | 7 |
| T08 "Kill: bees" | group 7 count 0 | 14 | 4 |
| T09 "Kill: ghosts" | group 3 count 0 | 18 | 6 |

In m20, T08 "Start" posts message 1 (tip 1) and T01 "Squiells", group 1 count 0, posts message 7 (tip 2).

The fire-once latch is `session+0xbec4+index` (`TRIG-FIRE-007`). It is saved in SAV and restored before the triggers are rebuilt (`TRIG-SAVE-008`). A tip whose trigger fired before SAVE therefore does not fire again after LOAD. Each tip is raised only when its block is the part the dialogue shows.

**Confidence.** High for the census, the trigger table and the latch. Medium for "once per mission run": a dialogue could also reach the panel by another route than `instant 2`, and no such route for these event nodes was searched.

## Mission 100: the servant script and the win pass

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-M100-095 | In 100.alm no trigger slot names action 2, 16 or 35, on EN or RU, and no binder parameter arm resolves an action; action 2 still runs as subscript 0, and the servant's escort is started by T1 and T2 only. | High / Medium | ● active | [EXP-0511](../experiments/EXP-0511-m100-servant-amulet/) |
| TRIG-M100-096 | A trigger slot naming an unbuilt node runs instant subscript 0, the first built action below opcode 0x10002; in 100.alm that is action 2, so each unresolved role of T16 sends the servant group to (13,14) at the win. | High / Medium / Unknown | ● active (amended) | [EXP-0511](../experiments/EXP-0511-m100-servant-amulet/) |
| TRIG-M100-097 | The pattern pass walks every pattern to the list end and never reads the win or loss counter, so 100.alm's T3 and T16 run in one pass and instant 36 runs in the win pass, after instant 9 in slot order. | High / Medium | ● active (amended) | [EXP-0511](../experiments/EXP-0511-m100-servant-amulet/) |

### TRIG-M100-095

Population: `100.alm` type 7 in the EN and RU `scenario.res`, decoded whole (`tools/scriptrefs`). EN holds 36 actions, 42 conditions and 19 triggers; RU holds 36, 40 and 17. RU lacks C44 (`VIP` check on unit 245), C45 (diplomacy of player 5 toward player 1), T17 (a second drop-location trigger) and T18 (C45 != C1, repeating, then action 10, Mission Fail). Every node and trigger cited below is byte-identical on both roots.

The servant is unit 135: type-6 record 68 at (23,26), owner slot 5 "Friends", group 21, flags 0, the only member of group 21.

- T1 "start" (once): action 32, group command 15 (Follow) for group 21 on unit 10001, range 3.
- T2 (once): C39 (distance from 135 to 10001) < C16 (5), then action 7 (message 1) and action 33, Follow with range 6.
- T11 (once): C28, unit 135 in the circle at (28,14) radius 4, then message 2.
- Actions 2 (group command 4 to (13,14)), 16 (opcode 22, group 21 to player 1) and 35 (group command 4 to (77,135)) appear in no trigger action slot. Actions 3, 4, 5, 22, 27 and 29 are also unbound.
- C8 "Is unit 135 dead?" tests unit 134; no condition tests the death of unit 135.

The raw scan finds every dword in the type-7 payload equal to 2, 16 or 35 and classifies it by structure and field. The hits are node ids, type words, values of unrelated parameters and name bytes; no hit lands in a trigger action slot.

The binder `R0067` dispatches each parameter on its type word through the table at `L12450`, index type minus 2, bounded at 7 (`L12449`, `L13784`; `param-table.tsv`). Type 2 (group) calls `R0421` on the group map, types 3 and 4 look up the player and unit, type 8 adds `0xe18` (`L12454`), type 9 looks up the structure, and types 5..7 and every other value take the default arm `L12451`, which keeps the raw value. The action-id map `[ebp-0xcc]` is addressed at four sites only, `L13785`, `L13786` (the insert after the parameter loop), `L13787` and `L13788` (the pattern build), and none is in a parameter arm (`action-map-refs.tsv`). A parameter therefore cannot resolve to an action.

Action 2 is also reached without a trigger slot naming it: it holds instant subscript 0, which every slot naming an unbuilt node runs (`TRIG-M100-096`). Subscript 0 is the first built action below `0x10002`, so it is one of actions 2, 3, 4, 5 or 7, never 16 or 35.

**Confidence.** **High** that no trigger slot of 100.alm names actions 2, 16 or 35 (whole payload, both roots) and that no parameter arm of the binder resolves an action (binder read whole, `param-table.tsv`, `action-map-refs.tsv`). **Medium** that nothing else runs actions 16 and 35: instant executor `R0262` has two further direct callers, `L06060` and `L06061`, which run the subscript stored at a record's `+0x8c`. Its producer `R2174` was not read.

**Unknown.** What fills a record's `+0x8c` and which records the two further callers walk.

### TRIG-M100-096

The binder `R0067` sizes the instant array to the count of action opcodes below `0x10002` (`L13789`, `L13790`). It starts the subscript at 0 (`L13791`) and skips a node with opcode `0x10002` or more (`L13792`). It maps a node id to the current subscript and increments the subscript only for a built node (`L13793`, `L13794`, `L13795`). An unbuilt node is logged (`L13796`) and takes no subscript. Each non-zero pattern action slot is looked up through `CMap::operator[]` `R2053` (`L13797`), and the value read becomes the slot's subscript (`L13798`). On a miss, `operator[]` creates an association (`R2175`) whose value `R2176` fills with zero (`rep stosd` at `L13799`). The slot then holds subscript 0.

In 100.alm the action list opens with action 1 (opcode `0x10002`, drop location), which takes no subscript, then action 2. Action 2 names group 21. When the type-2 lookup finds group 21 at binding, action 2 is built and holds subscript 0; otherwise subscript 0 passes to the next built action, action 3 (group 11). T16 "mission complit 2" has the same conditions as T3 and runs actions 37, 38, 39 and 40: opcode 13 on ordinals 10002, 10003, 10004 and 10005. An ordinal with no qualifying actor leaves its node unbuilt (`TRIG-HEROFAIL-078`). Each such slot runs action 2, a Move group command for group 21 to (13,14). Action 2 is named "D - servant flees to deploy area".

**Confidence.** **High** for the binder rule and the zero value of a missed lookup (instructions read in the routines above). **Medium** that action 2 is built and holds subscript 0: the type-2 arm calls `R0421` on the group map (`L01837`, `L01838`) and marks the node unbuilt on a null result; that map is filled at `L01811` from each player's group list `player+0x24` at binding; `R0421` was not read, and group 21 is attested by the authored type-6 record, not by the bind-time list. `TRIG-BIND-010`'s static count of 0 unresolved group references supports it. **Medium** that subscript order equals file order for 100.alm: the load and the walk are read (`TRIG-BINDORDER-101`), but a change to the list between load and binding is not excluded. **Unknown** which of 10002..10005 resolve in a given run: the result depends on the roster and on the named actors in the registry scan (`TRIG-HEROORD-075`).

**Unknown.** Any visible movement before the mission ends. The win pass precedes the mission-end arm, which destroys the servant (`PARTY-M100-033`).

**Amended.** The Medium that subscript order equals file order is narrowed: the case-7 loader appends each node at the tail and the binder walks from the head (`TRIG-BINDORDER-101`). It stays Medium because a writer between load and binding that the direct-call scan cannot see is not excluded.

### TRIG-M100-097

The pattern pass `R0428` (196 instructions, read whole) loads the pattern list at `session+0xc2b4` (`L13800`) and loops to its end (`L13801`). A latched once-pattern is skipped (`L13802`, `TRIG-FIRE-007`). Each condition triple compares two check results from `session+0xbd34` through the six-way table at `L02136`. A pattern whose triples all hold sets its latch (`L12324`) and runs its instants in slot order (`L01870`, `R0262`). No instruction of the body reads `+0xb3ac` or `+0xb3b4`, the win and loss counters (`MISSION-DEFEAT-045`). A win instant therefore does not stop the pass.

In 100.alm, T3 (index 3) runs actions 30 (message 8), 28 (unit 245 to player 1), 9 (Mission Complete) and 36 (opcode 13, item 11 from 10001). T16 (index 16) has the same two condition pairs and runs in the same pass.

**Confidence.** **High** for the pass structure, the absence of a counter read and instant 36 running in the win pass (one body read whole, `stores.tsv` and `outcome-reads.tsv`). **High** that instant 36 runs after instant 9: the pass walks a pattern's instant list head to tail (`L13803`..`L13804`), the list is built in slot order by `R2177` (`L13805`), an AddTail, and the copy `R2178` keeps order (`TRIG-BINDORDER-101`). **Medium** that the pattern list order is the file order of the triggers: the patterns are built in trigger-array order and appended at the tail, but no scan covers a change to the trigger array `map+0x78` between load and binding.

**Amended.** The instant-order clause is raised to High: `R2177` appends at the tail and the copy `R2178` keeps order (`TRIG-BINDORDER-101`), so instant 36 runs after instant 9. The pattern-order clause stays Medium: the trigger array `map+0x78` is not covered by a scan between load and binding.

## Binder list order and the unbuilt-node fallback

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-BINDORDER-101 | The binder numbers actions and conditions in the ALM file's order; an unbuilt action's id reads instant subscript 0, an unbuilt condition's id is stored as register 0, and a condition above opcode 0x10002 aliases the next register. | High / Medium | ● active | [EXP-0513](../experiments/EXP-0513-binder-list-order/) |
| TRIG-SUBZERO-102 | On eight campaign maps, EN and RU alike, subscript 0 and register 0 do not change between rosters; with the primary alone 31 action slots and 33 pair ids name an unbuilt node, with five heroes 5 and 10, all in 151.alm. | High / Medium | ● active | [EXP-0513](../experiments/EXP-0513-binder-list-order/) |
| TRIG-UNBUILTRUN-103 | With the primary alone, unbuilt slots re-run a message, take unit 70 off the map, reset a diplomacy pair or order a group; unbuilt pairs keep 60, 81, 90 and 120 triggers shut and open 151.alm's T5..T9 at once. | High / Medium | ● active (amended) | [EXP-0513](../experiments/EXP-0513-binder-list-order/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| TRIG-M130WIN-104 | In 130.alm subscript 0 is the win instant; with the primary alone T2 sets variable 50 to 2 in the first pass. T9 wins in the second pass, which waits until the player closes the text panel; then victory needs no input. | High / Medium | ● active (amended) | [EXP-0513](../experiments/EXP-0513-binder-list-order/), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |

### TRIG-BINDORDER-101

Load. `R0478` case 7 reads a count, then for each node allocates `0x31c` bytes, reads the seven fields of `TRIG-REC-011` and passes the node to `R2186` on `map+0x40` (actions, `L13845`, `L13846`) and on `map+0x5c` (conditions, `L13847`, `L13848`). `R2186` is the list's AddTail: it calls the node allocator `R2187` with the old tail as previous and 0 as next (`L13849`..`L13850`), links the old tail's next to the node (`L13851`) or sets the head when empty (`L13852`), and stores the node as tail (`L13853`). Nothing in the loop compares ids, so a repeated id is kept. Triggers are read into an array at `map+0x78` by index (`L02404`, `L13854`).

Bind. Both passes of `R0067` start at the head (`R2188` returns `list+4`) and step with `R2189`, which follows `node+0`. The action pass starts the subscript at 0 (`L13791`), skips an opcode of `0x10002` or more, maps a built node's id to the subscript and increments it (`L13794`, `L13795`). Only built ids enter the action map. The condition pass also starts at 0 (`L08637`) but stores `map[id] = current register` before the build (`L13855`, `L13841`). Opcode `0x10002` presets the register (`L07782`) and increments it. A built condition is appended to the session check list (`L13856`) and increments it. An unbuilt condition stores `map[id] = 0` (`L13844`) and does not increment. An opcode above `0x10002` neither builds nor increments, so its id keeps the register the next condition takes. The pattern pass walks the trigger array by index (`L13857`, `L13858`), reads both ids of each pair and each non-zero action slot through `operator[]` (a miss reads 0, `TRIG-M100-096`), appends instants with `R2177` and patterns with `R2179`, both AddTail; the copy `R2178` walks head to tail and appends at the tail.

So the order the binder sees is the file order, filtered by the build rule. A built action's instant record is written in place at the current subscript (`L13859` and the other `R2190` calls); an unbuilt action's partial writes stay in that element until the next built action overwrites the fields of its own parameter types.

Search. `R2187` has one direct caller, `L13850` in AddTail. AddTail has three: the two case-7 sites and `L13860`, inside a count loop of `L13861` that reads one element per pass (`serialize-loop.tsv`), reached only through the `.rdata` dword at `L13862` (`callers.tsv`).

**Confidence.** **High** for the load order, the walk order, both numbering rules, the explicit 0 for an unbuilt condition and the order of instant and pattern lists: each is a named instruction in a body read whole, one image (EN and RU identical by hash). The live alternatives of head insertion, keyed insertion and deduplication are excluded by AddTail being the list class's only allocator caller. **Medium** that nothing changes the two lists between load and binding: the caller scan sees direct calls only, and `R2178` shows the compiler inlining a list append, which the scan cannot see.

**Unknown.** Whether `L13861` (reached through the dword at `L13862`) ever loads a map's lists, and in which order its stream was written: only its count loop was read; identifying the vtable that holds `L13862` and its callers settles it. Whether anything writes the two lists between load and binding: only direct calls to the allocator and AddTail were scanned; a `disp:`/`imm:` sweep of `+0x40` and `+0x5c` on map objects settles it. Whether any instant arm reads a field outside its own parameter types, which would expose the leftover writes of an unbuilt action: the 34 arms were not read for that; reading them settles it.

### TRIG-SUBZERO-102

Population: the type-7 sections of `30.alm`, `60.alm`, `81.alm`, `90.alm`, `120.alm`, `130.alm`, `131.alm` and `151.alm` in the EN and RU `scenario.res`, decoded by `tools/bindorder` under `TRIG-BINDORDER-101`. The two roots give identical output. Every map has capacity 1, so ordinals are resolved (`TRIG-HEROORD-075`). Roster A: 10001 resolves, 10002..10006 do not. Roster B: 10001..10005 resolve, 10006 does not. No map repeats an id; no condition has an opcode above `0x10002`; each map has exactly one action above `0x10002` (the drop location, file position 0).

| map | subscript 0 | register 0 | unbuilt under A | unbuilt under B |
|---|---|---|---|---|
| 30 | A2, op 2, message 4 | C1, op 1, group 8 | A14 | none |
| 60 | A2, op 16, unit 70 | C1, variable 10 | A56 A57 A59 A60; C39 C62..C65 | none |
| 81 | A2, op 10, diplomacy (2,1,0) | C2, variable 4 | A21..A23 A26..A28; C22..C24 C28..C30 C35..C37 C39..C41 | none |
| 90 | A2, op 2, message 1 | C1, variable 10 | A44..A46; C36 C37 | none |
| 120 | A2, op 16, unit 150 | C1, variable 0 | C5 | none |
| 130 | A8, op 4, win | C28, op 5, unit 110 | A39 A40; C45 | none |
| 131 | A2, op 6, Move group 4 to (14,15) | C1, op 7, 10001 to (11,14) | A76..A78 A81..A83 | none |
| 151 | A2, op 6, group command 3, group 1 | C1, variable 1 | A42..A46; C6..C11 | A42..A46; C6..C11 |

Slots naming an unbuilt node under A: 30 T6 slot 2; 60 T6 slots 2, 3 and T28 slots 1, 2; 81 T8 slot 3, T11..T13 slot 2, T15..T17 slots 1, 2; 90 T4 slots 2, 3 and T19 slot 0; 130 T8 and T9 slot 0; 131 T28 and T29 slots 0..2; 151 T5..T9 slot 0. Pairs: 60 T16..T18 pairs 0 and 1 (left); 81 T11..T13, T15..T17 pairs 0 and 1 (left); 90 T13 pairs 0 and 1 (left); 120 T4 pair 0 (left); 130 T2 and T3 pair 0 (left); 151 T5..T9 pairs 0 and 1 (left). Under B only 151.alm's are left. An unbuilt condition moves every later register down by one. In 60.alm instants 36 and 37 increment indices 33 and 32 and checks 46 and 51 copy them; those indices hold condition registers, C45 and C44 under A and C44 and C43 under B.

**Confidence.** **High** for the decode and for the slot and pair lists and their counts (whole sections, both roots, the binder rule read; the counts do not depend on order). **Medium** for which node holds subscript 0 and register 0, the per-roster numbering and the 60.alm register owners: they rest on file order at binding, which `TRIG-BINDORDER-101` grades Medium; the open alternative is a writer of `map+0x40` or `map+0x5c` between load and binding that the direct-call scan cannot see. **Medium** for every reference other than an ordinal resolving at binding: groups resolve only through the bind-time map of the players' group lists (`L01812`, `R0421`), and `TRIG-BIND-010`'s static census is the support. **Medium** that the rosters are exact: an actor of a role can be absent or a second ordinal can match one actor (`TRIG-HEROTPL-076`).

### TRIG-UNBUILTRUN-103

Under roster A (opcode meanings `TRIG-ACT-004`, `TRIG-COND-003`; comparison codes `TRIG-CMP-006`):

- 30.alm T6 (C11, distance from 10001 to unit 56, <= 3): instants A8, A13, A2 in place of A14 (message 4 again), then A10 (win).
- 60.alm T6 and T28 (group 1 empty and variable 70 != 0): T6 runs A12 (win), A55, then A2 twice; T28 runs A58, then A2 twice. A2 takes unit 70 off the map. T16..T18 compare register 0 (10) == C6 (1): they never pass.
- 81.alm T8 (item 20 present and 10001 within 2 of (60,62)): A16 (win), A25, A20, then A2, which writes 0 into the low bits of diplomacy (2,1). T11..T13 and T15..T17 compare register 0 (4) == C11 (1): they never pass.
- 90.alm T4 (groups 36, 34, 35 empty): A8 (win), A43, then A2 twice (message 1). T19 (same conditions): A2 once. T13 compares register 0 (10) <= C40 (6): it never passes.
- 120.alm T4 compares register 0 (0) == C8 (1): it never passes; its message 5 is not shown.
- 131.alm T28 and T29 (C11 == C24): each runs A2 three times, the Move of group 4 to (14,15), plus A79 in T28.
- 130.alm: `TRIG-M130WIN-104`.

151.alm, rosters A and B: T5..T9 compare register 0 with C1, which is register 0 itself (1 == 1), and register 0 < C26 (2). Both hold in the first pass, so the five once-triggers fire together. Each runs A2 (group command 3 on group 1) in place of A42..A46, A17 (variable 60 + 1) and A50 (opcode 24, unit 205, (130,13)). Variable 60 reaches 5 when it starts at 0. In the next pass C12 copies it, T10 (variable 60 == 5) runs A18 (message 3) and A49 (Move of group 42 to (130,12)), and the repeating T11 (variable 60 < 5) stops.

**Confidence.** **High** that each listed slot and pair names an unbuilt node and so runs subscript 0 or reads register 0 (`TRIG-BINDORDER-101`). **Medium** for which instant that is and which condition holds that register, since the identities rest on file order at binding (`TRIG-SUBZERO-102`; open alternative: a writer of `map+0x40` or `map+0x5c` between load and binding that the direct-call scan cannot see). **Medium** for the run-time course: it assumes variables 50, 60 and 70 hold 0 when the pass first reads them (the register file's initial value was not read), and it rests on arm meanings that `TRIG-ACT-004` grades Medium for opcode 24.

**Unknown.** Which roster a real campaign run brings to each map: no save of these maps was examined.

**Amended.** EXP-0810. What a player sees. A message arm shows its panel only while no panel is open (`L27920`, bit 3 of `frame+0x3dc`); the win arm `L16599` has no such test. 30.alm: message 4 is seen once, after the bees of T2; the second one from T6 is sent while message 16 is open and is dropped. 90.alm: message 1 is seen once, at the start (T1); T4 sends the win first, whose page opens, and the two messages of T4 and the one of T19 are dropped. 151.alm: T1 gives group 1 the Stand Ground of A2 in the first pass; the five repeats of T5 to T9 in the same pass give the same order again, so nothing more is visible. The register file starts at 0: `R1289` clears 100 words at `session+0xbd34` for each new session object. High for the arms and the map data, Medium in play.

### TRIG-M130WIN-104

130.alm (EN and RU identical): position 0 is the drop location, position 1 is A8, opcode 4, so A8 holds subscript 0 under every roster (`TRIG-SUBZERO-102`). C28 (opcode 5, unit 110) holds register 0: 1 while unit 110 lives. C45 (distance from unit 135 to 10002) and A39 (opcode 19, 10002 to player 8) are unbuilt with the primary alone. C47 copies variable 50; C39..C44 preset registers to 0..5.

- First pass: T2 (once) tests register 0 < C42 (3) and C47 == C39 (0). With unit 110 alive and variable 50 at 0, it runs A33 (message 3) and A49 (variable 50 = 2). T1 needs C28 == 0 and does not run.
- Second pass: C47 reads 2. T9 (once, C47 == C41 (2)) runs slot 0, A39, which is subscript 0: A8, `session+0xb3ac` + 1 (`TRIG-END-009`). T4 also needs C28 == 0.
- T8 (C47 == 4) runs A39 the same way but needs T3, which needs variable 50 == 1.

With the primary alone, the win counter therefore rises in the second pass, about two full ticks of game time after the script starts (`TRIG-EVAL-001`); the clock stands while the text panel of the first pass is open (see Amended). With 10002 present, A39 is built and T9 hands that hero to player 8 instead.

**Confidence.** **High** that T8 and T9 run subscript 0 when they pass, because A39 is unbuilt with the primary alone (rule and decode). **Medium** that A8 is subscript 0: it rests on file order at binding (`TRIG-BINDORDER-101`; open alternative: a writer of `map+0x40` or `map+0x5c` between load and binding that the direct-call scan cannot see). **Medium** for the timing at the start: it assumes variable 50 holds 0 at the first pass and unit 110 is alive then.

**Amended.** EXP-0809. The register file: the session constructor clears it (`R1289`, 100 dwords at `+0xbd34`), the binder writes the authored values, and LOAD reads the saved ones (`R0270`). The report: the first pass also runs T0, whose message 1 opens a text panel. That panel has no timer (`DLG-LIFE-005`), and an open panel stops the campaign clock (`R0560`: mode 2 with bits 0x4008 of `campaign+0x3dc`). Message 3 of the same pass is dropped. So the second pass waits for the player. After he closes the panel it raises the counter, and the reporter `R0132` sends 0xb5 at the next step 15 of 16; the End Quest panel opens, since LastMission is 0 here.

## Editor trigger commands

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-EDITTRIG-117 | EN editor: the Trigger Manager dialog (resource 273) opens in the tool 0x8053 case (left click inferred) and edits the map's trigger array, condition list and action list in place; that Cancel undoes no Add or Delete is Medium. | High / Medium | ● active | [EXP-0562](../experiments/EXP-0562-editor-triggers/) |
| TRIG-EDITDEF-118 | EN editor Trigger Manager Add appends a copy of the dialog's working record with no id; the name edit handler writes the name up to its zero, and no handler read writes the tail after it or the span `+0x40`..`+0x7f`. | High / Medium | ● active | [EXP-0562](../experiments/EXP-0562-editor-triggers/) |
| TRIG-EDITVAL-119 | EN Trigger Manager copies up to 127 name characters and stores the raw item data for enabled condition rows. An unselected combo gives 0xffffffff under standard error behavior (Medium). | High / Medium | ● active (amended) | [EXP-0562](../experiments/EXP-0562-editor-triggers/), [EXP-0807](../experiments/EXP-0807-gaps-fight/EXP-0807.md) |
| TRIG-EDITDEL-120 | EN editor Trigger Manager Delete closes the array slot of the selected trigger and, in the body read, changes no other trigger, node or list; later triggers move down one index; a node delete elsewhere does not touch triggers. | High / Medium | ● active (amended) | [EXP-0562](../experiments/EXP-0562-editor-triggers/), [EXP-0807](../experiments/EXP-0807-gaps-fight/EXP-0807.md) |

### TRIG-EDITTRIG-117

Population: the EN `Map Editor.exe` (SHA-256 `697f7b2cddd0c8cd18e8b567e83e70c68a81e3cee31b407fa5d3e6f6526bcb9e`, 1,855,488 bytes), static. Read: the DIALOGEX template 273 (`r01`), its combo strings (`r02`), the class constructor `L15607` (`w01`, `w02`), the message map `L15778` and thunks (`w03`, `w04`), the class code `L15779`..`L15780` (`w05`), the vtable (`w06`, `w07`), the tool 0x8053 left-button-up case (`w08`), the writer's type-7 emission `L15199`..`L15200` (`w11`), and the scans `s06`..`s09`.

1. Template 273 (program text, `r01`): caption `Trigger Manager`; a name combo 1147; three condition rows (combos 1142/1143/1144, 1146/1148/1149, 1150/1151/1152; Enabled checks 1153, 1154, 1155); four action edits 1170..1173 with `>>` buttons 1166..1169 and `X` buttons 1174..1177; an action list box 1190; `Add` 1188, `Delete` 1189, `Manage Instances` 1192, `Manage Checks` 1195, the check `Run Once` 1138 and OK.
2. The constructor thunk `L15606` has one direct caller, `L15781`, in the tool word 0x8053 case read from `L15522` (`w08`, `s06`); `w08` starts inside the branch: the dispatch to it from the button-up routine `L15518` on the tool word is `ALM-EDITDISP-277` item 4, and the mapping to the left-button-up (message 0x202) is a Windows number inferred there, not read again here (Medium); no pointer to the thunk or the body exists in `.text`, `.rdata` or `.data` (`s07`, `s08`, `s09`). The case sets `this+0x314` = `E+0x5c` (conditions), `+0x318` = `E+0x40` (actions), `+0x31c` = `E+0x78` (the trigger array, data at `+4`, count at `+8`), `+0x320` = `E`, and the clicked cell.
3. The writer emits the type-7 record from those lists (`w11`): the count `E+0x4c` and its nodes from `E+0x44`, the count `E+0x68` and its nodes from `E+0x60`, then the count `E+0x80` and `E+0x80` records of 0xb8 bytes from `[E+0x7c]`. So the dialog's three pointers are the saved lists, and the 0xb8-byte working record `this+0x338` has the wire layout of `ALM-TRIG-047`.
4. Edits are made on the array itself: Add appends (`TRIG-EDITDEF-118`), Delete closes a slot (`TRIG-EDITDEL-120`), selection change and OK store the working record into `array[cur]` (`L15782`, `L15783`). Cancel is the base class (`L15572`, unread); no handler read restores the array, so an Add or Delete made before Cancel is read to stay (Medium). A name edit sets the dialog's dirty flag `[L15784]` (`L15785`).
5. Manage Instances (`L15715`) and Manage Checks (`L15716`) open the node managers on the lists `E+0x40` and `E+0x5c` themselves (`mgr+0xdc` = the dialog's list pointer), so the managers of `ALM-EDITNODE-280` edit the saved node lists.

**Confidence.** **High** for items 1 and 3, for the constructor call, the list pointers and the stores of items 2 and 4 as read (instructions read, EN, windows within this experiment's budget). **Medium** that the case is entered by a left click (item 2: entry and message number taken from `ALM-EDITDISP-277`, inferred). **Medium** for item 5 and for "Cancel undoes nothing" (item 4): the base-class paths `L15572` and `L15571` and the view's refresh slot were not read. Medium that the script nodes the managers edit are the ones the running game binds (`ALM-EDITNODE-280`).

**Unknown.** The use of `this+0x330` and `+0x334` (the cell object's word `+4` and its field `+0x7a`, set by the caller); the handlers of the other Trigger Manager buttons not read for a write (`Manage` buttons' refresh); what `view+0x5c(1)` does after OK.

### TRIG-EDITDEF-118

Population: as `TRIG-EDITTRIG-117`; read whole: `OnInit` `L15786`, OK `L15783`, the constructor `L15607` (`w01`; `w02` through `sed` and `grep`, `w05`); read in compressed form (the lines of `PUSH 0` dropped, stores and compares searched, long lines cut; Deviations): Add `L15787` (thunk for control 1188) and the name edit handler `L15785`.

1. `OnInit`: with an empty array the working record is not loaded; the words `W+0x80`..`W+0xb0` (condition pairs, action ids, comparison codes) are set to 0. The name (`W+0`..), the span `W+0x40`..`W+0x7f` and the once word `W+0xb4` are not written. The constructor zeroes the dialog's check variables and the once variable `this+0x310`, but not the record `this+0x338`..`+0x3f0`, which lies in the caller's stack frame. With a non-empty array `OnInit` loads `W` = `array[0]`.
2. Add (`L15787`): the row controls are read as in OK (without the name copy), `W+0xb4` is set to the once variable, and a copy of the whole 46-dword `W` is appended at index `count` (SetAtGrow `L15788`), which becomes the current trigger; the name combo gets a line with the record's name. No id or counter is written: a trigger has no id field (`ALM-TRIG-047`).
3. The name is copied into `W` by `R0260` (`strcpy`-shaped) only in OK, in the name edit handler (`L15785`, message map code 5 on control 0x47b through thunk `L15789`, taken as an edit-change notification, inferred) and in Manage Instances. So a name typed before the first Add on an empty list reaches `W+0` up to its terminating zero, and a new trigger carries the name typed in the combo, or the name of the trigger shown before; the bytes after the zero and the `+0x40`..`+0x7f` span carry those of `W`.
4. Defaults of a new record on an empty list therefore are: pairs, action ids and comparison codes 0 and the once flag as the check shows; the name is the typed text up to its zero (no byte when no name is typed); the tail after the zero and the `+0x40`..`+0x7f` span are bytes no handler read writes.

**Confidence.** **High** that no read handler writes the bytes of `W+0`..`W+0x7f` after the name's terminating zero, or `W+0x40`..`W+0x7f`, other than the load from an existing trigger (instructions read, EN); the name up to the zero is written by the name copy of OK, of the name edit handler and of Manage Instances. **Medium** for the content of the unwritten bytes: stack memory of the caller's frame, whose initialisation (`L02337` area) was not read in full; the once word is 0 or 1 by the check. Unknown whether a saved map from this editor carries non-zero bytes there.

**Unknown.** The content of `W+0x40`..`W+0x7f` after Add on an empty list; whether the caller clears the dialog frame; the id binding of triggers (none read).

### TRIG-EDITVAL-119

Population: as `TRIG-EDITTRIG-117`; read whole: `OnInit` `L15786`, OK `L15783`, the data exchange `L15779`, `r01`, `r02`; read in compressed form (Deviations): Add `L15787`; read for stores and compares by `grep` (three of the eight read whole, which three is not recorded): the action button handlers `L15790`, `L15791`, `L15792`, `L15793`, `L15794`, `L15795`, `L15796`, `L15797`.

1. Name: the name combo's text limit is set to 0x7f characters (control message 0x141 in `OnInit`); the text is copied into the record by `R0260` with no length argument, so up to 127 characters and the terminating zero fill `W+0`..`W+0x7f`. A name of 64 or more characters reaches the `+0x40`..`+0x7f` span, which `ALM-TRIGREAD-233` found unread by the game's binder.
2. Conditions: each of the three rows has a left combo and a right combo listing the condition nodes of `E+0x5c` (list text, item data = the node id at node `+0x44`), and a comparison combo. OK stores for an enabled row `W` left and right = the item data of the current selection and the comparison = the combo index 0..5 (`Equal`, `Not Equal`, `Greater Than`, `Lower Than`, `Greater or Equal`, `Lower or Equal`, `r02`). The selection is not tested for -1. A disabled row (check unchecked) stores 0 for both ids and leaves the comparison as it was.
3. Actions: four slots; `>>` stores the id (node `+0x44`) of the action node selected in the list box into the slot, `X` stores 0 and clears its text. The slot edits 1170..1173 are editable controls (no read-only style, `r01`) whose text goes to dialog strings `this+0x300`..`+0x30c`; OK reads no text from them, so only the ids reach the record.
4. Once: the check 1138 (`Run Once`) is stored in `W+0xb4`.
5. The row's Enabled check is set at load when either id of the row is nonzero, and at selection change action ids with no action node of that id are replaced by 0 (`L15782`).

**Confidence.** **High** for items 1, 2 (stored values) and 4 as read (instructions read, EN). **Medium** for item 3 (the `>>` and `X` buttons): five of the eight handlers were read by `grep` of stores and compares only. **Medium** for the result of an unselected combo (the control returns an error value; Windows behaviour, inferred), for the item 3 claim that no typed text reaches the record (the OK body was read for the stores; every other handler that could copy those strings was not searched for), and for the combo item sets (`r02` lists the comparison strings; the node combos are filled by `CB_ADDSTRING` calls in `OnInit`).

**Unknown.** Actual error return in the installed control and game acceptance of a comparison on a disabled row.

**Amended.** EXP-0807. EN L15783 stores the raw 0x150 result for each enabled combo even for index -1. With standard combo error return this gives 0xffffffff (Medium, external control). Disabled rows explicitly store zero. The record copy requires a nonempty trigger array.

### TRIG-EDITDEL-120

Population: as `TRIG-EDITTRIG-117`; read in compressed form (the lines of `PUSH 0` dropped, stores searched, long lines cut; Deviations): Delete `L15798` (control 1189) and selection change `L15782`; the node manager Delete bodies of `ALM-EDITNODE-280` as that card states.

1. Delete (`L15798`): when `count` > 0 the bytes of `array[cur+1..count-1]` move down one slot by `memmove` (`L15212`, `(count-cur-1) x 0xb8` bytes), the count is lowered, the name line `cur` is removed from the combo (message 0x144), `cur` is lowered when positive, and the working record is copied from `array[cur]` (46 dwords) when the array is not empty. The six condition combos are then reset (message 0x14b) and refilled from the working record in every case. No other trigger record, node or list is read or written in this body. Its calls are `L15212` (read in `ALM-SAVE-263`), `L15573`, `L15799` (three calls), `L15752` (six calls) and the window message import; `L15573`, `L15799` and `L15752` are unread.
2. After Delete of the last remaining trigger the array is empty and the working record keeps the deleted trigger's content, which refills the controls; a following Add appends that content.
3. The node managers' Delete (`ALM-EDITNODE-280`) unlinks the node and writes no trigger slot. A trigger that names the removed node id keeps it in the array until its row is loaded: at selection change an action id with no matching action node is replaced by 0 in the working record, and a condition id with no matching node is shown with no selection.

**Confidence.** **High** for the slot move, count, combo line and cursor of item 1 and for item 2 as read (instructions read, EN). **Medium** that Delete changes no other trigger, node or list, because the exchange callees `L15573`, `L15799` and `L15752` are unread. **Medium** for item 3: the reload at selection change and the display of a condition id without a node are read from `OnInit`/`L15782`; whether the stale ids reach the file (the next OK or selection change stores the working record) follows from those bodies and was not traced end to end.

**Unknown.** Control return in play and behavior inside the exchange helpers.

**Amended.** EXP-0807. For a surviving trigger the enabled row copies the item data result unchanged, hence 0xffffffff on a -1 error (Medium, TRIG-EDITVAL-119). When the trigger count is zero the copy is skipped.

## Script item parameter

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-ITEMBIND-121 | The binder's type-8 arms (instants `L15957`, checks `L15956`) store `value + 0xe18` as a 16-bit word at compiled record `+0x40`, with no range check, lookup or build failure; EN and RU are one image. | High / Unknown | ● active | [EXP-0565](../experiments/EXP-0565-trigger-item/) |
| TRIG-ITEMREAD-122 | Instants 11, 12 and 13 read the compiled item field as a dword and checks 12, 16 and 17 as a word; each hands it to a routine that keeps only its low 16 bits (`R0519`, `R1522`, `R2057`). | High | ● active | [EXP-0565](../experiments/EXP-0565-trigger-item/) |
| TRIG-ITEMREAD-123 | No other reader of the compiled item field was found: the other arms of both dispatchers read other fields, and out-of-line copies of instants 11..13 at `L15958`, `L15959`, `L15960` have no reference in four scans. | Medium | ● active | [EXP-0565](../experiments/EXP-0565-trigger-item/) |
| TRIG-ITEMKEY-124 | Type-8 V gives K = (V + 0xe18) mod 0x10000; V 0..231 decodes to class 14, row 24 + V. Completed creation, pack traversal, first-match order and whole-pack absence are Medium; observed masks and comparisons are High. | High / Medium | ● active (amended) | [EXP-0565](../experiments/EXP-0565-trigger-item/); [EXP-0601](../experiments/EXP-0601-item-grant-line/) |
| TRIG-ITEMCORPUS-125 | Installed maps, both roots: 80 type-8 slots, all `Par1`, on instants 12 (7) and 13 (43) and checks 16 (7) and 17 (23); V spans 2..36 (rows 26..60); V 25 and 36 name rows at or past 49; EN equals RU. | High / Medium | ● active | [EXP-0565](../experiments/EXP-0565-trigger-item/) |
| TRIG-EDITITEM-126 | EN handlers map catalogue Target_Item to type 8, pass text to conversion and store its returned 32-bit value; no type-8 comparison appears in these handlers. Conversion semantics are Medium; syntax and range are Unknown. | High / Medium / Unknown | ● active | [EXP-0565](../experiments/EXP-0565-trigger-item/) |

### TRIG-ITEMBIND-121

Population: EN `rom.exe` (SHA-256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`); the RU `ROM.EXE` has the same SHA-256, so every body read here is the RU body too. Read: the binder `R0067` window `R0067`..`L12450` (`w03`), of which the two parameter loops, their arms and the paths that keep and append a record were read line by line and the rest through an outline of its calls and stores; its two 8-entry tables `L12450` and `L15955` (`w01`, `w04`), the record getter `R2190`/`L15961` (`w03`) and the check record constructor `R0506` and copy `L15962` (`w04`). Node offsets are the runtime ones of `formats/alm/placements.md`: values `+0x48 + 4i`, type codes `+0x70 + 4i`.

1. Instant pass: the slot loop `L15963`..`L15964` computes `type − 2`, sends anything above 7 to the default arm `L12451` and dispatches through `L12450`: type 2 → `L01824`, 3 → `L00176`, 4 → `R2070`, 5, 6 and 7 → `L12451`, 8 → `L15957`, 9 → `L14627`.
2. The type-8 arm `L15957`..`L15965` loads the slot value, adds `0xe18` in 32 bits (`L12454`), takes the record `[store+4] + 0x48 × index` of the instant store `[L00004]+0xc2b0` and stores the low word at record `+0x40` (`L12460`). It jumps to `L15964`, past the parameter counter increment at `L12453`, and never writes the build flag `[ebp-0x11c]`.
3. Check pass: the local record at `ebp-0x1fc` is built by `R0506` (20 dwords zeroed, `+0x48` = 1). The loop `L15966`..`L15967` dispatches through `L15955`: 2 → `L15968`, 3 → `L15969`, 4 → `L15970`, 5..7 → `L15971`, 8 → `L15956`, 9 → `L15972`. The type-8 arm `L15956`..`L15973` stores the low word of `value + 0xe18` at `ebp-0x1bc`, record `+0x40`, and never writes the build flag `[ebp-0x1ac]`. A kept record is copied whole (`L15962`, 20 dwords) into the check store `[L00004]+0xc2ac`.
4. Only entry 6 of each table, type 8, reaches these arms. The compiled word is `(V + 0xe18) mod 0x10000` of the authored 32-bit value V; a type-8 slot never fails a node's build and consumes no `p` slot; with two type-8 slots the later slot's word is the one kept. In a check record `+0x42` is 0 from the constructor.

**Confidence.** **High** for items 1 to 4 (instructions and tables read within this experiment's budget). **Unknown** for the high word `+0x42` of an instant record: the binder writes only the low word, and the store's element initialiser behind `L15974` (`L13790`) was not read; every reader of the field masks to 16 bits (`TRIG-ITEMREAD-122`).

**Unknown.** `L15974`; whether the two record-appending routines around `L15975` and `L15976` (`TRIG-ITEMREAD-123`) rebuild `+0x40` from saved bytes or by this rule.

### TRIG-ITEMREAD-122

Population: as `TRIG-ITEMBIND-121`. Read whole: the check dispatcher `R0433` and its 22-entry table `L12295`, the instant dispatcher `R0262` and its 34-entry table `L00566` (`w05`), the check routines `R0404`, `R0405`, `R0406` (`w06`), the receiving routines `R0519`, `R2057`, `R1522`, `R0885` (`w08`).

1. The instant dispatcher copies the record (18 dwords) to `esp+0x1c`, so record `+0x40` is `[esp+0x5c]` where no push is outstanding. Arm 11 (`L12457`) pushes the dword to `R1522` on the pack of the unit at record `+0x30` (`unit+0x7c`), notifies that unit (`R0670`) and, if the result is not null, adds it with `R0929` to the pack of the unit at `+0x3c` and notifies that unit. Arm 12 (`L07971`) pushes the dword to `R0519` on the object `L02110`; a non-null result goes to `R0929` on the `+0x30` unit's pack; the tail `L07967` notifies the `+0x30` unit. Arm 13 (`L12455`) pushes the dword to `R1522` on the `+0x30` unit's pack; a non-null result gets the virtual call `[vtable+4](1)`; then the same tail.
2. The check dispatcher copies the record (20 dwords) to `esp+0x14` and passes that address. Checks 12 (`R0404`) and 17 (`R0406`) push the word at `+0x40` to `R2057` on the `+0x30` unit's pack and set register `[record+0]` to 1 for a non-null result, else 0. Check 16 (`R0405`) makes the same lookup; null sets the register to `0xff`, otherwise the register gets the distance from the unit's cell to the bytes `(+8, +0xc)` (`TRIG-CHECK-052`, `TRIG-DIST-014`).
3. Width: the instant arms pass 32 bits and the checks 16 bits with the upper half of `EAX` unset; `R0519` masks its argument with `0xffff` before every field (`L15977`), `R1522` reloads it as a word (`L15978`) and `R2057` masks it with `0xffff` (`L15979`). Only the low word decides.

**Confidence.** **High**: every arm named was read whole, the stack offsets follow the pushes read in each arm, and `R0299`/`R0300`, the coordinate getters the neighbouring arms call between pushes, take no stack argument (`w06`).

### TRIG-ITEMREAD-123


Population: as `TRIG-ITEMREAD-122`, plus `R1085`..`L15980` (`w06`), the scans `s01`..`s05` and the windows `w07`.

1. Check arms: the inline arms 1 to 9 and 21 read `+8`..`+0x14`, `+0x30`, `+0x34`, `+0x38`, `+0x3c` or `+0x44` of the copy (stack offsets tracked through each push); arms 11 and 13 go to the exit (`TRIG-COND-003`); the routines of arms 10, 14, 15, 18, 19, 20 and 22 (`R1085`, `R2062`, `R2056`, `R1288`, `R2052`, `L00401`, `R1616`) have no `+0x40` or `+0x42` displacement on the record.
2. Instant arms: the inline arms other than 11, 12 and 13 read parameter slots and `+0x30`, `+0x34`, `+0x38`, `+0x3c` and `+0x44` only; arm 9 is the exit; the routines of arm 6 (`R0156`) and arms 27 to 34 (`R0207`, `R0407`, `R1076`, `L15981`, `R0169`, `R2073`, `R2074`, `R0873`) have no `+0x40` or `+0x42` displacement in `w06`.
3. `L15958`, `L15959` and `L15960` repeat arms 11, 12 and 13 with a word read of `+0x40`. No reference to them or to `L08550` was found: `rel32` call, jump and conditional-jump targets over `.text` (`s01`) and dword occurrences over `.rdata`, the raw part of `.data` and `.text` (`s02`, `s03`, `s04`) give 0 hits.
4. The displacement scan for the two stores `0xc2b0` and `0xc2ac` over `.text` (`s05`) gives 51 hits: the binder; `L15982` (an instant search by `+0x34` and `+0x3c`); `L15983`/`L15984` (the stores are set); `L15985`/`L15986` (the stores are deleted); the two dispatchers; `L15987`/`L15988` (their counts go to a print); `L15975` and `L15976` (a whole record appended inside two routines whose bodies were not read) (`w07`).

**Confidence.** **Medium**: the dispatcher arms and the check routines of item 1 were read line by line, the routines of item 2 were searched for the displacements in `w06` rather than read line by line, callees that receive a record address from the routines of item 1 and 2 were not followed, a record pointer copied out of a store (the getter `L00179`, the two restore routines) is outside these scans, and computed addresses, indirect calls, computed jumps, unscanned tables and the uninitialised part of `.data` remain blind spots.

**Unknown.** The routines around `L15975` and `L15976`; the callees of the arm routines of items 1 and 2.

### TRIG-ITEMKEY-124

Population: as `TRIG-ITEMREAD-122`, plus `R0520` (`w08`) and `ITEM-MAGROW-177`. The factory listing stops at `L15951 POP ebp`, before its return; completion is unread.

1. `R0519` decodes K: class `(K >> 8) & 0xf`, material `(K >> 12) & 0xf`, shape `(K >> 5) & 7`, row `K & 0x1f`. Class 14 calls `R0520(14, 0, 0, K & 0xff)`, every other class `R0520(class, shape, material, row)`. The read part of `R0520` allocates by class: 1 → `0x84` bytes and `R0969`, 2 → `0x68` and `R0970`, 3..13 → `0x68` and `R0971`, 14 → `0x50` and `R0972(0xe, row)`; classes 0 and 15 select a null result before the unread tail (`ITEM-CODE-029`).
2. For V in 0..231 K is `0x0e18`..`0x0eff`: class 14, MagicItems index 24 + V. The observed assignment is `0x0e00|row`; completed row binding is Medium (`ITEM-MAGROW-177`). V in 232..487 gives class 15: subject to the unread factory tail preserving the selected null result, arm 12 adds nothing and still sends its notification (Medium). Other values reach other classes (for example V = −3352 gives K `0x0100`, class 1).
3. `R2057` calls `R2239`, `R1651` and `R2241`, compares returned objects' words `+0x40` (`R0885`) with K and exits on equality. Its receiver is `unit+0x7c` of the unit at record `+0x30`, the unit's pack (`ITEM-169`, `ITEM-CONT-004`). That this visits the whole pack and returns its first matching element, or 0 when the whole pack has no match, is Medium: the three traversal helpers are unread. `R1522` returns 0 on the finder's null result; for a non-null result it calls the virtual `[vtable+0x40]` when count word `+0x42` exceeds 1, else `R2068`, subtracts `+0x4a × +0x42` from the container's `+0x20` and returns the item. This body establishes those calls, not their splitting or unlinking semantics.
4. On null helper returns: checks 12 and 17 store 0, check 16 stores `0xff`, instant 13 frees nothing and sends its notification, and instant 11 moves nothing after its first notification. On a null decoder return, instant 12 adds nothing and sends its notification. These observed branches are High; equating a null finder return with absence from the whole pack is Medium.
5. Medium: an in-range class-14 object completed with code K can be found by the same V if the traversal reaches it. An out-of-range object retaining code 0 cannot equal a nonzero K. Completion, pack traversal and the invalid-row outcome are not established by the comparisons alone.

**Confidence.** **High** for the observed masks, comparisons, calls, assignments and null/non-null branches in items 1 to 4, and item 2's arithmetic. **Medium** for pack traversal, first-match order, whole-pack absence and completed creation/binding, including item 5. The factory tail is unread; the constructors of classes other than 14 are unread. The code words of pack items from other producers are reused from `ITEM-APPEAR-023` at its grade. `ITEM-MAGROW-177` supplies only Medium completed-object outcomes.

**Unknown.** Complete `R0520` past `L15951`; traversal population, completeness and order through `R2239`, `R1651`, `R2241`; the virtual `[vtable+0x40]`, `R2068`, allocator `R1147`. Complete those bodies to settle the dependent results; no further acquisition is made here.

**Amended.** EXP-0601 reads the factory tail (`TRIG-ITEMGRANT-147`): `L04693` zeroes `eax` and `L16597` returns with `RET 0x10`, so classes 0 and 15 return null and instant 12 then adds nothing and sends its notification: the classes 0 and 15 null result in item 2 is High. The class 1..13 constructors call the Item constructor `R0884` first (`ITEM-GRANTLINE-215`). The other grades stand.

### TRIG-ITEMCORPUS-125

Population: rule M1 of the preregistration, one run of `tools/trigitem` (`corpus.txt`): every `scenario.res` entry that frames as an ALM with a type-7 record and every top-level `.alm` file of the root; EN 38 maps (28 in `scenario.res`, 10 files), RU 33 (28 and 5); 0 refused for tiling.

1. Type-8 slots, both roots: instant 12, 7 nodes (3 reachable under rule M3); instant 13, 43 (41); check 16, 7 (1); check 17, 23 (18). No other opcode carries a type-8 slot, no node carries two, and every type-8 slot is `Par1`.
2. Values: instant 12 {2, 5, 5, 6, 11, 12, 13}; instant 13 5..25 (5 ×6, 6 ×2, 8 ×3, 9 ×3, 10 ×4, 11 ×6, 12 ×5, 13, 19 ×4, 20 ×4, 21, 22, 23, 24, 25); check 16 {7, 7, 8, 9, 9, 9, 10}; check 17 {3, 5, 5, 8, 9, 10, 10, 11, 12, 19 ×4, 20 ×4, 21, 22, 23, 24, 25, 36}. Every K is class 14, rows 26..60.
3. Rows at or past 49, the shipped MagicItems count (`ITEM-NAMELIMIT-042`): V 25 (one reachable instant-13 node, one reachable check-17 node) and V 36 (one check-17 node, not reachable).
4. Every `Target_Unit` value on these nodes is in 10001..11000; the multiset of (map, list, opcode, node id, slot, value) is equal between the roots (80 tuples each).
5. Every arm keys the same K for a V (`TRIG-ITEMKEY-124`), so a value used on two arms names the same row on both. V 25 on instant 13 and check 17 keys `0x0e31`, which no class-14 item built through `R0891` carries while the count is 49.

**Confidence.** **High** for items 1, 2 and 4 (exhaustive over the population of M1, both roots, refused 0). **Medium** for items 3 and 5: the count 49 is the shipped data's, taken from `ITEM-NAMELIMIT-042`, and other item producers are not excluded. The counts speak for the shipped files, not for maps an editor session writes.

### TRIG-EDITITEM-126

Population: the EN `Map Editor.exe` (SHA-256 `697f7b2cddd0c8cd18e8b567e83e70c68a81e3cee31b407fa5d3e6f6526bcb9e`), static; the RU root ships no editor program (`TRIG-CAT-026`). Read: catalogue ranges `L15989`..`L15946` (`w15`, `w19`, with the bad start of `w15` excluded), strings (`w20`), Instance manager handlers `L15663`..`L15990` (`w16`, `w17`) and Check manager handlers `L15632`..`L15991` (`w17`); scans `s06`, `s07`. The second catalogue loop branches to `L15947`, unread past `L15946`; both loops were not read through completion.

1. The read loader paths use `.\Description Instants.ini` and `.\DESCRIPTION CHECKS.INI` (program text). For ten slots they read `Par%d_name` and, unless the name equals literal `L15992`, text `Par%d_value` (default `<none>`) and compare type names. Program text `Target_Item` sets type 8 at `L15993`, `L15994` and `L15995`. The three strings (`L15996`, `L15997`, `L15998`) are its only occurrences in the raw part of `.data` (`s06`; `.rdata` unscanned) and each has one dword reference in `.text` (`s07`). The observed type assignments are High; complete second-loop processing is Medium.
2. Type-combo handlers `L15663`, `L15664` copy the catalogue node into the working node and display up to five named slots. The display calls pass the value and radix 10 to unread `L15999`. They replace the shown value for type 2 with dialog field `+0xe8`, types 4 and 9 with `+0xec`, type 5 with `+0xf0`, and type 6 with `+0xf4`; no type-8 branch appears in these handlers.
3. Add new (`L15629`, `L15632`) and selection change (`L15661`, `L15662`) read the five rows' name and value texts, pass value text to `L15654` and store its returned 32-bit value into the matching slot (`+0x48 + 4j`). The wrapper calls unread `L16000`.
4. Validate (`L15644`, `L15645`) looks up slots of type 4 or 9 with a value below 10000. No type-8 comparison appears in these handlers. This is a local bound, not a syntax or range guarantee.
5. The read paths use text controls, with no item-list source found there. A whole-editor absence of a list, source or check is Medium: only the catalogue ranges, eight manager handlers and type-name scans were searched.

**Confidence.** **High** for item 1's observed type assignments and for the Instance manager type tests, call arguments and stores in items 2 to 4. **Medium** for the Check manager, read through an outline and two short ranges; for completion of the second catalogue loop; for decimal-conversion semantics; and for item 5's whole-editor negative. The conversion interpretation is inferred from use, not from the bodies of `L16000` or `L15999`.

**Unknown.** Accepted syntax, signedness, overflow and range behavior require `L16000` and `L15999`; second-loop completion requires the continuation past `L15946` including `L15947`. Also unread: catalogue node constructor `L15201` (initial value of a newly picked type-8 row), literal `L15992`, and the map writer's treatment of that value (`TRIG-EDITTRIG-117` item 3 reads type-7 emission).

## Spell and effect argument domains

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-SPELLDOMAIN-141 | Actions 21/24 construct a Spell from low8(argument); action 25 stores that byte for entry casting, excluding 0 and reserved operation 26. Installed Spells rows are one-based 1..28. | High / Unknown | ✔ promoted | [EXP-0593](../experiments/EXP-0593-trigger-spell-domain/) |
| TRIG-EFFECTDOMAIN-142 | Actions 29/30 compare a full-dword parameter with zero-extended object byte +0x0c: spell identity on the acquired spell paths, not ordinary Effect kind +0x3c. Values above 255 cannot match. | High / Unknown | ✔ promoted | [EXP-0593](../experiments/EXP-0593-trigger-spell-domain/) |
| TRIG-SPELLCORPUS-143 | Across 38 EN and 34 RU installed maps, including one RU map without type 7, the five actions have 82 nodes per root with equal value multisets; all 164 values resolve to Spells rows. | High | ✔ promoted | [EXP-0593](../experiments/EXP-0593-trigger-spell-domain/) |

### TRIG-SPELLDOMAIN-141

The definition source is `world.res:data/data.bin`, loaded as
`World\Data\Data.bin` (DAT-LOC-001). Both tables tile with zero residue under
DAT-GRAM-003 and contain 28 serialized Spells rows, indices 1..28; row 0 is
the nonserialized sentinel. `spell-domain.tsv` joins each definition name to
`main.res:text/spell.txt` line `id-1` (TEXT-091). EN definition/display names
differ at 19 (`Wall of Earth` / `Stone Wall`) and 25 (`Control Spirit` /
`Raise Spirit`). RU names are decoded as CP866 for this measurement.

EN/RU rom.exe SHA-256 is
`942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`.
`L16436`..`L16437` passes low8(argument) to `R0463`, which writes
Spell+8 at `L16438`..`L08862`. The resolver rejects byte 0 and passes
the zero-extended id to the Spells collection `L05046`
(`L16439`..`L16440`, MAGIC-SPELL-001). Accessor `L16239` reaches
`L16441`: buffer at collection+4 plus `32*id`, with no subtraction.
Actions 21/24 reach this constructor through `R1138`/`R1137`.

Action 25 stores low8(p0) in the cell tail. Entry reader
`L16442`..`L16443` excludes only 0 and 26 in the read value tests before
indexing the shared Spell object table and calling a caster wrapper.
Within the installed definition domain, action 25's entry-cast ids are
1..25 and 27..28. The read value tests do not impose an upper bound of 28.
Row 26 is Teleport; in this tail, 26 selects the
separate relocation operation (TRIG-CELLTAIL-035, amended and partially
retracted). Definition validity does not establish target admission.

**Confidence.** High for the installed domain, local byte transfers and
action-25 exclusion. PE32 section translation and Capstone 5.0.7 local
listings preserve the cited instructions. No repaired Ghidra project,
global census or section scan is used or implied. Data flow to Spells
excludes a zero-based row, Magic kind, item key or independent trigger enum
on these calls. Code equality is one witness. Unknown for completed casts
from arbitrary authored values.

**Unknown.** Byte ids 29..255 have no installed definition; their execution
outcomes were not observed. In action 25 they pass the two read value tests,
subject to earlier path conditions; their table lookup and execution remain
Unknown. Values above 255 are not established safe aliases:
`L16444`..`L08848` also passes the original argument as the book key.
A controlled original action-21/24 map carrying 0, 29 and 257 would settle
those outcomes. Actor entry and arrival on an action-25 map carrying 3, 26
and 28 would witness the cast/relocation distinction and spell completion.

### TRIG-EFFECTDOMAIN-142

Action 29 at `L16445`..`L16446` compares full-dword p2 with
zero-extended AreaEffect+0x0c. Action 30 at `L16433`..`L16447` does
the same with p0 and attached Effect+0x0c. Neither truncates the parameter.
Only 0..255 can match; this does not assert that every byte has a live producer.

The acquired apply body copies Spell+8 to AreaEffect+0x0c at
`L16448`..`L16449` and to ordinary Effect+0x0c at, for example,
`L16450`..`L16451`. These are TRIG-SPELLDOMAIN-141's one-based ids,
without renumbering. Ordinary Effect+0x3c is the separate Effects-parser
kind (MAGIC-EFFECT-015); AreaEffect+0x3c has a different layout.

MAGIC-MAPLAYER-040's six registered spell-layer identities are 3, 7, 8, 12,
17 and 19. This bounds shipped spell-layer use of action 29, not its
comparison width. A spell definition alone does not establish a lasting
attached effect for action 30. MAGIC-ATTACH-016 (amended, partially retracted
and superseded) includes non-spell id-0 Potion attachments, so 0 is not
universally invalid for action 30.

**Confidence.** High for both complete comparison bodies, the byte range
and positive spell-identity copies. The bounded Capstone 5.0.7 instrument
does not enumerate every producer or alias; the complete live-object
identity population is Unknown. A name selection still requires a matching
object at the chosen cell/unit.

**Unknown.** All non-spell +0x0c producers were not searched. A bounded
producer census would settle their static population. A controlled original
map with a named lasting spell and timed Potion on one unit, followed by
action 30 using the spell id, 0 and 256+id, would witness the practical
identity/width distinction. Action 29 can use Wall of Earth at a named cell
with values 19 and 275, observing its remaining lifetime.

### TRIG-SPELLCORPUS-143

`tools/trigspelldomain/probe.py` reads every file entry of each scenario.res
and every top-level case-insensitive .alm. Population: 28 archived + 10 loose
maps EN; 28 archived + 6 loose maps RU. RU Horror.alm frames as ALM without
type 7 and contributes zero nodes. The other 71 maps tile their type-7
payloads exactly. Three registry entries per archive are non-ALM and listed
as excluded; no map is refused by the successful reproduction.

All authored action nodes are counted, including unreferenced nodes. Scalar
packing follows TRIG-PARAM-030. `nodes.tsv` records every selected node's
ten value/type slots and actual authored spell slot; labels select nothing.

Per root, action 21: 35 nodes, values 3 x3, 8 x3, 17 x1, 19 x23, 21 x5.
Action 24: 20 nodes, 5 x4, 10 x4, 16 x4, 20 x3, 22 x4, 23 x1.
Action 25: 2 nodes, 3 x1, 9 x1. Action 29: 23 nodes, 3 x1, 19 x22.
Action 30: 2 nodes, 20 x2. The multisets are equal per action across roots;
all 164 combined values resolve to installed Spells rows, unresolved 0.

**Confidence.** High for this installed population: complete RES traversal,
strict ALM framing, exact type-7 tiling, signature checks and per-node output.
Synthetic tests reject short, duplicate and residual records. All ten
generated files match committed Git blobs in the successful reproduction,
with explicit LF text. Activation, target admission and spell completion
remain unwitnessed; row resolution does not establish them.

## Script arm coverage and bounded bodies

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-ARMCOVER-129 | The consulted ROM1 cards leave 39 script-effect rows partly open. | Medium | ● active | [EXP-0566](../experiments/EXP-0566-script-arms/) |
| TRIG-CHECKGEOM-130 | Checks 2, 3, 5, 6 and 7 use distinct bounds and result rules. | High | ● active | [EXP-0566](../experiments/EXP-0566-script-arms/) |
| TRIG-LISTREAD-131 | Check 8 counts nested list payloads through eight read-only helpers. | High | ● active | [EXP-0566](../experiments/EXP-0566-script-arms/) |
| TRIG-CHECKCOUNT-132 | Check 20 counts owner-matching payloads with a positive signed word. | High / Unknown | ● active | [EXP-0566](../experiments/EXP-0566-script-arms/) |
| TRIG-CELLRESULT-133 | Check 22 reports a found object even when relocation is refused. | High / Medium | ● active | [EXP-0566](../experiments/EXP-0566-script-arms/) |
| TRIG-ARMCENSUS-134 | The installed script census covers 38 EN and 34 RU maps. | High | ● active | [EXP-0566](../experiments/EXP-0566-script-arms/) |
| TRIG-ACTIONWRITE-135 | Actions 1 and 31 update counters or a virtually selected payload. | High / Medium / Unknown | ● active (amended) | [EXP-0566](../experiments/EXP-0566-script-arms/), [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md) |
| TRIG-GROUPBOUNDS-136 | Group dispatch retains byte parameters and an unchecked empty-17 path. | High / Medium | ● active | [EXP-0566](../experiments/EXP-0566-script-arms/) |

### TRIG-ARMCOVER-129

The navigation matrix covers condition opcodes 1..22, action opcodes 1..34 and action-6 values 0..18. It distinguishes an implemented arm from an end-to-end effect. The initial population with a relevant Medium or Unknown effect clause is 11 conditions (2, 3, 5, 6, 7, 9, 14, 15, 20, 21, 22), 19 actions (1, 2, 11, 12, 13, 17, 18, 20, 21, 23, 24, 25, 26, 27, 28, 29, 31, 33, 34) and nine group commands (1, 2, 3, 4, 5, 11, 14, 15, 17). A Medium corpus count alone does not put an otherwise High effect in that population.

**Confidence.** Medium for coverage: it is a judgement over the consulted ROM1 cards, not an exhaustive absence claim over all ledgers. The evidence matrix identifies the cards and the weaker clause per row. TRIG-CLOSURE-037's campaign reachability judgement does not establish every editor-declared arm at High.

**Unknown.** Unconsulted cards are listed separately. Full transitive closure remains open for the effect rows whose concrete call boundaries the experiment records. No global claim that another effect claim does not exist is made.

### TRIG-CHECKGEOM-130

R0433 reads compiled scalar p0..p3 at record +0x08..+0x14 as dwords; the first and second unit pointers are +0x30 and +0x3c. The result is a dword at session +0xbd34 + 4*record[0]. The result index is not checked in this body.

Check 2 reads unsigned byte coordinates through R0299 and R0300 from the first unit's +0x10 object. It writes 1 iff p0 <= x <= p2 and p1 <= y <= p3, using signed dword comparisons against the scalar bounds; otherwise 0. Bounds do not truncate to bytes. Reversed bounds give 0 for every coordinate.

Check 3 passes the unit coordinates and p0/p1 to R0162, masks the returned value to a byte, and writes whether it is <= signed p2. The helper masks each of its four coordinate arguments to a byte and returns max(abs(dx), abs(dy)) in AL. Check 7 stores that byte distance without a threshold. Check 6 reads both unit pointers and stores 255 when either unit's dword +0x54 equals 0x10; otherwise it stores their byte-coordinate distance. Check 5 writes 0 for the same state value and 1 for every other dword state.

**Confidence.** High for these operations, widths and branches. The complete dispatcher and all three geometry leaves were read in the byte-identical EN/RU image. All called bodies here store only within their frames; these paths send no message. Catalogue labels are not needed for the result rules.

**Unknown.** Null or stale unit/position pointers are not rejected by these arms. TRIG-BIND-010 supplies the earlier binding gate at its amended grade; lifetime guarantees and a general meaning for every other state value are not established.

### TRIG-LISTREAD-131

In R0433, check 8 reads the dword player pointer at compiled +0x38 and follows the list object at player +0x24. L14233 gets its first payload; R0070 gets each group list's first payload. R0071 advances the inner list and R2272 advances the outer list by finding the current payload pointer, then returning the next node's payload. Each returned inner payload increments a dword count. The arm stores the count, including zero, in its own result slot. It does not inspect health.

The complete helpers R0073 and R2273 return whether list +0x0c is zero. R0074 and R2274 return head +8 from list +4. The two head wrappers return null for count zero; otherwise they dereference that payload address. All eight helper bodies were read, including every direct callee. Their stores are confined to their own stack frames; there are no indirect calls or client sends.

**Confidence.** High for the whole-body operations in the identical EN/RU image. This closes only AI-351's two named unread list leaves, not its other transitive Unknowns.

**Unknown.** A null payload terminates its walk. Counts and head pointers are not cross-validated; cyclic or inconsistent lists are outside the well-formed-list interpretation. No population-lifetime guarantee follows from this count.

### TRIG-CHECKCOUNT-132

L00401, called by check 20 at L15940, traverses the list reached through global L00285, +0x14, then +0. The head is list +4, next is node +0, and payload is node +8. For each non-null payload it counts dword[payload+0x14] == dword[compiled+0x38] AND signed word[payload+0x42] > 0. It stores a dword count in session +0xbd34 + 4*compiled[0], including zero. It reads no scalar selector, makes no calls and sends no message. A null payload ends the walk.

**Confidence.** High for the traversal, comparisons, result and widths: the 91-byte body was read whole in the identical EN/RU image. Unknown for the payload class and the semantic identity of its +0x42 word. Neither a catalogue caption nor a neighbouring actor field establishes those identities.

**Unknown.** Null root/list pointers, cyclic lists and result indices are unchecked in this body. Identifying the list producer and the payload's constructors/word writers would settle the typed meaning; those paths were not acquired.

### TRIG-CELLRESULT-133

R1616 forms a 16-bit source key by adding low16(p0) to low16(p1) shifted left by 8, with 16-bit wrap. R1071 tests flag 0x20 at manager +0x10000+key, uses (key>>4) modulo manager +0x540bc to select a bucket, matches the node's word +8, copies 13 dwords from node +0x0c to manager +0x5402c, and returns the copied dword +4; missing flag, bucket or node returns zero. The whole 105-byte lookup has no calls.

A null lookup stores result 0. A non-null lookup calls R1055 with that payload and low8(p2), low8(p3), discards its return, and stores result 1. The relocation body's L15941 refusal is reached on a destination mask hit, before its position stores. Therefore result 1 proves lookup success only. On the later path the body writes position bytes +0/+1, word +2 and centre bytes +4/+5, calls R0050 and R0044, then requests state publication through R0059(payload, 0, -1). Intermediate callee failure is not a transactional guarantee.

**Confidence.** High for lookup, source/destination widths, result rule and the refusal counterexample; all three bodies were read whole in the equal EN/RU image. Medium for complete relocation and publication behavior: virtual +0x1c at L15942/L15943 and direct callees R0048, R0057, R0046, R0050, R0044 and R0059 were not read here. AI-558 supplies only its bounded claim-release effect.

**Unknown.** Typed payload class, all virtual targets, complete admission/occupancy changes and packet contents. A zero bucket divisor or malformed manager/list has no defensive path in the lookup. Reading the named callees and the reachable virtual-target population settles the remaining closure.

### TRIG-ARMCENSUS-134

The preregistered source-entry census parses every recursive loose .alm file plus every .alm entry in each root's scenario.res. EN has 28 archive and 10 loose maps: 797 actions, 680 conditions, 421 triggers. RU has 28 archive and six loose maps: 792 actions, 678 conditions, 418 triggers. One RU loose map has no type 7 and contributes zero nodes. All maps and type-7 payloads tile exactly; malformed and skipped counts are zero. Duplicate source entries remain separate maps; no trigger-reachability filter is applied.

The EN catalogues have 22 condition and 44 action variants. In 1..22, condition 11/12/13 are undeclared; opcode 0x10002 has three variants. In 1..34, action 9/14/15 are undeclared; action 6 has eleven variants and every other declared action has one. The three additional action IDs 0x10002/0x10003/0x10004 each have one. Group constants 1/2/3/4/5/10/11/14/15/17/18 each have one variant. Group 17/18 have zero installed nodes; each root has 135 action-6 nodes. The per-opcode tables retain all zero counters and all observed out-of-range values.

**Confidence.** High for this installed population under the declared counting rule, with input hashes, exact tiling and committed-output reproduction. Both 1977344-byte programs have SHA256 942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03 and compare byte-equal. This is one image, not two independent code witnesses.

**Unknown.** Counts do not describe maps authored in a live editor, runtime binder survival, trigger reachability, save-resident scripts or files outside the two installed populations.

### TRIG-ACTIONWRITE-135

Action 1 in R0262 increments the dwords session +0xbcb0 and +0xbe9c and reads no compiled parameter. Its arm makes no call. The first counter has no reader that runs; the second is a check result (see the amendment).

Action 31 calls R0169. It walks the same global-root list as TRIG-CHECKCOUNT-132. Each non-null payload receives a virtual call through slot +0x38 at L15944. If its result is nonzero and dword[payload+0x80] equals the dword p0 at compiled +8, it stores the dword p1 at compiled +0x0c to payload +0x88. It continues after a match, does not clamp p1 and has no own packet call. The field width at L01769 is four bytes, not a word.

**Confidence.** High for the complete 97-byte body's local traversal, gate and store, and for action 1's inline increments, in the equal EN/RU image. Medium for action 31's composed effect because its virtual call was not resolved. Unknown for the payload class, virtual predicate and +0x80/+0x88 semantic identities. The +0x88 address alone does not identify actor Mind.

**Unknown.** The call at L15944 and the list-producing/constructor population must establish the virtual targets and typed fields. Null root/list pointers and cyclic lists have no local handling. No statement that the virtual call sends nothing is made.

**Amended.** By `UNIT-759`: the payloads of action 31 are the structures of `[L00285]+0x14`; the call is the Outpost question of `UNIT-376`, `+0x80` is the Group number and `+0x88` the countdown to its return (Medium that no other class answers 1).

**Amended.** EXP-0811, action 1. `+0xbcb0` starts at 0 with the session (`L27954`), is not in the list the save writes (`R0270`) and is 0 after LOAD. Its only readers are ten sites of the fixed controller `L00518`, which no call, no jump and no stored address reaches (Medium for a computed entry). `+0xbe9c` is place 90 of the check results at `+0xbd34`. It is saved and is read only by a trigger that names check 90. The installed maps have 64 checks at most and no action-1 node (34 RU maps, 38 EN maps), so the action changes nothing there.

### TRIG-GROUPBOUNDS-136

R0156 bounds dword p0-1 by 16 and decodes 17 table entries at L00408. Values 1, 2, 3, 4, 5, 10, 11, 14, 15 and 17 have bodies; 6, 7, 8, 9, 12, 13 and 16 return. Value 0 and values >=18 also return. This is a bounded dispatch fact, not a whole-image absence claim.

The compiled group pointer is +0x34. Command 1 passes low8(p1) to R0125. Commands 2/4/5/14 take low8(p1), low8(p2); 11/15 take low8(p1) plus unit pointer +0x30; 10 takes that unit pointer without a scalar range. Command 3 takes only the group pointer. Command 2 writes group AI +0x20=2 and packs its destination into word +0x0a after resetting members. The other setters retain the grades in the coverage matrix.

Command 17 calls R0171, writes group AI +0x20=0x11, selects null when group +0x0c is zero, then dereferences the selected pointer at L15945. There is no empty-group guard between that selection and the dereference. For a nonempty group it reads the first member's position word through R0019 into group AI +0x0a and clears byte +0x15. The complete reset body clears member fields and group AI +0x20 before that code; its nested flag-clear remains bounded by AI-558.

**Confidence.** High for the whole dispatcher, table, widths and empty-path instruction sequence in the equal EN/RU image. Medium for composed order behavior; this does not establish that command 17 causes movement or that a well-formed authored group is empty at execution.

**Unknown.** Later executors and command-specific callee limits retain their published bounds. No runtime fault was induced. Unresolved indirect calls and unexamined group lifetimes preclude a universal safety claim.

## Script item grant line

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-ITEMGRANT-147 | Instant 12 posts no message line outside -trace: its item carries no pickup flag; it is merged or inserted at the pack's insert index with no capacity test; in a network session the shipped hero-10001 nodes do not exist. | High / Medium | ● active (branch candidate) | [EXP-0601](../experiments/EXP-0601-item-grant-line/) |

### TRIG-ITEMGRANT-147

Inputs: EXP-0601 `evidence/w01-grant-path.txt`, `w02-grant-callees.txt`; `ITEM-GRANTLINE-215`.

- The arm `L07971`..`L16598` makes three calls: the decoder `R0519` on `L02110`, the
  add `R0929` on `unit+0x7c` when the result is nonzero, and `R0670(unit, unit+0x14)`.
  It writes nothing to the item and does not rewrite the pack's insert index `+0x1c`.
- `R0520` ends at `L16597 RET 0x10`; classes 0 and 15 reach `L04693 XOR eax,eax`, so the
  arm adds nothing and still sends the notification.
- Every shipped instant-12 code is class 14, rows 26..37 (`TRIG-ITEMCORPUS-125`), built by
  `R0972` with `+0x08 = 0` (`ITEM-GRANTLINE-215`). `R0670`, not read here, addresses the
  unit's owner alone (`TRIG-GIVEALL-025`). The record passes `R0883`, which sets bit `0x40`
  only for a nonzero `+0x08`, so this item's record carries none and the pickup post `L04948`
  does not run for it (`SAV-1114`, `ITEM-PICKTEXT-145`). Of the 45 `rel32` call sites of the
  two post routines (`MISSION-MSGPOST-058`), `L04948` is the only non-trace post on this arm's
  path; callers through a code pointer remain that card's Unknown.
- Under `-trace` only, the inventory arm can post the grey `Invalid item in inventory`
  diagnostic for 10 s (`ITEM-PICT-049`).
- Place: the item merges into the first equal-code stack when both pass the stackability test,
  else it goes at the insert index, at the tail when that index is at least the count
  (`ITEM-GRANTLINE-215`). A fresh pack's index is 10 000 (`ITEM-CONT-004`); the pick-up order
  and the equip arm rewrite it, so the position follows the last such write. The pack has no
  capacity, so a full pack does not exist (`ITEM-CONT-004`).
- The arm calls no load refresh (`R0451`), unlike `#create` (`MENU-CREATELINE-159`).
- Network: every shipped node names unit 10001, a hero ordinal; the hero resolver returns 0 in
  multiplayer (`TRIG-REC-011`), and a node with an unresolved reference is not built
  (`TRIG-BIND-010`). Then neither the item nor a line exists.
- EN and RU: one image; no string is involved.

**Confidence.** High for the arm's three calls, the factory tail and the item's `+0x08` being 0
when `R0883` runs for a class-14 grant. Medium for "no line outside `-trace`": `R0670` is
unread here, and `SAV-1114` grades the absence of other writers Medium. Place and no capacity:
High for the add routine body; Medium for the container primitives `L16157`, `L16564`,
`L16565`, `R2238`, `R2240` (unread) and for `ITEM-CONT-004`'s absence of a limit.
Medium for the network clause, which rests on
`TRIG-REC-011`'s reading of `[L00285]+0x0c` as multiplayer, not re-derived here. Medium
for grants of other classes, which no shipped node authors, as in `ITEM-GRANTLINE-215`.

**Unknown.** No original run has shown the absence of a line. An owner run of the shipped node
labelled "Give bracer" or any other shipped instant-12 node, watching the message line, would settle it.

## Instant 23 with a parameter below minus the purse (EXP-0693)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-170 | Instant 23 with p0 = -(purse + 100) leaves the purse -100: server and client mirror hold -100, no gold line posts, and a save writes -100 through the XOR key (u32 2750988497); a load gives -100 back. | High / Medium | ● active | [EXP-0693](../experiments/EXP-0693-rom1-combat-remainder/) |

### TRIG-170

Composed from published bodies; no window. Derived table `evidence/derived/d2-purse.tsv` (regen stage `d2`).

- The server. The arm calls `R0449(Player, p0, 0)`, a bare 32-bit add at `+0x38` with no clamp (`TRIG-MONEY-028`).
  For any purse P from 0 to 2147483547, P + (-(P + 100)) is -100 with no wrap; the table lists P = 0, 600 and 4981601.
- The client. `R0449` sends message `0x67` with the new total -100 to that player alone (`TRIG-MONEY-028`). The client
  arm `L04962..L04963` compares the stored purse `[[view+0x9b4]+0xc]` with the new total, signed, and posts the gold
  line only when the stored purse is less; it stores the new total in every case (`ITEM-PICKTEXT-145`). A stored purse
  of 0 or more is not less than -100, so no line posts and the mirror holds -100.
- The save. `Player::Serialize` writes the dword `+0x38` XOR `0x5c073f4d` as one u32 in both save shapes
  (`PARTY-MONEY-016`): -100 is u32 4294967196 and the written word is u32 2750988497. The key is an involution
  (`SAV-OBF-029`), so the load gives -100. The mission carry copies the same dword (`PARTY-MONEY-016`).

**Confidence.** High for each instruction cited. Medium for the composed state: the client arm reads no player id
(`ITEM-PICKTEXT-145` Unknown) and the save path is cited, not re-read.

**Unknown.** Settle with the original: a map whose script fires instant 23 with p0 = -(purse + 100) for the human
player; save after it, compare the purse word against the key, and read the purse after a load.

**Extends.** `TRIG-MONEY-028`, `PARTY-MONEY-016`, `SAV-OBF-029`.

## Scripted Group ids in shipped maps

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-151 | The 28 scenario maps name 169 (map, Group id) pairs in Target_Group parameters, equal on EN and RU; none is authored for owner 1, all are authored, 4 for two owners; standalone maps name none. | High | ● active | [EXP-0603](../experiments/EXP-0603-groups/) |

### TRIG-151

- Instrument: `groupresolve -ids` over both roots. It prints one row per
  (root, map, id) for every authored type-6 Group id and every id a
  `Target_Group` parameter names in an action or condition node, with the
  authored owners and the AI-366 map-start winner.
- Scenario maps (`scenario.res`, 28 per root): 169 scripted pairs on each
  root; the scenario rows are identical between EN and RU. Every scripted id
  has an authored owner. 4 have two owners (AI-366's four pairs). None has
  owner 1.
- Map-start winners of the 169: owner 2 for 43, 3 for 55, 4 for 28, 5 for 14,
  6 for 16, 7 for 11, 8 for 1, 9 for 1.
- Owner-1 authored Group ids exist on `scn:150` (id 0), `scn:151` (41),
  `scn:41` (0) and `scn:71` (1, 2, 12); no `Target_Group` parameter names them.
- Standalone maps (10 EN; 6 RU, where `Horror.alm`'s type-7 record does not
  parse, AI-366) name no `Target_Group` id.

**Confidence.** High for the counts over the parsed type-6 and type-7
records of these maps.

**Unknown.** Whether any non-`Target_Group` script parameter selects a Group
by id; it was not searched.

## Ordinal 10002, trace switches and the node lists before binding (EXP-0729)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-215 | In 30.alm and 130.alm ordinal 10002 is the companion of `AddHero` = 22 if in the party (Medium): the female mage of Humans row 29 for a male primary, the male mage of row 28 for a female one, whatever the primary's class; else nobody. | High / Medium | ✔ promoted | [EXP-0729](../experiments/EXP-0729-rom1-campaign-1/EXP-0729.md) |
| TRIG-216 | The two script trace dwords at server `+0x118` start at 0 and are set by Alt+D and Alt+T of the debug console or by a LOAD, which copies all 400 saved bytes over them; no read of dwords 2 to 99 was found. | High / Medium | ✔ promoted | [EXP-0729](../experiments/EXP-0729-rom1-campaign-1/EXP-0729.md) |
| TRIG-217 | From the read of an `.alm` to the script binder, no instruction found in the map loader touches the map's node lists `+0x40` and `+0x5c`, so on a fresh load subscript 0 is the first built node in file order (Medium). | High / Medium | ✔ promoted | [EXP-0729](../experiments/EXP-0729-rom1-campaign-1/EXP-0729.md) |

### TRIG-215

Table `evidence/data/campaignbind-ru.tsv` (`tools/campaignbind`; the EN table is byte-identical).

- `npc22` carries the tokens `Hero,Mage,!MySex,Start`: a mage of the other sex with the default face of its class and sex
  (`TRIG-HEROTPL-076`). The default faces are 5 (male fighter), 1 (female fighter), 3 (male mage), 1 (female mage).
- The Humans rows 26 to 29 give, under the constructor rule for a hero: type 0x21 fighter face 5; type 0x22 fighter
  face 1; type 0x23 mage face 3; type 0x24 mage face 1. The class bit comes from a positive mana column.
- Of the 16 pairs of primary and candidate, four satisfy the ordinal: primary 26 or 28 with candidate 29, primary 27 or
  29 with candidate 28. The primary's class does not matter.
- `[Mission30] AddHero = 22` grants that companion before mission 30 starts (`REG-SCN-098`); the grant applies the same
  two tokens. Mission 130 has no grant of its own, so it binds the same person if still in the party.
- No map placement competes. In 30.alm the one named placement is unit 56, neither female nor mage; 130.alm has no
  named placement (`evidence/data/mapordinals-ru.txt`; the EN output is identical).
- `npc25` and `npc26` ask for face 1 without magic and for face 4, so neither companion role has the default face 3 of
  a male mage.

**Confidence.** High for the tokens, the rows and the 16 answers. Medium that the companion stands in player 1's list
with these values at the binding: the constructor rule and the list order are cited, not observed.

**Unknown.** The bound actor in play. Run: the EN original, missions 30 and 130 with the companion alive and again
without; log the result of `R0508` for argument 1.

**Extends.** `TRIG-HEROTPL-076` (its Unknown on the companion rows), `TRIG-MAPORD-108`.

### TRIG-216

Windows `evidence/nav/r2-rom1/q3-ctor.txt`, `q3-toggle.txt`, `q3-toggle0.txt`, `evidence/nav/r6-rom1/q3-load.txt`; census
`evidence/nav/r1-rom1/q3-disp118.txt` (70 rows).

- Start. The block's constructor `R1613` stores 0 in all 100 dwords (`L22865..L22866`).
- Console. The arm `L00397` flips dword 0 (turn tracing) between 0 and 1; the arm `L00396` flips dword 1 (script
  tracing). They are the letters D and T, behind the privilege byte that the chat text `#Chicken` raises (`AI-378`).
- LOAD. The restore calls `R1491` on the block (`L08040`, `L08705`), which moves 0x190 bytes and in the load
  direction reads them from the archive (`L22867..L22868`). It tests nothing. A file saved with a trace dword set
  therefore starts with tracing on, without the console; so the console is not the only switch.
- Readers. Of the 70 instructions with displacement `+0x118`, those on the server object are the constructor, the
  teardown, the transfer, the two toggles and four gates: `L08527` and `L00395` on dword 0, `L08712` and `L00394`
  on dword 1 (`SAV-791`, `SAV-647`). None of them forms an index above 1.

**Confidence.** High for the start value, the two toggles and the copy on LOAD. Medium for "no read of dwords 2 to 99" and
for the two switches being all: a pointer to the block kept elsewhere, or formed without the displacement, is outside
the census.

**Unknown.** Whether a shipped or player save carries a nonzero dword there; no save was read.

**Extends.** `SAV-647`, `SAV-790`, `SAV-791`.

### TRIG-217

Windows `evidence/nav/r6-rom1/q10-maploadhead.txt`, `evidence/nav/r3-rom1/q10-*.txt`, `evidence/nav/r1-rom1/q10-mapload.txt`,
`evidence/nav/r4-rom1/q10-gridtail.txt`, `evidence/nav/r6-rom1/q10-gridcalls.txt`, `evidence/nav/r8-rom1/q10-gridend.txt`; accesses through the map pointer in
`evidence/data/maptaint.tsv` (`maptaint.py`, 30 rows).

- `R0128` constructs the map from the file with `R0478` (`L02288`), keeps it in the local at `ebp-0x10` and calls
  the binder `R0067` at `L00959`. Between the two it reads map `+0x14`, `+0x8c`, `+0xd4`, `+0x94` and `+0x28`.
- It passes the map to four routines before the binder. `R0423` uses `+0x28`, `R0489` uses `+0x304`, `R0151` uses
  `+0x318`; `R0118`, read to its end, hands it to the grid
  builder `R0278` (`L08344`), which reads `+0`, `+4`, `+0xc`, `+0x10` and `+0x14`.
- So the lists reach the binder as the file reader left them, in file order (`TRIG-BINDORDER-101`). The first node below
  opcode `0x10002` that is built holds subscript 0: 60.alm opcode 16 (unit 70 off the map), 81.alm opcode 10 (diplomacy
  of players 2 and 1 to 0), 90.alm opcode 2 (message 1), 120.alm opcode 16 (unit 150 off the map), 130.alm opcode 4
  (win), 131.alm a Move of group 4 to (14,15), 151.alm stand ground for group 1 (`MISSION-119`).
- What these nodes name (`evidence/data/firstnodes-ru.tsv`, `campaignbind -nodes`; the EN table is identical). 60.alm: unit
  70, one placement record. 120.alm: unit 150, one. 131.alm: group 4, one unit record. 151.alm: group 1, six. 90.alm and
  130.alm: no unit, group or player. On a fresh load each is built if its record is placed (`TRIG-BIND-010`).
- 81.alm: the three parameters 2, 1 and 0 have the plain integer type 1, not the player type 3. The binder resolves
  nothing for them, so this node is built without any player record (Medium, by the rule of `TRIG-BIND-010`).

**Confidence.** High for the calls, their arguments and the offsets in the listed bodies. Medium for the whole: the
tracking follows registers in listing order, and an access through another alias of the map would not show.

**Unknown.** The first built node at the second binding, after a LOAD, when unit 70 or unit 150 is already gone. Run: the
EN original on 60.alm, let the script remove unit 70, SAVE, LOAD, and log the action-id map of `R0067`.

**Amends.** `MISSION-119`: the first node of 81.alm does not depend on a player record.

**Extends.** `TRIG-BINDORDER-101` (its Medium on a list writer before the binding), `TRIG-SUBZERO-102`.

## Conditions admitted to the check list

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-251 | The compiled check list holds only built conditions: opcode below 0x10002, every type 2, 3, 4 or 9 parameter resolved. One with an unresolved parameter is reported, gets register 0 and no entry; an unhandled opcode is not refused. | High / Medium | ✔ promoted | [EXP-0754](../experiments/EXP-0754-rom1-editor-2/) |

### TRIG-251

Population: `rom.exe` (one image, EN and RU), static; the condition pass of `R0067` read whole (`L08637`..`L23986`, windows `q6-*`) and its parameter jump table `L15955`.

1. For each authored condition the pass sets a flag to 1 and visits ten parameter slots by type. Types 5, 6, 7 and every type outside 2..9 copy the value; type 8 adds 0xe18; none of them can fail. Types 2, 3 and 4 look an object up (`R0421`, `L00177`, `R0507`) and type 9 looks a building up by its id in the map `[ebp-0x5c]`, which is filled from the structure list (`L23987`..`L23988`; `TRIG-M100-095`) and whose miss reports "Can't resolve building %d."; a zero result clears the flag.
2. Flag 1: the record is appended to the session check list (`L13856`) and the register counter rises. Flag 0: the node's map entry becomes 0, a message is reported (`R0422`), nothing is appended and the counter stays.
3. Opcode 0x10002 stores its value into the session register and raises the counter without an entry. A larger opcode does neither and is not reported; its id keeps the register the next condition takes (`TRIG-BINDORDER-101`).
4. The opcode itself is not checked in this pass. A node with an opcode no check arm handles and resolvable parameters is therefore in the list.
5. The builder has two direct callers, `L01841` and `L00959`. The map editor compiles no such list; it keeps every node (`ALM-SAVE-252`).

**Confidence.** High for items 1 to 4: the pass was read whole, and the alternative of one entry per authored node is excluded by the branch at `L23989`. Medium for item 5's second half, which rests on the editor's load and save paths.

**Extends.** `TRIG-BINDORDER-101` (its build rule for conditions, given there without the parameter types).

## Checks 5 and 18, trigger areas and parameter fields of the editor

Static reads of `rom.exe` (`TRIG-239`) and of the EN `Map Editor.exe` (`TRIG-240`, `TRIG-241`). Windows are files of the experiment's `evidence/nav`.

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-239 | Checks 5 and 18 read no relation word, player or roster slot: each compares only the bound unit's state `+0x54` with 0x10. Check 5 writes 0 or 1; check 18 adds one to the lose counter. No party side enters them. | High | ● active (branch candidate) | [EXP-0748](../experiments/EXP-0748-rom1-editor-1/EXP-0748.md) |
| TRIG-240 | The EN editor has no tool found that draws or writes a trigger area (Medium): box and circle bounds are cell numbers in the check's parameter fields, X and Y prefilled from the cell clicked with the trigger tool. | High / Medium | ● active (branch candidate) | [EXP-0748](../experiments/EXP-0748-rom1-editor-1/EXP-0748.md) |
| TRIG-241 | EN editor script parameters: picking a catalogue entry fills number fields with its defaults, replaced by the clicked object's group (type 2) or id (4, 9) or cell x (5), y (6). No target list or target opening was found (Medium). | High / Medium | ● active (branch candidate) | [EXP-0748](../experiments/EXP-0748-rom1-editor-1/EXP-0748.md) |

### TRIG-239

Windows `q1-*` of the plan `g1-game` (`rom.exe`); the question assumed that both checks evaluate the party's side.

- The evaluator `R0433` jumps through the table `L12295` by opcode - 1. Entry 5 is `L23990`; entry 18 is `L23991`, which calls `R1288`.
- Check 5: `[check+0x30]` is the bound unit. State `+0x54` equal to 0x10 writes 0 to the check's result, anything else 1 (`L21404..L21408`).
- Check 18: the same compare; when equal it increments `session+0xb3b4` and writes no slot (`L23992..L06661`). Both bodies are read to
  their end.
- The relation bytes at `session+0xa9c4` are read by check 10, `R1085`: `[first * 50 + second + 0xa9c4] & 3` into the slot
  (`TRIG-DIPLO-020`). In a displacement census of 35 hits the only other hits in `R0433..L23993` are the four in instant
  processing, `R0262`.
- So the relation words of the type-5 record (`ALM-GRP-041`) select no side for checks 5 and 18; the unit the author names does.

**Confidence.** High: both arms are read whole.

**Extends.** `TRIG-CHECKGEOM-130`, `TRIG-DIPLO-020`.

### TRIG-240

Windows `q2-*` and `q6-pass-*` of the plan `e1-editor`; census `q2-tool-writers`.

- The tool word `[L14535]` gets the constants 0x8007, 0x8008, 0x8009, 0x8025, 0x8028, 0x8032, 0x8043, 0x804a, 0x8053 and 0xe125, or a saved earlier value. The
  trigger tool is 0x8053.
- Its left click opens the Trigger Manager and passes the clicked cell x and y, the object id and its group, each 0 without an object
  (`L15522..`). The manager hands them to the Instance and Check manager dialogs, which offer them as parameter values (`TRIG-241`).
- Tool 0x8032 stores two clicked cells as an ordered rectangle in the view, `+0x70..+0x7c` (`L15519..L23994`). It writes no check; copy, cut and
  paste use the rectangle.
- The cell painter marks the two selection corner cells and the cells of type-9 entries, in one colour for kinds 0 to 3 and one each for 4 and 8 (`L23995..L23996`). No area of a
  check is painted in the code read.
- Units and comparison come from the game: check 2 is true inside `p0 <= x <= p2`, `p1 <= y <= p3` in cells (`TRIG-CHECKGEOM-130`), and the
  circle of check 3 compares the cell distance of `TRIG-DIST-014` with its radius. The editor compares nothing.

**Confidence.** High for the tool values, the two click handlers and the passed values. Medium for "no tool": the bodies of the minimap and
of the tools 0x8007, 0x8008 and 0x8025 were not read for this.

**Extends.** `TRIG-EDITTRIG-117`.

### TRIG-241

Windows `q6-*` of the plan `e1-editor`; the instance and the check dialog have parallel code.

- On a new selection of the operation list the dialog copies the entry's ten parameter names, types and default values (`L23997..L23998`) and
  prints each default into a text field.
- Then by type: 2 prints the clicked object's group, 4 and 9 its id, 5 the clicked cell x, 6 the clicked cell y (`L23999..L24000`; checks
  `L24001..L24002`). The clicked values are 0 when no object was under the click. Types 1, 3, 7 and 8 keep the default.
- The field is text; its number is converted when the node is stored (`TRIG-EDITITEM-126`). No name of a unit, player or item is
  looked up in these handlers.
- Validate walks all nodes. For types 4 and 9 with a value below 10000 it searches the map's objects by id and reports each missing one,
  then the number of errors (`L15644`, `L15645`). It does not change a node and does not open the object. Types 2, 3 and 8 are not
  validated.
- The addresses the question names are routines of `rom.exe` (`ALM-360`).

**Confidence.** High for the prefill and Validate instructions. Medium for the absence of a record picker: the message maps of the two dialogs were
not read whole here.

**Extends.** `TRIG-EDITITEM-126`, `TRIG-EDITTRIG-117`.

## Ordinal 10006, the Healer trigger and a missing key at the binding (EXP-0740)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-227 | In 151.alm ordinal 10006 is the first named male mage with face 4 in the player's flat list, quest NPC or not; the registry is read only if the list has none. No shipped party holds a rival to the NPC (Medium). | High / Medium | ✔ promoted | [EXP-0740](../experiments/EXP-0740-rom1-campaign-2/EXP-0740.md) |
| TRIG-228 | The first built action of 30.alm below `0x10002` is id 2, message 4 (Medium). If nobody resolves 10002, the Healer trigger sends message 16, runs opcode 13 on 10001 with item 6, sends message 4 and wins, in slot order. | High / Medium | ✔ promoted | [EXP-0740](../experiments/EXP-0740-rom1-campaign-2/EXP-0740.md) |
| TRIG-229 | The script binder reads 0 for an id on none of three lists (world, dead, a Player's), so a unit gone from them looks like an id never placed. A dead or withdrawn actor still on one of them resolves as a live one does. | High / Medium | ✔ promoted | [EXP-0740](../experiments/EXP-0740-rom1-campaign-2/EXP-0740.md) |

### TRIG-227

Data `evidence/data/heroes-*.tsv` (`campaignbind -heroes`) and `mapordinals-*.txt`, both roots; the rule is `TRIG-HEROORD-075`.

- With a rival. The scan tests name length, then sex, class bit and face. A rival who stands earlier in the flat list than the
  NPC is taken; the NPC joined in mission 140 is appended behind the members present (`PARTY-060`). The registry walk does
  not start after a list match.
- What the binding feeds in 151.alm: actions 42 to 46 (opcode 13) and checks 6 to 10 (opcode `0x11`) and 11 (opcode 7). With a
  rival they all act on and test the rival.
- Shipped data. One of the 215 Humans rows gives a male mage with face 4, row 43, the row of `npc26`. In the 28 campaign maps
  only unit 443 of 140.alm is such a named placement. The four primaries (rows 26 to 29) have faces 5, 1, 3 and 1 and their
  later variants (rows 30 to 41) the same.
- A hired unit has no name and is skipped (`PARTY-060`).
- If the NPC is absent, no placement of 151.alm matches either: its two named ones are unit 205, a non-mage with face 18, and unit
  589, a mage with face 5. The ordinal is 0 and the eleven nodes are not built (`TRIG-HEROFAIL-078`).

**Confidence.** High for the order of the walks, cited from an emulated reading, and for the row and node counts. Medium that no
shipped party has a rival: a face written by another route, such as an edited save or a network character, was not searched.

**Extends.** `TRIG-HEROORD-075`, `TRIG-HEROTPL-076`, `HERO-JOIN-120`.

### TRIG-228

Windows `evidence/nav/r3-rom1/q4-*.txt`; dump `evidence/data/mis30.txt` (`tools/mis30 -mode dump -anon`, both roots).

- File order. Action id 1 has opcode `0x10002` and takes no subscript. Id 2 (opcode 2, message 4) names no record, so it is always
  built and holds subscript 0.
- Binder. The loop `L23511..L23512` walks the four action slots 0 to 3, skips id 0, maps the id through `R2053` and appends
  the subscript at the tail (`R2177`).
- Runner. `R0428` runs a pattern's list from head to tail (`L21889..L13804`). It works on
  a copy of the pattern; `L23513` copies the action list head to tail (`L23514..L23515`,
  `evidence/nav/r9-rom1/q4-copy.txt`). The slots therefore run in file order.
- Healer trigger: slots id 8, 13, 14, 10. Its check is the distance of 10001 to unit 56, at most 3; it runs once.
- With 10002 unresolved id 14 is not built; its slot runs subscript 0. The run is message 16, opcode 13 on 10001 with item 6,
  message 4, win. No slot is lost and the win stands.
- With 10002 resolved the third step is opcode 13 on 10002 with item 6.

**Confidence.** High for the file content, the slot loop, the append, the copy and the runner. Medium that subscript 0 is the first
node of the file: nothing found writes the node lists before the binding (`TRIG-217`).

**Extends.** `MISSION-118` (its Medium on the slot order), `TRIG-BINDORDER-101`, `TRIG-217`.

### TRIG-229

Windows `evidence/nav/r3-rom1/q10-*.txt`.

- Lookup. `R0507` takes an id below `0x2711` through `R0968`, which finds the key or inserts it. A new node comes from
  `L17590`; `L09081` clears its value with a zero fill (`L02418`). So a miss is 0, and the caller writes the same log text
  for every miss below `0x2711`; a hero ordinal has its own text (`TRIG-HEROFAIL-078`).
- Map. `L23516..L23517` fills it from three populations: the world list, the dead list and the `+0x20` list of each Player. The key
  is `actor+0x08` and the last writer of a key wins. No health, stage, owner or placement is tested.
- So a unit removed by the script or dead resolves as long as one of the lists holds it. An actor on none of them gives 0,
  as an id that the map never placed.
- At a LOAD the lists come from the save, so the binding differs from the first one exactly where the lists do. Nothing marks the
  difference: a node that is not built leaves only the same log line.

**Confidence.** High for the lookup, the zero and the fill. Medium that an actor withdrawn by opcode 16 stays on a list until a
SAVE; its list moves were not read here.

**Unknown.** Which lists hold unit 70 of 60.alm after its removal, a SAVE and a LOAD. Run: the EN original as in `TRIG-217`, logging
the action-id map of `R0067`.

**Extends.** `SAV-1074` (its Unknown on a missing key), `TRIG-BIND-010`, `TRIG-HEROFAIL-078`.

## The fire-once word at the binder (EXP-0761)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-263 | ROM1: the binder copies a trigger's fire-once word inside the loop over its three condition pairs, once for each pair whose two ids are both nonzero. A trigger with no such pair keeps 0 there and would repeat. | High | ✔ promoted | [EXP-0761](../experiments/EXP-0761-rom1-orders-2/EXP-0761.md) |

### TRIG-263

Windows `evidence/nav/r2-rom1/q5-*.txt`.

- `R0067` skips a trigger whose first id `+0x80` is 0 (`L12497`).
- The pattern constructor `L24331` clears the six dwords of the new pattern. The loop over pair 0..2 starts at `L24332` and ends at `L24333`.
- A pair with a zero id at `+0x80+8i` or `+0x84+8i` goes to the loop's end (`L12498`, `L12499`). For the others the body stores `trigger+0xb4` in pattern
  `+8` (`L12318..L24334`), then the pair's compare code, then appends the pair. The same word is stored each time, so the place does
  not matter for a trigger with one full pair.
- Case that differs: first id nonzero, but no pair with both ids. The word is lost and stays 0. The pattern then has no condition.
- The consumer `R0428` tests pattern `+8` before the latch (`L12321`).

**Confidence.** High: the loop, the constructor and the consumer's test are read.

**Unknown.** Whether a shipped map has a trigger of that case; the maps were not searched.

**Extends.** `TRIG-FIRE-007`, `ALM-TRIGREAD-233`.

## Trace lines, a deleted Group in a node, names that resolve to nothing (EXP-0763)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-275 | ROM1: the D flag prints the time of each turn and the line for an unknown instant; the T flag prints each trigger that fires and each instant. All four lines go to the players as message 0x91. No file and no debug output was found. | High / Medium | ✔ promoted | [EXP-0763](../experiments/EXP-0763-rom1-orders-3/EXP-0763.md) |
| TRIG-276 | ROM1: a node keeps a deleted Group's pointer; the deleting routines read neither clear nor renew it before LOAD (Medium; writers not counted). Its order uses freed memory (Medium). Removal and SAVE leave a computer's empty Group. | High / Medium | ✔ promoted | [EXP-0763](../experiments/EXP-0763-rom1-orders-3/EXP-0763.md) |
| TRIG-277 | ROM1: a name that resolves to nothing does not stop the trigger binder. It goes on to the other names of the record and stores the activity mark of each Group it finds. Then the record is left out with a message; the marks stay. | High / Medium | ✔ promoted | [EXP-0763](../experiments/EXP-0763-rom1-orders-3/EXP-0763.md) |

### TRIG-275

Windows and strings `evidence/nav/r4/q8-*.txt`; census `r4/c-q8-send.txt`.

| Line | Flag | When |
|---|---|---|
| `Stats: last turn - %d, average: %d.` | `+0`, D | at the end of each world tick (`L08493`); the average is the sum by the pass count `+0xa4c` |
| `Script: Trigger %d ( %d ifs, %d instants ).` | `+4`, T | when a trigger fires, before its instants (`L08495`) |
| `Script: Instant %d ( type: %d ).` | `+4`, T | at the start of each instant (`L08496`) |
| `Script: Bad instant %d.` | `+0`, D | for an instant type with no arm (`L08494`) |

- Each line goes to `R0443` with a null Player. It fills record 0x91 and gives it to the sender `R0217`.
- The client draws the text on the map screen for 10000 ms (`TEXT-206`).
- The bad-instant line follows the D flag, not the script flag.

**Confidence.** High for the four texts, tests and calls. Medium for "no file": the sender's body was not searched for a log.

**Unknown.** Nothing the question asks.

**Extends.** `SAV-647`, `AI-1322`, `TRIG-216`.

### TRIG-276

Windows `evidence/nav/r4/q11-*.txt`, `r5/q11-arm2.txt`; census `r4/c-q11-delete.txt`.

- Deletion. `R1582` unlinks the Group and frees it through `R2060`. The destructor `R2061` frees the members, the AI block and the lists. It does not
  reach the script tables.
- Who deletes in play: the prune of a player command `R0196`, the actor removal `R2059`, SAVE `R0804` and the join `R0065`. The removal and SAVE do it only for a
  Player with `+0x28` 0, a human one (`L12374`). The actor removal and SAVE leave a computer Player's empty Group. The binder (`L16013`) and `R2284`
  (`L16014`) also call the deletion; neither was read here (`AI-1111`, `AI-1402`).
- Use. The Group command arms load node `+0x34` and pass it on or read Group `+0x3c` and `+0xc` at once. None tests it for null or for being alive
  (`R0156..L24370`).
- Rebinding. The binder `R0067` fills the pointers at mission start and at LOAD (`SAV-1810`). After a LOAD the id finds another Group with the same number, or
  none; then the record is left out with a message.

**Confidence.** High for the deletion and the arms. Medium for the outcome: what the freed block holds depends on the heap, and no reader outside the arms was followed.

**Unknown.** Whether a shipped map orders a Group of a human Player that can become empty.

**Extends.** `AI-366`, `SAV-1251`, `SAV-GRPCMD-578`, `SAV-1810`, `TRIG-REAP-017`.

### TRIG-277

Windows `evidence/nav/r4/q21-*.txt`.

- First pass. `[ebp-0x11c]` is set to 1 for each record. Each name of kind 2, 3, 4 or 9 that resolves to 0 sets it to 0 and the loop over the ten
  names goes on.
- Marks. After each Group or unit name the pass stores 1 at Group-AI `+0x48` of the first resolved reference, or of the second when the first is empty
  (`AI-1410`). The local is not read there.
- End. Only `L13793` reads it. With 1 the record gets its number and opcode. Otherwise a message is built (`L24451`) and the subscript is not raised,
  so the next record writes over the same place.
- Second pass (conditions). It works in the same way with its own local. A condition left out gets register 0.

**Confidence.** High for the first pass. Medium for the second: it was read in the function index, not in a window.

**Unknown.** Nothing the question asks.

**Extends.** `AI-452`, `AI-1410`, `TRIG-BINDORDER-101`.

## Units that triggers take off the field (EXP-0766)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-287 | ROM1 campaign: triggers of nine maps (60, 70, 80, 90, 120, 131, 140, 141, 150) take 125 units off the field; each stays in the client's drawable map (Medium). All but three units of 60.alm have a trigger that returns them. | High / Medium | ✔ promoted | [EXP-0766](../experiments/EXP-0766-rom1-route-leftovers/) |

### TRIG-287

Tables `evidence/census/offmap.txt` (every node) and `evidence/census/offmap-units.txt` (every unit), `corpus.py`; both install roots, equal. Population: the 28 maps of
`scenario.res`. Numbers of triggers and actions are positions and ids in the map file.

| Map | Trigger | Units taken off | Returned by trigger |
|---|---|---|---|
| 60.alm | 1 | 70, 120 | 3, 2 |
| 60.alm | 10 | 168, 169, 170 | 16, 17, 18, at the cell of 116, 115, 119 |
| 60.alm | 16, 17, 18 | 116, 115, 119 (instant 18) | none |
| 70.alm | 4 | 98, 124 | 3, 2 |
| 80.alm | 3 | 136 | 4 |
| 90.alm | 1 | 88, 133 | 2, 3 |
| 90.alm | 10 | groups 115 (42 to 49) and 116 (50, 56, 60, 66, 67, 68) | 12, 11 |
| 120.alm | 1 | group 13 (162, 165, 166, 168 to 171) | 0 |
| 131.alm | 18 | 325, 326, 327, 537 | 10, 10, 10, 21 or 23 |
| 131.alm | 19 | 324 | 10 |
| 140.alm | 11 | group 30 (47, 48, 51, 71, 72, 73) | 9 |
| 141.alm | 2 | 106 | 5 |
| 150.alm | 26 | 188 and groups 19 (24 units), 1 (20), 20 (4) | 15, 0, 2, 3 |
| 150.alm | 27 | groups 29 (3), 15 (9), 7 (16), 31 (2) | 5, 7, 9, 10 |

- Nodes with no trigger, without effect: instant 16 for units 115, 116, 119 on 60.alm, 39 on 70, 35 on 80, 59 on 91 and 150 to 155 on 120.
- No unit of the table belongs to slot 1, and no trigger hands one to another Player. So the owner's client, for which message 0x74 clears the bit at once (`UNIT-712`), is
  never the human player's own in a single-player game.
- The members of a group are those of the map file. A member that has died or joined another Group before the trigger is not taken off.
- The client keeps the drawable with `+0x18c` bit 0x80 set: lower plane (`ANIM-330`), no minimap mark (`ANIM-157`).

**Confidence.** High for the nodes, triggers and units; the node counts equal `TRIG-OFFMAP-041` (29, of them 17 in triggers) and `TRIG-MAPGROUP-043` (3 and 11). Medium for "stays in the
drawable map": it rests on `UNIT-712`, and no census of removals was made. Whether a trigger's conditions can be met was not judged.

**Unknown.** Nothing the question asks.

**Extends.** `UNIT-712`, `TRIG-OFFMAP-041`, `TRIG-RETURN-042`, `TRIG-MAPGROUP-043`.

## A second script loader with no call found (EXP-0771)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-291 | ROM1 has a loader of mission variables from `World\Mission\scr_<name>.reg` (`R1471`). No direct call or stored pointer to it was found (Medium: computed addresses) and neither install holds such a file; no start was found that runs it. | High / Medium | ● active | [EXP-0771](../experiments/EXP-0771-mission-screen/) |
| TRIG-292 | ROM1 `L24684` numbers Players, Groups and Units from 1 in list order and files them in three hash tables. A script line names each by one byte per part. Only the uncalled loader `R1471` uses them (Medium). | High / Medium | ● active (amended) | [EXP-0771](../experiments/EXP-0771-mission-screen/), [EXP-0806](../experiments/EXP-0806-families-b/) |

### TRIG-291

Windows `evidence/nav/q7-*.txt`; file names `evidence/scan/scr-names-ru.tsv`, `scr-names-en.tsv`.

- Callers. `R1471` has no direct call and its address stands in no dword of the image. `L24685` has one direct call, inside `R1471` (`L24686`).
- What it would do. It builds the three tables of `TRIG-292`, takes the map name up to the first dot and opens `World\Mission\scr_<name>.reg`. It reads the lines of the
  checks, the instants and the patterns, then the variables last, and frees the tables.
- The variables. `L24685` reads the integer arrays Variable and Value. When one is missing or their lengths differ, it stores nothing. Otherwise each value goes to
  `[this+0xbd34+4*Variable]`. The number is not compared with 100, so a larger one would write past the slots of `TRIG-STORE-002`.
- Files. In the top-directory files of both installs (.res, .alm, .lm, .exe, .ini, .reg) the four letters occur twice, in picture data of `graphics.res`; `rom.exe` holds the format
  string once.
- So (Medium, as the reach above) the presets of a start are those of the map's own nodes (`TRIG-COND-003`, `SAV-651`). A LOAD restores the slots from the save.

**Confidence.** High for the body, the missing bound and the file search. Medium that nothing reaches it: calls are the decoded direct ones and pointers are whole dwords; a computed
address was not excluded.

**Unknown.** Nothing the question asks.

**Extends.** `TRIG-COND-003`, `TRIG-STORE-002`, `SAV-651`, `RES-DIR-037`.

### TRIG-292

Windows `evidence/nav/q9-*.txt`.

| Table | Entry | Key |
|---|---|---|
| `+0xbcec` | Player | player |
| `+0xbcd0` | Group | player x 256 + group |
| `+0xbcb4` | Unit | player x 65536 + group x 256 + unit |

- Numbers. Each part counts from 1 in list order: Players in the list `+0xbd1c`, Groups in `Player+0x24`, Units in their Group.
- Width. The builder adds the counts without a bound. A Group with more than 255 units carries into the group part and shares keys with the next Group.
- Lookup. The bucket is the key divided by 16, modulo the bucket count; the key is compared whole. A missing entry returns 0.
- Users. The direct calls of the lookups are in the line readers of the checks (`R0396`) and of the instants (`R0397`), and in the builder. The line readers are called from
  `R1471`, which has no call found (`TRIG-291`).
- A missing subject. A check with a missing unit, Group or Player prints "SCRIPT: Cannot retrieve ..." and is dropped. An instant is dropped without a line when its first subject is
  missing and prints the line for its second.
- A map's own script does not use these numbers: the map loader binds its nodes by the ids in the map (`TRIG-BIND-063`).

**Confidence.** High for the keys, the count, the missing bound and the lookup. Medium that nothing live uses the tables (direct calls and whole dwords only).

**Unknown.** Nothing the question asks.

**Extends.** `TRIG-BIND-063`.

**Amended.** ROM1 RU and EN, High for the listed instructions. The three lookups write the bucket index before checking for an absent bucket array. Each uses the full key at node+8. The builder passes +bcb4, +bcd0 and +bcec to the unit, group and player paths respectively.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27694` | Unit lookup, return node or zero. | call L27695 |
| `L27696` | Group find or insert. Allocate missing buckets and take a pooled node on miss, prepend with key +8 and zero value +c. Return address of +c. | call L27697 |
| `L27698` | Group lookup, return node or zero. | call L27699 |
| `L27700` | Player lookup, return node or zero. | call L27701 |
| `L27702` | Unit buckets. Free +4 if present. Allocate and clear count dwords only on request. Store count +8 either way. | call L27703 |
| `L27704` | Unit pool. Refill empty +10 via R0540 with +18 nodes of size 10 hex. Pop one, increment +c, zero node +8 and +c. | call L27705 |
| `L27706` | Player buckets, same conditional allocation and count update as the unit path. | call L27707 |
| `L27708` | Player pool, same refill, pop, count and two cleared fields as the unit path. | call L27709 |

## The number of script passes in a condition (EXP-0773)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-297 | EN map editor: none of its 22 condition entries names the number of script passes. The count is variable 93 through "Return value of variable", with no limit on the number (Medium: field conversion not read); the one choice is Run Once. | High / Medium | ✔ promoted | [EXP-0773](../experiments/EXP-0773-left-rows-1/) |

### TRIG-297

Windows `evidence/nav/r2-rom1/q11-*.txt`; list `evidence/editor/checks.txt`, made from the editor's `Description Checks.ini` (SHA-256
`87386a9eda9e5b1c62e982be3dea999ac319dca94546df4ae61d0dfeb45699d8`; the Russian install has no such file).

- The editor's condition list is this file (`TRIG-EDITITEM-126`). It has 22 entries. None speaks of passes, repeats or time.
- The game raises register 93 by 1 at the start of every script pass, before the conditions are read (`L08514..L01869`, `SAV-650`). The first pass
  of a mission sees 1.
- Entry 19, "Return value of variable", copies the register whose number is typed (`R2052`). The game does not bound the number, and the editor's
  entry has type `int` with no range. So number 93 gives the count of passes, and a constant beside it gives the limit.
- The trigger dialog has the box Run Once (`TRIG-EDITTRIG-117`) and no field for a count.
- A map with 94 or more conditions loses the count, because condition results use the registers from 0 up (`MISSION-SLOT-008`).

**Confidence.** High for the list, the counter and the copy. Medium that the typed number has no limit: the conversion of the field is not read.

**Unknown.** Whether an installed map uses variable 93.

**Extends.** `SAV-650`, `TRIG-EDITITEM-126`, `MISSION-SLOT-008`.

## Unread routines of the world, second part (EXP-0782)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-309 | ROM1: when a map gives one number to two units, players, groups or structures, its script uses the last one entered (Medium which structure is last: the order of their list was not read). Items have no number. | High / Medium | ● active (branch candidate, amended) | [EXP-0782](../experiments/EXP-0782-unread-world-b/), [EXP-0816](../experiments/EXP-0816-last-unknowns-1/EXP-0816.md) |

### TRIG-309

Windows `q13-*`.

- **Rule.** The binder `R0067` makes one table for each kind. Each store goes through a routine that finds the key or makes it, and then writes the object. So a second object with the number replaces the first.

  | Kind | Key | Order of entry |
  |---|---|---|
  | structure | `+8` | the list of structures from its head |
  | unit | `+8` | the units on the map, the list of the dead, then the own list of each player (`UNIT-BIND-131`) |
  | player | `+8` | the list of players from its head |
  | group | `+0x1c` | the groups of each player in turn (`AI-366`) |

- **Items.** No table of items is made. The script names an item by its code.
- **A number with nothing.** The lookup gives no object and one line goes to the log: "Can't resolve unit", "player", "building" and the like with the number.
- **The spells of structures.** `R0461`, which gives units and structures the spells and loot of the map, makes its own two tables: the units on the map, and the structures. The last one entered wins there too, but the
  dead and the units off the map are not in it.
- **The byte-key tables.** `L25044` serves two more tables of the binder. They count the living and the other units of a group by kind for an outpost's stock; no script number is in them.

**Confidence.** High for the stores and the order of the three passes. Medium for the order inside the list of structures: its writer was not read.

**Unknown.** Whether a shipped map has such a pair of players.

**Extends.** `UNIT-BIND-131`, `AI-366`.

**Amended.** `TRIG-315` reads the writer of the list of structures: new ones go to its end in the order of the type-4 records, so at the load of the map the last record of the file wins. High for the order.

**Amended.** EXP-0816. No structure number stands twice in any installed map (34 maps RU, 38 EN), so the rule is never put to use for structures. What can join their list later is `TRIG-462`.

## Ten named questions about the first game (EXP-0784)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-315 | ROM1 binds the last structure with a number in list order. SAVE and LOAD preserve list order. Rebinding keeps the winner for unchanged keys and membership. | High / Medium | ● active (amended, branch candidate) | [EXP-0784](../experiments/EXP-0784-last-rows-rom1/), [EXP-0807](../experiments/EXP-0807-gaps-fight/EXP-0807.md), [EXP-0816](../experiments/EXP-0816-last-unknowns-1/EXP-0816.md) |

### TRIG-315

Windows `q1-*` of `evidence/windows.tsv`.

- **File to array.** The map reader `R0478` reads each type-4 record and puts it at the end of the array at map `+0x304` (`L25091`).
- **Array to list.** The map load `R0128` calls `R0489` (site `L09682`). It goes through that array from index 0 upwards, makes a Shop or a Building for each record, stores the record's number at `+8`
  (`L14613`) and gives it to the list `[world+0x24]` through `R1337`. The insert `L18982` links the new node behind the old last one; only an empty list takes it as its head.
- **Binder.** `R0067` is called later in the same load (`L00959`). It takes the head of that list, steps by the link to the next, finds or makes the key `+8` in its table and writes the object over what stood there.
- **Result.** The walk is the order of the records. At the load of the map, of several records with one number the last wins. Shops and Buildings share the list and the rule.
- **Later entries.** They are appended after the walk (`L25092` to `L25093`) and do not enter that table at a map load. The outposts the binder makes itself (`L17016`), those of a multiplayer map (`R1603`) and structures of a mission `.ini` (`L17018`) go to the same end after the records of the map.
- **LOAD.** The restore of a SAVE calls the binder too (`L01841`), over the list the SAVE gives back. Structures added after the map load can be among them.

**Confidence.** High for the order, the end and the overwrite. Medium that nothing takes a structure out of the list between the two calls: the routines between them were read for calls on this list only.

**Amends.** `TRIG-309`: the order inside the list of structures.

**Amended.** EXP-0807. High for list order through R1591. STORE follows next links from the head, LOAD appends in file order. Medium for rebinding with preserved numbers. The same last duplicate wins unless the list or keys changed. A later appended duplicate can enter the new walk.

**Amended.** EXP-0816. No installed map holds two structures with one number. Between the two walks of the binder nothing takes one structure out: the list's class has an insert (`L18982`), a routine that empties it whole (`L19112`), called at its end and before a LOAD fills it, and no routine that releases a single node. The release of one node that stands next to them, `L25344`, has one caller, `L28010`, which belongs to another list (`evidence/census.txt`). This replaces the Medium of the Confidence paragraph: High. Medium remains for the numbers: later writers of the field `+8` were not counted. `TRIG-462` names what can join.

## Unread routines at L02478 to L15278 (EXP-0787)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-328 | ROM1: no register, mark, counter, list or table of a mission's script reaches the next mission. The mission end deletes the whole script object, and the map loader makes a new one whose registers, marks, counters and lists start empty. | High | ● active (branch candidate) | [EXP-0787](../experiments/EXP-0787-unread-e/) |

### TRIG-328

Windows `q7-*` of `evidence/windows.tsv`; census `q7-callers`.

- **End.** Both ends of play, `R0826` and `R1540`, delete the object at `[L00004]` (`L18968`, destructor `R0298`) and store 0 in the pointer. No other routine calls `L18968`.
- **Destructor.** It deletes the list of checks (`L25736`), the array of instants (`L25737`) and the list of triggers (`L25738`, with the two lists each trigger has) through their slot `+4`. Then it frees the tables of units, groups and players
  (`L25739`, `L25740`, `L25741`), the array of groups (`L25742`) and two lists of units, these without the units.
- **Start.** The map loader `R0128` builds a new object (`R0077`). `R1289` clears the 100 registers, the 1000 marks and the outcome counters and makes three empty lists.
- **What does carry over** lies outside the script: the kept party (`PARTY-ENDCULL-026`) and the campaign's own state.
- `L25743` has no caller.

**Confidence.** High: one pointer, two places that delete the object, two that make one (the other is the reader of a save), all read to their ends.

**Unknown.** Nothing the question asks.

**Extends.** `TRIG-STORE-002`, `MISSION-LATCH-014`, `SAV-2007`.

## Unread routines at L02478 to L15278, second part (EXP-0789)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-338 | ROM1: in the text file of a mission (`<n>.ini`) the later of two sections of one name replaces the earlier whole, and the first of two equal keys counts. Sections stay for later missions of the session until one of the same name comes. | High | ● active (branch candidate) | [EXP-0789](../experiments/EXP-0789-unread-g/) |
| TRIG-339 | ROM1: a map condition or action becomes a fixed record without a name, with ten typed parameters; one naming a missing unit, group, player or building is not built. A trigger whose first condition number is 0 is dropped. | High / Medium | ● active (branch candidate) | [EXP-0789](../experiments/EXP-0789-unread-g/) |
| TRIG-340 | ROM1: numbers of units, groups, players and structures in a script become pointers once, when the map or a save is loaded. The tables for it are locals and are gone after the load; later no number is looked up (Medium). | High / Medium | ● active (branch candidate) | [EXP-0789](../experiments/EXP-0789-unread-g/) |

### TRIG-338

Windows `q6-*`; census `q6-callers`. The game ships no such file (`TRIG-INI-012`); this says what a file added by hand does.
The two rules repeat `MISSION-222`; new here is the lifetime of the sections.

- **Lines.** The reader `R0966` skips lines shorter than 2 characters and, inside a section, lines that begin with `;`. A line that begins with `[` opens a section; its name is the line without the first and the last character. All lines before the
  first section are skipped. Every other line is added to the section as it is.
- **Two sections of one name.** The store `L09069` puts the new section in the place of the old one under the name. The entries are not joined. The old one stays in memory with no pointer to it.
- **Two equal keys.** The lookup of one value (`R0168`) goes through the entries from the first and returns the first one that begins with the key text. A longer key with the same beginning
  matches too, so its line must not stand before the shorter one.
- **Lists of entries.** `R0475` makes a list of the section's lines for units and items. It leaves out a line whose first `=` stands before its first `{`, and a line that has `=` and no `{`. A line without `=` is an entry.
- **Lifetime.** The table is emptied only by `L25744`, which the end of a session calls (`L25745` in `R1540`). The end of a mission `R0826` does not. The next mission reads its own file into the same table. So a section of an earlier mission
  still works in a later one that has no section of this name.
- **Missing file.** The reader returns 0 before it touches the table, so the old sections stay.

**Confidence.** High. All bodies and both ends are read, and the table's clear has one call in play.
**Extends.** `MISSION-222`, `TRIG-INI-012`, `PARTY-SESSION-008`.

### TRIG-339

Windows `q8-*`. The maker is `R0067`.

- **Condition.** An 80-byte record: the register number at `+0`, the kind at `+4`, up to ten numbers from `+8`, two units (`+0x30`, `+0x3c`), two groups (`+0x34`, `+0x3c`), two players (`+0x38`, `+0x3c`), an item word at `+0x40`, a structure at `+0x44`
  and a counter at `+0x4c`. The counter goes up by one for each trigger comparison that uses the condition. The second unit, group and player share one place: a condition can hold only one of them.
- **Special kinds.** 0x10002 presets a register, 0x10003 belongs to an outpost.
- **Action.** A 72-byte record in an array sized to the number of actions. It takes the same ten typed parameters.
- **Trigger.** A 24-byte record with two lists: up to three comparisons and up to four actions. A comparison is taken when both of its condition numbers are not 0. An action number above 5000 is only reported; 0 is skipped. The once flag comes from
  `+0xb4` of the file record.
- **Dropped.** A trigger whose first condition number is 0 is not made at all, so its actions never run.
- **Not built.** A condition or action whose unit, group, player or building is not found is reported and takes no place; a condition of kind 0x10002 or
  above is not appended (`TRIG-BIND-010`, `TRIG-BINDORDER-101`). The dropped trigger repeats `TRIG-BIND-010`.
- **Names.** The names that the editor stores with the records are not copied.
- **Order.** Records are added at the tail, so they stand in the order of the file (`TRIG-BINDORDER-101`).
- **Limits.** Conditions and triggers are lists and have no upper limit of their own. The registers (100) and the fired marks (1000) do, and the maker does not test them.

**Confidence.** High for the layout, the limits of three and four and the dropped trigger. Medium for "names are not kept": the maker copies none, and later readers of the file object were not searched here (`TERR-373`: it is freed right after).
**Extends.** `TRIG-BIND-010`, `TRIG-REC-011`, `TRIG-STORE-002`, `TRIG-BINDORDER-101`.

### TRIG-340

Windows `q12-*`; census `q12-callers`; table `evidence/census/shapes.tsv` (groups `q12-*`).

- **Tables.** The maker of the script `R0067` builds six tables by number on its stack: units, groups, players, structures, actions and conditions. It has two more for the outposts. All are ended before it returns.
- **Lookups.** A unit is found by `R0507`, a group by `L00177`, a player by `R0421`. Their twelve calls all stand in `R0067`.
- **Second user.** `R0461`, which gives the map's spells and loot, builds two such tables (units, structures) and ends them before it returns.
- **When.** `R0067` has two callers: the mission loader `R0128` and the reader of a save `R0414`. So a LOAD makes the pointers again from the units the save holds: those on the map, the list of the dead and
  the players' own lists (`TRIG-309`).
- **What follows.** A unit that enters the world later in the session is not reached by its number through these records: they hold the pointers found at
  the load (Medium). A number that finds nothing leaves no record holding 0: the condition or action is not built (`TRIG-BIND-010`).
- **Ends.** The seven destructors and the seven clears of these tables have one shape each and free nothing but the nodes (`UNIT-851`).

**Confidence.** High for the tables, their lifetime and the callers. Medium for "later no number is looked up": the actions were not all read for a search of their own.
**Extends.** `TRIG-309`, `TRIG-339`.

## Unread routines at L06645 to L15278, and the rows of a mission text file (EXP-0791)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-348 | ROM1: the arrays by number of the uncalled script loader and the uncalled group filing (Medium) grow to any number given. The places between are filled with zeros and no large number is refused; number 0 is passed over. | High / Medium | ● active (branch candidate) | [EXP-0791](../experiments/EXP-0791-unread-i/) |

### TRIG-348

Windows `q14-*`; censuses `q14-callers`, `q14-refs`, `q14-refs-b`.

- **Script lines.** `R0397` stores the record of an instant line, 72 bytes, at its number through `L25746`. When the number is at or past the end the array is made number + 1 long and the new places are zeroed. The loader `R1471` takes
  the number from the digits after the kind letter (`I`) of the section name and passes over 0. The lines of kind `C`, the conditions, go to `R0396`, which adds them one after another without a number.
- **Groups.** `L24604` files a Group by its number through `L25747`: places of 4 bytes, the same growth, zeros between, number 0 passed over.
- **Size.** Both take room for an eighth more than they hold, between 4 and 1024 places, or for the number itself when it is larger. There is no upper test. A number too large for memory ends in the library's allocator, which was not read.
- **Negative group number.** It passes the test for growth and is stored before the array. The numbers of map groups are not negative in any file known here, and none was looked for.
- **Reach.** Neither `R1471` nor `L00518`, the only caller of `L24604`, has a direct call or stands as an address in the image. So no map can bring this about.

**Confidence.** High for the arrays. Medium that both are never run: a computed call is outside the census.
**Unknown.** What the dispatcher of the instants does with an empty place. No run can show it while the loader has no caller.
**Extends.** `TRIG-291`, `TRIG-292`, `MISSION-226`.

## Unread routines at L06464 to L25849 (EXP-0798)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-383 | ROM1: a map script's unit, group, player and structure numbers are whole 32-bit numbers; 0, a negative and a large one are ordinary and two different ones never fall together. No script number names a unit numbered above 10000. | High | ● active (branch candidate) | [EXP-0798](../experiments/EXP-0798-unread-p/) |
| TRIG-384 | ROM1: two triggers that name one condition or one instant share it. Each condition is worked out once in a pass for all triggers, also when no trigger names it. | High | ● active (branch candidate) | [EXP-0798](../experiments/EXP-0798-unread-p/) |

### TRIG-383

Windows `q2-*` of `evidence/windows.tsv`.

- **Tables.** The binder `R0067` makes a table for units, groups, players and structures on its stack. Each has 17 places. The place is the number shifted right by 4, without a sign, modulo 17 (`L17588`). Numbers in one place are kept in a chain and compared in all 32 bits (`L02075`).
- **Missing number.** The search for a number that no object has makes an empty entry and gives 0. The binder then logs that it cannot resolve the name, and the node is dropped.
- **Units.** `R0507` compares the script's number with a sign. Below 10001 it looks in the table of units. From 10001 to 11000 it takes the hero range, and above that a name of a unit template. So 0 and negatives go to the table, and a placed unit with a number of 10001 or more cannot be named.
- **Source of a unit's number.** The map loader stores the unit's own number from 16 bits with a sign (`L26643`). A structure's number is taken as 32 bits (`L14613`), a group's too.

**Confidence.** High: the place, the compare, the two limits and the stores were read.

**Unknown.** The source of a player's number was not read here (`TRIG-309`).

**Extends.** `TRIG-309`, `UNIT-BIND-131`, `TRIG-340`.

### TRIG-384

Windows `q4-*` of `evidence/windows.tsv`; census `q4-callers`.

- **Condition.** The binder makes one record of 0x50 bytes for each condition of the map and puts it in the list at `+0xc2ac` of the script (`L26644`). A trigger keeps no copy. It holds up to three triples: two places in the result numbers `+0xbd34` and a compare (`L26645`, `L26646`).
- **Instant.** A trigger holds the places of its instants in the array `+0xc2b0` (`R2177`), so two triggers can start the same one.
- **Pass.** `R0433` walks the conditions once and writes each result into its place. `R0428` then compares the results for every trigger. All triggers of a pass see the same result.
- **Count.** For each place where a trigger names a condition, the binder adds 1 to a word of the condition's record, `+0x4c`, and writes the record back (`L26647..L26648`, `L26649`). `R0433` does not read the word. A condition with the count 0 is worked out like the others.
- **What is left.** The number tables the binder uses to find conditions and instants are on its stack and end with it.

**Confidence.** High: the lists, the binder's two places and both walks were read.

**Unknown.** Whether anything outside the two walks reads the count.

**Extends.** `TRIG-STORE-002`, `TRIG-FIRE-007`, `TRIG-BIND-010`.

## Unread routines at L15031 to L15278 (EXP-0799)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-388 | ROM1: no script list or table goes into a save: the script's archive routine moves fixed fields, and no call of the containers' writers was found (Medium). One keyed table class is never made; the trigger list writer would store addresses. | High / Medium | ● active (branch candidate) | [EXP-0799](../experiments/EXP-0799-unread-q/) |

### TRIG-388

Windows `q9-*`; censuses `q9-callers-*`, `q9-abs-tables`.

- **No direct call.** No call through a class table was found (Medium, `SAV-2006`). The twelve write and read routines `L26650`, `L26651`, `L26652`, `L26653`, `L26654`, `L26655`, `L26656`, `L26657`, `L26658`, `L26659`, `L26660` and `L26661` are named only in their class tables (`SAV-2006`).
- **The unnamed table.** The keyed table class `L26174` is built by the code at `L26662`, which nothing calls or names. So its writer `L26663`, its second end `L25743`, its deleting routine `L26664` and its end `L26665` never run.
- **Trigger list.** `L26656` would write 24 bytes per trigger. The first 8 are the addresses of the trigger's two lists. On reading they would overwrite the addresses of two lists it has just made. The contents of the two lists are not written.
- **What a LOAD has.** Registers, fired marks and counters come from the save. Units, groups, players, conditions, actions and triggers are built again from the map file. A running script changes none of these lists, so nothing of the script is missing.
- **Ends.** The deleting routines `L26666` to `L26667` and the ends `L26668`, `L26669`, `L26670`, `L26671` run when the script object ends (`TRIG-328`) or when a list used for one calculation goes out of use (`L17712`, `R0393`, `R0394`).

**Confidence.** High for the direct callers, the class table without a maker and the 24 bytes. Medium that no computed call reaches the writers (`SAV-2006`). High that the session's routine writes a fixed region (`SAV-SESS-031`). Medium that nothing is missing: that no running script changes its lists rests on the older claims on the binder and was not searched again.

**Unknown.** Nothing the question asks.

**Amends.** `SAV-2006`: the owner of its third hash table is named, and it is none. **Extends.** `TRIG-328`, `SAV-2043`, `SAV-SESS-031`.

## Unread routines at L06645 to L16114 (EXP-0802)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-403 | ROM1 LOAD: the script's number tables are made anew; a dead unit is still found in the list of dead. For a name that is gone the condition or instant is left out and later conditions move up a slot, off their saved values (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-0802](../experiments/EXP-0802-unread-t/), [EXP-0807](../experiments/EXP-0807-gaps-fight/EXP-0807.md) |

### TRIG-403

Windows `q5-*` of `evidence/windows.tsv`.

- **Tables.** The binder `R0067` makes tables of units, players, groups and structures, one of conditions and one of instants. They hold numbers and pointers only. All six stand on its stack and end with it, so nothing of them is saved.
- **Units.** Three sources in this order: the units on the map, the list of dead, each player's own list. A dead unit stays in the list of dead to the mission's end and is saved there (`SAV-DEADLOAD-124`), so its conditions are built as before.
- **Lookup.** `R0507` takes numbers up to 10,000 from the table, 10,001 to 11,000 as heroes by their place, and larger ones by name. `L00177` finds a player and `R0421` a group.
- **Group.** A computer player's empty group is kept and saved. An empty group of a human player is deleted (`TRIG-276`), so after the LOAD its number finds nothing.
- **Gone.** One line goes to the log. The condition or instant is not built. A trigger that names it then uses place 0 (`TRIG-BINDORDER-101`), and every later condition takes a place one lower (`SAV-711`).
- **Saved slots.** The result slots and the "fired once" flags are read before the binder runs (`TRIG-SAVE-008`). When the LOAD misses a condition that the start of the mission had found, every later condition and mission variable takes a slot one lower than the one its value was saved in (`SAV-711`). The "fired once" flags are kept by the trigger's place (`TRIG-FIRE-007`) and do not move.
- **What the shift does.** Little by itself: each pass writes a condition's result anew before the triggers compare it (`TRIG-384`), and the binder writes the starting value of a mission variable again. A variable the script names by its slot number stays where it is, so a condition can now stand on it or no longer stand on it (`MISSION-SLOT-008`).
- **Routines read for this.** The six tables, their nodes and cells: `L26672`, `L26673`, `L26674`, `L26675`, `L26676`, `L26677`, `L26678`, `L26679`, `L26680`, `L26681`, `L26682`, `L26683`, `L26684`, `L26685`, `L26686`, `L26687`, `L26688`, `L26689`, `L26690`, `L26691`, `L12503`, `L26692`, `L26693`, `L26694`, `L26695`, `L26696`, `L26697`, `L26698`, `L26699`, `L26700`, `L26701`, `L26702`, `L26703`, `L26704`.

**Confidence.** High for the tables, their sources, the lookups and the left out record. Medium for the shifted slots in play: composed from the claims named, no save with such a miss was found or made.

**Unknown.** A shipped transition of the named group itself to human control before SAVE. See Q12.

**Extends.** `TRIG-BIND-010`, `TRIG-BINDORDER-101`, `SAV-711`, `TRIG-276`, `TRIG-SAVE-008`, `TRIG-FIRE-007`, `TRIG-384`.

**Amended.** EXP-0807. No group transfer by the join in R0064. It moves the actor into a fresh group. TRIG-151 and AI-633 leave no authored owner-1 example in the 169 scripted pairs per campaign root.

## Fixed record operations

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-423 | The ROM1 helpers used around R0067 include a twenty-dword copy, a repeated clear of three dwords and cleanup of a pointer pair. Nearby clear helpers use different extents. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### TRIG-423

The ROM1 helpers used around R0067 include a twenty-dword copy, a repeated clear of three dwords and cleanup of a pointer pair. Nearby clear helpers use different extents.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27710` | Clear +4 then +0. Return receiver. | call L27711 |
| `L27712` | Copy 20 dwords from argument into receiver. | call L27713 |
| `L27714` | Clear 18 dwords and return receiver. | call L27715 |
| `L27716` | Clear +0,+4,+8 twice, return receiver. | call L27717 |
| `L27718` | For non-null pointers at +0 then +4 call virtual +4 with 1. Leave both slots unchanged in this body. | call L27719 |

**Unknown.** Record identity across call sites. Copy and clear lengths alone cannot match the types.

## Bucket array teardown

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-424 | The listed ROM1 bucket cleanup paths walk chains from +4 using count +8. They release the pointer array then the pool, clearing +4, +0xc, +0x10 and +0x14 but retaining +8. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### TRIG-424

The listed ROM1 bucket cleanup paths walk chains from +4 using count +8. They release the pointer array then the pool, clearing +4, +0xc, +0x10 and +0x14 but retaining +8.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27720` | Call 572860 on buffer then R1355 on pool. No table store. | call L27721 |
| `L27722` | Call L25740, tables L27723 then L00575. Call 572860 on receiver on bit 0. | pointer L27724 |
| `L27725` | Call L25741, tables L27726 then L00575. Call 572860 on receiver on bit 0. | pointer L27727 |
| `L27728` | Call L18483, tables L08336 then L00575. Call 572860 on receiver on bit 0. | pointer L27729 |

## Linked script collection teardown

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-425 | ROM1 list cleanup walks the links from +4, clears +4 through +0x10 and releases +0x14 via R1355 before clearing it. The L00574 path also dispatches on two held pointers per node. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### TRIG-425

ROM1 list cleanup walks the links from +4, clears +4 through +0x10 and releases +0x14 via R1355 before clearing it. The L00574 path also dispatches on two held pointers per node.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27730` | Table L27731. Follow links then end pool and install L00575. | call L27732 |
| `L27733` | 540810 walks L12299 list. Release receiver via 572860 on bit 0. | pointer L27734 |
| `L27735` | 540920 walks L00574. Call virtual +4(1) on non-null node+8 then node+c. Release receiver via 572860 on bit 0. | pointer L27736 |
| `L27737` | L26671 walks L27738 list. Release receiver via 572860 on bit 0. | pointer L27739 |
| `L27740` | 540030 walks L27731 list. Release receiver via 572860 on bit 0. | pointer L27741 |
| `L27742` | L26668 walks L27743 list. Release receiver via 572860 on bit 0. | pointer L27744 |
| `L27745` | 540530 walks L27746 list. Release receiver via 572860 on bit 0. | pointer L27747 |
| `L27748` | Table L27749. Follow links then end pool and install L00575. Called by 550520. | call 550523 |

## Flat script buffers

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-426 | Two ROM1 deletion slots release a non-null +4 buffer through 572860, restore table L00575 and release the receiver through 572860 only on flag bit 0. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### TRIG-426

Two ROM1 deletion slots release a non-null +4 buffer through 572860, restore table L00575 and release the receiver through 572860 only on flag bit 0.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27750` | L25742 first installs L27751. Return receiver. | pointer L27752 |
| `L27753` | L25737 first installs L12300. Return receiver. | pointer L27754 |

## Names of persons in a script (EXP-0813)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-456 | ROM1: a script unit number above 11000 names a person by a table of eight names. The answer is the first actor whose template row begins with `PC_` and that name: the first player's list, then the world list. A network map gives none. | High | ✔ promoted | [EXP-0813](../experiments/EXP-0813-cited-asks-1b/EXP-0813.md) |

### TRIG-456

- `R0507` sends a number above 11000 to the dword at `L02135 + 4 * number` and hands that text to `L28005`.
- `L28005` returns 0 on a network map (`[[L00285]+0xc]` not 0). It puts `PC_` before the name and compares the result with the name of the actor's template
  (`actor+0x3c`, text at `+4`). `R0996` must answer place 0, so the template name begins with it, letter case included.
- Order of the search: the list `+0x20` of the first player, head to tail, then the world list `[L00240]`. The first match ends it. With no match the answer is 0.
- So a number names a person by his row and not by his place in the party.

| Number | Name | Rows of `Data.bin` that match, EN and RU |
|---|---|---|
| 11001 | Danath | 26, 30, 34, 38 |
| 11002 | Reniesta | 29, 33, 37, 41 |
| 11003 | Fergard | 28, 32, 36, 40 |
| 11004 | Naira | 27, 31, 35, 39 |
| 11005 | Treyrak | none: row 44 is spelled `PC_Treyrack` |
| 11006, 11007, 11008 | Brian, Glaen, Woman | none |

- 11009 and 11010 hold no text. From 11011 on the dwords are other data, not texts.
- The installed maps of both languages use 10001 to 10006 at most, so no shipped script reaches this arm.

**Confidence.** High: the three routines and the text search are read whole, `L28005` has one caller, and the table and the rows were matched by a script over both languages.

**Unknown.** What a number of 11011 or above does; it would hand a wrong address to the search.

**Amends.** `ALM-TRIG-046`.

## Structures that join the list after the binding (EXP-0816)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TRIG-462 | ROM1: after the script is bound only outposts can join the list of structures, and nothing read gives one a map number. Installed maps add none in a solo game, so a script finds the same structure before and after LOAD. | High / Medium | ✔ promoted | [EXP-0816](../experiments/EXP-0816-last-unknowns-1/EXP-0816.md) |

### TRIG-462

Windows by address in `windows.tsv` of EXP-0816, question 5; `evidence/census.txt`, `evidence/structures.txt`.

**Who adds.** The insert `R1337` has four callers and no stored address. The first runs before the binder `R0067` walks the list, the others after.

| Caller | Adds | When |
|---|---|---|
| `L14620` | the structures of the map file | before the binding |
| `L17016` | an outpost for each check of opcode 0x10003 | in the binder, after its walk; at map load and at LOAD |
| `L17017` | an outpost for each group of a computer player, network map only | after the binder |
| `L17018` | an outpost for each row of `Outposts` in the mission text | after the map load |

The other way in is the LOAD of the list itself (`R1591`). No code makes a building, a shop or a bridge during play.

**Number.** An outpost comes from the constructor `L14269`. Neither it, nor the routines below it, nor the three callers store the field `+8` that holds a map number. So the field has what the memory held before. The insert gives only the runtime number `+4`.

**What a script finds.**

- **Before a SAVE.** The table is made before an outpost joins. A script finds the structure of the map, or nothing.
- **After LOAD.** The binder walks the restored list, now with the saved outposts at its end, and the last one with a number wins (`TRIG-315`). An outpost whose leftover number equals one of the map would take the place of that structure. The saved field is loaded as it was (`R0950`).
- **Shipped data.** None of the 34 RU and 38 EN maps has a check of opcode 0x10003, and neither install has a mission text, loose or in an archive (`evidence/structures.txt`). In a solo game on them the list never grows, and the answer is the same before and after LOAD.

**Confidence.** High for the callers, the order, the missing store and the data. Medium for "old memory": the allocator clears nothing in the bodies `SAV-1430` read, one small-block helper excepted.

**Unknown.** The leftover number of one outpost: it depends on what the process freed before.

**Extends.** `TRIG-315`, `TRIG-309`, `SAV-1373`, `SAV-1430`, `SAV-1429`.
