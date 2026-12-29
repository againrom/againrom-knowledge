# Claim registry — SESSION (the game's own lifecycle: object, phase, clock, map load, mission end)

Level 2 ledger. Index: [registry.md](registry.md) · spec: [`formats/session/format.md`](../formats/session/format.md). Legend: `✔ promoted` (also in the spec) · `● active` · `✖ retracted`. IDs are permanent.

This ledger covers the machine the owner named as
`newgame → chargen → loadmap → playing → finish mission` and `city → pick mission → go`: which
object holds a session, what phase it is in, **what advances the simulation's counters and how
fast**, how a map becomes a session, and what happens when a mission ends. It is not a file
format. The map's own bytes are `claims/alm.md`; the actors it spawns are `claims/unit.md` and
`claims/hero.md`; the shop the town screen opens is `claims/shop.md`.

`SESS-CLOCK-005` says how fast the sub-tick runs; `SESS-PACE-018`
([EXP-0093](../experiments/EXP-0093-move-rate/)) says **which loop issues it**, that the same
iteration issues the `0x401` presentation tick `ANIM-CLOCK-001` names, and which two of the idle
handler's four arms let the two diverge.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-DEFEAT-064 | Frontend phase, local authority, map mode and participant state are separate predicates. | High / Medium | ● active | [EXP-0274](../experiments/EXP-0274-defeat-modes/) |
| SESS-DEFEAT-065 | Campaign outcome panels block frontend stepping without clearing the server run flag; network branches are separate. | High / Unknown | ● active | [EXP-0274](../experiments/EXP-0274-defeat-modes/) |
| SESS-INPUT-037 | The mission input precedence is a concrete tree, not overlapping polling. | High | ● active (partially retracted) | [EXP-0190](../experiments/EXP-0190-combat-controls/), [EXP-0476](../experiments/EXP-0476-backspace-descendants/) |
| SESS-OBJ-001 | The session object is the MFC main frame window, and every `campaign+…` displacement published anywhere in this tree is a field of it. | High | ● active | [EXP-0076](../experiments/EXP-0076-session-lifecycle/) |
| SESS-PHASE-002 | There is an explicit phase field, `campaign+0x6bc`, and the image does *not* state its value set — it is the union of a complete writer enumeration. | High / Medium | ● active (partially retracted) | [EXP-0076](../experiments/EXP-0076-session-lifecycle/) |
| SESS-SCREEN-003 | `campaign+0x3dc` is a second, independent state word and it is a bitmask, not a phase. | High / Unknown | ● active | [EXP-0076](../experiments/EXP-0076-session-lifecycle/) |
| SESS-TICK-004 | There are two counters on the server singleton, not one, and the standing Unknown of `HERO-REGEN-021`, `HERO-DEATH-026` and `SHOP-LIFE-014` is closed by the pair. | High / Medium | ● active | [EXP-0076](../experiments/EXP-0076-session-lifecycle/) |
| SESS-CLOCK-005 | The sub-tick is paced against `timeGetTime` and the image states the whole rate ladder, so "180 ticks" finally has a unit. | High | ● active | [EXP-0076](../experiments/EXP-0076-session-lifecycle/) |
| SESS-TICK-006 | What one sub-tick does, and which work is per-full-tick — which fixes the cadence of three published rules. | High / Unknown | ● active | [EXP-0076](../experiments/EXP-0076-session-lifecycle/) |
| SESS-IDLE-007 | Four idle arms, and which one runs is decided by three fields. | High / Medium | ● active | [EXP-0076](../experiments/EXP-0076-session-lifecycle/) |
| SESS-CMD-008 | Everything the interface does to the simulation is a command byte executed inside a sub-tick, and the dispatch table is small. | High | ● active (amended) | [EXP-0076](../experiments/EXP-0076-session-lifecycle/) |
| SESS-LOAD-009 | One routine starts a session, and it derives the mission number from the map file name. | High | ● active | [EXP-0076](../experiments/EXP-0076-session-lifecycle/) |
| SESS-MAP-010 | The embedded campaign map comes from `scenario.res`, keyed by the mission number, and one field on the server decides it. | High / Medium | ● active (partially retracted, amended, superseded) | [EXP-0076](../experiments/EXP-0076-session-lifecycle/), [EXP-0274](../experiments/EXP-0274-defeat-modes/) |
| SESS-END-011 | "Mission over" is command `0x41d` on the session window, and it has four arms selected by the phase. | High / Unknown | ● active (amended, superseded) | [EXP-0076](../experiments/EXP-0076-session-lifecycle/), [EXP-0101](../experiments/EXP-0101-mission-end/) |
| SESS-LOSE-012 | The only condition the tick itself evaluates is a lose condition, it runs once every five full ticks, and it is a countdown rather than an instant. | High / Unknown | ● active | [EXP-0076](../experiments/EXP-0076-session-lifecycle/) |
| SESS-HERO-013 | The campaign hero choice is `precreate+0x1cc`, it is two independent bits by the time it leaves the screen, and it is NOT `UNIT-PANEL-010`'s face. | High | ● active | [EXP-0076](../experiments/EXP-0076-session-lifecycle/) |
| SESS-HERO-014 | What the chosen hero becomes: one command, one byte, four shipped `Data.bin` rows. | High / Unknown | ● active (amended, superseded) | [EXP-0076](../experiments/EXP-0076-session-lifecycle/) |
| SESS-CMD-015 | `SESS-CMD-008`'s headline is not established, and the correction matters because it is the sentence a consumer builds an input layer from: the dispatcher is fed by a POOL, and nothing shows the interface is what fills it. | High / Unknown | ● active | [EXP-0090](../experiments/EXP-0090-commands/) |
| SESS-CMD-016 | What each live session opcode dispatches to — the half `SESS-CMD-008` left unnamed. | High / Medium | ● active | [EXP-0090](../experiments/EXP-0090-commands/) |
| SESS-PARAM-017 | Session opcode `0x46` is a generic set-parameter command with its own 128-wide sub-switch, four parameters live, and the engine names its own failure. | High | ● active (partially retracted) | [EXP-0090](../experiments/EXP-0090-commands/) |
| SESS-PACE-018 | There are four pacer arms, not one, and which one runs decides whether the simulation and the presentation advance together — so "the engine has two clocks" is true of the arms and false of normal play. | High / Medium | ● active (amended) | [EXP-0093](../experiments/EXP-0093-move-rate/), **[EXP-0094](../experiments/EXP-0094-group-rate/)** |
| SESS-IDLE-019 | The idle selector has FIVE outcomes, not four, and the fifth is the one a consumer cannot omit: a branch that runs no pacer at all. This amends `SESS-IDLE-007` and `SESS-PACE-018` — and the ledger already held the fact, in a third row. | High | ● active | [EXP-0108](../experiments/EXP-0108-panel-modality/) |
| SESS-PAUSE-020 | The run-bit-clear branch is a pause, not a stop: it still executes queued commands. The panel branch is the only full stop the idle handler has. | High / Medium | ● active | [EXP-0108](../experiments/EXP-0108-panel-modality/) |
| SESS-CLOCK-021 | The pacer's four fields, the twelve-site population that writes them, and why zeroing the PHASE — not setting the base — is what discards a stopped interval. | High | ● active | [EXP-0108](../experiments/EXP-0108-panel-modality/) |
| SESS-TIMER-022 | The image imports no timer API at all — so the simulation has exactly one driver, and every "nothing else advances it" clause in this ledger now rests on an import-table absence rather than on a scan. | High / Medium | ● active | [EXP-0108](../experiments/EXP-0108-panel-modality/) |
| SESS-STATE-023 | `campaign+0x41c` is is written by seventeen instructions in seventeen routines and read by none. | Medium | ● active | [EXP-0108](../experiments/EXP-0108-panel-modality/) |
| SESS-DIPLO-024 | Session command `0x45` is a diplomacy row-set: it assigns a whole row of the matrix from an array carried in its own body, and it is one of the two writers no displacement sweep names. | High / Unknown | ● active (amended) | [EXP-0114](../experiments/EXP-0114-diplomacy-change/) |
| SESS-DIPLO-025 | Outbound message `0xb9` is the mirror of `SESS-DIPLO-024`: it carries a player's whole diplomacy row, widened to `u16`. | High / Unknown | ● active (amended) | [EXP-0114](../experiments/EXP-0114-diplomacy-change/) |
| SESS-TICK-026 | The day clock is the server sub-tick counter, shipped to every client as command `0x64` — which fixes the unit of `TERR-LIGHT-014`'s `(clock>>4)+0x168`. | High | ● active | [EXP-0116](../experiments/EXP-0116-daylight-cycle/) |
| SESS-TICK-027 | An in-game hour has a wall-clock length, and it is 59.5 s at the shipped default — which is the figure `TERR-LIGHT-014`'s clock has been missing. | High / Medium | ● active | [EXP-0116](../experiments/EXP-0116-daylight-cycle/) |
| SESS-VIEW-028 | The map view is one object, built once, and its viewport is a function of the screen resolution and of one open panel — nothing else. | High / Medium | ● active (amended) | [EXP-0118](../experiments/EXP-0118-map-view/) |
| SESS-VIEW-029 | The scroll origin is a pair of CELL indices at `+0x5c`/`+0x60`, nothing on the map-load path stores to it, and the routine that appears to set it sets `8, 8`. | High / Medium | ● active | [EXP-0118](../experiments/EXP-0118-map-view/) |
| SESS-VIEW-030 | The scroll band is `8 <= origin <= dim − 8 − span` on each axis, enforced in four places by the same arithmetic — which answers `TERR-EDGE-026`'s Medium clause and `formats/terrain/format.md`'s standing "how far may the camera scroll". | High / Medium | ● active | [EXP-0118](../experiments/EXP-0118-map-view/) |
| SESS-VIEW-031 | One window message moves the view — `0x406` — and the image contains exactly five in-engine senders of it, which is the complete inventory of how the camera moves other than by scrolling. | High / Medium | ● active (amended) | [EXP-0118](../experiments/EXP-0118-map-view/), [EXP-0211](../experiments/EXP-0211-column-controls/) |
| SESS-DEFNAME-032 | Closes `SESS-HERO-014`'s Unknown, and corrects its two counts: nothing fills the default-name arrays from a resource — they are `.rdata` string literals, and slot 0 of each is the empty string. | High | ● active | [EXP-0143](../experiments/EXP-0143-actor-names/) |
| SESS-NAMEGATE-033 | The default-name arrays are unreachable from shipped content, and so is the literal `"Unknown"` beside them. | High / Unknown | ● active (amended) | [EXP-0143](../experiments/EXP-0143-actor-names/) |
| SESS-START-034 | The new-campaign state exists in separate session, campaign-record and participant objects before play, in a fixed dependency order. | High | ✔ promoted (amended) | [EXP-0154](../experiments/EXP-0154-campaign-start/), [EXP-0156](../experiments/EXP-0156-start-money/) |
| SESS-PLAYER-035 | (rom.exe) Session message `0x96` announces one player to the interface, and its four payload fields are the index, the colour slot, an AI flag and the recipient. | High / Medium | ● active | [EXP-0180](../experiments/EXP-0180-shade-select/) |
| SESS-START-036 | (rom.exe) The client mission start loads the map and then emits the mission-entry message; the join-then-start path suppresses the map load. | High / Medium | ● active | [EXP-0181](../experiments/EXP-0181-owner-colour-rule/) |
| SESS-COMPOSE-056 | The pixel draw target is a set of globals; three DirectDraw lock routines and two direct writers publish into the same DDSURFACEDESC. | High / Medium | ● active | [EXP-0217](../experiments/EXP-0217-cursor-composition-order/) |
| SESS-COMPOSE-057 | `R0351` is the present, and its order is fixed: overlays are composited into the back surface, then one rectangle is copied to the primary surface, then the back surface is restored. | High | ● active | [EXP-0217](../experiments/EXP-0217-cursor-composition-order/) |
| SESS-COMPOSE-058 | The display surface object is referenced 16 times in the image; one routine with nine call sites publishes its pixels into the draw target. | High / Medium | ● active | [EXP-0217](../experiments/EXP-0217-cursor-composition-order/) |
| SESS-COMPOSE-059 | The widget present slot `TOWN-063` names is carried by 96 vtables, and the draw slot beside it by 93; three vtables override the draw slot. | High / Medium | ● active | [EXP-0217](../experiments/EXP-0217-cursor-composition-order/) |
| SESS-COMPOSE-060 | Two routines in the display module have no reference of any kind, and one of them has the shape of the present. | High / Low | ● active | [EXP-0217](../experiments/EXP-0217-cursor-composition-order/) |

### SESS-DEFEAT-064

**Frontend phase, local authority, map mode and participant state are separate predicates.** Five callers of allocator `R1304` pass 2 for new campaign `L07363` and campaign save load `L09302` (frontend phase `+0x6bc=2`), 0 for the two phase-3 authority starts `L09303/L09304`, and 1 for phase-1 host start `L09305`. Initializer `R0119` writes `server+0x0c=(arg<2)` and `+0x08=(arg>0)`; this is **not immutable**. ALM loader `R0128` loads the GLOBAL server pointer and overwrites `+0x0c=(map+0xd4>1)` at `L02087..L02089`, plus inverse flag `+0x120`. The field is type-0 payload `+0x70` (`ALM-MODE-070`). Fresh census: 28 EN and 28 RU campaign maps have value 1; all 10 EN loose maps and 5 of 6 RU loose maps exceed 1, but RU Horror has 1. Therefore campaign paths exclude automatic mode-nonzero recovery, while arbitrary loose-map/transport membership alone does not prove it. Save-load deserialization `R0414` does not restore this dword. Participant `+0x3e` is set by join `R0910`; `+0x3f` is set by mission entry `R0131`, cleared by session opcode 5 and disconnect `L09306`; neither is the mode dword. The second initializer caller `R1662` takes an argument; no incoming direct or stored-address candidate was found, so runtime use is Unknown.

**Confidence.** High for all observed mode producers, phase callsites, participant writes and the loose-map counterexample; corpus alone is Medium, joined to the independently read load predicate. Wholesale object mutation and arbitrary external entry are not excluded

**Status.** ● active

**Evidence.** [EXP-0274](../experiments/EXP-0274-defeat-modes/)

### SESS-DEFEAT-065

**Campaign outcome panels block frontend stepping without clearing the server run flag; network branches are separate.** `R0560` first routes phase 3 with authority to `R0455`; in a map screen it routes no-authority clients to `R0640`, then skips local simulation only when phase 2 and screen `+0x3dc & 0x4008 != 0`; otherwise `R0454` or `R0260` calls `R0147`. Both outcome panels call `R0361`, which sets bit 8 for these panel identities. Stepper `R0147` requires run dword `server+0x2c != 0` and calls `R1576` at subclock modulo 16 equal to 15; its other caller is bootstrap `R0099`. The reporter chain is `R1576 -> R1663 -> R0132`. A second `R1576` caller exists in loop `R0075`, reached by thread callback `R0261` whose address is pushed in `R0456`; no incoming direct or stored-address candidate for the launcher was found. Thus that loop is not assumed to run beside campaign idle. Third placement-helper caller `R1290` is an optional watchdog behind `server+0x148 != 0`, full clock modulo 5, empty selected-character result and `server+0x13c != 0`; its countdown-zero branch calls placement, not the XP repair or failure reporter. Constructor defaults both watchdog flags to zero; deserialization restores them.

**Confidence.** High for enumerated caller sets, idle mode ordering, panel bit and separation of watchdog/repair. Runtime thread use, nondefault watchdog reachability, packet backlog and observed pause/recovery duration remain Unknown

**Status.** ● active

**Evidence.** [EXP-0274](../experiments/EXP-0274-defeat-modes/)

### SESS-INPUT-037

**The mission input precedence is a concrete tree, not overlapping polling.** Root `campaign+0xcc` owns map then right column; the right column owns minimap, command panel, character panel and filler in that order, and the measured inventory-open route appends the inventory grid to the map view (MENU-088). A capture object receives any physical mouse event first; otherwise the first child containing the point receives it and traversal stops even if it returns zero. A focused child receives keyboard first and suppresses parent/map shortcuts when it consumes them. This is why the map never receives clicks inside the 160-pixel column, a popup's Esc closes the popup, and the text-entry child suppresses mission shortcuts. Inventory-grid left-up with live content and `session+0x3cc` selected routes the hit through grid vslots `+0x88` then `+0xa4` and emits item transfer `0x22/0x32`; a `-1` hit uses the destination's merge/append fallback rather than becoming a no-op. The grid's other mouse edges are separate: left-down scrolls one position through edge strips, left-button move builds item/money drag state but no order, and right down/up/double-click are consumed no-ops. Inventory-grid double-click can attach the always-created Drop Gold dialog at `campaign+0x10c`; the modal then takes focus, Enter/Esc map to action/cancel, and its child buttons act on inside left-up. Neither command panel nor minimap sets the engine capture object; the map sets it only for a right-button pan. A left marquee instead calls OS `ClipCursor` on down with a computed map rectangle, but only while `[L00210]` is zero. A normal up calls `ClipCursor` with `session+0x6c0`, updates the hit and selects/orders only while that global is nonzero; an inactive up skips those steps, although its later selected-item arm remains reachable. Neither left edge sets or clears engine capture

**Confidence.** High (construction/append tree, base dispatcher, complete inventory-grid and dialog/button physical vtables, focus helpers, both marquee-global gates, post-gate item branch and both `ClipCursor` arguments read end to end)

**Status.** ● active (partially retracted)

**Evidence.** [EXP-0190](../experiments/EXP-0190-combat-controls/), [EXP-0476](../experiments/EXP-0476-backspace-descendants/)

**Amended.** The character-panel inventory-grid parent clause is partially retracted. MENU-088 reads the map-view call and append at L06488. Other precedence, physical handlers, capture and marquee clauses stand.

### SESS-OBJ-001

**The session object is the MFC main frame window, and every `campaign+…` displacement published anywhere in this tree is a field of it.** `InitInstance` (`R0326`) allocates `0x6d0` bytes (the size 0x6d0 is pushed at `L09307` and the routine at `R0747` is called at `L09308`), constructs it with `R0341` (`L09309`) — which installs the vtable at `L09310` — and stores the result into the app's `m_pMainWnd` **two instructions later** (`L09311` stores the result into the 32-bit field at offset 0x1c of the object returned by `AfxGetApp()`), then re-loads it and publishes its `HWND` to `[L06446]` (`L09312`). Every consumer image-wide reaches it the same way — `R0347` (`AfxGetThread`) then an indirect call through the 32-bit slot at offset 0x7c of the thread object's function table — which is the idiom `UNIT-PANEL-010` already quotes for its `+0x6bc` guard. So `UNIT-GATE-012`'s "campaign object" and `SHOP-MISSION-018`'s "campaignScreen" are the same object, and `campaign+0x65c` (`L09313` stores the 32-bit constant 1 into the field at offset 0x65c of the main-window object) is a field of the main window. It is **not** the server singleton: that is the separate `0x174`-byte object at `[L00285]`, allocated by `R1304` (`UNIT-GATE-012`)

**Confidence.** High (the allocation size, the constructor, the `m_pMainWnd` store and the `0x65c` default are four named instructions in one routine, and the getter idiom is the same two instructions at every consumer; the size discriminates against the server object, which is `0x174`)

**Status.** ● active

**Evidence.** [EXP-0076](../experiments/EXP-0076-session-lifecycle/)

### SESS-PHASE-002

**There is an explicit phase field, `campaign+0x6bc`, and the image does *not* state its value set — it is the union of a complete writer enumeration.** `EnumRefs disp:6bc`, whole image: **71 hits, 39 owners, 0 in orphan/undisassembled code**. Nine of them are stores: `L09314` and `L09315` in the message handler `R0701`, `L09316` in `R1382`, `L06706` in `R1284`, `L09317` in `R1323`, `L09318` in `R1664`, `L09319`, `L09320`, `L09321`. The immediates are `0`, `1`, `2`, `3`; the two register stores carry values from the same set. **Every one of the 62 reads is an equality test** against 0, 1, 2 or 3 — there is no jump table and no range test on this field anywhere in the image, which is exactly what `UNIT-GATE-012` had for `server+0x84` and this does not. Naming by the writers' own string operands: `R1382` sets **2** and is the campaign-start routine (it is the one that parses `-female`/`-mage`); `R1284` sets 2 on the load path; `R1665`/`R1666` set **3**; `R1667` sets **1**; `R1323` sets **0** and is the `-waitforever` shutdown arm. `campaign+0x6bc == 2` is the guard `UNIT-PANEL-010` already reads as "in a campaign session"

**Confidence.** **Medium** for the value set (a complete writer enumeration with a stated instrument, which is strictly weaker than a range test; a value arriving through a `memcpy` or a whole-object copy carries no displacement and would not appear) / High for the location and the writer set / **Medium** for the phase *names*

**Status.** ● active

**Evidence.** [EXP-0076](../experiments/EXP-0076-session-lifecycle/)

**Amended.** The clauses "Every one of the 62 reads is an equality test" and "no range test on this field anywhere in
the image" are wrong: the read at `L19842` compares with 1 and branches on `jg` (`MENU-256`, `retracted.md`). "No
jump table" is not refuted. The label "shutdown arm" does not hold: `R1323` is the join: it selects the client
transport, takes `-waitforever` as an option (`L22624`), calls the party step `R0912` (`L22625`) and closes the
transport only when that fails (`L22626`). The location and the writers stand.

### SESS-SCREEN-003

**`campaign+0x3dc` is a second, independent state word and it is a bitmask, not a phase.** It is read-modify-written (at `L09322` the low byte is masked with 0xfe to leave the map screen, at `L09323` bit 0x8 is set in the byte holding bits 8 to 15 of the working value, and at `L09240` the 32-bit field at offset 0x3dc is masked with 0xffffdfff) and tested by mask (against 0x1, 0x2 and 0x8, and by a 32-bit memory-operand test against 0x226 at `L03383` and 0x627 at `L03384`). **Bit 0 is "a map session owns the frame"**: `R1149` sets the whole word to `1` after attaching the map view and its children (`L06481`) and `R1660` clears bit 0 while detaching them and posting `0x403` (the low-byte mask with 0xfe at `L09322`); the idle handler runs a **simulation tick** only on the set branch (`L06902` tests bit 0 and branches on zero) and on the clear branch merely repaints. `R1322` zeroes the word outright. This is the same word `SHOP-TOWN-023` reads as the campaign's **home state** at value `0` — no map, hence the town screen — and the two readings agree: 0 means no session on screen. Bits 3 and 14 together (a test against the mask 0x4008 at `L03333`) suppress the tick while the phase is 2

**Confidence.** High for the shape and for bit 0 (the set/clear pair and the idle handler's branch are named instructions, and `SHOP-TOWN-023` reads the same field from the other side) / **Unknown** for bits 1, 2, 9, 10 and 13 individually — they are exercised only through composite masks

**Status.** ● active

**Evidence.** [EXP-0076](../experiments/EXP-0076-session-lifecycle/)

### SESS-TICK-004

**There are two counters on the server singleton, not one, and the standing Unknown of `HERO-REGEN-021`, `HERO-DEATH-026` and `SHOP-LIFE-014` is closed by the pair.** `server+0x04` is the **sub-tick** counter and is incremented by exactly one instruction sequence image-wide, at the head of `R0193`: `L09324` loads the 32-bit value at offset 0x4 of the object, `L04051` increments it by one and `L05394` stores it back at the same offset. `server+0x00` is the **full-tick** counter and is incremented in `R0147` at `L04049`…`L04050`, **gated on `server+0x04 % 16 == 15`** (`L09325`…`L09326`, a signed modulo by 16 written out as sign extension, exclusive-or, subtraction, a mask with 0xf, exclusive-or and subtraction). So **one full tick is exactly 16 sub-ticks**, and `SHOP-LIFE-014`'s divisor `0xb4` counts full ticks, `HERO-REGEN-021`'s `% 4` filter selects one full tick in four, `HERO-DEATH-026`'s low-bit filter one in two. Nothing advances either counter when `server+0x2c == 0` — `R0147` returns at its first test (`L02033`)

**Confidence.** High (both increments are named instructions in routines read whole; the 16:1 relation is the gate's own comparison of the remainder with 0xf; the two counters are told apart by `R0547` reading `+0x04` while the three cited claims read `+0x00`) / **Medium** that these are the *only* increments — the instrument is a read of both routines plus `callto:` closure on `R0147` and `R0193`, and an `ADD` through a register at another site would carry no displacement and no immediate to sweep for

**Status.** ● active

**Evidence.** [EXP-0076](../experiments/EXP-0076-session-lifecycle/)

### SESS-CLOCK-005

**The sub-tick is paced against `timeGetTime` and the image states the whole rate ladder, so "180 ticks" finally has a unit.** `R0559(index)` clamps its argument to `[0, 8]` (`L02618`, `L09327`…`L02619`), stores it at `campaign+0x3f4` and dispatches through a **9-entry** jump table at `L02620` whose arms load `R ∈ {8, 10, 12, 14, 16, 20, 24, 28, 32}`, then computes `campaign+0x3f0 = 1000 / R` (`L02621` loads the constant 0x3e8 and `L02622` divides it by R, signed) — **milliseconds per sub-tick** — and resets the phase and the epoch. The **default is index 4**, set by the constructor: `L09328` stores the 32-bit constant 4 at offset 0x3f4 of the object under construction. The paced loop `R0454` fires a sub-tick only when `(phase + 1) × campaign+0x3f0 + campaign+0x3ec <= timeGetTime()` (`L09329`…`L02625`) and re-epochs every 16 (`L02632`). **At the shipped default a sub-tick is 62 ms and a full tick is 992 ms**, so `SHOP-LIFE-014`'s 180 is ≈ 178.6 s; the whole ladder is `evidence/tick-rate.csv`. Keys `[GameOptions] Speed` in the save (`R0098`, `L09330`) carries the index. **Two bounds a consumer must carry:** the loop is a *deadline* loop with a catch-up branch (`L02630 JBE`), so the rate is a ceiling, not a guarantee; and the arm taken when `campaign+0x40c != 0` (`R0260`) has **no deadline test at all** and increments the phase **without** the mask with 0xf, so under it the sub-tick runs once per idle callback

**Confidence.** High (the clamp, the nine arms, the division, the default and both loops are named instructions; the jump table was re-read out of the PE through its own section table rather than off a listing)

**Status.** ● active

**Evidence.** [EXP-0076](../experiments/EXP-0076-session-lifecycle/)

### SESS-TICK-006

**What one sub-tick does, and which work is per-full-tick — which fixes the cadence of three published rules.** `R0193` (every sub-tick): increment `server+0x04`; **drain the command queue** — `R0191` pops with `R0513` and executes each through `R0061` until the queue is empty; `R0426(server+0x14)`; then `R0427([L00240])`, which walks the on-map actor list (`AI-LIST-003`, `MOVE-TICK-013`) and calls each actor's **`vt+0x18`** (`L01868`, skipped when `actor+0x54 == 0x10`); then ships `server+0x04` to the clients. `R0147` adds three phase slots: `% 16 == 6` → `R0076` (located, unread); `% 16 == 12` → `R0860`, which calls each live actor's **`vt+0x14`** (`L04403`) — that is `HERO-REGEN-021`'s `R0654`, whose caller was Unknown — and `R0867` on every entry of the dead list (`L04405`), which is `HERO-DEATH-026`'s decay machine; `% 16 == 15` → `R1576`, then the full-tick increment. **So regeneration and corpse decay run once per full tick and are then further filtered by `server+0x00`**, and the per-sub-tick work is commands, world and `vt+0x18`. `server+0x160`/`+0x15c`/`+0x164`/`+0x168`/`+0x16c` are a millisecond profiler over the same boundary (`L09331`…`L09332`)

**Confidence.** High for the call structure and the two vtable slots (every call is a named instruction in three routines read whole; `vt+0x14` is `HERO-REGEN-021`'s own slot on its own three vtables) / **Unknown** what `R0076` and `R0426` do

**Status.** ● active

**Evidence.** [EXP-0076](../experiments/EXP-0076-session-lifecycle/)

### SESS-IDLE-007

**Four idle arms, and which one runs is decided by three fields.** `R0560` fetches the session object through `AfxGetThread()->vt+0x7c()` and branches: `campaign+0x6bc == 3` **and** `[L00285] != 0` → `R0455` (paced, ticks the server, draws no map view); else if `campaign+0x3dc & 1` is **clear** → no server tick at all, just `R0509` on the map view and message `0x402`; else if `campaign+0x6b8 == 0` → `R0640`, the **network client** arm, which pumps `L00625`, calls `R0147` **nowhere**, and re-sends every 1000 ms (`L09333` compares against 0x3e8); else if `campaign+0x40c != 0` → the unpaced `R0260`; else `R0454`. `campaign+0x6b8` is set by the server allocator `R1304` — `0` at `L09334`, `1` at `L09335` — so it means *this process owns the simulation*. **Consequence a consumer must carry: on a pure network client nothing local advances either counter**; the sub-tick number arrives from the owner of the simulation (`R0193`'s `L09336`)

**Confidence.** High for the branch structure (one routine read whole, every test a named instruction) / **Medium** that the client's counters are driven only by the wire — the network transport was out of frame this round

**Status.** ● active

**Evidence.** [EXP-0076](../experiments/EXP-0076-session-lifecycle/)

### SESS-CMD-008

**Everything the interface does to the simulation is a command byte executed inside a sub-tick, and the dispatch table is small.** `R0061` reads the opcode at `cmd+0x09` and takes one of two switches on `cmd+0x04`: `>= 1` → `opcode − 0x14`, bounded `<= 0x12`, jump table `L00529`; otherwise → `opcode − 2`, bounded `<= 0xbc` (`L09337`), through a **189-byte** index table at `L00564` into a **29-entry** jump table at `L03265`. Re-read out of the PE: entry 28 is the exit `L08617` and **161 of the 189 opcodes map to it**, so the second switch has exactly **28 live opcodes** — *[EXP-0090] re-read all four numbers out of the PE with a committed instrument and they agree opcode for opcode; what that round corrects is this row's opening word* **interface**: `R0061` has one caller, a drain loop over a pool, and who fills the pool is not established (`SESS-CMD-015`). Each arm's target is now published (`SESS-CMD-016`) — — `0x02 0x04 0x05 0x07 0x08 0x09 0x0c 0x22 0x23 0x32…0x38 0x3d 0x3e 0x3f 0x40 0x45 0x46 0x48 0x49 0x4a 0x91 0xae 0xbe` (`evidence/cmd-dispatch.csv`). `0x22` is `SHOP-TRAY-025`'s item move, `0x38` is `MERC-CMD-007`'s hire, `0x3f` is `SHOP-MISSION-018`'s shop cap, `0x48` is hero creation (`SESS-HERO-013`). The jump table's last dword is immediately followed by the index table's first byte, so the 29 is the table's own extent

**Confidence.** High (both bounds are the routine's own `CMP`s; the two tables were read out of the PE through its own section table and their extents abut)

**Status.** ● active (amended)

**Amended.** The existing row records ● active (amended).

**Evidence.** [EXP-0076](../experiments/EXP-0076-session-lifecycle/)

### SESS-LOAD-009

**One routine starts a session, and it derives the mission number from the map file name.** `R0512` is the **only** caller of either map-side loader (`EnumRefs callto:R0128` = 1 hit; `callto:R0966` = 1 hit) and has exactly two callers itself, `L06688` in `R0099` and `L09338` in `R1662`. It stores the name at `server+0x28`; if `server+0x80 == 0` it lower-cases the name, requires `".alm"` (`L09339`) — **absent means return 3, before anything is loaded** — and `atoi`s the part before the dot into `server+0x80` when positive; otherwise it *regenerates* the name from `server+0x80`. It then builds `server+0x10 + "World\Mission\" + <base> + ".ini"` and hands it to `R0966`, copies `server+0x80` to `server+0x64`, allocates three world sub-objects (`0x1c`, `0x20`, `0x1c`) into `[server+0x14]+0x00/+0x04/+0x08`, and finally **branches on `server+0x154`**: nonzero → restore `"game0000.sav"` through `R1305` (failure → 4) and **never call the map loader**; zero → `R0128` (failure → 5)

**Confidence.** High (one routine read whole; the return codes and the `.alm` requirement are its own immediates; the two caller sets are `EnumRefs callto:` on the repaired table, 0 orphan)

**Status.** ● active

**Evidence.** [EXP-0076](../experiments/EXP-0076-session-lifecycle/)

### SESS-MAP-010

**The embedded campaign map comes from `scenario.res`, keyed by the mission number, and one field on the server decides it.** `R0128` opens with `L07818` compares the 32-bit field at offset 0x20 of the loader's object with zero and, when `server+0x20` is nonzero, prepends the literal `"Scenario\"` (`L09340` pushes the string address L09341) to the name before constructing the `0x32c`-byte map object and calling its loader `R0478`. By `RES-IDENT-034` a leading segment equal to an archive's identity is exactly how a path is dispatched to that archive, and the campaign's own name for a mission map is `"%d.alm"` (`R0099`, `L09342`) — so an embedded map is `scenario.res` node `scenario\<mission>.alm` and a loose map keeps its bare name and falls to the directory tier. On failure the loader dispatches `map+0x8c − 1` through a **6-arm** jump table at `L09343` whose arms are the engine's own words: `"File not found"`, `"Not a map file"`, `"Wrong block number"`, `"Map version too new (update loader!)"`, `"Tiles block not found"`, `"Altitudes block not found"`, plus a `"Unknown error"` default — which is `ALM-REQ-055`'s required-record pair named from the other side. Order of operations after a successful load, each a named call: `server+0x0c = (map+0xd4 > 1)` and `server+0x120 = !server+0x0c` → `server+0x170 = map+0x94` → `R0423` (players) → `new(0xa4558)` + `R0118` = the **world**, published to `[L04624]` → `R0489` (the type-4 walker) → `new(0xc320)` + `R0077` = the **session**, published to `[L00004]` → the 50×50 diplomacy matrix at `session+0xa9c4` (`AI-DIPLO-004`) → `R0151` (the type-6 spawner, `UNIT-GATE-013`) → `R0067` → `R0461` → multiplayer-only `R1603` → `server+0x14c = (server+0x0c == 0)`. **The world is built before any placement is walked, and the diplomacy matrix before any unit is spawned** **[EXP-0080] corrects the base of every displacement in this row (retracted.md).** `R0512` calls `R0128` on the object at `server + 0x44` (`L07819`/`L07820`), so the field tested at `L07818` is **`server+0x64`** — the mission number this same routine stores there from `server+0x80` at `L07821` — but the blanket claim that **every other** server displacement is 0x44 low is **refuted by EXP-0274**. The loader reloads `[L00285]` before its mode stores: `L09344` loads the object pointer from the global at `L00285` and then `L02089` stores the mode value at offset 0xc of that object. These are actual server `+0x0c`, `+0x120`, and `+0x14c`; no 0x44 adjustment applies. `SESS-DEFEAT-064` separates the map sub-object from these global-server uses. The behaviour is unchanged and the Medium caveat is **discharged**: nonzero does mean campaign, because the field is the mission number. `R0966` is a method on the same sub-object.

**Confidence.** High for the container, the key and the order (one routine read whole, the prefix and the error table are its own literals; the archive dispatch is `RES-IDENT-034`'s own rule, not a new inference) / **Medium** that `server+0x20` means *campaign* rather than merely *prefix the name* — its writers were not enumerated this round

**Status.** ● partially retracted (amended)

**Amended.** The existing row records ● partially retracted (amended).

**Evidence.** [EXP-0076](../experiments/EXP-0076-session-lifecycle/), [EXP-0274](../experiments/EXP-0274-defeat-modes/)

### SESS-END-011

**"Mission over" is command `0x41d` on the session window, and it has four arms selected by the phase.** `R0701`'s `case 0x41d` reads `campaign+0x6bc`: `1` → argument 0; `3` → argument 1; `0` → the menu teardown (`R1301(1)`, `R1668`, post `0x452`); otherwise — phase 2, the campaign — the mission-end arm. **That fourth arm is GATED and this row did not say so (EXP-0101, retracted.md):** it opens with `L07928`, which compares the 32-bit field at offset 0x3bc of the object with a second 32-bit value already in hand, and `L07929`, which branches to `L07930` when they are equal, and `L07930` is the handler arm of window message **`0x41e`** — the lose chain. `campaign+0x3bc` is set to 1 only by the win arm of message `0x430`, so on a **lost** mission `0x41d` runs none of what follows and routes to the menu instead (`MISSION-PATH-015`). What this row describes is the **win** path. That arm **accumulates elapsed play time in full ticks**: `campaign+0x66c += server+0x04 / 16`, written as a signed divide (`(x + ((x >> 31) & 15)) >> 4`), which is a second, independent statement of `SESS-TICK-004`'s 16:1 ratio. It then tears the session down (`R0826`), leaves the map screen (`R1660`, which clears `campaign+0x3dc` bit 0), plays the outro cutscene (`R1658(-1)`), and — when `campaign+0x664 == 0` **or** `campaign+0x660 % 10 != 0`, i.e. a side mission — routes back through `R1420(campaign+0x660)`, `R1669`, `R1317` and, below a threshold, `R1414` followed by `R1670(campaign+0x558, campaign+0x55c)` — which is exactly `SHOP-MISSION-018`'s command-`0x3f` builder reading the mission record embedded at `campaignScreen+0x548`. **So `SHOP-TOWN-022`'s "the ceiling is applied on the way into the town" is this arm**, and `campaign+0x660` is the mission number, `% 10 == 0` marking a main mission. `EnumRefs imm:41d`: 7 hits / 5 owners / 0 orphan — `R1171` (×2), `R0708`, `R1671`, this handler's own re-post at `L03817`, and `R1323` (×2, the shutdown arm)

**Confidence.** High for the arm structure, the time accumulation and the `0x3f` hop (one `case` read whole; the sender enumeration states its instrument) / **Unknown** what `campaign+0x664` is: `EnumRefs disp:664` returns 3 hits over 2 owners and **no store at all**, and a `disp:` sweep cannot see a `memset` of the containing object, so this is *no store at this displacement*, not *always zero*. EXP-0101 re-ran the sweep and agrees — 3 hits, 2 owners, still no store, with `R0709`'s read at `L09345` now named — and adds the sibling reading that makes the absence explicable: `campaign+0x660`, `+0x664` and `+0x66c` are all fields of the **mission record embedded at `campaign+0x548`** (`+0x118`, `+0x11c`, `+0x124` of it), and the one write anybody found is encoded that way — `L09346` forms the address 0x548 bytes into the object … `L03706` stores a 32-bit value into the field at offset 0x124 from that address, which is `+0x66c` and which `disp:66c` therefore cannot see either

**Status.** ● active (amended)

**Amended.** The existing row records ● active (amended).

**Evidence.** [EXP-0076](../experiments/EXP-0076-session-lifecycle/), [EXP-0101](../experiments/EXP-0101-mission-end/)

### SESS-LOSE-012

**The only condition the tick itself evaluates is a lose condition, it runs once every five full ticks, and it is a countdown rather than an instant.** `R1576` runs in the `% 16 == 15` slot and forwards to `R1290` when `server+0x148 != 0`; that routine returns immediately unless `server+0x00 % 5 == 0` (`L09347` sign-extends, divides by the constant 5 and tests the remainder for zero). It scans the player list `[L00380]` for the entry with `player+0x28 == 0` — `UNIT-OWNER-009`'s *a human participant owns this* — and takes that player's hero. **With a hero** it emits command `0xab` carrying the hero's two cell coordinates (`L06686` stores the byte 0xab at offset 0x9 of the message buffer, `R0299`/`R0300`). **Without one**, and only when `server+0x13c != 0`, it decrements the global at `L08257`; on reaching zero it reloads it to **2** and calls `R0065`, whose own strings are `"Oops - player has no groups %-["`, `"Warning - no drop location in .alm - random used"` and `"Error - can't place hero from previous mission on map."`, i.e. the re-placement path. The two operator strings on this path are `"Oops - some units still left."` and `"...waiting for new heroes..."`. **No win condition is evaluated anywhere in the tick** **The Unknown is answered by [EXP-0080], and the answer is that there is nothing to find.** No routine evaluates a victory condition anywhere: winning is an *authored action* — instant opcode 4 does `session+0xb3ac++`, opcode 5 does `session+0xb3b4++`, and check opcode 18 is a third writer of the lose counter. This routine's sibling `R1663` → `R0132`, called from the same `% 16 == 15` slot at `L09348`, tests `+0xb3b4 == 1` then `+0xb3ac == 1`, logs `"Logic - Mission Failed"` / `"Logic - Mission Complete"`, raises announcement `0xb4` / `0xb5` and latches `player+0x3c` (`TRIG-END-009`).

**Confidence.** High for the cadence, the gate and the two branches (one routine read whole; the `% 5` and the reload constant are its own immediates) / **Unknown** where a *win* is decided — the three non-campaign senders of `0x41d` are dialog handlers, so the decision is upstream of them, most plausibly in the trigger machinery (`R0067`, `R0461`), which this round left out of frame

**Status.** ● active

**Evidence.** [EXP-0076](../experiments/EXP-0076-session-lifecycle/)

### SESS-HERO-013

**The campaign hero choice is `precreate+0x1cc`, it is two independent bits by the time it leaves the screen, and it is NOT `UNIT-PANEL-010`'s face.** The pre-create screen's four-button group (`[this+0x138]`, four dword elements) stores its own element subscript: `L09349` → 0, `L09350` → 1, `L09351` → 2, `L09352` → 3, each paired with `[[this+0x138] + 4·slot] \|= 1` — the sibling of `UNIT-GATE-014`'s three-wide group at `[this+0x14c]` → `+0x1d0`. The screen reports both fields two instructions apart (`L09353`/`L09354` for the difficulty, `L09355` for the hero) and the hero index goes through a **4-entry table at `L09356` holding `{0, 2, 3, 1}`** — `EnumRefs refto:L09356`: **1 hit, 1 owner, 0 orphan** — then a left shift by 6 into `campaign+0x494` (`L09357`…`L09358`). **Bits 6 and 7 are named by the image itself**: `R1382`, the campaign-start routine, zeroes `campaign+0x494` and then sets bit 7 iff the command line contains **`-female`** (`L09359` pushes the string address L09360 … `L09361` sets bit 0x80 by bitwise or) and bit 6 iff it contains **`-mage`** (`L09362` pushes the string address L09363 … `L09364` sets bit 0x40 by bitwise or). Hence slot → `(mage, female)`: **0 → male fighter, 1 → female fighter, 2 → female mage, 3 → male mage**. The art agrees independently: `R1672` stores `mfon.bmp` into element **0** (`L09365`), `mmon.bmp` into element **3** (`L09366`), `ffon.bmp` into element **1** (`L09367`) and `fmon.bmp` into element 2 — *not* the listing order — so read as gender-then-class the four prefixes match the two bits **4/4**. **The `UNIT-PANEL-010` lead is refuted as a mechanism**: that key's `face` is a 2-bit subscript inside `[L07204 + 4·(face + 4·code)]`, whereas the hero group is two *independent* flags, and the appearance index is a **different field** — `campaign+0x4c4`, written only by the portrait cycler's two arrows (`EnumRefs disp:4c4`: 3 hits, 3 owners, 0 orphan; `R1673`/`R1674`, both gated `campaign+0x6bc == 2`, both taking a `u16` out of a per-class table) and occupying the **low 6 bits** of the same wire byte. No instruction connects the two fours

**Confidence.** High (four independent encodings agree and the discriminating one is the bitmap **slot** assignment, which is not the listing order and would have broken the reading had it been; the two bit meanings are the image's own command-line literals, not an inference; the two fours are separated by the `SHL …,0x6` and by a disjoint bit range) / *Origin note:* the owner independently named this group the hero choice, which aimed the search; the reading stands without it (`evidence/owner-testimony.md`)

**Status.** ● active

**Evidence.** [EXP-0076](../experiments/EXP-0076-session-lifecycle/)

### SESS-HERO-014

**What the chosen hero becomes: one command, one byte, four shipped `Data.bin` rows.** `R0822` (one caller, `L03845`) builds command **`0x48`** into the static buffer `L02444`: five bytes from `campaign+0x4b0/+0x4b4/+0x4b8/+0x4bc/+0x4c0` into `cmd+0x0a…0x0e`, and `cmd+0x0f = campaign+0x4c4 \| campaign+0x494` (`L09368`…`L09369`) — the appearance index in bits 0–5 and `SESS-HERO-013`'s two bits in 6–7. The dispatcher's `0x48` arm (`L03846`, index 70 → arm 22) resolves the `Player` and calls `R0823` with the six bytes. That routine derives `A = !(byte & 0x40)` and `B = byte & 0x80` (`L09370`…`L09371`), builds a suffix — `".f5"` when the whole byte is 0, otherwise `".m"` or `".f"` by bit 7 followed by the byte's own low six bits as decimal (a mask with 0x3f at `L09372`, a signed `% 64`) — and picks one of four names by `(A, B)`: **`PC_Danath`** (`L09373`), **`PC_Naira`** (`L09374`), **`PC_Fergard`** (`L09375`), **`PC_Reniesta`** (`L09376`), each arm allocating `0x1e8` bytes and calling `R0497(name, 1, 0)`. `R0656` then **parses the suffix straight back off**: `Find('.')`, `atoi(Mid(dot+2))` → the face index, `GetAt(dot+1) == 'f'` → the female flag (defaults 1 and −1 when there is no dot), `Left(dot)` → the template name, which it looks up **by name** in the `Data.bin` **Humans** collection at `L02111` and stores as `actor+0x0c` / `actor+0x3c`. The four base names are shipped rows 26–29 of that collection with distinct `EquipItem` lists, and `_2`/`_3`/`_4` variants follow at 30–41. The same routine re-derives the point-buy budget as `0x8c = 140` minus `ΣT(stat)` (`HERO-BUDGET-004`) and **forces all four stats to `0x19 = 25`** when it is exceeded (`L03886`…`L09377`), then runs the derive `vt+0x50` and allocates the runtime id. Default hero names come from two BSS arrays — **7** female at `L07955`, **10** male at `L07956` — selected by the parsed face index (`L07957 CMP …,0x7`, `L07958 CMP …,0xa`)

**Confidence.** High for the wire byte, the four names and the suffix round trip (the command builder, the dispatcher arm and both hero routines are read whole; the four names are image strings and resolve 4/4 against the shipped `Data.bin` Humans rows, a corpus that could have failed) / **Unknown** which resource fills the two default-name arrays (they are BSS and were not traced) / **Noted, not resolved:** the restore at `L07690` does `campaign+0x494 >> 6` back into `precreate+0x1cc`, which yields `T(slot)` and not `slot`, and `T = {0,2,3,1}` is not an involution

**Status.** ● active (amended)

**Amended.** The existing row records ● active (amended).

**Evidence.** [EXP-0076](../experiments/EXP-0076-session-lifecycle/)

### SESS-CMD-015

**`SESS-CMD-008`'s headline is not established, and the correction matters because it is the sentence a consumer builds an input layer from: the dispatcher is fed by a POOL, and nothing shows the interface is what fills it.** `R0061` has **exactly one caller in the image** (`callto:R0061` = 1 hit / 1 owner / 0 orphan): `R0191`, which is not a call but a **drain loop** — sets the this pointer to the constant L00522, calls the routine at R0513, dispatches the result if it is non-null, and repeats (`L09378`…`L09379`). So nothing in the image dispatches a command it synthesised on the spot; every command the simulation sees came out of that pool, and **`SESS-CMD-008`'s "everything the *interface* does" is a reading of what the opcodes are *for*, not of who emits them**. The routine then selects on `cmd+0x04`: `>= 1` enters the **order** space (`AI-CMD-032`, 19 slots) and `== 0` the **session** space (`SESS-CMD-008`, whose 189-in-range / 28-live / 161-exit decode this round **reproduced independently** from the PE with a committed instrument, `tools/cmdtable`, agreeing opcode for opcode with `EXP-0076`'s `cmd-dispatch.csv`). The two are disjoint tables that reuse the opcode byte `cmd+0x09`, so an opcode's meaning is undefined without `cmd+0x04`. The command's shape, from the instructions that read it: `+0x04` space, `+0x05` a `u16` player, `+0x09` the opcode, `+0x0a`/`+0x0c` a column and a row (or a `u32` parameter id in `0x46`), `+0x0e` a `u16` id or slot, `+0x10` a `u16` index, `+0x12` a `u8` member count and `+0x13 + 2i` the `u16` member ids. **Where the producers are is deliberately not claimed**: `imm:L00522` returns **279 hits / 90 owners / 13 in orphan or undisassembled code**, and a sweep over a global that widely used cannot separate a producer from a consumer

**Confidence.** High for the caller chain, the drain loop and the space selector (each is a named instruction and the `callto:` enumerations are complete on the repaired table) / **Unknown** for which code enqueues a command, with the instrument that fails to answer it quoted

**Status.** ● active

**Evidence.** [EXP-0090](../experiments/EXP-0090-commands/)

### SESS-CMD-016

**What each live session opcode dispatches to — the half `SESS-CMD-008` left unnamed.** That row established *which* 28 of the 189 in-range opcodes are live and cross-referenced four of them; this one gives every arm its target and, where the engine supplies one, its own string. `0x02 L09380`; `0x04 L06671`; `0x05 L09381`; `0x07 L09382`; `0x08 L09383` `"Loading not suppported now."`; `0x09 L09384` `"Client request shutdown."`; `0x0c L09385` `"Incorrect password"`; **`0x22 L04618`** the item move (`ITEM-CMD-007`, `SHOP-TRAY-025`); **`0x23 L06500`** the drop and the money drop (`ITEM-DROP-008`, `"Order error: no such Player "`); `0x32 L06647`; `0x33`/`0x34`/`0x35` `L09386`/`L09387`/`L09388` the shop's buy/sell/clear; `0x36 L09389`; `0x37 L08101`; **`0x38 L08145`** the mercenary hire (`MERC-CMD-007`); `0x3d L09390`; `0x3e L08146`; **`0x3f L09391`** `Shop::SetCap` (`SHOP-MISSION-018`); `0x40 L09392`; `0x45 L09393`; **`0x46 L00565`** set-parameter (`SESS-PARAM-017`); **`0x48 L03846`** hero creation (`SESS-HERO-013`); `0x49 L09394`; `0x4a L09395`; `0x91 L09396` the chat line `"%d\|%s: %s"`; `0xae L09397`; **`0xbe L09398`** the carried-character import (`PARTY-CARRY-005`, `"chr\%s\%u%u.chr"`). The **161** empty opcodes are contiguous runs, not scattered holes — `0x03`, `0x06`, `0x0a`, `0x0b`, `0x0d`…`0x21`, `0x24`…`0x31`, `0x39`…`0x3c`, `0x41`…`0x44`, `0x47`, `0x4b`…`0x90`, `0x92`…`0xad`, `0xaf`…`0xbd` — and **every one of them is an absent implementation and free**: no shipped `.alm`, `.res` or save carries a session opcode, so adding an arm changes the bytes of nothing the original wrote, and the ceiling `0xbe` is a compiled constant (a compare against the constant 0xbc) over a byte that already holds `0..0xff`. **This is the widest free extension point this repo has found in the engine**

**Confidence.** High for the arm map (every target is the switch's own dumped dword, the tables re-read from the PE by `tools/cmdtable`, and eight arms are cross-checked against opcodes published independently in five other ledgers) / **Medium** for the fourteen arms named only by the routine they call — `0x02`, `0x04`, `0x05`, `0x07`, `0x32`, `0x36`, `0x37`, `0x3d`, `0x40`, `0x45`, `0x49`, `0x4a`, `0xae` and `0x08`/`0x09`'s bodies past their string — which were classified by their calls and reachable strings, not read line by line

**Status.** ● active

**Evidence.** [EXP-0090](../experiments/EXP-0090-commands/)

### SESS-PARAM-017

**Session opcode `0x46` is a generic set-parameter command with its own 128-wide sub-switch, four parameters live, and the engine names its own failure.** `L09399` subtracts 1 from the selector, `L09400` compares it against 0x7f and branches above to `L09401`, then `L00510` loads a byte from the table at `L09402` indexed by the selector — **128 index bytes** — into the indirect jump at `L09403` through the dword table at `L09404` indexed by that byte (4 bytes per entry), **5 dwords** of which the last is the default. The selector is a **dword** at `cmd+0x0a`, not the byte the rest of the dispatcher uses. Live: `1 → L07739`, `2 → L00172`, `3 → L07740`, `0x80 → L09405`; **124 of 128 ids are empty**, and the default prints the engine's own `"Request to set unknown parameter "` (`L09406`) followed by `" unprocessed"` (`L09407`). **Corrected: parameter 1 is the withdraw knob; parameter 3 writes Player+58 under SAV-726** — the calls at `L00508` to `R0186` and at `L00509` to `R0187`, the two routines `AI-CLASS-030` reads, selected by a mode at `cmd+0x0e` tested against 0, 1 and 2 (`L09408`…`L09409`). **Customisation: 124 absent implementations, free**; the id is a dword, so its width is not even a ceiling

**Confidence.** High (the range test, both table bases and the mode tests are named instructions; the tables are read from the PE; the two strings are dumped from their own addresses; parameter 1's targets — the calls at `L00508` to `R0186` and at `L00509` to `R0187` — match `AI-CLASS-030`, published from the other side) / read in `AI-378` for what parameter `0x80`'s arm sets (`L09405` calls `R0440`, the debug console behind the Player privilege byte); parameter 2's arm (`L00172`) is not itself unread — it remaps `cmd+0x0e` (`0→0`, `1→2`, `2→1`, default `2`) into the formation setter `R0080` at `L00173`, matching `AI-FORM-037`'s own "opcode `0x46` sub-code 2" citation instruction for instruction

**Status.** ● partially retracted

**Amended.** The existing row records ● partially retracted.

**Evidence.** [EXP-0090](../experiments/EXP-0090-commands/)

### SESS-PACE-018

**There are four pacer arms, not one, and which one runs decides whether the simulation and the presentation advance together — so "the engine has two clocks" is true of the arms and false of normal play.** The MFC idle handler `R0560` (a return that pops 4 bytes of arguments, returns 1 to keep idling) selects: `campaign+0x6bc == 3` and `[L00285] != 0` → **`R0455`**, a deadline loop identical to `SESS-CLOCK-005`'s that calls `R0147` and **never posts `0x401`** — simulation without presentation (`L09410`…`L09411`); else if `campaign+0x3dc & 1` is **clear**, **neither** tick is issued at all and only `0x402` is posted (`L03331`…`L09412`) — the **run bit**, and therefore the pause; else with `campaign+0x6b8 == 0` → **`R0640`**, which posts `0x401` in a queue-drain loop and **never calls `R0147`** — presentation without simulation (`L09413`); else `campaign+0x40c != 0` → `R0260` (one of each per idle callback, phase incremented **without** the mask with 0xf), else **`R0454`**, the normal arm. On that normal arm the two are **one loop body**: deadline test (`L09414`), phase `= (phase+1) & 15` (`L02631`), `R0147` (`L02626`), then a push of the message value 0x401 and an indirect call through the slot at offset +0x48 of the object's function table (`L02627`/`L02628`), then re-test and repeat while still behind (`L02630 JBE`). So the sub-tick counter `server+0x04` and `ANIM-CLOCK-001`'s `0x401` animation tick are **two consumers of one pacer in a fixed order, simulation first** — they cannot drift against each other while `R0454` is the arm, and the engine's own divergent arms are the two named above. The `0x401` post has exactly **three** sites in the code-region family (`EnumRefs imm:401`, 14 hits / 12 owners / 0 orphan): `L09415`, `L02627`, `L09416`

**Confidence.** High (the selector's four branches, both divergent arms' bodies, the two calls' adjacency inside one loop body and the catch-up `JBE` are named instructions; the `0x401` site count is an enumeration with 0 orphan) / ~~**Medium** (that the four arms are the whole set: `R0147` has **four** callers and the fourth, `R0099`, was not read)~~ — **the fourth caller is read for what it issues by [EXP-0094], and it is not a pacer arm at all**: `R0099` calls `R0147` at exactly one site, `L03780`, gated on `campaign+0x6b8 != 0`, and posts **no** `0x401` — the image-wide `imm:401` enumeration's three sites that push the constant 0x401 are all in the code-region family and none of them lies in its body, none of those three routines is called from it, and the one window message it does post is `0x408` (`L09417`). Its callers are `R1284`, the load path, and `R0701` twice, the mission-end handler (`callto:R0099` = 3 hits / 2 owners / 0 orphan) — **not** the idle handler. So the idle handler's arm set is four and complete, and the divergent pair is still `R0455`/`R0640`; a fifth *issuer* of the simulation tick exists and runs on the mission boundary. **Bounded**: this reads the routine for what it issues, not end to end — 938 instructions of which the rest is unread / **Medium** (`campaign+0x6bc`, `+0x6b8`, `+0x40c` and `+0x3dc` are used here as selectors without their own writers being enumerated — the run bit's *identity* as the pause is inferred from what its clear branch omits, not from a writer)

**Status.** ● active (amended)

**Amended.** EXP-0684 (`SESSION-125`): the three `0x401` sends (`L09415`, `L02627`, `L09416`) are direct virtual calls `[obj+0x48]`, not posts.

**Evidence.** [EXP-0093](../experiments/EXP-0093-move-rate/), **[EXP-0094](../experiments/EXP-0094-group-rate/)**

**Amended.** The existing row records ● active (amended).
`MENU-431` gives the pass times at three speed positions.

### SESS-IDLE-019

**The idle selector has FIVE outcomes, not four, and the fifth is the one a consumer cannot omit: a branch that runs no pacer at all. This amends `SESS-IDLE-007` and `SESS-PACE-018` — and the ledger already held the fact, in a third row.** `R0560`, read whole, branches in this order: **(1)** `campaign+0x6bc == 3` **and** `[L00285] != 0` → `R0455`; **(2)** bit 0 tested at `L03387` clear → the repaint-only path at `L09412`; **(3)** `L03388` `campaign+0x6b8 == 0` → `R0640`; **(4)** the compare of the mode value with 2 at `L03332`, the test against 0x4008 at `L03333` and the branch to `L03335` taken when nonzero at `L03334` → **no pacer arm at all**; **(5)** `campaign+0x40c != 0` → `R0260`, else `R0454`. Both `SESS-IDLE-007` and `SESS-PACE-018` enumerate this selector and both omit (4). And (4) is **not** a re-description of (2): it additionally skips `R0192`, `R0509` on the map view and the `0x402` post that (2) performs (`SESS-PAUSE-020`), so a consumer that folded the panel state into "paused" would still be executing commands. `SESS-SCREEN-003` states this gate in one clause of a row about the **state word** — so the ledger recorded the fact once and lost it in the two rows about the **selector**, which is the shape worth naming: *a fact filed under the wrong topic is, to anyone who greps the right one, not filed at all.* The raw bytes at `L03332` are a 12-byte comparison, short branch and flag test; the short jump-on-non-zero with `rel8 = 0x52` fixes the target at `L03335` with no second disassembly, and `EnumRefs imm:4008` returns **1 hit / 1 owner / 0 in orphan** image-wide

**Confidence.** High (one routine read whole, every test a named instruction, the branch target settled by its own displacement, and the mask an image-wide enumeration with 0 orphan)

**Status.** ● active (amends `SESS-IDLE-007`, `SESS-PACE-018`)

**Evidence.** [EXP-0108](../experiments/EXP-0108-panel-modality/)

### SESS-PAUSE-020

**The run-bit-clear branch is a pause, not a stop: it still executes queued commands. The panel branch is the only full stop the idle handler has.** On `SESS-IDLE-019`'s branch (2), `L09412`…`L03774` calls **`R0192`** when `campaign+0x6b8 != 0` **and** `[L00285] != 0`, and that routine's first act is the call to `R0191` at `L09418` — `SESS-TICK-006`'s command-queue drain, the loop that pops with `R0513` and executes each command through `R0061` — followed by `R1675([L00522], 0)` and `R0643([L00522])`. `callto:R0191` = **2 hits / 2 owners / 0 in orphan**: `R0192` and the sub-tick `R0193` itself, which is what identifies it. So with the run bit clear, commands still take effect although `server+0x04` does not advance and no `0x401` is posted; with a panel up in phase 2 the handler takes branch (4) and not even that happens. `SESS-PACE-018`'s "neither tick is issued at all and only `0x402` is posted" is right about the ticks and incomplete about the work — and the difference is load-bearing for a consumer that models "paused" as one state

**Confidence.** High for the call, its two-part guard and its callee's first instruction (three named instructions, and the drain's identity is `SESS-TICK-006`'s reading, not a new one) / **Medium** for the consequence, since `R1675` and `R0643` were located and not read

**Status.** ● active (amends `SESS-PACE-018`)

**Evidence.** [EXP-0108](../experiments/EXP-0108-panel-modality/)

### SESS-CLOCK-021

**The pacer's four fields, the twelve-site population that writes them, and why zeroing the PHASE — not setting the base — is what discards a stopped interval.** `campaign+0x3e4` is the **phase**, 0…15; `+0x3ec` the **deadline base**; `+0x3f0` the rate **R** in ms that `SESS-CLOCK-005`'s `R0559` computes and stores at `L02623`; `+0x3fc` a timestamp **no instruction in the image reads** except the state dumper `R1516` at `L09419`. `R0454` computes its deadline as `base + (phase + 1)·R` (`L09329`…`L09420`), rebases `base = timeGetTime()` **only** when the phase is 0 (the zero test of the phase at `L03368`, then the store of the new base to the campaign field at offset 0x3ec at `L03369`), advances `phase = (phase + 1) & 0xf` and loops while still behind (`L02630`, the unsigned below-or-equal branch). `EnumRefs disp:3fc` = **12 hits / 8 owners / 0 in orphan**, and the twelve split cleanly into three forms: **restart** — `timeGetTime()` into `+0x3fc`, then `+0x3e4 = 0` and `+0x400 = 0` — at **seven** sites (`L09421` `R0231`; `L09422` `R0701`; `L09423`, `L09424`, `L09425`, `L03364` in `R0709`; `L09426` `R0084`, the save routine); **park** — `+0x3fc` and `+0x3ec` both set to `0x7fffffff` — at **three** (`L09427` the constructor, `L09428` the menu teardown, `L09429` `R1303`); and `R0559` itself, which writes `+0x3e4 = 0`, `+0x400 = 0`, `+0x3f0 = R`, then calls `timeGetTime` **twice**, once into `+0x3fc` and once into `+0x3ec` (`L09430`…`L09431`), plus `+0x404 = 0`. That last one is what identifies the idiom — changing the rate must not leave a deadline computed at the old one — and it also shows `+0x3fc` to be a record and `+0x3ec` the working base. **Consequence a consumer must carry:** do not implement "restart the clock" as *set the base to now*. None of the seven restart sites writes `+0x3ec` at all; the phase store is the whole mechanism, and writing the base instead leaves up to fifteen catch-up sub-ticks armed

**Confidence.** High (the deadline arithmetic, the phase-0 rebase and the catch-up branch are named instructions in one routine read whole; the twelve-site split is a complete `disp:` enumeration with 0 orphan, each site read at its own three or four instructions rather than assumed from the field name)

**Status.** ● active

**Evidence.** [EXP-0108](../experiments/EXP-0108-panel-modality/)

### SESS-TIMER-022

**The image imports no timer API at all — so the simulation has exactly one driver, and every "nothing else advances it" clause in this ledger now rests on an import-table absence rather than on a scan.** A walk of `rom.exe`'s PE import directory (`tools/panelmodal -mode imports`, the committed instrument; the whole table is in the experiment's `evidence/imports-en.txt`) finds **`SetTimer`, `KillTimer`, `timeSetEvent` and `timeKillEvent` absent from the entire table**. `timeGetTime` **is** imported, at IAT `L00849`, and is the only clock the image has; it is the one `R0454` loads at `L09432` and the one `SESS-CLOCK-005` paces against. This is the instrument `AGENTS.md` classifies as immune — it cannot miss a name for want of a containing function, and it settles by construction the rival a `callto:`/`sym:` sweep could only fail to find. Eight further IAT slots this round's listings cite by address are resolved by the same walk: `GetMessageA L03393`, `ClipCursor L09433`, `PostMessageA L03535`, `PeekMessageA L09434`, `TranslateMessage L03396`, `DispatchMessageA L03397`, `IntersectRect L01437`, `CopyRect L01508`. `CreateThread` is imported but has exactly **3 references, 0 in orphan**, all in the CRT range (`R0457`, `R1676`)

**Confidence.** High for the absence and the nine resolutions (a walk of the complete import directory; the same walk that resolves nine cited slots correctly is the one reporting the four as missing, so the instrument is checked by its own positives) / **Medium** for the consequence "therefore nothing but the idle handler and `R0099` can advance the simulation": the two CRT thread wrappers were not followed to what they start

**Status.** ● active

**Evidence.** [EXP-0108](../experiments/EXP-0108-panel-modality/)

### SESS-STATE-023

**`campaign+0x41c` is is written by seventeen instructions in seventeen routines and read by none.** `EnumRefs disp:41c` = **20 hits / 20 owners / 0 in orphan**. Seventeen are stores into the field: `L09435` in `InitInstance` and `L09436` at the head of the close routine store **1**, `L09437` in `R0816` stores a register, and fourteen routines of the show family store **0** (`L09438`, `L09439`, `L09440`, `L09441`, `L09442`, `L09443`, `L09444`, `L09445`, `L09446`, `L09447`, `L09448`, `L09449`, `L09450`, `L09451`) — a writer set wider than the show/hide pairing alone suggests. The remaining three hits are stack-pointer-relative displacements of +0x41c in unrelated routines (`L09452`, `L09453`, `L09454`). **No hit reads `campaign+0x41c`**, so it records "a panel is up" for nothing, and a consumer may model it or omit it with identical results

**Confidence.** **Medium** — a `disp:` sweep enumerates *accesses*, not *operations*, and it cannot see a wholesale `REP MOVSD`/`memcpy` of the containing object; the honest statement is that the field is write-only **as far as any displacement-bearing instruction goes**, which is not the same as absent

**Status.** ● active

**Evidence.** [EXP-0108](../experiments/EXP-0108-panel-modality/)

### SESS-DIPLO-024

**Session command `0x45` is a diplomacy row-set: it assigns a whole row of the matrix from an array carried in its own body, and it is one of the two writers no displacement sweep names.** `SESS-CMD-016` published the arm address `L09393` among the fourteen it graded **Medium**, "named only by the routine they call"; read here end to end. It requires a session (`L09393` compares the 32-bit global at `L00004` with zero), takes the **setter** from the 16-bit field at offset 0x5 of an object, read at `L09455`, and resolves it through the call to `L00171` at `L09456` (null → return), builds a `CWordArray` (the call to `R1549` at `L09457`), sizes it from `msg+0x0a` (at `L09458` the arguments -1 and the 32-bit value at `msg+0x0a` are pushed and `R1622` is called), takes its buffer (the call to `L08139` at `L09459`) and `memcpy`s `2 * msg+0x0a` bytes from **`msg+0x0e`** into it (`L09460` doubles the count, takes the address `msg + 0xe` as the source, and `L09461` calls `R0544`). It then walks every player in the collection `[L00380]`: `L09462` sign-extends the 16-bit field at offset 0x4 of one object to a 32-bit column, `L09463` sign-extends the same field of a second object and multiplies it by 0x32 as the row, and `L09464` forms the cell address from the row, the column and the base offset 0xa9c4 — and then **`L00860` spills the cell pointer into a stack local (frame offset -0xbe0)**, so the byte store through that pointer at `L00861` carries displacement **0** and is invisible to `EnumRefs disp:a9c4`, which reports only the `LEA` (`AI-DIPLO-082`). Each element is masked to **three** bits (masks with 0x7 at `L09465` and `L09466`), the cell is skipped when it already matches (`L09467` compares the stored value with the new one and branches when equal), and each changed cell notifies that player through the call to `R0127` at `L09468` (`SESS-DIPLO-025`). So: **one direction** (`matrix[setter][*]` only), an **assignment** rather than `TRIG-DIPLO-019`'s read-modify-write, **bit 1 not consulted**, and the loop covers every player **including the setter**, so `matrix[setter][setter]` is assignable and `AI-DIPLO-005`'s forced diagonal of 2 is not defended on this path

**Confidence.** High for the arm (read end to end, every cited site a transcribed instruction, and the store located by following the spilled pointer rather than by a sweep that cannot see it). **Unknown** what fills a `0x45` command: `SESS-CMD-015` already records that the dispatcher is fed by a pool and that nothing shows the interface is what fills it, and this round adds no evidence either way — so whether a player can reach the row-set in ordinary single-player play is **not** established here

**Status.** ● active

**Evidence.** [EXP-0114](../experiments/EXP-0114-diplomacy-change/)

**Amended.** By `AI-1611`: the diplomacy window fills command `0x45` when it closes with its accept code (`L24234`).

### SESS-DIPLO-025

**Outbound message `0xb9` is the mirror of `SESS-DIPLO-024`: it carries a player's whole diplomacy row, widened to `u16`.** `R0127(player)` is called from four owners (`EnumRefs callto:R0127` = **5 hits / 4 owners / 0 orphan**) — both mission joins `R0131` / `R0132`, the event flip `R0126` **twice** (once per direction, each gated on that side's owner being a human participant), and session command `0x45`. It fills the static buffer at `L07299`: `L09469` stores the byte 0xb9 at offset 0x9 of the buffer as the opcode, `L09470` stores the subject's `Player+0x04` as a 16-bit value at offset 0x7 of the buffer, the call to `L09471` at `L09472` plus 1 is the element count, the call to `L02418` at `L09473` clears the body, and then per player `L09474` reads the byte at offset 0xa9c4 plus the subject's row base plus the other player's index, sign-extended to 16 bits, as `matrix[subject][other]` and `L09475` writes it as a 16-bit value at 2 bytes per element in the buffer body as a **`u16`**. So the relation is byte-wide in the simulation and **word-wide on the wire in both directions** — `0x45` receives a row of `u16` and `0xb9` sends one — which is the width a consumer must implement on the message layer even though no cell ever exceeds a byte

**Confidence.** High for the message build (the opcode, the subject field, the count and the widening store are transcribed instructions, and the caller set is a printed enumeration with 0 orphan). **Unknown** which client arm consumes `0xb9`: it was not traced, and the tension with `UNIT-VPLAYER-021` — which reads the interface's own 32-entry `u16` row at `[view-player+0x38]` and finds `R0509` filling it with three values (`0xa`, `1`, `0`) rather than from the matrix — is recorded here rather than resolved. Both readings can be true; nothing in this round decides it

**Status.** ● active

**Evidence.** [EXP-0114](../experiments/EXP-0114-diplomacy-change/)

**Amended.** By `UNIT-673`: the client arm is `L07805`. It copies the whole row over the local player's words. The builder also adds bit 3 for a player who holds the recipient as an ally.

### SESS-TICK-026

**The day clock is the server sub-tick counter, shipped to every client as command `0x64` — which fixes the unit of `TERR-LIGHT-014`'s `(clock>>4)+0x168`.** `EnumRefs disp:3e0` = **9 hits / 5 owners / 0 orphan**; outside the session window's own two resets in `R0701`, the single store is `L02951` in `R0509`: `L09476` loads the 32-bit field at offset 0xa of one object and `L02951` stores it at offset 0x3e0 of another. Resolving that routine's dense switch from its own index bytes (`L02521` subtracts 3 from the opcode, `L02522` compares against the bound 0xbb, index `@L02523`, targets `@L02524`) the arm at `L09477` is reached by opcode **`0x64` and only `0x64`**. The sender is `R0611`: `L09478` stores the byte 0x64 at offset 0x9 of the buffer and `L09479` stores the sub-tick value as a 32-bit value at offset 0xa of the buffer, called from the sub-tick routine `R0193` at `L09336` with `L09480` loading the 32-bit field at offset 0x4 of the server object as the value to send — `SESS-TICK-004`'s **`server+0x04`, the sub-tick counter**. So `campaign+0x3e0` is sub-ticks, `campaign+0x3e0 >> 4` is **full ticks**, and the sun model's argument is `fullTicks + 360`: **one in-game minute is exactly one full tick (16 sub-ticks)**, and a mission begins at in-game **06:00** (`fullTicks = 0` → `t = 360` → `hour = 6`), the first minute of the daylight band. Note that the model adds `0x168` a **second** time internally (`L09481` forms the sum with 0x168), so its daylight band phase is `fullTicks % 720`, not `t % 720`

**Confidence.** High (both stores and the wire fields are named instructions; the opcode is resolved by brute force over the switch's own index bytes rather than transcribed, and the sender writes the same literal)

**Status.** ● active

**Evidence.** [EXP-0116](../experiments/EXP-0116-daylight-cycle/)

### SESS-TICK-027

**An in-game hour has a wall-clock length, and it is 59.5 s at the shipped default — which is the figure `TERR-LIGHT-014`'s clock has been missing.** This adds no new reading of the pacer: `SESS-CLOCK-005` already owns the nine-arm rate ladder, `campaign+0x3f0 = 1000/R`, the default index 4 (`L09328`), the deadline loop and its catch-up branch, and this round **re-read that jump table out of the PE independently and agrees arm for arm** (`evidence/game-speed.csv`). What is new is the conversion, which needed `SESS-TICK-026`: **one in-game minute is one full tick = 16 sub-ticks**, so an in-game hour is **960 sub-ticks** and an in-game day **23 040**. Multiplying by `1000/R`: index 0…8 gives an in-game hour of **120.0, 96.0, 79.7, 68.2, 59.5, 48.0, 39.4, 33.6, 29.8 s** and an in-game day of **2880.0, 2304.0, 1912.3, 1635.8, 1428.5, 1152.0, 944.6, 806.4, 714.2 s**. At the default index 4 the twelve-hour daylight band therefore lasts **≈ 11.9 minutes of real time** and a whole day **≈ 23.8 minutes** — the scale on which `TERR-LIGHT-110`'s angle sweep is visible, and the reason `TERR-LIGHT-114`'s 20-minute relight period is ≈ 19.8 s rather than something imperceptible

**Confidence.** High for the arithmetic and the ladder (the table is re-read from the image, and the 16:1 ratio is `SESS-TICK-004`'s own gate) / **Medium** for these as *observed* durations: they are the pacer's nominal deadline, and `SESS-CLOCK-005`'s own catch-up branch and no-deadline arm mean a host that cannot keep up lengthens them

**Status.** ● active (extends `SESS-CLOCK-005`)

**Evidence.** [EXP-0116](../experiments/EXP-0116-daylight-cycle/)

### SESS-VIEW-028

**The map view is one object, built once, and its viewport is a function of the screen resolution and of one open panel — nothing else.** It is `campaign+0xd0`: `R0315` allocates `0x3f78` bytes (`L09482`), constructs it with `R0391` (`L06468`, the **only** construction site image-wide — `callto:` 1 hit / 1 owner, and a raw dword scan finds **0** occurrences of that address anywhere, so no pointer table reaches it either) and stores it at offset 0xd0 of the campaign object (`L09483`). It is the object every `CMapView+…` displacement in `claims/terrain.md` and `claims/anim.md` names, settled from two sides: `+0x80` is `TERR-LIGHT-012`'s landscape `P`, and mission entry writes `[campaign+0xd0]+0x80 = 0` (`L06689`). Its rect argument is `(0, 0, screenW − 0xa0, screenH)` (`L09484`…`L09485`) — the screen minus a 160-pixel right strip — and `R1280` turns that into **`+0x64 = (right − left)/32`** (`L09486`) and **`+0x68 = (bottom − top)/32`** (`L09487`), signed divide toward zero, then snaps `rect.bottom` to `top + rows·32` (`L06523`) and sizes the per-frame lattice `+0x6c = (cols+6)(rows+10)·4` (`L09488`) — the same shape `TERR-LIGHT-061` measured from the consumer side. The screen pair has exactly one writer each (`L03602`, `L03603`) and comes from three literal arms in `R0341`. **The spans a consumer needs, in cells, are: 640×480 → 15 columns × 15 rows; 800×600 → 20 × 18; 1024×768 → 27 × 24** (`evidence/viewport.txt`, every immediate re-read from both roots). **And the shipped default is 640×480, so a consumer that selects nothing must open 15 × 15.** The order is: the command line for `-800` (`L09489`), `-1024` (`L09490`), `-640` (`L09491`); then the `RESOLUTION` registry buffer at `L09492` for `-800` (`L09493`) and `-1024` (`L09494`); then **fall through** to the 640×480 arm at `L09495`. That arm is pinned by the bytes rather than by a decode (`docs/INSTRUMENT.md` rule 6): **two branch displacements in the same listing land on it**, `L09496 75 44` and `L09497 74 0c`. The buffer's own fallback agrees — `InitInstance` reads the `RESOLUTION` value (`L09498`) and, when the query does **not** return `ERROR_SUCCESS` (`L09499`, `L09500`), copies the literal `"-640"` into it (`L09501`) — so both the no-switch path and the no-registry-value path terminate on the same arm. This is `TERR-EDGE-026`'s `visCols`/`visRows` given a value. **`+0x64` has one writer image-wide inside this class; `+0x68` has two** — the second is `R0387` (`L06526`), which recomputes rows from a child control's own `+0xc` when child id 2 or 3 exists (`L09502`, `L09503`, `L09504`) as `(((h−1) & ~0x1f) + 0x20)/32`, re-clamps `+0x60` to the new span (`L09505`) and sets the redraw flag (`L09506`). Its four callers (`callto:` 4 hits / 4 owners / 0 orphan) are the open/close pairs the WindowProc runs for messages `0x40e`/`0x40f`, and **mission entry itself invokes them** (`L01648`, `L01649`) to restore the store's `Inventory/IsOpen` and `SpellBook/IsOpen`. So the viewport is fixed per resolution **except** vertically, where an open panel shortens it

**Confidence.** High for the object identity, the rect, both span expressions, the three resolutions and the two-writer enumeration of `+0x68` (every clause is a named instruction; all 130 cited addresses are re-read by `tools/mapview -mode anchor`, and the construction site's uniqueness pairs `callto:` with a raw dword scan, which is `docs/INSTRUMENT.md` rule 7's own instrument) / **Medium** for *which* panel is child 2 and which is child 3: the ids are read, the child class is not decoded. Blind spot, and it is the displacement sweep's own: a wholesale copy of the view object carries no displacement at all

**Status.** ● active

**Evidence.** [EXP-0118](../experiments/EXP-0118-map-view/)

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the named instructions and the paired call and dword scans.

### SESS-VIEW-029

**The scroll origin is a pair of CELL indices at `+0x5c`/`+0x60`, nothing on the map-load path stores to it, and the routine that appears to set it sets `8, 8`.** `EnumRefs disp:5c` (713 hits / 307 owners / 2 orphan) and `disp:60` (602 / 318 / 2 — **the same sweep `MISSION-DROP-011` reports**, mixing `player+0x60` and `mapView+0x60` in one output). The two populations are separated before any attribution, on two independent discriminators: **operand width** — the `Player` field is a `u16` and that row already establishes that no dword hit at this displacement lies in the `Player` method ranges, while every hit taken here is a 32-bit move to or from memory — and **the instruction that loads `this`**, which for the mission-entry pair is a load of the `this` pointer from offset 0xd0 of a base object (`L06692`, `L09507`, `L09508`, `L09509`) and for the rest is the object of the `0x3f78` allocation. Reduced that way there are exactly **five** writers and no others: the constructor's literal **`8`, `8`** (`L09510`, `L09511`); `R1280`'s clamp (`L09512`, `L09513`), which the constructor cannot take because it nulls `+0x80` two instructions earlier (`L09514`); the render's per-frame `+= +0x78` / `+= +0x7c` under a 50 ms gate (`L09515`, `L09516`, `L09517`); and the two mission-entry restores `[View] X` / `[View] Y` (`L09518`/`L06691` in `R0099`, `L09519`/`L06693` in `R0098`) through the `.reg` int getter `R0452` that `MOVE-PARAM-006` already names. **The pair is in cells**, not pixels: the per-frame mesh builder adds it to a loop index to get a world cell (`L09520` adds the value at offset 0x5c of the object to the first loop index, `L09521` adds the value at offset 0x60 of the object to the second) — which is what `formats/terrain/format.md`'s `scrollX`/`scrollY` symbols stand for and what `TERR-EDGE-026` calls viewport-relative. The restore arms cannot *invent* an origin: the default each passes is the field's own current value (`L06690`, `L09522`) and the getter returns that default on a miss (`L06696`), so on a store with no `[View]` section they are no-ops; `R0084` writes the pair back under the same two keys (`L09523`, `L09524`)

**Confidence.** High for the writer set, for the cell unit and for the constructor's literal (a whole-image displacement sweep with its instrument named, both orphan hits read and excluded by address, every store a named instruction, and the two-class ambiguity resolved by width **and** by owner rather than by either alone) / **Medium** for what the restore arms *do in play*: the key names and the getter's miss behaviour are read, but which store backs them, whether a shipped save carries a `[View]` section at all, and whether the restore lands before or after `MISSION-VIEW-019`'s centring were not established. Blind spot: a `memcpy` of the whole object carries no displacement

**Status.** ● active

**Evidence.** [EXP-0118](../experiments/EXP-0118-map-view/)

### SESS-VIEW-030

**The scroll band is `8 <= origin <= dim − 8 − span` on each axis, enforced in four places by the same arithmetic — which answers `TERR-EDGE-026`'s Medium clause and `formats/terrain/format.md`'s standing "how far may the camera scroll".** `R1677(col,row)` clamps `col` to `[8, [this+0x84] − 8 − [this+0x64]]` and `row` to `[8, [this+0x88] − 8 − [this+0x68]]` (`L09525`, `L09526`, `L09527`…`L09528`), `+0x84`/`+0x88` being the map's cell dimensions; `R1678`/`R1679` apply the identical band to an increment (`L09529`, `L09530`, `L09531`; `L09532`, `L09533`, `L09534`); and `R1280` and `R0387` re-apply the upper half whenever the span changes (`L09512`, `L09505`). The `8` is the same figure as the derived sim border (`ALM-TERR-016`) and as the constructor's initial origin, so `TERR-EDGE-026`'s "the camera keeps that band at/beyond the extreme edge" is now an instruction rather than an inference: **the outermost 8 cells of a map are never the top-left of the viewport**, and with that row's own 3–4 cell over-scan the outer ring is reachable as visible pixels but never as the origin. **Consequence a consumer needs**: on a map smaller than `span + 16` cells on an axis the two bounds cross — the lower bound is applied first and the upper second, so the upper one wins and the origin goes **negative** on that axis. `evidence/viewport.txt` gives the threshold per resolution: 31×31 cells at 640×480, 36×34 at 800×600, 43×40 at 1024×768

**Confidence.** High for the band and for its four enforcement sites (named instructions in four routines, the arithmetic identical in all of them) / **Medium** for the small-map consequence: the clamp order is read from the listing, but no shipped map is small enough to exercise it and the behaviour was not observed

**Status.** ● active (answers `TERR-EDGE-026`)

**Evidence.** [EXP-0118](../experiments/EXP-0118-map-view/)

### SESS-VIEW-031

**One window message moves the view — `0x406` — and the image contains exactly five in-engine senders of it, which is the complete inventory of how the camera moves other than by scrolling.** The map view's WindowProc `R0333` dispatches through a byte table at `L01230` into an arm table at `L01231`; resolved by brute force over all 132 index bytes on **both roots, which agree entry for entry**, `0x406` is the **only** value reaching `R1677` (`L01236`…`L09535`), and `callto:R1677` is 1 hit / 1 owner with **0** dword occurrences image-wide, so no vtable or pointer-table route exists either. `EnumRefs re:PUSH.0x406$` gives 6 hits / 6 owners / 0 orphan; one is MFC library code and the rest are: `R1680` (`L09536`) — the **right-button drag**, `ScrollTo(scroll + mouseDelta/8)`, reachable only through the vtable slot at `L09537`, where `callto:` returns **1 hit, 0 owners** and rule 7 is caught in the act; `R0233` and `R0314` — the two 160-pixel panel classes at `campaign+0xd4`/`+0xd8`, i.e. the minimap; `R1681` (`L09538`) — **select group *d* and centre on it**; and `R0509` (`L06683`) — the client packet arm of `MISSION-VIEW-019`. The keyboard adds only the four arrow keys, which go to `R1678`/`R1679` with ±1 (`L09539`, `L09540`, `L09541`, `L09542`) and never through `0x406`. **`R1681` is the party-centring hotkey**: it walks the view's own object map at `+0x9b8`, takes every entry whose `+0x80` matches the requested group, sums `entry+0x8 >> 8` and `entry+0xc >> 8` — the fine-to-cell shift — divides by the member count (`L09543`, `L09544`) and sends `0x406` with **`(meanCol − cols/2, meanRow − rows/2)`** (`L09545`…`L09538`). Its single caller is the key handler's digit arm `0x30`…`0x39` (`L09546`, `L09547`, `L09548`), taken only when `[L00632] != 0` — a latch `VK_MENU` sets (`L09549` compares the key code with 0x12, `L00678`), i.e. **Alt**. A plain digit takes `R1682` and Ctrl+digit takes `R1683`; neither sends `0x406`, so **selecting a group does not move the camera unless Alt is held**. The two sibling latches are settled by the same brute force over the `WM_KEYDOWN` table: `L00627` is `VK_CONTROL` and `L00670` is `VK_SHIFT`

**Confidence.** High for the message being unique and for the sender set (two dense switches resolved by brute force over their own index bytes, `callto:` on the repaired table paired with a raw dword scan, and a regex sweep that prints every push of the constant 0x406 in the image with an attribution that is never blank) / High for the centring expression and for the Alt gate (named instructions) / **Medium** that the two minimap senders are the minimap: their classes are identified by construction site and pixel geometry (`L09550`, `L09551`), not decoded — *amended by [EXP-0211]: upgraded to High. A fresh 30-slot vtable dump at `L01176` (the class TOWN-091 identifies as widget 5, `campaign+0xd4`'s first child, by its own `vt+0x2c` paint routine `R0310`) reads `[0x54] -> R0233` and `[0x60] -> R0314` in the same table (`AI-MINIMAP-157`) — the two senders this row already names are sibling vtable slots of the same class whose paint routine is the live-pixel minimap render `AI-MINIMAP-156` reads to its own terminator, not merely co-located by construction site and pixel geometry*

**Status.** ● active (amended)

**Amended.** The existing row records ● active (amended).

**Evidence.** [EXP-0118](../experiments/EXP-0118-map-view/), [EXP-0211](../experiments/EXP-0211-column-controls/)

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the two resolved switches, the paired call and dword scans and the push sweep.

### SESS-DEFNAME-032

**Closes `SESS-HERO-014`'s Unknown, and corrects its two counts: nothing fills the default-name arrays from a resource — they are `.rdata` string literals, and slot 0 of each is the empty string.** `R1520` is the static initialiser for the male array: `L09552` pushes the string pointer L07960, passes L07956 as `this` and calls `R0473` then nine more pairs at `L09553`..`L09554` with literals `L09555`..`L09556`; `R1519` is the female one, pushes L07959 and passes L07955 as `this`, then six pairs at `L09557`..`L09558` with literals `L09559`..`L09560`. Both `L07960` and `L07959` hold a **zero byte** — the empty string. The tear-down is two `atexit` registrations, `R1684` and `R1685`, each `R1686(base, 4, N, R1687)` with N = 10 and 7 — the array *slot* counts, which is what `SESS-HERO-014` reported as name counts. So the arrays are **10 slots holding 9 male names** (`Biker`, `Vasya`, `Duke Killer`, `Samuil`, `Danath`, `Legolas`, `Fat Sam`, `Ragnar`, `Sir Gerald`) and **7 slots holding 6 female names** (`Lady Moro`, `Reniesta`, `Scilla`, `Red Hat`, `Alice`, `Khisanth`), index 0 empty in both, and face index 0 selects the empty string rather than a name. `EnumRefs refto:L07956`/`refto:L07955` return 3 hits / 3 owners each — the constructor, the destructor registration and the one reader — with 0 orphan, so there is no fourth site and no loader. **Because `rom.exe` is byte-identical on both roots (EXP-0123), these names cannot localise**: a Russian install offers the same English literals

**Confidence.** **High** — every pair is a cited string-pointer push or `this` load from a listing read end to end, the slot counts are the destructor registrations' own arguments, the empty first element is a byte read out of the image, and the enumeration names its instrument with 0 orphan. The names' *spelling* is transcribed from the image's string labels rather than from a byte dump

**Status.** ● active

**Evidence.** [EXP-0143](../experiments/EXP-0143-actor-names/)

### SESS-NAMEGATE-033

**The default-name arrays are unreachable from shipped content, and so is the literal `"Unknown"` beside them.** The block that assigns either is entered only when `R0996(name, "Hero") == 0` — `L09561` pushes the string address L09562, passes the address of the stack slot at frame offset +0x8 as `this`, calls `R0996`, tests the result and branches to `L03505` when it is nonzero — and `R0996` is `strstr` normalised to an offset, so the test is "the template name **begins** with `Hero`". Three independent facts close it: `R0823` builds `PC_<name>.<sex><face>` (`SESS-HERO-014`), which fails the test; **no `Data.bin` `Humans` row name begins with `Hero`** — 0 of 215, on both roots (`evidence/databin-names.txt`); and the byte string `Hero` occurs in **no file of either install**, `rom.exe` included, so nothing can supply one. Inside the block the name is rewritten too: `Mid(5)` then, unless it already begins with `Man`, `"Man_" + that` (`L09563` pushes L09564 = `"Man_"`, then calls `L09565`), which is exactly the `Man_*` naming of `Humans` rows 0..14 — so the gate is a `Hero_<Weapon>` → `Man_<Weapon>` template rewrite that no shipped asset exercises. **The consequence a consumer must not miss:** on the campaign path the actor's name comes from `HERO-TYPED-080` alone, and an actor that reaches `R0656` without the `Hero` prefix keeps whatever the constructor left — the **empty** string. **And there is an out-of-bounds subscript in the dead branch**: with no `.` in the name the parsed face index stays `-1` and the sex flag stays 1 (female), and the guard is a signed compare at `L07957` of the 32-bit local at frame offset -0x10 against 0x7 with a jump when greater or equal, so `L09566` forms the address L07955 plus 4 times that local and computes **`L09567`** — one dword before the array — and passes it as a `CString *`

**Confidence.** **High** for the gate (disassembled, and `R0996` decompiled to `strstr`) and for the corpus absences (both roots, whole-file byte scan, and the complete `Humans` name list) / **High** for the `-1` arithmetic, which is two cited instructions and a signed compare / **Unknown** what the dword at `L09567` holds at runtime and therefore whether that branch faults or names an actor from unrelated data — it is `.data`, not read here

**Status.** ● active

**Evidence.** [EXP-0143](../experiments/EXP-0143-actor-names/)

**Amended.** `HERO-389`: the dword `L09567` is 0 at the start, so the branch without a dot reads address `0xfffffff4`; a fault is concluded from that (not run).

### SESS-START-034

**The new-campaign state exists in separate session, campaign-record and participant objects before play, in a fixed dependency order.** `R0701` calls session construction `R1382`, campaign-record reset `R0757`, and mission-record load `R0755(10)` at `L09568`, `L08431`, and `L09569`. Session construction creates the player list; join case 2 reaches participant factory `R0913` before chargen opcode `0x48` can resolve that `Player` and create the hero. Mission 10's three document entries exist on the campaign record before hero creation and the first tick. **Purse correction:** the `Player` constructor's zero is intermediate; the factory replaces zero with 100 and join applies a zero delta before notifying the client (`PARTY-MONEY-024`)

**Confidence.** High for the call order, object separation and participant dependency (named instructions plus the factory's single caller) / High for the purse correction through `PARTY-MONEY-024`

**Status.** ✔ promoted (amended by EXP-0156)

**Amended.** The existing row records ✔ promoted (amended by EXP-0156).

**Evidence.** [EXP-0154](../experiments/EXP-0154-campaign-start/), [EXP-0156](../experiments/EXP-0156-start-money/)

### SESS-PLAYER-035

**(rom.exe) Session message `0x96` announces one player to the interface, and its four payload fields are the index, the colour slot, an AI flag and the recipient.** The interface dispatcher `R0509` reads the opcode at `msg+0x09` and jumps through two tables; read as data on all three roots, `[L02523 + (0x96-3)] = 0x1d` and `[L02524 + 29*4] = L07224`. That arm reads the payload as one dword at `msg+0x0a`: a mask with 0xffff is the player index (`L07225`, `L07226`), `>> 16 & 0xff` is the colour slot (`L07227`…`L07229`, i.e. the byte at `msg+0x0c`), bit 24 sets the record's `+0x30` bit 0 (`L09570` tests bit 24 of the flag word, then `L09571` sets bit 0 or `L09572` clears it by masking the low byte with 0xfe) and bit 25 becomes a 0/1 flag at `+0x500` of the frame object the handler fetched at entry (`L09573` tests bit 25 of the flag word, `L09574`). The arm looks the index up in the array at `view+0x9a4` and, when the slot is empty, allocates `operator new(0x48)` and runs `R0510(index, colour)` (`L09575`…`L07230`); it then copies a 31-byte name from `msg+0x0f` into `record+0x10` and NUL-terminates at `record+0x2f` (`L09576`…`L09577`). Exactly two instructions in the image write `0x96` at `msg+0x09`. `L07235` in the session-join handler `R0910`, which broadcasts (`L07256` writes `0` to `msg+0x07`) and fills `msg+0x0a` from `Player+0x04`, `msg+0x0c` from `Player+0x44 - 1` or `Player+0x04 & 0x0f`, and `msg+0x0d` from `Player+0x28 != 0` ORed with a second bit (`L09578` derives the low bit from the nonzero flag, `L09579` masks the second source with 0x2, `L09580` stores the combined byte at offset 0xd of the buffer); and `L07231` in `R0081`, which addresses one recipient (`L09581` stores a 16-bit value at offset 0x7 of the buffer), iterates the player manager `[L00380]` skipping the recipient itself, and always fills `msg+0x0c` with `Player+0x04 & 0x0f`. `R0081` has two callers, `R0910` at `L00186` and the mission-entry handler `R0131` at `L07241`; `R0131` builds no `0x96` of its own. So the interface's player table is built entirely from this one message, and `PAL-SHADE-012`'s shade slot is its `+0x0c` byte

**Confidence.** High (the dispatch is read as data on three roots rather than off a listing; both senders are located by a byte-store immediate sweep, `disp:9` filtered to byte writes over 216 hits, whose blind spot — a store through an address formed by adding 9 to a base — would still have to reach a message object no other code builds; every cited instruction is re-read from raw image bytes on three roots with 0 mismatches) / Medium (bit 25 of the payload dword: its consumer at `view+0x500` was not read, and neither sender sets it — `L09582` and `L09578` both produce `0` or `1` in bit 0 and `L09579` a `2` in bit 1)

**Status.** ● active

**Evidence.** [EXP-0180](../experiments/EXP-0180-shade-select/)

### SESS-START-036

**(rom.exe) The client mission start loads the map and then emits the mission-entry message; the join-then-start path suppresses the map load.** `R0099` calls the map load `R0512` at `L06688`, taken only when its own argument is 0, and the opcode-`0x04` sender `R0545` at `L03843`. `R0545` has exactly one caller. `R1284` is the other entry: it calls `R0912` at `L06709`, reaching `R0644` and opcode `0x02`, then calls `R0099` at `L06711` with a non-zero argument, so on that path the join runs first and no map is loaded. Both opcodes are decoded as data out of the session dispatcher's own table B — `[L00564 + n]` indexing `[L03265]` — which maps `0x02` to arm `L09380` (the join sender `R0910`, called at `L09583`) and `0x04` to arm `L06671` (the mission-entry handler `R0131`, called at `L06672`). `R0131` builds no `0x96`; it calls the catch-up sender `R0081` at `L07241`. Table A, selected when message `+0x04 >= 1` (`L09584`/`L09585`), holds 19 arms over opcodes `0x14..0x26`; table B holds 189 over `0x02..0xbe`, 161 of them the default `L08617`

**Confidence.** High (the opcode-to-arm mapping is read as data from the image on three roots rather than off a listing; each call site is a named instruction re-read from raw bytes, 0 mismatches) / **Medium** (that these two are the *only* mission starts: `R0545`'s single caller is a direct-call enumeration, and a virtual reach would not appear in it)

**Status.** ● active

**Evidence.** [EXP-0181](../experiments/EXP-0181-owner-colour-rule/)

### SESS-COMPOSE-056

**The pixel draw target is a set of globals rather than a property of a surface: three DirectDraw lock routines and two direct writers all publish into the same `DDSURFACEDESC` at `L01509`, so which memory a pixel primitive writes to is decided by whatever set the target last.** Each lock routine owns one surface global and one nesting counter and passes `L01509` to that surface's `vt+0x64`: `R0346`/`R0312` on `[L01458]` with counter `[L09586]`, `R0358`/`R1688` on `[L01452]` with counter `[L09587]`, and `R0357`/`R0369` on `[L01451]` with counter `[L09588]`. The three counters are consecutive dwords, and the two pairs read here are not symmetric. `R0346` with `[L09586]` non-zero increments the counter at `L09589` and returns without locking and without refreshing the descriptor, while `R0312` unlocks whenever the counter is non-zero, at any depth, and decrements in both arms. `R0357`'s nested arm at `L09590` does not increment, and `R0369`'s zero arm at `L09591` does not decrement. A consumer implementing either pair as an unconditional Lock and Unlock diverges in the nested case. The third pair's nested arm at `L09592` was not read. The descriptor's `+0x24` (`[L01168]`) is the pixel pointer and its `+0x10` (`[L01511]`) the row stride; `L01510` stores the 32-bit constant 0x6c to `[L01509]`, the size store `DLG-DIM-013` already names. A scan of every section's raw extent for the stored dword `L01168` returns 90 references, of which exactly five are writes and 85 are reads. Three writes restore the pointer after a nested lock (`L09593` in `R0351`, `L09594` in `R0355`, `L09595` in `R0356`). The other two set the target with no Lock at all. `L09596` in `R1689`, a store of the pointer to `[L01168]`, takes the pointer from the field at offset 0x10 of the source object plus 8 and then sets `[L01169]`, `[L09597]` and `[L01511]` from the same object at `L09598`, `L09599` and `L09600`. `TOWN-358` already publishes that routine and those four globals, in its own terms: `R1689` computes `this+0x10 + 8` and the object's width and stride through `vt+0x20`/`vt+0x24`/`vt+0x30`. It adds what this experiment did not look for. `R1689` is `+0x28` of the vtable at `L04339` and of the vtable at `L09601`, so an object sets the draw target to its own buffer through a parameterless virtual call, and `R0897` then reads `[L01168]` and `[L01511]` and stores bytes into that buffer at `L04344`. The second direct writer, `L09602` in `R1690`, has no published row; it also writes the descriptor size by hand at `L09603`. `R0351` shows the target is shared by interleaving two locks: the call to `R0346` at `L01444`, loads of `[L01511]` at `L09604` and of `[L01168]` at `L09605`, then the call to `R0357` at `L01445`, loads of `[L01511]` at `L09606` and of `[L01168]` at `L09607`. The first pair becomes the copy's source pointer and pitch and the second its destination, so the two reads of the same two addresses must return different values for the copy to move any pixel. Neither unlock clears the pointer, which is why `R0351` restores it by hand at `L01454`, a store back to `[L01168]`, between the two unlocks, and why it leaves the primary's pitch in `[L01511]`. `[L01451]` is the surface attached to the display: `R0351` compares its `vt+0x60` result against `0x887601c2` and calls `vt+0x6c` on it when they match (an indirect call through slot +0x60 of the object's table at `L09608`, a compare of the return value with 0x887601c2 at `L09609`, an indirect call through slot +0x6c at `L09610`), and `R1200`, the routine that writes a `.bmp`, reads the same global. Call-site totals in `.text`: `R0346` 85, `R0312` 88, `R0357` 9, `R0369` 9, `R0358` 3 (`L09611`, `L09612`, `L09613`). Both preserved roots carry one `rom.exe` by sha256 (`evidence/input-manifest.json`), so measuring both is one measurement and not corroboration (`evidence/composition-sites.txt` sections A, C and E)

**Confidence.** High for the shared draw target and for the writer enumeration. The alternative excluded is that each surface carries its own descriptor and a primitive selects one: the two reads inside `R0351` name the same two addresses and must yield different values, and all three lock routines push the same `L01509`. The writer set is a stored-dword scan over every section's raw extent and each of the five was read to its instruction; a store through a computed address would be invisible to it. **Medium** for `+0x24` and `+0x10` being the documented `lpSurface` and `lPitch` fields rather than only the two fields these routines use: the offsets are read off use, and nothing in the image names them

**Status.** ● active

**Evidence.** [EXP-0217](../experiments/EXP-0217-cursor-composition-order/)

### SESS-COMPOSE-057

**`R0351` is the present, and its order is fixed: overlays are composited into the back surface, then one rectangle is copied to the primary surface, then the back surface is restored.** Read `R0351` to its `RET`. The order is the call through `[L01437]` at `L09614`, USER32 `IntersectRect` by the image's own import directory, intersecting the caller's rectangle with the screen rectangle at `L03339`; `L09615` to `L09616`, a restore loop taken while `[L01451]`'s `vt+0x60` returns `0x887601c2`; `L01428` pushes the saved pointer and `L01427` passes L01181 as `this` for the call to `R0345` at `L01426`, the overlay composite, which takes the clipped rectangle and locks and unlocks the back surface itself; a width and height test at `L09617` and `L09618` that returns without copying when either is zero or negative; `L01444 CALL R0346` and the source pointer; `L01445 CALL R0357` and the destination pointer; the call to `R0353` at `L01446`, the copy; the calls at `L01453` to `R0369` and at `L01455` to `R0312`; and `L09619` pushes the saved pointer and `L09620` passes L01181 as `this` for the call to `R0359` at `L01456`, the overlay restore. `R0353` is a generic 16bpp rectangle copy whose two pointers and two pitches are stack arguments, and it has 11 call sites; only `L01446` is inside `R0351`. `R0351` has 7 direct call sites (`L09621`, `L09622`, `L09623`, `L09624`, `L01484`, `L01448`, `L09625`), 0 relative branches and 0 stored pointers. `L01484` is inside `R0364`, which builds the whole client rectangle first; `L01448` is inside `R0354`, the widget present slot `TOWN-063` reads (`evidence/disasm-listings.txt`, `evidence/composition-sites.txt` sections A, B, C2 and D)

**Confidence.** High for the order and for the routine's own reference count. Every step is a named instruction in a listing read from the routine's first byte to its `RET`, and the reference count pairs a direct-call scan with a relative-branch scan and a stored-dword scan over every section's raw extent, which is the complete reference set for a fixed address in this image short of a computed target. The alternative excluded is that the overlay composite is one step of a longer chain that continues after the copy: `R0345` and `R0359` have one call site each in the whole image, and both are in this routine

**Status.** ● active

**Evidence.** [EXP-0217](../experiments/EXP-0217-cursor-composition-order/)

### SESS-COMPOSE-058

**The display surface object `[L01451]`, which other rows of this experiment call the primary surface, is referenced 16 times in the image, 15 of them inside the display module, and its pixels are published into the draw target by one routine with nine call sites, none of them widget code.** A scan for the stored dword `L01451` over the raw extent of every section returns 16 hits, all in `.text` (each address is the position of the dword itself, so the instruction reading it begins one or two bytes earlier). Ten are reads, three are stores (`L09626` and `L09627` in the creation routine `R1691`, `L09628` in `R1692`), and three pass the address by reference (`L09629`, `L09630`, `L09631`). The containing routines are `R1693`, `R1691`, `R0357`, `R0369`, `R1692`, `R1694`, `R1242`, `R0351`, and `R0719`. The last is the only one outside the display module: `L09632` loads `[L01451]`, `L09633` passes it as the argument and `L01457` calls `R0360`. It hands the surface object to `R0360` and does not lock it; `R0360` was not read. `R0357` is the only routine that passes `L01509` to this surface's `vt+0x64`, and it has 9 call sites. Each window was read: `L01492` (`R0324`, one save-under and the cursor blit, unlock `L01496`, `AI-CURSOR-222`); `L01497` (`R0325`, one restore through slot +0x34 of the held object's table, unlock `L01498`); `L09634` (four `R0352`, one `R0311`, unlock `L09635`); `L09636` (four indirect calls through slot +0x34, unlock `L09637`); `L09638` (`R0352`, `R0371`, unlock `L09639`); `L09640` (one indirect call through slot +0x34 of the object's table, unlock `L09641`); `L09642` (inside `R1200`, which writes a `.bmp`); `L09643` (inside `R1695`, which has no reference of any kind, `SESS-COMPOSE-060`); and `L01445` (inside `R0351`, whose window holds one call, the copy at `L01446`). The six cursor-manager windows have callers all within `R0321`-`R1214`. No window contains `R0366` or `R0354`, the two entry points of the widget tree (`SESS-COMPOSE-059`). Paint outside these nine windows writes into whichever surface last set the draw target, which is the back surface at `[L01458]` for the widget tree, the third surface at `[L01452]` inside `R0355` and `R0356`, or a non-DirectDraw bitmap after `R1689` (`SESS-COMPOSE-056`). `AI-MINIMAP-156` is an independent instance of the first: it reads `R0310`, the minimap's own paint routine, to its `RET` and finds it writing through `[L01168]` and closing with `R0312` (`evidence/composition-sites.txt` sections A and C)

**Confidence.** High for the 16-reference enumeration, its classification, the nine call sites and the contents of each window. The scans are complete population sweeps over fixed addresses: a stored-dword scan over every section's raw extent, and a direct-call scan over `.text`. **Medium** for the wider statement that no widget paint reaches the display surface. What is established is that no widget entry point is inside any of the nine windows. It does not exclude a paint that runs after a window with the draw target still naming the display surface, because `R0369` does not clear `[L01168]`: `R0351` closes that case for itself by restoring the pointer at `L01454`, and the other eight windows were not followed past their unlock. Two blind spots: a section's virtual tail beyond its raw extent holds no bytes in the file and cannot be scanned, and an address computed at runtime rather than stored would be invisible to both sweeps

**Status.** ● active

**Evidence.** [EXP-0217](../experiments/EXP-0217-cursor-composition-order/)

### SESS-COMPOSE-059

**The widget present slot `TOWN-063` names is carried by 96 vtables, and the draw slot beside it by 93; three vtables override the draw slot.** A scan for the stored dword `R0354` returns 96 hits, every one in `.rdata`, and the same scan for `R0366` returns 93. All 96 sit in a repeating four-address neighbourhood whose second entry is `R0354`. In 93 of them the entry before it is `R0366`, and in 77 of those 93 the next two are `L09644` and `R1696`. The other 16 carry a different pair in the two slots after `R0354`: `L09645` at eight vtables, `L06425` at four, `R1268` at three and `L09646` at one. For those 77 that is the `+0x34`, `+0x38` and `+0x40` layout `TOWN-063` and `TOWN-266` read directly from four top-level room-view vtables and one child vtable; the divergence of the other 16 is in the two slots after the present slot, not in the present slot itself. The three that carry something else in the slot before `R0354` are `L01486` holding `R0365`, `L09647` holding `L09648`, and `L09649` holding `L09650`. `R0365` is 0x1d bytes long and does exactly three things: `L01487 CALL R0346`, `L01488 CALL R0366`, `L01489 CALL R0312`, so it is the base draw bracketed by a back-surface lock and unlock. This extends `TOWN-063`'s reading from 4 vtables and `TOWN-266`'s from 5 to the whole image, and adds nothing to either row's own content (`evidence/composition-sites.txt` section C2)

**Confidence.** High for the three counts and for the three overriding slots, which are stored dwords read out of `.rdata`. Both preserved roots carry one `rom.exe` by sha256, so measuring both is one measurement. **Medium** for reading each hit as a vtable slot rather than as any other stored pointer: the evidence is the repeating neighbourhood, its agreement with two published rows that read the slots directly, and the fact that the two slots after the present slot vary in four distinct groups while the present slot itself does not, which is what a class hierarchy looks like and is not a vtable enumeration performed here

**Status.** ● active

**Evidence.** [EXP-0217](../experiments/EXP-0217-cursor-composition-order/)

### SESS-COMPOSE-060

**Two routines in the display module have no reference of any kind, and one of them has the shape of the present.** `R1695` and `R1697` each return 0 direct call sites, 0 relative branches and 0 stored pointers. `R1695` locks the primary surface at `L09643`, calls `R1698` at `L09651` and unlocks at `L09652`; `R1698`'s only reference in the whole image is that one call site, so it is unreachable as well. A reader looking for the routine that composites the cursor onto the screen will find `R1695` first, because it sits between the cursor helpers and `R0351` and locks the primary surface around one cursor-manager call. It is not the composition path. Instrument: sections A, B and C2 of `evidence/composition-sites.txt`, which are a direct-call `E8` scan of `.text`, a relative-branch scan of `.text` for `E9`, `EB`, `0F 8x` and `7x` forms, and a stored-dword scan over the raw extent of every section

**Confidence.** High for the absence, scoped to those three scans, which together are the complete reference set for a fixed address in this image short of a target computed at runtime. **Low** for these being dead code rather than reached some other way: no fourth reference form was searched for, and their purpose was not established

**Status.** ● active

**Evidence.** [EXP-0217](../experiments/EXP-0217-cursor-composition-order/)


`EXP-0217` was allocated ids `SESS-COMPOSE-056`..`SESS-COMPOSE-063` of `claims/session.md` (8 ids)
and spent five of them, `SESS-COMPOSE-056`..`SESS-COMPOSE-060`. **`SESS-COMPOSE-061`,
`SESS-COMPOSE-062` and `SESS-COMPOSE-063` are returned unused**, and remain spent: they must never
be allocated again.
The next free `session.md` id is therefore `SESS-COMPOSE-064`.

## Authored Player control

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-072 | Roster transfer reuses the manager first entry only when server+0c is zero, roster ordinal is 1 and manager count is 1. | High / Medium / Unknown | ✔ promoted | [EXP-0351](../experiments/EXP-0351-authored-player-control/) |
| SESS-073 | Matrix registration stores byte(Player+28) in M[idx,0] and overwrites that byte with 0 only when the complete dword equals 2. | High / Unknown | ✔ promoted | [EXP-0351](../experiments/EXP-0351-authored-player-control/) |
| SESS-074 | The two retained message96 senders emit SETNZ of the complete Player+28 dword in bit0; the join sender also sets bit1. | High / Unknown | ✔ promoted | [EXP-0351](../experiments/EXP-0351-authored-player-control/) |
| SESS-075 | The bounded control study verifies 9047 instruction extents and catalogs 52 positive sites; unseen control consumers remain Unknown. | Medium / Unknown | ✔ promoted | [EXP-0351](../experiments/EXP-0351-authored-player-control/) |

### SESS-072

Roster transferR0423 reuses the manager first entry only when server+0c is zero, roster ordinal is 1 and manager count is 1. The complete first/count helpers read manager+04/+0c; reuse does not look up the name. Otherwise it constructs a Player, copies name, control and authored ordinal, and registers it. Both arms finally copy the complete CPlayer+30 dword to Player+28 and colour low-byte+1 to Player+44. Reuse leaves Player+08 unchanged. Participant factoryR0913 instead queries Self only when server+0c is zero; a found object is reused, otherwise it allocates. Both arms write Player+28=0 before registering only a new object. Existing-Player transfer executes whole; new transfer starts after construction, and factory controls supply an explicit name-lookup result. Native campaign/loose-map object identity and ordering remain unobserved.

**Confidence.** High for local predicates/stores; Medium for cut-composed identity; native ordering Unknown

**Status.** ✔ promoted

**Evidence.** [EXP-0351](../experiments/EXP-0351-authored-player-control/)

### SESS-073

Matrix registrationR0263 first stores byte(Player+28) in M[idx,0], then overwrites that byte with 0 only when the complete dword equals 2. It never changes Player+28. M[0,idx]=1; each live slot1..49 uses zero/nonzero tests of column0 to select template bytes, and M[idx,idx]=2. With constructor template(1,1,0,0), hostile relations occur between different zero/nonzero classes, not between every unequal pair of stored bytes. Thus control0x100 produces column0=0 while remaining nonzero to dword consumers;2 produces 0 whereas0x102 produces 2. Thirty-two complete matrix vectors use default and asymmetric templates. In the actual manager registration suffix, zero control derives Player+2c scan mask while nonzero clears that word; callL09653 invokes the matrix only when globalL00004 is nonnull. Map transferL09654 precedes construction/publication of the new session and the authored relation-row loop; this local order does not establish the old global value or native join ordering.

**Confidence.** High for local instructions, complete matrix controls and bounded caller suffix; native session sequence Unknown

**Status.** ✔ promoted

**Evidence.** [EXP-0351](../experiments/EXP-0351-authored-player-control/)

### SESS-074

The two retained message96 senders convert the complete Player+28 dword to SETNZ, emitting0/1 in byte+d bit0; the join sender independently ORs bit1. HandlerL09655..L09576 changes only CPlayer+30 bit0 by a bitwise or or a mask on the low byte and a dword store, preserving its other31 bits. Its indexed constructor initializes the field to 0, so a newly created message-derived CPlayer carries0/1; this is a separate origin from a map-authored CPlayer. Player serializerL09656 passes the full control dword toR0685; loadL09657 passes its address toR0686. Their buffered helpers write/read4 bytes and advance the cursor4. Forty-eight sender controls,32 interface projection controls using two destination sentinels, and 32 original serializer field controls distinguish this projection from persistent u32 storage. Full native SAVE/reload and later interface aliases remain unobserved.

**Confidence.** High for local width/projection and buffered-field operations; native I/O, UI and lifecycle Unknown

**Status.** ✔ promoted

**Evidence.** [EXP-0351](../experiments/EXP-0351-authored-player-control/)

### SESS-075

The bounded control study reads 66 complete routines,6 windows and 3 data ranges, independently verifies 9047 selected instruction extents/operations and initialized program memory against the identical lawful EN/RU images, and catalogs 52 positive sites. The repaired-image census visits 475706 instructions and emits 5024 scalar-displacement/immediate candidates around28/30, including overlapping starts; raw pointer matches and unresolved call targets remain visible. It is not a complete Player pointer-flow analysis: arbitrary advanced pointers, whole-object moves, library/OS paths and indirect/native aliases remain open. Map-copy ownerR0504 has two calls to the full CPlayer copy constructor and no reference to its own entry in the retained Ghidra reference set; that is not runtime unreachability.489 bounded original-x86 vectors discriminate selected local alternatives using declared synthetic objects/services. No original game/editor process, owner save, native load/join/tick/UI/save, nor editor property round-trip was observed.

**Confidence.** Medium for bounded search/composition; listed native and alias frontiers Unknown

**Status.** ✔ promoted

**Evidence.** [EXP-0351](../experiments/EXP-0351-authored-player-control/)

## Random stream threads and reseeds

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-082 | `rom.exe` has six secondary thread entries with creator code; only the unlaunched server loop `R0261` can reach `rand` or `srand`, so the draws run on the main thread, and no image-created thread runs sound or video. | High / Medium | ✔ promoted | [EXP-0507](../experiments/EXP-0507-random-stream/) |
| SESS-083 | The main thread's stream starts at seed 1 and draws at start-up before sound initialisation reseeds it from `timeGetTime`; mission and save load reseed from `time(0)` before their first direct draw. | High / Medium / Unknown | ✔ promoted | [EXP-0507](../experiments/EXP-0507-random-stream/) |

### SESS-082

- **Census.** The `CreateThread` import `L13586` is referenced by CRT
  `_beginthread` `R0457`, `_beginthreadex` `R1676` and an unreferenced
  thunk `L13587`. `_beginthread` has seven call sites in six image
  functions. `_beginthreadex` is called only by MFC `CWinThread::CreateThread`
  `L13588`, whose callers are `L06389` and the library wrappers `L13589`
  and `L13590`, which have no reference. The image has no TLS directory and
  no `_beginthread`, `timeSetEvent`, `SetTimer`, `QueueUserWorkItem` or
  `CreateTimerQueue` string (`SESS-TIMER-022`).
- **Threads.**

  | Thread | Entry | Creator | Closure | Reaches |
  |---|---|---|---|---|
  | server loop | `R0261` | `R0456`, no reference | 1630 | `rand`, `srand` |
  | map scan (`*.alm` list) | `L13591` | `L06389`, slot `+0x78` of window vtable `L06390` | 162 | none |
  | Winsock receive | `L13592` | `L13593`, `L13594` | 125 | none |
  | Winsock accept | `L13593` | `L13595` | 111 | none |
  | Winsock accept | `L13596` | `L13595` | 91 | none |
  | DirectPlay receive | `L13597` | `L02814`, `L02815` | 469 | none |

  A closure follows direct calls and tail jumps from the entry, plus the slots
  of each vtable whose constructor store was read (map scan: map-info and file
  objects; DirectPlay receive: the network object and its packets, including
  the network pump `R2085` reached on the destroy-player path).
- **Main thread.** MFC InitInstance `R0326`, OnIdle `R0560` (the
  simulation tick through `R0260`, `R0454`, `R0455` and the bootstrap
  `R0099`) and the frame window procedure `R0701` run there.
- **Sound and video.** DirectSound is created on the main thread inside sound
  initialisation `R0576`. The music service `L13584` runs from OnIdle
  through the frame `+0xc4` callback `L13598`. No image function pointer is
  passed to a `dsound`, `ddraw`, `winmm` or `smackw32` import. `L13599` has
  the timer-callback shape and no reference.
- **Seed state.** A CRT thread block starts at seed 1 (MAGIC-279). The server
  loop, if launched, would start at 1 and reseed only through
  `R0414` → `R0077` → `R0124` (`time(0)`).

**Confidence.** High for the creation census and the creator-site entries.
Medium that no launched secondary thread reaches `rand`: every non-library
computed call in the five closures is classified (22 resolved for map scan;
9 resolved and 17 COM for DirectPlay receive), library routines at or above
`L13600` are not followed, and one call is unresolved, the deleting
destructor `L13601` of a packet list element. None of the 47 data-stored
functions that reach `rand` by direct calls has the deleting-destructor shape
(216 inventory functions have it).

**Unknown.** A library path that dispatches into game code on a launched
secondary thread; a destructor reaching `rand` through a further computed
call. Searched: the five launched closures with library routines unfollowed.
A native trace of `rand` return addresses with thread IDs would settle both.

### SESS-083

- **Start-up, seed 1.** InitInstance runs, in this order: the default hall of
  fame `L03693` at `L13602`, only when `famehall.dat` fails to open or is
  empty (`FAME-SEED-015`), 9 draws; the screen builder `R0315` at
  `L13470`, which constructs four item-star grids, one through `L09896`
  and three through the screen `L13603` → `R1733` → panels
  `L13604`, `L13142`, `R2172` → `L13605`; each grid constructor
  `L13606` calls `R2171`, 1024 iterations of x then y, each
  `rand()/511 + 8` (`ITEM-STARPIX-098`), 2048 draws; then `R2048` at
  `L13607` → `R0576`, whose first act is `srand(timeGetTime())` at
  `L12227`; then the music routines `R2035` and `R1658`. The grids
  therefore hold draws 1..8192 of seed 1, or 10..8201 after the fame fallback.
- **Reseed sites.**

  | Site | Routine | Operand | Reached from |
  |---|---|---|---|
  | `L12227` | sound initialisation `R0576` | `timeGetTime` | InitInstance; frame messages `0x438` (arm index 2) and `0x435` through `R2048` |
  | `L12228` | `R1716` | `timeGetTime` | scenario constructor `R0967` through `R1304`, from frame messages `0x425`, `0x419`, `0x440`, `0x452`, `0x47e`, `0x481`, and `0x44c` (handler `R0709` through `R1666`, `R1667`); first call of mission load `R0512` (`L13608`) |
  | `L00376` | AI manager constructor `R0124` | `time(0)` | `R0077` from map loader `R0128` (`L00977`) and scenario deserialiser `R0414` (`L08510`); `R0414` from `R1305` (save branch of `R0512`; message `0x419`) and `R0804` through `R0084` (messages `0x442` and `0x44c`, handler `R0709`; session command dispatcher `R0061`) |

  Five further callers of `R0124` have no reference.
- **Mission load.** `R0512` reseeds from `timeGetTime`, then takes the
  save branch `R1305` or the map loader `R0128`; each reaches the
  `time(0)` reseed before any directly reached draw. The draws that follow —
  the map loader's `R0151` and `R1603`, then `R1575` and, on
  multiplayer maps, the scatter `R0945` (`ITEM-SPAWN-027`) — and every
  later main-thread consumer use that `time(0)` seed until the next reseed.
- **Stream.** Every site runs on the main thread (`SESS-082`) and reseeds its
  block.

**Confidence.** High for the sites, operands, callers and the order of direct
calls in InitInstance and the load routines. Medium that no computed call
draws between them, which fixes the exact seed-1 count. Unknown for clock
values.

**Unknown.** The poster of message `0x435` (no decoded inventory instruction
has the immediate) and of `0x438` with wParam 2; whether slot `+0x78` of that
screen's vtable `L03649` (`R1733`) runs again after start-up and rebuilds
three grids from the running stream (23 game-code computed `+0x78` calls are
unresolved); the runtime order of consumers between reseeds. A message-hook
trace of the frame window and a breakpoint on `R1733` would settle the
first two.


## Counter start values

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-084 | `server+0x00`/`+0x04` have eight stores in server routines and two archive reads: the constructor, the fresh-map mission start and the mission end store 0, two increments advance them, and SAV LOAD reads both. | High / Medium | ✔ promoted | [EXP-0521](../experiments/EXP-0521-session-clock/) |
| SESS-085 | When `R0099` loads a map (argument 0) it forces the fresh-map arm of `R0512`, which stores sub-tick 0 and full tick 0 after the map load; the restore arm skips both stores. | High / Medium | ✔ promoted | [EXP-0521](../experiments/EXP-0521-session-clock/) |
| SESS-086 | `R0099` runs one stepper call itself after the map load or SAV restore, so a mission's first sub-tick runs inside its start; from (0, 0) it leaves sub-tick 1, full tick 0. | High / Medium | ✔ promoted | [EXP-0521](../experiments/EXP-0521-session-clock/) |
| SESS-087 | LOAD replaces the server, restores both counters from the file and enters the mission without the map load, so a loaded mission starts from the file's pair; that a defeat restart is such a LOAD is Medium. | High / Medium | ✔ promoted | [EXP-0521](../experiments/EXP-0521-session-clock/) |
| SESS-088 | The server outlives a mission on the town and mission-to-mission edges, but no route carries a counter into the next mission: mission end stores 0 in both, and the next start stores 0 again. | High / Medium | ✔ promoted | [EXP-0521](../experiments/EXP-0521-session-clock/) |

### SESS-084

- Population: EN `rom.exe` (SHA-256 `942e9b72…7d03`, identical to RU), capstone linear decode of
  `.text`, 554 722 instructions, 14 468 routine starts. Instrument `flow.py`: an intra-routine
  register and EBP-frame-slot tracker seeded by every load of `[L00285]`, by ECX at the entry
  of each server method (fixed point, 29 routines) and by the argument slot of each routine that
  receives the pointer as a pushed argument (7 routines). It reports stores, read-modify-writes and
  string stores at displacement 0..7 of a tracked base, address arithmetic of 1..7, and every push
  of the tracked pointer.
- Stores found (9: eight in server routines, one in the archive reader):

  | Site | Routine | Field | Value |
  |---|---|---|---|
  | `L14079` | constructor `R0967` | `+0x04` | 0 |
  | `L14080` | constructor `R0967` | `+0x00` | 0 |
  | `L14081` | mission load `R0512`, fresh-map arm | `+0x00` | 0 |
  | `L14082` | mission load `R0512`, fresh-map arm | `+0x04` | 0 |
  | `L14083` | mission end `R0826` | `+0x00` | 0 |
  | `L14084` | mission end `R0826` | `+0x04` | 0 |
  | `L04050` | stepper `R0147` | `+0x00` | `+0x00 + 1` when the new `+0x04 % 16 == 15` |
  | `L05394` | sub-tick `R0193` | `+0x04` | `+0x04 + 1` |
  | `L14085` | archive reader `L09854` | `+0x00` | the next file dword |

- The SAV load arm of `R0414` passes `server+4` (`L14086` adds 4) to the dword reader
  `R0686` at `L14087`, then `server` itself at `L14088`; `R0686` forwards the pointer to
  `L09854`, whose store `L14085` is the row above. So `+0x04` is read first and `+0x00` second,
  in `SAV-HEAD-025`'s order, before the world-half flag.
- The mission end `R0826` also stores 0 at `+0x80` and `+0x2c` (`L14089`, `L06209`) and
  then sends opcode `0x64` with the value `+0x04 + 1`, that is 1, through `R0611` (`L14090`…`L14091`).
- The other pushes are classified: the queue drain `R0191` (twice), operator delete `R0525`
  (teardown `R1303`), the CString helpers `R0473` and `L09565` and an unpaired `PUSH ECX`
  frame reservation (`L14092`, `L14093`, `L14094`, `L14095`), and `L14096`, which never
  reads its stack slot.

**Confidence.** High for the stores at `L14079`, `L14080`, `L14081`, `L14082`, `L14083`,
`L14084` and `L04050`, their routines and values: each is a named instruction in a window read in
this experiment (`w01`, `w03`, `w13`, `w12`). High for `L05394` and its value `+0x04 + 1` by
`SESS-TICK-004`, whose windows this experiment did not re-read. Medium for the archive reader's
store `L14085`, the value "the next file dword" and the forwarding `R0686` -> `L09854`:
they are scan lines of `s03-flow-writers.txt` without a listing, and the `+0x04`-then-`+0x00` read
order rests on `w06` (`L14086`…`L14088`) and that scan. Medium that the list is complete: the tracker is linear across
branches, does not follow the pointer through another global, a heap field, an indirect call or an
argument of a routine without an EBP frame (the queue drain `R0191` receives the pointer that
way, so the command dispatcher `R0061` and its arms are covered only where they load
`[L00285]` themselves), and does not see a bulk copy whose destination register was not
tracked. `SESS-TICK-004`'s Medium on the uniqueness of its two increments is unchanged; this scan
found no third.

**Unknown.** A writer in the untracked population above. A native write watchpoint on the first
eight bytes of the server object across new game, mission start, mission end and LOAD would settle
it.

### SESS-085

- `R0099` reads its argument into EBP at `L13682`. With 0, and campaign `+0x6b8` nonzero
  (`L14097`), it stores the difficulty at `server+0x84` (`L12630`), stores 0 at `server+0x154`
  (`L14098`) and calls `R0512` at `L06688`.
- `R0512` branches on `server+0x154` at `L14099`. Zero takes the fresh-map arm: the map
  loader `R0128` at `L07873`, then on success the conditional readers of `L08255`…`L14100`
  and the stores of 0 at `L14081` (`+0x00`) and `L14082` (`+0x04`). Nonzero takes the restore
  arm: `R1305("game0000.sav")` at `L14101`, whose success jumps from `L14102` to `L14103`,
  past both stores.
- `R0512` has two direct callers, `L06688` and `L09338` (`R1662`); it is referenced
  by no stored address (raw dword scan, all sections, 0 hits). The map loader's only caller is
  `L07873` (`SESS-LOAD-009`). So every mission whose map is loaded from its `.alm` passes the two
  zero stores after the load.
- `R0099` has three direct callers and no stored-address reference: `L03842` and `L07366`,
  which push EDI, 0 from `L11306` (`SAV-1201`), and `L06711` in LOAD, which pushes 1
  (`SESS-087`). A mission that loads its map therefore starts through one of the first two, or
  through the unsearched `L09338`.
- Original corpus witness: the restart slot `game9999.sav` holds sub-tick 1, full tick 0 in 5 of 5
  saves of the five census directories (missions 10, 10, 20, 30, 41; `SAV-1210`), the pair `SESS-086` predicts from (0, 0).

**Confidence.** High for the forced `+0x154 = 0`, the branch, the two stores and the restore arm's
jump past them, and for (0, 0) on the five corpus missions. Medium that no other writer runs
between `L14082` and the first sub-tick on every map: that rests on `SESS-084`'s Medium
completeness.

**Unknown.** Whether `R1662`, the second caller of `R0512`, is ever reached (no direct or
stored-address caller was searched for it here); on that path, with `server+0x154` nonzero, the
counters would keep `game0000.sav`'s pair.

### SESS-086

- After the map load or restore, `R0099` tests campaign `+0x6b8` at `L08408` and, when it is
  nonzero, calls the stepper `R0147` on the server at `L03780`, for either argument value.
- The stepper returns unless `server+0x2c != 0` (`L02033`); the fresh-map arm stores 1 there at
  `L06208`. It tests the phase slots 6 and 12 on the old sub-tick (`L12296`…`L00281`,
  `L14104`…`L14105`), calls the sub-tick `R0193` at `L01863`, then increments the full
  tick only when the new sub-tick modulo 16 is 15 (`L09325`…`L04050`).
- From (0, 0) one call leaves sub-tick 1, full tick 0, and runs neither phase slot nor the full-tick
  slot. A LOADed pair (s, f) becomes (s + 1, f), or (s + 1, f + 1) when s + 1 is 15 modulo 16.
- The automatic restart save is requested after that call: `L03825` posts message `0x442`, whose
  arm copies `"game9999.sav"` to campaign `+0x234` and calls the SAVE routine `R0084`
  (`SAV-1201`), when the argument equals EDI (`L14106`).

**Confidence.** High for the call and its order after the load (`w07`, `w12`). High for the
stepper's modulo-16 test on the full tick (`w12`). The one-increment step of `R0193`, which "from
(0, 0) one call leaves sub-tick 1" rests on, is `SESS-TICK-004`'s (its windows were not re-read
here); the 5 of 5 (1, 0) census (`SAV-1210`) agrees with it. Medium for the restart save's gate: EDI's value at
`L14106` is not traced in `L14107`…`L14108`; the corpus's 5 of 5 `game9999.sav` at (1, 0)
agrees with a post on the argument-0 path and a save before the next sub-tick.

**Unknown.** Whether campaign `+0x6b8` is nonzero on every single-player route; it is set by the
allocator from the server initialiser's return (`L09334`, `L09335`), and `R0119`'s return was
not read. A mission without it would load no map at `L14097`.

### SESS-087

- LOAD is message `0x419`. The linear sweep finds one immediate, the post at `L14109` in the
  close handler, when the save-selection dialog held at campaign `+0x128` closes with result `0x445`
  (`L14110`…`L14111`). The four other raw `.text` hits and three `.data` hits of the dword were
  not classified. `R1284`'s only caller is the `0x419` arm (`L13684`; 0 stored-address hits).
- The `0x419` arm tears the server down (`R1303` at `L14112`, which deletes it and stores 0 in
  `[L00285]`) and calls `R1284` at `L13684`.
- `R1284` stores phase 2 at campaign `+0x6bc`, allocates and constructs a new server
  (`R1304` at `L09302`, constructor stores 0 in both counters), and restores the file named at
  campaign `+0x234` through `R1305` at `L08427`, which reads the archive with `R0414`
  (`SESS-084`: `+0x04`, then `+0x00`, before the world-half flag). When `R1578` returns nonzero
  it calls `R0099(1)` at `L06711`; with EBP 1 `R0099` skips `R0512` (`L14113`), so the
  restored pair is the pair at the first sub-tick (`SESS-086`).
- When `R1578` returns zero, `R1284` takes the other branch (`L14114`…`L14115`): the same
  callees as the mission end's town path (`R1670`, `R0192`) and message `0x42e`, with no
  `R0099` call. A town SAV's pair is restored and then replaced by (0, 0) when the next mission
  starts (`SESS-085`). The two original mission-0 saves hold (0, 0) (`SAV-1210`).
- A defeat offers Exit to Main Menu and Load Game only (`MISSION-DEFEAT-046`,
  `MISSION-VICTORY-035`); Load Game opens the save selection and its OK is this `0x419`. The
  selection list routine `L14116` skips the entry whose name `R2080` matches
  `"game9999.sav"` only when its second argument is 0 (`L14117`…`L14118`). If the selection a
  defeat opens passes a nonzero second argument, restarting the last mission is a LOAD of
  `game9999.sav`, whose pair is (1, 0) in 5 of 5 saves of the census. That the defeat's selection
  does so is Medium. The 5 of 5 census fixes the file's content, not the route that reads it: the
  file is saved after the first sub-tick on the argument-0 path (`SESS-086`), so it holds (1, 0)
  whichever route reads it.

**Confidence.** High for the arm, the teardown, the construction, the restore order and the skipped
map load. Medium that a defeat restart is a LOAD: the live alternatives are R1 (the restart runs
`R0099(0)` and a fresh start, which would give (0, 0)) and a restart reached from a surface other
than the defeat panel. The caller of `L14116` with a nonzero second argument would settle it.
Medium that no writer runs between the restore and the first sub-tick (`SESS-084`); that
the `R1578`-zero branch is the town (`R1578` was not read; the branch is identified by its
callees); and that the restart slot is offered through `L14116` (`R2080` is read as a name
compare from its use).

**Unknown.** Which dialog instance passes a nonzero second argument to `L14116`, that is, where
the restart slot is offered, and so which route a defeat restart takes.

### SESS-088

- The server is allocated only by `R1304`, whose five callers are the new campaign
  `L07363`, LOAD `L09302` and the three network starts `L09303`, `L09304`, `L09305`
  (direct-call scan, 0 stored-address hits). The mission start `R0099` is not among them and
  reuses `[L00285]` (`PARTY-PERSIST-014`, `PARTY-PERSIST-028`).
- The constructor `R0967` stores 0 at `+0x04` (`L14079`) and `+0x00` (`L14080`).
- The mission end `R0826`, called from the `0x41d` arm after campaign `+0x66c` has taken the
  elapsed sub-ticks divided by 16 (`SESS-END-011`), stores 0 in both (`L14083`, `L14084`).
- Per route, before the first sub-tick:

  | Route | Sub-tick | Full tick | Decided by |
  |---|---|---|---|
  | New game, first mission | 0 | 0 | constructor, then `L14081`/`L14082` |
  | Mission from town or world map | 0 | 0 | `L14083`/`L14084`, then `L14081`/`L14082` |
  | Restart after defeat (`game9999.sav`), Medium: R1 (0, 0) is live | file: 1 | file: 0 | `L14087`/`L14088` |
  | LOAD of a mission SAV | file | file | `L14087`/`L14088` |
  | LOAD of a town SAV, then a mission | 0 | 0 | `L14081`/`L14082` |

- The first sub-tick itself runs inside `R0099` (`SESS-086`).
- EN and RU `rom.exe` have the same SHA-256, so every code clause is one answer for both.

**Confidence.** High for the allocator's callers, the constructor stores, the mission-end stores
and the route table's deciding stores. Medium for the defeat-restart row (`SESS-087`). Medium that nothing else writes the pair on any route
(`SESS-084`).

**Unknown.** The client day-clock mirror campaign `+0x3e0` (`SESS-TICK-026`) is set from each
sub-tick's opcode `0x64` and from the mission end's value 1; its value on each route before the
first `0x64` arrives was not read (the two resets in `R0701` are outside this experiment's
windows).

## Mission-start draw order

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-090 | On a fresh-map start the map load's `time(0)` reseed follows the type-4 walker, and the first direct draws after it are the type-6 constructions' facings, one per constructed actor in record order; no direct draw precedes them. | High / Medium | ✔ promoted | [EXP-0540](../experiments/EXP-0540-start-draws/) |
| SESS-091 | The first stepper call of a fresh-map start has direct draws only in the join walk and its placements; the three `0x46` commands and the tick of an actor with no order, no effect and action 0 draw nothing. | High / Medium / Unknown | ✔ promoted | [EXP-0540](../experiments/EXP-0540-start-draws/) |

### SESS-090

- Instrument (`EXP-0540` `s02`): one linear capstone decode of the 5,743 inventory routines below the library boundary `L13600`, 389,270 instructions. A draw site is a direct call of the range wrapper `R0861`, the float wrapper `L13564` or `rand` `R0179` outside those two wrappers; a reseed site is a call of `srand` `R0291`. The decode finds 133 sites; the `EXP-0504` census lists 136: its two `rand` calls inside the wrappers are counted here as the wrapper, and `L13438` lies outside the inventory (`site-census-check.tsv`).
- Order on the fresh-map arm (`call-sequence.tsv`; call positions agree with the committed listings `EXP-0521` `w03`/`w07` and `EXP-0525` `w01`/`w04`):
  1. `R0512` calls `R1716` at `L13608`: `srand(timeGetTime())` at `L12228`.
  2. No direct draw site in the closures of the calls up to the map loader (`L09060`, `R2208`, `R0966`, `L14425`, `L05938`, `L14426`) or of the map loader's calls before `L00977`: `L09060`, the map-object load `R0478`, `R1347`, `L14427`, the players `R0423`, the world `R0118` and the type-4 walker `R0489`.
  3. `R0128` calls `R0077` at `L00977`: `srand(time(0))` at `L00376`. The rest of `R0077`'s closure has no draw site.
  4. No draw site in the calls `L14428`..`L14429`.
  5. The spawner `R0151` (`L00958`). Its only draw sites are the base constructor's facing `L14122` (`MOVE-119`) and the two attempt draws of `R1145`, which radius 0 skips (`MOVE-120`). A Human record reaches the facing through `R0497` → `R0902` → `R0901` → `R0185`, a Unit record through `R0501` → `R0185`; each record path calls one constructor (`EXP-0523` `w04`: three Human sites and one Unit site, each jumping on to the common test at `L12640`). A record dropped before construction draws nothing (`TRIG-MAPORD-105`); an actor deleted after construction has drawn. Records ascend (`MOVE-TICK-014`).
  6. No draw site in the binder `R0067` or in `R0461`. `R1603` runs only when `server+0x0c` is nonzero (`L14430`).
  7. Back in `R0512`: no draw site in `R0474`, `R0946`, `L09057`, `L03039` or `L09058`. `R0945` runs only on multiplayer maps (`ITEM-SPAWN-027`). `R1575` (`b1`, whole to `L14431`) reaches its draw sites only through `R0429`, called for a name whose section lookup `R2055` returns nonzero (`L14415`..`L14416`).
  8. `R0099` then calls `R1149`, `R1395`, `R1400`, `R0606` and the four senders `R0545`, `R1191`, `R0078`, `R1192`: no draw site. The stepper follows (`SESS-091`).
- So on a single-player map whose mission `.ini` is absent, the k-th value after the `time(0)` reseed is the facing draw of the k-th constructed type-6 actor, unless a computed call draws or a placement meets a cell-entry tail (`MOVE-141`).
- EN and RU `rom.exe` are one image (SHA-256 `942e9b72…7d03` for both, `s01`/`s02` `image-hashes.tsv`).

**Confidence.** High for the two reseed sites, the call order and the absence of a direct draw site in each listed closure: named call sites in a linear decode whose positions agree with committed listings. Medium for the absence of any draw: computed calls are listed and not followed (between the reseeds `R0478` 100 and `R0118` 17; after them `R0077` 17, the spawner 43, the binder 22, `R0461` 30, the interface routines 52..59, each sender 10), library routines at or above `L13600` are not followed, `closure.py` silently drops a direct call whose target is outside the inventory or at or above `L13600` and keeps no count of them (settled by a rerun that counts them), the `rand` site `L13438` has no owner in the inventory (`MAGIC-283`; settled by a boundary read of its region or a native breakpoint on `rand`, `EXP-0507`), and `R1575` draws nothing only if `R2055` returns 0 without a loaded `.ini` (`TRIG-INI-012`; its body was not read). Medium for exactly one draw per construction: each constructor closure has one draw site and each link one call, but the bodies of `R0497`, `R0902` and `R0901` were not read for a loop; 421 of 421 placed records hold a facing in the draw's range (`SAV-1213`).

**Unknown.** The number of constructed records per map, which no data read here measured. Whether a computed call on the path draws (a native breakpoint on `rand` with return addresses settles it). Whether `L13438` is reachable, and how many direct calls the scan dropped outside its inventory.

### SESS-091

- The stepper runs at sub-tick 0, so its phase-6, phase-12 and full-tick slots do not run (`SESS-086`; `EXP-0521` `w12`: `L04423`..`L14432` lie inside the phase-12 test). The sub-tick `R0193` calls the drain `R0191` (`L09146`), `R0426` (`L01866`), the actor walk `R0427` (`L01867`) and the sender `R0611` (`L09336`). Only the drain's closure has a draw site (`s02`).
- Draw-capable executor arms (`s02` `root-draws.tsv`, arms mapped by `b1`): opcode `0x04` (`L06672`, join → walk `R0065`), `0x37` (`L14433` → `R1555` → a Unit construction), `0x49` (`L14434` → AddHero `R0066` → placement), `0x3f` (`L09669` → shop generation, `SHOP-MISSION-018`) and `0x07` (`L08402` → the LOAD deserialiser's `time(0)` reseed). The start queues the join at `L03843` and three `0x46` commands at `L14417`..`L14419` (`MOVE-142`). The `0x46` arm `L00565`..`L03846` (`b2`) contains none of those call sites.
- The walk's draws (`EXP-0523` `w10`, `MAGIC-284`, `MISSION-SCATTER-053`). Start cell: none when `server+0x0c` and `player+0x60` are nonzero; else, for a start list at `this+0x6c` of n ≥ 1 entries, `R0861(n − 1)` at `L06612`, a draw only when n ≥ 2; then, when the cell's x·y is 0, `R0861(0x46)` at `L14435` (first coordinate) and at `L14436` (second). Per member of `player+0x20` not already held by the grid at its cell: the primary at radius 0 (no attempt draw); a failed primary and every other member at r = trunc(max(5, sqrt(n) + 4)) & 0xff, two draws per attempt, at most floor(r²/2) + 2 attempts, then a drawless scan. A footprint cell with a cell-entry tail adds a caster construction (`MOVE-141`). The `Humans` tail constructs only when the key read returns 0 (`AI-453`).
- The actor walk calls `vt+0x18` = `R0037` on each actor with `actor+0x54` other than 0x10 (`SESS-TICK-006`; `EXP-0523` `t01`). `R0037` (`b1`): the effect list at `actor+0x20` (`vt+0x38` per entry); health `+0x94` ≤ 0 takes the death arm; otherwise the order executor `R0016` unless `R0416` returns nonzero, then a jump on `actor+0x54 − 1` over 0..14, which action 0 leaves at once. Its own draw site `L14437` (`R0861(3)`) lies in the act arm's phase-5 path.
- `R0016` (`b2`): with order bytes `+0x09` and `+0x08` both 0 it reaches no draw site. Its head may store action 0x1a and return (`L00088`..`L14438`) or set `+0x09` = 4 for an actor with `+0x144` bit 0x100000 (`L05213`..`L00546`), whose arm `L00543` calls nothing; otherwise no arm runs (`L00548` → `L00010`), and the tail jumps to `L00614` when Mover `+0x98` is 0. Order `+0x08` = 11 (`b3`, table `L00099`) calls `R0205` (`b2`), which draws one `rand()` when the facing equals the wanted facing and order `+0x54` is 0, and a second one, the new wanted facing `facing + 0x21 + rand()·190 / AImgr[0]`, when the first is below 0xcd. Order `+0x09` = 3 steps through `R0039` and the occupy.
- In the restart-slot census all 443 records hold order bytes 0 and Mover `+0x98` 0, and the 421 spawner-pattern records carry no Effect (`SAV-1213`).

**Confidence.** High for the stepper's slots, the sub-tick's calls, the opcode and order tables and the arms read (`b1`..`b3`), and for the walk's sites (`w10`). Medium that the walk is the only drawing work, and Medium for "the three `0x46` commands draw nothing" (the Unit slot `R0836` was not a closure root either): the three `0x46` commands' delivery and the queue's first-in first-out order were not read; the subtype arms' callees `R0186`, `R0187`, `R0080` and `R0440` were not rooted (any draw they reach is among the sub-tick closure's 15 sites: walk, constructors, placement, item generation); `R0426`'s 4 computed calls and the effects' `vt+0x38` were not followed; `rand` site `L13438` has no inventory owner and `closure.py` counts no direct call dropped outside its inventory; the census sees actor state only after the tick. Unknown for an actor with health ≤ 0: the death arm's draws were not enumerated.

**Unknown.** The attempt count and start-list size of a given map (a read of the map's start list and a native breakpoint on `rand` settle them). The draws of an actor that starts dead or with an order (a closure scan rooted at the death arm settles it). The two instrument gaps of `SESS-090`.

## Network map list, host switches and the join file

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-100 | The map dialog lists map files of one directory (unread `L17991`), skips subdirectories and hides type-0 `+0x70 < 2`; 10 EN and 5 of 6 RU root maps pass if the root is the directory (Medium). | High / Medium | ● active (branch candidate, amended) | [EXP-0652](../experiments/EXP-0652-rom1-mp-solo/), [EXP-0806](../experiments/EXP-0806-families-b/) |
| SESS-101 | Switch strings at `L17968`, `L17948`..`L17949`, `L17975`, `L17977`, `L17963` preset the start; those at `L17992` or `L17993` store 0 into `server+0x150` (Medium: texts uncommitted). | High / Medium | ● active (branch candidate) | [EXP-0652](../experiments/EXP-0652-rom1-mp-solo/) |
| SESS-102 | The join builds a per-name server character file and lock file (`L17994`, `L17995`) or a bare file (`L17996`); a lock file that opens skips the read; a read file is imported, then the lock file is created. | High / Medium | ● active (branch candidate, amended) | [EXP-0652](../experiments/EXP-0652-rom1-mp-solo/) |

### SESS-100

- The map dialog constructor `L15881` (`listings/ranges.txt`, `L15881..L17997`) stores
  vtable `L06390`, keeps the result pointer (`frame+0x6b4`, `MENU-170`) at `this+0x68` and
  registers `L13591` through `L15883`. `L13591` calls `R0511` (`listings/refs.txt`:
  `refto:L13591` has one site, in `L15881`).
- `R0511` (`R0511..L17998`) fills a 0x103-byte buffer through `L17991`, appends
  the map-file wildcard (`L15880`, pushed at `L17999`), calls `FindFirstFile` and skips
  entries with attribute bit `0x10`. Its accept test `R0479` hides a map whose type-0
  `+0x70 < 2`; by `ALM-META-058` the test also needs the magic, `recordCount >= 2` and a
  type-0 record.
- The row builder `R2271` formats five `#`-separated fields with the format at `L15886`
  (pushed at `L11168`) from entry `+0x4` (name), `+0x14 - 16`, `+0x18 - 16`, `+0xc` and
  `+0x10`; the drawer `L15894` splits the row at `#`.
- Roots (`listings/maps.tsv`, map files at depth 1): EN 10 files, RU 6 files. The 10 EN
  files have `+0x70 >= 4` (the EXP-0018 table). Of the 6 RU files, FORESTER, ISLANDS, KIDS and
  WATERS are hash-equal to EN files with `+0x70` 16, 16, 4, 8; `Horror.alm` has 1
  (`ALM-CORP-060`); `LUMOIR.ALM` differs from EN `LuMoir.alm` by hash and its `+0x70` is in no
  committed table.

**Confidence.** High for the scan, the skip, the row's field order and the file counts.
Medium for "10 EN and 5 RU": the directory is the unread `L17991`'s, so the counts hold for
the root only if the root is scanned; the accept test was read in `ALM-META-058`, not here;
RU `LUMOIR.ALM`'s `+0x70 >= 2` is inferred from its shared 144x144 class with EN
`LuMoir.alm` (EXP-0056), not read. Medium for the size reading of `+0x14`/`+0x18`: only the
format and the subtraction were read. Medium for the texts at `L15880` and `L15886`: they
were read from the string table in an uncommitted pass; the committed listings hold the
addresses and the pushes.

**Unknown.** The meaning of entry `+0xc` and `+0x10`. A run of the EN original that opens the
map dialog and captures its rows settles them and the count.

**Amends.** `ALM-META-058` names the browser's screen and caller as unread: the screen is the
`0x459` map dialog and the caller is `L15881`'s registration; the directory stays unread.

**Amended.** ROM1 RU and EN, High for the listed instructions. The scan requests 0x30 bytes at L27397 and passes the non-null result to the constructor at L27398.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27399` | Install L10958, clear +c,+10,+14,+18 and return receiver. | call L27398 |

### SESS-101

- The map switch `L17968` (`MENU-170`). Five numbered protocol switches
  `L17948`..`L17949`, the bare protocol switch and the session switch `L17975`
  (`MENU-169`, `MENU-172`). The address switch `L17977` (`R1665`, `MENU-172`). The wait
  switch `L17963` (`R1323`, `MENU-170`); `R1664` also pushes `L17963`
  (`L18000`, `listings/refs.txt`, `refto:L17963`), unread.
- Page `L18001` (`listings/functions.txt`; reached only as vtable slot `L18002`) builds an
  Ok button (`0x445`, text `0xe` of `L06197`), a Cancel button (`0x446`, text `0x2a`), a
  check box (text `0x38` of `L06351`) and one more control. The box starts at 1. When the
  command line holds the server-save switch (`L17992`, pushed at `L18003`) or the
  internet-server switch (`L17993`, pushed at `L18004`) it stores 0 into
  `[L00285]+0x150`; when `+0x150` is nonzero the box starts at 0.
- The switch texts were read from the string table in an uncommitted pass. The committed
  listings hold the string addresses and the sites that push them (`listings/refs.txt`
  sections `refto:L17968`, `refto:L17992`, `refto:L17993`, `refto:L17963`;
  `listings/ranges.txt` for the protocol, session and address switches) and no compare call.
- `server+0x150 == 0` with network mode makes a disconnect export the character
  (`L09306`, `HERO-214`) and makes a failed join import refuse the character (`SESS-102`).

**Confidence.** High that the arms read push the addresses named and make the stores named.
Medium that each address is the switch named: the texts are uncommitted. Medium for the
box's caption and for what owns page `L18001`: neither was read. Medium that `server+0x150` defaults to
nonzero: its constructor store was not read.

**Unknown.** The box's caption and when the page appears; what `R1664` does with the wait
switch. A run of the EN original that opens each page of the host route and captures it
settles the first two; a static read of `R1664` settles the third.

**Amends.** None.

### SESS-102

- The join `R0061` (`listings/ranges.txt`, `L18005..L18006`): when `L14096` on
  `player+0x64` returns 0 it formats the server character file (`L17994`, pushed at
  `L18007`: a directory under `chr` named by the character, a file named by two unsigned
  numbers) and the lock file in the same directory (`L17995`, `L18008`) from the name and
  two dwords; otherwise the bare two-number name (`L17996`, `L18009`). It opens the lock
  file first; an open lock file skips the read. An opened character file is read into the
  join packet (`+0xa` = length / 2, data at `+0xe`) and passed to the importer `R1378`;
  then the lock file is created (`CFile` mode `0x1001`).
- A zero import result with `server+0x150 == 0` and network mode logs the message at
  `L18010` (`L18011`; a refusal of characters made outside this server) and calls
  `R0623` (codes `0xb`, `0xb`), `R1675`, `R1385` and `L09058`; their effect was not
  read. Otherwise it logs the message at `L18012` (`L18013`; an invalid character joined)
  and calls the accepter `R0823` with four values 25.
- `R1132` (`listings/functions.txt`): for a player with `+0x50 > 0`, `+0x3d != 0` and
  `+0x50 < [server]`, it passes each own actor to `R0865` and `R1133`, clears its
  `+0x14`, sets its health to -50, and passes the lock-file path (`L18014`, `L18015`) to
  `L18016` (unread; taken from its argument as the file delete, Medium).
  `player+0x50` is set by the disconnect `L09306` and by the actor tick's `0x42` arm when
  `R2288` is 4 (`listings/ranges.txt`, `L18017`). The caller of `R1132` was not
  searched (`listings/refs.txt` has no `callto:R1132` section).
- `R0910` (`L18018..L18019`) logs the message at `L18020` (`L18021`; one
  character allowed) when `R0750` on `player+0x64` succeeds.
- The texts at these addresses were read from the string table in an uncommitted pass; the
  committed listings hold the addresses and the pushes (`listings/refs.txt` sections
  `refto:L17994`, `refto:L17995`, `refto:L17996`, `refto:L18010`, `refto:L18012`,
  `refto:L18020`, `refto:L18014`).

**Confidence.** High for the paths and the order. Medium for the texts named by address and
for the path readings above. Unknown when `R1132` runs: its caller was not searched. The
file calls `L18022`, `L18023`, `R0534` and `L18024` were not read; they are taken as
open, length, read and close from their arguments and the mode values 0 and `0x1001`. Medium
for the import result when the lock file exists or the character file is missing: the
result's earlier store was not read.
Medium for the second import site `L07308`: the branch that reaches it was not read.

**Unknown.** Which joins take the server file, and when the lock file is removed. A run of the
EN original that hosts with the server-save switch, joins, leaves and joins again, with a
listing of the `chr` directory after each step, settles both.

**Amends.** `PARTY-CARRY-005` names the per-profile two-number server file as the exporter's
file; this card adds the join's read of the same name and the lock file.

**Amended.** `HERO-246` reads the fallback call's last two arguments: skill index 1 and
class/face byte 1 (`L19275..L03851`).

**Amended.** `SESS-248` reads when `R1132` runs: from `L06009` in the counter route `R0147`, once per 16 sub-ticks at sub-tick 12, and from
`L06008` in the thread loop `R0075`, whose start was not read here. `L18016` calls `DeleteFileA`. So the lock file of a Player who
holds a name goes at the pass that removes that Player.

## Mission-start wait loop inputs

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-121 | `frame+0x3b4` has no direct store in the code zone: it is initialised in the frame constructor; one routine found passes the field's address to a line-read helper: `R0816`, called from arm `0x421` when `frame+0x3dc` is 0 (`MENU-171`). | High / Medium | ● active (branch candidate) | [EXP-0684](../experiments/EXP-0684-rom1-client-editor/) |
| SESSION-122 | A tag-0x0b message ends the wait loop with zero (error word `\|0x1000` in `L06740`) when `frame+0x3dc` bit 0 is clear; a missing map file leaves `[world holder+0x80]` zero, so the tag-0x06 arm returns zero with `0x1004`. | High / Medium / Unknown | ● active (branch candidate) | [EXP-0684](../experiments/EXP-0684-rom1-client-editor/) |

### SESSION-121

Instrument: Capstone linear decode of the EN `.text` (`L08454..L17271` zone), passes N5 to N11. Counts are in `evidence/derived/b2-counts.tsv`.

- Stores with displacement `0x3b4`: 0. Memory operands with that displacement: 9 (`L20460` and `L20461` are `lea`; `L20462`, `L20463`, `L17952`, `L17973`, `L20464`, `L20465`, `L20466` are loads). Immediate `0x3b4`: 0.
- `L20460` lies in the routine at `R0341`, which also zeroes other frame fields up to `L03407`; the callee at `L20467` takes the field address in `ecx` and is not read. The mission claims name the field a CString (`MISSION-069`); the callee is taken as its empty construction (Medium).
- `L20461` is in the menu owner `R0816` (identified as the main-menu routine by its `music\menu.wav` push in `MENU-CURSOR-046`). Three consecutive calls of `L20468` on one stack object take `edi`, `frame+0x3b0` and `frame+0x3b4` as the argument. `L20468` calls a stream-read primitive `L20469` with buffer length `0x81`, tests the last byte against `0x0a` and appends when it is not (`L20470`): a line-reading helper that stores into its argument. The routine pushes the strings `-aslfile` (`L20471`) and `default.srv` (`L20472`).
- `R0816` has one rel32 caller, `L10169`, in the arm that compares `[frame+0x3dc]` with 0 at `L08085` and takes `jne L06230` otherwise.
- The `0x45c` arm tests `frame+0x3b4` at `L17952` (`MISSION-069`); a start that neither reads the file nor changes the field keeps the constructed value.

**Confidence.** High for the census (stores, `lea` forms, the one caller). Medium that the callee at `L20467` constructs an empty string and that `L20468` stores a line into the field in the path that reaches `L20473`: the callee at `L20467` and the guard branches between `L20474` and `L20475` were not read to a conclusion. Medium for completeness: field access through a pointer to a neighbouring field plus a displacement is not covered.

**Unknown.** Which start (command-line file, `default.srv`, a server start) makes the field non-empty in a shipped play, and whether a shipped campaign start ever does. The run that settles it: the EN original started from the install with and without `default.srv`, then a mission end in phase 2, observing whether the window closes.

**Amends.** `MISSION-069` (its Unknown on the writers of `frame+0x3b4`: no direct store, one filler found). The `0x45c` arm's test of the field is `MISSION-069`'s and the arm `0x421` call is `MENU-171`'s.

**Amended.** By `MENU-283`: the line read runs only when `-aslfile` is on the command line and `frame+0x3ac` is empty, and takes the file's third line; `default.srv` goes to the object at `L23052`.

### SESSION-122

- Dispatch. Tag `0x0b` is selector 8 and maps to arm index 2, entry `L20476`; tag `0x06` is selector 3 and maps to arm index 1, entry `L02442` (pass N1 `evidence/n1/switches.tsv`).
- Tag `0x0b` arm (`L20476..L02957`, 33 instructions). It ORs `0x1000` into the dword at `msg+0xa` (`or dh, 0x10` at `L20477`) and stores it at `L06740`. It tests bit 0 of `[frame+0x3dc]` (`and ecx,1`, `je L02955` at `L02954`). Bit set: calls slot `+0x48` of `[frame+0xcc]` with `0x446`, calls `R1990` with `0x45c`, then `jmp L02770` (the dispatcher continues). Bit clear: calls `R0513` on `L00625` while it returns non-zero (`L20478..L20479`), then `xor eax,eax` and returns through `L20480`.
- Tag `0x06` arm (`L02442`). It calls `R0514(msg+0xf)` when `[holder+0x80]` is 0 (`L20481..L14403`). When the field is still 0 afterwards it stores `0x1004` at `L06740` and returns 0 (`L20482..L20483`).
- `R0514` takes the name; when `[frame+0x6bc]` is 2 it prefixes the string at `L20484`; it opens through `R0535` with two zero arguments (`L20485..L16281`). A zero result branches (`je L20486`) to a send of `0x446` to slot `+0x48` of `[frame+0xcc]` and returns without storing `+0x80`. A non-zero result builds a `0x30`-byte object with `R0480` and stores it at `+0x80` (`L10922`).
- Senders of tag `0x0b`: of the 13 call sites of the layout routine `R0562`, none pushes `0x0b` among the eight preceding instructions. Of 194 instructions with immediate `0x0b`, none is a byte store at displacement 9; nine are byte stores at displacement 8 in `L14777..L20487`, not read.
- Together: a map file that cannot be opened ends the loop at the dispatcher's zero exit with error word `0x1004`, not at the 60,000 ms timeout (`MISSION-069`); the player was stopped before the loop (`VIDEO-079`) and no music call is made on that exit.

**Confidence.** High for the branches, stores and tests as listed. `DLG-ABSENT-003` reads `R0535` returning 0 unless `R0536` resolves (High); that `R0536` fails for an absent map file is Medium (loose-file arm). Medium for the stream state after the zero exit (`VIDEO-079`, Medium). Unknown for the sender of tag `0x0b`: the census covers rel32 calls to one layout routine and immediate stores only. The loop's exits and the `0x0b` arm's mask branch are `MISSION-069`'s and `MISSION-068`'s.

**Unknown.** The sender of tag `0x0b`; whether any shipped mission's map file is absent on an install. The run that settles the first: the EN original with a mission map renamed away in a scratch copy of the install, observing the error panel and the music state.

## Routine L20458

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-123 | The `rand` block at `L13438` (MAGIC-283) belongs to the routine `L20458..L20459` that updates session `+0xb38c..+0xb3b4`; the image holds no rel32, dword or immediate reference to its entry. EN image. | High / Medium | ● active (branch candidate) | [EXP-0684](../experiments/EXP-0684-rom1-client-editor/) |

### SESSION-123

Instrument: Capstone linear decode, passes N14 to N16. Counts are in `evidence/derived/b3-counts.tsv`.

- Owner. The block is not in the candidate `R0250`, which ends at `L20488`. The routine begins at `L20458` (`push ecx` after the `ret 4` at `L20489`) and ends at `L20459` (`ret`). It increments the byte at session `+0xb38c`; when that exceeds `0x1e` it clears it and, when `+0xb38d` is non-zero, clears `+0xb38d`; when that is zero and `+0xb39c` is zero it draws once, `rand()*3 / [session] + 1`, and stores the byte at `+0xb38d` (`L13438..L20490`). It then walks the player list at `[[session+0xa50]+0xa4554]`, sets `+0xb3a8`, increments `+0xb3ac` and `+0xb3b4` and sets `+0xb3b0` under tests read in `L20491..L20492`.
- Reachability. `L20458` has 0 rel32 call or jmp sites, 0 dword occurrences in the image and 0 instructions with the entry as an immediate in `L08454..L17271`. No caller in the linear decode is therefore known, and the routine has no pointer-table slot.
- The block at `L13438` is the routine's only `rand` call in the decoded `L20458..L20459`.

**Confidence.** High for the routine's bounds, its single draw form and the zero-reference census. Medium that it is not run: a call formed by address arithmetic, or reached through a table of relative offsets, is outside the instrument. The meaning of the `+0xb3a8..+0xb3b4` stores is read only as far as the tests and stores listed; older trigger claims already write `+0xb3ac` and `+0xb3b4` from instants and check 18.

**Unknown.** Whether the routine is reached at run time. The run that settles it: the EN original with a breakpoint on `L20458` through a mission start and end.

**Amends.** `MAGIC-283` (its `L13438` orphan: owner `L20458`, itself without a reference).

## Mission-start scatter

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-124 | Scatter draws follow srand(time(0)) at L00376; a cell is refused on a bit shared with the mover byte in two planes; coordinates clamp to 8..size-9; a refused seat reaches `L06599` and `R1347` (`MISSION-SEAT-012`: the log). | High / Medium | ● active (partially retracted, amended, branch candidate) | [EXP-0684](../experiments/EXP-0684-rom1-client-editor/), [EXP-0813](../experiments/EXP-0813-cited-asks-1b/EXP-0813.md) |

### SESSION-124

Instrument: Capstone linear decode, passes N18 to N20; counts in `evidence/derived/b4-counts.tsv` and `evidence/derived/b4-clamp-call-next.tsv`.

- Seeding. `srand` (`R0291`) has 3 call sites: `L12227`, `L12228`, `L00376`. `R1716` calls the clock call `[L00849]` and `srand` with the result (`L20493..L12228`). `R0124` calls `L00980(0)` and passes the result to `srand` (`L20494..L00376`), then stores `0x8000` at `[this]`. `R0077` calls `R0124` at `L00979`; the routine around `L00977` calls `R0077` at `L00977`. `MISSION-SCATTER-053` and `SESS-090`/`SESS-091` give the order against the join walk's draws (the reseed precedes the first stepper call that runs the walk); the clock call is named `timeGetTime` there and the `L00980(0)` call `time(0)`, which this experiment did not read through their bodies.
- Draw and radius. As `MISSION-SCATTER-053`. `R1145` calls `R0290` at `L20495` and at `L20496`; the instruction after each does not test `eax` (derived table), so its flag result is not used.
- Clamp. `R0290(record, x, y)`: when `x < 8` (unsigned byte compare, `cmp dl,8; jae`) it stores 8; when `x` exceeds `[grid+0x50000] - 9` it stores that value minus 9 as a byte; the same for `y` against `[grid+0x50004]`. It writes `x` and `y` to record bytes `+0`, `+1`, the word `y*256+x` at `+2`, and `0x80` at `+4` and `+5` (`R0290..L20497`). `R0289` writes the same fields without a clamp. A candidate outside the margin is therefore moved to the nearest allowed cell, not skipped.
- Cell test. `R1287(grid, unit)` reads the footprint side `n = (vt+0x1c of the unit) & 0xff` and the record's x and y; for each of the n by n cells it tests the byte at `grid + (((y+dy) & 0xff) + 0x200) * 0x100 + ((x+dx) & 0xff)` and then, in a second pass, the same with `+0x100`, against the byte at `[[unit+0x154]+5]`; any common bit returns 0 (`L20368`, `L20370`, `jne L20375`); otherwise it returns 1.
- Statement. A refused seat reaches the string at `L06599` and `R1347` (`MISSION-SEAT-012` reads it as the log), after the cell test below.
- Refusal. A zero return from the hero's radius-0 call or from the computed-radius call reaches `L20407` (`cmp [ebp-0x50],0; jne L20498` is not taken), which builds the string at `L06599` and calls `R1347` (`MISSION-SEAT-012` reads the string as the log message and the zero return as the refusal). Both outcomes then run the same tail from `L20498`: the actor is passed to `R0032` on `[L00240]`, a new object from `R0206` replaces `[actor+0x154]`, a new object from `R0286` replaces `[actor+0x158]`, and `R0063` is called on `[L00004]`; nothing re-tests the placement result. The failed seat made no occupancy commit (`R0050` is called only on success, `L20499..L06653`); the record still holds the last cell tried.

**Confidence.** High for the cell test, the clamp, the unused flag and the tail, each from complete windows (`R1287` whole, `R0290` whole, `R1145` whole). Medium for the order against the walk (composed from `SESS-090` and `SESS-091`) and for what `R0032`, `R0206`, `R0286` and `R0063` do with the unplaced actor; those bodies were not read.

**Unknown.** The meaning of the two grid planes' bits and the mover byte at `+5` (older movement claims read them); the lifetime of an unplaced actor. The run that settles the second: the EN original with a party larger than the free box around the drop cell, then one mission tick, comparing the actor's position record and list membership.

**Amends.** `MISSION-SCATTER-053` (its Unknown on native seeding and footprint rules).

**Amended.** `MISSION-172` (`claims/retracted.md`): the coordinates are clamped as unsigned bytes, so a sum below 0 wraps
and becomes the far edge, not the nearest allowed cell. The clamp of a sum within 0..255 stands.

**Amended.** EXP-0813. The four bodies are read, and with them the fate of an unplaced actor (`MISSION-401`). `R0032` adds him to the world list, `R0206` and `R0286` make zeroed records, and `R0063` sets Stand Ground. None reads the result of the placing. The second half of the Unknown is closed.

## The client tick message 0x401

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-125 | Message `0x401` goes to the map view by a virtual call `[obj+0x48]` at three sites (`SESS-PACE-018`): per sub-tick in `R0454` (62 ms at index 4), per idle callback in `R0260`, per drain pass in `R0640` (Medium); no timer import. | High / Medium | ● active (branch candidate) | [EXP-0684](../experiments/EXP-0684-rom1-client-editor/) |

### SESSION-125

Instrument: Capstone linear decode of the EN image, passes N24, N25 and N27; counts in `evidence/derived/b5-b14-counts.tsv`.

- Statement. Message `0x401` is sent to the map view by a direct virtual call `[obj+0x48]` at three sites (`L09415`, `L02627`, `L09416`, `SESS-PACE-018`): after each sub-tick in `R0454` (period `1000 / R` ms, 62 ms at default index 4, `SESS-CLOCK-005`), once per idle callback after one sub-tick in `R0260` (no deadline test), and per drain pass in `R0640`, which runs no sub-tick (Medium); no timer API is imported (`SESS-TIMER-022`).
- Census. The immediate `0x401` occurs at 11 sites in the code zone by Capstone linear decode (`evidence/n24/imm.tsv`); `SESS-PACE-018` counted 14 hits in 12 owners with `EnumRefs imm:401`. The two counts differ by three hits that were not traced to instructions; the three pacer sites are in both, and the difference is left Unknown here. The 11 sites are the view dispatcher's `sub edx,0x401` (`L20500`, `AI-CURSOR-177`), three `push 0x401` in the pacer arms (`L09415`, `L02627`, `L09416`), a `cmp edi,0x401` at `L20501` and six sites in `L20502..L20503`, library code not read.
- The sends. In `R0260` (once per idle callback, no deadline test) the sequence is `R0147` on the singleton, `R0509(0x64)`, then `[obj+0x48](0x401,0,0)` with `obj = [frame+0xcc]` (`L20504..L03064`). In `R0454` the same sequence sits in the deadline loop (`L20505..L02628`). In `R0640` it sits in the loop at `L20506..L20507`, entered when `L06753` on `L00625` returns nonzero. In `R0455` (phase 3 with the singleton) no `0x401` is sent: its body calls `R0147` and a virtual `+0x34` on `[frame+0x39c]` (`L20508`).
- The period. `R0454` runs one sub-tick while `(phase+1) * [frame+0x3f0] + [frame+0x3ec] <= timeGetTime()` (`L09329..L02625`, `L09414`) and sends one `0x401` per sub-tick, so the message period is the sub-tick period `[frame+0x3f0]`: `1000 / R` ms with `R` from the nine-entry ladder (`SESS-CLOCK-005`; 62 ms at the default index 4). The call that "sets its timer" does not exist: the image imports none of `SetTimer`, `KillTimer`, `timeSetEvent`, `timeKillEvent` (`SESS-TIMER-022`).
- Settings keys in a phase-3 or networked session. Not read.

**Confidence.** High for the sends in `R0260` and `R0454` and the deadline expression (windows whole). Medium for `R0640` (window `w R0640` whole, but the condition that enters the loop is a call result not traced) and for the period figure, which composes `SESS-CLOCK-005`'s ladder.

**Unknown.** The handler of the settings keys in phase 3 or a networked session. The run that settles it: the EN original in a phase-3 session, pressing a settings key with a breakpoint on the frame's key routine.

**Amends.** `SESS-PACE-018`: the `0x401` sends are direct virtual calls, not posts.

## The join walk's drop point (EXP-0694)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-126 | The join walk R0065 stores nothing at Player +0x5e..+0x61 in its own body; its 3 direct calls of R0861 lie in the drop block; the placements it calls (R1145) draw (SESS-091). | High / Medium | ● active (amended) | [EXP-0694](../experiments/EXP-0694-rom1-div-fresh/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |

### SESSION-126

Listings: committed EXP-0683 `evidence/n18/listings/w01-R0065.txt` (`R0065..L20389`) and
`evidence/n19/listings/w01-L20389.txt` (`L20389..L21255`), and this experiment's `evidence/n1/listings/w-L20390.txt`
(`L20390..L08258`, 208 instructions, ending at `ret 4` at `L21256`); counts in `evidence/derived/d1-counts.tsv`.

- Whole body. The three windows hold 653 listing lines (`L20389` in two of them), from the entry to the return.
- No clear. Among them no store through a non-frame base has displacement `0x5e`, `0x5f`, `0x60` or `0x61`; the
  Player word `+0x60` is only read (`L06636`, `L06637`, `L06638`). The walk's own body does not clear the recorded drop word.
- Draws. `R0861` is called 3 times in the walk's own body, all in the drop block `L14162..L06585` (`PARTY-056`;
  up to three executed): once for a random `.alm` entry (`L06612`) when `server+0xc` is 0 or the word at `+0x60` is 0,
  and twice, one per coordinate (`L14435`, `L14436`), when the chosen point has x*y equal to 0. The tail calls
  `R1145` (`L20406`, `L06587`, `L21257`, `L21258`), which draws (`PARTY-056`, `SESS-091`), and assigns the Group
  (`R0152` at `L10369`). The stores of the callees (`R1145`, `R0152`, `R1687`, `R0907`, `R1562`,
  `R0476`, `R0411`, `R0032`, `R0044`, `R0308`) were not read for a store at Player `+0x5e..+0x61`.
- Placement. The hero goes to the drop point at radius 0, then at `max(5, trunc(sqrt(N)+4))` (`PARTY-056`). The word
  `+0x60` is stored by session opcode `0x32` (`MISSION-DROP-011`) and is used only when `server+0xc` is nonzero, the
  server constructor's `arg0 < 2` (`MISSION-DROP-002`). The three callers of the walk are classified (`HERO-255`).

**Confidence.** High for the body read whole and the store and call counts. Medium for which branch a multiplayer
joiner takes: the server constructor argument of a hosted multiplayer session is `MISSION-DROP-002`'s reading, and a
store to `+0x60` through a computed address or by another routine is outside this read.

**Amends.** None. **Extends.** `PARTY-056` (the tail after `L20389`), `HERO-255`. **Builds on.** `SESS-091`,
`MISSION-DROP-011`, `MISSION-DROP-002`.

**Amended.** EXP-0810. The drop word is 0 before and after the join: the constructor stores 0 (`L06639`), the walk only reads it, and only command 0x32 (`L06640`) writes another value. With `server+0xc` = 1 and the word 0 the walk draws a random entry of the map's drop list `server+0x6c`. Each of the 38 shipped maps has one entry. The joiner stands on that cell (radius 0); if it is taken, the ring search `R1145` finds the next. High.

## Message 0x96 at mission entry (EXP-0715)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-149 | Each mission entry, single-player included, reaches the walk `R0081` (call at `L07241`), which sends `0x96` for every other element of `[L00380]`; how many elements a single-player session holds is Unknown | High / Medium | ● active (amended) | [EXP-0715](../experiments/EXP-0715-div-research-1/EXP-0715.md) |

### SESSION-149

Census `evidence/nav/p2/q10-callers-roster-R0081.txt`, `evidence/nav/p2/q10-callers-join-R0910.txt`;
listings `evidence/nav/p4/q10-entry-call-L22340.txt`, `evidence/nav/p4/q10-roster-R0081.txt`.

- `R0081` has 2 rel32 callers: `L00186` in the join handler `R0910` and `L07241` in the mission-entry
  handler `R0131`. The join handler has one caller, `L09583` (opcode `0x02`); the entry handler is opcode
  `0x04` (`SESS-START-036`).
- In `R0131` the call follows a list loop that ends at `L22341` and is followed by `R0127`; no test sits
  between the loop end and the call.
- `R0081` walks `[L00380]` from the head and, for each element other than its argument, fills the static record
  `L02436`: opcode `0x96` at `+9`, the argument's word `+4` at `+7`, the element's word `+4` at `+0xa`, its low
  nibble at `+0xc`, SETNZ of the element's dword `+0x28` at `+0xd` (`L22342..L22343`), then sends it
  (`R0217`).
- The client mission start sends opcode `0x04` (`SESS-START-036`), so a single-player start reaches the call.

**Confidence.** High for the call sites, the call after the loop and the record. Medium for the path into the loop:
the branches of `R0131` before the loop were not enumerated. Medium that `[L00380]` holds the map's other Players
in a single-player session: its filler was not read here, so such a session may hold no other element and send
nothing.

**Unknown.** The elements of `[L00380]` in a single-player session. Settle with a breakpoint on `R0217` from
`L22344` at a campaign start, logging the record's `+0xa` and `+0xd`.

**Amended.** By `SAV-1955`: the map's Players are in the list before the walk, so a single-player entry sends one 0x96 for each Player of records 2 to n (Medium for the path into the loop).

## Chat lines, screenshot, saving place and typed letters (EXP-0739)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-247 | ROM1 keeps 14, 16 or 22 message lines, chat included, at the top left. Alt+S writes `Allods%04d.bmp`, 24-bit, to the current directory, from 0 in each run. Town keeps the lines undrawn; Alt+S works on any screen (both Medium). | High / Medium | ✔ promoted | [EXP-0739](../experiments/EXP-0739-rom1-saves-5/EXP-0739.md) |
| SESS-248 | A ROM1 saving place ends the player's connection when `[L06743]` is 4 (own TCP/IP), and the server then removes a Player with `+0x3d` set; any other value exports the character and can post string 203. No arm read writes a SAVE. | High / Medium | ✔ promoted | [EXP-0739](../experiments/EXP-0739-rom1-saves-5/EXP-0739.md) |
| SESS-249 | On RU a typed uppercase Cyrillic letter that Windows sends as 0xC0..0xDF (Medium) is stored as 0x80..0x9F (CP866), case kept; on EN every typed or shipped byte stays, so a label draws font record byte minus 0x20. | High / Medium | ✔ promoted | [EXP-0739](../experiments/EXP-0739-rom1-saves-5/EXP-0739.md) |

### SESS-247

Windows `evidence/nav/r9-rom1/q3-rect.txt`, `q3-post.txt`, `q3-expire.txt`, `q3-lines.txt`, `q3-place.txt`, `q3-callers2.txt`,
`evidence/nav/r2-rom1/q3-keys.txt`, `q3-frame.txt`, `q3-viewmsg.txt`, `q3-idle.txt`, `q3-chatctor.txt`, `q3-chatinsert.txt`,
`q3-viewowner.txt`, `q3-name.txt`, `evidence/nav/r1-rom1/q3-shot.txt`, `q3-counter.txt`, `q3-shotcallers.txt`.

- The list is the shared message list; notices use it too, not only chat (`MISSION-MSGLINE-056`).
- Capacity: `R1279` stores `(view height / (font height + 2)) / 2`: 14, 16 or 22 for a view of 480, 576 or 768 pixels. In the host console
  (`campaign+0x6bc` = 3) it is `(screen height - 480) / (font2 height + 2) + 14`.
- Layout: the lines start at 8,8 of the view, 17 pixels apart, the newest last (`MISSION-MSGLINE-056`, `MISSION-MSGLINE-057`).
- Chat entry: `R1253` makes a box as wide as the view and 3 text rows high; `L21737` puts it at the bottom, above the open
  inventory and spell book. `L23217` wraps by pixel width and refuses a letter that would start a fourth row. There is no letter count.
- Age: `R1281` adds the time since its last call and compares the sum with the duration of the oldest line. When the sum is larger it
  removes that line, one per call, and starts the sum again at 0.
- Town: `R1281` has one caller, message 0x401 (`L06534`). The idle loop sends no 0x401 while `campaign+0x3dc` bit 0 is clear, and the map
  frame `R0379` returns at once. So the lines stay in the list. The list object lives in the map view, which is built once.
- Back on a map the first 0x401 pass counts the town time and removes at most the oldest line: only when the sum is larger than its duration. The others then get their full time.
- Screenshot `R1200`: the name uses the counter `[L23218]`, which only this routine touches. It is 0 at process start and grows by 1 per
  call. The file is created anew with a bare name, so a later run overwrites the files of an earlier one.
- Calls: Alt+S (`L23219`; key 0x53 with the Alt flag 0x2000), and each step of the capture loop `R0260` when `campaign+0xbc` is set. The key
  arm tests no screen, phase or dialog. The team letter arm next to it does test `+0x3dc`.

**Confidence.** High for the formula, the age rule, the callers and the file. Medium that nothing else empties the list in town, and that
the Alt+S message reaches the main window on every page: neither was run.

**Unknown.** Run: post a chat line, end the mission, wait a minute in town, start the next mission; press Alt+S in the town and in the main
menu and list the current directory.

**Extends.** `MISSION-MSGLINE-056`, `MISSION-MSGLINE-057`, `MENU-241`, `MENU-062`, `ANIM-280`.

### SESS-248

Windows `evidence/nav/r1-rom1/q4-use.txt`, `q4-find.txt`, `q4-drop.txt`, `q4-drain.txt`, `q4-export.txt`, `q4-chr.txt`, `q4-expire.txt`,
`q4-expirecallers.txt`, `q4-config.txt`, `evidence/nav/r2-rom1/q4-setmode.txt`, `q4-release.txt`, `q4-endpoint.txt`, `q4-names.txt`, `q4-stepper.txt`,
`evidence/nav/r3-rom1/q4-enum.txt`, `q4-choose.txt`, `q4-cfg1.txt`, `q4-cfg2.txt`, `q4-s7.txt`,
`evidence/nav/r10-rom1/q4-caller2.txt`, `evidence/nav/r11-rom1/q4-delete.txt`, `evidence/nav/r12-rom1/q4-delimp.txt`.

- The value is the connection mode. The provider list maps DirectPlay serial to 0, modem to 1, IPX to 2 and TCP/IP to 3
  (`L23220`). Mode 4 is an own entry named `TCP/IP` (`L23113`) with its own socket code (`L23221`, `L23222`).
- Mode 4 comes from that list entry or from the two network starts `R1664` and `R1665`. New campaign and LOAD call no setter.
- Mode 4: the use action finds the player's connection (`L08057`), closes it (`L12801`, `L23223`, `L23222`), empties the queues and stores the full
  tick in `Player+0x50`. The next pass of `R1132` (sub-tick 12 of a full tick, a later full tick), for a Player whose byte `+0x3d` is not 0
  (`L23224`), takes the actors off the map, deletes `chr\%s\lockflag` when `Player+0x64` holds a name (`L23225`), sends message 0x97 and
  removes the Player. A Player with `+0x3d` = 0 is skipped.
- The pass has two direct callers: `L06009` in the counter route `R0147`, when the sub-tick modulo 16 is 12, and `L06008` in the
  thread loop `R0075`, once per turn. What starts that loop was not read here.
- Any other mode: `L12802` needs `Player+0x28` = 0 and `Player+0x34` set. It stores the full tick in `Player+0x1c`, writes the hero into a
  memory block (`R1375`), and sends it as message 0xbe when `Player+0x3e` is set. The client posts string 203, "Your character is saved."
  (`TEXT-UI-042`; that arm is not in these windows).
- The character file `chr\%s\%u%u.chr` or `%u%u.chr` is written only when `server+0x150` is 0 and `server+0x0c` is not 0. In a local
  campaign `server+0x0c` is 0 unless the map holds more than one player, so no file is written.
- No arm read calls the document writer.

**Confidence.** High for both arms, the mode names and the file test. Medium for the local campaign: the initial value of
`[L06743]` was not read, only that no setter runs on its path.

**Unknown.** What the player sees at the drop. Run: a local network game in mode 4, use the class 66 building of a map that has one, and
watch both programs for two full ticks.

**Amends.** `AI-484`: the effect of both branches is read. `SESS-102`: the callers of `R1132` and the delete are read. **Extends.** `TEXT-UI-042`.

### SESS-249

Windows `evidence/nav/r2-rom1/q9-map.txt`, `q9-lower.txt`, `q9-display.txt`, `q9-name.txt`, `q9-append.txt`, `q9-chat.txt`, `q9-multi.txt`,
`q9-selector.txt`, `q9-callers.txt`.

- Typed bytes pass `R1517`. With the selector `[L06203]` = 1 (RU) it adds 0xc0 to 0xC0..0xEF and 0xf0 to 0xF0..0xFF, modulo 256. So 0xC0..0xDF
  become 0x80..0x9F, 0xE0..0xEF become 0xA0..0xAF, and 0xF0..0xFF become 0xE0..0xEF. Bytes 0x80..0xBF stay, so typed Yo (0xA8, 0xB8) is not
  mapped to its CP866 code.
- With any other selector the byte is returned unchanged.
- The routine has 6 direct callers. Name entry `R1480` takes at most 10 bytes, chat entry `R1258` needs a byte of 0x20 or more, and the
  long text entry is `R1267`. None of the three changes the case.
- The lower-case routine `R1173` maps 0x80..0x8F to 0xA0..0xAF and 0x90..0x9F to 0xE0..0xEF on RU. Its callers handle the hotkey letters of labels; it does
  not touch stored text.
- Drawing passes `R0793`: on RU 0x80..0xAF gain 0x30 and 0xE0..0xEF gain 0x10. On EN nothing changes.
- On EN a CP1251 letter keeps its byte, in a typed text and in a label. Of the 64 bytes 0xC0..0xFF, 16 draw their own letter in the shipped EN
  fonts (`TEXT-110`).
- The selector is the last character of the game file `main\id`, read once at start (`L11052`).

**Confidence.** High for the byte maps and the callers. Medium for the typed input byte: it is the CP1251 byte only when Windows sends one,
which depends on the keyboard layout and the code page of the system.

**Unknown.** The input byte on a system with another code page. Run: type one uppercase Cyrillic letter in a hero name on such a
system, SAVE, and read the name byte.

**Extends.** `TEXT-108`, `TEXT-110`.

## LOAD, mission end, the Alt+I reply, the corpse counter, a zero cost byte and the effect walk (EXP-0736)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-235 | A mission end keeps the ROM1 Player with `+0x28` = 0 and a name other than `Self`, so its privilege byte +0x68 and the trace flags stay (Medium); Safe mode dies with the AI session; a LOAD gives privilege 0 and the saved trace flags. | High / Medium / Unknown | ✔ promoted | [EXP-0736](../experiments/EXP-0736-rom1-saves-4/EXP-0736.md) |
| SESS-236 | ROM1 Alt+I (`R0399`) sends ten lines: last and average times in ms of the AI driver, script, activation and order ticks, and actor counts; averages are sums over the pass count +0xa4c. A LOAD keeps the count but not the sums. | High / Medium / Unknown | ✔ promoted | [EXP-0736](../experiments/EXP-0736-rom1-saves-4/EXP-0736.md) |
| SESS-237 | ROM1's campaign counter +0x128 runs over the whole campaign: only the new-game reset clears it. On a LOAD each hostile entry corpse adds 1, then the saved value is stored over the count (message order and delivery Medium). | High / Medium | ✔ promoted (amended) | [EXP-0736](../experiments/EXP-0736-rom1-saves-4/EXP-0736.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| SESS-238 | A cost byte of 0 at ROM1's two mover divides raises a divide error that no frame read resumes: the idle routine's catch-all restores the display and rethrows, and the entry filter does not list the code; the program ends (Medium). | High / Medium / Unknown | ✔ promoted | [EXP-0736](../experiments/EXP-0736-rom1-saves-4/EXP-0736.md) |
| SESS-239 | ROM1's effect walk ticks a payload held by two nodes twice; when it ends, only the first node holding it is freed and the payload is deleted, so the walk later calls through a dangling pointer. No code path read makes such a pair (Medium). | High / Medium / Unknown | ✔ promoted | [EXP-0736](../experiments/EXP-0736-rom1-saves-4/EXP-0736.md) |

### SESS-235

Windows `evidence/nav/r2-rom1/q6-factory.txt`, `q6-missionplayers.txt`, `q6-missionend.txt`, `q6-missionend-2.txt`, `q6-newrun.txt`, `q6-teardown.txt`,
`evidence/nav/r7-rom1/q6-newserver.txt`, `q6-thirdend.txt`, `evidence/nav/r10-rom1/c-streq.txt`, `c-selfname.txt`; censuses `evidence/nav/r1-rom1/q6-callers.txt`, `evidence/nav/r2-rom1/q6-callers2.txt`.

The Player constructor `R0201` has six direct callers.

| caller | use |
|---|---|
| `L22316` | a temporary Player in a refused join |
| `R0913` | the join factory: a new game or a new client |
| `R0423` | the map's Players; with `server+0x0c` = 0 it reuses the lone Player |
| `R0474` | the owner of Outposts |
| `R1575` | the Players of the mission registry |
| `R0203` | the archive's class factory: LOAD |

- The town transition builds no Player. Mission end `R0826` deletes the AI session `[L00004]` and the map object `[L04624]`. It keeps
  a Player only with `+0x28` = 0 and a name other than `Self` (`L07386..L16791`, string `L07385`), and clears its `+0x3d`. It stores nothing at
  `+0x68`.
- Privilege: kept from mission to town and into the next mission.
- Safe mode is `session+0xb388`. The next session constructor `R0077` stores 0 (`L00977`, or `L08510` on LOAD).
- The two trace flags are in the 400-byte block at `[server+0x118]`. The mission end leaves the server alive, so they stay. The server
  teardown `R1303` drops them. SAVE and LOAD carry the block (`SAV-646`).
- LOAD makes a new server (`R1304`) and new Players, whose constructor stores privilege 0.

**Confidence.** High for the callers, the mission end's stores and the constructors. Medium for survival: stores through computed
addresses are outside the displacement census of `MENU-103`.

**Unknown.** Run: type `#Chicken`, turn on script tracing and Safe mode, finish the mission, and in the next one test Alt+Q, Alt+T and Alt+I.

**Amends.** `MENU-103`: its Unknown on survival inside one process is answered. **Extends.** `SAV-1358`.

### SESS-236

Windows `evidence/nav/r1-rom1/q7-report.txt`, `evidence/nav/r2-rom1/q7-driver.txt`, `q7-s1.txt` to `q7-s7.txt`, `evidence/nav/r6-rom1/q7-tally.txt`,
`q7-ctor.txt`, `q7-serialize.txt`, `q7-clock.txt`, `evidence/nav/r8-rom1/q7-segend.txt`; censuses `evidence/nav/r1-rom1/q7-disp-a.txt`,
`evidence/nav/r2-rom1/q7-disp-b.txt`.

Lines, in order, each through `R0443`:

1. `Last Turn Statistics:`
2. an empty line
3. `Turn: %d, Segment: %d, Active - %d/%d.`: `+0x8bc`, `+0x8c4`, active actors, all actors
4. `AI:   %d, Script:  %d, Activating: %d.`: `+0x8ec`, `+0x8e4`, `+0x8dc`
5. an empty line
6. `Average Turn Statistics:`
7. an empty line
8. `Turn: %d, Segment: %d(%d), Scripted - %d.`: `+0x8c0`/n, `+0x8c8`/n, `+0x8c8`/(16n), scripted actors
9. the line of 4 with `+0x8f0`/n, `+0x8e8`/n, `+0x8e0`/n
10. an empty line

Sources, all in session `[L00004]`. A time is a `QueryPerformanceCounter` difference times 1000 divided by the frequency.

| metric | last, sum | what is timed |
|---|---|---|
| Turn | `+0x8bc`, `+0x8c0` | the whole AI driver `R0076`, once per 16 sub-ticks |
| Activating | `+0x8dc`, `+0x8e0` | the activity recount `L00164`; not run, so old, in Safe mode |
| Script | `+0x8e4`, `+0x8e8` | `R0433` and `R0428` |
| AI | `+0x8ec`, `+0x8f0` | the Group walk and `R1139` |
| Segment | `+0x8c4`, `+0x8c8` | the order tick `R0016` of one actor; the last value is the last actor not parked, the sum is over all |

- n is `+0xa4c`, raised once per driver run (`L23205`). Division is unsigned with no test for 0.
- `L00164` counts. Active: actors of a Player with `+0x28` nonzero whose Group is scripted (`[Group+0x3c]+0x48` nonzero) or whose 8-by-8-cell
  block is near a human's actor. Scripted: only the first kind. Actors of a human Player are in the total, not in Active.
- Window: since the session was built. The constructor clears the 100 dwords from `+0x8b8` and `+0xa4c`; no other reset was found.
- Serialize `R0270` stores and reads `+0xa4c` but not the sums. After a LOAD the averages divide new sums by the old count plus
  the new runs, so they read too low.
- The Alt+D trace line `Stats: last turn - %d, average: %d.` prints `+0x8bc` and `+0x8c0`/n (`L23206`).
- `R0400` is the Alt+U reply, not a second part of Alt+I (`AI-1452`).

**Confidence.** High for the strings, the order, the fields and the timers. Medium that no other code stores the sums, and for the names
"active" and "scripted", which follow the two tests read. Medium for the low averages after LOAD.

**Unknown.** Run: type `#Chicken`, press Alt+I before a SAVE and right after the LOAD, and compare the averages.

**Amends.** `AI-378`: its Unknown on the other lines of `R0399` is answered.

### SESS-237

Windows `evidence/nav/r2-rom1/q8-arm.txt`, `q8-init.txt`, `q8-reader.txt`, `q8-score.txt`, `evidence/nav/r3-rom1/q8-start.txt`, `q8-start-2.txt`,
`evidence/nav/r4-rom1/q4-dispatch.txt`, `evidence/nav/r5-rom1/q4-drainend.txt`; censuses `evidence/nav/r1-rom1/q8-disp128.txt`, `evidence/nav/r2-rom1/q8-callers.txt`;
`evidence/saves/census.tsv`.

- One increment, `L03707`: the message moves the drawable from stage 0 or 1 to stage 2, 3 or 4, and bit 0 of the active client's relation to the
  owner is set.
- One reset, `L08432` in `R0757`. Its callers are the program start (`L09120`) and the new-game arms (`L08431`, `L03810`). The constructor
  also clears it. The mission end does not touch it.
- Readers: the score `R0802` and the campaign writer `L08412`.
- Order on LOAD. The start `R0099` runs the first server sub-tick, handles the client queue up to the closing message of type 100 (`L03785`),
  and only then calls the campaign reader `R0434` (`L08116`), which stores the saved value (`L08414`).
- A corpse in the entry state is a new drawable at stage 0 that receives its saved stage, so it passes the increment's test. The saved value
  then replaces the count. A corpse in a save is therefore not counted twice (Medium).
- On a mission start without LOAD nothing replaces the count: a hostile actor sent already dead at stage 2 to 4 adds 1.
- Values in the 28 files that `tools/savdoc -mode authorship` marks original-authored (by the manifest of their directory, the population of `SAV-1341`): 0 to 6 in
  mission 10, 5 to 26 in 20, 26 in 30 and 31, 27 to 33 in 40, 33 in 41. The ranges rise with the mission number; the files are not one campaign.

**Confidence.** High for the increment, the reset sites and the order of the two calls. Medium that every entry corpse comes before the
closing message: `FAME-028` reads `R0611` as the last send of the step; its type 100 was taken from the function registry. The order also needs `view+0x80` = 0 at
`L23207`, where the pump is skipped otherwise (the start clears it at `L06689`), and delivery by the local transport inside the start, which `FAME-028` leaves
Unknown. Medium for the scope in play.

**Amends.** `FAME-022`: its Unknowns on rebuild order, initial corpses and scope. `FAME-028`: a loaded corpse adds a count, but the saved value replaces it. `SAV-602`: the producer it did not find is `L03707`.

**Amended.** EXP-0810. The change is 0. The corpses add in the drain that ends at message 0x64; the store `L08414` comes after it. Later messages find a stage of 2 or more on both sides and add nothing.

### SESS-238

Windows `evidence/nav/r1-rom1/q9-div-a.txt`, `q9-div-b.txt`, `evidence/nav/r2-rom1/q9-entry.txt`, `q9-filter.txt`, `evidence/nav/r3-rom1/q9-xcpttab.txt`,
`evidence/nav/r5-rom1/q9-idle.txt`, `q9-funcinfo.txt`, `q9-trymap.txt`, `evidence/nav/r6-rom1/q9-framehandler.txt`, `q9-cleanup.txt`,
`q9-rethrow.txt`, `evidence/nav/r7-rom1/q9-find.txt`, `evidence/nav/r8-rom1/q9-foreignfind.txt`,
`evidence/nav/r10-rom1/c-wrapper.txt`, `c-framehelper.txt`, `c-wrapinfo.txt`, `evidence/nav/r11-rom1/c-wrapstub.txt`, `c-wrapcatch.txt`,
`evidence/nav/r12-rom1/c-catchtype.txt`; frame census `evidence/graph/q9-frames.txt`; caller census `evidence/nav/r10-rom1/c-helpercallers.txt`; LOAD call graphs
`evidence/graph/q9-load-cost.txt`, `q9-load-cost-stop.txt`.

- Divides: `L07071` in the step `R0039` (callers `L06938`, `L02035`, `L06114`) and `L07076` in `R1345`. Neither tests the byte.
- Frames between them and the program entry. 27 routines on and beside the chain were decoded. Only two of them hold a handler that can stop the
  error: the idle routine `R0560` and the entry `L03695`. The unwind-only frames, such as `R0037`, have no try block. 19 routines set up no frame; none of
  them calls the frame helper `L23208` either.
- `R0560` has one try block with one `catch (...)` around the sub-tick (`L23209`, `L23210`, `L09413`). The frame handler sends an
  exception that is not a C++ throw to such a block (`L23211`).
- The catch body `L23212` calls `R1694`, which restores the display mode through the DirectDraw objects, and then rethrows
  (`R2103` with two zeros). It never continues the loop.
- The entry's filter `L23213` looks the code up in a table of ten codes at `L23214`. It lists the access violation and the floating-point
  codes, not the integer divide `0xc0000094`. The search then goes to the system's unhandled-exception filter.
- The start's own first sub-tick (`L03780`) is outside that try block. Between it and the entry frame lies the window wrapper `L12198`, whose frame
  the helper `L23208` makes. Its only catch takes `CException*` (type `L23215`, `SAV-1284`), not a divide error.
- The idle routine's mode 3 arm (`L09411`) also runs its sub-tick outside the try block.

**Confidence.** High for the divides, the try block, the rethrow and the table. Medium that the program ends: system code between
a window message and the sub-tick, an exception translator that could be registered per thread, and the system filter
were not read.

**Unknown.** Run: set the cost byte of the cell in front of a walking unit to 0 with a debugger and log the exception codes and the end
of the process.

**Amends.** `MOVE-086`: its Unknown on the zero divide and its first LOAD chain. `AI-1403`: the frames up to the thread start are listed here.
**Extends.** `SAV-1284`.

### SESS-239

Windows `evidence/nav/r1-rom1/q2-iter.txt`, `q2-remove.txt`, `q2-search.txt`, `q2-unlink.txt`, `q2-pool.txt`, `evidence/nav/r2-rom1/q2-clear.txt`,
`q2-transport.txt`, `evidence/nav/r4-rom1/q2-element.txt`, `evidence/nav/r10-rom1/c-walk.txt`, `c-listser.txt`; censuses `evidence/nav/r1-rom1/q2-callers.txt`, `evidence/nav/r2-rom1/q2-callers2.txt`.

- The walk `R0641` ticks each payload through slot `+0x18` (`L03082`), tests its byte `+0x40` and, when that is nonzero, removes it (`L05392`). The iterator `R0650` stores the next node in the cursor before it returns the payload, and
  gives 0 at the end and for an empty list.
- So removing the current node is safe, and a node appended during a tick is visited in the same walk unless the current node was
  the last one.
- Removal `R1118` searches from the head for the first node whose payload equals the key (`R1111`), unlinks that node only
  (`R1112`), returns it to the pool, and calls the payload's delete slot.
- Two nodes with one payload: neither is skipped, and both tick in each walk. At its end the payload is deleted once. The second node stays in the list. Its
  next visit calls through freed memory: in the same walk when it lies ahead, else in the next one.
- Direct callers of the removal are the walk itself (`L05392`) and the list clear `R1131`. No other code unlinks a node during a walk by a
  direct call. The clear would delete the shared payload twice.
- Sources of nodes: the appends through `R0647` and the LOAD arm `R1109`. The LOAD arm adds a node per archive reference with
  no test for a duplicate, so a file that names one effect twice would build the pair.
- `R0647` has a third caller, the list serializer `R1125` (`L18243`). It has no direct caller; one constant word at `L23216` names it. Its read arm also
  adds a node per reference with no duplicate test.
- No save was searched for a pair.
- The transport's tick appends its child and then clears its own `+0x44` and `+0x48`, so the child has one owner after it.

**Confidence.** High for the walk, the search and the unlink. Medium that play makes no pair: the direct callers of the append were read at
the call, and indirect callers are outside the census.

**Unknown.** What the freed block holds at the bad dispatch. Run: a debugger duplicate of one node of the list, then a trace of the
next walks.

**Amends.** `SAV-1439`, `MAGIC-433`: the iterator each left unread is read. So its child is first visited on c+11 when a node
follows the transport and on c+12 when the transport is last.

## First executor pass after a LOAD (EXP-0734)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-223 | After a ROM1 LOAD no post-load hook calls the order executor; when `app+0x6b8` is nonzero and `app+0x6bc` is not 3, the first call is the actor walk of the first sub-tick inside `R0099` | High / Medium | ● active | [EXP-0734](../experiments/EXP-0734-rom1-saves-3/EXP-0734.md) |

### SESSION-223

Windows `evidence/nav/r2-rom1/q9-win-*.txt`, `evidence/nav/r5-rom1/q7-win-R0037.txt`,
`evidence/nav/r6-rom1/q4-win-R0016.txt`, `q4-win-R0043.txt`; window
`evidence/nav/r10-rom1/c-win-R0455.txt`; censuses `evidence/nav/r2-rom1/q10-callers-dtor.txt`,
`evidence/nav/r9-rom1/q4-callers-4.txt`.

- LOAD suffix. After the archive, `R0414` repairs identities: the live actors, the dead list, the cell records
  (`R1597`), the AI manager (`R1485`) and the effects (`R1126`). It stores server `+0x2c` = 1. None of the
  calls is the executor.
- Start. `R0099` runs the LOAD at `L06688`. With `app+0x6bc` = 3 it leaves for `L13472` (`L23203..L23204`).
  Otherwise it sends the entry message at `L03843` and then runs the stepper `R0147` at
  `L03780` when `app+0x6b8` is nonzero. The stepper calls `R0193`: request drain, effect pass `R0426`, actor walk
  `R0427`. The walk calls each actor's slot `+0x18`, `R0037`, which calls the executor `R0016` at `L00086`.
- Executor callers. Two: `L00086` and `L00087` in `R0038`. `R0038` has no direct caller.
- Gates. The actor tick calls the executor for an actor with positive health, action other than 0x10 and `+0x3c`
  nonzero (`AI-455`, `SAV-1421`).
- Route continuation. An actor between centres is advanced by `R0039` in the progress-3 arm (`L06938`) and at the
  head of the walk `R0178` (`L02035`) and of the pursuit pass `R0043` (`L06114`). At a centre a route is used by
  pending kind 1 (walk), 5 (attack) and 8 (cast on a target), which call one of those two. No LOAD routine read here
  builds a route; the saved lists are read back (`SAV-1590`, `SAV-1406`).

**Confidence.** High for the call chain and the executor's caller census. Medium for the list of kinds, read from the
call sites rather than from the whole executor, and for the absence of a route build, bounded by the suffix's direct
calls.

**Unknown.** With `app+0x6b8` = 0 the idle arm is the network client, which calls the stepper nowhere (`SESS-IDLE-007`).
With `app+0x6bc` = 3 the idle arm `R0455` calls it (`L03779`); that branch of the start routine was not followed.

**Amends.** `SAV-CROSSNEXT-585`, `SAV-TURNLOAD-822` (their Unknowns on the first driver). **Extends.** `SAV-1590`,
`SAV-1406`, `AI-455`, `SAV-1421`, `SESS-IDLE-007`, `SESS-PACE-018`.

## Group dispatch: context and order (EXP-0727)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-199 | ROM1's Group dispatch has no callback: at sub-tick 6 of 16 the driver walks Players head to tail, each one's Groups head to tail, and calls R0023(session, Group) directly when session+0xb388 or the Group AI byte +0x45 is nonzero. | High / Medium | ● active | [EXP-0727](../experiments/EXP-0727-rom1-saves-1/EXP-0727.md) |

### SESS-199

Listings `evidence/nav/r1-rom1/q5-driver.txt`, `q5-tick.txt`, `evidence/nav/r4-rom1/q5-driverhead.txt`,
`evidence/nav/r3-rom1/q5-second.txt`, `q5-postpass.txt`; censuses `q5-callers.txt`, `evidence/nav/r4-rom1/q5-secondcallers.txt`.

- Context. The driver `R0076` takes the AI session `[L00004]` in `ecx` and the Player list `[L00380]` as its one argument
  (`L12298..L00279`). It hands the session and one Group to `R0023` (`L18958..L00282`). No other value is passed.
- Time. The world step `R0147` returns when `world+0x2c` is 0. It calls the driver when `world+0x04` mod 16 is 6. In the same
  step this is before the dead-list pass `R0860` (phase 12) and before `R0193`, the request pump and actor pass. The
  driver's other direct call is `L00163` in the thread loop `R0075` (`AI-385`).
- Order inside one run. The counter `session+0xbea8` rises by one (`L08514..L08515`). `R0433` and `R0428` run on the
  session. Then the walk runs, and after it `R1139` runs once on the session (`L06062`).
- The walk. Players from the list head, for each the Groups of `Player+0x24` from the head. The gate is tested per Group just
  before the call: `[session+0xb388]` nonzero, or byte `[Group+0x3c]+0x45` nonzero (`L00658..L21797`). `AI-1310` reads the
  same walk and gate.
- The next Group is looked up after the call by searching the list for the current one (`L14318`, `L22724..L22725`). When
  the call has taken the current Group out of that list, the search fails and the walk goes on with the next Player.
- The calls through `[L18230]` take the address of a local or session timer record and return nothing the walk uses.
- A second loop at `L01798..L22726` walks the Groups of one Player with the same gate. No rel32 call and no aligned dword
  names `L01798` (`AI-1267`).
- The arms of `R0023` by order value are in `AI-908`.

**Confidence.** High for the arguments, the gate, the two walks and their place in the step. Medium for the early end of a
Player's walk: `L14318` was read by its use here, not whole. Medium that `L01798` is unused: computed calls are outside
the census.

**Unknown.** None for the counter route. The other call `L00163` runs one pass before each block of 16 ticks of `R0075`
(`AI-385`); no encoded reference reaches the launcher of that loop, so it runs only through a computed address (`AI-1380`).

**Amends.** None. **Extends.** `AI-385`, `AI-908`, `AI-1267`, `AI-1310`, `AI-1380`.

## Tip popup, last-mission message and numeral clock (EXP-0743)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-259 | In ROM1 no direct call found on mission end or LOAD deletes or re-parents an open mission tip: child 0x10 stays in the map view (Medium: virtual calls). Close (0x45a) or a new tip (0x45b) deletes it; two page handlers delete only theirs. | High / Medium | ✔ promoted (amended) | [EXP-0743](../experiments/EXP-0743-rom1-saves-6/EXP-0743.md) |
| SESS-260 | ROM1 message 0x428 is handled by `L08084`, which puts the credits view `campaign+11c` on the root view and starts music; that field is a view pointer, not the LastMission word. Close posts 0x429 when LastMission is nonzero, else 0x421. | High | ✔ promoted (amended) | [EXP-0743](../experiments/EXP-0743-rom1-saves-6/EXP-0743.md), [EXP-0820](../experiments/EXP-0820-rom1-runs-10/EXP-0820.md) |
| SESS-261 | The ROM1 numeral merges on the victim and the number of the last 0x64 the client took from its queue. A late batch keeps that key: 0x64 is in the same queue (Medium: order in transit); `timeGetTime` at handling stamps only its life. | High / Medium | ✔ promoted | [EXP-0743](../experiments/EXP-0743-rom1-saves-6/EXP-0743.md) |

### SESS-259

Windows `evidence/nav/r1-rom1/q4-page.txt`, `q4-precreate.txt`, `evidence/nav/r2-rom1/q4-end.txt`, `q4-fail.txt`, `q4-loadarm.txt`, `q4-teardown.txt`,
`q4-unlink.txt`, `q4-shut.txt`, `q4-clear.txt`, `q4-links.txt`, `evidence/nav/r3-rom1/q4-missionarm.txt`, `evidence/nav/r5-rom1/q4-detach.txt`, `q4-find4.txt`,
`evidence/nav/r4-rom1/q4-leave.txt`; censuses `r3-rom1/q4-remove.txt`, `r4-rom1/q4-clearlist.txt`, `r2-rom1/q4-find.txt`.

- The two named handlers. `R1960` (detailed page) and `R2162` (pre-create) act on 0x45a alone: they take their popup (`+0x80`, `+0x1c0`) out
  of the child list, delete it and clear the field. Neither has an arm for 0x45b, a mission end, a SAVE or a LOAD.
- The mission tip is child 0x10 of the map view `[campaign+0xd0]`. The 0x45b arm (`L03630`) deletes an older child 0x10 and adds a new one; with tips
  off it does nothing. The 0x45a arm (`L12180`) deletes child 0x10.
- Mission end `L17970` calls the clear `R1301` and `R1302`; its win branch also `R1660`, and on the map view itself `R0809`, `R1298` and
  `R1670`; its branch without a win calls `R1283` (`L23851`). The LOAD arm `L06707` calls `R1283`, `R1303` and `R1301`. None of these
  appears in the censuses of the finder `R0375` or the removal `R0384`. `R1660` and `R1149` empty the lists of the root
  `+0xcc` and of `+0xd4` and hang the same map view into the root again.
- The list of the map view itself is emptied at one direct call, `L23852` in the window teardown `L23853`, which deletes the root views.
- So a tip open at a mission end or a LOAD is still a child of the map view when the next mission screen opens, until Close or the next tip.

**Confidence.** High for the handlers, both arms and the bodies named. High for the three direct-call censuses (60 callers of the removal, 8 of the list
clear). Medium that nothing deletes the popup on mission end or LOAD: calls through virtual slots were not followed. Medium for SAVE: no caller of the removal lies in the document writers, and the SAVE path was not walked. Medium for the picture: the popup was not
seen.

**Unknown.** The screen. Run: map 10 with tips on, leave the first tip open, SAVE, LOAD that save, and look at the top left of the map view; repeat with End Quest and the next mission.

**Amends.** `MENU-137`.

**Extends.** `TRIG-TIPS-087`, `TOWN-480`, `MISSION-LOAD-060`.

**Amended.** `SESS-309` observes the open box over SAVE and LOAD of one process, and `SESS-308` over a mission end.

### SESS-260

Windows `evidence/nav/r1-rom1/q6-table.txt`, `q6-index.txt`, `q6-open.txt`, `q6-disp-11c.txt`, `q6-disp-664.txt`, `q6-post.txt`, `evidence/nav/r2-rom1/q6-head.txt`,
`q6-arm.txt`, `q6-close.txt`, `q4-end.txt`.

- Dispatch. The campaign window subtracts 0x416 (`L23854`) and indexes the byte table `L12997` and the dword table `L12998`. 0x428 gives arm `L08134`,
  one call of `L08084`.
- Handler. `L08084` adds the object at `campaign+0x11c` to the root `campaign+0xcc`, calls its slot `+0x80` and the root's slot `+0x34`, sets bit
  0x40 of the screen mask `+0x3dc`, clears `+0x41c` and, with sound on, starts `inn_ssi.wav`.
- Two different fields share the number. `campaign+0x11c` is a pointer stored when the window is built (`L16623`). The LastMission word is `+0x11c` of the
  scenario record, that is `campaign+0x664`. The handler reads neither the word nor the record.
- Senders. The last-mission arm posts 0x428 (`L23092`) after it has stored the score and cleared the map view; the main menu's fourth button
  posts the same message (`L23855`).
- Close. When the view closes, `L23856` compares it with `campaign+0x11c`, clears bit 0x40 and reads the LastMission word: nonzero posts 0x429, zero posts 0x421
  (`L09345..L23857`). So after the last mission the credits lead to 0x429, and from the menu back to 0x421 while the word is 0.

**Confidence.** High for the tables, the handler, the senders and the close arm. High for the view's name by two claims: button 4 posts 0x428 (`MENU-168`), and
the credits roll from the main menu's button 4 (`MENU-ROUTE-163`).

**Amended.** EXP-0820: the credits after the last mission were run. They come after the film `m150`, end by themselves after 82.8 s and lead to the hall of fame (`SESS-551`).

**Amends.** `TOWN-483`.

**Extends.** `MENU-322` (it corrects the second inn of `TOWN-373`, `VIDEO-076` and `MISSION-174` to this view), `SAV-1336`.

### SESS-261

Windows `evidence/nav/r1-rom1/q12-ctor.txt`, `q12-merge.txt`, `q12-clock.txt`, `q12-disp-3e0.txt`, `evidence/nav/r2-rom1/q12-send.txt`, `q12-queue.txt`, `q12-queue2.txt`,
`q12-bytetable.txt`, `q12-armtable.txt`, `evidence/nav/r3-rom1/q1-pump.txt`, `q12-arm73.txt`, `q12-call.txt`, `evidence/nav/r7-rom1/q12-sendbody.txt`, `q12-flush.txt`,
`evidence/nav/r8-rom1/q12-mode.txt`, `evidence/nav/r10-rom1/q12-initdrv.txt`, `q12-ctordrv.txt`, `q12-dtordrv.txt`, `q12-disp-18b0.txt`.

- Key. The record's `+0x1c` is the victim's drawable and `+0x20` is `campaign+0x3e0` at the moment of construction (`L02938`). `R0568` merges only when both are
  equal. `+0x3e0` is written by the 0x64 arm from the message (`L09477..L02951`) and by two resets.
- Stamp. `+0x14` is `timeGetTime()` in the same constructor. It ends the display after 1000 ms and plays no part in the merge.
- Receipt. Opcode 0x73 reaches arm `L02661`, which calls the constructor at `L02663`. The arm and the 0x64 arm belong to one loop, `R0509`, which takes
  messages one at a time from one queue object (`R0513` on `L00625`).
- Sending. The sub-tick `R0193` raises the counter, runs the area pass and the actor pass, then sends 0x64 with the new number (`L09336`) and flushes. A blow
  of sub-tick N is therefore in front of the 0x64 of N, and the client gives it the key N - 1.
- Delay. If several sub-ticks arrive together, each blow is still handled between the same two 0x64 messages. Blows of different sub-ticks do not merge, and
  blows of one do. The delay moves only the stamp.
- The number of the blow is the drawable's health `+0xfc` minus the health in the message (`L02658..L02660`), not a value of the message.

**Confidence.** High for the key, the stamp, both arms and the sender's order. Medium that a delayed transport keeps the order within a connection: the queue object was
read, the network provider was not. The send routine adds a 0x64 with value 1 only when its object's `+0x18b0` is 0
(`L23858..L23859`). The server's object `L00522` is built with 1 there (`L23860`, `L23861`), and the only other store found at that displacement is
the destructor's 0 (`L23862`), so it adds none.

**Unknown.** A session with loss or reordering. Run: a network game with a delayed link, log opcode, `+0x3e0` and the numerals per handled message.

**Amends.** `ANIM-071`.

**Extends.** `ANIM-NUM-020`, `ANIM-072`, `SESS-TICK-026`.

## Order of work after a command, and the tile loader (EXP-0750)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-283 | A ROM1 command drained in a sub-tick reaches the actor walk of the same sub-tick; the group pass sees it 1 to 16 sub-ticks later. Of 172 stores at `+0x54` in the server range 151 lie in the order code (class of the base: Medium). | High / Medium | ● active | [EXP-0750](../experiments/EXP-0750-rom1-saves-8/EXP-0750.md) |
| SESS-284 | ROM1's tile loader makes a new object per file of a set mask bit. A missing file shows "FATAL ERROR: can't load" and the name, then aborts; one under 54 bytes raises a file exception; any other is kept unchecked (no run: Medium). | High / Medium | ● active | [EXP-0750](../experiments/EXP-0750-rom1-saves-8/EXP-0750.md) |

### SESS-283

Windows `evidence/nav/r2-rom1/q11-drain.txt`, `evidence/nav/r3-rom1/q11-actor.txt`, `q11-local.txt`, `q6-walk.txt`, `evidence/nav/r1-rom1/q5-stepper.txt`, `q5-drive.txt`,
`evidence/nav/r8-rom1/c-caster.txt`, `c-trapa.txt`, `c-trapb.txt`, `c-tick2.txt`, `c-tear.txt`; census
`evidence/census/store-54.txt` (stores at `+0x54`, `L23800..L23801`).

- Order in `R0147`. First the phases of the old counter: 6 mod 16 runs the group pass `R0076`; 12 mod 16 the regeneration and structure walkers. Then `R0193`: counter
  + 1, the queue drain `R0191` until no command is left, the effect pass, the actor walk `R0427`, the message flush.
- In the walk the actor slot `R0037` calls the order executor `R0016` (`L00086`) and then branches on the action word `actor+0x54`. So an order written by
  the drain is executed in the same sub-tick.
- The group pass of a sub-tick runs before that sub-tick's drain. It meets a new command at the next counter value 6 mod 16: 1 to 16 sub-ticks later.
- `R0192` drains and flushes without a counter step or a walk; what it stores waits for the next walk.
- Writers of `actor+0x54`. The census has 172 store rows; 151 lie in `L23863..L00879`, the order code. 79 rows have no owner in the committed function list,
  78 of them in that range. The executor has 22 rows: walk 1, turn 3, cast and strike values, 0 and 0x1a. The walk itself stores 0 for a unit at health 0 or below, then
  0x10 (`L01710`), and 0xd for a weapon-borne cast (`L13664`, `L15270`, `AI-609`). The teardown `R0208` stores 0x10, the constructor `R0185` and the cut `R1380` store 0. The rest are the member state machine `R0008` and the order
  setters and resets of that range; some of these rows store to the order record's own `+0x54` (`R0109`), not to the actor.
- Actor writers outside the order code: `L06036` (0xd, with the target at `+0x5c`) and `L06037` (0xe, with the cell at `+0x60`, `+0x61`) set the action of the temporary
  caster that `R0914` builds as a Unit of 0x198 bytes, for trap cells and scripts (`AI-618`, `AI-843`).
- Rows judged not to be actors by their routine: `L23864..L10206`, `R0201`, `R0890`, `R0415`. `L22274` adds 1 to `+0x54` of the actor's Player. `L23865`
  lies in the restore sequence; its operand was not traced.

**Confidence.** High for the order in `R0147` and `R0193` and for the executor before the branch. Medium for the list of writers: the class of a base register was judged by the routine it
is in, and most of the setters were read in older claims, not here. The thread loop `R0075` has the same sequence (`AI-371`).

**Unknown.** None for the order. For a writer outside the census: run a mission with a break on writes to one actor's `+0x54` for 200 sub-ticks and list the addresses.

**Extends.** `AI-371`, `SESS-TICK-006`, `AI-609`, `AI-618`, `AI-843`.

### SESS-284

Windows `evidence/nav/r1-rom1/q12-loader.txt`, `q12-loader-2.txt`, `q12-loader-3.txt`, `q12-bmp.txt`, `evidence/nav/r2-rom1/q12-open.txt`, `q12-read.txt`, `q12-abort.txt`, `q12-msg.txt`, `q12-n1.txt` to
`q12-n3.txt`, `evidence/nav/r3-rom1/q12-box.txt`, `evidence/nav/r4-rom1/q12-loopers.txt`, `evidence/nav/r8-rom1/c-seek.txt`, `c-throw.txt`.

- Call. The map open `R0514` passes the map's mask to `R0516` (`L10936`); `L23866` is the other direct call.
- Slots. Each set bit loads four files into four of the 128 pointers at `L10218`. The old object in the slot is deleted, a new object of 0x24 bytes is built by
  `R1152` and its pointer is stored. A clear bit deletes the four objects and stores 0. The dirt file goes to `L10220` when the mask is not 0.
- So a slot of a set bit is null only when the 0x24-byte allocation returns 0.
- Missing file. `R1152` opens the name with `R0535`. A 0 result builds the text at `L11995` plus the name, shows it (`R0517`) and calls `R0754`,
  which goes to `L16707`, shaped like the CRT abort (`L23867..L23868`, `TERR-TILE-292`). There is no null slot and no replacement tile.
- Malformed file. After a successful open the body reads 14 and 40 bytes, seeks to 0x36, allocates width times height plus 0x408, reads the palette and the pixels, and turns
  the rows round. The body itself tests no signature, bit depth, size or read result.
- Short file. A file shorter than 0x36 bytes does not pass the seek: `L23869` compares the offset with the file size and raises a file exception, cause 9 (`L23870..L23871`,
  `R1455`). Who catches it was not followed. For a longer file the read `R0533` cuts the count to the bytes left and returns 0 at the end; the caller ignores it. The palette table is cleared first, so its missing part is 0. Missing
  pixels keep what the allocator returned.

**Confidence.** High for the bodies. Medium for what the player sees: nothing was run, and a header with an absurd size (allocation failure, negative product) was not followed.

**Unknown.** The picture from a short tile. Run: a copy of the install with one tile bitmap cut to half its length, any map that uses its set; read the screen and the object's pixel block.

**Extends.** `TERR-TILE-292` (the missing file was read there; new here are the unchecked header and the short read), `TERR-SLOTADMIT-166`, `TERR-LOAD-002`, `TERR-LOAD-152`.

## Sack frame byte, the generator at Roam and the entry message of an off-centre actor (EXP-0732)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-211 | A sack of value 0 draws frame 0; values 1, 10, 100, 1000 and 10,000 draw frames 0 to 4, and 100,000 and above frame 5; the sender has no test for 0 and relies on the converted minus infinity (Medium). | High / Medium | ● active (amended) | [EXP-0732](../experiments/EXP-0732-rom1-saves-2/), [EXP-0758](../experiments/EXP-0758-rom1-runs-3/EXP-0758.md) |
| SESSION-212 | Roam (group order 0x11) redraws a direction with no count limit: a rectangle that holds none of the eight cells 20 away from the post loops forever; the generator state is one clock-seeded per-thread word no serializer read here writes. | High / Medium / Unknown | ● active | [EXP-0732](../experiments/EXP-0732-rom1-saves-2/) |
| SESSION-213 | The entry message gives an actor off its cell centre the centre of its mover's cell `+0x06/+0x07`, not its position; with stage 0 in the message its new drawable starts there with action `+0x84` 0 (Medium); later frames are Unknown. | High / Medium / Unknown | ● active (amended) | [EXP-0732](../experiments/EXP-0732-rom1-saves-2/) |

### SESSION-211

Windows `evidence/nav/r1-rom1/q2-win-L03104.txt`, `q2-win-L03746.txt`, `q2-win-R0279.txt`, `q2-win-L23226.txt`;
`evidence/nav/r2-rom1/q2-win-L20977.txt`; `evidence/nav/r4-rom1/q2-win-L18474.txt`; `fyl2x.py`, `evidence/fyl2x.txt`.

- Sender. The Sack arm loads the signed dword `Sack+0x1c`, calls the logarithm `L03746` and the conversion `R0279`, and
  stores the low byte at message `+0x0d` (`L04908..L04910`). There is no compare of the value.
- Value 0. The logarithm's zero arm loads the constant at `L20987`, minus infinity. Its two ways out, `L20975` and the
  call of `L18474` (`L20998`), return the same value when the exception is masked (`ITEM-320`, which leaves one table of
  that path undecoded). `L18474` stores the value, calls `L20973` and loads it again (`L20999`, `L21001`,
  `L21002`). The conversion is one `fistp qword` with truncation (`L21023`). For an infinity with the invalid exception
  masked the processor stores the 64-bit integer `0x8000000000000000`, whose low byte is 0.
- Powers of ten. The logarithm is `fldlg2`, `fxch`, `fyl2x`. For 10^1 to 10^6 the exact result rounded to 64 bits lies 0.365 to
  0.547 units in the last place above the integer, so truncation gives 1 to 6. The same three instructions on the host
  processor give 1 to 6, and n - 1 for 10^n - 1.
- Client. `L23227..L04893` stores the byte in `CBackPack+0x20` and lowers a value above 5 to 5.

| value | 0 | 1..9 | 10..99 | 100..999 | 1000..9999 | 10,000..99,999 | 100,000 and more |
|---|---|---|---|---|---|---|---|
| frame | 0 | 0 | 1 | 2 | 3 | 4 | 5 |

**Confidence.** High for the code and for the powers from 10 to 100,000 on a processor that rounds as the host does. Medium
for value 0, as in `ITEM-320`: the exception mask of the thread at the call was not read, though the requests read
in `MAGIC-572` keep it; an unmasked invalid operation would raise an exception instead.

**Unknown.** Whether a sack of value 0 occurs in play. Run: original, drop one item of price 0 alone, read message byte
`+0x0d` at `L04910` and the control word.

**Extends.** `ITEM-136`, `ITEM-137`, `ITEM-320`, `MAGIC-572`. New against `ITEM-320` are the powers of ten.

**Amended.** `SESS-311` gives byte 0 for a value written to 0. The run line stays open: no item of price 0 was dropped
and the control word was not read.

**Amended.** `SESS-319`: a document dropped alone makes a sack of value -1, which sends byte 0 and draws the small
frame.

### SESSION-212

Windows `evidence/nav/r1-rom1/q4-win-R0155.txt`, `q4-win-R0291.txt`; `evidence/nav/r2-rom1/q4-win-R0576.txt`,
`q4-win-R1716.txt`, `q4-win-R0124.txt`; census `evidence/nav/r1-rom1/q4-callers.txt`.

- Draw. The arm draws when the largest member distance is below 10 or the pass counter AI `+0x15` is above 0x32. One try is
  one call of the generator `R0179` (`L00469`); direction = draw * 8 / 0x8000; the candidate is the post
  AI `+0x0a/+0x0b` plus 20 cells per axis along the direction.
- Test. The candidate is compared, as a signed 32-bit sum, with the bytes `+0x58ee0` to `+0x58ee2` for x and `+0x58ee1` to
  `+0x58ee3` for y, both ends included. Any failure jumps back to `L00469` (`L00477`). Nothing counts the tries and no
  other exit exists.
- Impossible rectangle. An inverted or empty rectangle, one that reaches less than 20 cells from the post on both sides of
  both axes, or a post far outside it admits none of the eight cells. The loop then never ends: the post and the counter
  stay unchanged, the generator advances, and the server tick does not return. No division depends on the rectangle.
- State. The generator is the C runtime's (`AI-RAND-058`): one 32-bit word in the per-thread block at `+0x14`. `srand`
  (`R0291`) has three calls: `L12227` and `L12228` with the millisecond clock, `L00376` in the AI manager's
  constructor with the seconds clock. Every caller of the generator on that thread shares the word.
- SAVE. No serializer read in this experiment or in the cards cited writes it. LOAD builds a new manager, and so seeds the word
  again, when `[L00004]` is 0 (`AI-654`, `AI-1047`; Medium that every LOAD does).

**Confidence.** High for the loop, its test and the three seeding sites. Medium for the new seed at LOAD. Unknown for the
word's value when Roam runs: it depends on the clock and on every earlier draw.

**Unknown.** The word at the first Roam draw. No shipped map authors order 0x11 (`AI-710`). Run: original with an
owner-prepared map whose group has Roam; log the word at `L00469`; a second map with a playable rectangle under 20 cells
wide and high shows the hang.

**Amends.** `AI-ROAM-025`: its Medium on termination. The loop ends only if at least one of the eight cells lies inside.

**Extends.** `AI-526`, `AI-RAND-058`, `SESSION-124`, `AI-654`, `AI-1047`.

### SESSION-213

Windows `evidence/nav/r2-rom1/q5-win-L23228.txt` (from `L23229`), `evidence/nav/r3-rom1/q5-win-R0040.txt`,
`q5-win-R0165.txt`.

- Centre test. `R0040` returns 1 only when both sub-cell bytes of the position record, `+4` and `+5`, are 0x80.
- Centred actor: the message takes the position itself, `cell * 256 + sub-cell` (`R0165`, `R0166`), which is the cell
  centre.
- Any other actor: the message takes the two bytes of the mover's word `+0x06` and sends `cell * 256 + 0x80` for each axis
  (`L21457..L09197`). The actor's own sub-cell is not sent.
- Drawable. The client's state arm stores the pair at `+0x08/+0x0c`. A new drawable has action `+0x84`, clock and run counter 0,
  and keeps action 0 when the entry message carries stage 0; stage 1 starts action 6 (`ANIM-194`). For the four mages of the
  save `ANIM-195` names, all with stage 0, whose mover cells are 21,38; 20,38; 22,39; 19,38, the first values are:

| unit | `+0x08` | `+0x0c` | `+0x84` |
|---|---|---|---|
| 153 | 0x1580 | 0x2680 | 0 |
| 160 | 0x1480 | 0x2680 | 0 |
| 168 | 0x1680 | 0x2780 | 0 |
| 183 | 0x1380 | 0x2680 | 0 |

**Confidence.** High for the sender. Medium for the table: the cells are `ANIM-195`'s, that save's writer is its card's
statement and was not checked again, and no tick may move an actor before the message.

**Unknown.** The three fields over the next frames. Run: LOAD that save in the original with the clock stopped; read `+0x08`,
`+0x0c`, `+0x84`, `+0x94` of the four drawables at each of the first 32 frames and log messages 0x6b and 0x72.

**Extends.** `ANIM-194`, `ANIM-195`, `SAV-1119`.

**Amended.** `ANIM-601`: later frames keep the point `+0x08/+0x0c`; nothing changes it until the next step starts at that centre (Medium: no other message counted). Action `+0x84` stays 0 and `+0x94` only turns the idle picture.

## The session block of a ROM1 SAVE: relation matrix, header and result area (EXP-0747)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-271 | In 29 labelled world saves (six maps) matrix row 0 and column 0 are zero and the Player block is the map rows with diagonal 2. Action 10 sets the low two bits of one cell; a blow sets bit 0 each way where they are 0. | High / Medium | ● active | [EXP-0747](../experiments/EXP-0747-rom1-saves-7/EXP-0747.md) |
| SESS-272 | Session header bytes 4 to 7 (`+0xa9c0`) hold the address of the session object itself in the process that saved; LOAD overwrites them. No body found reads them; bytes 0 to 3 are the template {1, 1, 0, 0}. | High / Medium | ● active | [EXP-0747](../experiments/EXP-0747-rom1-saves-7/EXP-0747.md) |
| SESS-273 | No preserved ROM1 save has a nonzero byte in the 400 bytes from session `+0xa828` (0 of 91 world saves), and no claim shows one. Setup zeroes them and only the serializer names them (Medium for other access). | High / Medium | ● active | [EXP-0747](../experiments/EXP-0747-rom1-saves-7/EXP-0747.md) |

### SESS-271

Windows `evidence/nav/r1-rom1/q8-join.txt`, `q8-flip.txt`, `q8-act10.txt`, `q9-ctor.txt`, `r2-rom1/q8-reg.txt`, `q8-reg2.txt`, `q8-load.txt`, `q8-order.txt`,
`q8-gap.txt`, `q8-join2.txt`, `r3-rom1/q8-diagoff.txt`, `q8-gapcallers.txt`, `r5-rom1/q8-ini.txt`, `q8-inicall.txt`, `q8-inicallers.txt`; census
`evidence/census/matrix.tsv`, `matrix-vs-map.tsv`.

- Mission start. The constructor zeroes the 2,500 bytes. The map loader stores each type-5 row at `[idx][1..16]` and forces 2 on the diagonal. It never
  writes column 0.
- Registration `R0263` would fill row 0 and column 0. It has two direct callers. `L09653` is skipped when `[L00004]` is null (`L23872`).
  `L23873`, in `R0429`, has no such test and runs only for a Player section whose parsed key is nonzero; it stores 2 at Player `+0x28`
  first. The labelled saves show the result of neither.
- Join. `R0131` copies a reference Player's row and column to the new Player, stores 2 at `[reference][new]` (`L00872`), and 0 both ways
  between human participants (`L23874`, `L00257`, `L00258`, `L00259`; `AI-DIPLO-005`).
- What the saves show. All 29 labelled world saves have row 0 and column 0 zero and nothing outside the Player block. Every block cell equals the
  shipped map row with the forced diagonal. Six of the files are at sub-tick 1. Map 41 ships 1 at `[1][1]`; its saves hold 2.
- No labelled save shows a changed cell. The 29 files cover maps 10 (14 files), 20 (8), 40 (3), 41 (2), 30 and 31 (1 each).
- Action 10 (`L12375..L00891`): `[a][b] = (old & ~3) + value`, one direction. A value above 3 would carry into higher bits. Row 0, column 0 and `[b][a]` stay.
- Blow (`R0226` to `R0126`): for each direction on its own, bit 0 is set when the low two bits are 0. A 1 stays 1 and a 2 stays 2. Row 0 and column 0 stay.
- SAVE copies the bytes raw, so both changes are in the file.
- Witness of the changes, three unlabelled saves of map 131. The map's only action 10 is (6, 1, 2) and all three hold `[6][1]` = 2 against the
  map's 0, with `[1][6]` still 1. Two of them, with live pointers, also hold `[1][3]` = `[3][1]` = 1 against 0 and 0. Row 0 and column 0 are zero in all three.
- Over all 91 decoded world saves of any origin row 0 and column 0 are zero.
- `L23559`, in unindexed code, holds the action-10 store a second time. No direct call and no dword names it.

**Confidence.** High for the bodies and for the mission-start content: six files at sub-tick 1, five of them named by `SAV-1221`. The label original-authored comes from the folder a file was kept in, not from its bytes.
Medium for the witness of the
changes (unlabelled files) and for a network game, whose joins were not seen in a save.

**Unknown.** Row 0 and column 0 in a network save. Run: a two-player local game, SAVE at the host, read 2,500 bytes at session-wire 1856.

**Amends.** `AI-DIPLO-082`: one more body with a store exists, with no direct call and no dword that names it. **Extends.** `AI-DIPLO-083`, `AI-DIPLO-005`, `AI-DIPLO-085`.

### SESS-272

Windows `evidence/nav/r1-rom1/q9-ctor.txt`, `q9-self.txt`, `q9-serial.txt`, `q9-callers.txt`, `q9-disp.txt`, `r2-rom1/q10-reset.txt`, `q10-resetcallers.txt`; census
`evidence/census/session.tsv`.

- Two stores. The session setup `R1289`, called by three constructors, stores `this` at `[this+0xa9c0]` (`L23875`). `R1485` stores it again
  after LOAD (`L07741`). The displacement census of `0xa9c0` has these two rows and no load.
- SAVE copies the 2,508 bytes from `+0xa9bc` raw, so the file holds an old heap address. Its value carries no game state.
- Census: 29 of 29 labelled world saves hold a nonzero dword there and bytes 0..3 = 1, 1, 0, 0.

A writer can put any value there: LOAD replaces it before play.

**Confidence.** High for the stores, the overwrite and the count. Medium that nothing reads it: a read through a pointer to `+0xa9bc` is outside
the census.

**Unknown.** None that changes a file.

**Extends.** `SAV-710`: the setup store is the second writer.

### SESS-273

Windows `evidence/nav/r2-rom1/q10-reset.txt`, `q10-near.txt`, `q10-spare.txt`, `r1-rom1/q9-serial.txt`; census rows `r1-rom1/q10-disp.txt` (each dword displacement
`0xa828..0xa9b4`), `r5-rom1/q10-odd.txt` (the other 300 displacements, no hit), `r3-rom1/q10-imm.txt`; `evidence/census/session.tsv`, `evidence/census/all/session.tsv`.

- `R1289` clears 100 dwords there. `R0270` writes them on SAVE and reads them on LOAD (`L23849`, `L23848`). The two searches found no other
  instruction that names an address in the range.
- Files: 129 preserved first-game saves of any origin, one refused by the reader. 91 have a world half and all 91 hold 400 zero bytes. 29 of
  them are labelled original.
- Ledgers: the search of the first-game claims for the offset found the layout only, no value.

**Confidence.** High for the count over the preserved files. Medium that the original never fills the area: an indexed or bulk access from a lower
base would not show in the searches.

**Unknown.** Who the area was meant for.

**Extends.** `SAV-SESS-031`.

## Runs of the original: town rooms, menu, mission 10 to its win (EXP-0755)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-307 | EN run: mission 10 won, Continue pressed, SAVE, then LOAD of that save: the server sends the success message again (`L23779` a second time) and the Mission Completed panel is on screen within 3 s of the LOAD. | High / Medium | ✔ promoted (amended) | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md), [EXP-0768](../experiments/EXP-0768-rom1-runs-4/EXP-0768.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| SESS-308 | EN run: from the win of mission 10 to the start of mission 20 the pack strip, the spell book, the open tip box and the selection of the hero all stay as they were. The permanent list `campaign+0x5f8` goes from 0 to 9 entries. | High / Medium | ✔ promoted (amended) | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md), [EXP-0823](../experiments/EXP-0823-rom1-runs-11/) |
| SESS-309 | EN runs: a mission tip left open stays over the mission menu, the End Quest panel, a SAVE and a LOAD of one process, also over another mission. A new process shows none: the client keeps the box, the save does not hold it. | High / Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |

### SESS-307

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 3. The hero was made safe by the original's typed commands
`#Chicken` and `#modify self +god`; the win came from the map's own trigger.

- The last dialogue page closed, `L23779` was entered once and the panel showed Victory! and Continue.
- Continue: the map again. `L23779` stayed at 1 through 8 s and the SAVE.
- LOAD: `L23779` was entered again before the first picture, 3 s after the click. The panel was on screen, and still
  9 s later.
- Victory! then led to the film and to mission 20.

**Confidence.** High for this order. Medium for other missions and for a dead hero.

**Amends.** `MENU-388`.

**Amended.** `EXP-0768`, EN run (`readings-d.tsv`, Q16): a save of a won mission 10 showed the panel after the LOAD again. Continue there was followed by
Mission Failed, within 4 s in one try and by the look at 45 s in the other; the cause was not read. A mission 10 won by the typed command, continued for 13 s
and saved, showed no panel after its LOAD. So a win typed as a command did not reproduce it; this is not the trigger win of the card.
EXP-0810. The failure is trigger 11 of `10.alm`: check 18 on unit 21, the woman, adds 1 to `session+0xb3b4` when her `+0x54` is 0x10, and the reporter tests that counter (`L27940`) before the win. In the save of the run she lies at health -9, so one more point of decay kills her: within 4 s at most (`HERO-DECAY-069`). The reload plays no part: the counter, the death and the test are the same without it, and latch 1 does not stop the failure arm. High for the chain, Medium for the run.

### SESS-308

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 3, no shop, inn or school between the missions.

- At the win the pack strip and the book were open and a tip box stood at the upper left. The first picture of mission
  20, 3 s after the film, shows all three, the same tip text, and the hero selected.
- The list at `campaign+0x548+0xb0`, count `+0xb4`: 0 entries in mission 10 and during the film, 9 in mission 20.

**Confidence.** Medium: one passage.

**Amended.** EXP-0810. Through a town, by reading. The pack strip stays as it was. The spell book is closed when the player enters the shop or the inn (`MISSION-182`), else it stays. The selection becomes one hero: the primary hero at the end of the map, or the hero last shown in a room (`UNIT-685`). The tip box stays until the next mission's opening dialog closes; then, with tips on, it is replaced by a new one with that mission's text (message 0x45b, `L03630`). High for the routines, Medium in play.

**Amended.** EXP-0823, seen: through the town, the inn, a talk there, a SAVE in the town and a LOAD of that save from mission 30 the box stays child `0x10` of the map view, not drawn while a room is on the screen. It is drawn again in mission 30, which has no opening speech, so there it stays until a
later tip or Close. The first Close in a room deletes it unseen (`MENU-770`).

### SESS-309

EN `rom.exe` run by `tools/origrun`; launches 3 and 4 at 1024x768, launch 7 at 800x600. Mission 10, first tip, never closed.

- Launch 3: Escape, Save Game, a named save, Escape, Load Game, that save. The box stands at (10,20) of the screen over the mission menu,
  after the SAVE and after the LOAD, with the same text.
- Launch 4: LOAD of the same save in a new process. No box 3.5 s and 10 s after the LOAD.
- Launch 7: End Quest with the box open. It opens a panel with Victory! greyed, Exit to Main Menu, Exit to Windows and Return to Game; the box
  stays under it. Exit to Main Menu: no box on the main menu.
- Launch 7: mission 10 again, the box open, then LOAD of a save of mission 31 from the mission menu. The box of mission 10 stands over
  mission 31.
- So the box belongs to the client's map view, which LOAD keeps. The save does not hold it.

**Confidence.** High for the pictures. Medium for other tips.

**Amends.** `SESS-259`.

## Runs of the original: saves, loads and a second campaign (EXP-0755)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-310 | EN run: the selection after a LOAD is the one of the save. With three heroes selected at the end of a mission or at the LOAD, a save with one selected gives count 1 and that hero, from the town menu and from the mission menu. | High / Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |

### SESS-310

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 4, map 141 with four heroes from a save the original wrote,
speed position 0. Reads of map view `+0x138` and `+0x140`; the mission was ended by the typed `#victory`.

- Three heroes selected, Victory: in the town `+0x140` is 1. LOAD of a mission save from the town: count 1, the mage
  who was selected at its SAVE.
- Three heroes selected in the mission, LOAD of the same save from the mission menu: count 1, the same mage.
- Saves made with another hero selected gave that hero after LOAD.

**Confidence.** High for the counts. Medium for a save with several selected.

**Amends.** `SAV-1822`.

## The empty-unlock tavern open and the Load dialog paint (EXP-0752)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-295 | A tavern open with no permanent unlock beside a shelf drops every type and selects -1 (High); caption `R0600` then reads address 0xfffffffc at `L08098` (Medium for the calls between). No earlier refusal; it needs a party selection. | High / Medium | ● active | [EXP-0752](../experiments/EXP-0752-rom1-saves-9/EXP-0752.md) |
| SESS-296 | The Load list draws a two-tone bevel for every visible row, filled or not; an empty row gets nothing more. The selected row is darkened, then text. Load, Delete and Cancel are drawn as lines at 3-7, 8-12 and 13-17 twentieths of the width. | High / Medium | ● active | [EXP-0752](../experiments/EXP-0752-rom1-saves-9/EXP-0752.md) |

### SESS-295

Windows `evidence/nav/r1-rom1/q2-enter.txt`, `q2-caption.txt`, `q2-has.txt`, `q2-party.txt`, `q2-first.txt`, `r2-rom1/q2-a.txt` to `q2-d.txt`, `q2-resize.txt`; census row
`r3-rom1/q2-view.txt`.

- Open `R1412` tests each shelf type with `R1606` against the permanent list. An empty list matches none, so the array of offered hires stays at size 0 and,
  through `L08094`, its pointer stays null.
- Count 0 stores -1 in the selection `view+0xb8` (`L11498`). The loop that adds InnNPC people does not change it.
- The last four callees before the caption are `R1994`, `L23876`, `R2326` and `R1930`. Read whole, none writes `+0xb8`. Earlier calls after the store, among them slot `+0x48` at
  `L23877`, slot `+0x14` at `L23878`, `R0082` and `R2336`, were not read; no store at `+0xb8` in the census lies in the direct ones.
- The caption call is at `L08097`. It accepts selection <= count - 1, signed: -1 <= -1 holds. `mov edx, [ecx + edx*4]` at `L08098` has ecx 0 and edx -1, so
  it reads 0xfffffffc.
- The routine has no return between the shelf loop and the caption.
- One earlier unchecked read, at `L08100`, needs the current party selection. If `L08099` finds none, that read is the first bad one (`SAV-930`).
- A non-empty permanent list that holds no shelf type takes the same path.

**Confidence.** High for the selection, the test and the address. Medium for the way between them: the earlier calls, the callees of the last four
and the virtual calls were not followed.

**Unknown.** What the program does after the bad read. Run: EN original, a town save whose permanent list has count 0 and whose town record has a shelf type; LOAD, enter the
tavern, read the exception code and address.

**Extends.** `SAV-926`, `SAV-928`, `SAV-929`, `SAV-930`, `MERC-SHELF-002`.

### SESS-296

Windows `evidence/nav/r1-rom1/q8-build.txt` (three parts), `q8-list.txt`, `q8-row.txt`, `r2-rom1/q8-list2.txt`, `q8-vt.txt`, `q8-btnctor.txt`, `r3-rom1/q8-listctor.txt`,
`q8-btnpaint.txt`, `q8-btnpaint-2.txt`, `q8-dlgctor.txt`, `q8-center.txt`, `q8-open.txt`, `r4-rom1/q8-base.txt`, `q8-setrect.txt`, `r6-rom1/q8-savelist.txt`.

Dialog. `L23879` passes left 100, top 30, right 600, bottom 450. `R0707` cuts 500 x 420 to 488 x 360 and centres it on the screen size `[L00618]` x `[L01259]`; at
640 x 480 that is (76, 60)..(564, 420). The rectangles below are relative to the dialog, W = 488.

| Control | Left, top, right, bottom |
|---|---|
| label 1, text 0x97 | 40, 32, W-40, 56 |
| label 2 | 40, 68, W-40, 92 |
| list, id 3 | 40, 92, W-64, B |
| scroll bar, id 10 | W-64, 92, W-40, B |
| Load, id 4 | 3W/20, B+24, 7W/20, B+48 = 73..170 |
| Delete, id 6 | 8W/20, B+24, 12W/20, B+48 = 195..292 |
| Cancel, id 5 | 13W/20, B+24, 17W/20, B+48 = 317..414 |

B = 92 + n × pitch + 2; pitch = height of font 1 + 4; n = 192 / pitch, rounded down.

List painter `R2146`:

1. The parent paints its background under the list. The list has no fill of its own.
2. For each of the n visible rows, with no test of the entry count, y0 = top + 2 + i × pitch. Colour (8, 8, 8): (L+1, y0-2)..(R-5, y0-2) and
   (L, y0-1)..(L, y0+pitch-5). Colour (94, 115, 101): (L+1, y0+pitch-4)..(R-5, same) and (R-4, y0-1)..(R-4, y0+pitch-5).
3. For each row whose index is below the count: when selected, `R0732` darkens (L, y0-1, R-4, y0+pitch-3) at level 10; the text goes to (L+4, y0-2) in ink
   `[L06235]`, or `[L13372]` when selected with focus state 4, `[L23880]` when selected without it.

So an empty row is the background and its four lines.

Button painter `R0768`, one for all three. The right and bottom edges below are the rectangle's minus 1.

1. The parent's background; no fill.
2. The label is centred at (l + w/2 + 1, t + h/2). Ink `[L13372]` when the button is hovered (`+0x68`) or has state 4, and is enabled, else `[L06235]`; with
   `+0x64` set, table `L03617` when hovered and `L03616` when not. Text shadow 2 pixels, 4 while pressed with the pointer inside.
3. Two lines each at the right and the bottom in colour (7, 12, 9): (r, t+2)..(r, b-2), (r-1, t+1)..(r-1, b-1), (l+2, b)..(r-2, b), (l+1, b-1)..(r-1, b-1), and the point
   (r-2, b-2). One line each at the top and the left in (41, 69, 63): (l+2, t)..(r-2, t), (l, t+2)..(l, b-2), and the point (l+1, t+1). Pressed with the pointer inside swaps the colours.
4. A disabled button is darkened over its rectangle at level 3. Load is disabled when no file is found.

**Confidence.** High for the two painters, the constructors and the dialog size. Medium for the controls' place on the screen: the conversion `R1224` from dialog to screen was
not read, and no picture was compared.

**Unknown.** The pixel picture of the darkening levels. Run: EN original at 640 x 480, Load Game with two saves; capture the frame.

**Extends.** `MENU-120`, `MENU-115`, `DLG-BUTTON-039`, `DLG-PANEL-035`. **Amends.** `MENU-121`, `MENU-122` (which builder is the Load dialog's).

## Runs of the original: graves, a sack of value 0, the damage rectangle and the tips at 800x600 (EXP-0755)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-311 | EN run, sack value set to 0 by a memory write: the sender `L03104` puts byte 0 into the sack message and nothing fails. Drop Gold confirmed once with 0 sent no sack; an item of price 0 was not tried. | High / Medium | ✔ promoted (amended) | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md), [EXP-0758](../experiments/EXP-0758-rom1-runs-3/EXP-0758.md) |

### SESS-311

EN `rom.exe`, 800x600, run by `tools/origrun`; launch 7. Table `evidence/derived/sack.tsv`; probes at `L03747` and
`L04910`.

- Drop Gold with the text 0 and Enter: the sender is not entered and the purse stays.
- 70 gold dropped: value 70, byte 1. `Sack+0x1c` was then written from 70 to 0, the game saved and that save loaded.
  The sender read value 0 and got byte 0; the game went on.
- Other values: 14 gives 1; 200 to 400 give 2; 1064 gives 3.
- The sack written to 0 still paid 70 when the hero took it.

**Confidence.** High for the bytes. Medium for a sack of value 0 from play.

**Unknown.** Whether play makes a sack of value 0: no item of price 0 was dropped. The control word at the sender.

**Amends.** `SESSION-211`.

**Amended.** `SESS-319`: play makes a sack of value -1, from a document; its byte is 0. No sack of value 0 was seen. The
control word was not read.

## Runs of the original: a document on the ground (EXP-0758)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-319 | EN run: a quest document dropped alone makes a sack of value -1; the message carries byte 0, the small sack is drawn, and SAVE and LOAD keep value and picture. | High / Medium | ✔ promoted | [EXP-0758](../experiments/EXP-0758-rom1-runs-3/EXP-0758.md) |

### SESS-319

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 3, mission 31, from a town save the original wrote. Table `evidence/derived/sack.tsv`; probes at
`L03747` and `L04910`.

- The document was dragged from the pack onto the ground. The pack cell was empty afterwards, and the sender `L03104` ran once: value -1, byte 0. The client arm
  `L04890` ran once.
- The value is gold plus the sum of the item prices (`ITEM-SACK-010`); the shop lists the document at price -1 (`SHOP-161`).
- The small sack stood in the hero's former cell when he walked off, and again after SAVE and LOAD, when the sender read -1 and sent 0.
- The other four sacks of the map had the values 200, 300 and 400 with byte 2 and 1064 with byte 3.

**Confidence.** High for the values and bytes. Medium that every document behaves so: one item was dropped.

**Unknown.** An item of price exactly 0. The x87 control word at the sender.

**Amends.** `SESS-311`, `SESSION-211`, `ITEM-320`.

## Start of the program, missing files and written pictures (EXP-0770)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-337 | ROM1's three start logos are movies played one after another; a left or right press, key, close or quit message ends the current one and skips the remaining logos and the intro. No timer is set; a middle press does nothing. | High / Medium | ✔ promoted (amended) | [EXP-0770](../experiments/EXP-0770-start-files/) |
| SESS-338 | If ROM1 cannot start its display it aborts without a retry after "Error initializing video" (first "Unable to set video mode" if its mode call failed), or after the latter alone at the second mode call. A lost primary is retried endlessly. | High / Medium | ✔ promoted | [EXP-0770](../experiments/EXP-0770-start-files/) |
| SESS-339 | A name `R0535` cannot open gives, by caller, a named fatal box and abort (pictures), a library box while play goes on (messages; empty, Medium), an uncaught exception and abort, or no report there (sound, movie, script, map). | High / Medium | ✔ promoted | [EXP-0770](../experiments/EXP-0770-start-files/) |
| SESS-340 | ROM1's figure painter writes a picture only as a cache for its own reader: `%TEMP%\allods<N>.$$$`, when a named repaint meets changed equipment. It is not a valid BMP, is overwritten each time and is deleted at a normal exit. | High / Medium | ✔ promoted | [EXP-0770](../experiments/EXP-0770-start-files/) |
| SESS-341 | No picture of ROM1 was found that reaches the reader with the text "Invalid bitmap file": its class is made for the screenshot, which only writes, and in a factory without a caller. The reader tests two reads and no later one. | High / Medium | ✔ promoted (amended) | [EXP-0770](../experiments/EXP-0770-start-files/) |
| SESS-342 | ROM1's `.ppm` reader is not reached: its two callers are a routine without a caller and the texture code of a display class not made (Medium). A name with `.pcx` is kind 3, `.ppm` kind 1, `.bmp` or `.dib` kind 2. | High / Medium | ✔ promoted | [EXP-0770](../experiments/EXP-0770-start-files/) |

### SESS-337

Windows `evidence/nav/r1-rom1/q1-*.txt` and `r2-rom1/q1-*.txt`.

- Order. The start-up tail `L24606..L24607` calls `R2035` and, only on a nonzero result, `R1658` with argument 0, the intro. Then it posts message 0x421.
- Condition. The tail plays movies when the dword `L03937` is not 0 and the command line holds none of `-startserver`, `-internetserver` and `-aslfile`. With `L03937` at 0 it runs
  `R2036` and posts 0x464 instead.
- Logos. `R2035` needs the byte `L12933`, 1 at first. It plays `video4\logos\1c.smk`, `buka.smk` and `nival.smk`, each only when the one before returned nonzero.
- What ends one. The movie loop `R0719` returns 0 for the messages 0x10, 0x12, 0x100, 0x104, 0x201 and 0x204: close, quit, key down, system key down, left press, right press.
  0x207, the middle press, is not in the list. At its own end the movie returns 1.
- Wait. No logo has a minimum or maximum time. The length is that of the movie file. Messages queued before the loop starts are taken before the first frame, so an early key can end a logo at once.
- Unused picture logos. The control of vtable `L24608` shows `.bmp` pictures from the table `L24609` for 4000, 4000, 6000 and 30000 ms (`L24610`, message 0x438). A left press or a key ends only
  the picture shown. The only pushes of 0x438 are in the control's own three bodies, so no starter was found.

**Confidence.** High for the order, the list of messages and the absence of a timer: whole bodies. Medium that the picture control is never started: a post through a computed message number is not excluded.

**Unknown.** The length of each logo on screen. Run: the EN original, normal start, no input, one capture every 0.2 s for 60 s; read the first and last capture of each logo.

**Extends.** `MENU-ROUTE-164`, whose Unknown asks whether Esc also skips the logos: it does, and the intro with them.

**Amended.** By `MENU-624`: the starter of the unused picture page is message 0x427 (`L25239`, `L12044`), and no instruction was found to send it. The time limits belong to the pictures 1 to 4 on that route.

### SESS-338

Windows `evidence/nav/r3-rom1/q2-*.txt` to `r7-rom1/q2-*.txt`, `r5-rom1/q6-*.txt`.

- First step. `R1691` makes the DirectDraw object, the level and the primary surface. On any failure the caller shows the text at `L24611`, "Error initializing video", and calls `R0754` (`L24612..L24613`).
- Mode call inside it. When `R1692` fails there, "Unable to set video mode" (`L24614`) is shown first, then the box above. Two boxes, one after another.
- Second step. Without `-window`, `R1692` runs again at `L23360`. A failure shows only "Unable to set video mode" and then aborts. "Error initializing video" does not appear.
- Window. Both texts go through `R0517` to the application's message-box slot (+0x94). No routine on these paths restores the desktop mode before the box.
- End. `R0754` goes to the C runtime's abort `L16707`: a runtime message box, then exit code 3.
- In play. The present routine `R0351` tests the primary surface `L01451`, and no other, for loss. While it is lost it repeats the exclusive level 0x11, the mode call and the restore call, and reads none of the first two results.
  There is no count, no wait and no message. The routine does nothing while the frame's active word (+0xbc) is 0. It has no test of `-window`.
- The error texts of the second display class, among them "Can only load %i textures", are not reached (`VIDEO-113`).

**Confidence.** High for the routes and the texts, read in whole bodies. Medium for what the player sees: whether a box is visible over an exclusive screen was not run.

**Unknown.** The visible boxes. Run: the EN original on a system that offers no 640x480x16 mode, normal start; capture the boxes, their order and the desktop mode behind them.

### SESS-339

Windows `evidence/nav/r17-rom1/q12-*.txt`, `r18-rom1/q12-*.txt`, `r19-rom1/q12-*.txt`, `r21-rom1/q12-*.txt`, `r22-rom1/q12-*.txt`, `r24-rom1/q12-*.txt`, `r25-rom1/q12-*.txt`; types and resources `evidence/census/exetables.txt`.

- Population: the call sites of `R0535` and the registry opener. Other files report otherwise, for example a missing `.csv` (`DAT-LOAD-032`).
- Opener. `R0535` returns 0 for a missing name and shows nothing. The caller decides. Its call sites are listed in `r18-rom1/q12-afxcallers.txt`.
- Fatal box. The picture loaders `R1511`, `R0753`, `R1176`, `L20570` and `R1152` show "FATAL ERROR: can't load " with the name and call `R0754`, the abort.
- No report at the open. The sound loader `L22792`, the movie opener `R2096` and the mission script loader `R1471` test the result and return. The scenario map loader `R0514` sends `0x446` to slot `+0x48` of `[frame+0xcc]` and returns; the
  load then fails with `0x1004` (`SESSION-122`) and the error panel is shown (`MISSION-068`).
- Exception. Readers that do not test the result fail at the first seek or read: `L23869` and `R0533` throw a file exception, cause 6. These are the fonts (`R1789`, `R1790`), `itemname.bin` (`R0988`), the text
  lines (`R0661`), the start tables (`R0616`), the unit and projectile palettes, the save views and the text panels. The constructor `L24615` throws cause 5; its two callers are the music
  (`L24282`) and `R0918`. A seek past the end throws cause 9. The slots `L24616` and `L24617` throw cause 5 for operations the class does not offer.
- Where a file exception goes. Inside a window message, the library's wrapper `L12198` catches it (handler `L16165`, type `CException*`), `L12199` reports it with an OK box and the game goes on; what the message had not yet
  done stays undone. The messages 1 and 0xf, create and paint, take another library route (`L24618`), not read. In the idle step the catch-all `L23212` puts the desktop back and throws again, which ends the
  program (Medium: the frames above it are the entry's). The frames above the loaders of the start-up were not surveyed.
- Text of that box. `L24619` reads string 0xf1a0 plus the cause. `rom.exe` has no string table: its resource types are 1, 3, 5, 12 and 14. The text is then empty.
- Registry files. `R1452`, the opener of `.reg` files and movie sidecars, writes " Could`t create registry file :" and one of the fixed texts of `L24620` into an exception of the class `CRegException`.
  That type is not a `CException*`, so the wrapper lets it pass. Its ten handlers sit in `R1470`, `L24524`, `R0124`, `R1471`, `R0274` and `R0116`; each cleans up and shows nothing; that of `R1471` prints "SCRIPT: Cannot load script" to the standard output. Everywhere else the entry
  filter `L22304` calls the runtime's terminate, the abort (Medium: no other catch-all was surveyed). So none of the fixed texts of `L24620` is shown by a routine read here.
- `L24621` has no call and no pointer in the image.

**Confidence.** High for the tests, the throws and the handler types. Medium for the visible result: the empty text rests on the missing string table and on library behaviour, and nothing was run.

**Unknown.** The look of the box. Run: a copy of the EN install without the loose or packed `main\text` file of one tavern person; open the tavern, speak to the person, read the box; then the same with `graphics\units\units.reg`
damaged and a normal start.

**Extends.** `MENU-306`, `TOWN-728` and `VIDEO-083`, which leaves open what lies above the callers of a missing sidecar: nothing that handles its type.

### SESS-340

Windows `evidence/nav/r8-rom1/q14-*.txt`, `r10-rom1/q14-*.txt`, `r11-rom1/q14-*.txt`.

- Name. The format at `L24622` takes the directory from GetTempPathA and N, the word at the unit's +4.
- Condition. `R0745` calls the writer `L24623` at `L24624` when its first argument, a name, is not 0. Two callers pass a name: `R0892` and `R0389`. Both need the unit's word +0x18c to hold bit 0x1 or 0x10
  and bit 0x8, "changed". They clear bit 0x8 after the write. The dialogue caller `L03437` passes no name.
- Overwrite. The file is opened with mode 0x1001, create and write, which cuts an existing file to 0 bytes.
- Contents. 54 header bytes, of which only the width and the height are set; the others are what the stack held. Then width times height pixels of 3 bytes, the top row first. Then width times height bytes.
- The last block is the hit map of `HERO-FIGURE-058`: one equipment slot number per pixel.
- Reader. `L20570` loads the file back when the shown unit changes and bit 0x8 is clear. A missing file gives "FATAL ERROR: can't load" and the abort.
- Exit. The teardown at `L24625` finds `allods*.$$$` in the temporary directory and deletes each.

**Confidence.** High for the name, the condition, the layout and the reader. Medium for deletion on every exit: an abort does not reach the teardown.

**Extends.** `HERO-FIGURE-058`.

### SESS-341

Windows `evidence/nav/r8-rom1/q15-*.txt`, `r9-rom1/q15-*.txt`.

- Reach. The reader `L24626` is called only by the class's Serialize slot `L24627`. Objects of the class (vtable `L24628`) are built at `L24629`, in the screenshot `R1200`, and at `L24630`, in the factory
  `L24631`. The screenshot calls the writer `L24632`. The factory has no caller and no pointer.
- Tests. The first read must give 14 bytes, else the text at `L24633`. The next two must be "BM", else "Invalid bitmap file" (`L24634`). The reader then returns 0. A read exception gives the text at `L24635` (`L24636`).
- The later reads, of the information header, the palette and the pixels, are not tested. A file cut after its header would keep what the buffer held.
- The game's `.bmp` pictures go through `R1176` and `R1152` instead, which test no signature.

**Confidence.** High for the tests and the call sites. Medium that the reader is not reached: an indirect call through a computed pointer is not excluded.

**Amended.** By `SESSION-455`: the factory `L24631` has one pointer, the dword at `L26219` in the class record; the clause "no pointer" is corrected. It still has no caller.

### SESS-342

Windows `evidence/nav/r7-rom1/q16-*.txt`.

- Kind. `L24637` looks for the parts anywhere in the name, in the order `.pcx`, `.ppm`, `.bmp`, `.dib`; the first hit decides. The comparison is exact in letter case.
- No part found: it throws "Unknown file type in CPixMap::Load.".
- Only kind 1 is read (`L24638`). The bodies for kinds 2 and 3 return 1 and load nothing.
- Callers. `L24639`, in `L24640`, has no caller. `L24641`, in `L24642`, is called from `L24643` and `L24644`, the texture code of the class of `VIDEO-113`.
- So no file is asked for, and no missing `.ppm` file can be seen by the player.

**Confidence.** High for the reader. Medium for the reach: it rests on `VIDEO-113`.

## Receivers of a chat line (EXP-0772)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-349 | ROM1 chat: "Name: text" goes only to that player and sender, name cut, if the text before the first colon is a player name, case included. Otherwise the whole line goes to all, except "#" commands and ":" team lines (receivers Medium). | High / Medium | ✔ promoted | [EXP-0772](../experiments/EXP-0772-mp-pages/EXP-0772.md) |

### SESS-349

Windows `evidence/nav/r24/{colon,paint,producer}.txt`, `r25/{stricmp,arm,c-chat}.txt`, `r26/chatclose.txt`.

- Comparison. `L24645` takes the text before the first ":" of the first row, trims both ends and compares it whole with the name `+0x10` of every entry of `view+0x9a4`. The compare
  `R0751` keeps case.
- Drawing. With a match the part before the colon has the colour ramp of that player and the index stands in `+0x90`. Without one the line has the ordinary colour and the index is -1.
- Sending. The close arm `L24646` turns -1 into 0 and calls `R2123(text, index)`. With an index other than 0 the text behind the colon is sent, its leading blank kept, and the player's
  number goes to message field `+0xa`. With 0 the whole text is sent, name included, and `+0xa` is 0.
- A match with entry 0 counts as none.
- Server arm `L09396`, in this order:

| Line | Receivers |
|---|---|
| begins with "#" | none; the command parser (`MENU-099`) |
| begins with ":", and `[L00004]` is not 0 | every player toward whom the sender's relation byte has bit 2; the text keeps its colon |
| field `+0xa` above 0 | two sends, to the sender and to that player |
| any other | one send with receiver number 0 |

**Confidence.** High for the comparison, the cut and the four arms. Medium for who sees the line: receiver number 0 as "all" and the clients' own handling were not followed here.
Read past the preregistered window limit (plans r26 to r30, `AMENDMENT.md`): the chat close arm that turns -1 into 0 and calls `R2123` (r26).

**Unknown.** The line on the receivers' screens. Run: three EN originals in one game, players A, B and C; A sends "B: one", "b: two" and ":three"; read the message rows of all three.

**Amends.** `MENU-099` (its ":" arm).

**Extends.** `TEXT-206`.

## Program end, sound start and the unused title (EXP-0769)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-331 | ROM1 "No Name": the program copies the text to `L24647` once at start and nothing found reads it. No save gets this label (Medium for a computed pointer). | High / Medium | ● active | [EXP-0769](../experiments/EXP-0769-rom1-menus-town/) |
| SESS-332 | ROM1's normal end deletes every `allods*.$$$` in the temporary folder, another running copy's too (Medium); a refused delete is passed over. It writes the fame file and tries to save its option values (the effect Unknown, `MENU-318`). | High / Medium | ● active | [EXP-0769](../experiments/EXP-0769-rom1-menus-town/) |
| SESS-333 | ROM1: if the sound device does not open, a box "Error Initializing Sound:" with a reason appears, possibly again on a later start arm (Medium), and the game goes on silent. Later failures (music, file, sample, play) show nothing. | High / Medium / Unknown | ● active | [EXP-0769](../experiments/EXP-0769-rom1-menus-town/) |

### SESS-331

Windows and censuses `evidence/nav/r1-rom1/q5-*.txt`.

- `L24648` copies "No Name" (`L24649`) to `L24647` and stores 1 at `L24650`. Its one caller is the static initialiser `L24651`.
- The text is in the image once. The census of absolute operands and immediates over `L24647`..`L23357` finds these two stores and no other
  use; the dword census finds no pointer to it.
- The Save dialog cannot save an empty title: its button is disabled while the line is empty (`MENU-472`).

**Confidence.** High for the direct references. Medium that no code reaches the buffer through a computed pointer.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-472`.

### SESS-332

Windows `evidence/nav/r2-rom1/q6-*.txt`, `r3-rom1/q6-*.txt`, `r4-rom1/q6-*.txt`.

- Delete. The exit slot `R2342` asks for the temporary folder, forms `%sallods*.$$$` and calls DeleteFileA for each file found. It makes no
  test of owner, date or number and ignores the result, so a file that cannot be deleted stays and the loop goes on.
- The files. The inn page `R0892` and the character page `R0389` name `allods%d.$$$` with the unit's number word. The unit routine
  `R0745` composes the figure there and its tail `L24624` writes it through `L24623`, which creates, writes and closes the file. The
  page then loads it by name. The names do not differ between two copies.
- A page that finds its file missing gives the fatal message of `L20570` and aborts.
- Written at the end: `famehall.dat` and the option values at the destruction of the window (`R0805`; `MISSION-170`, `MENU-318`), and the
  framework's own values by `L24652` when its lists are set.
- Way. The delete runs when the message loop ends (`L24653`) and when the start fails (`L22607`). A fatal error through `R0754` ends in
  `_abort` and does not reach it; an end from outside does not either. Files left by such an end are deleted at the next normal end.

**Confidence.** High for the pattern, the loop and the maker. Medium for two copies: a file is open only while it is written, so the other copy's files should go; no run was made. Whether a second copy can start was not read.

**Unknown.** Whether the registry values arrive: the key is opened for reading only (`MENU-318`). Run: start two EN copies, open the character
page in both, quit one, and list the folder; then change the hero's items in the other and open the page again.

**Extends.** `MISSION-170`, `MENU-318`.

### SESS-333

Windows `evidence/nav/r2-rom1/q7-*.txt`, `r3-rom1/q7-*.txt`, `r4-rom1/q7-*.txt`.

- Start `R2048` calls `R0576`: create the device, set the cooperative level 3, make the primary buffer, then set the format, 22050 Hz
  16-bit stereo first, then 8-bit, then mono, then 11025 Hz. Any failure that is not cured returns its code and leaves no device.
- On a code the start shows a MessageBoxA with `Error Initializing Sound: \n %s` and a line of its own table `L24654`. Code 0x88780078 gives
  "No sound driver is available for use."; an unlisted code gives "Unknown Error.". The result is not read and the start goes on.
- Without a device every request returns at once (`TOWN-731`). A refused music buffer leaves its pointer 0 (`R2108`). A missing file or a refused
  sample buffer leaves the sample empty (`L22792`). The results of volume and play are ignored (`R0386`, `R1919`). None of them shows
  or writes a text.
- `R2048` has three calls: the program start (`L13607`), the frame's arm 0x438 with argument 2, sent by the logo page (`L23064`), and the arm
  0x435 (`L23065`). Each would show the box again.
- `L24655`, `L24656` and `L24657` carry the same kind of text for the picture device. All their callers lie in `L16184`..`L24658`.

**Confidence.** High for the box, its text and the silent paths. Medium for a second box: which starts pass the logo page was not read.

**Unknown.** How the box looks over a full-screen window. Run: EN original on a machine with no sound device, start the game, note the box and
whether a second one comes after the logos.

**Amends.** `TOWN-731` (its "reported once at program start"). **Extends.** `MENU-176`.

## A host alone; a player who enters a running map (EXP-0778)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-363 | ROM1: a host's steps never stop for the pause key or an open window, with or without other players: the key works in the campaign mode only, the window test too, and no gate of the step reads the number of players. | High | ● active (branch candidate) | [EXP-0778](../experiments/EXP-0778-last-reads-1/) |
| SESSION-364 | ROM1: a joining player gives every other machine one white line for 5 s: "New player <name> has joined the game" (rows 204, 205), or "Player <name> returned to the game" (206, 207) for a known name. The arm plays no sound. | High / Medium | ● active (branch candidate) | [EXP-0778](../experiments/EXP-0778-last-reads-1/) |

### SESSION-363

Windows `q8-keys`, `q9-idle`, `q10-*` of `evidence/windows.tsv`.

- **Pause key.** Key code 0x13 has selector 4 of the key handler `R0231`. Its arm (`L11455`) opens the pause panel only when the mode `+0x6bc` is 2 and the screen word is 1. A host that plays has mode 1, so the key does
  nothing and no panel opens.
- **Window.** The idle routine skips the pacer for a panel or the documents only in mode 2 (`L03332..L03334`). In mode 1, with bit 0 of the screen word and the run flag
  `+0x6b8` set, it calls a pacer whether or not a panel is up: `R0260` when `+0x40c` is not 0, else `R0454`.
- **Step.** The world step `R0147` has one gate, the run dword of the server object, which the start of a map sets and its end clears (`MISSION-STOP-016`). The sub-tick `R0193` has none.
- **Players.** None of these tests reads the Player list or a count of connections. So nobody joined and the last one left are the same case as a full game.
- Ctrl with keypad plus lets the steps run without the clock in every mode; Ctrl with keypad minus ends that. Neither stops them.

**Confidence.** High. The key table, the arm, the idle routine, the pacer and the step's entry were read whole up to the call of the world step.

**Unknown.** Nothing the question asks. Whether the leaving of the last player ends the map by another route was not read.

**Extends.** `MENU-390`, `MENU-376`, `MENU-052`, `SESS-DEFEAT-065`, `SESS-IDLE-019`, `MENU-256`.

### SESSION-364

Windows `q11-*` of `evidence/windows.tsv`; rows of `main.txt` of both installs.

- **When.** The server's login arm `R0910` sends it, before the hero enters the map. It searches the name among the Players of the session. No match makes a new Player and gives notice 3; a match keeps the
  old Player and gives notice 4 (`L24831..L24832`).
- **To whom.** Message 0x92 with receiver 0, which goes to every connection (`R0217`).
- **Client.** The arm `L24833` of notice 3 leaves without a line when the number is the machine's own. The arm `L24834` of notice 4 shows the returning player himself "Welcome back, <name> !" (rows 208, 209).
- **Look.** One line of the map's message list, white, 5000 ms. Rows 204 to 207 are the same rows in the RU file.
- **Sound.** Neither arm calls the sound routine.
- **The entry itself.** `R0131` then sends the world, the sacks, the purse, the levels and the relation row to the entering player only. The others get the new Player's record 0x96 at the login, which posts no line
  (`MISSION-MSGPOST-058`), and see the hero by the ordinary unit messages.

**Confidence.** High for the senders, the rows, the colour and the time. Medium for "no sound" over the whole join: the arms of the later unit messages were not read for one.

**Unknown.** The line while a page covers the map: it is in the list and runs out behind it.

**Extends.** `MISSION-MSGPOST-058`, `PAL-JOIN-023`, `MENU-517`, `HERO-214`, `ANIM-439`.

## Ids of the party at a mission's entry; the damage number on a second machine (EXP-0779)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-369 | ROM1: a party member keeps the id of his making; no mission entry gives a new one. With ids below 272 Brian speaks before Danath, and Fergard before Rood Glaen, as the lower bucket (numbers: Medium). | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-0779](../experiments/EXP-0779-last-reads-3/), [EXP-0814](../experiments/EXP-0814-rom1-runs-7/EXP-0814.md) |
| SESSION-370 | ROM1: the damage number comes with message 0x73. The receiving machine makes it when it drains the packets of that server step; nothing waits for a tick of its own. It lives 1,000 ms of real time, through any pause. | High / Medium | ✔ promoted (branch candidate) | [EXP-0779](../experiments/EXP-0779-last-reads-3/) |

### SESSION-369

Windows `q12-*`, `q3-*` of `evidence/windows.tsv`; `evidence/ids/companions.tsv`, `evidence/ids/saves.tsv`.

- **When an id is given.** The hero gets the lowest clear id when he is made, 1 in a new game. A companion gets his from the AddHero in town (`L17009`), or, as a unit of a map, from the spawner. The join walk of the next mission puts them on
  the map without a new id, and the mission's end keeps them (`TAVERN-153`).
- **Order in the client's map.** The entry sends the hero, then the world list (`L03114`): map units, then the party in the order in which it joined (`MOVE-472`). Within one bucket, (id / 16) mod 17, the one inserted last is met first; between buckets
  the lower (`DLG-ORDER-085`).
- **The three cases of `DLG-ROLE-084`.** All four men are units of maps, so their ids lie behind the Buildings and units placed before them. Least ids, with a party of 1 and 2 and no other mark, without and with one inn visit before:

  | Man | Map, place in it | Id | Bucket |
  |---|---|---|---|
  | Brian | 40, unit 1 of 47 behind 11 Buildings | 14, 29 | 0, 1 |
  | Danath or Naira | 70, unit 106 of 109 behind 26 Buildings | 134, 149 | 8, 9 |
  | the companion of 100 | 100, unit 113 of 113 behind 43 Buildings | 158, 173 | 9, 10 |
  | Rood Glaen | 140, unit 125 of 171 behind 74 Buildings | 201, 216 | 12, 13 |

  | Pages | Two men | Speaks |
  |---|---|---|
  | `npc23`, female hero, from mission 70 | Brian, Danath | Brian |
  | `npc24`, male mage, from mission 100 | Brian, Danath | Brian |
  | `npc24`, male fighter, from mission 150 | Fergard, Rood Glaen | Fergard |

- **What can turn it.** Marks left by earlier missions and inn visits raise the ids. Three original files of mission 40 give Buildings 68 to 78, so Brian there has 79, bucket 4. From id 272 on the buckets begin again at 0, and then the later man can
  speak.

**Confidence.** High for the giving of ids, the sending order and the walk. Medium for the ids in the table and so for the speakers: they hold while the ids stay below 272, which no file of mission 70 or later shows.

**Unknown.** The ids in a long unbroken play.

**Amends.** `DLG-ORDER-085`. **Extends.** `MOVE-472`, `MOVE-ID-016`, `DLG-ROLE-084`, `HERO-JOIN-120`.

**Amended.** EXP-0814, seen in play in one campaign of the woman fighter: in mission 70 Brian had id 14 and Danath 196, buckets 0 and 12, and the page of `npc23` showed Brian. Before
Brian had joined, Danath had id 149 and the same page showed Danath. The campaign was advanced by written mission words and typed victory codes.

### SESSION-370

Windows `q13-*` of `evidence/windows.tsv`.

- **Message.** Five direct calls of `R0561` post it: strikes, effects and direct damage. The body calls `R0562` with no named receiver, which walks the Players and sends the record to each participant and to the owner. The record holds the unit's id and its health
  word `+0x94`; the number shown is the old health of the client less the new one.
- **Reception.** A machine without the world runs `R0640`: while packets wait it calls the drain `R0509` with 0x64, then sends 0x401. The drain handles messages one by one and stops after the one with the tag 0x64, which ends a server step. So
  the blow of step S is shown when the packets of S are drained. When several steps are waiting they run one behind the other in one pass, without a wait between them.
- **Making.** The arm (`L02661`) needs the unit in the view, the display switch `view+0xaa4`, and a new health below the old one. It makes the record with the present time and adds it, or adds the damage to a record of the same unit that is still in the same
  place of its life (`ANIM-NUM-020`).
- **Life.** The draw compares the real clock with the birth time and ends the record past 1,000 ms (`L02675`). The drift goes on by the 0x401 pass. While a machine gets no packets, or a campaign is paused, the number stands still, but its time runs out as usual.
- **Pause.** The pause key works in the campaign only, and a host's steps do not stop (`SESSION-363`), so in a network game there is no pause that could hold it.

**Confidence.** High for the message, the drain and the clock. Medium for the order on the line: the transport below the queue was not read. Medium for the unit's first value of health, when a blow comes before the unit was drawn.

**Unknown.** Nothing the question asks.

**Amends.** `ANIM-NUM-020`. **Extends.** `ANIM-124`, `ANIM-BLOW-019`, `ANIM-075`, `SESSION-363`.

## Logins, turn line and search for games (EXP-0781)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-379 | ROM1: only a server started with -internetserver has a list of logins, `passbase.txt`: four lines a record, exact match. Any other server refuses a login record, and so does a missing file. "Incorrect login name or password." ends the game. | High / Medium | ● active (branch candidate, amended) | [EXP-0781](../experiments/EXP-0781-unread-client/), [EXP-0806](../experiments/EXP-0806-families-b/) |
| SESSION-380 | ROM1 never shows "Turn %d. %d players online": the line belongs to the turn loop of a separate world thread, and the routine that would start that thread has no caller and no stored address. A computed call is Medium. | High / Medium | ● active (branch candidate) | [EXP-0781](../experiments/EXP-0781-unread-client/) |
| SESSION-381 | ROM1 search for games: the page still answers, one waiting message per pass of about 10 ms. Cancel ends the search and leaves at once. A program close ends it too, but its quit message is lost, so the process may stay (Medium). | High / Medium | ● active (branch candidate) | [EXP-0781](../experiments/EXP-0781-unread-client/) |

### SESSION-379

Windows `q5-*` of `evidence/windows.tsv`; boxes from `patch.txt` rows 0 to 3 of both installs.

- **Start.** The main menu finds `-internetserver` on the command line and posts 0x440; `R1665` starts the server on connection kind 4 and only there names the file (`L24968`). `-startserver` posts
  0x422, the Server button's message, and names none.
- **Record** (`L24969`). Four lines: login, password, and two lines that are read and dropped. Login and password are joined with a byte 1. Reading goes on to the end of the file, so a trailing empty line is
  a record with an empty login and an empty password.
- **Check** (`L24970`). The client's record 0x0c holds login, byte 1 and password. It must equal a stored record byte for byte, so capitals matter.
  The arm of record 0x0c runs this on every server. With no file named the check returns 0, so every login record is refused.
- **Accepted.** The login is kept on the connection. The arm of record 0x02, a player's entry with a character, is skipped on a connection without one
  (`L24971`, outside the committed windows). Why a connection of another server kind passes that test is not in the evidence.
- **Refused.** The server sends message 0x0b and closes the connection. The client's wait ends with zero (`SESSION-122`), a box shows row 1 of `patch.txt`, and the program is told to close. No answer in 15 seconds
  gives row 0 "Server is not responding.", no connection row 3.
- **Who sends it.** Record 0x0c has one sender, `L24972`, with one caller, `R1664`. That is the client started with `-aslfile`: a file of three lines, login, password and address (`MENU-283`).
- **Read again.** At each login the server asks for the file's time and reads the file again when it is later than the known one. An older file put in its place is not read.
- **No file.** At the start the name is dropped and the list stays empty: every login is refused. If the file is gone at a later login, the name is dropped too, and the file is not looked for again even when it
  comes back; the server must be started again.
- Neither install folder holds a file whose name begins with `pass`.

**Confidence.** High for the reader, the check, the switch and the boxes. Medium that no computed call sends record 0x0c, and for the search of the installs, which went two folders deep and not into the archives.

**Unknown.** What the two dropped lines were for.

**Extends.** `MENU-283`, `SESS-101`, `MENU-172`, `SESSION-122`, `SESS-CMD-016`.

**Amended.** By `SESSION-407`: a line that is not own TCP/IP gets the value -1 in the login field when it opens, so it passes the test of record 0x02 without a login.

**Amended.** `SESSION-432` answers why a connection of another server kind passes the test of the arm of record 0x02: its mark is -1 from the opening on, and only 0 blocks.

**Amended.** ROM1 RU and EN, High for the listed instructions. At L27400 the check saves +18. On search success it refreshes +18 and compares at L27401. Strictly greater reaches L24969, equality and smaller values skip that call.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27402` | Assign path +14. On search success request time into +18 and call L24969. On failure clear +14 through 572947. | call L27403 |
| `L27404` | Copy one pointed dword into the receiver, return receiver. | call L27400 |
| `L27405` | Return 1 if the receiver dword exceeds the argument as signed, else 0. | call L27401 |

### SESSION-380

Windows `q9-*` of `evidence/windows.tsv`.

- **Chain.** `L24973` makes the text and posts it as message 0x471, the grey line of `ITEM-250`. Its one caller is `L24974` in the loop `R0075`. That loop has one caller, the thread body `R0261`, and the
  body is named once, by the launcher `R0456`. No call, branch or dword at any byte offset names the launcher (`AI-1179`, read again).
- **Switch.** The loop would print only with the word `+0x158` of the world object not 0. The mission start `R0099` sets it to 1 in phase 3, the server without a player (`L24975`), and the constructor to 0. So the setting is live and its
  reader is not.
- **What the server screen shows instead.** The turns of the server run by the idle route (`AI-1365`); none of its lines is this one.

**Confidence.** High for the callers and the censuses. Medium that no computed call starts the thread.

**Unknown.** Nothing the question asks.

**Extends.** `AI-1179`, `AI-1365`, `ITEM-250`, `MENU-559`, `SESS-247`.

### SESSION-381

Windows `q10-*` of `evidence/windows.tsv`. Page "Create or Join Game", table `L24551`.

- **Loop** (`L24557`). The search runs inside the message handler of the page. Each pass asks the network library for the games, waits up to 10 ms on the event of the search and calls the pump `L24976`. It ends with the time of
  `MENU-556`, the event, an error or a zero from the pump. For kind 4 it does nothing.
- **Pump.** It takes one message and dispatches it, so presses, keys and paints work during the search. It also runs the pointer poll, so the music goes on.
- **Cancel** (0x446) is dispatched like any other: the page closes the connection and posts its next page. The pump then returns 0; the search makes a last call that stops the library's own and ends.
- **Escape** (0x47b) sets the event (`L24552`): the search ends and the page stays.
- **"Games"** (0x450) during a search starts a second one inside the first; the list is emptied and the first goes on after it for the rest of its time.
- **Closing the program.** The pump removes the quit message 0x12, returns 0 and does not post it again. The search ends, but the main loop never sees the message.
- **Address page** (`L24977`). Ok prepares the connection with the typed text. On success it posts 0x452. On failure the page stays as it is: the program makes a warning text and throws it away
  (`L24978`, outside the committed windows), so the player reads nothing.

**Confidence.** High for the loop, the pump and the arms. Medium for the end of the program: what the page and the search do after the main window is gone was not followed.

**Unknown.** The end of the program. Run: EN original, Multiplayer, a modem or serial connection (a search of 60 s), Alt+F4 during "Connecting..."; look for the process after a minute.

**Extends.** `MENU-556`, `MENU-557`, `MISSION-069`.

## Network connection, ports, losses and packets (EXP-0780)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-373 | ROM1: network coding has three modes and starts in the plain one. No caller of the setter was found (Medium), so packets go uncoded and Packer1.dat and Packer2.dat are neither needed nor written. | High / Medium | ● active (branch candidate) | [EXP-0780](../experiments/EXP-0780-unread-world/EXP-0780.md) |
| SESSION-374 | ROM1 connection list: own TCP/IP comes first, then the DirectPlay kinds. Serial has fixed rows COM1 to COM4, modem the DirectPlay modems, own TCP/IP the adapters printed by ipconfig, else one row "Default adapter" 0.0.0.0. | High | ● active (branch candidate) | [EXP-0780](../experiments/EXP-0780-unread-world/EXP-0780.md) |
| SESSION-375 | ROM1 own TCP/IP listens on port 16415, with a second port 16671: 8000 and 8001 are stored without byte swap. No page changes a port. A joining player may type a host name. His player name goes in the join record. | High | ● active (branch candidate) | [EXP-0780](../experiments/EXP-0780-unread-world/EXP-0780.md) |
| SESSION-376 | ROM1: the 39 network warnings are dropped unseen. The failure texts found are page boxes at a failed setup, search, connect, join or start: main.txt rows 152, 154, 193 to 202, box 124 (MENU-556), and patch.txt rows (Medium: the table). | High / Medium | ● active (branch candidate) | [EXP-0780](../experiments/EXP-0780-unread-world/EXP-0780.md) |
| SESSION-377 | ROM1 own TCP/IP: the host saves and removes a lost client (Medium: the login flag). A client whose host process ends leaves for a menu page with no text after about 1 second (Medium: read, not seen). | High / Medium | ● active (branch candidate, amended) | [EXP-0780](../experiments/EXP-0780-unread-world/EXP-0780.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| SESSION-378 | ROM1: a network record is never refused for its size. The sender cuts it over packets of up to 2024 data bytes. The receiver starts to read only when the end of a whole step, record 0x64, is in the packets that wait. | High | ● active (branch candidate) | [EXP-0780](../experiments/EXP-0780-unread-world/EXP-0780.md) |

### SESSION-373

Windows `q1-*` of `evidence/windows.tsv`.

- **Modes.** The driver object holds the mode at `+0x18ac`: 0 plain, 1 count the bytes sent, 2 code them. Both constructors (`L24979`, `L24980`) store 0.
- **Setter.** `L24981` is the only store of another value that the displacement census finds. It has no rel32 call or jump site and no aligned dword holds its address.
- **Files.** Mode 1 would write the two files, 1024 bytes each (`L24982`); mode 2 would read them. The writer has no caller either. Neither install holds a file with such a name.
- **Effect.** Each new connection copies the plain setting, so the sender `L02449` puts 0 into the packet's marker byte. The receiver `L03093` decodes a packet only when that byte is not 0.
- **A short file** would raise a stream error, and the program would show a box "ERROR" with the text "InitCompressors()." and "Unable to read statsitics files".

**Confidence.** High for the modes, the constructors and what each mode does. Medium that the setter never runs: the search covers direct calls and stored addresses, not a computed call.

**Unknown.** Nothing the question asks.

**Extends.** `SESS-248`. **See.** `ANIM-608` and `ANIM-700` for the coder itself.

### SESSION-374

Windows `q3-*` of `evidence/windows.tsv`.

- **Kinds.** `L23113` puts the own row "TCP/IP", kind 4, first. DirectPlay's kinds follow in DirectPlay's order: serial 0, modem 1, IPX 2, TCP/IP 3. Without the DirectPlay object the list is the first row alone.
  This is the list the driver builds; which rows the Select Connection page leaves out is in `MENU-558`.
- **Rows of a kind** (`L24983`). Kind 0: COM1 to COM4, always all four, no test that a port exists. Kind 1: the modem names DirectPlay's lobby gives. Kind 4: adapters. Other kinds have no rows.
- **Adapters** (`L24984`). The program runs `WinIpCfg.exe` of the Windows folder on Windows 95 and 98 and `IPConfig.exe` of the system folder on other systems, with `/ALL /BATCH` and the file name `IPINFO.$$$$$$`. It waits for the
  end and reads the file line by line. A line with "Description" opens a row; the first line with "IP Address" after it fills the address. Then it deletes the file.
- **No file or no row** gives the one row "Default adapter" with address 0.0.0.0.
- **Choice** (`L24985`). It closes an open connection, then starts Winsock 1.1 for kind 4 or makes the DirectPlay object for the others.
- **Pages** (`L24986`). Kinds 0 and 1 open their own pages, kind 3 the address page; kind 2 prepares at once.

**Confidence.** High. The list, the four sources and the page's choice were read whole.

**Unknown.** The rows on a current Windows, whose `ipconfig` may not write the file. Run: EN original on Windows 11, "Multiplayer", row "TCP/IP", Ok; read the list of adapters.

**Extends.** `SESS-248`, `MENU-558`, `MENU-556`.

### SESSION-375

Windows `q4-*` of `evidence/windows.tsv`.

- **Port.** `L24987` stores the word 0x1f40 into the socket address as it is. The network reads the two bytes in the other order, so the port on the wire is 0x401f = 16415. Host and client use the same routine and meet.
- **Second port.** The host also opens 0x1f41, on the wire 0x411f = 16671. It answers each connection there with 8 bytes, the count of clients and the constant 0x56ce2ab5, and closes it (`L13596`).
- **Address.** A dotted address is taken as such. A name is looked up only for the host that a joining player types; the own adapter's address must be dotted. A name that is not found makes the connect fail.
- **Name.** The own TCP/IP code sends no player name. DirectPlay gets the given name, or the computer's name when it is empty (`L24988`). In both kinds the join record, kind 2 of 45 bytes, carries the application's player name from
  byte `+0x16` (`R0644`).

**Confidence.** High. Both ports are constants, and the one address routine serves both sides.

**Unknown.** Nothing the question asks.

**Extends.** `SESS-248`, `MENU-558`.

### SESSION-376

Windows `q5-*` of `evidence/windows.tsv`; rows of `main.txt` and `patch.txt` of both installs.

- **Dropped.** `L24978` puts "WARNING!" before a text and returns. It shows nothing, writes nothing and has 39 direct calls, all in the network code. Four more reporters have no direct call, and `L24989` returns "Unrecognized
  error value." for every number.
- **Setup of a kind fails** (`L24986`): row 152, "DirectPlay3 not detected. Please install DirectX 5.0."
- **Search finds nothing** (kinds 0 and 1): box 124, "Game not started." (`MENU-556`). The box "ERROR" of `SESSION-373` sits behind the setter that no caller was found for. The list is of the routes read.
- **Connect fails** (`R0912`): row 154, "Unknown Error."
- **Join refused or not answered.** The code word at `L06740` picks the text by its low byte. Up to 10 it is row 192 + code of `main.txt`: 193 empty name, 194 forbidden name, 195 name in use, 196 no map file, 197 no map message in
  15 s, 198 too few CDs, 199 no player list, 200 no confirmation of the login, 201 server does not respond, 202 no CD. Above 10 it is that row of `patch.txt`: 11 the character file is missing, 12 the previous character is still in the
  game. No answer in 15000 ms gives 201.
- **Direct start** (`R1664`): row 3 of `patch.txt` without a connection, row 0 without an answer in 15 s, row 1 on a refusal; then the program ends.
- **Row 153**, "Connection lost or server down. Close?", is in both files. No use of it by a constant index was found.

**Confidence.** High for the dropped texts, the routes and the `main.txt` rows: the codes set by the wait loop (7 and 9) name the rows that fit. Medium that the second table is `patch.txt` (`TEXT-085`, `MENU-280`).

**Unknown.** Whether another route shows row 153.

**Extends.** `MENU-556`, `MENU-STRTAB-008`, `SESSION-122`, `TEXT-085`, `MENU-280`.

### SESSION-377

Windows `q6-*` of `evidence/windows.tsv`.

- **Noticing.** The receive thread `L13592` ends when the socket is closed or fails, and marks the socket. The next pump `L02449` then takes the connection down and lowers the count of clients. A failed send does the same. No timer runs,
  so a machine that vanishes without closing is noticed when Windows gives the socket up.
- **Drain.** The next idle pass (`L24990`, `L24961`) finds the Player by the connection's number and clears his bytes `+0x3e` and `+0x3f`. With `server+0x150` 0 and `server+0x0c` not 0 it exports the character. It stamps
  `Player+0x50` with the server's clock, plus 300 in kind 4. Row 12 of `patch.txt` tells such a player to wait 5 minutes, which fits the 300 (Medium).
- **Removal.** The leaving-player pass `R1132` removes a Player whose byte `+0x3d` is set (`SESS-248`).
- **Lost data.** Packets that wait for him are freed.
- **Others.** Each client has its own connection record; nothing in the loss path touches another one. In modem mode the host opens its session anew after a loss (`L24991`).

**Confidence.** High for the noticing, the drain and the other clients. Medium for the removal in every case: who sets `+0x3d` for the player was read by older claims only.

**Unknown.** How long a client stays when the host's machine vanishes without closing the socket: that is the TCP time-out of the client's Windows. Run: two EN originals on one LAN; pull the host's cable and time the client.

**Extends.** `SESS-248`, `HERO-214`, `UNIT-765`.

**Amended.** EXP-0810. The client's side. Each pass of `R0640` asks `L06708` whether the connection record is alive. With no packet for more than 1000 ms (`[L27941]`) it sends the clock record 0x64 (`R0611`). On a closed socket the send fails (`L25467`, `R2263`) and `L23222` clears the record. The next pass sends 0x446 to the root and posts 0x45c: the map is torn down (`R1301`, `R1302`), the driver is shut (`R1303`) and a page opens by the kind `[L06743]`: 0x454 for 0, 0x455 for 1, else 0x452. With a non-empty `frame+0x3b4` the program closes instead. No message is shown. The client writes his `.chr` (`L17926`, `R2314`) only when the host's snapshot arrives, so progress after the last one is lost. High for the routines, Medium in play.

### SESSION-378

Windows `q7-*` of `evidence/windows.tsv`.

- **Packet.** 8 bytes of head (length, sequence, marker, the bit count of a coded packet, 0 when plain, and the count of step ends) and at most 0x7e8 = 2024 bytes of data.
- **Sending** (`L02447`). A record fills the rest of the current packet, the packet goes out, and the remainder starts the next one. So one record can lie in two or more packets, and one packet can hold many records.
- **Step end.** Record 0x64 raises the packet's count of step ends (`R0217`).
- **Receiving** (`L02424`). A record is read only while the packets that wait hold a step end. Reading record 0x64 lowers the count. So the records of a step are handled together, and a cut record is whole before it is read.
- **Reading over a cut** (`L02429`). The reader goes from packet to packet and frees the empty ones. If the data ended inside a record it would return 0, and no record reader tests that.
- **Bad length.** A packet with length 0 or above 2024 is skipped by the socket reader (`L13592`).

**Confidence.** High. Sender, reader and the two uses of the count were read whole.

**Unknown.** Nothing the question asks.

**Extends.** `SESS-248`, `ANIM-121`.

## Unread routines of the world, second part (EXP-0782)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-385 | ROM1: each of the 21 record classes has one static object, used by server and client, for sending and reading; some server arms send a record of their own. A sent record's bytes are copied at once; an unset receiver keeps the old one. | High / Medium | ● active (branch candidate, amended) | [EXP-0782](../experiments/EXP-0782-unread-world-b/) |
| SESSION-386 | ROM1: commands 14 and 100 answer a login that passbase.txt holds: the server number, then server +4. The number is the one after -serverid, 28 if none or 0, on an -internetserver server. Other servers refuse (`SESSION-379`). | High / Medium | ● active (amended, branch candidate) | [EXP-0782](../experiments/EXP-0782-unread-world-b/) |
| SESSION-387 | ROM1: a join without the CD mark needs 1, 2, 3 or 4 marked players for 0 to 2, 3 to 5, 6 to 9 or 10 and more human players; else "too few CDs". The panel and the text file print the human count; a computer player is never counted. | High / Medium | ● active (branch candidate) | [EXP-0782](../experiments/EXP-0782-unread-world-b/) |
| SESSION-388 | ROM1: when a line of the own TCP/IP mode ends, the units stay 300 full ticks more (Medium: the flag +0x3d is set), about 5 min. A return under the same name with the same character stops the time. In other modes they go at the next pass. | High / Medium | ● active (branch candidate) | [EXP-0782](../experiments/EXP-0782-unread-world-b/) |

### SESSION-385

Tables `evidence/census/records.tsv`, `shared.tsv`; windows `q2-*`.

- **Objects.** At program start 24 objects are made: the server driver `L00522`, the client driver `L00625`, one connection and 21 record objects, one of each record class. The reader `L02428` gives 20 of
  them to the commands 2 to 0xc0. The object `L24872` has no user.
- **Sending.** A sender writes the command at `+9`, its fields and the receiver at `+7` into the shared object. `R0217` calls the record's slot `+8`, which copies the bytes into the buffer of the connection
  (`L02446`, `L02447`). Receiver 0 means every connection.
- **Own records.** `L21133` (command 6, constructor `L21129`), `L24992` and `L24993` (vtable `L02439`, on the stack) and `L24994` (vtable `L02445`, command 0xab, allocated) build records of their own. The first two are sent.
  `L24995`, after `L24993`, sends the received record, not the one built there. No send of `L24994`'s is in its window. They were not read further, and the list is not shown to be complete.
- **Reading.** The next message is read into the same object. The reader stores the command, the sender's number at `+5` and the record's own bytes. It does not touch `+7`.
- **What is left.** The senders of the static objects that were read write all their fields. One path leaves the receiver: the clock record 0x64 of `R1675` for no given player, when no connection has the number 0. It then goes to the
  receiver of the last record of this class.
- **While a command is carried out.** The server's dispatcher goes on reading its message after calls that can send. The sweep finds two such reads, both in command 0x0c on the arm that did not refuse; that arm
  uses another object first. No command read from an overwritten object was found.

**Confidence.** High for the objects, the copy and the reader. Medium for "no overwritten command": the sweep covers the server's dispatcher itself, not its callees or the client.

**Unknown.** Whether the server's loop and the client's loop of one program can run at the same moment. Each would then write into the other's records.

**Extends.** `SESS-CMD-016`.

**Amended.** By `SESSION-446`: "the senders write all their fields" holds for the senders of the world's messages. Eight orders of the client leave fields of the shared order record as an earlier order set them.

**Amended.** By `SESSION-446`: "the senders write all their fields" does not hold for eight orders of the client, nor, for a cast without a target unit, for the sender of a cast at a unit `R0617` (whether that is reached was not read). The senders of a shot, an area and a building set every field they send.

**Amended.** `SESSION-495`: the two loops of one program run one after the other on the main thread, so its Unknown is answered: neither writes into a record the other is using (Medium for indirect calls of other threads and for server passes nested in client calls).

### SESSION-386

Windows `q3-*`; census `q3-pair-callers`.

- **Login.** The network start `R1664` of the client sends command 0x0c with a name, the character 1 and a password (`L24972`). It is the only sender found; the join from the menu does not ask.
- **Check.** The server's arm `L09385` compares the whole text with its list (`L24970`), capitals included. The list comes from `passbase.txt`, four lines for each record: name, password and two lines that
  are read and dropped (`L24969`). A changed file is read again.
- **Who has the list.** Only the server start `R1665` names the file. It is the arm of message 0x440, which the start-up posts for the option "-internetserver". A server started from the menu has no list. Without
  the list, or without the file, each login is refused.
- **Refused.** Code 0, "Incorrect password".
- **Accepted.** `L24996`, called only here, sends command 14 with `[L24997]` and command 100 with server `+4`. The name is kept on the connection; the join, command 2, needs it.
- **The number.** `[L24997]` is stored only at the option "-internetserver" in `R0816`: 28, or the number after "-serverid", or 28 again when that number is 0. So an accepted client never gets 0.
- **Client.** Command 14 goes to main frame `+0x3b8` (`HERO-242`). The client waits for it at most 15 s. After a refusal, after the time and without a connection it shows a message box, another text for each, and closes. The number
  goes into a new character's file at `+0x6c`, and the list of characters shows only files with the same number (`HERO-240`, `MENU-168`). So a character is offered only on servers with the number it was made on.

**Confidence.** High for the login, the list, the values and the default. Medium for "only sender" and "only place": direct calls and direct addresses were searched. Medium that a menu server refuses: the client's login does not
come from its own menu, and the case was not run.

**Unknown.** What server `+4` counts was not read here. What the client does with command 100 was not read here.

**Amends.** `HERO-242`: its Unknown, the value of message 14 and its sender. **Extends.** `SESS-CMD-016` (command 0x0c), `HERO-240`, `MENU-168`, `SESSION-379`.

**Amended.** `SESSION-480` answers the Unknown: server `+0x04` is the count of sub-ticks, and the client keeps the number of command 100 as its clock.

### SESSION-387

Windows `q8-*`; census `q8-count-callers`.

- **Counters.** `L24998` counts Players with `+0x28` = 0, which are the human ones. `L24999` counts Players whose byte `+0x45` is not 0. That byte is the mark the joining client sent, its own CD flag (`TAVERN-089`).
- **Join, mark not 0.** The mark must equal the server's own. Another value gets refusal 8, "Demo & Release are incompatible". No count is made.
- **Join, mark 0, new name.** Present are the marked Players, plus one when server `+8` is 0. Needed, by the number of human players already in the game:

  | Human players | 0 to 2 | 3 to 5 | 6 to 9 | 10 and more |
  |---|---|---|---|---|
  | Needed | 1 | 2 | 3 | 4 |

  Too few gives refusal 6, "too few CDs". A returning name is not counted.
- **In play.** Every start-up path of this program sets the flag to 1, except a failed check (`TAVERN-089`), so a client of this program is rarely counted.
- **Screen.** The panel `R1277` prints in its last line the number of human Players. Its rows come from the connections; a connection without a Player has no row (`L25000`, `L00171`).
- **Text file.** A server started with "-internetserver" has one, named on the command line with the ending .srv, else `default.srv`. `L09058` writes into it the map's text and the number of human Players. It counts the Players of the session, so a player whose line is lost still counts until his Player is removed (`SESSION-388`).

**Confidence.** High for the counters, the table and the callers. Medium that server `+8` is always 0: one store was found, in the constructor.

**Unknown.** Nothing the question asks.

**Extends.** `HERO-CHARGEN-084` (refusals 6 and 8), `PAL-JOIN-023`, `TAVERN-089`.

### SESSION-388

Windows `q14-*`; censuses `q14-callers`, `q14-stamps`, `q14-queue-callers`.

- **Start.** A closed connection goes into the queue of the server's driver (`L25001`). The four callers of the queue are the driver's own close, the close of a socket in mode 4 (`L23222`), and two of the DirectPlay modes.
  The drain `L24990` calls `L24961` once for each connection that is still in the driver's list. It finds the connection's Player. `L09306` clears the bytes `+0x3f` and `+0x3e`, can write the character file
  (`SESS-248`), and stores the full tick in Player `+0x50`. In connection mode 4, own TCP/IP, `L24961` then stores the full tick plus 300 there (`L25002..L25003`).
- **End.** `R1132` removes a Player with byte `+0x3d` set when `+0x50` is above 0 and below the full tick. Its units leave the map and the Player goes (`SESS-102`, `SESS-248`). So they stay 300 full ticks in mode 4
  and one or two in the DirectPlay modes.
- **Length.** The number counts full ticks, so it follows the game speed. 180 full ticks are about 178.6 s at the default speed (`SHOP-LIFE-014`), so 300 are about 298 s.
- **Return.** A join under the Player's name takes him back when its two character dwords equal Player `+0x10` and `+0x14`, or server `+0x0c` is 0; it stores 0 in `+0x50` (`L16800`), and the Player and the units stay.
  Otherwise it is refused with code 3, "This name already used. Try different." (`L25004`). A join of the same login under another name is refused with code 0xc, "Only one character allowed." (`L25005`),
  whose text for the player is row 12 of `patch.txt` (Medium for the row).
- **The saving place.** It closes the line, drains the queue and only then stores the full tick without the 300 (`L25006..L18017`). So that player goes at the next pass, as `SESS-248` says.
- **A dismissed player.** `L25007` calls `L09306` and does not close the line itself, so he goes at the next pass. A line that ends before that pass gives him the 300.
- **Meanwhile.** No read routine stops the units' orders. They stay in the world's list and are fought as before (Medium).

**Confidence.** High for the route, the stores, the test, the 300 and the return. Medium for the state of the units while they wait and for the seconds. Medium that `+0x3d` is set for every such player; no writer was read here.

**Unknown.** How long the socket code waits before it closes a silent line.

**Amends.** `SAV-1359`: in connection mode 4 `+0x50` holds the time from which the Player is removed, not the time the line ended. **Extends.** `SESS-102`, `SESS-248`, `SESSION-377` (the same stamp of 300 and row 12 of `patch.txt`; the two agree).

## A client's request to save (EXP-0783)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-391 | ROM1: a client of a server that saves writes no file. It sends message 0x07 with the file name, and the server writes a save of that name on its own disk. No way there was found for a client: Save Game is greyed, F2 needs mode 2 (Medium). | High / Medium | ● active (branch candidate) | [EXP-0783](../experiments/EXP-0783-unread-client-b/) |
| SESSION-392 | ROM1: 44 list classes of the player's side carry a stream routine for files. No instruction calls one by address and no caller of a list's stream slot was found to hold such a list, so no save, load or character file uses them (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-0783](../experiments/EXP-0783-unread-client-b/), [EXP-0793](../experiments/EXP-0793-unread-k/), [EXP-0805](../experiments/EXP-0805-families-a/) |

### SESSION-391

Windows `q9-*` of `evidence/windows.tsv` (plans r27, r28); `q9-entry` (plan r45).

- The branch. The save routine `R0084` tests the mode `+0x6bc` first (`L16219`). Only 2, the campaign, goes on to write. Every other mode sends the text at `+0x234`, the file name chosen in the Save window, with `L25008` and returns
  (`L19407..L25009`). No client value, title or view is stored.
- The message: kind 7 at `+9`, the number of the client's player at `+5`, 0 at `+7`, the name from `+0xf` up to its zero byte.
- The entry of the dispatcher `R0061` sends a message whose byte `+4` is 0 to the kind table (`L06673`) with no sender test (`L09584..L09585`). The sender `L25008` does not write that byte; the transport was not read for a write of it.
- The server. The table of its dispatcher (`L00564`, `L03265`) leads kind 7 to `L09382`. It hands the name to the save writer `R0804` unchanged. It tests neither the sender nor the name, and it sends no answer.
- That writer creates the file, or replaces one of the same name. It stores the world as a campaign save has it; when the server's field `+0xc` is not 0 it adds 256 bytes with "Server Multiplayer save file." and it lacks the client's
  part that `R0084` adds after it. The client's window picks a free number from the client's own files (`MENU-472`), so the name may already be in use on the server.
- Ways to the branch. The mission menu greys Save Game in the modes 0 and 1 (`L25010..L25011`), and F2 asks for mode 2 (`SAV-972`). The save by message 0x442 has one sender, behind a test for mode 2 (`L03825`, `FAME-032`). The arm that opens the
  window tests the panel word only (`L25012..L25013`). So the greyed row is what stops a client.
- Kind 5. `L24852` would send it with the player's number only; the server's arm `L09381` sets one byte of that player, `+0x3f`, to 0. The sender has no direct call and no stored address.

**Confidence.** High for the branch, the message and the server's arm, each read to its end. Medium that no client sends it: the modes rest on `MENU-256`, and a row enabled again by other code was not searched.

**Unknown.** A server without a player of its own is in mode 3, where the row is not greyed; whether that program ever shows a mission menu was not read.

**Extends.** `SAV-972`, `MENU-ITEM-011`, `MENU-256`.

### SESSION-392

Windows and censuses `q10-*`, `q11-*` of `evidence/windows.tsv` (plans r29, r30, r42).

- Population. 13 routines at L25014 to L25015 and 31 at L25016 to L25017. Each has one reference in the image: slot `+8` of the table of its own list class, 44 tables from `L25018` to `L07609`. None has a direct call.
- Who owns such a list. The stores of the 44 tables lie in 110 routines and in six places outside a named routine. All but one are code of the player's side: the map view, a drawable, the town pages, the campaign record, the global map,
  the archive opener and the unused display class. The exception, `L25019`, makes a list inside a loaded map (`R0523`, `R0504`, `R0524`, `R0478`). The owners are counted and named from the registry and their tables; they were not read.
- Who makes a stream. The library's archive object has six makers in the game: writer and reader of a save (`L25020`, `L21113`), of a character (`L25021`, `L25022`) and of `Data.bin` (`L25023`, `L25024`). Two more lie in the library's
  document code.
- Who calls slot `+8` with a stream. In the listings of the registry ten routines with a stream do (the list of the ten is not in the evidence): the world's planes `R1360`, units, groups, items, the rows of `Data.bin`. Their receivers are fields of classes of the server's side or the
  global tables at `L03294` to `L03291`. None of the 110 routines makes one of them.
- The campaign record and the view are saved value by value (`SAV-1783`, `SAV-FOG-061`), not through the lists' own routine.
- The body, as in `L25014` and `L25025`: a count, then the elements, either way by one bit of the stream. Bodies were read in `L25014`, `L25025` and `L25026` only. The other 41 are taken from their slot.

**Confidence.** High for the references and for the table stores: censuses over the image. Medium for "not used": the calls of slot `+8` were taken from the listings by the presence of a stream, and a call through a computed table was not excluded.

**Amended.** EXP-0793 sweeps the image and finds 118 routines that call both the stream's count writer and its count reader. All 20 stream routines of this claim at `L25420` to `L25421` are among them:
`L25420`, `L25422`, `L23379`, `L25423`, `L25424`, `L25425`, `L25426`, `L25427`, `L25428`, `L25429`, `L25430`, `L25431`, `L25432`, `L25433`, `L25434`, `L25026`, `L25374`, `L25435`, `L25436`, `L25421`.
Their bodies were not read whole in EXP-0793. Each stands once in `.rdata` and has no direct call. Two element steps, `L25437` and `L25438`, move the count times 4 bytes; three more, `L25439`, `L25440` and `L25441`, touch no memory. The grade does not change.

**Extends.** `SAV-CLASS-033`, `SAV-CONTSER-188`.

**Amended.** By `SESSION-476`: 16 more bodies are read. At least five of the kinds would write addresses of the running program. A census of slot 8 over the whole code finds no call from the client.

**Amended.** EXP-0805 adds the following ROM1 entry points. The element mover called at L27406 in L25025 uses the same length for output and input.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27407 | Stream +0x14 bit 0 clear selects R0271, set selects R0272. Both receive 320n | 1 (L25025) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

High for these static paths. The low bit is inverted by 449630. The two buffered copies reverse the source and destination. This does not establish a live call of the stream slot.

## Unread routines at L02478 to L15278 (EXP-0787)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-410 | ROM1: the server takes each message from the first connection in its list that has a complete step. The list is in the order of joining, the host's own first (Medium), so of orders that wait together the host's is carried out first. | High / Medium | ● active (branch candidate) | [EXP-0787](../experiments/EXP-0787-unread-e/) |
| SESSION-411 | ROM1: nothing copies a network record as an object (Medium); each receiver gets a copy of its bytes. Some copy routines could not keep a record: eight of the 21 classes would lose content or take their length from the new object. | High / Medium | ● active (amended, branch candidate) | [EXP-0787](../experiments/EXP-0787-unread-e/), [EXP-0806](../experiments/EXP-0806-families-b/) |

### SESSION-410

Windows `q4-*` of `evidence/windows.tsv`; census `q4-callers`.

- **Loop.** At the start of each sub-tick `R0191` asks `R0513` for a message and carries it out (`R0061`) until there is none. `R0513` begins at the head of the connection list each time and takes a message from the first connection that has a
  complete step.
- **Complete step.** Each packet counts the ends of steps in it, byte `+0xf`. `L02425` adds them over the waiting packets of a connection; the end record, command 0x64, takes one away (`L25442`). A connection with sum 0 is passed over, so a step that has
  not arrived whole holds up nobody else.
- **Order of connections.** A new connection waits in a second list and goes to the tail of the live one (`L03090`, `L25443`). Nothing sorts the list. Within a connection packets stand in order of arrival (`L25444`, called from `L03093`).
- **Host.** `R0912` makes the connection of the own machine at the start of a game (`L03089`), before others can join.
- **For the player.** Two orders of different players that both wait whole when the loop takes them are carried out in the order of joining, not of arrival. Packets are added while the loop runs, so an order of the
  host that comes after the loop has passed on is carried out after the earlier messages of the next connection. Neither waits for a later sub-tick, and no number of messages ends the loop early.
- `L25445`, a test for one complete step, has no caller.

**Confidence.** High for the loop, the count and the tail. Medium for the host's place: the accepting thread starts later on the routes read; a server without a player of its own was not followed.

**Unknown.** Nothing the question asks.

**Extends.** `SESSION-378`.

### SESSION-411

Windows `q5-*` of `evidence/windows.tsv`; census `q5-callers`; table row `q5-tables`.

- **Place.** Each of the 21 record classes (tables `L06687` to `L25446`) has a copy routine in slot `+4`. The copy constructors are called from these slots only, and the slots stand in the class tables only.
- **Not called.** Of the calls through slot `+4` without the delete argument, none was found on a record. The send copies the bytes into each connection's buffer instead (`SESSION-385`).
- **Base routine.** Six classes, `L06687`, `L25447`, `L25448`, `L25449`, `L25450` and `L25451`, share `L25452`. It makes a 10-byte object with one byte of content, whatever the class holds.
  Slot `+0x10` gives the content length, which the send slot `L02446` uses. For `L06687` it is 1 (`L25453`), so the copy is whole. The other five hold 3 (`L25454`), 10 + 2 * byte `+0x12` (`L24836`), 10 (`L25455`), 45 (`L25456`) and
  159 (`L25457`) bytes and would lose all but the first.
- **Three counted classes.** `L25458`, `L25459` and `L25460` take the length of the copy from the count field of the new object, which nothing has set. Only then do they copy the source's count.
- **The other thirteen** (`L06687` and `L25461` to `L25462`, `L25463` to `L25464`) would copy rightly: twelve a fixed number of bytes, the text record `L02439` its length first and then the text.

**Confidence.** High for the bodies and the places of the addresses. Medium that no call reaches them: slot `+4` is also the destructor's place in most classes, and the calls were sorted by their argument and object.

**Unknown.** Nothing the question asks.

**Extends.** `SESSION-385`.

**Amended.** `SESSION-496`: all 720 calls through slot `+4` were counted; the ten without a delete argument are on other objects. The Medium stays for a call whose target stands in a register.

**Amended.** ROM1 RU and EN, High for the listed instructions. Each selected slot requests the size shown from 572824, returns zero on a null result and otherwise calls the constructor with the old receiver. The copy starts at +9. The base R1291 sets +9 but leaves +a untouched. Sizes and lengths below are hexadecimal.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27408` | Size e, L26382 sets L27409, length 5. | pointer L27410 |
| `L27411` | Size e, L26384 sets L27412, length 5. | pointer L27413 |
| `L27414` | Size 12, L26385 sets L27415, length 9. | pointer L27416 |
| `L27417` | Size 11, L26386 sets L05359, length 8. | pointer L27418 |
| `L27419` | Size d, L26387 sets L27420, length 4. | pointer L27421 |
| `L27422` | Size 1c, L26388 sets L27423, length 13. | pointer L27424 |
| `L27425` | Size 1000e, L25458 sets L27426, length destination [+a] plus 5. | pointer L27427 |
| `L27428` | Size 2000e, L25459 sets L08056, length twice destination [+a] plus 5. | pointer L27429 |
| `L27430` | Size 24, L26391 sets L27431, length 1b. | pointer L27432 |

## Unread routines of the client, third part (EXP-0785)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-400 | ROM1 console panel of a server without a player: a row of 10 pixels per connected player, in the order of a hash table by connection number, not player number. No scroll (Medium); a 17th row, if any, runs into the rule below (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-0785](../experiments/EXP-0785-unread-c/), [EXP-0805](../experiments/EXP-0805-families-a/) |
| SESSION-401 | ROM1 screenshot (Alt+S): numbers restart at Allods0000.bmp in each run and overwrite older files. On a full disk a box "write error" is raised (its sight over the game: Medium), the cut file stays, play goes on; a failed opening: Medium. | High / Medium | ● active (amended, branch candidate) | [EXP-0785](../experiments/EXP-0785-unread-c/) |

### SESSION-400

Windows `q11-*` of `evidence/windows.tsv` (plan r11). Panel class `L06670`, paint `R1277`.

- **Order.** The rows come from a walk over the table of connections in the session object. A connection stands in the slot (number / 16) modulo the table's length, a later one before an earlier one in the same slot (`L25465`). The rows of players can thus
  stand in any order and change place when one joins.
- **Rows.** The first is at y 36, each next 10 lower. The rule below the table is at y 200 and the line with the number of human players at y 204. 16 rows end above the rule; a 17th, if there is one, at y 196, crosses it. Whether a server admits a 17th player was not read.
- **Limit.** The walk ends after 16 connections that have no Player. Rows that are drawn are not counted, so nothing stops the 17th.
- **Scroll.** The paint can pass over the first `+0x74` connections. The builder `L18001` sets the field to 0, and no other store of the class was found.
- **Upright rules.** They are drawn while no connection without a Player has been met in the walk. If the walk meets such a one first, for example (Medium) a player who is still joining, the table is drawn without its upright rules.

**Confidence.** High for the walk, the counts and the places. Medium that the field `+0x74` stays 0: a census of displacements, matched with the class's own routines. Medium for the crossing: the height of the letters was not read here.

**Unknown.** How a connection number is made, and so the order in a real session. Run: a server started without a player, three clients that join one after another; read the rows.

**Amended.** EXP-0805 adds the following ROM1 entry points. The initial mask is −1 for nonzero +0xc and zero otherwise. For a valid nonempty table the −1 cursor starts a search at bucket zero. A node with no next link resumes at its bucket number plus one.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27433 | Convert dword +0xc to all bits set or zero | 2 (R1277) | - |
| L27434 | Scan +0x4 buckets bounded by +0x8, store next cursor, copy current node +0x8 and +0xc to outputs | 2 (R1277) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

High for these static paths. The two outputs still use the current node after the cursor changes. The row order in a live session remains open.

### SESSION-401

Windows `q12-*` of `evidence/windows.tsv` (plan r12).

- **Name.** `R1200` makes the name from a counter that no other routine addresses. It lies in the zeroed data, so each run starts at 0. The counter goes up before the file is opened, also when the writing fails.
- **Open.** The file is opened with create and write (0x1001). An old file of the same name is emptied and written anew, unasked.
- **Writing.** Three writes: 14 bytes of file header, the picture's header, the pixels, 3 bytes each.
- **Failure of a write.** A refused or short write throws in the library's `R2316`. The writer catches it (`L25466`, type `CException`), raises the box "write error" and returns 0. The caller does not look at the result; it frees the
  pixels and closes the file. Nothing deletes it. What was written before the failure stays, down to a file of 0 bytes.
- **Failure of the opening.** The constructor `R1453` throws before the writer's own catch exists. For the key the throw reaches the library's wrapper of a window message, which shows a box and lets the game go on; its text is empty and the
  pixels are not freed (Medium, by `SESS-339`).
- **Second caller.** The frame step calls the routine after every draw while the field `[frame+0xbc]` is not 0 (`L21686`). Who sets it was not read.

**Confidence.** High for the counter, the three writes, the catch and the missing deletion. Medium for the box at a failed opening, and for its being visible over a full screen; nothing was run.

**Unknown.** The look of both boxes over the game's screen. Run: a copy of the EN install on a small full disk, Alt+S in a mission; then the same with a read-only file `Allods0000.bmp`.

**Extends.** `SESS-341`, `SESS-339`.

**Amended.** By `SESSION-477`: `[frame+0xbc]` is the focus. The second caller runs only after Ctrl and numpad plus, and then stores one picture in each frame.

## Unread routines of the client and the network (EXP-0786)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-405 | ROM1: a host that ends a game hands the bytes waiting for each client and the end message to the send routine before the close. Own TCP/IP gives them to Windows first; a DirectPlay packet still held, maybe one of them, is dropped (Medium). | High / Medium | ● active (branch candidate) | [EXP-0786](../experiments/EXP-0786-unread-d/) |
| SESSION-406 | ROM1: the record with a fixed block of 158 bytes, one word and three rows of 26 words, is a leftover. Nothing makes one, sends one or reads one (Medium), and no routine read puts a text into it. | High / Medium | ● active (branch candidate) | [EXP-0786](../experiments/EXP-0786-unread-d/) |
| SESSION-407 | ROM1: the server takes a join only from a line with a login, but every line that is not own TCP/IP gets that mark when it opens. The shop commands 0x32 to 0x36 name only a unit; it must be the sender's own and stand at a Shop. | High / Medium | ● active (amended, branch candidate) | [EXP-0786](../experiments/EXP-0786-unread-d/) |
| SESSION-408 | ROM1: before its first own step the program fills memory, asks for the current folder and checks it on the disk, and starts COM. After its last it frees memory and closes network and COM. No file or registry entry is written (Medium). | High / Medium | ● active (branch candidate, amended) | [EXP-0786](../experiments/EXP-0786-unread-d/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |

### SESSION-405

Windows `q9-*`; census `q9-pump-callers`.

- **Order.** `R1303` calls the host's end `R1540`, then closes the network `R1668`. The host's end sends the message 0xaf and the clock to all, and `R0643` makes one packet for each connection from the bytes that wait (`L02449`). Then the world is torn down.
  A buffer that filled earlier was sent when it filled (`L02447`).
- **Own TCP/IP, kind 4.** `L25467` calls the socket's send until every byte is taken or the send fails, when the line is closed. The packet does not wait in the program. Then `L23222` closes the socket, waits for its thread and drops the connection.
- **DirectPlay.** `L10207` can hold a packet in a list of the connection until a set time has passed. `L25468` sends such packets again, but only while the network is on. The close switches it off first, so held packets are freed unsent; the last bytes and the end message can be among them. In which connections packets are held was not
  read.
- **Incoming.** What clients send after the last pass is not read.
- **Program end.** Closing the window takes the same route.

**Confidence.** High for the order and the socket. Medium that the bytes reach the client: Windows sends them after the program closes the socket. Medium for the dropped DirectPlay packets, from the order of the calls.

**Unknown.** The value of the holding time.

**Extends.** `SESSION-373`, `SESS-248`.

### SESSION-406

Windows `q10-*`; censuses `q10-callers`, `q10-class`.

- **Layout.** `L25469` sets a word at `+0xa` aside and clears three rows of 26 words at `+0xc`, `+0x40` and `+0x74`. The write slot `L25470` sends 159 bytes from the command byte on; the read slot `L25471` takes 158.
- **No maker.** The constructor has no direct call and no stored address. The class table `L25451` is named only in the constructor. So no static object, no sender and no command number belongs to it.
- **Copy routines.** `L25461` and `L25452`, which copy records of the neighbouring classes, stand only in the class tables. No call through that slot was looked for.

**Confidence.** High for the layout and the empty census. Medium for "nothing": a use through a computed address is outside it.

**Unknown.** What the 78 words meant.

**Extends.** `SESSION-385`.

### SESSION-407

Windows `q9-new`, `q11-*`; censuses `q9-login-field`, `q11-callers`.

- **Login mark.** The connection's field `+0x1050` is written when the line opens (`L25472`): 0 for kind 4, own TCP/IP, and -1 for every other kind and without a network. An accepted login writes the name there. The arm of command 2 (`L25473..L25474`) ends
  without an answer when the field is 0. So the login matters on kind 4 only, the kind that Select Connection leaves out (`MENU-558`).
- **Join, 45 bytes.** Two dwords from the client's `+0x428` at `+0xa` and `+0xe`, the word of the client's "CD" check `[L03937]` (`TAVERN-089`) at `+0x12` and the player name at `+0x16`.
- **Shop commands, 3 bytes.** The command byte and one word, the unit's number.

  | Command | Sender | Unit | Server |
  |---|---|---|---|
  | 0x32 | `R2034`, page opens | first of the list | opens the visit |
  | 0x33 | `R1739`, Buy | the selected one | buys the table |
  | 0x34 | `R1740`, Sell | the selected one | sells the table |
  | 0x35 | `R1741`, Undo | the selected one | empties the table |
  | 0x36 | `L24315`, page closes | the one at view `+0x3f54` | empties the table, ends the visit |

- **Tests of the join** (`R0910`). The name goes through `HERO-CHARGEN-084`. A word at `+0x12` above 0 that differs from the server's own `[L03937]` gives refusal 8 (`L23152..L25475`); a word of 0 passes this test.
  When a Player of the same name is there, the two dwords are compared with his `+0x10` and `+0x14`. If one differs and server `+0xc` is not 0, the join gets refusal 3; with server `+0xc` = 0 it is taken all the same (`SAV-1796`). A new Player stores the two dwords there.
- **Tests of the shop commands.** Each arm looks up the player by the number at `+5`, which the reader sets to that of the sending line (`SESSION-385`), then the unit among that player's own (`L08227`), then the Shop by the unit's place (`SHOP-202`). A failed test ends the command without an
  answer. No arm asks whether the visit was opened.

**Confidence.** High for the field, the records and the tests. Medium for the name of the word at `+0x12` (`TAVERN-089`).

**Unknown.** What the two dwords of the join are and where the client takes them from. What 0x33 to 0x36 do inside the Shop when no visit is open.

**Amends.** `SESSION-379`: why a line of another kind passes the test of command 2. **Extends.** `SHOP-202`, `SHOP-321`, `SHOP-376`, `SESSION-385`, `SAV-1796`.

**Amended.** `SHOP-462` answers the second Unknown: what 0x33 to 0x36 do when no visit is open.

### SESSION-408

Table `evidence/census/start.tsv` (135 entries of the start table at `L25476`); windows `q12-*`.

- **Start.** The entries make global objects: lists, tables, fonts, the application object, the class descriptors, the network objects. By direct calls they reach these system routines:

  | Object | System routines |
  |---|---|
  | archive list, `L07612` | current folder, search for a file, list of drives |
  | network, `L25477`, `L25478`, `L25479` | critical sections, `CoInitialize` |
  | two tables of the server | none but memory; an error line would be posted |

- **Archive list.** `R1459` takes the folder the program was started in as the first place to look for files; `R1465` checks on the disk that it is a folder. It opens no archive.
- **End.** The clean-ups run in the opposite order. They free memory; the network's end closes sockets and threads and calls the ends of Winsock and COM (`L25480`).
- **Files.** No entry and no clean-up reaches a call that opens, writes or deletes a file or the registry.

**Confidence.** High for the entries and the direct calls. Medium for "no file": calls through class tables and inside the library were not followed.

**Unknown.** The exit code of the process after Quit without a debugger: the fault of `MENU-ROUTE-166` lies outside the image. Run: EN original without a debugger, Quit, read the exit code of the process.

**Extends.** `MENU-ROUTE-166`, `RES-DIR-037`.

**Amended.** `SESSION-465` reads the ends of the network objects one by one: they close in the order of use and no end was found that touches freed memory (Medium). The exit code after Quit stays open.
EXP-0810. The way from Quit to the end of the window is read (`R1322`, `R0805`): no question, no fault found.

## Unread routines at L02478 to L15278, second part (EXP-0789)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-420 | ROM1: network records are made once per kind before the program starts, and none is freed in play. The entry of a player makes one more record of 1039 bytes, sends it and never frees it. One record class is never made (Medium). | High / Medium | ● active (branch candidate, amended) | [EXP-0789](../experiments/EXP-0789-unread-g/), [EXP-0806](../experiments/EXP-0806-families-b/) |

### SESSION-420

Windows `q3-*`; censuses `q3-makers`, `q3-slots`, `q3-watchdog-gate`.

- **Ready records.** `L25481` to `L25482` make 21 static objects: one of the base class and 20 of the kinds. Each has a routine registered for the end of the program (`L25483` to `L25484`). It only sets the class table back to that of the base
  class (`L25485`): a record owns no memory.
- **Deleting slots.** 22 routines of one shape (`L25486`, `L25487` to `L25488`) stand in the class tables and have no direct call.
- **Player entry.** `R0131` takes 0x40f bytes, builds record 6 with a text in them, sends it (`R0217`) and drops the pointer. The send copies the bytes. So each entry of a player into a mission loses 1039 bytes until the program ends.
- **A record that is not sent.** `R1290` takes 0x12 bytes, writes the command 0xab and the cell of a unit, and neither sends nor frees them. It runs only from `R1576` when the server's word `+0x148` is not 0; `SAV-WHEADWATCH-524` gives the
  writers of that word: the constructor (0) and a LOAD.
- **On the stack.** `R0061` builds two text records as locals.
- **Never made.** The class with table `L25451`: its constructor `L25469` has no call and its address stands nowhere. The third constructor of the text record, `L25489`, has none either.

**Confidence.** High for the bodies and the direct calls. Medium for "never made" (a computed call is outside the census) and for "no record 0xab in normal play" (it rests on the writers of `+0x148`).
**Extends.** `SESSION-385`, `SESSION-411`, `SAV-WHEADWATCH-524`.

**Amended.** ROM1 RU and EN, High for the listed instructions. The 19 entries below use 572860 for the outer release. The ends at L26370 and L26371 restore L02439 and L27435 respectively before calling 521570.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27436` | Run 521670, then 572860 on flag bit 0. Return receiver. | pointer L25448 |
| `L27437` | Run 521690, then 572860 on flag bit 0. Return receiver. | pointer L25449 |
| `L27438` | Run L27439, then 572860 on flag bit 0. Return receiver. | pointer L25450 |
| `L27440` | Run 522060, then 572860 on flag bit 0. Return receiver. | pointer L25451 |
| `L27441` | Run L27442, then 572860 on flag bit 0. Return receiver. | pointer L02445 |
| `L27443` | Run L27444, then 572860 on flag bit 0. Return receiver. | pointer L27409 |
| `L27445` | Run L26370, then 572860 on flag bit 0. Return receiver. | pointer L02439 |
| `L27446` | Run 521750, then 572860 on flag bit 0. Return receiver. | pointer L27412 |
| `L27447` | Run 521770, then 572860 on flag bit 0. Return receiver. | pointer L27415 |
| `L27448` | Run 521790, then 572860 on flag bit 0. Return receiver. | pointer L05359 |
| `L27449` | Run L27450, then 572860 on flag bit 0. Return receiver. | pointer L27420 |
| `L27451` | Run L27452, then 572860 on flag bit 0. Return receiver. | pointer L27423 |
| `L27453` | Run L27454, then 572860 on flag bit 0. Return receiver. | pointer L27455 |
| `L27456` | Run 521730, then 572860 on flag bit 0. Return receiver. | pointer L27426 |
| `L27457` | Run 521710, then 572860 on flag bit 0. Return receiver. | pointer L08056 |
| `L27458` | Run L26371, then 572860 on flag bit 0. Return receiver. | pointer L27435 |
| `L27459` | Run 521810, then 572860 on flag bit 0. Return receiver. | pointer L27460 |
| `L27461` | Run 521870, then 572860 on flag bit 0. Return receiver. | pointer L27431 |
| `L27462` | Run 521830, then 572860 on flag bit 0. Return receiver. | pointer L25446 |

## Unread routines of the client, fourth part (EXP-0788)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-415 | ROM1's ordinary closing releases the map lists and the text tables and sets their pointers to 0. The clean-ups registered with the runtime come after that and find these empty. A second release was not found (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-0788](../experiments/EXP-0788-unread-f/), [EXP-0805](../experiments/EXP-0805-families-a/) |

### SESSION-415

Windows `q13-*` of `evidence/windows.tsv` (plan r13).

Order of an ordinary end:

1. WM_CLOSE, `R1322`: the mission is torn down, one cached object `[L02998]` is freed, the window is closed. Its pointer is not set to 0; no other release of it was found.
2. WM_DESTROY, `R0805`: the lists of map objects, structures, shots, units and palettes are emptied (`R1302`, `R1367`). Each releaser ends with count 0 and pointer 0.
3. End of the application, `R2342`: the 15 text tables, the pictures of the interface, the sound, the cursors and the screen are released. The text releaser `L25490` sets the pointer to 0.
4. The runtime runs the registered clean-ups.

| Registered for | Clean-ups | What is left for them |
|---|---|---|
| text tables | 15, `L25491` to `L25492` | nothing: all 15 were dropped in step 3 |
| lists of map things | 7, `L25493` to `L25494` | nothing: pointers are 0 |
| common line table `L09841` | 1 | the table itself |
| cursor object `L01181` | 1 | its own buffers |
| spare unit `L16294` | 1 | nothing; no other reference to it was found |
| texts, small lists and settings | 14 | their own memory |

- All 39 registrations of this range go through `R1860`, which appends to one table. Five of them are made at the first use of a routine, the rest at the start.
- A text clean-up tests its pointer before it looks into the common table, so the order between the two does no harm.
- An end by the abort of a fatal box skips steps 1 to 3 (Medium). Windows then takes the memory back.

**Confidence.** High for the steps, the registrations and the zeroed pointers of the text tables and the seven lists. Medium that there is no second release: the bodies of the texts, small lists and settings were read by their target
and class only.

**Unknown.** None for a player.

**Extends.** `TOWN-730`, `SESS-332`.

**Amended.** EXP-0805 adds the following ROM1 entry points. The two callbacks reuse the respective initialization addresses. The second callback at L27463 transfers to L26954 on L01181.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27464 | Run L22565 (R0593 on L16294), then L27465 | 0 | stored at L27466 |
| L27465 | Submit L27467 to R1860 | 1 (402380) | - |
| L27467 | Run R0893 on L16294 | 0 | - |
| L27468 | Transfer to L06369 on L01181 | 0 | - |
| L27469 | Submit L27463 to R1860 | 0 | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists. The cells marked “stored at” report separate dword checks.

High for these static paths. The two submitted addresses are executable callbacks on the matching static objects. Successful registration was not measured.

## Unread routines of windows, Shop, network and archives (EXP-0790)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-425 | ROM1, alone or in a network game: shots, blows, steps, damage, marks, areas, sacks and buildings go to every player, wherever they happen, with no test of sight (Medium: callers read for shots, blows and damage only). | High / Medium | ● active (branch candidate, amended) | [EXP-0790](../experiments/EXP-0790-unread-h/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md), [EXP-0815](../experiments/EXP-0815-cited-asks-1c/EXP-0815.md) |
| SESSION-426 | ROM1 has no test for a copy of itself: a second start runs like the first. The start does not test that the main window was made; no message of its own was found (Medium). Without a display it reports an error and aborts. | High / Medium | ● active (branch candidate) | [EXP-0790](../experiments/EXP-0790-unread-h/) |

### SESSION-425

Windows `q4-*`; table `evidence/census/records.tsv` (19 ready-made records, their start and exit steps, and every routine that names one).

| Message | Sender | To |
|---|---|---|
| 0x72 shot; 0x71 swing; 0x6b step; 0x6d turn | `R1064`, `R0622` | each player marked at `+0x3f`, after the whole object if he has not had it (`R1661`, `R0675`) |
| 0x88, 0x89 mark of a lasting effect; 0x86 burst; 0x87 area; 0x6a, a picked-up sack is gone (`ANIM-436`) | `R0627`, `R0635`, `L17218` | each player marked at `+0x3f` (`R0646`) |
| 0x73 damage; 0x7a sack; 0x82 building | `R0562` | each player marked at `+0x3f`, and the owner |

- **No sight test.** Neither the senders nor the two delivery routines read the plane of sight or the place. `R0675` works out a test of the cell's centre and drops the answer.
- **Worn things**, 0x9c, are sent to a player only while he does not have the whole object yet; the owner gets 0x76 instead.
- **The record `L24872`** has a start and an exit step and no other user.

**Confidence.** High for the routines and the table. Medium for the headline's "wherever": a routine that asks for sight before it calls a sender was not searched for. That `+0x3f` marks a connected player is Medium (`ANIM-631`).

**Extends.** `ANIM-631`, `SAV-1848`, `SESSION-385`, `ANIM-125`.

**Amended.** EXP-0810. He hears it. The swing (`L02693`, `L02694`) and the cry of the victim (`L02698`, `L02760`, `L02761`) ask for their sound with no test of sight or of the hidden word `+0x78`. Volume and side come from the distance to the centre of the view (`R0574`). With the camera on the fight the sound is full, with it far away the sound is faint or silent. High for the routines, Medium in play.

**Amended.** EXP-0815. The callers for blows, shots and damage are read. `R0549` has one caller, the start of a swing `R0245`; `R0561` has five call sites (`L02654`, `L03108`, `L02979`, `L03110`, `L03109`), in `R0246`, `R0563`, `R0565` and `R0564`. None tests the mode of the game, sight or place. A mission played alone runs the same path as a network game.

| Step | Test |
|---|---|
| server `R1661`, `R0675`, `R0562` | the player is marked at `+0x3f`, or owns the unit |
| client `L02661` (damage), swing at its frame in `R0548` | the unit is known to the client; not whether it is seen |
| cry `R0575` | kinds 1 and 2 once in 1500 ms for each unit |
| distance `R0574` | volume -100 x (e^(cells / 8) - 1) hundredths of a decibel from the view's centre: -1.7 dB at 8 cells, -19 dB at 24, silent from 37 |
| start `R0386` | a sound device, a loaded sample, a free buffer. A silent sound is started too |

High for blows, shots and damage. The callers for steps, marks, areas, sacks and buildings stay unread (Medium).

### SESSION-426

Windows `q11-*`; censuses `q11-find`, `q11-openevent`; the 471 imports listed by `imports.py`.

- **Imports.** `CreateMutexA` and `OpenMutexA` are not imported. `FindWindowA` has one use, for the wheel of a mouse (`L25495`).
- **Named events.** At the end of the start `L25496` makes the event "Allods AutoRun" and does not ask whether it was there. The step `R0119`, which readies the game's data for a session with a mode below 2, opens the event "ALLODS Server Avalible" (`L25497`). If it exists the step returns 1
  and loads nothing. No instruction of `rom.exe` makes that event.
- **Shared between two copies.** The files `allods*.$$$` in the temporary folder: the copy that ends first deletes them (`SESS-332`).
- **Main window.** The constructor `R0341` makes the system window by `L25498` and does not read the result (`L13900`). The start stores the object, shows the window and reads its handle (`L09311..L01201`), again without a test.
- **Display.** Its failure is the box "Error initializing video" and the abort (`SESS-338`).

**Confidence.** High for the imports, the uses and the missing tests. Medium for "no message of its own": the framework's routine below `L25498` was not read to its end.

**Unknown.** What a second full-screen copy does to the first. Run: EN original, start it twice in full screen; note any box of the second and whether the first comes back after the second ends.

**Extends.** `SESS-332`, `SESS-338`, `SESS-OBJ-001`.

## Unread routines of the client, sixth part (EXP-0792)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-435 | ROM1 net map page: the host's choice goes to all and marks their row (as seen: Medium); a missing name leaves the old mark. At the start a client that cannot open the map is refused (High); no sender of a map file was found (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-0792](../experiments/EXP-0792-unread-j/), [EXP-0808](../experiments/EXP-0808-gaps-town/) |
| SESSION-436 | ROM1 network map page: a new filling of the player list keeps every second old row. Players arriving one by one, one filling each: 3 give 4 rows, 4 give 6, and the colours shift (as seen: Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-0792](../experiments/EXP-0792-unread-j/), [EXP-0805](../experiments/EXP-0805-families-a/) |
| SESSION-437 | ROM1: the figure picture read back from the temporary folder equals the painted one in colours and pointer areas. The reader checks neither owner nor size; the unit number in the name is the only tie. | High / Medium | ● active (branch candidate) | [EXP-0792](../experiments/EXP-0792-unread-j/) |

### SESSION-435

Windows and tables `q4-*` of `evidence/windows.tsv` (plan r4).

- **Who chooses.** The page copies "mode is not 0" from main window `+0x6bc` to `+0xf8` (`L25499`). Both joining routines store 0 there (`L09317`, `L09318`); the hosting ones store 1 or 3 (`L09319`, `L09320`, `L09321`).
- **Host.** A new row is stored in `+0xec`, the list is painted, and record 0xae with the name of the map is sent (`L25500..L25501`, `L25502`). This is its only sender.
- **Server.** Arm `L09397` gives the record to the sender for all connections (`R0217`).
- **Player.** Client arm `L25503` passes the text to the root view as message 0x483. The page's arm `L25504` acts only when `+0xf8` is 0. It looks for an equal name among its own rows, with a compare that heeds case, stores the row and paints.
- **Mark.** The row painter `L15894` draws the picture `server.bmp` at the left of the row that equals `+0xec`. The cells of a row are the four parts of its text between `#` signs.
- No equal name: the old row stays marked and no word is shown.

**Confidence.** High for the routines, the modes and the refusal. Medium for the picture on the screen, nothing was run, and for the absence of a sender.

**Unknown.** What the player sees after the refusal; nothing was run.

**Extends.** `ALM-MAPLIST-310`, `SESSION-392`.

**Amended.** EXP-0808 Q16. At the start record 6 brings the map's name (`L21131`). The client opens it at `L14403`; when that fails it stores 0x1004 and goes back (`SESSION-122`). No arm of the client's table, records 0x03 to 0xbe, takes a map file: only 0xbe writes a file, the character. No request for a file is in the server's table (`L00564`).

### SESSION-436

Windows `q5-*` of `evidence/windows.tsv` (plan r5).

- **When.** The page posts message 0x460 at its opening (`L25505`). Each announcement of a player (kind 0x96, `L25506`) and each removal (kind 0x97, `L25507`) sends it again.
- **The fault.** Arm `L25508` removes row i, then adds 1 to i, while i is below the present number of rows. Each removal moves the rest up by one (`R2359`). So every second row stays: of n rows, n/2 rounded down.
- **Filling.** It then adds one row for each entry of the player table from place 16 on. The colour list was emptied fully (`L25509`) and gets one entry for each new row, `L02665` + 32 x colour.
- **Count.** Rows after a filling: half of the former rows, rounded down, plus the players. One by one arrivals give 1, 2, 4, 6 rows for 1 to 4 players.
- **Premise.** One filling for each arrival. A second filling with the same 4 players would make 7 rows from 6. Other senders of kind 0x96 were not searched.
- **Colours.** The painter `L25510` takes colour k for row k without a test of the number. With old rows on top, a name has the colour of another player, and the last rows read past the colours that were set.
- **Empty place.** Kind 0x97 stores 0 at the place of the player and keeps the number of places. The filling reads through this 0. Its one sender `R1132` runs in the world step, which rests while a map is chosen (`+0x2c` is 0).
- **Chat.** Message 0x45f adds the last chat line and its colour together (`L25511`), so these stay in step. The chat rows are cut at the right edge of the list (`L23366`); the player rows are not.

**Confidence.** High for the loop, the numbers and the read past the colours. Medium that each arrival fills the list once. Medium for the sight. Medium that the empty place is not met: other ways to such a table were not searched.

**Unknown.** What the last rows look like, and whether the read stops the program. Run: EN originals, a host on the map page, then two players who join one after the other; read the list of players after each.

**Extends.** `SESS-PLAYER-035`, `SESSION-435`, `AI-1612`.

**Amended.** EXP-0805 adds the following ROM1 entry points. The list stores the array at +0x64. A removal passes the supplied index and count one to R2359. The count helper R0729 reads the array dword +0x8, hence list +0x6c. The loop at L27470 increments the index while the test reads the new count through slot +0x84. The list helper decrements +0x88 only for a zero remaining count.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27471 | Return +0x4 | 3 (R0737) | - |
| L27472 | Return dword +0x88 | 12 (R0737) | - |
| L27473 | Store argument at +0x88 | 6 (L06329) | - |
| L27474 | Ask R0729 for the count of +0x64 | 0 | 598698+0x84 |
| L27475 | Remove one from +0x64, subtract the zero-count indicator from +0x88 | 6 (R0737) | - |
| L27476 | Return +0x60 | 2 (R0737) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

High for these static paths. After the count test the decrement is one for an empty list and zero otherwise. The visible result retains its earlier grade.

### SESSION-437

Windows `q9-*` of `evidence/windows.tsv` (plan r9).

- **Writing.** `L25512` takes the three channels out of each 16-bit pixel and shifts each to the top of a byte. Lower bits become 0; no channel bit is lost.
- **Reading.** `R2325` shifts each byte down by the same number and joins the channels. The result is the first word again, in every pixel layout of up to 8 bits a channel. Only a bit outside all channels is lost.
- **Areas.** The slot numbers for the pointer are written and read as plain bytes.
- **Tests.** `L20570` reads 54 header bytes and uses the width and the height from them as the amount to read. It compares nothing with the picture that takes them, with the unit or with the run.
- **Foreign file.** The name holds the unit number alone (`SESS-340`). A unit with the "changed" bit is painted and written anew first. So a foreign figure needs a second running copy that has written the same number in between (Medium).

**Confidence.** High for the two conversions and the missing tests. Medium for the foreign file, which joins `SESS-332` and `SESS-340`.

**Unknown.** The sight with two copies. Run: the one of `SESS-332`.

**Extends.** `SESS-340`, `SESS-332`, `HERO-FIGURE-058`.

## Unread routines at L06645 to L15278, and the rows of a mission text file (EXP-0791)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-430 | ROM1: a new client's line number is a free place plus a serial number that grows with each join. A lost client's place is used again, his number is not (for 65,535 joins), and the old line's queues are emptied. | High | ● active (amended, branch candidate) | [EXP-0791](../experiments/EXP-0791-unread-i/) |
| SESSION-431 | ROM1: the server's table by line number holds byte counters of what was sent to each line: this tick, last tick, sum, maximum, ticks. It sets no limit and holds no transfer (Medium); it goes with the line, so nobody inherits it. | High / Medium | ● active (branch candidate) | [EXP-0791](../experiments/EXP-0791-unread-i/) |
| SESSION-432 | ROM1: whether a line needs a login is a mark set when the line is opened: 0 on connection kind 4 (`-internetserver`), -1 on every other kind. Only 0 blocks an entry, so on other servers a client enters without a login. | High | ● active (branch candidate, amended) | [EXP-0791](../experiments/EXP-0791-unread-i/), [EXP-0806](../experiments/EXP-0806-families-b/) |
| SESSION-433 | ROM1: a line that fails twice is closed once. The place that queues it clears its pointer, and the receive thread queues nothing. So its player ends once and its object is freed once (Medium for two threads at one moment). | High / Medium | ● active (amended, branch candidate) | [EXP-0791](../experiments/EXP-0791-unread-i/) |

### SESSION-430

Windows `q4-*`; census `q4-callers`.

- **Number.** The low word is the first free place of the driver's connection records (0x58 bytes each from `+0x144`), the high word a serial number. It starts at 0x3bef (`L02813`) and grows by 1 at each join, over sockets
  (`L13593`) and over DirectPlay (`L10206`).
- **Old number.** `L25513` finds a connection by its place and compares the whole number. A number of an earlier client on that place gives a warning and no connection. The player of a received command is found by the high word
  (`L25000`).
- **Old queues.** The end of a line (`L25514`) empties the two record lists of the place. The new client gets a new line object (`L24433`, `L25515`) with empty queues, and a DirectPlay join sets the packet counters
  `+0x50` and `+0x54` to 0.
- After 65,536 joins of one server run the serial number comes round.

**Confidence.** High: both joins, the lookup and the end of a line are read, with their callers.
**Unknown.** Where the DirectPlay receive path puts a packet of a gone peer that arrives after the next join; that path was not read.
**Extends.** `SESSION-377`, `ANIM-607`.

**Amended.** `SESSION-481` answers the Unknown: the host drops a DirectPlay packet of a gone peer with a warning.

### SESSION-431

Windows `q5-*`; censuses `q5-callers`, `q5-table`.

- **Entry** (20 bytes, table at driver `+0x18d4`, 17 buckets, key the whole line number): `+0` bytes sent since the last tick, `+4` those of the last tick, `+8` the sum, `+0xc` the largest tick, `+0x10` the number of ticks.
- **Made** when the pass over the lines takes a new line in (`L03090` through the class slot to `L25472`).
- **Counted.** The sending of a record (`R0217`) adds the length at two places through `L02443`. The world tick (`R0147`) moves the counters through `L19009`.
- **Removed** at the end of the line's player (`L24961`). An entry that stayed could still not reach another client, since a number is not given twice (`SESSION-430`).

**Confidence.** High for the entry and its writers. Medium that nothing acts on the counters: the uses of the table by its offset were listed; a use through a pointer kept elsewhere is outside that list.
**Extends.** `SESSION-430`.

### SESSION-432

Windows `q6-*`; censuses `q6-callers`, `q6-mark`.

- **Mark** `+0x1050` of the line object. The constructor writes 0. `L25472`, run when the new line is taken in, writes 0 when the connection kind (`R2288`) is 4 and -1 otherwise, also when there is no driver.
- **Test.** The arm of record 0x02, a player's entry with a character (`L09380`), does nothing when the mark is 0. With -1 it goes on.
- **A login** that the server accepts stores the login text in the mark (`L25516`). The end of the player (`L24961`) and the tick (`R0910`) take both 0 and -1 as "no login".
- The mark has two writers besides the constructors and the copy of a line object: `L25472` and the arm of the login record.
- Kind 4 is not on the list of the Select Connection page (`MENU-558`) and comes only with `-internetserver` (`SESSION-379`).

**Confidence.** High: every use of the word at `+0x1050` in the program was listed (six) and the four outside the constructors read.
**Amends.** `SESSION-379`: why a connection of another server kind passes the test. **Extends.** `MENU-558`.

**Amended.** ROM1 RU and EN, High for the listed instructions. The call at L27477 feeds the zero test at L27478 directly.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27479` | Return the dword at +1050 without a mask. | call L27480 |

### SESSION-433

Windows `q7-*`; census `q7-callers`.

- **Queue.** `L25001` puts a line on the list of closed ones. It has four callers. `L25517` compares the line with the driver's local one first. `L25518`, `L25519` and `L25520` test the pointer in the connection record. All
  four write 0 over the pointer right after the call, so a second failure finds 0.
- **Receive thread** (`L13592`). At an error it closes the socket and writes -1 in its place. It does not queue the line.
- **Pass** (`R2085`). New lines first, then closed ones (`L24990`): the player is ended only if the line still stands in the list of lines (`L25521`), then the line is taken off and its object deleted.
- A line queued twice would be deleted twice, since the deletion is not tested. No path to that was found.

**Confidence.** High for the four callers, the clearing and the pass. Medium that two threads never queue one line at the same moment: test and clearing are two steps with no lock seen in these routines.
**Extends.** `SESSION-377`, `SESSION-388`.

**Amended.** `SESSION-486` settles the Medium: while threads run, test and clearing are done under one lock, and a close of the whole network first waits for the threads.

## Unread routines of messages, connections and tables (EXP-0794)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-445 | ROM1: no message kind is made without a reader at the other end (Medium). No maker was found for three kinds the server answers (0x08, 0x09, which asks it to end, 0x1c) nor for eight that only the reader names. | High / Medium | ● active (branch candidate) | [EXP-0794](../experiments/EXP-0794-unread-l/) |
| SESSION-446 | ROM1: an order record is not cleared. Orders 0x14, 0x17 to 0x1b, 0x1e and 0x1f go out with bytes of an earlier order. In the server arms read (all but 0x1f) only fields their senders set are read. | High / Medium | ● active (branch candidate) | [EXP-0794](../experiments/EXP-0794-unread-l/) |
| SESSION-447 | ROM1 connection page: the lists of kinds, of modems and ports, and of found games have no limit and grow by one row. A refused memory request is not tested and faults (Medium). Without DirectPlay only the own TCP/IP kind is listed. | High / Medium | ● active (branch candidate) | [EXP-0794](../experiments/EXP-0794-unread-l/) |
| SESSION-448 | ROM1 own TCP/IP: a program that connects and says nothing takes a place at once and keeps it while its line stands; no timer was found. It gets none of the messages for all players (Medium). | High / Medium | ● active (branch candidate, amended) | [EXP-0794](../experiments/EXP-0794-unread-l/) |
| SESSION-449 | ROM1: over DirectPlay without promised delivery a packet that comes late or twice is dropped, and one that comes early waits. The own TCP/IP kind does not look at the number and takes packets in the order of arrival. | High | ● active (branch candidate) | [EXP-0794](../experiments/EXP-0794-unread-l/) |

### SESSION-445

Windows `q2-*`; table `evidence/census/kinds.tsv`.

| Kind | What the server does | Maker |
|---|---|---|
| 0x08 | shows "Loading not suppported now." (`L09383`) | none found |
| 0x09 | shows "Client request shutdown." and sets the end mark `server+0x24` to 1 (`L09384`) | none found |
| 0x1c | shows "defend location comes", then gives the group the move setter `R0108` that 0x16 uses (`L25522`) | none found |

- **Only in the reader.** 0x0a, 0x65, 0x77, 0x78, 0xac, 0xad, 0xbf and 0xc0 have a row in the reader `L02428`; no maker and no arm was found.
- **Kinds passed as an argument.** The table shows no maker for 0x6d, 0x71, 0x73 and 0x89. Their makers take the kind as an argument (`ANIM-134`, `ANIM-122`), which the sweep does not follow. The row of kind 0x01 is not a message: the sweep also matches stores
  at `+9` of other objects.
- **Record objects.** The static objects of the messages are made at the program's start and taken down at its end by `L25523`, `L25524`, `L25525`, `L25526`, `L25527`, `L25528`, `L25529`, `L25530`, `L25531`, `L25532`, `L25533`, `L25534`,
  `L25535`, `L25536`, `L25537`, `L25538`, `L25539`, `L25540`, `L25541`, `L25542`, `L25543`, `L25544`, `L25545`, `L25546`, `L25547`, `L25548`, `L25549`, `L02437`, `L25550`, `L25551`, `L25552`, `L25553`, `L25554`, `L25555`,
  `L25556`, `L25557`, `L25558`, `L25559`, `L25560`, `L25561`, `L25562`, `L25563`, `L25564`, `L25565`, `L25566`, `L25567`, `L25568` and `L25569`.

**Confidence.** High for the arms. Medium for "no maker": the sweep finds a kind written as a number; kinds passed as an argument are taken from older claims.

**Unknown.** Nothing the question asks. The three register stores at `+9` in `R0509` (`L17188`, `L17189`, `L17190`) copy object bytes and make no message.

**Extends.** `SESSION-385`.

### SESSION-446

Windows `q3-*`. All orders of the client to its units use one static record.

| Order | Fields its sender does not set | What the server's arm reads |
|---|---|---|
| 0x14, 0x17, 0x18 | point `+0x0a`, `+0x0c`; target `+0x0e`; spell `+0x10` | the group only |
| 0x19, 0x1b | point; spell | target |
| 0x1a | target; spell | point |
| 0x1e | point; the high byte of the spell | target, the low byte of the spell |
| 0x1f | target; the high byte of the spell | not read |

- **Target.** The reader `L02428` marks a record as "with a target" for 0x19, 0x1b, 0x1e and 0x25 alone. The server looks a target up only by this mark (`R0061`). The old target of another order is never looked up.
- **Constructors.** `L25570`, `L25571`, `L25572`, `L25573`, `L25574`, `L25575`, `L25576`, `L25577`, `L25578`, `L25579`, `L25580`, `L25581`, `L25582`, `L25583`, `L25584`, `L25585` and `L25586` run once, at the program's start for the static
  records. They set the head to 0 and at most a few fields.
- **The world's senders.** The senders of a shot, an area and a building set every field they send. `R0617`, the sender of a cast at a unit, leaves the byte pair `+0x0f` unset when it is given no target unit; whether that is reached was
  not read. `R0618`, the sender of a cast at a cell, always sets it.

**Confidence.** High for the orders in the table. Medium that nothing is seen in play: the arm of 0x1f was not read.

**Unknown.** The order senders of 0x16, 0x1d, 0x21, 0x24.

**Amends.** `SESSION-385` (the senders that write all their fields).

### SESSION-447

Windows `q4-*`.

| List | Row | Grown by |
|---|---|---|
| kinds of connection | 0x104 bytes | `L25587` |
| rows of a kind (modems, adapters, ports) | 0x214 bytes | `L25588` |
| found games | 0x110 bytes | `L25589` |

- **Growth.** Each row asks for the whole list again, one row larger. The answer is written back untested, and the next write goes to it.
- **Names.** A modem's name and a game's name are copied without a length (`L25590`, `L24547`). A found game with a known number is not entered twice.
- **Freeing.** `L25591`, `L25592` and `L25593` free a list before it is filled again.
- **Kinds.** The first row is always the own TCP/IP kind. `L25594` makes the DirectPlay object for the list and `L25595` gives it back after it. When it cannot be made, the list has that one row.
- **Change.** `L25596` closes the open connection before another kind is taken.

**Confidence.** High for the growth and the first row. Medium for the fault: no run was made with little memory.

**Unknown.** What a name longer than its field does on the page. A run with a long game name settles it.

**Extends.** `SESSION-374`.

### SESSION-448

Windows `q5-*`.

- **Place.** The accept thread `L13593` takes the first free place and raises the count `+0x170` right after the accept, before any message of the program. `L25597` and `L25598` tell whether a place is in use. With all places taken the next socket is closed at once.
- **No time limit.** The receive thread `L13592` waits for eight bytes and ends only when the socket closes or fails. Then the place is given back at the next pump (`R2263`), or at a failed send (`L25467`).
- **Messages for all.** `R0217` sends a record without a receiver to every connection. The server's driver has the role 1 (`+0x18b0`, set by `L24979`) and leaves out a connection whose number `+0x08` is 0. So the silent program gets no clock.
- **A program with a number that stops reading.** The send `L25467` repeats until every byte is taken, under the lock of all places. If the socket blocks and the send runs on the game's thread (the thread was not read), the host stands while the
  line's buffers are full (Medium). The socket options set are level 6, option 1 only; no send time limit is set.
- **Start.** `L25599` and `L25600` empty and free a place. `L25601` stores the driver's line object.

**Confidence.** High for the place, the count and the missing timer. Medium that the number is 0 until the login: the writer of the number was not read. Medium for the standing host: no run was made.

**Unknown.** Whether a player who stops reading really holds the host. A run settles it: a client that logs in over the own TCP/IP kind and then reads nothing; watch the host's clock.

**Extends.** `SESSION-377`, `ANIM-607`.

**Amended.** `SESSION-466` reads the thread: the send runs on the thread of the host's window and the socket is never made not to wait, so a client that stops reading holds the host (Medium: no run).

### SESSION-449

Windows `q12-*`.

- **DirectPlay without promised delivery** (`L10206`). The host and the client keep the number expected from the other end (`+0x54`).

| Number of the packet | What happens |
|---|---|
| the expected one | taken; then the waiting packets that follow it in turn |
| lower | dropped |
| higher, and none like it waits | waits |
| higher, and one like it waits | dropped |

- **Confirmation.** Each packet is confirmed before its number is looked at, so a packet that comes twice is confirmed twice.
- **Sender.** `L10207` writes the number over the first four bytes of the packet's head. `L25602` looks the sender up; a packet of an unknown sender is dropped with a warning text.
- **DirectPlay with promised delivery.** The packet goes straight on; the number is not looked at.
- **Own TCP/IP.** `L13592` hands each packet to `L03093`, which puts it at the end of the list. A length of 0 or above 0x7e8 is skipped.
- **Buffers.** `L25603` and `L02448` make and fill a packet, `L25604` and `L25605` free those of a connection, `L25606` stores its driver, `L25607` asks DirectPlay for the block size.

**Confidence.** High: the four branches and both routes were read to their ends.

**Unknown.** Nothing the question asks.

**Extends.** `ANIM-607`.

## Unread routines of the town windows, the lists and the menu (EXP-0793)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-440 | ROM1 lists of side missions, documents, markers and window pictures have no largest number of entries: they grow by an eighth, 4 to 1024 places. Refused memory throws an error and old entries stay (Medium: the handler, the game's end). | High / Medium | ● active (branch candidate) | [EXP-0793](../experiments/EXP-0793-unread-k/) |
| SESSION-441 | ROM1 closed from outside in a mission (Alt+F4): the mission is ended first; no question, no save found (Medium: indirect calls). At the system's session end only the last step is called: no mission end; no famehall.dat (Medium: system). | High / Medium | ● active (branch candidate) | [EXP-0793](../experiments/EXP-0793-unread-k/) |

### SESSION-440

Windows `q2-*`; sweep `evidence/census/growth.tsv`.

- **Rule.** A size routine gets the new number of entries. If the block is large enough it only sets the number and clears the new places. Otherwise the new block has the larger of the asked number and the old capacity plus a step. The step is an eighth of the present number, at least 4, at most 1024, unless the list has a step of its own. An empty list takes exactly the asked number, without the step.
- **Read whole:** dwords `L25608`, `L25609`, `L25610`; side mission records of 0x4c bytes `L25611`; text slots of 16 bytes `L25612`; points of 8 bytes `L25613`.
- **By the sweep:** 63 routines of L09260..L25614 ask for memory and hold the number 0x400. Those that only set a size, among them the documents `L25287` and the markers `R2051`, compare with 4, 0x400 and -1 alone. No limit and no refusal stands in them.
- **Memory.** `R0747` asks until it gets a block or the handler gives up. The thread's handler `L23967`, set at `L23969`, throws the library's memory error (`L25615`); with that handler the caller never gets 0. The old block is freed after the copy, so nothing is lost before.
- **Entries.** New places are cleared and, for records, made one by one (`L25616`, `L25617`, `L25618`); freed runs are taken down one by one (`L25619`, `L25620`).

**Confidence.** High for the rule, the absence of a limit in the routines read, and that `L23967` throws. Medium that it is still the handler when a request fails (calls that change it were not followed, `TOWN-728`) and that the error ends the game: the frame step hands an error on (`VIDEO-170`, `SESS-238`), and no run was made.

**Extends.** `TOWN-728` (its Medium premise on the handler stays), `MISSION-261`, `REG-111`.

### SESSION-441

Windows `q11-*`; sweep `evidence/census/reach.tsv`; tables `q11-table`, `q11-app`.

- **Alt+F4.** The main window's own routine for a key with Alt, `R0232`, does nothing for F4 and hands it to the system. The system's answer is a close command, which the library's `L25621` hands on too. In the message table `L22667` the close message 0x10 leads to `R1322`.
- **Close** `R1322`: end of the mission (`R1283`), screen word 0, then the library's close `L22668`. It builds no window and reads no answer.
- **The library's question** is slot `+0x90` of the program object, `L25622`: yes, unless a document manager stands at `+0x80`, which would be asked.
- **Save.** The writer of a save `R0804` is not among the 883 routines that direct calls reach from `R1322`, nor among those from `L22668`, `R0805` and `R2342`. 473 indirect calls on the first way were not followed.
- **Destruction** `R0805` then writes `famehall.dat` and tries the settings (`MISSION-170`, `SESS-332`). The last step `R2342` deletes the temporary pictures.
- **End of the system's session.** The table of the main window has no entry for 0x11 or 0x16. The library's `L25623` answers yes by the slot above. For `WM_ENDSESSION` (0x16) with a nonzero first parameter, `L25624` closes the documents and then calls slot `+0x70` of the program object, `R2342`, directly. `R1283` and `R0805` are not called on this way.
- **For the player.** All since the last save is lost on both ways (Medium). On the second the Hall of Fame of this run is lost too, if the system ends the process without destroying the window (Medium).

**Confidence.** High for the table, the two ways and the direct calls of the last step. Medium for "no save" and "no question" (indirect calls, the document manager) and for "no `famehall.dat`" (what the system sends after the end of the session was not read). The key's way through the system is its documented behaviour.

**Unknown.** Whether the other players of a network game are told on the second way. Run: two EN originals in one network game, end the Windows session on the guest and watch the host.

**Extends.** `MISSION-170`, `MENU-318`, `SESS-332`.

## Unread routines at L13259 to L15278 (EXP-0795)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-450 | ROM1: the 21 ready-made network records are built before the program starts, their head zeroed. Six get a kind there (0x91, 0x76, 0x6b, 0x86, 0x87, 0x82); the others hold kind 0 until a sender sets one. One is used by nobody. | High / Medium | ● active (branch candidate, amended) | [EXP-0795](../experiments/EXP-0795-unread-m/), [EXP-0806](../experiments/EXP-0806-families-b/) |
| SESSION-451 | ROM1 net game: a joining human not named `Self` gets the lowest free number from 16 to 31, else a counter's. A playing host takes none of the 16 TCP places (High); 17 humans, two with one sight bit, are Medium and never seen. | High / Medium / Unknown | ● active (amended, branch candidate) | [EXP-0795](../experiments/EXP-0795-unread-m/), [EXP-0808](../experiments/EXP-0808-gaps-town/) |

### SESSION-450

Windows `q11-*` of `evidence/windows.tsv`; census `q11-unused`.

- **Head.** The shared constructor `R1291` puts 0 into the byte `+0x04`, the words `+0x05` and `+0x07` and the kind byte `+0x09`. A class constructor then sets its class table and some of its fields.

| Constructor | Object | Kind | Fields set besides the class |
|---|---|---|---|
| `L25570` | `L25625` | 0 | word `+0x0a` = 0 |
| `L25571` | `L00621` | 0 | word `+0x0e`, bytes `+0x10`, `+0x12` = 0 |
| `L25626` | `L25627` | 0 | `+0x0c..+0x11` = 0, byte `+0x12` = 1 |
| `L25572` | `L25628` | 0 | dwords `+0x0a`, `+0x0e`, `+0x12`, byte `+0x16` = 0 |
| `R0546` | `L02444` | 0 | dwords `+0x0a`, `+0x0e` = 0 |
| `L25573` | `L25629` | 0 | dword `+0x0a` = 0 |
| `L02438` | `L02436` | 0x91 | dword `+0x0a`, bytes `+0x0e`, `+0x0f` = 0 |
| `L25580` | `L25630` | 0x76 | words `+0x0d`, `+0x0f`, `+0x11` = 0 |
| `L25574` | `L25631` | 0x6b | none |
| `R0626` | `L03042` | 0x86 | bytes `+0x0c`, `+0x0d`, `+0x0e` = 0 |
| `L25576` | `L25632` | 0 | byte `+0x0c` = 0 |
| `L25577` | `L13741` | 0x87 | bytes `+0x0d`, `+0x0e` = 0 |
| `L25578` | `L25633` | 0 | words `+0x0e`, `+0x10` = 0 |
| `L25581` | `L25634` | 0x82 | none |
| `L25582` | `L25635` | 0 | none |
| `L08055`, `L25579`, `L25575`, `L25583`, `L25585` | `L07299`, `L24872`, `L25636`, `L14968`, `L00126` | 0 | none |

  The 21st, `L25637`, is of the base class itself: the head only.
- **Fields left out.** The objects stand in the zero-filled part of the image, so a field that no constructor sets is 0 before the first use. Afterwards it holds the value of the last use, since the object is used again (`SESSION-385`).
- **Unused.** `L24872` is named only by its constructor and its end.
- **Ends.** The 16 routines `L25638` to `L25639` run at the program's end and call `L25485`, which only stores the class table of the base.
- **Lengths.** `L25640` gives 27, `L25641` 5, and `L25642` the sum of two of the record's lengths and 3 (`ANIM-610`).

**Confidence.** High for the constructors and ends. Medium that `L24872` is used by nobody: a computed address is outside the census.

**Unknown.** Nothing the question asks.

**Extends.** `SESSION-385`, `SESSION-411`, `ANIM-610`.

**Amended.** ROM1 RU and EN, High for the listed instructions. The 17 selected wrappers each pass the receiver directly to 521570, which installs L06687. The row at 522060 is reached from a deletion slot. These rows do not imply program exit registration for every class.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27481` | Construct L25633 via L25578. Install L27455 and clear words +e and +10. | call L27482 |
| `L27483` | End via 521570. Deletion caller L25487. | call L27484 |
| `L27485` | End via 521570. Deletion caller L27437. | call L27486 |
| `L27439` | End via 521570. Deletion caller L27438. | call L27487 |
| `L27442` | End via 521570. Deletion caller 522110. | call L27488 |
| `L27444` | End via 521570. Deletion caller L27443. | call L27489 |
| `L27490` | End via 521570. Deletion caller L27457. | call L27491 |
| `L27492` | End via 521570. Deletion caller L27456. | call L27493 |
| `L27494` | End via 521570. Deletion caller 522360. | call L27495 |
| `L27496` | End via 521570. Deletion caller 522420. | call L27497 |
| `L27498` | End via 521570. Deletion caller L27448. | call L27499 |
| `L27450` | End via 521570. Deletion caller L27449. | call L27500 |
| `L27452` | End via 521570. Deletion caller 522660. | call L27501 |
| `L27454` | End via 521570. Deletion caller 522720. | call L27502 |
| `L27503` | End via 521570. Deletion caller L27459. | call L27504 |
| `L27505` | End via 521570. Deletion caller L27462. | call L27506 |
| `L27507` | End via 521570. Deletion caller L27461. | call L27508 |
| `L27509` | End via 521570. Deletion caller 522030. | call L27510 |

### SESSION-451

Windows `q13-*` of `evidence/windows.tsv`; census `q13-callers`; texts `q13-self`, `q13-full`, `q13-high`.

- **Number.** `R0424` collects the numbers 1 to 31 in use by the players of the list. It gives the first free one, from 16 for a human in a network game whose name is not `Self`, and from 1 for everyone else. The number of a player who has left can be given again.
- **None free.** It logs "Warning - no more free scanMask bit's" and gives the counter at the list's `+0x20`, which stands 1 above the highest number given, and counts it on. A number above 32 logs "Warning - player number overflow 32". No join is refused for it.
- **Sight bit.** A human's bit is 1 shifted by the number modulo 16; a computer player has none (`SAV-664`). The numbers 16 to 31 have 16 different bits. The 17th human gets 32 and the bit of number 16, so each would see what the other sees.
- **Same number.** Not through this routine: a number in use from 1 to 31 is skipped, and the counter only grows.
- **Line.** `L25643` stores the number in the line's object at `+0x08`: the player's number at a join (`R0910`), and 9999 at a refusal (`L22316`). There a temporary player with that number receives the text and record 0x0b, so that only this line gets
  them; then the line is closed and the temporary player ended. He is never on the list.

**Confidence.** High for the rule, the warnings, 9999 and the TCP places. Medium for a seventeenth human: no test in the server's admission `R0910` counts players, but no such game was seen.

**Unknown.** How many can enter by DirectPlay: the driver counts the host's own player (`L27942`), and that count is not in the program.

**Amends.** `SAV-664`: the search from 16 is for a name that differs from `Self`, not for one the test finds. **Extends.** `ALM-410`, `ANIM-607`, `HERO-CHARGEN-084`.

**Amended.** EXP-0808 Q15. The playing host talks to his own server through a pair of local ends (`SESSION-472`). The TCP accept `L13593` takes a new line while its own array of 16 has a free place. The admission `R0910` refuses for the name, the demo mark, a second player of one name, one character used twice or too few discs, never for a number of players. DirectPlay gets the limit when it opens the session, before the host makes his own player, so he probably takes one place there (Medium).

## Unread routines of the client, seventh part (EXP-0796)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-455 | ROM1: the screenshot picture class reads no .bmp for a player: no direct call or stored address leads to its second reader or writer (computed call: Medium). The screenshot only makes, writes and destroys a picture. | High / Medium | ● active (branch candidate) | [EXP-0796](../experiments/EXP-0796-unread-n/) |
| SESSION-456 | ROM1 host map search: an .alm whose first record claims a length past some 60 bytes and holds them ends the program, as does an empty one (Medium). A right head with no map record or under two records is passed over with no text. | High / Medium | ● active (branch candidate) | [EXP-0796](../experiments/EXP-0796-unread-n/) |

### SESSION-455

Windows and tables `q6-*` of `evidence/windows.tsv` (plan r6). `SESS-341` settled the first reader; this is the rest of the class with the table `L24628`.

- **Second reader.** The code at `L26220` maps a whole file into memory and holds the texts "Empty bitmap file" and "Invalid bitmap file". It passes the picture to `L26221`. No call and no stored address leads to it.
- **Second writer.** The code at `L26222`, which writes through a mapped file, and `L15533`, which tells the size of the file, have neither.
- **Others without a call.** `L26223`, which would make a picture handle for a window. `L26221` is called only by the second reader.
- **Screenshot.** `R1200` makes an empty 24-bit picture with `L26224`, writes it with the first writer `L24632` and destroys it with `L18237` (`SESSION-401`). It reads nothing.
- **By its class name.** The class has a factory in its record at `L26182`. The record is named in three places, all inside the class's own three small routines.
- So neither text of the second reader can come up. A `.bmp` of the game is read by the picture loaders, which are other code (`SESS-341`).

**Confidence.** High for the direct calls and the stored addresses, counted over the whole image. Medium that nothing reaches the code: a call through a computed address is not excluded.

**Unknown.** Nothing the question asks.

**Amends.** `SESS-341`: the factory has one pointer, `L26219` in the class record; it still has no caller. **Extends.** `SESSION-401`.

### SESSION-456

Windows and tables `q10-*` of `evidence/windows.tsv` (plan r10); exception tables in `evidence/census/trymap.tsv`.

- **Test.** For each `*.alm` the search thread makes a record and reads the head through `R0479`. A head that is not "M7R", a record count below 2, no record of type 0, or a value `+0x70` below 2 gives the answer 0. The record is then deleted and the search goes to the next
  file (`ALM-MAPLIST-310`). Nobody is told.
- **Length first.** The head's reader `R0465` looks at the first 8 bytes, takes the second dword as the head's length and reads that many bytes into 20 bytes on the stack. The length is not tested; only the end of the file limits it. This comes before the test of "M7R".
- **Foreign file.** In a file of another kind the second dword is almost any number. When it and the file both pass some 60 bytes, the read runs over the saved handler and the return address of `R0479`. The routine then goes back to a false address and the program ends.
- **Damaged map.** The same reader takes the head of every record up to type 0, so a false length there does the same.
- **Empty file, or one under 8 bytes.** The look at 8 bytes gives fewer, and the step back by 8 leaves the file. That throws a file exception (`L23869`).
- **A file that cannot be opened.** The opening is not tested, and the first read throws (`SESS-339`).
- **No catch.** The search, the test and the thread's start routine hold no try block around the search (`L22606` has one for its set-up only). An exception there ends the program.
- **Cut inside the first record.** A place past the end throws as well. A file that ends later gives fewer bytes: the row then shows what the memory held.
- **Freed.** A refused record is freed at once, an accepted one with the page. The stream is closed on every way that returns.

**Confidence.** High for the reads without a test, the order and the missing catch. Medium for the end of the program: it is inferred from the overwritten return address and the missing catch, and nothing was run.

**Unknown.** What the player sees at that end. Run: a copy of the EN install with a text file of 1 KB named `a.alm` in the map folder; open Multiplayer, host, the map page. Then the same with an empty file.

**Extends.** `SESS-100`, `ALM-MAPLIST-310`, `MENU-585`, `SESS-339`.

## Unread routines at L26095 to L26096 (EXP-0797)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-460 | ROM1's main window has no frame and stands at 0,0. Its size, 640x480 to 1024x768, comes from a start option, else from the system's registry. Its class name is the framework's; the title starts as `Allods` and then comes from main.txt. | High | ● active (branch candidate) | [EXP-0797](../experiments/EXP-0797-unread-o/) |

### SESSION-460

Windows `q13-*` of `evidence/windows.tsv` (plan r7); text `q13-format`.

- **Size.** The constructor `R0341` looks in the command line for `-800`, then `-1024`, then `-640`. Without any it looks for the first two in the text the start read from the registry value `RESOLUTION` of `HKEY_LOCAL_MACHINE\SOFTWARE\1C\Allods` (`L26225`). Else, and with an unknown text, it is 640x480. The first option
  found wins, wherever it stands in the line.
- **Style.** 0x80000000: a window without frame, title bar or menu, at 0,0. The title is seen only outside the window, in the system's list of windows.
- **Class.** `R2191` makes the name from the form `Afx:%x:%x`, with the program's address in memory and the class style 0x0b, and registers it without an icon, a pointer or a background of its own. The name `CMainWindow` belongs to the program's own type record (`L26226`) and is not known to the system. `L26227` leaves the
  framework's preparation as it is.
- **Title.** `Allods` at the making. After the text files are read the start sets line 150 of `main.txt` (`L03692`).
- **What a player can change.** The size, by an option or the registry value; the title, by `main.txt`. `-window` changes neither: it only leaves out the setting of the mode (`VIDEO-111`).
- **Made.** `L26228` answers the message that the window is made: it calls the framework's part and gives -1 on its failure and 0 otherwise. The list of messages is at `L26229`.
- **Ended.** `L26230` and `L26231` end the window's members, among them the campaign record. `L26232`, `L26233`, `L26234` and `L26235` end single parts.
- **Before the start.** `L26236`, `L26237`, `L26238` make and end the program object; `R2368`, `L26239` one empty text.

**Confidence.** High. The constructor, the maker of the class name, the title and the reads of the registry value were read.

**Unknown.** Nothing the question asks.

The order of the size was settled by `VIDEO-108`; this read agrees with it.

**Extends.** `VIDEO-108`, `SESSION-426`, `SESS-OBJ-001`, `MENU-320`, `VIDEO-111`.

## Unread routines at L06464 to L25849 (EXP-0798)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-465 | ROM1 at its end closes the network in the order of use: ready-made records, connection, client packet store, server packet store. A later end reads the ended connection's state word, set to 0; no use of freed memory was found (Medium). | High / Medium | ● active (branch candidate, amended) | [EXP-0798](../experiments/EXP-0798-unread-p/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| SESSION-466 | ROM1 own TCP/IP: the host sends on its window's thread over a socket that waits, so a client that stops taking data should stall the host's game (Medium: not run). No packet queue or send time limit; a failed send drops the line. | High / Medium | ● active (branch candidate) | [EXP-0798](../experiments/EXP-0798-unread-p/) |
| SESSION-467 | ROM1: a game after a return to the main menu gets a new server object, lists of units, players, structures, sacks and effects, and spells. Of the server's things only the emptied list holder and `Data.bin` tables are seen to stay (Medium). | High / Medium | ● active (branch candidate) | [EXP-0798](../experiments/EXP-0798-unread-p/) |

### SESSION-465

Windows `q1-*` of `evidence/windows.tsv`; tables `q1-table`, `q1-slots`; census `q1-callers`.

- **Order.** The start table `L14049` makes the server's packet store `L00522` (`L25477`), the client's `L00625` (`L25478`), the connection `L12800` (`L25479`) and then the 21 ready-made records (`L25481..L26240`). Each start step enters its end in one list
  (`R1860`, `L26241`). `L26242` walks that list from the last entry to the first, so each thing ends before the things it was built on.
- **Records.** The end of a record stores the address of the base class table and nothing else.
- **Connection.** `L25480` closes the lines through `R1668` while both stores live, takes the closed lines out of its store (`R2085`), frees its buffers and its lock, and sets the state words `+0x04` and `+0xb4` to 0. Its second close `L25596` closes again only if `+0xb4` says it is on; it
  ends Winsock or DirectPlay once, guarded by the mode word 5.
- **Stores.** `L24980` hands the local line `+0x18b4` to the closed queue, empties three queues and deletes two locks. For each closed line it calls `L24961`. That routine reads the word `+0xb4` of the connection, whose object ended before it: the object is fixed memory of the program and the
  word is 0, so nothing is started again. It then asks for the server object at `L00285`, which `R1303` sets to 0 when a session ends.
- **Server tables.** Two fixed objects of the server (`L26243`, `L18987`) and the data tables (`L25152`) end after the network.

**Confidence.** High for the order, the words and the guards. Medium for "no freed memory": the library's ends and an end of the program without `R1303` were not followed.

**Unknown.** Nothing the question asks. The exit code after Quit stays with `SESSION-408`.

**Amends.** `SESSION-408`. **Extends.** `SESSION-405`, `SESSION-420`, `SESSION-450`.

**Amended.** EXP-0810. No fault was found by reading the routines from Quit to the end of the window (`R1322`, `R0805`); Medium (`EXP-0810`).

### SESSION-466

Windows `q8-*` of `evidence/windows.tsv`; census `q8-callers`; the list of imported socket routines `q8-imports`.

- **Send.** `L25467` repeats `send` until every byte is taken. It leaves early only when `send` fails; then the line is closed.
- **The socket waits.** The program imports 14 routines of the socket library by number: 1 to 4, 7, 10, 13, 16, 19, 21, 23, 52, 115 and 116. Number 12 (`ioctlsocket`) and number 101 (`WSAAsyncSelect`), the two that turn waiting off, are not among them. The options set are level 6, option 1.
- **Thread.** The only starter of a thread for the server's steps, `R0456`, has no caller. The steps `R0147` are called from `R0260`, `R0454`, `R0455` and `R0099`, the first three from the idle routine `R0560` of the window. The sender is called in these steps
  (`R0643`, `L02449`, `R2264`). So the host's window, its own game and the packets for every other client wait too.
- **What waits in the program.** `L02447` fills one buffer of the line. `L02449` sends the part in use when it is full or when the step sends out what waits. There is no packet queue and no send time limit; a failed send drops the line. The rest waits in Windows' own buffers.
- **Receiving goes on.** Each line has its own receive thread (`L13592`), so what comes in is still put into the store.

**Confidence.** High for the loop, the imports, the missing caller and the thread. Medium for the standstill: it follows from the rule that a socket waits unless told otherwise, and no run was made. DirectPlay is another path (`ANIM-607`).

**Unknown.** How long a real player holds the host before Windows gives up the connection. Run: `rom.exe`, a playing host and two clients on any network map over TCP/IP; suspend the process of one client in the first minute; read the host's clock and
the second client's picture until the line drops.

**Amends.** `SESSION-448`. **Extends.** `SESSION-377`, `ANIM-607`.

### SESSION-467

Windows `q11-*` of `evidence/windows.tsv`; censuses `q11-callers`, `q11-server`.

| | Mission end `R0826` | Return to the main menu `R1540` |
|---|---|---|
| Server object `L00285` | stays | deleted, address set to 0 (`R1303`) |
| Structures, sacks, effects | lists deleted; `R0512` makes new ones | lists deleted |
| Dead units | list emptied, object stays | list deleted |
| Script, map | deleted, addresses set to 0 | deleted, addresses set to 0 |
| Units on the map | list emptied | list deleted |
| Players | computer players deleted, humans stay | all deleted with the list |
| 28 spell records | stay | deleted |

- **Next game.** `R1304` makes a new server object. Its constructor `R0967` sets the four addresses of lists, script and map to 0. `R0119` clears the table of unit numbers (`R1339`), makes the 28 spells and the lists of units and players. `R0512` makes the other lists and seeds the random
  numbers from the clock.
- **What stays.** The holder `L05906` of the world lists is a fixed object of the program (`L26244`). `L17266` sets its four addresses to 0 and empties its two lists of casters. The tables of `Data.bin` are read once per run (`DAT-RUNTABLE-076`).
- **Player numbers.** The list of players begins with the counter 1. A mission end sets it to 2 outside a hosted game (`R2369`); a hosted game keeps it. The counter only matters when no number from 1 to 31 is free (`SESSION-451`).
- **A start that fails.** `R1304` does not delete the server object when `R0119` gives an error. The next start puts a new one in its place and the old one is lost memory.

**Confidence.** High for the server's objects above. Medium for "only": the client's own tables and the campaign record are other subjects (`MAGIC-972`, `MISSION-261`), and a word outside the server object was not searched for.

**Unknown.** Nothing the question asks.

**Extends.** `UNIT-841`, `DAT-104`, `DAT-RUNTABLE-076`, `SESSION-451`.

## Unread routines at L15031 to L15278 (EXP-0799)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-470 | ROM1: 16 record classes have a fixed length of 1 to 159 bytes; six take it from the record. No sender or reader read compares it with the room. Medium that play cannot pass it, except for goods (SHOP-403: play may, Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-0799](../experiments/EXP-0799-unread-q/) |
| SESSION-471 | ROM1: a second network game of one run starts with new lines, places and byte counters. The serial number, the spare packets and a modem's 10 s drop time stay; so does the old local line of an earlier local game. | High / Medium | ● active (branch candidate) | [EXP-0799](../experiments/EXP-0799-unread-q/) |
| SESSION-472 | ROM1: a campaign opens no network session. Its commands go over two line objects inside the program; the connection object is closed, and pump, send and close test that first and do nothing (Medium after a visit to the network pages). | High / Medium | ● active (branch candidate) | [EXP-0799](../experiments/EXP-0799-unread-q/) |

### SESSION-470

Windows `q1-*` of `evidence/windows.tsv`; censuses `q1-callers-*`, `q1-abs-*`.

Slot `+0x10` of the 22 record classes gives the length of the content, the kind byte included.

| Routine | Bytes | Routine | Bytes |
|---|---|---|---|
| `L25453` | 1 | `L26245` | 9 |
| `L25454` | 3 | `L26246` | 8 |
| `L25455` | 10 | `L26247` | 4 |
| `L25456` | 45 | `L26248` | 19 |
| `L25457` | 159 | `L26249` | 9 |
| `L26250` | 9 | `L26251` | 11 |
| `L26252` | 5 | `L25640` | 27 |
| `L26253` | 5 | `L25641` | 5 |

| Routine | Length from the record | Use |
|---|---|---|
| `L24836` | 2 * byte `+0x12` + 10 | unit lists |
| `L26254` | byte `+0x0e` + 7 | text (`ANIM-609`) |
| `L26255` | dword `+0x0a` + 5 | object `L24872`, used by nobody (`SESSION-450`) |
| `L08059` | 2 * dword `+0x0a` + 5 | object `L07299`, a list of words |
| `L26256` | word `+0x0f` + 10 | goods (`SHOP-403`) |
| `L25642` | dword `+0x0e` + dword `+0x0a` + 3 | changed fields (`ANIM-610`) |

- **Reader of a fixed record.** `L26257` reads the length less 1 behind the kind byte.
- **The long one.** `L07299` has room for 0x20000 bytes, 65,536 words. Its reader `L08061` takes a count of 4 bytes and, when it is above 0, reads twice as many bytes to the object. `L26258` does the same for the unused class. Neither compares the count with the room.
- **Who sends it.** `R1653` (0x38), `L24234` (0x45), `R0619` (0x8a, 0x8c), `R0131` (0x9b), `R0127` (0xb9), `L08064` (0xba, always 17 words), `R1377` and `R1375` (0xbe). None compares its count with the room.
- **What limits the others.** The unit list has a byte count, so at most 520 bytes. Text is cut to its length modulo 256 (`ANIM-609`). For goods see `SHOP-403`. For the changed fields the limit was not read. No record read is a file record.
- **On the way** the record is cut over packets of any number (`SESSION-378`). So the transport refuses no length either.

**Confidence.** High for the lengths, the two readers and the senders. Medium that play cannot pass the room of the word list: the lists of units or cells that an unchanged program builds are far shorter. This does not cover goods: the room is 16384 bytes and goods sold by players have no found limit (`SHOP-403`, Medium).

**Unknown.** What the bytes behind `L26259` hold and what follows when they are overwritten. The value length of `L25642` as its sender builds it was not read.

**Extends.** `SESSION-450`, `SESSION-378`, `ANIM-609`, `ANIM-610`, `SHOP-403`.

**Amended.** `SESSION-497`: the changed fields take at most 66 bytes, 73 with the head, in a room of 1024; the sender's appends agree with the table.

### SESSION-471

Windows `q2-*` of `evidence/windows.tsv`; censuses `q2-callers-*`, `q2-disp-*`, `q2-abs-*`.

- **Made once.** The driver of the host (`L00522`), the driver of the client (`L00625`) and the connection object (`L12800`) are made before the program starts and end with it.
- **Closing.** `R1303` calls `R1668`. For own TCP/IP `L26260` ends each connection through `L23222`: it closes the socket, waits for the thread and puts the line on the list of closed lines (`L25001`). For DirectPlay `L02816` does it through `L25514`, which also empties the two record lists of the place.
- **Lines.** `R2085` then runs the pass of new lines (`L03090`) and the pass of closed lines (`L24990`). The second deletes the line with the packets that wait in it (`L26261`, `L25604`, `L25605`) and its row of byte counters (`L24961`).
- **Places.** At the next start `L24838` (host) or `L25852` (client) ends the arrays at `+0x144` and `+0x148` (`L26262`, `L26263`) and makes them anew.

| Kept | Where | Effect |
|---|---|---|
| spare packets of 2048 bytes | list `+0x44` of the driver | `R2260` takes one and `R2261` resets its counters first; `L02434` gives it back. Freed at the program's end (`L26264`, `L26159`) |
| serial number of joins | `SESSION-430` | the next line gets a number not used before |
| drop time | connection `+0x3c8` | 3000 ms is set only by the constructor (`L26265`); a modem raises it to 10000, nothing lowers it. `-waitforever` stores 0xffffffff (`ANIM-705`), which also stays for a later connection of the run, a hosted one too (inference from the stores; no run) |
| local line of each driver | `+0x18b4` | made by `L03089` at a local start; ended by the next local start or at the program's end (`L24980`) |

- **The old local line.** `R0912` makes the pair of local lines for a campaign and for a host that plays, and not for a network client. A client that played a campaign before still has them. A record sent to all goes over all lines (`R0217`, `L02449`), so to the old one too. There it waits unread. No path was found on which the new game reads it.

**Confidence.** High for the close, the new start and each thing kept. Medium that no reading path exists for the records on the old line: it was not found on the routes read. Medium that the old line's queue grows in play: that a client of a network game sends records to all was not followed.

**Unknown.** The size of that queue. Run: EN original, start a campaign, go back to the menu, join a network game as a client, play a minute and count the packets on the line at `+0x18b4` of `L00522` and `L00625`.

**Extends.** `SESSION-430`, `SESSION-385`, `ANIM-607`.

### SESSION-472

Windows `q2-R0912`, `q2-R1667`, `q2-L24988`, `q3-L25468`, `q2-R1668`; censuses `q2-callers-L24838`, `q2-callers-L03089`, `q2-abs-kind`.

- **Start.** `R0912` looks at the phase byte (`MENU-256`). For 1 (a host that plays) and 2 (a campaign) it makes the two local lines with `L03089` and connects nothing. For the other phases it calls the connecting routine `L24988`.
- **Opening.** A session is opened only by `L24838`, called from `L26266`, `L22605`, `R1665`, `R1666` and `R1667`, and joined only by `L24988`, called from `R0912` and `R1664`. The start `R1667` opens one only when the kind of connection at `L06743` is 2 or 3.
- **The test.** `L26267` answers whether the connection's state `+4` is 1. The pump `L25468`, the two senders `R2264` and `L25597` and the close `R1668` ask it and return at 0.
- So in a campaign no socket and no DirectPlay object is made by the start of the game. The records themselves are the same as in a network game.

**Confidence.** High for the callers and the test. Medium that the state is 0 when a campaign starts after a visit to the network pages: the pages `L17937` and `L24977` call the close, and their paths were not read whole.

**Unknown.** Whether a leftover session can stand open in a campaign. Run: EN original, open the network page, create a session, go back, start a campaign and read the dword `L26268`.

**Extends.** `MENU-256`, `SESSION-385`.

## Unread routines at L25878 to L15278 (EXP-0801)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-480 | ROM1: the number in command 100 is the server's running count of sub-ticks. The same record ends each step; the client keeps it as its clock and takes the time of day from it. It counts no players or logins. | High | ● active (branch candidate) | [EXP-0801](../experiments/EXP-0801-unread-s/) |
| SESSION-481 | ROM1 DirectPlay host: a packet whose sender has left the table of lines is dropped with a warning, before it is stored or confirmed. So a late packet of a gone peer does not reach the next player on that place (Medium). | High / Medium | ● active (branch candidate) | [EXP-0801](../experiments/EXP-0801-unread-s/) |
| SESSION-482 | ROM1: a player who enters a running game is told of all units, bodies below stage 5, structures with their durability, sacks, lasting spells on units and the six that lie on cells; not of shots in flight (Medium) or bursts under way. | High / Medium | ● active (branch candidate) | [EXP-0801](../experiments/EXP-0801-unread-s/) |

### SESSION-480

Windows `q2-*` of `evidence/windows.tsv`; census `q2-c-clock`; table `q2-r-arms`.

- **Counter.** `R0193`, one sub-tick of the server, adds 1 to server `+0x04`. The scheduler `R0147` picks its work by this number modulo 16.
- **Senders.** `L24996` sends command 14 with the server number and then command 100 with the counter. `R1675` sends the same record 100 by itself; ten direct calls lead to it, most of them at the end of a step (`SESSION-378`).
- **Client.** The arm of 100 (`L09477`) stores the number into client `+0x3e0` and does nothing else with it.
- **Use.** `R0532` takes the time of day from the stored number divided by 16. `L02938`, which draws damage numbers, and the main window read it too.

**Confidence.** High: the routine that counts, both senders with their census, the client's arm through its two tables, and a reader were read whole.

**Unknown.** Nothing the question asks.

**Amends.** `SESSION-386`: its Unknown, what server `+0x04` counts and what the client does with command 100. **Extends.** `SESSION-378`.

### SESSION-481

Windows `q4-*` of `evidence/windows.tsv`; census `q4-c-line`.

- **Lookup.** `L10206` takes one packet and looks for the sender's DirectPlay number in a sorted table, a pair of number and line for each open line (`L25602`). Then `L25597` tests that the line's record is marked active.
- **Not found, or not active.** A warning goes to the message line and the packet is dropped.
- **Size.** A packet shorter than 8 bytes or longer than 0x7f0 is dropped with a warning too.
- **End of a line.** `L25514` clears the record's mark, empties both of its queues and moves the later pairs of the table down over the ended one. A line that takes the place later has its own number in the table.
- **One line only.** A program that holds a single line, a client, takes its record without a look at the sender.

**Confidence.** High for the lookup, the tests and the end of a line. Medium for "does not reach the next player": it needs that DirectPlay does not give the number of a gone player to a new one, which is a property of DirectPlay and was not read.

**Unknown.** Nothing else the question asks.

**Amends.** `SESSION-430`: its Unknown on the DirectPlay path. **Extends.** `SESSION-449`, `SESSION-377`.

### SESSION-482

Windows `q9-*` of `evidence/windows.tsv`; census `q9-c-entry`.

- **Order.** `R0131` clears the player's "has seen" bit on units, bodies and sacks and then sends: the relations, his hero, the world (`L03114`), the sacks (`R1016`), the Diary, the spells on cells.
- **Units and bodies.** The world is the list of units whole, then the list of bodies without those at stage 5 and above.
- **Structures.** One record 0x82 each, with owner, cell, kind and durability; 1000 stands for a structure without durability. A ruined one is sent like any other. A structure of kind 0 is left out.
- **Sacks.** One record 0x7a each, with the cell and a size class (`ANIM-436`).
- **Spells on units.** The first state message of a unit to a player ends with one record 0x88 for each lasting effect on it, except kind 0 (`L26269`). The time left is not in it.
- **Spells on cells.** Of the area effects only those with the byte `+0x48` set are sent, as a map of their cells (`R0635`). `R1067` and `R1066` set it when they lay a spell on the map, `R0637` clears it.
- **Not sent.** Shots in flight, and area effects that work by bursts: they send a record at each burst, so the newcomer sees the next one. No sender for shots was found in the entry.

**Confidence.** High for the senders and their tests, read to their ends. Medium for shots: that no part of the entry sends them rests on the calls of `R0131`.

**Unknown.** Nothing the question asks.

**Extends.** `ANIM-436`, `MAGIC-MARK-060`, `MAGIC-MAPLAYER-040`, `ANIM-259`, `SESSION-448`.

## Unread routines at L25859 to L25860 (EXP-0800)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-475 | ROM1 game list: two games with one name are two rows, and Join takes the row chosen, by its number. After a new search the choice goes by name: the last row of that name is chosen, perhaps the other game. | High / Medium | ● active (branch candidate) | [EXP-0800](../experiments/EXP-0800-unread-r/) |
| SESSION-476 | ROM1: 16 more list stream routines of the client read. At least five list kinds would write addresses; for ten the elements were not read. No call of the stream slot from the client was found (computed: Medium). | High / Medium | ● active (branch candidate) | [EXP-0800](../experiments/EXP-0800-unread-r/) |
| SESSION-477 | ROM1 screenshot: the whole visible screen, 24 bits, with the pointer (Medium). It steps by the screen width, not the surface's row length. Ctrl and numpad plus store a picture each frame until Ctrl and numpad minus. | High / Medium | ● active (branch candidate) | [EXP-0800](../experiments/EXP-0800-unread-r/) |

### SESSION-475

Windows `q8-*` of `evidence/windows.tsv` (plans r9, r10).

- **One order.** `L26270` sorts the found games themselves, 0x110 bytes each with name and number. The rows of the list and the lists of players are then made from the sorted games, one for one.
- **Join.** The page stores the number of the chosen row. `L26271` takes the game at that number and gives it to the connection, which joins it by its own number (GUID), not by its name. So the row the player sees chosen is the game he joins.
- **Equal names.** The comparison `L24548` gives 0 for them. The library's sort promises no order among equals, so two equal rows can change places after a search.
- **Search again.** `L24549` keeps the text of the chosen row, fills the list anew and goes through all rows without stopping at the first hit. Each row with the same text becomes the chosen one, so the last stays.
- **Telling them apart.** The row holds the name alone. The second list shows the players of the chosen game and is the only difference on the page.

**Confidence.** High for the rows, the choice and the record taken. Medium for the join by number in the system's library, and for the two rows changing places.

**Unknown.** Nothing the question asks.

**Amends.** `MENU-556`: "the chosen name survives a search" means the last row of that name.

### SESSION-476

Windows `q12-*` of `evidence/windows.tsv` (plans r13, r15); census `evidence/census/slot08.tsv`.

| Routine | One element | What it is |
|---|---|---|
| `L26272` | key of 2 bytes, value of 4 | units and shots of the map view: the value is an address |
| `L26273` | 4 bytes | maps of the host page: addresses |
| `L26274` | 4 bytes | lists of players of the found games: addresses |
| `L26275` | 36 bytes | records that hold a text by its address |
| `L26276` | 76 bytes | records that hold a text and a list by their addresses |
| `L26277` | 4 bytes | lists inside a shot and other things of the map; what an element means was not read |
| `L26278` | key of 2 bytes, value of 4 | cell overlays and burning cells: the value is a number |
| `L26279`, `L26280` | 16 bytes | records copied whole; their fields were not read |
| `L26281` | 8 bytes | records copied whole; their fields were not read |
| `L26282`, `L26283`, `L26284`, `L26285`, `L26286`, `L26287` | 4 bytes | written as they are; what an element means was not read |

- **Form.** Each writes the count and then the elements as they lie in memory, or reads both back. None follows an address. `L26288`, `L26289` and `L26290` move the elements of three of them.
- **Reached.** Each stream routine stands in one class table and has no direct call. 329 calls and jumps go through slot 8 in the whole code. Below L06029 all but one give the object itself as the argument, which is the release of a system object; the one left, `L26291`, hands
  a question for a number from a side mission to its record. Calls with a stream begin at `L26292`. The census marks eight rows below that
  address as "other"; they were told apart by reading.

**Confidence.** High for the bodies and for the census of the slot. Medium that none is reached: a call through a computed table is not excluded. Medium for the owners of the lists named by their tables.

**Unknown.** What the elements of `L26277`, `L26282`, `L26283`, `L26284`, `L26285`, `L26286` and `L26287` mean, numbers or addresses, and whether a field of the records of `L26279`, `L26280` and `L26281` is an address. Read their fillers.

**Amends.** `SESSION-392`: 16 more of its bodies are read.

### SESSION-477

Windows and callers `q13-*` of `evidence/windows.tsv` (plan r14).

- **Source.** `R1200` locks the visible surface `[L01451]` (`R0357`), not the back surface. The poll draws the pointer into the visible surface (`AI-CURSOR-222`), so the pointer is in the file.
- **Part.** Width times height of the chosen screen mode, from the first pixel of the surface. With `-window` that is the upper left part of the display, wherever the window stands.
- **Rows.** The next row is taken at width times 2 bytes. The row length that the system reports (`[L01511]`) is not used. Where a driver has longer rows, the picture is slanted.
- **Colours.** Each pixel is taken as 16 bits and parted by the masks of the surface, read at the start. 5 bits become 8 by shifting, so full white is 248 (252 for a channel of 6 bits). 5-5-5 and 5-6-5 both come out right.
- **File.** Rows from the lowest up, no colour table; the widths 640, 800 and 1024 need no filling at the row's end.
- **A picture each frame.** The second call, `L21686`, stands in the frame routine `R0260`. The idle routine takes that routine when `[frame+0x40c]` is not 0. Ctrl and numpad plus set it (`L22247`), Ctrl and numpad minus clear it (`L22248`). While it runs, one step of the
  game, one paint and one file go together, without the clock. The field `[frame+0xbc]` before the call is the focus: 1 from `L26293`, 0 from `L26294`. In the client of a network game the routine is not taken.

**Confidence.** High for the surface, the part, the step and the two keys as read. Medium for the pointer: whether it is lifted from the surface at that moment was not tested. Medium for the sight of the slant and of `-window`: nothing was run.

**Unknown.** The look of the files. Run: EN original, a mission, Alt+S with the pointer over the map; then Ctrl and numpad plus for one second, Ctrl and numpad minus; count the files and look at the first.

**Amends.** `SESSION-401`: its open question who sets `[frame+0xbc]`, and when the second caller runs. **Extends.** `MENU-058`, `SPR256-144`, `AI-CURSOR-222`, `MENU-236`, `MENU-376`, `SESS-CLOCK-005`, `AI-1365`.

## Unread routines at L06645 to L16114 (EXP-0802)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-485 | ROM1: a packet holds at most 404 step ends, counted in one byte. Play stays far below 256; repeated commands that add a bare step end (0x48; 0x4a for a player with no unit) can pass it, and that client then lags for good (Medium). | High / Medium | ● active (branch candidate) | [EXP-0802](../experiments/EXP-0802-unread-t/) |
| SESSION-486 | ROM1 network: each list that two threads use has a lock: a line's packets, free packets, new and closed lines, connections. Other lists are the main thread's alone. A modem close or a failed thread start can stand still (Medium). | High / Medium | ● active (branch candidate) | [EXP-0802](../experiments/EXP-0802-unread-t/) |

### SESSION-485

Windows `q1-*` of `evidence/windows.tsv`; census `q1-callers`.

- **Count.** The 8th byte of a packet's head counts the ends of steps (`SESSION-378`). `R2215` raises it through `R2244` for record 0x64 only. A record 0x64 is 5 bytes (`ANIM-610`) and a packet holds 2,024, so 404 would fit.
- **Sum.** The reader `L02425` adds the bytes of all waiting packets as a 32-bit number, so many waiting packets do no harm. `L25442` lowers the first count that is not 0 through `L26295`.
- **Client to server.** The client sends its packet right after each step end (`R0611`), so a packet holds one.
- **Server to client.** `R0193` ends one step in each sub-tick and sends the packets. `R1675` writes further step ends without sending; its ten callers answer one event or one command each.
- **Arms that can add 5 bytes only.** Command 0x48 for a player who already has a hero (`L26296`: `R0823` writes nothing). Command 0x4a for a player with no hero and no unit (`L09395`, `R0655`). 256 such step ends in one packet bring the count back to where it was. The other callers were not shown to write other bytes on every path.
- **Effect.** The records stay in order and none is lost. 256 steps fewer are counted than sent, so the client of the player named in the command stops reading that many steps early and stays behind.
- **Line inside the program.** It uses the same packets and the same byte (`L02449`, `L03093`), so the same bound holds.
- **Routines read for this.** Packet and list of packets: `L26297`, `L26298`, `L26299`, `L26300`, `L26301`, `L26302`, `L26303`, `L26304`, `L26305`, `L26306`, `L26307`, `L26308`, `L26309`, `L26310`, `L26311`, `L26312`, `L26295`.

**Confidence.** High for the size, the byte, the sum and the ten callers with their census. Medium for the lag and for "far below": no traffic was counted, and the program's own client was not seen to repeat either command. No claim that these two arms are the only ones.

**Unknown.** Whether a changed client gets 256 commands 0x48 or 0x4a into one sub-tick. Run: `rom.exe` as host, a changed client that repeats 0x48 with its own player number 300 times in one packet, and in a second run 0x4a before it has a hero; compare its clock with the host's.

**Extends.** `SESSION-378`, `ANIM-610`.

### SESSION-486

Windows `q9-*` of `evidence/windows.tsv`; censuses `q9-callers`, `q9-threads`.

| List | Lock | Who |
|---|---|---|
| packets that wait in a line | line `+0x1030` | receive thread adds, main thread reads |
| free packets | driver `+0x78` | both |
| new lines, closed lines | driver `+0x60` | accept or receive thread adds, main thread takes |
| table of connections | network `+0x3b0` | accept thread, DirectPlay thread, main thread |
| open lines, players by line, a line's packet being filled | none | main thread only |

- **Threads.** The accept thread `L13593`, one receive thread `L13592` for each line, one loop `L13597` for DirectPlay. The thread `L13596` answers a request for the count of clients; it reads that one number without a lock. The server's own thread is never started (`AI-702`), so the server's step runs in the main thread (`R0560`).
- **Closing twice (`SESSION-433`).** Its Medium is settled. Test, queueing and clearing of a connection's line run in `L23222` and `L25514`. While threads run they are called under `+0x3b0`; the close of the whole network (`L26260`, `L02816`) first waits for the accept thread or the loop to end, and for each receive thread before its line is queued. The driver's own line is touched by the main thread only.
- **Standstill, modem.** `L24990` holds `+0x60` while `L24961` closes the session, and `L02816` there waits without limit for the DirectPlay loop. If the loop is just then queueing a line it waits for `+0x60`, and neither goes on.
- **Standstill, TCP.** When a receive thread cannot be started, `L13593` closes the place while it holds `+0x3b0`; `L23222` then waits for an event that only that thread would set.
- **Routines read for this.** Lists of lines, packets and connections: `L26313`, `L26314`, `L26315`, `L26316`, `L26317`, `L26318`, `L26319`, `L26320`, `L26321`, `L26322`, `L26323`, `L26324`, `L26325`, `L26326`, `L26327`, `L26328`, `L26329`, `L26330`, `L26331`, `L26332`, `L26333`, `L26334`, `L26335`, `L26336`, `L26337`, `L26338`, `L26339`, `L26340`.

**Confidence.** High for the locks, the threads with their census and the closing. Medium for both standstills: read from the order of the locks, not seen; each needs a rare moment or a refused thread.

**Unknown.** Whether the modem case is ever met. No run can force the moment.

**Amends.** `SESSION-433`: its Medium for two threads at one moment. **Extends.** `SESSION-377`, `AI-702`.

## Unread routines at L25878 to L06030 (EXP-0804)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-495 | ROM1: a host's server and client parts never use a shared record at once: both run in turn on the main thread; five other threads reach no send, reader or record (Medium: indirect calls; server passes nested in client calls). | High / Medium | ● active (branch candidate) | [EXP-0804](../experiments/EXP-0804-unread-v/) |
| SESSION-496 | ROM1: no network record is kept whole through the copy routine of its class. Of 720 calls through slot +4 only 10 hand over no delete argument, none on a record. A slot address first put in a register would not be seen (Medium). | High / Medium | ● active (branch candidate) | [EXP-0804](../experiments/EXP-0804-unread-v/) |
| SESSION-497 | ROM1: the network record of a unit's changed fields holds at most 66 bytes of fields, 73 in all, in a room of 1024. What its sender appends for each of the 32 mask bits agrees with the length table. | High | ● active (branch candidate, amended) | [EXP-0804](../experiments/EXP-0804-unread-v/), [EXP-0806](../experiments/EXP-0806-families-b/) |
| SESSION-498 | ROM1's byte coder, which play leaves off, would not notice that two machines have different tables: the receiver decodes with its own, and only a result above 2024 bytes drops the packet. In play only its start and end run. | High | ● active (branch candidate) | [EXP-0804](../experiments/EXP-0804-unread-v/) |
| SESSION-499 | ROM1: by the code, not run, only a normal end runs the network's end steps. A fatal picture box and an uncaught error exit past them, and so, inferred, does a fault (Medium): the program then tells other players nothing. | High / Medium | ● active (branch candidate) | [EXP-0804](../experiments/EXP-0804-unread-v/) |

### SESSION-495

Windows `q3-*` of `evidence/windows.tsv`; census `evidence/census/threads.tsv`, made by `threads.py`.

- **Main thread.** The idle step `R0560` runs in this order: the server's step (`R0455`, `R0260` or `R0454`, then `R0147`), the server's queue pass `R0192` (at `L03774`), the client's queue pass `R0509` (at `L02962`), and the packet passes of both lines (`R2085`). No part starts before the one in front of it returns.
- **Other threads.** Five entries run: receive over own TCP/IP `L13592`, two that accept (`L13593`, `L13596`), receive over DirectPlay `L13597`, and the map search `L13591`. By direct calls they reach 110 to 232 routines. Neither the send `R0217` nor the reader `L02428` is among them, and none names a record. The thread for a server's loop `R0261` is never started (`SESS-082`).
- **A server pass inside a client call.** `R0192` has six more calls: `L03772`, `L03773`, `L03775`, `L03776`, `L03777` and `L03778`. They stand behind a send of the client that is complete, not in an arm of its message reader (Medium).
- **The records** are made before the program starts and end after it: `L26341`, `L26342`, `L26343`, `L26344`, `L26345`, `L26346`, `L26347`, `L26348`, `L26349`, `L26350`, `L26351`, `L26352`, `L26353`, `L26354`, `L26355`, `L26356`, `L26357`, `L26358`, `L26359`, `L26360`, `L26361`, `L26362`, `L26363`, `L26364`, `L26365`, `L26366`, `L26367`, `L26368` and `L26369` each make one, enter its end or end it. `L26370` ends the text record, `L26371` that of kinds 0x76 to 0x78.

**Confidence.** High for the order and the direct calls. Medium for the threads: 159 to 223 indirect calls of each were counted and not followed. Medium that no nested server pass runs while the client reads a record.

**Unknown.** Nothing the question asks.

**Amends.** `SESSION-385`: its Unknown is answered. **Extends.** `SESS-082`, `SESSION-445`.

### SESSION-496

Windows `q4-*` of `evidence/windows.tsv`; census `evidence/census/slot4.tsv`, made by `slot4.py` over all routines of the function list.

- **Count.** 684 calls hand over the constant 1 (delete). The others hand over a register or another constant, but for 10 without an argument.
- **The ten.** `L26372` and `L26373` are on the mission record (`R1420`), `L08763` on the list of units `[L00240]` and `L08757` on another object of the world, both in the LOAD `R0414`. Six stand in stream routines of the library: `L26374`, `L26375`, `L26376`, `L26377`, `L26378` and `L26379`.
- **The copy routines** of the 22 record classes `L06687` to `L03708` stand in these slots only: `L26380`, `L26381`, `L26382`, `L26383`, `L26384`, `L26385`, `L26386`, `L26387`, `L26388`, `L26389`, `L26390` and `L26391` are their bodies.
- **Not covered:** a record that a routine builds for itself, such as that of `L24994` (`SESSION-385`).
- **Later players.** One who joins later gets records made for him from the world (`SESSION-482`), not kept ones.

**Confidence.** High for the count and the ten objects. Medium for calls whose target stands in a register.

**Unknown.** Nothing the question asks.

**Amends.** `SESSION-411`: its Medium is narrowed to calls through a register.

### SESSION-497

Windows `q5-*` of `evidence/windows.tsv`; table `q5-dw-L26392`; census `q5-callers-R0881`.

- **Table.** `L26392`, bits 0 to 31: 2 2 4 1 1 4 1 0, 2 2 2 1 4 2 2 2, 1 1 1 1 1 1 4 0, 1 1 1 1 1 4 3 12. The sum is 66. `L26393` adds the lengths of the set bits.
- **Sender.** `R0059` appends each field through `R0881` (one byte), `R2231` (two) or `L03694` (four). These add to the length at `+0x0a` and set the bit. Bit 29 is four single bytes, bit 30 three. Bit 31, the name, is always 12 bytes; its last is 0.
- **Not sent here.** Bits 7 and 23 have length 0. The sender takes them out of the mask and sends worn things and the pack by records of their own. Bits 30 and 31 are dropped when there is nothing to tell.
- **Head.** The mask takes one to four bytes (`L26394`). The length is 3 + mask bytes + field bytes (`L25642`), so 73 at most.
- **Room.** The object has 0x418 bytes (`L26395`), the fields begin at `+0x18`: 1024 bytes are free.
- **Receiver.** It takes the mask, computes the length from the same table and reads that many bytes. The counted records' senders `L26396`, `L26397` and `L26398` take their length from the record (`SESSION-470`, `SHOP-403`).

**Confidence.** High: the sender and the table were compared bit by bit.

**Unknown.** Nothing the question asks.

**Amends.** `SESSION-470`: the length of this record is settled. **Extends.** `UNIT-802`.

**Amended.** ROM1 RU and EN, High for the listed instructions. L26394 compares the unsigned mask at +14 against successive powers of 256 and stores width at +e. The four targets in L27511 lead to distinct code stores.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L03709` | Set +9 from mask width. Send one byte at +9, width plus two at +12, then the +a count at +18 through L02447. | pointer L27512 |

### SESSION-498

Windows `q6-*` of `evidence/windows.tsv`; census `q6-callers-L26399`.

- **What runs in play.** The making of a driver (`L24979`) sets the roots of two code trees to 0 (`L26400`). Its end (`L24980`) frees them (`L26401`, `L26402`, `L26403`), and there is nothing to free. The coder `L26399` and the decoder `L26404` are called only when a line's mode or a packet's mark is not 0 (`L02449`, `L03093`), and it is 0 (`SESSION-373`).
- **What a coded packet carries:** the mark (1 or 2) and the exact number of coded bits. No number of the table and no check sum of the content was found in the two routines.
- **Other table.** `L25851` walks the receiver's own tree for that number of bits. It gives other bytes, perhaps another count of them. Up to 2024 bytes the packet is taken as good. Above that `L03093` writes an error line and drops it.
- **Mode 1** only counts the bytes of each value (`L26405`) and sends them plain.
- **Behind the setter `L24981`**, which has no caller: the counts at 0 (`L26406`), reading a table (`L26407`), order and tree (`L26408`, `L26409`), codes (`L26410`), writing a table (`L26411`, by `L24982`), and the two error handlers `L26412` and `L26413`. A table file under 1024 bytes raises a stream error. `L26414` rounds bits up to bytes.

**Confidence.** High for the bodies.

**Unknown.** Nothing the question asks.

**Extends.** `SESSION-373`, `ANIM-608`, `ANIM-700`.

### SESSION-499

Windows `q11-*` of `evidence/windows.tsv`; censuses `q11-callers-*`.

| End | Way | End steps |
|---|---|---|
| menu, close button, Alt+F4 | `0x10`, `R1322`, `R1283`, return of the main routine, `L26415` | all |
| fatal box: a picture (`SESS-339`), no DirectDraw or display (`L24613`, `L26416`), a failed start (`R1382`) | `R0754` or `L16707`, then `L17420` with code 3 | none |
| an uncaught error of the program | `L22304`, `L22330`, `L16707` | none |
| a fault, for example a read at address 0 | `L22304` hands it on to the system | none |

- **The list.** The end steps stand in one list. `L26242` walks it only when its second argument is 0. `L26415` hands over 0, `L17420` 1.
- **What stands in it for the network:** the ends of the server's line store `L26417`, of the client's `L26418` and of the connection `L26419` (`L25480`), entered by `L26420`, `L26421` and `L26422`; `L26423` makes the connection. Each has no other caller. The two fixed objects of the server are entered by `L26424` and `L26425`.
- **The game's own step** `R1283`, which ends the mission, is not on the hard ways either.
- **Other players.** Windows closes the sockets of a dead process, so they should see a lost line, as with any broken connection (Medium).

**Confidence.** High for the first three rows. Medium for the last: whether an older handler was set at the start was not read. No run.

**Unknown.** How soon the others see it over DirectPlay. Run: two EN originals over DirectPlay, end one by the Task Manager, count the seconds until the other shows the message.

**Extends.** `SESSION-465`, `SESSION-408`, `SESS-339`, `MENU-318`.

## Static object registration

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-505 | Nine ROM1 stubs pass distinct addresses to R1860. Three supplied initializers name the same objects as their respective registered targets. One registered target returns immediately. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### SESSION-505

Nine entry pointers from L27513 and L27514 through L27515 (excluding L27516) lead to call and jump pairs. The registration helper R1860 passes the target to L26241, whose success path stores it and advances the cursor at L27517 by four.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27518` | Register 463020, which passes L07285 to L26428. | jump L27519 |
| `L27520` | Initialize L12950 via 571843 with 10 decimal. | call 468040 |
| `L27521` | Register 468070, which passes L12950 to L27522. | jump 468045 |
| `L27523` | Initialize L13533 via 572871. | call L27524 |
| `L27525` | Register L27526, which passes L13533 to R1687. | jump L27527 |
| `L27528` | Register 468130, which passes L06232 to R1687. | jump 468105 |
| `L27529` | Initialize L26426 via L12087. | call 468140 |
| `L27530` | Register 468170, which passes L26426 to R2040. | jump 468145 |
| `L27531` | Register L27532, which passes L04790 to L27533. | jump 468185 |
| `L27534` | Register L27535, whose first block tests the pointer at L27536. | jump L27537 |
| `L27538` | Register 468240, which passes L06413 to L27539. | jump 468215 |
| `L27540` | Register L27541, an immediate return. | jump 468255 |

**Unknown.** Which registrations succeed, subsequent branches at L27535 and runtime order.

## Packet buffer assignment

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-507 | The ROM1 call at L27542 copies from source +8 to destination +8 with a length of source [+0x7f8] plus eight, then assigns four explicit dwords. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### SESSION-507

The third argument of R0544 is a length. Its overlap test adds it to the source address. The aligned forward path uses the quotient by four as its dword count.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L14600` | Use L26299 for length and L26298 for both addresses. Call R0544, copy +7f8,+7fc,+0,+4 in order. Return 1. | call L27542 |

**Unknown.** The largest actual packet and which connections take this branch.

## Receiver and field access

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-508 | Four ROM1 accessors return the receiver itself. The listed field readers instead return one dword, subtract one, or follow a nullable object pointer. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### SESSION-508

Four ROM1 accessors return the receiver itself. The listed field readers instead return one dword, subtract one, or follow a nullable object pointer.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27543` | Return the receiver unchanged. | call L27544 |
| `L27545` | Return the receiver unchanged. | call L27546 |
| `L27547` | Return the receiver unchanged. | call L27548 |
| `L27549` | Read dword +8. | call L27550 |
| `L27551` | Return the receiver unchanged. | call L27552 |
| `L27553` | Read dword +8. | call L27554 |
| `L27555` | Read dword +8. | call L27556 |
| `L27557` | Read dword +8. | call L27558 |
| `L27559` | Read dword +8. | call L27560 |
| `L27561` | Read dword +8. | call L27562 |
| `L27563` | Read dword +8. | call L13857 |
| `L27564` | Read +9c. For null return zero, otherwise call L27565 on that object. | call L27566 |
| `L27565` | Return dword +94. | call L27567 |
| `L27568` | Read dword +8. | call L27569 |
| `L27570` | Read +8 and subtract one. | call L27571 |
| `L27572` | Read first dword. | call L27573 |
| `L27574` | Read dword +4. | call L27575 |
| `L27576` | Read dword +c. | call 512095 |

**Unknown.** Field meanings outside these call paths. Equal offsets do not establish equal classes.

## Number table storage

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-509 | Six ROM1 number table deletion slots call different end routines, then free the object through 401960 on flag bit 0. Bucket storage, chain walks and pool storage have separate cleanup steps. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### SESSION-509

Six ROM1 number table deletion slots call different end routines, then free the object through 401960 on flag bit 0. Bucket storage, chain walks and pool storage have separate cleanup steps.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27577` | Separate reset from R0420. Free old +4 if present. Allocate and clear count dwords only on request, always write count +8. | call L27578 |
| `L27579` | Restore L27580 through L25952, clear via L25953, end via 401940. Test outer bit 0. | pointer L27581 |
| `L27582` | Restore L27583 through L26678, clear via L27584, end via 401940. Test outer bit 0. | pointer L27585 |
| `L27586` | Restore L27587 through L26680, clear via L26689, end via 401940. Test outer bit 0. | pointer L27588 |
| `L27589` | Restore L27590 through L25955, clear via L25956, end via 401940. Test outer bit 0. | pointer L27591 |
| `L27592` | Restore L27593 through L26682, clear via L26690, end via 401940. Test outer bit 0. | pointer L27594 |
| `L27595` | Restore L27596 through L26686, clear via L26692, end via 401940. Test outer bit 0. | pointer L27597 |
| `L27584` | For table L27583 walk +8 buckets at +4, call L16662 on node+c then L25307 on node+8. Free +4. Clear +4,+c,+10. Pass +14 to R1355, clear +14. | call L27598 |

**Unknown.** The per-node work of the five other clear targets.

## Unread routines at L25865 to L25866 (EXP-0803)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-490 | ROM1: of six tables made at the start, titles, item names, help and picture paths never change. The objectives text and the two unit lists of the global map change, but nothing of a former game was found to be shown (Medium). | High / Medium | ● active (branch candidate) | [EXP-0803](../experiments/EXP-0803-unread-u/) |
| SESSION-491 | ROM1 Available games: the players of every found game are asked for once, at the end of a search, and kept. Another chosen game shows its kept list; who joins or leaves later appears only after a new search. | High / Medium | ● active (branch candidate, amended) | [EXP-0803](../experiments/EXP-0803-unread-u/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| SESSION-492 | ROM1 screenshot: a written picture, or a failed writing, leaves no memory; a file that cannot be opened loses three bytes per pixel. If the memory is refused, the copy writes to address 0 and no file is made (as seen: Medium). | High / Medium | ● active (branch candidate) | [EXP-0803](../experiments/EXP-0803-unread-u/) |
| SESSION-493 | ROM1 console, last line: "monsters" counts living units, heroes too; corpses and sacks stand apart. "cpu" is ms of 16 world steps / 10, a per cent at 16 steps a second. Painted every 16 steps while the window has the focus (Medium). | High / Medium | ● active (branch candidate) | [EXP-0803](../experiments/EXP-0803-unread-u/) |
| SESSION-494 | ROM1 diplomacy makes its rows anew at each opening. When the host is lost the client deletes every player; when the host ends a map the humans stay, being still in the session (High). A new session shows only its own players (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-0803](../experiments/EXP-0803-unread-u/), [EXP-0808](../experiments/EXP-0808-gaps-town/) |

### SESSION-490

Windows and tables `q4-*` of `evidence/windows.tsv` (plans r2, r7).

| Table | Filled | Read | A second game |
|---|---|---|---|
| `L12950` titles of music | start, `L25032` | Sound Options `L06329` | same |
| `L04790` item names | start, `R0988` | item texts | same |
| `L06232` help text | start | help sheet | same |
| `L26426` 16 picture paths | start, `R0616` | dressed units | same |
| `L13533` text of the objectives | each campaign mission entry, `R0099` | objectives sheet | new text |
| `L07285` two lists of units (`L13700`) | `R1373`, `R0746` | inn, school, shop, global map | made anew |

- **Objectives.** The entry reads the text only in a campaign (mode `+0x6bc` = 2). A missing file gives the fixed text "No objectives available. Do what you want." In a network game the old text stays in memory. The mission menu `R0362` switches the
  row of the objectives off when the mode is not 2, and this row is the only sender of the message found.
- **Lists of units.** They hold addresses of the party's and the hired units. The opening of the global map (`R1409`) empties both and fills the first. The inn, the school and the shop fill
  the first again at their entry (census `q4-fill`: five calls of `R1373`), the inn also the second (`R0746`, one call). The other uses are in the school's own routines, after its entry, and in `L24671`, which takes only the number of entries. `L26427` and `L26428` free the lists at the end of the program.

**Confidence.** High for the fills and the readers named: every direct use of the six addresses was listed (`q4-strings` to `q4-map`). Medium for "nothing shown": a use through a kept address is not in such a list.

**Unknown.** Tip texts and other records of the global map were not traced; the settings objects (`MENU-389`) are outside the six tables.

**Extends.** `TEXT-344`, `ITEM-DISPNAME-036`, `MENU-ITEM-011`, `SHOP-214`.

### SESSION-491

Windows and tables `q7-*` of `evidence/windows.tsv` (plans r4, r7).

- **Search.** `L24546` searches and calls `L26270`. That routine frees the former lists, sorts the games and asks for the players of each game (`R1607`); it makes one list of names per game. This is its only caller, and the only call of `R1607`.
- **Choice.** The arm of 0x46d in `L17937` stores the row and calls `L26429`, which shows the kept list of that row and its number of names. It asks nobody.
- **When a search runs.** At the opening of the page, which posts 0x450 (`L17959`), and at the button that sends the same message. These are the only two places in the page's code with that number.
- **No game found.** Both lists are empty.
- **Join** takes the chosen game's record and frees the lists of players. A game that has ended since the search stays in the list and can be chosen.

**Confidence.** High: the two routines were read whole and their callers counted.

**Extends.** `MENU-556`, `SESSION-475` (the same sorted games and the same lists).

**Amended.** EXP-0810. Join on a game that has ended: `L02815` fails to open it and `R0912` shows a box with "Unknown Error." (EN, `text/main.txt` line 154; RU the same sentence). After its Ok `R1323` closes the connection record and posts 0x41d, whose arm for a client opens the page Select Connection (0x452). The list of games is not shown again until the player goes through that page. High for the route after the refusal, Medium that the network library refuses.

### SESSION-492

Windows `q9-*` of `evidence/windows.tsv` (plan r5).

- **Memory of one picture.** A head of 40 bytes (`L26224`) and the pixels, width times height times 3, asked for by `R1200` itself (`R0722`).
- **Ordinary end.** `R1200` frees the pixels after the writing and closes the file; `L18237` calls `L26430`, which frees the head. No palette and no mapped file exists here (`L26431`, `L26432`, `L26433`). Any number of pictures leaves nothing.
- **Failed writing.** The writer catches the error (`SESSION-401`), so the same end follows.
- **Failed opening.** The error leaves `R1200`. Its clean-up (`L26434`) ends the picture object, and this frees the head only: the field that says "the pixels are mine" (`+0x1c`) is 0. The pixels stay until the program ends, 921,600 bytes at
  640 by 480.
- **Refused memory.** The answer of `R0722` is not tested. The screen is locked and the first pixel goes to address 0, an access error. The name's number has gone up already; the file is not yet opened, so none is made.

**Confidence.** High for the requests, the releases and the missing test. Medium for what is seen after the access error: nothing was run.

**Unknown.** Nothing the question asks.

**Extends.** `SESSION-401`, `SESSION-455`, `SESSION-477`.

### SESSION-493

Windows and tables `q10-*` of `evidence/windows.tsv` (plans r5, r7, r8). Paint `R1277`; the line is row 66 of `patch.txt`.

| Word | What is counted |
|---|---|
| players | human players (`L24998`, `SESSION-387`) |
| monsters | the list of all actors on the map, `[L00240]` (`R0197`, `R1369`): the computer's units, the heroes and all other units of the players (`AI-1470`) |
| buildings | the first list of the world object `[server+0x14]` (`L26435`, `L26436`) |
| corpses | the list of the dead, `+0x0c` (`R0197`) |
| sacks | the list of sacks on the ground, `+0x08` (`L26437`, `L26438`) |
| cpu | server `+0x15c` / 10 |
| cpu avg | server `+0x164` / `+0x168` / 10 |
| map | the name of the chosen map, main window `+0x6b4` |

- **Time.** `R0147` measures each world step with the system's clock in ms and adds the times of 16 steps. The sum becomes the present value; it is also added to a total, and the number of such groups goes up. Paint and network work outside the step
  are not in it.
- **Per cent.** 16 steps last about one second at the ordinary speed (`ANIM-280`), so ms / 10 is a per cent there. At a faster pace the number is too small, at a slower one too large.
- **Average.** Since the server object was made (`R0512` sets the four fields to 0), not over a last minute.
- **Items in a sack** are not counted; a sack is one.
- **Drawing.** The loop of a server without a player, `R0455`, paints the panel in one of 16 steps, when the step number is 1, the focus mark `+0xbc` is set (`SESSION-477`) and the panel object `+0x39c`
  exists.

**Confidence.** High for the lists and the arithmetic. Medium for the drawing: a paint asked for by the system was not searched for, and the focus reading of `+0xbc` is that of `SESSION-477`.

**Unknown.** Whether outposts stand in the list of buildings.

**Extends.** `SESSION-400`, `SESSION-387`, `SESSION-477`.

### SESSION-494

Windows and tables `q11-*` of `evidence/windows.tsv` (plans r5, r8).

- **The list.** It belongs to the main window (`+0x334`) and lives as long as the program. `L24228` frees the old rows and makes one for each present human player, with a copy of the name and three flags (`L24918`). It has four callers: the opening of
  the window (`L26439`) and three messages in play (`MENU-586`).
- **End of a game.** No routine empties the list then. The rows of the last making stay in memory. `L26440`, which frees them all (one row: `L26441`), has one caller, the end of the main window `L26231`.
- **No old row on the screen.** The window is made only right after the rows, in the same arm.
- **The players themselves.** `R1301` clears the map view. With 1 it deletes every player; the end of a mission, `R1283`, and most other callers pass 1. `R1283` makes the call only when the client's line
  has data or a neighbour (`L06708`) and the mode is not 3 (`MISSION-LOAD-060`). With 0 only the computer's players go: so in the arm at `L26442` for a network client
  and in one case of the arm at `L26443`.
- **Relations.** They lie in the player's own record and go with it; a new game brings its own.

**Confidence.** High for the list, its callers, the two ways of `R1301` and the arms named. Medium that no other way out of a session keeps old players: indirect calls were not searched.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-586`, `MENU-680` (the list widget of the window; it agrees), `AI-1611`, `MISSION-LOAD-060`.

**Amended.** EXP-0808 Q17. The arm `L26442`, which passes 0 and keeps the humans, answers message 0x45d. The client posts it for record 0xb8 (`L27943`), which the server sends to all at the end of its map (`L27944`). The line stays open and the client goes to the page of maps, so the players kept are those of the same session. A lost host is found by the poll `R0640` and by records 0x0b, 0x97 and 0xaf; all post 0x45c. Its arm deletes every player (`L27945` passes 1), closes the line (`R1303`) and shows the list of games.

## Connection page cleanup

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-501 | In ROM1, one of four connection page pairs runs an array destructor at +0x80 and the other three forward directly to base cleanup. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### SESSION-501

Each wrapper has slot +0x4 and gates 401960 on bit 0. The constructor at L27092 installs L24554.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27599 | Run L27384, then 401960 on self if bit 0 | 0 | 598588+0x4 |
| L27384 | Run 449540 on +0x80 then L25233 on page | 1 (L27599) | - |
| L27600 | Run 448050, then 401960 on self if bit 0 | 0 | 598610+0x4 |
| L27601 | Forward receiver to L25233 | 1 (448020) | - |
| L27602 | Run 448280, then 401960 on self if bit 0 | 0 | 598728+0x4 |
| L27603 | Forward receiver to L25233 | 1 (448250) | - |
| L27604 | Run L27605, then 401960 on self if bit 0 | 0 | L24554+0x4 |
| L27605 | Forward receiver to L27242 | 1 (L27604) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** The first cleanup adjusts the receiver by 0x80 and restores it for the second call. The other bodies each have a single call.

**Unknown.** Whether each page has a live instance.

## Map selection controls

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-502 | In ROM1, the builder at L06389 calls four constructors. One copies a parameter to +0x94 and two initialize embedded objects there. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### SESSION-502

The map view key slot and list constructors use different bases. Deletion wrappers call the paired cleanup before the low-bit test.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27606 | 598840 slot +0x6c passes one argument to R0818 | 0 | 598840+0x6c |
| L27607 | Run L26014, then 401960 on self if bit 0 | 0 | 598840+0x4 |
| L27608 | Call R0762, store argument 11 at +0x94, install L11178 | 1 (L06389) | - |
| L27609 | Run 448510, then 401960 on self if bit 0 | 0 | L11178+0x4 |
| L27610 | Forward receiver to 448200 | 1 (L27609) | - |
| L27611 | Call R1183 then L27612 at +0x94, install 598958 | 1 (L06389) | - |
| L27613 | Run L27614, then 401960 on self if bit 0 | 0 | 598958+0x4 |
| L27615 | Call R1183 then L27612 at +0x94, install L27616 | 1 (L06389) | - |
| L27617 | Run L27618, then 401960 on self if bit 0 | 0 | L27616+0x4 |
| L27619 | Call L21331, install L27114 | 1 (L06389) | - |
| L27620 | Run 448830, then 401960 on self if bit 0 | 0 | L27114+0x4 |
| L27621 | Forward receiver to 448850 | 1 (448800) | - |
| L27622 | Return +0x8 to caller R0526 | 1 (R0526) | - |
| L27623 | Return +0x4 through result of R1877 | 2 (L18001) | - |
| L27624 | Call slot +0x24 with zero on object from +0x4 | 4 (L23366) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** The four direct sites share a caller. The installed tables contain the corresponding deletion wrappers.

**Unknown.** Dynamic objects behind the last indirect call.

## Cleanup forwarding

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-503 | In ROM1, the two direct sites for L27625 found in the registered listings reach the same head removal through a tail transfer. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### SESSION-503

The target obtains the head location through L27626, calls L25847 if the head member +0x4 is nonnull, then replaces the head with its link.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27625 | Transfer to 574782 from sites in L24981 and L24982 | 2 (L24981) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** The target stores the old head’s first dword into the head location. The site count covers registered listing starts only.

**Unknown.** The node payload and indirect callers.

## List capacity

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESSION-504 | In ROM1, two four-byte array resizers separate stored length and capacity. Shrinking to a positive count keeps storage while a zero request releases it. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### SESSION-504

The resizers keep data at +0x4, count at +0x8, capacity at +0xc and increment at +0x10. An increment argument of −1 preserves the field. Reallocation takes the larger of request and capacity plus increment, defaulting to count/8 clamped to 4..1024 for zero increment.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27627 | Request 0x14 bytes via R1147, store L27628 result or null at offset zero | 1 (471790) | - |
| L27629 | Request size zero and increment −1 via R0728 | 6 (L26270) | - |
| L27630 | Resize with walk L27383 and fill L27631 | 3 (L26270) | - |
| L27632 | Request size zero and increment −1 via L27630 | 3 (441742) | - |
| L27383 | Advance by four per element without dereference | 3 (L27630) | - |
| L27631 | Zero 4n bytes then call R2253 per slot | 3 (L27630) | - |
| L27633 | Resize with walk L27387 and fill L27634 | 2 (449790) | - |
| L27387 | Advance by four without dereference | 3 (449710) | - |
| L27396 | Advance by four without dereference for L27394 | 3 (L27394) | - |
| L27634 | Zero 4n bytes then call R2253 per slot | 3 (L27633) | - |
| L27635 | Same fill for caller L01356 | 3 (L01356) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** The copy sizes use four times the old count. The three walks change local pointers only. Helper R2253 returns its second argument.

**Unknown.** Which indices callers retain across reallocations.

## The end of the campaign in play (EXP-0820)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-551 | ROM1, EN, victory by typed code: after mission 150 come film m150, the credits (83 s), the hall of fame, which waits, and on Enter the main menu; no Victory panel. One run; the film ran whole (40 s) only in another. | High / Medium | ● active (branch candidate) | [EXP-0820](../experiments/EXP-0820-rom1-runs-10/EXP-0820.md) |

### SESS-551

Tables `evidence/runs/q2-end.tsv`, `q2-map.tsv`; readings `evidence/runs/readings.md`, "The end of the campaign". No memory was written in the run of the credits; the missions were won by the program's own victory code.

| Part | Length | Music | Ends by |
|---|---|---|---|
| film `m150`, straight from the mission | 40.0 s, seen to its end in one run | its own sound | itself; a click cut it in the other run |
| credits | 82.8 s | `music\inn_ssi.wav`, begun once | itself |
| hall of fame, with the hero's row when he has a place | waits, 83 s seen | none new | Enter |
| main menu | | `music\menu.wav` | |

- After the main menu opened, the mission word was 10 and the LastMission word 0.
- The credits come only when the LastMission word `campaign+0x664` is not 0 and the mission number divides by 10 (`L12196..L13770`). The word is 1 only in the record `Mission150` of `scenario.res`. The record reader
  `R1297` stores it, and its one direct call is `L16603`, the step to the next chapter. The step was seen after mission 140: the word was then 1.
- **With the word 0** the same victory shows the film and then the world map with its music, no credits. Seen once, after the LOAD of a save made in mission 150 that had been entered with a written mission word. The map then took
  no click on two places and no Escape for a minute. A LOAD does not lose the word: the SAVE holds it (`+0x11c`) and the reader stores it raw (`SAV-1330`, `SAV-1335`; Medium: as read and composed, not run).
- No Victory panel is shown after the last mission (`MENU-388`, `SAV-1336`).
- "The film ends by itself, then the credits come" is composed from two runs: one saw the film end alone, the other the credits after a film cut by a click (Medium).

**Confidence.** High for the order of the parts: `SESS-260`, `SAV-1336` and the end arm read, and one run. Medium for the lengths: one run each.

**Unknown.** None for the word (`SAV-1330`, `SAV-1335`, as read and not run). A LOAD of a SAVE made in an orderly chapter 150 was not run.

**Extends.** `SESS-260`, `SAV-1330`, `SAV-1335`, `SAV-1336`, `MENU-388`, `FAME-030`.

## The unlimited game loop (EXP-0827)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-556 | ROM1: only Ctrl with keypad plus sets the unlimited loop, only Ctrl with keypad minus clears it. In the campaign, bare keypad plus and minus then change the stored speed, not the pace. No reset by a mission end or a load was found (Medium). | High / Medium | ● active (branch candidate) | [EXP-0827](../experiments/EXP-0827-loose-questions/) |

### SESS-556

Sources: `rom.exe` (one image, EN = RU).

- **Writers of `campaign+0x40c`.** The constructor stores 0 (`L22246`); the game window key handler `R0231` stores 1 on keypad `+` (`0x6b`) with Ctrl held (`L22247`) and 0 on keypad `-` (`0x6d`) with Ctrl held (`L22248`). Neither key arm with Ctrl tests the session mode or the screen word.
- **Reader.** One: the idle routine (`L28127`). It runs `R0260` (one step per idle call, no deadline) when the word is set, else `R0454`. The mode-3 branch to `R0455` returns before the test.
- **Keys without Ctrl.** In session mode 2 with screen word 1, `+` and `-` pass the stored index `+0x3f4` plus or minus 1 to `R0559` and put the line of that rate on the message line for 2000 (`L28128..L28129`, `L28130..L06271`). They do not test or write `+0x40c`. `R0260` reads neither `+0x3f4` nor `+0x3f0`, so the pace stays unlimited; the last index set applies when Ctrl with `-` returns to the paced loop. In modes 0 and 1 the bare keys do nothing (mode names: `MENU-256`, Medium).
- **Ctrl with `-`** also stores the time in `+0x3fc` and zeroes `+0x3e4` and `+0x400`.
- **Main-row keys.** `0xbb` and `0xbd` have no arm in this handler.

**Confidence.** High for the writers, the reader and the two bare-key arms: a linear decode of `.text` for displacements `0x409..0x40f` and address arithmetic on `0x40c`, and a byte scan. Medium that the word survives a mission change and a load: a block copy or fill over the whole object would not name the displacement, and none was searched.

**Unknown.** The rate the unlimited loop reaches on a given machine.

**Extends.** `AI-KEY-125`, `AI-1365`, `SESS-CLOCK-005`, `SESS-IDLE-007`.

## Errands of the tavern and a player who leaves (EXP-0830)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| SESS-572 | First game: an errand of the tavern does not end when a network player leaves. The program's own campaign record keeps errands and the departure writes none. No way for a network player to take one was found (Medium). | High / Medium | ✔ promoted (branch candidate) | [EXP-0830](../experiments/EXP-0830-leaves-price/EXP-0830.md) |

### SESS-572

Windows of question 2 in `windows.tsv`, messages in `census.tsv`.

- **Who holds an errand.** The campaign record at `frame+0x548` of the program itself: the offers, the errands taken, the finished ones, the documents and the marks on the world map. No Player, unit, tavern object or World holds one. None of the 117 runtime classes the program registers is a quest.
- **Who takes one.** `R0785` has five calls: the inn's button (`L10211`), a click on the world map (`L12193`), the end of a campaign map (`L12194`), the entry of the school (`L03633`) and of the shop (`L03632`).
- **The way to the inn.** The inn opens by message 0x42b, posted twice, both in the click routine of the town square (`L28147`, `L28148`), and its arm asks for the screen word 0, the town. The town opens by 0x42e. Its eight posts are the leaves of the inn, the shop and the school, the LOAD of a town save (`L14115`) and the close of a dialog at `frame+0x118` that no found routine makes (`SHOP-203`). The leave of a shop over a map posts nothing. The world map, the other way home, opens from the town's gate and from the end of a map in the campaign alone (`R1317`, two calls; `frame+0x6bc` is 2 there, 0, 1 or 3 in a network game, `MENU-256`).
- **The shop** does open over a network map, and its entry takes the first shop errand with no test of the mode. The list is empty then: each opening of the main menu resets the record to mission 10 (`R0757`), and in both editions only missions 30, 90, 110 and 130 offer a shop errand.

| The player's part ends by | Way | Errands and their targets |
|---|---|---|
| his menu, a closed program or a lost line | `L24990`, `L24961`, `L09306`: a stamp and the export of the hero; the pass `R1132` and message 0x97 follow | nothing is read or written |
| the saving place, in the own TCP/IP mode | the same stamp | nothing |
| a removal by the host | `L25007` to `L09306`; no call, jump or stored address leads to `L25007` | - |
| the end or loss of the host | the client leaves for a menu page; the World ends with the host | the menu resets the client's own record |
| the hero's death | he stays in the session (`MENU-564`) | nothing |

- The units of the map, its script and its marks stay in the World. Only the units of the leaver go (`UNIT-765`).
- The mark `+0x3d` that lets the pass take a Player is set at every join into a map (`L07359`) and cleared at the mission's end (`L07388`). `SESSION-388` left that open.

**Confidence.** High for the holder, for the stores of the departure and for the calls and messages listed. Medium that no route leads a network player to the inn: a message number made at run time is outside the search. Medium that a map's own inn gives no quest: that rests on `TAVERN-046`, `TAVERN-047` and `TAVERN-049`.

**Unknown.** A quest at a map's inn. The run is `TAVERN-047`'s: a hosted session on `Cross.ALM`, a hero walks to an inn and clicks it.

**Extends.** `TAVERN-046`, `TAVERN-047`, `TAVERN-049`, `MISSION-241`, `REG-SCN-064`, `SESSION-388`, `SHOP-203`, `UNIT-765`.
