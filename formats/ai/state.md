# Saved ownership and Group state

[Reference](format.md)

## Saved formation ownership

Formation LOAD copies the block into the current serialized Player's +30
allocation. Archive object index, traversal position, saved identity key,
word identifier+04 and the dword identifier+08 are separate identities.
Group+44 resolves its own saved key immediately; a key registered only later
is unavailable at that read. Later actor-owner correction does not recopy
Group+44. — SAV-PLAYERIDENT-830

Both Group movement reads use `Group+44 -> Player+30 -> byte+1f`.
The client formation command instead carries the active CPlayer's +04 word;
the simulation finds the first matching saved Player+04 and writes that
object. Trigger formation binding uses a temporary map keyed by Player+08,
then writes through the compiled record's resolved Player pointer. These
selectors can name different Players. — AI-FORMOWNER-314, AI-FORMCMD-315,
AI-FORMTRIGGER-316

Neither Group movement read (byte +1f of the record at the owner's +30) tests its
pointers: a null owner faults at address
0x30 after the members were stopped. Two Players with equal +08 leave a trigger
the last one in list order; with equal +04 the client command reaches the
first. — UNIT-499, SAV-1821, AI-FORMOWNER-314, AI-FORMCMD-315,
AI-FORMTRIGGER-316

The selected existing-player return path matches a name and sends that
Player's description before the others. The client active-pointer store is
conditional on its current Player array size being 1. On a local LOAD the
name resolves to the first saved Player record (Medium). Joins to a multiplayer
server, initial client-array state and delivery remain Unknown.
The frame's name field then takes the save's `Character`/`Name` in place of `Self` (UNIT-686).
— AI-FORMACTIVE-317, SAV-1796

The measured snapshot contains 129 paths, 76 contents and 75 complete-reader
acceptances. Its 262 Player records have traversal equal to both identifiers;
all 764 Group owner keys agree with the enclosing Player. That agreement does
not distinguish these selectors, and includes preserved generated diagnostics.
One invalid-header path is an explicit refusal. A later count over 270 contents
finds all 5448 Group owners equal to the holder and none null (High for the count,
Medium for the writers). Play puts a unit's Group into the list of the unit's owner
(Medium that no other act parts them); LOAD makes an owner null that stands later
in the file (High). — SAV-PLAYERPOP-831, SAV-2233, SAV-2234

## Saved Group continuation

Group LOAD restores the 80-byte AI block at `*(Group+3c)`, then replaces its serialized +4c
pointer with a fresh word list and restores that list. Constructor order 0/enabled1 are not a
replacement for saved AI values. The normal resume linker receives argument 0; its initial-stance
branch is skipped, but its Group+1c index insertion is not. Saved +1c remains a literal selector,
distinct from file-local object pointer keys. Dynamic first-save initialization remains Unknown.
— SAV-GRPIDENT-562, SAV-GRPAI-563

This is not whole-linker or first-tick preservation. A selected later link arm can write AI+48
through a resolved actor's Group. Group tick reads membership count before order+20 and writes
ff when empty. Arm 0 reads actor ownership, dispatches the actor, then searches the live member
list before advancing. The rate helper follows actor+70 to Group+3c and reads AI byte+44.
Transitive effects and first reached chronology remain Unknown. — SAV-GRPAI-563

One Group dispatch selects order+20 once. Arms 2/4/5 receive AI word+0a;
changing the byte in a returning callee does not restart selection. Every arm,
including an unrecognized byte, reaches a fresh current-membership withdraw
tail. The empty-group ff store is at entry only: becoming empty during an arm
does not itself rewrite the order. — SAV-GRPDISPATCH-568

Order 0's inline successor search and the helper used by order 3, ff and the
withdraw tail find the just-dispatched actor again in the current list. Missing
actor or final node ends that stage; a new successor can extend it. The tail
starts again at the current head. Actual callback mutations and deallocation
safety remain Unknown. — SAV-GRPMUTATE-569

The same iterator (`R0028`, `R0029` over `R1334`) serves the Control Spirit corpse search, which walks from
the node at list `+4` and stops at the first stage-2 actor whose Position word `+2` equals the target cell's. —
MAGIC-539

The AI-owned path is not the actor's active patrol ring. The path-copy setter
walks AI+4c head-to-tail but prepends every point into actor order+90. Source
A,B,C becomes own,C,B,A; current order+02 is C, chosen before prepending own.
This is a setter rule, not a normal-LOAD reinitialization rule.
— SAV-GRPPATROL-570

Actor-order LOAD preserves raw cursor+02 and latch+04 while replacing list
pointer+90. Patrol consumes a nonzero latch before guard, then only guard
result 0/b reaches continuation. That continuation sets the latch even before
arrival. Arrival searches for the first equal cell value, advances or wraps;
missing value reaches an unguarded null read. The cursor is not a node index.
— SAV-PATROLCURSOR-571

Group SAVE consumes its current embedded word list, AI block/list, members and
tail fields. No direct Group-dispatch instruction dereferences either Group
word-list payload; this is not a whole-call-tree absence. Group+20 semantics,
unnamed AI fields and original LOAD-to-dispatch-to-SAVE chronology remain
Unknown. — SAV-GRPSAVENEXT-572

## Group and order blocks at mission start

The order constructor zeroes 148 bytes and sets `+0x71` 1; the AI constructor
zeroes 80 bytes and sets `+0x45` 1. The type-6 spawner builds a map Group on a
group-id miss. The join walk builds a Group only when its Player has none; no Group
build for a carried member was found in the routines read, so a carried member
appears to keep its existing Group (Medium: the carry arm and ten other
callers of the Group constructor are unread). — AI-449 The unconditional map admission reading of `AI-449` is superseded by `AI-476`; constructor facts and matched-record membership stand.

The stance walk sets every map Group: Groups of the first type-5 record get
the Stand Ground setter, which stores only AI `+0x20` (3); all others get the guard setter
with argument 0, which writes `+0x20` 1, the centroid `+0x24`/`+0x28`, word
`+0x00`, `+0x2a`..`+0x2c`, `+0x2d` = `+0x38` = max(`+0x2c`, MinimalGuardRange)
and `+0x39` 0. Both setters store every member's post `ord+0x00`, `ord+0x14`
and `ord+0x08` 0. — AI-450, AI-451

A player order with a target that is gone at dispatch still leaves a new Group of order byte 0 holding
the listed members. — AI-1018 The centre of a player's formation order uses the same centroid routine
as the guard setter: the unsigned mean of fine positions, of which the order takes the high byte. — MOVE-217 The destination each formation member gets is the 8-bit sum of the command cell and its offset per axis, clamped per axis to the playable rectangle. — MOVE-216

A pickup order leaves the same new Group of order byte 0; only the dispatcher's member variable after the last id (the last id's resolution; 0 when it does not resolve) gets command state 2 (which selected hero is last: Medium, the client walk order is Unknown, `ITEM-246`). — AI-1223

In an EN run a click on a Sack with two Humans selected read opcode 22 in the static record and no pickup or insert row, not a pickup order (Medium: one run). — ITEM-342, ITEM-246

The script Guard command calls the same setter with the low byte of its node's Par1. A
nonzero argument replaces MinimalGuardRange as the floor, so that radius is
max(`+0x2c`, Par1) with no minimum of 8; the other five direct callers pass 0. The one
shipped Guard node has Par1 13 in both installs (`AI-902`).
— AI-792, AI-793, AI-902

In runs the Guard pass `R0024`, entered from the group walker (return `L20807`; the call instruction in
`R0023` was not decoded; Medium), called the engagement setter
`R0009` at `L00336` for each member with its `ord+0x20` (return `L20804`); the group walker itself was
entered from the world tick `R0076` (return `L18959`); those runs are the step-away episodes of one Guard
group in one save (Medium for scope). — AI-1240, AI-1241

The trigger binder writes AI `+0x48` = 1 for a Group it resolves directly or
through a unit; it writes no other AI field and no order field. — AI-452

In the binder's first record pass, the store goes to `+0x48` of `[[unit+0x70]+0x3c]` for the record's unit at `+0x3c`,
else for its unit at `+0x30`; then to `[[record+0x34]+0x3c]+0x48`, else `[[record+0x3c]+0x3c]+0x48`. — AI-1410

After the carried members, the join walk places the entries of key `Humans`
into the head Group and gives that Group the Stand Ground setter. — AI-453

The join walk places the hero of the joining Player through `R1145`, first at radius 0 and then at
`max(5, trunc(sqrt(N) + 4))` with `N` read as the member count of the Player's list. — PARTY-056 (High / Medium)

The first sub-tick runs no Group dispatch and no activity rebuild; the
executor stores no order byte for an idle member while Mover `+0x98` is 0.
— AI-454

## Scope

| | owner |
|---|---|
| the blow itself — timer, roll, damage, experience | [`claims/hero.md`](../../claims/hero.md), [`claims/unit.md`](../../claims/unit.md) |
| walking there, pathing, tick order | [`formats/move`](../move/format.md) |
| the block/cost planes and the cell-record hash | [`formats/terrain`](../terrain/format.md) |
| the `.alm` type-5 player record's own layout | [`formats/alm`](../alm/format.md) |
| **this file** — the decision, from "nobody told me" to "that one" | — |

## Object state

| | what |
|---|---|
| **session** | `[L00004]`, `0xc320` bytes. `+0xa50` world, `+0xa9b8` `MinimalGuardRange`, `+0xa9c4` diplomacy, `+0xba4` / `+0xbc4` the live / dead candidate lists — each an outer object whose list sub-object begins **four bytes in**, at `+0xba8` / `+0xbc8`, so their element counts are `+0xbb4` / `+0xbd4` (`list + 0xc`). The pair is **shared scratch**: per-actor acquisition rebuilds it too, so nothing in it survives another routine's call |
| **world** | `0xa4558` bytes. `+0x10000` block plane, `+0x5400c` the occupancy scratch list, `+0x540b8` the cell-record hash, `+0x82ef0` the visibility map, `+0x9451c` heights, `+0xa4554` the actor list |
| **actor** | `+0x10` position, `+0x14` `Player`, `+0x4c` flags (bit 3 = off map), `+0x5c` combat target, `+0x94`/`+0x96` health, `+0xa4` sight (`u16`, 1/256 cell; `+0xa5` is its whole-cell high byte), `+0x12c` reach, `+0x144` state bits (`0x8000` invisible), `+0x154` mover, `+0x158` order block |
| **order block** | `+0x00` guard post cell, `+0x02` current patrol waypoint, `+0x08` state, `+0x0c` target, `+0x14` stop distance, `+0x20` the group's assigned target, `+0x58`/`+0x5a` remembered attacker cell and its age, `+0x70` follow stop distance, `+0x71` see-invisible radius, `+0x90` the patrol waypoint list |
| **group** | `0x48` bytes, a `CObList` (`+0x04` head, `+0x0c` count) in `player+0x24`. `+0x1c` the authored group id, `+0x3c` the AI record, `+0x44` the owning `Player` |
| **group AI record** | `0x50` bytes. `+0x00` current guard post, `+0x20` the group order, `+0x24`/`+0x28` fine and cell centroid, `+0x2a` spread, `+0x2b` max member sight, `+0x2c` derived notice radius, `+0x2d` working radius, `+0x38` base radius, `+0x45` activity count used as a nonzero gate (constructor 1; refresh below), `+0x48` force-activity dword, `+0x4c` the patrol path |


## Spatial activity refresh

Before Group dispatch, the regular driver callsL00164 when receiver+b388 is
zero. That session constructor ends with the override zero. The complete
rebuild consumes its registered actor list twice: Player+28==0 actors mark
coverage; other actors first reset their Group AI+45 and then increment it when
covered or when the Group AI dword+48 is nonzero. Coverage is a five-by-five
area in eight-map-cell blocks, with the four corners excluded. The Group byte
counts represented active members, wraps at 256, and is rebuilt on the next
call. Groups absent from the supplied list are not reset. This is a proximity
activation mechanism distinct from target acquisition and line of sight.
— AI-ACTIVITY-324

The named bodies establish the refresh and its driver position, not every
actor-list enrollment/removal path, the first native post-LOAD event, or
acceptance of source coordinates beyond the measured safe grid.
— AI-ACTIVITY-324

The supplied list is the global on-map list. Its add and remove pairs set and clear
the actor's `+0x4c` bit 8 (`AI-LIST-003`), and the LOAD arm builds the world on it and adds every
restored actor whose bit 8 is clear; whether a LOAD first empties it before re-adding is Unknown.
Before its group gate the slot runs that rebuild and then the trigger passes; the
session Serialize does not carry `+0xb388`. The first native post-LOAD event stays
unobserved.
— AI-653, AI-654, AI-LIST-003

## Missing Player admission and evaluation

An unresolved map owner is refused before an actor or Group exists, so the
record reaches no actor, activity or Group pass (`AI-476`).

The composed temporary-caster creation/evaluation interpretation is Medium.
Local calls, explicit separate-list append and Unit vtable slot `+0x18`
binding to actor tick remain High. On the positive-HP actor path, the
executor bypass is High conditional on `actor+0x3c` still zero at its getter.
The constructor's earlier zero does not establish this later field value.
The builder helpers `R0289`, `R0462`, `R0463`, `R0915` and
`R0464` and the same-actor call `R1624` are read: they store no
Player, admission, order or Group word of the object each receives; only
`R1624` receives the actor. For the actor the evidence is `R1624`, the
builder's own body and `R0184` (`AI-842`, `AI-843`); the constructor
`R0901` and the append `R0292` are outside it, and the helpers' callees
are unread (Medium).
The same-actor call `R0184` stores `actor+0x3c` from a type-table lookup;
the zero constructor reaches it only if a string cell that is zero in the
file is nonempty at run time (`AI-844`, Medium; its tail is unread). Actor
tables `L01775`/`L01776` and the binder table `L12450` are decoded
(`AI-845`; the table entries are High, the dispatch sequences Medium);
conversion binding stays Medium because the record the kind-3 case writes is
not identified and `L00177` as the Player resolver is Medium (`AI-846`). Full scheduling, indirect registration,
null-owner spell outcomes and persistence remain Unknown (`AI-477`, `AI-478`).

## Empty Group prefix at join

The join prefix tests zero head members and Group-list count above one, calls
removal and selects the head again. The read pointer lookup, unlink, count and
head getters close the former collection edge. These local operations are High.
With no transitive list mutation, leading empty Groups are removed until a
nonempty head or one Group remains. Remaining-list progression after cleanup
callbacks stays Medium; full carry/start and exceptional effects stay Unknown.
AI-449's map-admission clause is superseded; its constructor facts stand.
— AI-449, AI-479, AI-628, AI-629

An attack order deletes at most the first zero-count Group of the Player's list,
allocates one fresh order-0 Group and moves each resolved selected actor out of
its old Group into it. A living member
leaves that Group only by a later add, join, stock rebuild, discard, conversion or
the delete of every Group, whose Group destructor deletes the members still in it.
— AI-1111

An Outpost's countdown is gated by the Group record in its owner list whose key
equals the Outpost's `+0x80`; that the Outpost's `+0x14` is the owning Player is
read for actors, not for the Outpost, and whether a LOAD restores that Group is
Unknown. AI-449's map-admission clause is superseded; this paragraph uses none of it.
In one stepper call the Outpost's slot `+0x14` runs at old phase 12 of the 16
sub-ticks, after the actors' pass and before that call's per-sub-tick pass; its
compares are 32-bit and the member count and old `+0x88` are tested signed.
The scope is the stepper `R0147`; a second routine `L19015` that calls
the same pair and loops the per-sub-tick pass is not read as to whether it runs.
The slot `+0x14` bodies of the Building and Shop classes read create no spell effect (SAV-1457), and the same phase-12 walker then announces every sack to the players not yet told of it (ANIM-436); the Outpost body reaches the instant dispatcher `R0262`, which calls temporary-caster wrappers (SAV-1388, MAGIC-235), and whether it starts a spell effect is Unknown. The Building, Outpost, Tavern and Shop vtables hold the same `+0x2c` and `+0x34` targets (MAGIC-528), and a Prismatic Spray selector word at `+0x158` lies past a Building from the allocation at `L19151` (MAGIC-529); so do the Stone Curse child's stores at `+0x144` and `+0x150` (MAGIC-530), and ids 1 and 13 reach the Building rule (MAGIC-531). The type-9 structure caster is ticked by no routine read, and the list accessor sites in `L02158..L19165` are unread (SAV-1458 (partially retracted)). The Building deletion slot starts at R1833. The Token base destructor is R1130 (UNIT-938). The queued Stone Curse child receives the Building itself on the second PointEffect branch (Medium).
— SAV-1410, AI-449, SAV-1427, SAV-1409. The cast takes no mana; whether it goes on depends on a word past the end of the Building.

In one EN run 100 gold dropped by the hero lay in his own cell, hidden behind him, and was seen at once when he walked
off (ANIM-479, Medium).

The Outpost is the only Building class whose slot `+0x38` returns 1; it has its own tick and four extra saved dwords.
— UNIT-376

An attack order on a Building by a mage whose weapon carries a Spell is not refused by the guard: reach above 1 reads matrix row 0, which has no zero, and the Building's `vt+0x20` is 0. Fire Arrow and Lightning then take max(B+r-5, 0) hit points with r drawn from 0..S; 11 of the 22 Fire Arrow cells of the Humans table with the mage bit can take 0 (the Generator table holds 4 more, 2 with minimum 0) (Medium, `MAGIC-617`). In a run of the EN original, at one Tower with one hero, a main-view click under the attack cursor built the move order `0x16` (High / Medium, `AI-1232`) and two minimap clicks built no order (Medium, `AI-1233`), so no attack order on a Building was received and the weapon Spell did not strike the Tower (Medium, `MAGIC-622`); group and script orders and other Buildings were not tried.

On LOAD the Building container is loaded before the check binder runs; a saved
Outpost record, if the stream holds one, is restored raw first; the binder
appends one new Outpost per opcode-0x10003 node and its own instructions read
no element of the container, so the two would coexist; callees of the arm are
unread. That a LOAD route also runs the session start `R0512` is not read
for routes other than the Load click. The
binder's Outpost has `+0x88` of `0x78` when the node's group has members and an
unwritten value otherwise. The container is the list the phase-12 walker
visits, up to later stores into `server+0x68` that were not excluded.
— SAV-1428, SAV-1410, SAV-1429, SAV-1430. By reading (no run; Medium), after a LOAD the restored and the new Outpost both stand (SAV-2148). A binder-built Outpost without members has no owner and faults on its first run (SAV-2148). After a LOAD the saved count goes on at the first sub-tick 12 (SAV-2148).

Eleven stores write an Outpost's `+0x80`, `+0x84`, `+0x88` and `+0x8c`: the
constructor helper, the entry setter, the countdown, the multiplayer builder and
the check binder. Four further stores in the zones belong to other routines by the nearest call
target. No path from an attack, a capture, an owner change or a script instant
to them was read; the stores outside four zones are not classified (Medium). — SAV-1431

Spell-choice and cast-entry reads: AI-922, AI-923, AI-924, AI-925, AI-926, AI-927.
A script cast actor leaves its builder with `+0x1c` = 0, stored by the base
constructor's helper, and `+0x3c` = 0, stored by the initialiser (Medium: `R0185` is not read here);
the class setup store of `+0x1c` is not on its path; `+0x1c` is High / Medium. — UNIT-236

Withdrawal and retreat reads: the cell record's write-back callee and recompute (AI-942, AI-943, AI-944); within the routines read (AI-947, AI-950, Medium) the occupy sets and the release `R0057` clears the occupant slots (AI-947, AI-949, AI-950); the retreat tail's callees load no spell id in their own bodies (AI-948, Medium); the closure below the callees and the ordinary cast pick stay as AI-816 states, and the direct callee `R0009` calls the cast table; the corpse and count bounds of the flee helper (AI-945, AI-946; whether a corpse alone occurs in play is Unknown). The standing acquisition is reached from the guard state on its post, the default arm of the per-actor state switch and, if a member exists, the group order `0xff` arm (Medium) (AI-983); the struck hook sets `ord+0x54`, `ord+0x58` and `ord+0x5a` without a compare (AI-984); its operands are `+0x10`, `+0x158`, `+0x54`, `+0x58`, `+0x5a` and `lea +0xa9bc`, and in the swept `.text` no instruction with a base register addresses `+0xbbe9..+0xbbed`; the hook's callee `R0126` was not read (AI-1264).

## Heal cast entries in the command states (first game)

The Heal cast entries reached from the command states are censused by their lookup of the spell record (AI-962); the segment `L14677` and the two Heal arms of the buff tail are listed with their reach in AI-966.

Heal decision claims for this machine: AI-962, AI-963, AI-964, AI-965, AI-966, AI-967, AI-968, AI-969; the routes they extend were first listed in AI-788. The table is on [behavior.md](behavior.md).

Manual Retreat after a LOAD: the group gate and member loop of the policy pass carry no actor test (`AI-1046`); `+0xb388` is 0 after the new-session constructor (`AI-1047`); on the counter route `R0147`, the only in-play caller found (`AI-639`), the first policy after LOAD runs at the first slot with pre-increment counter 6 modulo 16, and the thread loop `R0075` has no modulo and is not excluded (`AI-1048`, `AI-904`); the slot order stands and the `L16384` store is 0 (`AI-654`). A human's retreating Group is saved with order 0 and enable 1; for a computer Group the enable byte is recounted before use.

The group pass runs once per 16 counter values against one executor pass per actor tick (`AI-1092` as amended, Medium). In one
tick it precedes `R0193`, whose actor slots run the executor and then the cast arm; after `R0393` hands back to
`R0009` the outer selector writes kind 5 (`AI-1094`, Medium). From admission to recovery end a cast holds phase 5,
then phase 7, with completion 0, and the release ignores the application's return (`MAGIC-540`); an admission
refused for mana leaves phase 0 and retries until `ord+0x15` exceeds 2 with completion 1, which is set to 1 at the end of recovery and by the cancel routine `R1380` (`MAGIC-541`, Medium). A creature's draw during its own cast
writes only order-record fields, which the executor reads after recovery; its Spell never passes through `actor+0x44` (`AI-1093`).

A victim killed at health -10 or less keeps owner `+0x14` through the teardown, the reap and the dead list, and the
first AI call that reads its action word is an attacker's `R0008` at the next AI slot, 1 to 16 counter values
after the teardown tick, on the counter route `R0147` (Medium; the thread loop `R0075` is not excluded,
`AI-1048`, and the counter increment position is unobserved, `AI-683`); the victim itself is detached from its Group
at the reap and is not a member the routine walks. The participant drop routine `R1132` instead stores owner 0 and health -50 and no action 0x10 (`AI-1114`). A claim
release zeroes the route tail `mover+0x76`, so the member cycles until `mover+9` forces a new static search
(`AI-1112`). The heal branch of a human participant's member with no group target under orders 3 and 5 stores pending
8 with the target in `ord+0x28` and the spell in `ord+0x30` (`AI-1113`). Such a member has no group target under
order 5 only while no candidate exists or its domain row vetoes every one, and under order 3 while none lies within
its reach (`AI-1258`; Medium for the composed outcome; neither scorer loads an owner field). That heal stores
`ord+0x60` = 1, so the install keeps pending 8 and the command state;
after a refused admission the member holds progress 2, action 0xd and phase 0 until `ord+0x15` exceeds 2 with
completion `actor+0x136` set, then reinstalls (`AI-1259`; Medium). The death arm stores command state 0 and action 0 on
each tick at health 0 or below and keeps the unit in its cell record until the teardown, which stores both as 0x10
and clears the slot at health -10 or below; a body at -1 to -9 decays to -10 (`HERO-DECAY-069`), one at exactly 0
stays (`HERO-ZERO-070`); Medium for the callers of `R0865` not read (`AI-1260`, amending `AI-866`).

Both cast setters (`R0011` at a unit, `R0012` at a cell) move each member's parked Spell `actor+0x44` into `ord+0x30` and store `+0x44` = 0; in an order's cast the field is 0 from the setter on, through walk, wind-up and recovery; in play only a refused book order at a cell leaves it set, for the next cast order alone to read, and that order has already put its units into a new Group of order 0 (SAV-1545 as amended, High / Medium). A creature's cast and an automatic cast neither fill nor clear it (AI-1093 as amended). The kind-9 install copies `ord+0x3c`/`ord+0x3d` into `actor+0x60`/`+0x61`, which phase 0 passes to the admission (SAV-1546). The group pass reads `ord+0x10` at member states 8 and 0x11 and stands the member down when that actor's action word is 0x10 (AI-1146). The attack arm stores a member that the scorer `R0225` passes as state 3, or 0xc for the target or a zero matrix byte (AI-1161; Medium that no operand depends on the book). The nine callees that AI-862 lists as unread take no spell cell (AI-1162, Medium). The kept list of `R0393`, when empty, falls to the id-28 lookup (MAGIC-568). `mover+0x6c` has five stores of 1 and no reader found (Medium) (MOVE-250).

A Control Spirit raise from a corpse whose health maximum is 0 or 1 leaves the Ghost at health 0, with no test in the instructions read up to the jump to `L05879` (the arm's tail is unread, Medium; MAGIC-570). A weapon-borne area release is centred on a copy of the victim's Position record and faces from the caster's cell toward it; the wrapper's point bytes 0 and 0 reach only a null victim (MAGIC-571).

In one EN run four book Fire Ball casts by click reached `R0003` with a null target and the clicked cell; the area record was that cell with fine 128, and the stored facing matched the sector rule (`MAGIC-723`, High / Medium). A click on an ogre, a creature of size 2, also gave a cast on its anchor cell (seen once, MAGIC-245). A weapon-borne release was not observed. For a two-cell creature the record is in MAGIC-449.

The structure walker's call `R1337` stores `obj+4` and no `obj+8` in its own instructions; the callee `L18981` forwards to the tail append `L18982` (ALM-345, SAV-1409).

## Occupy, claim and sack notes (first game)

A size-2 unit's placement tests its whole footprint in two planes and is refused only by a taken cell-record slot, which leaves the cells before the taken one filled (`MISSION-109`, `TERRAIN-315`, `SAV-CELLFAIL-583`, Medium for the composed case).

A Sack is registered on its cell by a pointer at cell-record payload `+0x10`, not through the unit slots (`ITEM-295`, High / Medium). No read route moves a refused Sack to another cell, and LOAD restores a Sack's cell slot from the saved key with no Dynamic bit 0 test (`SAV-1663`; Medium for no relocation and for LOAD).

The claim of the next cell is written in the first call that meets it, before the heading comparison (`MISSION-110`, High / Medium).

## Load, list order and launcher facts

The session override at `+0xb388` is zeroed with no jump between its zeroing and the store in the window `L19919..L19920`; the entry of `R0124` is unread. The two LOAD windows `L19925..L19926` and `L19927..L19928` contain no call of `R0033` or `R0826`; the callees of those windows are unread (`AI-1176`, Medium). The retreat filter walks the member list of the decider's Group as placed by `R0152` (`AI-1177`, Medium). Group members join the tail of their Group list through the calls of `R0152`; a new Group is added to its Player's group list at eleven sites through a node add that matches the tail add (shape match, `AI-1178`, Medium). The launcher of the server thread has no call, branch, immediate or `.rdata` dword reference; 854 register calls and 4 register jumps are unresolved (`AI-1179`, Medium).

A second scroll read while the hero walks to a first scroll's target meets the pre-arm helper outside the guarded state; its compare reads the active Spell `+0x64` with no null test, so with `+0x64` 0 the read is at address 8, with a book Spell of another id the first scroll is lost and the pending Spell replaced, and with the same id that Spell is deleted and the first scroll returned (AI-1273, High as code; Medium in sequence).
With three scrolls, a second read during the first cast's wind-up and a third before the second install give two casts and no mana; a third read after that install and before its admission gives three casts and mana paid once, at the third admission, for a caster for whom the mage predicate holds (`L01998..L14736`) (AI-1274, High / Medium). The return after a matching book cast also deletes the Spell object of the book.

## Mage slot draw and a computer group's return (first game)

The engage selector's slot draw and the Mind-gated pick `R0393` are reached, over rel32 and dword references, only from the AI pass, so they run only on AI-pass ticks (`AI-1267`, High / Medium). A computer actor with the mage bit, reach below 2 and filled slots draws its slots at each selector call of an AI pass (no known build makes such an actor); under group order 0 the draw stops at the pass that reads the victim dead, under group orders 1, 2, 3 and 5 it can continue at a corpse, and a miss runs `R0393` (`AI-1268`, Medium). The writers found are the class setup at construction, a LOAD and three block re-creations (the carry importer, the join walk and the repair replace the order block with a zeroed one); when the re-creations run, and on which actors, is not read here (`MAGIC-633`, High / Medium; it amends `AI-341`, partially retracted for two accesses of another structure).

When `[L00285]+0x0c` is nonzero (the map sets it: type-0 dword `+0x70` above 1), map load gives every nonempty group of a Player whose `+0x28` is nonzero (read as computer control, Medium) an Outpost at the truncated mean member cell, with one entry per member and a countdown of 120 (`MISSION-112`, High / Medium). A felled body is torn down `dyingTime` sub-ticks after death once its health is at or below -10, and then decays through stages 2..5 at one point per two full ticks (`UNIT-214`, High / Medium). When the last member of the group is torn down, the Outpost rebuilds every entry as a new actor at the 121st phase-12 step, seated by a random-then-raster search around its cell; a member whose search fails stays away until the next build (`MISSION-113`, High / Medium). The gate word comes from the map: 0 for every campaign map, 1 for a map made for more than one player.

Of the three dword stores of 2 at `[reg+8]` outside the order code, one is an AreaEffect field (Distribution 5) and two write records of `L21227` and of the third argument of `R0535` (callers unread); no read routine stores pending order 2 for a Prismatic Spray, whose caster holds its own Group or, built by `R0914`, none (AI-1277, High / Medium).

With a Building victim the swing start runs as for a unit: an invisible attacker's id-15 counter is set to 1 at `L14864` when the Building has an owner, and left when its owner word is 0 (AI-1278, Medium).

At a cast release the stored target `actor+0x5c` is passed as is; the prelude of the apply tests the target only against null (MAGIC-644; arms of ids 20, 6, 11 read it further, MAGIC-482); what a deleted target does is Unknown.

Of the shipped weapon spells, Fire Arrow, Lightning and Stone Curse read the target's virtual predicates `vt+0x2c` and `vt+0x34`, its owner and, for Stone Curse, the word `+0xca` at application, and, in the bodies read, no distance or sight; Prismatic Spray's selector ranks by distance and gates by visibility; the transport flight of Fire Arrow and Lightning is unread (MAGIC-645, Medium).

The view's armed mode `view+0x99c` is cleared by a click's tail after every cursor arm, including the move arm
reached when the hover replaced the cast cursor; a click with an empty selection keeps it (AI-1286).

The group candidate list `+0xba8` is appended in world actor list order, each actor tested at its own cell in the
members' sight map; in the body of `R0110` no ring of cells is walked (Medium) (AI-1287).

The join walk `R0065`, read whole, stores nothing at Player `+0x5e..+0x61` in its own body, so the join keeps the recorded drop word; its own calls of the range wrapper are the random `.alm` entry and the two coordinates of the drop block; the placements it calls draw further (SESSION-126, SESS-091; High / Medium).
The drop word of a joiner stays 0; he starts on a random entry of the drop list, and every shipped map has one entry. (SESSION-126)

No read routine rewrites the attackers of a removed or deleted victim (their state, pending order, `ord+0x0c` or `actor+0x5c`); in three code zones no operand of displacement `0x4c` tests the victim's off-map bit 8 and rows 5, 6 and 8 read none, so the next executor pass acts on the raw pointer; seven register loads of that byte in the zones are not followed, and whether a paid scroll is returned is Unknown (AI-1291, Medium). Of the 19 operands of displacement `0xb94`, the four that read the veto matrix lie in the two group scorers; displacements `0xb95..0xba3` and 14 operands outside the AI module were not searched or read. The guard post and cover scans list a domain-3 actor only from cell slot `+4`, and the cover scan has its own `vt+0x20` = 3 rule; the standing scan adds 1 to the distance of a `vt+0x20` = 3 candidate in its first list; the reacquisition and the strike read no domain in their own bodies, so that a melee unit strikes a flier on them is an inference with their callees unread (AI-1292, Medium). The routines holding `L16823` and `L02055`, `R2211` (a copy of arm 3) and `L21342` (a score table fill), are named by no rel32 site, dword or immediate in the image and call no order-3 setter; a computed address is not excluded, so their reachability is Medium (AI-1290; AI-910, AI-1258). A manual cast leaves command state 0xc and pending 0 at its install pass and `ord+0x0c` keeps a held victim until a state-0xc pass; whether that pass runs inside the wind-up is Unknown (AI-1293, Medium). The near search aimed at a zeroed `mover+0x76` searches toward cell 0, 0 and, with no label within 7 rings of it, stores `mover+0x98` = 1 when `actor+0x184` is 0 and no `mover+0x90` (MOVE-292, High / Medium; AI-1112). Under the tail's tests (domain above 0, area id not 0xc or 0x13, nonzero `area+0x3c`, both owners nonzero) a Darkness tail reaching a unit of the caster's owner stores `+0x40`, `+0x48` and the hook fields; the flip writes nothing for a player loaded from the map and is Medium for a joined player; the group gets no hostile candidate; the per-tick cadence is Unknown (MAGIC-653, Medium).

## Group-pass, heal-key, Ghost and cast-approach findings

- Orders 1 and 2 store no command state for a human participant's member without a group target; order 4 stores state 0xc and zeroes `mover+0x7c` only on its arrival or latch pass; in `L06931..L18337` `mover+0x7c` changes only there (Medium for callees outside the arms) (`AI-1294`).
- Group LOAD (`L08194`) appends members after restoring the Group's AI block, so a Group saved at order 4 receives members at order 4 (High). Of the other 14 rel32 sites, `L10367`, `L16260` and `R0432`'s caller were read; the join walk `L10369` and the spawner's keyed Group add to an existing Group whose order was not read (Medium that no other site adds to a Group at order 4). The add writes `actor+0x70` alone (`AI-1295`).
- A refused kind-8 approach stores `ord+8` = 0 and reacquires with `actor+0x50` unchanged; the state arm re-stores kind 8 at the next AI-slot pass (`AI-1296`, Medium).
- Attack and cast paths keep the victim as an object pointer, not an id; no read body re-resolves or clears it, and the id-release routine is unread (`MAGIC-657`, Medium).
- A player's book cast zeroes `mover+0x7c` and stores none of the four words the first approach pass writes (`MAGIC-658`, Medium).
- A Teleport scroll used in melee stops the strike action at the use and leaves phase 7 after relocation (`MAGIC-659`, Medium).
- Ctrl+U sets the autoheal floor `Player+0x58` to 100, 50 or 0, with no direct call to the heal routines in the key handler or the record's arm; the heal comes from the group-pass heal arm, which at 100 does not heal while mana is at most its maximum; the escort heal `R0305` is not covered (`MENU-221`, Medium).
- In `R0037`, health 0 takes the wind-down arm: action and state 0; with `+0x13c` = 0 it sets stage 1 and a count, and at the count's end a movement byte above 1 sets health -1000 and, at -10 or below, action 0x10; no executor call lies on that path. Whether a raised Ghost starts with `+0x13c` = 0 and on which tick the routine first runs are unread (`UNIT-224`, Medium). For a Ghost born at health 0 the arm lasts 13 ticks and ends at stage 5.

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
MAGIC-736 adds the nearest-cell form). The precision matters only at 24 bits, and then by one cell in rare cases (MISSION-107). (MOVE-230)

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

The driver calls the dispatcher directly per Group at sub-tick 6 of 16, Players head to tail and Groups head to tail; `+0xb388`
of the session or the Group AI byte `+0x45` lets a Group through. — SESS-199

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

## First-game cross-references (magic set 3)

Trace output: the turn and script trace flags are read in the world tick and the script machine, and three readers format a line while the fourth passes a buffer built before its window, all sent through `R0443` (AI-1322, High / Medium; the `0x91` record and the reader census are Medium: AI-378, SAV-791). Placed heroes: no rel32 serializer call lies in the map loader and type-6 spawner zone (51 sites; calls through a register or a vtable slot and other senders of the equipment message are outside the census), so that a placed hero's first equipment message comes from another caller is Medium and its order against his first attack is Unknown (HERO-271; MAGIC-426 counts 27 of the 51 sites as -1 or a register mask against 43 here, left Unknown). The cast cue waits the AttackDelay of the drawn class record (MAGIC-693). Scroll use: a scroll taken from the pack whose first effect is null or not kind 0x29 ends the order at an exit that only restores the frame and calls nothing; that the unit is not put back is Medium (ITEM-329, High for the exit; ITEM-259). — AI-1322, HERO-271, ITEM-329, MAGIC-693, ITEM-259

Trace console: the Alt+I reply prints last and average times and the active and scripted actor counts of the AI driver; Safe
mode and these sums end with the AI session at a mission end, while the trace flags stay with the server. — SESS-235, SESS-236

Cross-machine note: on the scheduler-tick path a Fire Sacrifice area object is first driven in the step after its applying step (MAGIC-702); a client caster casting with no target keeps its prior facing in the code read (UNIT-245, Medium); the book-array allocator `R0842` has no direct or dword reference (HERO-274, High / Medium). — MAGIC-702, UNIT-245, HERO-274

Cross-machine note: of the 8 Spellbook constructor sites, 3 allocate only when `+0x140` is 0, 3 allocate on another test (the dword `R0476` returns for slot `0x30`, a positive word `+0x9c`, a nonzero archive byte) and 2 on none (HERO-277, High / Medium; `L21950` is `AI-843`'s, not re-read here). — HERO-277

Cross-machine note: the kind-9 step cell of a slot-drawn Acid Stream or Teleport is two 8-bit adds to the caster cell, so cell 0 with step −1 gives 255; no compare sits between the adds and the order's store, and an Acid Stream whose step cell lies outside 8..size−9 applies no cell (MAGIC-714, High / Medium). — MAGIC-714

In one EN run the client caster kept `+0x6c` and `+0x85` from the 0x86 message to the end of action 8 in 2 Fire Ball and 6 Heal casts and for 204 logged frames of Lightning (probe limit reached); a turn before the message in one Fire Ball cast changed both (`UNIT-251`, High / Medium, amending `UNIT-245`).

In one EN chase run the pursuit pass `R0043` hit with return address `L13304` after a `R0042` hit, and `L00282` hit on 7 sub-ticks 16 apart, after the pursuit hits on the 5 that had them (`AI-1340`, Medium).

In EN runs of the original: a corpse's stored stage, health and run id came back at LOAD and its decay resumed from them (one health per fourth full tick to -10, one per second from -11); a pack drag made a Sack with a new container at index 10000; the index 0 at a death came from the loaded save, a unit of the map has 10000 (ITEM-387); a pickup order word was 0 or 1 by pack scroll; reloaded AreaEffects ticked with a null caster (Medium: one run each). — SAV-1695, HERO-283, HERO-DECAY-069, ITEM-341 (amended), MAGIC-730. The spell pays nothing after LOAD; the kill award follows the credit saved in the victim (MAGIC-1099).

The dead-list word `[[L00285]+0x14]+0xc` that Control Spirit and the phase-12 pass `R0860` both test for zero before walking has one writer found in four zones, `L22079` in the game data load `R0119`, which stores the list built by `R0120` or 0 on the arm that skips the constructor (condition unread); that the stored-to object is the session object's `+0x14` target is not read; whether the word is 0 while a mission runs is Unknown (`UNIT-260`, Medium; it amends `MAGIC-539` and `MAGIC-657`).

When a Building's computed damage reaches its HP, `R0653` releases the entries of the world list `+0x10` whose Position word `+2` matches (`R1146`) before it returns, and the strike `R0563` then stores only HP minus damage at `+0x42` before its conditional notify; no other field store is in either body (`UNIT-258`, High / Medium; the release loop of `SAV-1458` (partially retracted) is read whole there).

Per published reads, one stepper call during a pursuit runs the AI pass at counter 6 mod 16 and the phase-12 pair at 12, then `R0193` every call, whose actor slot runs the executor, then `R0042`, `R0043`; the thread loop `R0075` is not excluded (`AI-1351`, Medium, composed from `AI-1094` and `AI-350`).

First-game simulation results that reach this machine: the passes of one pursuit sub-tick (`AI-1351`, Medium); a Building whose damage reaches its HP is not freed in the two bodies read and changes only `+0x42` in the strike body (`UNIT-258`, High / Medium); no play-time Building construction route was found in the sites censused (`UNIT-259`, Medium / Unknown); the dead-list container word has one writer found (`UNIT-260`, Medium); a placed unit with its own start cell is placed at radius 0 (`MISSION-115`, Medium); for Human units built from a Humans row, protection keys 20..25 add with a floor at 0 after each add in order weapon, shield, armor 2..9 (`ITEM-349`, Medium).

A map's building caster is made only for an entry whose cell is not 0,0. It takes its position from the Building, and the release at HP 0 (`UNIT-258`) removes it from the list. The AI pass searches and casts from the entry's cell, not from the Building (`ALM-362`, `SAV-1860`).

In one EN run the server sends came before the dequeues in 1 525 of 1 543 sub-ticks, and in 184 of 185 with the driver
logged the unit drivers came last; a new action's first driver phase was 0 in 40 of 40 changes (ANIM-323).
The client gate `R0240` (one route) lets a unit read a spell book only when it is a unit of the local player whose client flag word has the mage bit `0x2` and whose
received known-spell mask `+0x1c` lacks the book's spell; the read is command `0x22`, the server's item use deletes the
book, and a spell already known is not taught again (`ITEM-353`, repeated-read outcome Medium).
Of two copies of a new book one remains, one second apart or in quick succession; only two releases inside one pacer step use up both. (ITEM-353)

Picker B's north/south arm divides dx by dy with no zero test, so coincident centres divide 0 by 0; only the east/west arm replaces a zero divisor (AI-1357).

First-game server-thread launcher: `R0456` has no rel8 entry and no fall-through, so with the whole-file scans no encoded reference reaches it; the group pass runs once per 16 counter values on `R0147` unless a computed address starts the thread (`AI-1380`, High / Medium).

First-game Humanoid order bytes at mission start: `+0x40` 0, `+0x44` 0 and `+0x71` 1, from the order constructor, unless a start script issues Wimpy; the Humans streamer writes none of the three, and a save census of 131 Humans agrees (`AI-1381`, High / Medium).

In EN runs all Humans of missions 10, 60 and 151 had the order bytes `+0x40`, `+0x44` and `+0x71` at 0, 0 and 1 at
sub-ticks 5 to 7 (AI-1534).

A party hero's order record at a mission start holds its own cell as the post, `+0x08` and `+0x09` 0, its reach in `+0x14`, `+0x71` 1 and no
other nonzero byte; its Group has order 3. Six labelled original start saves agree. — SAV-1761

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
  One EN run read `+0x44` = 0 on the approach (AI-1360).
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

- A command drained in a sub-tick reaches the actor walk of the same sub-tick; the group pass sees it 1 to 16 sub-ticks
  later (SESS-283).
- At each cell centre the step empties the dynamic route. In the bodies read only a cell record of type 0x1a ends the walk
  (calls below them: Medium) (UNIT-557).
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

## Campaign set rom1-campaign-1 findings (first game)

- The turn and script trace dwords of the server block `+0x118` start at 0. The debug console flips them, and a LOAD
  copies all 400 saved bytes over them, so a save can carry tracing on. No read of dwords 2 to 99 was found (Medium)
  (TRIG-216).
- A seating candidate is clamped as an unsigned byte per axis: below 8 it becomes 8, and a value below 0 wraps and becomes
  the far edge, size - 9. The footprint must then be clear in two bit planes (MISSION-172).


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
- A loaded patrol cursor in no ring cell gives a move order to its cell; on arrival the ring search reads address 0 (SAV-1858).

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
- The unit builder adds rows in list order and skips a null row, an unknown owner, a computer owner while session `+0x11c` is set, a built word `+0xe` of 0 and a refused placement (AI-1542, High / Medium).
- An invisible attacker's swing ends its invisibility at the next effect tick for a Building with an owner and leaves it for one without; the building strike has no effect walk, and that the blow changes nothing is Medium (MAGIC-842, High / Medium).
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

- A computer mage's support routine has no Shield arm. In it Shield comes only from the draw at full mana, one draw per idle member and full tick from the Group walk (Medium), and reaches the mage only when it is itself the drawn unit. A class spell slot can also aim Shield at the caster (AI-1558, High / Medium).
- A scroll leaves the pack at use and is destroyed at the wind-up's end. Death during the wind-up clears the action before the return helper runs, so the scroll goes back into the dead caster's pack, also after the rays of Prismatic Spray were applied (outcome in play Medium) (MAGIC-853, High / Medium).
- The book getter tests no receiver, so a null book reads address 0xC and faults (Medium for the unmapped page). Every live writer of the mage bit read also stores a book; only a failed allocation or a changed save separates them (MAGIC-854, High / Medium).
- The Heal list never holds a Dragon (movement type 3), so of a wounded allied Dragon and a wounded allied ground unit in range the ground unit is healed. The list's filter keeps units of every Player that is not hostile, but drops an invisible one that no unit of the mage's group has within its detection byte (AI-1561, High / Medium).

## Saved timer, player key and victims (first game)

- The session's 48 bytes at `+0x08` are the performance timer of the step, and `+0xa4c` counts timing passes. No unit, order or
  group field read here takes them. LOAD restores them; a saved divisor of 0 (session `+0x28`) would fault the order routine (SAV-1078). The head word after the player list is the
  highest Player key plus 1, the key given to a player registered when 1..31 are taken (SAV-1868, High / Medium).
- The queued victim (order `+0x0c`) and the active victim (`+0x5c`) are separate saved words; they differ in 80 of 1,274 actor records of 31
  original files. LOAD clears an active word that names no record, and a dead body keeps its saved queued word (SAV-1867, partially retracted;
  SAV-1837).
  In these files every active word names a record; 41 queued words of dead actors and 1 of a living one name none (SAV-1903).
- In 31 original-authored files 6 living actors are inside a strike (action 3, progress 1, phase 0, 5 or 7) and none is inside a cast. LOAD
  keeps these scalars as stored; that the strike goes on where it stood is Medium (SAV-1869).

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

- Scroll orders 0x25 and 0x26. The arm tests that the item exists, that it has a first effect and that the effect's kind equals 0x29. It tests no
  kind of the item itself (ITEM-365, High).
- A group scroll cast sends one record subject to the unit limit. The server takes the scroll from the last unit listed
  (MAGIC-886, High / Medium). Completing a mouse selection first disarms a previously chosen scroll.
- Heal scans. Both scans gather units by covered cell in the square of the spell's Max Range around the caster's own cell, then drop hostile and unseen
  invisible ones. The edge gap of two footprints is not read. Fliers are not in the list (AI-1610, AI-1561, High / Medium).
- The starting hero is torn down by the same rule: 8 sub-ticks after the death sub-tick for a fighter, 12 for a mage, at health -10 or less. The full
  tick's reporter can set his health to -50 and send the loss message before that (UNIT-674, UNIT-214, High / Medium).

## Commands and defence around a SAVE and a mission entry (first game)

- A SAVE writes no waiting command. The option values stand in the file at once, the actors' orders only after the next sub-tick. After a LOAD the three party commands come from the values the process already holds, not from the file: formation and retreat from the view, autohealing from the global `[L06258]` (SAV-1951, MENU-484, High / Medium, amended: MENU-693).
  After LOAD the units use the retreat level of before the LOAD, while Game Options shows the file's, until OK is pressed. (MENU-484)
- A town file holds the last mission's view options (SAV-1952, SAV-1470, High / Medium).
- First game: a town LOAD opens no map file for the stored map name and puts the saved view back untested. In town only the closing of an open spell book bounds the line, by the last loaded map; with none loaded it goes negative (SAV-2203, High / Medium).
- First game: after the script is bound only outposts can join the list of structures, and nothing read gives them a map number. No installed map adds one in a solo game, so a script finds the same structure before and after LOAD (TRIG-462, High / Medium).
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
- Binder and activity mark. A name that resolves to nothing does not stop the record's loop. The Groups named with it still get the mark `+0x48`
  (TRIG-277, High / Medium).
- Trace lines. The D flag prints the turn time and unknown instants, the T flag each fired trigger and instant. They go to the players as message 0x91
  (TRIG-275, High / Medium).

In EN runs of the original:

- After one cast at a cell (also his own) a mage with an attack order attacks his first victim again with no new order; by reading, only if that is the nearest visible enemy in reach (AI-1670). Without an attack order he stands until an enemy comes near; a cast at a unit was not made (AI-1638, Medium). After a cast at another unit the same holds: he does not pursue a first victim who is out of reach (AI-1670).
- One hero mage with his staff taken off took an attack order and stood; the attack began when the staff was put back on (AI-1639, Medium). State 3 passed scoring. Only the mage bit admits the later short-reach diversion (Medium for the run).
- A unit with a book and no Heal that defends a hurt unit ends the program at `L18495` (AI-1640, High / Medium). The state 8 setter itself does not require Heal. An ordinary source of the missing slot remains Unknown.
- A summoned bat over its ground target did not move: it turned to heading 0xE0 and struck from its place (AI-1641, Medium).
- One book order of an attack spell is one cast (a Heal order gave three casts); a target written dead on the walk gets one cast at its body (AI-1642, Medium). A target that is gone still takes one cast at its last cell (MAGIC-949).
- A Move whose member cell was written to 0 during the walk goes on past the ordered cell; the read aim is cell 0,0, not reached in the run (AI-1643, Medium).
- A Stand Ground on the way to the target of a scroll ended the program at `L21185`: the return of the scroll reads through `+0x64`, which was 0 (AI-1644,
  AI-1360 as amended, High / Medium). During the approach +0x64 is 0 or the Spell of the last book cast, and the parked Spell stands in the order. A scroll from a shop or a sack behaves the same; it comes back only after a book cast of the same spell.
- With a mage that can heal near, a Ghost of maximum 0 ends the program: the heal search divides by the maximum at `L00068` (MAGIC-916, MAGIC-570, High /
  Medium). A Ghost of health 0 is at stage 1 at once and at stage 5 when its wind-down count ends. With no healer near it enters stage 1, then 5; a blow can reach it, and an enemy chooses it only when he has no other victim in reach.
- A book Heal at a unit at -12 reached the apply and the training call and healed nothing; mana was seen to leave only at a cast whose apply was not reached
  (MAGIC-682, High / Medium).
- A warrior's double click on a scroll with no effect used it up by the wear command 0x22 and cast nothing (MAGIC-917, ITEM-259, Medium).
- A click on a hired man with a thing in the hand drops the thing and selects nobody; his figure and card then show because he is under the pointer. The next click, also the second of a double click, selects him (MENU-772, High / Medium).
  The thing falls on the cell of a unit under the pointer only if that unit has bit 0 of `+0x18c`, which a hired man has not, and is within 2 cells of the primary; else on the primary's cell. (MENU-524)
- The lift of a worn item needs a move point on the picture of the item (TOWN-774, Medium for the run). A worn item released there stays worn on the server; the next change of worn items shows it again.

## Unit after a hand cast and a refused wide placement (first game)

- After a cast ordered by hand the unit is in state 0xc; its next target is the pick of the acquisition `R0022`, and the old ordered victim returns only as that pick. (AI-1636, High / Medium)
- A wide unit placed on a taken cell stands only in the slots of the cells before it in row order, until its next crossing or its removal. (UNIT-740, High / Medium). None of the six direct call sites rolls back the occupied prefix.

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

## Cast distance, bodies, placed Humans and a leaving player (first game)

- An automatic cast ordered at a unit (every pick of a computer's mage, and a creature's drawn spell of ids 1, 11, 13, 14, 20, 27, 28) needs the gap between both footprint edges, in whole cells plus 1, within the spell's own range `Spell+9`, and the
  exact facing. The choice compares no distance. A creature's drawn point spell measures the larger of |dx| and |dy| from the Position cell to the target's;
  ids 9 and 26 aim at the cell next to the caster (AI-1646).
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
- First game: on the way to a cast at a unit the caster asks in this order: own health, an idle group, a hold, the end of his step, a new order, facing and reach, the route; mana only when the cast begins. The order and the start of the cast ask neither the target's death or absence nor a wall in the line of sight; with no route the next group pass orders the cast again (AI-1910, High / Medium).
- First game: a second cast order on the way replaces spell and target at once, and the first spell costs no mana. It acts at the centre of a cell after the next group pass, 1 to 16 sub-ticks from the order; a step under way covers a part of that time or all of it (AI-1911, High / Medium). A Scroll as the first spell is excepted: it can be lost, or the program ends (AI-1273, AI-1644).
- First game, a spell at one's own side: cast, harm and war AI-1915; experience AI-1916; helping spells AI-1917; the Cast controls AI-1918 (High / Medium).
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
- First game: a burst (picture 13) is drawn with no test of sight or fog, on nobody's behalf. Message 0x86 goes to every connected player, and each client keeps it as a record of its own local player (other senders and other makers of such a record were not searched: Medium) (ANIM-631, High / Medium).
- First game: Drain Life works in the same call as its release, and in the same slot the caster's health was above 0. He can be at stage 1 then if something raised his dying body without the revive; one such way was found, an item or effect adding health (Medium). The stage stays 1 and the client calls sound event 2 (MAGIC-968, High / Medium, amending ANIM-130). Body armour above slot 1 bypasses the pack action checks. Continued selection at stage 1 is unverified.
- First game: the mission pack strip has (screen width - 160)/80 - 1 cells, a whole-number division, in one row: 5, 7 or 9 at 640, 800 or 1024. The Shop has 5 pack cells, 5 table cells and a shelf of 2 by 3 at every size. A unit's pack keeps its scroll place on the unit, not in the grid (INV-026, High / Medium).
- First game: the server answers a join only on a line with a login mark. Own TCP/IP lines get it from an accepted login, all others when they open. A join whose "CD" word is above 0 and differs from the server's is refused; so is one with a taken name and other numbers, unless server `+0xc` is 0. The shop commands 0x32 to 0x36 carry one word, the unit; it must be the sender's own and stand at a Shop (SESSION-407, High / Medium, amending SESSION-379).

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
- First game: a computer group is awake when one of its units stands in a block marked around a human's unit: blocks of 8 by 8 cells, up to 2 away in each direction without the four corners (AI-ACTIVITY-324, High / Unknown, amended by AI-1743).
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

ROM1: whether a line needs a login is a mark set when the line is opened: 0 on connection kind 4 (`-internetserver`), -1 on every other kind. Only 0 blocks an entry, so on other servers a client enters without a login (SESSION-432, High).

## Readings of routines without a claim (first game)

- First game, own TCP/IP: a program that connects and stays silent holds one of the places as long as its line stands; no timer was found. It gets no message meant for all players (Medium). A player who stops reading may hold the host (Medium: no run; the send runs on the thread of his window) (SESSION-448, High / Medium, amended by SESSION-466).

## Readings of routines without a claim (first game)

- First game: the shelf frees its pieces with itself; the trade table frees its list but not the pieces in it; the strip of the pack has no list of its own. The Shop's Exit button and Esc give the table's entries back before the leave (Medium); other ways out were not followed (SHOP-423, High / Medium).
- First game: each cell of a grid for things holds one picture and a mark that it is right. A paint makes the picture when the mark is clear; the routes read clear it on a change of the list, the unit, the size or the place; no old picture was found (Medium) (SHOP-442, High / Medium).
- First game Shop: the trade table takes five different things, with any count of each. A sixth is refused before it is put down; a double click leaves it in the hand (Medium for the release after it) (SHOP-443, High / Medium).

- First game: a group that a script turns into an outpost's stock is counted by class and by the low byte of the row: Units first, then Humans, by sixteens of the row number. Rows 256 apart would count as one kind (Medium that such rows are met) (MISSION-321, High / Medium).
- First game LOAD: every number of an armour or a shield comes from the save but two: the row address is made again from the row number, and the byte `+0x4c`, a map shop's count of customers, starts at 0 (SAV-2088, High).
- First game, own TCP/IP: the host sends on the thread of his window over a socket that waits. A client whose machine stops taking data should stop the host's game and the packets of all others (Medium: no run); the program has no packet queue and no send time limit (SESSION-466, High / Medium).
- First game: a return to the main menu deletes the server object with its lists, script, map and spells; the next game makes them anew. The emptied holder of the world lists and the `Data.bin` tables stay (SESSION-467, High / Medium).
- First game: script numbers of units, groups, players and structures are whole 32-bit numbers; 0, negative and large ones are ordinary, and two different ones never fall together. A unit numbered 10001 or more cannot be named by a script (TRIG-383, High).
- First game: units, humans, buildings, items and spells keep the address of their row. A table changes its length only while the tables are read, before any world exists (Medium: direct calls) (DAT-121, High / Medium).

- First game: no list or table of a running script goes into a save: the script's archive routine moves fixed fields, and no call of the containers' writers was found (Medium). They are built again from the map, and a running script does not change them (Medium). One keyed table class of the script is never made (TRIG-388, High / Medium, amending SAV-2006).
- First game: a freed place of a list goes to the head of the free chain, and the list's memory is given back when its last place is freed. This holds for 14 lists of one shape and for the keyed table that was read (MOVE-561, High, amending MOVE-522).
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
- First game: the class slots for a turn, a step and a kill are empty in the four item classes, so no piece changes through them. The walks that call them go over units, buildings, temporary casters and effects (ITEM-508, High; no other call: Medium).
- First game: the town and training pages free their pictures and sounds when closed and again at their end. Closing the training page frees the school view's too, closing the Shop the merchant view's (MENU-695, High).
- First game: "Rating" in the unused statistics file is the hero's field for what a kill of a creature is worth. For a person it is 1% of his skill experience when he was made or last used an item, so "Best Rating" would have rows (MISSION-351, High / Medium, amended by HERO-453).

## Readings of routines without a claim, part s (first game)

- First game, map shop: without an open visit Buy and Sell do nothing and Undo logs a line. Leave on a network map seats the unit again though it never left, so that it stands in the list of units twice (Medium in play). A visit belongs to the Player, not to the unit (SHOP-462, High / Medium).
- First game, DirectPlay host: a packet whose sender has left the table of lines is dropped with a warning. So a late packet of a gone player does not reach the one who took the place (Medium: it needs that DirectPlay gives no old number again). A program with one line does not look at the sender (SESSION-481, High / Medium).
- First game, map shop: a good that another customer bought out stays as an empty cell without picture, number, price or hover text, and nothing can be taken from it (SHOP-463, High).
- First game, key `Humans` of a mission's `.ini` file: no limit of rows. People are seated in file order after the party; one without a free cell is deleted without a message (MISSION-336, High; made again at a new seating of the party: Medium).
- First game: the number in command 100 is the server's count of sub-ticks. The client keeps it as its clock and takes the time of day from it (SESSION-480, High). It answers what SESSION-386 left open.
- First game: a player who enters a running game is told of units, bodies below stage 5, structures with durability, sacks, lasting spells on units and spells lying on cells; not of shots in flight (SESSION-482, High; shots: Medium).

ROM1: LOAD (units, persons, buildings, spells, armour, shields, weapons), a spell by number and the effect kinds use a `Data.bin` row number without a test against the count (effect in play: Medium). A name search and a new building test (DAT-136, High / Medium).

## Readings of routines without a claim, part t (first game)

- First game, network: a line's packets, the free packets, the new and closed lines and the table of connections each have a lock; all other lists are used by the main thread only. A line cannot be closed twice by two threads. A modem close or a failed thread start can stand still (SESSION-486, High; the standstills Medium).
- First game: the sections of all missions' `.ini` files share one table without a limit. A replaced section stays in memory; the table ends with the session (MISSION-341, High).
- First game, hire list: the 15 units shown are made for the visit and stand in no list of the world. The hire or the building's end deletes them; a repeated list request before that leaves them in memory. Their 15 thing numbers come back only with the next game or a LOAD (TAVERN-241, High).
- First game, map shop: the shop's own goods on the table of a customer whose line is lost are deleted with it. The shelf keeps the lowered counts for everybody until the shelves are filled anew (SHOP-467, High).
- First game, LOAD: the script finds a dead unit still, because the list of dead is one source of its number table. A name that is gone drops the condition or instant, and later conditions move up a slot, off their saved values, which the next pass writes anew. The fired-once flags are kept by the trigger's place and do not move (TRIG-403, High / Medium). The join moves the actor into a new group. A shipped loss of the named group by transfer remains unverified.
- First game: when the world is emptied each thing leaves its list before it ends, and an end that reaches map or script tests a pointer that is 0 once these are gone. No double end was found (UNIT-916, High / Medium).

ROM1: no network record is kept whole through the copy routine of its class. Of 720 calls through slot +4 only 10 hand over no delete argument, none on a record. A slot address first put in a register would not be seen (Medium) (SESSION-496, High / Medium).

ROM2 EN: the client empties its table of units at once in three places: a join, Back on the character page, the opening of the main menu. That frees no unit; the one shown there is freed next. A number met again finds the same unit (R2-ENGINE-7004, High / Medium).
The login file check reloads records when the new signed time value is greater than the saved value (SESSION-379).

Entry checks the whole connection mark at +0x1050 against zero (SESSION-432).

The statistics array cleanup walks backward from count minus one and releases each non-null row before ending the array (MISSION-307).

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

For release over the Escape menu, see the [related rule](../menu/format.md#rom1-program-paths) (MENU-460).

For host connection limits, see the [related rule](../session/format.md#rom1-program-paths) (SESSION-451).

For panel state after town LOAD, see the [related rule](../sav/application.md#rom1-program-paths) (SAV-1486).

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
