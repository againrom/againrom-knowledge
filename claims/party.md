# PARTY — ownership, the roster, and what crosses a map change

Not a file format. Claims about what a player owns and what of it is still the
player's on the next map. The ledger sits between four ledgers that each own
one piece and none of which owns the join: [`tavern.md`](tavern.md) owns the
mercenary pool, [`hero.md`](hero.md) the hero's stats, [`alm.md`](alm.md) the
map's type-5 group roster (`ALM-GRP-041`), plus [`sav.md`](sav.md) the save
container. These claims add the carrier: the engine has no party object, and
one thing that crosses a mission boundary is a serialized object graph; one
thing, not the only one (`PARTY-PERSIST-014`). Format of this file:
[registry.md](registry.md).

## Terms

Two vocabularies meet here and are kept apart.

- The party is two containers on the `Player` plus a pointer
  (`PARTY-ORIGIN-010`, the claim to read first). The group list `+0x24` is what
  a save stores, the flat index `+0x20` is what the placement walk reads, and
  `+0x20` is rebuilt from `+0x24` on load. Which one a consumer implements
  decides which half of the game breaks.
- A `Player` (`0x70` bytes, `CRuntimeClass` at `L07270`) is the simulation's
  owner object, one per map type-5 slot.
- A group (`0x48` bytes) is a container of actors held by a `Player`.
  `ALM-GRP-041`'s "group" is the map record a `Player` is built from, not this
  object.
- The world is the server object at `[L00285]`; `SESS-*` claims call it
  the server singleton.

## Ownership, roster and the client cull

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-OWN-001 | Ownership is one pointer, `actor+0x14`, to a `Player`; the `Player` carries two identities, its slot `+0x04` and the map's type-5 id word `+0x08`. | High | ● active | [EXP-0077](../experiments/EXP-0077-party-and-save/) |
| PARTY-ROSTER-002 | There is no party object and no member list: the roster is `Player` → group collection → group → the group's own actor list, and membership is containment. | High / Medium / Unknown | ● active (amended, superseded) | [EXP-0077](../experiments/EXP-0077-party-and-save/) |
| PARTY-FLAG-003 | ROM1 EN and RU client cull tests `CUnit+0x18c` bit 0, the tavern tally takes the bit-4 list and bit 1 splits that list. | High / Medium / Unknown | ● active (amended, partially retracted) | [EXP-0077](../experiments/EXP-0077-party-and-save/), [EXP-0836](../experiments/EXP-0836-hire-bit/) |
| PARTY-CULL-004 | At the end of every mission the client document is cut down to one player and its own surviving player characters; everything else is destroyed. | High | ● active | [EXP-0077](../experiments/EXP-0077-party-and-save/) |

### PARTY-OWN-001

- The load arm of `Player::Serialize` (`R0415`) walks the player's own
  groups and writes `actor+0x14 = player` for every actor it finds
  (the 32-bit store to offset 0x14 at `L07271`).
- Every consumer that asks "is this mine" compares that field against the
  local player object: the client's end-of-mission cull at `L07272`
  (a 32-bit compare against `doc+0x9b4`) and the tavern's live-unit collector at
  `L07273`/`L07274` (`SHOP`/`MERC-DEATH-006` already used the second).
- The `Player` carries two identities, and they are not the same number:
  - `+0x04` is `slot+1`: the index it is re-seated at in the document's player
    array (`L07275`) and the value the wire uses to name a player
    (`L07276`, `L07277`);
  - `+0x08` is the map's own type-5 id word, the value the owner lookup
    `R0425` compares its argument against (`L02234`,
    a 32-bit compare against the field at offset 0x8).
- `ALM-GRP-041` publishes that word from the loader's side; this claim is the
  consumer's side.

**Confidence.** High. The write is one instruction inside the serializer, and
the three reads are named instructions in three unrelated modules. The two
identities are told apart by their two distinct consumers, not by their values.

### PARTY-ROSTER-002

- The roster has three levels:
  `Player → group collection → group → the group's own actor list`.
- `Player+0x24` is a collection of groups, serialized by `R1340`. On
  load it reads a count, then `new(0x48)` + `R0149` per element
  (`L07278`, `L07279`).
- Each group is serialized by `R1143`. It writes its actor list through
  `R1341` (an object list: count via `R1369`, then
  `ar << element` per node), then its own group id at `+0x1c` and two object
  references at `+0x40`/`+0x44` that are id-fixed-up on load (`R1370`,
  `R1371`).
- The players hang off one global list, `[L00380]`, whose serializer is
  `R1372`.
- `SAV-OBJ-016` found inventories and units nesting under their owners with an
  untagged ~100-byte structure between sibling units: that structure is a group
  record.
- Count: the corpus's five `Player`s are the map's five type-5 slots
  (`SAV-OBJ-016`; the count is the fourth head u32, `SAV-HEAD-025`). Cap: a map
  may declare at most 16 (`ALM-META-025`, `ALM-GRP-041`'s sixteen diplomacy
  words).
- No cap on groups per player and none on actors per group was found. Both
  containers are unbounded MFC collections, and no compare against a limit was
  seen on either insert path.

**Confidence.** High for the three-level structure and the group record's
fields: every level is a serializer read end to end, and the shape it writes is
the shape `SAV-OBJ-016` measured in the file. Medium for the 5 and the 16: both
are facts about shipped maps carried from `alm.md`, not bounds read off an
instruction.

**Unknown.** A per-group or per-player member cap. The absence was found by
reading the two insert paths, not by an image-wide sweep.

**Amended.** `SAV-GRPFLD-060` (EXP-0149) supersedes the group-id clause at
`+0x1c` ([`retracted.md`](retracted.md)). `+0x1c` is an authored id only for
groups the map supplies. The group constructor `R0149` writes `+0x40`,
`+0x44`, `+0x3c` and the embedded list at `+0x20`, never `+0x1c`, so for a
group the engine creates at run time the serializer writes out uninitialised
memory. The three-level roster, the two serializers and the load-side
construction are untouched.

### PARTY-FLAG-003

- `R1373` collects two subsets of the local player's live units in
  one pass:
  - bucket A takes those with the bit-0 test (`L07280`) and corpse stage
    `byte+0x15a == 0`;
  - bucket B takes those with the bit-4 test, mask 0x10 (`L07281`) and the same stage
    test. Bucket B only is split into two counters by a bit-1 test, mask 0x2
    (`L07282`): `+0x2c` if set, `+0x28` if clear.
- The tavern's pool tally `R1374` reads bucket B: it takes the array at
  `L07283` and the count at `L07284`, the `+0x18` / `+0x1c` fields of the
  collector at `L07285`, and subscripts it by the mercenary type
  `byte+0x15b` (`L07286`). The
  end-of-mission cull keeps bit 0 (`PARTY-CULL-004`).
- `MERC-DEATH-006`'s parenthetical gloss "`+0x18c & 1` (hero)" is right about
  the shipped effect and wrong about the field: the bit means player character.
- `R0592` sets the word as a whole-word literal `0x29`, or `0x2b` when
  `byte[EDI+0x74] & 0x40` (`L02788`, `L07287`). That routine builds a hero
  out of a character record it has just read with eighteen `CFile::Read`
  calls.
- Bits 2, 3 and 7 are `OR`ed in at other sites (`L07288`, `L03217`,
  `L07289`). Bit 5 is also set by the dispatcher's OR-ing in of 0x20 (`L03215`..`L03216`, `TERR-194`).
- Instrument: `EnumRefs disp:18c`, whole image, 232 hits over 81 owners, 0 in
  orphan or undisassembled code. Its blind spot applies here: the word is
  not copied wholesale at the eleven sites in `R0743` and
  `R0591` (they OR single bits or the constant 9, `TERR-194`), and any
  `REP MOVSD` of a containing struct would carry no displacement at all and be
  invisible.

**Confidence.** High for what the three bits do: each of the five tests above
is a named instruction, and the bucket-to-consumer binding is fixed by the two
static offsets the tally reads, not by which bucket looks apt. Medium that bit 0
means "player character" in general: one writer sets it, and this install ships
one campaign, so a second kind of bit-0 unit would not have been seen.

**Unknown.** The other uses of the remaining bits.

**Amended.** `PARTY-ENDCULL-026` reads the server's end-of-mission cull. There
is no counterpart flag word: the server's membership predicate at a mission
boundary is a range test on the actor's typeID `word+0x0e`.
Two clauses are withdrawn (`retracted.md`, `TERR-194`): bit 5 has a third setter in the
dispatcher, and the eleven `R0743` and `R0591` sites are masked-bit ORs and
constant stores, not wholesale copies.

**Amended.** ROM1 EN and RU. `PARTY-106` withdraws the hire meaning of bit 4. A class below 26 sets it even with type zero. The server sends the separate type byte when present.

### PARTY-CULL-004

- `R0809` has a single caller, `R0701` at `L07290`
  (`MERC-DEATH-006`). It walks the document's object map `doc+0x9b8`, and for
  each `CUnit` (`IsKindOf` against the `CRuntimeClass` at `L00620`,
  `L07291`) applies three tests, all of which must pass:
  - `[+0x18c] & 1` (`L07292`);
  - `(i16)[+0xfc] > −10` (`L07293`, a signed compare with -0xa that skips on less-or-equal);
  - `[+0x14] == [doc+0x9b4]` (`L07272`).
- A survivor is reset in place: `byte+0x15a = 0` (corpse stage),
  `byte+0x84 = 0`, `dword+0xa0 = 0`, then `vt+0x14(0)`
  (`L07294`…`L07295`).
- Everything else is destroyed through `vt+0x04(1)` and unlinked: every
  `CUnit` that fails any test, every non-`CUnit` object, the second map
  `doc+0x9d4` in its entirety, `doc+0x3f3c` and `doc+0x80`.
- The player array `doc+0x9a0` is then emptied from index 1 upward of every
  player except `doc+0x9b4` (`L07296`, a 32-bit compare against `doc+0x9b4` that skips on equal), and the survivor is written back at index `[player+0x04]`
  (`L07275`).
- The kill list is built first and drained second: a `CWordArray` of map keys
  at `[EBP-0x28]`, appended by `SetAtGrow(m_nSize, key)` and drained with
  `RemoveAt(0,1)`.

**Confidence.** High. The three tests, the three resets and the two loops are
named instructions in one routine with one caller. The "everything else" clause
is not an inference: the `IsKindOf`-false arm at `L07297` appends to the same
kill list as the failed-test arm at `L07298`.

## The carry across a map change

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-CARRY-005 | What crosses a map change is one compressed `CArchive` graph with one root actor plus sixteen bytes of `Player` scalars, the same bytes in the network packet and the `.chr` file. | High | ● active (amended) | [EXP-0077](../experiments/EXP-0077-party-and-save/) |
| PARTY-LOSS-006 | The carry importer re-homes the actor: a carried character arrives at full pools, off the map, with no position, order or route, and named after the account. | High / Medium / Unknown | ● active | [EXP-0077](../experiments/EXP-0077-party-and-save/) |
| PARTY-MERC-007 | Mercenaries do not cross a map change as objects; what crosses is a count per type in the tavern's mission record, so one party needs two persistences. | High | ● active (amended, partially retracted) | [EXP-0077](../experiments/EXP-0077-party-and-save/), [EXP-0836](../experiments/EXP-0836-hire-bit/) |
| PARTY-SESSION-008 | Apart from zeroing stores, `R0119` is the only writer of the player-list and actor-registry globals; the world global has three writers, and the campaign's mission-to-mission edge does not rebuild the server. | High / Medium / Unknown | ● active (partially retracted) | [EXP-0077](../experiments/EXP-0077-party-and-save/), [EXP-0100](../experiments/EXP-0100-party-origin/), [EXP-0165](../experiments/EXP-0165-join-persistence/), [EXP-0312](../experiments/EXP-0312-tail-and-registers/), [EXP-0341](../experiments/EXP-0341-human-load-first-use/) |
| PARTY-GROUP-009 | A client's group is the one whose `Player` the client is assigned, named by slot and nothing else; hiring a mercenary changes no ownership field. | High / Medium | ● active (amended) | [EXP-0077](../experiments/EXP-0077-party-and-save/) |

### PARTY-CARRY-005

- The exporter `R1375(actor)` opens a `CMemFile`, calls
  `R1110(ar, actor)` (`WriteObject`, one root: a single `ar << actor`),
  pads the memory file to an even length and compresses it with
  `R1376`. That is the save writer's compressor, and the image has
  exactly 2 call sites for it: this one and `R0804`.
- It lays the result into the static packet at `L07299`:
  - `byte+0x09 = 0xbe`;
  - `word+0x07 = [actor+0x14]+0x04`, the owning player's slot;
  - `dword+0x0a` = the payload word count;
  - `memcpy(pkt+0x0e, &{player+0x38, +0x48, +0x4c, +0x54}, 16)`;
  - the compressed graph at `pkt+0x1e`.
- The same 16 + N bytes are written to `chr\<profile>\<u><u>.chr` (format
  string `L07300`) when the profile name at `player+0x64` is non-empty, and
  to `<u><u>.chr` when it is not.
- The client re-sends them: `R1377` builds a `0xbe` packet in the same
  static buffer out of `campaign+0x114` / `campaign+0x118` (`R0821` at
  `L07301`, guarded by `[ESI+0x118] != 0` at `L07302`). It sends the
  chargen message `0x48` (`R0822`) instead when flags bit 0 is set or
  the phase is 2; with neither and no blob it sends no character message
  (`HERO-243`).
- The client's packet carries the stored bytes at `pkt+0x0e` (`L07303`) and
  their word count at `dword+0x0a` (`L07304`), but its header differs from
  the exporter's: it stamps its own slot at `word+0x05` (`L07305`,
  `PARTY-GROUP-009`) and writes `word+0x07 = 0` (`L07306`).
- The server's arm (`R0061` at `L07307` / `L07308`) can take the
  payload from the wire or read a `.chr` off disk into the same packet field
  before calling the importer.
- The importer `R1378` has one decompressor call, and the image has
  exactly 2 of those: this one and the save loader.

**Confidence.** High. Both call-site enumerations are `EnumRefs callto:` on the
repaired table with `.rdata` slots included, and each returns 2 hits / 2
owners, 0 orphan. The single root is the single `WriteObject` at `L07309`.
The 16 bytes are one `memcpy` with a named source, and the importer assigns
those four dwords back to the same four `Player` offsets at
`L07310`…`L07311`.

**Amended.** The client packet is corrected ([`retracted.md`](retracted.md)).
The former wording called it "the identical `0xbe` packet". EXP-0077's listing
of `R1377` puts the slot at `word+0x05` and zero at `word+0x07`, where
the exporter puts the slot at `word+0x07` (`L07312`). The 16 + N payload
bytes are unchanged.

**Amended.** The `0x48` condition is narrowed ([`retracted.md`](retracted.md)).
The former wording sent `0x48` "when the blob is absent". `HERO-243` reads
`R0821`: flags bit 0 or phase 2 selects `0x48` before the blob is tested,
and with neither and a zero count no character message is sent.

### PARTY-LOSS-006

After `ReadObject`, the importer `R1378`:

- overwrites the actor's own name with the receiving `Player`'s CString
  (`L07313`, `[actor+0x80] = player+0x18`);
- frees three sub-objects and installs fresh ones:
  - `actor+0x154` freed and replaced by `new(0xb4)` + `R0206`
    (`L07314`…`L07315`);
  - `actor+0x158` released via `R1379(1)` and replaced by `new(0x94)` +
    `R0286`;
  - `actor+0x10` freed and replaced by `new(0xc)` + `R0287`;
- zeroes five fields `+0x5c`, `+0x64`, `+0x44`, `+0x68`, `+0x40`
  (`L07316`…`L07317`);
- calls `R1380`;
- copies `word+0x96 → word+0x94` and `word+0x9c → word+0x9a`, a pair of
  "current ← maximum" restores;
- sets `byte+0x13c = 0`, clears bit 3 of `byte+0x4c` (AND with 0xf7), sets
  `word+0x18 = 0`, and calls `vt+0x50`.

The actor's name comes from the account rather than from the object. The four
`Player` scalars `+0x38`, `+0x48`, `+0x4c`, `+0x54` ride separately because
they are not in the actor. The complementary loss is `PARTY-MERC-007`.

**Confidence.** High for the field list and the replacements: twenty-odd
consecutive instructions in one routine, each naming its offset. Medium for the
reading of `+0x94`/`+0x9a` as current-from-maximum and of
`+0x40`/`+0x44`/`+0x5c` as map-bound state: the pattern is the same one the
world `Serialize`'s no-map arm applies to every actor it restores
(`SAV-ROSTER-024`), which is corroboration from a second site rather than a
reading of either field.

**Unknown.** What `+0x154`, `+0x158` and `+0x10` are; only that they are
per-map and are never carried.

### PARTY-MERC-007

- The reason is structural rather than a rule.
- Mercenaries are not in the carried graph: the graph has one root, and that
  root is a player character.
- They do not reach it as references: they hang off the `Player`'s groups
  (`PARTY-ROSTER-002`), and the `Player` is not serialized into the blob; only
  four of its dwords are.
- On the client the same units are dropped by `PARTY-CULL-004`, because they
  lack `+0x18c` bit 0 (`PARTY-FLAG-003`).
- What is carried instead is the count per type, in the mission record the
  tavern keeps: `MERC-DEATH-006`'s merge, and the tavern's own rebuild of the
  whole roster on the next town visit (`MERC-CMD-007`, command `0x37`).
- A consumer implements two different persistences for one party: the hero as
  an object, the squads as fifteen integers.

**Confidence.** High. Each half is a published, instruction-level claim in
another ledger. This claim adds that the two are exhaustive: the carried
payload is one `WriteObject` and sixteen bytes, so there is no third channel.

**Amended.** `MERC-POOL-011` refines the width: it names that array's storage
and the width of its elements.

**Amended.** ROM1 EN and RU. `PARTY-106` withdraws the attribution of bit 4 to every hire. Classes 26 and 27 lack both bits at creation. The cull and the fifteen counters stand.

### PARTY-SESSION-008

- The world is the object `[L00285]`; `SESS-*` claims call it the server
  singleton.
- `R0119` is the only writer of the player list `[L00380]` and the
  actor registry `[L00240]`, apart from `R0967`'s `MOV …,0x0`
  stores.
- Those stores are four absolute zeroings, `L07318` `[L00004]`,
  `L00244` `[L00240]`, `L07319` `[L00380]` and `L07320`
  `[L04624]`, the only absolute operands among the routine's 130
  instructions. Two hit the actor registry and the player list; none hits
  `[L00285]`.
- The world global `[L00285]` has three writes (`PARTY-PERSIST-014`):
  `L07321` in the allocator `R1304`, `L07322` in `R0119`, and
  `L07323`, the teardown `R1303`'s `= 0`. None is in `R0967`.
- `R1304` allocates `0x174` bytes and makes both constructor calls,
  `R0967` and `R0119`, on the new object (`L07324`/`L07325`,
  both passing the new object as the receiver): it builds one world and destroys none. The per-mission
  starter `R0099` is not among its five callers and runs `R0512`
  on the existing object (`L06605`).
- The campaign's mission-end arm reaches no `R1303`, and `R0423`
  then reuses the surviving human `Player` (`PARTY-PERSIST-028`). A carry across
  that edge is therefore not only a serialization.
- `R0512`, the routine `R0099` calls, is read whole by
  `SESS-LOAD-009` and holds the mission-number parse and the save-versus-map
  branch. It finishes by zeroing `world+0x00` and `world+0x04`, the two counters
  `SESS-TICK-004` names and `SAV-HEAD-025` measures in the file, and by setting
  `world+0x2c = 1` (`L07326`). That is the flag the save writer tests to
  decide whether a world half exists at all (`SAV-SHAPE-023`).
- The mission `.ini` it builds a path for, `World\Mission\<n>.ini`, does not
  ship: no `.ini` entry exists in any of the eight `.res` archives (0 of 4 080
  entries), and no `World` directory exists on disk.

**Confidence.** Medium for the single-writer statement on `[L00380]` and
`[L00240]`: it rests on an `EnumRefs refto:` sweep with 0 orphan hits whose
output is not in EXP-0077's committed record, and the sweep's third address,
re-enumerated by `PARTY-PERSIST-014`, has writers outside `R0119`. High
for `world+0x2c`'s single write. High for the four zeroing-store addresses:
one image read twice (two instruction listings of the routine) gives the same four. High for the
world global's three writes, each at a named address (`PARTY-PERSIST-014`; its
own Medium rests on the mission-edge question, not on the write list). High
for the mission-to-mission edge not rebuilding the server: `PARTY-PERSIST-028`
reads the mission-end arm end to end and grades it High. High for the
`.ini`'s absence: a whole-corpus
enumeration of archive entry names plus a directory listing, the instrument
class `AGENTS.md` calls immune.

**Unknown.** What `R0966` does when the file is missing, and therefore
what a shipped campaign loses by its absence. What the two other zeroed
globals, `[L00004]` and `[L04624]`, hold is not read.

**Amended.** Two clauses are withdrawn ([`retracted.md`](retracted.md)).
`PARTY-PERSIST-014` (EXP-0100) replaces the writer set of `[L00285]`; the
former wording made `R0119` the only writer of all three globals apart
from `R0967`'s three `MOV …,0x0`. `PARTY-PERSIST-028` (EXP-0165)
replaces the lifecycle: it reads the mission-end arm the AMBIGUOUS entry left
unread, and that arm reaches no `R1303`. The withdrawn text read:
"nothing survives in memory, because the single-player server is destroyed and
rebuilt at every mission boundary", "calls `R0967` on the old world" and
"A carry is therefore a serialization or it does not happen". The lifecycle was
graded High when published and Medium after EXP-0100. The player-list and
actor-registry writers, `world+0x2c` and the `.ini`'s absence stand.

### PARTY-GROUP-009

- The client stamps `word[pkt+0x05] = word[[doc+0x9b4]+0x04]` on both messages
  it sends about its character: the carry `0xbe` (`L07276`) and the chargen
  `0x48` (`L07327`). That value is `slot+1` (`PARTY-OWN-001`).
- The server's arm resolves the slot to a `Player` and passes it to the
  importer as the second argument. The imported actor's name, money and three
  other scalars are then written from and to that object (`PARTY-LOSS-006`).
- Hiring a mercenary changes no ownership field. `MERC-HIRE-003`'s spawn loop
  `R1142` creates one object per head on the server, and the object's
  owner is the player it was created for. The hire flag
  `dword[record+0x88 + (t−1)·4]` lives in the campaign mission record, not on
  any unit.
- The three ways a unit becomes a player's are one mechanism and three origins:
  the field is always `actor+0x14`, and it is written by the map loader for
  what the map gives, by the spawner for what is bought, or by the importer for
  what is brought.

**Confidence.** High for the slot stamp and the hire's non-effect on ownership:
both are named instructions, the second in a published claim. Medium that the
resolution in the server's arm is by slot: the arm's player argument was read
as a live value at the call site, and the lookup that produced it was not
traced to its own compare. The discriminator is one listing of
`R0061`'s `0xbe` prologue.

**Amended.** The origin count is corrected ([`retracted.md`](retracted.md)).
The former wording read "one mechanism and two origins" beside the three
writers it names: the map loader, the spawner and the importer. The count is
three, one per writer. The slot stamp, the slot resolution and the hire's
non-effect on ownership are untouched.

## Where a player's units come from

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-ORIGIN-010 | The party is two `Player` containers: the group list `+0x24` is saved, and the flat index `+0x20` is derived from it on load and is the list the placement walk places from. | High | ● active (partially retracted) | [EXP-0100](../experiments/EXP-0100-party-origin/) |
| PARTY-WRITE-011 | Eleven routines write the player's two containers by call, and the group-list and group-member appends share one owner set, so the two containers are always written together. | High / Medium / Unknown | ● active (amended) | [EXP-0100](../experiments/EXP-0100-party-origin/) |
| PARTY-INSTALL-012 | Giving a player a unit is one straight-line sequence of five writes, duplicated rather than shared at every entry point; a mercenary spawn writes four, without the hero pointer. | High / Medium | ● active (amended) | [EXP-0100](../experiments/EXP-0100-party-origin/) |
| PARTY-GATE-013 | No hero, no mission: `R0131` rejects a client whose `Player+0x34` is null, and that is the only membership test on the way in. | High | ● active | [EXP-0100](../experiments/EXP-0100-party-origin/) |
| PARTY-PERSIST-014 | The single-player carry has a memory arm: `R0423` can reuse the surviving `Player` for the new map's slot 1, and the campaign start selects that arm. | Medium | ● active (amended) | [EXP-0100](../experiments/EXP-0100-party-origin/) |

### PARTY-ORIGIN-010

- The `Player` constructor `R0201` builds both containers (`L07328`,
  `L07329`):
  - `+0x20` is `new(0x20)` + `R0120`, a four-byte vtable (`L06791`)
    wrapping one `CObList` at its own `+0x04`: the player's flat actor index;
  - `+0x24` is `new(0x1c)` + `R1381`, the group list `PARTY-ROSTER-002`
    names.
- Besides the two containers, the party is a pointer and two back-pointers.
  `+0x34` is the hero pointer, zeroed there (`L07330`). `actor+0x14` is the
  owning player (`PARTY-OWN-001`) and `actor+0x70` the owning group.
- `+0x20` is derived, not stored. `Player::Serialize`'s load arm iterates
  `[player+0x24]`'s groups and, for every actor in every group, appends it to
  `[player+0x20]` and stamps `actor+0x14` (`L07331`, `L07332`, `L01794`,
  `L07271`). That is why `SAV-PLAYER-028`'s seventeen fields contain `+0x24`
  and `+0x34` and not `+0x20`.
- The placement walk `R0065` places from `[player+0x20]+4`
  (`L06654`…`L06595`), after a hygiene pass that reads and prunes the
  group list `+0x24` (`L07333`…`L07334`, `PARTY-GATE-013`).
- The walk is not the only reader of `+0x20`: the server's end-of-mission cull
  walks it (`PARTY-ENDCULL-026`), and the join removes an actor from the old
  owner's `[+0x20]+4` (`PARTY-JOIN-025`).
- A consumer that implements the groups alone starts every mission with nobody
  standing on the map, and one that implements the flat index alone loses the
  party at the first save.
- The two globals `[L00380]` and `[L00240]` are the same class
  (`R0119` at `L07335`/`L07336`), so "my units" and "all units" are
  the same shape at two scopes.

**Confidence.** High. Every field is a named instruction in a constructor or a
serializer read end to end. The derivation is not an inference but the load
arm's own direction of copy, groups → index. The rival "one collection seen
twice" is excluded by the two `new`s of different sizes with different
constructors.

**Unknown.** The complete reader set of `+0x20`: EXP-0100's commands hold no
sweep of its readers.

**Amended.** The exclusivity clause is withdrawn
([`retracted.md`](retracted.md)). The former wording read "read only by the
placement walk" and "`R0065` reads only `[player+0x20]+4`". The walk's
own hygiene pass reads `+0x24` (`PARTY-GATE-013`, EXP-0100), and
`PARTY-ENDCULL-026` and `PARTY-JOIN-025` (EXP-0165) read `+0x20`. The two
containers, the derivation of `+0x20` from `+0x24` on load and the walk's
placement from `+0x20` stand.

### PARTY-WRITE-011

- Instrument: `EnumRefs` over direct calls to `R0032` (the flat index's append), 32
  hits, 20 owners, 0 in orphan or undisassembled code. It prints the
  instruction that loaded `ECX`, so a hit with no function name cannot be lost.
- Twelve hits, in eleven routines, load `ECX` from a `+0x20` displacement.
  Seven routines are read at instruction level:
  - `R0823` ×2 (chargen, `SESS-HERO-014`; the repair arm `L07337`
    and the fresh-hero arm `L07338`, `PARTY-INSTALL-012`);
  - `R0061` (the `0xbe` carry arm, `PARTY-CARRY-005`);
  - `R1142` (the mercenary spawn, `MERC-HIRE-003`, `PARTY-INSTALL-012`);
  - `R0415` (`Player::Serialize`, the load arm);
  - `R0065` (the `.ini` "Humans" arm);
  - `R0064` (the mid-mission join, `PARTY-JOIN-025`);
  - `R0066` (the `AddHero` install behind command `0x49`,
    `PARTY-ADDHERO-017`).
- Four are classified by their append site alone: `R0151` (the map's
  own type-6 spawner, `MISSION-ARM-006`; its append at `L06603` is not
  read), `R0062` (`L07339`), `R0003` (`L07340`) and
  `R0432` (`L07341`).
- The group list's append (`EnumRefs` over direct calls to `R0198`: 13 hits, 11
  owners, 0 orphan) and the group's own actor append (`callto:R0152`: 15 hits,
  11 owners, 0 orphan) have the same owner set. That is the evidence that the
  two containers are always written together.
- `callto:R0292`, the raw `CObList::AddTail` beneath the three append helpers,
  returns 4 hits, 4 owners, 0 orphan: the three helpers plus `R0914`. So
  nothing else reaches these lists by call.
- Blind spot: a wholesale `REP MOVSD` of a `Player` carries neither call nor
  displacement and is invisible to every sweep here.

**Confidence.** High for the enumeration being complete by call: three sweeps
on the repaired table, 0 orphan hits in each, and the raw-`AddTail` sweep closes
the route around the helpers. Medium that these eleven are the complete set of
origins: seven are read at instruction level and four are classified by their
append site alone.

**Unknown.** Whether any path copies a whole `Player`.

**Amended.** Two corrections ([`retracted.md`](retracted.md)). The former text
listed six routines with their roles and named five "which EXP-0100 did not
read", against its own "five were read at instruction level and six were
classified by their append site alone". The five read are `R0823` at
both sites, `R0061`, `R1142`, `R0415` and
`R0065`; the sixth classified routine is `R0151`, whose
instructions no cited record lists. EXP-0100's `DisasmFn` list holds neither it
nor `R1142`; the read status of `R1142` rests on four write
addresses quoted in EXP-0100's record (`L07342`, `L07343`, `L07344`,
`L07345`) and on `MERC-HIRE-003`. `PARTY-JOIN-025` (EXP-0165) reads
`R0064` and `PARTY-ADDHERO-017` (EXP-0153) reads `R0066`: each
appends the actor to `+0x20`, a new group to `+0x24` and the actor to that
group, as their append sites classified them. The three sweeps, their counts
and the shared owner set are untouched.

### PARTY-INSTALL-012

- The `0xbe` carry arm (`L07346`…`L07347`) writes, in order:
  1. `actor+0x04 = R0936() & 0xffff`, a fresh runtime id;
  2. `actor+0x14 = player`;
  3. `player+0x34 = actor`;
  4. `[player+0x20].AddTail(actor)`;
  5. `new(0x48)` + `R0149` → `[player+0x24].AddTail(group)` →
     `R0152(group, actor)`.
- The chargen arm `R0823` writes the identical five
  (`L07348`…`L07349`, `player+0x34` at `L07350`).
- The mercenary spawn `R1142` writes four of them (`L07342`,
  `L07343`, `L07344`, `L07345`): everything but `+0x34`, which is what
  makes a mercenary not a hero.
- A carried character therefore arrives in a group of its own, never in the
  group it left.
- `R0823`'s first arm is a repair rather than a creation. On
  `player+0x34 != 0` it tests `byte[actor+0x13c]`:
  - if that is 0, it returns the hero untouched (`L07351`, `L04476`,
    `L04477`), the state `PARTY-LOSS-006`'s importer leaves a carried actor
    in;
  - a nonzero value restores `word+0x94 ← +0x96` and `word+0x9a ← +0x9c`,
    re-indexes into `+0x20` and rebuilds a group if `actor+0x70` is null
    (`L04479`…`L07352`).
- Its one non-dispatcher caller is `R0132`'s revive arm, which calls it
  with all-zero stats and then re-runs the placement walk (`L03850`,
  `L06590`).

**Confidence.** High for the two sequences and the branch: three routines read
at instruction level, each write naming its own offset; the duplication is a
fact about two listings, not a reading. Medium for the reading of `+0x13c` as
the flag that separates "repair a dead hero" from "leave a carried one alone":
the two states are inferred from `PARTY-LOSS-006`'s zeroing and from the revive
caller, and the field itself was not read.

**Amended.** Narrowed by EXP-0524: "a carried character therefore arrives in a
group of its own" holds for an actor these arms install. At a mission start a
carried member keeps the Group of the reused Player, which can hold 3 or 4
carried members and AI bytes that appear to predate that mission
(`SAV-1219`, `AI-449`). Medium for the mechanism: 9 distinct restart-slot
files and 12 carried Groups were read, and the carry arm `L07346` with its
Group build `L14238` was not.

### PARTY-GATE-013

- `R0131`'s single caller is the session dispatcher's `0x04` arm
  (`L06672`, inside the arm at `L06671`). It tests `player+0x34` first
  (`L07353`). On null it logs
  `"Client %s tries to enter mission without Hero. Rejected."`
  (`L07354`/`L07355`), sends `"You can't enter mission without Hero"`
  (`L07356`) and returns without placing anything.
- An empty flat index is not tested and is not an error: it places nobody and
  the mission runs.
- Past the gate the routine clears `player+0x3c` (`SAV-FLAG-027`'s outcome
  latch, `L07357`) and calls the walk once, under a second latch:
  `byte player+0x3d`, set to 1 immediately after (`L07358`, `L07359`). That
  byte is the tenth field of `Player::Serialize`'s record (`SAV-PLAYER-028`),
  so a player placed and then saved is never re-placed on load.
- The walk begins with a hygiene pass on the group list that nothing else does:
  `GetHead`, and if there is none, log `"Oops - player has no groups %-["`
  (`L07360`) and create one. It then deletes empty groups from the head until
  the head is non-empty or is the last one (`L07333`…`L07334`).

**Confidence.** High. One routine and one loop were read at instruction level,
and three of the four arms are named by the image's own strings. The `+0x3d`
latch is a store two instructions after the call and a field of a published
serializer record.

### PARTY-PERSIST-014

- `R0423` builds one `Player` per type-5 record, except that for roster
  slot 1 it reuses the player already in the global list when two conditions
  hold: `[L00285]+0x0c == 0`, and the list holds exactly one player
  (`L07361`…`L07252`, three compares in a row, `GetSize` then `GetHead`).
- That mode flag is written once, in the server's own constructor, as
  `arg0 < 2` (`L06608` compares the first argument with 2, `L06609` sets the flag when it is less, and `L06610` stores it). The campaign-start routine passes 2 (`R1382`,
  the argument 2 pushed at `L07362` → the call to `R1304` at `L07363`), so on the campaign path
  the flag is 0 and the reuse arm is the live one.
- The server object is not rebuilt per mission. `EnumRefs refto:L00285` gives
  172 hits, 93 owners, 0 orphan, with exactly 3 writes: `L07321` the
  allocator, `L07322` its constructor, `L07323` the teardown's `= 0`.
- `EnumRefs` over direct calls to `R1304` gives 5 hits, 5 owners, 0 orphan, and the
  per-mission starter `R0099` is not one of them: it calls
  `R0512` with `ECX = [L00285]`, the existing object (`L06605`).
- This contests `PARTY-SESSION-008`'s "a carry is therefore a serialization or
  it does not happen", whose premise was that `R1304` destroys the old
  world. Both of its constructor calls, `R0967` at `L07364` and
  `R0119` at `L07365`, are made on the newly allocated object
  (`L07324`, passing the new object as the receiver), so that routine builds one world and destroys none.

**Confidence.** Medium. The reuse arm, the mode flag and the write enumeration
are instruction-level, and the campaign's argument is a literal `PUSH 2`, but
whether the shipped campaign's mission→mission edge always avoids the teardown
was not established. Discriminator: `R0701` is the campaign state
machine and holds both `R0099` (`L07366`) and four calls to the
teardown `R1303`. The `L07366` arm jumps straight to the common exit
`L06230` without reaching any of them, but which arms the campaign drives, in
what order, was not read.

**Amended.** `PARTY-PERSIST-028` (EXP-0165) reads the mission-end arm: it
reaches no `R1303`, so the memory carry is the live one on the campaign's
mission-to-mission edge. Whether the `0xbe` carry also fires on that edge, and
what builds the human `Player` before the campaign's first map load, stay open.

## The purse, and AddHero companions

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-MONEY-015 | `Player::Player` stores a zero purse at `L07367`; the conclusion that nothing credits it before the first mission is withdrawn, because the participant factory stores 100. | High | ● active (partially retracted) | [EXP-0151](../experiments/EXP-0151-mission-documents/), [EXP-0156](../experiments/EXP-0156-start-money/) |
| PARTY-MONEY-016 | Each `Player` owns one 32-bit purse at `+0x38`, and the two persistence paths, the save record and the mission carry, carry that same field. | High / Medium | ✔ promoted | [EXP-0152](../experiments/EXP-0152-money-cycle/) |
| PARTY-ADDHERO-017 | `[Mission<n>] AddHero[]` creates a companion player character, neither the primary character nor a mercenary, when the town view activates. | High / Medium | ● active | [EXP-0153](../experiments/EXP-0153-addhero-consumer/) |
| PARTY-MONEY-018 | The constructor's 32-bit zero purse, the purse-free chargen opcode `0x48` and the scoped mission and data negatives stand; the conclusion that a new campaign reaches play with `Player+0x38 == 0` is withdrawn (`PARTY-MONEY-024`). | High | ● active (partially retracted) | [EXP-0154](../experiments/EXP-0154-campaign-start/), [EXP-0156](../experiments/EXP-0156-start-money/) |
| PARTY-MONEY-024 | A fresh campaign starts with 100 in the human participant's `Player+0x38`; zero is only the constructor intermediate. | High / Medium | ✔ promoted | [EXP-0156](../experiments/EXP-0156-start-money/) |

### PARTY-MONEY-015

- The constructor fact stands: `Player::Player` stores 0 at `L07367`.
- The registry, type-5, mission-10 type-8 and instant-23 censuses remain
  correct in their stated scopes.
- Participant factory `R0913` directly tests `Player+0x38` and stores
  `0x64` when it is zero (`L07368`…`L07369`). Its one direct caller is the
  join routine `R0910`, which then calls `R0449` with delta 0 at
  `L04967`.
- The original call-site instrument could not see the direct store it was
  being used to exclude.

**Confidence.** High retained for the constructor and the four scoped data
negatives.

**Amended.** EXP-0156 refutes the complete no-credit conclusion
(`PARTY-MONEY-024`, [`retracted.md`](retracted.md)); it had been graded
Medium. The withdrawn headline read: "The purse starts at zero and nothing at
or before the campaign's first mission credits it." Two lawful
original-runtime saves decode to 100, including an automatic save at sub-tick
1.

### PARTY-MONEY-016

- `Player::Serialize` loads the dword at `L07370`, passes it through the XOR
  involution `0x5c073f4d` and writes one u32 (`SAV-OBF-029`). This record is in
  the campaign half and therefore in both save shapes.
- Independently, the mission carry copies sixteen bytes from
  `{Player+0x38,+0x48,+0x4c,+0x54}` into the packet and character file, and its
  importer writes those four dwords back to the same offsets
  (`PARTY-CARRY-005`).
- The purse is therefore per participant, not a field on the hero or one
  campaign-global balance.
- Arithmetic readers decide signed interpretation: the shop affordability gate
  uses a signed `JGE`, while instant 23's bare `ADD` has no clamp and wraps
  modulo 2^32 (`TRIG-MONEY-028`).
- G2: widening the purse changes the `Player` memory layout, save member width,
  sixteen-byte carry block and packet ABI. It does not require changing a
  shipped map or registry file.

**Confidence.** High for object, offset, width, save and carry: two
independently read paths name the same field and width. Medium for signed
interpretation as a general law: individual operations are read, but no type
declaration survives in the image.

### PARTY-ADDHERO-017

- `R1383` calls `R1384` on the current mission record. That
  routine sends one command `0x49` per `u16` and clears the array.
- Command `0x49` calls `R0066`, which assigns the existing player as
  owner, appends the actor to `Player+0x20`, creates and appends a group to
  `Player+0x24`, and inserts the actor into that group.
- It does not write `Player+0x34` and does not use the mercenary constructor or
  type field. The actor is therefore a companion player character, not the
  primary character and not a mercenary.
- The serialized group list preserves it in saves. Complete mission-to-mission
  memory persistence retains `PARTY-PERSIST-014`'s Medium limit.

**Confidence.** High for activation, insertion, classification and save
persistence: complete instruction paths, with the distinct primary and
mercenary alternatives excluded. Medium for uninterrupted mission-to-mission
memory persistence.

### PARTY-MONEY-018

- The retained facts: the constructor still writes a 32-bit zero, opcode `0x48`
  still carries no purse, and the scoped mission and data negatives stand:
  the four selected `Humans` rows and the direct weapon branch do not call
  the purse delta helper, and mission 10 has no registry money input, type-8
  gold, instant-23 grant, mission-entry delta call or first-tick delta call on
  either root.
- What failed is the jump from those facts to playable state: the participant
  factory writes 100 directly before hero creation, outside the enumerated
  delta-helper callers.
- The first-sub-tick automatic save and a later explicit save both decode to
  100.

**Confidence.** High for the retained subclaims, each in its own scope: the
grade [`retracted.md`](retracted.md) records for them. The start value and the
complete no-grant conclusion, graded Medium, are retracted.

**Amended.** Partially retracted by EXP-0156: the claim's own prediction failed
(`PARTY-MONEY-024`, [`retracted.md`](retracted.md)). The withdrawn headline
read: "A new campaign reaches the first playable mission with
`Player+0x38 == 0`, independent of character-generation choices." The
retraction entry keeps the constructor, field-width, chargen-packet and scoped
mission and data observations.

### PARTY-MONEY-024

- `Player::Player` stores 0 at `L07367`.
- The participant factory `R0913`, whose only direct caller is join
  routine `R0910`, then, at `L07368`…`L07369`, tests `Player+0x38` against zero and stores 0x64 into it only when it is zero. It therefore preserves an
  existing nonzero purse and gives 100 to a fresh one.
- Join next calls `R0449(player,0,1)` at `L04967`; its store at
  `L07371` adds zero, leaving 100, and emits opcode `0x67`. The client copies
  packet `+0x0a` into its local participant balance at `L04963`.
- Chargen opcode `0x48` contains stats and appearance/class/sex but no purse,
  and resolves this already existing `Player`. Thus no purse write occurs after
  chargen confirmation and before play; the playable state inherits the join
  value.
- Two lawful original-runtime mission-10 saves independently decode the human
  Fergard record by XOR with the constant `0x5c073f4d`: 100 at sub-tick 1/full tick 0
  and 100 at sub-tick 129/full tick 8.
- Last-writer vocabulary: `L07369` is the last value-changing start write;
  `L07371` is the later physical store and UI notification with delta zero.

**Confidence.** High for value, owner, ordering, save representation and
notification: every hop is a named instruction, `callto:R0913` is 1 hit / 1
owner / 0 orphan, and two different-tick original-runtime saves discriminate the
constructor rival. Medium that the experiment's typed writer list is image-wide
complete: `disp:38` is 889 accesses / 367 owners / 2 orphan, and whole-object
copies remain a blind spot. The start chain does not depend on that universal.

## Joins and the mission-end boundary

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-JOIN-025 | A mid-mission join is one routine, `R0064`, reached from trigger instants 19 and 22: `PARTY-INSTALL-012`'s install sequence without the hero pointer or a fresh runtime id. | High | ● active (amended) | [EXP-0165](../experiments/EXP-0165-join-persistence/) |
| PARTY-ENDCULL-026 | The server's end-of-mission cull `R0826` decides which players and actors exist on the next map; it keeps an actor iff `0x21 <= word[actor+0x0e] < 0x40`. | High / Medium / Unknown | ● active (partially retracted, amended) | [EXP-0165](../experiments/EXP-0165-join-persistence/), [EXP-0570](../experiments/EXP-0570-empty-groups/EXP-0570.md) |
| PARTY-BAND-027 | Withdrawn: the server survival band `[0x21,0x40)` was said to be the Humans creation arm's typeID range; the band is real, but that arm's output is conditional (`PARTY-M20-031`). | High | ✖ retracted | [EXP-0192](../experiments/EXP-0192-mission20-party-boundary/) |
| PARTY-PERSIST-028 | The campaign's mission-to-mission edge preserves the surviving human `Player`, its name and every actor that first passes the client and server filters, not an unfiltered roster. | High | ● active (amended, superseded) | [EXP-0165](../experiments/EXP-0165-join-persistence/), [EXP-0192](../experiments/EXP-0192-mission20-party-boundary/) |
| PARTY-JOINCORPUS-029 | The shipped join corpus holds 28 runtime instant-19/22 nodes on 16 maps, 22 of which hand actors to player 1; the handed Humans are not all on the kept side. | High / Medium | ● active (amended, partially retracted) | [EXP-0165](../experiments/EXP-0165-join-persistence/), [EXP-0192](../experiments/EXP-0192-mission20-party-boundary/) |

### PARTY-JOIN-025

- Trigger instants 19 (`Change unit's owner`) and 22 (`Change group's owner`)
  both dispatch to `R0064`: arm `L07372` once, and arm `L07373` once
  per group member (`TRIG-ACT-004`'s table).
- In order, the routine:
  1. removes the actor from its current group if it has one (`L07374`,
     `R1140`);
  2. removes it from the old owner's flat index (`L07375`, `R1133` on
     `[old+0x20]+4`);
  3. sets `actor+0x14 = newPlayer` (`L07376`);
  4. appends to `[new+0x20]` (`L07377`, `R0032`);
  5. allocates `new(0x48)` + `R0149` (`L07378`, `L07379`);
  6. appends that group to `[new+0x24]` (`L07380`, `R0198`);
  7. inserts the actor into it (`L07381`, `R0152`).
- It does not write `player+0x34` and does not allocate a fresh runtime id,
  which is what separates it from the `0xbe` carry arm and from chargen.
- It then clears both the old and the new owner's `+0x2c` mask from
  `actor+0x18` (`L07382`, `L07383`) and broadcasts through `R0059`.
- A joined actor arrives in a group of its own, as a carried character does.

**Confidence.** High. One routine read end to end; every field is named by its
own instruction, and the two absences are two of the five writes
`PARTY-INSTALL-012` lists for the other entry points.

**Amended.** Narrowed by EXP-0524: the comparison "as a carried character
does" holds for the install arms of `PARTY-INSTALL-012`, not for a carried
member at a mission start, which appears to keep its existing Group
(`SAV-1219`, `AI-449`; Medium: 9 distinct files and 12 carried Groups, the
carry arm `L07346` unread). The joined actor's own Group stands.

### PARTY-ENDCULL-026

- Its call site is the campaign state machine's mission-end arm, `L07384`,
  nineteen instructions after `PARTY-CULL-004`'s client cull.
- Three passes:
  1. per player with `+0x28 == 0` and a hero, drop the hero from the map's cell
     structure;
  2. empty the tick list `[L00240]+4` (`MOVE-TICK-009`) and expire every
     effect hanging off each of the player's actors;
  3. the roster cull.
- The roster cull destroys a `Player`, removes it from `[L00380]` and calls
  `vt+0x04(1)` through `R1385` when `+0x28 != 0`, or when the `CString`
  at `player+0x18` compares byte-equal to the literal `"Self"` at `L07385`
  (`L07386`...`L07387`; the compare is `R1386` to `R1387` to
  the CRT byte loop at `R0751`).
- A surviving player has its placement latch cleared (`byte+0x3d = 0`,
  `L07388`, the field `PARTY-GATE-013` names), and then its flat index `+0x20`
  is walked.
- An actor is kept iff `0x21 <= word[actor+0x0e] < 0x40` (`L07389`,
  `L07390`). Otherwise it is destroyed through `R1388`, which unlinks it
  from its group, drops that group from `player+0x24` if it is left empty and
  its owner is human, removes it from `+0x20` and calls `vt+0x04(1)`.
- A kept actor is reset in place: `word+0x94` from `+0x96`, `word+0x9a` from
  `+0x9c`, `byte+0x13c = 0`, `R1380`, then `+0x5c`, `+0x64`, `+0x44`,
  `+0x68`, `+0x40` zeroed (`L07391`...`L07392`).
- Neither `R0826` nor the reset helper `R1380` writes an
  inventory field, not the sack `+0x7c` (`TRIG-ADDITEM-027`) and not the
  twelve worn slots `+0x198` (`SAV-CARRY-050`), so a survivor keeps what it
  carried.
- This is the server counterpart `PARTY-FLAG-003` recorded as never looked for,
  and it is not a flag word: the server asks the actor's typeID.

**Confidence.** High. One routine was read end to end with its five helpers;
each test and each store is a named instruction, both removals are calls to the
object's own `vt+0x04(1)`, and the literal was read out of the PE through its
section table.

**Amended.** The inventory clause is partially retracted by EXP-0511
(`PARTY-M100-034`, [`retracted.md`](retracted.md)). The reset helper's first
callee `R0014` appends a castSpell cast-slot item to the pack `+0x7c`
under the three conditions `PARTY-M100-034` names (item byte `+0x44` not 2,
state not 0xd or 0xe with `+0x136` = 0, matching spell id), and `R1380`
deletes a class-14 item still in the cast slot. The pack and worn slots are
otherwise unwritten, and every other clause stands.

**Amended.** EXP-0570 narrows the empty-Group lifetime clause through
PARTY-042 and AI-628. The outside-type-band discard calls R1388,
which calls Player removal before actor virtual +4. Group cleanup is invoked
only after zero members and zero +28 on the Player reached through Group+44.
High applies to these local predicates, calls and order, including the existing
type-band evidence. Cleanup invocation does not establish completed destruction;
skipping its explicit arm does not establish survival or pointer validity.
Composed Group lifetime effects are Medium. Final lifetime and post-callback
list identity remain Unknown pending L16019/L16020/L08741/L16021,
R1355, R0072/R0303 and actor virtual targets. Full return-to-town
chronology also remains Unknown. The inventory retraction stands; its earlier
"every other clause stands" wording does not preserve the now-narrowed Group
lifetime assertion.

### PARTY-BAND-027

- `R0656` first streams `Humans` slot 16 into `actor+0x0e`, and
  overwrites it with `gender+0x21` or `+0x23` only when its constructor-mode
  argument is non-zero.
- Mission 20 supplies zero on its definition-id arm and supplies the exact
  `npc.reg` `Hero` flag on its npc arm. Its four transferred Humans therefore
  retain `typeID` `0x17,0x0a,0x0a,0x0a` and all fail the band. See
  `PARTY-M20-031`.

**Confidence.** High for the refutation: the conditional constructor branch,
both spawner arguments, both culls and two original-save boundaries
discriminate it from the creation-arm model.

**Amended.** Retracted as a whole by EXP-0192 (`PARTY-M20-030` to
`PARTY-M20-032`, [`retracted.md`](retracted.md)). The withdrawn text read: "The
survival band `[0x21,0x40)` is the Human creation arm's own typeID range" and
"A script handover of a Human is permanent".

### PARTY-PERSIST-028

- `R0701` reaches the client cull and then `R0826` before town
  construction, and reaches no teardown.
- `R0423` consequently reuses the lone surviving player and skips the
  map name assignment.
- Repetition of that reuse is unbounded, but membership at each boundary is
  conditional: mission 20's four transferred Humans are gone before reuse
  (`PARTY-M20-031`).

**Confidence.** High for the ordered boundary and reuse arms, read end to end.
Original saves independently witness the narrowed membership.

**Amended.** Narrowed by EXP-0192 (`PARTY-M20-031`);
[`retracted.md`](retracted.md) records the unqualified roster-persistence
reading as superseded. The withdrawn sentence read: "Persistence is therefore
unbounded across boundaries". Reuse is unbounded only for the Player and the
actors that survive both filters; it is not a bypass around them. The surviving
Player reuse arm and the name rule stand.

### PARTY-JOINCORPUS-029

- Mission 20 alone supplies four counterexamples to the previous partition of
  the handed Humans as the kept side: one npc-arm Human without the `Hero` flag
  and three definition-id-arm Humans, all with out-of-band table typeIDs.
- Mission 40's measured recruit still survives, for the narrower reason that
  `npc25` has the exact `Hero` flag, so its npc arm passes a non-zero
  constructor mode and performs the player-character overwrite.
- The published mission-40 saves and `AddHero` census otherwise stand.

**Confidence.** High for the corrected mission-20 and mission-40
classifications at instruction level. Medium for the corpus counts and the save
observation.

**Amended.** Narrowed by EXP-0192 (`PARTY-M20-030`, `PARTY-M20-031`);
[`retracted.md`](retracted.md) records the Humans-as-kept-side partition as
refuted: a creation arm does not decide the cull side. The node counts, the
mission-40 saves and the `AddHero` census stand.

## Mission 20's transferred actors

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-M20-030 | Mission 20 transfers exactly four live actors to player 1 when `T08` fires: group 16 units 136–139. | High / Medium | ● active | [EXP-0192](../experiments/EXP-0192-mission20-party-boundary/) |
| PARTY-M20-031 | A transferred Human survives a mission boundary by constructor mode and resulting typeID, not by being a Human. | High | ● active | [EXP-0192](../experiments/EXP-0192-mission20-party-boundary/) |
| PARTY-M20-032 | Mission 20's transferred actors have no town, tavern, later-mission or post-boundary save identity. | High / Medium | ● active (amended) | [EXP-0192](../experiments/EXP-0192-mission20-party-boundary/), [EXP-0836](../experiments/EXP-0836-hire-bit/) |

### PARTY-M20-030

- Unit 136 is `npc52`, runtime name Sarindar, `Humans[201] M10_Merchant`,
  table `typeID=0x17`, with a Bronze Amulet and Rare None Robe.
- Units 137–139 are three unnamed instances of definition 114,
  `Humans[58] NPC14_1`, table `typeID=0x0a`, each with Iron Mace, Hard Leather
  Small Shield, Uncommon Hard Leather Helm, Bronze Cuirass, Uncommon Hard
  Leather Mail, Bronze Bracers, Leather Gauntlets and Leather Boots.
- EN and RU resolve the same rows, typeIDs and equipment.
- An original mission-20 save independently holds the same four under the human
  player with runtime ids 111–114, class keys 201/58, type words `0x17/0x0a`,
  2/6 worn slots and empty packs.

**Confidence.** High for identities, count and fields: the
trigger/group/placement/Data.bin join agrees on both roots, and an original
save observes a different representation. Medium for the translated display
name, observed in the EN save only.

### PARTY-M20-031

- `R0656` streams Humans slot 16 to `actor+0x0e`; only a non-zero mode
  argument enters `L03163`'s overwrite to a player-character value.
- `R0151` passes zero from the definition-id and explicit typeID arms,
  and passes the exact `"Hero"` flag lookup from the npc arm.
- The server cull keeps only `[0x21,0x40)`. Independently, the client
  classifier gives mission 20's `0x17` and `0x0a` actors no keep bit, and the
  client cull requires that bit.
- Mission 20's sole reachable victory route calls the client cull, then the
  server cull, before town; its authored VIP condition is unreferenced. All four
  actors are therefore detached and destroyed at completion if still present.
- Brian in mission 40 survives because `npc25` is flagged `Hero`, not because
  it took the Humans arm.

**Confidence.** High. Two independent culls agree; the constructor mode and each
spawner arm are named instructions; mission-20 and mission-40 data discriminate
the competing creation-arm rule.

### PARTY-M20-032

- Closely paired mission save `game0009` contains all four under Danath. Town
  save `game0010` has matching Player and Danath allocator identities but none
  of the four; matching values do not prove that both files came from one
  process. Its second actor is fresh town `AddHero=22` companion Reniesta.
- Mid-mission save/load serializes the four through the Player group graph. A
  town save cannot recreate records already culled, and load remaps pointer
  identities between processes.
- Tavern stock is independent, even though the client classifier puts these
  actors in the bit-4 bucket the live tally reads: the simulation and client
  constructors clear the mercenary type, the broadcaster omits that field group
  for zero, and the tally matches only 1..15.
- Mission 20 lists locked type 1 and therefore has an empty shelf. Mission 30
  offers type 14, whose fresh level-1 roster object reuses the same `NPC14_1`
  template and equipment as the three removed guards. Matching dress is
  template reuse, not actor conversion.
- Later mission-31 and mission-40 saves contain only Danath and Reniesta under
  the human Player. Because they are from another session, they corroborate
  roster absence but establish no identity comparison.

**Confidence.** High for the static cull, campaign creation and shelf/template
paths. Medium for the paired-save boundary; for the zero-type stock dependency,
because some potential writers remain untyped; for later-session absence; and
for the predicted fresh type-14 runtime identity, which was not viewed in the
tavern UI.

**Amended.** ROM1 EN and RU. `PARTY-106` supplies the displacement sweep and the independent type test. The zero-type prediction remains Medium because wider accesses and copies have unresolved bases.

## Mission 100's servant and the kept-actor reset

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-M100-033 | Mission 100's servant, unit 135 (owner 5, group 21), is a mode-0 placement and is destroyed by the client cull at the mission end, whether or not group 21 was handed to player 1. | High / Medium | ● active | [EXP-0511](../experiments/EXP-0511-m100-servant-amulet/) |
| PARTY-M100-034 | Mission end with a scroll in the cast slot: wind-up deletes it; walking to target, +0x64 = 0 stops the game, an old Spell of another id loses it, the same id returns it to the pack; byte +0x44 = 2 skips the return (Medium in play). | High / Medium | ● active (amended) | [EXP-0511](../experiments/EXP-0511-m100-servant-amulet/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |

### PARTY-M100-033

- `100.alm` type 6, EN and RU identical: unit 135 is record 68, flags 0, so the definition arm places it, owner slot 5 "Friends", group 21, the only member.
- The mission-end arm of `R0701` calls the client cull `R0809` at `L07290`, then the server cull `R0826` at `L07384`, then `R1660` and `R1658(-1)` (window `L07928`..`L13769`).
- The client cull keeps a `CUnit` only when `[+0x18c] & 1` is set and the owner is the local player (`PARTY-CULL-004`). Bit 0 is set only by the hero arm with a non-zero constructor mode (`UNIT-140`), which a flags-0 placement does not take (`PARTY-M20-031`).
- Action 16 (group 21 to player 1) is in no trigger slot (`TRIG-M100-095`). A join would change the owner test but not bit 0, so the servant fails the client cull either way.

**Confidence.** **High** that the client cull destroys the servant (two named tests; the placement mode is read from the map). **Medium** for the server-cull result, which needs the typeID of definition 1009; that value was not read.

### PARTY-M100-034

The server cull resets a kept actor through `R1380` (`PARTY-ENDCULL-026`). `R1380` (67 instructions, read whole) runs in this order:

1. It calls `R0014` (`L13775`). That helper (84 instructions, read whole) exits when `actor+0x68` is null, when the item's byte `+0x44` is 2, when the item's first effect (as returned by `R2173`, not read) is missing or its kind byte is not `0x29` (`L13776`), or when `actor+0x54` is 0xd or 0xe while `+0x136` is 0. Otherwise it compares the spell id byte at `[+0x64]+8` with the effect word `+0x40` (`L13777`). When they are equal it deletes the spell, clears `+0x64`, appends the item to the pack `actor+0x7c` (`R0929`, `L13778`) and clears `+0x68`. When they differ it logs string `L13779`.
2. When `+0x136` is 0, `+0x68` is non-null and the item's class (`R1056`: `(word +0x40 >> 8) & 0xf`) is 14, it deletes the item through `vt+4(1)` (`L13780`), clears `+0x68` (`L13781`) and deletes the spell at `+0x64` (`L13782`).
3. It clears `+0x64` and `+0x58`, sets `+0x136 = 1`, and stores `+0x54 = 0` and `+0x50 = 0` (`L13783`..`L13764`).

The two bodies write no other actor field (`stores.tsv`). An item in neither path stays in the pack or worn slot it was in. The server cull then zeroes `+0x68` (`PARTY-ENDCULL-026`). A cast-slot item of another class and another effect kind is therefore unlinked without a return to the pack. A class-14 castSpell item that fails any of the three tests of step 1 (byte `+0x44` = 2, state 0xd or 0xe with `+0x136` = 0, or a spell id mismatch) is still in `+0x68` at step 2 and is deleted there when `+0x136` is 0.

**Confidence.** **High** for the order, the tests and the stores (two bodies read whole). **Medium** that the tested effect is the item's first: `R2173` was not read. **Medium** that no callee writes the pack or the worn slots: `R2173` and the `vt+4` destructors were not read. Effect kind `0x29` is castSpell (`MAGIC-ITEM-007`).

**Amended.** EXP-0810. A mission end finds a scroll in `actor+0x68` in one of these states. Walking to the target: `+0x64` is 0 or an old Spell. With 0 the read `[+0x64]+8` at `L21185` stops the program. With an old Spell of another id the scroll is neither returned nor deleted by `R1380` (`+0x136` is not 0), and the cull stores 0 at `+0x68`: it is lost. With the same id it returns to the pack. Wind-up (`+0x54` 0xd or 0xe, `+0x136` 0): `R1380` deletes the scroll and its Spell. Recovery: `+0x68` is already 0, the scroll was used. Medium in play.

## Inventory across a mission start

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-037 | No mission-start routine read moves an item between party members on the campaign's mission-to-mission edge; 11 unread closure owners, the SAV-load path and three census blind spots bound this. | High / Medium / Unknown | ● active (amended) | [EXP-0519](../experiments/EXP-0519-hero-build-fallbacks/) |
| PARTY-038 | A member the mission-end culls remove takes its stack out of the party, and a second `Quest Documents` stack is made only when a primary hero is constructed fresh. | High / Medium / Unknown | ● active | [EXP-0519](../experiments/EXP-0519-hero-build-fallbacks/) |

### PARTY-037

The inventory is the actor's own container at `actor+0x7c` (`ITEM-CONT-004`). On the campaign's
mission-to-mission edge the surviving actors are the same objects (`PARTY-PERSIST-028`); the only
boundary routine that writes an inventory field is the end-of-mission reset, which touches the
cast slot `+0x68` alone (`PARTY-M100-034`). No mission-start routine read rebuilds inventories. The scope is the campaign's
mission-to-mission edge and the routines named below; it does not cover the SAV-load start path
or the unread owners.

- The type-5 player builder `R0423` (read whole): its reuse arm (`L07361`..`L13990`,
  `L13991`..`L02132`) writes `player+0x44` and `player+0x28` and touches no actor.
- `R0823` (read whole) with `player+0x34 != 0` returns that hero (`L07351` → `L13992`
  → `L13993`). Its repair arm (`L13994`..`L13995`, taken when `byte[hero+0x13c] > 0`) calls
  `R0825`, copies the two pools and re-installs the hero in `+0x20` and a group; it makes
  no container call. The `Quest Documents` producer `R0993` (`L13987`) is on the
  construction arm only.
- `R0993` (read whole) tests `server+0x0c == 0` (`L13996`) and `[L03937] != 2`
  (`L13997`), builds an item from the literal at `L13998` through `R2076`, and appends
  it to its argument's `+0x7c` (`L13999`). It reads no other actor's container and does not look
  for an existing stack.
- Container calls: 45 direct `E8` calls in `.text` to the add `R0929`, insert `R0930`, drain
  `R0450` and take `R1522` (`callto.tsv`).
- Direct-call closure from `R0423` and the placement walk `R0065`, depth 6: 419
  bodies, 125 indirect calls not followed. Two owners call a container routine: `R0907`, the
  `Humans.Hero` `.ini` parser, whose file does not ship (`ITEM-SPAWN-026`), and `R0993`.
- Closure widened to the per-mission starter `R0099` and `R0512`, depth 6: 1731
  bodies, 1004 indirect calls not followed, 12 owners besides the container routines. Each of the
  12 is a walked body, so the closure shows a direct-call path from the start roots to it
  (depth 6 or less); the TSV carries no parent edge, so that path is not recorded, and it may be
  spurious (a fall-through or tail-jump walk). `R0993` is read whole. The other 11 are not
  read by this experiment: `R0946`, `R0945`, `R0907`, `R0461`,
  `R0472`, `R0262`, `R0061`, `R0407`, `R0014`, `R0430`
  and `R0448`. Their roles (the order dispatcher `R0061`, the pickup `R0448`,
  the script instants in `R0262`, `Give All` `R0407`, item creators, the chat
  handler `R0430`, the cast-slot return `R0014`) come from earlier claims
  this card does not cite, not from a read here. Whether any of them runs at a mission start is
  Unknown.
- Script corpus, both roots (EXP-0160 `corpus-nodes.txt`): the file holds item-reference nodes
  only, 50 instant nodes per root in 10 ALM files (7 of operation 12, 43 of operation 13) plus
  check nodes, and no instant of operation 11, 20 or 28. No node in it carries code `0x0e1c`. The
  filter and count were a third data pass, one over the preregistered budget. The three `Give All` nodes move a map unit's container into hero ordinal 10001
  (`TRIG-GIVEALL-025`); no shipped node authors `Drop all` (`TRIG-DROPALL-024`).

A save loaded at a mission start restores each actor with its own container record
(`SAV-CARRY-050`) and re-indexes the actors from the groups (`PARTY-ORIGIN-010`). The load path
was not traced by this experiment: its closure roots did not include the `Player::Serialize` load
arm.

**Confidence.** High for what the three routines read whole do (`R0423`, `R0823`,
`R0993`) and for the existence of the 45 direct `E8` calls. Medium for the negative over
the whole start: the closures do not follow indirect calls; 11 closure owners were not read; the
call census ran no raw dword scan of the four routine addresses (tables and callbacks), did not
look for tail `jmp rel32`, and does not see item moves through the base list methods on
`actor+0x7c` that bypass the four routines (`ITEM-CONT-004` explains why those routines keep the
load field, which makes a bypass unlikely and does not exclude it). Medium for the script census:
its population is the item-reference nodes above, and the pass was over budget. Unknown for the
SAV-load start path. The EN and RU
`rom.exe` are one image, and the script corpus is identical on both roots, so the answer does
not differ between them.

**Amended.** The save-load start path is read in `SAV-1795`: the traced direct calls of the archive arm and session entry reach no container routine, and entry skips the placement because the LOAD's start argument is nonzero.

### PARTY-038

- The server cull keeps an actor iff `0x21 <= word[actor+0x0e] < 0x40` (`PARTY-ENDCULL-026`); the
  client cull keeps `CUnit+0x18c` bit 0 (`PARTY-CULL-004`). Mercenaries do not cross as objects
  (`PARTY-MERC-007`), and a mode-0 `Humans` actor does not cross (`PARTY-M20-031`). A culled
  actor is destroyed through `R1388` and `vt+0x04(1)`; slot `+0x04` of the `Human` vtable
  `L00003` is `R2195` (read whole), which calls `R2196`.
- Direct-call closure from `R2196` and `R1388`, depth 6: 69 bodies, 20 indirect calls
  not followed, and no call to the container add, insert, drain or take, or to the sack makers
  `R0871`, `R0944` and `R0472`. The stack is therefore not handed to another
  actor or dropped into a sack by any direct call; it leaves the party with its holder.
- The `0xbe` carry serializes one root actor (`PARTY-CARRY-005`), so on that path a companion and
  its stack do not cross.
- `R0993` runs only on `R0823`'s construction arm, `player+0x34 == 0`
  (`PARTY-037`). A primary that already exists gets no second stack at a mission start; a primary
  constructed while another member holds a stack would hold a second one.

**Confidence.** High for the cull membership (cited claims, each read at instruction level) and
for the construction-arm gate (`R0823` read whole). Medium that the stack is destroyed with
its holder rather than moved: the destructor closure is direct calls only, and the `vt+4`
destructors of the contained items were not read.

**Unknown.** Whether any shipped flow constructs a primary hero while a companion already holds
`Quest Documents`. Whether `Quest Documents` can reach the cast slot `+0x68`, where the end reset
deletes a class-14 item (`PARTY-M100-034`). The client's inventory mirror at a mission start was
not traced.

## Open questions

- The remaining bits of `+0x18c` (`PARTY-FLAG-003`), and the eleven sites that
  copy the whole word between drawables.
- What the three replaced sub-objects are (`PARTY-LOSS-006`: `+0x154`,
  `+0x158`, `+0x10`), and the two group references `+0x40`/`+0x44`
  (`PARTY-ROSTER-002`).
- A second campaign. Every figure about how many (five players, one carried
  root, fifteen mercenary types) is a fact about the one campaign this install
  ships. The structures are read from code and do not depend on it; the counts
  do.
- Whether the `0xbe` carry also fires on the campaign's mission-to-mission edge,
  and what builds the human `Player` before the campaign's first map load, the
  one boundary `R0423`'s reuse arm cannot serve (`PARTY-PERSIST-014`,
  `PARTY-PERSIST-028`).
- The four writers of `player+0x20` classified only by their append site
  (`PARTY-WRITE-011`): `R0151`, `R0062`, `R0003` and
  `R0432`. Each is one listing.
- `actor+0x13c`, the flag that decides whether `R0823` repairs a hero or
  leaves it alone (`PARTY-INSTALL-012`), and `actor+0x70`'s writers. One writer
  of `+0x13c` is named: the mission-end cull sets it to 0 on every survivor
  (`PARTY-ENDCULL-026`), the state that makes the repair arm return a carried
  hero untouched. What sets it non-zero, other than corpse decay, is not read.

## Group membership on joins

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-039 | Owner-transfer instants 19/22 give each transferred actor a fresh Group; successful town AddHero grants also receive one fresh Group per actor. | High | ● active | [EXP-0530](../experiments/EXP-0530-group-joins/) |
| PARTY-040 | The command-0x38 hire loop creates one Player Group per nonzero type and puts all actors of that type in it; Catapult and Ballista use the same Group path. | High | ● active | [EXP-0530](../experiments/EXP-0530-group-joins/) |

### PARTY-039

`R0064` detaches the actor, changes its owner, appends the owner's flat
index, allocates a Group at `L14322`, constructs it at `L07379`, appends it
to Player+24 at `L07380` and inserts the actor at `L07381`. It does not
select an existing destination Group. Instant 19 calls it once at `L01871`;
instant 22 calls it separately per source member at `L01872`. The latter
therefore splits the transferred population into separate new Groups.

Town `AddHero[]` reaches command 0x49 through the already established
PARTY-ADDHERO-017 path. Its successful `R0066` branch constructs a Group
at `L14240`, appends it at `L14323` and inserts its new actor at `L14324`.
PARTY-JOIN-025 and PARTY-ADDHERO-017 supply script/command identity; the native
listings reread destination construction and insertion. Both paths use the
ordinary member append and its ownership stores, SAV-GRPLOAD-560.

**Confidence.** High for the named normal successful insertion paths. Complete
transfer and grant destination sequences exclude selection of an existing
Group and a successful actor left without a Group. Instant 22's repeated call
excludes transfer of its original Group as one object. EN/RU executable hashes
are equal; this is one code witness. Linear Capstone listings do not establish
all script producers or whole-runtime preservation after insertion.

**Unknown.** Allocation failure, later callbacks and the first town SAVE after
an arbitrary script join. No new script-data census or runtime observation was
made. Group+1c initialization retains SAV-GRPNEW-576/SAV-GRPFIRSTSAVE-579's limits.

### PARTY-040

`R1142` removes the mission element, then iterates the remaining u16
counts in type order. A zero count branches back at `L14325`. Each nonzero
entry constructs one 0x48-byte Group at `L14241` and appends it to Player+24
at `L07342`, before the inner actor loop starts. That loop runs i=1..n
(`L14326..L14327`) and appends every actor to that same local Group at
`L07345`. Its back edge reaches no Group allocation. The next type reaches
a new allocation. For vector counts n[t], the local result is exactly
sum(n[t]>0) fresh Groups, with n[t] new actors in each corresponding Group.

Indices 0 and 1 use `Unit(0x198)` at `L14328..L09219`; higher indices use
`Human(0x1e8)` at `L14329..L03123`. Both join the common owner/flat-index/Group
suffix at `L14330..L07345`. MERC-LEVEL-005 identifies types 1/2 as Catapult
and Ballista; those literal names were reused, not remeasured. Command identity
and mission-vector framing reuse MERC-CMD-007. SAV-617's one-type/three-actor
witness is compatible with this per-type rule; it is not a mixed-type witness.

**Confidence.** High for allocation count and membership in the complete named
hire loop on valid input and successful allocations. The allocation lies outside
the actor loop and inside the nonzero-type branch, excluding per-command,
per-actor and shared-existing-Group models. The two constructor branches meet
before the same membership call, excluding a separate siege Group policy.
No repaired Ghidra project or whole-image negative enumeration is claimed.

**Unknown.** Failure paths, callbacks beyond the local Group-insertion boundary,
malformed vectors, multiplayer hire, and a native mixed/siege hire SAVE witness.


## Empty Group lifetime in the read paths

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-041 | The read member-detach clears actor+70; owner transfer and tavern roster rebuild use it without a local empty-Group destruction arm. | High / Medium | ● active | [EXP-0570](../experiments/EXP-0570-empty-groups/) |
| PARTY-042 | Player removal invokes Group deletion after a zero member count and zero owning Player+28; teardown and the mission-end discard arm reach this helper. | High / Medium | ● active | [EXP-0570](../experiments/EXP-0570-empty-groups/) |
| PARTY-043 | ROM1 inn: leaving sends the hire, which makes Groups and debits once; entering credits the tracked sum once and detaches the marked, with no local Group-delete arm. No second refund in a visit was found (Medium: indirect calls). | High / Medium | ● active (amended) | [EXP-0570](../experiments/EXP-0570-empty-groups/), [EXP-0808](../experiments/EXP-0808-gaps-town/) |

### PARTY-041

`R1140` calls `R1133` on the member collection, then clears
actor+70. `R0152` first calls this detach when actor+70 is nonzero,
then appends to its destination and stamps the new Group and owner pointers.
`R0064` uses the same detach before changing owner and constructing
the destination Group. Its later event path remains unread. PARTY-039's
destination rule stands.

`R1555` selects actors whose server mercenary-type byte +14c is
nonzero, calls the detach, then calls `L09224` on the flat index.
MERC-TYPE-001 supplies the byte's type meaning. All four caller/helper bodies
named above were read whole. Their local detach sequences contain no
member-count test followed by a Group-delete call.

**Confidence.** High for the calls, order and actor+70 store. Medium for
retention of a newly emptied source Group through the composed paths.
The bounded negative covers these complete bodies, not the image.
The member lookup comparator `R0072`, node release `R0303`,
flat destruction `L09224` and event closures were not read.

**Unknown.** Whether these callees or later callbacks remove the source Group,
and the complete town dismissal/sale and script-removal populations.
A read through the listed helpers and the reached town/script dispatches,
or a before/after original list trace, would settle retention.

### PARTY-042

`R2059` captures actor+70 and calls `R1140`.
It reads the resulting member count through `R0197` and
`R1369`. It calls `R1582` on this Player's +24 list only
if that count is zero and the Player reached through Group+44 has +28 zero.
It then removes the actor from the Player's flat index.

The complete `R0427` sweep calls this helper after actor+54 equals
10, including a second test after virtual +18. TRIG-REAP-017 distinguishes
teardown from the preceding dying interval at its existing grade.
`R1388` calls the helper before actor virtual +4.
The complete `R0826` discard arm calls that wrapper for actors
outside type word 21..3f. PARTY-ENDCULL-026 supplies the mission-end role.

**Confidence.** High for the exact local predicates and reached calls.
The count getters and removal wrapper were read whole. No meaning for
Player+28 is inferred from its position. Medium for the retained/destroyed
population after transitive node, actor, Group and event callbacks.
AI-628 states the collection edge separately.

**Unknown.** Actual post-callback list identity, whole return-to-town chronology,
actor virtual targets and general town/script removal. The full continuation
`R0701:L13901`, the callback addresses in the experiment's edge ledger,
and a paired original town SAVE would settle those different boundaries.

### PARTY-043

The complete `R1142` constructs and appends a Group before each
nonzero type's actor loop. It commits owner, flat-index and Group membership
before calling `R0449` once with the negated accumulated Tavern+9c.
PARTY-040 supplies the already established per-type Group partition.

The complete `R1555` first calls the same purse helper with positive
Tavern+9c, then detaches each selected actor with nonzero +14c and destroys
its flat-index entry. It later resets Tavern+9c to zero and builds stock.
`R0449` adds its delta to Player+38, stores the result and posts
event 67 through unread `R0623`. The addition is a dword operation.

The read entry `R1318` calls command-37 sender `R0645`
before its activation dispatch. The read exit `R0786` calls
command-38 sender `R1653` before closing its panels.
MERC-CMD-007 supplies the senders' reached server-command identities.

**Confidence.** High for local commit-before-debit and refund-before-detach
order and purse arithmetic. Medium for source-Group retention through unread
flat destruction and event closures. The whole bodies contain no explicit
empty-Group deletion arm; that negative has this body population only.

**Unknown.** Transport failure and the identity of a squad over repeated visits.

**Amended.** EXP-0808 Q7. What the player sees: on entering the inn the price of the last squad comes back, once; it is taken again on leaving if he keeps the squad. The two direct senders are the entry `L09216` and the exit `L09217`. Two rebuilds without a fresh charge cannot credit the same amount twice, since the first one clears it.

## Party after LOAD

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-047 | In 27 complete walks plus 1 truncated walk of original-authored saves the human Player is the first Player (slot 1, id 1, +28 zero, hero in its Groups); 0 of 1,004 members (1,050 with the truncated walk) carry another Player's owner key. | High / Medium | ✔ promoted | [EXP-0603](../experiments/EXP-0603-groups/) |

### PARTY-047

- Population: 28 unique original-authored saves (`savdoc -mode
  group-selectors`): 27 complete walks and 1 truncated walk
  (`2026-08-15/game0018.sav`: Players 1 to 5 and 16 Groups read, later
  records unwalked). Per Player the census reads the
  slot word, the id `+0x08`, `+0x28` and the Group members; per member it
  compares the saved Token owner key with the enclosing Player's key.
- In all 28 the first Player has slot 1, id 1 and `+28` zero, and its Groups
  hold the hero. No other Player has `+28` zero.
- Members in the 27 complete walks: 76 in +28-zero Players' Groups, 928 in
  +28-one Players' Groups, 1,004 in all. With the truncated walk: 79, 971 and
  1,050. All carry the enclosing Player's key; no member is a back-reference
  or null. Every Group's `+0x44` equals the enclosing Player's key.
- Player LOAD stamps each member's owner with the enclosing Player and appends
  it to that Player's flat index (SAV-GRPOWNER-561, PARTY-ORIGIN-010). A party
  actor saved in another Player's Group is therefore restored as that Player's
  actor, not the party's; the census holds no such actor.

**Confidence.** High for the census over this population. Medium that the
party after LOAD is exactly the +28-zero Player's members: the client-to-Player
binding is PARTY-GROUP-009's Medium.

**Unknown.** A save holding an actor that a script moved to an AI Player and
back (PARTY-039), loaded in the original with the party roster watched, would
settle the cross-Player case.

## Bytes of a new network character file with no store

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-055 | No store of the object bytes at file `+0x2c` and `+0x70` of a new network character in constructor `L20297` or in the `0x450`/`0x4cc` store census of `L08454..L13260`; `HeapAlloc` flags 0 request no zeroing, contents Unknown. | Medium | ✔ promoted | [EXP-0683](../experiments/EXP-0683-rom1-sav-sim/) |

### PARTY-055

Listings in `experiments/EXP-0683-rom1-sav-sim/evidence/` (`n12`, `n13`, `n14`, `n15`, `n16`, `n17`); EN `rom.exe`, linear decode. The object is the character object at main frame `+0x420` (`HERO-213`, `HERO-240`); file `+0x2c` is object `+0x30` (32 bytes) and file `+0x70` is object `+0xac` (28 bytes) (`HERO-241`).

- Writer, by `HERO-241` and `HERO-213` (not re-read): `R2314` writes the file rows from `this+0x8`, `+0x10`, `+0x30`, `+0x70`, `+0x74`, `+0x90..+0xa8` and `+0xac`; the flags dword at file `+0x4c` is stored as 1 by `R1553` (`L19226`) and has bit 2 ORed in by the Play arm (`L19233`), giving 5; the spans of the short form (140 bytes) are the ones `HERO-241` tabulates.
- Constructor of the object, `L20297` (window `n13`, read to its `ret` at `L20378`): it installs vtable words, builds the members at `+0xcc`, `+0xe4`, `+0xf8` and `+0x110`, stores `-1` at `+0x10c`, zero at `+0x78`, `+0x7c`, `+0x80`, `+0x84`, and copies the 5-byte string `Self` to `+0x10` (`L20379`..`L20380`). It has no store at `+0x30` or `+0xac`, no `rep stos` and no call that takes the object's address as a block to clear.
- The frame constructor `R0341` calls it at `L20381` with `ecx = esi + 0x420` (`L20382`); the listing of `R0341` (`EXP-0674` window `w-471790`) holds no `rep stos`. `InitInstance` allocates `0x6d0` bytes through `R0747` (`L09307`..`L09308`) and passes the result to `R0341` (`L20383`..`L09309`).
- Allocation: `R0747` calls `R0722` (`AI-573`), which calls `R0748` with the heap word `[L20384]`; that calls `R1567` (`L20385`). `R1567` rounds the size up to a multiple of 16, uses the small-block path through `R1568` (`L20386`) only when the rounded size is at most the dword at `L08240` (initial value `0x1e0`, `n17`), and otherwise calls `HeapAlloc` through the import slot `L08174` with the flags `0` (`L20387`..`L08241`). `0x6d0` rounds to `0x6e0`, above the initial limit. No `HEAP_ZERO_MEMORY` flag is passed, so zeroing is not requested and the contents are Unknown. `SAV-HUMALLOC-504` reads the same route at size `0x1e8` (threshold `L08240` image value `0x1e0`, `HeapAlloc` flags 0 at `L08241`, contents Unknown) and `SAV-GRPALLOC-577` the small-block path, which clears no payload.
- Census (`n12`): over `.text` the stores at displacement `0x450` (object `+0x30` in frame terms) number 0 and the stores at `0x4cc` number 1, `L20388`, through `eax` in a routine not attributed to this object; no store at those displacements exists for the frame.

**Confidence.** Medium: the negative is bounded to the constructor body and to the displacement census (stores at `0x450` and `0x4cc` in `L08454..L13260`); object-relative stores (`+0x30`, `+0xac` through `this`) outside the constructor and block copies were not searched. The instruction facts are read (constructor, allocator path, flags argument); `SAV-HUMALLOC-504` narrows the `L08240` question (image value `0x1e0` read; a writer of the dword at run time is not excluded), a stored character row copied into the object (`R0592`) can overwrite the spans in a later path (not the new-character path), and the value of fresh `HeapAlloc` memory is the system heap's, not this program's.

**Unknown.** The two spans' values in a file written by a new character: the allocation requests no zeroing and the contents are Unknown. A run of the EN original that creates one network character and keeps a copy of `game0000.chr` outside the repository, compared with `HERO-241`'s table, settles both spans.

**Amends.** `HERO-241` (its Unknown on the two spans: this claim names the allocation as their source, with no stored value). **Extends.** `HERO-240`, `HERO-213`, `AI-573`, `SAV-HUMALLOC-504`, `SAV-GRPALLOC-577`.

## Hired and unnamed members at a hero ordinal (EXP-0729)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-060 | A hired unit is never bound to a hero ordinal: the hire loop leaves its name empty and the scan skips an empty name first (no later naming found, Medium). A LOAD binds again, a joined actor after the party (Medium). | High / Medium | ✔ promoted | [EXP-0729](../experiments/EXP-0729-rom1-campaign-1/EXP-0729.md) |

### PARTY-060

Windows `evidence/nav/r1-rom1/q1-hire.txt`, `evidence/nav/r2-rom1/q1-unitctor.txt`, `q1-hirefmt.txt`,
`evidence/nav/r3-rom1/q1-join.txt`, `evidence/nav/r5-rom1/q1-humanname.txt`, `q1-familyctor.txt`,
`q1-scan.txt`, `evidence/nav/r9-rom1/q1-familytail.txt`, `q1-humantail1.txt`, `q1-humantail2.txt`, `q1-familytext.txt`.

- Scan. `R0508` takes `actor+0x80` first in both walks (`L04516`, `L04517`); an actor whose text has length 0 is
  skipped before the sex, class and face test (`TRIG-HEROORD-075`).
- Hired Human (types 3 and up). `R1142` formats the row name with the text at `L10141`, `NPC%02d_%d` (`L10139`),
  and calls the constructor `R0497` with that name, 0 and 0 (`L19479..L03123`). The constructor body `R0656`
  writes `+0x80` only after its test of the name against the text at `L09562` (`Hero`, `TRIG-MAPNAME-106`) finds it at
  the start (`L09561..L13872`); `NPC..` does not pass. The rest of the body, to `L22703`, does not touch `+0x80`.
- Hired siege unit (types 1 and 2). The constructor `R0501` default-constructs the text at `+0x80`
  (`L04501`, `L22704`). The family constructor `R0185` then assigns it the text at `L22705`
  (`L22706..L22707`), zero-filled data with no other reference found, so the name stays empty.
- The loop's tail `L14330..L07345` stores the id, the type byte `+0x14c`, the owner and the two list links. It
  writes no name.
- The same rule covers any unnamed member, the primary included: with an empty name the primary is skipped and ordinal
  10001 goes to the next named actor of the same sex, class and face, or to nobody.
- Join, then LOAD. `R0064` removes the actor from the old owner's list, stores the new owner, appends the actor to the
  new owner's flat list (`L07377`) and to a new Group appended to the Group list (`L07380`, `L07381`). A LOAD
  rebuilds the flat list from the Group list (`PARTY-ORIGIN-010`) and binds again (`TRIG-HEROBIND-077`). A named joined
  actor is then scanned after the party's earlier members and before every actor of another owner.

**Confidence.** High for the skip, the two constructors, the hire loop and the join's appends. Medium that no later
routine names a hired unit: this rests on the writer census of `HERO-NAME-079`. Medium that
`L22705` stays empty at run time (absolute references only). Medium for the order after a LOAD,
composed from the cited claims.

**Unknown.** No binding of such a party was observed. Run: the EN original on a campaign mission whose script names 10002
to 10005, a party with one hired unit and one companion; log the result of `R0508` per ordinal at the start; take an
in-mission join, SAVE, LOAD, and log the same results at the restore binding `L01841`.

**Extends.** `TRIG-MAPNAME-106` (its Unknown on `R0501`), `TRIG-HEROORD-075`, `TRIG-HEROBIND-077`, `PARTY-040`, `HERO-255` (its Unknown on a hired unit, by the name
instead of the three words).

## Inventory of a selected hired unit (EXP-0740)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-072 | In a mission a selected hired unit has no inventory: with class bit 0 clear the pack is empty and doll use, ground pickup and the shop list pass it by (bit never set later, Medium). A doll drop lacks the test. | High / Medium / Unknown | ✔ promoted (amended) | [EXP-0740](../experiments/EXP-0740-rom1-campaign-2/EXP-0740.md), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md), [EXP-0819](../experiments/EXP-0819-last-readings/EXP-0819.md), [EXP-0818](../experiments/EXP-0818-rom1-runs-9/EXP-0818.md) |

### PARTY-072

Windows `evidence/nav/r7-rom1/q8-*.txt`, `evidence/nav/r9-rom1/q8-classtest.txt`.

- The bit. The class setter `R0590` (one caller, `L03117`) gives class ids `0x20..0x3f` bit 0 of `drawable+0x18c`; a Human
  below `0x1a` gets `0x18` and no bit 0 (`DLG-PARTY-087`).
- Pack. The tail of the selection routine `R0082` (`L23110..L23111`) hands the pack the selected unit only when one unit is
  selected and view flag 8 is set, the copy of bit 0 in a mission or a shop (`MENU-270`). Otherwise it hands 0 and the
  grid is empty; the pack's double click `R1243` then does nothing.
- Doll. A hired Human is still painted, composed (`UNIT-PICT-035`); a hired siege unit has a flat portrait (Medium, by the same
  test `L09793`). The double click `R2028` and drag `R2026` need one selected unit and bit 0 (`TOWN-349`), so
  nothing worn can be taken off.
- Ground. The pickup cursor `L01682..L01678` needs bit 0. A held item released over the map goes to a unit within two
  cells only if that unit has bit 0 (`L23112`).
- Shop. The roster at `L09805` takes the bit 0 units of `R1373`, so a hired unit cannot be chosen there (`SHOP-214`).
- The gap. The doll's drop `R0240` does not test bit 0. It tests the held item, the selection count, the owner, the state
  `+0x74` (3, 7, 8 refuse) for slots 0 and 1, and the item's class flags against bit value 2 of `+0x18c`
  (`R0882`). An item with tag 0x2a also needs that bit and a bit of the unit's word `+0x1c`. The pick-up `R0339` does not test
  bit 0 either, but the two callers read do.

**Confidence.** High for each named gate. Medium that a hired unit never gets bit 0: `TERR-194` finds five setters among 68
stores, none in the client dispatcher (`ANIM-117`), and its receivers are classified by hand.

**Unknown.** A run of a release over the figure with an item lifted after the hired man was selected; no way to lift one then is read.

**Extends.** `TOWN-349`, `DLG-PARTY-087`, `UNIT-PICT-035`, `MENU-270`, `MENU-271`, `TERR-194`, `ANIM-117`.

**Amended.** EXP-0809. An item held at the moment of the group key never reaches the figure. The key first clears the selection flag of the holder, and `L13346` puts the item into the holder's pack: in front of the first visible cell or into an equal stack (`R0242`), with command 0x22 from the origin to the pack. No test of the kind of item stands there. A worn item ends in the pack too, and gold goes back to the purse. The release over the figure then finds an empty hand (`ITEM-366`).

**Amended.** [EXP-0819](../experiments/EXP-0819-last-readings/EXP-0819.md) question 6 (Medium): two ways to hold a thing while the hired man is the one selected unit are read (`PARTY-103`), and the ways to select him are listed (`PARTY-102`). Neither was run.

**Amended.** `PARTY-100`: the release over the figure was run. An empty place takes the thing on the screen only; a taken place ends the program.

## Placement of a joining character

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-056 | `R0065` places a joiner's hero through `R1145`: drop point Player `+0x60` when `server+0xc` is nonzero, else a random `.alm` entry, else a random cell; radius 0, then `max(5, trunc(sqrt(N)+4))`, N read as a count. | High / Medium | ✔ promoted | [EXP-0683](../experiments/EXP-0683-rom1-sav-sim/) |

### PARTY-056

Listings: `experiments/EXP-0683-rom1-sav-sim/evidence/n18` (`w01`, `w02`), `n19` (`w01`, `callers.tsv`, `tables.tsv`), `n21` (`w01`); EN `rom.exe`, linear decode; the walk was interpreted to `L20389` only (the window cap); `n19/w01` decodes `L20389..L20390` (it holds the constructor call `R0206` at `L14119`) and that part was decoded and not interpreted; the placement `R1145` to its `ret 0xc` at `L16005`.

- Caller: mission entry `R0131` (parameters: Player at `[ebp+8]`, flag at `[ebp+0xc]`) calls `R0065` at `L06675` when the flag is nonzero and the Player's byte `+0x3d` is 0 (`L16793`..`L06675`), then sets `+0x3d` and `+0x3f` to 1 (`L20391`, `L20392`). The Player's `+0x34` hero is tested at `L07353` (`jne L20393`); a Player without a hero takes the arm that does not reach the call. `R0065` has three call sites: `L06675`, `L06590` and `L13863` (`n19/callers.tsv`); the last two were not read.
- The hero comes from `R0823` (`HERO-244`), called at `L03847`, `L03851` (both inside `R0061`) and `L03850` (`n19/callers.tsv`).
- Drop point of the walk (`L14162`..`L06585`): with `server+0xc` nonzero (`L06606`) and the word at `Player+0x60` nonzero (`L06636`..`L06607`), the point is `x` = low byte and `y` = high byte of that word (`L20394`, `L20395`). Otherwise, when the list at `server+0x6c` has a positive count (`L20396`, `L20397`), the entry index is `L06612` with argument `count - 1` and the entry's word gives `x` and `y` the same way (`L20398`..`L20399`); the random routine `R0861(n)` is `(rand()*(n+1))/32768`, inclusive of `n` (`MISSION-DROP-002`; not re-derived here). When `x * y` is 0 (`L20400`), each coordinate becomes the result of `R0861(0x46)` plus `0x1e` (`L14435`..`L12332`), with the warning `no drop location in .alm - random used` (`L12331`..`L14163`).
- Drop-point sources, answered by older claims and not re-derived here: `Player+0x60` is stored by session opcode `0x32` (`MISSION-DROP-011`), the list at `server+0x6c` is filled by the authored action `0x10002` (`TRIG-DROP-013`), and `server+0xc` is `arg0 < 2` of the server constructor, the campaign start passing 2 (`MISSION-DROP-002`).
- Radius: `N` is the result of `R0197` on `[Player+0x20] + 4` (`L20401`), read as a count (Medium). `L20402` is called on N as a square root by the argument and result shape (body not read; no older claim reads it). The value `sqrt(N) + 4.0` is compared with `5.0` (the doubles at `L03914` and `L03956`, `n19/tables.tsv`: high dwords `0x40100000` and `0x40140000`, low dwords 0); below `5.0` it becomes `5.0` (`L20403`..`L20404`), else it stays; `R0279` truncates it toward zero (`L20405`; `FAME-027`) and the low byte is kept at `[ebp-0x44]`. The radius is therefore `max(5, trunc(sqrt(N) + 4))`.
- Placement: for the member at `Player+0x34` the walk calls `R1145` with radius 0 first (`L20406`..`L06656`); on a zero result it calls it again with the radius above (`L06587`..`L06655`); on a second zero it posts `Error - can't place hero from previous mission on map` (`L20407`..`L14154`). Other members call `R1145` once with that radius.
- `R1145(actor, x, y, radius)` (`n18/w02`): it first tries `radius*radius/2 + 2` random cells (loop counter 0 to `radius*radius/2 + 1`, the compare at `L06650` is `jle`), each `x - radius/2 + draw(radius)` and `y - radius/2 + draw(radius)` through `R0290` and the test `R1287`; if none is free and the radius is positive it scans the square `radius/2` around the point, `x` outer and `y` inner, and stops at the first cell the test accepts (`L20408`..`L14142`); on success it calls the occupy `R0050` (`L20409`), else it returns 0. Radius 0 makes two attempts, both at the point itself (`MOVE-120`).

**Confidence.** High for the drop-point order, the fallback, the compare, clamp and truncation structure of the radius, and the two-step placement, read as instructions. Medium for the radius value: N is read as a count (`R0197`, body read as a count only) and `L20402` is unread (a square root by argument and result shape). Medium that these paths are the ones a joiner on a hosted multiplayer map takes: the unread callers `L06590` and `L13863` and the tail of the walk after `L20389` are open.

**Unknown.** The two unread callers `L06590` and `L13863` and the body of `L20402`. Join a hosted two-player map in the original and record the joiner's start cell against the `.alm` drop list.

**Extends.** `HERO-244`, `MOVE-120`, `AI-453`, `MISSION-START-001`, `FAME-027`, `MISSION-DROP-002`, `MISSION-DROP-011`, `TRIG-DROP-013` (the walk's Unknowns on `Player+0x60`, `server+0x6c`, `server+0xc` and the range of `R0861` are answered by those claims; not re-derived here).

## A hired man as the one selected unit (EXP-0819)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-102 | ROM1: a hired man is the one selected unit after a click, a frame or his digit key, by key E when he is the only own unit, when the others selected with him die or vanish, and after a LOAD. His pack strip is empty and says No hero selected. | High / Medium | ● active (branch candidate) | [EXP-0819](../experiments/EXP-0819-last-readings/EXP-0819.md) |
| PARTY-103 | ROM1: Shift and a hired man's digit, then the digit, leaves the hero's thing in hand with that man the one selected unit; an empty figure place takes it, else PARTY-100. A hidden hero keeps it too, but then a plain click ends the program. | Medium | ● active (amended, branch candidate) | [EXP-0819](../experiments/EXP-0819-last-readings/EXP-0819.md), [EXP-0818](../experiments/EXP-0818-rom1-runs-9/EXP-0818.md), [EXP-0824](../experiments/EXP-0824-rom1-runs-12/) |

### PARTY-102

RU and EN are one file. Selection is flag `+0x7c`; its setter is class slot `+0x14`, `L13346`. Evidence `census.txt`: the callers that set the flag.

| Way in a mission | Routine | Note |
|---|---|---|
| click on him, frame round him alone | `R0212` | Shift adds or takes away |
| digit key, digit key twice | `R1682`, `R1681` | every unit with that digit; no test of class |
| key E | `L24129` | all own units, so he must be the only one |
| the others selected with him die or are taken off | `L24336` | the selection shrinks to him |
| the others selected with him are hidden | `R1505` | the flag is stored without the setter |
| LOAD | `L22662` | the saved selection |

- A new mission selects nobody (`UNIT-685`). The pickers of the shop, the inn and the school take heroes only
- **What shows.** The strip has no list and shows No hero selected (`MENU-478`). His figure and card are drawn
- **What it accepts.** Nothing can be taken off him, by drag or by double click: both ask bit 0 of `+0x18c`, which a hired man lacks (`PARTY-072`). The release over the figure does not ask it; see `PARTY-103`

**Confidence.** High for the routines and the gates. Medium that the table is complete: the census finds calls that push the constant 1 and the direct stores named here.

**Extends.** `PARTY-072`, `MENU-270`, `UNIT-603`.

### PARTY-103

RU and EN are one file.

- **The usual way.** When the flag of the first selected unit is cleared, the setter `L13346` returns the held thing to the pack. So a digit key or a frame leaves the hand empty. A click with a thing in hand is a release, not a plain selection (`ITEM-366`); in the run it fell to the ground and selected nobody (`MENU-524`, `MENU-772`)
- **Gap 1.** Shift and his digit add him. If he comes first in the walk of the map's units, he is now the first selected. The plain digit then clears the hero, who is no longer the first, and the thing stays in the hand. `MENU-438` has this gap for gold
- **Gap 2.** The hiding of a unit `R1505` stores 0 in the flag itself and never comes to the setter
- **The release over the figure** `R0240` asks the class of the thing, the owner and the unit's state, not bit 0. If they pass, it puts the thing on the figure and sends command 0x22 with the hired man as the unit, the old source and place, target 1 (`L17203`)
- **The server** looks for that place in the hired man's own pack or on his body (`ITEM-438`). His pack is empty, so for a thing of the hero's pack the order does nothing. The thing stays the hero's

**Confidence.** Medium: the way through a hidden hero is read in parts and was not run; the digit-key way was run (`PARTY-100`).

**Unknown.** The way through a hidden hero in play.

**Extends.** `ITEM-366`, `MENU-524`, `PARTY-072`, `MENU-438`, `UNIT-440`.

**Amended.** EXP-0818 ran the first way (`PARTY-100`). With an empty place the figure takes the thing and the server moves nothing, as read. With a taken place, and when the hired man comes after the hero in the walk, the program ends. The second
way was not run.

**Amended.** EXP-0824, `PARTY-104`: the second way was run with a written bit. No play of a single game was found that hides the hero. With him hidden the thing does stay in the hand, but a click without Shift on the hired man, and by reading his plain digit, ends the program at `L28030`. Only Shift and the
digit select him with the thing still in the hand (read).

## A thing of the hero let go on a hired man's figure (EXP-0818)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-100 | ROM1, seen: with the hired man before the hero in the unit walk, an empty place of his figure shows the hero's thing, which the server keeps (Medium: one LOAD); a taken place ends the program. After the hero, the plain digit ends it. | High / Medium | ● active (amended) | [EXP-0818](../experiments/EXP-0818-rom1-runs-9/EXP-0818.md), [EXP-0824](../experiments/EXP-0824-rom1-runs-12/) |

### PARTY-100

Readings `evidence/runs/readings.md`, "A thing in the hand and a hired man". EN, mission 31, four launches; `rom.exe` is one file in EN and RU. The hired man has digit 1. The
button stays down from the lift to the release: the hero is chosen, his thing is lifted, Shift+1, 1, release over the figure.

| The hired man in the walk of the units | Thing | His place | Seen |
|---|---|---|---|
| before the hero | amulet of the pack | empty | the figure takes it; order 0x22 goes out for the hired man; the server moves nothing |
| before the hero | ring worn by the hero | empty | the same; the hero's figure loses it, his body on the server keeps it |
| before the hero | sword of the pack | taken | fault `c0000005` at `L28029` at the release, the program ends |
| before the hero | mail worn by the hero | taken | the same |
| after the hero | sword of the pack | - | fault `c0000005` at `L28030` at the plain digit, the program ends |

- **Read, a taken place.** `L28031..L28032`: with a thing in the place the routine first hands it to the pack strip, slot `+0x78`. For a hired man the strip has no list, `+0x84` is 0, and `R1783` reads through it at `L28029`. The order
  0x22 stands after that (`L17203`), so nothing reaches the server.
- **Read, an empty place.** The jump at `L28033` passes the strip by. The place gets the thing (`L04848`) and the order is sent.
- **Read, the hired man after the hero.** The hero is still the first selected unit when the plain digit clears him. The setter gives the held thing back to the strip, `L24123..L28030`, and reads the strip's word `+0x90`. The strip already
  shows the hired man's empty pack and the word is 0.
- **After the empty place.** The amulet was gone from the hero's strip and stood on the hired man's figure, also after both were chosen again. The server's pack of the hero held it all the time. When the hero got one more thing, his strip was
  sent anew and showed the amulet again; the hired man's place still held it. On his picture only a thin chain at the neck is seen, since his mail hides the rest.
- **LOAD.** A SAVE was made after the ring case and loaded. The hero wore the ring again and the hired man's place was empty.

**Confidence.** High for the two faults and the way past the strip: read, and each fault logged at its address. Medium for what the screen shows after the empty place: two cases, one LOAD.

**Unknown.** A potion or a book over the figure, a release over the strip, and the way through a hidden hero (`PARTY-103`): not run.

**Amends.** `PARTY-103`, `PARTY-072`. **Extends.** `UNIT-603`, `ITEM-366`, `MENU-524`.

**Amended.** EXP-0824, `PARTY-104`: the way through a hidden hero is run. A click without Shift on the hired man ends the program at `L28030`, the same address as the plain digit here.

## A thing in the hand and a hidden hero (EXP-0824)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-104 | ROM1: no play of a single game was found that hides the hero (Medium). With the hidden bit written he leaves the selection, the thing stays in the hand, and a click without Shift on a hired man ends the program. | High / Medium | ● active (branch candidate) | [EXP-0824](../experiments/EXP-0824-rom1-runs-12/) |

### PARTY-104

Readings `evidence/runs/readings.md`, "The hidden hero". EN, the scene of `MENU-772`.

- **Read, who is hidden.** The map step `R0334` calls the hiding routine `R1505` for each drawable (`L03069`), the only call of slot `+0x4c` found below `L28102`. An own unit passes its sight test (`L12744`, `UNIT-1013`). What is left is bit 0x80 of the
  drawable's word `+0x18c`.
- **Read, who sets the bit.** Only the arm of message 0x74 ORs 0x80 into the word in the client's message routine (`L07289`). Its senders are the instants 16, 18 and 32 and the visit of a Shop on a map (`UNIT-712`). No shipped map names a unit of the human player in
  these instants (`TRIG-287`). The visit takes the unit off only in a multiplayer game, and the owner is sent 0 straight after (`R0121`).
- **Seen, the bit written with a scroll in the hand.** The hero's picture went, no unit was selected, the strip said No hero selected, and the scroll stayed on the pointer. The word of the main unit, `view+0x138`, still held the hero.
- **Seen, one click on a hired man.** The program ended with the fault `c0000005` at `L28030`. No unit counts as selected, so the click goes to `R0212`, which clears the flag of every unit (`L23553`). At the main unit, the hero, the setter `L13346` gives the
  thing back to the strip; the strip has no list and its word `+0x90` is 0.
- **Read, his digit key.** `R1682` calls the same setter with 0 for every unit of another digit (`L28103..L28104`), so the plain digit ends the program too. With Shift nothing is cleared (`L24126`): he alone is selected and the thing stays in the hand. That is the
  state in which `PARTY-100` lets it go on his figure.
- **Read, a click with Shift.** `L00681..L28105` latch Shift and `L28106` jumps past the clearing loop, so the hired man is selected and nothing goes back to the strip. The recount `L12882` puts him in `view+0x138`. The release, with a count of 1
  (`L24134..L28107`), then sends 0x22 for him at his own cell (`L28108..L23088`; he has no bit 0) with the thing's pack place, and empties the hand. His pack is empty, so by `PARTY-103` the server moves nothing (Medium: read, not run).

**Confidence.** High for the fault: read, and logged at its address. High for the senders of the bit in the routines named; Medium for "no play": it rests on the counts of `TRIG-287` and `UNIT-712`.

**Unknown.** A click with Shift on a hired man while the hero is hidden: not run. Run: the same scene and bit, Shift held, read the command and the hand. A multiplayer visit of a Shop with a thing in the hand: not run.

**Writes.** Bit 0x80 of the hero's drawable word, once. It alone made the state possible.

**Amends.** `PARTY-103`. **Extends.** `PARTY-100`, `UNIT-1013`, `UNIT-712`.

## Hire type and the survivor count

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| PARTY-106 | ROM1 EN and RU count survivors by the client's class bit (class below 26) and hire type 1 to 15. Catapult and Ballista lack the bit and add zero with or without LOAD. Summoned and map units lack the type (Medium in play). | High / Medium | ✔ promoted | [EXP-0836](../experiments/EXP-0836-hire-bit/) |

### PARTY-106

- In ROM1 EN and RU the hire command joins both bodies at `L09214`, writing the one-based type at actor `+0x14c`. Inn stock also has a type (`L08091`, `L08092`). For a full single-player owner update, `L28186` skips zero and `L10131` submits a nonzero type. The client starts at zero (`L10348`) and takes the byte at `L10132` under mask `0x40000000`. Omission leaves an existing drawable alone.
- Class arrives separately under `0x4000` (`L04215`, `L04219`, `L02143`). The call at `L03117` sets flag `0x10` below 26 (`L11021`). Classes 26 and 27 branch past the store (`L28187`, `L28188`). All 52 Human type-level inputs per edition fall below 26. The two siege inputs are 26 and 27 (`model.tsv`).
- Of 45 direct drawable stores at `+0x18c`, `L11021` sets bit 4 by class and `L28189` sets it on a separate speaker. `L28190` copies another drawable's flags. The remaining 42 stores use constants or masks that can preserve or clear the bit but cannot introduce it (`writers.tsv`). High for these operands. Medium for excluding other writes through aliases or bulk copies.
- At mission end `L10145` calls the tally before the client cull. In `R1373` local ownership, stage zero and bit 0 clear precede insertion into the bit-4 list (`L07274..L28191`). Only matches against 1..15 increment a word (`L07286..L10147`). A set flag replaces the pool with this count (`L10162`). A clear flag permits a one-head increase only below the cap (`L28192..L10163`). The flags then clear (`L10150`).
- The shared zero at `L28193` survives the examined summon and placement paths. Even a placed Human in that list with the same template as a hire adds zero. A successful summoned hero in the hero band takes the first list. The separate server cull reads the class word (`L28194..L17249`).

- With a siege hire the tally gives zero even for a survivor. The empty pool removes that type from the shelf (`L07507`, `MERC-POOL-011`). The next mission end without that type restores one, subject to the usual shelf conditions. Medium in play. In all 242 original campaign records, pools 1 and 2 equal their caps of one. Both flags are set in five records and clear in 237. No record shows a flag cleared after an identified siege hire. This population neither confirms nor contradicts the loss after a win.

**Confidence.** High for these branch outcomes on the stated inputs. Medium from creation or LOAD through victory. The sweep in `access.tsv` leaves wider operands and bulk copies untyped. The state message must reach a fresh drawable with no intervening change.

**Unknown.** Actual delivery, survival and the pool seen after a win. Compare uninterrupted and reloaded missions with live hires and untyped controls. Record the two lists and pool at `L28195..L10150`.

**Amends.** `PARTY-FLAG-003`, `PARTY-MERC-007`, `PARTY-M20-032`, `MERC-DEATH-006`.
