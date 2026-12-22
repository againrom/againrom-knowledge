# SAV Token and Position

[Format reference](format.md) · [Object programmes](objects.md)

## Token head

Every Token-derived body begins with these 37 bytes, serialized by
`R0950`. Player and Diary do not have this head.
— SAV-TOKEN-034, SAV-MEMBER-036 (its unread-classes Unknown superseded by
SAV-EMBED-039)

| Body offset | Type | Source | Meaning |
|---:|---|---|---|
| `0` | raw 12 | `*(this+10)` | Position object below |
| `12` | u32 | `+04` | Runtime id; see [Token `+04` runtime id](#token-04-runtime-id) |
| `16` | u8 | `+0c` | Registry/definition selector; class-specific use |
| `17` | u16 | `+0e` | Type word; Human LOAD compares it with `0x21` |
| `19` | u32 | `+08` | Low word is the map-unit ID on the mapped producer path; on an Item, see [Item Token `+08`](#item-token-08) |
| `23` | u16 | `+18` | Recipient publication mask in located send paths |
| `25` | u32 | `+1c` | Item value/price; other classes' meanings Unknown |
| `29` | u32 | `this` | Object's saved-address identity key |
| `33` | u32 | `+14` | Saved-address reference, actor owner on the actor path |

Both archive arms transfer the stated widths. Coincident runtime offsets in
another object are not the same field. Token `+18` is also Unit `+18` because
Unit calls Token without adjusting `this`. The mask is not a class discriminator. — SAV-OBJ-014, SAV-ID-015, SAV-TOKEN-034,
SAV-636 (its no-named-reader-or-writer clause is partially retracted; the byte
identity stands), SAV-653, SAV-654, SAV-678, ITEM-VALUE-115,
SHOP-CONSUME-073

`+14`'s "actor owner" meaning is established for the actor (Unit/Human) path
by a spawn/placement-time assignment writer, not by construction: Token has
four own constructors, not two — two zero-constructors, a copy constructor
and an owner constructor — and every construction path traced for the
`SpellEffect`/`Effect` lineages (`SpellEffect`, `PointEffect`, `AreaEffect`,
`SpellTransport`, `Effect`, `Effect_DirectDamage`) reaches one of these four;
the two zero-constructors write the field to zero, the copy constructor
copies it from a source object, and the owner constructor writes it from an
argument. `Unit`'s own constructors reach the same shared layer and write no
`+0x14` of their own. A separate runtime writer, outside every construction
path, zeros an already-constructed object's own `+0x14` inside a
removal/detach routine — so the field is not exclusively a construction-time
default, and whether that runtime zero is the same "owner" meaning cleared
on removal or a liveness-adjacent meaning is Unknown. Over the 70 saves
admitted for that count, nonzero is observed only on `Effect` (18 of 192
instances, one save, an independently confirmed original) and resolves,
every instance, to the `Human` object that structurally contains that
`Effect` — reached through an equipped `Armor`, `Weapon` or `Shield` record
in that `Human`'s own body — a self-referential owning-actor back-pointer,
not a `Player` and not the separate `SpellEffect+0x3c` caster field. Four of
the other five classes show one saved instance each, all the constructed
zero (one of the four drawn from a ROM1 resave of a produced document rather
than an unmodified original); `SpellEffect` has no record in the admitted
corpus at all. SAV-1058 is partially retracted for claiming both SpellEffect
bases call the first Token constructor; its two Token `+14` zero stores
remain valid. — SAV-1058, SAV-1059, SAV-1060, MAGIC-219

`Token::Serialize` is the only archive arm that stores or loads `+14` of Item,
Armor, Weapon, Shield and Effect; other routines read and write it at run time
(the removal routine's zero store, the copy constructor), and their census was
not made. SAVE writes the live dword, another object's address. LOAD replaces
it at once with the object its key names among the keys read so far, the
record's own key included, else 0. That a key defined later in the archive or
absent from the file ends as 0, and that the next SAVE writes that 0, is Medium
until the population of the key map is read. Which routine gives an Item or
Effect a non-zero `+14` is Unknown. — SAV-1376

In 107 corpus SAVs without `Againrom` state records, 1,499 of 10,675 Item-class
and Effect records carry a non-zero `+14`: 1,319 name an earlier Player, 118 a
Sack, 56 a Human defined earlier (whether it is the Human whose body holds
the record was not tested), and 6 name no earlier object. In the 32 files
labelled original only 24 Armor and 8 Weapon are non-zero, each naming a
Player. The 70-save population of SAV-1059 and the 107-file population of
SAV-1377 differ, their counts are not the same measurement, and SAV-1059 is
unchanged. — SAV-1377

## Token `+04` runtime id

One 65,536-bit bitmap at `L06793` gives `+04` to actors, Buildings and
Sacks, and the Outpost field `+0x80`. Its allocator returns the lowest clear
bit; bit 0 is never given. Two searches for a counter-shaped store to
`[reg+4]` found no routine that gives an Item, Effect or SpellEffect an id
(Medium: a store through a computed pointer is outside both). A zero
constructor stores 0; the copy constructor does not write `+04`. The non-zero
values the corpus holds on Items and Effects, which SAVE writes and LOAD reads
back, are unexplained: heap residue is inferred, and runs of values one apart
in archive order are not what residue predicts. Projectiles use a separate
counter. — SAV-1368, SAV-1369

| Class | Given by | Released |
|---|---|---|
| Actor | the actor creators and the tick-list insert | corpse decay stage 5 (then `+04` = 0), party removal |
| Building | the Building manager add | Building destructor, when `+04` is non-zero |
| Sack | each Sack constructor | Sack destructor, at once |
| Outpost `+0x80` | each Outpost constructor | never |
| Item, Effect, SpellEffect | none found (Medium) | never |

— SAV-1368, SAV-1370

World LOAD clears the bitmap to bit 0 before the player list. Each
Token-derived record then marks its non-zero saved `+04` by its low 16 bits
in archive order, Items and Effects included; no LOAD path gives an id anew.
The order of the lists (Players, Buildings, SpellEffects, map, Sacks) is
taken from earlier reads that SAV-1371 cites, including SAV-1337; that nothing
between them gives or marks an id is Medium.
Each Sack's `CreateObject` takes the lowest clear bit before its `Serialize`
replaces `+04` with the saved value, and that bit stays marked. After the
archive the binder builds one Outpost per opcode-0x10003 check, each taking
a bit into `+0x80` and an id into `+04`. The first id given after LOAD is the
lowest bit this leaves clear, not the lowest id the saved owners leave free.
— SAV-1371, SAV-1372, SAV-1373

Over 116 distinct corpus SAVs no non-zero id repeats across Actor, Building
and Sack records; Item and Effect values fall inside and outside that set,
and 453 of them exceed `0xffff`. No corpus SAV holds an Outpost record. —
SAV-1374, SAV-1369, SAV-1373

## Item Token `+08`

On an Item, Token `+08` is a pending pickup-announcement flag. Pickup sets it to
1 and a merge ORs it into the retained Item. The compact item-record writer
publishes it as record bit `0x40` and then stores 0. The client's
carried-container arm posts a "Picked up" line for that bit. Both archive arms
copy the word literally, so a saved 1 survives LOAD until its first
publication, the only clearing writer located. — SAV-1114, SAV-1115

A hero's sack pickup clears the flags it stamps before it returns: its
publication to the owner runs the compact writer over every pack item. The
Item constructor stores 0, and no shop, equip, removal, drop, cull or map
construction path read writes the word, so on those paths an original STORE
holds 0. Writes reached only through virtual calls are outside that search
(Medium). — SAV-1390

## PointEffect and SpellTransport cast construction

The selected PointEffect chain reaches Token `R0923`; the selected
SpellTransport chain reaches Token `R1009`. Both reach the three-field
Token reset and zero `+14`. Their direct constructors do not write Token
`+08` or `+0c`. The embedded-list construction at `+20` does not overlap
those fields. The shared SpellEffect layer writes type word `+0e=0`.
These are direct instruction facts, not universal first-SAVE values.
— SAV-1068

PointEffect copies target Position through `L05872`; SpellTransport copies
its Position argument through `R1010`. The native transport caller passes
caster Position. Both copy `+00..+05` and `+08..+0b`, leaving destination
Position `+06/+07` untouched. Token's saved-address key is the allocation's
address, not a constant field default. Allocator contents, alias/callback
writes and changes before the first SAVE remain Unknown. Direct admission
fills PointEffect `+0c` from the Spell; it does not fill the transport's own
`+0c`, and neither selected path fills its own `+08`. — SAV-1068, MAGIC-225

## Position

| Position offset | Type | Meaning |
|---:|---|---|
| `+00` | u8 | Cell X |
| `+01` | u8 | Cell Y |
| `+02` | u16 | Explicit packed cell `(cellY<<8)\|cellX` |
| `+04` | u8 | Sub-cell X; named constructors initialize `0x80` |
| `+05` | u8 | Sub-cell Y; named constructors initialize `0x80` |
| `+06` | u16 | Bytes left unmanaged by the named constructors/copies |
| `+08` | u32 | Caller-supplied terrain pointer/key |

Accessors return `fullX=256*cellX+subX`, `fullY=256*cellY+subY`.
The u16 spanning `+00/+01` and explicit `+02` encode the same cell in the
normal producer relation. The archive copies all 12 bytes, including bytes
that constructors/copies omit. LOAD overwrites the fresh current-terrain
pointer before terrain reconstruction. — SAV-TOKENPOS-074, SAV-TOKENPTR-075

At a town STORE and after a town LOAD, a kept actor's terrain word `+08` is
the address of the terrain the mission-end cull deleted. — SAV-1393

No named constructor/copy/lifecycle path assigns a meaning to `+06/+07`.
Zero is a Medium-confidence authoring placeholder for those two bytes only;
a preserving reader retains them. Aliased/bulk copies and unwitnessed runtime
paths remain outside that conclusion. — SAV-TOKENPOS-074, SAV-TOKENLOAD-095

## Identity map

Token LOAD binds the saved key to the object just constructed in the map at
`[L00285]+0x88`. The trailing reference uses `R1371`: missing key
becomes null. Player's own key and Diary's trailing reference use the same
map at their named sites. A writer assigns a unique nonzero key per defined
object and references the target's key. Archive indices and map-unit IDs are
separate. The null-on-miss rule is narrowed to these named resolver sites;
Position, cell and order repair use the different policies below.
— SAV-TOKEN-034, SAV-PTRMAP-035, SAV-ARCHREL-253

Reference-repair policies differ by field:

| Field or family | Hit | Miss / zero |
|---|---|---|
| Token trailing `+14`, named Player/Diary/Group references | Replace with live pointer | Null at their named resolver |
| Position terrain `+08` | Replace with live terrain | Retain saved word |
| Ten cell-payload object fields | Replace with live pointer | Retain saved word |
| Stage-zero order keys and mover `+7c` | Replace with live pointer | Retain saved word |
| World-lifecycle Unit `+40/+64/+68` | Replace with live pointer | Null |

Use the exact call-site rule, not one generic fixup for all u32 fields.
Position's nonzero key must agree with the terrain record for the named
world-rebind route. Zero or a dummy pointer is not a general substitute.
An unresolved nonzero Position key remains unresolved; coordinates or record
order do not supply a replacement.
— SAV-IDCENSUS-254, SAV-TOKENLOAD-092, SAV-CELLLOAD-112, SAV-HUMRESUME-460
(its reference-repair shorthand is superseded by these field-specific rows),
SAV-GRPLOAD-560, SAV-847, SAV-908

## Reach of Position repair

World LOAD registers terrain, then dispatches live/dead actors and top-level
SpellEffects through their lifecycle hooks. Sacks load after the earlier
live-list construction and do not receive that pass. The complete loader has
no Building/loaded-Sack manager callback and establishes no nested Item/Effect
walk. City/no-world LOAD constructs no terrain and calls no such manager.
— SAV-TOKENLOAD-093, SAV-TOKENLOAD-094, SAV-CELLLOAD-112, SAV-DEADLOAD-125

Building, Outpost, Tavern, Shop and Sack serializers contain no direct Position
rebind/clamp call after their base body. Building/Sack tick bodies are empty.
Building placement/removal reads cell X/Y; Sack reads the packed cell, with
terrain supplied separately. Nested callbacks, later resave and actual first
Position use remain Unknown. — SAV-POSLOAD-140

## Session entry and later sends

The later session join walks Building and Sack managers. Both senders read
cell and sub-cell through full-coordinate getters. Sack sends full words;
Building shifts right eight and emits cell bytes. Neither sender uses packed
`+02`, unmanaged `+06` or terrain `+08`. Earlier Position use can precede
these mandatory-prefix consumers. — SAV-POSTLOAD-221 (its no-world corpus
count is superseded by SAV-SUFF-300; the sender result stands)

Before entry, nonzero campaign `+6b8` can call the ordinary wrapper
`R0147`; nonzero server `+2c` admits the same sub-tick used by normal pacing.
It increments the counter, drains commands, dispatches world entries and the
global tick list. The zero campaign arm executes no tick. Queued/computed
callbacks can precede the later sender even though Building/Sack `vt+18`
bodies are no-ops. — SAV-FIRSTTICK-348, SAV-FIRSTTICK-349,
SAV-FIRSTTICK-350

Actor entry mask `-1` can admit equipment/container traversal, subject to
class, recipient ownership and type gates. An Item's Effects require nonzero
appearance `+40`; plain Item `+1c==-1` bypasses the common Effect walk.
Automatic Sack entry does not visit its container. Pickup drains quantity-one
Items, can deep-copy Effects on a split, deletes the source container, nulls
Sack `+40`, destroys the Sack and requests another gated actor send.
— SAV-POSTLOAD-222, SAV-POSTLOAD-223

## Recipient publication mask

| Operation | Token `+18` rule |
|---|---|
| `L08643` | Return intersection with Player `+2c` |
| `R0676` | Return 1 if that intersection is zero |
| `L08644` | OR recipient bits into the field |
| `R1624` reset | Zero `+18`, `+1c` and `+4` |
| Located revoke sites | AND with complement of recipient bits |

One revoke site immediately republishes. Other send paths use a dedup test,
a positive intersection test or inline OR. A null recipient means one send per
participant; the store of all bits behind that branch cannot run. An actor's mask is
0 or a union of the participants' bits `1 << (slot & 15)`: 0 or 2 in the
single-player files read, and LOAD restores the saved word (SAV-1847). Zero therefore records current revoked/unpublished state, not
proof that publication never happened. Terminal stage does not determine the
mask; revoke and republish can change it during the actor lifetime.

The bit means that the participant already got the whole object. The
once-per-full-tick walk sends each live actor and sack to every participant whose bit is
clear, with no sight or distance test, and the send sets the bit. Join, owner
change and one resend clear it. Only the senders, the document writer and a copy
routine read it (Medium: 16-bit operand census). — SAV-1848, SAV-1715, SAV-1716

The complete class lifetime remains Unknown.
— SAV-678, SAV-653, SAV-664


## Attached-effect notification type

For an attached status, +0x0c identifies the spell and +0x0e is separately
serialized. In six map-141 files of one party and one session, 100 of 113
attachments carry type zero and 13 carry 38, 54 or 56; the first file was
written by Againrom, the second is its owner-attested resave by the original,
and the parents of the other four are Unknown. The counts are snapshots, not
independent samples; original-only ancestry is unproved. — SAV-1397

All 23 child unit/spell pairs occur in the known loaded parent. Eleven timers
fall by the clock delta 628; twelve do not. Ten of those twelve have parent
timers above 628 and retain type 0, fitting recast of live type-zero records.
The other two have parent timers 195 and 39 and type 54, fitting expiry and a
fresh cast. This is a timer fit in one file pair; casts were not observed.
Parent presence alone does not determine the type. — SAV-1397

In the same 113 attachments, Token +0x04 is zero in all 100 type-zero records
and nonzero in all 13 nonzero ones. Kind +0x3c is 0 in 9 of those 13 and 17
in the 4 haste records. Type +0x0e is one of at least three fields differing
between records interpreted as inherited versus freshly cast. Token copy
calls constructor L08171 and does not copy +0x04; that constructor is unread.
— SAV-1397

Jump table L03242 selects cast-body branches writing 2*spell_id+8 for rows
5, 10, 15, 16, 18, 22, 23 and 24; other branches write 2*id+9. That body hands
the object to R1046 or R0652. No listing shows it reaching attachment
R0612; the cast-to-attachment join rests on the 13 nonzero records equalling
2*row+8. Fresh attachment locally copies its incoming type; same-id refresh
has no explicit replacement store to the retained type or kind. — SAV-1397

The attachment routine sends the incoming effect's type at cast time
(L03096), before its same-id search; this is not the retained record's type.
No read path here establishes a loaded record's +0x0e reaching that sender.
The sender copies the low type byte to message +0x0c. A client window starting
inside a function at L17481 reads a byte at message +0x0c as a key; that this
is the opcode-0x88 message the sender builds is not read. A notification
discrepancy after LOAD is a hypothesis. These local EN/RU listings are one
image. Confidence remains Medium; actual object removal and complete client
draw remain Unknown. — SAV-1397

## Effect construction rows

`R1049` has 18 rel32 call sites and `R1047` (the parsed `Effects` text) 8. In the 15 to 36 instruction windows after the
`R1049` calls no store has displacement 4 and the kind `+0x3c` is stored as 0x29, 0x2a, 0x31, 0x15 or from a register
at 8 sites and not at the other 10 (Medium for those 10); stores after a window's end are not excluded (SAV-1679, High /
Medium). The constructors store 0 (MAGIC-EFFECT-015, SAV-1369), but SAV-1369 records non-zero `+0x04` in 1,839 of 3,535
saved Effect records, unexplained. MAGIC-EFFECT-015 counts eleven arms calling `R1047` against 8 rel32 sites here; the
reading of those 8 as the directed eight stays Medium.
— SAV-1679

First-game Sack cell-record slot at SAVE: the cell-record serializer `R1521` writes the 52-byte payload raw, so slot `+0x10` is saved as the Sack live address for world-made and authored Sacks (`MOVE-338`, High / Medium).

In EN runs of mission 10 the Sack slot held the live address at mission start and after a drop; LOAD kept the Sack ids
and stored new addresses (MOVE-436).
