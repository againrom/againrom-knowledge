# Writing SAV files

[Format reference](format.md) · [Document](document.md) · [Application state](application.md)

A writer must satisfy the byte grammar and the relations between saved
objects. Opaque fields still need their actual state values; the grammar
does not supply a complete set of safe defaults. — SAV-WRITERAUDIT-380,
SAV-WORLDFRONT-432

## Emission sequence

1. Prepare Player/Group/actor and nested-object values. Preserve the intended
   alias graph and distinguish saved-address keys from gameplay IDs.
2. Emit the [document programme](document.md) in order: head, Player graph,
   dead list, shape byte, selected world half and trailer.
3. Include direct base/embedded serializers as well as tagged references.
   Each Player includes Groups, settings32 and Diary; each Unit includes all
   raw blocks and selected optional members.
4. For a world document, use the external ALM baseline and emit the saved
   terrain/cell overlays, terrain key, session4374 and counted world objects.
5. Emit `0xBADFACE1`, its global dword and trailer state400. Pad an odd logical
   endpoint by one byte, compress words and prefix `outWords`.
6. Write magic, placeholder `blobEnd`, version `0x0BAD0002`, `blobBytes` and
   blob. Patch `blobEnd` to the blob endpoint. Append label256, YA1 and the
   complete campaign record.
7. Validate physical/decoded intervals and the relations below. Loading the
   graph does not by itself validate the values consumed by the next action.

Archive indices are assigned by first use. Saved-address definitions need
unique nonzero keys; a reference uses its target's key and that field's
specific lookup timing/policy. The missing-key rule is narrowed by field:
Token's named resolver writes null, while stage-zero order repair retains the
raw key. `SAV-DOC-053`'s 7-of-18 endpoint count, its attribution of every
failure to a Unit subtree and its reading of the 400-byte tail as codec padding
are withdrawn; its top-level order stands. — SAV-FRAME-021, SAV-CODEC-022,
SAV-DOC-053, SAV-FULLREAD-252, SAV-ARCHREL-253, SAV-PTRMAP-035,
SAV-HUMRESUME-460

A frontend SAVE (mode 2) onto an existing name writes the file in place: the document writer opens it with create, write and exclusive flags, which empty it (High: the library bodies are read), writes the 16-byte header and the block, patches offset 4 and closes; the frontend driver then reopens the same name read-write without create, seeks to the end, appends the 0x100-byte label, the state store and the campaign record, and closes. No temporary name, copy, delete, rename or flush appears in the windows read and the census of rel32 calls to seven library routines (the span `L20789..L20790` of the driver is unread, no census of indirect calls through import slots was made, and the caller `L08402` of the document writer is in SAV-2201), so a stop after the first open leaves an empty or partial file. — SAV-1628 (amended)

A SAVE that fails says so in no words. A name that cannot be created leaves the
earlier file whole, and the writer's answer is not looked at. A full disk throws
an error at the write: the earlier file is already emptied, and what was written
stays. If the room ends within the document, the dword at offset 4 is still 0. The
player of a game SAVE gets an empty system box with the stop sign (Medium) and
plays on. Nothing
is deleted or tried again. A failed write of the server's own save ends the
program (Medium). — SAV-2201

## Required relations

Preserve actor Diary arrays independently and retain the intended archive
aliases. The typed member reader admits an existing object, so actor ownership
does not require a distinct allocation. A bounded search found no ordinary
actor-owned array consumer, but does not justify omitting its state. — SAV-847,
SAV-982, SAV-984

The fixed six-entry XP tail ends before actor `+1e4`. A conditional index6 in
the located progress expression aliases that Diary pointer word; ordinary
reach is unmeasured. Do not infer an extra safe slot from the expression's
missing local upper check. — SAV-983

| Surface | Writer obligation |
|---|---|
| Envelope | `blobEnd=16+blobBytes`; blob includes u32 `outWords` |
| Word codec | Even decoded length, exact word count, complete opcode operands |
| CArchive | One shared class/object index; correct typed base; intended null/new/alias references |
| Player/Group | Intended owner/hero relations and head-to-tail actor order; early Group references need already-bound targets |
| Position | Matching terrain key for the named world rebind; coordinates/list position do not substitute for identity |
| Terrain | External baseline precedes overlays; cell keys correspond to block rows with static bit5 |
| Spellbook | n-1 reference operations for slots 1..n-1, each representing its intended object or null |
| Unit/Humanoid/Human | Six raw blocks, order list, presence-gated members, Humanoid XP and thirteen references |
| Shortcuts | Canonical kind-6 array holds four dwords /16 bytes |
| World application state | Producer emits Fog and Projectiles; empty Projectiles still includes FreeIndex and IDs |
| Campaign | Exact count/field order; shared count for the two mercenary-count arrays; MapPoint relation; NUL-inclusive marker strings |

A lookup can null a miss or retain its raw word, and some lookups occur only
after other objects load. Do not replace these rules with one generic fixup.
— SAV-GRPLOAD-560, SAV-GRPOWNER-561, SAV-TOKENLOAD-092, SAV-CELLLOAD-112,
SAV-UNITPROG-156, SAV-HUMAN-043, SAV-SPELLBK-041, SAV-ORIGFAULT-335,
SAV-PROJSTORE-428, SAV-CAMPPROG-071, SAV-CAMPPOS-072

## What the original write path drops or mutates

Three places in the write path can emit fewer elements than the structure
holds. The equipment skip is a non-loss and the spellbook skip is a loss.
The empty-Group prune has a bounded final population.

The writer selects Player+28-zero lists. A zero Group member count reaches
removal with the live Player+24 receiver before file/archive construction.
The iterator saves its successor before returning the current Group.
These predicates, receiver and local call order are High. The prune targets
live memory rather than a serialization copy; its composed final saved
population is Medium. Complete empty-Group exclusion and post-SAVE file/memory
agreement remain unestablished through unread Player iteration, Group cleanup
callbacks and archive/file effects. Atomic snapshot and failed-save memory
state remain Unknown. The inner serializer still includes every Group its
current list presents, including an empty one.
— SAV-1029, SAV-ROSTER-024, SAV-1251, SAV-1234, SAV-CITYSTORE-516

The equipment array's skipped index 0 is not a loss. Over the whole image, the
indexed form of that displacement is 18 instructions in 10 owners; exactly two
of them can leave a non-null element, and one refuses a slot number of 0 at its
own first test while the other runs inside the `1..12` loop. Every other indexed
write stores zero. The slot is never filled, so skipping it drops nothing. The
census finds only instructions whose encoded displacement is `0x198`; a write
through a previously computed address would not appear in it.
— SAV-1029, SAV-CARRY-050 (death-container identity clause partially
retracted; the twelve worn slots stand), ITEM-EQUIP-006

The Spellbook's skipped index 0 is writable storage rather than unreachable
storage, so whatever occupies it is dropped, and the difference from the
equipment array is one guard instruction. The array setter has no test of the id
at all beyond one against the current size: a short array is grown to `id+1` and
the element stored unconditionally. The serializer then writes the element count
and emits references from index 1, so an element at index 0 is written as a
count with no reference. It comes back null rather than as residue: the load
arm's own resize allocates the new span and zero-fills it through a call whose
middle argument is the literal 0.

Of the 33 sites that reach the setter, 25 push a literal id inside the spawn
routine and one more pushes a literal outside it; a further site in the spawn
routine takes its id from a table and skips the whole construct-and-store when
the value is 0 or less. Seven sites push a non-literal index, and one of the
seven was traced to that index's origin: the teach-spell effect arm uses the
product of the effect's own magnitude field and the routine's second argument as
the array index, its two preceding guards test only for a missing book and an
already-occupied slot, and a zero factor yields index 0 — not a truncation
artefact. The spell object built on that path is returned unconditionally; its
id resolver takes a zero arm, emits a message and returns normally. The other
six non-literal sites were not traced and neither add to nor subtract from this.
Whether shipped effect data ever supplies a zero factor is Unknown: no
effect-table census has been run, and no preserved save witnesses a Spellbook of
count 1.
— SAV-1029, SAV-SPELLBK-041, MAGIC-BOOK-002, MAGIC-SPELL-001

`R0842` has no direct call site and no image dword. Seven of the eight direct calls of the 0x1c array constructor are followed by a `+0x140` store, one inside `R0656`; which routine builds a generated companion is not read. — HERO-274

Three of the eight sites allocate only when `+0x140` is 0 (`L21951`, `L21953`, `L21954`); `L21952` tests the
dword `R0476` returns for slot `0x30` (`R0476`'s body is not read), `L21955` a positive word `+0x9c`, and the
load arm `L21957` a nonzero byte read from the archive, each without reading `+0x140`; `L21950` tests nothing
(`AI-843`, not re-read here) and the factory `L21956` tests nothing (High / Medium). — HERO-277

## Values without a complete authoring contract

| Fields / relation | Known rule | Remaining Unknown |
|---|---|---|
| Human live values and modifiers | Restored literally; named later consumers may read before derive | Complete current-state producers, first consumer and safe residual values |
| Human constructor tails | Named constructors preserve `bc/bd` and clear `fc/fd` | Intervening writes and first-SAVE values |
| Player/Group/Diary raw fields | Defined widths, ownership and field-specific LOAD rules | Safe arbitrary defaults and complete city-consumer prerequisites |
| Tavern campaign lists | [Shelf, unlock and pool filters](campaign.md#tavern-eligibility-and-selection); empty collection selects -1 | Live stock publication, preserved selection/lifetime and full click order |
| Eleven world-head values | Constructor zero, literal restore, named conditional consumers | All-path first-SAVE values and unnamed consumers |
| Position/cell keys | Defined relations and class/path-specific repair | First use on paths without repair; safe unresolved-key placeholders |
| Session and trailer raw state | Exact transfer and named repairs | Unnamed field meanings and valid new-state values |
| Terminal campaign | Same counted grammar; credits/FAME close chain and gated reset/menu; selected F2/SAVE-dialog inhibition | Normal SAVE availability, current or retained campaign/documents, and native LOAD acceptance |

Definition rows describe initial data; accepted current values are not
necessarily derivable from those rows alone. Constructor zero, a zero seen in
a save, or another save's accepted value is not a general default.
— SAV-HUMLOAD-445, SAV-HUMGAPS-449, SAV-HUMFIRST-465, SAV-HUMNEW-505,
SAV-900, SAV-LIVEPROD-413, SAV-WHEADLIMIT-525, SAV-TOKENLOAD-094,
SAV-CELLLOAD-113, SAV-790, SAV-791, SAV-892, SAV-928, SAV-929, SAV-932

The received Diary word cache belongs to a separate client object. Its
opcode186 replacement is a runtime projection, not an additional field in
the serialized Diary grammar. Preserving both saved Diary arrays remains
necessary; constructing a client cache does not prove native LOAD delivery,
first refresh or panel redraw. — SAV-DIARY-042, SAV-995, SAV-998

Terminal UI receiver bindings identify credits and the common manager;
conditional dismissal selects FAME, then a menu message that requires a zero
remaining UI mask before campaign reset. These are local instruction relations.
The selected F2 and SAVE-dialog opening controls admit mask0/1, excluding
retained credits/FAME bits. A separately aligned message442 SAVE call has no
local mask test, so those controls do not prove global SAVE unavailability.
No native terminal output supplies safe current-state values or a later LOAD
acceptance witness. — SAV-970, SAV-971, SAV-972

## Compatibility and extensions

Structurally complete no-world files can load and later fail on the shop
route. The responsible value/consumer contract is not fully identified;
Player/Group/Diary and Human state cannot be declared independently sufficient.
Reducing the party can also leave an authored mission's hero reference
unresolved. Native next-action behavior remains a separate check from framing.
— SAV-ORIGVALUE-399, SAV-LIVEPGD-415, SAV-ORIGMISSION-400

The known descriptor programmes do not define runtime-built or unregistered
derived serializers. Nonminimal primitive encodings have known reader arms,
but do not establish complete malformed-file or allocation acceptance.
— SAV-READPOP-255, SAV-CONTSER-189, SAV-758

Keep original field widths/order and the six Human skill/XP slots. Added
fields require a versioned extension outside these fixed programmes.
Unrecognized YA1 entries can survive a raw registry write but have no general
fresh-application-SAVE preservation guarantee. Label residue, physical suffix
and decoded alignment are likewise not specified extension storage.
— SAV-HEROXP-063, SAV-CAMPPROG-071, SAV-915, REG-102, SAV-EXTSURV-239

The client gate `R0240` (one route) lets a unit read a spell book only when it is a unit of the local player whose client flag word has the mage bit `0x2` and whose
received known-spell mask `+0x1c` lacks the book's spell; the read is command `0x22`, the server's item use deletes the
book, and a spell already known is not taught again (`ITEM-353`, repeated-read outcome Medium).
Of two copies of a new book one remains, one second apart or in quick succession; only two releases inside one pacer step use up both. (ITEM-353)

First-game Sack cell-record slot at SAVE: the cell-record serializer `R1521` writes the 52-byte payload raw, so slot `+0x10` is saved as the Sack live address for world-made and authored Sacks (`MOVE-338`, High / Medium).

In EN runs of mission 10 the Sack slot held the live address at mission start and after a drop; LOAD kept the Sack ids
and stored new addresses (MOVE-436).

## Bytes no constructor stores in a hired Human (first game)

- A first SAVE of a hired Human carries allocator residue in actor `+0x6c`, `+0xbc/+0xbd`, `+0x12a/+0x12b`, Token `+0x08` and
  Position `+0x06`; no fixed value is the original's (Medium) (SAV-1785,
  SAV-HUMNEW-505).

## Waiting commands and hired Units (first game)

A mission SAVE neither runs nor writes the command records that wait for the next sub-tick. The file holds the world and the server purse before them. A LOAD drops the records of the running session. (SAV-1951, High / Medium)

The hire writes no Token `+0x08`, Position `+6/7`, actor `+0x6c`, `+0xbc` or `+0x12a` of a Unit, and no Token `+0x0e` of its Weapon. That the bytes in a file are allocator residue is Medium. After LOAD the binder reads Token `+0x08` as an id. (SAV-1954 as amended, High / Medium)

ROM1 EN and RU hire assigns the one-based type at `+0x14c`. SAVE stages it
as a dword at `+0x148` (High). Of 14,975 actors in 242 original saves,
208 have a nonzero type (Medium for the total, including 1,282 indirect
readings). The 25 nonzero `+0x44` keys repeat the same hero and four
mages in five files. Three mages are dead. High for these fields, Medium
for an earlier LOAD as the source for the four mages of another Player.
(`SAV-1954` as amended, `SAV-2238`, `SAV-1545` as amended)

Of 34 saves, only three EN saves of mission 150 (one battle; original authorship Medium, `SAV-1141`) give one nonzero number to several actors: 128, held by two siege units of the human
Player and by a map unit; none of the 31 with recorded authorship does. The map unit wins after a LOAD, and no script of the map names 128. (SAV-1963, High / Medium)

24 saved hired Units of row 26 hold the constructor's weapon row 0x1a, item word 0xf11a, insert index 10000 and actor `+0x4c` = 0. Only `+0x50` differs from its start value 0x0b; it is read as the action clock of a running mission, not a value of the hire (Medium). That these units were hired is Medium. (SAV-1953, High / Medium)
