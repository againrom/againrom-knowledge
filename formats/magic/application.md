# Application and ordinary Effect lifetime

[Reference](format.md)

## Effect ownership and credit

An attached ordinary Effect has source state at+44 separate from the target's
credited actor at+40. Default Effect construction clears its source, copy
preserves it, and continuous same-id refresh retains the old source. Template
construction's null-parser arm is different: it does not write+44, and its
ordinary reach/allocation value remains Unknown. — SAV-906

The new-Effect SAV route uses the default factory and omits source+44 from its
44-byte record. An archive back-reference preserves the loaded Effect alias.
The selected post-load paths do not reconstruct its source. In contrast, the
target's raw saved credit key is explicitly remapped on world LOAD, or cleared
on a lookup miss; the no-world document arm clears it. — SAV-907, SAV-908

For nonzero Token8 periodic damage, victim HP changes before source admission.
A null source skips the source callback, negative source HP clears the source,
and zero/positive HP admit virtual+64. A duration-only timer does not make that
periodic call. Later death credit reads target+40 and can name a different actor;
an intervening source+48 callback precedes the source+60 award. Native lifetime,
later repairs and first-consumer chronology remain Unknown. — SAV-909, SAV-910. A dead source stays a valid object and gets no credit from Poison (MAGIC-1100).

## PointEffect target identity and caster non-persistence

`PointEffect`'s own+44 is the target Unit, not a source: the live constructor
writes its second argument straight into+44, and that field is the raw dword
`PointEffect::Serialize` stores/repairs (`SAV-CLASSSER-174`). Identity repair
happens once, inside `Serialize`'s own load arm; the class's separate post-load
hook never re-touches+44. SAV-1010's target-registration gloss is retracted:
the constructor's `L05872` call copies target Position into the effect's
Position; it is not list registration. The target store/repair remains valid.
— SAV-1010, SAV-1068

By direct calls new objects reach the World effect list only from the cast release `R0003` and from a
transport that has run out; a LOAD refills the list from the file. A PointEffect
whose saved target key names no loaded object keeps a null target. No pass removes
it, and its tick reads through the null without a test (Medium that a LOAD
reaches this: nothing was run). — SAV-1844

`SpellEffect`'s own+0x3c (caster) is zero-written by every construction,
including the one `Serialize`'s LOAD performs, and is not part of any
`Serialize` body in the class family. A `PointEffect` therefore always has a
null caster immediately after LOAD, independent of whether its own target
lookup hits or misses. — SAV-1011

In an EN run two AreaEffects reloaded while running read a null caster `+0x3c` on every tick after LOAD and kept damaging their target (Medium: one run). — MAGIC-730, SAV-1011. The spell pays nothing after LOAD; the kill award follows the credit saved in the victim (MAGIC-1099).

The archive's own create/factory dispatch for that LOAD-path construction is
now traced rather than assumed: `CArchive::ReadObject` resolves the class
descriptor and calls through its own+0xC field, which, for all four lineage
classes, reaches the identical base constructor that zero-writes+0x3c — this
confirms, from the dispatch itself, that LOAD-path construction is one of the
two constructors already read zero-writing the field, for every class in the
lineage, not only the one candidate structurally guessed at before. The base
`Serialize` every concrete body in the family calls first also touches no
+0x3c at any offset in either its STORE or LOAD arm, closing the one level of
the inheritance chain the per-class `Serialize` reading above did not itself
check. — SAV-1054, SAV-1055

`PointEffect`'s and `AreaEffect`'s own per-tick attribution tails each
dereference the recorded caster's own pointee up to three times; the first,
feeding a "definition" test on the caster's own+0x3c (a different field on
the caster's own class, not this one), runs with no liveness check on the
caster performed first, while every later use of the caster in either tail is
preceded by an explicit caster+0x14 liveness check. The shared Tick driver
below already runs the identical check on this same field before either tail
is dispatched at all, so the unguarded read is reached with a stale caster
only inside the window between the driver's own check for a member and
that member's own Tick call completing; whether a caster can become invalid
inside it is Unknown. Neither tail writes+0x3c anywhere in its own body, and a direct-call
census of the two base constructors that zero-write it finds that every
direct caller is a construction path. No writer beyond the four already
known (the two base constructors, `Spell::Apply`, and the Tick driver's own
conditional clear above) was found in the functions read; no image-wide
write-site census of the field was run. — MAGIC-217, SAV-1056

The caster this "liveness" check reads is, per its own established naming, a
`Unit`/`Human` object in the general case, and its own `+0x14` is the same
field `Token`'s wire format carries on every class in this family — but at
least one cast path (the building-associated type9 arm) constructs a distinct
`VirtualCaster` object instead and copies its own `+0x14` from the source
Building's own `+0x14` at construction, so the caster's own concrete class is
Unknown in general, not established as `Unit`/`Human` by any cited row. A
runtime writer does zero an already-constructed object's own `+0x14`, inside
a removal/detach routine distinct from every construction path and from every
function the combat-death teardown traces; `+0x14` is therefore not
exclusively a construction-time default, and whether that runtime zero is the
same owning-Player field cleared on removal or a liveness-adjacent meaning is
Unknown — this does not discriminate between the two, and is graded Unknown,
not Medium. Across 70 admitted saves, every saved `Human`/`Unit` owner
reference is resolved, none zero; this is compatible with either meaning of
the constructed/removed zero, not itself discriminating. — MAGIC-219,
SAV-1058 (partially retracted only for the SpellEffect-to-Token constructor
identity; the `+14` stores cited here remain valid)

`PointEffect::Tick`'s attribution tail dereferences+44 at two unconditional
sites, with no null guard before either one: the entry dereference, and a
second one reached when the entry dereference's own virtual call returns
zero. A third read of+44, further into the same tail, is guarded by a null
check on a cached copy; that guard covers only that one downstream use, not
the two unconditional sites. The shared list registrar that both cast-time
`Spell::Apply` and delivery-time `SpellTransport::Tick` use to admit a
`PointEffect` to the ticking population performs no field access of its own.
Both of `SpellTransport::Tick`'s own two calls to that registrar compute the
identical container operand, instruction-for-instruction, that both of
`Spell::Apply`'s own calls compute — read directly, not assumed from the
shared function name. — MAGIC-197
Cast-time attachment is the only place a *null target* is excluded, dropping
construction outright when the spell has no target unit; a separate,
target-blind exclusion also exists at delivery-system dispatch, but it does
not inspect+44. Nothing downstream repeats the target-specific check.
Whether a load-time identity repair miss (leaving+44 null on an already-live
PointEffect) is reachable by any admitted native save/load population, and so
whether either unconditional site can actually fault, is Unknown. —
MAGIC-TARGETID-182, MAGIC-TICKGATE-183 (partially retracted for the Position
registration gloss and delivery-admission wording; the target gate remains valid)

The writer takes the target key without checking membership. Retirement adds the actor to the dead list and leaving the map alone does not remove group membership. Neither establishes an orphan key (MAGIC-TARGETID-182).

In one EN run 61 Lightning casts gave 61 `R1046` hits and 61 ticks whose `+0x44` named the target; a tick 18 sub-ticks after the target's death still named it; body removal was not reached (`MAGIC-728`, High / Medium, extending `MAGIC-TARGETID-182`).

### Direct cast-admission field sources

The selected PointEffect caller writes its own `+0c` from Spell `+08`,
`+0e=2*(Spell+08)+9`, and `+41=1` exactly when cached Spell `+0a` is zero.
Delivery 1 appends this object. Delivery 2 constructs a SpellTransport whose
Position source is caster Position and whose `+44` holds the child; it
appends the transport. The selected transport constructor keeps `+48=0`.
No direct transport caller store copies the child's `+0c/+0e/+40/+41` into
the transport. Its inherited `+0e/+40/+41` stores are `0/0/1`; its own
`+0c` and both objects' `+08` remain without direct assignment in this graph.
— MAGIC-225, SAV-1068, SAV-1069, MAGIC-ATTRGATE-118, MAGIC-215

Other delivery values skip wrapping and registration after child construction
has already happened. MAGIC-TICKGATE-183's former no-construction wording is
retracted for that suffix. The direct registrar links a payload pointer
without dereferencing it. These results cover the two selected cast
constructors and their direct admission windows; allocator behavior, arbitrary
aliases, unexpanded helper callbacks and later writes before first SAVE
remain Unknown. — MAGIC-225, MAGIC-TICKGATE-183

`PointEffect`'s own tail reads `+0x14` five times, not three, and
`AreaEffect`'s own tail three: an early, unrelated read on the object the
attached `Effect` payload's own `+0x44` points at (`PointEffect` only,
clearing that reference when zero); the guarded read proper, on the cached
target copy, at the site the null check on that copy immediately precedes;
the caster's own `+0x14`, twice, gating the credit write and the final notify
call; and, in `PointEffect`'s own tail only, one further, independent read of
the target's own `+0x14` immediately before the final notify call. The
guarded read and this further target read are both the target `Unit`'s own
owning-Player field — the same field and meaning already established for the
actor path generally, not a field on `PointEffect` or on the caster.
`Token`'s own copy constructor is also a located reader of the six classes'
own `+0x14`, copying a source object's own field into the object under
construction. `UNIT-OWNER-009` is partially retracted for treating its value
space as a universal authorship bound; the identification this cites
(`actor+0x14` names the owning `Player`) is the retained
local-ownership-chain reading, not the retracted universal claim. — SAV-1060,
UNIT-OWNER-009

`AreaEffect`'s own+44 (a typed inner Effect reference) and `SpellTransport`'s
own+44/+48 (`SAV-CASTCONT-1006`) are consumed through the standard typed
archive-reference mechanism, not `PointEffect`'s raw identity dword needing
`R1108`'s explicit map lookup. That contrast is about the persistence
mechanism, not about guard strength: AreaEffect's own consumer dereference is
itself unconditional in its ordinary branch, and at least one further
AreaEffect vtable method dereferences+44 with no null check and no caller
census run against it. Both siblings also have post-load hooks distinct from
their own Tick that touch the same fields; no image-wide reader census was
run for either. — MAGIC-SIBLINGREF-184

## Ticking population, filter and removal

The shared-list driver is `R0641`. Its container holds head/tail node
pointers at its own+0x4/+0x8; each node holds next/payload at+0x0/+0x8. The
walk uses the standard GetHeadPosition/GetNext idiom, and that idiom advances
its own position past a node before the node's own loop-body processing runs,
so the driver's own same-pass removal — always of the member it is currently
processing — cannot corrupt the walk: the removal call chain is never handed
the walk's own iterator, only the container and the member pointer, and the
container it receives is the identical pointer the walk itself uses. Removal
of some other member during the same pass, for instance by a Tick callee, is
not covered by that negative: the live position is the next node, and nothing
read excludes that node being the one removed. — MAGIC-187

Before dispatching Tick, the driver reads exactly two fields on a member —
its own+0x3c, and its own vtable pointer at+0x00, which the dispatch itself
loads — plus, conditionally, the+0x14 field of whatever object+0x3c points
at, which is not a field on the member. Neither branch the+0x3c-derived
reads control skips the Tick call; every member the walk reaches is
Tick-dispatched unconditionally. This confirms cast-time attachment remains
the only target-specific gate: the driver adds no further filter of its own.
— MAGIC-188

The driver's own body writes exactly one field on a member,+0x3c, cleared to
null under the same two-read condition; no other instruction in its body
touches member memory as a write. It never reads or writes a member's+0x44
at all, so a member whose+0x44 is null — including one left null by a
load-time identity-map miss — is not filtered, skipped, or specially routed
by this function; such a member reaches Tick exactly like any other. Whether
Tick's own callee ever receives such a member is the separate reachability
question the identity-repair section above leaves Unknown. — MAGIC-189,
MAGIC-190

Removal, when triggered by a nonzero+0x40 after Tick returns, happens inside
the driver's own body, not deferred to a later pass: the driver calls a
wrapper on the container, which calls a lookup primitive and, when that
returns non-null, an erase primitive on the same container, and the wrapper
then dispatches the member's own vtable+0x04 slot with an argument requesting
destruction and release. The lookup primitive locates the node holding a
given payload without touching the payload; the erase primitive unlinks that
node from the doubly-linked list, symmetric for both the head/tail and the
interior case, then hands the node — not the payload — to a container
method that frees it by position, unread past that confirmation. Removal
is: locate the node holding that payload; unlink and free that node only
if one is found; then, independently, delete the payload whenever the
payload pointer is non-null. The two steps carry different guards, and a
payload that is not in the container is deleted without being unlinked. A
bulk remove-all routine is a second caller of the removal wrapper,
clearing the whole container one member at a time through the identical
wrapper rather than a separate bulk free path. The+0x04 slot was read for `PointEffect`, `AreaEffect` and
`SpellTransport`: each is the scalar-deleting-destructor shape — real
destructor, argument bit-0 test, conditional operator delete — at three
distinct thunk addresses, closing the earlier gap left assumed for
`AreaEffect`. — MAGIC-187, MAGIC-197, MAGIC-216

Each class's own real destructor deletes exactly the fields it owns, never a
sibling class's own offset, read as complete instruction sequences rather
than assumed from the shared thunk shape above. `PointEffect`'s own real
destructor conditionally deletes and clears only+0x48, its own inner Effect
payload; `AreaEffect`'s own conditionally deletes and clears only+0x44, its
own inner Effect payload; neither ever reads the other offset. All three
sibling real destructors call one shared base destructor, which installs no
vtable of its own and does nothing but forward one level further, to a base
that touches only two unrelated offsets — neither+0x44 nor+0x48 anywhere in
that further base's own body — though that base's own last call, an unread
further base destructor on the same object, remains uncensused as a
possible second deleter. `SpellTransport`'s own real destructor is
structurally different: it treats+0x44 and+0x48 as two
independent owning pointers, each put through the identical
dispatch-then-clear block the single-field classes above use, once per
field, in the one body. On the one delivery path traced, Tick's own hand-off
of exactly one field to the shared registrar is immediately followed, still
inside Tick's own body, by an unconditional clear of both fields, so this
destructor's own dispatch never runs against a field the container has
already been given; a `SpellTransport` destroyed before its own delivery
countdown completes still holds a live, unregistered child and this
destructor deletes it correctly. Whether a producer this experiment did not
trace can ever leave both fields simultaneously non-null at the moment the
countdown completes — which would leave the non-primary field cleared by
Tick without being deleted or registered — is Unknown; the only writers of
either field this experiment located are the constructor (unconditional for
+0x44, always zero for+0x48) and the archive's own LOAD arm. —
MAGIC-213, MAGIC-214, MAGIC-215

Neither `PointEffect`'s own post-load hook nor `AreaEffect`'s own contains
any call to the shared registrar or the append primitive, extending the
identical, already-published absence for `SpellTransport`'s own post-load
hook to the other two classes in this family: no post-load hook in this
family re-registers a doubly-referenced child into the shared container:
each hook only null-guards its own field and forwards a repair call to
whatever it already holds. — MAGIC-213, SAV-1050

A save LOAD puts a rebuilt `SpellEffect`-lineage member into a container reached by the identical displacement formula as this list
during the archive's own load arm, not in a later pass and not on the first
Tick. The container-level `Serialize` clears the list, reads a count, then
resolves each element through the typed archive-reference mechanism and
appends it with the identical primitive the Tick/Apply-time registrar above
uses. A separate pass walks the same list again after the whole document
loads and dispatches each present member's own post-load hook, but that pass
inserts nothing; whatever it walks was already there. Whether the container
this load arm reaches and the container the Tick-time registrar reaches are
the same runtime object, not merely the same displacement formula applied to
different base pointers, is not established. — MAGIC-202

The STORE arm of that same container-level `Serialize` writes a count and
then one generic write call per element, carrying only the element pointer;
no instruction in the loop pushes a class descriptor, unlike the LOAD arm's
own per-element resolution. Class identification on a STORE is deferred
entirely to the generic write call itself, which looks up the element's own
runtime class through its vtable rather than being told in advance which
class to expect. — MAGIC-209

## Application

```
Spell::Apply(caster, target, x, y)                                  R0003
  power, then R0625 reloads and raises spell+0x09 and fills
  spell+0x0e / +0x0f / +0x10 (the spell-power fields); an item cast mutates its weapon-owned Spell too

  if (base + spread) != 0 and the spell is neither 6 (Heal) nor 11 (Drain Life):
        an Effect_DirectDamage (0x60 B) is built; its combat block at +0x48 gets
            block+0x13 = base, block+0x14 = spread, block+0x15 = the Sphere
        so SCHOOL i IS DAMAGE KIND i, and the block carries no physical damage

  ...and then RETURNS TO THE ATTACHMENT TAIL. The per-spell arm below is reached ONLY when the
  scratch pair is 0, or the spell is 6 (Heal) or 11 (Drain Life) -- so the seven spells with
  damage columns never execute an arm at all, and the arm they share (L03046) is dead code.

  the per-spell arm, dispatched through the 29-dword table at L03242 (L03243), which
  collapses the 28 shipped ids onto 17 addresses:

        L03046  fire_arrow fire_ball wall_of_fire acid_stream lightning
                    prismatic_spray meteor_storm            (never entered -- see above)
        L05183  the four Protection spells              L13011  fire_sacrifice
        L05185  haste, slow                             L03244  heal
        L05184  bless, curse                            L03256  drain_life
        L13012  freezing_cloud                          L13013  poison_cloud
        L05462  light                                   L05463  darkness
        L13014  shield                                  L05129  wall_of_earth
        L05759  stone_curse                             L13015  invisibility
        L05128  control_spirit                          L05853  teleport

  Eleven arms build their Effect from the row's own `Effects` column (R1047 ->
  R1000), which supplies the KIND and, where the arm writes no +0x40, the magnitude;
  the parser reads ONE record, so stone_curse's second (`defence=-20`) is never built. Five
  use the plain ctor R1049 instead -- bless, curse, invisibility, wall_of_earth and
  the dead default -- so those spells' `Effects` columns are never parsed at all.

  Selected shapes:
        the four Protection spells share one arm: magnitude = power/2, duration as above
        Bless / Curse                            magnitude = (power*4)/5 + 20, negated for Curse
        Haste / Slow                             magnitude = power/15 + 1,     negated for Slow
        Heal                                     refused across the diplomacy table
        Fire Sacrifice     base = min(health + mana, 255), spread = min(min(health + mana +
                                                 power, 512) - base, 255); leaves 1 health and
                                                 0 mana; stamped FIRE by a hard-coded setter
                                                 rather than by the Sphere table. It also
                                                 builds a protectionFire-100 / 32-tick effect
                                                 and NEVER ATTACHES IT -- no AddEffect, no
                                                 list insert, and the pointer is not read again
        Stone Curse        duration = T(10), then x (100 - target.protectionEarth)/100 with a
                                                 floor of 1 tick -- the only place in the image
                                                 where a resistance shortens an effect
        Bless / Curse      the magnitude is a PROBABILITY: R0265 takes the maximum (23)
                                                 or the minimum (27) of the damage roll when
                                                 magnitude > U[0,100], i.e. 20/101 at power 0
                                                 and 100/101 at power 100
        Prismatic Spray    the cast's id==14 arm calls R0269; its ordered selected-victim
                                                 list receives one complete apply per entry.
                                                 The common item wrapper refuses id 14 after a
                                                 caster-item route has already run this selector
        Drain Life                               moves health from the target to the caster
        Control Spirit                           consumes a nearby stage-2 actor on the dead list
                                                 (health := -10001, stage := 5) and raises a
                                                 "Ghost" built by name from the Data.bin Units
                                                 row of that name, placed at the corpse's cell
                                                 and owned by the CASTER's Player. Of the
                                                 corpse only reaction (halved + 1), Mind,
                                                 Spirit, healthMax (halved), health and the
                                                 first 16-bit word of the +0xa6 and +0xbe
                                                 blocks are copied. The power enters no
                                                 expression in this arm
        Teleport                                 attempts relocation; destination may veto it

  every lasting effect gets +0x3c = the kind, +0x3d |= 1 (duration), +0x40 = the magnitude,
  +0x42 = the ticks, +0x0c = the spell id, +0x0e = spellId*2 + 8 (an art index)

  attachment:  DistributionSystem == 1 -> a PointEffect, which REQUIRES a target unit; with
                                          none it prints "Spell, oops - can't cast point
                                          effect of x,y" and the effect is DROPPED.
                                          PointEffect+0x41 = (Defensive != 1), the inverse of
                                          cached Spell+0x0a = (Defensive == 1).
               otherwise               -> an AreaEffect sized by the Radius column (unscaled),
                                          with effect+0x4c = (AreaEffectDuaration << 4), and
                                          += (power << 4)/10 and +0x08 = 1 when that is
                                          nonzero; DistributionSystem 5 instead sets +0x08 = 2
                                          and +0x4c = 0
               DeliverySystem == 2     -> the whole thing is wrapped in a SpellTransport that
                                          flies at SpellEffectSpeed and delivers on arrival;
                                          Lightning and Prismatic Spray overwrite its counter
                                          with the literal 10
               anything else           -> nothing is attached at all
```

**Control Spirit.** The by-name constructor takes the first Units row whose name equals `Ghost` exactly (byte by byte: case, underscore and blank count; ordinals from `0x1a`, skipping `0x1c`..`0x3e`; one row has that name); the Humans table is not consulted, and the row is identical on EN and RU (`MAGIC-249`). The corpse is found by cell equality against the target cell, not by the target pointer, and is consumed before the new actor is placed at radius 0; a placement failure deletes the new actor and leaves the corpse consumed (`MAGIC-251`). The mission difficulty is not applied in the arm or in the constructor chain (`MAGIC-250`, Medium). The item entry refuses only spell id 14, so an item or scroll cast of id 25 reaches this arm (`MAGIC-251`); no authored weapon or item carries id 25, and a shop Scroll or Book can (`MAGIC-252`, Medium). `MAGIC-SING-019` (c) is narrowed by these claims. The search walks the list at `[[L00285]+0x14]+0xc` + 4 from the node at `+4` (the head word, Medium) along the next links and stops at the first actor with stage `+0x13c` = 2 whose Position word `+2` equals the target cell's (`sete`, exact); with no match the cast function returns through its common exit, with no store and no refund. At radius 0 the placement fails when the corpse's own cell is blocked for the new actor's mask or occupied, for example by a living actor standing there (Medium; `MAGIC-539`'s Medium clause). The Ghost row's cells for slots 0..37 are streamed into the new actor, a `-1` cell skipping its store, and the arm then replaces seven of them from the corpse (`UNIT-191`); the corpse's health maximum is halved toward zero with no test in the instructions read up to the jump to `L05879` (the arm's tail is unread, Medium; `MAGIC-570`), so a maximum of 0 or 1 leaves the Ghost at health 0 in those instructions (Medium for the later life at health 0).

In `R0037`, health 0 takes the wind-down arm: action and state 0; with `+0x13c` = 0 it sets stage 1 and a count, and at the count's end a movement byte above 1 sets health -1000 and, at -10 or below, action 0x10; no executor call lies on that path. Whether a raised Ghost starts with `+0x13c` = 0 and on which tick the routine first runs are unread (`UNIT-224`, Medium). The attack and cast paths keep their victim as an object pointer, not an id; no read body re-resolves or clears it, and the id-release routine is unread; whether the corpse list's container word can be 0 during a cast is Unknown (`MAGIC-657`). For a Ghost born at health 0 the arm lasts 13 ticks and ends at stage 5.

**Which spell is aimed at what.** `Spell Target` (title 5, `getParam(row, 4)` at `R0621`)
routes the *cast*: 1 carries the target unit, anything else carries the point. `Distribution
system` (title 9) shapes the *apply*. They agree on 27 of 28 rows — `Shield` ships `Spell Target 2`
with `Distribution 1`. Nothing in the area collector `R0109` consults the diplomacy table:
**`Heal` is the only arm in the whole apply that does**, and an area spell burns its own party.

**Attachment to an actor** (`R0612`) uses Effect Token+0x0c as identity, including
non-spell Potion id 0, and sets `actor+0x144 |= 1 << id` — the bitmask the
damage resolver reads for Bless and Curse and the cast reads for Invisibility. **Ordinary timed
attachments share one record per id**: an effect of the same id already present is un-applied,
given the new magnitude and duration, and re-applied (an incoming `continuous` one has only its
counter refreshed; `MAGIC-ATTACH-016` (amended, partially retracted and superseded in part in the ledger), `MAGIC-POISONREFRESH-158`). **Bless and Curse
annihilate**: casting either on an actor carrying the other removes that one and applies nothing.
`R0673` ticks `+0x42` down, clears the id bit on expiry and ORs in a fifth `+0x3d` bit
(`[L05210] = 128`) that is not one of the five duration words; a `+0x42` above 9600 never counts
down at all, which no shipped spell can reach. One arm (`L05759..L05760`, the spell 20 effect of MAGIC-ACTKEY-080) stores `+0x3d`, then `+0x42`
four times (the formula steps of MAGIC-303), then `+0xc` and `+0xe`; the operands are inherited from
MAGIC-303 and the tick, entry `+0x38` of the Effect tables, from MAGIC-304 and MAGIC-308. — MAGIC-323

See [overlap rules](overlap.md) for Fire Wall/Poison Cloud and
[training and weapon casting](training.md) for award producers.

### Non-spell Potion lifetime

`MAGIC-CONSUME-142`, `MAGIC-CONSUME-143` and `MAGIC-CONSUME-144` qualify this attachment mechanism. Only mode bits 1
and 2 are timed; charges bit 4 alone is not. Item use turns mode 0 into singleuse 8.
Current-health/mana potions add 30 or 100, capped at maxima; a well's potion is applied and
destroyed even when the cap leaves no gain (`ITEM-257`). A charges-only effect is applied
once and stored nowhere, so each repeated cast of a charges-only stat spell adds its modifier to the
modifier byte again and the recompute bounds the live stat (`MAGIC-502`, `ITEM-260`; Medium for the
cast route to the attachment and for the live result). The four +1 attribute
potions change the live attribute without changing its modifier byte and leave no
timer. The common effect-dispatch tail immediately invokes Human derive, which caps it at 50 plus signed modifier.

The five timed rows are absorption+50 for 480 ticks, health/mana regeneration+100
for 960, and the two regeneration bonuses+250 for 1920. All retain Token id 0.
On repeat, attachment finds the old id 0 even if the new characteristic differs.
Non-continuous replacement un-applies the old effect, overwrites only magnitude
and duration, then re-applies the old characteristic. It neither appends an
independent timer nor changes old kind/mode. Incoming continuous refreshes duration
only. A class-inapplicable mana effect can still consume its Potion.

The actor ticks attachments before the health branch, except terminal act `0x10`.
Expiry un-applies non-continuous effects, clears the id bit and marks removal;
continuous expiry does not unapply. Saves carry the attachment's remaining
counter, kind/mode/id, live attributes and the already-applied modifier block.
These readers do not replay a fresh Potion or reset its timer. Native drink-save-load behavior and town-to-mission preservation remain Unknown.

### Prismatic Spray's selected victims (`MAGIC-SPRAY-134`…`MAGIC-SPRAY-137`)

`R0269` constructs a local output list and calls
`R0109(session,caster,primary,out,cap)`. The cap is
`(u8)min(power/20+2,7)`: book power comes from Sphere 2, while an item/staff uses the signed
kind-`0x29` effect's `+0x42`. It strikes at most that many units, not a distance: 2 at book power 0..19,
one more per 20, 7 from power 100 (the clamped forms stop at 100; the helper `R0253` is unclamped, up to 170);
item power from −20 to −39 gives 1, from −40 to −59 gives 0, and below −59 the byte
wraps to 255 and below (`MAGIC-486`). This call is the
selector's one rel32 caller (census of rel32 transfers in `.text` and aligned dwords; immediates and computed calls not searched;
`MAGIC-474`). Its edge gap measures each candidate from the candidate's nearest footprint cell (`AI-813` has the per-axis arithmetic; `MAGIC-736` adds the nearest-cell form). Entry 101 replaces the return address and no ray is applied (AI-871).

The selector first alarms the primary and applies the directional hostility flip. It asks
`R0110` for the caster group's shared candidate lists: sight is cleared once and stamped by
every member; the global actor list is walked head to tail; the first member supplies diplomacy and
the See-invisible exception; health-below-one candidates move from A to B. It then copies A followed
by B into a 100-entry pointer region at stack offset +0x60, with no bound check. Parallel scores are written
to `[session+0xd74+4*i]`; this scratch region's capacity is Unknown. A score is
`((edgeDistance<<8)+turnCost)&0xffff`; B score is
`((((edgeDistance<<8)+turnCost)&0xffff)<<8)`. If A was empty, the builder has already moved all of B
into A, so an only-corpse population uses the A formula. With living A, B remains in its own list;
the bytes do not prove that its transformed score can never pass the selector thresholds because
the reachable edge-distance domain was not established.

On the nonempty-A path, up to `cap` winners are selected by repeated strict-minimum scans. Equal
scores preserve source-list order. Ten winner indices and ten score thresholds begin at 65530. A
winner index below 60000 gates only stamping its score scratch to 65500; append separately requires
both the winner index and saved threshold below 65000. The primary is appended first, selected
secondaries follow in rank order, a secondary equal to the primary is skipped, and the tail is
removed until `count <= cap`. Thus the primary bypasses secondary visibility, diplomacy and corpse admission but
still consumes one place. With nonempty A, cap zero removes it. With empty A, however, an earlier
arm appends the primary and returns before reading the cap. Ordinary book/item power produces 2..7,
so this exception does not exceed the authored cap. Neither pointer-copy loop nor a custom cap above
ten is checked. More than 100 candidates leaves the pointer stack region; a cap above ten leaves the
winner/threshold regions. Whether a candidate score leaves its session-owned scratch region is
Unknown.

The same ordered list is applied, then sent. Opcode `0x8a` carries an ordinary caster; `0x8c`
carries a packed cell for a temporary caster. Both client arms refill source `+0xac/+0xb0` with the
victim ids in order, and picture 36 draws one link for each id. The list is therefore both the
simulation apply order and the visible branch order.

`Spell+0x09` is separate. Max Range plus the power bonus is copied to order `+0x14` and controls
cast approach/admission. It neither limits group sight nor enters `R0109`. Script instant 24
structurally creates the unit-targeted state that can converge here, but neither preserved campaign
root authors spell 14 in instant 24. Instant 21 makes the point-targeted state with a null target;
a custom spell-14 record is predicted to fault at the selector's immediate primary dereference.
That prediction was not run. A temporary caster built for states `0x0d` and `0x0e` has owner `+0x14` and group
`+0x70` zero from its constructors, and no call site of its builder assigns either (`MAGIC-235`); the selector
reads the caster's owner byte and its group list with no null test, so the same prediction covers a spell-14
cast by that caster. The first unguarded read is the owner read inside the helper called at selector entry,
before the group read and the empty-list test; no try block is in the frames read (`MAGIC-241`). One launch with the spell of a
casting structure written in memory to 14 ended with that fault at the first cast after the write (`MAGIC-241`). Whether a later tick
assigns an owner is Unknown.

The loop of `R0269` applies each list entry, primary first, through the same application entry as every
other cast, so each entry's Position receives the size adjustment of `MAGIC-449`. Prismatic Spray's
Distribution column is 1, so the application binds the entry's pointer and does not read the adjusted point
(`MAGIC-450`; static reading of the listings, Medium: `R0619`'s callees are unread and `MAGIC-241` grades the
admission path Medium). High for the instructions and table rows; Medium for completeness: three instruments agree
and a call through a computed address is not covered, 62 Units rows carry no value and are read as size 1, and the
receivers of `vt+0x1c` are the 20 vtables of `AI-557` only. For a creature of side 2 at rest the record is its anchor cell with fine 255 on both axes, and a SAVE in the flight holds it. The structure casters of the EN Horror.alm take this path when a hostile unit enters their range.

A weapon-borne release (`R0002`) passes the victim as target and 0, 0 as the point bytes; the bytes build the point only for a null victim (cell 0, 0, fine 0x80). For a non-null victim and a Distribution other than 1 the area effect is centred on the copy of the victim's Position record, and its direction byte `+0x4a` is the eight-way direction from the caster's cell to that point, with the caster's own cell giving 7. The caster's cell is not a landing operand (`MAGIC-571`, High; Medium for the victim's size adjustment and for the victim being non-null).

## Effect duration

`effect+0x3d` carries the game's own five words, parsed by `R0857`:

```
permanent   0     no counter
duration    1     +0x42 counts remaining ticks
continuous  2     +0x42 counts, and the effect re-applies
charges     4     +0x42 counts uses
singleuse   8     applied once; does NOT raise a stat's cap byte (HERO derived-stat step 0)
```

Any of `1 / 2 / 4` also makes the effect dispatch read the magnitude as a **signed 16-bit** value at
`+0x40`; without them it is a signed 32-bit value.

## Teleport destination refusal

An ordinary mage book cast spends its cost before the later teleport
application. Relocation tests every footprint cell against mover+5 in the
map's plane at+20000, then calls a separate placement predicate. Either early
veto leaves Position unchanged. The teleport arm ignores that return and sends
its0x20 update anyway; these paths contain no mana refund. Cast presentation
was already produced, and the client picture60 route owns the two sprites.
An insufficient-mana cast exits before those later paths. — MAGIC-TELEPORT-174

The conditional proof executes separated original fragments with explicit
predicate, occupancy, visibility and message-service stubs. It does not certify
native reachability of every synthetic actor state, footprint-edge behavior or
exact rendered frames. — MAGIC-TELEPORT-174

## Landed damage arithmetic

For row-driven harmful book ids 1,2,3,9,13,14,21, Apply fills a DirectDamage
combat block before delivery. Let T be signed64 truncation toward zero.
The encoded preparation is binary64 f=power/30+1, B=low 8(T(p16*f))
for positive p16, then S=low 8(T(p17*f-B)) for positive p17; otherwise
the respective byte is zero. B is narrowed before the subtraction.
The x87 entry precision and rounding state remain Unknown.
— MAGIC-300, MAGIC-301

The products are rounded to the x87 precision before T. Over the 909 book cells of the nine shipped
damage pairs (power 0..100), 95 cells differ among PC24, PC53 and PC64. The x87 precision at the fill
is not established; if it is PC53, 10 of the 909 book cells differ from exact arithmetic (Medium for
the precision). Poison's word is T(signed template health × f) with f recomputed from the signed
power; with the template word −2 (parsed from the Effects text, Medium: `MAGIC-POISONINPUT-157`) the
magnitude is 2 + floor(power/15). — MAGIC-481

The landed damage stores its caster at victim `+0x40` and, for a mage caster, the damage kind
at `+0x48`; the kill award reads that kind as a Spells id, so a mage's spell kill pays the Fire
slot for kinds 1..5 (High as code; Medium for the school paid in play). — MAGIC-473

A Human's protection reaches this expression clamped to 0..100 by its derive; protection effects
floor their modifier word at 0; no arm caps it. — MAGIC-476

On a non-humanoid the protection spells change only the modifier words `+0x102..+0x10c`. The one
fold of the modifier block into the live block runs at creation and in the Human derive. The census
finds the six modifier words `+0x102..+0x10c` touched in `.text` `L13163..L15278` only by
`R0843` and `R1562`; 86 owners outside that range (other object families by address) are not
classified, so a monster's live resistance is unchanged (Medium). — MAGIC-484

The outside population of `+0x102..+0x10e` holds 18 word operands after dropping dword, byte and
qword operands, `lea`, `esp`/`ebp`-based operands and odd displacements; each sits in a
routine whose nearest rel32 target at or below is a client routine (the message dispatcher of
`SAV-1323`, six routines of `L17152..L22033`, `R0284` and `R0808`), Medium: the bases
are not traced. The fold `R0840` has two direct call sites and `L17042` none, and neither
occurs as an image dword, so no routine found refolds a Unit's modifier protections after
creation (Medium). — MAGIC-712

Fire Ball 2 area application first divides a copied B/S by the product
of two target virtual+1c byte results, then applies that copy. The
meaning and nonzero reach of that divisor remain bounded to the receiver
contract. Unit resolution draws B+R(S) after any Bless/Curse draws and the accuracy
draw. Pure elemental payloads are not vetoed by accuracy. Kind 1..5 reads
signed16 resistance at+c4,+c6,+c8,+ca,+cc. Nonzero resistance computes
T(v*(100-r)/100+0.75), then signed max 0. Zero resistance keeps v.
The caller subtracts low 16 from HP+94 without a local HP floor.
Building resolution instead requires positive spread, subtracts five
from B+R(S), clamps damage at zero, then word-subtracts HP+42 and clamps
its signed stored result at zero. These are local receiver contracts;
the full dynamic receiver join is Medium. — MAGIC-301

The unit resolver enters the elemental component only when toHit plus the 200-wide draw minus 100
exceeds the target's defence word, or when the physical pair is zero; the auto-hit bit and a draw
of 90 or more admit the physical component only. The jump table `L04134` leads kind 1..5 through
the arms `L17776`, `L17777`, `L17778`, `L17779`, `L17780` to the words +c4, +c6, +c8,
+ca, +cc (Fire, Water, Air, Earth, Astral; names Medium, MAGIC-453). — MAGIC-453, MAGIC-455

Fire Sacrifice 4 derives its pair from current signed caster HP and mana,
resets those fields to 1 and 0, then uses fire DirectDamage. Poison 8 scales
its signed template health magnitude and applies water resistance with
a0.5 bias on periodic HP subtraction; its decoded branch has no random
draw. Heal 6 requests B+1..B+S for positive S, then caps against missing
HP. None of these is the generic harmful row-pair path. Fire Sacrifice hits two rings of 8 and 12 squares round the caster, not his own square. — MAGIC-302

Heal applies only to a target with signed health above −10 and a nonzero health regeneration period
`+0x98`; of the installed units only Catapult and Ballista hold 0, and the gate skips them. No store by a
fixed offset in `L17286`..`L27909` changes the word after the constructor, the Units row and LOAD.
A full-health target gets 0, and a body at −9..0 is healed and revived by the health helper. — MAGIC-485

In one EN run four Heal casts whose target read 380 at the apply (one cast after a poke to 380 in a hold; in another a poke to 360 did not hold and the apply hold read 380) all ran the apply and the experience call with spell id 6; the mana charge per cast was not bounded by the reads (`MAGIC-727`, High / Medium; with `MAGIC-722` and `MAGIC-485`).

A timed Effect keeps its owner as a raw pointer at `+0x44`, found by no id and no registry in the bodies read (other readers and writers of `+0x44` are Medium / Unknown, `MAGIC-454`). Poison 8
tests it with the owner's signed health word: below zero it clears the pointer, makes no credit call and
still subtracts the damage. A direct-damage Effect passes the pointer as the attacker of the target's
resolver, and a null pointer takes the null-attacker route; what happens when the owner's memory is
freed while the Effect lives is Unknown. — MAGIC-454, HERO-205

A direct-damage Effect that lands on a torn-down body of a computer's unit still subtracts and still pays a Human caster the experience of the blow: the damage step reads no
health. The kill is not paid again. It occurs in play. If a damaging spell lands before the body leaves the live list, it also takes over the credit, and the kill is paid to its caster. — MAGIC-922, MAGIC-1139

## Applied lifetime operands

Ordinary protections 5/10/16/22, Shield 18, Bless 23 and Haste 24 recompute
Effect+42 as low 16(T(pow(1.025,signedPower)*p14*16)); Spell+10 is not
their lifetime operand. Invisibility 15 uses literal 48*pow(1.05,power),
capped at 65000 before truncation. Stone 20 additionally scales the word
by signed Earth resistance and replaces zero by one. Exact native pow
integer boundaries and entry x87 state: only power 1 depends on them, see below. — MAGIC-303 (amended)

The words at power 100 are 6312 (Invisibility), 5670 (protections), 2835 (Shield, Bless, Haste) and 1890 (Stone Curse at Earth resistance 0; a resistance below 0 lifts it), so with resistance not below 0 none
reaches the 9600 of the timer. The first powers above it are 109, 122, 150 and 166. For powers 2..100 the exact product is too far from a whole number for
rounding to matter; at power 1 the program's 53 bits give 491, 245 and 164. No Effect counter above 960 stands in 31 original saves (Medium for play). — MAGIC-923

Stone's scaling is D × (100 − Earth) / 100 by signed integer division, so resistance −100 doubles
the duration; the 16-bit words are the only ceiling (3780 at book power 100 and resistance −100; the
table covers resistance −100..100). In the Drain Life arm (`L03256..L16490`) and in the rest of
the apply body `R0003`, no resistance operand is read except Stone Curse's Earth read (census of
displacements `0xc0..0xcd`, base other than `esp` or `ebp`); the callees reached through `vt+0x64` and
`R0059` are not read (Medium). — MAGIC-482

Freezing 7, Poison 8 and Light 12 retain inner template counters 320,128,16.
Their ordinary areas use a separate+4c word:240+trunc(16*power/10) for
Freezing/Poison,320+trunc(16*power/10) for Light. Wall 3/19 also use the
240 formula. Distribution 5 clears+4c and selects staged mode 2, including
Meteor 21 despite its positive popup duration. The popup duration therefore has different consumers and can
describe a different word. — MAGIC-303 (amended), TEXT-117

The ordinary Effect timer pulses continuous mode before decrement and
skips decrement for counters>9600. Initial zero wraps to 65535. An active
ordinary area subtracts one before its modulo 16 pulse, including the pulse
at zero; expiry occurs on a later entry at zero. Refresh and late area
attachment can change remaining duration. Counter arithmetic does not
establish elapsed native seconds, other removal paths or SAVE/LOAD
persistence. — MAGIC-304 (amended)

These local code and Spells inputs match in the two installed EN/RU roots;
the whole Data.bin payloads do not. — MAGIC-305

## Effects-string counts and unit timers

A numerical mode skips its matched keyword and one following character,
without a delimiter test, then requests a signed-decimal prefix. A successful
integer N stores low16(16*N) in Effect+42. Initially empty input selects zero;
a nonempty failed conversion leaves an unwritten local. Plain %d uses the
decimal branch. Full CString/CRT locale and exceptional support remains
Medium. — MAGIC-306

The installed 14 count-bearing Spells rows supply15 elements. Freezing 7,
Poison 8 and Light 12/Darkness 17 retain conditional words320, 128, 16, 16.
Protections 5/10/16/22 replace them with the power-30 formula; Shield 18,
Haste 24 and Slow 28 use15. Bless 23/Curse 27 bypass the text and use15.
Stone 20 replaces its first counter with the power/resistance result and
does not construct its second defence element. Copy/refresh word stores
do not rescale. Exact pow boundaries and full delivery/callback joins
remain bounded. — MAGIC-307

A fresh admitted unrefreshed word W in 1..9600 reaches retirement on ordinary
timer call W. The retained words therefore predict320, 128, 16, 16 calls.
Initial zero wraps to 65535, and values above 9600 skip decrement; other removal
paths remain open. These are conditional counts of timer calls, not elapsed
seconds. Area refresh and continuous stat changes have separate lifecycles.
— MAGIC-308

Persistence remains Unknown. No save or runtime population was searched.
Unrun settling probe: in ROM1 mission 1, create a fresh Freezing Cloud or
Light attachment and prevent further area refresh. Record its effect ID,
target association, mode, initial counter word W0 and affected-unit state.
SAVE at a measured remaining word R in 1..9600 with R<W0. Cold LOAD in a
fresh original process. At the first restored state, before an admitted
timer call, compare attachment identity, mode, counter and affected-unit
state with the saved state. Count subsequent admitted timer calls through
retirement, without refresh, counter mutation or other removal. The same
attachment and unit state with counter R and retirement after R calls
identify preservation. A restored counter W0>R and retirement after W0
calls identify restart. No attachment in the first restored state identifies
attachment loss; record any lingering unit-state change separately. Other
counter or state combinations leave persistence Unknown. This probe was
not run. — MAGIC-308

Item use calls the same unit attachment surface for a numerical mode;
equipment dispatches apply/remove directly. The two installed roots have
matching Spells/equipment strings and one executable image. No numerical
mode occurs in their 2386 equipment cells per locale; item inputs outside
that population remain open. — MAGIC-309

## Teleport relocation writes and admission boundary

After the two footprint mask guards, relocation writes cell x, packed cell,
fine x 0x80, fine y 0x80 and cell y. A release or entry failure does not
restore Position. Successful release caches the old position in Mover
+0x86..+0x89; occupy fills +0x72 and +0x82..+0x85. The following stand helper
sets command state 12, pending kind 0 and a post from current Position,
and reconciles wanted facing with current facing. Complete transit, route
and target effects through unread callees remain Medium.
— MAGIC-TELEPORT-356, MAGIC-TELEPORT-357

The arrival arm of Spell 0x1a calls the relocation directly. It asks the actor for its size and its pass mask, not for its movement kind.
— MAGIC-885

The arm first checks dynamic footprint bytes against mover +5, then static
footprint bytes against that mask. The point-order predicate separately tests
heading and maximum-axis cell distance against reach. The acquired client
cursor/click bodies narrow the admission Unknown, but arming, reception,
actual-map bounds and lower route/install/runtime effects remain open.
Mana and presentation precede the later arm on the established cast path;
the point gate and shared payment body do not establish global acceptance.
In play a Teleport clicked on an explored cell that no unit of the party sees is a walk to it (Medium: seen twice).
— MAGIC-TELEPORT-360, MAGIC-TELEPORT-174, MAGIC-TELEPORT-366

Relocation, the arm and the stand helper make no direct store into another actor. In
the measured EN relocations no pursuer's order record changed on the relocation
sub-tick. The callee statement is Medium, and a pursuer's Mover and the unread virtual
calls and leaves are Unknown. — MAGIC-417

## Teleport relocation tick

The actor tick runs the point cast in two steps. Its admitting tick calls the
admission, then loads countdown +0x6c from charge +0x134. Each later actor tick
decrements it; the tick that reaches 0 calls the application, whose Teleport arm
relocates the caster and sends a 0x20 update, then starts the recovery countdown.
Admission sends message 0x86 and stores the send sub-tick in actor +0x138.
— MAGIC-TELEPORT-370, MAGIC-TELEPORT-371

In one owner EN series, +0x138 holds 10656, the countdown 6 at 10658, and the
relocation is first stored at 10664 = 10656 + 8. One actor tick per sub-tick and
the per-id branch for Teleport are Medium. — SAV-1256

## Selected cloud attachment endpoints

The duration-mode helper returns integer N unchanged. The outer Effects parser
stores low16(16*N) into the counter. Signed decimal conversion and its complete
CString/CRT support retain separate confidence bounds. — MAGIC-397

Both installed ROM1 EN/RU roots carry duration 20 for Freezing Cloud 7 and
duration 1 for Light 12 and Darkness 17. Their selected builders retain counter
words 320/16/16 at every admitted power; fresh attachment copies that word
without rescaling. These conditional successful-parse/attachment values are
separate from area duration and popup scratch. — MAGIC-398

On the selected world driver, area phase precedes actor phase. An ordinary
living actor invokes each attachment timer once per simulation step. An
unrefreshed W in 1..9600 retires on call W, including its first call. Terminal
actor removal instead forces W to one before calling the timer. Dynamic
receiver/callback completion and other writers remain bounded. — MAGIC-399

Each admitted same-id duration landing resets the counter; an absent effect
is copied afresh. For one stationary single-cell target visited once per pulse,
one area and no other counter mutation/removal/suppression, Freezing refreshes
every 16 ticks. Light/Darkness expire before the next pulse and are copied
again. If the final zero-valued area pulse lands and teardown preserves that
attachment, the same tick consumes its first count: retirement follows area
teardown by 318 ticks for Freezing and 14 for Light/Darkness. These are Medium
conditional schedules. Actual teardown side effects remain Unknown because
complete cell-helper/notification effects were not read; a native last-pulse
through attachment-retirement trace would settle that boundary. — MAGIC-400

## Light and Darkness sight

A Light (12) or Darkness (17) cast builds one cloud AreaEffect of radius 4
whose counter starts at 320 + trunc(16p/10), and an inner Effect of the same
id with the word `+0x40` = p/30 + 1 for Light and -1 - p/30 for Darkness,
duration mode and counter `+0x42` = 16. The cloud keeps its caster in `+0x3c`
unless an unread caster test clears it. — MAGIC-441

Each cloud pulse lands the Effect on every actor in the ground occupant slot
`+4` of a covered cell. No side, owner or caster test comes first; air actors
and structures are not visited. The only unit test before the sight store is
the humanoid predicate `vt+0x30` in the apply. — MAGIC-442

A cell holds one ground actor, one flier, one structure and one sack; a cloud reaches only the ground actor, while the staged and blast area loops pass the ground actor, the flier and the structure of each covered cell (MAGIC-616).

The apply lowers sight in whole cells, on disjoint classes. Light writes only
an actor whose `vt+0x30` returns 0, the plain Unit: `actor+0xa4` falls by
(p/30 + 1) * 256. Darkness writes only an actor whose `vt+0x30` returns 1,
Humanoid or Human: `+0xe4` and `+0xa4` both fall by (1 + p/30) * 256. Both set
state bit `0x2000`, which carries `+0xa4` to the owner's client fog; the
remove adds the same amount back. Neither applies the `scanRange` kind its
Effects string names. — MAGIC-443

The area leaves an attachment: a timed copy (Medium) of the inner Effect, id 12 or 17, in the actor's list `+0x20`, on either
class; on the class its apply skips it changes nothing. A SAVE then holds that Effect and the lowered word. No saved or
played witness of the lowered sight is known. — UNIT-404

The lowered sight is read by the state sender and by seven `+0xa5` byte
reads, the server sight-stamp seed among them; the drawn light comes from the
cell mask, not from `+0x40`. Readers through a computed address and word reads
of `+0xa4` were not searched. — MAGIC-444

Both spells set the actor's `+0x144` bit for their id and refresh a present
copy instead of stacking it. Only Darkness then records the caster for kill
credit and calls the struck hook, on a reached ground actor of any class,
under `MAGIC-445`'s caster and `+0x14` conditions. Expiry
runs the remove and restores sight; a Humanoid derive keeps Darkness's
reduction through `+0xe4`, and the plain Unit derive does not touch `+0xa4`.
— MAGIC-445

| class (`vt+0x30`) | Light | Darkness |
|---|---|---|
| plain Unit (0) | sight minus m cells | sight unchanged; kill credit and hook under MAGIC-445's conditions |
| Humanoid, Human (1) | unchanged | sight minus m cells; kill credit and hook under MAGIC-445's conditions |
| air actor, structure | not reached | not reached |

m is 1 to 4 at book power. A reached unit whose sight is its shipped streamed
value or the derive's base, with no other reduction in force, keeps sight 0 or
more at book power (Medium: the 4-cell minimum is the corpus row of TERR-FOG-081, superseded,
and the base of HERO-SIGHT-007, amended and superseded); whether other writers bring sight below m is
Unknown. At 0 its body stamps no fog. A unit whose lowered
sight is below its reach acquires only inside that sight. Above the clamped
power range the word can wrap; that case is Unknown. — MAGIC-446, TERR-FOG-081, HERO-SIGHT-007

## Poison on a body and Heal at a hostile unit

A body's attachments tick before the health branch, so poison keeps lowering a fallen unit's health; health at or below -10 sets the terminal action only once the death countdown has ended (High for the branches; per-call counts Medium). In one EN run a body at -3 lost 2 at every eighth tick, nothing in between, and died on the tick after -9 (Medium). — MAGIC-464

A hero mage's book Heal at a hostile unit has paid its mana at admission and, under the prelude's gate, trains the school before the per-id dispatch; the Heal arm's diplomacy test then skips the heal (High: no routine from the order to the release asks the relation, AI-1917). A zero amount still calls the healing helper. — MAGIC-465

## Weapon spell on a Building and the kill byte

A mage with a castSpell weapon that attacks a Building converts action 3 to a cast with no mana charged. The wrapper `R0002` returns without a cast for spell id 14, which the admission `R0268` applies over the collector list (what that list holds for a Building target is unread), and otherwise calls `R0003(attacker, victim, 0, 0)`. A direct-damage payload that reaches a Building takes the Building rule of `R0653`. The four Building constructors install vtable `R0492`; slots `+0x2c` and `+0x34` of it are read as false and true (UNIT-STRUCTREACH-063), and three further Building-lineage vtables hold the same slot targets (MAGIC-528, High / Medium). Fire Arrow (id 1) and Lightning (id 13) reach the Building rule through the PointEffect, and the rule changes the state words when its result is positive (MAGIC-531, Medium); whether the PointEffect tail stores at the Building's `+0x40` and `+0x48` is unread (MAGIC-517). Prismatic Spray (id 14) loads a pointer at `[primary+0x158]` and stores through it (MAGIC-529, Medium), and the Stone Curse (id 20) child builds before any target test and its slot `+0x3c` writes at `+0x144` and `+0x150` of its argument (MAGIC-530, Medium); a Building from the allocation at `L19151` is 0x6c bytes, so those offsets lie past it, and the runtime consequences remain Unknown. The queued Stone Curse child receives the Building itself on the second PointEffect branch (Medium). The cast takes no mana; whether it goes on depends on a word past the end of the Building.

At a Building the PointEffect tick's `vt+0x34` arm calls the DirectDamage child and then stores only the effect's own byte `+0x40`; the child applies the Building rule max(B+r-5, 0) with the payload's B and S. Over the cells of the Humans table with the mage bit (EN = RU) 11 of the 22 Fire Arrow cells and 1 of 14 Lightning cells can take 0 (the Generator table holds 4 more Fire Arrow cells, 2 with minimum 0) (Medium, `MAGIC-617`).

The PointEffect tail copies `[[PointEffect+0x48]+0xc]` into the victim's `+0x48`, the byte the kill award reads as a Spells row id. The payload `R0003` builds holds the Spell's id at `+0xc`, so a kill credited after the tail pays the killing spell's own Sphere. A kill whose last write is the resolver store (kinds 1..5 pay the Fire slot, MAGIC-473) is replaced by the tail write when it runs (MAGIC-517, Medium).

Inside one PointEffect tick call the child's damage runs before the tail store, so a hero mage's Lightning kill credited after the tail pays Sphere 3 (Air) alone (MAGIC-637). The area tail `R0267` applies to each occupant first and then, for a target whose `vt+0x20` byte is nonzero and a caster with an owner, stores `+0x48` = `[area+0x44]+0xc` at `L05470`; the 28 Spells rows of the EN and RU tables name no Blizzard, and the raw bytes of 139 EN and 42 RU installed files hold no ASCII `blizzard` and no cp1251 буран, вьюга, метель or пурга (MAGIC-638). On a strike by a mage whose weapon has no castSpell (a castSpell weapon casts instead) the resolver copies the attacker's live kind `+0xbb`, 0 with no worn element, which the mage arm of the sink refuses (MAGIC-639). High as code; Medium in play.

One Fire Ball blast applies to the ground unit and the flier of the target cell (slots `+4` then `+8`, no domain test before the damage), and to a two-cell-wide unit once per footprint cell inside the 3x3 square, each time with base and spread divided by 4 (MAGIC-640, High as code; Medium for shipped classes).

Of the three dword stores of 2 at `[reg+8]` outside the order code, one is an AreaEffect field (Distribution 5) and two write records of `L21227` and of the third argument of `R0535` (callers unread); no read routine stores pending order 2 for a Prismatic Spray, whose caster holds its own Group or, built by `R0914`, none (AI-1277, High / Medium).

With a Building victim the swing start runs as for a unit: an invisible attacker's id-15 counter is set to 1 at `L14864` when the Building has an owner, and left when its owner word is 0 (AI-1278, Medium).

PointEffect byte `+0x41` is 1 from both SpellEffect base constructors and `(Spell+0x0a == 0)` from the one builder store `L06026`, is saved and loaded with the effect, and when 0 skips the tick's credit stores and struck-hook call, so the tick's credit stores and hook call are skipped for a Defensive point spell; the child's resolver path is separate (AI-650, MAGIC-637; MAGIC-643, High / Medium).

At a cast release the stored target `actor+0x5c` is passed as is; the prelude of the apply tests the target only against null (MAGIC-644; arms of ids 20, 6, 11 read it further, MAGIC-482); what a deleted target does is Unknown.

Of the shipped weapon spells, Fire Arrow, Lightning and Stone Curse read the target's virtual predicates `vt+0x2c` and `vt+0x34`, its owner and, for Stone Curse, the word `+0xca` at application, and, in the bodies read, no distance or sight; Prismatic Spray's selector ranks by distance and gates by visibility; the transport flight of Fire Arrow and Lightning is unread (MAGIC-645, Medium).

A book caster (`+0x4c` bit 2 set, `+0x68` zero) makes the school-training call `L02776` (guards and branches read in MAGIC-682; the span `L21838..L05223`
is the read of MAGIC-465, unread in MAGIC-682); Heal (id 6) then reaches the per-spell jump `L03243` through `L21855`, and the Heal arm's exits at health
-10 or below and at `+0x98` zero come after the call if the id-6 table entry is the arm MAGIC-465 read (Medium; MAGIC-404 reads the entry as `L03244`). In one
EN run a target at -12 reached the apply and the training call and was not healed (mana was seen to leave only at a cast whose apply was not reached); the gain
of a school below 100 was not seen (MAGIC-682, High / Medium; MAGIC-465, HERO-256). — MAGIC-682, MAGIC-465, HERO-256

First game: a Heal gives a wounded man above -10 who passes the arm's exits (hostile bit, word `+0x98` = 0) at least 1 health; 0 only when he is full at its arrival. At or below -10 it gives nothing, yet the mana is gone and the mage's Water is trained; a mage who heals by himself began one in one of two tries (MAGIC-1147, MAGIC-682, High / Medium). The player's Heal clicked at once after a clubman's health is written to -10 or below is carried out; clicked 0.8 s or 2 s later it is a Move to his place (MAGIC-1154, High / Medium).

The dead-list word `[[L00285]+0x14]+0xc` that Control Spirit and the phase-12 pass `R0860` both test for zero before walking has one writer found in four zones, `L22079` in the game data load `R0119`, which stores the list built by `R0120` or 0 on the arm that skips the constructor (condition unread); that the stored-to object is the session object's `+0x14` target is not read; whether the word is 0 while a mission runs is Unknown (`UNIT-260`, Medium; it amends `MAGIC-539` and `MAGIC-657`).

The client gate `R0240` (one route) lets a unit read a spell book only when it is a unit of the local player whose client flag word has the mage bit `0x2` and whose
received known-spell mask `+0x1c` lacks the book's spell; the read is command `0x22`, the server's item use deletes the
book, and a spell already known is not taught again (`ITEM-353`, repeated-read outcome Medium).
Of two copies of a new book one remains, one second apart or in quick succession; only two releases inside one pacer step use up both. (ITEM-353)

By `ITEM-260` and `MAGIC-502` a charges-only Effect is applied once through Effect slots `+0x3c`, `+0x40` and `+0x48` and stored nowhere: a
charges-only potion acts once, a repeated charges-only stat spell adds again, and a mana potion (kind 9) adds to
`+0x9a` capped at `+0x9c` with no class test in the arm (the route from item use and the recompute are Medium) (`ITEM-354`, with `ITEM-261`
amended by it).

## Owner of an effect after its caster is gone (first game)

- The owner pointer `+0x44` of an effect on another unit is not cleared when its caster dies; the caster's object stays on the
  dead list. The cast stores 0 when the caster's `+0x3c` is 0. Deleting a hired unit clears no such pointer in the bodies
  read (Medium) (SAV-1787, MAGIC-454). The mission end ends every effect on the party, so a dismissed mage leaves none in force (MAGIC-1100).

In one EN run Protection from Fire on a plain creature left its Fire resistance word at 0 before a save and after a
load; only the modifier word `+0x104` took the 50; damage was not measured (MAGIC-839).

## Mage support casts, scrolls, sight below zero and the dead hero

- A sight byte that wrapped below 0 gives the server stamp a budget for all 19 rings, while the owner's client reads the word as negative and uncovers nothing on level ground (Medium for the outcome in play) (AI-1560, High / Medium). The center gets no exception for a negative seed. A previously explored tile can keep bit 15.

## Escort end, distances, swing counter and map rows (first game)

- An invisible attacker's swing ends its invisibility at the next effect tick for a Building with an owner and leaves it for one without; the building strike has no effect walk, and that the blow changes nothing is Medium (MAGIC-842, High / Medium).

## A target that dies before the effect (first game)

The teardown, the retire pass and the walkers of the World effect list do not clear a PointEffect's target when it dies (Medium; writers of the word were not
counted). The tick applies the payload if the body still has an owner, skips it if not, and ends the effect in
both cases (MAGIC-901, High / Medium). Ordinary retirement between effect passes moves the target to the dead list (Medium for survival).

A Ghost of maximum 0 ends the program when a mage with Heal is near: the heal search divides by the maximum. — MAGIC-570, MAGIC-916. A Ghost of health 0 is at stage 1 at once and at stage 5 when its wind-down count ends. With no healer near it enters stage 1, then 5; a blow can reach it, and an enemy chooses it only when he has no other victim in reach.

## Bounds of a protection and the end of one of two effects (first game)

The derive of a Human stores each of the five protections as trunc(Spirit/2) plus the modifier word, held between 0 and min(100, Spirit/2+70). The modifier word itself has no
upper bound and is held at 0 from below. The end of an effect takes its own amount off the modifier and derives again, so a second effect then counts in full, also
the part the bound hid. A second timed effect with the same id replaces the first. (MAGIC-908, High)

## First run of a laid effect

- First game: a lasting effect laid on a unit in step R first runs in the effect pass of step R+1, before any unit of that step, and the target's property changes in that same call (MAGIC-938, High, amending MAGIC-435 and MAGIC-702).
- First game: a point, scroll or weapon spell released in step R changes its target in R+1, a projectile after its flight, a cloud at its first pulse, R+2 or later. A worn item or a potion acts in the step of its own command (Medium) (MAGIC-939, High / Medium).
- First game: two effects of one spell laid on one unit in one step both wait. In the next effect pass the first attaches its copy; the second gives that record its time and, unless the second is continuous, its amount, and links nothing (MAGIC-940, High).
- First game: the step that sets action 0x10 ends each effect of the dying unit by one timer call and unlinks it at once. A SAVE of the body then holds an empty effect list and mask 0, unless a script casts on the body later (Medium) (MAGIC-942, High / Medium, amending MAGIC-464 and MAGIC-399).

## Ten named questions about the first game

- First game: Drain Life works in the same call as its release, and in the same slot the caster's health was above 0. He can be at stage 1 then if something raised his dying body without the revive; one such way was found, an item or effect adding health (Medium). The stage stays 1 and the client calls sound event 2 (MAGIC-968, High / Medium, amending ANIM-130). Body armour above slot 1 bypasses the pack action checks. Continued selection at stage 1 is unverified.
- First game: a bare SpellEffect would do nothing and never end by itself; a bare Token has no end byte, and the pass reads past its object (what then happens is Unknown). Play makes neither (Medium); only the makers by class name do, which a LOAD uses. (MAGIC-992, High / Medium)

First game: a cloud or point spell loaded from a save pays its caster nothing for its hits. If it kills, the award goes only to a character (type 0x21..0x3f) that the victim's saved kill credit names; with no credit it goes to nobody. (MAGIC-1099, High)

First game: a spell in force outlives its caster. Poison then credits nobody, an area spell of direct damage still pays the dead caster per hit, and no kill award goes to a dead caster. (MAGIC-1100, High / Medium)

First game network: a direct-damage area spell goes on after its mage's player was removed. Its first hit that leaves a monster hostile to the players alive reads the missing owner, which should end the host's program (Medium: no run). Poison credits nobody (AI-1897, High / Medium, amending MAGIC-1100).

## Items used in the town (first game)

- First game: the gain of a stat from a Potion in the town goes into the town save and the next mission and stays. A timed effect waits in the town and starts to run in the mission with its whole time. Health and mana do not grow in the town by themselves; a recompute can raise their maxima above them. (TOWN-1014, High)
