# SAV Groups and AI

[Format reference](format.md) · [Player](player.md) · [Actors](actors.md)

## Wire programme

A Group is serialized directly inside its Player's u32-counted Group list;
it has no archive class tag or saved-address definition of its own.
— SAV-OBJ-016, SAV-MEMBER-036 (its unread-classes Unknown superseded by
SAV-EMBED-039)

| Order | Wire | Original source |
|---:|---|---|
| 1 | `Count(n)`, `n*u16` | Embedded list at Group `+20` |
| 2 | raw 80 | AI object pointed to by Group `+3c` |
| 3 | `Count(n)`, `n*u16` | List pointed to by AI `+4c` |
| 4 | u32 count, typed Unit references | Group actor list |
| 5 | u32 | Group `+1c`, literal selector |
| 6 | u32 | Group `+40`, remapped key |
| 7 | u32 | Group `+44`, remapped owner key |

Byte `0x4c` of the AI raw80 is the AI word-list pointer. STORE writes its live
bits; LOAD replaces it with a fresh list before reading the list. Any saved
value, including 0, loads alike. — SAV-1113

The AI constructor allocates that `0x1c`-byte list and stores its address, or
0 when the allocation fails. STORE dispatches through the word, so a completed
STORE saw a heap address. No other direct store nulls it in the ranges scanned
(Medium). It is the object reference a Player record carries in each Group's
AI raw80. — SAV-1391

Members are written head-to-tail and loaded with append. Changing Group
detaches an actor first and appends it anew. List position does not identify
an actor; a Group can split or combine without changing its actors' keys.
— SAV-EMBED-039, SAV-WLIST-040, SAV-GRPORD-058, SAV-GRPFLD-060

## LOAD order and ownership

| Step | Local action |
|---:|---|
| 1 | Register the enclosing Player's saved key before its Groups |
| 2 | Construct a fresh Group |
| 3 | Restore Group list and AI80/list; AI LOAD replaces its saved `+4c` pointer with a fresh word list |
| 4 | Read each Unit reference, detach its old Group, append, stamp actor `+70`, copy actor `+14` to Group `+44` |
| 5 | Restore literal Group `+1c`; immediately remap `+40` and `+44`, nulling missing keys |
| 6 | Append the completed Group to Player `+24` |
| 7 | After settings and Diary, remap Player's hero, flatten Group members into Player `+20` and stamp actor `+14` with the enclosing Player |

Step 7 does not recopy Group `+44` or actor `+70`. Group owner and enclosing
Player can therefore differ at that local boundary. A later Player key
registration does not retroactively repair an earlier Group lookup.
— SAV-GRPLOAD-560, SAV-GRPOWNER-561, SAV-PLAYERIDENT-830

In saves the two agree. In 270 distinct saves read, 242 of them by the original, all
5448 Groups name the Player whose list holds them (High for the count, Medium for
the writers). Play puts a unit's Group into the list of the unit's owner; a Group made without a
unit names nobody until one goes in. No act that parts the two was found (Medium). A file that parts them loads like this: an
owner earlier in the file stays, a later or unknown one becomes null (High).
What play then does with it is Unknown. — SAV-2233, SAV-2234

An actor listed in Groups of two Players ends in the later Player's Group and
belongs to that Player. The earlier Player's `+20` list keeps its node, so the
world list gets the actor twice. Its slot runs twice in one pass, and at teardown
the second node reads address 4 (both Medium). Two Groups of one Player give one
node. — SAV-1855

Group LOAD (`L08194`) appends members after restoring the Group's AI block, so a Group saved at order 4 receives members at order 4 (High). Of the other 14 rel32 sites, `L10367`, `L16260` and `R0432`'s caller were read; the join walk `L10369` and the spawner's keyed Group add to an existing Group whose order was not read (Medium that no other site adds to a Group at order 4).
— AI-1295

## Construction and selector

The 0x48-byte Group constructor preserves incoming `+1c`, builds the list at
`+20`, supplies `+3c`, and clears `+40/+44`. The list has its vtable at `+20`,
zero fields at `+24,+28,+2c,+30,+34` and grow-by 10 at `+38`. Neither the
selected base constructors nor the ordinary-command prologue supply a `+1c`
default. — SAV-GRPNEW-576, SAV-GRPCMD-578

A fresh allocation does not establish zero for preserved `+1c`. Its dynamic
first-SAVE producer is not fully specified. — SAV-GRPALLOC-577,
SAV-GRPFIRSTSAVE-579

A Group from constructor and append alone holds an empty `+20` list, `+40` 0, the owner of the last appended member at
`+44`, and an AI block of zeros except enable `+45` = 1 and the list pointer `+4c`; `+1c` is whatever the allocation held,
unless the map loader made the Group. Four player orders store AI `+20` in the command that makes the Group: guard 1,
aggressive 3, move 4, order `1a` 5. The AI pass at sub-tick 6 modulo 16 first rebuilds `+45` for groups of Players with
nonzero `+28`, then runs each Group whose `+45` is nonzero; with manager `+b388` nonzero it skips the rebuild and runs every
Group. A memberless Group gets order `ff` there. — SAV-1772

An authored-map miss sets `+1c` from loader `+40`. LOAD restores the saved
selector and normal resume indexes Groups by it before its initial-stance
gate. The field is not a remapped pointer, and an uninitialized dynamic value
is not established as harmless. The ordinary wrapper deletes at most the
first rejected Group; Guard and its selected summary write AI state through
`+3c`, not Group `+1c/+20`. — SAV-GRPIDENT-562, SAV-GRPCMD-578,
SAV-GRPFIRSTSAVE-579

Group `+40` has a known remap rule but Unknown gameplay meaning. Group `+20`
has known framing but Unknown element meaning and ordinary mutation/consumer
rules outside its constructor and LOAD, including computed access.
— SAV-GRPFLD-060, SAV-GRPLIST-807

An exhaustive direct-call census of the shared list class's two mutation entry
points (18 sites) finds none targeting Group `+20` specifically; every site
targets a different field of a different object. Only the constructor and
`Group::Serialize` touch `+20` directly — construction and archive round-trip,
not population. 0 of 567 corpus Group records ever carry a nonzero `+20`
element count, so this framework has no populated instance to read element
meaning from. — SAV-1107

## Dispatch and patrol state

| State | Local consumer or producer |
|---|---|
| AI order byte `+20` | Empty Group sets it to `ff` at dispatch entry; nonempty dispatch reads current order once |
| AI word `+0a` | Passed to order arms 2/4/5 |
| AI `+44` | Rate helper reads it through actor `+70 -> Group+3c` |
| AI `+48` | A later conditional linker arm writes it |
| AI `+4c` path | Path-copy setter reverses it into actor-order `+90`, selects head as cursor `+02`, then prepends actor's cell |

All order bytes reach the shared withdraw tail, which rereads count/head.
Becoming empty after dispatch entry does not reset the byte in that invocation.
Order 0, order 3, `ff` and withdraw re-find the dispatched actor in the current
list before advancing: a missing actor ends the stage; a newly appended
successor can be visited. Withdraw restarts at the current head even if the
order stage ended early. — SAV-GRPAI-563, SAV-GRPDISPATCH-568,
SAV-GRPMUTATE-569

Named ordinary producers can select `0,1,2,3,4,5,0x11,0xff`. The archive
restores the order byte literally. — SAV-GRPORDER-806

Actor-order LOAD restores its raw 148 bytes and replaces `+90` with a fresh
list. It does not replace saved cursor/path values with the Group path.
On arrival the walker finds the first equal cursor cell, then advances or
wraps; a missing value has an unguarded null edge. The `+04` re-anchor latch
is set whenever Guard admits patrol continuation. — SAV-GRPPATROL-570,
SAV-PATROLCURSOR-571

A cursor in no ring cell is not noticed on the way: the actor gets a move order to
the cursor cell on each pass. On that cell the ring search fails and `L01779`
reads address 0. — SAV-1858

## SAVE and Unknowns

SAVE emits current list values, AI80/list, actor order and trailing selectors
in the wire order above. List-node identities are not saved. AI/order raw
blocks carry current allocation pointers which LOAD replaces again. The
Group list store precedes member serialization; the selector read follows
it. Callback mutation can therefore affect different fields at different
points in one SAVE. — SAV-GRPSAVENEXT-572, SAV-GRPFIRSTSAVE-579

## Restart-slot values

All ten restart-slot saves of the owner root hold sub-tick 1, full tick 0.
— SAV-1221

In them a map Group of Player 2 or above holds order 1 and the guard setter's
block: centroid `+24`/`+28` and `+00` and spread `+2a` recomputed from its
members' cells, sight `+2b` and notice `+2c` fitting their bounds, `+2d` = `+38` = max(`+2c`, 8), `+39` 0, `+45` 1,
`+48` 0 or 1, every other byte 0 and both lists empty. — SAV-1218, AI-450,
AI-452

Every Player-1 Group holds order 3. A map Group of Player 1 holds only `+20`
3 and `+45` 1. In 12 carried Groups of 9 distinct files, 7 hold AI bytes (`+0a`,
`+24`..`+2c`, `+44`) that no store read writes, from about four independent
lineages; `+45` is 0 on two. Their producer is Unknown, and whether they predate
the mission start is Medium (the carry arm is unread). A carried Group can hold
several carried members. — SAV-1219, AI-449, AI-451 The unconditional map admission reading of `AI-449` is superseded by `AI-476`; constructor facts and matched-record membership stand.

Every member's order block holds `+00` = its cell word, `+08` = `+09` = 0,
an empty `+90` list, `+14` and `+71`; a Unit adds `+40`/`+44` and up to one
spell slot. — SAV-1220

The selected dispatcher does not directly read Group `+20` elements or AI
`+4c` elements. Transitive callbacks, genuine first-SAVE values and a graph-wide
atomic snapshot remain Unknown; skipping the initial-stance branch proves no
whole-linker or first-tick preservation. — SAV-GRPAI-563,
SAV-GRPSAVENEXT-572, SAV-GRPFIRSTSAVE-579

## Join membership and empty Groups

Owner-transfer instants 19/22 give each transferred actor a separate fresh
Group. A successful town AddHero grant also receives a fresh Group per actor.
The command-0x38 hire loop creates one Group per nonzero type and appends all
actors of that type to it. Catapult and Ballista share that Group path.
— PARTY-039, PARTY-040

The Player Group archive writes every currently listed Group, including an
empty one, and LOAD reconstructs that partition in order. The named loops do
not merge Groups or renumber the literal +1c selector. Runtime allocation
addresses are new on LOAD. — SAV-1234

At the next join walk, the read collection helpers find the selected head,
repair links and decrement count. The prefix tests zero head members and list
count above one. With no transitive list mutation, it removes the leading empty
prefix until a nonempty head or one Group remains. Later empty Groups behind a
nonempty head are not visited by this prefix. Local selection/unlink is High;
post-callback progression remains Medium. AI-449's map-admission clause is
superseded; its constructor facts stand. — AI-449, AI-479, AI-628, AI-629

Player removal requests Group deletion after count zero only when the Player
reached through Group+44 has +28 zero. Teardown and the mission-end discard arm
reach that path. Ordinary member detach clears actor+70; the read owner-transfer
and tavern rebuild paths have no local empty-Group destruction arm. Retention
through their unread callbacks is Medium. — PARTY-041, PARTY-042

The file writer invokes live empty-Group pruning for selected Player+28-zero
lists before archive construction. Its iterator saves the successor before
returning the current Group. This is separate from the inner serializers'
inclusion of every currently listed Group, including empty ones. Final saved
population and full town chronology remain bounded. — SAV-1234, SAV-1251

The named tavern handler commits Groups and members before one debit. Rebuild
credits the last tracked cost before detaching marked mercenaries; no
second refund in a visit was found (Medium), and source-Group retention
through callbacks remains Unknown.
— PARTY-043

The three raw sections' rel32/dword target scans give bounded caller candidates,
not a complete unlink/free census. The binder caller and transitive clear paths
remain unread. — AI-630

No explicit upper-count rejection was found in the named append/archive bodies
and forwarding wrappers. Pool allocation, actual archive primitives, overflow
and a program-wide Group/member limit remain Unknown. This negative is Medium
over the read bodies. — SAV-1252

A script join and AddHero save the new member in a Group of its own. A hire saves one Group per nonzero type (Medium for
several types at once). The original's saves later show merged Groups. — SAV-1758

## Selector binding after LOAD

World LOAD empties the Player list and appends the saved Players in file
order; each Player's Groups follow in file order. The map reload and the
selector binder run after that, so the binder sees every saved Group,
including Groups created during play and emptied Groups. — SAV-1337, SAV-1234

After LOAD a script Group id binds to the last saved Group carrying that `+1c`,
Players in file order, then Groups in file order; the owner is not part of the
key. Two Groups of one Player with one id: the later one. A Group made in play
lies after its Player's authored Groups, so after LOAD it takes their id; at the
map start the binder runs before any such Group exists. No routine between the
Player-list LOAD and the binder reaches a list writer by a direct call. Medium:
indirect calls were not followed, and the walk stops at depth 12. — SAV-1337, SAV-1338, SAV-1810

The owner-transfer, town AddHero and hire bodies store no `+1c` after Group
construction. In 25 original mission saves 43 of the 45 human-Player Groups
carry a `+1c` that no map authors (15 zero, 1 small, 27 at least 256). The
census does not identify the creator of those 43 Groups. The constructor sets no
`+1c`, and only two routines found set it on a new Group: the map loader, from
the map record, and the spawner, from its own key. Any other new Group keeps
the allocator's bytes (Medium). — SAV-1339, SAV-1824

In those 25 saves every scripted id binds after LOAD to the owner the map
start binds; 38 of 164 bind to an empty Group. No unauthored Group carries a
scripted id of its map. Each scripted id has exactly one carrier, so this does
not separate last-wins from first-wins. — SAV-1340

In 27 complete walks of original-authored saves no Group of a `+28`-zero
Player is empty (49 Groups);
`+28`-one Players hold 51 empty Groups of 405, 20 behind a nonempty Group, in
25 mission saves. A truncated walk is a further witness. The corpus contains
no town save with an AI Player or an empty Group. — SAV-1341

The human Player is the first Player (slot 1, id 1, `+28` zero) and holds the
hero; no member in 27 complete walks (1,004) carries another owner key than
its enclosing Player's. A member
saved in another Player's Group is restored as that Player's actor. —
PARTY-047

First-game Humanoid order bytes at mission start: `+0x40` 0, `+0x44` 0 and `+0x71` 1, from the order constructor, unless a start script issues Wimpy; the Humans streamer writes none of the three, and a save census of 131 Humans agrees (`AI-1381`, High / Medium).

In EN runs all Humans of missions 10, 60 and 151 had the order bytes `+0x40`, `+0x44` and `+0x71` at 0, 0 and 1 at
sub-ticks 5 to 7 (AI-1534).

First-game Stand Ground scorer distance: `R0252` takes max(abs dx, abs dy) of the two stored cell words `+2` (`R0167` on word `+2` of each Position object); no footprint term (`AI-1382`, High). That this word is the top-left anchor is the convention of `MOVE-196` (High / Medium), not read in `AI-1382`.

A party hero's start record: post = own cell, order `+0x08` and `+0x09` 0, `+0x14` = its reach, `+0x71` 1, the other order bytes 0, an
empty patrol list; mover `+0x08`, `+0x09` 5 and 255, mover `+0x72`, `+0x82`, `+0x83` 0; `actor+0x50` 12; Group order 3 (High on six
labelled original start saves). — SAV-1761

A node of a trigger table keeps its Group pointer when a human Player's empty Group is deleted (Medium). The next LOAD looks the Group up again by its id. — TRIG-276
(High / Medium)

## Ten named questions about the first game

- First game, start files of missions 10, 20, 30 and 41 as the original writes them: 29 fields have no origin found; many Unit and Human fields are tied to the map and `Data.bin` only by repeating for one map record and row (Medium). Free for a writer, for no constructor read stores them (Medium): position `+06` of every object; Unit `+bc`, `+bd`, `+12a`, `+12b`, `+6c`; Building Token `+0c` and `+46`; Sack Token `+08`, `+0c`, `+0e`. In the Groups of player 1, `+1c` and AI `+0a`, `+0b`, `+24`..`+2c`, `+44`, `+48` are left from before (writer Unknown). The cost and height planes are not in the file (SAV-2017, High / Medium).

## ROM1 program paths

On entering the inn the price of the last squad comes back, once. It is taken again on leaving if
the player keeps the squad. No second refund in one visit was found (Medium: indirect calls).
(PARTY-043)
