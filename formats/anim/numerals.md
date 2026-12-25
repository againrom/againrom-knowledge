# Damage numerals

[Reference](format.md)

## Damage numerals

A landed blow's client arm (opcode `0x73`) builds a floating numeral when the damage-number display option is enabled
(`view+0xaa4`, default on, toggled by Ctrl+L) and the victim's health is dropping; a `0x24`-byte record per numeral is merged rather than
duplicated on a repeat hit (`ANIM-NUM-020`). The merge key is `+0x1c` (victim drawable) **and**
`+0x20`, which is the campaign's own sub-tick counter (`SESS-TICK-026`), fetched at construction
through the campaign-object idiom `SESS-OBJ-001` names (`ANIM-071`). Two blows on the same victim
merge into one growing numeral only while the client's local sub-tick mirror has not advanced
between them — not merely while both remain inside the numeral's 1000 ms display window, which is
a separate, longer-lived clock. A merge changes only `+0x04` (the displayed number) and re-formats
the string in the same step; birth time, drift, colour and both keys are untouched (`ANIM-071`):

```
found in the list      +0x04 += new damage; re-format "%d" immediately         ANIM-071
not found in the list   append (growable array, capacity doubles, cap 0x400)   ANIM-071
```

The key is the number of the last `0x64` the client has handled. The server sends that message after the
blows of its sub-tick, so a blow carries the number before its own. Both kinds of message pass one queue
in one loop: when several sub-ticks arrive late and together, blows of one sub-tick merge and blows of
two do not (Medium for the order in transit). The `timeGetTime` stamp is taken at handling and ends the display
only (`SESS-261`, `ANIM-071`).

**Damage notifications.** `R0561` is called from melee/general
strike, Building strike, both area direct-damage applies, and the general
effect applier's Token-8 branch (`ANIM-BLOW-019`, whose band-operand and
call-free state-sync clauses are withdrawn; `ANIM-074`). Poison
produces Token8 (`MAGIC-POISONINPUT-157`); an item equip/use producer remains
Unknown. First attachment and continuous ticking call base Effect virtual
`+0x40`, reaching the Token-8 HP body (`MAGIC-POISONREFRESH-158`,
`MAGIC-POISONPHASE-159`). Nonzero computed damage calls the notification
routine; zero skips both the health write and notification. The no-Poison-
notification inference in `ANIM-075` is retracted. This local call does not
establish a drawable numeral or client timing. Fire Wall uses direct damage;
missile and melee use the strike/countdown dispatch. Other indirect
notification paths remain Unknown.

**Pacing.** Lifetime uses `timeGetTime() - birth > 1000 ms`; drift is a fixed `-2`
screen units per `0x401` tick (`ANIM-NUM-020`). Slower nominal cadence therefore covers
fewer ticks and less total drift:

```
speed (ticks/s)   8     10    12    14    16    20    24    28    32
ms/tick           125   100   83    71    62    50    41    35    31
nominal ticks     8-9   10-11 12-13 14-15 16-17 20-21 24-25 28-29 32-33
```

These are nominal alignment counts, not realised bounds: `ANIM-PACE-017`'s catch-up
loop can move actual counts in either direction after a stall (`ANIM-073`). The earlier
"a third as far" aside has no named reference speed; slowest/default gives 1:2,
slowest/fastest gives 1:4, and slowest/24-tps gives 1:3 at the nominal lower counts.

**Message ordering.** `R0509` pops command messages from `L00625` and
dispatches on their opcode byte. Its shared post-dispatch tail compares the handled
opcode with the caller's requested low byte and returns 1 on a match. Empty-queue
polling also depends on that byte and the run bit; an exceptional queue-discard branch
returns 0. The normal pacer runs simulation, pumps for `0x64`, then separately posts
`0x401` to the window-message dispatcher `R0333` (`ANIM-072`, `ANIM-CLOCK-001`,
`AI-CURSOR-177`). Matching completion applies a sub-tick broadcast before presentation.
The transport of server `0x64`/`0x73` broadcasts into this queue remains untraced here.
The paused path separately calls the pump with zero and issues a guarded `0x402` post;
the five idle outcomes and paused command work are in `SESS-IDLE-019` and
`SESS-PAUSE-020` (`ANIM-072`).

By `ITEM-260` and `MAGIC-502` a charges-only Effect is applied once through Effect slots `+0x3c`, `+0x40` and `+0x48` and stored nowhere: a
charges-only potion acts once, a repeated charges-only stat spell adds again, and a mana potion (kind 9) adds to
`+0x9a` capped at `+0x9c` with no class test in the arm (the route from item use and the recompute are Medium) (`ITEM-354`, with `ITEM-261`
amended by it).

First-game message 0x73 carries a victim id and a health value only. On a loss its arm adds the numeral, calls the victim's
slot `+0x68` and stores the health, the same for a siege rider's hit as for any other; the burst's later hits send their own. —
ANIM-328

The numeral is font 2 text from its left edge: a shadow pass at (+1,+1) with the fixed ramp `L03613`, then the face with the
16-word ramp of the victim's owner. The class word TileSize scales the start offset, 16 px sideways and 48 px up per unit,
and not the glyphs. — ANIM-329

The ramp is one hue: palette entry 164 (0-based) of the owner's palette in `human.pal`. Words 2j and 2j+1 are that entry
times (j+1)/8, so word 15, the full level, is the entry itself. Outside hours 6 to 17 the sky tint is added to the entry
first. Levels 2j and 2j+1 give the same colour. — ANIM-501

- First game: the damage number comes with message 0x73. The receiving machine makes it when it drains the packets of that server step; nothing waits for a tick of its own. It lives 1,000 ms of real time, through any pause (SESSION-370, High / Medium, amending ANIM-NUM-020).

## Unread routines of the client, third part (first game)

- First game damage numerals: no limit of number. They are drawn oldest first; each leaves 1000 ms of wall clock after its start, at a paint, even while the world stands. A map change or a LOAD drops all. One of a deleted unit runs on (Medium) (ANIM-635, High / Medium, amended: ANIM-725).

## Dialogs, pages and settings of the client, unread routines (first game)

- First game: a shot asks for its target by number, so a new thing under that number gives it a new aim. A deletion counts the selection anew; the walk of the map things also drops an armed command. A damage number keeps the address of its unit and reads freed memory until its second is over (what is seen: Medium). Other holders were not read (ANIM-725, High / Medium, amending ANIM-635 and UNIT-847).
