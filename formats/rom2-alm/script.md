# ROM2 campaign scripts

Both preserved campaign corpora contain 46 ALM maps. Type 7 is three counted
arrays: action nodes of 796 bytes, check nodes of 796 bytes and triggers of
184 bytes. Per root there are 1334 actions and 986 checks. Node DWORD+0x40 is
the full operation, +0x44 its ID, +0x48 a separate word, +0x4c the ten DWORD
parameters and +0x74 their ten DWORD type codes. Actions and checks have
separate ID namespaces. — R2-ENGINE-041

## Compilation and state owners

Action word 65538 appends low8(parameter 0) | low8(parameter 1)<<8 to a compiler
u16 collection and creates no executable action. The compiler object is Session
+0x98, so the collection is the Session +0xc0 drop list that party placement
draws from: each action 65538 is one drop place, x = low8(parameter 0) and y =
low8(parameter 1) (High on the victory path, Medium for other writers;
R2-ENGINE-2650). Check word 65538 initializes a local check-result register with
parameter 0 and creates no executable check. Mission10's action pair is 11/41;
its special checks initialize 0/4/1/2/3/1229. These full words must not be
reduced to ordinary opcode 2. — R2-ENGINE-042 (amended), R2-ENGINE-043 (amended)

The register is the running check index, the value is slot 0 whatever its type code, and the packed action bytes are
slots 0 and 1 whatever their type codes; see Constants and registers. — R2-ENGINE-1727

The bounded postcompile trace still leaves the packed collection's consumer
Unknown. The read caller invokes the type-9 stage and a conditional
owner/group pass; neither read establishes what consumes that collection.
This does not establish that it is unused. — R2-ENGINE-1317

The collection is a member of the compiler object, not of the map object whose own +0x28
vector the loader fills. No vector-method consumer of the compiler's member was found in
the compile function (EN L2.00201..L2.08170), the caller or the type-9 stage to EN L2.08171
(Medium). Of the 87 direct vector-call sites per root, 6 are named and 5 classified; the other
sites are unclassified, and those outside EN L2.04217..L2.04448 are taken to belong to other
classes by address only. The stage after EN L2.08171, the body of EN L2.02494 after L2.08228,
the function at EN R2.0081 and direct field reads are unread. — R2-ENGINE-1683

Ordinary check IR has result slot+0, operation+4 and scalar 0 at+8. Literal
nonreference values pack densely, including trailing scalar zeros. Literal
references resolve separately: first unit pointer+0x5c, group+0x60,
player+0x64 and second reference+0x68. Literal Target_Item becomes
low16(value+3608) at+0x6c. Failed literal reference resolution can clear the
ID mapping and omit executable IR. Dynamic references in 8000..9999 use a
different metadata path; its complete resolution/error contract is Unknown.
— R2-ENGINE-044

The check compiler marks a slot of type 2, 3 or 4 whose value lies in 8000..9999 exactly as
the action compiler does: mode 1 below 9000 and mode 2 from 9000, value minus the base,
quotient and remainder by 100 as bytes, and a slot count at IR+0x58. It leaves the reference pointer
unset and copies the metadata into the check IR (High). In the check loop (EN L2.03283, RU L2.05851),
every check copy with nonzero byte IR+0x58 is skipped before the check dispatcher runs (High); that the copy
routine (EN L2.08305, RU L2.08306) carries the compiler's count into that byte is not read (Medium), so that
every check carrying an 8000..9999 parameter is skipped is Medium. In checks 2, 3, 11, 12, 13, 20, 22 and 27
(EN and RU) no operand with displacement 0x3a or 0x44..0x58 has the IR as base and none addresses Session+0xd724
(High; the one operand in 0x3a..0x58 is [obj+0x42] on the Buildings object of check 20, EN L2.08341, RU L2.08342);
for the 19 EN handlers of R2-ENGINE-1312 and the check dispatcher the grade stays Medium (R2-ENGINE-1684), and the
19 RU handlers were read in part.
In the raw-DWORD 0xd724 scan of both roots (seven hits per root), the six indexed loads are in the
action executor and the one remaining hit (EN L2.07408, RU L2.08307) is the argument of a Session init fill routine called with
0 and 0xfa0 (Session+0xd724..0xe6c3, 0xfa0 bytes; EN L2.00341 is the memset of R2-ENGINE-996, High for EN; RU L2.00342 body unread, Medium); the EN session serializer skips +0xd724 (High; Medium
that no indirect pointer or out-of-range +0xc784 index >= 1000 writes nonzero values). —
R2-ENGINE-1684 (amended), R2-ENGINE-1318, R2-ENGINE-1451 (amended), R2-ENGINE-1697

No value in 8000..9999 under type 2, 3 or 4 is stored in the 142 installed maps, so the
installed campaign does not take the path. — R2-ASSET-249

Literal Unit references 10001..11000 take a separate EN/RU native path with
offset reference-10001. It requires Session +0x74==0 and nonnull selected
owner +0x38, then compares actor WORD(+0x14c)-21 in that owner's actor list.
Thus literal 10001 compares that word to 21, and 10002 to 22. Actor presence,
uniqueness and complete alternate-list coverage remain Unknown. References
below 10001 and above 11000 take different native paths. These numeric
identities are separate from runtime entity keys. — R2-ENGINE-107

The selected map actor builder matches signed row WORD(+0x14) to owner
DWORD(+8), which the owner builder copies from owner-row DWORD(+4). Generated
owner WORD(+4) is a separate coordinate. Successful registration assigns the
actor's owner pointer and groups actors by actor-row DWORD(+0x40). Template
contents, skipped rows and complete entering membership remain Unknown.
— R2-ENGINE-108

The EN builder searches only the group list of the unit's own owner for that
number and appends a new group there on a miss, so a group is keyed on owner
and number; a literal group reference keys on the number alone and reaches the
last visited of same-numbered groups (R2-ENGINE-085). — R2-ENGINE-2280

Cross-reference (R2-ENGINE-2157): a mission started from one map constructs owners with `+0x38` cleared when Session `+0x74` is nonzero (set by mode below 2 or by map dword 0x84 above 1; Medium, R2-ENGINE-108, R2-ENGINE-334); the join refuses a character outside the bound read from map dword 0x88 (Medium for that identity, R2-ENGINE-1842); party placement draws from a drop list at Session `+0xc0` whose writer is not found; a Player without a hero joins with no party; a campaign mission is marked and targeted only for records on the `scenario.dll` available list (R2-ENGINE-430) and entered through the 0x468 case (R2-ENGINE-523), and IsMissionAvailable has no client caller (Medium, R2-ENGINE-421), so no further availability test is shown.

Literal group compilation visits the current owner list, then each owner's
group list, storing each group pointer under its complete DWORD number.
Duplicate numbers select the last visited group. The selected owner
registration appends owners; every other list/load producer's order remains
Unknown. An owner-key maximum is not the lookup contract.
— R2-ENGINE-085

DLL scenario variables are distinct from map result registers at
Session+0xc784+4*slot. ScenarioGetVar/SetVar use static DWORD base+4*index
with no explicit guard in the verified export bodies. NewGame initially clears
1024 DWORDs and later explicitly sets slot 768=10. Safe external index bounds
and all final defaults are Unknown. — R2-ENGINE-045

Medium: registers are numbers in the three node kinds and the running check
index censused in the 46 campaign maps per root (R2-ASSET-375, R2-ENGINE-1727;
RU Medium) and in the one EN file loader; other readers of registers are not
read. Map records name check registers by a running index and map-slot
registers by operand p0. The EN client body that loads
`World\Mission\scr_<argument>.reg` (argument provenance unread) sets register
`Variable[i]` to `Value[i]` from section `Variables`. No `scr_` REG member is in
`scenario.res` or `world.res` of the EN and RU roots (seven other archives
unlisted), and no string matching `variab`, `vars`, `regist` or `.reg` other
than the loader keys, the unread `VariableSize`, REG paths, error texts and
imports lies in EN and RU `allods2.exe`, RU `a2server.exe` and EN and RU
`scenario.dll`; register names that match none of the patterns are not
searched. Medium for the index source (two array helpers unread) and for the
negatives; whether that body runs is Unknown. — R2-ENGINE-2113

## Added declared arms

Action 10 dispatches to the one-direction relation writer in the body read
(RU L2.05822 / EN L2.05823). With compiled
scalars p0/p1/p2, it stores M[p0][p1] = old & 0xfc, then adds low8(p2)
modulo 256. For p2 in 0..3 the old bits 2..7 survive. There is no local
lock-bit test and no direct reciprocal-cell store in that body. The action then invokes
the relation packet producer for returned owner entries matching either
endpoint. Complete iteration, queue delivery and effects of unread callees
remain Medium or Unknown. — R2-ENGINE-979, R2-ENGINE-980

In mission 10, trigger index 3 Ogre annoyed names action 19, opcode 10 with
(7,1,1), type 1 for each operand. The two whole map members are byte-equal.
Stored relation defaults between raw owner rows 1 and 7 are zero. Composing
their native identity and literal action compilation is Medium: the script
can produce M[7][1]=1 while M[1][7]=0. Owner 1's outgoing hostility test
then stays clear until an admitted hit (F=0, or the F nonzero gates) or
another writer changes it. The owner identity of the hero and ogre units and
the trigger's firing condition are Unknown. Runtime cursor, click, delivery
and the hero's next action are Unknown. — R2-ENGINE-983,
R2-ENGINE-984

Scalar indices below are compiled indices, not original catalog slot indices.
The meanings are scoped to the verified RU/EN executor paths.

| Arm | Literal operands | Actual effect or predicate | Authority |
|---|---|---|---|
| Instant 5 | scalar 0=reason | Session +0xbe14 = reason | R2-ENGINE-623 |
| Check 18 | resolved unit | +0xbe14 + 1 while unit +0x54 = 0x10; no check result | R2-ENGINE-627 |
| Instant 35 | scalar 0=index, scalar 1=value | SetVar(index,value) | R2-ENGINE-045 |
| Check 23 | scalar 0=index | GetVar(index) into map result register | R2-ENGINE-045 |
| Check 24 | scalar 0=n | GetVar(752+n) into map result register | R2-ENGINE-045 |
| Instant 36 | scalar 0=n, scalar 1=mode | Mode-dependent stores to 752+n and notifications 253/254 | R2-ENGINE-046 (amended), R2-ENGINE-891 |
| Instant 37 | scalars 0..7 from X,Y,int×6 | Bad instant default, optional diagnostic packet 0x91, ordinary cleanup/return | R2-ENGINE-058 |
| Check 25 | scalars 0=X,1=Y,2=layer | Nonzero terrain cell effect-layer pointer | R2-ENGINE-053 |
| Check 26 | resolved unit, scalar 0=effectID | Nonzero active effect bit 1<<(effectID&31) | R2-ENGINE-054 |
| Check 27 | resolved unit, reads scalars 1/2 | Tile X/Y equality plus fractional bytes 128/128 | R2-ENGINE-055 |
| Instant 38 | item u16+0x6c | One extraction call per iterated unit, returned-item destruction and unit refresh | R2-ENGINE-056 |
| Instant 39 | resolved group+0x60 | Clear forced-activity DWORD in the group's record | R2-ENGINE-057 |

Instant 36 mode 1 stores 1 only from old 0. Mode 2 leaves old 4 unchanged;
otherwise it emits 253 only if old bit 2 is clear, then stores 3. Mode 4 always
emits 254 and stores 5. Other modes store their value directly. Objective rows
read752+row, omit zero values, and test bits 2/4/1 in that priority for
mark values 11/12/10, which draw subobj.256 frames 1/2/0 (R2-ENGINE-889; the
former frame clause of R2-ENGINE-046 is partially retracted). Generic35/36 and
EnterLocation reset are known writers;
an acknowledgement transition to 4 and semantic names for states4/5 remain
Unknown. — R2-ENGINE-046

Check 25 packs low16(X+256Y). The terrain helper requires cell flag0x20 and
an existing cell record, then returns its layer-pointer array. Scalar 2 selects
a DWORD pointer without an explicit arm bound. RU effect removal counts six
layer pointers and maps effect IDs 3/6/17/15/14 to layers 0/2/3/4/5. Layer 1,
full producer domains and malformed operands remain Unknown.
— R2-ENGINE-053

Check 26's unit DWORD+0x144 is linked to timed-effect registration and expiry,
which set/clear the bit selected by the effect's u16 ID. Full duration,
duplicate-effect and removal behavior remains Unknown. — R2-ENGINE-054

Check 27's catalog declares Unit,X,Y, but the literal compiler packs X/Y into
scalars 0/1 while the executor reads scalars 1/2. No check 27 occurs in either
46-map campaign corpus. The intended authored coordinate convention is
Unknown; using intuitive indices0/1 would change the observed native predicate.
— R2-ENGINE-055

Instant 38 iterates the terrain-provided unit list and calls extraction once
per unit. Quantity<=1 unlinks the matching item; larger quantities invoke a
virtual extraction callback. The complete list membership and callback's
returned quantity remain Unknown. No drain-all-copies behavior follows from
this loop. — R2-ENGINE-056

Instant 39 clears group.record+0x48; the constructor's initial value is 0 and
compiler references can set it to 1. Recount marks active groups from a coarse
actor-proximity bitmap or this override. Reset clears group active bytes only
in rosters whose owner DWORD+0x2c is nonzero. Under Session gate 0, an inactive group
can skip group AI; an inactive unit without an explicit command enters action
kind 27, while a nonzero command continues processing. Groups in active cells
remain active after the clear. — R2-ENGINE-057

On the observed ordinary mission tick route, the activity object is embedded
at terrain+0x92ecc, where terrain is Session.DWORD(+0xa50). The bitmap is
activity-object+0x400, hence terrain+0x932cc. The recount counters are
activity-object+0x1614/+0x1624, hence terrain+0x944e0/+0x944f0.
These offsets use the embedded object as their local base. — R2-ENGINE-057

The bitmap producer requires actor.owner.DWORD(+0x2c)==0 and ORs
owner.u16(+0x32) over a 5x5 neighborhood centered on tile(X>>3,Y>>3).
Its other owner branch can mark a group active under the literal actor
i16(+0x94)<i16(+0x96) predicate. The owner fields' classification, other
producer exceptions and equality with GUI fog are Unknown. Clearing the
override is not an unconditional immediate suspension. — R2-ENGINE-057

The compared actor words are signed current and maximum refill values.
Strict current<maximum sets that actor's group active on the nonzero-owner
branch; the health label retains a Medium interpretation boundary.
— R2-ENGINE-086

Recount rebuilds coverage from its actor collection and from each zero-class
owner's nonnull +0x38 actor, then marks collection actors. The additional
owner producer runs before marking. Later loops update other receivers'
coverage masks. Collection membership, owner+0x38 producers and every
command-byte producer remain Unknown. A nonzero command byte bypasses
the selected activity gate; later execution checks remain separate.
— R2-ENGINE-087

No instant 37 occurs in either 46-map corpus. The verified default optionally
delivers its report through the ordinary packet/message route and returns;
other music paths and arbitrary authored runtime behavior remain Unknown.
— R2-ENGINE-058

## Ordinary event and result dependencies

Instant 2 emits packet 0xb6 with its event ID. The actual receiver tables in both
clients forward it to UI 433. Values250/253/254/255 take separate branches;
ordinary values format event%d when UI mode bit 8 is clear or enter a deferred
queue otherwise. This establishes the event interface. Text-page parsing and
speech are separate consumer surfaces. — R2-ENGINE-047

The ordinary trigger runner compares two map result registers with signed
codes0..5: ==,!=,>,<,>=,<=. Both stored operands are check IDs; the right operand
is not an immediate value. Conditions short-circuit their conjunction. A nonzero
trigger flag skips an already-set byte latch. Otherwise the runner clears that
byte before evaluation and sets it on a pass before executing actions in stored
order. All 16 mission10 stored DWORD flags at+0xb4 are 1. — R2-ENGINE-059

Mission10 trigger7 tests result(check 12)<=result(check 4), then executes
action IDs 9,23,12,28 in that order. Both operands are original check IDs.
— R2-ENGINE-059

Instant 4 increments the session win counter+0xbe0c; instant 5 stores a failure
reason+0xbe14; instant 8 increments a selected map result register. The verified
RU result tick prioritizes a positive failure reason and emits 0xb4, otherwise
a nonzero win counter emits 0xb5. The receiver forwards these to UI 433 selector255
and UI 430 respectively. Full acknowledgement scheduling is Unknown. Its former
mission-10 reason 19 is retracted: mission 10 stores 0 and 5. — R2-ENGINE-060

The roles of +0xbe0c and +0xbe14, Unknown in R2-ENGINE-1313 (amended), are the win counter and the failure reason;
see Victory and defeat. — R2-ENGINE-1729

DLL EnterLocation stores the location-record pointer and clears slots 752..767.
GetCurrentLocation returns a pointer; the client wrapper reads its numeric ID.
The ordinary LeaveLocation mission10 arm marks completed-bank slot 896+10,
adds location20 and returns output 1; that selected case has no 753/754 guard.
Other continuation arms, persistence and complete native campaign playthrough
remain Unknown. — R2-ENGINE-048

## Failure reasons

The failure register Session +0xbe14 has eleven raw-displacement users in
each root: the Session init stores 0, instant 5 stores scalar 0, check 18
and a detector that has no EN reference (R2-ENGINE-628) add 1, a
serializer passes the value and its address to two unread helpers, and the
result tick reads it. Other
encodings of the access are outside the population. — R2-ENGINE-623

The result tick, equal in EN and RU after masking, works on the owner while
its byte +0x41 is set and +0x2c is zero, and, while the tick object's +0x74
is zero, stops sending once owner +0x40 is 2 or more. It sends reason 2 when owner +0x38 is null or that actor's
byte +0x13c is set (and reason 0 when owner byte +0x42 is also set); else a
positive +0xbe14 is sent and its low byte stored at +0x40; else a nonzero
win counter sends 0xb5 and stores 1. Byte +0x13c and +0x42 are Unknown in
meaning. — R2-ENGINE-624

The win counter Session +0xbe0c has eight raw-displacement users in each of EN and RU `allods2.exe` and RU
`a2server.exe`: the init stores 0, instant 4 and the detector load and store it, a serializer passes its value and
address, and the result tick compares it with 0; no check reads it (Medium that no other access exists). —
R2-ENGINE-2130

The RU server body `L2.09856` adds 1 to +0xbe0c when no class-0x18 unit is listed and +0xbe08 is set (server body
read); RU `allods2.exe` `L2.03286` holds the load and store of +0xbe0c (decode only). Neither routine has an E8/E9 call
or a raw DWORD reference in its image (Medium that neither runs). — R2-ENGINE-2131, amending R2-ENGINE-628

The RU server routine `L2.08921`, from `L2.09859` to its `ret 4`, has these three branches in this order (R2-ENGINE-624
for the client): reason 2, then a positive failure reason sent with 0xb4, then a nonzero win counter sent as 0xb5 with
owner +0x40 = 1; what reaches that tail is Unknown. — R2-ENGINE-2132

EN request 0x4b sets owner +0xa64 for a present hero with HP <= -40. With +0x41 and +0x43 set, +0x2c zero, +0x40 at least 2 and Session +0x74 nonzero, the result tick consumes the flag at that HP threshold and calls the producer and party placement. The normal cell-recording lookups test Shop and Inn. The recorded cell is the search origin.
— R2-ENGINE-1843, R2-ENGINE-1865

The EN client writes request 0x4b in builder L2.06508, the one found sender (Medium that no other exists). Its
one direct caller is the Space arm of the view key routine, taken when application +0x404 = 1, +0xc0 = 0 and view
+0x3f6c word +0x104 is at most -40 (Medium that these hold in multiplayer and that the word is the hero's HP).
That branch has no timer; the delay between death, the request and the return is Unknown. What the dead player's
screen shows is Unknown. — R2-ENGINE-1908

Outside the script, the death of a class 0x21..0x3f actor, with
`[L2.00805]` +0x74 zero and owner +0x2c zero, stores owner +0x40 = identity
+0x14c − 19 and sends it: identity 21 gives reason 2, identities 22..30
give 3..11. Hire classes, at Medium, lie outside the range. — R2-ENGINE-625

Check 18 adds 1 to +0xbe14 on each check-loop pass while the unit at IR
+0x5c has state +0x54 = 0x10, and writes no check result. Each corpus holds
one check 18: map 10 ID 1 on unit reference 32, named by no trigger;
whether it runs is Unknown. — R2-ENGINE-627

Each corpus holds 81 instant-5 nodes, equal in both roots, parameter 0 of
type 1 and no other parameter. They store 0 or 5..9; map 96's triggered 5
and map 40's untriggered 7 exceed their mission's failure cache, and no
node stores 19. — R2-ENGINE-630

Which events fail a mission and the text each brings are composed in
R2-ENGINE-631.

## Activity owner field producers

Selected EN/RU owner construction sets DWORD+0x2c=1 and u16+0x30=0.
The record builder sets +0x2c to zero for ordinal 1 when Session+0x74==0.
Under +0x2c==0, registration computes +0x30 from signed runtime owner key+4
and copies it to +0x32; nonzero registration clears +0x30 without a +0x32
assignment. Archive loading copies loaded +0x30 to +0x32 and assigns actor
owner pointers at +0x14. — R2-ENGINE-071

The mask stores the low word of a DWORD one shifted by signed key%16,
with the x86 shift count masked to five bits. Negative-key reachability,
other writers, human/AI classification, authored control identity and GUI
fog remain Unknown. — R2-ENGINE-071

## Selected construction and literal-list dependencies

The selected owner actor collection's native append chain links each new
node after the old tail. Its iterator starts at the head and follows next,
returning the pointer at node+8. The literal Unit helper compares identities
in that nonnull payload prefix and returns its first encountered match.
Null payloads terminate the primary loop; other collection mutators and
actual initial members remain Unknown. — R2-ENGINE-123

The character producer's new-object branch requests 0x254 (596) bytes and
calls a constructor whose parameter-record loader runs before registration.
The producer later writes owner+0x38 and, under Session+0x74==0, explicitly
stores actor WORD+0x14c=21. The existing-object branch has a separate reuse
route. Full native class, base initialization, later callback effects and
ordinary-start reachability remain Unknown. — R2-ENGINE-124

Selected initialization sets Session+0x74 from the signed predicate mode<2.
The accepted map-object branch overwrites it from signed DWORD(+0xd8)>1;
that map field's authored origin and meaning remain Unknown. The selected
owner reuse comparison to 1 reads the global owner collection's DWORD+0x0c,
through a complete getter, rather than owner+0x24. It supplies no actor roster
size or complete initial member population. — R2-ENGINE-125

The measured construction/list dependencies leave initial native classes,
complete selected-owner membership and successful literal Unit resolution
Unknown. Indirect delivery, unexpanded virtual targets, map metadata loaders
and other collection producers remain open. These conditional contracts do
not establish a complete ordinary single-player start or mission transition.
— R2-ENGINE-127

A second static pass decodes 24 further EN/RU routine pairs (48 complete
bodies) reached by direct edges from those dependencies. 15 pairs match in
normalized shape and 9 differ. — R2-ENGINE-135

Class records name the owner object class Player (size 0xa80, base CObject)
and an actor chain Human > Humanoid > Unit > Token > CObject (size 0x254).
The Player create slot calls the owner constructor. That the character
producer's 0x254-byte object is class Human is a Medium inference: the Human
create slot calls a different constructor. — R2-ENGINE-136

Heap Player construction is reached through the dispatcher and one caller
body. A second body builds a stack-frame Player and allocates no heap object.
The Player factory has no direct caller. Which route builds the ordinary-start
owner is Unknown. — R2-ENGINE-137

In the measured map builder the owner-build, actor-build and literal-reference
caller calls occur in that order with no exit between the first and last. The
caller has two direct callers. Jump tables and the map builder's callers keep
consumer reachability Medium. — R2-ENGINE-138

Ten of 13 actor-list append sites in the new population load their receiver
from a reg+0x24 field. The base object at those sites is not identified, so no
site is shown to append to the owner's collection. — R2-ENGINE-139

The new population holds 109 EN / 113 RU indirect calls and 14 decoded jump
tables per locale. Outside .text, raw pointers to the selected entries exist only in a
.data class-record slot and five .rdata cells per locale. All indirect targets
are Unknown. — R2-ENGINE-140

Complete initial membership and order of the owner's actor collection, the
startup predicate and successful literal resolution remain Unknown after this
pass. — R2-ENGINE-141

## Startup caller and concrete collection receiver

The bounded replay has 21 frontier complete pairs plus one attribution miss
(22 new pairs), and 17 recaptured prior pairs. Twenty frontier pairs and the
miss match normalized shape; the remaining frontier pair uses different EN/RU
receiver field coordinates. The 14 cells include the miss's stopping sentinels. The miss's
compact selector is not enumerated. Each stopping DWORD overlaps its first
four bytes; the decoded arms do not prove a complete caller CFG or broader
reachability. — R2-ENGINE-151

The complete map caller calls the map builder under Session+0x1ac==0;
its nonzero arm takes a separate load route. Local source/alternate/map failure
returns are 3, 4 and 5, without an established UI interpretation. Ordinary caller
values and callee return effects remain Unknown. — R2-ENGINE-152

Cross-reference (R2-ENGINE-2139): the EN map build returns 1 when the type-2 pointer map+0x14 is zero, after passing a message chosen by the status to the logger `L2.01042`, which by R2-ENGINE-858 shows it only in mode 3 (Medium for the display gate and for the caller's exit 5, EN); the RU and server builds have the same test and switch.

The verified outer wrapper calls that map caller only after initialization
returns 0. Its map-call argument is prepared through an unexpanded helper.
The other measured caller requires its first argument to equal zero and a nonzero field
at receiver EN+0x5d4 / RU+0x638, then clears Session+0x1ac and calls it.
Those containing objects' equivalence and runtime predicates are Unknown.
— R2-ENGINE-153

The nonnull allocation arm of selected initialization constructs an empty
global owner collection; the null allocation arm stores zero. New
owner registration tail-appends a pointer to it. Fresh owner's actor collection
at +0x24 is separately allocated and locally empty; owner+0x38 is cleared.
Allocation, empty initialization and conditional insertion are separate facts,
with intervening effects and entering membership open. — R2-ENGINE-154

Map actor lookup compares signed row WORD+0x14 to owner DWORD+8 copied from
map owner record DWORD+4. A head match returns the same first owner selected
by the literal helper. Runtime owner WORD+4 is a different coordinate;
actual row values, loaded/reused owners and mismatch traversal remain Unknown.
— R2-ENGINE-155

After nonzero positioning return, the selected map actor code registers the
pointer globally, sets actor+0x14 to the looked-up owner and tail-appends to
that owner's collection at +0x24. Global pointer search returns do not gate that global
append. Position-world return, virtual/constructor effects and actual first
accepted row remain Unknown; this local path proves no complete uniqueness,
initial order or final numeric identity. — R2-ENGINE-156

The alternate caller iterates each owner's+0x24 and copies payloads with
`(actor BYTE+0x4c & 0x08)==0` through the global actor receiver. Source iteration
and destination append use different storage coordinates. Runtime pointer
aliasing, archive/virtual construction and initial source members remain Unknown. — R2-ENGINE-157

Positive ordinary-start members, the first accepted row, total order,
uniqueness, final actor numeric identity, owner+0x38 population and literal
success remain Unknown at the measured outer-caller, lookup-next, world-result
and callback boundaries; runtime receiver aliasing is also unproved.
— R2-ENGINE-158

## Selected initialization field boundary

The selected initialization's explicit stores through its saved entry receiver
are one DWORD at +0xf8 and indexed DWORDs at +0xfc..+0x16c, ending at byte
+0x16f. Its complete local body has no memory operand displacement +0x174;
pointer-mediated and external mutations remain open. This does not prove that
the field is unchanged. — R2-ENGINE-167

Its first direct target receives unchanged ECX without explicitly using it.
The target passes a fixed global address, zero and 0xc00 to an unread callee,
then writes that global DWORD as one. Global/Session aliasing and the opaque
callee's ECX use remain Unknown. The queue stopped after this target: its own
opaque call and the initialization call with receiver Session+0x78 are
eligible sites left unexpanded. — R2-ENGINE-168

Local signed argument predicates store, through the symbolic saved entry
receiver, +0x74 from argument<2, +0x70 from argument>0 and +0x1a8 from the
freshly stored +0x74. Tested argument value 2 therefore gives local values 0, 1
and 0. These fields do not supply +0x174, and the saved receiver is not proved
to persist through the earlier opaque and indirect calls. — R2-SESSION-067

The numeric Session DWORD+0x174 before selected map-actor insertion remains
Unknown. The indirect call, unexpanded eligible callees, the store of the saved
receiver to a fixed global and the store through [Session+0x7c]+0x0c leave
mutations and runtime aliases open; no composed numeric value or
ordinary-start path is proved. — R2-SESSION-068

## Conditional hire admission

A reached EN mission-entry loop selects hire IDs1..20 only when both
bank[511+ID] and bank[531+ID] are nonzero. Its creator assigns the input
ID to actor WORD+0x14c and registers the actor under the selected owner.
These hire identities1..20 differ from the 21+k compared by literal
10001+k. The body has no additional numeric cap on its supplied list,
but complete mission admission and placement remain Unknown.
— R2-ENGINE-381

## Installed operation population and dispatch

Each scenario corpus has 29 ordinary action IDs and 19 ordinary check IDs,
plus the full word 65538 in both lists. Counts below are per root and agree
between EN and RU. They count stored nodes, including unreferenced nodes,
rather than executions. — R2-ASSET-247

| Action ID | Nodes | Check ID | Nodes |
|---:|---:|---:|---:|
| 2 | 448 | 1 | 58 |
| 3 | 48 | 4 | 8 |
| 4 | 46 | 5 | 62 |
| 5 | 81 | 6 | 205 |
| 6 | 102 | 7 | 62 |
| 8 | 197 | 8 | 14 |
| 10 | 60 | 9 | 5 |
| 12 | 8 | 10 | 50 |
| 13 | 21 | 14 | 1 |
| 16 | 20 | 15 | 46 |
| 17 | 2 | 16 | 5 |
| 18 | 2 | 17 | 37 |
| 19 | 10 | 18 | 1 |
| 20 | 7 | 19 | 209 |
| 21 | 5 | 21 | 24 |
| 22 | 4 | 23 | 5 |
| 23 | 10 | 24 | 3 |
| 24 | 3 | 25 | 24 |
| 25 | 9 | 26 | 3 |
| 28 | 18 | 65538 | 164 |
| 29 | 4 | — | — |
| 30 | 3 | — | — |
| 32 | 13 | — | — |
| 33 | 9 | — | — |
| 34 | 1 | — | — |
| 35 | 4 | — | — |
| 36 | 140 | — | — |
| 38 | 7 | — | — |
| 39 | 6 | — | — |
| 65538 | 46 | — | — |

The check switch subtracts one from IR operation+4, admits unsigned 0..26
and dispatches through EN L2.03276 / RU L2.03277. The action switch similarly
admits 0..38 through EN L2.00509 / RU L2.00508 after reference preparation.
Every occurring ordinary ID has a read table cell and direct handler call.
Twenty-seven action and all nineteen check bodies are read through RET in
each root. Action 33 is only a prefix; action 34's body is unread. Neither
is assigned an operand/effect contract here. — R2-ENGINE-1312

R[s] below is Session DWORD+0xc784+4*s. pN is compiled DWORD+8+4*N;
U/G/P/V are resolved pointers at IR+0x5c/+0x60/+0x64/+0x68, and I is
u16+0x6c. These are compiled positions, not source parameter slots.
Read stores and call arguments are High; complete effects of unread helpers
and collection membership are Medium or Unknown. — R2-ENGINE-1313,
R2-ENGINE-1314, R2-ENGINE-1315

Actions 3 and 8 respectively store R[p0]=p1 and increment R[p0]. The other
read local effects, each High for the instructions and Medium for delegated
effects:
- 4: Session+0xbe0c += 1; the win counter (R2-ENGINE-1729).
- 5: Session+0xbe14 = p0; the failure reason (R2-ENGINE-1729).
- 10: byte at Session+0xa8c4+70*p0+p1 = (old AND 0xfc)+low8(p2), then, for
  each entry of the Session+0xc77c iteration whose word +4 equals p0 or p1,
  a call to EN L2.01852 (R2-ENGINE-980 at its grade).
- 35: SetVar(p0,p1).
- 36: GetVar/SetVar on 752+p0 with the arms of R2-ENGINE-046 (partially retracted; amended
  grade).
- 39: zero stored at [group+0x3c]+0x48.

No accepted-index domain follows from these DWORD accesses.
— R2-ENGINE-1313

| Action | Additional read operand/call contract | Boundary |
|---:|---|---|
| 2 | p0 and zeros to event producer | Event interface above; delivery separate |
| 6 | p0 selects nested 18-cell switch; arms pass G, U, low8(p1/p2) | Arms read: see Action 6 selectors (R2-ENGINE-1726); play meaning of the orders Medium |
| 12 | I lookup; nonzero return to U+0x7c collection helper; notify U | Final effect below (R2-ENGINE-1747) |
| 13 | I extraction helper on U+0x7c; nonzero return gets virtual slot+4(1); notify U | Final effect below (R2-ENGINE-1747) |
| 16, 17 | U to EN L2.04906 or L2.01848 respectively | Final effects below (R2-ENGINE-1743, R2-ENGINE-1744) |
| 18 | U to L2.04906, then its location and constant 3 to L2.07384 on V | Final effect below (R2-ENGINE-1744) |
| 19, 22 | U,P or each iterated G member,P to EN L2.07385 | Final effect below (R2-ENGINE-1745) |
| 20 | Calls U helper; allocates/constructs 0x24-byte object and replaces U+0x7c | Final effect below (R2-ENGINE-1748) |
| 21 | low8(p0..p3), p4, p5 (or 99 when p5=0) to EN L2.03575 | Final effect below (R2-ENGINE-1740, R2-ENGINE-1741) |
| 23 | p0,0 to EN L2.01052 on P | Final effect below (R2-ENGINE-1746) |
| 24 | low8(p0/p1), U, p2/p3 to EN L2.03574 | Final effect below (R2-ENGINE-1742) |
| 25 | Six-byte cell event (low8 p0, low8 p1, source, target) for cell (low8 p2, low8 p3), source and target (p2, p3) twice when p4=0, else (p4, p5) and (p6, p7); p8, p9 unread; written by L2.03589 on [Session+0xa50] (EN and RU read) | The writer replaces the cell's event (R2-ENGINE-1775, R2-ENGINE-1776); event 23 passes a unit at the cell centre to the cell move toward the target (R2-ENGINE-1778; Medium for units outside the three step callers; nothing observed in the original); the cast consumer uses (+0x36,+0x37) literally (R2-ENGINE-1698) |
| 28 | Calls helper with U/V collections, replaces U+0x7c, notifies both | Final effect below (R2-ENGINE-1748) |
| 29 | p0+256*p1 lookup; six returned pointers; matching u16+0x0c==p2 gets u16+0x50=low16(p3) | Final effect below (Medium; R2-ENGINE-1749) |
| 30 | Iterates U+0x20; matching u16+0x0c==p0 gets u16+0x42=low16(p1) | Final effect below (Medium; R2-ENGINE-1749) |
| 32 | Iterates G and calls EN L2.04906 | Final effect below (R2-ENGINE-1743) |
| 33 | L2.01848 on each member of G | Final effect below (R2-ENGINE-1450, R2-ENGINE-1744) |
| 34 | p0 6, 15, 16 store low16 p1 at U+0x94, +0xbe, +0xc0; other p0 store nothing; notify L2.07789 | Final effect below (Medium; R2-ENGINE-1450, R2-ENGINE-1749); the hit resolver reads the defence and absorption words as signed words (R2-ENGINE-2212) |
| 38 | I extraction per iterated terrain unit, optional virtual slot+4(1), refresh call | Final effect below (R2-ENGINE-1747) |

The delegated action table is a wrapper contract in both roots, with EN
callee addresses for reference. It does not assign callee semantics from
editor names. — R2-ENGINE-1314 (amended)

### Final action effects

Ordered by scenario nodes per root (equal in EN and RU; R2-ASSET-247). Each row
states what the action does in the game; a row that rests on an unread helper carries
(Medium), and so does every row that depends on the caster lifetime or an unread getter.

| Action | Nodes | Effect | Claim |
|---:|---:|---|---|
| 13 | 21 | Takes item I out of U's bag and destroys it (take quantity Medium); sends the bag message 0x76 (list id 2), which stores nothing in its own body | R2-ENGINE-1747 (amended), R2-ENGINE-2671 |
| 16 | 20 | Takes U off the map (Medium, unread `L2.03601`) and out of the unit registry and sets +0x4c bit 0x08; does nothing when the bit is set | R2-ENGINE-1743 |
| 28 | 18 | Moves every item of U's bag into V's bag and gives U an empty bag; when V's count is 1024 or more (Medium, unread count helper), U's items stay in its old bag, which nothing owns (Medium) | R2-ENGINE-1748 |
| 32 | 13 | Action 16 on each member of G (Medium as action 16) | R2-ENGINE-1743 |
| 19 | 10 | Gives U to player P: new owner, owner list, a new group of its own, cleared +0x18 bits, +0x204 = 1 | R2-ENGINE-1745 |
| 23 | 10 | Adds p0 to player P's +0x3c (named gold, Medium), without a bound, and sends message 0x67 | R2-ENGINE-1746 |
| 33 | 9 | Action 17 on each member of G (Medium as action 17) | R2-ENGINE-1744 |
| 12 | 8 | Builds item I and puts it into U's bag; sends the bag message, list id 2 of message 0x76 (U's bag head to tail; the client rebuilds unit +0xd0 and appends a gold entry last, Medium) | R2-ENGINE-1747 (amended), R2-ENGINE-2671 |
| 20 | 7 | Drops U's bag as a sack at U's cell with gold 0 (Medium, EN sack drop unread) and gives U an empty bag | R2-ENGINE-1748 |
| 38 | 7 | Action 13 for every unit of one Session list (that it is every unit is Medium) | R2-ENGINE-1747 |
| 21 | 5 | Casts spell low8(p4) once from cell (p0, p1) at cell (p2, p3) with power word p5, 99 when p5 = 0; the caster is then deleted (Medium) | R2-ENGINE-1740, R2-ENGINE-1741 |
| 22 | 4 | Action 19 on each member of G | R2-ENGINE-1745 |
| 29 | 4 | Sets remaining time p3 on the area effects of spell p2 at cell (p0, p1) (Medium) | R2-ENGINE-1749 |
| 24 | 3 | Casts spell low8(p2) once from cell (p0, p1) at unit U with power word p3, no default; the caster is then deleted (Medium) | R2-ENGINE-1740, R2-ENGINE-1742 |
| 30 | 3 | Sets duration p1 on U's effects of spell p0 (Medium) | R2-ENGINE-1749 |
| 17 | 2 | Puts U back on the map at the cell its stored position gives (position bytes 0 and 1), tested twice, else within 3 cells: six random cells, then the 3 x 3 square x outer (Medium, unread free-cell test); re-adds it to the registry and clears bit 0x08 | R2-ENGINE-1744, R2-ENGINE-2636 |
| 18 | 2 | Takes U off the map (Medium) and puts V within 3 cells of U's cell (Medium, unread free-cell test) | R2-ENGINE-1744 |
| 34 | 1 | Stores p1 as U's health, defence or absorption for p0 6, 15 or 16 (Medium; the hit resolver reads defence and absorption as signed words, R2-ENGINE-2212) | R2-ENGINE-1749, R2-ENGINE-2212 |

With Mind 30 the spell power of actions 21 and 24 equals the power word for 1
to 255, is clamped to 255 above, and is 0 for a word of 32768 or more (Medium).
— R2-ENGINE-1741, R2-ENGINE-1742

### Shipped caster actions 21 and 24

Both roots hold the same scenario nodes; RU also holds one loose map node. Spell
names follow R2-ENGINE-1536 and R2-ENGINE-025 (Medium; that p4 is a Spells row number is not read).

| Map | Node | Action | Source | Target | Spell | Power | Trigger |
|---|---:|---:|---|---|---|---:|---|
| 53 | 14 | 21 | (15, 121) | cell (13, 22) | Blizzard | 100 | none |
| 60 | 6 | 21 | (23, 66) | cell (23, 66) | Poison Cloud | 100 | 3, four times |
| 71 | 5 | 21 | (66, 47) | cell (66, 50) | Wall of Earth | 99 | 28 |
| 95 | 26 | 21 | (66, 25) | cell (66, 25) | Poison Cloud | 100 | 0 |
| 95 | 27 | 21 | (69, 27) | cell (69, 27) | Poison Cloud | 100 | 0 |
| 96 | 15 | 24 | (26, 69) | unit 20 | Stone Curse | 100 | 0 |
| 96 | 16 | 24 | (26, 69) | unit 21 | Stone Curse | 32768 | 0 |
| 96 | 17 | 24 | (26, 69) | unit 22 | Stone Curse | 32768 | 0 |
| Valley2 (RU loose) | 2 | 24 | (105, 27) | unit 556 | Stone Curse | 255 | 0 |

Map 60 trigger 3 fires when check 15 for player 1 and cell (23, 66) gives at
most 2; triggers 71/28, 95/0 and 96/0 compare constant 0 with constant 0. These
four have latch flag 1 and fire once. RU Valley2 trigger 0 needs check 21 on
object 551 and R[74] both 0 and has latch flag 0. No shipped action 21 node has
p5 = 0. — R2-ASSET-379

### Check result contracts

| Check | Read result contract | Boundary |
|---:|---|---|
| 1 | Helper result on G | Group population/count meaning Medium |
| 4 | p0=6 writes signed U.i16+0x94; other p0 writes no result | Other selectors unproved |
| 5 | U.DWORD+0x54!=16 as 0/1 | Meaning of other states unproved |
| 6 | Either unit state 16 gives 255; else low8 helper on U/V locations | Metric/getters unread |
| 7 | low8 helper on U location and low8(p0/p1) | Metric/getters unread |
| 8 | Count nested returns from P+0x28 | Membership unread |
| 9 | If [U+0x1c4].BYTE+8=5, DWORD at [[U+0x1c4]+0xc]+8; else 0 | Record-kind meaning unread |
| 10 | P/V owner-word-indexed relation byte AND 3 | Complete relation contract separate |
| 14 | Boolean terrain lookup of low8(p0/p1) | Lookup meaning unread |
| 15 | Minimum low8 location helper over P's nested collection, default 255 | Membership and metric unread |
| 16 | I lookup nonzero gives low8 location helper to low8(p0/p1); else 255 | Lookup and metric unread |
| 17 | Boolean I lookup on U+0x7c | Lookup semantics unread |
| 18 | State 16 increments Session+0xbe14 (role Unknown); no result store | Role of +0xbe14 Unknown |
| 19 | R[p0] | Source-slot limits unproved |
| 21 | Signed i16+0x42 through IR pointer+0x70 | Complete pointer/field meaning separate |
| 23, 24 | Scenario GetVar(p0) or GetVar(752+p0) | DLL contract above |
| 25, 26 | Layer pointer / active effect bit | Added-arm contracts above |

All nineteen local bodies are read independently in EN and RU. Helper
results, iterations and field meanings retain the boundaries in the table.
— R2-ENGINE-1315

## Complete stored trigger extent

Type 7 bulk-loads each trigger as 184 bytes into the compiler's record,
with no node-style field permutation. Per-byte value sets are measured
over every trigger in 142 maps: EN 715 campaign plus four loose; RU 714
campaign plus fourteen loose. Values alone do not name a field.
— R2-ASSET-248, R2-ENGINE-1316

| Offset | Stored extent | Game read |
|---|---|---|
| 0x00..0x7f | 128 bytes | Prefix copied by loader; label interpretation Medium; its separate consumers Unknown |
| 0x80/0x84, 0x88/0x8c, 0x90/0x94 | Three DWORD pairs | Left/right check IDs, not immediate right operands |
| 0x98,0x9c,0xa0,0xa4 | Four DWORDs | Action IDs in execution order; zero skipped |
| 0xa8,0xac,0xb0 | Three DWORDs | Corresponding signed-comparison code, installed values 0..5 |
| 0xb4 | DWORD | Latch skip flag (nonzero: skip a set latch); installed values 0 or 1 |

A zero first left check ID excludes the trigger from compilation (High as
code). No installed campaign trigger has one; EN 4 and RU 11 loose-map
triggers do (`triggers.tsv`). One installed campaign trigger (map 42, index
16, both roots) names left check ID 0xFFFFFFFF, which is no check ID of its
map; every other nonzero ID is the ID of a node of the same map.
The compiler skips a condition pair when either ID is zero. ID mapping and list-helper
failure/default behavior remain Medium. The stored flag is copied within
an admitted condition path; the zero-condition case's final flag is Unknown.
An action ID above 5000 causes a diagnostic and continues to mapping; this
is not a proved rejection bound. — R2-ENGINE-1316, R2-ASSET-248

## Dynamic references and variable limits

None of the 47,410 stored parameter DWORDs of these 142 maps lies in
8000..9999. This includes all ten slots and both lists, including special
nodes. No ID from that range occurs in this population, so there is no
installed-map-specific return value to enumerate. Other archives, saves,
user maps and runtime synthesis are outside the census. — R2-ASSET-249

The read action compiler nevertheless recognizes 8000<=value<10000 with
type 2/3/4. It retains the original value, records mode 1 below 9000 or
mode 2 otherwise, subtracts the corresponding base, and stores division-by-100
quotient/remainder bytes. The action prefix uses the remainder byte to load
Session+0xd724+4*index into the appropriate resolved pointer field. That
array's producers, mode/quotient meaning, check-side complete route and
failure behavior remain Medium or Unknown. — R2-ENGINE-1318

The read map-slot action 3/8 and check 19 bodies have no explicit local
index/value guard; this is a bounded observation about those bodies, not
a complete compiler/caller census. Safe map-slot capacity and index/value
limits remain Unknown. The scenario DLL's initial 1024-DWORD clear is a
different namespace and does not prove an external safe range or unbounded
admission. — R2-ENGINE-1319

## Remaining action and check bodies, tick order and unit counts

The executable parses action numbers 1..39 and check numbers 1..27. Every check cell and 38
action cells reach a wrapper call (R2-ENGINE-1312). The cell of action 37 (EN L2.00511,
RU L2.00510) leads to a message-formatting arm that calls L2.04048 (EN) and posts through
L2.00513 when the diagnostic object is set; its meaning is Unknown. The out-of-range default
is the same arm: the dispatch compares the number minus 1 with 0x26 as unsigned and jumps there
when above, so the dispatch sends operation 0 and every operation above 39 to it when such an operation reaches it
(R2-ENGINE-2090 in EN, R2-ENGINE-2091 in RU). The action compiler admits such a number: it keeps every
operation below 0x10002 unchanged in the node's compiled slot when the node's references resolve, and drops every
operation above 0x10002 with no slot (R2-ENGINE-2657, EN and RU); the server partner is unread. The check dispatch compares the number minus 1 with 0x1a unsigned and jumps to the
common epilogue above, so check 0 and every check above 27 run no body (R2-ENGINE-2503). An operation
that takes a group number resolves it through the owner list in order and keeps the last group with that
number, so with two owners sharing a number the later-registered owner's group acts; action 31 instead
writes every Outpost of the number (R2-ENGINE-2502, Medium). Bodies of the numbers that occur in no installed map are read in
both roots except action 37, equal after masking; delegated helper effects stay Medium, and
the x/y reads of checks 2, 3, 22 and 27 are Medium.
Pointer names U/V/P/G are as in R2-ENGINE-1313. — R2-ENGINE-1450

| Action | Body | Check | Body |
|---:|---|---:|---|
| 1 | Session+0xc710 and register 902 each add 1 | 2 | R=1 when U's low8 x is in p0..p2 and y in p1..p3 |
| 7 | helper L2.07788 stores low8 p0 at [P+0x34]+0x1f, a byte of the Player preference object (R2-ENGINE-2657) | 3 | R=1 when terrain metric (U, p0, p1) is at most p2 |
| 9 | returns at once | 11, 13 | return at once, no result |
| 11 | removes item from U+0x7c (unlinks qty <= 1; splits qty > 1 through slot +0x40, read for Weapon, other item classes Medium), subtracts weight, notifies U, inserts/merges into V+0x7c, notifies V (R2-ENGINE-1699) | 12 | R=1 when the item is in U's collection |
| 14, 15 | same call: L2.02683 on global L2.00994 with U, U's owner and 0xffb sends U's owner message 0x76, list 1: an item record for each worn slot of the mask (slots 1, 2, 4..12); no store to U or the recipient in the bodies read (Medium for the callees `L2.04797`, `L2.01752`, `L2.12280`, `L2.00871`; R2-ENGINE-2657) | 20 | count of P's Buildings in [[[L2.00805]+0x7c]] with i16+0x42 above 0; does not count units (R2-ENGINE-1696) |
| 26 | word +0x42 of the IR+0x70 object = low16 p0 | 22 | R=1 when terrain cell (p0, p1) exists; helper called on it |
| 27 | cell move EN L2.03593 / RU L2.00093 on U to (p0, p1) (cell test L2.03600, then detach, position store, placement, command reset and broadcast calls; helper bodies unread), then Guard setter EN L2.00441 / RU L2.02815 when owner+0x2c != 0, whether or not the move was accepted (R2-ENGINE-1700) | 27 | R=1 when low8 x = p1, y = p2 and helper true |
| 31 | filters Buildings by vtable +0x38 (RU: 0 for Pointer, Shop, Inn and, by R2-ENGINE-517, Building, 1 for Outpost; EN: 0 for Building and Pointer, 1 for Outpost, R2-ENGINE-1820), writes p1 into +0xb4, the remaining respawn countdown read by Outpost::slot5, of every Outpost whose group number equals p0, for every owner and with no loop exit (the filter passes only the Outpost in the classes with a record; EN Shop and Inn slot 14 unread, Medium; R2-ENGINE-1701); p1 counts container passes without S and the check fires on the (p1 + 1)-th pass (Medium, R2-ENGINE-1821) | | |
| 33 | action 17's helper on each member of G | | |
| 34 | p0 6, 15, 16 stores p1 at U+0x94, +0xbe, +0xc0 | | |

Cross-reference (R2-ENGINE-2156): in the second game, the loader's type-4 branches (EN, RU) send the Shop, Inn and Pointer kinds to their own object types and every other kind to the plain Building path, and kind 0x21 reads the size extension; the EN client map build gives kinds 0x21 and 0x25 nine-piece objects and every other kind a static object, and the EN state-15 arms branch on 29 placed kinds (Medium that no other kind reader exists).

Rows for the other numbers are in the tables above. — R2-ENGINE-1450 (amended), R2-ENGINE-1696, R2-ENGINE-1699, R2-ENGINE-1700, R2-ENGINE-1701 (amended), R2-ENGINE-1820, R2-ENGINE-1821, R2-ENGINE-2657

One script tick adds 1 to register 999, runs the check loop, runs the trigger runner and
empties the Session+0xbbec list, and the turn routine runs the tick before the loop over the
group list (R2-ENGINE-936), also while Session+0xbbe8 is nonzero (the field's meaning is not
read). The check loop skips any check whose copied IR+0x58 byte is nonzero (High); the check compiler
counts 8000..9999 parameters under types 2, 3 and 4 into that byte, and that the check copy keeps the count is Medium (R2-ENGINE-1697). — R2-ENGINE-1451 (amended)

Group list membership by unit state and script checks 1, 5, 8 and 20 (R2-ENGINE-1452 amended,
R2-ENGINE-1696): an unconscious unit (`+0x54 = 0` after the actor step: health above -10, or health -10 or below while the `+0x6c` countdown has not run out; `+0x13c = 1`) stays in its
group list, while any dead unit (`+0x54 = 0x10`, whether leaving a body `+0x13c` in `2..4` or no
body `+0x13c = 5`, `+0x94 = -10001`) is detached from its group list by the kill walker
(EN `L2.04418`, RU `L2.04426`) via `owner->L2.01670` -> `group->L2.04986`, only when `[unit+0x14] != 0` (units with a zero owner pointer are not read). Living and unconscious units are counted by checks 1, 5 and 8; dead units are not. Check 20 walks the
Buildings collection `[[[L2.00805]+0x7c]]` and tests Building word `+0x42 > 0`; it does not count
units in any state.

| Unit state | Stays in group list | Check 1 (`G+0xc`) | Check 5 (`+0x54 != 0x10`) | Check 8 (one per member node of the groups of `P`) | Check 20 (Buildings) | Claim |
|---|---|---|---|---|---|---|
| Unconscious (`+0x54 = 0` after the actor step) | Yes (High) | Counts (Medium) | Counts / 1 (High) | Counts (Medium) | No (High) | R2-ENGINE-1696 |
| Dead leaving body (`+0x54 = 0x10`, `+0x13c` in `2..4`) | No (High) | No (Medium) | No / 0 (High) | No (Medium) | No (High) | R2-ENGINE-1696 |
| Dead leaving no body (`+0x54 = 0x10`, `+0x13c = 5`) | No (High) | No (Medium) | No / 0 (High) | No (Medium) | No (High) | R2-ENGINE-1696 |

The Medium cells for checks 1 and 8 name the RU group-count removal helpers (the unlink twins of `L2.04533` and `L2.08333`), which were not read; in EN the chain from the detach to the unlink of the member node and the decrement of `G+0xc` was read. Check 8 counts member nodes and does not read `G+0xc`.

The check-ID map is hash find-or-insert: a check ID absent from the map inserts a node.
— R2-ENGINE-1453 (amended)

The new node's value is zeroed, so that ID names register 0, the first check's register (Medium). — R2-ENGINE-1728

## Names, text fields and the shared text buffer

Every action and check node carries a 64-byte name at file +0x00 and ten 64-byte text fields at
+0x9c..+0x31b; every trigger carries a 128-byte prefix. In the 46 campaign maps of both roots all
names, all text fields and all prefixes are nonempty (longest 45, 23 and 56 bytes). — R2-ASSET-364

The loader puts the name at object+0 and the text fields at object+0x98 (High). The readers
found are two compile-failure messages of the script compiler, a check and an action, each
passing the node ID and the node pointer to the formatting call; the format string was read in
an uncommitted pass and the message sink is unread (Medium). No reader of the ten text fields
or of the trigger prefix was found; this is a census of direct accessor calls (13 sites per
root) and a displacement scan for +0x98 over `.text` whose 174 sites outside the loader region
were not classified, so it is Medium. — R2-ENGINE-1681

Cross-reference (R2-ENGINE-2154, R2-ENGINE-1681): the message sink EN `L2.06997` (RU `L2.05959`) that a failed check reaches formats its argument and logs it or sends it to chat, then returns after its calls; its body reads no node name or text field (Medium that the load goes on: its callees are unread).

Mission entry loads `mission<N>.txt` into the one global string that the dialogue lookup of the
TALK action also searches (High for the loader and the TALK body; Medium for the lookup's use of
that string), and each text load replaces that string. Which file the string holds at a given
TALK is not settled (Unknown). The 46 inn keys are in `town.txt`; the mission files carry the
section tags of R2-ENGINE-037; the key of a TALK from any other source is not enumerated.
— R2-ENGINE-1682, R2-ASSET-115

In the 46 campaign maps no script operand is a zone record by the bodies read (Medium). The
operand kinds are group, unit, player, item and one type-9 object; trigger-list accessor calls
are in the loader and the compiler only. — R2-ENGINE-1685 (amended)

The type-9 object is the structure whose type-4 id equals the value: the compiler keys each
object of its +0x24 list by DWORD+8, the type-4 id (Medium that the list is the Session
Buildings list). — R2-ENGINE-1725

## Source slots and compiled positions

The action compiler loops the ten source slots in order and sends each by its type code (node +0x74+4*slot).
Types 2, 3 and 4 store a resolved group at IR+0x60, player at +0x64 and unit at +0x5c; a second reference of the same
type goes to +0x68. Type 8 stores u16 +0x6c = low16(value + 3608) and type 9 a pointer at +0x70. Every other type code
(0, 1, 5, 6, 7) appends the value to the next scalar position pN at IR+8+4*N, N counting only those slots. Values
8000..9999 under types 2, 3 and 4 skip the arms (R2-ENGINE-1318). This is the rule R2-ENGINE-044 states for checks.
The 46 campaign maps give each ordinary ID the same type vector in every node, except action 6 (six vectors, told apart
in the installed maps by the value of slot 0: 3; 1; 15; 10; 11; 4, 5 or 14; the compiler reads type codes only) and check
word 65538 (two). English and Russian campaign maps agree. In a check, type 9 (check 21, s0=T) takes the lookup EN L2.08172
and stores the pointer at IR+0x70; the lookup is read in R2-ENGINE-1725. — R2-ENGINE-1680, R2-ASSET-363

| Kind | ID | Type codes (s0..s9) | Reference slots | Scalar slots (p0, p1, ... in slot order) | Nodes, EN campaign | Claim |
|---|---:|---|---|---|---:|---|
| action | 2 | 1,0,0,0,0,0,0,0,0,0 | none | s0-9 | 448 | R2-ASSET-363 |
| action | 3 | 1,1,0,0,0,0,0,0,0,0 | none | s0-9 | 48 | R2-ASSET-363 |
| action | 4 | 0,0,0,0,0,0,0,0,0,0 | none | s0-9 | 46 | R2-ASSET-363 |
| action | 5 | 1,0,0,0,0,0,0,0,0,0 | none | s0-9 | 81 | R2-ASSET-363 |
| action | 6 | 7,0,0,0,0,0,0,0,0,2 | s9=G | s0-8 | 8 | R2-ASSET-363 |
| action | 6 | 7,1,0,0,0,0,0,0,0,2 | s9=G | s0-8 | 1 | R2-ASSET-363 |
| action | 6 | 7,2,4,1,0,0,0,0,0,0 | s1=G s2=U | s0,3-9 | 14 | R2-ASSET-363 |
| action | 6 | 7,4,0,0,0,0,0,0,0,2 | s1=U s9=G | s0,2-8 | 1 | R2-ASSET-363 |
| action | 6 | 7,4,1,0,0,0,0,0,0,2 | s1=U s9=G | s0,2-8 | 7 | R2-ASSET-363 |
| action | 6 | 7,5,6,0,0,0,0,0,0,2 | s9=G | s0-8 | 71 | R2-ASSET-363 |
| action | 8 | 1,0,0,0,0,0,0,0,0,0 | none | s0-9 | 197 | R2-ASSET-363 |
| action | 10 | 1,1,1,0,0,0,0,0,0,0 | none | s0-9 | 60 | R2-ASSET-363 |
| action | 12 | 4,8,0,0,0,0,0,0,0,0 | s0=U s1=I | s2-9 | 8 | R2-ASSET-363 |
| action | 13 | 4,8,0,0,0,0,0,0,0,0 | s0=U s1=I | s2-9 | 21 | R2-ASSET-363 |
| action | 16 | 4,0,0,0,0,0,0,0,0,0 | s0=U | s1-9 | 20 | R2-ASSET-363 |
| action | 17 | 4,0,0,0,0,0,0,0,0,0 | s0=U | s1-9 | 2 | R2-ASSET-363 |
| action | 18 | 4,4,0,0,0,0,0,0,0,0 | s0=U s1=V | s2-9 | 2 | R2-ASSET-363 |
| action | 19 | 4,3,0,0,0,0,0,0,0,0 | s0=U s1=P | s2-9 | 10 | R2-ASSET-363 |
| action | 20 | 4,0,0,0,0,0,0,0,0,0 | s0=U | s1-9 | 7 | R2-ASSET-363 |
| action | 21 | 5,6,5,6,1,1,0,0,0,0 | none | s0-9 | 5 | R2-ASSET-363 |
| action | 22 | 2,3,0,0,0,0,0,0,0,0 | s0=G s1=P | s2-9 | 4 | R2-ASSET-363 |
| action | 23 | 3,1,0,0,0,0,0,0,0,0 | s0=P | s1-9 | 10 | R2-ASSET-363 |
| action | 24 | 5,6,4,1,1,0,0,0,0,0 | s2=U | s0-1,3-9 | 3 | R2-ASSET-363 |
| action | 25 | 1,1,5,6,5,6,5,6,0,0 | none | s0-9 | 9 | R2-ASSET-363 |
| action | 28 | 4,4,0,0,0,0,0,0,0,0 | s0=U s1=V | s2-9 | 18 | R2-ASSET-363 |
| action | 29 | 5,6,1,1,0,0,0,0,0,0 | none | s0-9 | 4 | R2-ASSET-363 |
| action | 30 | 4,1,1,0,0,0,0,0,0,0 | s0=U | s1-9 | 3 | R2-ASSET-363 |
| action | 32 | 2,0,0,0,0,0,0,0,0,0 | s0=G | s1-9 | 13 | R2-ASSET-363 |
| action | 33 | 2,0,0,0,0,0,0,0,0,0 | s0=G | s1-9 | 9 | R2-ASSET-363 |
| action | 34 | 4,1,1,0,0,0,0,0,0,0 | s0=U | s1-9 | 1 | R2-ASSET-363 |
| action | 35 | 1,1,0,0,0,0,0,0,0,0 | none | s0-9 | 4 | R2-ASSET-363 |
| action | 36 | 1,1,0,0,0,0,0,0,0,0 | none | s0-9 | 140 | R2-ASSET-363 |
| action | 38 | 8,0,0,0,0,0,0,0,0,0 | s0=I | s1-9 | 7 | R2-ASSET-363 |
| action | 39 | 2,0,0,0,0,0,0,0,0,0 | s0=G | s1-9 | 6 | R2-ASSET-363 |
| action | 65538 | 5,6,0,0,0,0,0,0,0,0 | none | s0-9 | 46 | R2-ASSET-363 |
| check | 1 | 2,0,0,0,0,0,0,0,0,0 | s0=G | s1-9 | 58 | R2-ASSET-363 |
| check | 4 | 4,1,0,0,0,0,0,0,0,0 | s0=U | s1-9 | 8 | R2-ASSET-363 |
| check | 5 | 4,0,0,0,0,0,0,0,0,0 | s0=U | s1-9 | 62 | R2-ASSET-363 |
| check | 6 | 4,4,0,0,0,0,0,0,0,0 | s0=U s1=V | s2-9 | 205 | R2-ASSET-363 |
| check | 7 | 4,5,6,0,0,0,0,0,0,0 | s0=U | s1-9 | 62 | R2-ASSET-363 |
| check | 8 | 3,0,0,0,0,0,0,0,0,0 | s0=P | s1-9 | 14 | R2-ASSET-363 |
| check | 9 | 4,0,0,0,0,0,0,0,0,0 | s0=U | s1-9 | 5 | R2-ASSET-363 |
| check | 10 | 3,3,0,0,0,0,0,0,0,0 | s0=P s1=V | s2-9 | 50 | R2-ASSET-363 |
| check | 14 | 5,6,0,0,0,0,0,0,0,0 | none | s0-9 | 1 | R2-ASSET-363 |
| check | 15 | 3,5,6,0,0,0,0,0,0,0 | s0=P | s1-9 | 46 | R2-ASSET-363 |
| check | 16 | 4,8,5,6,0,0,0,0,0,0 | s0=U s1=I | s2-9 | 5 | R2-ASSET-363 |
| check | 17 | 4,8,0,0,0,0,0,0,0,0 | s0=U s1=I | s2-9 | 37 | R2-ASSET-363 |
| check | 18 | 4,0,0,0,0,0,0,0,0,0 | s0=U | s1-9 | 1 | R2-ASSET-363 |
| check | 19 | 1,0,0,0,0,0,0,0,0,0 | none | s0-9 | 209 | R2-ASSET-363 |
| check | 21 | 9,0,0,0,0,0,0,0,0,0 | s0=T | s1-9 | 24 | R2-ASSET-363 |
| check | 23 | 1,0,0,0,0,0,0,0,0,0 | none | s0-9 | 5 | R2-ASSET-363 |
| check | 24 | 1,0,0,0,0,0,0,0,0,0 | none | s0-9 | 3 | R2-ASSET-363 |
| check | 25 | 5,6,1,0,0,0,0,0,0,0 | none | s0-9 | 24 | R2-ASSET-363 |
| check | 26 | 4,1,0,0,0,0,0,0,0,0 | s0=U | s1-9 | 3 | R2-ASSET-363 |
| check | 65538 | 1,0,0,0,0,0,0,0,0,0 | none | s0-9 | 160 | R2-ASSET-363 |
| check | 65538 | 7,0,0,0,0,0,0,0,0,0 | none | s0-9 | 4 | R2-ASSET-363 |

## Authoring a map script

The rules below are what a map editor needs to write nodes and triggers that compile as the installed maps do. Counts
are per root over the 46 campaign maps unless a loose-map count is given. — R2-ASSET-375

### Type-9 operands

Check 21 is the one installed user of type 9. Its slot value names a structure by its type-4 id (file +0x12). The
compiler keys every object of its +0x24 list by DWORD+8, which is that id, looks the value up and stores the object
at IR+0x70; check 21 then sets its register to the object's sign-extended word +0x42 (High for the bodies; Medium that
the list is the Session Buildings list). A value that names no structure of the map fails the node's compile (Medium:
one constructor after the zero fill is unread). A zero type-4 file word +0x0c clears Building +0x42 (R2-ENGINE-1288);
what +0x42 holds is Unknown. — R2-ENGINE-1725

Cross-reference (R2-ENGINE-2136, R2-ENGINE-2137): the extension words +0xa and +0xc of a 28-byte type-4 element are the building size in RU `a2server.exe` and in EN (low bytes; columns along x, rows along y).

Cross-reference (R2-ENGINE-2151): a refreshed building cell whose bit is clear takes its terrain byte from terrain `+0x5414b`, the CostCracked value (EN and RU `allods2.exe`); that read, the classifier's and the terrain build's are the only reads of the terrain tables `+0x540a6..+0x54150` a displacement census finds in EN and RU `allods2.exe` and RU `a2server.exe` (Medium that no other reader exists; the server's `+0x5414b` read lies in a routine not read).

| Measure | Count | Claim |
|---|---|---|
| Check 21 values that are type-4 ids of the same map (kinds 0x1c / 0x1d) | 24 (12 / 12); RU loose 1 (0x1d) | R2-ASSET-375 |
| Action nodes with a type-9 slot | 0 | R2-ASSET-375 |

### Action 6 selectors

Action 6 takes the selector in p0 and the group G; U, p1 and p2 follow in slot order. Selectors 6..9, 12, 13 and 16,
0 and values above 18 do nothing. Order codes are those of the player-order setters; what each order and group
programme value does in play is Medium. — R2-ENGINE-1726

| p0 | Operands | Effect | Campaign nodes | Claim |
|---:|---|---|---:|---|
| 1 | G, p1 | each member guards (order 0xb); programme 1; record +0x2d and +0x38 raised to p1, or to Session byte +0xa8b8 when p1 is 0 | 1 | R2-ENGINE-1726, R2-ASSET-375 |
| 2 | G, p1, p2 | members reset; programme 2; record cell = (p1, p2) | 0 (loose EN 2, RU 3) | R2-ENGINE-1726, R2-ASSET-375 |
| 3 | G | each member gets order 0xc; programme 3 | 8 | R2-ENGINE-1726, R2-ASSET-375 |
| 4 | G, p1, p2 | each member moves (order 1) to (p1, p2), keeping its offset from the group centre when [[G+0x44]+0x34]+0x1f is 2; programme 4; record cell = (p1, p2) | 20 | R2-ENGINE-1726, R2-ASSET-375 |
| 5 | G, p1, p2 | as 4, programme 5 | 32 | R2-ENGINE-1726, R2-ASSET-375 |
| 10 | G, U | each member attacks U (order 3) when its score for U is valid, else stops | 1 | R2-ENGINE-1726, R2-ASSET-375 |
| 11 | G, U, p1 | each member gets order 8 on U with byte p1 (3 when 0); a member equal to U stops | 7 | R2-ENGINE-1726, R2-ASSET-375 |
| 14 | G, p1, p2 | each member gets order 0xa with a path to (p1, p2) | 19 | R2-ENGINE-1726, R2-ASSET-375 |
| 15 | G, U, p1 | each member gets order 0x11 on U with byte p1 (3 when 0); a member equal to U stops | 14 | R2-ENGINE-1726, R2-ASSET-375 |
| 17 | G | programme 0x11; record cell = the first member's cell | 0 (RU loose 1) | R2-ENGINE-1726, R2-ASSET-375 |
| 18 | G, p1 | as 1, programme 0x12, default range 20 | 0 | R2-ENGINE-1726, R2-ASSET-375 |

A move target is clamped to four bytes of the map object, read as its movable bounds (Medium). — R2-ENGINE-1726

Selector 14 calls, per member, the setter of the player's patrol order (order 0xa, a two-point list of the unit's own
cell and (p1, p2)); map 60 uses it once at the first trigger scan on its lone group-2 ogre. — R2-ENGINE-4942

### Constants and registers

The compiler gives check IDs registers by a running index k over the check list in file order: a check of word 65538
and a check that compiles take register k and advance it; a check of a word above 65538 compiles nothing, advances
nothing and so shares the next check's register. Word 65538 stores its slot-0 value in its register at compile time
and reads no type code. An action of word 65538 adds value slots 0 and 1, as bytes, to a compiler collection whose
consumer is Unknown (R2-ENGINE-1683). — R2-ENGINE-1727

The installed maps use word-65538 checks as the constants of comparisons; the registers named by actions 3, 8 and check 19 lie above
every check register (their role is not read). — R2-ASSET-375

| Measure | Count | Claim |
|---|---|---|
| Word-65538 checks; slot 0 of type 1 / type 7 | 164; 160 / 4 | R2-ASSET-375 |
| Word-65538 checks named by a trigger; values | 153; 0..1229 | R2-ASSET-375 |
| Trigger rows whose right side is a word-65538 check | EN 1341, RU 1337 (every row) | R2-ASSET-375 |
| Register operand p0 of actions 3, 8 and check 19 above the map's check registers | 48, 197, 208 (registers 70..83) | R2-ASSET-375 |
| Check 19 whose p0 is an ordinary check register | 1 | R2-ASSET-375 |
| Largest number of check registers in a map | 54 | R2-ASSET-375 |
| Action nodes of word 65538 (slot types 5 and 6) | 46 | R2-ASSET-375 |

### Node and trigger fields the game reads

The type-7 loader reads the counts, each node's seven fields and each 184-byte trigger, and tests no value but the
allocation result. The compiler reads of a node are the operation word, the ID, the ten type codes and values, the
node pointer for its failure message, and for a check the word at file +0x48, which it copies to IR+0x74; no reader of
IR+0x74 is found in the listings searched (Medium). Name and text fields reach only the failure messages
(R2-ENGINE-1681); the type-0 +0x28 count is overwritten (R2-ENGINE-1324); the trigger fields are R2-ENGINE-1316. A check
that fails to compile, such as a type-9 value naming no structure, gets the failure message and register 0 and takes
no index; a trigger naming such a check reads register 0. — R2-ENGINE-1728

| Measure | Count | Claim |
|---|---|---|
| Word +0x48: action nodes 0 / check nodes 0 / check nodes 1 | 1334 / 824 / 162 | R2-ASSET-375 |
| Check / action nodes; duplicate, zero or above-5000 IDs | 986 / 1334; 0 | R2-ASSET-375 |
| Triggers; flag 0 / 1 | EN 715, RU 714; EN 130 / 585, RU 129 / 585 | R2-ASSET-375 |
| Rows by comparison code 0..5 | EN 661, 159, 96, 24, 12, 389; RU 660, 158, 95, 24, 12, 388 | R2-ASSET-375 |
| Rows naming a check ID no node has | 1 | R2-ASSET-375 |
| Triggers whose first left check ID is 0 | campaign 0; EN loose 4, RU loose 11 | R2-ASSET-375 |

### Victory and defeat

A map states its outcome with two actions. Action 4 adds one to the win counter; the result tick then sends victory
when no failure is pending (Medium as the player sees it, R2-ENGINE-624). Action 5 stores p0 as the failure reason; a
reason above 0 is sent as defeat and selects the mission's failure text (Medium, R2-ENGINE-629), and p0 = 0 stores no
defeat. Check 18 also adds one to the failure reason. An actor byte +0x13c state sends reason 2 without a script node
(Medium; its meaning is Unknown, R2-ENGINE-624), and a companion's death sends its own reason (R2-ENGINE-625).
— R2-ENGINE-1729

A map with no action 4 node has no win-counter writer that the read code reaches, so neither the client nor the server
tick sends victory; the defeat routes above remain (Medium; no original run). — R2-ENGINE-2133

| Measure | Count | Claim |
|---|---|---|
| Action 4 nodes; named by a trigger | 46; 46 | R2-ASSET-375 |
| Action 5 nodes; named by a trigger | 81; 75 | R2-ASSET-375 |
| Check 18 nodes; named by a trigger | 1; 0 | R2-ASSET-375 |

### Rectangular areas

Among the 27 check bodies per root, the script has one rectangle test (High for 26 bodies and the read part of check 27;
Medium for the rest; only checks 2 and 22 read p3, and check 22 takes a cell and two bytes): check 2 with unit U in its type-4 slot and the scalars left, top, right, bottom in
p0..p3 sets its register to 1 when U's x lies in p0..p2 and its y in p1..p3, bounds included, compared signed. x and y
are bytes +0 and +1 of U's position object (Medium that they are tile coordinates). No other read check takes four
corner scalars; action 25 writes one cell event for the single cell (p2, p3) and shapes no rectangle
(R2-ENGINE-1775). No script operand kind of the 46 campaign maps is a rectangle record (R2-ENGINE-1685), and the type-12 music
areas are a centre and a radius read by music (R2-ASSET-084); other map record kinds were not read for rectangles
(Medium). — R2-ENGINE-1730

Check 2 masks x and y to 0..255 and compares them with the four full signed dwords, so a negative p0 or p1 sets no
lower bound and a p2 or p3 of 255 or more no upper bound. — R2-ENGINE-2134

| Measure | Count | Claim |
|---|---|---|
| Nodes of checks 2, 3, 22 or 27 in the 46 campaign maps of either root and the loose `.alm` files (EN 13, RU 37); no other install archive counted | 0 | R2-ASSET-375 |
| Operations with point operands (types 5 and 6) | checks 7, 14, 15, 16, 25; actions 21, 24, 25, 29 | R2-ASSET-375 |

For a retained hero with a positive corpse-stage byte, the EN producer scales five skill XP values separately by 9/10 and refills HP and mana. — R2-ENGINE-1866

The RU a2server.exe helper tests the server mode (mode names and the return caller Medium; the arm runs only when
actor byte +0x13c is above 0): mode 0 and any unlisted value scale XP by 9/10 as in EN, mode 3 keeps XP, and in
modes 1 and 2 the helper stores skill 70 (the final skill is Unknown). — R2-ENGINE-1909

Drain Life and Stone Curse read the target's Astral word `+0xcc` and Earth word `+0xca` as signed numbers and scale by (100 - word)/100 with a signed divide that truncates toward zero; neither arm bounds the word. A negative word therefore raises the Drain Life drain above its roll before the health + 10 cap, and raises the ceiling of the Stone Curse duration draw (draw per R2-ENGINE-025, Medium) above trunc(240 x P x m / 100). The Human recompute clamps these words to 0 or above after its fold (R2-ENGINE-029); whether another writer or class leaves one negative is not read (Medium) (R2-ENGINE-2232, High / Medium; EN and RU).

Fire Arrow, Ice Missile and Diamond Dust deliver their damage through the single-target spell object, whose step calls the damage object only when the target's owner pointer `+0x14` is nonzero. A living unit with no owner therefore takes no damage from these spells; the damage object has no target-owner branch that changes the amount, in either root, and the RU resolver's owner tests change none; the EN resolver stays Medium (R2-ENGINE-753). Fire Arrow reaches this step through the projectile of R2-ENGINE-452 (the vtable slot holding RU `L2.08110` was not read), and Ice Missile and Diamond Dust ride on R2-ENGINE-452 (R2-ENGINE-2233, High / Medium; RU, and EN for the step and the damage object).

## Book and item casts, potions, school experience and kill value

A cast subtracts mana only when the caster's byte +0x4c has bit 4 set and the cast uses no item (+0x68 is 0); it then subtracts the spell's cost word +0xc from mana +0x9a. In the cast routine of the EN client, the RU client and the RU server, a caster whose byte +0x4c lacks bit 4 has no cost compared or subtracted; a caster with bit 4 and no item pays the word +0xc. That no other path charges mana for a cast is Medium: only word stores to +0x9a were censused (R2-ENGINE-2255, amending R2-ENGINE-544 and R2-ENGINE-018).

In RU, the school experience of a cast takes its cost from parameter 1 of the row the spell ID selects in the table at L2.08633, and the slot body reads no spell word +0xc. That this table is the Spells table and parameter 1 the Mana Cost column is Medium (R2-ENGINE-2256).

In RU, the bodies read of a Stone Curse cast from a staff (cast routine, point apply, Stone Curse arm, common suffix) call no award slot: the point apply's +0x70 call needs caster +0x68 = 0. The callees listed in the card are unread, and the census attributes calls to the nearest prologue, so the whole path is Medium (R2-ENGINE-2257, amending R2-ENGINE-487).

In RU, a kill pays the killer trunc(0.5 x V), where V is the victim's stored value +0x1c. For a human, Human slot +0x5c stores V = trunc(0.01 x the sum of the five school experiences). Template load, the item routines and item use call that slot; the award, a skill raise and recompute do not in the RU bodies read (Medium for completeness). Experience gained since the last call therefore does not count in V in those bodies (R2-ENGINE-2258, amending R2-ENGINE-480).

In RU, the item cast takes one unit of the bag item at the message's bag position. The arm that takes the bag item reads no item class; whether the client sends the message for an item without a castSpell first effect is unread. It casts only when the item's first Effect has tag 0x29 (castSpell). An empty Effect list or another first tag ends the arm after the take; no code in the arm puts the item back (Medium that it is lost). On the cell path, a spell whose row parameter 4 is not 2 returns the item to the bag (R2-ENGINE-2259, amending R2-ENGINE-405).

Item use reads no charge count. A potion Effect with flags 0 becomes singleuse (8). An Effect with neither bit 1 nor bit 2 in its flags, such as singleuse or charges alone, fails the entry test of attach and starts directly, once. A health Effect raises health up to the maximum, and a mana Effect raises mana up to the maximum. A drinker at health 0 or below gets the item back unchanged. No installed MagicItems or Spells row uses the charges keyword (R2-ENGINE-2260, amending R2-ENGINE-1831).

Such an Effect starts without a record, so a repeat does not renew it. Its stat delta adds again: attribute words cap at 100, and modifier bytes add unless the singleuse flag is set. No maximum is taken and the Effect is never linked, so no timer ends it; whether recompute (slot +0x58, unread) drops the added value is Medium, and no installed row reaches the case. The same-ID renewal applies only to Effects that pass the entry test (R2-ENGINE-2261, amending R2-ENGINE-1164).

Potion Medium Mana holds mana=+30 and Potion Big Mana holds mana=+100; Potion Big Healing holds health=+100. A living fighter with a mana maximum gains up to the potion's amount, capped at the maximum. Neither item use nor the mana arm tests the caster's class; the Human slot +0x40 gate of R2-ENGINE-1831 tests the mage bit only for Armor, Shield and Weapon items, and that a potion passes it is Medium (R2-ENGINE-2262, amending R2-ENGINE-1695).

Accepted operation IDs (R2-ENGINE-2284): the dispatch takes check IDs 1..27 and action IDs 1..39, each with its own case. Beyond the occurring IDs, the bodies of checks 2, 3, 11, 12, 13, 20, 22, 27 and actions 1, 7, 9, 11, 14, 15, 26, 27, 31 are read (R2-ENGINE-1450); no claim reads action 37's body (Unknown).

Check 1 and building word +0x42 (R2-ENGINE-2285): check 1 returns its group's count, which holds living and unconscious members (EN High, RU Medium; R2-ENGINE-1696). Building word +0x42 has several readers and writers that no claim ties to one kind: kinds 15 and 16 count potion charges, kinds 76 and 77 toggle it, a damage not below it removes the building's casters, check 20 counts it above 0, and action 26 stores a u16 there for the object at IR+0x70 (R2-ENGINE-1450; whether that object is a Building is not stated); it is 0 after load when type-4 word 0x0c is 0.

Text fields (R2-ENGINE-2288): the player name is 32 bytes, a node name and each of ten node texts 64 bytes, a trigger prefix 128 bytes, the map name 64 and the description 512; the 48-byte unit record has no text field. The loader reads them raw at their widths and converts no code page; in EN the map name is copied as a zero-terminated string (Medium), so 63 bytes and a zero fit. The code page is Unknown.

## Creature attack kinds 1 and 2 (additions)

A Units row of attack kind 1 puts the low bytes of min and max - min into the blow's second pair, which the resolver adds on every call with no hit test and cuts by the target word `+0xc6`, the resistance word of magic kind 2 (the water kind of Sphere 2 spells, Medium for the name). A row of kind 2 puts the negated low bytes into the magic part and leaves the magic kind 0 (the kind byte `+0xbb` is unwritten and the zero block is read in RU only, Medium), so the EN default arm adds the positive part uncut when `L2.01042` returns (unread; the RU twin is a diagnostic call under `+0x63c` = 3, R2-ENGINE-2592), with no school, resistance or absorption: min 10, max 20 gives 246..492 under those two premises. No installed Units row uses either kind. High for the EN stores and the default arm's add, Medium for the composed damage (R2-ENGINE-2920).

## Darkness on the caster's own side (additions)

A Darkness pulse on a unit of the caster's own owner attaches the Effect and writes the unit's hit memory (command `+0x54`, `+0x58`, `+0x5a`, `+0x94`, `+0x98`, `+0x9c`) and no order or target. When the owner's own relation cell has its low two bits set nothing else changes: the unit keeps its order and target, the hostility filter drops the caster as a candidate when the owner's `+0x2c` is nonzero for the group sight mark (Unknown for owner 5, R2-ENGINE-989, R2-ENGINE-990), and a Guard B member without a target and below its maximum health walks up to 10 cells away from the caster (case 4; cases 1 and 2 also walk a wounded member there under their own conditions, R2-ENGINE-844, R2-ENGINE-1491); when those bits are 0 the first pulse sets bit 0 of that cell, after which units of the same owner pass the hostility filter as candidates; whether the target scorer assigns one is not read (Medium) (R2-ENGINE-2951). In EN the posted record's destructor `L2.07827` is empty, and no body read reads a field of a posted record except slot +8 `L2.13848` of the list's vtable `L2.13851`, which passes each record to `L2.13849` (not read); the dword `0xbbec` occurs only at the nine known sites, and a reader that forms the list pointer another way, the other vtable slots and the callees of slot +8 are not read (Medium) (R2-ENGINE-2950).

## Teleport scroll in melee (additions)

In EN the item-cast arm parks a scroll's spell at unit `+0x44` and the scroll at `+0x68`; on the cell form the group method `L2.04337` gives every listed unit that holds a parked spell the order 0xe setter and every other listed unit the stand-down `L2.03312`, then clears `+0x44` (R2-ENGINE-2952). The relocation `L2.03593` that the Teleport arm calls ends, after a passed cell test, with the stand-down `L2.03312`: order 0xc at the new cell and pending kind 0; a refused cell leaves the unit untouched (R2-ENGINE-2953). So a mage in melee that uses a Teleport scroll at a cell loses its attack order at the use (order 0xe, pending kind 0) and stands with order 0xc after the arrival; command `+0xc` keeps the hostile; no body read re-arms the attack order, and a unit at order 0xc can still take a hostile through the idle planner (R2-ENGINE-1078, R2-ENGINE-1018, R2-ENGINE-1120), so whether the mage strikes again without a new order is Unknown (Medium) (R2-ENGINE-2954).

## Own weight of a placed Human (additions)

In EN a Human placed from a map is built by a constructor chain whose base runs the unit defaults, which store the own-weight word `+0x8e` = 0; the template's item arm then builds the row's weapon, shield and armour by slot index and passes each to Human slot `+0x44`; the item classes' slot `+0x38` is the equip (R2-ENGINE-2955). The Weapon vtable and the template's equipment binding read there narrow R2-ENGINE-947; the armour and shield equips are reached through their vtables' slot `+0x38`, which narrows R2-ENGINE-2719. An equip body that does not return early calls the weight helper `L2.01766` once with the item's word, which adds it to `+0x8e`; the armour equip returns before it when its slot byte is 0 or the actor test `[vt + 0x30]` gives 0, and the shield equip when its word `+0xc` is 0 (R2-ENGINE-2719); the Human equip test returns an item unused to the bag on parameter 15 (R2-ENGINE-2155); an equip that displaces an item first runs the old item's slot `+0x3c`, which subtracts its word (R2-ENGINE-1260 for the weapon). In unit code the only word stores of `+0x8e` are the defaults, the helper and one site in an unread routine; dword stores at `+0x8c` are not tied to an object (R2-ENGINE-2956). So the own weight of a placed Human whose name is not `Hero` (the template's name test; a row named with `_Hero` passes hero flag 1 and still runs the item arm, R2-ENGINE-2500) starts at 0 and grows by one helper call per admitted equipped item during the template load; no store of the worn sum was found in the census of R2-ENGINE-2956, where 69 dword stores at `+0x8c` and the routine at `L2.13852` are not classified (Medium) (R2-ENGINE-2957).

## Mana, relations, retreat, targets, cells and shields (additions)

- Maximum mana (EN recompute): when the maximum is nonzero it is rebuilt as 2·Spirit, plus k·log1.1(experience sum/5000 + 1) with k 2 for a mage and 1 otherwise, truncated, then multiplied by 1.1^Spirit/100 + 1 and truncated; a zero maximum stays and sets current mana 0; the item mana total is added after, and current mana is bounded by the maximum (R2-ENGINE-2965). The recompute is reached through slot `+0x58`; the census finds 42 indirect calls of that form (Medium: direct and register-form calls were not searched), which older claims place in the creation, equip, weight, effect, skill-raise and cheat paths (R2-ENGINE-2966).
- Relations on a direct blow: the EN blow resolver calls the hit hook with F = 0, hit or miss (R2-ENGINE-2967); between owners neutral both ways both directions turn hostile at once, and a direction whose low bits are already set, war or alliance, is left (R2-ENGINE-2968).
- Retreat against a flyer: the back-off test lists the radius-2 area list after the relation filter (R2-ENGINE-2969); a lone hostile of movement type 3 starts neither flight nor back-off, because both tests list only cell entry `+4` (R2-ENGINE-2970).
- Group target range of a caster: the selected spell's range while the caster can pay for it, else the weapon reach, when a group member holds a nonzero command byte `+0x78` (a computer-side writer of that byte is Unknown, and without one every group member uses its weapon reach); within range the distance counts as 1 (R2-ENGINE-2971).
- Cell occupants: one walking unit at entry `+4`, one flyer at `+8`, one building at `+0xc`; an instant area hits all three, a lasting area only entry `+4` (R2-ENGINE-2972).
- Shield and two-handed weapons: equipping either moves the other to the bag when the weapon's parameter 14 ("2 handed") is 2; neither equip refuses because of the opposite slot (a shield with word `+0xc` = 0 and the parameter 15 test still refuse); parameter 14 as the 2 handed column is Medium, so bows and the crossbow are never worn with a shield (R2-ENGINE-2973).

In EN a Units row of attack kind 1 or 2 draws its spread with U[0, spread] and adds it to the base; for kind 2 with magic kind 0 the default arm's string and text-line callees return no value the arm reads, so the part is added after them; the text line acts only when application `+0x5d8` is 3 (library callees Medium) (R2-ENGINE-3107; narrows R2-ENGINE-3037 and R2-ENGINE-858). In EN play, with the attackers' attack bytes and the hero's water word poked, kind-1 blows were cut by the target's water word `+0xc6`, round-half-up(b(100 - w)/100) in 11 of 11 cells with spread 0 (four of them base 1; Medium as a formula, amended below by R2-ENGINE-3474), and kind-2 blows of base 4 were not cut at water 0 to 50 (146 blows) (R2-ENGINE-3274, amending R2-ENGINE-3107).

Calls of the EN hit resolver `L2.04116` in an oracle process whose entry point never runs give the recorded kind-1 amounts in 147 of 147 blows and the kind-2 base-4 amounts in 146 of 146 (text callees substituted) (R2-ENGINE-3473). Over 5184 cells (base 0..255, water -50..200) the kind-1 cut is max(0, chop(x(100 - w)/100 + 0.75)) with x = base + draw; round-half-up fails in the 1089 cells with a nonnegative product whose fraction lies in [0.25, 0.5), so in the oracle base 10 at water 17 gives 9 (no run blow in such a cell) (R2-ENGINE-3474, amending R2-ENGINE-3274). A magic kind byte 1..5 cuts the kind-2 part by target word `+0xc4`, `+0xc6`, `+0xc8`, `+0xca` or `+0xcc` with the same formula; kind byte 0 adds it uncut (a Units row is read to leave 0, Medium, R2-ENGINE-2920) (R2-ENGINE-3475). The first pair is cut by the target byte [`+0xce` + block byte `+0x10`] (R2-ENGINE-478; `+0x10` = 0 in the grid), not by the water word (R2-ENGINE-3476). These are values in the oracle's state; off the recorded cells they are Medium for play.

## Cell events refused on blocked cells (additions)

In EN the cell-event writer that script action 25 and the type-9 map stage call drops the event when bit 0 of the cell's plane-two byte is set (R2-ENGINE-1776). The map build stores the values 1, 5 and the border value 0x1f in plane one, all with bit 0, and copies plane one to plane two (the copy routine is unread, Medium); refresh adds it for a building's blocking cells and an entry `+0x20`, and clears it for a building cell whose mask bit is clear; LOAD restores it from the saved key list (R2-ENGINE-3084). Bit 0x10, set by two area routines, is not tested by the writer (R2-ENGINE-3084). So a scripted cell event aimed at a cell whose plane-two bit 0 is set is not stored; that these cells are the ones units cannot enter is Medium (R2-ENGINE-1340, R2-ENGINE-1667). Which object stands on the cell does not matter: every nonzero type-3 value stores 5 (R2-ENGINE-5587).

The map build calls a forward memmove of 0x10000 bytes from plane one to plane two, so the cell-event refusal bit 0 starts equal in both planes at the call; the code after the call in the build and the jump-table tails of the copy routine are unread (Medium) (R2-ENGINE-3243, R2-ENGINE-1340).

## Inn records, formation byte, mana bound, attack cuts and book IDs in runs (additions)

In runs of the EN original on original-written saves (a poke is a memory write standing in for a game event and is named where it bears on the answer): the Kaarg inn list held one companion word (22) and six words outside 21..30, which each took the arm at `L2.15403`; in the second visit the Human constructor ran six times (the first visit's builds were not counted) and none of the six was serialized, and no word 23 was held (R2-ENGINE-3370, amending R2-ENGINE-3281 and R2-ENGINE-1229). The Player block's `+0x1f` read 2, 2, 1, 2 in town, after mission entry, after the lane set Formation Mode On and after the abort load (the option names are the lane's reading of the dialog, Medium), `+0x20` read 25 and the other 34 bytes 0 (R2-ENGINE-3371, amending R2-ENGINE-3092). Mana raised above the maximum by a poked cost of -1 is lowered by the recompute's store `L2.10754` at its next run (the `new` column of the `rc9a` rows is byte-reversed), and 17 casts in one launch with the unit's `+0x68` nonzero were not charged (R2-ENGINE-3372, amending R2-ENGINE-3278 and R2-ENGINE-2914). With hostile attack bytes and the hero's water word poked, the water word cut attack kind 1 after the spread was drawn (the draw's distribution is Unknown) and kind 2 of element byte 2; kind 2 of element byte 0 and kind 0 were not cut (R2-ENGINE-3373, amending R2-ENGINE-3274). An element whose ID byte was written to 40 was cast and a fault at `L2.15402` followed; the saved file written after the write, loaded, gave an element with ID 40 that was cast and a fault at `L2.13578` followed (faults read from launch logs, not committed: Medium); an element whose ID byte was written to 3 was cast and charged its own cost word, and the spell it shows is not identified; no run reaches an element of ID 40 or 3 by play (R2-ENGINE-3374, amending R2-ENGINE-3245, R2-ENGINE-3280 and R2-ENGINE-3086).

A hired knight's first and second equips (a shield, a Long Bow) each read parameter 14 = 2 of the weapon in hand and the other item left the hands; after the third equip the hands and the bag are in the lane's notes only (Medium; R2-ENGINE-3375, amending R2-ENGINE-3200 and R2-ENGINE-2973). A potion Effect poked to tag 2 with value -5 lowered Body and its modifier byte by 5 for less than 82 s, and a potion whose list count was poked to 0 changed neither (R2-ENGINE-3376, amending R2-ENGINE-3046). With Agility poked to 1, a step with vector (-1, 0) ran its counter `+0xac` from 1 to 255 and cleared, while a walk record read at a zero-vector step re-planned every 33 actor steps until the next order; no committed row shows the hero's cell (R2-ENGINE-3377, amending R2-ENGINE-3275 and R2-ENGINE-3106). After LOAD a walk record read at a zero-vector step equalled the at-save read in nine fields and four `+0x1c8` list entries; the `+0x1e4` list is rebuilt at each re-plan (R2-ENGINE-3378, amending R2-ENGINE-3279). Both addresses where a cast of a written ID 40 faulted lie on the path of ordinary cost-10 casts, 0.25 s apart, nine of ten logged casts before any poke (R2-ENGINE-3379, amending R2-ENGINE-3374 and R2-ENGINE-2807).

## Book element IDs, step cells, death at health 0 and teach scrolls in runs (additions, second set)

In runs of the EN original on original-written saves with memory writes: an element whose ID byte was poked to 3 was
cast on the target its own row picks and attached an Effect object of ID word 3, and an element of ID 16 poked to ID 21
was cast at hostiles (R2-ENGINE-3490, amending R2-ENGINE-3374 and R2-ENGINE-3245). `L2.15402` reads a dword through the
record that the table at L2.05912 gives for the cast ID and `L2.13578` a dword of the element's row (R2-ENGINE-3491,
amending R2-ENGINE-3379); the process ended at `L2.15410` after an ID byte was poked to 40. With the Agility poked to 1 a
click left the step counter at 1 of 256 for 56 s (the zero-vector state of R2-ENGINE-3106); at speed word 15 a one-cell
step changed the cell byte between counter 9 and 10 of 19 (R2-ENGINE-3492, amending R2-ENGINE-3377). A health word
poked to 0 ran no death in the 10 s before a cast reached it (R2-ENGINE-3493, amending R2-ENGINE-3206). A bag scroll
poked to a teach first Effect ran no item use when dropped on the mage's portrait (R2-ENGINE-3494, amending
R2-ENGINE-3112).

## Session counters, waypoint stage, map-build gate, counter +0xc710, withdraw message byte and Units word +0xe

- The EN server constructor stores Session `+0` = `+4` = 0; LOAD reads both from the save (a new server is Medium,
  R2-ENGINE-3090), so the world-pass and health phases continue from the saved values on that route (R2-ENGINE-3645;
  amends R2-ENGINE-1205 and R2-ENGINE-1209).
- EN displacement scan of `+0xbdea`..`+0xbdfd` (the census of R2-ENGINE-2194): session init and the unreferenced
  `L2.03210` have displacement stores of the stage byte `+0xbded` (a block copy and a pointer store without that
  displacement are not excluded); init and the order-0x18 planner store `+0xbdfc`. The setters of orders 0x18 and 0x19
  have no direct or dword reference in EN (Medium); whether a scene, a map record or a save gives a unit order 0x18 or
  0x19 is not read (Unknown) (R2-ENGINE-3646; amends R2-ENGINE-1896).
- Server `+0x174` is the constructor's 0 at a creator-built start, so the map-build gate skips no row there (Medium);
  LOAD restores the saved value (R2-ENGINE-3648; amends R2-ENGINE-2283 and R2-SESSION-068).
- Session `+0xc710`: base-register operands occur in three instructions per image, its only reader is its own increment;
  absolute, index and block-copy forms are not covered (Medium) (R2-ENGINE-3647).
- Byte `+4` of the type 0x46 withdraw message has no writer in the sender or the EN transport body; its value at receipt
  stays Unknown (R2-ENGINE-3649; amends R2-ENGINE-2026).
- The EN Units template loader clears word `+0xe` and fills the unit from the first matching row through the stat reader
  `L2.02669` (R2-ENGINE-777; R2-ENGINE-3650).

Unit class 0x18 is typeID 24 of 15 Humans rows. The order 0x18 planner counts such a unit when it has found a target; the unit pointer it keeps has no reader (R2-ENGINE-5643, amending R2-ENGINE-1896; Medium).

## Grid hit test, range call for 0, script player key, book getter and swing start on a Building (additions)

- The EN grid hit test (slot `+0x8c` of six grid tables; the RU body is equal) returns, for the first cell i in row-major
  order whose rectangle holds the point less the view origin (`PtInRect`), i plus the scroll base, when that sum is not
  above list size - 1 and the entry's word `+6` is not 0xffff; otherwise -1. The 80 by 80 size is read in two EN
  builders; which table is the shop page's pack grid is Medium (R2-ENGINE-3765; amends R2-ENGINE-2338).
- The EN range helper returns 0 for an argument of 0 without calling the generator, as R2-ENGINE-959 states, and the RU
  helper is equal; a death pick over one entry then draws nothing (Medium, composed); the sort keys and the stack test stay
  as read before (R2-ENGINE-3766; confirms R2-ENGINE-959; the formula of R2-ENGINE-1150 holds unchanged).
- The EN script compile resolves a type-3 value v to the Player whose `+8` equals v, for the first owner element read;
  none of its four direct EN calls is a type 9..12 arm; the RU calls and indirect calls are unread (Medium)
  (R2-ENGINE-3767; amends R2-ENGINE-1680 and R2-ENGINE-3530).
- The book getter indexes the book by spell id; order 8 (Defend) asks it for id 0x18 and casts when the cost is at most
  the defender's mana; a mage following at 2 cells up to its distance reaches the idle heal choice (R2-ENGINE-5796); an escort is Unknown (R2-ENGINE-3768).
- The EN actor-step arm calls the strike check for a state-3 target with no class test in the arm: the attacker's
  Invisibility counter is set only when the target `+0x14` is nonzero and the attacker passes its tests and the id-12 mask,
  and an ownerless Building exits first; whether an attack order on a Building reaches state 3 is Medium
  (R2-ENGINE-3769; amends R2-ENGINE-2919).

## Trap cell of map 53 and other divergence answers (additions)

- The one action-25 node of `53.alm` (144 x 144, one file in both roots) writes its event on cell (15, 121). That cell is outside the 8-cell ring, its type-1 bit 0x2000 and 0x200 tests are clear, its type-3 byte is 0 and its tile class is 5, and no type-4 element lies within 8 cells, so the build's stores skip it and plane-two bit 0 is clear after the build (Medium: R2-ENGINE-3243 leaves the code after the copy unread and R2-ENGINE-1214 leaves 4 terrain routines unread); that it is still clear when the trigger fires is also Medium (R2-ENGINE-3705).

- A hire that joins the owner list is placed by party placement when the join flag is set (Medium for a campaign hire; the flag in a campaign is unread); Fire is from older claims (R2-ENGINE-3706).

- Command words +0x40 and +0x44 are written through +0x1c4 in 19 EN stores: the class table at template load, the two withdraw-message setters (v = 0, 10 or 30) and the map arm that halves +0x44; the stat reader fills both through a cursor call; no order setter is among them (EN setters unread; Medium) (R2-ENGINE-3707).

- Session +0x74: the creator is called with 2 at both campaign starts, 0 at host start and restart, and app +0x5d8 at one more site; init's store +0x74 = (mode < 2) and the map build's (type-0 dword 0x84 > 1) are older claims' (Medium); the callers of L2.00283 are unread (R2-ENGINE-3708).

- A unit raised by Animate Dead: the arm tail stores no timer, caster field or summon key (the calls are unread); the Unit class award slots +0x68 and +0x6c return at once, so a creature's kill of it pays no experience (Medium); of 27 calls through [reg+0x64], 3 are classified; the victory transition detaches it by class (older claims) (R2-ENGINE-3709).

- A building caster leaves the caster list (Session +0x7c, +0x10) by the structure resolver (a blow or Blizzard on its building) or, among the direct calls found, when the whole list is drained: the victory world clear, and L2.15974 (whose callers are shutdown and the container destructor by registry name); its built Unit casts at most once, with mana 0 and no cooldown (R2-ENGINE-1561, 1740, 1562; Medium) (R2-ENGINE-3711).

- The executor step arm sets +9 = 0 and state 0 only when L2.00491 reports the position idle; the common tail returns at once unless the empty-route flag +0x98 is set, then acts on the order in +0x50; a new order is stored by its setter (Medium), and the step arm runs on until the advance routines store 0x80 in the offset bytes (R2-ENGINE-3713).

- The cast message 0x86 carries the caster id (type 0x8b with its cell in place of the id when the caster has class word 0), the spell ID 2n+8, the target id and the delay, and no power; a computer mage draws among the book slots 1..28 that its mana pays, with flag +0xa clear (uniform at divisor 0x8000, Medium) (R2-ENGINE-3714).

## Session tick phases, Guard B arm in EN, walk driver, resolver presence test and RU chat names (additions)

- The EN session tick runs the turn routine, and so the script tick, when its counter is 6 mod 16 at entry, and the
  result chain for each Player after storing a counter of 15 mod 16: the two are not in one call of this tick, the
  result tick eight ticks after the script tick; that no other caller runs them is Medium (R2-ENGINE-3832; amends
  R2-ENGINE-624 and R2-ENGINE-627). On map 10, after unit 32 reaches state 0x10, the next script tick adds 1 and the
  result tick eight ticks later sends reason 1, a cycle later reason 2; a death after a cycle's script tick adds one
  cycle with no send (Medium, composed; R2-ENGINE-3833; amends R2-ENGINE-627 and R2-ENGINE-631).
- The EN Guard B arm walks a stamped member to word `+0x9c` while the stamp distance is below 0x1e (hurt) or 0xa, before
  the attack case; its calls are 16 ticks apart for one member (R2-ENGINE-3831; amends R2-ENGINE-3585 and
  R2-ENGINE-828). The EN grid accessor paired with RU `L2.05180` and the range byte store nothing into the command
  (R2-ENGINE-3830).
- The EN walk driver's own instructions read no occupant kind before it calls the step (its callees unread); a flier
  walked by this driver reaches the event-23 centre branch (Medium); only kinds 1 and 2 store command `+0xb0` at entry
  (R2-ENGINE-3834; amends R2-ENGINE-1778).
- In the EN resolver a zero sum of block bytes `+0x13` and `+0x14` skips the magic part; entry also needs the roll or
  the physical flag; kind bytes 0 and 6..255 take the default arm (R2-ENGINE-3835; amends R2-ENGINE-3475 and
  R2-ENGINE-2920). 99 EN writes can overlap unit byte `+0x4c` (33 indirect calls at 0x4c are not writes); beyond the
  four bit-0x08 stores of R2-ENGINE-1920 they are not classified (Medium; R2-ENGINE-3836; amends R2-ENGINE-1122).
- RU `L2.16442`, through the registry pair with the EN `#create` resolver, matches an item name in three tables, then
  the item entry table, from the last entry down to index 1 (R2-ENGINE-3837; amends R2-ENGINE-781); the RU name compare
  is R2-ENGINE-781's byte compare (Medium). RU `L2.05721`, the pair of the EN `#summon` builder, keeps a Unit by name
  when its word `+0xe` is nonzero, else a Human; RU byte `+0x13c` has the EN value set 0 to 5; 30 E8 rel32 byte matches
  reach the RU fog word-buffer accessor (R2-ENGINE-3838).

## Unfilled action slots (additions)

The compiled action array's new records have operation word 0, so a Pointer whose slot no node filled (earlier nodes
failed) runs operation 0, which takes the Bad instant arm, when the array is fresh (Medium that the array is fresh); a
failed node's parameter writes stay in the first unfilled slot; an array reused at a size not below the
node count keeps the record an earlier compile left (R2-ENGINE-4131; Medium that the array is fresh at mission start).

## Editor readings of script operations and map contents

Checks 3, 6, 7, 15 and 16 measure the Chebyshev distance max(|dx|, |dy|) of two byte cells in EN and RU (255 for dead:
state +0x54 = 16); RU checks 6, 7, 15 and 16 rest on masked pairs (Medium). Check 27 needs both fraction bytes at 0x80,
read as a unit on the centre of the cell, and compares x and y on the low byte (Medium) (R2-ENGINE-4150, which amends
R2-ENGINE-2562, R2-ENGINE-2175 and R2-ENGINE-2194). When a unit's byte +8 is 5 from the attack planner `L2.03461`
(called by the order-3 stubs and other callers), its +0xc is the attack target and check 9 returns dword +8 of that
target, a unit's map id (High in EN, Medium in RU; Medium for other writers of 5) (R2-ENGINE-4151, which amends
R2-ENGINE-1315 and R2-ENGINE-1923). Check 14 is 1 when a ground sack lies on the cell (Medium) (R2-ENGINE-4152). Order
0x11 approaches its target above the range byte, steps to the away cell below distance 2 and runs the idle planner
between; order 0xc runs the idle planner (R2-ENGINE-4153, which amends R2-ENGINE-1923); the RU callees, the second
argument as U, the idle planner's effect and the programme 4 and 5 effects are Medium. Action 38 walks the global actor
collection's list: in an EN map load the units of each Player list whose byte +0x4c lacks bit 8; RU load and other
appenders unread (Medium) (R2-ENGINE-4154, which amends R2-ENGINE-1747). Building word +0x42 (also written by the
Outpost respawn), action 1's counters (no reader found in the forms searched, Medium), action 7's formation mode (EN
values) and action 31's Outpost countdown are named in R2-ENGINE-4155; the unit record's name, speaker, gold and drop
fields have no reader found (Medium), map talk by instant 2 and the EN one-map party are composed in R2-ENGINE-4156.

## Script triggers, trace, purse, actions 2, 27 and 29, and price wrap (additions)

Trigger compile: the latch-skip flag is stored only inside a complete condition row, so a trigger whose first left ID
is nonzero and which has no complete row compiles with an empty condition list and flag 0; it passes and runs its
actions on every runner call (once per script tick: Medium) (R2-ENGINE-4292, amending R2-ENGINE-1316 and
R2-ENGINE-893). The trace line goes out only for a trigger with a nonzero compiled flag and carries the trigger index
and the dwords +0xc of its condition and action lists (R2-ENGINE-4293, amending R2-ENGINE-3085; Medium that +0xc is
the count).

Checks: the RU `a2server.exe` check switch and its 27 bodies equal the RU client's under the address mask, so no check
in either image tests that a unit left a recorded cell (R2-ENGINE-4291, amending R2-ENGINE-2563; Medium for the
negative).

Purse: Player +0x3c is a dword that the EN shop buy and hand gold drop compare signed. Action 23 adds its amount with a
32-bit add and no compare, so a take beyond the purse leaves it negative (R2-ENGINE-4294). A sale credit adds the low
dword of the truncated q x P x 0.5 + 0.5 with no compare, so a purse carried past 2^31 - 1 wraps negative
(R2-ENGINE-4298, amending R2-ENGINE-267). The EN hand gold drop anchors on the head unit of the sender Player's unit
list with no state or off-map test; an empty list drops nothing and keeps the purse (R2-ENGINE-4290, amending
R2-ENGINE-2981; EN only; Medium for when a dead unit leaves the list and for the owner's list after a unit leaves the
map).

Actions: action 2 sends one event record with key 0, which the EN queue applies to every element of its list (Medium
that they are the players; RU queue unread) (R2-ENGINE-4295). Action 29 sets the time word of every one of the six
slots (as effect layers: Medium) whose word +0xc equals p2, with no stop after the first (R2-ENGINE-4296, amending
R2-ENGINE-1749). Action 27 tests neither state +0x54 nor the off-map bit in the bodies read (callees unread: Medium);
an accepted move ends in the stand-down, which sets +0x54 to 0 and order 0xc, and a unit whose owner +0x2c is nonzero
then gets Guard 0xb (R2-ENGINE-4297, amending R2-ENGINE-1700).

Prices: the enchantment surcharge is narrowed to its low 32 bits and added in 32 bits before the signed cap at
19999999, so a total past 2^31 - 1 wraps and a wrapped negative total stays below the cap (R2-ENGINE-4299, amending
R2-ENGINE-2336 and R2-ENGINE-1366).

## Diplomacy rows, message 0x45 gates, action 27 callees and trace flags (additions)

The EN client sets bit 0 of a Player's `+0x34` from bit 0 of byte `+0xd` of each 0x96 record about that Player and
clears it otherwise (RU client arm unread). Every 0x96 sender read (the EN join, the EN per-Player sender and the RU
`a2server.exe` sender) writes that bit as the server Player's `+0x2c` != 0, so for the senders read the diplomacy page
lists the Players the server holds with `+0x2c` = 0 (census Medium, R2-ENGINE-4485, amending R2-ENGINE-4440 and
R2-ENGINE-3117). By composition, if the server `+0x2c` of the local Player is 0 when the 0x96 about it is sent, its
own row is listed, as for entry 1 of a single-player map; the join/builder order and a network Player's `+0x2c` are
unread (Medium / Unknown, R2-ENGINE-4486). The row append `L2.18653` has no test that drops a row (R2-ENGINE-4487).

The RU dedicated-server arm of message 0x45 acts only while the session object `[L2.09920]` is set and `[L2.01089]`
is 0 or 3 (cooperative and arena by R2-ENGINE-4270, Medium); for the values 1 and 2 of the gametype dword it stores
nothing (names Medium, R2-ENGINE-4270). Otherwise it stores as the EN arm does (R2-ENGINE-4488, amending
R2-ENGINE-4441). In EN, in the windows read the dispatcher tests only byte `+4` below 1 and the type bound before the
arm (no EN game-type dword is identified; callees unread), and the 0x43c case calls the row builder only when the
application value `+0x404` equals 1 (three other builder callers unread, R2-ENGINE-4489).

The 14 callees of action 27's move path that were unread, and the routines read with them, hold no operand of
displacement 0x54, 0x4c, 0x14 or 0x2c in the 18 windows read (R2-ENGINE-4490, amending R2-ENGINE-4297). A fallen, an
off-map or a computer-owned unit is refused by none of the 18 windows read; whether an unread callee, a vtable slot
target or the `[arg+0x5c]` preparation refuses it is Unknown (R2-ENGINE-4491).

The turn-tracing dword `+0` of the block at `[[L2.00805]+0x170]` (EN; names Medium, Alt+D by R2-ENGINE-304) is tested
by the turn routine, which then sends one formatted line per call of the turn routine, and by the Bad-instant arm,
which then sends its line (R2-ENGINE-4492, amending R2-ENGINE-058, R2-ENGINE-2090 and R2-SESSION-561); the
script-tracing dword `+4` (Alt+T) gates the trigger and action lines. The trigger line's two numbers after the index
are the `+0xc` counts of the condition and action lists, which rise by 1 per appended record (Medium for constructor
value and removals, R2-ENGINE-4493, amending R2-ENGINE-4293). Its format is a C string in the `.data` section of
`allods2.exe` (EN `L2.14594`, RU `L2.18794`, equal in both roots), not a resource row (R2-ENGINE-4494).

## Stone Curse from a staff: application and awards (additions)

A Stone Curse cast is applied by the PointEffect step (EN `L2.03442`, RU `L2.08110`): it calls the Effect's slot
`+0x3c`, which is the attach by the Effect table (EN `L2.00481`, RU `L2.00480`; R2-ENGINE-4500, amending
R2-ENGINE-4135). For spell id 18 the attach's slot `+0x40` passes the ids 6, 0xf and 0xe and calls the tag dispatch.
In the bodies read and walked by direct calls from the cast routine, the arm, the suffix and the application, a cast
from a staff calls no award routine: the only award call on the path is the cast award (Human slot `+0x70`) in the
apply head, which runs only when caster `+0x68` is 0, and a staff cast sets `+0x68` by the actor arm (R2-ENGINE-1138,
Medium for EN; R2-ENGINE-4500, amending R2-ENGINE-2257; Medium, indirect calls not followed there;
executed with them in both programs the chain reaches no award, R2-ENGINE-7953). A book cast (`+0x68` = 0)
calls that award when the first gate holds, for a caster with `+0x4c` bit 2 (R2-ENGINE-2256, read in RU; the EN slot
body was not read in R2-ENGINE-4500): trunc(40 x 0.5 + 0.5) = 20 offered to the Sphere 4 skill before the Mind scale,
the off-main cut and the cap.

A staff cast and a book cast leave the same kill mark: the step stores victim `+0x40` = caster and byte `+0x48` = 18
when the caster test passes, so a later kill read from that mark offers a mage trunc(V x 0.5) to row 18's Sphere skill
(Medium: later hits rewrite the mark; R2-ENGINE-4501). The award routines have no call or jump reference, only their
table dwords, and the `+0x68` calls of the record send (EN `L2.13446`, RU `L2.09436`) use the table of the object at `+0x5b4`
(RU `+0x5c4`), the table of an object whose class is not read (Medium: the call form and R2-ENGINE-2461's constant
compares read an interface; R2-ENGINE-4502, amending R2-ENGINE-1158 and R2-ENGINE-2461).

- Second game (EN): the death of a unit comes only at health -10 or less, where the award passes over owner and ally; so the kill of a companion or an ally pays the one noted last on him, that of a summoned creature nobody (R2-ENGINE-1158, High for this point).

## Outpost map action events and index tests (additions)

An Outpost runs its configured map action at two sites only by the direct-call and dword scans (Medium: a computed call is not excluded): at the end of the type-10 group function that builds it,
and after the member loop of each respawn. Each site calls the executor with `+0xb8` only when `+0xb8` >= 0
(`cmp`, `jl`). With e2 flag 1 set (mask dword 1 at EN `L2.02492`), `+0xb8` is the count of the first e3 list entries whose object has
dword `+0x40` below 0x10002 (unsigned i < e3, signed `+0x40` < 0x10002); it is not negative when the loop ends, so the
action runs, and an e3 above the list length is Unknown (no null test on the next pointer); without flag 1 it is -1 and
the action does not run. The EN executor head (first 256 instructions) and the fetch test nothing more: index i selects compiled record i with no bound test
(R2-ENGINE-4503, amending R2-ENGINE-510, R2-ENGINE-1670 and R2-ASSET-120). The executor's other two direct callers pass
dword `+0x6c` of another object and a trigger value, not an Outpost's `+0xb8`.

The action therefore runs once per Outpost at the map build and once per respawn call, however many members the respawn
places. A respawn that places no member leaves `+0xc0` and the countdown unchanged, so the next container pass can run
the respawn and the action again until a member is placed (Medium). A loaded Outpost has `+0xb8` = -1 and no
transferred field, so neither site runs the action after a load (Medium; R2-ENGINE-4504).

In the 46 campaign maps of each root 76 triggers name an action of operation 6; 19 compare equal constants and
pass at the first evaluation (Medium), 57 test runtime checks. Action 37 is the runner's default arm
(R2-ENGINE-5105, High / Medium / Unknown; amends R2-ENGINE-2284).
Second-game saves set 3 (EN, RU): the client twins of the detector (EN `L2.03210`, RU `L2.03286`) have no call, jump, short branch or stored address in their
images, so no path that raises the counter through them was found (R2-ENGINE-5343, amending R2-ENGINE-628 and R2-ENGINE-2131).

Check 5 returns 0 when the unit's state word +0x54 is 0x10 and 1 otherwise; it reads no health. A unit at health exactly 0
reaches that state in the actor step only at the end of the felled countdown, and only when its kind byte +0x4a is above 1; the
summon limit kills at any health (R2-ENGINE-5431, High / Medium). The win counter that action 4 raises is not the Hall of Fame multiplier (R2-ENGINE-5432).

Trigger bytes 0..127 (the prefix) have no reader in the code found: the compiler starts at byte 128. In all 715 EN and 714 RU
triggers of `scenario.res` the name ends before byte 64 and bytes 64..127 are nonzero, read as leftovers (Medium)
(R2-ENGINE-5437, High / Medium).

Failure reasons past a mission's texts: the text list has room for 1, 5 or 9 entries. On map 96 reason 5 reads the fourth place of
three, a slot no code wrote; what the page shows is Unknown, and empty when the slot holds 0 (R2-ENGINE-5435, High / Medium /
Unknown; amends R2-ENGINE-629).

An action number whose node was not built is appended to the trigger as subscript 0, the first built action (R2-ENGINE-5702, High).

- Second game: item casts and creature casts reach the client through record 0x86 and its caster arm, but for a fighter who casts from his held weapon, row 11, class word 0 and, for a spell that does not fly, a caster without a data row (R2-ENGINE-5775, High / Medium, amending R2-ENGINE-2807, R2-ENGINE-929).

- Second game: a mage following (order 0x11) at 2 cells up to its distance, and a player's idle mage, with or without a staff, reach the same idle heal choice when no enemy is a candidate: himself first, then the ally with the least share of health below 1.0 (R2-ENGINE-5796, High / Medium, amending R2-ENGINE-3768).
- Second game: a script reference 10002 or 10003 is resolved once, at the map build. When the companion is absent, a check that names him is not made and its triggers read register 0, and an action is dropped and its trigger runs action 0 (Medium) (R2-ENGINE-5801, High / Medium, amending R2-ENGINE-107).
- Second game: the installed maps place four units at health 0, all of kind 1: unit 7 on map 101, units 46 and 47 on map 30 and unit 44 on map 50; checks 5 and 6 name unit 7 only (Medium: the two persons' kind) (R2-ENGINE-5806, High / Medium, amending R2-ENGINE-5703).
- Second game: the action-25 cells of maps 93 to 96 lie under Teleport Pads whose blocking mask is 0, so the event writer accepts them (Medium: by reading) (R2-ENGINE-5807, High / Medium, amending R2-ENGINE-4852).
- Second game: LOAD resolves script references by the same compiler as the build; a unit number below 10001 finds a body in the corpse list and, by the owner's list, a unit off the map (Medium), a companion name finds no body, and for a unit that is gone the check or action is dropped (R2-ENGINE-5903, High / Medium, amending R2-ENGINE-5801).
- Second game: the ten area entries at Session +0xc554 are never filled or tested, and no map record leads to them (Medium); in the test itself both the box edge and the exact radius are outside (R2-ENGINE-6034, High / Medium).
- Second game: the script tables by player, group and unit number serve only `World\Mission\scr_*.reg`, whose loader has no caller (Medium). A map's script resolves by the map's own IDs, so more than 256 groups or units meets no limit there (R2-ENGINE-6035, High / Medium, amending R2-ENGINE-2113). In EN, all three lookups compare the full key after using a four-bit right shift for the bucket.
- Second game: the routine listing script actions of operation 0x25 as words has no caller (Medium), so no list gets them; the runner reports a bad instant and goes on (R2-ENGINE-6036, High / Medium).

## Shop, square and inn rooms (additions, set 5)

- ROM2 (EN; RU equal but for offsets) a shortened strip shows its last full view at once, no empty cell after the last item while the list fills it (Medium that no path skips the clamp). Place is per unit; a new shelf category starts at 0. (R2-ENGINE-6080, High / Medium)
- Second game: a body past the last decay stage keeps its object. Script item actions and checks still reach its bag; Summon and the spell 22 arm reuse the first such body and delete what it holds (EN; other readers: Medium) (R2-ENGINE-6181, High / Medium).
- Second game: the script has no compiled limit for the pass count: a constant is stored as a whole dword and compared signed. Of the script operands censused, only check 19 with p = 999 reaches the count, and no campaign map uses it (R2-ENGINE-6184, High / Medium).
- Second game: in a run of the EN original mission 96 failed by reason 5 shows the title, an empty body and the two buttons, on two starts of the mission (R2-ENGINE-5939, High / Medium, amending R2-ENGINE-5435 and R2-ENGINE-629).
- Second game: on the failure page reasons 1 and 0 read 4 and 8 bytes before the text array, memory outside the array; one above the last entry reads an unfilled slot of the array's own block. No mission text stands there for them (value: Unknown) (R2-ENGINE-6264, High / Unknown, amending R2-ENGINE-5435, R2-ENGINE-629 and R2-ENGINE-631).
- Second game: owner byte +0x42 sends only loss reason 0, right after a 2, so it never opens the page. Check 18 runs without a trigger and sends its count: on map 10 a 1, one cycle later a 2, then none (Medium for play) (R2-ENGINE-6267, High / Medium, amending R2-ENGINE-627, R2-ENGINE-631 and R2-ENGINE-3833).
- Second game: cell event 23: a flier tries once at each arrival at the cell's centre and stores no word. A ground unit tries at the centre and once more from command +0xb0; the word is then 0, moved or not. A SAVE between entry and centre keeps the word and LOAD brings it back (R2-ENGINE-6291, High / Medium, amending R2-ENGINE-3834).
- Second game: a party member whom a script took off the map returns to town with the rest and keeps bit 0x08 of byte +0x4c in the town save. Neither the victory routine nor the party placement of the next mission clears it (no such town save was found: Medium) (R2-ENGINE-6297, High / Medium, amending R2-ENGINE-1920).
- Second game: the power word of a script's cast is kept as 16 bits and read signed: 1 to 255 stands, 256 to 32767 counts as 255, 0 and 32768 to 65535 as 0 (action 21 takes a word of 0 as 99). Stone Curse with power 0 lasts 0 and is not laid, so units 21 and 22 of map 96 get none (EN) (R2-ENGINE-6447, High, amending R2-ENGINE-1742 and R2-ENGINE-6295).
- Second game: the spell book keeps its picked spell into the next mission and the next game of the same run; the right button clears it and a LOAD sets the saved one. The pack strip's first cell is kept per unit; the documents page opens at its first page (R2-ENGINE-6553, High / Medium).
- Second game: the growing lists of the client have no limit but memory; by default they grow by an eighth of the count, 4 to 1024 entries. Refused memory raises an exception. Reads and plain stores test no number; only the growing store lengthens the list (R2-ENGINE-6559, High / Medium). In EN, the four-byte and eight-byte growth paths both zero new entries.

- Second game: closing the program inside a town writes famehall.dat and the settings, log lines only in the server-only mode, and makes no save and no character file (Medium: indirect calls were not followed); goods on the deal table or in the hand, a typed text and all since the last save are lost (R2-ENGINE-6732, High / Medium).
RU Valley2 trigger 0 requests one Stone Curse on 556 and increments register 74. Repetition is blocked while check 1 stays zero. Trigger 1 can reset the register when both checks are nonzero. (R2-ASSET-379)

- Second game: the objectives window draws an open row grey, a completed one white and a failed one red (R2-ENGINE-889, High).
- Second game (EN; RU but the client record arm): a turn sends one record with the final heading and the number of steps; the client eases the picture, and a spell keeps the direction reached (R2-ENGINE-7151, R2-ENGINE-929, High).

## State across actions and saves

- EN (High) Saved latch bytes follow compiler indices. After successful compilation an inserted one-shot inherits its index's latch and the displaced original can fire again. (R2-ENGINE-6126)
- EN (Medium) For a resolved corpse check 27 returns 1 at the matching centre. Check 7 gives distance and check 6 gives 255 for state 16. (R2-ENGINE-5903)
- EN (Medium) Action 27 can move a still bound corpse or removed unit without restoring HP or clearing removal. On success state 0 and order 12 precede possible Guard 11 for nonzero owner +0x2c. This holds for a save before further ticks; that the unit is written to the save, and keeps state 0 through L2.00263, is not shown. (R2-ENGINE-4297, R2-ENGINE-4490, R2-ENGINE-4491)
- EN (High) Normal campaign LOAD restores the saved win count before the result check. The live-script shortcut is bypassed. (R2-ENGINE-2130)
- Second game, mission 74: the talk with the shaman begins by itself for each hero within 4 cells of him once he is the last of his side. Talks begun in one script tick all raise register 70. The EN map wins at 1 or more, the RU map at exactly 1, so after two or three talks in one tick the RU mission has neither win nor failure by its script. A talk begun makes later ones impossible in both (R2-ENGINE-7951, Medium for play).

## Static cases and limits


- EN mission 60 orders a patrol. Guard diversion and early advance prevent an unconditional arrival or period prediction. (Medium, R2-ENGINE-4942).

- EN ordinary campaign entry places the party before either distance latch, assuming timely local join and successful placement near the drop. (Medium, R2-ASSET-682).

- Second game: of two item slots in one action or check the last is used (EN) (R2-ENGINE-1680, High).
- Second game: a group's order is written into the command block of a dying member too, but his order word is set back to 0 at each step and is saved as 0 (R2-ENGINE-1696, High).
- Second game: a sloped ground cell stretches the 32 pattern rows over the height of each of its 32 columns and runs the light evenly from the top edge to the bottom edge (R2-ENGINE-7426, R2-ENGINE-996, R2-ENGINE-6416, High).
- Second game: no poison heals with the installed tables, as protection from water is at most 100 (other writers: Medium); a heal gives a fallen man order 0xc (R2-ENGINE-7519, R2-ENGINE-1696, High / Medium).
- Second game: of two building slots in one script action or check the last is kept (R2-ENGINE-1680, High).
- Second game: a unit is drawn in shade row 3 by day and row 8 by night, less where a light falls on its cell, and row 0 under the pointer; the kind's palette number falls back to that of its parent kind, else 0 (R2-ENGINE-7568, R2-ENGINE-956, R2-ENGINE-957, R2-ENGINE-996, R2-ENGINE-5310, High; R2-ENGINE-7568, partially retracted on what sets the row).
- Second game: in the 25 saves that the original wrote in its own play a fallen member has order 0 and may keep a prepared order (1 or 11) (R2-ENGINE-7519, High).

- Second game: seen in play, a save made between the edge and the centre of an event cell keeps the word +0xb0, and the move goes on after LOAD (EN) (R2-ENGINE-6291, Medium).
- Second game: seen in play in mission 53, cell (15, 121) moves a ground unit and a flier to (13, 22) without message or change of the view; a unit standing on (13, 22) stops ground units, not a flier (EN) (R2-ENGINE-1778, Medium).
- Second game: seen in play, a mage ordered to cast at a unit keeps order, target and spell when the target leaves by Teleport out of sight, and walks to its new cell (EN) (R2-ENGINE-1923, Medium).
- Second game, seen in play: a petrified hero takes his greys from shared palette entry 16, row 3 by day and row 4 at dusk (the curse laid on himself by a memory write; no input does that) (R2-ENGINE-5310, Medium).
- Second game, seen in play: shade row 3 by day, row 4 at dusk, row 0 under the pointer (the curse laid on himself by a memory write; no input does that) (R2-ENGINE-7568, Medium, partially retracted on what sets the row).
- Second game: a failure page whose text address cannot be read has an empty body; the program does not fault (R2-ENGINE-5435, High for the length call, Medium for the outcome).
- Second game, mission 10: after the death of unit 32 the failure page has its title and an empty body, seen twice (R2-ENGINE-6264, Medium).
- Second game, seen in play: the death of unit 32 on map 10 opens the failure page with reason 1 (R2-ENGINE-6267, Medium).
- Second game, one run: a hero's experience sum was raised by a memory write far above a mission's gain, with no new skill level. His largest health and mana moved only at the next recompute, an effect laid or ended; the victory, the town and the next mission's entry alone did not move them (R2-ENGINE-2966, Medium).

## Additional branch conditions

ROM2 EN local play, type zero at L2.10883 sends a numbered invalid-unit loading warning. Its map line has a 10000 ms head-of-queue duration, subject to eviction and inherited elapsed time. The line is an English warning, in both programs read, that names the unit number as invalid during loading. (R2-ENGINE-2283)
- Second game, seen in play: no unit of mission 51 held order 0x18 (R2-ENGINE-5643, High / Medium).
