# Operation vocabulary

[Reference](format.md)

## Operation vocabulary

The promoted core state and outcome operations below are `TRIG-ACT-004` (instants
3, 8, 4 and 5) and `TRIG-COND-003` (check 19 and build-time opcode `0x10002`).
TRIG-COND-003 is partially retracted for its separate check-22 movement implication;
the variable operations below retain their evidence:

```
instant 3   slot[p0] = p1        set a mission variable
instant 8   slot[p0]++           increment it
instant 4   win
instant 5   lose
check   19  slot = slot[p0]      read a variable back into a comparable slot
check   0x10002  (build-time)    declare a variable and preset it to value[0]
```

A condition's constant operand is itself a check node with opcode `0x10002`, given a slot and
preset once at build. There is no immediate operand anywhere: **a comparison is always slot
against slot.**

Additional operation-specific rules
(`TRIG-SACK-022`…`TRIG-GIVEALL-025`):

```
check   14   slot = (a sack exists at cell (p0,p1)) ? 1 : 0
             p0 and p1 are read as BYTES; the sack itself is never yielded
instant 2    broadcast a "show message p0" packet to every client
             writes no slot, no counter, no latch and no actor field
instant 20   move the unit's whole item container to a sack at the unit's OWN cell,
             merging into a sack already there, and give the unit a fresh empty one
instant 28   move the whole container from the first Target_Unit to the second,
             destroy the source, re-seat the giver, notify each owner separately
```

The receiving pack has no entry limit in this move: each unit joins an equal item or is appended (`ITEM-363`).

The container is `actor+0x7c` (`ITEM-CONT-004`) and the routine that moves it **deletes**
it, which is why both instants must re-seat the giver. A consumer maintaining a cell→sack
index for pick-ups already has everything check 14 needs; one that does not will implement
the check against the wrong structure. A death drain into an existing sack moves the items head
first and adds each at the receiving container's index `+0x1c` or onto an equal stack (`ITEM-256`).

Three more (`TRIG-ADDITEM-027` (amended)…`TRIG-NEAREST-029`):

```
instant 12   obj = itemFactory(rec+0x40); if obj, add it to the Target_Unit's container
             a CREATION, not a transfer -- nothing is taken from anywhere.
             The owner notification runs even when the code decodes to null.
instant 23   Target_Player money += p0, then a packet carrying the NEW balance
             addressed to that player alone. An accumulate, no clamp, no floor.
check   15   slot = min over every unit the Target_Player owns of
             chebyshev(unit cell, (p0,p1)); 0xff when the player owns none
             p0 and p1 are read as BYTES. There is no unit parameter.
```

Check 15 returns 0xff when no qualifying actor exists. Comparing that result
with `<=constant` differs from treating an empty result as zero.

Instant 23 with `p0 = -(purse + 100)` leaves the purse at -100 on the server
and in the client mirror, posts no gold line, and a save writes -100 through
the XOR key (u32 2750988497), which a load gives back (`TRIG-170`; High as instructions, Medium for the composed state).

### The three item arms

The image-wide caller clauses of `TRIG-TAKEITEM-038` and `TRIG-XFERITEM-039` are partially
retracted; their dispatcher behavior remains supported. `TRIG-ITEMTEST-040` bounds its
lookup population to its named direct callers.

Instants 11, 12 and 13 all end by resyncing a unit's inventory to its owner, and they are
easy to confuse. They differ in what they do to the container and in how many packets they
emit.

```
instant 11   take ONE unit of item (u16)rec+0x40 out of the FIRST Target_Unit's
             container; notify that unit's owner UNCONDITIONALLY; then, only if
             something was taken, add it to the SECOND Target_Unit's container and
             notify that owner too. One packet on a miss, two on a hit.
             No shipped map authors this opcode.
instant 12   obj = itemFactory((u16)rec+0x40); if obj, add it to the Target_Unit's
             container. A CREATION -- nothing is taken from anywhere. One packet,
             emitted even when the code decodes to null.
instant 13   take ONE unit of item (u16)rec+0x40 out of the Target_Unit's container
             and FREE it through the object's own scalar deleting destructor
             (vtable slot +0x04, argument 1). One packet, emitted even on a miss.
check   12   1 iff the Target_Unit's container holds item (u16)rec+0x40, else 0
check   17   the same 64 bytes as check 12, emitted twice. Only 17 is authored.
```

The take is `R1522` and arms 11 and 13 are its only callers in the image. It
**detaches**: a stack of `n > 1` is split, one unit off through the item's `vt+0x40`, and a
count of `0` or `1` is unlinked from the container list outright. Either way the container's
running load `+0x20` drops by `(i16)+0x4a * (u16)+0x42`. So instant 13 removes exactly one
unit of a stack, not the stack, and a consumer must unlink before freeing. Checks 12 and 17
run the same lookup without detaching, so either is the non-destructive predicate for
"would instant 13 destroy something here".

The item field is a **word** at `rec+0x40`, written by the builder as `0xe18 + V` from the
authored `Item` value `V`, and it is matched against `(u16)item+0x40` on the object. Instant
11's destination comes from `rec+0x3c`, which the builder fills with the *second* reference
of whichever kind reached its own second slot -- unit, group and player each have their own
first/second flag and all three store to that one field. So `rec+0x3c` holds a unit only when
the node declares two `Target_Unit` parameters, which is what the editor's own declaration
for the opcode does.

## Spell and effect arguments

Actions 21 and 24 use one-based Spells ids 1..28 from
`World\Data\Data.bin`, shipped as `world.res:data/data.bin`. The Spell
constructor takes low8(argument); localized name is `main\text\spell.txt`
line `id-1`. Choose the stored id, not a localized string or zero-based row.
EN id 19 is definition `Wall of Earth`, displayed `Stone Wall`; id 25 is
`Control Spirit`, displayed `Raise Spirit`. Values outside the definition
domain have no established safe execution behavior. — TRIG-SPELLDOMAIN-141

Action 25 stores the same low-byte id. Within the installed definition
domain, action 25's entry-cast ids are 1..25 and 27..28. The read value tests
exclude only 0 and 26; they do not impose an upper bound of 28. Execution of
undefined byte ids 29..255 remains Unknown. Zero disables that entry cast;
26 selects the separate
relocation operation although Spells row 26 is Teleport. Completed casts
and target admission require a runtime witness. — TRIG-SPELLDOMAIN-141

Actions 29 and 30 match the object's spell-identity byte +0x0c against a
full-dword parameter. Their spell-produced objects use the same one-based
ids; ordinary Effect kind +0x3c is a different field. Values above 255
cannot match. A matching live object is required: a definition row alone
does not establish an attached effect. Non-spell id-0 effects exist; the
complete producer population remains Unknown. — TRIG-EFFECTDOMAIN-142

The earlier action-30 low-byte parameter comparison in TRIG-EFFECTTIME-034
is superseded by TRIG-EFFECTDOMAIN-142. Its loop, destination and persistence
clauses remain. Shipped maps use these values, with counts per root:

| Action | Nodes | Value x count |
|---|---:|---|
| 21 | 35 | 3 x3, 8 x3, 17 x1, 19 x23, 21 x5 |
| 24 | 20 | 5 x4, 10 x4, 16 x4, 20 x3, 22 x4, 23 x1 |
| 25 | 2 | 3 x1, 9 x1 |
| 29 | 23 | 3 x1, 19 x22 |
| 30 | 2 | 20 x2 |

Population: EN 38 maps (28 archived, 10 loose); RU 34 (28 archived, 6 loose),
including one loose map without a script record. All authored nodes count,
including unreferenced nodes. Each root has 82 selected nodes; every value
resolves to Spells. This establishes row resolution, not runtime activation.
— TRIG-SPELLCORPUS-143

### The campaign-reachable closure arms (`TRIG-CLOSURE-037`, amended)

The last campaign-reachable helpers are exact enough to implement directly. Parameters below
are the builder-packed `p` sequence, not the authored `Par` positions.

```
check 9:
    if subject.order.pending != 5: slot = 0
    else:                          slot = subject.order.target.mapUnitID

instant 21: castFromCell(p0, p1, p2, p3, spell=p4, power=(p5 != 0 ? p5 : 99))
instant 24: castFromCellAtUnit(p0, p1, Target_Unit, spell=p2, power=p3)

instant 29:
    key = (u16)(((u16)p1 << 8) + (u16)p0)     // a 16-bit ADD, not an OR
    for effect in sixEffectSlotsOfCellRecord(key):
        if effect != null && (u32)effect.spellID == p2: effect.life = u16(p3)

instant 30:
    for effect in Target_Unit.attachedEffects:
        if (u32)effect.spellID == p0: effect.duration = u16(p1)

instant 34:
    if p0 == 6:  Target_Unit.health     = u16(p1)
    if p0 == 15: Target_Unit.defence    = u16(p1)
    if p0 == 16: Target_Unit.absorption = u16(p1)
    notify(Target_Unit)                 // also for every unsupported selector
```

The hit routine reads both stored words signed with no clamp: a `p1` whose low 16 bits are 32768 to 65535, or a negative `p1`, if a script can carry one (Unknown), gives a negative defence that any to-hit-plus-roll above -25536 beats (for a store of 40000; the to-hit range is not read) or a negative absorption that adds its magnitude to physical damage before the floor at 0 (`AI-999`). The shipped maps' literal stores of instant 34 are selector 6 once (value 1) and selector 16 four times (value 200); selector 15 is absent, and a script that reaches `p1` through a variable is not seen by that count.

The temporary-caster builders place `power` in `skill[Sphere]`. The accessor
`R0915` reads byte 0 of Spell-row parameter 2, whose title is `Sphere`, and the caller
masks that result to a byte before indexing the six-word skill vector. Shipped spells use only
Sphere 1..5; a custom Sphere-0 row writes General.

Instants 21 and 24 allocate a temporary actor at the source cell. A failed cast attempt retries
on a later actor tick; a successful one counts down, applies the spell, and removes the actor from
`session+0x2c`. The original save format serializes the resulting effects but not that in-flight
actor. A deterministic consumer therefore includes it in live simulation state without inventing
save persistence (`TRIG-CAST-033`).

These helpers are not script-exclusive (`TRIG-CASTACTOR-044`, exclusivity clause
retracted). A map-authored type-9 cell record also reaches the unit-target helper
through actor footprint attachment (`UNIT-M10CELL-054`, `UNIT-M10ENTRY-055`).
The two direct constructor callers do not constrain their own upstream callers.
Instant 21 takes power 99 only when the whole dword `p5` is 0. Otherwise the low signed word counts, held to
0..100 at the cast, so 65536 gives power 0. Instant 24 has no default (`TRIG-CASTACTOR-044`).

Instant 25 writes a persistent actor-entry trigger:

```
cell = (u8(p3) << 8) | u8(p2)
tail = {u8(p0), u8(p1), 0, u8(p3), 0, u8(p3)}
writeOrCreateCellRecord(cell, tail)
```

Actor attachment accepts `tail[0] != 0 && tail[0] != 26`. It uses `tail[0]` as the spell id,
`tail[1]` as power and `tail[2:4]` as the temporary caster's source x/y; the entering actor or its
current cell is the target, selected through the spell table. A separate arrival reader accepts
`tail[0] == 26` and treats `tail[4:6]` as relocation x/y. The installed nodes write spell IDs 3 and 9, selecting actor-entry
casting. Entry into either restored cell and completion of its effect remain
Unknown at runtime. `TRIG-CELLTAIL-035` is amended: its sole-reader and shipped no-effect clauses are
retracted. — TRIG-CELLTAIL-035, SAV-CELLLOAD-111. After a LOAD of mission 10 each of the two trap cells casts one Lightning per entry, and the trap stays.

Check 4's shipped selector 6 reads signed current health; check 21 reads signed current building
health. Their field identities are supplied by `HERO-HEALTH-032`, `ALM-CLS-053` and
`SAV-BLDG-037` (partially retracted only for its raw-block base, which these fields do not use).

### Reachability and Unknowns

Every successfully built check is evaluated. Actions and action-6 subcommands
require a surviving trigger reference to their node ID. Dormant and unreferenced
arms remain separate from campaign-reachable operations. EN/RU use the same
operation classes; their authored node counts can differ. `TRIG-CLOSURE-037` is amended: `TRIG-TAKEITEM-038`
supersedes its completeness clause. — TRIG-CLOSURE-037,
TRIG-INSTCENSUS-046

A unit parameter above 11000 names a person: 11001 Danath, 11002 Reniesta, 11003 Fergard, 11004 Naira. The first actor of the first player's
list, then of the world list, whose template name begins with `PC_` and that name answers. The numbers 11005 to 11008 match no installed row, and a
network map answers with nobody. No installed map uses these numbers. — TRIG-456

Instant 17 tries the cell the unit was taken from twice. Then instants 17 and 18 draw up to six cells, each axis from one cell before to two
cells after the centre, and scan the 3 x 3 square last. The clause that kept the whole search to that square is retracted. — TRIG-INSTCENSUS-046

The **editor's** names for these arms live in `Description Checks.ini` / `Description
Instants.ini` at the EN install root. Those are Map Editor files — `rom.exe` contains none
of their literals and the RU root ships neither them nor the editor — so a name in them is a
hypothesis about an arm, never a reading of it (`TRIG-CAT-026`). `Get sack` is the standing
example: it names the right index and misdescribes the result. The same names and kinds do
reach the runtime, because the editor stamps them into every authored node
(`node+0x9c + 64*i` name, `node+0x74 + 4*i` kind).

### Areas, sides and parameter values

Checks 5 and 18 name one unit and compare its state with 0x10. Neither reads a relation
word, a player or a roster slot, so no party side is evaluated there. Check 10 is the check
that reads the relation words. — TRIG-239

The box of check 2 and the circle of check 3 are plain numbers in the check's parameters, in
cells. No editor tool that draws or stores an area was found (Medium). A click with the
trigger tool passes the clicked cell and object to the dialogs. — TRIG-240

A picked catalogue entry puts its default values into text fields. The clicked object's group
replaces the default for type 2, its id for types 4 and 9, the clicked cell x for type 5 and y for
type 6. The dialogs show no list of targets and open no target (Medium). Validate reports a type-4 or
type-9 value below 10000 that no object carries. — TRIG-241


See [map presence and group operations](groups.md) for placement/removal,
cell record operations, member commands, ownership moves and population checks.

## A script loader without a caller (first game)

- A loader of `World\Mission\scr_<name>.reg` with its own numbers for Players, Groups and Units exists, but no call of it was found (Medium) and neither install holds such a file;
  no start was found that runs it. A map's own nodes are the script of a start (TRIG-291, TRIG-292, High / Medium).


## The count of script passes in the map editor (first game)

- No entry of the EN editor's 22 conditions names the number of script passes. Register 93 holds it and rises by 1 before the conditions are read. The entry
  "Return value of variable" with number 93 reads it, and no limit on the number was found (Medium); a map with 94 or more conditions overwrites it. (TRIG-297, High / Medium)

The unit and player lookups return nodes. Group insertion returns the address of the value at node +0x0c, also on a hit (TRIG-292).
