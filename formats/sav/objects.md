# SAV object programmes

[Format reference](format.md) · [Encoding](encoding.md)

Each row is an ordered body programme after its archive tag. `Base` means a
direct call to that base serializer; it adds no tag. Widths exclude the tag
and any newly introduced class descriptor. Offsets name the runtime source.
— SAV-MEMBER-036 (its unread-classes Unknown superseded by SAV-EMBED-039),
SAV-CLASSSER-172, SAV-CONTSER-188

## Token-derived bodies

| Class | Ordered body after its base |
|---|---|
| `Token` | [37-byte Token head](token.md#token-head) |
| `VirtualCaster` | Token; u8 `+3c`; raw 6 from buffer pointed to by `+40` |
| `Unit` | [Unit programme](actors.md#unit-programme), beginning with Token |
| `Humanoid` | Unit; raw 24 from `+1cc`; `objref` at `+198+4*i`, `i=1..12`; `objref` at `+1e4` |
| `Human` | Humanoid; own store arm adds no bytes |
| `Effect` | Token; u8 `+3c`; u8 `+3d`; u32 `+40`; u8 `+0c` |
| `Effect_DirectDamage` | Effect; raw 24 from `+48` (shares its shape with the [attack block](actors.md#unit-programme); only `+13/+14/+15` have a located writer here) |
| `SpellEffect` | Token; u8 `+40`; u8 `+41` |
| `PointEffect` | SpellEffect; `objref<Effect>` at `+48`; raw u32 `+44` |
| `AreaEffect` | SpellEffect; u8 `+48,+49,+4a,+4b`; u16 `+4c`; `objref<Effect>` at `+44` |
| `SpellTransport` | SpellEffect; `objref<SpellEffect>` at `+44`; `objref<AreaEffect>` at `+48`; u16 `+4c` |
| `Item` | Token; `list32<Effect>` at `+20`; u16 `+40,+42`; u8 `+44,+45,+46`; u16 `+48,+4a`; u8 `+47` |
| `Shield` | Item; raw 22 from `+50` (its own store arm is empty; this transfer is inherited/shared) |
| `Armor` | Item; raw 22 from `+52`; u8 `+50` |
| `Weapon` | Item; raw 24 from `+52`; raw 22 from `+6a`; u8 `+50`; `objref` at `+80` |
| `Building` | Token; raw 22 from the embedded record at `+4a`; u8 `+40`; u16 `+42,+44,+46`; u8 `+48,+60,+61`; u32 `+64,+68` |
| `Outpost` | Building; u32 `+84,+88,+80,+8c`; `Count(n)`; raw `8*n` from embedded `+6c` |
| `Tavern` | Building; u32 `+9c` |
| `Shop` | Building; u32 `+70`, the value cap |
| `Sack` | Token; u32 `+3c`; direct [container](items.md#container) at `*(+40)` |

Sack's gold scalar is current `+3c`, the same source its pickup body reads.
Its named serializer calls Token serialization, writes/reads four gold bytes
and serializes the existing container. This direct join does not establish a
native post-LOAD pickup or a queue-time SAVE result (MENU-095; for the latter see SAV-1951).

These sequences are the schema-1 `.data` Token lineage. PointEffect LOAD
immediately remaps its trailing raw `+44` key: hit installs the pointer;
miss writes null. No extra bytes are consumed. Outpost's array has only the
`CObject` runtime descriptor; its element meanings remain Unknown.

Building's raw block is `+0x4a..+0x5f`, a 22-byte record embedded in every
Building and zeroed by its constructor; it ends before `+0x60`. The former
`+0x52` base (`SAV-BLDG-037`, partially retracted on this point) put raw
positions 14, 15 and 18..21 on `+0x60`, `+0x61` and `+0x64..+0x67`; they are
`+0x58`, `+0x59` and `+0x5c..+0x5f`. Both arms move the raw block, then
`+40,+42,+44,+46,+48,+60,+61,+64,+68`, each to its own offset, so LOAD
leaves the separate fields' saved values in `+0x60..+0x6b`. — SAV-1385

No Building-family store to `+0x4a..+0x5f` was found after the constructor,
so an original Building writes zero there unless a LOAD brought other bytes.
Over 116 distinct files of the lawful saves directory (2,437 records)
positions 0..13, 16 and 17 are always zero. The 40 files whose path records the
original as writer (889 records) hold 22 zero bytes in every record. The 902
records with a nonzero byte at position 14, 15 or 18..21 lie in 24 files whose
writer is not recorded as the original (3 labelled engine, 21 unrecorded); each
such byte equals the `+0x60`, `+0x61` or `+0x64` byte the `+0x52` reading maps
there. No claim about the original rests on those 24 files. Which program first
wrote those bytes is Unknown. — SAV-1386

Outpost `+0x88` counts down to the next build of its `+0x6c` actors and then
reloads from `+0x84` (120 when an entry is set). After each build it runs
the instant whose index `+0x8c` holds when that is not negative. The
constructor stores -1; `R0431`, a builder that runs only in nonzero mode, is
the only code found that stores a new link there, and the serializer restores a
saved one. In mode zero the link comes only from a SAV that holds an Outpost
record, and no corpus SAV holds one (`MISSION-099`, `SAV-1374`). The period in
seconds is not read here. — SAV-1388

While `[server+0x2c]` is nonzero, the tick stepper runs the list walker after
the actor list once per 16 sub-ticks, at old sub-tick phase 12; the walker calls
slot `+0x14` of each element. The walked list is the container that the
Outpost builders, the check binder and the `.ini` reader append to, up to later
stores into `server+0x68` that were not excluded (Medium); that no Outpost is on
the second list walked at the same phase is Medium. The receivers of the other
173 slot `+0x14` call sites were not read, and the routine `L19015`, which also
calls the same pair and loops the per-sub-tick pass, is not read as to whether
it runs. The slot `+0x14` bodies of the Building and Shop classes read
(`R0538`, `R1724`) create no spell effect (SAV-1457); the Outpost body
reaches the instant dispatcher `R0262`, which calls temporary-caster wrappers
(SAV-1388, MAGIC-235), and whether it starts a spell effect is Unknown. The
archive creators of a load call none of the three cast-time effect constructors;
each has one caller, inside the cast routine, so an effect they build after a
load comes from a cast (High / Medium). No routine read ticks the type-9
structure caster (Medium; register-held calls are outside the census), and LOAD builds
none (UNIT-615). The AI
pass walks the caster list and casts from each caster's payload cell; no other
reference to a caster was found (Medium).
— SAV-1409, SAV-1427, SAV-1429, SAV-1457, SAV-1458 (partially retracted), SAV-1459, SAV-1860

LOAD appends each Building to the list and places no footprint: the cells come from
the saved cell records. The post-load steps have no call for the Building list. Session entry
then sends every Building to the entering Player, whatever its mask (Medium that no other
service runs). — UNIT-560

The countdown routine holds while the group record for the Outpost has
members, falls by one per run otherwise (list identity Medium), builds at an old
value of 0 or less and reloads from `+0x84`: with a reload of 120 the period is
121 runs. The serializer restores `+0x84`, `+0x88`, `+0x80` and `+0x8c` raw for
an Outpost record in the stream; world LOAD also builds the map's Outposts
through the binder (`SAV-1373`), and no corpus SAV holds an Outpost record
(`SAV-1374`), so no restored `+0x88` was observed. Whether the group record
survives a LOAD is Unknown. — SAV-1410. After a LOAD the saved count goes on at the first sub-tick 12 (SAV-2148).

On LOAD the check binder appends one new Outpost per opcode-`0x10003` node after
the Building container was restored, and does not read the container. Its
`+0x84` is the node's `+0x54`; its `+0x88` is `0x78` when the node's group has
members and is written by no store read otherwise. A saved Outpost of the same
node would therefore coexist with the new one, if a save holds a binder-built
Outpost; callees of the arm are unread. That a LOAD route also runs the session
start `R0512` is not read for routes other than the Load click. The next
phase-12 run decrements a restored `+0x88` unless the group record has members;
whether a record survives is Unknown. — SAV-1430, SAV-1428. By reading (no run; Medium), after a LOAD the restored and the new Outpost both stand (SAV-2148). A binder-built Outpost without members has no owner and faults on its first run (SAV-2148).

Eleven stores write an Outpost's `+0x80`, `+0x84`, `+0x88` and `+0x8c`: the
constructor helper, the entry setter, the countdown, the multiplayer builder and
the binder. No path from an attack, a capture, an owner change or a script instant to
them was read; four further in-zone stores belong to other routines by the nearest
call target; the stores outside four zones are not classified (Medium). — SAV-1431

After a LOAD a Building's width, height, blocking mask and attach mask are its
own saved `+0x60`, `+0x61`, `+0x64` and `+0x68`; the definition setup that
reads the authored row and the placement loader are not run on the routes read,
and the world LOAD reads the `.alm` map. The blocking of a cell right after LOAD
comes from the saved cell planes and records, not read here. — TERR-299

`SpellEffect`'s own row, and the three rows built on it, list every field
that class family's own `Serialize` touches beyond `Token`'s own head. The
shared base these rows reach first, `Token::Serialize`, touches only
Token-head fields; it never touches `+3c`. — SAV-CLASSSER-173,
SAV-CLASSSER-174, SAV-CLASSSER-175, SAV-1054

For the selected PointEffect and SpellTransport cast constructors, the common
SpellEffect bytes are explicit stores: `+40=0` and `+41=1` in both reached
base variants. PointEffect's direct caller replaces `+41` with 1 exactly when
cached Spell `+0a` is zero; the transport caller does not replace its own
common bytes. A child and its transport therefore need not carry the same
`+41`. These constructor/admission sources do not establish first-SAVE
invariants: allocation/alias boundaries and later writes remain Unknown.
— SAV-1069, MAGIC-ATTRGATE-118, MAGIC-225

A SAVE made while a player's Fire Ball flies holds the ticks left at `+4c`. After the LOAD the count goes on and the ball bursts at its cell (Medium: one save). At a creature of size 2 under an attack order the file holds a point that fits its place plus 127 on each axis (a walking ogre; at rest the ball in memory has fine 255, 255); the burst after the LOAD is there (High / Medium). — SAV-1155

A cast-built SpellTransport is allocated through `R1147`, `R0747` and
`R0722`, with no zeroing in the windows read. Its Token `+08/+0c`, the
PointEffect's Token `+08` and both Positions' `+06/+07` have no store on the
cast path read. The original's `game0018.sav` saved a pending cast with these
fields nonzero (transport `+0c`=0x47, `+08`=0xa; PointEffect `+08`=0xa), so
a zeroing allocator with no later writer is excluded. The heap call has flags 0 and
no tick writer was found, so allocator residue supplies them (Medium).
— MAGIC-413, SAV-1068, SAV-1940

Direct delivery-2 admission supplies the caster's Position `+10` to
SpellTransport's Position-copy constructor chain. Its inspected tick body
does not move that Position. The nested PointEffect separately copies the
target Position. The transport's caster-origin Position persists as the
12-byte Token prefix at body offset 0; it is separate from the visible
projectile's class-dependent start. Native ordering, aliases and SAVE/LOAD
continuation remain Unknown. — MAGIC-266

`Effect_DirectDamage`'s raw 24 bytes at `+48` are not a separate shape: the
same constructor family that builds the [attack block](actors.md#unit-programme)
at live `+a6` and base `+114`, and the same resolver pair that reads the
live `+a6` copy, reach this span too. The positions those resolvers read
(`+00`, `+0e`..`+15`) carry that block's own `toHit`/`dmgBase`/`dmgSpread`/
`active` names, structurally present but with no located writer here; the
six skill `u16` at `+02`..`+0d` are named from the shared constructor alone,
and no located reader touches them at either embedding. Only `+13/+14/+15`
(damage minimum, spread, school) have a located writer for this class, by
five near-identical setters dispatched from the spell-apply routine; LOAD
copies the raw 24 bytes as one transfer and does not re-run them, so a
reloaded effect's damage triple is frozen at save time regardless of which
construction path built the object. `+16/+17` have no located writer beyond
the shared constructor's own partial zero-init and no located reader at
all. The class's descriptor creator field (`SAV-TOKENLOAD-093`) is a bare
wrapper around the same constructor a live cast uses directly. The archive's
own dispatch mechanism that reads a class's creator field during LOAD is
traced generically for the `SpellEffect` lineage — `CArchive::ReadObject`
resolves the class descriptor and calls through its own `+0xC` field
(`SAV-1055`) — but `SAV-1055`'s own raw descriptor-dword read does not cover
this class's own descriptor, so that generic mechanism is corroborated for
`Effect_DirectDamage` only by `SAV-TOKENLOAD-093`'s own separate reading,
named above. One
corpus-witnessed record (n=1 of 31 SHA-distinct preserved saves) agrees:
`+00`/`+0e..+12` are `0x00`, `+13/+14/+15` are `0x04/0x04/0x01`, and
`+16/+17` hold nonzero save-time heap residue, `0xc6/0x02`.
— SAV-MEMBER-036 (its unread-classes Unknown superseded by SAV-EMBED-039),
SAV-HUMAN-043, SAV-CLASSSER-172, SAV-CLASSSER-173, SAV-CLASSSER-174,
SAV-CLASSSER-175, SAV-CLASSSER-176, SHOP-SAVE-015, SAV-1032, SAV-1033, SAV-1034

A Building's `+0x46` is a word that no routine found sets; it is nonzero in 62 of 601 records of the labelled original files. `+0x48` is
the row's `scanRange`, `+0x60` and `+0x61` the size, `+0x64` and `+0x68` the cell masks (Medium for the missing writer and reader).
A Weapon's `+0x80` reference is a Spell exactly when the Weapon has a castSpell effect, in 70 of 70 party Weapon records of the
labelled original saves.
— UNIT-376, SAV-1757

## Fixed extents and variable extents

| Class | Body bytes |
|---|---:|
| Spell | 9 |
| Token | 37 |
| SpellEffect | 39 |
| VirtualCaster, Effect | 44 |
| Effect_DirectDamage | 68 |
| Building | 77 |
| Tavern, Shop | 81 |
| PointEffect | At least 45 |
| AreaEffect | At least 47 |
| SpellTransport | At least 45 |
| Outpost | `95+8*n`, or `99+8*n` with a wide Count |

The minima for reference-bearing records use null references. A reference can
instead introduce a class and nested body. Item is 53 bytes **including** its
u32 Effect-list count, plus the encoded Effect reference entries:
`37 Token + 4 count + 12 scalar bytes`. Unit has a 603-byte fixed part and is
at least `609+L` with its name of length `L` and three null references;
Human adds at least 24+26 bytes.
Counts, strings, presence flags and nested references move the endpoint.
— SAV-MEMBER-036 (its `Human` clause amended by SAV-HUMAN-043's thirteen
references; its unread-classes Unknown superseded by SAV-EMBED-039),
SAV-HUMAN-043, SAV-UNITLEN-045, SAV-CLASSSER-173, SAV-CLASSSER-176

Building's Token map-unit ID joins the authored type-4 record. Its 77-byte body
is fixed; only SAV-BLDG-037's raw-block base is partially retracted (SAV-1385).
— SAV-BLDG-037, SAV-1385

A structure destroyed in play keeps its Building record. Word `+0x42` is 0, the
maximum `+0x44` and the other fields are unchanged, and the record count equals
the map's authored type-4 count. The footprint cell keeps its Building key and
block rows in the one observed case. In the 7,232 records and the one destroyed
structure's record and cell, no ruin flag appeared; no whole-document search for
another marker was run. An authored placement word of zero also stores HP 0, so the
type-4 word is needed to tell the two apart. No negative HP was observed in one
destruction event, which cannot tell the unclamped physical writer from the clamped
consumer. That LOAD restores the HP word is inferred from the serializer, not observed. — SAV-1163, SAV-1164, SAV-1165

The health word that the Building publication arm sends is word `+0x42`, or 1000
when `+0x44` is zero; the arm skips a Building whose word `+0x0e` is zero. Whether
LOAD invokes an introduction is Unknown. — SAV-1166

## Non-Token schema-1 bodies

| Class | Ordered body |
|---|---|
| `Player` | [Player programme](player.md#wire-fields) |
| `Diary` | `Count(n)`, raw `4*n`; `Count(m)`, raw `2*m`; u32 owner key |
| `Spell` | u8 `+08,+09,+0a`; u16 `+0c`; u32 `this` identity key |
| `Spellbook` | u32 `+18`; u32 `n` from array `+04`; `n-1` references for indices `1..n-1` |
| `TableLine` | CString at `+4`; direct CDWordArray at `+8` |
| `CMultiShopShelf` | Empty |
| `CMultiShopInstance` | Empty |
| `CMultiShopTemplate` | Empty |

Spellbook index zero is omitted in both directions. Each slot has its own
reference operation; new Spell objects and aliases follow the intended graph.
— SAV-DIARY-042, SAV-SPELL-044, SAV-SPELLBK-041, SAV-CONTSER-188

A loaded Spell keeps the saved word at `+0x0c`, the mana cost the cast charges, with no refresh found (Medium: the book walk that rewrites `+09` after LOAD is not shown to leave `+0x0c` alone); a fresh Spell takes the table's column 1 low word. — MAGIC-574

A Spell's stored `+09` range byte is restored by LOAD. In the EN LOADs
measured (a hero with a Spell book, the `0x46` subtype-3 sender path), the
book refresh at the first sub-tick rewrote it, so the stale byte did not reach
a cast order. A LOAD with frontend `+6bc` = 3 and a town LOAD are Unknown.
EN `game0021` stores Teleport `+09` = 1; a SAV the original wrote after two
casts stores 3.
— MAGIC-420, SAV-1361. A LOAD always sends the record that refreshes the reach.

TableLine's grammar is for the descriptor-created base object. Other vtables
advertise the same descriptor and some use different serializers; those
unregistered derived programmes are not covered by this row. The three
CMultiShop slot-2 bodies are `RET 4`. Shop's own programme excludes stock.
— SAV-CONTSER-189, SAV-CONTSER-193, SHOP-SAVE-015

## Schema-0 bodies

| Class | Ordered body |
|---|---|
| `CStringArray` | `Count(n)`, `n` CStrings |
| `CDWordArray` | `Count(n)`, raw `4*n` |
| `CWordArray` | `Count(n)`, raw `2*n` |
| `CByteArray` | `Count(n)`, raw `n` |
| `CMapStringToString` | `Count(n)`, `n` pairs of CString key and CString value |
| `CMapStringToOb` | `Count(n)`, `n` pairs of CString key and `objref<CObject>` value |
| `CDib` | BMP file header[14], info/palette[`bfOffBits-14`], pixels[`imageBytes`] |

Both maps walk current bucket chains without sorting. CMapStringToOb values
participate in the shared archive index. Diary directly dispatches its two
arrays and therefore emits no class tag for them at those sites.
— SAV-CONTSER-189, SAV-CONTSER-190, SAV-CONTSER-191, SAV-CONTSER-192,
SAV-DIARY-042

CDib flushes the archive and writes through the underlying file. Store writes
`BM`, `bfOffBits=0x36+4*paletteCount`, `bfSize=bfOffBits+imageBytes`, a 40-byte
info header, palette and pixels. LOAD requires `BM`, obtains the middle size
from `bfOffBits`, and uses nonzero `biSizeImage` or the padded-row formula for
pixels. It does not validate `bfSize`. — SAV-CONTSER-192

## Embedded collections

| Source | Body | Meaning |
|---|---|---|
| Unit `+15c` | `Count(n)`, `n*u16` | Static packed-cell route |
| Unit `+178` | Same | Dynamic packed-cell route |
| `*(*(Unit+158)+90)` | Same | Actor order's own patrol path |
| Group `+20` | Same | Meaning Unknown |
| `*(*(Group+3c)+4c)` | Same, after raw AI80 | Group AI path |
| `*(Unit+140)` | Spellbook, presence-gated | Known spells |
| Diary `+04/+18` | CDWordArray / CWordArray | [Diary](diary.md) |

The unnamed word-list class uses vtable `L08172`, constructor `R1545`
and serializer `R1546`. Each saved element is node `+8`; nodes themselves
are not saved. Runtime append grows the pool by ten nodes and teardown frees
it. LOAD uses that same append path. The Unit route elements are packed cells
`(y<<8)|x`; actor-order and Group paths have separate identities.
— SAV-EMBED-039, SAV-WLIST-040, MOVE-ROUTE-004, SAV-630, SAV-631, SAV-632, SAV-633, SAV-634,
SAV-GRPPATROL-570

## Programme scope

The tables cover the known creator-backed schema-1 game and schema-0 runtime
programmes. Schema `0xffff` descriptors with null creators are not
stream-creatable. Runtime-built, copied and aliased descriptors, plus an
unregistered derived object advertising TableLine's descriptor, remain outside
these programmes. — SAV-CLASS-033, SAV-SERPOP-047, SAV-READPOP-255,
SAV-CONTSER-189

44 list classes of the player's side have a stream routine that no save, load
or character file was found to reach (Medium). — SESSION-392

A base programme can execute within a derived body without its own class tag.
An embedded programme can likewise execute without a descriptor. Absence of a
class name from a save does not make that programme unreachable.
— SAV-PRODDIRECT-207

## Saved cast continuation

SpellTransport's final u16 at runtime+4c is its remaining delivery counter.
The serializer preserves it beside the two typed children. Its own post-load
method calls the Position rebind and dispatches each child's own post-load
hook, without resetting the counter.
Tick subtracts1 and, when the signed result is<=0, enqueues the child, clears
both child fields and marks the transport retired. Natural game0018 contains
counter4 in its pending PointEffect/DirectDamage transport. Conditional isolated
store/load/tick execution agrees; native full-process resumption and first-frame
scheduler ordering remain Unknown. — SAV-CASTCONT-1006

The two typed children are bound during LOAD to a freshly resolved archive
reference, not a raw copy of an on-disk value: the serializer's own LOAD arm
calls the same typed-reference resolver used for every other archive
reference in this format, once per field, with each field's own class
descriptor. The post-load method's own child repair is entirely
the child's own doing — it null-guards each field and, only when present,
dispatches that child's own post-load hook; it does not itself write either
field. Both fields are therefore set exactly once, during the LOAD arm, and
never rewritten afterward on this path. — SAV-1042

The class remains a single-digest corpus witness (`game0018.sav`) after an
independent re-run of the population `SAV-1037` already searched (129 paths,
76 SHA-distinct); no writer path in that population emits a second one. The
one witnessed record is resolved into a live object by the archive's own
per-element load loop for the container holding it, through the identical
typed-reference mechanism named above. — SAV-1043

A SpellTransport, and the child it hands off on delivery, are held alive by
the same single container every directly-cast PointEffect/AreaEffect uses —
not a transport-private list — confirmed by instruction comparison at all of
Tick's own registrar calls, not assumed from the shared function name.
— MAGIC-197

Over a corpus more than double the size searched when the above was
established (129Asg& save paths / 76 SHA-distinct, against the prior 55/31,
a population that includes at least a dozen documented or self-named
project-produced fixtures, none of which contributes a hit), the witness
count for SpellTransport, PointEffect and Effect_DirectDamage is unchanged:
one distinct digest, the same `game0018.sav`. n=1 stays n=1. AreaEffect,
previously a zero-witness class, now has one: a record in a separate save,
ROM1's own output but written from a document this project had modified
before ROM1 loaded it. Neither the record's own graph position (a direct
cast, or a nested reference reachable through `SpellTransport+0x48`'s own
`objref<AreaEffect>` above) nor its fields were decoded; not graded.
— SAV-1037

For a load-time binding to resolve at all, a writer must have put something
on the wire for it. The generic archive object writer takes a null pointer
and a real object pointer down two different paths: null becomes a bare
zero-value tag with no class information at all; a real object either
becomes a compact back-reference index, if this exact pointer already
occurred anywhere earlier in the archive, or, on its own first occurrence,
the object's own class descriptor followed by a recursive dispatch into that
object's own Serialize — but only when that class descriptor has not itself
already been registered by an earlier object or class write anywhere in the
archive. Objects and classes share one running index counter, not two:
class registration (`CArchive::WriteClass`) reads, stores into and
post-increments the identical counter object registration
(`CArchive::WriteObject`) uses, so a class already written once, by any
object, is thereafter referenced by every later object of that class as the
same compact back-reference index a repeated object pointer gets, never a
second name write; the LOAD side mirrors this in the identical shape for
both `ReadClass` and `ReadObject`. The same generic mechanism, not a
container-specific or class-specific one, serves both the container's own
per-element writes and a SpellTransport's own two child writes. Within the
five writer/reader bodies this mechanism was traced through, a null
child and a never-otherwise-assigned back-reference index are the identical
wire value, by construction of the running index counter's own starting
point; no other code that writes into that counter, or might reset it
mid-archive, was searched for, and whether the allocator itself guarantees
a never-indexed slot's zero value, versus every traced write path merely
producing that result, is Unknown. Every write call therefore writes
something; nothing is silently omitted for a null child. — SAV-1047

SpellTransport's own STORE arm calls this generic writer unconditionally on
both typed child fields, with no null test anywhere in the arm; whichever
child is absent at STORE time, the writer still runs and still writes the
null case above, not nothing. The class hierarchy a load-time typed
reference depends on (SpellTransport is a SpellEffect, one hop) is
confirmed by a direct read of the class descriptor chain, independent of
the base-Serialize-call route used elsewhere in this section. — SAV-1048

Neither PointEffect's own post-load hook nor AreaEffect's own contains any
call to the shared list's registrar or its append primitive, in either
class's own complete body. This extends the SpellTransport finding above —
LOAD-time field binding is a one-time event, and the post-load method's own
repair is entirely the child's own doing — to the other two classes in this
family: no post-load hook anywhere in this family re-registers a
doubly-referenced child into the shared container, each hook only
null-guards its own class-specific field and, when present, dispatches that
field's own post-load hook once. Across all three classes, LOAD-time field
binding and LOAD-time container membership are each set exactly once, and
no post-load hook revisits which owns which. — SAV-1050

## Saved usable-structure state

The local well-charge decrement and switch-state toggle both mutate Building
word +0x42. Its serializer places that word at decoded body offsets 60..61
and maximum +0x44 at 62..63, little-endian, excluding archive tags and class
descriptors. LOAD restores both words and rebinds the definition pointer
without running setup. These are body offsets, not compressed SAV positions.
Native use/SAVE/cold-LOAD replay, later script writes, first notification and
selector-66 receiver/collection persistence remain Unknown. A verified well
or switch use followed by SAVE and cold LOAD would settle the first boundary.
— UNIT-156


## Bounded attached-effect population

Seven owner SAVs contain 420 Effects: 113 Unit.effects members and 307 other
records. Their exact class census has no SpellEffect-lineage object. The nine
numeric census tables reproduce byte for byte. This bounded population remains
Medium and does not establish a class-reachability limit. — SAV-1395

The read Unit/Effect list and archive bodies transfer each attachment without a
spell-kind filter. Mode-1 records with remaining counters above 1 pass the listed
isolated first-tick expiry tests. Whole LOAD-to-first-action retention remains
Unknown; source +0x44 is omitted and the containing list supplies the target
association. The read Unit post-load body does not touch Unit+0x20; the
Effect post-load hook calls the unread R1595. A missing display mark does
not prove object removal. — SAV-1396

Of the three dword stores of 2 at `[reg+8]` outside the order code, one is an AreaEffect field (Distribution 5) and two write records of `L21227` and of the third argument of `R0535` (callers unread); no read routine stores pending order 2 for a Prismatic Spray, whose caster holds its own Group or, built by `R0914`, none (AI-1277, High / Medium).

PointEffect byte `+0x41` is 1 from both SpellEffect base constructors and `(Spell+0x0a == 0)` from the one builder store `L06026`, is saved and loaded with the effect, and when 0 skips the tick's credit stores and struck-hook call, so the tick's credit stores and hook call are skipped for a Defensive point spell; the child's resolver path is separate (AI-650, MAGIC-637; MAGIC-643, High / Medium).

When a Building's computed damage reaches its HP, `R0653` releases the entries of the world list `+0x10` whose Position word `+2` matches (`R1146`) before it returns, and the strike `R0563` then stores only HP minus damage at `+0x42` before its conditional notify; no other field store is in either body (`UNIT-258`, High / Medium; the release loop of `SAV-1458` (partially retracted) is read whole there).

## Effect owner and transport residue (first game)

- An effect's owner is not saved. In play it keeps the raw caster pointer after the caster dies, and the dead caster's
  object is still allocated on the dead list; that no routine clears the pointer is Medium; a caster with `+0x3c` = 0 is never stored (SAV-1787). The mission end ends every effect on the party, so a dismissed mage leaves none in force (MAGIC-1100).
- After its caster's player left a network game, an area spell keeps the caster in its inner effect while Poison and point spells drop him (AI-1897, amending MAGIC-1100).
- A cast-built SpellTransport comes from an uncleared small-block pool, and no constructor, cast or tick store reaches
  Token `+0x08` and `+0x0c`. The values of a first SAVE are residue (Medium) and are not fixed (SAV-1789, MAGIC-413).
- In two saves of the same cast the SpellTransport fields Token `+0x08` and `+0x0c` held different leftover values
  (SAV-1883, High for the two saves).

## Who sets the saved fields of areas and transports (first game)

| Field | AreaEffect | SpellTransport |
|---|---|---|
| `+0x08` | 0; 1 with a time; 2 for distribution 5 | nobody |
| `+0x0c` | spell id | nobody |
| `+0x0e` | 2 x id + 9 | 0 |
| `+0x44` | payload | carried effect |
| `+0x48` | paint mark: 0, then 1 by the first paint | a reference, 0 |
| `+0x49`, `+0x4a`, `+0x4b` | radius; direction / 32; stage from 0 | not saved |
| `+0x4c` | 16 x time + 16 x power / 10, or 0 for distribution 5 | distance / speed; 10 for spells 13 and 14 |

"nobody" is Medium. — SAV-1940 (High / Medium)

Each Spellbook slot holds a Spell of its own in play (Medium). A LOAD shares one only when the file names it twice. — MAGIC-902 (High / Medium)

## Readings of routines without a claim (first game)

- First game: a LOAD makes each of the 28 game classes from its name, by exact text and exact schema. An unknown name, another schema or a wrong class ends the whole LOAD (Medium for the whole LOAD in every case); no object is skipped (SAV-2011, High / Medium).
- First game: saved arrays and lists come back in their old order. In a saved keyed table each chain comes back reversed (Medium that all 12 tables do so). A count is a word; 0xffff is followed by the count as a dword (SAV-2012, High / Medium).

## Ten named questions about the first game

- First game, start files of missions 10, 20, 30 and 41 as the original writes them: 29 fields have no origin found; many Unit and Human fields are tied to the map and `Data.bin` only by repeating for one map record and row (Medium). Free for a writer, for no constructor read stores them (Medium): position `+06` of every object; Unit `+bc`, `+bd`, `+12a`, `+12b`, `+6c`; Building Token `+0c` and `+46`; Sack Token `+08`, `+0c`, `+0e`. In the Groups of player 1, `+1c` and AI `+0a`, `+0b`, `+24`..`+2c`, `+44`, `+48` are left from before (writer Unknown). The cost and height planes are not in the file (SAV-2017, High / Medium).
- First game: 21 write and read routines of lists, arrays and tables stand only in class tables; no save or load reaches them (Medium). An inn's men for hire and a shop's shelves and customers are held in such containers and are not in a save. — SAV-2043

- First game: the script's number tables are not in a save. A LOAD fills them from the numbers of the loaded units, groups, players and structures; the last of equal numbers counts. A unit made in play is given no number (Medium) (SAV-2053, High / Medium).
- First game: at a LOAD the list of sacks and the lists of effects are emptied, then filled by the count in the save. An empty reference takes a place too (SAV-2054, High).

- First game: each of the 20 list stream routines at `L25420` to `L25421` calls both the count writer and the count reader, stands in one class table and has no direct caller (SESSION-392, High / Medium, amended: SESSION-476).

- First game LOAD: a single number, a text or a class name past the end of the unpacked save raises an error and the whole LOAD fails. A block of numbers that comes short is not noticed at that block, and the next number fails; a stream that ends inside the last 400 bytes, the script's registers, loads. The part that a damaged packed block does not yield is read as whatever memory held (Medium) (SAV-2073, High / Medium).
- First game: all 28 class names are registered before the main routine runs, each once; LOAD searches from the last registered to the first (SAV-2074, High).
- First game LOAD: every number of an armour or a shield comes from the save but two: the row address is made again from the row number, and the byte `+0x4c`, a map shop's count of customers, starts at 0 (SAV-2088, High).
- First game, LOAD: a field that names a thing accepts its class and derived classes; another kind raises archive error 6. A place for a worn thing takes any item (SAV-2118, High).

## Readings of routines without a claim (first game)

- First game: of the client classes of pictures, bridges, sack, unit and shot only the class CDib of the screenshot is on the list of names. A file that names another of them gets the archive error and never the object (SAV-2098, High / Medium).
- First game: 16 more list stream routines of the client write a count and the elements as they lie in memory. At least five kinds of list would write addresses that mean nothing in another run; for ten the elements were not read. No call from the client was found (computed: Medium) (SESSION-476, High / Medium, amending SESSION-392).

## Class getters and list storage

The picture getters return class records, including CA16 and CDib (SAV-2098). Three array destructors step by four bytes and one by 320 bytes (SAV-2123). The 320-byte stream helper uses the same length in both directions. Its presence does not establish a save path through that slot (SESSION-392).

## ROM1 program paths

For instant parameter binding, see the [related rule](../mission/format.md#rom1-program-paths) (MISSION-099).
