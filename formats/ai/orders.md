# Orders, formation and execution

[Reference](format.md)

## Pursuit after a stale route end

The invocation completing a crossing clears movement progress at the centre;
it does not redispatch pending pursuit within that call. The next actor call
can test live reach and facing, then run pursuit with the execution target and
stop distance. Planning reads the target's current packed cell, route counts,
target cache and refresh counters. Requested cell, resolved endpoint and cached
target cell are separate fields; `mover+0x94` and `+0x96` are search snapshots.
— AI-743

An endpoint/cache equality branch clears cached target identity and returns
without stepping; the following admitted call forces replanning. After arrival
at t, successful replanning with matching facing can start a crossing at t+1,
or t+2 when that early return occurs at t+1. A moved target need not satisfy the
cache match. Turning, a stale resolved endpoint, search failure or a replacement
order changes the delay. Crossing initiation and the first cell-byte change are
different events. No fixed runtime delay or next cell has been measured.
The counter `mover+0x78` also rises on the endpoint-match return and is not cleared there (`AI-885`).
— AI-743

In runs the pursuit call came from the order tick `R0016` (return `L20803`) into `R0042`, which calls
`R0043` (the caller of `R0043` was not observed; Medium); a resolved endpoint `mover+0x76` kept by the one-node rebuild can lie on a cell the target has left,
and the member walks there first, away from the target. In one save 10 of 11 such step-away episodes kept the
pursuit order unchanged (Medium for scope). — AI-1240, AI-1241, AI-1242

## Player orders

Nineteen opcodes, `0x14..0x26`, dispatched by `R0061`'s order space (19 direct dwords at
`L00529`; [SESSION](../session/format.md) owns the command itself). **Four are empty** — `0x15`, `0x20`, `0x22`,
`0x23` — and every live arm first tests the AI manager `[L00004]` and does nothing when it is
null.

**Every order builds a new group.** Before the switch, the prologue resolves the commanded actors,
allocates a fresh `0x48`-byte group onto the player's list and fills it with exactly them. The
group's AI block is constructed with **`grpAI+0x20 = 0`**, so a commanded group always *starts* at
group order 0 — which is the gate the per-actor state machine runs behind. Nothing about the load-time
1-or-3 stance survives a player order.

The orders then split by what they leave that byte at:

| opcode | dispatches to | leaves `grpAI+0x20` | per-actor `actor+0x50` |
|---|---|---:|---|
| `0x14` | `R0103` | 0 | `0x16` |
| `0x16`, `0x1c` | `R0108(col,row)` | **4** — `Move` | from the argument |
| `0x17` | `R0125` — **guard** | **1** | `0xb` |
| `0x18` | `R0060` — **aggressive** | **3** | `0xc` |
| `0x19` | `R0006(target)` | 0 | `3`, then `0xc` |
| `0x1a` | `R0157(col,row)` | **5** — `Swarm 2` | from the argument |
| `0x1b` | `R0190(target)` | 0 | `0xc`, `8` |
| `0x1d` | `R0174(col,row)` — **patrol** | 0 | `0xa` |
| `0x1e`, `0x25` | `R0011(target, spell)` | 0 | `0xd`, then `0xc` |
| `0x1f`, `0x26` | `R0012(col,row, spell)` | 0 | `0xe`, then `0xc` |
| `0x21` | `R0010(col,row)` — **pick up a sack** | *unwritten* → 0 | `2` |
| `0x24` | `R0085(building)` | *unwritten* → 0 | `0xf` |

**Four orders act through a group arm** (guard, aggressive, move, `0x1a`); **ten act by writing a
per-actor state** and leaving the group at 0, which is the only value under which
`R0023` evaluates `actor+0x50` at all. That is why patrol and the pick-up are per-actor
behaviours and guard and aggressive are group behaviours — the difference is one byte written at the
end of the order routine.

The attack order's group holds exactly the selected actors that resolve, in command order. Each is
moved out of its previous Group; the empty Groups left behind stay on the player's list until a
later zero-count deletion. Arm 3 runs the engage routine on the queued victim. For a human
participant's member it acquires instead for a mage with reach below 2, casts through a kept slot,
or queues pending 5 on the victim; it tests neither the victim's health nor its list. A living
member stays in the Group until one of these: a later add, the join, the inn stock rebuild, the
mission-end discard, the group-conversion script, or `R2284`. `R2284` deletes every Group of
a list without a count test, and the Group destructor deletes the members still in it. The reap
and every count-tested Group deletion leave a living member in place. — AI-1111

The attack arm `R0006` guards each member with the scorer `R0225` (`cmp eax, 0xffffff` at `L02052`); the scorer
reads positions, reach bytes, domains, word `+0x88`, flag `+0x144` and one matrix byte, and no book or weapon spell, so a
member is stored as state 3, or as state 0xc when it is the target or the matrix byte is 0, whatever its book
(High for the 116 instructions; Medium that no operand depends on the book). — AI-1161

The cast approach callees `R0053`, `R0055`, `R0039`, `R0040` and `R0056` are read; from a cell centre a
distant pass reaches the search and, on a found route, the planner, and a refused route ends a cast state in `ord+8` = 0 and
`R0004`. — AI-1163 The first-pass order and mover values are in `MAGIC-569`; the nine callees of the computer cast chain
that `AI-862` lists as unread count no units on a cell (Medium). — AI-1162 An empty kept list in `R0393` falls to the
id-28 lookup. — MAGIC-568 `mover+0x6c` has five dword stores of 1 and no reader found (Medium). — MOVE-250

**Nine of the fourteen live arms have the dispatcher as their only caller in the image** —
`0x14`, `0x19`, `0x1a`, `0x1b`, `0x1d`, `0x1e`, `0x1f`, `0x21`, `0x24` — while the map's script
reaches `R0108`, `R0157` and `R0125` directly and **never enters the
dispatcher**.

Patrol shares `R0172` between player and script routes; the
player helper `R0174` tail-calls it (`AI-PATROL-017`). Pickup's
immediate-form actor+0x50=2 writers that reach an actor both belong to
`R0061`. Broader computed-value producers are outside that writer set.

The received object-target command (`cmd+4 == 3`) resolves signed-word id `cmd+0x0e`
against the unit collection first, then the structure collection. Opcode `0x19` forwards
that pointer to the shared attack order. The scorer must not return `0xffffff`, and the
target must not be the member itself, before the member retains it at `ord+0x0c`.
The physical branch proceeds through order 5, shared approach and action 3, copying the
pointer to `actor+0x5c`; no separate structure action or per-strike footprint lookup is
present in these bodies. This is a conditional received-command route, not proof that
every Building instance is safely admitted or that ordinary hover produces the command:
the scorer/AI still carry actor-oriented field reads on the supplied object.
Claim: `UNIT-STRUCTORDER-062`.

**Customisation.** The four empty order slots are absent implementations and free. The order
opcode's ceiling `0x26` is a compiled constant. Both `actor+0x50` and `actor+0x54` are serialized, 4 bytes
each, in the scalar run of `Unit::Serialize` (`SAV-UNITPROG-156`), so a new state value in either
needs no new wire field and is written into every save. `ord+0x08` and `ord+0x09` are serialized
too, inside a raw `0x94`-byte block, so a new field before them breaks every save the original
wrote while a new *value* in them does not. A character carrying nothing is saved with container
presence 1 and count 0, and LOAD restores into the existing container (`SAV-1472`). LOAD rebuilds
hired mercenaries like any actor, in file group order with their saved ids and word `+0x0e` (`SAV-1474`). No labelled original save holds a type-3 hire, a Catapult or a RU type-10 hire (`SAV-1833`).

## Formation

Every `Player` owns a `0x20`-byte settings block, allocated and constructed by the `Player`
constructor (at `L00560` it requests a `0x20`-byte allocation through `R0202`, and at `L00562` it stores the result in the `Player+0x30` field). Its **last
byte**, `+0x1f`, is the **formation mode**; the constructor writes the only nonzero default it
has, `2`. The block is serialized raw, `0x20` bytes, by `R0204`, so the mode is in every
save.

| value | behaviour |
|---:|---|
| `0` | never in formation; the group centroid is not even computed |
| `2` | in formation **iff** every member is within `AImanager+0xa824` cells (Chebyshev) of the group centroid — the threshold is a compile-time `2` |
| anything else | in formation **unconditionally**; no spread test runs |

One routine writes it, `R0080(player, mode)`, and it has two callers, both authored
surfaces:

- **player command `0x46`, sub-code 2** — the player from `cmd+0x05` through `R0079`, the
  value from `cmd+0x0e` **remapped** `0→0`, `1→2`, `2→1`, anything else `→2`, so the wire can only
  produce `{0,1,2}`;
- **trigger instant id 7**, which the shipped `Description Instants.ini` names **`Set formation`**
  and which writes the parameter **raw** — so a map may author a value the UI cannot.

What the mode decides is both halves of a group Move / Swarm-2 order: whether each member is sent
to `target + (memberCell − centroidCell)` or every member to the same cell, **and** whether the
group's rate override is written at all. [MOVE](../move/format.md) owns that; the gate is the same
local flag in both cases.

`scn:110.alm` authors `Set formation = 2`, equal to the constructor default.

A unit held by Stone Curse is an ordinary member of a group Move. The member resolver tests the
player list and action `0x10` only, and in the listings read, neither the dispatcher prologue nor
the group and member setters name the effect dword `actor+0x144` (callees outside the listings not
excluded). The held unit joins the new group, enters the centre, the spread test and the rate, and
gets its own destination and pending Move. The hold keeps the pending kind unread; once bit
`0x100000` is clear the next pass reads the kind then stored (Medium; whether it is this Move is
Unknown). — AI-1017. During the hold each Group pass writes the same Move and the same destination again; only the flight test for low health can replace them.

The group centre of a formation order is the floor of the mean fine position of the listed members,
divided by the low byte of the group count, as they stand when the order is dispatched. — MOVE-217

The destination each formation member gets is the 8-bit sum of the command cell and its offset per axis, clamped per axis to the playable rectangle. — MOVE-216

## Order execution

The positive-HP actor-tick path calls `R0016` at `L00086` before dispatching
`actor+0x54`, only when the dword `actor+0x3c` is nonzero. Zero skips that call. The
opposite gate clause in `AI-405` is partially retracted and corrected by `AI-455`.
The actor's effect list and health test precede the executor (`AI-455`).

The executor distinguishes command policy, actor action, pending order and retained
progress. Their fields are separate (`AI-456`).

| field | width | executor meaning |
|---|---|---|
| `actor+0x154` | dword pointer | Mover |
| `actor+0x158` | dword pointer | order block |
| `actor+0x50` | dword | command policy evaluated by the AI |
| `actor+0x54` | dword | action dispatched by the actor tick |
| `actor+0x58` | dword | attack/cast phase |
| `actor+0x136` | byte | cycle completion |
| `ord+0x08` | byte | pending order |
| `ord+0x09` | byte | retained progress |
| `ord+0x15` | byte | strike/cast progress counter |
| `ord+0x5c` | dword | actor-target versus cell-target cast selector |

When progress is zero and both manager `+0xb388` and group-AI byte `+0x45` are zero,
the executor sets action `0x1a` and returns. Nonzero progress bypasses that activity
refusal. Otherwise it preserves actions `2` and `0xf` and clears other actions.
Effect bit `actor+0x144 & 0x100000` installs progress `4` only from progress zero
(`AI-456`). The AI slot runs the activity rebuild over the global on-map list when `+0xb388` is 0, then the
trigger passes, before that group gate. The LOAD arm builds the world on the same list, adds every restored
actor whose `+0x4c` bit 8 is clear, and builds a session whose constructor leaves `+0xb388` at 0; the session
Serialize does not carry the word (`AI-653`, `AI-654`; Medium that every LOAD builds a new session).
The constructors store 0 in `+0xb388`; the LOAD arm skips the build when `[L00004]` is nonzero (`AI-1047`, High / Medium). A LOAD from the menu deletes the old session first, so it always builds a new one (`SAV-2007`, High / Medium).

After a LOAD of a unit under explicit Retreat, on the counter route `R0147` (the only in-play caller of the AI pass found, `AI-639`) the AI slot of the first sub-tick whose pre-increment counter is 6 modulo 16 makes the first policy call, after 0 to 15 executor passes; the thread loop `R0075` has no modulo (`AI-904`) and is not excluded. The group needs `+0xb388` or its saved AI `+0x45` nonzero and group order 0 (`AI-1046`, `AI-1048`; Medium). Human actors get `+0x3c` back on LOAD (`SAV-1421`). A human's retreating Group is saved with order 0 and enable 1; for a computer Group the enable byte is recounted before use.

Among the callers found by rel32 and jump sweep, a progress 1 or 2 pass reaches the failure tail with the entry value of `mover+0x98`, and the saved dword is restored raw (computed calls are not excluded); the field values at the tail are listed in `AI-1050` (Medium / Unknown) and the setter census in `AI-1049`.

| entered `ord+0x09` | operation | exit |
|---:|---|---|
| `0` | dispatch pending `ord+0x08` | common tail |
| `1` | action `3`; increment byte counter `ord+0x15` | counter above `2` and completion nonzero clear progress and action, then tail |
| `2` | action `0xd` for nonzero `ord+0x5c`, else `0xe`; same byte counter | same completion gate, then tail |
| `3` | call `R0039`; action `1` | cell centre clears progress and action, then tail |
| `4` | action `0x1a` | effect bit `0x100000` absent clears progress, then tail |
| `5..254` | clear progress; action `0x1a` | tail |
| `0xff` | action `0x1a`; retain progress | tail |

This is the complete byte dispatch, including default values (`AI-456`). A turn
can have action `1` and progress `0`; a crossing has progress `3`. Action `1` alone
does not identify a crossing. Its actor-body arm clears attack/cast phase
`actor+0x58` to zero (`AI-456`). Progress zero has no general centre test; centre checks
belong to individual pending paths.

A progress-`3` call that reaches the next centre clears progress and jumps to the
common tail. It runs no pending-order row on that call. The next admitted call
entered at zero can dispatch the pending order. The tail or another writer can
replace that order before this happens (`AI-459`).

| `ord+0x08` | what it does | inputs |
|---|---|---|
| `1` | walk to `ord+0x0a` | the cell |
| `2` | attack `ord+0x0c` **with no distance test** | the target |
| `4` | close on the actor `ord+0x18` | stop distance `ord+0x14` |
| `5` | pursue and attack `ord+0x0c` | facing, reach `actor+0x12c`, stop distance `ord+0x14` |
| `6` | as `5`, plus the auto-engage suppression, and turn instead of path | same |
| `7` | the sack pick-up bridge | — |
| `8` | cast `ord+0x30` at the actor `ord+0x28` | facing, `ord+0x14` |
| `9` | cast at the cell `ord+0x3c` | facing, `ord+0x14` |
| `0xa` | turn in place until `mover+0x01 == mover+0x00` | the desired facing |
| `0xb` | idle: re-face to `facing + 0x21 + (190·rand()/0x8000)`, a near-uniform byte, and only when `ord+0x54` is set or on `rand() < 0xcd` | — |
| `0xc` | walk to `ord+0x0a`, then the `actor+0x54 = 2` action | the cell |
| `0xf` | reach `ord+0x0a` within `ord+0x14`, then `actor+0x54 = 0xf` | the cell, `ord+0x14` |
| `3`, `0xd`, `0xe` | empty — the switch's own default | — |

A pending order of `0` is not a row. The index `ord+0x08 - 1` wraps above 14 and the tick ends in
the shared tail with no arm (`AI-350`). The Stand Ground setters store `0` for every member and
leave `ord+0x0a` and `ord+0x0c` as they were (`AI-351`). The heal AI stores `0`, or `8` when it
casts, for a human participant's member that has no group-assigned target (`AI-349`); its spell is
Heal and its target the caster or the first listed damaged unit (`AI-789`). A computer Player's mage
member with no group-assigned target stores `0xb` and runs the support arm, which stores `8` when it
heals itself or the first kept damaged unit or buffs a unit of its own Player (`AI-784`, `AI-785`,
`AI-786`); the buff draws one or two random numbers, on guard and patrol too (`UNIT-476`, Medium). Of the 13 rel32 sites, only the state-0xd re-issue can hand the cast install a null target with a Defensive spell (`AI-787`, Medium); the
routes per spell row are `AI-788`. No body of the cast chain counts units on a spell's cells (`AI-796`, Medium); `R0293` lists the units at a cell and draws one, called from the session-list cast routine `R1139` (the list entries are not decoded; that it is not a computer unit's cast is Medium, `AI-797`). A step under
way ends at the next cell centre (`AI-352`). Its unconditional strike consequence is
partially retracted: a counted strike or cast finishes its progress first only when
the common tail and other writers retain its active fields (`AI-354`).
Row `5` re-reads `ord+0x0c` on every pass (`AI-350`); its step goes toward Mover `+0x76`, which in runs of one
Guard group can hold a cell the target has left (`AI-350` as narrowed by `AI-1240`, Medium). Read from the code and not
observed at run time, a pursuit stored at one group evaluation therefore keeps stepping toward its
victim until the next evaluation reissues or replaces it, or until a stand or a refused route ends
it (`AI-353`).

### Commands during motion

Stop `R0088`, move `R0301` and the attack setter's common reset
replace requested facing byte `mover+1` with current facing byte `mover+0`.
They clear the action but do not directly clear progress `ord+9`, current facing,
position or the active-turn dword `mover+0xa0`. A turn loses its old requested
heading at the command-time facing; a retained crossing keeps its progress
selector (`AI-457`, `AI-458`).

| command | immediate stored order | effect on a retained crossing |
|---|---|---|
| stop | policy `0xc`, pending `0`, post equal to the command-time packed cell | crossing continues to its next centre; with no intervening replacement, pending `0` starts no further walk (`AI-457`, `AI-459`) |
| move | policy `1`, pending `1`, queued cell `ord+0x0a` | old crossing finishes before a later entered-zero call takes the new destination (`AI-457`, `AI-459`) |
| admitted non-self attack | policy `3`, queued target `ord+0x0c`, pending `0` | crossing retains progress; policy evaluation must install pending `5` before its gate/approach can run (`AI-458`, `AI-459`) |

Reset and move release a reserved cell only when `mover+0x80` is nonzero, the actor
is centred and that reserved cell differs from its current packed cell. An
off-centre command skips that release. These setters do not reverse the crossing
or stop it at the command-time sub-cell. Its final centre is the old step
destination, subject to the crossing and common-tail handling (`AI-457`, `AI-459`).

The stop's post is its packed cell when the command arrives, which can precede the
crossing's cell-boundary change. It need not equal the centre reached afterwards.
The stop does not itself order a return to that post (`AI-457`). Move installs its
pending order immediately; attack only replaces policy and queued target. The
native delay until attack policy reissues pending `5`, external writers and
command/tick interleaving remain Unknown (`AI-458`).

### Commands during a running cycle

States 3, 0xd and 0xe share phases 0 (charge), 5 (application) and 7 (recovery).
Phase 5 passes the current actor victim `+0x5c`, or cell bytes `+0x60/+0x61`,
and active Spell `+0x64` to the application routine. This body does not read the
pending order. Nonzero strike/cast progress restores the action before this
dispatch; clearing pending order alone does not cancel it (`AI-354`). Successful
damage and per-spell effects still require their own validity rules.

The three states differ by branch: a blow adds a distance term to its charge (Medium for the meaning of the distance, `HERO-197`;
an item cast diverted at the phase-5 zero keeps it) and strikes;
a cast admission can refuse with no store, then releases; an item cast is a diverted blow
whose item and Spell pointers are cleared before recovery. Phase 7 is stored on every path
out of phase 5 (`HERO-196`, `HERO-198`).

**First blow.** Phase 0 loads the byte count and, on the blow branch, leaves the arm; the cast branch stores
phase 5 only when `R0268` returns nonzero. Phase 5 subtracts 1, then tests for zero. At zero the arm
calls the strike for action word 3 when the target test at `+0x74` fails or `R0408` or `R0442`
returns zero; otherwise it stores action word 0xd and no strike runs in that call (path after
`L05242` unread). A count C of 1 to 255 reaches the zero test on the C-th update after the
phase-0 update, where the blow call follows on those paths; 1 reaches it on the next update; 0 wraps
and reaches it on the 256th. The instruction order inside the arm is High; that `L02936` ends the
call is Medium (not decoded); the update counts are Medium (one slot call per update, no other count
writer read). The
shipped `Units` charge is at least 2; weapon and hero charges are not counted (`AI-982`).

| command | direct setter effect | ordinary executor effect |
|---|---|---|
| admitted attack at another actor, 0x19 | command state 3, queued victim replaced, action 0, pending 0; no direct progress or active-victim store | pending 5 copies the queued victim only at progress zero and in position (`AI-355`) |
| pick-up, 0x21 | command state 2, queued cell, action 0, pending 0; no direct progress or active-victim store | row 7 at progress zero selects action 2, then completes with command state 0xc and pending 0 (`AI-356`) |
| actor cast 0x1e, cell cast 0x1f | command state 0xd/0xe, queued target and Spell, action 0, pending 0; no direct progress or active-victim store | rows 8/9 at progress zero load progress 2 and active target/Spell (`AI-356`) |
| scroll actor/cell cast, 0x25/0x26 | writes item `actor+0x68` before using the same cast setters | old cast or weapon-proc cleanup can overwrite or clear that pointer (`AI-357`) |

A scroll's Prismatic Spray passes the cast admission like a book cast: the admission selects the
secondaries and applies every ray before the wind-up countdown is loaded, and the release at the
countdown's end skips spell 14 (`MAGIC-487`).

With the active fields retained, the running strike passes the old victim even
when the queued victim differs. For a retained cycle with recovery-zero tick T0,
the new in-position cycle can start at T0+2 if the counter/completion gate clears
progress at T0+1 and pending 5 is already reissued. There is no universal native
tick number (`AI-355`). The executor common tail can run with progress nonzero:
`mover+0x98 != 0` can lead to acquisition and an active-victim replacement before
application without resetting phase. Whether that prerequisite occurs during a
native cycle, command/tick interleaving, untraced external writers and per-spell
target loss remain Unknown (`AI-354`).

Explicit Retreat's group-policy dispatch has no progress gate. Its ordinary
pending order is skipped on an invocation that itself clears nonzero progress,
then can run on an admitted invocation entered at zero. The entry activity
predicate can newly refuse that following invocation (`AI-364`). The active
route-failure tail can instead reinstall strike progress on the clearing
invocation while retaining phase (`AI-365`). In play the flag does not meet a running strike (`AI-1600`, Medium).

**`R0016` (this table's own dispatcher) never runs while an actor is dying.** The per-tick
routine's dying branch exits through its own shared tail before reaching the four instructions
that call it, on every tick from the first health-`<=`-0 tick to teardown, not only the first
(`HERO-DYINGTICK-145`). So `ord+0x08` on a dying actor is not frozen at whatever this table's own
machine last wrote it to: while a group order-5's own candidate-list gate is open, its per-member
arm keeps rewriting `ord+0x08` once every full tick regardless — for a member with no
group-assigned target, `0xb` (this table's own idle row) when the owning player is a non-human
participant, or a call into the heal AI, which stores `0`, or `8` when it casts, when the owner is
a human participant (`AI-349`); a member that does carry a group-assigned target goes through the
pursuit/engage writer (`5`/`6`/etc., this table's own rows) instead — with no test anywhere in
either arm of the receiving member's own health or death stage (`AI-332`). The arm's own
instructions write no literal `0`; the heal AI call does (`AI-349`). Group membership does not
end at the health threshold this table's own state machine reacts to: a dying actor stays a
walked member until teardown, not until death (`AI-332`).
The permitted archive's own dying population — 59 saves in 7 of the eleven pinned directories, 4
original and 44 ROM1 resaves of Againrom-produced/modified documents (`SAV-1059`) — is confined
to `{0x00, 0x0b}` for `ord+0x08`, with every `0x0b` in the resave population and every original at
`0x00`; `0x0b` matches the non-human-participant, null-target branch's own direct store,
consistent with that on the resave population only. No dying record in that corpus carries `5` or
`6`, though the mechanism argument above does not depend on that absence.

The in-position test that `5`, `6` and `8` share is **not** a centre-to-centre distance: it is the
actor's current facing equal to the 8-way direction to the target, **and** an edge-to-edge distance
that subtracts both token sizes, so two touching actors measure 1. Reach is re-read from
`actor+0x12c` at the test; `ord+0x14` is used only as the mover's stop distance, inside which the
actor turns to face and stands still.

The heading those turns aim at is the byte the facing test compares. Rows `5` and `8` turn through
the approach, row `6` turns in place, and all three call
`R0051(actor, target)` with the gate's pair (`AI-443`).

Row `6` clears pending order and leaves before the gate and the turn when actor
byte `+0x4c` has bit `4`, reach byte `+0x12c` is below `2`, and the owning Player
dword `+0x28` is zero. The complete executor fixes the entry constants missing
from `AI-443`'s bounded read (`AI-462`). At progress zero, action has already
been cleared except actions 2 and 15. The suppressed arm loads no attack;
with mover+0x98 zero the tail returns without changing the entry facing.
Running progress 1/2 dispatches before pending rows. Tail callbacks and a
later release/facing byte remain bounded separately. — AI-673

The selector is pending BYTE ord+8, not a melee/missile class partition.
The read engage writer stores 5; standing acquisition and reacquisition store
6. Engage can delegate to acquisition or casting before its physical store.
Both EN/RU tables contain 56 named Units and 27 Weapons; none has a fixed
row assignment in these local writers. The selected Units/Weapons spans
agree byte-for-byte. The measured attack-input projection of 210 named
Humans differs at eight typeID rows, with no row-selector implication.
Computed/restored writers and native occurrence remain Unknown. — AI-672

`R0051` takes the difference
between the two footprint centres, each the fine point plus `(size-1)*128` in 16 bits, and returns one
of eight bytes: within each sign quadrant the axis byte when one magnitude exceeds twice the other,
otherwise the diagonal, so an exact 2:1 is diagonal; the zero vector gives 224 (`AI-444`). A Building target is measured toward its position record `+0x10`, not its rectangle (`AI-445`, amended by MOVE-184). The read fresh-map factory gives all 66 Buildings IDs token size 1: IDs 34/35 construct Shop, the other 64 Building. Position holds the upper-left rectangle anchor x/y with sub-cell bytes 128/128, so the heading point is `(256*x+128,256*y+128)`, including masked footprints. LOAD, other factories and alignment to art remain Unknown. — MOVE-184

Rows `9` and `0xf` turn at the walk's stop arm to `R0089(actor, cell)`, the same
law on whole-cell differences from the anchor cell (`AI-446`). A shot's flight direction is a
different 16-way helper; on one difference vector it equals the unit heading or is one sixteenth off
(`AI-447`).

Worked example — the sack pick-up, which is the whole chain in one order:

1. order `0x21` → `R0010`: `actor+0x50 = 2`, `ord+0x0a` = the sack's cell, `ord+0x08 = 0`.
2. `R0008` arm 2: not at `ord+0x0a` → `ord+0x08 = 1`, walk. **At it → `ord+0x08 = 7`.**
3. `R0016` pending arm 7 → **`actor+0x54 = 2`**.
4. the actor tick's `actor+0x54 == 2` arm loots the sack under the actor's feet.
5. next tick, arm 7 sees `+0x54` already 2 and completes: `actor+0x50 = 0xc`, `ord+0x08 = 0`.

So a unit told to pick something up ends the order **hunting**, not idle. The same relay carries
every other order that has a "walk there, then do a thing" shape.

### Setter stores, group-pass kinds and the route flag

- The setters of 0x14, 0x18, 0x19, 0x1e and 0x1f and the member reset `R0007` store a closed set
  of order, actor and mover words and the group byte `+0x20`; none stores the position bytes, mover
  `+0x98`, progress `ord+0x09` or `actor+0x144` (`AI-527`, High for the bodies read; the callees of the five
  setter windows are now read, `AI-559`, `AI-560`, `AI-555`, `AI-557`; Medium for the class population of the
  virtual calls: 72 of the 240 anchor vtable positions have slot pairs read; 30 rows hold a value outside the image, 5 more a slot-7 pointer into the data sections, and the rest of the 138 are unread, `AI-852`). They touch the mover words the step reads or writes only at `+0x80`,
  `+0xa6`, `+0x76`, through the claim release, which runs for a unit at a cell centre (`AI-528`, Medium).
- Command state 8 leaves pending 4 or 1 itself and 8, 5, 6, 0xb, 0, 9 or 1 through its helpers
  (`AI-529`); states 0xa and 0xc leave 1, 5, 6, 0xb, 0 or 8 (`AI-530`). The six callees `R0021`,
  `R0460`, `R0393`, `R0036`, `R0051` and `R0115` are read whole and add no
  kind in their own instructions (`AI-553`, `AI-554`, `AI-555`, `AI-556`); the sets stay Medium for the helpers' indirect calls and
  utilities. `R0046` saves `ebx` and stores only map-flag bytes (`AI-531`, `AI-558`); for the 20 vtables of
  `AI-557` its virtual calls return a size and a domain byte and store nothing. `R0476`, `R0069` and
  `R0140` store a list cursor, the group AI block words `+0x24`..`+0x2c` and nothing in a member
  (`AI-559`); the scorers store only in their frames for the 20 vtables of `AI-557` (`AI-560`); the release `R0549` stores `actor+0x138` and an
  event record (`AI-561`). Turn, step and swing add a duration to the clock, the cast senders store the clock alone, LOAD restores the dword (`UNIT-535`).
- Among the census rows in `L08481..L14887`, mover `+0x98` is set to 1 at three sites after a
  route search: two after `actor+0x168` is zero, one after `actor+0x184` is zero in mode 1; the
  executor reads and clears it every pass (`AI-532`). The 83 census rows outside that range
  were each read in a window and store into no mover found (`AI-545`, Medium). In a whole-`.text` pass that traces each base register over 40 instructions, the only read of mover
  `+0x98` on a base from `+0x154` is the executor tail and the only writes are its clear and the three sets;
  the Mover Serialize copies the flag raw and the post-load routine rewrites only `+0x7c` (`MOVE-177`, High for
  those rows, Medium for completeness). The five state functions of `AI-516` have no
  rel32 call or jump, `0F 8x` jump or dword in `.text`, `.rdata`, `.data` (`AI-533`, Medium), no rel8 jump
  to an entry and no VA or RVA dword in five sections; their bodies are executor-row shaped (`AI-562`).
  The dword stores at `+0x134` outside the cast body are in other classes in 13 of 15 segments (`AI-563`).
- The caster mana word `+0x9a` and fraction byte `+0xa3` are stored by the regeneration virtual `R0654`
  (slot `+0x14` of the three actor vtables) on every call for a living actor with mana below the maximum; the
  factor is 3 when 0x50 ticks have passed since the release stamp `actor+0x138` (`MAGIC-328`).
- Progress 1 and 2 count `ord+0x15` and clear when it exceeds 2 with completion set; among the `prog`
  census rows progress 0xff is stored at `L00545` and cleared in `R0146` (`AI-500`, `AI-534`, Medium for
  the "only" clauses). `R0044` stores the reset words and, in its body, no progress or
  position (High); through its calls that absence is Medium (`AI-535`).

### Setter origins, tick order and route refusal

- The script Stand Ground sub-command is its own arm: it stands each member through `R0088` and
  stores group order 3 itself, calling neither `R0060` nor `R0063` (`AI-370`).
- Within one tick the AI slot and the command-queue drain run before every member's executor pass; a
  spell application inside the actor body can run a setter after it. The AI slot runs before the drain,
  so a drained command is executed in its own sub-tick and seen by the group pass 1 to 16 sub-ticks later (SESS-283). A setter between a pickup's two passes
  writes action 0 and pending 0, so the completion pass finds no row. By direct calls the command drain reaches
  `R0062`, `R0066`, `R0067` and `R0065` (through `R0131`; its callers `R0132` and `R1290` are not reached); of 33 direct call sites of six
  setter-class routines and four callers of setters 25 are reached from the drain, 2 from the AI pass only, 3 from the actor slot only and 3 from
  no root, the last two relative to the one actor-slot entry `R0037` (`AI-371`, `AI-889`, Medium). Of those, `R0067` writes an Outpost's `+0x84` and `+0x80` (`SAV-1431`).
- The order word `ord+0x50` is read only by the group order 4 arm in the `+0x158` census. If reached, a
  completed pickup leaves 1, which sends that arm to the state 0xc acquire routine instead of a walk
  (`AI-372`).
- Acquisition, engage, reacquisition, strike install and the struck hook store no `ord+0x0a`; the 39 stores
  found lie in setters, group arms, state arms and withdrawal (`AI-651`); no evacuation walk was found among the classes read (`AI-834`, Medium / Unknown). the 14 immediate stores of 1 to
  `ord+0x50` are at arrival, stand-downs, pickup end and cast end (of the 112 register-valued stores 102 store 0 (9 read in listings; 93 from a register-definition table that assumes callees keep `ebx`, `edi` and `ebp`, takes the function start from the nearest call target and reads at most six writes per site, Medium), one stores 1 at `L16352`, and 9 are unresolved; `AI-851`),
  `grpAI+0x44` has three direct stores, and SAVE and LOAD copy the order
  block, the group record and the mover raw (`AI-652`, Medium for completeness).
- In `R0043` and `R0055` the route refusal flag is raised only by a full search that leaves
  the path list empty or by a near search aimed at the final destination; `R0178` also stores it. An empty waypoint search retries on the next pass. In the
  dynamic search the relaxers store no label for a cell under another unit's occupancy bit of the mover's mask, so picker B
  skips it (`AI-848`, High for the relaxers, Medium for the composition). The other two relaxers `R1329` and `R1330`
  (`AI-848`'s earlier reading; read in `AI-882`) apply the same
  skip to each of eight neighbours (`AI-882`), so none of the four dynamic-search relaxers labels a held cell of the mover's class. The search clears the
  searcher's own class bit over its current footprint at `L06784` and sets it again at `L01945` with no exit between, so the bits are back before the picker tail
  if they were set before the clear; its claim bit at the next cell stays (`AI-883`, Medium across the program; `AI-373`).
- The full search's own body leaves the static list empty in three cases: start equals goal, picker A
  answers 0, or picker A answers the start cell. The extractor's 1000-step cap and its one-node path (`L14986`) are two
  further static exits, and the dynamic form has its own cap and an unreached-goal exit (`AI-544`, amending `AI-394`). Picker A scans rings up to Chebyshev radius `(D>>2)+3` around
  the goal, `D` being the start-goal distance. The search labels the start cell 0, and that cell is inside the
  scan only for `D` of 1 to 4. For rings inside the map, an unlabelled goal therefore leaves the list empty when no cell within
  `min(D-1, (D>>2)+3)` of it is labelled; near the border probes alias (`AI-394`).
- The idle-turn arm that a refused AI-owned pursuit can fall into, and the turn routines it calls, store neither
  `ord+0x08` nor `ord+0x0c` and call neither reacquisition nor route search; the arm ends order 0xb by no write
  of its own (`AI-395`). The turn routine `R0056` and its callee store facing, a turn counter, a turning flag and `+0x9d` (meaning unread)
  (`AI-864`, `AI-884`; `AI-395` records two stores past the 70-instruction window `AI-884` reads, so the absence of an order, route or position field is High for the window and Medium for the call).
- In state 3 a victim whose action word is 0x10 stands the member down to state 0xc before dispatch; the
  state-3 prologue reads no list. Arm 3, `R0009`, in its own instructions tests no victim list or liveness word; it stores
  `ord+0x08` = 5, `ord+0x0c` and `ord+0x14`, or calls the cast routine `R0209` or the acquire routine `R0022` (the refusal for `Player+0x28` = 0 is a tail call of it, `AI-GUARD-007` amended by `AI-886`), and in its own instructions stores no route
  field (`AI-374`, `AI-886`, Medium for the composition). Other callers of the state machine were not enumerated.
- Of seven literal compares of `+0x54` with 0x10 in the AI, actor and step zones, only the state-3 test of
  `R0008` stands a state-3 member down on its victim's death; none of the seven routines' instructions read loads
  the dead victim's owner `+0x14`; register-held tests and the 18 unclassified health rows are not excluded (`AI-1297`,
  Medium).
- Move stores `actor+0x50` = 1 and pickup 2; the executor tail reads that value when it consumes the
  refusal flag. A pending walk installed when recovery reaches zero at T0 first calls the walk routine at T0+2; that call writes a step only when the facing already equals the direction to the first node, otherwise it turns and the step follows at the next call (`AI-375`, `MOVE-090`).

### Stop, pickup, group evaluation, pursuit thresholds and cadence

- The stop routines clear the action word and neither the strike phase nor the progress byte; the strike
  continues unless progress is cleared elsewhere (Medium; `AI-381`). Strike phases 5 and 7 count `actor+0x6c` down in the arm
  that runs for action words 3, 0xd and 0xe, and a stop leaves phase and counter in place (Medium; `AI-890`).
- The first pickup pass stores action 2 and the same slot call runs the sack transfer; the second pass
  carries only the completion stores (`AI-382`).
- Group orders 3 and 5 branch per member on `ord+0x20` and `Player+0x28` without testing the pending order or
  destination: both zero reaches the evaluation (pending order 0, or 8 on the heal path, `AI-349`), and
  `Player+0x28` nonzero stores pending order 0xb (`AI-383`). The two routines on those branches store `ord+0x08` = 5 with the
  victim (`R0009`) and `ord+0x60` = 1 (`R0113`), and in their own instructions no route field; their callees `R0018`, `R0393` and `R0394` are unread (`AI-886`, Medium for the composition).
- In the walk, stepper, near-search and search routines no counter gives up: `mover+9` and `mover+0x78` only
  select a re-search against the `[Path Finding]` values, and the flag `mover+0x98` is set at three empty-list
  sites (`AI-384`).
- The AI pass that contains the group tail runs once per 16 ticks on both of its callers (`AI-385`). The driver has two direct call sites and no rel32 site targets the launcher (`AI-904`, `AI-702`).
- On its engagement path the setter `R0009` stores `ord+0x08` = 5, the target in `ord+0x0c` and `actor+0x12c` in `ord+0x14`; its other paths store through `R0209` and `R0393`; it has 14 direct call sites (`AI-907`, `AI-886`).
- The dispatcher `R0023` maps the group order to its arm routine (`AI-908`); the Guard arm runs the geometry, list, clip and assignment calls in a fixed order (`AI-905`). The group arms store the assigned target in `ord+0x20` through `R0177` and `R0153` (`AI-909`), and the setter call sites of arms 2 and 5 are `L01990` and `L01708` (`AI-910`). Two group routines outside the dispatcher, `R2211` (a copy of arm 3 holding `L16823`) and `L21342` (a member-by-candidate score table holding `L02055`), are named by no rel32 site, dword or immediate in the image and call neither order-3 setter; a computed address is not excluded (`AI-1290`). The follow helpers store `ord+0x08` = 4 with the target in `ord+0x18`, and `R0022` stores `ord+0x08` = 6 with the target in `ord+0x0c`; `R0015` stores 0 on its non-heal paths and 8 on the heal path (`AI-911`, `AI-349`). The one immediate store of 0x17 to a displacement-0x50 operand in `L06931..L07036` is in `L18326`, which has no direct caller (`AI-912`; it amends `AI-STATE-043`). The candidate list that feeds the assignment is built by `R0110` (`AI-913`). The `0xff` arm has a call site that runs the standing acquisition per member (Medium; a member of a group whose count is zero is not shown), whose remembered cell adds one cell for 21 stamps and never widens `actor+0x12c` (`AI-983`); the struck hook overwrites that cell (`AI-984`).
- The group candidate builder `R0110` appends in world actor list order, one sight-map test per actor at its own
  cell; in its body no cell ring is walked (callees unread; Medium) (`AI-1287`).
- A click with a nonempty selection under a cast cursor the hover turned into move issues a move order `0x16`
  through `R0215` and clears a nonzero armed mode (`AI-1286`).
- `actor+0xa5` has 8 operand sites in the AI module's address range and 5 outside it, unclassified; the store at `L00261` sits behind slot 0x17 of the per-actor machine, whose one direct call site is `L14684` (`AI-906`).
- The pursuit's near search is counted per centred call: `mover+0x78` (a byte) rises on every centred call past the stop test, an
  endpoint-match return included; the one clear in the windows read is the near search (stores to `+0x78` elsewhere are not censused). The near search runs when the dynamic list is empty or
  the counter exceeds `ctx+0x585c0` (shipped 32), and `mover+0` equals `mover+1`. On calls with unchanged target identity and no endpoint match it runs on the 33rd centred call after the last one and the stepper alone runs in between; a call after an endpoint match takes the new-target path (`AI-743`). High for the branches, Medium for the cadence (`AI-885`).
- Every re-search tail of the pursuit, the one-node rebuild included, stores `mover+0x8c` from the victim's cell read at
  the start of that call (`L13299`); the executor tail clears `mover+0x98` and, for command state 11, stores `ord+8`
  = 0 and calls `R0004` (`AI-1251`, High). At a held route end a Goblin_Pike member stood until its next full search,
  2 to 31 sub-ticks after entering the cell, by one of three paths: an endpoint match, a rebuild then a match, or a
  near-search pass whose tail cleared `mover+0x98`, after which `ord+8` read 11 until the line before the next pass and 5 after (`AI-1250`, 22 episodes of one save, a member standing on a cell it had reached, Medium for scope).
  Each step of those chasers and the hero took exactly `mover+0xaa` sub-ticks in 262 of 262 steps of one save (`MOVE-278`); after a LOAD the hero carried on with the saved move order, which kept `ord+0xc` as the hold record had it (`AI-1252`; whether the LOAD maps that word is Unknown, `SAV-1638`).
- A guard member's chase is judged on that pass: it ends at the first pass without a winner,
  and the member walks back to its post (`AI-794`, Medium). The break distance field `actor+0xa5` is stored 5 once, in the
  constructor; the one other direct store is `L00261`, which also stores 5 (`AI-891`, `AI-903`; wider stores and block copies are not searched). A guard pursuit threshold in cells stays Unknown.

The driver calls the dispatcher directly per Group at sub-tick 6 of 16, Players head to tail and Groups head to tail; `+0xb388`
of the session or the Group AI byte `+0x45` lets a Group through. — SESS-199

### Transit into a held cell

A mid-transit walk call reaches the step with no destination check. A crossing into a cell a live unit holds releases
blind at the old footprint, rewrites the position into the held cell and has the occupy refused with no slot store;
the step does not test the refusal or roll back (`AI-387`).
A party member for whom the drop had no free cell starts unlisted in his kept cell. His first change of cell clears that cell the same blind way
and enters him in the next one, as seen in play (`MISSION-401`). Until then an order moves him if he can be selected (`MISSION-407`, Medium).

A goal cell held by a live unit of the mover's class stays unlabelled in the dynamic search, because none of the four
relaxers stores a label for it (`AI-882`, `AI-848`). The mover's footprint at a candidate cell is tested over every
cell of its square by `R1055` (dynamic plane), by `R0048` (static plane with flag 1, dynamic plane
with flag 0; called from the stepper `R0039` and `R1055`) and by the occupy `R0050`, which stops at the first refused cell without an undo
(`AI-887`, partially retracted, High / Medium). The dynamic search tests it too for a mover whose side is not 1: its relaxers `R1327` and `R1328` read
every cell of the square. The side-1 relaxers `R1329` and `R1330` read one cell (`AI-1623`, High / Medium).
The claim routine ORs 0x40 (class 1 or 2) or 0x80 (class 3) over the footprint at the next route cell and `R0046` clears it
at seven read call sites (`AI-888`). Whether a size-2 unit refused by the occupy next to a held cell was admitted by the
search stays Unknown.

### Targets absent at dispatch, route notice and next-cell reservation (first game)

An attack or unit-target scroll order whose target is in no list at dispatch regroups its members
under group order 0 and stores no unit order. — AI-1018

A pickup order for several heroes sets command state 2 on one of them, the dispatcher's member variable after the last id (the last id's resolution; 0 when it does not resolve; which selected hero is last: Medium, the client walk order is Unknown, `ITEM-246`); the setter `R0010` writes only its actor argument and tests no distance, and the other listed heroes keep their own states in the new group of order 0 (High / Medium). — AI-1223

In an EN run two Humans selected together (the second by Shift+click) read opcode 22 in the static record on a click on a Sack, with no pickup or insert row; the opcode is the move order of `AI-1286` (Medium: one run). — ITEM-342, ITEM-246, AI-1286

A Move whose goal cell is unlabelled is not refused. The static search sends the route notice when the
substitute is more than 1 whole cell (2 on a structure's cell) from the goal, and on an answer of 0
(which the caller treats as no substitute); the order stays. — MOVE-218

The stepper `R0054` claims the next route cell before it compares facings, on the first turning
call; the walk's wait turn and in-range turn claim nothing. — MOVE-219

A single-cell flyer blocked by another flyer over open ground gets verdict 0 and does not take the
wait branch; the walk continues to the near search (the plan-around is Medium). — MOVE-220

## Retained targets at death and departure

Selected attack/follow policy prechecks test target action `0x10`, not HP or
off-map bit8. A match stands the actor down on its next eligible evaluation,
without directly zeroing its queued target or current strike pointer. Group
cadence and callback notification remain bounded. — AI-469

The normal actor manager clears source attribution on referred owner loss;
it has no direct sweep of other actors' order targets. Acquisition can select
a corpse alternative. Full notification and pointer lifetime remain Unknown.
— AI-470

A victim at or below -10 health keeps its owner `+0x14` through the teardown, the reap and the dead
list; no death routine holds an immediate-zero store to it. No attacker's AI call reads the victim
between the teardown and the reap of the same pass. The first AI call that reads the dead victim's
action word is an attacker's `R0008` (state 3, `[ord+0x0c + 0x54]`), at the next AI slot, 1 to 16
counter values after the teardown tick, on the counter route `R0147` (Medium; the thread loop
`R0075` is not excluded, and the counter increment position is unobserved). The victim itself is
detached from its Group at the reap and is not a member the routine walks. Besides action 0x10, a
victim is removed by:
- the participant drop `R1132`, which takes each actor of a Player with `+0x50` above 0, byte
  `+0x3d` nonzero and `+0x50` below `[L00285]` off the plane (which Players that is was not read)
  and the actor list, zeroes its owner and sets health -50, without action 0x10;
- replacement of `ord+0x0c` by an acquisition, an engage or a new attack;
- reach and facing refusals;
- the unit resets;
- object deletion through `R1388` or a deleted Group, which leaves attackers a raw pointer.
— AI-1114

A selected new attack changes Orders victim while retaining current target,
phase and countdown in its direct stores. Expiry uses current actor `+5c`.
Executor acquisition can relatch that pointer without clearing phase/countdown;
occurrence during a concrete replacement command remains Unknown. — AI-471

Departure removes the actor from the measured normal walker and retains its
pending fields locally. Global effects before normal actors is a composed
inference at Medium; the two procedure-local orders are High. Each actor's
attached effects locally precede its HP/order processing. Full-frame,
pixel-paint and remaining caller paths stay Unknown. Prepared spell source
cleanup uses owner loss rather than HP death. — MOVE-136, AI-474 (amended), MAGIC-297

The selected actor-cast policy queues a nonnull target without local HP,
terminal-action or off-map rejection; null target uses acquisition instead.
Replacement cast input, caller eligibility and pointer lifetime remain Unknown.
— MAGIC-298

## Temporary caster actions

The composed temporary-caster creation/evaluation interpretation is Medium. Direct
action stores `+0x54=0xd`/`0xe`, local calls, explicit separate-list append
and Unit vtable binding remain High. The positive-HP executor bypass is
High conditional on `actor+0x3c` still zero at its getter. Earlier zero
stores do not close unread same-actor calls `R1624`/`R0184` or builder
helpers. Action tables `L01775`/`L01776` are not decoded as semantic
values. The builder's own instructions assign no fallback Group order;
indirect assignment or registration remains open. Local ordinary activity
dereferences the Player, and the executor with override zero dereferences
the Group before its progress gate; these instructions remain High (`AI-478`).

Conversion binding stays Medium: parameter table `L12450` is now decoded
(eight entries for kinds 2 to 9) and kind 3 reaches the case that calls the
resolver `L00177`, but the record that case writes is not identified as
the actor (`AI-845`, `AI-846`; the dispatch sequences and that `L00177` is the resolver are Medium). Resolver miss, publication predicate and
transfer/removal instructions remain High. Builder helpers `R0289`,
`R0462`, `R0463`, `R0915` and `R0464` are read: with
`R1624` they store no Player, admission, order or Group word of the object
each receives; only `R1624` receives the actor. For the actor the evidence
is `R1624`, the builder's own body and `R0184` (`AI-842`, `AI-843`); the
constructor `R0901` and the append `R0292` are outside it, and the
helpers' callees are unread (Medium). The same-actor call `R0184`
stores `actor+0x3c` from a type-table lookup, and the zero constructor
reaches it only if a string cell that is zero in the file is nonempty at run
time (`AI-844`, Medium; the routine's tail is unread). Action dispatch sends
actions 3, 13 and 14 to one case and actions 4 to 12 to the default
(`AI-845`). Full scheduling, indirect registration, null-owner spell
outcomes and persistence remain Unknown (`AI-477`, `AI-478`).

## A new order during a cast

Player order setters write the command state `actor+0x50` and the pending kind
`ord+0x08` at once. Only the move setter (opcodes 0x16, 0x1a, 0x1c) stores a
nonzero pending kind, 1; the other admitted setters store pending 0 and leave
the kind to the group pass. No setter read stores progress `ord+0x09`, phase
`actor+0x58`, countdown `actor+0x6c`, completion `actor+0x136` or the active
target and Spell (`AI-487`). The pre-arm helper acts only on a scroll pointer
(`AI-490`).

| progress `ord+0x09` | executor arm | action word set before the body |
|---|---|---|
| 0 | pending switch on `ord+0x08` | 0 unless 2 or 0xf |
| 1 | strike counter | 3 |
| 2 | cast counter | 0xd, or 0xe when `ord+0x5c` is 0 |
| 3 | step to the cell centre | 1 |
| 4 | status hold | 0x1a |
| 0xff | park, progress kept | 0x1a |
| 5..0xfe | progress cleared | 0x1a |

The progress-3 arm clears progress when the mover test is nonzero after the
step (the mover at a cell centre, `AI-350`), and the progress-4 arm when
actor bit 0x100000 is clear; the 0xff arm keeps progress (`AI-499`, whose clause that the step
stores `mover+0x98` is partially retracted). These are the arm exits (High). Every arm ends in the executor tail, which for a
nonzero `mover+0x98` can store progress 0xff (command state 0x17) or call
`R0004`, whose callee stores progress 1 (`AI-511`). The arms of progress 3, 4
and 0xff call no routine read that sets the flag, and every pass clears it, so the
tail's branch is not taken in such a pass through any path read; the callees
not read rest on the census and `MAGIC-ACTGATE-079` at their grade (the census of the three setters' callers covers
direct calls and jumps of every form and dwords, with no register-indirect call and no pushed address, `AI-850`), and the entry
value of the flag is Medium (`AI-510`, `AI-516`). The step bodies read hold no
order-record operand (High); that a move, attack, cast or stop stored during a
step leaves it running to the cell centre, to be read at the first pass entered
at progress 0, is Medium: the setters of 0x14, 0x18, 0x19, 0x1e and 0x1f are
unread, the setters read store mover bytes, and the tail depends on the flag
(`AI-509`). Bit 0x100000 is set by the effect attach and cleared at expiry
(`L05766`, the only clear read); the attach also clears the bits of ids 0x17
and 0x1b when those two effects replace each other (`AI-512`). While the bit is
set no stored order is read (`AI-513`, Medium across ticks).
Progress 1 and 2 clear only when `ord+0x15 > 2` and
`actor+0x136` is set (`AI-488`). A player's cast installs once: the install pass stores progress 2,
then command state 0xc and pending 0, and the action body idles that tick
(`AI-489`). The next pass runs phase 0, where the mana is subtracted before
phase 5 and the wind-up countdown (`MAGIC-310`).

An order arriving while the cast is queued or approaching replaces it with no
mana spent, because the subtraction runs only at phase 0 (`MAGIC-310`). No
setter stores progress or phase, so an order arriving from the install pass to
the exit leaves the cast running; that it stays charged and unrefunded, and
that a repeated cast is charged again at its own admission, are Medium: the
census of `actor+0x9a` finds one subtracting store and no refund store among
the sites read, one site is unread, the application stores health 1 and mana 0
for one arm (`MAGIC-316`, `MAGIC-318`), the gates of the restore sequences that call the cut routine are
unread (`AI-503`), and the executor tail of `AI-354` can rewrite the active
target in some states (`MAGIC-311`). A mana potion drunk by a fighter adds to `+0x9a`, capped at `+0x9c`, with no mage gate (`ITEM-261`, Medium for the arm). A move
acts at the first executor pass entered at progress 0; other orders act after
the group pass also writes their pending kind (Medium, `AI-491`). The scroll
pre-arm helper tests the action word and completion, not the cast, so the
install-to-admission gap and the exit tick are unprotected (`AI-490`). A
player's cast refused for mana stays at progress 2 with pending 0 and is
dropped on the third pass; the completion byte is 1 in a unit without a cast in
flight, so the endless retry needs a byte that a save brings in (`MAGIC-312`, `AI-1910`). The setter of
opcode 0x1b stores pending 0, as no direct callee read names `ebx` (`AI-514`),
and the setter of 0x1d reaches a member routine that stores command state 0xa and
pending 0 on every path (`AI-515`); the group-pass stores read are pending 4 and 1
for command state 8, 6 and 0xb for state 0xc and 1 for state 0xa, and the helpers
can leave other kinds, including 5 to 9 (Medium, `AI-514`, `AI-515`; these amend
`AI-501`). The group pass
writes pending 1 or 7 for command state 2 and 0xf for state 0xf (`AI-502`). A scroll cast pays no mana
(`MAGIC-317`).

A second scroll used while a scroll cast runs (action word 0xd or 0xe, completion 0) is taken from the pack at use, one unit, and its store at `actor+0x68` replaces the first scroll's pointer; the first scroll is not returned. Its Spell goes to the setters as the next order, the running cast completes with its own Spell, and the cast tail releases the second scroll. The second cast then installs with `+0x68` zero and pays mana like a book cast for a caster the mage predicate accepts. In the unguarded gap and exit tick a matching scroll instead cancels the active cast and returns the first scroll (High / Medium, `AI-1222`).

A creature's draw during its own strike writes only order-record fields in the bodies listed.
The strike at progress 1 or 2 runs to the end of its recovery; on the next tick the executor
clears progress, and on the tick after that it can enter at progress 0 and read the drawn kind,
provided the actor tick does not skip the executor call (`actor+0x3c` is 0), `session+0xb388`
or `grpAI+0x45` is nonzero, and the executor tail has not stored pending 0 (`mover+0x98` set,
`AI-511`); the tick is not observed (Medium, `AI-762`). Until that read a later group pass can
draw again, the withdrawal tail can store kind 1, and a player setter or LOAD can replace the
order; the last write is executed. The writer list is composed from earlier claims, not a
census of `ord+0x08` writes (Medium, `AI-763`). In the 25 bodies censused by literal
displacement, no operand tests the member's own progress, phase, countdown or completion; callee
gates and computed bases are not covered, only 8 of the 25 bodies are committed as listings,
and the action-word stores in the state arm and the order-4 arm are rebuilt from progress on
every pass (Medium, `AI-764`). A hit stores only the turn flag `ord+0x54`, the attacker cell
`ord+0x58` and `ord+0x5a`; the only reader of the flag found is the routine called under
pending kind 0xb and in reacquisition (readers by displacement were censused in 25 bodies, and
the order serializer copies the byte), and the routine the hit reaches next is unread, so a
pending cast order is taken to keep its kind, operands and read tick (Medium, `AI-765`).

## A unit acting without a new order

The routine that can start an attack or a cast for a unit without a new order
is chosen by its group's order byte (`AI-517`): order 0 runs the unit's own
state arm, orders 1, 2, 3, 4, 5 and 0x11 run a group arm, once per AI pass (`AI-526`). The table and the
arms are read (High); that no other path acts for a unit is Medium: the 7 of the 37 call sites of the three
acting routines that were unplaced lie in withdrawal actions and in bodies with no caller (`AI-517`, `AI-549`). A player's own groups start at order 3, so the default idle unit runs the
order 3 arm (scorer `R0153`, veto `R0252`) and engages what is already in reach; the standing acquisition
below applies after an order that leaves group order 0 or 4 (`AI-517`, `AI-518`). Standing
acquisition builds its candidate set from the sight stamp, caps the pick at
reach, and stores pending 6, the target and the reach; it stores no progress,
phase, action word or completion, and the strike or cast starts at the next
executor pass at progress 0 (`AI-518`). A human owner's unit with no pick runs
the heal arm (`MAGIC-320`), which passes over Catapult and Ballista alone for a zero regeneration word (`MAGIC-485`); a unit left in state 0xb engages what stands near its
post and returns to it otherwise; Guard stores 0xb with group order 1, so only the
patrol or a group of order 0 reaches that evaluator (`AI-525`, Medium). The engage
rolls the unit's spell slots each time it runs, and a hit stores a cast on the order
record (`MAGIC-322`; Medium that a human owner's unit casts this way in play); an armed cast cursor stores nothing on the unit (`MAGIC-321`). Every id picked this way takes order row 8 and needs the edge-to-edge gap within the spell's own range `Spell+9`; the pick compares no distance (`AI-1646`).

The group pass of order 4 (Move) stores the move again for a member that has not
arrived and runs no acquisition before arrival or before the route ends on the
member's own cell; after arrival every pass runs acquisition and none re-issues
the move (`AI-519`). That re-issue tests nothing but `ord+0x50`; `grpAI+0x44` gates only `ord+0x6c` (`AI-649`). Move and Swarm
walk at command state 1, Guard at 0xb, Defend escorts at 8 and script Follow at 0x11 (`AI-648`). On a refused
route the tail stands state 1 down to 0xc and sends the others to the reacquisition (`AI-649`; its sentence on the later refusal is superseded). What follows
depends on the search that refused (Medium across passes). A static-search refusal leaves `mover+0x90` = 1 on
the member's own cell, so the next order 4 pass latches it through path (b) and it acquires from then on,
unless the member reset's claim release clears `mover+0x76` on the refused pass and the walk is re-issued (`AI-658`, Medium). A near-search refusal leaves `mover+0x90` = 0, so every group pass re-issues the walk (`ord+8` = 1,
the same `ord+0xa`, `ord+0x6c` when `grpAI+0x44` is set, nothing else, `AI-660`); each re-issued walk is refused
again and, from the second refusal, the tail's reacquisition installs a strike when facing and reach hold
(`AI-659`, `AI-524`, `AI-541`). There is no group-pass attack-move. Being struck changes no step of this for a
human participant's member; the withdrawal tail after the arm replaces the walk with a flee walk (`AI-661`). The change of relation by a hit opens the filter of candidates for a neutral attacker only: it tests bit 0.
Swarm and Roam with an empty candidate set reach this through the order 4 arm, which ignores its cell
argument; Guard and script Swarm re-issue without a latch, Guard reaching `R0004` on its first refusal (`AI-662`).
A latched member meets a hostile in reach only at a group pass: the acquisition stores `ord+8` = 6 and
the victim, and row 6 then sets action 3 (strike) or 1 (turn). A cycling member meets it on its next
refusal through `R0004` in the same pass. For a found route the walk keeps the requested target in
`mover+0x74` and the route's tail cell in `mover+0x76`; the stepper's claim `mover+0x80` holds the
next cell. A claim release on a centred refused member zeroes `mover+0x76`, so path (b) fails and
the member cycles until `mover+9` forces a new static search. A refusal on a group tick waits 15 ticks
at state 0xc with `ord+8` = 0. Below the Wimpy bound the walker tail stores `ord+8` = 1 and a flee
cell without changing `actor+0x50`, which stays 3 under an attack order and 1 under a Move (`AI-1112`,
Medium across passes). Orders 1 and 3 engage a scored victim
with pending 5; order 1 walks a member away from its post home, order 3 stores no
walk (`AI-520`). Order 5 runs the order 3 split when the candidate build found
something and the order 4 arm when it found nothing (`AI-520`, `AI-519`). Under orders 3 and 5 a
human participant's member with no group-assigned target gets only the heal branch `R0015`: pending 0
without a book, mana above its floor, Heal or a damaged ally, else pending 8 on itself or on the first
damaged ally in the spell's range, with the cost tested at the cast admission. Order 3 runs that split
whatever the candidate count; order 5 becomes the Move arm when the candidate count is 0 (the count includes corpses) (`AI-1113`).
The group target goes under order 5 to every member while a candidate exists, except a member of reach at most 1
whose domain row vetoes every candidate, and under order 3 only to a member with a candidate within its reach; the
neither scorer loads an owner field (`AI-1258`; Medium for the composed outcome). Both heal paths store `ord+0x60` = 1, so the kind 8 install skips the
reset `R0401`: pending 8 and the command state stay, a refused admission repeats the install every four executor
passes while `actor+0x136` is set, until the mana reaches the cost (Medium: the step, the tail and the action body are
unread), and a heal stored mid-step is installed after the step reaches a cell centre (`AI-1259`; Medium). Order 0
maps the command states to engage, acquire, re-issue and cast arms, and a
victim at action 0x10 stands a state 3 member down to state 0xc and acquisition
in the same call (`AI-521`). The executor tail body `R0016` names no group order operand (High for that body; its
callees `R0019` and `R0162` have no store in their own bodies, `AI-849`, High); when the mover raises its refusal word it stands state 1 down to
0xc through three member resets (desired facing := current facing, `actor+0x54`, `ord+0x60` and mover `+0x7c` := 0, a
possible claim release; no direct store to `actor+0x54`), advances the patrol for 0xa, stores progress 0xff for 0x17 and
reacquires for every other state (`AI-541`, `AI-527`). The reacquisition picks the candidate with the least `R0115`
value (turn cost; `R0115`, `R0051` and `R0021` are read whole and add no order store in their own instructions; `R0021` stores list-node words through its list argument and calls `R0036` and `R1355`, `AI-849`), installs the strike (progress 1, action 3)
when facing and reach hold and turns in place otherwise; a mage-mask actor with reach below 2 and `Player+0x28` zero
stores pending 0 and neither strikes nor turns. The six bodies read (`R0016`, `R0004`, `R0005`, `R0250`,
`R0205`, `R0041`) call no walk routine and name no group order operand (High for those bodies, Medium for their
unread callees) (`AI-542`). The word is raised at three sites (`AI-543`); the other 83 census rows that write at
`+0x98` store into no mover found (`AI-545`, Medium); the path
search leaves its list empty at the exits `AI-544` lists. A Move stores `ord+0x50` = 0
for every member (`AI-519`). A kind-8 cast approaches through `R0042` and `R0043` toward `ord+0x28`, which
stores `mover+0x7c`; a kind-9 cast approaches through `R0087` and `R0178` toward the cell `ord+0x3c`, whose
bodies store no `mover+0x7c`; both pass the reach byte `ord+0x14` (`MAGIC-538`). The pursuit fields `mover+0x7c`,
`+0x8a`, `+0x8c`, `+0x78`, `+0x09`, `+0x74` and `+0x76` are saved and restored raw with the mover; LOAD replaces a
nonzero `mover+0x7c` only on an identity-map hit and otherwise keeps the saved value (`SAV-1465`). After a row 5
refusal an off-centre actor steps at progress 3; the next refused progress-0 pass calls `R0043` with the same victim,
which skips the victim-change block when `mover+0x7c` already holds it (`AI-1091`). The group pass runs once per 16
counter values against one executor pass per actor tick, and a centred pickup with +0x98 clear completes before idle acquisition (`AI-1092` as amended, Medium). A cast between admission and release
lives in actor `+0x54`, `+0x58`, `+0x5c` or `+0x60`/`+0x61`, `+0x64`, `+0x68`, `+0x6c` and `+0x136`; a draw during
the creature's own cast writes only order-record fields, which the executor reads after recovery; `+0x44` is no part of a cast in flight (`AI-1093`). After
`R0393` hands back to `R0009` the outer selector writes kind 5 and an inner pick's fields survive; in one tick
the group pass runs before `R0193`, whose actor slots run the executor and then the cast arm (`AI-1094`, Medium).
A spell-weapon release ignores the application's return and enters recovery on every path (`MAGIC-540`); a kind-8
cast at a dead or removed target proceeds and a mana refusal retries until `ord+0x15` exceeds 2 with completion 1
(`MAGIC-541`, Medium). The pursuit's picker B reads a moving victim's live centre with single-precision slope and
chopping conversions (`MOVE-230`). Its north/south arm divides dx by dy with no zero test, so coincident centres
(code 14, the north edge) divide 0 by 0; only the east/west arm replaces a zero divisor, and the value after the
division is Unknown (`AI-1357`). The startup hook `L03697` requests 53-bit precision; later runtime requests
(`FAME-027`) were not read, and the word in force at the slope store stays Unknown (`MISSION-107`, Medium / Unknown).
The request routine `L03714` has one other rel32 call, `L03763`, in an entry with no direct reference (`TEXT-254`,
`ANIM-440`).
The same `_ftol` turns the ground sack's `log10` error values for a value of 0 or below into frame byte 0 if the word
has the invalid mask set (`ITEM-320`; the word was not observed); the six frames that byte selects grow with the index by literal-pixel count (`ITEM-321`). 53 and 64 bits give the same cell; 24 bits move the first probed cell by one in rare cases. The precision matters only at 24 bits, and then by one cell in rare cases (MISSION-107).

A human participant's member with no group target gets no command-state store from orders 1 and 2: at its post or cell it runs the heal arm, off it `ord+8` = 1 and `ord+0xa`. Order 4 stores state 0xc, the post and `ord+8` = 0 only on its arrival or latch pass, where `mover+0x7c` becomes 0; in `L06931..L18337` `mover+0x7c` changes only there (Medium for callees outside the arms): no store at displacement 0x7c lies in the arms of orders 1, 2 and 5 or in `R0022..L20107` (`AI-1294`). Group LOAD (`L08194`) appends members after restoring the Group's AI block, so a Group saved at order 4 receives members at order 4 (High). Of the other 14 rel32 sites, `L10367`, `L16260` and `R0432`'s caller were read; the join walk `L10369` and the spawner's keyed Group add to an existing Group whose order was not read (Medium that no other site adds to a Group at order 4). The add writes only `actor+0x70` of the member (`AI-1295`). A refused kind-8 approach stores `ord+8` = 0 and reacquires with `actor+0x50` unchanged; `ord+0xc` changes only on a pick, and the state arm re-stores kind 8 at the next AI-slot pass (`AI-1296`, Medium).

A Move onto an adjacent cell that a hostile holds stays a Move: the walk is refused beside the cell, the unit stands down and the Move is re-issued, and from the second refusal the reacquisition strikes a hostile in reach, normally the occupant (AI-1221).

A strike starts at progress 0 behind a gate that needs the facing byte equal to
the direction to the target and the edge distance within reach; the action body
then winds up, releases on a reach test with no facing or mover access, and
recovers, while progress 1 and 2 hold the unit (`AI-522`). The swing start of an
invisible attacker, on the path where the target test at `+0x74` fails or `R0408` or `R0442` returns zero (otherwise the cast admission, which does the same unless the target is the caster), sets the counter of each of its invisibility effects (effect id 15, read as invisibility, Medium) to 1, after
the gate and the dispatch; the effect tick of the next update ends the invisibility, before the
impact reach check (`AI-998`, which amends `AI-522`'s reading of that loop). The hit routine is a
damage computation called by the strike executor and the effect applier; it stores
the attacker pointer and calls the hook, which sets the turn flag, the attacker's
cell and the diplomacy flip and stores no pending kind or target (`AI-523`,
`AI-546`). The flip tests and sets each of the two matrix cells on its own (`AI-1218`). The hook's three direct callers pass the striker or the effect's source or caster, and no `.rdata` or `.data`
dword equals its address (Medium for the whole image: `.text` tables and `push` or `mov` immediates are not scanned); in
the bodies read a poison tick and Drain Life lower health without it (Medium: their callees are unread and other
damage-over-time routes are not enumerated) (`AI-650`). The Drain Life arm's own instructions have no
health store, hook or flip on the paths that leave when the target's slot `+0x2c` returns zero or
its rolled amount is 0 or less; the callees of that slot and of the amount are unread, and slot `+0x64` of the
three classes holding the hit routine is a stub in one and a routine with unread helpers in two
(Medium for anything below them; the caster's and the attacker's classes are not matched to them)
(`AI-826`, `AI-827`). With a null attacker the hit routine stores no attacker pointer and calls no hook (`HERO-205`). A timed effect's owner is a raw pointer, and the poison tick clears it, without credit, when the owner's health word is below zero (`MAGIC-454`). The turn flag forces one random idle turn; no reader of the attacker
pointer found starts or changes an order, a strike, a cast or a withdrawal (`AI-547`,
Medium). The withdrawal tests run for every member of every group order byte
(`AI-548`); their thresholds start from the authored `Withdraw` and `Wimpy` values (`AI-WITHDRAW-027`) and the Wimpy
command sets the sending Player's actors' `Withdraw` to 0, 10 or 30 % of `healthMax` and `Wimpy` to 0
(`AI-CLASS-030`, `AI-720`); no other writer was found in functions holding an order-record operand
(`AI-721`, Medium). The town save writes the option leaves, `Wimpy` among them, from the current
fields, none an immediate: each is read from a live field or a predicate at SAVE (the fields may have been set from the loaded file earlier, `AI-720`; `SAV-1470`). Both LOAD consumers store the
option leaves back into the same fields, and the mission consumer reconciles the panel leaves
(`SAV-1485`, `SAV-1486`) and restores the player's name (`UNIT-686`). The earlier unplaced call sites
are placed (`AI-549`).
The refused-route and hit responses per command state are summarised in `AI-550`.

The function inventory's call closure from the order machine's roots is a lower bound: it holds 179 functions to depth 3 and 264 to depth 6, and at depth 30 553 functions with 223 not cited and 9 doc-only; it omits code in the gaps between inventory functions (`AI-567`, Medium; `AI-568` is partially retracted, its reach inference narrowed by `AI-586`). Of the 54 not-cited and doc-only members to depth 6, read whole, none has an operand at ten actor displacements; stores through argument pointers, block copies and 16 unread callees are outside that search, and no order-record field was searched (`AI-569`). The group-pass candidate-list builder's own instructions store nothing at an actor, mover or order-record displacement (`AI-571`, as `AI-336`). `R0181` writes nothing on any construction path (`AI-CLASS-029`); `R0186` and `R0187` overwrite `ord+0x40` and `+0x44` in play (`AI-CLASS-030`, `AI-572`). `L14677` stores progress 2 on a cast path and has no reaching site in the scans (`AI-570`, Medium); the CRT utilities store no order word (`AI-573`); the allocator behind them passes flags 0 to `HeapAlloc` and requests no zeroing; the contents are Unknown (`PARTY-055`, Medium). In the order-by-state table the step-callee, shared-mover-word, candidate-list and threshold-writer cells widen from U to R; no answer is reversed (`AI-574`, Medium).

The 162 inventory gaps of `L15031..L14887` decode to 483 sweep segments (`AI-585`, High for that census), which a positional grouping (Medium) attaches to 182 entries, 160 of them tail-attributed to the preceding inventory function by the preregistration. 159 of the 182 have no incoming rel32 edge (fall-through and rel8 jumps from the preceding function not examined), none is reached from the 17 roots by direct edges, and 11 VA dwords that equal a segment start are unclassified (`AI-586`, Medium). The 51 with an operand at the ten actor displacements hold no store-form operand there in an operand search over linear-sweep listings with the base register untyped; 48 of the 51 are not read whole (`AI-587`, Medium). `R1352` and `L13333` are read whole (`AI-588`). The order-by-state table keeps its answers; the gap code's reach, move-setter, group-pass and shared-mover cells stay U (`AI-589`, `AI-574`, Medium).

A descent from every inventory function and from the starts inside the 182 gap entries, with raw scans of rel32 sites, VA dwords in five sections and `.text` immediates, reaches 299 of their 43668 bytes from inventory functions and 420 more through call, jump, immediate or data-pointer references; 37740 bytes are held by nodes that no live code references, 1292 are switch and index tables and 3626 padding (`AI-597`, Medium). Three entries are continuations that begin at the entry, six more are entered inside by the descent of the preceding inventory function, and the rest have no reference in the scans run (rules fixed after data; `AI-597`, Medium); one inventory function, `R2230`, calls a gap entry (`AI-586`; `AI-568` is partially retracted). The tail blocks read are function epilogues with no actor, order-record or mover operand, and none belongs to a function of the depth-3 closure (`AI-599`, Medium). Ten of the 11 VA dwords are function-pointer operands and one is a slot beside the dword `0x19930520` whose role is not discriminated; the 32 `jmp` sites end short stubs, read as unwind funclets by inference from their shape (`AI-598`, Medium). 85 unreferenced nodes hold an actor-displacement operand and are not read whole; the order-by-state table keeps its answers (`AI-600`, Medium).

## Where a cast starts

The stores that mark a unit's cast as begun are the pending kind 8 or 9 (`R0018`, `R0008`, `R0209`), the command state 0xd or 0xe (the manual setters `R0011` and `R0012`), and the action word 0xd or 0xe with the active Spell (the executor installs `R0016` and `R0013`, the actor body's weapon-backed conversion in `R0037`, and the two script wrappers `R1137` and `R1138`); register-source stores are outside the census, and the kind-9 store at `L15262`, the store at `R1677` and four gap action-word stores are not reduced to a start routine (`AI-609`, Medium). Callers by decoded rel32 site: the manual setters are called only from the player command dispatcher `R0061`; the group pass `R0008` re-issues states 0xd and 0xe and reaches the creature slot draw, the escort healer and the heal arms; the cell and script wrappers have their own callers (`AI-610`, Medium; indirect calls and dword references to the admission and effect entries are open). Six cast stores in gap code have no decoded rel32 site from outside their pieces (`AI-611`, Medium).

For a cast started through the pending kinds 8 and 9 the setters test only the member's parked Spell; the selectors test the Spell cost against mana; the executor tests facing and reach and approaches when the gate fails; the admission refuses only a mage-mask caster without a scroll whose mana is below the cost, and a refused cast retries until the progress-2 exit, which depends on the completion byte `actor+0x136` (`MAGIC-340`, Medium for the outcome). The weapon-backed conversion tests the weapon pointer, `R0408` and the mage mask `R0442` and bypasses the executor gate; the checks of the wrapper and gap starts are unread. A start is reached at executor progress 0 only, so a new order during a step or a cast waits for the step centre or the cast exit; command state 0x17 with `mover+0x98` set ends a cast through the executor tail, and the cause of `mover+0x98` is unread (`MAGIC-341`, `MAGIC-311`, Medium).
The scroll arm of the player's dispatcher (commands 0x25 and 0x26) tests the item and its type byte 0x29, stores the scroll pointer and a parked Spell, and for a cell target undoes both when the Spell row is not a cell Spell, then calls a setter; the helpers it calls other than the record getter `R2173` are unread (`AI-617`, Medium for the composed outcome). It fills the last listed member only; of the others, one that still holds a Spell from a refused book order casts that Spell and the rest stand (`AI-617`). The getter returns null for a list whose dword `+0xc` is zero, so such an item ends the order at `L08617` with the taken unit not returned (`ITEM-259`; Medium that the dword is the effect count, and Medium that the taken unit is not returned: the exit is outside the read window, see `ITEM-259`). The cell and script casts store the action word in a newly built actor in the wrappers; the stores read in the wrapper and constructor bodies write only that actor, but six callees of the constructor are unread and no read shows the actor removed (`AI-618`, Medium for what the new actor does to others). The callers are the cell-entry pass, the record pass, a script arm and two gap pieces, one of them read from a mid-function jump target with its entry unread; no decoded rel32 branch reaches the second-wrapper arms of the first two callers except the test of the always-one `R2078`, and indirect jumps into them were not searched (`AI-618`). The helpers the admission calls test the Spell row's parameter 4 and a bit of the actor; none tests range or sight (`MAGIC-348`). Seven gap stores are setters or install copies with no outside rel32 caller except `L00012 -> R0005`, whose reach to `L15264` is not shown (`AI-619`, Medium for reach), and no dword reference reaches the listed entries except the action body's three class-table slots (`AI-620`). Four of the 72 exact stores of `mover+0x98` (the step starts) were read; the executor tail clears it, and the other 68 stores are unread (`MOVE-171`, Medium).

The application of a cast builds its point from the Position record that the pointer at `target+0x10` designates; a target whose body size is 2 or more has it moved by (size-1)*128 - 1 fine units per axis (`MAGIC-449`). Three call sites reach the application, and the area spells, Teleport and Control Spirit are the ones that read the point (`MAGIC-450`); only the Units rows of `MAGIC-451` have a size above 1 (High for the instructions and table rows; Medium for completeness: three instruments agree and a call through a computed address is not covered, 62 Units rows carry no value and are read as size 1, and the receivers of `vt+0x1c` are the 20 vtables of `AI-557` only). For a creature of side 2 at rest the record is its anchor cell with fine 255 on both axes, and a SAVE in the flight holds it.

## Admitted cast continuation

Progress 2 does not reinstall from a changed pending order. The struck hook
writes retaliation bookkeeping; Stone Curse parks only progress zero.
Caster HP at most zero bypasses release and replaces the countdown for dying.
The mover-failure tail and external callbacks remain open interruption routes.
Local branches are High; composed continuation is Medium. — AI-666

The progress 2 executor arm holds no call and ends in the tail, so the tail's `mover+0x98` branch can run during a cast only when the flag was set outside an executor pass (Medium for the entry value; High for the arm). — AI-928

Player and creature kind-8/9 casts use the same progress-2 phase body and
release calls. Retention selects parent-command reset; selectors can aim
at victim, self or cell. Other special starts remain Unknown. — AI-667

## Refused flight and a scroll cast in melee

Under explicit Retreat a refused flee walk reaches the tail's reacquisition, which installs a strike on a hostile at reach when the in-position gate passes and otherwise turns toward it; the next pending move waits while progress is 1 (Medium: composed from listings; the in-position gate is a facing and reach test, AI-865). A unit under its Wimpy bound holding command state 1 is stood down instead (Medium); a unit holding an attack (3) or stand (0xc) command takes the strike path (Medium, AI-929). — AI-798

The strike's reach test at impact reads the target's current cell and sub-cell bytes, so a target between tiles is measured at the cell and sub-cell bytes of its Position record, which the step writes (High / Medium); the blow lands when reach >= d, equality included (reach r: `E` up to 256r+191 sub-cell steps (`E`: the larger axis difference of the centres minus `(sA + sT) * 128 - 256`; the centre gap for two actors of side 1)). — AI-997

A Teleport scroll used in melee installs only after the strike leaves progress 1. The relocation stands the unit down and keeps its target pointer (Medium); values per sub-tick are Unknown. — AI-799

At the use the scroll's setter stops the strike action (`+0x54` = 0) and keeps its phase; after relocation `R0044` leaves action 0, state 0xc, pending 0 and progress 2, and the arm stores phase 7, which runs out under the executor's progress-2 re-store of the action word (`MAGIC-659`, Medium).

The scroll's cell setter stores command state 0xe and pending 0, not kind 9; the group-pass arm for state 0xe stores kind 9 at the next group pass; the kind 9 install resets to state 0xc and pending 0 and keeps `actor+0x5c` (High for the stores, Medium for the sequence; values per sub-tick are Unknown). — AI-1261, amending AI-799

The computer mage's Heal list is built centre cell first with no identity test (High); whether it holds the caster is Medium. — AI-800

A staged area spell cast by an order lands its first stage one world step after the applying step (Medium: the registration is a list append with no drive call, AI-870; the area pass list rests on MAGIC-463). — MAGIC-463

## Scan radii of guard, defender and retreat (first game)

The guard post and the defender's cover scan the block of radius `mover+8` about the post and about the protected unit; the two retreat predicates use the wounded unit's own `mover+8`, or the literal 2 for the Withdraw threshold, and no read branch substitutes a default for the byte. — AI-810

The retreat predicates keep an invisible enemy when any groupmate's See-invisible byte reaches its distance. — AI-815

The defender arm hands the protected unit to cover when `actor+0x140` is zero; with a spell book it first tries the `R0305` spell branch, and cover runs when no spell is chosen. Cover engages the nearest flier if one remains, else the nearest unit. — AI-812

Cover and the invisibility test measure distance edge to edge in sub-cell steps. — AI-813

Each of the five `R0020` calls in the six cast-chain windows gathers occupants around the actor's own cell (AI-862; AI-796, Medium). A Heal list holds a slot `+4` caster (movement domain 1 or 2) only when registered in its cell record (AI-866; AI-800, Medium). The reacquisition's in-position gate tests facing against direction and distance against reach (AI-865; AI-798), and its AI-owned no-winner exit stores `ord+8` = 0xb and runs the idle turn `R0205` (AI-864). The executor body holds two timer-import calls and two table jumps, and the admission body one size-getter call; the executor's direct callees are unread (AI-868, Medium). The Darkness area loops pass the area object that carries the caster, for the first stage and for later stages while the caster's `+0x14` is nonzero (AI-867, Medium for later stages); two of the three rel32 calls of the cast arm pass the actor that holds the spell object, the third its caller's argument (AI-1264, Medium). The candidate list of cover and engage is built by bodies that load none of the six health and state offsets searched (AI-872; AI-812, Medium). A unit at health 0 or below stays listed until the teardown clears its slot at health -10 or below; a body at -1 to -9 decays to -10 (HERO-DECAY-069), one at exactly 0 stays (HERO-ZERO-070); Medium for the callers of `R0865` not read. Cover's flier test sees slot `+4` entries only (AI-1260, amending AI-866).

A cell holds one ground actor, one flier, one structure and one sack; a cloud reaches only the ground actor, while the staged and blast area loops pass the ground actor, the flier and the structure of each covered cell (MAGIC-616).

The cell-record recompute `R0453` sets bit 5 of the plane byte of a cell whose record exists (`AI-943`), and the occupy `R0458` calls it after each slot write-back, so a completed ground placement leaves the bit set (`AI-944`, Medium); eight displacement stores of the plane byte in unread routines remain open (`AI-943`, where setters written through a register are not in the census).

In `R0184` the only store with displacement `0x3c` from its entry to `L18401` is the matched-name type-record store (AI-924, Medium).

Spell-choice reads: the area-object registration only appends a node, so no stage runs at registration if the registration list is the list the area pass walks (AI-922, Medium for that identity); a placed ground caster sits in slot `+4` of its base cell and is in the Heal list when the plane byte of its cell has bit 5 set (the record-exists bit, confirmed for the recompute by AI-943) and the occupy did not stop at a taken cell (AI-923, AI-866, AI-697); `R0184` holds one `0x3c` store (AI-924); each is Medium for completeness.

A lone hostile flier of domain 3 (Dragon, Bat_Sonic created from `Data.bin`) never starts an automatic withdrawal: the Wimpy and Withdraw tests count only the ground slot of each cell and test no flier class (AI-1219).

Spell-choice and cast-entry reads: AI-922, AI-923, AI-924, AI-925, AI-926, AI-927.

Withdrawal and retreat reads: the callee `R1362` that follows the slot store in each occupy arm (body unread) has four direct call sites, all in the occupy (AI-942, Medium; a computed call is not excluded); within the routines read (AI-947, AI-950, Medium) 38 decoded routines that load the scratch record store neither occupant slot through the scratch base and their capped tails store nothing there (AI-947, AI-949), and the release `R0057` clears slot `+4` or `+8` with no identity compare (AI-950, High / Medium); the direct callees of the retreat tail and its nine immediate-26 sites load no spell id in their own bodies (AI-948, Medium); the closure below the callees and the ordinary cast pick stay as AI-816 states, and the direct callee `R0009` calls the cast table; four of the callees, `L08089`, `R0027`, `R0028` and `R0029`, are read as the corpse-list iterator of the Control Spirit arm (MAGIC-539); a corpse that is not torn down and is alone in the retreat square gives a zero positive-HP count, and whether this occurs in play is Unknown (AI-945, Medium), and the list count byte does not wrap for a radius byte of 7 or less (AI-946).

## Heal cast entries and their mana gates (first game)

The cast entries that start a Heal are the computer mage's support arm, which tests mana above the constant 10 (AI-963), the participant arm, which tests mana above the floor word (AI-964), and the defender's heal, which tests the record cost against mana (AI-965). The buff tail, the slot caster arm and the unreached segment `L14677` also hold a Heal cast (AI-966); the routes were first listed in AI-788 and the lookup census is AI-962. Every path with a live route stores pending kind 8 through the cast install (AI-967), and the cast admission runs after it. With no Heal in the book the first two return; the defender's heal reads a null record when the protected unit is damaged (AI-969).

Heal decision claims for this machine: AI-962, AI-963, AI-964, AI-965, AI-966, AI-967, AI-968, AI-969; the routes they extend were first listed in AI-788. The table is on [behavior.md](behavior.md).

## Retreat with no route

A unit under explicit Retreat (state `0x16`) whose flee walk is refused keeps state `0x16`. The executor tail stores pending kind 0 and calls `R0004`, which strikes or turns toward a hostile inside reach. Without a pick it stores pending kind `0xb` for an AI owner's unit and 0 for a human owner's unit; a human participant's refused member also runs the walker tail's withdrawal after the arm on the same pass. Each Retreat group pass with a positive-health entry in the occupancy square writes the flee move again; whether each such walk is refused again depends on `mover+0x90`, `mover+0x76` and `mover+9`, which are not read for state `0x16`. The install overwrites a patrol or escort command state; the patrol list and the escort fields are not among the stores the install is read to make (AI-1076, AI-659, AI-661, Medium).

A mage's weapon cast ordered at a Building spends no mana and is applied through `R0003`, except for spell id 14, which the admission `R0268` applies over the collector list; what that list holds for a Building target is unread (MAGIC-516, Medium). The four Building constructors install one vtable whose slot targets `+0x2c` and `+0x34` are read as false and true (MAGIC-528), so ids 1 and 13 reach the Building rule, which changes the state words when its result is positive (MAGIC-531); the selector of id 14 loads a pointer at `+0x158` and stores through it, and the id 20 child writes at `+0x144` and `+0x150`, past a Building from the allocation at `L19151` (0x6c bytes) (MAGIC-529, MAGIC-530, Medium). The load's archive creators call no cast-time effect constructor; each has one caller, inside `R0003` (SAV-1459). A point-spell kill credited after the PointEffect tail pays the killing spell's own Sphere (MAGIC-517, Medium). The Building deletion slot starts at R1833. The Token base destructor is R1130 (UNIT-938). The queued Stone Curse child receives the Building itself on the second PointEffect branch (Medium). The cast takes no mana; whether it goes on depends on a word past the end of the Building.

An attack order on a Building by a mage whose weapon carries a Spell is not refused by the guard: reach above 1 reads matrix row 0, which has no zero, and the Building's `vt+0x20` is 0. Fire Arrow and Lightning then take max(B+r-5, 0) hit points with r drawn from 0..S; 11 of the 22 Fire Arrow cells of the Humans table with the mage bit can take 0 (the Generator table holds 4 more, 2 with minimum 0) (Medium, `MAGIC-617`). In a run of the EN original, at one Tower with one hero, a main-view click under the attack cursor built the move order `0x16` (High / Medium, `AI-1232`) and two minimap clicks built no order (Medium, `AI-1233`), so no attack order on a Building was received and the weapon Spell did not strike the Tower (Medium, `MAGIC-622`); group and script orders and other Buildings were not tried.

Both cast setters (`R0011` at a unit, `R0012` at a cell) move each member's parked Spell `actor+0x44` into `ord+0x30` and store `+0x44` = 0; in an order's cast the field is 0 from the setter on, through walk, wind-up and recovery; in play only a refused book order at a cell leaves it set, for the next cast order alone to read, and that order has already put its units into a new Group of order 0 (SAV-1545 as amended, High / Medium). A creature's cast and an automatic cast neither fill nor clear it (AI-1093 as amended). The kind-9 install copies `ord+0x3c`/`ord+0x3d` into `actor+0x60`/`+0x61`, which phase 0 passes to the admission (SAV-1546). The group pass reads `ord+0x10` at member states 8 and 0x11, stands the member down when that actor's action word is 0x10 and passes it to `R0139`; on one path it rewrites `ord+0x68` with `ord+8` = 0xf (AI-1146). The routines `R0054` and `R0043` write mover `+0x06`, `+0x70`, `+0x9c`, `+0x94` and `+0x96`, and the step-entry and claim routines copy Position bytes into mover `+0x72` and `+0x82..+0x89` (MOVE-240, MOVE-241).

A saved route list is consumed by the step routines of the dynamic list: the first node is popped only when the unit stands on its cell centre, and no distance test exists in those four routines (SAV-1577). In its own span the search driver `R0053` holds no list-node read and no distance test either: in the walk arm `R0178` a far static head is followed through the near search only when the static list holds more than 5 nodes, and with 5 or fewer the near search aims at the final cell (MOVE-283, amending SAV-1577; walk arm only, the pursuit walk `R0043` is not covered (SAV-1590, AI-885); Medium: the driver's callees and the extractors were not read, and for the route after a load).

A Control Spirit raise from a corpse whose health maximum is 0 or 1 leaves the Ghost at health 0, with no test in the instructions read up to the jump to `L05879` (the arm's tail is unread, Medium; MAGIC-570). A weapon-borne area release is centred on a copy of the victim's Position record and faces from the caster's cell toward it; the wrapper's point bytes 0 and 0 reach only a null victim (MAGIC-571). The image requests 53-bit x87 precision at startup; the setter, three reloads of 0x27F, the merge helper, the chop pair and the `fninit` entry are read; four of the 20 merge-helper sites hold 64-bit with a restore site; 2 `fldenv`, 2 `frstor`, most other `fldcw` and 16 merge-helper sites are unread (Medium; MAGIC-572).

In one EN run four book Fire Ball casts by click reached `R0003` with a null target and the clicked cell; the area record was that cell with fine 128, and the stored facing matched the sector rule (`MAGIC-723`, High / Medium). A click on an ogre, a creature of size 2, also gave a cast on its anchor cell (seen once, MAGIC-245). A weapon-borne release was not observed. In one EN run a Fire Ball order on a cell beyond range gave on its first approach sub-tick `ord+8` 9, `ord+0x14` 13 and `ord+0x3c` the cell, with mover `+0x6c` 1 and `+9` 13 (`MAGIC-725`, High / Medium); the distant creature stays Unknown. For a two-cell creature the record is in MAGIC-449.

The watchdog `R1290` calls the join walk `R0065` at `L13863` when `R0070` returns no record for the node, once per three firings that reach the branch after the countdown has reloaded (HERO-255). In the apply routine `R0003` the caster's `vt+0x68` call at `L02776` precedes the arm dispatch, so a refused Heal still reaches it when `[ebp-0x10]` and caster `+0x68` are both zero; the Heal arm calls no award (HERO-256, MAGIC-465).

## Occupy, claim and sack notes (first game)

A size-2 unit's placement tests its whole footprint in two planes and is refused only by a taken cell-record slot, which leaves the cells before the taken one filled (`MISSION-109`, `TERRAIN-315`, `SAV-CELLFAIL-583`, Medium for the composed case).

The claim of the next cell is written in the first call that meets it, before the heading comparison (`MISSION-110`, High / Medium).

A Sack is registered on its cell by a pointer at cell-record payload `+0x10`, not through the unit slots (`ITEM-295`, High / Medium). No read route moves a refused Sack to another cell, and LOAD restores a Sack's cell slot from the saved key with no Dynamic bit 0 test (`SAV-1663`; Medium for no relocation and for LOAD).

After a LOAD the first pursuit pass counts the static route list (`SAV-1590`, Medium). In one EN run of an original
mid-chase save, five pursuers' mover `+0x7c` held the victim's address after LOAD; for four it was read before their
first pass, and that pass kept `+0x8a` (`SAV-1691`, High / Medium; it answers the run `SAV-1465` names).

A joining Player's hero is placed through `R1145` at radius 0 and then at `max(5, trunc(sqrt(N) + 4))`, `N` read as the member count (`PARTY-056`, High / Medium).

## Load, list order and launcher facts

The session override at `+0xb388` is zeroed with no jump between its zeroing and the store in the window `L19919..L19920`; the entry of `R0124` is unread. The two LOAD windows `L19925..L19926` and `L19927..L19928` contain no call of `R0033` or `R0826`; the callees of those windows are unread (`AI-1176`, Medium). The retreat filter walks the member list of the decider's Group as placed by `R0152` (`AI-1177`, Medium). Group members join the tail of their Group list through the calls of `R0152`; a new Group is added to its Player's group list at eleven sites through a node add that matches the tail add (shape match, `AI-1178`, Medium). The launcher of the server thread has no call, branch, immediate or `.rdata` dword reference; 854 register calls and 4 register jumps are unresolved (`AI-1179`, Medium).

Kill credit per killing path for a hero mage: a Lightning kill credited after the PointEffect tail pays Air alone (MAGIC-637, High as code; Medium in play); an area kill pays the Sphere of the row whose id the area's inner effect holds at `+0xc`, stored by `L05470` after the occupant's damage, and the 28 Spells rows of the EN and RU tables name no Blizzard, and the raw bytes of 139 EN and 42 RU installed files hold no ASCII `blizzard` and no cp1251 буран, вьюга, метель or пурга (MAGIC-638, High / Medium).
A hero mage's strike kill (a mage whose weapon has no castSpell; a castSpell weapon casts instead) pays the attacker's live kind `+0xbb` as a Spells id: 0 with no worn element, which the sink refuses, and Fire for a worn kind 1..5 (MAGIC-639, High as code; Medium in play).

A second scroll read while the hero walks to a first scroll's target meets the pre-arm helper outside the guarded state; its compare reads the active Spell `+0x64` with no null test, so with `+0x64` 0 the read is at address 8, with a book Spell of another id the first scroll is lost and the pending Spell replaced, and with the same id that Spell is deleted and the first scroll returned (AI-1273, High as code; Medium in sequence).
With three scrolls, a second read during the first cast's wind-up and a third before the second install give two casts and no mana; a third read after that install and before its admission gives three casts and mana paid once, at the third admission, for a caster for whom the mage predicate holds (`L01998..L14736`) (AI-1274, High / Medium). The return after a matching book cast also deletes the Spell object of the book.

One Fire Ball blast applies to the ground unit and the flier of the target cell (slots `+4` then `+8`, no domain test before the damage), and to a two-cell-wide unit once per footprint cell inside the 3x3 square, each time with base and spread divided by 4 (MAGIC-640, High as code; Medium for shipped classes).

With a fire-key armour worn after a plain sword a blow carries kind 1 (Fire) with the armour's base and spread; taking the armour off keeps them, a plain dagger taken up sets kind 0 and no elemental part, a save and load keep the state, and no routine re-walks the worn items (ITEM-323, High as code; Medium composed).

## Mage slot draw and a computer group's return (first game)

The engage selector's slot draw and the Mind-gated pick `R0393` are reached, over rel32 and dword references, only from the AI pass, so they run only on AI-pass ticks (`AI-1267`, High / Medium). A computer actor with the mage bit, reach below 2 and filled slots draws its slots at each selector call of an AI pass (no known build makes such an actor); under group order 0 the draw stops at the pass that reads the victim dead, under group orders 1, 2, 3 and 5 it can continue at a corpse, and a miss runs `R0393` (`AI-1268`, Medium). The writers found are the class setup at construction, a LOAD and three block re-creations (the carry importer, the join walk and the repair replace the order block with a zeroed one); when the re-creations run, and on which actors, is not read here (`MAGIC-633`, High / Medium; it amends `AI-341`, partially retracted for two accesses of another structure).

When `[L00285]+0x0c` is nonzero (the map sets it: type-0 dword `+0x70` above 1), map load gives every nonempty group of a Player whose `+0x28` is nonzero (read as computer control, Medium) an Outpost at the truncated mean member cell, with one entry per member and a countdown of 120 (`MISSION-112`, High / Medium). A felled body is torn down `dyingTime` sub-ticks after death once its health is at or below -10, and then decays through stages 2..5 at one point per two full ticks (`UNIT-214`, High / Medium). When the last member of the group is torn down, the Outpost rebuilds every entry as a new actor at the 121st phase-12 step, seated by a random-then-raster search around its cell; a member whose search fails stays away until the next build (`MISSION-113`, High / Medium). The gate word comes from the map: 0 for every campaign map, 1 for a map made for more than one player.

No Effect-class token body read (poison token 8, sight tokens `0xc` and `0x11`, key slot `+0x48`) calls the struck hook, the resolver or DirectDamage directly, and their callees are partly unread; the hook's callers are the resolver, the PointEffect tick and the AreaEffect occupant tail (AI-1276, High / Medium).

Of the three dword stores of 2 at `[reg+8]` outside the order code, one is an AreaEffect field (Distribution 5) and two write records of `L21227` and of the third argument of `R0535` (callers unread); no read routine stores pending order 2 for a Prismatic Spray, whose caster holds its own Group or, built by `R0914`, none (AI-1277, High / Medium).

With a Building victim the swing start runs as for a unit: an invisible attacker's id-15 counter is set to 1 at `L14864` when the Building has an owner, and left when its owner word is 0 (AI-1278, Medium).

The struck hook's point-spell route is gated by PointEffect `+0x41`, 0 exactly for a Defensive spell, and the Effect key slot `+0x48` calls no hook directly (AI-650 as amended).

PointEffect byte `+0x41` is 1 from both SpellEffect base constructors and `(Spell+0x0a == 0)` from the one builder store `L06026`, is saved and loaded with the effect, and when 0 skips the tick's credit stores and struck-hook call, so the tick's credit stores and hook call are skipped for a Defensive point spell; the child's resolver path is separate (AI-650, MAGIC-637; MAGIC-643, High / Medium).

At a cast release the stored target `actor+0x5c` is passed as is; the prelude of the apply tests the target only against null (MAGIC-644; arms of ids 20, 6, 11 read it further, MAGIC-482); what a deleted target does is Unknown.

Of the shipped weapon spells, Fire Arrow, Lightning and Stone Curse read the target's virtual predicates `vt+0x2c` and `vt+0x34`, its owner and, for Stone Curse, the word `+0xca` at application, and, in the bodies read, no distance or sight; Prismatic Spray's selector ranks by distance and gates by visibility; the transport flight of Fire Arrow and Lightning is unread (MAGIC-645, Medium).

The join walk `R0065`, read whole, stores nothing at Player `+0x5e..+0x61` in its own body, so the join keeps the recorded drop word; its own calls of the range wrapper are the random `.alm` entry and the two coordinates of the drop block; the placements it calls draw further (SESSION-126, SESS-091; High / Medium).
The drop word of a joiner stays 0; he starts on a random entry of the drop list, and every shipped map has one entry. (SESSION-126)

No read routine rewrites the attackers of a removed or deleted victim (their state, pending order, `ord+0x0c` or `actor+0x5c`); in three code zones no operand of displacement `0x4c` tests the victim's off-map bit 8 and rows 5, 6 and 8 read none, so the next executor pass acts on the raw pointer; seven register loads of that byte in the zones are not followed, and whether a paid scroll is returned is Unknown (AI-1291, Medium). An actor the deleting wrapper `R1388` deletes reaches `HeapFree` or an unread branch
through its vtable slot `+4` with flag 1, while such a pointer is held (AI-1291 as amended by MAGIC-660). Of the 19 operands of displacement `0xb94`, the four that read the veto matrix lie in the two group scorers; displacements `0xb95..0xba3` and 14 operands outside the AI module were not searched or read. The guard post and cover scans list a domain-3 actor only from cell slot `+4`, and the cover scan has its own `vt+0x20` = 3 rule; the standing scan adds 1 to the distance of a `vt+0x20` = 3 candidate in its first list; the reacquisition and the strike read no domain in their own bodies, so that a melee unit strikes a flier on them is an inference with their callees unread (AI-1292, Medium). The routines holding `L16823` and `L02055`, `R2211` (a copy of arm 3) and `L21342` (a score table fill), are named by no rel32 site, dword or immediate in the image and call no order-3 setter; a computed address is not excluded, so their reachability is Medium (AI-1290; AI-910, AI-1258). A manual cast leaves command state 0xc and pending 0 at its install pass and `ord+0x0c` keeps a held victim until a state-0xc pass; whether that pass runs inside the wind-up is Unknown (AI-1293, Medium). The near search aimed at a zeroed `mover+0x76` searches toward cell 0, 0 and, with no label within 7 rings of it, stores `mover+0x98` = 1 when `actor+0x184` is 0 and no `mover+0x90` (MOVE-292, High / Medium; AI-1112). Under the tail's tests (domain above 0, area id not 0xc or 0x13, nonzero `area+0x3c`, both owners nonzero) a Darkness tail reaching a unit of the caster's owner stores `+0x40`, `+0x48` and the hook fields; the flip writes nothing for a player loaded from the map and is Medium for a joined player; the group gets no hostile candidate; the per-tick cadence is Unknown (MAGIC-653, Medium).

A kind-8 target that dies or leaves the map stays an allocated object while the caster holds its pointer, in the bodies
read (Medium). `R1388` deletes an actor through its vtable slot `+4` with flag 1, which reaches `HeapFree` or an
internal small-block release (`L21484`, `L21486`); its two rel32 sites are the mission-end discard and the binder's Outpost conversion, and
the Group destructor (AI-1111) and the session teardown (SAV-1387) also delete actors and are not censused (MAGIC-660,
narrowing MAGIC-541 and AI-1291). Of seven literal compares of `+0x54` with 0x10 in the AI, actor and step zones, only
the state-3 test of `R0008` stands a state-3 member down on its victim's death; none of the seven routines'
instructions read loads the dead victim's owner `+0x14`; register-held tests and the 18 unclassified health rows are not
excluded (AI-1297, Medium). A 2 by 2 unit's occupy enters its cells row-major up to the first taken slot; a cell without
a record gets plane bit 0x20 from `R1351`, so the computer mage's Heal block lists the unit once per entered cell in
its square; whether a unit placed beside another shares a cell depends on the placing routine (MOVE-087), not read
(AI-1298, Medium). The Prismatic Spray selector's edge gap `R0036` measures a footprint larger than one cell from
its nearest cell: per axis the centre distance less `(n1+n2) << 7`, floored at 0, and the larger axis shifted right 8
plus 1, so a resting candidate gets max(1, Chebyshev distance between the nearest cells) (AI-813 has the per-axis arithmetic;
MAGIC-736 adds the nearest-cell form).

No read routine rewrites the attackers of a removed or deleted victim (their state, pending order, `ord+0x0c` or `actor+0x5c`); in three code zones no operand of displacement `0x4c` tests the victim's off-map bit 8 and rows 5, 6 and 8 read none, so the next executor pass acts on the raw pointer; seven register loads of that byte in the zones are not followed, and whether a paid scroll is returned is Unknown (AI-1291, Medium). Of the 19 operands of displacement `0xb94`, the four that read the veto matrix lie in the two group scorers; displacements `0xb95..0xba3` and 14 operands outside the AI module were not searched or read. The guard post and cover scans list a domain-3 actor only from cell slot `+4`, and the cover scan has its own `vt+0x20` = 3 rule; the standing scan adds 1 to the distance of a `vt+0x20` = 3 candidate in its first list; the reacquisition and the strike read no domain in their own bodies, so that a melee unit strikes a flier on them is an inference with their callees unread (AI-1292, Medium). The routines holding `L16823` and `L02055`, `R2211` (a copy of arm 3) and `L21342` (a score table fill), are named by no rel32 site, dword or immediate in the image and call no order-3 setter; a computed address is not excluded, so their reachability is Medium (AI-1290; AI-910, AI-1258). A manual cast leaves command state 0xc and pending 0 at its install pass and `ord+0x0c` keeps a held victim until a state-0xc pass; whether that pass runs inside the wind-up is Unknown (AI-1293, Medium). The near search aimed at a zeroed `mover+0x76` searches toward cell 0, 0 and, with no label within 7 rings of it, stores `mover+0x98` = 1 when `actor+0x184` is 0 and no `mover+0x90` (MOVE-292, High / Medium; AI-1112). Under the tail's tests (domain above 0, area id not 0xc or 0x13, nonzero `area+0x3c`, both owners nonzero) a Darkness tail reaching a unit of the caster's owner stores `+0x40`, `+0x48` and the hook fields; the flip writes nothing for a player loaded from the map and is Medium for a joined player; the group gets no hostile candidate; the per-tick cadence is Unknown (MAGIC-653, Medium).

## Group-pass, heal-key, Ghost and cast-approach findings

- Attack and cast paths keep the victim as an object pointer, not an id; no read body re-resolves or clears it, and the id-release routine is unread (`MAGIC-657`, Medium).
- A player's book cast zeroes `mover+0x7c` and stores none of the four words the first approach pass writes (`MAGIC-658`, Medium).
- Ctrl+U sets the autoheal floor `Player+0x58` to 100, 50 or 0, with no direct call to the heal routines in the key handler or the record's arm; the heal comes from the group-pass heal arm, which at 100 does not heal while mana is at most its maximum; the escort heal `R0305` is not covered (`MENU-221`, Medium).
- In `R0037`, health 0 takes the wind-down arm: action and state 0; with `+0x13c` = 0 it sets stage 1 and a count, and at the count's end a movement byte above 1 sets health -1000 and, at -10 or below, action 0x10; no executor call lies on that path. Whether a raised Ghost starts with `+0x13c` = 0 and on which tick the routine first runs are unread (`UNIT-224`, Medium). For a Ghost born at health 0 the arm lasts 13 ticks and ends at stage 5.
- A missed or zero blow still records the attacker in the victim's `+0x40`; no store at `+0x44` lies in `L21534..L21535` (`UNIT-225`).

## Relocation return, wait verdict, victim install and facing (first game)

After the kind-0x1a relocation the call `R0059(actor, 0, -1)` (the arguments as MOVE-129 reads the caller) walks the player list, recursing per accepted player (the walk SAV-1390 reads), and returns 0 at its only return; its own stores reach its frame and the record `L00126`; the relocation does not test it, and the unit ends on the payload's destination cell when both footprint checks pass (MOVE-304, High / Medium; amends MOVE-129).

The wait verdict `R0402` is nonzero only for an actor of footprint side 1 whose Player word `+0x28` is 0 (a participant made by the factory or a map-authored 0, AI-633 Medium) and whose `Mover+0x80` is not the cell, before a centred occupant with pending 1 or 4 or an off-centre listed actor leaving the cell; its fallback list is the bit-5 cells with a record of the 3x3 block at the cell, centre first; a refused walk waits for the Move reissue: the group pass runs once per 16 counter values (AI-1092 as amended); the actor's AI call is at its slot in that pass (AI-1114); both Medium (MOVE-305, Medium; amends MOVE-132). With the arrival latch clear the group arm reissues without counting waits.

The install `R0005` (progress 1, `ord+0x15` 0, action 3, `actor+0x5c` from `ord+0x0c`, no phase store) has one rel32 site, in `R0004`, whose one site is the executor tail; a cycle in progress reaches it, on the paths found, only with a nonzero entry `mover+0x98`, as after a LOAD (AI-1303, Medium).

`R0810`, the seven callees AI-646 and AI-637 left unread and 13 of their callees hold no `0x154` operand; the five writers of `ord+9 = 1` that call `R0041` pass the facing gate; `L06163` (pending order 2) stores `ord+9 = 1` without it (AI-405, which is partially retracted in its opposite gate clause and corrected by AI-455) and is not read here; so a read gated cycle ends with the facing it was installed with; the install at `L06163`, the virtual call at `L04468` and 32 unread callees stay open (AI-1304, Medium; amends AI-646 and AI-637).

After a pickup completes at command state 0xc, the actor acquires through `R0022` at the next group pass that reaches the actor, 1 to 16 ticks later (AI-1092 as amended, AI-1114, Medium): hostile candidates on its sight cells and the remembered cell, lowest score kept within reach, then pending 6 or 0xb; with no candidate `ord+0x0c` does not change (AI-642) (AI-1305, Medium).

Script cast actor fields: a script cast actor leaves its builder with `+0x1c` = 0
(High / Medium) and `+0x3c` = 0 at `L06151` (Medium: `R0185` is not read
here; the base register and the call come from `MAGIC-241`); the class setup
store of `+0x1c` is not on its path. — UNIT-236, AI-927

AI pass walk: in `L21782..L21783` per group only the word `+0xb388` (the
safe-mode word of `AI-378`) or the group AI byte `+0x45` gates the group walker,
and no side, owner or Player field is read there; over the rel32 paths that rise
to this pass or stop at an owner with no site or dword (`AI-1267`), an actor
reaches the slot draw as a walked group's member (Medium). — AI-1310

Teardown callees: between `L07144` and `L04740` the four callees `MOVE-095`
names get the shield or weapon item and the container `+0x7c`, Shield removal
gets the actor, and none is passed the cell, a cell-record slot or the claim
directly; an empty hand slot skips its pair; the callees from `L04627` on are
not read (High / Medium). — MOVE-309

Sight map writers: the clear and the stamp have 4 rel32 sites each and the unit stamp routine one, in the standing
acquisition (`AI-983`); at direct-call depth 3 (`AI-718`; executor jump-table targets and the callees' indirect calls
unread, `AI-868`) and over rel32 sites, a target-set strike reaches them only through acquisition or reacquisition
(Medium / Unknown). — AI-1311

Escort heal and mana floor: the escort healer `R0305` tests the protected unit's damage (skipped when a non-zero
floor is at least `+0x9c` + 3), then compares the cost word of the book's id-6 record, not null-tested, with mana
`+0x9a`, not with the floor `+0xa0`; it reads no range or position (AI-1316, High). A refused admission is expected to
repeat the install (AI-1316, Medium; the cadence is Unknown). A book caster makes the school-training call before the
Heal arm's exits if the id-6 table entry is the arm read (MAGIC-682, MAGIC-465, HERO-256, Medium). The type-6 spawner
runs the derive before it stores the owner, so the floor is maximum mana at that derive; the loader's loot setup can
derive again with the owner set, so the floor of a unit with an equipped weapon after load is not shown to be maximum
mana (UNIT-239, AI-968, Medium). Through the three rel32 call sites of the autocasting sender (Ctrl+U and Game Options
send the setting mod 3, signed; the start sends it raw) the human participant's `+0x58` at a new game's start is 50 by
default, and 3..100 only for a registry value of 3..100 (SAV-1675, Medium for other senders and writers).
— AI-1316, MAGIC-682, MAGIC-465, HERO-256, UNIT-239, AI-968, SAV-1675

The Human and Humanoid equip and remove slots `+0x38`, `+0x3c`, `+0x40` call no actor slot `0x54` (HERO-268, High).
A Human's kill value `+0x1c` keeps its value from the last slot-`0x54` call across a skill gain, an equip and a removal:
no item body stores it, and no installed item has a price Effect (HERO-453, High). An item use (`L18679`) recomputes it; the template
build and a price Effect also write it (HERO-216). — HERO-268, HERO-216, HERO-453

## Timed effect owner after LOAD (first game)

A timed Effect rebuilt by LOAD keeps its remaining duration and kind but holds owner `+0x44` = 0: the archive creator
`R1559` calls the zero constructor `R1049` and the serializer omits `+0x44`, so a poison tick after LOAD makes no
credit call (SAV-1680, Medium; MAGIC-454). — SAV-1680

Trace output: the turn and script trace flags are read in the world tick and the script machine, and three readers format a line while the fourth passes a buffer built before its window, all sent through `R0443` (AI-1322, High / Medium; the `0x91` record and the reader census are Medium: AI-378, SAV-791). Placed heroes: no rel32 serializer call lies in the map loader and type-6 spawner zone (51 sites; calls through a register or a vtable slot and other senders of the equipment message are outside the census), so that a placed hero's first equipment message comes from another caller is Medium and its order against his first attack is Unknown (HERO-271; MAGIC-426 counts 27 of the 51 sites as -1 or a register mask against 43 here, left Unknown). The cast cue waits the AttackDelay of the drawn class record (MAGIC-693). Scroll use: a scroll taken from the pack whose first effect is null or not kind 0x29 ends the order at an exit that only restores the frame and calls nothing; that the unit is not put back is Medium (ITEM-329, High for the exit; ITEM-259). Cast admission: `R0268` reads no target health and refuses only on mana (MAGIC-694); in one EN run a click with Heal on a unit at maximum health was admitted and paid the cost, no refund seen (Medium) (MAGIC-722); a scroll Teleport sends its cell message in the admission tick (MAGIC-695). — AI-1322, HERO-271, ITEM-329, MAGIC-694, MAGIC-695, MAGIC-693, ITEM-259, MAGIC-722

Trace console: the Alt+I reply prints last and average times and the active and scripted actor counts of the AI driver; Safe
mode and these sums end with the AI session at a mission end, while the trace flags stay with the server. — SESS-235, SESS-236

In one EN run four Heal casts whose target read 380 at the apply (one cast after a poke to 380 in a hold; in another a poke to 360 did not hold and the apply hold read 380) all ran the apply and the experience call with spell id 6; the mana charge per cast was not bounded by the reads (`MAGIC-727`, High / Medium; with `MAGIC-722` and `MAGIC-485`).

Cross-machine note: on the scheduler-tick path a Fire Sacrifice area object is first driven in the step after its applying step (MAGIC-702); a client caster casting with no target keeps its prior facing in the code read (UNIT-245, Medium); the book-array allocator `R0842` has no direct or dword reference (HERO-274, High / Medium). — MAGIC-702, UNIT-245, HERO-274

Cross-machine note: of the 8 Spellbook constructor sites, 3 allocate only when `+0x140` is 0, 3 allocate on another test (the dword `R0476` returns for slot `0x30`, a positive word `+0x9c`, a nonzero archive byte) and 2 on none (HERO-277, High / Medium; `L21950` is `AI-843`'s, not re-read here). — HERO-277

Cross-machine note: the kind-9 step cell of a slot-drawn Acid Stream or Teleport is two 8-bit adds to the caster cell, so cell 0 with step −1 gives 255; no compare sits between the adds and the order's store, and an Acid Stream whose step cell lies outside 8..size−9 applies no cell (MAGIC-714, High / Medium). — MAGIC-714

In one EN run the client caster kept `+0x6c` and `+0x85` from the 0x86 message to the end of action 8 in 2 Fire Ball and 6 Heal casts and for 204 logged frames of Lightning (probe limit reached); a turn before the message in one Fire Ball cast changed both (`UNIT-251`, High / Medium, amending `UNIT-245`).

In one EN chase run the pursuit pass `R0043` hit with return address `L13304` after a `R0042` hit, and `L00282` hit on 7 sub-ticks 16 apart, after the pursuit hits on the 5 that had them (`AI-1340`, Medium).

In EN runs of the original: a corpse's stored stage, health and run id came back at LOAD and its decay resumed from them (one health per fourth full tick to -10, one per second from -11); a pack drag made a Sack with a new container at index 10000; the index 0 at a death came from the loaded save, a unit of the map has 10000 (ITEM-387); a pickup order word was 0 or 1 by pack scroll; reloaded AreaEffects ticked with a null caster (Medium: one run each). — SAV-1695, HERO-283, HERO-DECAY-069, ITEM-341 (amended), MAGIC-730. The spell pays nothing after LOAD; the kill award follows the credit saved in the victim (MAGIC-1099).

The dead-list word `[[L00285]+0x14]+0xc` that Control Spirit and the phase-12 pass `R0860` both test for zero before walking has one writer found in four zones, `L22079` in the game data load `R0119`, which stores the list built by `R0120` or 0 on the arm that skips the constructor (condition unread); that the stored-to object is the session object's `+0x14` target is not read; whether the word is 0 while a mission runs is Unknown (`UNIT-260`, Medium; it amends `MAGIC-539` and `MAGIC-657`).

Per published reads, one stepper call during a pursuit runs the AI pass at counter 6 mod 16 and the phase-12 pair at 12, then `R0193` every call, whose actor slot runs the executor, then `R0042`, `R0043`; the thread loop `R0075` is not excluded (`AI-1351`, Medium, composed from `AI-1094` and `AI-350`).

First-game simulation results that reach this machine: the passes of one pursuit sub-tick (`AI-1351`, Medium); a Building whose damage reaches its HP is not freed in the two bodies read and changes only `+0x42` in the strike body (`UNIT-258`, High / Medium); no play-time Building construction route was found in the sites censused (`UNIT-259`, Medium / Unknown); the dead-list container word has one writer found (`UNIT-260`, Medium); a placed unit with its own start cell is placed at radius 0 (`MISSION-115`, Medium); for Human units built from a Humans row, protection keys 20..25 add with a floor at 0 after each add in order weapon, shield, armor 2..9 (`ITEM-349`, Medium).

A map's building caster is made only for an entry whose cell is not 0,0. It takes its position from the Building, and the release at HP 0 (`UNIT-258`) removes it from the list. The AI pass searches and casts from the entry's cell, not from the Building (`ALM-362`, `SAV-1860`).

In one EN run the server sends came before the dequeues in 1 525 of 1 543 sub-ticks, and in 184 of 185 with the driver
logged the unit drivers came last; a new action's first driver phase was 0 in 40 of 40 changes (ANIM-323).
The client gate `R0240` (one route) lets a unit read a spell book only when it is a unit of the local player whose client flag word has the mage bit `0x2` and whose
received known-spell mask `+0x1c` lacks the book's spell; the read is command `0x22`, the server's item use deletes the
book, and a spell already known is not taught again (`ITEM-353`, repeated-read outcome Medium).
Of two copies of a new book one remains, one second apart or in quick succession; only two releases inside one pacer step use up both. (ITEM-353)

By `ITEM-260` and `MAGIC-502` a charges-only Effect is applied once through Effect slots `+0x3c`, `+0x40` and `+0x48` and stored nowhere: a
charges-only potion acts once, a repeated charges-only stat spell adds again, and a mana potion (kind 9) adds to
`+0x9a` capped at `+0x9c` with no class test in the arm (the route from item use and the recompute are Medium) (`ITEM-354`, with `ITEM-261`
amended by it).

First-game server-thread launcher: `R0456` has no rel8 entry and no fall-through, so with the whole-file scans no encoded reference reaches it; the group pass runs once per 16 counter values on `R0147` unless a computed address starts the thread (`AI-1380`, High / Medium).

First-game Humanoid order bytes at mission start: `+0x40` 0, `+0x44` 0 and `+0x71` 1, from the order constructor, unless a start script issues Wimpy; the Humans streamer writes none of the three, and a save census of 131 Humans agrees (`AI-1381`, High / Medium).

In EN runs all Humans of missions 10, 60 and 151 had the order bytes `+0x40`, `+0x44` and `+0x71` at 0, 0 and 1 at
sub-ticks 5 to 7 (AI-1534).

A party hero's order record at a mission start holds its own cell as the post, `+0x08` and `+0x09` 0, its reach in `+0x14`, `+0x71` 1 and no
other nonzero byte; its Group has order 3. Six labelled original start saves agree. — SAV-1761

First-game unit shot and structures: the unit shot `R0603` is slot `+0x58` of the two unit vtables only; no structure vtable of the client has a slot `+0x58`; 24 of 25 `+0x58` call sites were not classified, so no structure drawable of the client reaches `R0603` is Medium (`UNIT-269`).

First-game Stand Ground scorer distance: `R0252` takes max(abs dx, abs dy) of the two stored cell words `+2` (`R0167` on word `+2` of each Position object); no footprint term (`AI-1382`, High). That this word is the top-left anchor is the convention of `MOVE-196` (High / Medium), not read in `AI-1382`.

First-game withdrawal list, for a unit with an invisible hero at ring 3 and groupmates of the same Player: the Withdraw test lists the 5 by 5 square around the unit, the hero lies outside it and the forced diagonal relation 2 drops the groupmates; no pursuit end named in the six sites of `AI-POST-097` re-anchors the post (`AI-1383`, High / Medium).

In one EN run two orc archers at or below their Withdraw threshold, with other actors in ring 2 and an Invisible mage
as target, had an empty Withdraw list after the filter in 59 of 59 tests, and stayed (AI-1535).

First-game Sack cell-record slot at SAVE: the cell-record serializer `R1521` writes the 52-byte payload raw, so slot `+0x10` is saved as the Sack live address for world-made and authored Sacks (`MOVE-338`, High / Medium).

In EN runs of mission 10 the Sack slot held the live address at mission start and after a drop; LOAD kept the Sack ids
and stored new addresses (MOVE-436).

## Bodies, scroll orders, flee stores, near searches and the AI-pass route

- No direct call from the teardown `R0208..L22200` or the decay `R0867` unlinks a dead actor; the world step
  `R0427` unlinks an actor with `+0x54 = 0x10` at `L01926` (AI-719), and in the same pass appends it to
  the dead list at `L01927` (MISSION-185). A Load click over a live session (a live server and screen bit 0) empties the list
  in `R0826` before the file is read, and the LOAD arm refills it (AI-1361, AI-1176, AI-653).
- The direct calls of the teardown from `L04740` to its return include no cell, slot, claim, plane or on-map-list
  routine; callees and virtual targets are unread, so that the claim bits and later slots stay set after an early
  release is Medium (MOVE-332, MOVE-309).
- A Stand Ground setter that replaces pending row 8 or 9 leaves the scroll item in `actor+0x68` and its Spell in order `+0x30`; `actor+0x44` is already 0,
  since the cast setter emptied it (SAV-1545 as amended). On the player's path the dispatcher helper `R0014` runs first and may clear `+0x64` and `+0x68` (AI-1360 as amended, AI-351).
  One EN run read `+0x44` = 0 on the approach (AI-1360). With `+0x64` 0 it faults (AI-1644). During the approach +0x64 is 0 or the Spell of the last book cast, and the parked Spell stands in the order.
  In five ROM1 saves the same four mages of another Player hold nonzero `+0x44` keys. The local player's cast orders cannot select them. An earlier LOAD explains their keys (Medium, SAV-1545 as amended).
- The near search aimed at a cell whose dynamic plane byte meets the mover mask (the equivalence with terrain closure
  is Medium, AI-943) never labels it; picker A returns the least-labelled cell of the first ring 1..7 holding a label,
  else no route is built (AI-1362).
- The nine register-valued stores to `ord+0x50` left unresolved store 0 in the ten windows read, if callees keep `ebx`
  and `edi` (AI-1363, AI-851). The Wimpy and Withdraw flee routines hold no store with displacement 0x50 in the zones
  searched; their callees are unread (AI-1364).
- In EN runs a new single-player mission and a loaded one had mode word `+0x6bc` 2 and ticked through `R0454`; the
  other loops had 0 hits in the logged spans. Network sessions are Unknown (AI-1533).
- Every route found that runs the group tail is the counter route `R0147`; the nine stores of the session mode
  `+0x6bc` are listed, and the value is 2 in a new or loaded campaign, 0 for a network client,
  1 for a host that plays and 3 for a server (AI-1365, MENU-256; Medium for the session names).
  A save asked for in a mode other than 2 writes no local file: it goes to the server as message 0x07 with the file name (SESSION-391).
  By this value the mission menu disables Save in phases 0 and 1 and offers Load only in phase 2; its Game Options button
  works in every phase (MISSION-183). A mission start outside phase 2 sets speed position 4. (MENU-376)
  In phases 0 and 1 the game steps go on behind the open menu (MENU-390, Medium in play).
  Keypad plus and minus without Ctrl step the speed only when the value is 2; Ctrl with either switches the unlimited
  loop in any mode (SESS-556, High / Medium).

## Divergence set rom1-ai-3 findings (first game)

- The executor is entered from the actor tick only. In the rows read whole one pass makes one turn call through its
  pending row's callee and one more through the tail when `mover+0x98` is set; each call stores its own desired byte,
  so a later target overwrites the earlier one (AI-1450).
- In one EN run a hero's executor was entered exactly once per sub-tick and its turn at most once, also in the
  sub-ticks in which a command replaced the running order (AI-1531).
- Opcode 0x19 stores state 3 with a Building pointer as with an actor. State 3 compares Building `+0x54`, zero after
  construction (later writers not censused), with 0x10 and then stores pending 5 with the Building (AI-1451).
- In one EN run two heroes kept their attack order on a Building for 970 sub-ticks after its health word was poked to
  0; its `+0x54` stayed 0. The orders were set by pokes (AI-1532).
- The Alt+U report counts actors with diplomacy bit 0 toward the requester: the two vtables read as Humanoid and Human
  on one line, other kinds by byte `+0xc` with the row name, xp as the sum of `+0x1c`, then monster and mission totals
  (AI-1452).
- Radius-0 placement fails on any footprint cell whose dynamic or static byte meets the mover mask; the Ghost's mask
  0x44 does not meet the flyer bit 0x80 (MOVE-394).
- For a walker larger than 1 by 1 the wait verdict is always 0, so a blocked next footprint, far corner included,
  re-runs the search; the step's occupy refusal is ignored (MOVE-395).
- Teleport is sent by the cell sender when cast through the dispatcher; the dispatcher selects the unit sender only
  for Spell Target 1, and Teleport's Spell Target is 2 (MAGIC-798).
- The server sends a participant its primary hero first, at creation and first again at mission entry; the client's
  first drawable is not established (ANIM-259).
  In a new game the first drawable the client registers is the player's own primary hero. (ANIM-259)
- Message lines wrap strictly at the rectangle width and keep an over-wide word whole; by MENU-238 and MENU-241 they
  paint before the map view's children (ANIM-260). Their clip is the map view, (0, 0) to (W-160, H): a long line covers the 16-px strip and stops at the panel (MENU-238). In town the lines are kept but neither drawn nor aged
  (SESS-247, Medium).
- The spawner's authored defence, absorption and protection words stand until a Human's next derive resets them (for the Lord of mission 151 it ran within 11 sub-ticks, UNIT-389) (UNIT-321). The clause of UNIT-321 that skills lie outside that
  derive is retracted: it overwrites them (UNIT-352). `+0xbe` and `+0xc0` are stored as words, from nonzero bytes only
  (UNIT-323).
- In EN runs of mission 151 the scripted Lord (unit 205) had its authored absorption 240 and protections 100 up to the
  first effect applied to it, which ran the Human derive; by sub-tick 11 they read 0 and 8 (UNIT-389). A SAVE and its LOAD keep these (UNIT-997).
- The use and fountain arms take the first Building in list order within two cells, by max(abs dx, abs dy), of the
  actor's cell, shifted by (-1, -1) for the use arm (UNIT-322).

## Divergence set rom1-ai-4 findings (first game)

- Ten call sites found add an actor to the world list, always at the tail: load, join, party record, map spawner,
  `.ini` groups, returns to the map, summons and side fill. No other add was found (Medium) (AI-1470).
- Group arms 1, 2, 3 and 5 reissue a pursuit through a branch that stores order fields only. The static route, its end
  cell and the remembered victim stay, and the next pass outside the stop distance goes on with that route; computer
  mages are Medium. Two other branches choose a target themselves and may release the claimed cell (AI-1471).
- In one EN run a group pass during a pursuit of an unchanged victim left the pursuer's route fields unchanged in 352
  of 352 member passes, 16 sub-ticks apart; in 9 of them pending kind 5 became 1 (AI-1530).
- Map load lists players in type-5 record order with the record ordinal as id, except that record 1 can reuse a sole
  existing player. The script group map is read only at four sites of the script binder (Medium) (AI-1472).
  In single player that reused player keeps its Diary across the town and into the next mission (Medium) (UNIT-417).
- The group Move arm does not test for an unwritten member cell: it is 0, cell (0,0), and the walk is reissued to it.
  Whether play reaches this is Unknown (AI-1473).
- Cell traps fire from the footprint occupy for ground domains, on crossings, placement, relocation and teleporter
  arrival; how often is Unknown (MOVE-404).
- In one EN run of mission 10 the entry trap was hit three times in 3 903 sub-ticks, each time by the walking hero on
  a trap cell; no other unit set one off (MOVE-434).
- A walk keys its stored route by goal cell and a pursuit by victim, both compared only at cell centres outside the
  stop distance. A crossing frees only the near list (MOVE-405).
- In one EN run a Guard member walked back to its post with a new route while its pursuit key still named the lost
  victim; on meeting him again the key was cleared for one sub-tick and a new route built (MOVE-435). If it meets him before the home list is empty, it goes on along the home list first (Medium: no reset between).
- A step claims the next footprint before the turn starts and without testing a rival. A reset at a cell centre clears
  the claim outside the current footprint and the turn (MOVE-406). Two claims on one cell end in an overlap (MOVE-618).
- In one EN run, with creatures moved by memory edits, each logged hit of the next-footprint test for a size-2 walker
  gave verdict 0 and a new search; in 475 of 600 the tested cell was 0, in 125 the next footprint overlapped the
  walker's own; no two units overlapped in 462 crossings of size-2 units (MOVE-438). Two units on one claimed cell: MOVE-618.
- Of two men ordered to one free next cell in one stop of the clock the first in the list gets it, also when he must turn (the second never faced the cell); the other stays and asks every 16 sub-ticks (MOVE-645, High / Medium).
- The constructors store 0 at the General resistance byte (UNIT-331). Attack types 6 to 9 would read past the six
  resistance bytes; no shipped weapon has one (UNIT-332).
- A hero built without its Humans row is shown as a fighter figure of the chosen sex, drawn from worn items; no store
  to actor `+0x0c` was found (Medium) (UNIT-333).
- A cell has one area layer slot per spell, so a repeated landing replaces its own slot; in the per-cell paint the
  conflict rule runs after the store (MAGIC-808).
- In one EN run a second Poison Cloud on the same cells replaced the first in its slot, the count stayed 1, and the
  cell ended with the second cloud (MAGIC-838).
- Protection from Fire on a plain creature leaves its Fire Arrow resistance unchanged, before a save and after a load
  (Medium) (MAGIC-809).
- In one EN run Protection from Fire on a plain creature left its Fire resistance word at 0 before a save and after a
  load; only the modifier word `+0x104` took the 50; damage was not measured (MAGIC-839).

## Structures at HP 0 (first game)

- No destruction at HP 0 was found on the paths read. The phase-12 walker itself tests no HP; it calls slot `+0x14` of
  every structure, whose bodies were not read for this. The container's one delete path is its teardown drain
  `L22541`, and only the Building destructor releases the footprint. No detach of an order's target was found; a
  delete through a computed slot is outside the census (UNIT-341).
- The same walk serves fountains. For Building and Tavern slot `+0x14` is `R0538`; a fountain regains one charge when the
  saved full-tick counter is a multiple of 60, once per 960 sub-ticks (UNIT-558).
- LOAD appends each saved Building without a placement call; the same walk then serves it, and its destructor takes its
  footprint off the map if there is one (Medium for further services) (UNIT-560).

## Command, step and shot timing (first game)

- At each cell centre the step empties the dynamic route. In the bodies read only a cell record of type 0x1a ends the walk
  (calls below them: Medium) (UNIT-557).
- Of the saved start fields the tail of the Guard arm reads only the post `ord+0x00`; a zero post orders an idle member to
  cell 0,0 (SAV-1843). Restored alone, only the post keeps the witch in place.
- A projectile whose target id is gone keeps its last aim and runs out its step count without a fault; 13 effect pictures
  stay in place. The server strike does nothing to a target with no owner (Medium, not run) (UNIT-559).

## Divergence set rom1-ai-6 findings (first game)

- For a centred mover a Withdraw or Wimpy flee cell that clamps onto its own cell starts no search: the walk is called
  with stop 0 and returns first, and the route-failure flag is neither raised nor read there (AI-1510). With that flag
  clear both route lists stay, and the pending walk repeats while no other writer changes it (MOVE-424).
- The idle turn's divisor is the constant 0x8000 the manager's base constructor stores; no other writer was found
  (Medium) (AI-1511).
- A move set during a strike or cast stores pending kind 1 and keeps the progress byte and the pass counter; the
  executor reads the pending kind only after the progress byte is 0. The bytes of a SAVE taken there are Medium
  (AI-1512).
- The script's off-map and placement arms both write the occupant slot of each covered cell up to the first refusing
  cell (MOVE-425).
- The area-effect step precedes the actor walk in a sub-tick and re-derives a layered cell's cost byte at once; a
  domain-1 transit started later in that sub-tick reads it, divided by 4 while a layer stands (MOVE-426). The
  cost under a layer is rebuilt from the value the cell record copied when it was made, so a later write into the plane
  does not last (SAV-1820).
- The map-wide visibility clear calls the stamp slot of every drawable, structures included; a structure is stamped
  under two guards, the owner row's bit 3 and a nonzero sight word (ANIM-289).
- A placed Human is derived again by load change, weapon change, revive, training, effects and list walks over its
  Player's units, and by skill gain only with a class word in 0x21..0x3f (UNIT-351). The derive replaces all five
  authored skill words with the base words; for that class an experience call before it does the same (UNIT-352).

## A sack dropped under a waiting pickup (first game)

Commands, another actor's death and the multiplayer scatter can put a sack on a cell between two slot calls of an actor. An
actor that skips the executor and holds action 2 would take it at the next call. No read route gives an actor that state
(TOWN-681, Medium).
What the player sees of an accepted move: the walking draw state starts on the first 0x401 pass after the first position
step's message 0x6b, not at acceptance. An uncentred unit finishes its crossing first, and one that faces another way turns
first. The state ends on the pass that finds the step count spent, with no arrival or stall message. The length of the delay
is Medium. — ANIM-327

In one EN run a walk of two cells took one turn message and two step messages; the draw state stayed 1 over the cell
border and the phase counter ran on (ANIM-480, Medium).

## Campaign set rom1-campaign-1 findings (first game)

- The turn and script trace dwords of the server block `+0x118` start at 0. The debug console flips them, and a LOAD
  copies all 400 saved bytes over them, so a save can carry tracing on. No read of dwords 2 to 99 was found (Medium)
  (TRIG-216).
- A seating candidate is clamped as an unsigned byte per axis: below 8 it becomes 8, and a value below 0 wraps and becomes
  the far edge, size - 9. The footprint must then be clear in two bit planes (MISSION-172).
- A hired unit has an empty name, and the scan of a script's hero ordinal skips an empty name first, so no script order
  that names a hero ordinal reaches a hired unit (Medium that nothing names it later) (PARTY-060).
- In 151.alm the script nodes that name ordinal 10006 act on the first named male mage with face 4 in the player's flat list,
  quest NPC or not. No shipped party holds a second such actor (Medium) (TRIG-227).

  A second hire after a cancel predicts one squad with empty names and its type saved through `+0x148` (SAV-1846, Medium).


## Divergence set rom1-saves-2 findings (first game)

- An unfinished book cast keeps its Spell in `actor+0x64` through recovery, a new player order and a death. A scroll release and
  a death in a scroll's wind-up store 0. The cut routine `R1380` also stores 0 and completion 1 and leaves the order's
  progress byte; only two restore sequences call it. A scroll's Spell is lost by a SAVE (Medium) (SAV-1771).
  LOAD of a save made in a scroll's wind-up ends the program at the end of the countdown (Medium in play). (SAV-1771)
- The Group constructor leaves order 0 and enable 1; four player orders store theirs in the command that makes the Group. The AI
  pass at sub-tick 6 modulo 16 rebuilds the enable byte only for groups of Players with nonzero `+0x28`, then runs each
  enabled Group; with manager `+0xb388` nonzero it skips the rebuild and runs every Group (SAV-1772).
- The countdown byte `actor+0x6c` falls by 1 per actor tick, at one place in the wind-up and another in the recovery;
  completion becomes 1 when the recovery ends. LOAD tests neither byte (SAV-1773).
- LOAD restores action, phase, target, cell, Spell, countdown and order of a book cast. Saved in its wind-up it counts on to
  its release; saved earlier it starts from its order fields (both Medium) (SAV-1807).
- In one EN run a fireball saved with raised arms was released after LOAD at the counter of the unbroken run; one
  saved before the raise turned and raised at the same counters and ended one sub-tick earlier (SAV-1880, Medium).
- LOAD rebuilds the Player's flat index from the Group lists, and mission entry places actors in that order; a SAVE
  holds no other party order (Medium) (SAV-1777).
- The Sack message sends the frame byte as the truncated decimal logarithm of the value: 0 for 0 to 9, then one more per
  power of ten, at most 5 at the client. Value 0 relies on a masked processor exception (Medium) (SESSION-211).
- In one EN run a sack whose value had been set to 0 in memory was sent with frame byte 0; values 14 to 1064 gave 1 to
  3 (SESS-311, High for the bytes). A document dropped alone made a sack of value -1 with byte 0 (SESS-319, ITEM-320).
- Roam redraws its direction with no count limit. A playable rectangle that holds none of the eight cells 20 away from
  the post makes the draw loop endless. No serializer read here writes the generator state; LOAD seeds it again when
  it builds a new manager (Medium) (SESSION-212, AI-ROAM-025).
- Health, stage, timer and stamp of a dead body come from its record at LOAD; the first decay pass then sets the stage from
  health when health, after that pass's own drop, is below -10; a stored health below -10000 is left alone (SAV-1837).

- A departed actor has no mover search while off the map and searches again after its return. A body healed above 0 before teardown gets the
  stand order and searches again; a torn-down body does not in a campaign (Medium) (UNIT-581). A network hero comes back with action 0 and full health and mana, and his ticks resume.
- The AI driver calls `R1139` once per pass. It walks the VirtualCaster list; each caster casts at one actor picked within its
  range byte of its payload cell X, Y. No other reference to a caster was found (Medium) (SAV-1860).
- An actor saved in Groups of two Players ends LOAD in the later Player's Group and stands twice in the world list, so its
  slot runs twice in one pass (Medium) (SAV-1855).
- The executor gate tests the definition pointer only. A row-0 Human has a non-null pointer, so the executor runs; that the element is empty is Medium (SAV-1856).

## Client session word and map view hits (first game)

- Bit 9 of `+0x3dc` belongs to the statistics page: its opening sets the bit and its close clears it (MENU-341).
- The map view hits registered unit and structure rectangles, last registered first, and reads no picture pixel. A
  selection box takes an object when it covers more than half of its rectangle (ANIM-387).
- In one EN run with a still party the damage rectangle covered the seen part of the view with Animation on and was
  empty with it off (ANIM-482, Medium).
- The word wrapper of the message lines breaks a line only at a space; there is no discretionary hyphen (TEXT-231).

## Escort end, distances, swing counter and map rows (first game)

- An escort whose subject has action 0x10 is stood down on its first group pass: command state 0xc, post word = own cell, pending 0, subject pointer kept, then an acquisition in the same call (AI-1538, High / Medium). If the subject is not in the save, the first pass reads the stale address without a test; a killed subject is in the save.
- The strike distance `R0247` is called only by the strike; targeting, the gate, the pursuit walk and the score use the edge gap `R0036`; the 14 calls of the cell distance `R0162` lie in group and order routines (AI-1539, High / Medium).
- Over a held adjacent attack `actor+0x6c` ends its updates as C, C-1 .. 1, r on the blow update, r-1 .. 0, then 0 and C again, the last two Medium; C is the charge byte `+0x134` (AI-1540, High / Medium).
- The death of a hostile does not end an explicit Retreat: each pass counts the living hostiles again, and with none it runs the acquisition (AI-1541, High / Medium; Medium in play).
- The unit builder adds rows in list order and skips a null row, an unknown owner, a computer owner while session `+0x11c` is set, a built word `+0xe` of 0 and a refused placement (AI-1542, High / Medium).
- An invisible attacker's swing ends its invisibility at the next effect tick for a Building with an owner and leaves it for one without; the building strike has no effect walk, and that the blow changes nothing is Medium (MAGIC-842, High / Medium).
- A near search clears all labels before it writes its own, and the unit takes the first cell of the new route at each cell centre; labels of an earlier search steer nothing (MOVE-440, High / Medium).
- Structure use: order 0x24 tests no class of the target. The use arm ignores the ordered Building and takes the first of the list within 2 of the cell one left of and above the actor; only the fountain lookup measures from the actor. One use can toggle a switch and also draw on a fountain (Medium). Afterwards the command state is 0xc (UNIT-547, High / Medium).

## Divergence set rom1-saves-3 findings (first game)

- None of the pursuit callees `AI-350` left unread writes the order's stage, victim or progress (Medium, direct calls to
  depth 6); the approach stores progress 3 when the actor is off a cell centre. The pursuit pass is not reached while
  progress is nonzero (UNIT-427, AI-350).
- An effect's owner pointer survives its caster's death and names an object still allocated on the dead list; that no
  routine clears it is Medium (SAV-1787, MAGIC-454). The mission end ends every effect on the party, so a dismissed mage leaves none in force (MAGIC-1100).
- A saved order's dword `+0x60` arms nothing by itself; it makes a cast order of kind 8 or 9 repeat (Medium) (SAV-1786).
- No live reader of mover `+0x72` was found (Medium); the transit start reads speed and cost itself (UNIT-429, MOVE-240).
- The regeneration stamp is set by turns, steps, swing starts and cast starts and is not reset by a cancel; a cast stamps the
  clock alone, the others add a duration (UNIT-430, UNIT-535, AI-561). That clock is the number of the running sub-tick,
  raised before the actor pass (UNIT-661).
- The mission pack takes an item on the first mouse move with the left button held, not on the press (MENU-460). So gold comes into
  hand only after a mouse move over its cell (MENU-438). A pack item released on panel 5 or 6 comes back with the next change of the pack.
  The Ghost loses the gold on Water only when his id lies in the first hash bucket (2..15, 272..287); otherwise the hero stays primary and the second key returns the gold. (MENU-438)
- A worn item is lifted off the figure the same way, with no distance test, unless the lift refuses (TOWN-774).
- In a process that owns the simulation the first executor call after a LOAD comes from the first sub-tick's actor walk
  (SESSION-223).
- The occupy call runs at placement, teleport, script relocation and once per cell entry, not once per step
  (UNIT-428).
- A cell-record key that LOAD cannot map stays as the saved nonzero number (SAV-1788).

A city-hired ROM1 Human's first SAVE has constructor zeros in the mover's motion words, no Diary, and, at Medium, allocator residue in Token `+0x08`, Position `+0x06`, actor `+0x6c`, `+0xbc`, `+0x12a` (SAV-1785, High / Medium).

## Mage support casts, scrolls, sight below zero and the dead hero

- A computer mage's draw reads only the mana cost and the Defensive byte. Control Spirit drawn at a victim without a corpse of kind 2 on its cell does nothing, and Teleport drawn at an own ground unit normally fails on the occupied cell; the mana is spent (outcomes Medium) (MAGIC-852, High / Medium).
- A computer mage's support routine has no Shield arm. In it Shield comes only from the draw at full mana, one draw per idle member and full tick from the Group walk (Medium), and reaches the mage only when it is itself the drawn unit. A class spell slot can also aim Shield at the caster (AI-1558, High / Medium).
- A scroll leaves the pack at use and is destroyed at the wind-up's end. Death during the wind-up clears the action before the return helper runs, so the scroll goes back into the dead caster's pack, also after the rays of Prismatic Spray were applied (outcome in play Medium) (MAGIC-853, High / Medium).
- The book getter tests no receiver, so a null book reads address 0xC and faults (Medium for the unmapped page). Every live writer of the mage bit read also stores a book; only a failed allocation or a changed save separates them (MAGIC-854, High / Medium).
- The Heal list never holds a Dragon (movement type 3), so of a wounded allied Dragon and a wounded allied ground unit in range the ground unit is healed. The list's filter keeps units of every Player that is not hostile, but drops an invisible one that no unit of the mage's group has within its detection byte (AI-1561, High / Medium).

## Saved timer, player key and victims (first game)

- The session's 48 bytes at `+0x08` are the performance timer of the step, and `+0xa4c` counts timing passes. No unit, order or
  group field read here takes them. LOAD restores them; a saved divisor of 0 (session `+0x28`) would fault the order routine (SAV-1078). The head word after the player list is the
  highest Player key plus 1, the key given to a player registered when 1..31 are taken (SAV-1868, High / Medium).
- The queued victim (order `+0x0c`) and the active victim (`+0x5c`) are separate saved words; the strike install copies the first into
  the second. In 31 original files the words differ in 80 actor records: in 58 both are nonzero, at most 17 of them naming two
  actors of the file; in 22 only the queued one is (SAV-1867, partially retracted). A queued word that names no record stands in 41 dead and 1 living actor (SAV-1903).
- In the same files 6 living actors are inside a strike: action 3, progress 1, phase 0, 5 or 7. LOAD keeps these scalars as
  stored; that the strike goes on where it stood is Medium. None of these 31 files holds a cast in progress (SAV-1869, High / Medium / Unknown).

First-game structures that cast (type-9 entries with a building id):

- Side. The pass reads bit 0 of the relation cell [structure owner][unit owner] at every cast. A spell row with Defensive 1 goes to units
  with the bit 0 (own, allied, neutral); every other spell goes to units with the bit 1. The hero's units have no rule of their own
  (AI-1578, which amends AI-797).
- Time. Each entry casts once in every pass that finds a target, one pass per 16 sub-ticks of the world step. The entries go in map-file
  order. Each makes one target draw per pass, with no candidate too; a cast draws once more before the next entry (AI-1579, High / Medium).
  In EN runs one, two and four entries cast in every pass, 16 sub-ticks apart, in file order, a body with health below 0 included
  (AI-1579, AI-1580).
- Candidates. Every actor of the right side within the range byte but the invisible: fliers, summoned units and bodies not yet torn down
  included. The larger axis distance from the entry's cell counts, the range included. They stand in world-list order. Fog, walls and
  height are not tested (AI-1580, High / Medium).
- Strength. Power is min(payload byte 1, 100). No mana is spent (MAGIC-862, High / Medium). Fire Sacrifice of such a caster
  deals 30 to 30 + power before resistance (MAGIC-873, High / Medium). The installed entries by spell and side are MAGIC-863;
  three EN entries hold Prismatic Spray, whose ownerless cast faults at the owner read (MAGIC-241, Medium; seen once on
  mission 120 with the spell written in memory). A living ground unit on the body refuses the raised unit, so nothing is raised and the null owner is not read. The structure casters of the EN Horror.alm take this path when a hostile unit enters their range. The three Prismatic Spray casters of the EN Horror.alm end the program when a hostile unit comes into range.
- End. A hit whose damage less 5 reaches the structure's health releases its casters. Health 0 stored by a script does not. No other end was
  found (Medium) (UNIT-616, High / Medium).
- LOAD builds no caster and the list is empty after it, so such a structure casts no more; two EN runs show it (UNIT-615, which amends
  SAV-1439, SAV-1458 (partially retracted) and ALM-362).
- The pass runs only in the process that owns the server. No script action was found that adds or removes a caster (Medium)
  (AI-1581). The client gets the cast message of ANIM-491 and draws the shot with no fog test, under the shroud
  (ANIM-525, High / Medium).

## Queued victim, cast message and gold in hand (first game)

- The executor `R0016` copies the queued victim (order `+0x0c`) into the active one (`+0x5c`) only at progress 0, when the
  victim is in reach (pending 5 and 6; pending 2 tests nothing). So a swing ends on its old victim. After a failed route
  search the tail replaces the queued victim by its own pick and in reach installs that pick at once; in play that does not meet a
  running strike (AI-1600, Medium). LOAD keeps both words if both victims are in the file (UNIT-625, High / Unknown).
- A scroll, a mage's weapon spell and a book spell send the client cast message, once admitted, in the first update of the cast
  action, before the wind-up. A fighter's weapon spell reaches none of the three cast senders (UNIT-626, High).
- With gold in hand, clearing the selected flag of the primary unit returns the gold. Shift+digit and key E leave it set, so a raised
  Ghost that precedes the hero in the map walk can become the sole selected unit with the gold still in hand. The release then
  sends the Ghost's cell; on blocked ground the gold is lost (MENU-438, MENU-321, Medium: read statically, not seen). In an EN run
  with the hero's own cell made to refuse by a memory write the purse was debited and no sack came (MENU-438).
- In EN runs a 2x2 troll whose victim could not be reached went back to the unit beside it within 13 sub-ticks when the victim had
  been written in memory. With no unit in reach it kept the victim and stood, trying again in every pass of 16 sub-ticks (cells barred
  by memory writes). In one unwritten stretch of 480 sub-ticks it kept an unreached victim with two other units near (UNIT-637, Medium). Reacquisition tests raw distance before filtering and ranks survivors by facing. Reach alone does not ensure replacement.

## Attack orders, dead victims and bodies (first game)

- Pending order 2 (strike at once, no reach test) has one store, in a routine with no found caller. No player, script or computer action
  was found to give it, and no actor of 31 original-authored saves holds it. A loaded one would strike again after every strike
  (AI-1598, High / Medium).
- A structure victim. The queued victim (order `+0x0c`) and the active one (`+0x5c`) hold the Building's object address, as for a unit, with no
  mark of the kind. The strike asks the object's class through its virtual slots and lowers `Building+0x42`. SAVE writes both words; LOAD
  binds Buildings before it maps the words, so both should survive (UNIT-649, Medium). The use order 0x24 has its own word, order `+0x68`. After a LOAD both words name the Building, the swing goes on, and the first strike lands.
- A dead victim. No found routine clears the attackers' words at the death, at the teardown or when the body leaves the map. The active word
  keeps the address of the object, which stays on the dead list. The queued one lasts until the next order. At the attacker's next policy pass a queued
  victim with action 0x10 puts it in command state 0xc with pending 0 (AI-1599, High / Medium).
- The failure tail of a refused route does not meet a strike of the same unit in play: the mover flag `+0x98` is set only at progress 0 and
  cleared in the same pass. If a save holds it nonzero, the picker replaces the victim, and in reach the running swing lands on the new
  one with phase and countdown kept (AI-1600, High / Medium).
- Who reads which word. Queued: script check 9 (only at pending 5, else 0), the policy, the executor, the picker. Active: the action body,
  message 0x72. In the unit card and the pointer no read of either was found (Medium). The group's choice is order `+0x20` (AI-1601, High / Medium).
- A body. At health 0 or less stage 1 starts a countdown; below 0 health falls by 1 every 4th full tick. With the countdown out and health at -10 or
  less the body is torn down. Then it loses 1 per 2 full ticks (Medium): stage 2 below -10, 3 below -20, 4 below -40, 5 below -600 with health -10001 and id 0.
  Stage 5 deletes nothing. A loaded stage 1 at -601 to -10000 goes to stage 5 after its countdown (the primary hero first to stage 4,
  then on by the same decay), a loaded stage 4 at -601 to -10000 at the first dead-list walk (UNIT-650, High / Medium).
- A script or structure cast at a body acts as at a living unit (Medium). Heal needs health above -10, Drain Life takes no more than health + 10, and
  Control Spirit needs a stage 2 body on the cell (MAGIC-872, High / Medium).

## Heal range, order letters, scrolls and the diplomacy window (first game)

- Heal scans. Both scans gather units by covered cell in the square of the spell's Max Range around the caster's own cell, then drop hostile and unseen
  invisible ones. The edge gap of two footprints is not read. Fliers are not in the list (AI-1610, AI-1561, High / Medium).
- Scroll orders 0x25 and 0x26. The arm tests that the item exists, that it has a first effect and that the effect's kind equals 0x29. It tests no
  kind of the item itself (ITEM-365, High).
- A group scroll cast sends one record subject to the unit limit. The server takes the scroll from the last unit listed
  (MAGIC-886, High / Medium). Completing a mouse selection first disarms a previously chosen scroll.
- The starting hero is torn down by the same rule: 8 sub-ticks after the death sub-tick for a fighter, 12 for a mage, at health -10 or less. The full
  tick's reporter can set his health to -50 and send the loss message before that (UNIT-674, UNIT-214, High / Medium).

## Commands and defence around a SAVE and a mission entry (first game)

- A SAVE writes no waiting command. The option values stand in the file at once, the actors' orders only after the next sub-tick. After a LOAD the three party commands come from the values the process already holds, not from the file: formation and retreat from the view, autohealing from the global `[L06258]` (SAV-1951, MENU-484, High / Medium, amended: MENU-693).
  After LOAD the units use the retreat level of before the LOAD, while Game Options shows the file's, until OK is pressed. (MENU-484)
- A town file holds the last mission's view options (SAV-1952, SAV-1470, High / Medium).
- First game: a town LOAD opens no map file for the stored map name and puts the saved view back untested. In town only the closing of an open spell book bounds the line, by the last loaded map; with none loaded it goes negative (SAV-2203, High / Medium).
- A mission entry sends the autohealing command, which derives every actor of the Player. Until then a hero who lay fallen at the victory keeps the halved defence unless an item, a load step, training or an effect derives him; Medium for no other derive (UNIT-709, High / Medium). The town save holds the halved value unless he carried an effect on a characteristic at the end. The settings panel confirmed in a town changes nothing: with no map running the server drops its commands (UNIT-709).
- The hire writes no Token `+0x08` of a Unit and the LOAD binder reads it as an id; that it holds allocator residue is Medium. The 24 saved units of row 26 agree with the hire constructor except in `+0x50`, read as the action clock (Medium); that they were hired is Medium (SAV-1953, SAV-1954, High / Medium).
  ROM1 EN and RU SAVE widens the hire byte `+0x14c` into `+0x148`. LOAD clears the byte for siege. Three mission 150 saves each hold 15 siege Units with type zero and 30 typed Humans, with both siege flags set (SAV-1954 as amended, SAV-2238).
  In three EN saves of mission 150 (original authorship Medium), 13 of the human Player's 15 siege units hold a nonzero number at Token `+0x08`, two of them 128, which a map unit holds too (SAV-1963, High / Medium).
- Gold held in the hand stays there through Escape and the F-keys, and the saved purse holds it (MENU-485, High / Medium).
  LOAD empties the hand: the message with the pack of an own hero deletes the held gold. (MENU-485)

## Domain byte, wide movers, unit numbers and lost scrolls (first game)

- The domain byte `+0x4a`. The constructor, the table row and LOAD set it. No writer in play was found, and no routine moves an actor between the ground and
  the air slot (AI-1622, High / Medium).
- A wide mover (side 2 and more). The near search tests the whole square at each neighbour and gives a blocked cell no label. The mover gets another step, or no
  route (Medium for the composed walk); then it stands, turns and searches again on the next pass (AI-1623, High / Medium).
- Script command 17, Roam. Its centre is the present cell of the first member in the list, with no test of health or map. A Group without members makes the arm
  read address 0x10. Actions and claims of the members are cleared, the pending order is kept (AI-1624, High / Medium).
- The unit number `+0x08`. The map spawner stores one; no store by another maker is known (Medium), so a made hero, a hired man and a summoned creature keep
  leftover memory (Medium): 0 in 33 saved records of made heroes. A person carried to the next map keeps his old number (UNIT-697, High / Medium).
  No trigger of a shipped campaign map names the number of a person carried to it (UNIT-735, High / Medium).
- The first minimap paint of a mission marks no object: no cell is in sight before the first map step (MENU-508, High / Medium).
- A dying body can come back above 0 health without a heal: poison with a protection above 100 adds health and does not reset the dying mark. Speed stays
  halved, and the kept order runs again (UNIT-699, High / Medium).
- A structure's drawable starts with animation phase 0 at mission start and after LOAD (UNIT-700, High / Medium).
- A scroll used in the wind-up of a mage's staff blow is lost when no further command or death comes before the release: the release puts the staff in `+0x68`. The scroll's Spell is cast after the blow and takes mana
  (MAGIC-896, High / Medium).
- Too little mana. The client sends the cast order all the same. The server refuses it before any message, so the player gets no sign (MAGIC-897, High / Medium).
- An effect in flight keeps its target pointer when the target dies (Medium; writers of the word were not counted). It is applied once to a body that still has an owner, and ends in any case
  (MAGIC-901, High / Medium). Ordinary retirement between effect passes moves the target to the dead list (Medium for survival).
- A Group deleted in play leaves its pointer in the script nodes (Medium; writers of the pointer were not counted); a node's order then uses freed memory.
  The actor removal and SAVE delete an empty Group only for a human Player (TRIG-276, High / Medium).
- Trace lines. The D flag prints the turn time and unknown instants, the T flag each fired trigger and instant. They go to the players as message 0x91
  (TRIG-275, High / Medium).

ROM1: a Stand Ground given to a mage who walks towards the target of a scroll ends the program: the scroll's return reads through `+0x64`, which is 0 then, at
`L21185`. The scroll's effect was written (Medium). — AI-1644 (High / Medium). A scroll from a shop or a sack behaves the same; it comes back only after a book cast of the same spell.

In EN runs of the original:

- After one cast at a cell (also his own) a mage with an attack order attacks his first victim again with no new order; by reading, only if that is the nearest visible enemy in reach (AI-1670). Without an attack order he stands until an enemy comes near; a cast at a unit was not made (AI-1638, Medium). After a cast at another unit the same holds: he does not pursue a first victim who is out of reach (AI-1670).
- One hero mage with his staff taken off took an attack order and stood; the attack began when the staff was put back on (AI-1639, Medium). State 3 passed scoring. Only the mage bit admits the later short-reach diversion (Medium for the run).
- A unit with a book and no Heal that defends a hurt unit ends the program at `L18495` (AI-1640, High / Medium). The state 8 setter itself does not require Heal. An ordinary source of the missing slot remains Unknown.
- A summoned bat over its ground target did not move: it turned to heading 0xE0 and struck from its place (AI-1641, Medium).
- One book order of an attack spell is one cast (a Heal order gave three casts); a target written dead on the walk gets one cast at its body (AI-1642, Medium). A target that is gone still takes one cast at its last cell (MAGIC-949).
- A Move whose member cell was written to 0 during the walk goes on past the ordered cell; the read aim is cell 0,0, not reached in the run (AI-1643, Medium).
- With a mage that can heal near, a Ghost of maximum 0 ends the program: the heal search divides by the maximum at `L00068` (MAGIC-916, MAGIC-570, High /
  Medium). A Ghost of health 0 is at stage 1 at once and at stage 5 when its wind-down count ends. With no healer near it enters stage 1, then 5; a blow can reach it, and an enemy chooses it only when he has no other victim in reach.
- A book Heal at a unit at -12 reached the apply and the training call and healed nothing; mana was seen to leave only at a cast whose apply was not reached
  (MAGIC-682, High / Medium).
- A warrior's double click on a scroll with no effect used it up by the wear command 0x22 and cast nothing (MAGIC-917, ITEM-259, Medium).
- A click on a hired man with a thing in the hand drops the thing and selects nobody; his figure and card then show because he is under the pointer. The next click, also the second of a double click, selects him (MENU-772, High / Medium).
  The thing falls on the cell of a unit under the pointer only if that unit has bit 0 of `+0x18c`, which a hired man has not, and is within 2 cells of the primary; else on the primary's cell. (MENU-524)
- The lift of a worn item needs a move point on the picture of the item (TOWN-774, Medium for the run). A worn item released there stays worn on the server; the next change of worn items shows it again.

## Walk to a book cast, a shared centre and a cast during an attack (first game)

- A unit that walks to the target of a book cast loads the target's cell at every call and uses it at each centred pass, never in transit. The loaded cell reaches the route only with a full search or a rebuild,
  so the walk can go on to a cell the target has left. (AI-1634, High / Medium)
- A flier of domain 3 and a ground unit can stand on one centre, because each tests its own occupancy bit. The distance is then 1 and the heading 224. The pursuer turns to 224
  and strikes. The pursuit walk has no step apart. (AI-1635, High / Medium)
- A cast ordered by hand during an attack leaves the queued victim and the running swing. After the cast the unit is in state 0xc: the group pass picks the nearest visible enemy
  within reach and the old attack is not resumed. (AI-1636, High / Medium)

A wide unit placed on a taken cell holds only the cells before it in row order; its next crossing or its removal clears them. (UNIT-740, High / Medium). None of the six direct call sites rolls back the occupied prefix.

## Outpost countdown by script, panels under the mouse and unused routines (first game)

- Script instant 31 sets the countdown of each Outpost of a named Group. The Group returns that many phase-12 steps plus one after its last member's teardown, once; later
  returns take 120 again (UNIT-759, High / Medium; it settles the Unknown of MISSION-113 on the store). No map among the 38 of the English install holds the instant.
- First game: a random sack of a multiplayer map that falls on a refused cell is deleted and not laid elsewhere; the cells are drawn from 10 to the map's size less 10 (ITEM-423, High / Medium).
- First game: an outpost's stock has no upper limit. Entries are added at the end only and none is taken out, so each return builds every entry again (MISSION-266, High / Medium).
- First game: on a multiplayer map a unit whose Player's line ends inside a shop is put back on the map by the shop's next pass; everything on the shop's table is deleted, the Player's own things too (SHOP-392, High / Medium).
- First game: the mission end deletes the script object with its registers, marks, counters, lists and tables, and the map loader makes a new one whose registers, marks, counters and lists start empty (TRIG-328, High).
- First game: at a mission end emptying the world's list of living units deletes no unit. A deleted Player's units are deleted as members of his groups (Medium: every unit is in one), a kept Player's units outside type words 0x21 to 0x3f one by one; dead units, sacks, effects, structures and casters are deleted with their lists (UNIT-841, High / Medium).

- First game: thirteen more routines are not reached in play (Medium). One of them is the stamp of every unit's sight on a grid; the direction routine `L25325` has no caller either (MOVE-511, High / Medium).
- First game: 21 write and read routines of lists, arrays and tables are not reached by a save or a load (Medium). Groups, players, effects and structures are saved by other routines, one element after another (SAV-2043, High / Medium).
- `L00518` is a fixed mission controller with its own Group index and four picked actors (`L24604`). No call of it was found (Medium), so no path that makes a Group follow it
  in play was found (MISSION-226, High / Medium).
- The two disc stamps on the 256x256 plane at the start of the sight object have no live path, and no reader of that plane was found (UNIT-760, High / Medium). Sight uses
  the byte map and the line-of-sight planes only.

## Cast distance, bodies, placed Humans and a leaving player (first game)

- A kill counts for a Player only when the killer has a type of 0x21..0x3f and health not below 0: `Player+0x4c` for a victim of that type range, `Player+0x48` for others.
  `Player+0x54` counts the deaths of the primary hero (HERO-286, High / Medium).
- A torn-down body keeps an empty pack at every decay stage. Script checks 12, 16 and 17 and the item actions still reach it; a weapon with parameter 15 of 0 stays in its
  weapon word (ITEM-386, High / Medium).
- A placed Human gets the stock record and its gear, a derive, then the map's nonzero defence, absorption, protection and skill bytes as stores, and last the map's bag. A weapon
  put on from the bag derives again and removes the authored words. Armour or a shield adds its block to them and takes the replaced piece's block off; it derives too when
  the load quotient changes, a piece carries an effect, or the shield takes a two-handed weapon off (UNIT-764).
- When a player leaves a network session every unit of his list goes off the map with owner 0 and health -50, raised Ghosts too (the raise gives a Ghost no timer), and none becomes a body. A fallen unit leaves
  the list at the pass after its teardown (UNIT-765, High / Medium).
- A client lost over own TCP/IP is removed the same way: the host closes him at its next pump, then removes the Player (SESSION-377, High / Medium).
  When the host's process ends, a client leaves the map for a menu page after about 1 second without a text; progress since the host's last snapshot is lost (Medium: read, not seen). (SESSION-377)
- A LOAD from the menu deletes the old session and builds a new one, also over a running mission (SAV-2007, AI-1047, High / Medium). The script lists are
  not in the save; the binder builds them from the map (SAV-2006, High / Medium).
- With resistance not below 0, no spell lifetime reaches the 9600 of the Effect timer up to power 100; the longest word is 6312, of Invisibility (MAGIC-923, High / Medium).
- A unit that another unit's slot links into the world list (the raise of Control Spirit) stands at its tail. It gets its slot in the same pass, or in the next pass when the
  linking unit was the last of the list (MOVE-470, High / Medium).
- The walk takes the next unit before it runs a slot, and it unlinks a finished unit after its own slot, so no other unit is skipped or run twice (MOVE-471, High / Medium).
- At a mission start the party stands behind the map's units, in the order of its Player's list; a hire or a companion added in town only joins that list. After a LOAD the walk goes
  by Player, Group and member (MOVE-472, High / Medium).
- Between the area pass and the actor walk of a sub-tick nothing touches a unit's health or place (MOVE-473, High).
- One slot of a unit runs its attached effects, tests health, runs the order (a step moves the unit there), then one arm: a blow or a cast. A fallen unit gets no order;
  the kill award and the kill count follow its teardown in the walk, at the victim's place; the award for a blow is paid in the striker's slot (AI-1658, High / Medium).
- First game: a lasting effect laid on a unit in step R first runs in the effect pass of step R+1, before any unit of that step, and the target's property changes in that same call (MAGIC-938, High, amending MAGIC-435 and MAGIC-702).
- First game: a point, scroll or weapon spell released in step R changes its target in R+1, a projectile after its flight, a cloud at its first pulse, R+2 or later. A worn item or a potion acts in the step of its own command (Medium) (MAGIC-939, High / Medium).
- First game: two effects of one spell laid on one unit in one step both wait. In the next effect pass the first attaches its copy; the second gives that record its time and, unless the second is continuous, its amount, and links nothing (MAGIC-940, High).
- First game: a SAVE between the laying of an effect and its first run writes it as a PointEffect of the world list, with the child Effect and the target's old key and without the caster. The first effect pass after LOAD applies it (SAV-1989, High / Medium: no original file shows that interval).
- First game: the mission's end stores no Order or Mover byte of a kept member. A town SAVE carries his strike, cast or step under way in Order `+9`; the actor's own action words are cleared (SAV-1990, High / Medium, amending SAV-1353).
  A town SAVE after a cast cut by the mission end has Order `+9` 2 (wind-up) or 3 or 0 (walk), an old address in Order `+0x30` and no item in the cast slot. The clause that a waiting scroll always goes back to the pack is retracted: it holds only for a Spell of the same id. (SAV-1990)
- First game: the pending order and the queued target words of a kept member stay in his Order as old addresses, also of deleted objects. Only the actor's own target words become 0 (SAV-1991, High).
- Second game: of two effects of one spell laid on one unit in one tick the first attaches its copy in the next pass; the second raises that record to the larger amount and the larger time and links nothing (R2-ENGINE-6252, High).
- Second game: the victory routine stores no command or movement byte of a kept member. The town save carries his cast or step under way in command `+9`; the unit's own action words are cleared (R2-ENGINE-6253, High / Medium).
- Second game: the pending command and the queued target words of a kept member stay as old addresses that name no record of the town save; the unit's own target words are 0 (R2-ENGINE-6254, High, amending R2-ENGINE-2392; R2-ENGINE-5293).
- First game: a script stores defence or absorption in the live word only. A person loses it at his next derive, as at a protection's start and end; a creature keeps it through a derive. A SAVE writes the live word and LOAD restores it (UNIT-786, High / Medium).
- First game, mission 151: the script renews four Protections on four guards every 16 sub-ticks; the four Protection words read 95, also in a SAVE and after its LOAD; Astral reads 25. Its absorption of 200 stands for 2 sub-ticks of each 16 (UNIT-997, High / Medium).
- First game: no code read writes a creature's authored Shooting byte after placement (Medium: no block copy); a person loses it at his first derive. The two mission-110 files read that hold 0 have no recorded writer (UNIT-787, High / Medium / Unknown, amending UNIT-352). A fresh mission 110 saves 3 for units 7, 9, 16 and 47 to 54. A creature keeps its authored Shooting value (UNIT-787).
- First game: the step that sets action 0x10 ends each effect of the dying unit by one timer call and unlinks it at once. A SAVE of the body then holds an empty effect list and mask 0, unless a script casts on the body later (Medium) (MAGIC-942, High / Medium, amending MAGIC-464 and MAGIC-399).
- First game: both Group setters write a destination for every member. Script and command joins build a new Group and an Outpost rebuild ends in guard; no decoded shipped map is found to reach a member without a destination (Medium) (AI-1664, High / Medium, amending AI-1473). The join of the party into its first Group ends in Stand Ground, so it gives no such member either (AI-1664).
- First game: after a LOAD in mid-step the unit is drawn still at the centre of the cell the step ends in until its next step starts there. No message found corrects the rest of the step (Medium) (ANIM-601, High / Medium, amending SESSION-213).
- First game: an equipment command does not stop a running strike or cast. Its release can fall in the unit walk of the same step, after the command and before the client changes the class; the picture of the shot already has the new class on the local path (Medium: delivery). A person placed by the map gets both messages at the entry (Medium) (ANIM-602, High / Medium / Unknown, amending MISSION-108 and MAGIC-426). A blow still under way ends with the reach and the damage of the new weapon; a cast already begun keeps the old weapon's spell. The client shoots at the tick of the new class or not at all. A player's drag is refused while the blow is drawn (seen in play: Medium); a drop at the end of the recovery is taken (ANIM-775, High / Medium).
- First game, seen: a mage whose staff is changed in the wind-up of a swing casts at the release what the staff worn then gives. Lightning to Stone Curse: both spells; the reverse: none. A cast from the book is not changed: the book's spell is applied and its mana paid (ANIM-789, High / Medium; ANIM-775).
- First game: while the selected unit is drawn in a blow, a shot or a cast, his client takes no weapon out of the pack and no weapon or shield on or off the figure. The wish is dropped. A weapon or shield already in the hand goes to the pack, and so off the body if it was lifted off the figure before the blow. Armour is free. The server tests nothing and acts at once (ITEM-574, High; no key that swaps weapons: Medium).
- Second game: the same refusal holds while the unit is drawn in a blow, a shot or a cast, by the mouse and by the keys F4 to F12; a key pressed then does nothing and is not kept. A weapon or shield lifted off before and let go over the figure then does come off. A drop on the pack or the ground is not tested. The server tests nothing (R2-ENGINE-7963, High; not seen in play: Medium).
- First game: what a worn thing adds to a fighter's weapon skill stands once in the live skill, held to 100 in all, after putting on, taking off, a gain of experience, a mission start and a LOAD (HERO-459, High; no other writer: Medium).
- First game: a person made from a Humans row whose own things add to a weapon skill has the addition twice, and one copy stays in the base when the thing is off (HERO-460, High; UNIT-352 as amended). One shipped row has such a thing; it stands on no campaign map, only on one EN network map (HERO-460, High; the number in play: Medium).
- Second game: a worn addition to a weapon skill also stands once in the live skill, but it is added after the limit of 100, so a skill of 100 with +4 is 104 (R2-ENGINE-7962, High; EN and RU).
- First game: the steps of a host stop neither for the pause key nor for an open window, with or without other players (SESSION-363, High).
- Second game: a party member whom a script took off the map returns to town with the rest and keeps bit 0x08 of byte +0x4c in the town save. In EN, the victory and next placement paths leave it set. Roster lookup accepts the bit after redeployment (Medium given successful placement) (R2-ENGINE-6297, High / Medium, amending R2-ENGINE-1920).
- First game: a hand cast at a unit that dies, is torn down or leaves the map before the install goes on: the caster walks to its last cell, the cast installs and the order ends there. No found release path returns the mana (no run: Medium) (MAGIC-949, High / Medium, amending MAGIC-541). The target object is not freed (MAGIC-949).
- First game network: a hand cast aimed at the unit of a player who departs goes on to the unit's last cell. An area spell hits whoever stands there. Teleport moves the caster to the cell, Control Spirit raises another's body that lies on it, every other spell on the unit does nothing. A computer's mage with an attack order keeps casting there, one under a group order chooses anew among the units still on the map (Medium). A Prismatic Spray admitted after the unit was taken off reads a null owner (Medium: no run) (AI-1896, High / Medium, amending MAGIC-949 and UNIT-765). First game network: a direct-damage area spell goes on after its mage's player was removed. Its first hit that leaves a monster hostile to the players alive reads the missing owner, which should end the host's program (Medium: no run). Poison credits nobody (AI-1897, High / Medium, amending MAGIC-1100).
- First game: an errand of the tavern does not end when a network player leaves. The program's own campaign record keeps errands and the departure writes none. The leaver's units go; the map's own units, script and marks stay. No way for a network player to take an errand was found, at the town's inn or at a map's (SESS-572, High / Medium).
- First game, seen once each: when the target dies on the walk the caster goes on and casts at the body; when it teleports into reach he finishes his step, turns and casts at its new cell (MAGIC-1138, High / Medium).
- First game: a scroll with no spell effect goes by command 0x22 and is used up, for warrior and mage alike. One whose spell is not its first effect arms a cast; the server then drops the scroll and nothing is cast, seen in play for both with made scrolls (ITEM-394, High / Medium, amending MAGIC-917 and ITEM-USE-113). A scroll for units clicked on empty ground sends nothing, yet leaves the strip while the server keeps it; the next drag then moves the wrong thing (the drag seen once, with made scrolls; ITEM-567, High / Medium).
- First game: a Heal gives a wounded man above -10 who passes the arm's exits (hostile bit, word `+0x98` = 0) at least 1 health; 0 only when he is full at its arrival. At or below -10 it gives nothing, yet the mana is gone and the mage's Water is trained; a mage who heals by himself began one in one of two tries (MAGIC-1147, MAGIC-682, High / Medium). The player's Heal clicked at once after a clubman's health is written to -10 or below is carried out; clicked 0.8 s or 2 s later it is a Move to his place (MAGIC-1154, High / Medium).
- First game, mission 100, seen once: the hero whom the map places with health 0 has the class of her staff at the first paint, stands for that sub-tick and then begins the fall (ANIM-797, Medium; ANIM-602).
- First game: a hand cast over an ordered attack ends in state 0xc with pending 0 for both aims; a cell aim resets by its own copy of the code. The old victim is attacked again only if he is the nearest visible enemy in reach (AI-1670, High / Medium, amending AI-1636).
- First game, seen: after a cast on himself or on a cell the mage does not resume the ordered attack. He takes the nearest enemy, or stands if none is in reach (AI-1853, High / Medium).
- First game: `mover+0x98` is 0 at every SAVE: the executor tail clears it in the pass that set it. 31 original files hold 0 in all 1,274 mover records. SAVE and LOAD copy the word; no routine of theirs tests it (AI-1671, High / Medium).
- First game: a party member keeps the id of his making; no mission entry gives a new one. With ids below 272 Brian speaks before Danath, and Fergard before Rood Glaen, as the lower bucket (numbers: Medium; seen once in play, a woman fighter: the page of mission 70 shows Danath, and Brian if he is in the party) (SESSION-369, High / Medium, amending DLG-ORDER-085).
- First game: the damage number comes with message 0x73. The receiving machine makes it when it drains the packets of that server step; nothing waits for a tick of its own. It lives 1,000 ms of real time, through any pause (SESSION-370, High / Medium, amending ANIM-NUM-020).
- First game: a press in a text line sets the caret and drops the selection, and a drag selects. A typed letter deletes the selection first, even if it then finds no room. A drag back over its start leaves letters selected (MENU-583, High). Shift with Left, Right, Home or End keeps the fixed end; Shift with a press, a double click and Ctrl with a letter mark nothing (MENU-730, High).
- First game: a cast ordered at a unit is measured edge to edge with fractions of a cell for a player, a computer player, an automatic heal and a creature. A cast at a cell and a cast of a building count whole cells; a script and the spell of a map cell measure nothing (MAGIC-1109, High).
- First game: at the start of a mission a ground unit that the map itself placed keeps its cell, its facing and the orders of the map load; only units carried over are set at the drop (MISSION-389, High).
- First game: the line "Turn %d. %d players online" is never shown. It belongs to the loop of a separate world thread whose launcher has no caller and no stored address (SESSION-380, High / Medium).
- First game: `Stats.lst` is never written. The writer has no direct caller, and no byte offset of the image holds its address (MISSION-244, High / Medium).

ROM1: a join without the CD mark needs 1, 2, 3 or 4 marked players for 0 to 2, 3 to 5, 6 to 9 or 10 and more human players; else "too few CDs". The panel and the text file print the human count; a computer player is never counted (SESSION-387, High / Medium). ROM1: when a line of the own TCP/IP mode ends, the units stay 300 full ticks more (Medium: the flag +0x3d is set), about 5 min. A return under the same name with the same character stops the time. In other modes they go at the next pass (SESSION-388, High / Medium).

## Ten named questions about the first game

- First game, item held, one unit selected: a release after a press on the pack strip changes no selection. After a press on the map a click selects nobody; only a frame that covers more than half of an own unit does. The unit under the pointer is tested for the drop cell alone (MENU-592, High / Medium).
  The item goes to the cell of a unit under the pointer only if that unit has bit 0 of `+0x18c` and is within 2 cells of the primary, else to the primary's cell; the selection does not change. (MENU-592) In the run the pointer over a hired man was the sack or the thing itself, and no arm answers to these (MENU-592, MENU-772).
- First game: a sack on the centre of cell (cx, cy) has its 32 x 32 picture at x = 32(cx - view), y = 32(cy - view) - ground height - 4. The shadow has the same y and its x is less by trunc(16 tan a), a the reduced angle of the light: left for a positive angle, right for a negative one (the centre as its place: Medium) (ITEM-410, High / Medium).
- First game: a burst (picture 13) is drawn with no test of sight or fog, on nobody's behalf. Message 0x86 goes to every connected player, and each client keeps it as a record of its own local player (other senders and other makers of such a record were not searched: Medium) (ANIM-631, High / Medium).
- First game: Drain Life works in the same call as its release, and in the same slot the caster's health was above 0. He can be at stage 1 then if something raised his dying body without the revive; one such way was found, an item or effect adding health (Medium). The stage stays 1 and the client calls sound event 2 (MAGIC-968, High / Medium, amending ANIM-130). Body armour above slot 1 bypasses the pack action checks. Continued selection at stage 1 is unverified.
- First game: the mission pack strip has (screen width - 160)/80 - 1 cells, a whole-number division, in one row: 5, 7 or 9 at 640, 800 or 1024. The Shop has 5 pack cells, 5 table cells and a shelf of 2 by 3 at every size. A unit's pack keeps its scroll place on the unit, not in the grid (INV-026, High / Medium).

- Second game (EN; RU but the weapon) map things go with what they carry (items: Medium). A sack frees its number at once; a unit of kind +0x4a above 1 when settled as fallen, kind 0 or 1 when his body is dust. The lowest free number is next (R2-ENGINE-6527, High / Medium).
ROM1: ending one of the lists, arrays or tables read here frees only its places; the caller must delete what they point to. Two kinds delete their elements: the spell book its spells, the Data.bin row arrays their rows (UNIT-851, High). The spell book clears each deleted spell’s slot before the array walks the pointers without reading them and releases the buffer (MAGIC-1077, INV-126).

ROM1: numbers of units, groups, players and structures in a script become pointers once, when the map or a save is loaded. The tables for it are locals and are gone after the load; later no number is looked up (Medium) (TRIG-340, High / Medium).

- First game, network: shots, blows, steps, damage, effect marks, areas, sacks and buildings go to every player, wherever they happen (Medium: the callers were read for shots, blows and damage only). No sender tests sight; hiding is left to the player's own machine (SESSION-425, High / Medium).
  A blow out of sight is heard, in a mission played alone too: its volume depends on the distance to the centre of the view only, and from 37 cells it is silent. (SESSION-425)
- First game: a chosen scroll is dropped by a click or frame that selects, by an ordering click, by the right button, and by another armed mode while the book is open. A group digit, Alt with a digit, E, a frame over nothing and the owner's death keep it; the next click then orders the whole new group (MAGIC-886, High / Medium).
- First game: a mage above his maximum health heals himself, like a damaged one: the test is for a difference, for a computer's mage and a human's. An ally above his maximum is not picked (AI-785, AI-1113, MENU-221).
- First game: a unit felled in mid-step closes two cells: its own until its teardown, and its claim, the next cell before the border or the old cell after it, until the teardown or an earlier recompute of that cell. Raised past the border it leaves the claim closed (Medium) (MOVE-641, High / Medium).
- First game: with the right button held the map moves under an open pack or book, not under the figure. A pan let go over the pack or book makes the next right click on the map cancel nothing; a right click on the figure cancels the armed mode or the selection (MENU-544, MENU-636, MENU-749, High).
- First game: a worn thing let go over the pack strip of the shop goes in front of the item under the pointer, onto an equal stack, or else to the end before the gold (TOWN-774, High / Medium).
- First game: after a LOAD a mage hero dies in 8 sub-ticks, not 12 (SAV-2198, High / Medium, amending UNIT-674).

- First game: a row of section `Outposts` in a mission's `<n>.ini` is `name;count;x;y;radius`. An absent number is 0, an empty one -1, a word 0. Every row makes one outpost of the computer Player `Outposts`; its first units come at the 121st step (MISSION-286, High).
- First game: a new client's line number is a free place (low word) plus a serial number (high word) that starts at 0x3bef and grows by 1 with each join. A lost client's place is used again, his number is not. The new line starts with empty queues (SESSION-430, High).
- First game: a line that fails twice is closed once; its player ends once and its object is freed once (Medium for two threads at one moment) (SESSION-433, High / Medium).
- First game: a Shop that nobody sets has a value limit of 10,000,000. The filler reads a copy of the limit that a LOAD does not restore, so a loaded Shop of a network map fills its shelves with the limit 10,000,000 (Medium: whether play can load such a map is Unknown) (SHOP-412, High / Medium).
- First game: the arrays by number of the uncalled script loader and of the uncalled group filing grow to any number; the places between are zero and no large number is refused (TRIG-348, High / Medium).
- First game: the rows of a group section in a mission's `<n>.ini` are `name;count;x;y;radius` too. An `x` of -1 (empty) takes the place of the first row whose `x` is not 0, an absent `x` is 0; an unknown name makes no unit (MISSION-287, High).
- First game: for each line the server counts the bytes sent: this tick, last tick, sum, maximum and number of ticks. Nothing acts on the counters (Medium) (SESSION-431, High / Medium).
- First game: the script's number tables are not in a save. A LOAD fills them from the numbers of the loaded units, groups, players and structures; the last of equal numbers counts. A unit made in play is given no number (Medium) (SAV-2053, High / Medium).

- First game: the 8 by 8 cell block table that wakes computer groups has one spare block on each side. Marks of a human's unit in the playable rectangle never leave it, on a 256-cell map too, and marks in the spare blocks wake no unit inside it (Medium that no unit stands outside the rectangle) (AI-1743, High / Medium).
- First game: kills by kind are not kept for the unused `Stats.lst`. Each player's number of killed monsters is kept, saved and shown on the character page (MISSION-307, High).
- First game: 65,535 numbers exist for units, structures and other things, given lowest first. An order finds a target or a unit only by a number up to 32,767. With no number free the search leaves its table (whether play reaches either is Unknown) (MOVE-541, High / Unknown).
- First game, map shop: each customer has his own list of the goods, copied at entry, so another's purchase shifts none of his rows. Taking a good that is gone only sends him the shelf again; a take is cut to the pieces left. Empty goods leave the shelf at the end of a visit (SHOP-432, High).
- First game: a map shop or an outpost at health 0 works on: entering, buying and sending out units test no health. A map inn has no use at any health. A map object is deleted only with the whole world (Medium: no other way found) (UNIT-881, High / Medium). A usable shop hit permits the Use cursor without a health test (Medium). Hit availability at zero health remains open.

- Second game EN: an armour that a save puts in a person's weapon place is used as a weapon: a strike reads its spell 24 bytes past its end. At his death it can go into the sack and stay in his hand, and the body's end destroys it (Medium) (R2-ENGINE-6766, High / Medium).
- Second game (EN; RU ends equal) only a shot can ask to leave the client's list; unit, sack and structure never do. An object's end frees effects, marks and pictures and stops no sound (cry runs on: Medium); grids are cleared next frame (R2-ENGINE-6824, High / Medium).

## Unread routines of the client, fourth part (first game)

- First game dialogs of the tables L25232 to L12929 are made anew at each opening and deleted at the closing, so an unconfirmed entry is lost. Two objects stay: the Drop Gold box and the server console. No third was found (Medium) (MENU-614, High / Medium).

## Unread routines of the client, sixth part (first game)

- First game: of bodies in one draw plane on one cell one is drawn, the last written: the higher group (id/16 modulo 17), in a group the older. A stage-1 body is in the living units' plane, not in that of later corpses (in play: Medium) (ANIM-670, High / Medium).
- First game: a held mouse button repeats in 7 of 96 window classes: characteristics panel, pack, two item strips of the shop, spell book, text box, scroll bar. The panel acts on the button now under the pointer (MENU-635, High / Medium).

## Readings of routines without a claim (first game)

- First game, orders: the record of an order is not cleared, so 0x14, 0x17 to 0x1b, 0x1e and 0x1f carry bytes of an earlier order. In the server arms read (all but 0x1f) only fields the sender set are read; the server looks up a target for 0x19, 0x1b, 0x1e and 0x25 alone (SESSION-446, High / Medium, amending SESSION-385).
- First game, own TCP/IP: a program that connects and stays silent holds one of the places as long as its line stands; no timer was found. It gets no message meant for all players (Medium). A player who stops reading may hold the host (Medium: no run; the send runs on the thread of his window) (SESSION-448, High / Medium, amended by SESSION-466).
- First game, network: the server answers 0x08 and 0x09 with a text (0x09 also asks it to end) and 0x1c with a move order, but nothing was found that sends them. Eight more kinds are known to the reader alone. No kind is made without a reader (all Medium) (SESSION-445, High / Medium).

## Readings of routines without a claim (first game)

- First game: the shelf frees its pieces with itself; the trade table frees its list but not the pieces in it; the strip of the pack has no list of its own. The Shop's Exit button and Esc give the table's entries back before the leave (Medium); other ways out were not followed (SHOP-423, High / Medium).

ROM1: the 21 ready-made network records are built before the program starts, their head zeroed. Six get a kind there (0x91, 0x76, 0x6b, 0x86, 0x87, 0x82); the others hold kind 0 until a sender sets one. One is used by nobody (SESSION-450, High / Medium).
- First game: each cell of a grid for things holds one picture and a mark that it is right. A paint makes the picture when the mark is clear; the routes read clear it on a change of the list, the unit, the size or the place; no old picture was found (Medium) (SHOP-442, High / Medium).
- First game Shop: the trade table takes five different things, with any count of each. A sixth is refused before it is put down; a double click leaves it in the hand (Medium for the release after it) (SHOP-443, High / Medium).

- First game: a group that a script turns into an outpost's stock is counted by class and by the low byte of the row: Units first, then Humans, by sixteens of the row number. Rows 256 apart would count as one kind (Medium that such rows are met) (MISSION-321, High / Medium).
- First game LOAD: every number of an armour or a shield comes from the save but two: the row address is made again from the row number, and the byte `+0x4c`, a map shop's count of customers, starts at 0 (SAV-2088, High).
- First game: at the program's end the network closes in the order of use: ready-made records, connection, client packet store, server packet store. No end was found that uses freed memory (Medium) (SESSION-465, High / Medium).
  No fault was found by reading the routines from Quit to the end of the window (Medium). (SESSION-465)
- First game, own TCP/IP: the host sends on the thread of his window over a socket that waits. A client whose machine stops taking data should stop the host's game and the packets of all others (Medium: no run); the program has no packet queue and no send time limit (SESSION-466, High / Medium).
- First game: a return to the main menu deletes the server object with its lists, script, map and spells; the next game makes them anew. The emptied holder of the world lists and the `Data.bin` tables stay (SESSION-467, High / Medium).
- First game: script numbers of units, groups, players and structures are whole 32-bit numbers; 0, negative and large ones are ordinary, and two different ones never fall together. A unit numbered 10001 or more cannot be named by a script (TRIG-383, High).
- First game: units, humans, buildings, items and spells keep the address of their row. A table changes its length only while the tables are read, before any world exists (Medium: direct calls) (DAT-121, High / Medium).

- First game: no list or table of a running script goes into a save: the script's archive routine moves fixed fields, and no call of the containers' writers was found (Medium). They are built again from the map, and a running script does not change them (Medium). One keyed table class of the script is never made (TRIG-388, High / Medium, amending SAV-2006).
- First game: a freed place of a list goes to the head of the free chain, and the list's memory is given back when its last place is freed. This holds for 14 lists of one shape and for the keyed table that was read (MOVE-561, High, amending MOVE-522).
- First game: 16 record classes of the network have a fixed length of 1 to 159 bytes, the kind byte included; six take it from fields of the record. No sender or reader read compares a length with the room. Medium that play cannot pass it (the word list holds 65,536 words), except for goods, where play may (SHOP-403, Medium) (SESSION-470, High / Medium).
- First game: a second network game of one run starts with new lines, places and byte counters. Kept are the serial number of joins, the spare packets, the drop time of a modem (10 s) or of `-waitforever` (none) and, after an earlier local game, the old local line, for whose waiting records no reading path was found (Medium; Medium that they grow in number) (SESSION-471, High / Medium).
- First game: a campaign opens no network session. Its commands go over two line objects inside the program. Pump, send and close test the connection's state first and do nothing (Medium after a visit to the network pages) (SESSION-472, High / Medium).
- First game: the arrays of goods, customers, men for hire and map data grow by an eighth of their size, at least 4 and at most 1024 places. New places are zero, no limit is tested, and taking rows out moves the rows behind to the front (SHOP-452, High).
- First game: class slots answer what an object is: item, unit, humanoid, building, and for buildings outpost. Spells, effects and the sack answer no. No routine found asks a world object the item question (Medium) (UNIT-901, High / Medium).
- First game, DirectPlay without guaranteed delivery: a packet is sent again after the latency the driver reports, 1 s for a modem; no answer time is measured. The command-line option `-waitforever` turns the drop off for a joining client (ANIM-705, High, amending ANIM-607).

- First game, tables of the map view: no limit but the 16-bit number. A record for a unit number already there updates that thing. A shot takes the next number untested, so after 65,536 shots a former one still there is replaced and not freed (Medium) (ANIM-710, High / Medium).
- First game: the end of a dialog gives memory back; no message, setting or pointer call is in it. One end among 60 class tables, the school room's cell view, stops its sound; the end of the map dialog also closes the handle of its search thread (MENU-674, High / Medium).
- First game: neither the clean-up at a map end nor the reset of a LOAD disarms a pressed command. The armed command and the lit cell of the command panel stay until a click that selects or orders, the right button or a command without a target (in play: Medium) (MENU-676, High / Medium).
  After LOAD an armed attack still acts: the first ground click moves the units the file selects and then ends the mode. (MENU-676)
- First game screenshot: the whole visible screen in 24 bits, with the pointer (Medium). Rows are taken at the screen width, not at the row length the system reports. Ctrl and numpad plus store a picture in each frame until Ctrl and numpad minus (SESSION-477, High / Medium, amending SESSION-401).

- Second game (EN; RU but the leave): the killed drop worn things and pack as a sack, not the book; NPCs and +0x1a0 units drop neither. A hired man let go at a win is destroyed with all he has: no sack or gold, and no message (Medium) (R2-ENGINE-6948, High / Medium).
- Second game EN: beside the view step and map ends, a client object goes by message 0x6a (its number), a body health below -600 (number under 0x6000), 0x97 (things of a player who left) and an inn end (no other way found: Medium) (R2-ENGINE-6976, High / Medium, amending R2-ENGINE-5139 and R2-ENGINE-6824).
- Second game EN hero row of shop and inn: people stand in the walk order of the client's table: of the numbers 1 to 15 the last put in is first. The fallen are left out, the petrified are not. The second list, of hires, is used by nothing (Medium) (R2-ENGINE-6979, High / Medium).

## Unread routines of the client, seventh part (first game)

- First game random sack of a multiplayer map: up to 3 things, each weapon 40%, armour 25%, shield 15%, potion 20%. No ring, amulet, staff, book, scroll, quest item or magic; price at most 500 except after 50 refused draws (potion 20) (ITEM-468, High / Medium).
- Map file unit on a border cell: moved into 8..size-9, then tested; only a taken or blocked cell removes it (ROM1, mission and multiplayer). ROM2 EN moves it too, but with Session +0x74 set a row under 12 is refused (R2-ENGINE-2094) (TERR-408, High / Medium).
- First game multiplayer: a kill of a non-humanoid creature pays its whole XPvalue in gold to the killer's Player, if the killer is a humanoid or a hero. The creature's owner is not asked and loses nothing. A creature that kills pays nobody (HERO-349, High).
- First game: in a host the server part and the client part run in turn on the main thread, so they never use one shared record at once. The other threads reach no record by direct calls. Indirect calls and server passes nested in client calls are Medium (SESSION-495, High / Medium, amending SESSION-385).
- First game: the record of a unit's changed fields holds at most 66 bytes of fields, 73 in all, in a room of 1024 (SESSION-497, High, amending SESSION-470).
- First game: by the code, not run, only a normal end of the program runs the network's end steps. A fatal picture box and an uncaught error exit past them, and so, inferred, does a fault (Medium) (SESSION-499, High / Medium).
- First game: the class slots for a turn, a step and a kill are empty in the four item classes, so no piece changes through them. The walks that call them go over units, buildings, temporary casters and effects (ITEM-508, High; no other call: Medium).
- First game: the town and training pages free their pictures and sounds when closed and again at their end. Closing the training page frees the school view's too, closing the Shop the merchant view's (MENU-695, High).
- First game: "Rating" in the unused statistics file is the hero's field for what a kill of a creature is worth. For a person it is 1% of his skill experience when he was made or last used an item, so "Best Rating" would have rows (MISSION-351, High / Medium, amended by HERO-453).
- First game: no network record is kept whole through the copy routine of its class. Only 10 of 720 calls through slot +4 hand over no delete argument, and none is on a record; a target in a register would not be seen (SESSION-496, High / Medium, amending SESSION-411).

## Readings of routines without a claim, part s (first game)

- First game, DirectPlay host: a packet whose sender has left the table of lines is dropped with a warning. So a late packet of a gone player does not reach the one who took the place (Medium: it needs that DirectPlay gives no old number again). A program with one line does not look at the sender (SESSION-481, High / Medium).
- First game, map shop: a good that another customer bought out stays as an empty cell without picture, number, price or hover text, and nothing can be taken from it (SHOP-463, High).
- First game, key `Humans` of a mission's `.ini` file: no limit of rows. People are seated in file order after the party; one without a free cell is deleted without a message (MISSION-336, High; made again at a new seating of the party: Medium).
- First game, map shop: without an open visit Buy and Sell do nothing and Undo logs a line. Leave on a network map seats the unit again though it never left, so that it stands in the list of units twice (Medium in play). A visit belongs to the Player, not to the unit (SHOP-462, High / Medium). It answers what SESSION-407 left open.
- First game: a player who enters a running game is told of units, bodies below stage 5, structures with durability, sacks, lasting spells on units and spells lying on cells; not of shots in flight (SESSION-482, High; shots: Medium).

ROM1: LOAD (units, persons, buildings, spells, armour, shields, weapons), a spell by number and the effect kinds use a `Data.bin` row number without a test against the count (effect in play: Medium). A name search and a new building test (DAT-136, High / Medium).

## Readings of routines without a claim, part t (first game)

- First game: the sections of all missions' `.ini` files share one table without a limit. A replaced section stays in memory; the table ends with the session (MISSION-341, High).
- First game, hire list: the 15 units shown are made for the visit and stand in no list of the world. The hire or the building's end deletes them; a repeated list request before that leaves them in memory. Their 15 thing numbers come back only with the next game or a LOAD (TAVERN-241, High).
- First game, network: a line's packets, the free packets, the new and closed lines and the table of connections each have a lock; all other lists are used by the main thread only. A line cannot be closed twice by two threads. A modem close or a failed thread start can stand still (SESSION-486, High; the standstills Medium).
- First game, map shop: the shop's own goods on the table of a customer whose line is lost are deleted with it. The shelf keeps the lowered counts for everybody until the shelves are filled anew (SHOP-467, High).
- First game, LOAD: the script finds a dead unit still, because the list of dead is one source of its number table. A name that is gone drops the condition or instant, and later conditions move up a slot, off their saved values, which the next pass writes anew. The fired-once flags are kept by the trigger's place and do not move (TRIG-403, High / Medium). The join moves the actor into a new group. A shipped loss of the named group by transfer remains unverified.
- First game: when the world is emptied each thing leaves its list before it ends, and an end that reaches map or script tests a pointer that is 0 once these are gone. No double end was found (UNIT-916, High / Medium).

ROM2 EN: the client empties its table of units at once in three places: a join, Back on the character page, the opening of the main menu. That frees no unit; the one shown there is freed next. A number met again finds the same unit (R2-ENGINE-7004, High / Medium).
The width of the changed-field mask selects the record code. Widths one through four select 0x6e, 0x6f, 0x70 and 0x6c respectively (SESSION-497).

Nine copy slots allocate distinct record layouts. Two use a destination count before copying the source (SESSION-411).

The statistics array cleanup walks backward from count minus one and releases each non-null row before ending the array (MISSION-307).

The record at L25633 sets table L27455. Its end helper, like the other listed end wrappers, installs the common base table (SESSION-450).

- ROM2 EN shop and inn hero insertion passes the previous count as the slot and returns that index. (R2-ENGINE-6979)

- In ROM2 EN the destructor of the holder of worn things (table L27891) deletes each item and zeroes its slot. The holder appears unused (Medium) because the EN section scan found no direct caller of its maker. (R2-ENGINE-6948)

## Dialogs, pages and settings of the client, unread routines (first game)

- First game: options are read from the registry at the start and not tested. A number outside its button group marks no row, and Ok stores it again. Play takes a wrong retreat value as 0, a wrong formation as 1, an autohealing value of 3 to 100 as that per cent of mana, and keeps the old value for any other (MENU-693, High / Medium, amending MENU-484).
- First game, last line of the server console: "monsters" counts all living units on the map, heroes too; corpses and sacks have their own numbers, and a sack counts as one. "cpu" is the time spent in 16 world steps, in ms, divided by 10: a per cent only at 16 steps a second. It is painted once in 16 steps while the window has the focus (Medium) (SESSION-493, High / Medium).
- First game screenshot: all memory of a picture is given back when its file could be opened. If it cannot be opened, three bytes per pixel stay lost until the end of the program. If the memory is refused, the copy writes to address 0 and no file is made (as seen: Medium) (SESSION-492, High / Medium).

- Second game (EN; RU in part): in a film the main thread serves only window messages: no session tick, no client message is taken in; network threads were not read. It waits without a pause (High). No film over a running map (Medium) (R2-ENGINE-7033, High / Medium).
- Second game EN: 18 deleting forms of page parts, lists and the shop free the memory only on a mark. A second end does no harm to lists and an item's effects, but frees an array twice. No second end in play was found (Medium) (R2-ENGINE-7038, High / Medium).
- Second game: a campaign victory writes no movement word of a hero inside a shop or inn; a network game puts him back on the map and writes them (R2-ENGINE-7144, R2-ENGINE-6253, High).
- Second game: a talk takes the first unit with the speaker's number in the client's table; an Inn's NPCs are deleted when the Inn is left (R2-ENGINE-7145, High / Medium).

## ROM1 program paths

For the kill value after item use, see the [related rule](../hero/experience.md#rom1-program-paths) (HERO-268).

For panel state after town LOAD, see the [related rule](../sav/application.md#rom1-program-paths) (SAV-1486).

For release over the Escape menu, see the [related rule](../menu/format.md#rom1-program-paths) (MENU-460).

For host connection limits, see the [related rule](../session/format.md#rom1-program-paths) (SESSION-451).

For map cleanup at mission end and shutdown, see [world teardown](../unit/format.md#rom1-program-paths) (UNIT-953).

- Second game: the class byte of the Retreat setting is 0 for every hired man; he flees at the set 0, 10 or 30 percent of his full health and never backs off (R2-ENGINE-7492, High).
- Second game: a script's order to attack a dead unit is taken and withdrawn at the group's next turn: programme 0, each member with order 0xc at his own cell (R2-ENGINE-7518, High).
- Second game: the player's own hero is treated by the Retreat setting like a hired man: class byte 0, back-off 0, flight at 0, 10 or 30 percent, whatever he wields (R2-ENGINE-7492, R2-ENGINE-506, R2-ENGINE-1499, High).
- Second game: in the 25 saves that the original wrote in its own play the class byte of the Retreat setting is 0 in all 879 group members, 45 of them of the human player (R2-ENGINE-7492, R2-ENGINE-1795, High).
- Second game: hired men 1 to 7 have class words 15, 5, 100, 102, 101, 23 and 26, so with one of them alone selected the pack stays shut, the figure gives nothing and he lifts no sack (EN) (R2-ENGINE-7567, R2-ENGINE-5671, R2-ENGINE-5754, High; R2-ENGINE-5671 partially retracted: hired men have other classes).
- First game: the start order of a mission computes every hero and man of the player anew with his whole experience (UNIT-1005, UNIT-351, High). Seen once: the maxima of health and mana stay old in the town and are new in the restart save of sub-tick 1, a point or two above the points he has (UNIT-1005). Second game: no recompute was found on the entry (Medium); the old maximum stays until the next recompute, which uses the whole experience (R2-ENGINE-7618, High / Medium).
- First game: a hired man becomes the one selected unit by a click, a frame, his digit key, key E when alone, the loss of the others selected, or a LOAD; the strip then shows No hero selected (PARTY-102, PARTY-072, High / Medium). Two ways keep a thing in the hand meanwhile (PARTY-103, Medium); the second, a hidden hero, was found in no play of a single game, and there a click without Shift on a hired man ends the program (PARTY-104, High / Medium). With him before the hero in the unit walk, a thing let go on his figure shows there if the place is empty, but the server leaves it with the hero and a LOAD shows it on him again (one LOAD); if the place is taken the program ends. With him after the hero, the plain digit ends it (PARTY-100, High / Medium).

RU Player +0x34 points to a separate 0x24-byte preference object: L28019 fills it with 0, sets +8, +9 = 0, +0x1f = 2, +0x20 = 0xff; byte stores L28020, L28021, L28022, L28023 and the archive follow; no return-to-town writer read (R2-ENGINE-2459, Medium / Unknown).
- Second game, one run: a hero's experience sum raised by a memory write moved his largest health and mana only at the next recompute; none was logged through a victory, the town and the next mission's entry (R2-ENGINE-7618, Medium).
- Second game: a size-1 unit's local search fills only the rows near him; on a new map the other rows hold 0, and a guard's failed way before a hit then gets the goal (255, 254) (R2-ENGINE-7631, High / Medium).
- Second game: a mission saved while a Fire Ball bursts (phase 7) can end the program at the LOAD, by a read before the object plane; one of six LOADs did (R2-ENGINE-7664, High / Medium).

In the first game the units of an order stand in the order of the client's walk: at a mission start of a party of numbers 1 to 15 never reordered by a LOAD the companion who joined last is first and the hero last (UNIT-1011). The new Group keeps that order, and a LOAD
sends the units by Group, so the walk after it can differ (UNIT-1012). A hidden unit keeps its place in the walk (UNIT-1013). See [input](input.md).

First game, a Fire Ball over a SAVE: the burnt cells are black from the first picture after the LOAD, also when the SAVE came before the ground turned black (SAV-2221, High / Medium).
No new flame starts; flames already lit go on after a LOAD only in the same run of the program (Medium). — SAV-2221, MAGIC-972

First game, seen once (EN, a mage, one Fire Arrow staff; Medium): a double click in the pack on that staff was an order to wear it, command 0x22, and aimed no spell (ITEM-572, High / Medium).

## Additional branch conditions

ROM1 order 2, normal centred arrival at the goal with mover +0x98 clear and an active group. In phases 0 through 15 the lift and stop precede idle acquisition. A centred walk to the same cell preserves +0x98. A failed search can set it before arrival. The earlier phase exception is withdrawn If the walk step is still prepared after the centre is reached at counter T, the group pass that prepares the lift comes (6 - T) mod 16 ticks later, 16 when that is 0. (AI-1092 as amended, AI-645 as amended, Medium).

Pack targeting requires both 0x01 and 0x10. A spell on a weapon alone does not arm a cast. (ITEM-570)

## ROM2 order and session transitions

- The second accepted scroll occupies the hand while the first Spell runs. SAVE keeps the second Spell in the command as a key. (R2-ENGINE-7684)
- After a refused escape the ordered caster marks the old victim before flight can override pursuit. (R2-ENGINE-7687)

## Clauses amended beside these rows

- Second game: after a refused escape by Teleport the same pass can replace the preparation; otherwise a distant victim is approached (Medium). (R2-ENGINE-6290)
- First game: after a second scroll order in the first cast's wind-up, the first release destroys the second scroll item in the hand. (SAV-2226)

## Second game: a lost player, shop, orders, routes and fallen units

- Second game: the way back from cell (255, 254) enters the map by two leftover stack bytes, not by the goal or the unit's facing (R2-ENGINE-7631, High / Medium).
- Second game: a script attack order to a group is also stored in a member the script has taken off the map, and his return leaves it (R2-ENGINE-7739, High / Medium).

## Second-game client questions: pointers, shade, shop and help (additions)

These lines are about the second game and are not evidence for this page.

- Second game: the table takes a thing anywhere unless full or its price is 0, the hero panel puts an own thing on, the keeper and buttons send it home (High). (R2-ENGINE-7714)

## Second game controls and display

- The three shop deal tables each hold five stacks. (R2-ENGINE-7714)

## Items used in the town (first game)

- First game: a carried Potion used in the town shop works at once and is deleted, also without a gain. Health and mana potions fill to the maximum. Body, Reaction, Mind and Spirit add 1 to the live stat, up to 50 plus its modifier. (TOWN-1013, High)
- First game: the gain of a stat from a Potion in the town goes into the town save and the next mission and stays. A timed effect waits in the town and starts to run in the mission with its whole time. Health and mana do not grow in the town by themselves; a recompute can raise their maxima above them. (TOWN-1014, High)
- First game: the inn, the school and the square give no way to take a carried thing in hand: no pack is shown and a worn thing cannot be lifted there. The figure panel never shows a hired man; his picture in the inn takes no click. A thing a map left in the hand goes to the own hero's pack at the first room; with a command armed it stays, and a figure there takes it. LOAD and the next mission empty the hand. (TOWN-1015, High / Medium)
- First game: a Book used in the town shop teaches its spell and is gone; a warrior or a known spell refuses it and it stays. A castable Scroll only arms a cast and stays. The next room or hero drops the cast; the pack then shows one Scroll less, the server keeps it. (SHOP-524, High / Medium)
- First game: a mouse release while the town or one of its rooms is up gives no order on the mission map. The page takes the pointer, and the map handler works only when the page word is 1. (MENU-774, High)

## On the way to a cast (first game)

A mage ordered to cast at a unit out of reach asks once in each sub-tick, in this order (AI-1910, High / Medium):

1. Own health at or below 0: he falls, the order is not looked at.
2. His group is idle, at a cell's centre: he stands, no order is looked at (AI-491). The mark is cleared only for units of a player whose word +0x28 is set (AI-ACTIVITY-324).
3. Held by Stone Curse, at a cell's centre: he stands, and goes on with the same order when it ends (AI-512, AI-513).
4. Between two cells: he finishes the step.
5. A new order: it has taken the place of the old one.
6. Facing the target and within reach: the cast begins, and the order ends with it.
7. Else he turns or steps along his route.
8. No route: he may strike an enemy within his weapon's reach; at the next group pass, every 16 sub-ticks, the cast is ordered again. There is no end to this.
9. Mana is asked on the first sub-tick of the cast. Without it nothing is spent, and the third sub-tick gives the cast up.

- The target's death or absence is not asked on the way: he casts at the body or at the last cell (AI-1910, MAGIC-949)
- A wall counts for the route only. Within reach he starts the cast without a look at it (AI-1910, Medium: some callees of the route are unread), and the release asks no sight either (MAGIC-403). What the released spell does at the wall is not covered here
- A second cast order on the way replaces spell and target at once, and the first spell costs no mana. It acts at a cell's centre after the next group pass, which comes 1 to 16 sub-ticks after the order. A step under way covers a part of that time or all of it, so he may not stand at all. A choice in the book without a click on the map changes nothing (AI-1911, High / Medium)
- A Scroll as the first spell is excepted: a second cast order can lose it or end the program (AI-1273, AI-1644, AI-1911)
- A click on a unit with a book spell orders a cast at the unit (0x1e) for Fire Arrow, Fire Sacrifice, Lightning, Prismatic Spray and Stone Curse. For Fire Ball, Wall of Fire, Freezing Cloud, Poison Cloud, Acid Stream, Light, Wall of Earth and Meteor Storm it orders a cast at the cell under the pointer (0x1f). Neither order asks the relation (AI-1915, High)
- The caster as his own target skips facing and reach for an order at a unit only. At a cell, his own too, both are asked (AI-1915, High)
- Shield and Fire Sacrifice have range 0: ordered at another unit from the book or a scroll they are not cast, and no mana goes. A weapon's spell that comes with a blow passes no gate of the spell's range (AI-1917, High)
- First game, a spell at one's own side: experience AI-1916; the Cast controls AI-1918 (High / Medium).
