# INV — install corpus and file signatures

Claims about what the lawful install contains and how each file family
identifies itself. Format of this file: [registry.md](registry.md).

## Install inventory and signatures

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| INV-CORPUS-001 | The GOG install holds 120 files; the manifest lists each with its size and SHA-256. | High | ● active | [EXP-0000](../experiments/EXP-0000-inventory/) |
| INV-SIG-002 | All 11 `*.res` files and `KIDS.LM` begin `26 59 41 31` (`&YA1`): one container family. | High | ● active | [EXP-0000](../experiments/EXP-0000-inventory/) |
| INV-SIG-003 | All 10 maps begin `4d 37 52 00` (`M7R␀`) followed by the `u32` value 20. | High | ● active | [EXP-0000](../experiments/EXP-0000-inventory/) |
| INV-SIG-004 | Saves begin `41 73 67 26` (`Asg&`); the next 2 bytes vary per save. | High / Medium | ● active | [EXP-0000](../experiments/EXP-0000-inventory/) |
| INV-SCOPE-005 | `Map Editor.opt` is an OLE2 compound document and `unins000.dat` an Inno Setup log; both are out of scope. | High | ● active | [EXP-0000](../experiments/EXP-0000-inventory/) |

### INV-CORPUS-001

The authoritative list, with size and SHA-256 per file, is the EXP-0000
manifest. The count excludes a tooling settings file once
written into the read-only install and since removed; an earlier count of 121
included it. Regenerating the inventory without it left all 120 hashes
unchanged.

**Confidence.** High. The inventory is an enumeration with hashes: a listing of
what is present, with no model between observation and claim.

### INV-SIG-002

**Confidence.** High. A direct byte observation over every such file in the
install. The binary confirms one container family: both readers validate the
one magic with a `CMP` (`RES-CODE-020`).

### INV-SIG-003

The value 20 is not a version number: it is the length of the file header,
which `R0465` reads and uses (`ALM-FRAME-031`).

**Confidence.** High. A direct byte observation over every map in the install.

### INV-SIG-004

The 2 varying bytes are the low half of the descriptor offset at `+0x04`,
which scales with body size (`SAV-PTR-003`).

**Confidence.** High for the magic, a direct observation over all 4 saves.
Medium for the meaning of the 2 varying bytes, which rests on `SAV-PTR-003`,
itself Medium on 4 samples of one map.

### INV-SCOPE-005

**Confidence.** High. Each file is identified by its own self-describing
signature. Nothing is claimed about their contents.

## The shop pack grid's drag release (EXP-0683)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| INV-016 | The shop grids' hit test `R1734` walks the rects at `this+0x20c4` and returns scroll base plus the rect number for the first rect over an item, else -1; the mission strip formula `L18867` is not used. | High / Medium | ● active | [EXP-0683](../experiments/EXP-0683-rom1-sav-sim/) |

### INV-016

Listings `w01-R1734.txt` (`evidence/n28/`), `w01-L18872.txt` and `w02-L18871.txt` (`evidence/n27/`) under `experiments/EXP-0683-rom1-sav-sim/`. Older claims: `ITEM-271`, `ITEM-269`, `SHOP-SCREEN-031`, `SHOP-099`, `SHOP-TRAY-024`. Instrument: capstone linear decode of the EN `rom.exe`; no Ghidra project.

- `L18872` (the shop grid's `ITEM-271` hit test, `ret 8`) copies its two integer arguments to a stack pair and calls slot `+0x8c` of the object with its address (`L20298`..`L20299`). Slot `+0x8c` is `R1734` (`SHOP-SCREEN-031`, not overridden by the three grids).
- `R1734` subtracts the rect pointed at by `this+0x20ac` (its `+8` and `+0xc` words) from the point (`L20300`, `L20301`), then for i from 0 to `[this+0x88] * [this+0x8c] - 1` (columns times rows, `L20302`) calls the import slot `[L01178]` with the rect at `this+0x20c4 + 0x10*i` and the two coordinates (`L20303`..`L20304`; by the argument shape a point-in-rect call, the import name was not read). On a hit it forms the index `scroll base [[this+0x90]] + i` and accepts it only when it does not exceed the list's last index (`[[this+0x84]+8] - 1`) and the element's word `+6` is not `0xffff` (`L20305`..`L20306`); otherwise it goes on to the next rect. It returns the index (`L20307`..`L20308`) or -1 (`L20309`).
- A release point is therefore tested rect by rect, not by the mission formula `m = ((dword [L00618] - 240) mod 80) / 2` with division by 80 (`ITEM-271`, `L18867`); the mission strip index does not apply to the shop grid. A release over an empty cell or past the last item returns -1 and the drop passes it to the insert.
- The drop slot `+0x78` of the shop grid is `L18871`: it stores 2 at element `+0x18` and calls `R1783(element, index)` (`L09884`, `L20310`), the same insert as the mission grid (`ITEM-271`), whose result for an index in range is that index and for -1 appends or inserts before a last element with word `+6` of `0xffff`.
- Five items A B C D E, the held item already removed from the list by the pick as in the mission grid (`ITEM-271`): A dropped on cell 3 gives B C A D E; E dropped on cell 1 then gives E B C A D.

**Confidence.** High for the three bodies (whole). Medium for the order of five: it assumes that the shop pack grid's pick removes the held element before the hit test, as `ITEM-271` reads for the mission grid; the shop pick, the rect values at `this+0x20c4` (`SHOP-SCREEN-031`) and the scroll base were not re-read, and the item order after the server's reply (`ITEM-269`) is composed.

**Unknown.** Settle with the original: drag item 1 onto cell 3 and then item 5 onto cell 1 in the shop pack and record the order.

**Amends.** `ITEM-271` (its Medium for the shop's pack grid). **Extends.** `ITEM-269`, `SHOP-TRAY-024` (the strip of five places both sides share); `SHOP-SCREEN-031` already says the hit test walks the array.

## Unread routines of the client and the network (EXP-0786)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| INV-026 | ROM1: the mission pack strip has (screen width - 160)/80 - 1 whole cells in one row: 5, 7 or 9 at 640, 800 or 1024. The Shop has 5 pack and 5 table cells and a 2 by 3 shelf. A unit's pack keeps its scroll place on the unit, not in the grid. | High / Medium | ● active (branch candidate) | [EXP-0786](../experiments/EXP-0786-unread-d/) |

### INV-026

Windows `q2-*`.

- **Strip.** The main screen `R0315` gives the strip the lower 90 lines and the width less the 160 of the side column. `L09896` divides both sides by 80 and takes one off the columns: 480, 640 and 864 give 5, 7 and 9 cells, one row.
- **Shop.** `R1733` gives fixed rectangles: table (0,303)-(480,390), pack (0,390)-(480,480), shelf (0,0)-(164,303). The same division gives 5 by 1 and 5 by 1; the shelf takes off nothing and has 2 by 3.
- **Another unit.** `L09915` takes the unit's list `+0xc8` and a pointer to its scroll place `+0xdc`. A unit shown again starts where it was left. The table of the cells' marks is cleared, then `R1272` brings the place into 0..count - cells.
- **Another list.** In the Shop's grids the slot `+0x90`, `L22415`, stores the list alone. Scroll place and marks stay.

**Confidence.** High for the sizes and the slots. Medium that the strip's own slot `+0x90`, `L25204`, is not reached: its call sites were read for the grid's type code 2 only.

**Unknown.** Nothing the question asks.

**Extends.** `ITEM-246`, `MENU-478`, `SHOP-110`, `SHOP-129`.

## Counted array initialization and end walks

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| INV-126 | ROM1 distinguishes empty four-byte element walks from zero fills. After bulk clearing, the selected four- and six-byte loops call R2253, which simply returns the pointer argument. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### INV-126

The empty four-byte walks have the loop shape counted in UNIT-851. After bulk clearing, the selected four- and six-byte loops call R2253, which simply returns the pointer argument.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27029` | Clear eight bytes per element with no follow-up call. | call L27030 |
| `L27031` | Step local pointer by four, count down, no element access. | call L27032 |
| `L27033` | Clear four bytes per element, then pass size four and each pointer to R2253. | call L27034 |
| `L27035` | Step local pointer by four, count down, no element access. | call 517095 |
| `L27036` | Step local pointer by four, count down, no element access. | call L27037 |
| `L27038` | Clear four bytes per element, then pass size four and each pointer to R2253. | call 518025 |
| `L27039` | Step local pointer by four, count down, no element access. | call L27040 |
| `L27041` | Step local pointer by four, count down, no element access. | call L27042 |
| `L27043` | Clear four bytes per element, then pass size four and each pointer to R2253. | call L27044 |
| `L27045` | Step local pointer by four, count down, no element access. | unresolved |
| `L27046` | Step local pointer by four, count down, no element access. | call L27047 |
| `L27048` | Clear four bytes per element, then pass size four and each pointer to R2253. | unresolved |
| `L27049` | Clear six bytes per element and use size and stride six. | call L27050 |
