<a id="anim--what-drives-a-units-animation--specification-partial"></a>

# Drawable animation state

Each drawable advances a presentation state block using a game-tick driver.
Action messages fill that block; the state selects phases and frames through
the class sheet. Simulation attack/movement timing remains a separate input.
— ANIM-CLOCK-001, ANIM-OBJ-008 (its object-arm unreachability clause is
withdrawn), SPR256-UNIT-024

The complete-period formula in HERO-CADENCE-023 is retracted. This reference
does not infer simulation duration from a frame count. The meanings that
distinguish messages 0x86/0x8a/0x8b/0x8c from 0x6b/0x71 and the every-32-tick
helper remain Unknown; native clock appearance has not been established.

## Drawable state

| Runtime member | Meaning |
|---|---|
| +0x6c / +0x70 | Facing / phase |
| +0x74 / +0x84 | Draw state / action code |
| +0x94 / +0xa0 | Action clock / remaining ticks |
| +0x88 / +0x8c | Move: remaining X/Y displacement; death: absolute drawable X/Y snapshot |

Action messages populate the drawable. The paced0x401 tick advances it;
idle/attack/cast/death timelines use ticks, while walking accumulates distance
and advances once per 1/16 cell. Drawing resolves the resulting state through
class phase blocks. Registration selects the collection and composition pass.
— ANIM-CLOCK-001, ANIM-OBJ-008 (unreachability clause withdrawn), ANIM-WALK-013

Standing, turning and stepping use the drawable's state and facing, rather than
the simulation actor's action word. A death action freezes the drawable position
sampled when its stage-1 sync is handled; it does not copy the simulation's
sub-cell position at that point. — AI-460, AI-461

## Reference map

| Reference | Contents |
|---|---|
| <a id="the-one-thing-a-consumer-must-not-get-wrong"></a><a id="the-state-block-on-the-drawable"></a><a id="the-driver-once-per-game-tick-per-drawable"></a><a id="the-eight-action-arms"></a><a id="the-idle-run--state-0-and-the-fidget"></a><a id="the-messages-that-fill-the-block"></a><a id="the-death-chain-end-to-end"></a><a id="what-a-consumer-needs"></a><a id="the-act-state-a-refused-actor-is-parked-in-anim-park-039"></a><a id="state-and-identity"></a><a id="drawable-state-block"></a><a id="tick-driver"></a><a id="action-states"></a><a id="idle-and-fidget"></a><a id="directions"></a><a id="action-messages"></a><a id="death-and-corpse-phases"></a><a id="objects"></a><a id="state-requirements"></a><a id="refused-actor-state-anim-park-039"></a> [Actor action phases](actors.md) | Tick driver, action messages, phase/frame selection |
| <a id="the-damage-numeral-identity-merge-and-pacing"></a><a id="damage-numerals"></a> [Damage numerals](numerals.md) | Damage text lifetime and notification paths |
| <a id="a-projectile--a-different-animation-model-entirely"></a><a id="the-projectile-frame-clock"></a><a id="the-polyline-draw-of-pictures-34-and-36"></a><a id="reviewed-spell-effect-presentation-anim-044anim-047-late-pass-scope-amended"></a><a id="projectile-state"></a><a id="projectile-clock"></a><a id="picture-3436-polylines"></a><a id="spell-effect-presentation-anim-044anim-047-late-pass-scope-amended"></a> [Projectiles and effect presentation](projectiles.md) | Projectiles, stone state and effect drawing |
| <a id="drawable-registration-and-cell-composition"></a> [Drawable registration and composition](composition.md) | Registration selectors, phase/cell passes and shadows |
| [State-projector callers](state-projector.md) | Effective-mask admission, finite per-site predicates, restoration and client stage bounds |

The state-projector contract distinguishes a projector call from an ordinary
state-sync send, and server stage from the drawable's preceding stage.
Its finite caller table and native helper bounds are ANIM-129, ANIM-130,
ANIM-131, ANIM-132 and ANIM-133. ANIM-126's omitted-mask clause is narrowed;
ANIM-095's three-helper Unknown is resolved for native receiver bindings.
The frames of a body in stage 1 are in ANIM-765.

Runtime member offsets identify original in-memory fields. Wire offsets and
byte order are stated separately in the relevant layouts.

## Bar format, fire loop and structure light order

Health and mana bars use the primary surface's channel masks (ANIM-447). No direct
request starts the fire loop outside an ambient scan (Medium, ANIM-448). Two structure lights on one
vertex resolve by map order, not by brightness (ANIM-449).

## Map view presentation, hit rectangles and marquee (first game)

- The view builds one damage rectangle. It becomes the whole view after a scroll, after a forced refresh, when child 2 or
  child 3 appears or goes or view `+0xa1c` changes, and while child 2 has its field `+0x20a8` set. The rectangle of children 2 and 3
  is presented by itself while that set is unchanged. — ANIM-387, MENU-238
- Numerals and message lines are clipped to the view rectangle, (0, 0) to (W-160, H), right and bottom outside. — MENU-238
- The pointer hits the registered unit and structure rectangles, last registered first, with a 2x2 box. No picture pixel is
  read. A selection box takes an object when it covers more than half of its rectangle. — ANIM-387
- In one EN run with a still party the damage rectangle covered the seen part of the view with Animation on and was
  empty with it off (ANIM-482, Medium).
- Plane `+0x98` holds the sack drawable of each cell, so bit `0x40` of the hover mask means a sack. Child 2 is the pack
  strip, child 3 the spell book panel. — ANIM-388, AI-CURSOR-231
- The marquee is drawn when both its width and its height are nonzero, so from 1 px on both axes. — ANIM-388
- In one EN run a 1 px drag drew one white pixel and its release acted as a move click (ANIM-481, Medium).
- In one EN run the transport of a catapult shot fired on its third tick, and the burst's first tick came on the next step. — ANIM-114 (Medium for the run)
- Fire Ball: the burst and its blows at sub-tick n, the flames on what can burn marked at n + 4, the burnt ground at n + 8; three bursts after a LOAD, one of a saved ball (ANIM-114, High / Medium).

EN run: a man who fell cried once with kind 3; while he lay, the observed loss steps and the rises after a write of 60 called kind 2 (one man). A Heal that
raised him at once gave no second cry. A Heal that gives 0 (written) shows its sparks. A standing man makes no movement and no sound. A man lying at -3 plays the end of his fall again and calls kind 2 at each
such Heal; a voice less than 1500 ms after the last one is silent. A small Heal that leaves him below 1 does the same; the cry of the fall does not come again. — ANIM-586 (High / Medium)

## Unread routines of the client, fourth part (first game)

- First game picture kinds share one drawing table with empty slots: 16-colour sprites lack three draws, bitmaps lack two, sprites lack the row flip. The four flip calls found are for 64K bitmaps. Whether a draw call meets an empty slot: Unknown (ANIM-650, High / Unknown).
- First game: deleting a picture frees its frame table, pixel buffer (with a palette held in it) and shade table. A copy of a 256-colour sprite keeps a palette address in the source buffer. Whether each screen deletes its pictures: not read (ANIM-651, High / Unknown).

## Unread routines of the client, sixth part (first game)

- First game: of bodies in one draw plane on one cell one is drawn, the last written: the higher group (id/16 modulo 17), in a group the older. A stage-1 body is in the living units' plane, not in that of later corpses (in play: Medium) (ANIM-670, High / Medium).

Table L10100 supplies the zero selector through slot +0x38 (ANIM-388).


## Picture and pointer cleanup

Five derived picture destructors share the same final cleanup (ANIM-651). The pointer object visits four single pointers and an array of eight, skipping nulls, before releasing the text member (ANIM-735).

With zero colours the DIB palette builder leaves the old handle alone and returns zero. With a positive count it reverses the three source channels, sets flags to zero and stores the new handle. The return value is one even for a null result (ANIM-736).

## ROM1 program paths

For equipment during death, see the [related rule](state-projector.md#rom1-program-paths) (ANIM-131).

## Additional branch conditions

For an admitted visible creature, ordinary standing and walking frames in both games can reach the same shadow draw. Air class changes projection. ROM2 EN rejects stage 5 or above. No Bee or Ghost number test occurs at the inspected gates. Earlier corpse stages can still reach a shadow slot. The reading and the pictures of ANIM-770 disagree. Not excluded: empty or very thin shadow frames of these two sheets, and a silhouette hidden by the body. Height and ground read 0 in those readings. (ANIM-800) In ROM1: with the light angle written, the Ghost's shadow is clear and the Bee's is not (ANIM-803, Medium).
- Second game: the shadow draw ran for Bee and Ghost standing and dead (stage 3; stage 4 Ghost only); walking not logged. Standing, the Ghost shows a narrow edge that touches the body (ANIM-800, High / Medium).
