# Native campaign record and selected client tail

The native scenario record has a fixed raw prefix and a counted reference
selection. Its writer and reader use the same widths, but the list reader
reconstructs membership from catalog pointers rather than restoring every
incoming record byte. — R2-SESSION-031, R2-SESSION-032, R2-SESSION-033

## Scenario record

| Order | Stored representation | Native relation |
|---|---|---|
| 1 | 4096 raw bytes | 1024 DWORD slots copied from/to one bank |
| 2 | 320 raw bytes | 4 by 4 cells; each transfers 20 bytes in row-major loop order |
| 3 | u32 count | Count of writer availability-list nodes |
| 4 | count records of u32 ID, u32 kind, raw 16 | ID is runtime +4, kind is runtime +0, raw payload is runtime +8 |
| 5 | u32 index | Writer compares each node's object pointer with the current pointer; default is zero |

The native export names identify the availability list and current pointer.
They do not assign meanings to the bank, grid or 16-byte payload. These producer
cones and arbitrary live values remain Unknown. — R2-SESSION-031, R2-SESSION-032

Bank slot 770 occupies prefix bytes 0xC08..0xC0B. The selected paired
writer/reader transfers the saved DWORD verbatim before catalog rebuilding.
NewGame's reset and later campaign writers are separate operations. Native
cold LOAD and post-load mutation remain Unknown (`R2-SESSION-154`, High
for the transfer and offset).

Town 3 has record ID 3 and kind 2. Its writer node contains these two
DWORDs followed by raw 16 bytes; current remains a list ordinal, not a
fixed value 3. The named fresh route offers towns 1, 2, then 3 on Leave50;
nonzero bank 775 can restore towns 2/3 independently of stage. The route
is conditional and full membership remains Medium (`R2-SESSION-155`).

## List restoration and current

After reading the raw bank and grid, the reader clears availability and rebuilds
the catalog pointer list. It reads each 24-byte record into a temporary. Kind 1
selects a catalog kind-1/ID search; every other kind selects a catalog kind-2/ID
search. Matching catalog pointers are appended only when that pointer is absent.
The incoming raw 16-byte payload is not copied into the selected catalog objects.
Incoming order, duplicate records and unmatched keys can therefore produce a
different list count or current ordinal. Complete valid membership is Medium
because catalog-object and allocation producers remain unexamined.
— R2-SESSION-033

The writer's zero-default index does not distinguish an unmatched current pointer
from a match at the first node. The reader advances a cursor until its counter
equals the incoming index, then dereferences that cursor to assign current.
There is no local count/range/null test on this selection path. Native read,
exception, allocation and invalid-input responses remain Unknown; this is not a
claim that a malformed file is accepted or crashes. — R2-SESSION-034

## Departure transition

The ScenarioLeaveLocation export stores -1 to its output DWORD, returns when
current is null, and routes record type 2 to a type-2 routine and every other
type to the ordinary routine. The type-2 routine removes current from the
available list only for ID 1 and clears current; it writes no output and no bank
slot. The ordinary routine is one body with a 12-case switch on IDs 10..110 and
a nine-case switch on slot 768 values 30..110. All other selectors reach the
join without a case body. — R2-ENGINE-143, R2-ENGINE-144, R2-ENGINE-145

Ordinary departure adds available records by ID: 10 adds type-1 ID 20, 20 adds
type-2 ID 2 and, when slot 772 is nonzero, type-1 ID 21, 31 adds type-1 ID 32,
40 adds type-1 IDs 50 and 60, 50 adds type-2 ID 3 and, when slot 780 is nonzero, type-1 ID 52, and 60 adds
type-1 ID 80. The
add helpers append a catalog pointer only when no node holds it. The output
DWORD is 1 for ID 10, 2 for ID 30, 3 for IDs 70 and 80 only under opposite
slot 777/778 gates, and 5 or 4 for ID 110 by slot 779. — R2-ENGINE-146,
R2-ENGINE-147, R2-ENGINE-148, R2-ENGINE-419

Cross-reference (R2-ENGINE-2157): a mission started from one map constructs owners with `+0x38` cleared when Session `+0x74` is nonzero (set by mode below 2 or by map dword 0x84 above 1; Medium, R2-ENGINE-108, R2-ENGINE-334); the join refuses a character outside the bound read from map dword 0x88 (Medium for that identity, R2-ENGINE-1842); party placement draws from a drop list at Session `+0xc0` whose writer is not found; a Player without a hero joins with no party; a campaign mission is marked and targeted only for records on the `scenario.dll` available list (R2-ENGINE-430) and entered through the 0x468 case (R2-ENGINE-523), and IsMissionAvailable has no client caller (Medium, R2-ENGINE-421), so no further availability test is shown.

A nonzero slot 775 first clears availability and appends 42 unconditional fixed
records and one of four records chosen by slots 776 and 781: towns 2 and 3,
missions 21, 30..32, 40..43, 50..53, 60..63, 70..77, 80..87, 90..92 and
100..103, 110, and one of 93..96. — R2-ENGINE-419 The earlier controller/list closure excluded two allocation wrappers;
their selected local contracts are now measured. Their failure callbacks,
small-block internals and aliasing remain open. — R2-ENGINE-149,
R2-ENGINE-150, R2-ENGINE-218

Every ordinary departure zeroes slot 773, normalizes 532+i against 512+i, zeroes
512+i, removes current, clears current and stores 1 at slot 896+ID before the
ID switch. The case stores are per ID. IDs 70 and 80 set slots 777 and 770 and
slot 778 on both paths of their output gate, which skips only the output 3 store.
Slot 768 gains ten when the ID is divisible by ten,
whether or not the ID has a case body. — R2-SESSION-047, R2-SESSION-048,
R2-SESSION-049

The stage and ID cases store immediate values into an eight-entry, 20-byte-stride
array after the bank; its meaning and consumers are Unknown. The store at
slot 896+ID has no ID bound check, so IDs of 128 or above would address outside
the bank; whether such IDs occur is Unknown. — R2-SESSION-050,
R2-SESSION-051, R2-SESSION-052

## Inn stage, options and town 2 TALK

Catalog kind2/ID2 has a measured constructor, but a catalog ID is not an
EnterInn stage. The client passes an option-array pointer and count pointer.
EnterInn reads bank768 for every catalog record. All four measured local
EN/RU call setups use this ABI, guarded by mode member+0x5d8/+0x63c equal
to 2. Complete mode producers and runtime dispatch remain Unknown.
— R2-ENGINE-159, R2-ENGINE-215, R2-SESSION-060, R2-SESSION-071,
R2-SESSION-072

NewGame returns 768=10. Ordinary departures with IDs divisible by ten
increment it by ten; type2 departures do not. On the named fresh path,
Leave10 gives20, Leave20 gives30 and admits town2, and Leave30 gives40.
An admitted town2 revisit after mission30 therefore uses stage40.
Restored bank, arbitrary writers and the complete event schedule remain
Unknown. — R2-SESSION-049, R2-SESSION-107

The export retains its ten stage case bodies and shared continuation.
Stage30 returns kind3 NPC22/topic30, kind3 NPC2108/topic31 only when
slot927=0, and kind0 NPC2110/topic39. The stores fill the caller buffer
and increment its count; they add no catalog record. Kind3 TALK later
searches catalog type1/ID-topic and admits matching pointers to
availability only if absent. NPC22/topic30 also sets533=1 and 553=2;
NPC2108/topic31 has no special bank store; NPC2110/topic39 kind0 makes no
state change in the selected export. — R2-ENGINE-147, R2-ENGINE-161,
R2-ENGINE-216, R2-ENGINE-219

The selected client copies packed words in order. Kinds1/2 enter one actor
vector; other kinds, including 0/3, enter its talk vector. The TALK action
finds the first word matching the selected actor's low16 key, formats
npc%dtalk%d, dispatches text, then sends the same full word to TalkTo.
The stage30 keys are npc22talk30, npc2108talk31 and npc2110talk39.
Rendered rows, actor lookup success and event scheduling remain Unknown. The independently measured ID2 music arm is
separate from this option contract. — R2-ENGINE-160, R2-ENGINE-220,
R2-SESSION-059

The fifteen fixed continuation stores use these predicates:

| Option topics / NPC | Kind | Predicate |
|---|---:|---|
| 79 / 5 | 0 | currentID3; signed768>60;774=1 |
| 78 / 675 | 0 | currentID3; signed768>60;770=1 |
| 74..77 / 2022 | 3 | currentID2;959!=0; all970..973=0 |
| 84..87 / 2022 | 3 | currentID2; any970..973!=0; all980..983=0 |
| 93..96 / 2022 | 3 | currentID2; any980..983!=0; all989..992=0 |
| 62 / 22 | 3 | currentID2; signed768>=60;958=0;949!=0 |

For each NPC2022 family, flags776/781 zero/zero select74/84/93,
zero/nonzero select75/85/94, nonzero/nonzero select76/86/95 and
nonzero/zero select77/87/96. These families have no stage compare.
Each kind3 option requests available type1/ID-topic on TALK; kind0 adds
no catalog record. — R2-ENGINE-217

The three named callees do not interpret these packed options. D2.00011
reads record ID. D2.00035/00036 allocate/release storage blocks for list
nodes through selected heap paths. EnterInn calls only the ID getter.
A failed allocation of a list node raises an exception (handler set-up Medium; R2-ENGINE-5855).
Small-block internals and aliasing remain Unknown. — R2-ENGINE-218

The published action populations for maps 10/20/30 contain0/1/0 instant35
nodes; the map20 node conditionally writes 772=1. Their 4/6/8 instant36
nodes target753..756. None of these selected nodes targets a fixed inn
completion family. Known NewGame/Leave10/Leave20 writers keep those
families zero, so that named stage20/30 path admits no fixed continuation
option. This Medium result does not cover every live bank or later visit
at the same stage. — R2-SESSION-108, R2-SESSION-109

The separate dynamic tail scans i=0..19. It emits kind1/2, low ID i+1,
when552+i=currentID and 532+i is 1/2, with bit31 iff signed512+i>0.
An admitted EnterInn call with currentID2 immediately after Leave20 and
without an intervening writer emits kind1/ID1. The selected topic30 TALK
also enables kind1/ID2 under the same call and writer conditions. The whole
continuation is therefore not empty on that stage30 call. — R2-ENGINE-221

The initial kind3/topic10 TALK also writes 769=1. The former
availability-rather-than-bank clause of R2-SESSION-023 is partially
retracted; its NewGame and Leave facts stand. — R2-SESSION-110

## Remaining inn bodies and pre-50 visits

The six other distinct stage bodies emit 25 packed options: 23 kind3
mission offers and two kind0 dialogue offers. These stores fill the caller
buffer. A later kind3 TALK requests type1/ID equal to topic; NPC is an actor
key. Kind0 has no admitted catalog type or ID in the selected paths.
The table gives native store order and every extra gate. A nonzero
predicate compares against zero; all admitting branches fall through
except the topic82 bank776=0 arm, which takes its equality branch.
— R2-ENGINE-223, R2-ENGINE-224, R2-ENGINE-225, R2-ENGINE-226,
R2-ENGINE-227, R2-ENGINE-228, R2-ENGINE-229, R2-ENGINE-230

| Stage | Kind | Topic / NPC | Predicate beyond dispatch | Claim |
|---|---:|---|---|---|
| 40 | 3 | 40 / 22 | None | R2-ENGINE-223 |
| 40 | 0 | 48 / 2108 | None | R2-ENGINE-223 |
| 40 | 3 | 41 / 2015 | 937=0 | R2-ENGINE-223 |
| 40 | 3 | 42 / 2111 | 938=0 | R2-ENGINE-223 |
| 40 | 3 | 43 / 2004 | 939=0 | R2-ENGINE-223 |
| 50 | 0 | 49 / 23 | None | R2-ENGINE-224 |
| 50 | 3 | 51 / 2 | 533!=0;947=0 | R2-ENGINE-224 |
| 50 | 3 | 53 / 2019 | 949=0 | R2-ENGINE-224 |
| 60/70/80 | 3 | 70 / 680 | currentID3;771!=0;966=0 | R2-ENGINE-225 |
| 60/70/80 | 3 | 71 / 681 | currentID3;771!=0;966=0;967=0 | R2-ENGINE-225 |
| 60/70/80 | 3 | 83 / 677 | currentID3;768=80;979=0;536!=0 | R2-ENGINE-225 |
| 60/70/80 | 3 | 61 / 2006 | currentID2;768=60;957=0 | R2-ENGINE-225 |
| 60/70/80 | 3 | 63 / 2109 | currentID2;768=60;959=0 | R2-ENGINE-225 |
| 60/70/80 | 3 | 73 / 2004 | currentID2;768=70;969=0 | R2-ENGINE-225 |
| 60/70/80 | 3 | 72 / 2108 | currentID2;768=70;968=0 | R2-ENGINE-225 |
| 60/70/80 | 3 | 81 / 2010 | currentID2;768=80;776!=0;977=0 | R2-ENGINE-225 |
| 60/70/80 | 3 | 82 / 2009 | currentID2;768=80;776=0;978=0 | R2-ENGINE-225 |
| 90 | 3 | 90 / 2004 | currentID2 | R2-ENGINE-226 |
| 90 | 3 | 91 / 681 | currentID3;987=0 | R2-ENGINE-226 |
| 90 | 3 | 92 / 2003 | currentID3;988=0 | R2-ENGINE-226 |
| 100 | 3 | 100 / 2006 | currentID2 | R2-ENGINE-227 |
| 100 | 3 | 102 / 2109 | currentID2;998=0 | R2-ENGINE-227 |
| 100 | 3 | 103 / 2005 | currentID2;987!=0;999=0 | R2-ENGINE-227 |
| 100 | 3 | 101 / 681 | currentID3;997=0 | R2-ENGINE-227 |
| 110 | 3 | 110 / 2006 | currentID2 | R2-ENGINE-228 |

Topic71 inherits966=0: a nonzero 966 skips both 70 and 71. The shared
body's stage60/70/80 label alone does not satisfy its current-ID or bank
gates. These local native predicates are High; actual campaign bank values
and scheduling remain Unknown. — R2-ENGINE-225

All 23 remaining kind3 topics call the same TalkTo AddMission arm. With
the measured initial recordID10 they write no additional bank slot:
bank769=1 requires a topic equal to that initial record ID, and none of
these topics is 10. TalkTo has no direct stage store. Its kind1 arm toggles
bank[511+low16]; inn-emitted kind1 low IDs1..20 bound it to slots512..531,
outside stage slot768. Kind0 topics48/49
also write no bank and add no catalog record; the selected client route
uses npc2108talk48 and npc23talk49. Native effects are High, composed
presentation is Medium, and a displayed dialogue was not observed.
— R2-ENGINE-229, R2-ENGINE-230

With incoming DWORD stage s, ordinary Leave30 gives s+10 modulo 2^32;
Leave31 and Leave32 preserve s. This local algebra is High. The common
prelude stores into bank[512+i] and bank[532+i] for i=0..19 and bank[896+ID].
For IDs31/32 these address slots512..551 and 927/928, never stage slot768.
— R2-SESSION-111

Named fresh paths before playing50 permit these visits. This is a Medium
positive reachability result, not an exhaustive live stage set. Town1 is
removed on its type2 departure; the named stage20 point has no available
town. Leave20 admits town2. Leave40 admits both 50 and 60, so postponing 50
allows Leave60 then Leave80 to reach60 then 70 while town2 remains available.
With no intervening stage writer, Leave31/32 after the named Leave30 path
would retain 40; this composition is not a generated named visit. The
generated postponed-side-mission path retains 70 through Leave31/32.
— R2-SESSION-112, R2-SESSION-113

| Admitted town | Bank stage | Inn stage body | Named writer |
|---|---:|---|---|
| type2/ID1 | 10 | stage10,D2.00207 | NewGame |
| type2/ID2 | 30 | stage30,D2.00208 | Leave20 |
| type2/ID2 | 40 | stage40,D2.00146 | Leave30 |
| type2/ID2 | 50 | stage50,D2.00155 | Leave40 |
| type2/ID2 | 60 | shared60/70/80,D2.00162 | Leave60 while postponing 50 |
| type2/ID2 | 70 | shared60/70/80,D2.00162 | Leave80 while postponing 50 |

The measured constructors identify type2 IDs1,2,3. Leave50 unconditionally
calls add-town(3); nonzero 775 restoration also appends town2 and town3 regardless
of stage. Its complete775 producer set is Unknown; no pre-50 town3 visit
was observed. Any admitted town uses global bank768 dispatch, with its
current ID changing inner predicates. Topic70 in the shared body needs
currentID3 and 771!=0; Leave50 is a named771=1 writer. — R2-SESSION-113

The full 46-map corpus per locale contains four authored instant35 and
140 instant36 nodes. Their literal targets are 772/780/779 and 753..756;
none targets768 or 775. This bounded negative is High. Indexed SetVar,
packet-key writers, aliases, raw restoration and other operations remain
outside that population. A complete writer/availability graph or authorized
original observation would settle the exhaustive pre-50 state set.
— R2-SESSION-114, R2-SESSION-112

## Inn hire, fire and talk choice

TalkTo has two kind 0 arms and tests no stage, bank or current record in
them. NPC 5 at any topic stores 536=1, 556=3 and 774=2. NPC 0x2a3 with
topic 0x4e stores 770=2 and ORs 0x80000 into the record-3 category-3 mask.
Kind 1 toggles bank 511+NPC; kinds 2 and 4..7 store nothing; bit 31 is not
read. — R2-ENGINE-493

EnterInn makes 48 option stores: 46 constants and two tail stores. Of the
seven kind 0 constants, 5/79 reaches the NPC 5 arm and 675/78 the 0x2a3
arm; 207/9, 2108/8, 2110/39, 2108/48 and 23/49 reach none. — R2-ENGINE-494

| Action | Kind 1 entry | Other entry |
|---|---|---|
| Hire | text `npc<ID>accept<stage>`, set bit 31, TalkTo | text `npc<ID>reject<stage>` only |
| Fire | clear bit 31, TalkTo, no text | clear bit 31, TalkTo (no store for kind 2) |
| Button 1 on a hire seat | text `npc<key>about` | text `npc<key>about` |

The stage is bank 768. The table lists what the Hire and Fire bodies do
(High; whether the text is shown Medium, R2-ENGINE-343, R2-ENGINE-051). On
the generic inn page `L2.00744`, the center pointer routine `L2.00755` after
its hit slot returns nonzero, and button 0 on release, run Fire when the
copied word has bit 31, else Hire. EN and RU agree after masking addresses
and register names, except that RU skips the about text when the selection
is negative. The Kaarg/druid inherited control slots are now bounded by R2-ENGINE-970;
the event class and whole caller coverage remain Unknown.
— R2-ENGINE-495, R2-ENGINE-496 (amended)

On the generic inn page, hire seats come before talk seats. For a hire seat
whose copied word has bit 31 the painter passes main-text key 257's string
to `L2.00720`; the text and what appears on screen are Unknown. No hire
seat is seated while the selection is -1. The Kaarg and druid painters also
read bit 31 and push key 257 and are not graded. — R2-ENGINE-497

The kind 1 toggle addresses the selection slots 512..531 that the mission
entry reads. Kind 2 marks availability 2, which departure writes for a
selected hire; Hire on it formats the reject text and stores nothing.
Medium for the composed meaning of kind 2: it rests on R2-SESSION-047 and
R2-ENGINE-381. — R2-SESSION-191

Every action takes the first copied option with the seat's low 16 bits, and
constants precede the tail (High). A speaker therefore speaks its first
option (Medium). Medium, from the stage-to-body map of R2-ENGINE-161: only
NPC 2022 can have two options in one call (74..77 with 93..96 when the
current ID is 2, 959 is nonzero, 970..973 are 0, any of 980..983 is nonzero
and 989..992 are 0). Medium: at stage 50, with 533 at 1 or 2, 947 at 0 and
the current ID equal to 553, the topic 51 word with NPC key 2 precedes
hire 2, so Hire on hire 2 formats its reject text. — R2-ENGINE-498

Medium: within one visit of the page, a repeated TALK with the same hero
selects the same alternatives, because each builds a new dialogue from part
1. No inn section header carries `npcalive=`, `npcdead=` or `tips=`; other
header tokens were not enumerated. The file the buffer holds when TALK runs
is Unknown, as are 14 and 2 unclassified references to the EN buffer; the RU mission
destination is read (R2-ENGINE-344, R2-ENGINE-1682). — R2-ENGINE-499

Cross-reference (R2-ENGINE-2141): the only formatted text-file names in the client and server images are `main\text\mission%d.txt` and `main\text\Docs\%d.txt`; no text file named after a map is found (Medium).

In `text/town.txt` each of the 46 talk keys first hits its own line-leading
tag in EN; in RU 45 do, and `#npc2006talk110` is not at a line start. It holds `about` for hires 1..7
and accept and reject sections by hire and stage. — R2-ASSET-115

## Inn offer gates

EnterInn makes 48 option stores and no other. Bank 768 selects one body;
stage 10's three options need nothing else. Most side-mission options need
their completion flag `896+N` to be 0, so a mission's option disappears
when its departure sets the flag. The continuation options 79 and 78 need
signed 768 above 60, current ID 3 and 774 / 770 equal to 1; the NPC 2022
families need current ID 2 and completion-flag groups, with 776/781
choosing one topic of four. Each predicate is tabulated in the claim card.
— R2-ENGINE-748

The bank offsets these gates read, in the 4096-byte bank of the scenario
record (slot N at 4N):

| Slots | Bank offsets | Writers |
|---|---|---|
| 512..531 (hire selection) | 0x800..0x84F | TalkTo kind 1 toggle; departure clear |
| 532..551 (hire availability) | 0x850..0x89F | departures 20, 50, 60, 70, 100; TALK 30 and 79; departure 1/2 rewrite; NewGame clear |
| 552..571 (hire town) | 0x8A0..0x8EF | the same departures and TALKs |
| 768 (stage) | 0xC00 | NewGame 10; departures with ID divisible by ten add 10 |
| 770, 771, 774 | 0xC08, 0xC0C, 0xC18 | Leave70, Leave50, Leave60 store 1; TALK 78 and 79 store 2 into 770 / 774 |
| 776, 781 (hero flags) | 0xC20, 0xC34 | no DLL store besides the SetVar export, NewGame's clear and Load's restore |
| 896+N (completion) | 0xE00+4N | the mission-N departure stores 1 |

Every slot also takes SetVar, NewGame's clear and Load's restore. No map
script instant in the 46 maps of each root targets these slots; client code
outside the SetVar sites is not read (Medium). — R2-ENGINE-749

EnterInn compares the ID of the record at current, which EnterLocation,
Load and the two departures store; TalkTo compares the fixed mission-10
record. Current is 2 after the client enters town 2's record and 3 after
town 3's (Medium for the client side). — R2-ENGINE-750

Kind-3 TALK walks the catalog and appends each type-1 record with ID equal
to the topic that availability lacks; each of the 39 kind-3 topics matches
one rebuilt record. The find compare is unread
(Medium); the node allocator throws when no memory is left (handler set-up Medium; R2-ENGINE-5855). — R2-ENGINE-751

TALK stores bank slots only for topic 10 (769), topic 30 (hire 2), topic
79 (hire 5, 774 = 2), topic 78 (770 = 2) and hire words (512..531 toggle).
At the next inn entry with the same bank every constant option is offered
again except 79 and 78. — R2-ENGINE-752

On a modeled new-game route every option and hires 1..7 are offered:
stage 10 in town 1; stages 30..60 in town 2; from stage 70 on in towns 2
and 3. The route order is a model (Medium). — R2-SESSION-304

Mission 52 enters availability through Leave50 with bank 780 (offset
0xC30) nonzero, the bank-775 (0xC1C) restoration list or Load, in the
windows read; no inn option carries topic 52. That no other reference to
the record adds it is Medium (no raw scan of the record; AddMission by ID
from a TalkTo word is excluded only through R2-ENGINE-421). Map 50's
trigger 24 runs the one instant-35 node that targets 780 in the 46 maps of
each root; that no other writer sets 780 is Medium, and whether the trigger
fires in play is Unknown. — R2-SESSION-305, R2-ASSET-192

The 22 owner saves of 2026-10-30 hold stage 10, 20 or 30. EnterInn
evaluated on each file's stored bank and current record yields the
stage-10 options, none, or the stage-30 options with hire 1 (3 of 10
files), hires 1 and 2 (3) or no hire (4, whose current record is a
mission). Eleven of the 22 files store a mission as the current record, so
their result is not an inn display. — R2-SESSION-306

## Selected client tail

After the store, the selected EN/RU writer and reader arms transfer the pair
record, scenario record and nine buffer records in that order. Explicit native
module loading and ordinal-12/13 bindings connect these arms to ScenarioSave and
ScenarioLoad. The selected reader arm requires client mode value 2 and a nonzero
argument. Other routes and complete store-value production remain Unknown.
— R2-SESSION-037

The pair record is u32 count, count pairs of u32, and two final u32. Runtime rows
are 60 bytes, but the selected pair helpers transfer only runtime +0 and +4.
The reader resizes the array and reads those fields. The other 52 bytes, the row
constructors and all field meanings remain Unknown. — R2-SESSION-035

The pair record is written and read by the object that holds the Hall of Fame
rows at application +0x598 (EN). Its two final u32 are that object's +4 and
+8, the two fields the Hall of Fame score reads. — R2-SESSION-384

Each of the nine buffer records is u16, u16, u32 byte length and that many raw
bytes. The runtime cell is 12 bytes: the first two WORDs, length at +4 and a
buffer pointer at +8. The buffer pointer itself is not emitted by this helper.
The reader's nonzero old-length arm clears the previous buffer; nonzero incoming
length selects allocation and a raw read. Buffer grammar, producer cones and
complete length validation remain Unknown. — R2-SESSION-036

These contracts do not establish a complete live-World serializer, owner-save
acceptance, post-load gameplay or presentation. — R2-SESSION-033,
R2-SESSION-034, R2-SESSION-035, R2-SESSION-036, R2-SESSION-037

## Four measured physical tails

In four original save points, exact label-end framing gives inline stores of
742, 1050, 742 and 938 bytes for symbols A, B, C and D. Record counts are
22, 28, 22 and 28; pool lengths are 10, 126, 10 and 14. Every store is followed
by one pair `(1,1)`, two zero suffix DWORDs, the scenario record, and nine
buffers whose two WORDs and lengths are all zero. The ninth buffer ends at EOF.
Registry values, pair meanings, grid and raw availability payloads remain
Unknown. — R2-SESSION-076

| Symbol | Document mission | Incoming availability kind/ID | Incoming current index | Nonzero bank slots |
|---|---:|---|---:|---|
| A | 0 | 2/1 | 0 | 768=10 |
| B | 10 | 1/10 | 0 | 754=1, 768=10, 769=1 |
| C | 0 | 2/1, 1/10 | 0 | 768=10, 769=1 |
| D | 10 | 1/10 | 0 | 768=10, 769=1 |

These stored keys support a bounded city-like A/C and mission-like B/D
classification through the selected prior location grammar. Incoming current
index zero does not prove a native current-pointer match or catalog restoration.
No filename-to-owner-description mapping, dialogue, chronology or causality is
established. — R2-SESSION-077

A/C's decoded documents are byte-for-byte equal despite different inline-store
hashes, bank slot 769 and availability. B/D differ at bank slot 754 and the first head DWORD, with
additional opaque document and registry differences. The slot values are
preserved; no complete producer, actor state or progression meaning is assigned.
— R2-SESSION-079

### Shop parameters and current stock

Town-2 shop parameters occupy relative Scenario-prefix bytes
0x10a0..0x10ef and town-3 parameters occupy 0x10f0..0x113f. Each row holds
four 20-byte category cells after the 4096-byte bank. The selected paired
EN/RU transfer and offset arithmetic are High; these are not absolute
SAV-file offsets (`R2-SESSION-156`).

Current stock persistence, rebuilding and cold LOAD remain Unknown. The
selected owner/base serializers do not directly access the shop pointer,
but another serializer does access the same field offset and raw client
payload producers remain unclosed. No SAV byte range has been identified
as current stock (`R2-SESSION-157`).

A load through the load entry (`L2.00826` / `L2.00119`, reached from the
load page) does not keep the stock. In a town the load entry sends shop
refill 0x3f before the town entry, so all four categories are drawn again
from the restored current location's restored record; in a mission the next
town arrival draws. The `.text` references to the static shop owner are
four per root. EN `L2.01660` transfers `+0x6c` for Pointer (R2-ENGINE-2757).
Whether the static shop owner is saved remains Unknown. The shop vtable's slots 2..4 are no-op stubs, read as
serialize slots by analogy to the owner table, so no SAV byte is expected to
hold the lists (`R2-SESSION-187`, High for the load order, Medium for the
absence). Callers of the session load that bypass the load entry were not
scanned.

## Conditional party producers

Missions 10, 20 and 30 in both editions have 29, 41 and 124 type-6 entries, and none has owner 1 (High). Identifying the hero's player as owner 1 by campaign numbering is Medium. On that premise no placement passes as that player. Later spawns are outside the count. (R2-SESSION-360)

Mission-ID40 writes bank773=23. The selected EN location-leave consumer
passes the request and stage768 to the addition producer; an existing
owner-list identity23 bypasses creation. This conditional link does not
establish exact joining time or an unconditional roster. — R2-ENGINE-379

For hire h=1..20, selection is bank[511+h], availability is bank[531+h],
and town is bank[551+h]. Read mission-ID writers enable1/3/6/4/7 after
IDs20/50/60/70/100, with town gates2/3/2/3/2. NPC22/topic30 TALK enables
hire2/town2; the kind0/ID5 writer enables hire5/town3. These TALK writes do
not construct controlled identity22 or prove recruitment. Stage768 and
mission-ID remain separate selectors. The inn visit that offers
NPC22/topic30 builds identity22 through the inn selector below (Medium).
— R2-ENGINE-380

When app +0x5d8 is 2, the inn selector passes every EnterInn option word
and stage768 to the same addition producer, before the inn page is shown
(Medium). At stage30 the NPC22/topic30 word has low word 22, inside the
controlled range 21..30. The producer builds a Human with the hero flag from
key 10220, the row Fighter_Hero at Medium, stores WORD+0x14c=22 and appends
it to the owner's actor list, unless that list already holds identity22.
Whether the build completes in a town (the map registration calls) is
Unknown, and so is whether this actor is the companion the talk presents.
The NPC22 topic40 and topic62 words repeat the request at their stages.
— R2-ENGINE-633, R2-ENGINE-635

The option words are EnterInn's packed words, not a data file. The producer
walks them once in EnterInn's order and reads only the low word.
— R2-ENGINE-1228

For a low word outside 21..30 (a hire ID 1..20 or an NPC number such as 680)
the producer builds a Unit when a Units template matches, else a Human. It
stores WORD+0x14c = the low word and the owner at +0x14, and gives the actor a
new key +4. It sends the actor to the owner's player with mask -1. After the
walk it releases every such key and deletes every such actor. The
producer's body does not append them to the owner's actor list, its Groups
or the registry. — R2-ENGINE-1229, R2-ENGINE-635

The send carries field 0x80, so the client builds an object with
+0x1dc = the low word before the selector's pump returns (Medium). No read
body sends the delete message 0x6a for these actors; the client
object outlives the server actor and goes when the Inn is left.
— R2-ENGINE-1230

Identity 23 has two requests and two stores. LeaveLocation of mission ID 40
stores 773 = 0 and then 23, and the leave arm then passes 773 with stage768
to the addition producer, so leaving mission 40 through that arm requests
her (High for the bodies, Medium for which exits enter the arm). The
stage-50 EnterInn body offers the word NPC23/topic49 (`0x00310017`), the
only one of its 46 constant option stores with low word 23; a campaign inn
entry passes it to the producer when app +0x5d8 is 2 (Medium). The stores
are the producer's controlled store and the Humans load, which gives 23 to
units built from the rows ManMage_Unarmed and Mage_Hero. Other routes are
Medium. — R2-ENGINE-743, R2-ENGINE-744

For low word 23 the producer builds a Human from key 10230, the row
Mage_Hero at Medium, with the hero argument, stores WORD+0x14c=23 and gives
it a Group of its own in the owner, unless the owner's actor list already
holds identity23; the walk has no alive test. Her class is 0x24 or 0x22 by
bit 2 of +0x4c (EN read, Medium), and her level is Unknown. In EN the
registration wrappers on `[L2.01066]` do not dereference it in their own
bodies (the RU callees are not read). TalkTo has no arm for NPC 23; whether
death removes her from the owner list is Unknown.
— R2-ENGINE-745, R2-ENGINE-746, R2-ENGINE-635

The reached EN entry loop requires nonzero selection and availability,
selects a subset of 20 hire slots, and passes the nonempty list and stage
to the actor creator. The paired creator bodies assign each input ID
to actor WORD+0x14c and register it. The supplied list has no extra local
numeric cap; complete entering membership and placement remain Unknown.
— R2-ENGINE-381

The read EN transition instead selects its reset branch by actor class
WORD+0x0e in 33..63. Other classes take detach/destroy calls. Identity
WORD+0x14c is not that predicate. Unread earlier callees, combat-death
removal, dismissal and return remain Unknown. — R2-ENGINE-382

The scenario SAVE/LOAD bank carries the selection, availability, town
gates and deferred request separately from Player/Group/Unit members.
Bank773 is at 0xC14, selection512..531 at 0x800..0x84F, availability532..551
at 0x850..0x89F and town552..571 at 0x8A0..0x8EF. Native transfer and saved
pointer relations do not establish executed cold LOAD preserving the
same roster or literal binding. — R2-SESSION-158

The hire loop runs only in the mission-entry case whose current location
record has type 1. A pattern pass finds two sites per root that post message
0x468 (Medium for the enumeration): the end of a global-map travel and the
victory arm when no town is available. The two sender bodies are read in both
roots (High). Passes over `E8` calls, `E9` jumps and `.rdata`, `.text`,
`.data` and RU `.st1073` dwords find one creator caller per root, so LOAD
creates no hire among the routes searched (Medium; register calls are not
excluded). EN and RU agree on the entry case and the senders.
— R2-ENGINE-523, R2-ENGINE-533

A hire takes the Humans row with serverID 10000+10*ID, else the Units row,
highest index first; when its family has suffix rows, the row keyed
9998+10*ID+stage/10 (stage bank 768, truncated) replaces it. Installed rows
exist for hires 1..7 only; hires 8..20 get Units index 0. The join is
Medium. — R2-ENGINE-524, R2-ASSET-125

A hire actor carries WORD+0x14c = ID and its row's typeID as class WORD+0x0e
(15, 5, 23, 100, 102, 101 or 26, Medium) in its own Group under the owner the
Players collection's head getter returns (the hero's where the map build
reuses it, Medium). Every hire class is outside 33..63, so the victory
transition detaches hires (Medium). The unit-state sender clears the field
bit that sends +0x14c when Session +0x74 is nonzero (Humans hires always,
Units hires when the key is 0x6000 or more; the RU sender is equal). The
creator takes the key from the lowest clear ID of a 0x6000-bit map. The
creator writes no cell. A store census finds no campaign writer that sets Session +0x74, so in
a campaign the bit stays set (Medium). — R2-ENGINE-525, R2-ENGINE-526,
R2-ENGINE-527, R2-SESSION-198, R2-ENGINE-950, R2-ENGINE-953

Party placement and positioning bodies are read, and that a campaign hire
reaches them is Unknown. Party placement fixes one start point for the
party: a random word of a drop list (x low byte, y high byte), or x and y
each rand(70)+30 when the list gives 0. It reads its +0x74 and drop list
through the receiver of the join, assumed the Session object (identity not
read). The radius is trunc(max(5, sqrt(n)+4)) for n actors in the owner's
list (Medium; the constants are read in EN only). In list order, each actor
whose returned cell pointer is not itself starts at the point (Medium; RU
calls two routines where EN calls one wrapper, and the behaviour of all
three is not read); the hero is tried at radius 0 first, every other actor,
hires included, at the party radius. A search tries trunc(r*r/2)+2 random
cells within r/2 of the point, y drawn before x in both roots (the range of
each draw is read in EN only), then the square x-major; a failure leaves the
actor unplaced on the last cell tried and logs an error. A join routine
runs this placement when its flag is set and the owner's placed byte +0x41
is 0; the victory transition clears that byte for every owner it keeps. No
read ties a campaign hire to the join: the packet that drives it, its
sender, its dword +0xa and its order against the creator are unread, and
two EN callers of positioning are unclassified. The source of the drop list
is Unknown. — R2-ENGINE-529, R2-ENGINE-530, R2-ENGINE-531, R2-ENGINE-532

Owner word +0xa6c, the start cell placement prefers when Session +0x74 is nonzero, has four EN
word stores found by a word-store pattern. Two server arms record the unit's cell and the join and owner constructor store 0. The normal lookup paths test Shop and Inn. When receiver +0x1a4 is nonzero, the Shop lookup returns the fixed address L2.00822. Its target is unidentified. EN request 0x4b sets owner +0xa64 when the hero has HP <= -40. An eligible result tick consumes the flag, calls the producer and starts placement at the recorded cell, else at a map drop or random fallback. The final cell is Unknown. The EN client sends the request from the Space key arm when its branch conditions hold (Medium in multiplayer; Medium that the tested word is the hero's HP; the one found sender, no timer on that branch, the delay before the return Unknown).
— R2-ENGINE-1843, R2-ENGINE-1865, R2-ENGINE-1908

Scenario.dll stores availability and town literals only for hires 1..7.
After NewGame hires 8..20 stay unavailable (Medium), so every hire that
enters has template rows. — R2-SESSION-199, R2-ENGINE-524

At mission end a client update of a unit with +0x1dc in 1..20 and signed
health word below -10 sets availability bank[531+ID] to 0 where the update
carries +0x14c (Medium). The ordinary departure then turns a nonzero
availability to 2 when the selection is nonzero and to 1 when it is zero,
the 2 of an unselected hire turns to 1 at the next ordinary departure, and
selection is cleared. A dead hire's availability stays 0 until another
writer of R2-SESSION-048 or R2-ENGINE-380 stores a nonzero value; a
selected survivor rests one departure (Medium as a composition; the
victory-arm link is not read here). Session +0x74, whose nonzero value
would block the update, is 0 in a campaign (Medium). — R2-SESSION-195,
R2-SESSION-198

In RU the hire's Group is, at Medium, in the Player group list a mission
save writes and LOAD rebuilds (the list's caller and collection identity
are unread); the Unit body carries class, owner and hire ID. The EN group
list equals the RU one after masking: store writes a count and each Group,
load builds each 0x50-byte Group, reads it and appends it to the list
(High for the sequence; Medium that it is the Player's list).
— R2-SESSION-196, R2-ENGINE-732

The repeated-victim history at the next mission start remains Unknown in
both roots. The EN victory reset body has no explicit +0x1a8 operation,
but its callee L2.01842 is unread. Earlier transition and map-entry paths
are also open; a local reset omission does not prove actor or list survival.
The EN body's stores and calls are High, its older victory-loop connection
is Medium, and the composed persistence result is Unknown. — R2-ENGINE-1176

## Route to the Druids' town

From Kaarg at stage 30 the campaign reaches town 3 through Leave30, Leave40
and Leave50. Leave40 stores 773 = 23 and adds 50 and 60; Leave50 stores
771 = 1, 534 = 1, 554 = 3 and adds town 3 (and 52 when 780 is nonzero).
Among the departure cases only Leave50 adds town 3. The stage on arrival is
60 when 50 precedes 60, 70 when 60 precedes 50 and 80 when 60 and 80
precede 50 (Medium, a composition). An optional Leave80 stores 778 = 1;
777 = 1 and 770 = 1 belong to Leave70. — R2-SESSION-293

The first join read for identity 23 is on leaving mission 40 (stage 40 to
50); a transfer of the map-40 Mage_Hero to the party by a script opcode
outside the selected set is not excluded. An inn entry at stage 50 re-adds
her only when she is absent, and no producer read re-adds her after stage
50 (Medium). — R2-SESSION-301

By the code read, a town or mission file is expected to keep identity 23 as
a companion, a Human in a Player Group with +0x14c and +0xe, not by the
hire rule. Town departure does not touch 773, so a file written at stage 50
before the next mission exit is expected to hold bank 773 = 23 at bank
offset 0xC14 (Medium). No file read holds identity 23 or a nonzero 773: the
22 files of three copied save directories are at stages 10, 20 and 30.
— R2-SESSION-302

In the 14 route maps the only bank store by opcode 35 is map 50's 780 = 1;
opcode 36 nodes take values 1..4; other opcodes are counted, not
interpreted. — R2-ASSET-189

Over the 46 maps of each root one type-6 record holds a definition word in
23 or 10230..10239: map 40 record 36, the player-3 Mage_Hero (10230). No
selected script parameter holds 23, 10003 or 10230..10239. Headers naming
speaker 23 occur in missions 40, 43 (EN only) and 50..110 except 61, and in
10 town keys. — R2-ASSET-190

At stage 60 the Druids' inn offers talks 70/680 and 71/681 and hire 3
(Druid). From stage 70 it adds 79/5 when 774 = 1 (79/5 stores 536 = 1,
556 = 3, hire 5) and 78/675 when 770 = 1; at stage 80, with 536 nonzero,
it adds 83/677. TALK 70 and 71 add missions
70 and 71. Mission entry builds a selected hire 3 from key 10030 and the
stage row and writes +0x14c = 3 (Medium). — R2-SESSION-294

### Talk portraits

The face builder looks for a client unit of class `CUnit` (0x1e4 bytes)
whose u16 +0x1dc equals the header's speaker number. A client unit takes
+0x1dc from the world unit's +0x14c and +0x24 from its +0xe (Medium for the
source's identity). — R2-ENGINE-731

On a miss the fallback actor (flags 0x56, +0x28 = number - 0x50, no items)
loads the sprite named `graphics\equipment\fmage\<+0x28>.256`; what is drawn
is Unknown. — R2-ENGINE-730

`graphics.res` holds 116 one-level equipment keys, and
`equipment/fmage/<N>.256` exists only for N = 1..20. That a fallback speaker
outside 81..100 has no body also needs the open's name-to-key step
(Medium). — R2-ASSET-187

When the sprite open returns 0 the constructor builds `FATAL ERROR: can't
load <name>`, passes it to a routine with the shape of a message display
and calls a tail with the shape of the C runtime's abort (exit 3, Medium).
— R2-ENGINE-729

Druids' inn talk 70 names speakers 22 and 23, talk 71 names 21; Kaarg talk
61 names 22, Kaarg talks 62 and 63 and mission 60 `event1` name 21, 22 and
23 (EN = RU). — R2-ASSET-188

A town file that reaches those talks or mission 60 therefore needs world
units with +0x14c 21, 22 and 23 that reach the client (Medium: the speaker
number, the world-unit source, the open's return for an absent key and the
fatal reading are each Medium or rest on unread callees). How the inn NPCs
680 and 681 resolve and the client collection in a town are Unknown.
Identity 23 is read as built on leaving mission 40 and expected to be kept
as a companion (Medium, above). — R2-ENGINE-733, R2-SESSION-301

Every speaker of the inn talks is the talk's own NPC (46 EN rows, 45 RU),
another NPC offered at that stage and town (2 EN, 3 RU) or identity 21, 22
or 23 (60 EN, 58 RU); RU lacks `npc2006talk110`. The inn NPCs 680, 681, 677,
675, 5, 2006 and 2109 therefore get a producer-built client object before
the inn page (Medium); it stays until the Inn is left (R2-ENGINE-7145).
Hero 21 has no inn word; 21, and 22 or 23 where no word for them is
admitted, need party members (Medium).
NPC word 2 shares +0x1dc 2 with hire 2; the lookup returns the first in the table's order, within one bucket the newer (Medium). — R2-ENGINE-1231, R2-ENGINE-7145, R2-ENGINE-733

A party member meets the same lookup through world WORD+0x14c, which field
0x80 carries into client +0x1dc: 21 for the hero, 22 and 23 for the
identities, 1..20 for hires. Whether every member in a town was sent to the
client is not read (Medium). — R2-ENGINE-1232

## Catalog and campaign graph

The catalog holds 49 records: towns 1, 2 and 3 (type 2) and 46 missions
(type 1) with IDs 10, 20, 21, 30..32, 40..43, 50..53, 60..63, 70..77,
80..87, 90..96, 100..103 and 110. Each record carries a map x and y; three
further type-1 records with IDs 10, 20 and 30 are built but not in the
catalog. — R2-ENGINE-418

The available list changes only through departure, TalkTo kind 3, NewGame
and LOAD by direct call; EnterLocation sets current only. The stage switch
writes shop records, not the list. One list method reached through a
pointer table stays open. — R2-ENGINE-420, R2-ENGINE-421

A LOAD of a save made in mission 10 or 20: ScenarioLoad re-adds only the saved records, restores the bank raw (slots
752..767 and 772 included) and sets current by the saved index. In EN, EnterLocation, which clears 752..767, has no
direct reference but four scanned hits: its binding, the mission-end arm and two calls at the end of map travel. So, as
far as read, the LOAD adds no available record and the saved slots stand until that mission ends; the departure then
adds its records from the restored bank (Medium: two LOAD-route callees are unread, a copied pointer escapes the scan,
the RU hits are not classified). — R2-SESSION-890

| Record | Producer | Condition |
|---|---|---|
| town 2 | Leave20 | none |
| town 3 | Leave50 | none |
| 21 | Leave20 | slot 772 nonzero |
| 30, 31 | inn at stage 30 | 31: slot 927 zero |
| 32 | Leave31 | none |
| 40..43 | inn at stage 40 | 41..43: slots 937..939 zero |
| 50, 60 | Leave40 | none |
| 51 | inn at stage 50 | slot 533 nonzero, 947 zero |
| 52 | Leave50 | slot 780 nonzero |
| 53 | inn at stage 50 | slot 949 zero |
| 61, 63 | inn at stage 60, town 2 | slots 957, 959 zero |
| 62 | town 2, stage 60 or more | 949 nonzero, 958 zero |
| 70, 71 | inn at stages 60..80, town 3 | 771 nonzero, 966 zero; 71 also 967 zero |
| 72, 73 | inn at stage 70, town 2 | 968, 969 zero |
| 74..77 | town 2, any stage | 959 nonzero, 970..973 zero; one by 776/781 |
| 80 | Leave60 | none |
| 81 or 82 | inn at stage 80, town 2 | 776 nonzero or zero; 977 or 978 zero |
| 83 | inn at stage 80, town 3 | 536 nonzero, 979 zero |
| 84..87 | town 2, any stage | one of 970..973 nonzero, 980..983 zero; one by 776/781 |
| 90 | inn at stage 90, town 2 | none |
| 91, 92 | inn at stage 90, town 3 | 987, 988 zero |
| 93..96 | town 2, any stage | one of 980..983 nonzero, 989..992 zero; one by 776/781 |
| 100, 102, 103 | inn at stage 100, town 2 | 102: 998 zero; 103: 987 nonzero, 999 zero |
| 101 | inn at stage 100, town 3 | 997 zero |
| 110 | inn at stage 110, town 2 | none |

Inn rows are kind-3 options that TALK admits. The slot-775 restoration
appends 43 of the 49 records (not town 1, missions 10 and 20, or three of
93..96) and LOAD adds any record whose ID the bank holds. Slot 896+ID is
the completion flag of mission ID; each option whose body tests it (all
inn options except 30, 40, 90, 100 and 110) is withheld once its own flag
is set. Options gated by an exact stage are offered only until the next
decade departure (High for the gates, Medium for that consequence). — R2-ENGINE-424, R2-SESSION-173, R2-SESSION-174

Slot 775 has no writer in the read population except clears and LOAD.
— R2-ENGINE-425

After a campaign victory the client calls LeaveLocation, plays the movie
the output selects, then shows the credits when slot 768 is at least 120,
enters the first available record when no town is available, and
otherwise opens the global map. Outputs 1..5 select the cutpaths rows
teleport, stars, crown, knights and druids. In the read client
call sites a defeat does not call LeaveLocation (Medium). — R2-ENGINE-422, R2-ENGINE-423

In the victory arm, when GetVar(768) is at least 120, the client adds the Hall
of Fame row before posting the credits. — R2-ENGINE-1065

One EN run of a completed campaign save added the row with score 61235 at 0-based index 2 of ten. Hall+4 was 0 at the
load and 1944 after the arm; Hall+8 was 19; the field at `[[app+0xd0]+0x3f6c]+0x110` read 62653614 (hero naming Medium); the row equals the published formula
for those inputs. — R2-ENGINE-1088, R2-ENGINE-1089, R2-ENGINE-1090

## Global map

The 0x41d and 0x42d arms open the global map. It runs in route mode after
leaving town 1 and in select mode otherwise. No map control or key
closes it; it closes itself when a travel ends (Medium for other closers:
message 0x446 and an application arm that sends it were not read). — R2-ENGINE-428

Route mode draws `Umoir.bmp` and select mode `GMap.bmp`. BallMap dots
show the route; Flag, Cross, FlagOnMap, MissionFlag and YourFlag sprites
mark the party, the travel target and records. Flag1 is loaded, but the
record loop that would draw it is not reached. — R2-ENGINE-429, R2-ASSET-093

Each paint runs inside one surface lock. The background is an opaque copy
of the picture converted to the device format at load; BallMap dots skip
converted value 0; the sprites go through the .16a word-run painter with
the sprite's 16-row mode-4 shade table. Cross has 13 frames and its own
palette, byte-equal in EN and RU. — R2-ENGINE-465, R2-ASSET-109

Only GetAvailableLocations records are drawn, at their catalog points,
and only in select mode while no travel runs: the pointed record carries
MissionFlag and the others FlagOnMap; a record at the party point is not
drawn. Route mode and a running travel draw no record marker. — R2-ENGINE-430

The pointer targets the nearest available record by squared distance;
there is no hit area. The route to it is previewed, and the name and
description are shown. A left-button press starts the travel without a
confirmation. — R2-ENGINE-431

The travel extends the dotted route 8 points per paint while Cross
animates at the target, with Point1 and Point2 footsteps. At its end the
map closes, posts 0x468 and calls EnterLocation on the target record (the
first available record in route mode). A click or key skips to the end.
— R2-ENGINE-432

In the bodies read, Point2 starts first; each later start is the other
sound, once the current one has no channel, while the route still grows.
Pointing, the press, the arrival, the retarget and the skip start no sound.
ScrollUp and ScrollDn are loaded; the one body that starts them is named by
no direct call or pointer in the EN image (Medium: never run). The pointer over the map is
`graphics\cursors\select`, hot spot (3,3). — R2-ENGINE-5371

The map plays `music\map.wav` from its start. — R2-ENGINE-463

The idle message 0x402 paints the map at most once per 100 ms of
timeGetTime, with no catch-up. If the helpers `L2.02239` and `L2.02240`
both return the route's point count L, a travel ends on paint
max(15, floor((L-8)/8)+1); the helpers are unread and other paint
sources were not enumerated (Medium). — R2-ENGINE-464

Routes run between the index-2 pixels of `PathMap.bmp` (100) or
`UmoirPath.bmp` (81) by least summed segment length. In the EN image town 1 and
mission 10 lie on UmoirPath nodes; the other 47 catalog points lie on PathMap
nodes. — R2-ENGINE-433

Names come from `globalmap.txt` sections `#title<ID>` and `#town<ID>`,
descriptions from `#briefing<ID>` and `#description<ID>`; town 1 and
missions 10 and 20 have no section of their own. — R2-ENGINE-434

The lookup is a substring search that takes the first occurrence, so
`#title10` finds `#title100`; mission 10 is shown only in route mode,
which draws no text. A key found nowhere leaves the name empty and the
text block undrawn. — R2-ENGINE-462

Each line is drawn with the centre flag (EN; Medium for the name's font4 body
and for RU), so the offset 230 from the paint origin is the line centre; the
wrap rectangle (70,48)-(390,200) has the same centre. The wrap breaks
only at spaces and does not stop at the bottom (R2-ENGINE-5166). The name and the description lines take their ink from the fifth draw
argument (Medium): palette 0 of the table object for the name and a global
palette object for the description lines; the name is brown
(65,47,20), the description a ramp from (192,180,120) to (32,32,32) (R2-ENGINE-5166).
— R2-ENGINE-1653, R2-ENGINE-1654

EN and RU run the same bodies with the same resource names; the text
files differ in bytes and share their keys. — R2-ENGINE-435

Of 47 presentation body pairs, 43 are equal after masking and four differ
only in application-field displacements. — R2-ENGINE-466

Set-point stores the point it is given, and the 0x42d arm (for a type-2
record) and the 0x41d arm pass the catalog point of the current record:
the town for 0x42d, the won mission for 0x41d; after mission 20's victory
it is mission 20's point, a PathMap node. That every opening does so is
Medium: other openers of the map were not enumerated. LOAD stores no party point (Medium; R2-ENGINE-5340). —
R2-SESSION-177, R2-SESSION-185

## Inn action and restoration boundaries

The amended local option/refresh contracts distinguish first-seat reset at entry from TALK
retaining the index; the application close-message consumer remains unread. Repeated admitted
keys retain vector elements, while TALK resolves the first copied topic. Missing-section
construction retains the campaign action; empty parsing does not locally close on entry.
Kaarg/druid control-slot reuse is exact within each root, and joined membership is not a
predicate in the read builder/resolver. Complete delivered behavior and EN/RU equality
remain bounded (R2-ENGINE-220, R2-ENGINE-343, R2-ENGINE-496, R2-ENGINE-752, amended;
R2-ENGINE-967, R2-ENGINE-968, R2-ENGINE-969, R2-ENGINE-970, R2-ENGINE-973, R2-ENGINE-974).

The two read hire loops establish a 20-candidate bound, not a complete party limit. Actor and
Group allocation operands are byte sizes. Missing base matches can feed EN second-table
ordinal0; its contents and final constructor result remain unread. Admission/refusal and
complete placement remain Unknown (R2-ENGINE-381, amended; R2-ENGINE-971, R2-ENGINE-972).

Fire locally clears copied bit31 and kind1 TalkTo toggles selection; it does not itself
remove an actor or write SAV. For a received unit update with identity +0x1dc in 1..20 and
state +0x184>1, the read client arm requests bank[531+ID]=0 (High local instructions).
Interpreting this as hire death and composing delivery, departure and the next inn visit remain
Medium; intervening writers remain open. A later successful SAVE transfers the then-current
bank; transferring that zero requires no intervening writer (R2-SESSION-195, amended;
R2-SESSION-367, High transfer request / Medium persistence). Raw bank restoration and prior stored-value
examples establish no first-frame town roster or party. The prior delivery/LOAD Unknowns
remain (R2-SESSION-158, R2-SESSION-195, amended; R2-SESSION-366, R2-SESSION-367,
R2-SESSION-368).

## Campaign flow summary

The Grade column is the weakest cited input. A row marked "when the bank gate is set" adds
its record only when that bank slot is nonzero; the movie is played only when the movie
global is nonzero (R2-ENGINE-423).

| After completed mission | Availability and party change | Departure movie | Grade | Claims |
|---|---|---|---|---|
| 10 | record 20 offered | teleport | High | R2-ENGINE-146, R2-ENGINE-423 |
| 20 | town 2 offered; record 21 offered when the bank gate (slot 772) is set; hire 1 with town 2 | none | Medium | R2-ENGINE-146, R2-ENGINE-380, R2-ENGINE-1592 |
| 30 | none by the departure | stars | High | R2-ENGINE-146, R2-ENGINE-423 |
| 40 | records 50 and 60 offered; identity 23 requested | none | Medium | R2-ENGINE-146, R2-ENGINE-379, R2-ENGINE-1592 |
| 50 | town 3 offered; record D2.00015 offered when the bank gate (slot 780) is set; hire 3 with town 3 | none | Medium | R2-ENGINE-146, R2-ENGINE-380, R2-ENGINE-1592 |
| 60 | record 80 offered; hire 6 with town 2 | none | Medium | R2-ENGINE-146, R2-ENGINE-380, R2-ENGINE-1592 |
| 70 | hire 4 with town 3 | crown after the second of 70 and 80, when the bank gate is set | Medium | R2-ENGINE-380, R2-ENGINE-423, R2-ENGINE-1592 |
| 100 | hire 7 with town 2 | none | Medium | R2-ENGINE-380, R2-ENGINE-1592 |
| 110 | Hall row added at stage768 120 or more, else the next record or the map | output 4 (knights) or 5 (druids), then credits, Hall and menu | Medium | R2-ENGINE-422, R2-ENGINE-1593 |

At stage 30, before mission 30 is completed, the inn offers NPC 22 (TALK topic 30), requests
identity 22 and enables hire 2 with town 2 (R2-ENGINE-380, R2-ENGINE-637, R2-ENGINE-1592,
Medium; R2-ENGINE-380 states this is not a rule that mission 30 occurred). No cited claim
states which mission sets stage 40 or stage 120.

Leaving a town through a gate adds no record (R2-ENGINE-1592, R2-ENGINE-144). A death selects
failure cache entry 2 for the hero and identity 21, 3 for identity 22, 4 for identity 23;
hires send nothing (Medium, R2-ENGINE-525); missions 10, 20, 30, 32 and 40 take general rows
for entries 3 or 4 (R2-ENGINE-1591). Four of ten callees of the victory transition's first
loop are lookups, one (L2.00830) is a probable bag item remover that was not followed and is a
candidate bag writer; the bag and worn items across victory stay Medium (R2-ENGINE-1590).
Saves possible after the ending are Unknown (R2-ENGINE-1593).

On EN hero death, ground-bag handling and effect processing precede the owner check. For the owner's hero, the server increments +0xa54, calls the update helper, calls the character writer and sets HP to -50. Corpse ageing follows the optional campaign failure-reason block on the common death path.
The RU dedicated owner-hero block increments +0xa54, calls the update helper and character routine, then sets HP to -50. RU effect processing remains open. For hero classes, only mode 0 enters the block selected at L2.08815. Equipment removal by its callees and the mode name cooperative are Medium. The alternative at L2.08818 lies outside the cited excerpts. The purse balance and multiplayer death display are Unknown. — R2-ENGINE-1864

The EN return producer reuses the owner's existing hero. For a positive corpse-stage byte it reduces each of the five skill XP values to nine tenths (integer division per school), rebuilds their total and skills, then fills current HP and mana from the maxima. When the byte is zero, the producer returns owner +0x38 directly. It skips the XP helper, both refills, the owner-list append and group creation. Item repair and the final purse are Unknown. — R2-ENGINE-1866

RU a2server.exe applies the 9/10 scaling in mode 0 and in any unlisted mode value (Medium that mode 0 is cooperative, the shipped srv.cfg value, and that the producer caller read is the return tick; only when actor byte +0x13c is above 0). It keeps XP in mode 3 and, in modes 1 and 2, the helper stores skill 70 (the final skill is Unknown). — R2-ENGINE-1909

## Companion names and identities 22 and 23 after LOAD (additions)

In EN SAV every unit keeps its name string and its identity word: SAVE writes the name length-prefixed and the identity word packed in one dword, and LOAD reads both back (R2-ENGINE-3093). The Player's LOAD appends every actor of its groups to its unit list again, so a companion held in a Player group is listed again by the code read, the producer's test finds it at the next inn entry and builds no second one (Medium; one original-written Kaarg save holds identity 23, R2-ENGINE-3247) (R2-ENGINE-3093, R2-SESSION-302, R2-SESSION-296). The identity is the client's name word; with an empty name the client shows lines 21 and 22 of the NPC name text, and a non-empty name is sent instead (R2-ENGINE-3093, R2-ENGINE-910). No writer found gives an existing companion a custom name: names come from the character record, the player character, "Hero" template keys, one unit-creating message, copy and LOAD (R2-ENGINE-3093, R2-ENGINE-910).

In one run of the original (one save, one LOAD, one inn entry) on an original-written Kaarg save holding identity 23, LOAD gave one unit of word 23 with an empty name, the inn entry ran the producer's found arm (the word it searched is not read) and not its build, and SAVE after the visit held the same three units; message 0x49, which makes and names one unit, showed no sender in the immediate scan of EN `allods2.exe` (the calls of its five `push 0x49` rows are unread) (R2-ENGINE-3247, R2-ENGINE-3093). A second EN run on another Kaarg save read the producer's first record word 23, equal to the found unit's `+0x14c`, with no build (consistent with R2-ENGINE-1229) and one unit of word 23 at the save after the visit; that the found arm searched that word is a reading (Medium) (R2-ENGINE-3281, amending R2-ENGINE-3247; R2-ENGINE-1228, R2-ENGINE-3093).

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

## Divergence answers: hire placement, thresholds, raised unit (additions)

- A hire that joins the owner list is placed by party placement when the join flag is set (Medium for a campaign hire; the flag in a campaign is unread); Fire is from older claims (R2-ENGINE-3706).

- Session +0x74: the creator is called with 2 at both campaign starts, 0 at host start and restart, and app +0x5d8 at one more site; init's store +0x74 = (mode < 2) and the map build's (type-0 dword 0x84 > 1) are older claims' (Medium); the callers of L2.00283 are unread (R2-ENGINE-3708).

- A unit raised by Animate Dead: the arm tail stores no timer, caster field or summon key (the calls are unread); the Unit class award slots +0x68 and +0x6c return at once, so a creature's kill of it pays no experience (Medium); of 27 calls through [reg+0x64], 3 are classified; the victory transition detaches it by class (older claims) (R2-ENGINE-3709).

- After Animate Dead places its unit the EN arm sets +0x1a0 = 1, then calls L2.04536 (id), sets the owner, lists, Group, recount and a send call L2.01056 with mask 0xa31fffff (bodies unread); the corpse's health -10001 and mask-1 send are older claims' (RU), not read in EN (R2-ENGINE-3710).

- A building caster leaves the caster list (Session +0x7c, +0x10) by the structure resolver (a blow or Blizzard on its building) or, among the direct calls found, when the whole list is drained: the victory world clear, and L2.15974 (whose callers are shutdown and the container destructor by registry name); its built Unit casts at most once, with mana 0 and no cooldown (R2-ENGINE-1561, 1740, 1562; Medium) (R2-ENGINE-3711).

- The executor step arm sets +9 = 0 and state 0 only when L2.00491 reports the position idle; the common tail returns at once unless the empty-route flag +0x98 is set, then acts on the order in +0x50; a new order is stored by its setter (Medium), and the step arm runs on until the advance routines store 0x80 in the offset bytes (R2-ENGINE-3713).

- The cast message 0x86 carries the caster id (type 0x8b with its cell in place of the id when the caster has class word 0), the spell ID 2n+8, the target id and the delay, and no power; a computer mage draws among the book slots 1..28 that its mana pays, with flag +0xa clear (uniform at divisor 0x8000, Medium) (R2-ENGINE-3714).

Guard setters, command +0x16 stores, effect children, order 12, death sack and shop leave (EN). The Guard A and
Guard B setters call `L2.00441` on each member and store programme 1 or 0x12, the centre and the radius bytes; the
constructors leave a scriptless map unit at programme 0 and post 0; the first later writer is Unknown, and saved
mission-10 files hold programme 18 and a nonzero post (R2-ENGINE-4100, Medium). Among the byte and word stores over
command word +0x16 the constructor's 0xffdc is the one command write read; `L2.17490` stays a candidate because it is
the same word-register store as the RU stamp and its routine is unread; `L2.17509`, `L2.17510`, `L2.17511` and
`L2.17512` are stores of an unidentified local object and are not excluded; `L2.17505` and `L2.17507` are
constructors of other objects; `L2.17513` and `L2.17514` change stack bytes; 605 dword rows at +0x14, 414 of them
stores, are not classified (R2-ENGINE-4101). When the decremented countdown is 0 or below, a loaded transport with a
null first child hands its second child to the effect list with no null test, and the point apply calls its payload
and target with no null test (R2-ENGINE-4102, Medium for play; whether a loaded nested reference can be null is
Unknown, `L2.03455` unread; amends R2-ENGINE-660). Unit +0x50 = 12 has one immediate store, in `L2.02686`, reached
from the stand-down, the programme-3 setter and the call site `L2.13067`; the party placement at the mission entry writes the 12 of the new game's
hero (R2-ENGINE-5850); Player +0x10 comes from the join (R2-ENGINE-4103). A dying EN hero's sack takes the
carried items, +0x78 and +0x74 when present, Human slots 1 to 12 and the rolled item when the roll applies, in that
order, and a sack of 1024 or more items takes no bag (R2-ENGINE-4104; Medium; the RU order carried to EN by masked
equality). A won mission's transition runs the shop's deal leave `L2.00830`, which removes the hero's deal from the
shop's list and calls its virtual +4 with 1, without the undo (Medium); what that call does to items is Unknown
(R2-ENGINE-4105; amends R2-ENGINE-1590 and R2-ENGINE-2339).

Second-game saves set 3 (EN, RU): no party point was found in the save (Medium). An opening of the global map through arm 0x41d, or through 0x42d with a
type-2 record, runs set-point with the current record first. A 0x42d opening with another record type skips set-point and shows the point the process
already held. A start point on no node hands the route search an unset index. An unmatched goal gives an empty route unless the leftover value names a
node (R2-ENGINE-5340, amending R2-SESSION-177, R2-SESSION-185 and R2-ENGINE-433).

## Party producer rows and the win flag (additions)

The party producer looks an identity up by the key 10000 + 10 x identity, in the Humans rows and then in the Units rows. It
uses a stage row only when one of the keys +1 to +9 exists. For identities 22 and 23 none exists, so every stage gives 10220
(Fighter_Hero) and 10230 (Mage_Hero). It stores the identity word and no name; the client shows lines 21 and 22 of the NPC
names, "Igles" and "Dina" in EN (Medium; R2-ENGINE-5430, High / Medium).

The win flag of the 0x41d arm (EN application +0x3e4, RU +0x3fc) is set only by the victory message 0x430 and cleared at town
load and mission entry. A gate leave (0x42d) and a lost mission (the failure page, 0x41e) do not pass through the 0x41d arm.
The first button of the in-game abort page also sends 0x41d; in a campaign it is disabled while the flag is 0, so no campaign
sender was found that reaches the arm with the flag clear (R2-ENGINE-5436, High / Medium; amends R2-ENGINE-422).
An EN run saw that button dead before a win and live after it (R2-ENGINE-5436).

## Tail values and writers (additions)

EN, with values from 25 saves the original wrote, in three sets. — R2-ENGINE-5230

- The pair list holds one Hall row, (1, 1), in every file of the three sets. In them its two
  totals run from 0, 0 before the first win to 1487, 60 in the last file of set 3 (Medium for sets 2 and 3, by provenance).
- A place record is id, kind (1 mission, 2 town) and a rectangle: left, top, right, bottom. Right equals left and bottom equals
  top in every record read. `Scenario.dll` sets the rectangle once, in its catalogue constructor.
- All nine hotkey cells are zero in every file of the three sets.

A queued nested point of a loaded transport acts on tick c or c + 1 for a saved countdown c of at least 1. — R2-ENGINE-5228, amending
R2-ENGINE-660

## Mage support casts, scrolls, sight below zero and the dead hero

- Outside the campaign the client adds two message lines when the player's hero falls below -40 health, rows 0x44 and 0x45 of `patch.txt` (RU drops the first only in a game joined through its connect window with `ishat` and `deathmatch` on, Medium, R2-ENGINE-5582; the EN object holds no `deathmatch`, R2-ENGINE-5677), and deselects the body; no call seen moves the view (Medium). Space then only sends request 0x4b and leaves the panels alone (R2-ENGINE-5484, High / Medium, amending R2-ENGINE-1908).
- In a networked game the dead hero's sack, if one is made, is normally on the map before those lines and before the return (Medium). The cull of surplus sacks skips it; only a pickup takes it (R2-ENGINE-5559, High / Medium, amending R2-ENGINE-5075).

- Second game: a client that is removed by record 0x97 or loses its link closes its windows, ends the mission and opens the session window of its transport; no page tells why (Medium). The RU server has the arm of the Multiplayer Church (R2-ENGINE-5613, High / Medium, amending R2-ENGINE-5436 and R2-ENGINE-1913).
- Second game: the death call of `allods2.exe` makes a hero's sack before it reads a mode, in single player as on a network, without gold. The RU server keeps the worn items in game types 1 to 3; the bag falls in 1 and 2 and stays in 3 (R2-ENGINE-5768, High / Medium, amending R2-ENGINE-5075, R2-ENGINE-1864).
- Second game: no durability was found in items (Medium: byte +0x47 has no known use, copied pointers and worn armour were not followed): no field read is lowered in a fight or by a death (R2-ENGINE-5770, High / Medium, amending R2-ENGINE-5075, R2-ENGINE-2340, R2-ENGINE-1867).
- Second game: a network hero whose body was raised by a spell can still return (Medium: his object is never reused): the raise builds another unit and leaves the hero's health at -10001 (R2-ENGINE-5771, High / Medium).
- Second game: item casts and creature casts reach the client through record 0x86 and its caster arm, but for a fighter who casts from his held weapon, row 11, class word 0 and, for a spell that does not fly, a caster without a data row (R2-ENGINE-5775, High / Medium, amending R2-ENGINE-2807, R2-ENGINE-929).
- Second game (EN): after a conversation the inn is repainted and its page's enter is not called, so the seats stay until the next entry; Medium: repaint callees not listed (R2-ENGINE-5838, High / Medium, amending R2-ENGINE-967).
- Second game: the mask of seen cut scenes is kept in the registry for the whole machine, not in a save (R2-ENGINE-5841, High / Medium, amending R2-ENGINE-423).
- Second game: town 1 and mission 10 are no nodes of the great map's road graph; the travel between them runs on the picture of the allod (R2-ENGINE-5843, High / Medium, amending R2-ENGINE-433).

- Second game: the new campaign's hero holds 11 in +0x50 from his constructor until the entry into mission 10, where the party placement `L2.01851` leads to the store of 12 in `L2.02686`; Player +0x10 and +0x14 are the 64-bit performance counter read when the character is made (Medium) (R2-ENGINE-5850, High / Medium, amending R2-ENGINE-4103, R2-SESSION-599).
- Second game: in the EN `Scenario.dll` a list node that cannot be allocated ends in a C++ exception from the new handler, not in a null (handler set-up Medium); the list code tests no null and no catch was found in the DLL (Medium) (R2-ENGINE-5855, High / Medium, amending R2-ENGINE-218, R2-ENGINE-751).
- Second game: in a network game a hero below -10 health is deselected and the panel draws the two lines for an empty selection (Medium); with the picture panel a creature whose picture level is not shipped ends the program with a message (Medium) (R2-ENGINE-5909, High / Medium, amending R2-ENGINE-5484, R2-ENGINE-5311).
- Second game: a road of the world map is traced from a node pixel (2) over unused pixels of value 1: the first of the 8 neighbours, columns left to right and each top to bottom, no way back, to another node or to no neighbour. The builder walks again from the node while the list holds more than its own point. PathMap.bmp gives 107 roads, UmoirPath.bmp 90 (Medium) (R2-ENGINE-6177, High / Medium, amending R2-ENGINE-433).
- Second game: at a victory a scroll in a kept actor's hand, with its spell object, goes back to the bag; when its reading has begun (state 0xd or 0xe, +0x136 = 0), scroll and spell are deleted. One held with no spell is deleted or lost (occurrence Medium). All timed and continuous effects of the kept units end (R2-ENGINE-6178, High / Medium).

- Second game: a player who leaves by the menu and one who loses his link get the same mark, Player +0xa50; no leave record was found (Medium). The hero is gone 14 to 29 ticks after the server sees the end of the link (Medium); over Winsock the mark is the clock + 300, about 4800 ticks more (EN) (R2-ENGINE-6142, High / Medium, amending R2-ENGINE-5992, R2-ENGINE-3083, R2-ENGINE-5613).
- Second game: units and structures of the map have id 0x6000 + their number; heroes, hired and later made units and every ground sack, of the map too, get the lowest free id from 1; items and effects get no number of their own, 0 when made and unset memory when copied (Medium); the units and structures of 14 original mission saves agree (R2-ENGINE-6150, High / Medium, amending R2-ENGINE-950, R2-ENGINE-857).
- Second game: the road net of the global map is made anew from its picture at each opening of the map and freed at the close. The table is N by N for the N nodes found, without a limit test. Each search resets the best path and empties the shown route before filling it (EN; RU bodies equal) (R2-ENGINE-6496, High / Medium).

- Second game: `-latency` (50 to 10000 ms) is told to the server at a join; `-timeout` (1 to 120 s, else 15) limits the waits for the join, a mission's entry and the upload. Without the word a DirectPlay link's limit for a record without an answer is 3 s, raised to 16 s on modem and TCP/IP (R2-ENGINE-6555, High / Medium).
- Second game: the ground pictures are read again for each map and let go at its end (Medium). `graphics.res` holds rows 0 to 12 of the 32 a map can mark; a marked row without files ends the program, by the code's shape with a box (Medium). The lens table stays to the end of the program (R2-ENGINE-6556, High / Medium).
Before TalkTo 30 the modeled route has 2 EnterInn and 3 LeaveLocation calls. Before TalkTo 79 it has 9 and 27 respectively. Live order remains Unknown. (R2-SESSION-304)

EN if hero loss and instant 5 are both visible at the result test, reason 2 precedes the script reason (R2-ENGINE-624). Same-tick visibility remains Unknown. (R2-ENGINE-1591)

Both editions of mission 20 put the victory node on trigger 8 and the 772 write on trigger 3 (R2-ENGINE-041). Bypassing the latter in play remains Unknown. (R2-SESSION-108)

EN the +0x6c transfer in L2.01660 belongs to Pointer (R2-ENGINE-2757). Membership of the static shop owner in the saved graph remains Unknown. (R2-SESSION-157, R2-SESSION-187)

EN inn dialogue uses indirect text calls. Stage admission does not resolve whether a warning precedes expiry. (R2-SESSION-174)

- Second game: no server record replaces the key that the client gave a structure from the map (EN; a unit record with a structure's number: Medium) (R2-ENGINE-857, High / Medium).
- Second game: a talk takes the first unit with the speaker's number in the client's table; an Inn's NPCs are deleted when the Inn is left (R2-ENGINE-7145, R2-ENGINE-1230, R2-ENGINE-1231, R2-ENGINE-1232, High / Medium).
- Second game (EN; RU but the client record arm): a turn sends one record with the final heading and the number of steps; the client eases the picture, and a spell keeps the direction reached (R2-ENGINE-7151, R2-ENGINE-929, High).

## Static cases and limits


- EN mission 50 can add 52 if unit 44 reaches positive health at a scan before departure. The initial zero does not unlock it. (Medium, R2-ASSET-192, R2-SESSION-305).

- EN mission 30 attempts the hero and identity 22 from (12,14), plus hire 2 if selected and available. Final cells depend on draws and occupancy. (Medium, R2-SESSION-255).

- EN and RU map 40 leaves identity 23 with player 3 before departure on the installed trigger path. (Medium, R2-SESSION-301).

- EN campaign allows 60 before 50. Ordinary first town 3 arrival after 50 stores stage 60, 70 or 80 depending on prior departures. (Medium, R2-SESSION-293).

- EN cold LOAD shows the fourth Druid category for both 770 values. Ordinary 1 leaves it empty and 2 admits stock if the matching grid was saved and filled. (Medium, R2-SESSION-154).

- EN town LOAD restores saved groups and hire flags separately. Stage 30 Kaarg offers 22, 2108 and 2110 plus eligible hires on inn entry. Mission creation uses selected available hires. (Medium, R2-SESSION-368, R2-SESSION-158, R2-SESSION-191, R2-SESSION-196).


## ROM2 conditions in play

- The EN and RU scripts can set 772 in mission 20 and 780 in 50 to 1. In 110 the last executed write to 779 sets 0 or 1. A path without a write retains its input. (R2-ENGINE-424, Medium).
- EN reason 4 follows the normal defeat route to the load page and usually the menu. A waiting event can restore the lost map. Neither continuation transfers that party to town. (R2-ENGINE-746, Medium).
- EN a fresh 10230 build with mana 70 predicts class 0x24, Fire 25, Astral 10, other schools 0, Uncommon None Shoes and None Dress. The first town save depends on intervening changes. (R2-ENGINE-745, Medium).
- EN and RU Hire toggles an independent flag for kind 1. Seven shipped keys and twenty selection slots do not prove a simultaneous party cap. Other kinds produce rejection text. (R2-ENGINE-971, Medium).
- EN controlled identity 22 joins on Inn entry before TALK and is distinct from hire 2. A town file before entry need not contain him. (R2-ENGINE-637, Medium).


## Static findings and limits

EN game0010, Medium assuming successful catalogue rebuild and ordinary victory. LOAD gives 754=3, 772=0, current and sole available mission 20. Departure removes 20 and clears current. Town 2 is added, mission 21 only if 772 has become nonzero. Entering town 2 clears 754 and leaves 772 unchanged. See R2-SESSION-890.

EN, Medium for the whole transition. At each health from -10 through 0 the update preserves hire availability. A selected eligible hire becomes 2 on ordinary departure and town LOAD keeps it, but the mission actor is detached. An already zero bank entry stays zero. See R2-SESSION-195, R2-SESSION-367.

EN, Medium for file lookup and the installed error handler. With no unit for speaker 23 the fallback requests fmage body -57. A failed open reports a fatal load error with the file name and takes the abort path. Exact dialog visibility depends on the handler. L2.04016 and L2.04020 are read now: signal 0x16, then exit 3 on the returning path. This replaces the Medium on the exit code for that path only. The slot +0x94 handler, the visible box and the absent key opening as 0 stay Medium. See R2-ENGINE-729.

EN, High for the cut in R2-ENGINE-5257, Medium for the live human bindings in talk 70. Copy (36,140) to (108,232), 72 by 92, at (8,7) of the 88 by 108 box. See R2-ENGINE-730.

EN, Medium for other screens assuming continued rendering. No immediate in-mission removal on the traced path. The hero can remain through a blocked send or retry until removal with 0x97 after the clock passes the mark. Winsock adds 300 clock steps. DirectPlay TCP/IP stops a client over 65536 queued bytes; equality alone passes. Delay depends on link and scheduling. See R2-ENGINE-5992.

- Second game: at a mission's start EN moves a flier the map placed for the player to the drop and RU leaves him; walkers stay; no installed campaign map places such a flier (R2-ENGINE-530, High).
- Second game: 164 of 353 items of the players in 36 saves hold a key other than 0, and several share one (EN) (R2-ENGINE-6150, Medium).

## Two scrolls during one wind-up

After the second setter, unit +0x64 still names Spell 1, +0x68 holds item 2 and command +0x30 names Spell 2. SAVE writes only the current hand as an item through +0x68. Missing Spell keys leave zero on the unit and the old command word. The missing records in play remain Medium. (R2-ENGINE-7684)

## What a second scroll order costs

The first release, or a cut after the action is restored, destroys the second scroll in the hand. The second cast stays ordered in the command (R2-ENGINE-7684).

## Second game: a lost player, shop, orders, routes and fallen units

- Second game: the 49 mission records have distinct kind and id, so handing a listed mission out again adds no second record (R2-SESSION-033, High / Medium / Unknown).

## Worn picture order

The figure uses a class-specific order independent of the stored slot sequence. A fighter's two-handed slot zero draws last in place of slot one (R2-ENGINE-730).
