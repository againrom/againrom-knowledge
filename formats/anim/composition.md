# Drawable registration and composition

[Reference](format.md)

## Drawable registration and cell composition

`ANIM-REGISTER-083` joins registration selectors 0/1/2/3/4 to map-view planes
`+0x98/+0x94/+0x8c/+0x90/+0x9c`. Selector 1 stores the prepared footprint
rectangle; the others store one computed anchor. Registration requires
`+0x4c!=0`. A plane/cell retains one pointer, so later writes replace earlier
ones. The collision winner remains Unknown.

Selectors 2, 3 and 4 anchor at the cell holding the footprint centre: column
`((TileSize << 7) + +0x28 - 0x80) sar 8` minus view `+0x5c`, row the same from
`+0x2c` and view `+0x60`. TileSize 1 anchors at its own cell, TileSize 2 at the
lower-right cell of its block, TileSize 3 at the middle cell (`ANIM-249`;
reading of `+0x28` as the footprint corner is Medium).

Every map-view paint clears the five planes and re-registers every drawable of
view `+0x9b8` from its current `+0x28/+0x2c` before any cell sweep, and the timer
step runs the driver pass before the paint, so on the timer path no entry
outlives one paint (`ANIM-251`; the 0x402 delivery is Medium). The CUnit driver
copies the stepped position into `+0x28/+0x2c` each tick. In a cell step of N
ticks started at sub-cell 0x80, a TileSize 1 or 3 anchor moves on the first tick
whose offset reaches 128 moving + or 129 moving -; TileSize 2 moves on the last
tick moving + and the first moving - (`ANIM-250`).

CBackPack uses selector 0; structures and bridge subclasses use selector 1.
CUnit uses selector 2 only when unsigned `+0x15a<2` and bit `0x80` of `+0x18c`
is clear; otherwise it uses selector 4. CAirUnit uses selector 3 without those
tests. Stage 1 therefore need not mean the earlier plane, and the alternate
flag can change the route at stage 0. — ANIM-CATEGORY-084

The earlier cell sweep dispatches selector 4 shadow/body before CBackPack
shadow/body in that cell. The main cell sweep dispatches non-flat structure,
selector 2 shadow/body, auxiliary `vt+0x18` dispatch, static objects and then area
selector 1. Static objects use their map-byte/class-array path. The late split
shadow/body sweeps belong to selector 3 (`ANIM-CELL-085`, `ANIM-AIRPASS-086`).
Area selectors and drawable registration selectors are separate domains.

Both structure body phases admit signed `+0x78<2`; their Flat predicates choose
the phase. CUnit/CAirUnit and CBackPack body paths require `+0x78==0`, with an
additional key/indexed-mask gate on selector 2. Shadow dispatches have an
independent global enable gate (`ANIM-DRAWGATE-087`).

Nine cell sweeps and one non-cell collection walk form the ten named phases.
Drawable cell sweeps walk rows ascending and columns descending; the marker/bar
window is narrower and the shroud is column-major. A later phase follows the
completed earlier phase regardless of cell coordinates. Within a drawable
phase, later cells have greater row or equal row and smaller column
(`ANIM-WALKORDER-088`). Pixel coverage, opaque overlap and native lifecycle
equivalence remain outside these static dispatch results.

## Unread routines of the client, sixth part (first game)

- First game: of bodies in one draw plane on one cell one is drawn, the last written: the higher group (id/16 modulo 17), in a group the older. A stage-1 body is in the living units' plane, not in that of later corpses (in play: Medium) (ANIM-670, High / Medium).
