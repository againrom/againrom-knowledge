# SAV Player

[Format reference](format.md) · [Groups](groups.md) · [Diary](diary.md)

## Wire fields

The record holds no separate order of the party. LOAD rebuilds the flat index `+20` from the Groups in file order and
from the members in each; mission entry places actors in that index's order. The hero, known by the key `+34`, gets the
drop point itself, or the others' radius if that fails, but is not moved forward (Medium for the absence of another
list). — SAV-1777

Player begins with a CString name from `+18`. In the table, `s` is the first
byte after that encoded string. The fixed scalar prefix is 51 bytes.
Offsets in the source column are runtime Player offsets.
— SAV-PLAYER-028

| Wire offset | Type | Source | Meaning or transform |
|---:|---|---|---|
| `s+0` | u16 | `+04` | Registered slot ID; LOAD copies it literally |
| `s+2` | u32 | `+08` | Separate stored identifier; trigger lookup key |
| `s+6` | raw 8 | `+10` | Meaning Unknown |
| `s+14` | u8 | `+44` | Stored colour/shade selector; constructor 0, ALM-copy rule below, literal LOAD |
| `s+15` | u32 | `+28` | Zero for a human participant |
| `s+19` | u16 | `+2c` | Participant publication mask |
| `s+21` | u32 | `+38` | Money XOR `0x5c073f4d` |
| `s+25` | u8 | `+3c` | Mission-outcome latch |
| `s+26` | u8 | `+3d` | Retained-actor mission-entry placement latch |
| `s+27` | u32 | `+48` | XOR `0x5c073f4d`; gameplay meaning Unknown |
| `s+31` | u32 | `+50` | Disconnect clock stamp; constructor zero |
| `s+35` | u16 | `+54` | In-memory dword, `min(v,0x7fff)` on SAVE |
| `s+37` | u16 | `+4c` | In-memory dword, `min(v,0x7fff)` on SAVE |
| `s+39` | u32 | `+58` | AI mana-floor percentage; default 95 |
| `s+43` | u32 | `+34` | Participant's starting-character saved-address reference |
| `s+47` | u32 | `this` | This Player's saved-address identity key |

The XOR applies in both directions. The two saturated fields do not preserve
values above 32767. These transforms belong to the named Player fields; do not
apply them to other classes' fields. A value already transformed in memory
still serializes in that representation. — SAV-PLAYER-028, SAV-OBF-029,
SAV-OBFCEN-038

After the prefix, emit **all three** suffix members in order:

| Order | Wire | Source |
|---:|---|---|
| 1 | u32 group count; that many direct Group bodies | Player `+24`, `R1340 -> R1143` |
| 2 | raw 32 | Allocation pointed to by Player `+30`, `R0204` |
| 3 | Direct Diary body | Object pointed to by Player `+40`, `L08081` |

The Diary is required even when its arrays are empty. Omitting it desynchronizes
the next counted record. — SAV-MEMBER-036 (its unread-classes Unknown
superseded by SAV-EMBED-039, which reads the Diary's two members as a
`CDWordArray` and a `CWordArray`), SAV-PLDIARY-054, SAV-662, SAV-663

## Inventory gold scalar source

The measured Drop Gold path changes a client Player purse and queues a command
before server admission. SAVE's named Player body instead reads current server
`+38`; LOAD restores the same field later used by gold debit/credit. Its separate
Sack body writes/reads current `+3c`. Native SAVE/LOAD/pickup continuation and
SAVE-before-queue-execution remained Unknown there (MENU-095); such a SAVE holds the whole purse (SAV-1951).

## Identity and ownership

The archive reference chooses the Player object to deserialize. LOAD registers
its saved identity against that object and copies settings into its own `+30`
allocation. Stored `+04`, stored `+08` and traversal position do not redirect
this copy. Constructor `+04=0`, new-roster registration and LOAD are distinct
producers; the located LOAD/list bodies do not invoke registration.
— SAV-PLAYERIDENT-830, SAV-919

On a plain single-player mission LOAD the Player/client list is populated by
this pure archive copy-in, with no selection step inside the traced LOAD
bodies. The one documented mechanism that does select an active Player by name
match (an existing-Player search retaining the first accepted name) scopes
itself to the return-to-game/client-description route, not this LOAD route.
On a local LOAD that search does run: the join sends the constant name `Self`,
the server replaces it with the own name of the first Player of the list, and
the first match is taken. The active client is therefore the first Player
record of the archive, and the typed name plays no part (composition Medium).
A first Player named `Self` or `Computer` is refused. In 28 files marked
original-authored, the first record has `+28` = 0 and every later
record 1. — SAV-1105, SAV-1796

Registration chooses a slot and sets `+2c = 1 << (slot mod 16)` only when
`+28==0`, otherwise zero. The ALM-to-session path separately assigns the colour
byte as `lowByte(CPlayer+08+1)`, from the ALM type-5 colour word at wire `+00`.
The Player constructor instead initializes `+44=0`; LOAD restores the saved
byte without running the ALM-copy formula. Colour, slot ID and mask remain
separate fields with separate producers. ALM-GRP-041 is partially retracted
for its inherited universal owner interpretation; its colour-field mapping
is retained here.
— SAV-664, SAV-PLAYER-028, ALM-GRP-041, PAL-SHADE-012, PAL-SHADE-013,
ALM-PLAYER-069

`+34` selects the Player's own starting character in its Group graph.
Character generation and carry assign it; mercenary spawn does not. It is not
a Group field or a rule that every Human is a hero. Actor order is not identity.
— SAV-HERO-059, SAV-HEROID-065, SAV-GRPORD-058

Actor `Token+14` identifies its owning Player on the owner path;
LOAD's Player suffix also rebuilds membership from Groups. Discordant Group
`+44` can independently resolve to another Player or null. There is no proven
fallback from that missing owner to containment, or universal active-client
selection by first record/identifier 1. No save read holds such an owner
(High for the count, Medium for the writers).
— SAV-OWNER-048, SAV-GRPLOAD-560, SAV-GRPOWNER-561, SAV-PLDIARY-054, SAV-2233,
SAV-2234

## Mission outcome and entry latch

| `+3c` | Meaning | Producer |
|---:|---|---|
| 0 | Mission in progress | Constructor, mission-start/reset paths |
| 1 | Mission complete | `session+b3ac==1`; log `Logic - Mission Complete`, announcement `0xb5` |
| 2 | Mission failed | No living hero or `session+b3b4==1`; log `Logic - Mission Failed`, announcement `0xb4` |

The full-tick reporter tests defeat before victory and acts only on
`+28==0` with nonzero `+3d`. `session+b3ac` is a world-half win counter;
`Player+3c` is the outcome retained in both document shapes.
— SAV-FLAG-027

Session entry clears the field for a Player with a hero, also after LOAD; the
reporter sets it again if the restored `session+b3ac` is 1 (Medium for a LOAD). The cheat
`#victory` runs the client's win arm only and leaves the field as it was.
— SAV-1825
After Continue, SAVE and LOAD of a mission won by its trigger the panel appears again; see `SESS-307`. (SAV-1825)
Mission Failed after a second Continue in mission 10 is the script's guard on unit 21 (check 18): she was dying at the SAVE. It does not need the LOAD. (SESS-307)

The field's own wire instructions: the store reads the byte into `DL`, pushes
it and calls the archive's one-byte write primitive; the load pushes the field's
address and calls the one-byte read. `+3d` follows immediately through the same
pair. Neither arm tests the value, so a byte outside `{0,1,2}` survives a round
trip unchanged. The other progress-bearing field of a save, the campaign
record's `+0x04` mission scalar, belongs to a different serializer in the
uncompressed tail; the two never meet.
— SAV-1027, SAV-FLAG-027, SAV-1030

At session join, zero packet `+0a` and zero saved `+3d` admit placement of
unseated retained actors. Placement replaces Position cell, packed cell,
sub-cell and terrain, with possible further clamping. Seated actors are
skipped. Both placement and no-placement arms then set `+3d=1`; mission
teardown clears it on the surviving human Player. The narrowed contract governs
actor placement; `+3d` alone supplies no universal city/world shape rule.
— SAV-POSTLOAD-220

## Settings and consumers

The 32-byte settings allocation is copied raw. Its constructor clears it and
sets byte `+1f=2`, the formation mode. The other bytes are not specified as
padding or safe replacements for stored state.
— AI-FORM-037 (its corpus clause is retracted; the constructor byte stated here stands), SAV-662,
SAV-663

| Consumer | Player relation |
|---|---|
| Group movement formation | Group `+44` -> Player `+30` -> byte `+1f` |
| Client formation command | Active client CPlayer `+04` sent as a word; first simulation Player with matching `+04` |
| Trigger formation write | Temporary map keyed by Player `+08`; compiled record `+38` holds the resolved pointer |

Client CPlayer and serialized simulation Player are separate objects.
The selected return path sends the incoming-name match first, then the others;
the client sets its active pointer when the current array size equals 1.
On a local LOAD the incoming name resolves to the first Player record (SAV-1796).
Initial client array state, packet delivery, joins to a multiplayer server and
normalization of discordant relations remain Unknown.
— AI-FORMOWNER-314, AI-FORMCMD-315, AI-FORMTRIGGER-316, AI-FORMACTIVE-317

A null `Group+44` has no guard in the two move setters: they read address 0x30
after the members were stopped. Two Players with equal `+08` leave the trigger
the last one in list order. — UNIT-499, AI-FORMOWNER-314, AI-FORMTRIGGER-316

LOAD keeps Player records with equal keys, in file order. A trigger's purse
credit goes to the last with equal `+08`, a command to the first with equal
`+04`, and the money field is handled record by record. — SAV-1821

Player byte `+3d` is stored and read back. Session entry places the party, and
adds `Quest Documents`, only on a start with argument 0 and only when the byte is 0.
A LOAD passes argument 1, so entry skips the placement without reading the byte. The
byte is 1 in the first Player record of 26 mission files marked original-authored
and 0 in both town files. No traced
direct call of the archive arm or of session entry moves an item between party
members (Medium). — SAV-1795

Command `0x46`, parameter 3 produces `+58`: signed inputs 0/1/2 map to
100/50/0; 3..100 are copied; negative or above 100 preserves the old value.
It then dispatches every actor's derive. Unit derive consumes the percentage
through actor `+14`. SAVE/LOAD does not apply this command mapping, and
parameter 1 is the separate withdraw arm. — SAV-726, SAV-666,
UNIT-DERIVE-003, HERO-MP-006

The `+50` constructor writes zero; LOAD restores the saved value. — SAV-665

`+50` holds the full clock at a disconnect; a reconnect stores 0. Its reader
removes a Player and its actors when `+50` is positive, `+3d` is nonzero and
`+50` is below the clock. Every install record holds 0. — SAV-1359

## Town document fields

A document stored in the town holds `+3d` = 0, stored by the mission-end cull
on each kept human Player, and `+3c` as the mission's reporter left it. At the
next mission start the join stores `+3c` = 0, then reads `+3d`; the reporter
reads `+3c` only after the join has set `+3d` = 1. A join for a Player whose
`+34` is 0 exits before both stores. — SAV-1358

The town carries `+44`, `+50` and the settings block from the mission. The
next mission's Player build overwrites `+44` with the ALM participant value
plus 1. No writer of the block's 31 bytes other than `+1f` is known; byte `+1e`
indexes a relation table. — SAV-1359

## Diary client projection

The restored Player Diary and the client's received word cache are separate
objects. Opcode186 replaces the CWordArray in the supplied client dispatch
receiver; its arm performs no second Player lookup. The frontend stores
that client object at `+d0`. — SAV-995

The conditional opcode4 resume setup uses its matched Player for the Diary
builder when Player `+34` is nonnull and preceding calls return normally.
The call is outside the optional initialization arm. Later attributed events
use the existing Diary notification gate; the additional text-command call
does not prove another ordinary refresh trigger. Native delivery and first
refresh order remain Unknown. — SAV-997

## Tavern command prerequisite

The reached command37 arm selects a Player by signed word `+04` and returns
without stock construction when no match exists. On a match, the stock
handler first adds the tavern refund to Player `+38` and requests event67,
even for a zero refund. Earlier UI/transport and actual client-selected
identity remain Unknown. — SAV-918

The first failing tavern instruction and actual client-selected Player state
remain Unknown. Matching stored `+04/+08/+28` values alone supplies no complete
native tavern-construction contract. The campaign's
[eligibility and selection](campaign.md#tavern-eligibility-and-selection)
consumers impose separate conditions. — SAV-920

The `0x46` subtype-3 sender has three rel32 call sites: Ctrl+U and Game Options send the autocasting setting mod 3
(signed remainder) and the mission start sends it unreduced. Through these sites the human participant's
`Player+0x58` at a new game's start is 3..100 only if a registry `AutoCasting` value of 3..100 is in the setting
(Medium for other senders and writers: indirect calls, other builders of the record and a stored setting are
unsearched); the default setting 1 gives 50 (SAV-1675, High / Medium; SAV-726). At the type-6 spawner's derive a
map-placed unit's floor `+0xa0` is its maximum mana; the loader's loot setup can derive again with the owner set, so
the floor of a unit with an equipped weapon after load is not shown to be maximum mana (UNIT-239, Medium).
— SAV-1675, SAV-726, UNIT-239

## Readings of routines without a claim (first game)

- First game: when a line of the own TCP/IP mode ends, the units of the player stay 300 full ticks (Medium: the flag `+0x3d` is set), about 298 s at the default speed; a return under the same name with the same character stops the time. In the other modes they go at the next pass (SESSION-388, High / Medium, amending SAV-1359).
