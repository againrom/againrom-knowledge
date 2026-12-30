# TEXT — a string byte to a glyph on screen

Claims about the path a text byte travels: what the engine does to it between the shipped file
and the glyph blit, which atlas record it lands on, and what governs the whole path. Not a file
format. The pieces it sits on belong elsewhere and are not restated here:
[`claims/spr16a.md`](spr16a.md) owns the atlases as *files* (their pixel grammar, their record
count, the `.dat` sidecar, what the high half holds), while [`claims/res.md`](res.md) owns the
container the strings and atlases are read from. Spec:
[`formats/text/format.md`](../formats/text/format.md). Format of this file:
[registry.md](registry.md). IDs are permanent.

**The one thing to carry away.** The engine has a **language selector** and a **code-page
converter**, and both had been read as absent. `SPR16A-TXT-023` published "no code-page pass" and
therefore "how the RU game displays Russian text is open"; the pass exists, is called on every
byte of every string the engine draws, and is the reason the atlases' Cyrillic sits where it
does. The refuted clauses are in [`retracted.md`](retracted.md).

## Code page, selector and atlas index

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-CONV-001 | Every string byte the engine draws passes through a code-page converter first — `R0793` — and it is the missing half of the index rule. | High | ● active (partially retracted) | [EXP-0097](../experiments/EXP-0097-ru-text/), amended [EXP-0103](../experiments/EXP-0103-ru-text-domain/) |
| TEXT-LANG-002 | The engine is language-conditional, the switch is one dword, and the game names its own language in its own data. | High | ● active | [EXP-0097](../experiments/EXP-0097-ru-text/) |
| TEXT-INDEX-003 | The atlas subscript is `record = (byte)(conv(b) − 0x20)`, and it is unbounded. | High / Medium | ● active | [EXP-0097](../experiments/EXP-0097-ru-text/) |
| TEXT-FIT-004 | The shipped RU text and the shipped atlases fit the converter exactly, in both directions, and neither fits without it. | High | ● active (superseded) | [EXP-0097](../experiments/EXP-0097-ru-text/), remeasured [EXP-0103](../experiments/EXP-0103-ru-text-domain/) |
| TEXT-IN-005 | A second converter runs the other way, and it is the input path: `R1517` maps CP1251's Cyrillic onto the engine's own CP866. | High / Medium | ● active | [EXP-0097](../experiments/EXP-0097-ru-text/) |
| TEXT-LOWER-006 | The case fold is language-conditional too: `R1173` is a CP866-aware `tolower`. | High / Unknown | ● active | [EXP-0097](../experiments/EXP-0097-ru-text/) |
| TEXT-DOM-010 | The drawn-byte converter is NOT one-to-one, and on the Russian selector the failure is exactly 64 collision pairs. | High | ● active (amended) | [EXP-0103](../experiments/EXP-0103-ru-text-domain/) |
| TEXT-ALIAS-011 | A colliding byte is not an error: it silently draws the other byte's glyph, in bounds, with no clamp and no substitute. | High / Medium | ● active | [EXP-0103](../experiments/EXP-0103-ru-text-domain/) |
| TEXT-SEL0-012 | The non-injectivity belongs to selector 1 alone; on every other selector the pass is the identity on all 256 values. | High | ● active | [EXP-0103](../experiments/EXP-0103-ru-text-domain/) |
| TEXT-FIT2-013 | The shipped Russian text lies entirely inside the source set, measured on a corpus 46× larger than the one previously reported — and the previous population was selected by a filter that leans toward the answer. | High / Medium | ● active | [EXP-0103](../experiments/EXP-0103-ru-text-domain/) |
| TEXT-CAP-018 | The limit the text path implies, stated for the customisation seam: 160 distinguishable glyphs on the Russian selector, 224 on any other, and the ceiling is the byte, not the atlas. | High | ● active | [EXP-0103](../experiments/EXP-0103-ru-text-domain/) |

### TEXT-CONV-001

The routine is nine tests and two adds: at `R0793` it loads the selector global `[L06203]`,
compares it with 1 and loads the argument byte from the stack — on any selector but 1 the argument is returned
untouched — then `L11045` tests the byte against the range `0x80..0xAF` and adds 0x30
(**`0x80..0xAF` → `0xB0..0xDF`**), and `L07934` tests it against `0xE0..0xEF` and adds 0x10
(**`0xE0..0xEF` → `0xF0..0xFF`**). Every other byte is returned unchanged, and
neither add can carry out of the low byte (`0xAF+0x30 = 0xDF`, `0xEF+0x10 = 0xFF`), so the returned byte is
always clean. `SPR16A-FONT-018` read the atlas subscript as the subtraction of 0x20 from the string byte; the
instruction two before it is the call to `R0793` at `L07922`, and the subtraction is applied to that call's
**result** (`L11046`…`L07943`: the call, the load of the frame argument, the copy of the result and the subtraction of 0x20).
~~The map is **injective** on `0x80..0xFF` — the two moved blocks land on `0xB0..0xDF` and
`0xF0..0xFF`, which no unmoved byte occupies (`evidence/converter-properties.txt`) — so no two
source bytes can collide on one glyph~~ — **REFUTED by `TEXT-DOM-010`.** `0xB0..0xDF` and
`0xF0..0xFF` *are* unmoved bytes and *do* occupy those cells: nothing removes them from the
fall-through path, so the map has 64 collision pairs and image 192 of 256. Two source bytes collide
on one glyph 64 times over, and what is drawn is `TEXT-ALIAS-011`. **Everything else in this row
stands** — the routine, the two adds, the block boundaries, the `CALL` two instructions before the
`SUB`, and the byte-cleanliness of `AL` were all re-read from both installs by EXP-0103 and are
unchanged

**Confidence.** **High** for the routine and the map, which EXP-0103 re-derived byte-for-byte / the
injectivity clause carried **High** and was wrong; see [`retracted.md`](retracted.md). The clause's
own stated reason named its counterexample, which is why it survived review
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

**Amended.** The injectivity clause struck through above is refuted by `TEXT-DOM-010` (EXP-0103;
[`retracted.md`](retracted.md), REFUTED). The routine, the two adds, the block boundaries, the
`CALL` before the `SUB` and the byte-cleanliness of `AL` stand.

### TEXT-LANG-002

`[L06203]` has exactly **one writer** image-wide and three readers (`EnumRefs refto:L06203` on
the repaired table: 4 hits, 4 owners, **0 in orphan or undisassembled code**; the companion
`imm:L06203` returns 0, so no site reaches it as an immediate). The writer is `R0616`, and it
computes the value from a **resource**: it opens `main\id` (the literal at `L11047`, `L11048`),
reads it into a stack buffer, takes that buffer's **last character** — `L11049` (a repeated byte scan for the terminator) /
the negate and decrement give the length, then `L11050` loads the signed byte at the buffer index `length − 1`,
which is `buf[strlen-1]` — and `L11051` subtracts 0x30 and `L11052` stores the result in `[L06203]`,
i.e. **the trailing ASCII digit as a number**. Measured, per root: EN `main\id` is 9 bytes
`656e676c6973682030` = `"english 0"` → selector **0**; RU is 9 bytes `7275737369616e2031` =
`"russian 1"` → selector **1**. `R0616` has one caller (`R0326` at `L11053`).
**`rom.exe` is byte-identical between the two roots** — sha256 `942e9b72…d367d03` on both — so the
entire language difference in the executable's behaviour is this one resource; a consumer that ships
one binary and two data sets is doing what the engine does

**Confidence.** **High.** The writer enumeration names its instrument and that instrument's blind
spot is not live here: `refto:` sees reads and writes through the reference manager, `imm:` covers
the address-as-immediate route and returns 0, and a whole-image `range:` census of the two text
modules shows **0 orphan bytes**. The two selector values are file measurements with the bytes
quoted, and the executable identity is our own hash of both roots

### TEXT-INDEX-003

The subtraction is byte-wide (the subtraction of 0x20 at `L07943`; the same subtraction at `L10047` and
`L11054`/`L11055`), and the result is widened with a mask of 0xff before it indexes (`L11056`,
`L11057`, `L11058`, `L11059`). The three accessors it reaches all subscript the frame-pointer
table with **no compare against the record count**: `R1250` (`vt+0x34`, the glyph blit) is
the load of the record table pointer at offset 0xc (`R1250`), the load of the glyph argument, and the indexed 4-byte-entry load at `L11060`, and
`R1787` (`vt+0x20`, width → frame `+0x0`) and `R0817` (`vt+0x24`, height → frame
`+0x4`) have the identical shape. So **a byte below `0x20` reads out of bounds**: `b − 0x20` wraps
to `0xE0..0xFF` = records **224..255**, past the last of the 224 (`SPR16A-FONT-015`), and the table
holds exactly `count` pointers (`SPR16A-RDR-017`) — the loaded pointer is whatever follows it, and
it is dereferenced. There is **no substitute glyph, no clamp and no skip**; the only byte the draw
loop special-cases is record **0** (space), which draws nothing and adds `GetHeight(0) >> 1`
(`L11061` tests the glyph for zero and branches to `L11062` on zero; the virtual call through slot offset 0x24 and the arithmetic shift right by 1 follow) before falling into the
shared advance. Since the loop is `strlen`-bounded a NUL never arrives, but **a newline or tab does
if a caller passes one** — so line splitting is the caller's obligation, not the text routine's

**Confidence.** **High** for the index rule and for the absence of a bound (six quoted instructions
across three accessors, all three read whole and each 13 bytes long, plus the two `SUB`/`AND` pairs)
/ **Medium** for the *consequence* of an out-of-range record: the load and dereference are read, but
no shipped string was found that reaches the draw routines carrying a control byte, so the fault is
predicted from the instructions rather than witnessed. Whether any caller splits lines before
drawing is EXP-0098's area and is not answered here

### TEXT-FIT-004

Domain side: over the RU root's text surfaces — 30 nodes, **1 952 high bytes** — every high byte
lies in `0x80..0xAF` or `0xE0..0xEF`, the two blocks `TEXT-CONV-001` moves, and **0 lie anywhere
else** (`0xB0..0xDF`: 0; `0xF0..0xFF`: 0 on `MAIN.RES` and `patch.res`, whose 1 895 bytes are the
localised text). Image side: the converter's image is the 64 cells `0xB0..0xDF ∪ 0xF0..0xFF`, and
those cells carry ink on **64/64** in `font1`, `font2`, `font4` and `font5`; in the RU root's
`font2` — the one node the RU release replaced (`SPR16A-FONT-022`) — the high-half ink is
**exactly** that image, `0` cells of ink outside it, while the EN `font2` has **35** (the CP437
accent records the RU build blanked). Closure: under the converter **1 952 / 1 952** RU high bytes
land on a record that has ink, on all four 224-record atlases — **100.00 %**. Under the identity
rule the same bytes score **41.39 %** on font1/font4/font5 and **2.77 %** on font2, whose 54 on-ink
hits are all residue from `world.res`, so the localised text alone scores **0 of 1 895** there: the
RU release's own smallest font would draw **nothing at all** for every Russian byte. Population and
its blind spot are stated in the probe: text nodes are `.txt`/`.ini`/`.lst`/extensionless payloads
plus the embedded string tables of `.reg` and `data.bin`; **a display string embedded in any other
node type is not counted**. ~~30 nodes, 1 952 high bytes~~ — **the figure and the population are
SUPERSEDED by `TEXT-FIT2-013`**, which measures 419 nodes and 87 293 high bytes on the same root and
reproduces the 100 % fit exactly. Both of this row's filters lean toward the answer: the node gate
requires ASCII majority, which a majority-Cyrillic file fails by construction and which admitted 39
of 419 RU text nodes, and the run filter counts a byte as a letter only when it already lies in the
two blocks. **The conclusion is unchanged and now rests on 46× the bytes**

**Confidence.** **High.** This is corpus evidence, which caps at Medium on its own — what lifts it
is that the two sides were measured independently and the fit is exact and two-sided: the code's
*image* (read from instructions, before the census ran) equals the atlas's *ink set*, and the
corpus's *alphabet* equals the code's *domain*, with zero exceptions on either. The rival — that
strings and atlases agreed all along and no converter is needed — is refuted by the same numbers at
0/1 895 on font2. The figures carried **High** when believed and were measured through a biased
population; see [`retracted.md`](retracted.md)

**Amended.** The figure and the population struck through above are superseded by `TEXT-FIT2-013`
(EXP-0103; [`retracted.md`](retracted.md), SUPERSEDED). The conclusion stands.

### TEXT-IN-005

the test at `L11063` (a byte below `0x80`) returns any ASCII byte **untouched** — this arm calls no CRT routine
at all — then `L11064` loads the selector global `[L06203]` and decrements it, and a non-zero result returns unchanged on any other
selector. On selector 1: `L11065` tests the byte against `0xC0..0xEF` and `L11066` adds 0xC0, and `L11067` tests it against `0xF0..0xFF` and
`L11068` adds 0xF0. Adding 0xC0 is
`− 0x40` and adding 0xF0 is `− 0x10` in byte arithmetic, so the map is `0xC0..0xEF → 0x80..0xAF`
and `0xF0..0xFF → 0xE0..0xEF` — exactly the inverse of the block layout the display side assumes,
from the encoding a Windows edit control hands over. **6 call sites, 6 distinct owners, 0 orphan**
(`EnumRefs callto:R1517`). This is the reason the RU root's `README.TXT` reads as CP1251 while
its data strings read as CP866 (`SPR16A-TXT-023` measured both and could not join them): they are
two different sides of the same boundary

**Confidence.** **High** for the map (every branch and both adds are quoted from an 18-instruction
routine read whole) and for the call-site count (instrument named, 0 orphan) / **Medium** for
calling it *the input path*: the six owners were enumerated but not read, so which surface each
serves — typed hero name, chat, a file read — is not established here

### TEXT-LOWER-006

`R1173` loads the selector global `[L06203]`, decrements it and jumps to `L11069` on zero, selecting the arm; **every other selector
falls through to the CRT `tolower`** at `R1174` (`L11070`), so the English build's folding is
the C library's and nothing else. On selector 1: `L11071` tests the byte against `0x80..0x8F` and `L11072` adds 0x20, which
folds `0x80..0x8F → 0xA0..0xAF`, and `L11073` tests it against `0x90..0x9F` and
`L11074` adds 0x50, which folds `0x90..0x9F → 0xE0..0xEF`; anything else
reaches the CRT call at `L11075`. Those are exactly CP866's two uppercase blocks onto its two
lowercase blocks — the same block geometry `TEXT-CONV-001` moves, which is what makes the three
routines one system rather than three coincidences. **3 call sites, 3 distinct owners, 0 orphan**
(`EnumRefs callto:R1173`); one owner, `R1852`, calls **both** this and `TEXT-IN-005`'s
routine

**Confidence.** **High** for the fold and the CRT fallthrough (both arms quoted; the fallthrough is
a `CALL` to a named address on two of the three exits) and for the call-site count (instrument
named, 0 orphan) / **Unknown** what the three callers do with it — no case-insensitive comparison
was traced to a surface. Note this fold is **not** the archive path fold: `RES-CASE-036`'s
`R1853` is a different routine reaching the CRT `tolower` directly, and it is not
selector-gated

### TEXT-DOM-010

`R0793` is 42 bytes read whole out of both roots' `rom.exe` by virtual address
(`evidence/converter-domain.txt`; the two dumps are identical and the probe checks its own
transcription against them). The first arm's image is `0xB0..0xDF`, and **nothing removes
`0xB0..0xDF` from the fall-through path**: the above-branch at `L07933` sends every byte above `0xAF` to
`L07934`, and the carry branch at `L07935` sends everything below `0xE0` straight to the plain return (popping 4 argument bytes) at
`L07936`. The same shape returns `0xF0..0xFF` unchanged via the above-branch at `L07937`, onto the second arm's
image. So under selector 1 the map has **image 192 of 256**, **64 output values with two preimages
each** — `0xB0` from `0x80` and `0xB0` … `0xDF` from `0xAF` and `0xDF` (48 pairs), `0xF0` from
`0xE0` and `0xF0` … `0xFF` from `0xEF` and `0xFF` (16 pairs) — and it is **not injective on
`0x80..0xFF`**. The routine has no third test and no default arm; the collision is structural, not a
data accident. There are 2^64 maximal one-to-one subsets of size 192, so **the code alone does not
name a domain**: two are natural, the source set `0x00..0xAF` u `0xE0..0xEF` and the map's own image
`0x00..0x7F` u `0xB0..0xDF` u `0xF0..0xFF`, and only the shipped text picks between them
(`TEXT-FIT2-013`)

**Confidence.** **High.** Every branch is a quoted instruction from one 42-byte routine read end to end and
verified byte-for-byte against the image, and the map was then enumerated over the
**whole** 0..255 range rather than sampled, for both selector values. This **refutes**
`TEXT-CONV-001`'s clause "the map is injective on `0x80..0xFF`", which carried High; that clause's
own stated reason — "the two moved blocks land on `0xB0..0xDF` and `0xF0..0xFF`, which no unmoved
byte occupies" — names its counterexample, since those two ranges *are* the unmoved bytes occupying
them. See [`retracted.md`](retracted.md)

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the routine read whole and the enumeration of all 256 inputs.

### TEXT-ALIAS-011

Under selector 1, byte `b` in `0xB0..0xDF` selects record `b − 0x20` = 144..191 — **the same
record** as byte `b − 0x30` — and a byte `b` in `0xF0..0xFF` selects record 208..223, the same as
`b − 0x10` (`evidence/conv-table.csv` gives the aliasing partner for all 256 values). Every one of
those records is **inside** a 224-record atlas, so unlike `TEXT-INDEX-003`'s sub-`0x20` case the
subscript does not even leave the frame table: the blit is well-formed and a real glyph appears.
`R0793` has two `RET`s and no default branch, and the three accessors subscript with no
compare — `L11076`, `L11077` and `L11060` are all loads from a base plus index times 4, each routine read
whole. Per `SPR16A-FONT-020` the records concerned hold Cyrillic, so the visible consequence is that
the RU build cannot show the 64 characters those source bytes name in their own page: each draws a
Russian letter instead

**Confidence.** **High** for the aliasing and for the absence of any error arm — the record
arithmetic is the byte-wide `SUB`/`AND` pair already published in `TEXT-INDEX-003`, re-read here,
and all three accessors were read end to end rather than decompiled / **Medium** for *which letter*
appears, which rests on `SPR16A-FONT-020`'s reading of the atlas rather than on anything measured
this round

### TEXT-SEL0-012

the selector compare with 1 at `L11078` and the unequal branch to `L07936` at `L11079` reach a bare return (popping 4 argument bytes) with the argument byte untouched, so
the returned byte is the argument. Enumerated over the whole range at selector 0: **0 bytes moved,
image 256, 0 collisions** (`evidence/converter-domain.txt`). Two consequences a consumer must carry.
First, the two selectors do not merely differ in *which* glyph a high byte draws — they differ in
whether the mapping is **information-preserving at all**, so a reimplementation cannot model the
pass as one table with a language parameter unless that table is allowed to be non-injective in one
column. Second, the reachable record set differs: at selector 0 all 224 records of a 224-record
atlas are selectable, at selector 1 only 160 (`TEXT-CAP-018`). The upper 24 bits of the returned
`EAX` are the selector's on this arm, and are clean only because the shipped selectors are 0 and 1;
every caller reads `AL`, so it does not matter, but a consumer returning a full word would inherit a
bug the original does not have

**Confidence.** **High.** Two quoted instructions and a bare `RET`, plus an exhaustive 256-value
enumeration at that selector. The alternative this rules out is the one a reader of `TEXT-CONV-001`
would form — that the converter is a code-page table applied always — and it is ruled out by the
`JNZ` target being the function's own exit

### TEXT-FIT2-013

Population, stated so it can be attacked: every node of every archive on the root whose
**extension** is `txt`/`ini`/`lst`/none and which passes a **code-page-neutral** gate (under 2 %
control bytes; it counts control bytes, never letters). RU: **419 nodes, 146 709 bytes, 87 293 bytes
at or above `0x80`, of which 0 lie in `0xB0..0xDF` and 0 in `0xF0..0xFF`** — 100.0000 % inside
`0x80..0xAF` u `0xE0..0xEF`. EN control, same probe: 413 nodes, 132 727 bytes, **one** high byte in
the entire corpus (`0xE5`). Widening to every NUL-terminated run in every non-sampled node adds only
`.alm` and `.bin` residue, and that residue is **root-invariant** — 1 002 bytes outside the set on
RU against 1 006 on EN, 111 against 111 — so it is binary the run heuristic mistakes for text, not
localised text. **Why `TEXT-FIT-004`'s 1 952 over 30 nodes does not reproduce:** its node gate
requires ASCII majority, which a single-byte Cyrillic file fails by construction, admitting **39 of
419** RU text nodes; and its run filter credits a byte as a letter only when it already lies in the
two blocks. Run over the same nodes in one pass, that filter reports 99.78 % fit where the neutral
one reports 98.75 %, and on EN 52.49 % against 26.99 % — it roughly doubles the apparent fit by
declining to look outside the blocks (`evidence/corpus-en.txt`, `evidence/corpus-ru.txt`)

**Confidence.** **High** for the count itself — it is exhaustive over a mechanically defined
population, the search for a counterexample was neutral over the whole high range by construction,
and zero were found / **Medium for the consequence** that the RU release never relies on a colliding
byte, and the cap is not negotiable: this is corpus evidence, and the *population* is a filter
choice that no reading of the engine forces. What would lift it is a decode of the nodes that carry
display strings, which this round did not do

### TEXT-CAP-018

The subscript is byte-wide (the subtraction of 0x20, then a mask of 0xff), so a font can address at most **256**
records; the shipped atlases provide **224**, and `font3` 64. Enumerated over all 256 inputs: at
selector 0 every one of the 224 records is selectable and 32 bytes (`0x00..0x1F`) read past the end;
at selector 1 only **160** are selectable — 96 from `0x20..0x7F`, 48 from the first arm's image
`0xB0..0xDF`, 16 from the second's `0xF0..0xFF` — and **64 records are unreachable dead weight**,
exactly the character codes `0x80..0xAF` and `0xE0..0xEF`. So a Russian string can name 160 distinct
glyphs, not 224, and the missing 64 are not missing art but unaddressable slots. Three separate
things would each have to change to lift it, and a consumer should know which: adding records past
224 needs only the atlas and its `.dat`, because the readers validate no frame header at all
(`SPR16A-RDR-017`); reaching records 224..255 needs the byte-wide subscript widened, which changes
code and not files; reaching the 64 dead records at selector 1 needs a third test inside the
converter, which changes the meaning of every shipped Russian byte and so **cannot** be done without
rewriting the text. That last one is the seam: the code-page pass is where language support is
bolted on, and it is not extensible in place

**Confidence.** **High.** The arithmetic is an exhaustive enumeration over all 256 values against
record counts taken from each shipped file's own trailer, with no free parameter, and the three
"what would have to change" clauses each name the instruction or the file that carries the limit.
What this does **not** establish is whether anything downstream — a save file, a network path, a
`.dat` consumer — assumes 224 rather than 160; no such sweep was run

## Text API, atlases and tilde markup

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-API-007 | The text API is four routines on one class, and all three that touch a string byte convert. | High / Medium | ● active | [EXP-0097](../experiments/EXP-0097-ru-text/) |
| TEXT-FONT3-008 | One shipped atlas cannot render Russian at all, and it is a structural fact rather than a gap in its art. | High / Medium | ● active | [EXP-0097](../experiments/EXP-0097-ru-text/) |
| TEXT-TILDE-009 | `~` is markup, not a character, and a consumer that measures text must know it. | High / Unknown | ● active (amended, partially retracted, superseded) | [EXP-0097](../experiments/EXP-0097-ru-text/), amended [EXP-0103](../experiments/EXP-0103-ru-text-domain/) |
| TEXT-FONT-015 | Every value the converter can produce reaches a record that has ink, on every 224-record atlas, on both roots — so "converts correctly, then draws nothing" does not happen. | High / Medium | ● active | [EXP-0103](../experiments/EXP-0103-ru-text-domain/) |
| TEXT-FONT2-016 | `font2` is the only atlas the roots do not share, and the RU build blanked its entire Latin high half — which is free under selector 1 and destroys text under selector 0. | High / Medium | ● active | [EXP-0103](../experiments/EXP-0103-ru-text-domain/) |
| TEXT-TILDE2-017 | The two byte loops do not test `~` at the same point: the measurer tests the raw byte, the draw tests the converted one. The conclusion survives; the published reason does not. | High | ● active | [EXP-0103](../experiments/EXP-0103-ru-text-domain/) |
| TEXT-079 | A lone `~` in the font1-3 draw underlines the next glyph and takes no pen advance: a line from x, that glyph's advance-table width long, one row below frame 0, in ramp entry 15. `~~` is one literal glyph; the font4 draw has no tilde arm. | High / Unknown | ● active (amended) | [EXP-0410](../experiments/EXP-0410-dialogue-layout/) |

### TEXT-API-007

The font object is 0x10 bytes — `+0x0` vtable `L11080`, `+0x4` the glyph sprite, `+0x8` the `.dat`
advance table, `+0xc` the letter spacing (`SPR16A-FONT-018`) — and its method table has 12 slots of
which `+0x14` is `R0767` (draw) and `+0x18` is a two-instruction getter. Beside the vtable
sit `R1854` (a second draw, taking a length rather than a flag word), `R0766` (measure
a string's width) and `R0727` (a wrap/layout pass that owns no byte loop of its own — it
calls the measurer five times and never indexes an atlas). The converter's callers are exactly the
first three: **5 call sites, 3 distinct owners, 0 orphan** (`EnumRefs callto:R0793` — `L07941`,
`L11081` in the measurer; `L07922`, `L10051` in the draw; `L10052` in the second draw). Four
font objects are constructed, all in `R1788`, from whole string literals
`graphics\font1\font1` … `graphics\font4\font4` (`L11082`, `L11083`, `L11084`, `L11085`)
with spacing `2`, into four globals: **font1 `[L03615]` 179 refs / 48 owners, font2
`[L02677]` 135 / 22, font3 `[L10053]` 4 / 4, font4 `[L06186]` 89 / 20**, all with 0
orphan hits

**Confidence.** **High** for the converter's call-site set *within the text module*: a `range:`
census of `L11086..L11087` and `L11088..L11089` reports **0 orphan bytes and 0
undisassembled bytes that are code** (17 and 68 bytes of padding), so no hidden routine sits between
these and the enumeration cannot have dropped one there / **Medium** for "every text path in the
image converts", and the blind spot is named and is real: the glyph blit is reached as `vt+0x34`, so
a caller that computed a subscript itself and dispatched virtually would appear in **no** `callto:`
sweep. None was found; none was ruled out / **Medium** for the per-font reference counts as a
measure of *surfaces* — they count references, and the owners were not read

### TEXT-FONT3-008

`font3.16` has **64** records, not 224 (`SPR16A-FONT-015`), so under `record = char − 0x20` it
covers characters `0x20..0x5F` only — no lowercase ASCII and **none** of the converter's image:
`0 of 64` of the cells `0xB0..0xDF ∪ 0xF0..0xFF` exist in it, on both roots. Its ink is narrower
still: **11 records** carry any, at characters `0x30..0x39` and `0x46` — the ten digits and one
letter — with `53 of 64` advances zero. It is constructed like the others and read from three sites
(`R1855`, `R1856`, `R1059`). So the area's question has no single answer: any
surface drawn with `font3` is numeric whatever the selector says, and a consumer must not treat the
four atlases as interchangeable

**Confidence.** **High** for the record count, the covered character range and the ink census (the
count is the file's own trailer under an already-closed walk, and the range follows from the index
rule with no free parameter; the ink figures are a decode of every record on both roots) /
**Medium** for which *surface* `font3` serves — its three readers were enumerated, not read

### TEXT-TILDE-009

~~Both byte loops test it, at the same point and in the same way, on the value **after**
conversion~~ — **SUPERSEDED by `TEXT-TILDE2-017`**: the draw tests the **converted** byte
(`L07938`, a compare of the converted byte with 0x5e, after the call at `L07922`), the measurer tests the **raw** one
(`L07939`, a compare of the byte with 0x7e, nine bytes *before* its call at `L07941`). The two agree on all 256
inputs anyway — nothing but `0x7e` converts to `0x7e` — so the rule below is unchanged, but a
consumer must not convert before testing in the measurer. The two addresses this row already gave
are correct; the sentence joining them was not: the compare at `L07938` (with 0x5e) in the draw and
the compare at `L07939` (with 0x7e) in the measurer (`0x5e` is `0x7e − 0x20`, the same char). **Doubled**, it is
the literal glyph: the draw takes the equality compare of the two bytes at `L11090` (equal jumps to `L11091`) into the ordinary path and
then skips its partner (`L11092` compares the next byte with the same value and, when equal, `L11093` increments the stack index at frame offset `+0x2c`), and the measurer does the same at `L11094`. **Single**, it
draws a **rule** and occupies no width: the draw calls `R0769` — a Bresenham line routine — with
the colour taken from `word ptr [arg+0x1e]` (`L11095`), from `(x, y + GetHeight(0))` to
`(x + dat[j], y + GetHeight(0))` (`L07707`…`L07708`), `j` the glyph index of the byte after
the `~` (`TEXT-079`), and then **jumps past the advance
block** (`L11096 JMP L11097`), so `x` does not move; the measurer's single-`~` arm likewise
reaches `L11098` without adding anything to its running total. The two routines therefore agree,
which is what makes this a rule rather than a quirk of one of them

**Confidence.** **High** (both arms of both routines are quoted, and the two agree — a consumer's
width calculation and its draw would desynchronise if either were read wrong) / **Unknown** what the
rule is *for*, and which shipped strings use it: the five dialogue families and string 77 hold no
`~` (`TEXT-079`), and no other text was searched. The "after conversion"
clause carried **High** and was wrong for the measurer; see [`retracted.md`](retracted.md)

**Amended.** The clause that both byte loops test `~` at the same point and after conversion is
superseded by `TEXT-TILDE2-017` (EXP-0103; [`retracted.md`](retracted.md), SUPERSEDED): the measurer
tests the raw byte. The markup rule stands.

A second correction (EXP-0410): the single-`~` sentence read `to (x + dat[0x5e], y + GetHeight(0))`,
and the Unknown read "the argument struct whose `+0x1e` supplies the colour was not identified" and
"no census of `~` in the shipped text was run". The line ends at `x + dat[j]`, `j` the recoded byte
after the `~`, and the colour word is entry 15 of the fifth argument, the ink ramp (`TEXT-079`). The
dialogue families and string 77 were counted: no `~`. The rule, the doubled case, the no-advance
jump and the measurer's arm stand.

### TEXT-FONT-015

Record counts taken from each file's own trailer under a walk that is exact: `font1` 224, `font2`
224, `font3` 64, `font4` 224, `font5` 224, identically on both roots, with 0 bytes of slack between
the last record and the trailer on `font3`, `font4` and `font5`. Decoding **every** record of every
sheet on both roots (`evidence/font-records-en.csv`, `evidence/font-records-ru.csv`, 960 rows per
root): of the 64 character codes `0xB0..0xDF` u `0xF0..0xFF` that are the converter's image, **64 of
64 carry ink** in `font1`, `font2`, `font4` and `font5` on **both** installs. Consequently, under
selector 1 the only byte in `0x20..0xFF` that selects an inkless record on those four atlases is
`0x20` itself — which the draw loop special-cases before it ever blits (`L11061`, a zero test with a branch to `L11062`). The 32 bytes `0x00..0x1F` still read past the last record, which is `TEXT-INDEX-003`
measured per font rather than predicted: records 224..255 against a count of 224. `font3` is the
exception and is already published (`TEXT-FONT3-008`): 64 records, 11 with ink, and 0 of the image's
64 cells exist in it at all

**Confidence.** **High** for the record counts and the ink census — the counts are each file's own
trailer under the reader's own predicate (`SPR16A-RDR-017`), the walk is exact, and the census is a
decode of every record on both roots rather than a sample / **Medium** for the decoder: the `.16`
and `.16a` grammars are this repo's published claims (`SPR16A-FONT-013`, `SPR16A-RLE-002`) re-run
here, not re-derived, so an error in them would move these figures. "Ink" is counted as any pixel
the decoder set, which is a decode property, not a rendering

### TEXT-FONT2-016

`font2.16` is 13 892 bytes on EN and 9 436 on RU (sha256 `c262119b…cb0c071b` against
`c5108777…ed66cdef`); `font1`, `font3`, `font4` and `font5` are byte-identical across the installs.
Both `font2` files declare 224 records and walk exactly. EN carries ink on **194** records, RU on
**159**; the 35-record difference lies **entirely** in character codes `0x80..0xAF`, and those are
precisely the records selector 1 can never select, because no byte converts into `0x80..0xAF`
(`TEXT-DOM-010`). So the RU release deleted exactly the art its own selector cannot reach, and lost
nothing. The consequence runs the other way and is a real trap for a consumer: under **selector 0**
the RU root's `font2` selects an inkless record for **65** byte values — `0x20` plus the whole of
`0x80..0xAF` and `0xE0..0xEF` — against 30 for the EN file. A build that ships RU data with the EN
selector, or that omits the selector entirely, loses text on that font and only on that font,
silently and with no fault

**Confidence.** **High** for the counts and for the localisation of the difference: two files, both
walked exactly, every record decoded on both roots, and the blanked set intersected against the
converter's reachable set by enumeration rather than by inspection / **Medium** for the selector-0
consequence, which is predicted from the index rule and the ink census and was not witnessed
running. This overturns nothing in `SPR16A-FONT-022`; it adds *which* records and *why* it cost the
RU build nothing

### TEXT-TILDE2-017

In the measurer `R0766` the test is the compare at `L07939` with 0x7e, where the tested byte was loaded three bytes
earlier by `L07940` (a load from the string at the index) — the string byte — and the call to `R0793` does not run
until `L07941`, **nine bytes later**, after the branch has already been taken. In the draw
`R0767` the test is the compare at `L07938` with 0x5e on the converted byte, which is `L07942` (a copy of the result) and
`L07943` (the subtraction of 0x20) applied to the result of the call to `R0793` at `L07922`. `TEXT-TILDE-009` says
both test the converted value "at the same point and in the same way"; they do not. The two
nonetheless agree on all 256 inputs, and the reason is `TEXT-DOM-010`: `conv` is the identity below
`0x80` and sends everything at or above it to `0xB0` or higher, so `conv(b)` equals `0x7e` if and
only if `b` equals `0x7e`. The rule `TEXT-TILDE-009` published is therefore correct and stays; what
changes is where a consumer must put the test. A reimplementation following that row's description
literally will convert before testing in the measurer — harmless today, and it stops being harmless
the moment the converter is touched, which is what `TEXT-CAP-018` is about

**Confidence.** **High.** Four instruction addresses, all inside routines this experiment dumped and
decoded from both installs, and the agreement is proved by the enumeration rather than assumed. The
rival — that the addresses are one routine read twice, or that a second `CMP` exists after the
`CALL` — is killed by the measurer's own listing, in which the only `CMP` against `0x7e` before
`L11094` is the one at `L07939`
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

### TEXT-079

- Each loop step of `R0767` recodes the byte at `i` and the byte at `i + 1`
  (`R0793`) and subtracts 0x20 from both, so `~` becomes 0x5e. The tilde arm
  (`L07938`..`L11096`) runs when byte `i` is 0x5e while byte `i + 1` is not (the equality compare of the two bytes at `L11090`). When both are 0x5e the ordinary glyph path draws one `~` glyph and the loop
  skips the partner (`L11092`..`L11093`): the doubled case of `TEXT-TILDE-009`.
- The arm calls the line routine `R0769(x1, y1, x2, y2, colour)`, which plots both
  endpoints, with
  - x1 = x, the pen position;
  - x2 = x + `dat[j]`, where `j` is the recoded index of byte `i + 1` (the stack slot written
    at `L07709` and read at `L07710`) and `dat` is the font's advance table, without the
    letter spacing;
  - y1 = y2 = y + `vt+0x24(0)`, the row below frame 0's height, which is 15 in font1
    (`TEXT-078`);
  - colour = the 16-bit word at `ramp + 0x1e` (`L11095`): entry 15 of the fifth argument,
    the top level of the ramp that inks the text.
- The arm then jumps past the advance block (`L11096 JMP L11097`), so the pen stays at x
  and the next step draws the next glyph there. The line is `dat[j] + 1` pixels long and lies
  under that glyph.
- Through the wrapper `R0571` both calls draw the line, the first `d` pixels right and
  down in the shadow ramp's entry 15 (`TEXT-078`).
- A tilde in the last byte of a string reads its partner from the terminating NUL, index 0xe0
  after the recode, which is one dword past the end of font1's 224-entry table
  (`evidence/metrics.tsv`). The line length then depends on what follows the table in memory.
- The font4 draw `R1854` (`TEXT-067`) has no tilde arm. Its loop recodes each byte,
  subtracts 0x20 and either draws the glyph or advances for a space, so it draws `~` as glyph
  0x5e and advances by that entry, while the measurer skips a lone `~` (`TEXT-TILDE2-017`). A
  font4 string that holds a tilde is measured narrower than it is drawn. No font4 string was
  searched for one.
- Census: the five dialogue families of both roots contain no `~` byte (`DLG-LINE-038`), and
  the button label, string 77, contains none (`DLG-BUTTON-039`). No other text was searched.

**Confidence.** High for the arm's operands and the doubled case: `R0767` and
`R0769` are read whole and each operand is traced to its stack slot, which settles the
extent as the next glyph's advance and not the tilde glyph's own entry, 0x5e. High for the
missing arm in `R1854`, read whole, which holds no compare against 0x5e.

**Unknown.** The read past the end of the advance table for a final tilde, what lies after the
table, and whether any shipped string outside the searched population reaches the arm.

**Amended.** TEXT-MAPCORP-119 extends the searched stored-field population to the 72 installed map headers. Five tilde bytes per root end their measured slot spans; no map name or description contains one. No new slot-to-draw route is established.

## Draw routines

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-065 | `DrawText`'s font4 (`.16a`-class) callee unconditionally null-dereferences the argument `DrawText` passes as a literal zero, so `DrawText` cannot draw font4 text; only font1-3 (`.16`-class) pass through it. | High | ● active | [EXP-0399](../experiments/EXP-0399-text-presentation/EXP-0399.md) |
| TEXT-066 | Font4's constructor builds its `.16a` sprite and its own shading table once, at font-load time — not per `DrawText` call. | High | ● active | [EXP-0399](../experiments/EXP-0399-text-presentation/EXP-0399.md) |
| TEXT-067 | The second draw routine's vtable slot is a bare no-op for font1-3 (`.16`-class) and the published alpha compositor for font4 (`.16a`-class), which makes it the confirmed font4 draw path. | High | ● active | [EXP-0399](../experiments/EXP-0399-text-presentation/EXP-0399.md) |
| TEXT-068 | Neither text draw routine issues an outline/shadow/second-offset pass around a glyph; the tilde markup case is a substitute pixel-producing call, not an additional one. | High | ● active | [EXP-0399](../experiments/EXP-0399-text-presentation/EXP-0399.md) |
| TEXT-069 | No surviving claim in the corpus asserts anti-aliasing, supersampling or sub-pixel filtering anywhere in the sprite/text pixel path, and neither text draw routine's own body contains filtering logic. | Medium | ● active | [EXP-0399](../experiments/EXP-0399-text-presentation/EXP-0399.md) |
| TEXT-070 | Colour reaches a font4 pixel through a table-pointer selector, not a level shift: the shift-left-by-9 level addressing belongs to `R1547`, not to font4's real receiver `R1785`. | High / Medium / Unknown | ● active | [EXP-0399](../experiments/EXP-0399-text-presentation/EXP-0399.md) |
| TEXT-071 | `R1547` unconditionally dereferences the argument `DrawText` supplies as a literal zero, on both branches, before any pixel work: a null-pointer-plus-8 fault, not a benign argument miscount. | High / Unknown | ● active | [EXP-0399](../experiments/EXP-0399-text-presentation/EXP-0399.md) |
| TEXT-078 | The font's two draw routines read flag values 1, 2, 4 and 8 as anchors: 1 and 2 move x left by the string's width and by half of it, 4 and 8 move y up by frame 0's width, not its height, and by half of it. | High / Unknown | ● active | [EXP-0410](../experiments/EXP-0410-dialogue-layout/) |

### TEXT-065

`DrawText`'s glyph-draw call is a polymorphic vtable call, but its font4 (`.16a`-class) callee
unconditionally null-dereferences the exact argument `DrawText` passes as a literal zero, before any
pixel work — `DrawText` cannot be the routine that draws font4 text; only font1-3 (`.16`-class) can
pass through it without crashing.

`R0767` at `L11099` issues the virtual call through slot offset 0x34 after pushing exactly five stack
dwords, the first one pushed (which becomes the callee's own arg5) a literal 0 pushed at
`L11100`. For font1-3 (`.16`-class, vtable `L10048`) this resolves to
`R1250`→`R1251`, the already-published opaque byte blitter (`SPR16A-FONT-013`,
`SPR16A-072`); `R1250`'s full body never reads its own arg5 at all (only arg1/this, arg3 and
arg4 feed the six values it forwards to `R1251`) — the constant `DrawText` pushes there is
simply inert for this class. Font4 alone is a `.16a`-class object (vtable `L07521`, confirmed
directly: its constructor `R1790` calls `R1771` at `L11101`, which sets the
sprite's own vptr to `L07521`), so the same instruction would instead resolve to `R1547`
— but `R1547` dereferences arg5 unconditionally on both of its branches (the load of the argument at frame offset 0x18
then the load of its field at offset 0x8 at `L11102`/`L11103` and `L11104`/`L11105`) before any
pixel-producing work, reading it as a shadeObj pointer (`TERR-LIGHT-059`'s own name for this
argument, in its ordinary, working caller). Because `DrawText` supplies arg5 as the constant `0`,
this dereference reads `[0x00000008]` on every call — an access violation under ordinary Win32
memory protection (the low 64KB is never mapped), unconditionally, on both branches, before a single
pixel is touched. `DrawText` therefore cannot be the routine that draws font4 glyphs in working
shipped code: the two draw routines split by sprite class, not merely by convention — `DrawText`
draws `.16`-class fonts (font1-3) only, and font4 is drawn, where it is drawn at all, through the
second draw routine instead (`R1854`, `TEXT-067`)

**Confidence.** **High.** Both halves of the crash argument are direct instruction reads (the
constant push, and the unconditional dereference on both of `R1547`'s branches,
`evidence/d-text.txt`/`evidence/d-R1547.txt`), and the consequence follows from ordinary Win32
memory protection, not a probabilistic model. This experiment did not observe a crash at runtime —
no game state was run — but a deterministic access violation on every call needs only the two reads
above to state, not a runtime witness. `TEXT-071` documents the argument-count asymmetry this same
reading also shows; this row states its practical consequence

### TEXT-066

`R1790`, the function `SPR16A-FONT-018` already names as font4's sole construction site,
calls `R1771` (the `.16a` constructor) at `L11101`, then at `L10035` calls
`R0919` with `(count=0x10, mode=4, tint=0)` — `BuildShade(16,4,0)`, the exact signature
`PAL-MODE4-010`/`SPR16A-PIX-011` already read as the `.16a` shading-LUT construction arm (no
day/night tint reference on this arm). Font1-3's construction site (`R1789`) reaches neither
call; those fonts' sprite objects carry a NULL palette pointer (`SPR16A-FONT-013`)

**Confidence.** **High** for the instruction read: both calls and their literal pushed arguments are
quoted in `evidence/d-L10035-owner.txt`. The interpretation of mode 4/tint 0 as "the `.16a` arm" is
inherited from `PAL-MODE4-010`

### TEXT-067

The second draw routine's class split is now settled at both ends: font1-3 (`.16`-class) reach a
bare no-op through this routine's vtable slot — it draws literally nothing for those fonts — while
font4 (`.16a`-class) reaches the published alpha compositor, argument-count-consistent, and (per
`TEXT-065`) is this experiment's confirmed font4 draw path, not merely its best candidate.

`R1854`'s glyph write is the virtual call through slot offset 0x18 (vt+0x18), not `+0x34`, after pushing
exactly five stack dwords (the same shape as `DrawText`'s own call). For the `.16` class this slot
is `R1857`, whose entire disassembled body (read for this correction,
`evidence/d-R1857.txt`) is one instruction at `R1857`, a return popping 0x14 argument bytes — a bare return popping its five
stack args and doing nothing else; font1-3 draw no pixels at all through this routine. For the
`.16a` class the same slot is `R1785`, which `SPR16A-078` (promoted) already reads selecting
`R1518` (forward) or `R1784` (reversed) — the exact compositor `SPR16A-ALPHA-025`
names for the `.16a` alpha blend; its own body (already disassembled and committed by `EXP-0356`,
`experiments/EXP-0356-sprite-decoder-traces/evidence/receivers.txt`, read here, not regenerated)
ends with a return popping 0x14 argument bytes on both branches, popping exactly the five dwords `R1854` pushes. Given
`TEXT-065`'s finding that `DrawText`'s font4 dispatch faults unconditionally, this routine is no
longer merely argument-count-consistent among two candidates — it is the only one of the two draw
routines that can produce font4 pixels in working code

**Confidence.** **High** for both halves. The `.16` half is now a direct, complete disassembly of
the entire callee body (one instruction), not an absence/Unknown. The `.16a` half inherits
`SPR16A-078`'s own instruction read, this experiment's own read of `R1854`'s dispatch
instruction, and the cross-check of the 0x14-byte return from `EXP-0356`'s already-committed evidence

### TEXT-068

Full bodies of `R0767` and `R1854` (`evidence/d-text.txt`) show exactly one
pixel-producing call per ordinary per-character loop iteration, one destination coordinate pair per
call. The tilde branch is a different call in the same slot, not a second call alongside it: for a
single `~`, the draw routine's per-character glyph call is replaced by one call to `R0769` (a
Bresenham line routine, already published — `TEXT-TILDE-009`), drawing a horizontal rule instead of
a glyph, and the advance step is skipped for that character — still exactly one pixel-producing call
per character, never two. A caller wanting a drop-shadow effect needs two separate `DrawText` calls
at different colours/offsets; neither draw routine provides a second pass on top of its own single
call, ordinary or tilde

**Confidence.** **High** — a full read of both routines' complete bodies settles a structural
absence rather than bounding a search, and `TEXT-TILDE-009` already reads the tilde branch as
instead-of, not in-addition-to (it jumps past the advance block rather than falling through to it)

### TEXT-069

Searched: `supersampl` (0 rows), `anti-alias` (one claim ID, listed twice — once in its ledger, once
in `retracted.md`, as every retracted row is), `sub-pixel` (the same claim). The one directly
on-point claim, `SPR16A-PIX-009` ("the low byte is only anti-alias/sub-pixel coverage"), is
retracted; its own overturn argues for the destination-blend model `TEXT-065` also relies on, not a
coverage/AA model. What can look like smoothing is (a) the pre-graded intensity levels already baked
into the `.16` atlas at author time (`SPR16A-FONT-013`), and (b) font4's destination blend
(`TEXT-065`), a general sprite-compositing mechanism reused for text, not a text-specific AA
algorithm

**Confidence.** **Medium** — the absence is bounded to the three search terms named and the two draw
routines' own bodies read in full, not a whole-image search for every possible filtering
implementation

### TEXT-070

Colour/shading reaches a font4 pixel through a table-pointer selector, not a level shift — the
shift-left-by-9 level addressing this experiment previously attributed to font4's draw-time argument
belongs to `R1547`, which `TEXT-065` now shows is not font4's actual draw path; font4's real
receiver (`R1785`) uses a different mechanism entirely.

Font1-3: unchanged — a caller-selected 16-entry ramp from a small fixed set (thirteen ramps,
`SPR16A-FONT-013`), built by `R0572` — whose only static caller image-wide is `R1242`
(`evidence/callers.txt`), not either draw routine or the font constructor, so ramp construction is a
subsystem separate from drawing. Font4, drawn via `R1854`→`R1785` (`TEXT-067`): its
own fourth argument is a table-pointer override — a zero test, a branch on zero and a copy takes the
caller-supplied pointer if it is non-zero, otherwise (the zero-branch target) a load of `+0x1c` falls
back to a pointer stored on the sprite object itself, `this+0x1c`. There is no `SHL` or comparable
shift anywhere in `R1785`'s body — the level-shaped, bit-shifted table-row addressing this
experiment previously described belongs to `R1547`, a function `TEXT-065` now shows
`DrawText` cannot safely reach for a font4 object, and no known caller in this experiment's evidence
reaches it with a font object either (its established caller is `TERR-LIGHT-059`'s ordinary
lit-sprite path, unrelated to text) — so that level-shift description does not describe font4's
actual draw-time colour mechanism. What `this+0x1c` holds is not established here: it is a distinct
field from the `this+0x14` shading table `R0919`/`TEXT-066` builds (the address of `+0x14` taken in
`R0919`, not `+0x1c`) — whether font4's default draw-time table is the `BuildShade` output or
a different field is Unknown. No claim in the corpus describes a distinct low-resolution text/UI
plane later stretched, and neither draw routine nor `R1250`/`R1785` computes a second
scale factor for x/y before handing coordinates onward — text composes directly into the
framebuffer's own channel-mask format, dispatch-layer stride only

**Confidence.** **High** for the ramp-vs-table-pointer split, the sole-caller census, and
`R1785`'s own argument-4 mechanism (each a direct, complete disassembly read). Explicit
**Unknown**, newly scoped: what `this+0x1c` holds and whether it derives from `BuildShade`'s
`this+0x14` output. **Medium** retained for "no separate scaling stage" (the pixel writers
themselves were only partly read)

### TEXT-071

The argument-count mismatch this experiment first found between `DrawText`'s font4 dispatch and its
resolved callee is not a benign miscount: `R1547` unconditionally dereferences the exact
argument `DrawText` supplies as a literal zero, on both of its branches, before any pixel work — an
unconditional null-pointer-plus-8 fault, not merely a stack-argument-count anomaly.

`DrawText` (`R0767`) pushes exactly five stack dwords before the virtual call through slot offset 0x34 at
`L11099`, the first pushed (its own arg5) a literal `0` (`L11100`). For font1-3 the resolved
callee `R1250` never reads arg5 at all — harmless. For font4 the resolved callee
`R1547` reads arg5 as a shadeObj pointer and dereferences `arg5+8` unconditionally on both
branches (`L11102`/`L11103`, `L11104`/`L11105`) before any pixel-producing work —
with arg5 forced to `0` by `DrawText`, this reads `[0x00000008]`, an access violation under ordinary
Win32 memory protection, on every call, both branches. The second draw routine `R1854` also
pushes exactly five stack dwords before the virtual call through slot offset 0x18 at `L11106`; for font4 the
resolved callee `R1785` (already disassembled and committed by `EXP-0356`) ends with a return popping 0x14 argument bytes on
both branches, popping exactly the five pushed, and its own fourth argument is tested for zero
before use (a zero test and branch) rather than dereferenced unconditionally like `R1547`'s arg5
— safe against the same kind of caller-supplied zero. So `DrawText`'s font4 dispatch is not merely
argument-count-inconsistent, it is a deterministic fault, while the second draw routine's font4
dispatch is both argument-count-consistent and unconditional-dereference-free. This experiment now
states positively that `DrawText` draws `.16`-class fonts only and `R1854` draws the
`.16a`-class font (font4); the open question narrows from "which of the two routines draws font4" to
"which callers/screens invoke `R1854` with font4 active" — no caller-side census of
`R1854` was run

**Confidence.** **High** for the argument-5 dereference and its consequence, and for the resolved
routine split (`DrawText` draws `.16` only, `R1854` draws `.16a` only) — each rests on direct
instruction reads cross-checked against Win32 memory-protection semantics, not a probabilistic
count. Explicit **Unknown**, narrowed: which callers/screens invoke `R1854` with font4 active
— that needs a caller-side census this experiment did not run

### TEXT-078

- `R0767`, the draw slot `vt+0x14` (`TEXT-API-007`), takes x, y, the string, a flag word
  and a ramp (a return popping 0x14 argument bytes). It tests the flag byte at `L06509`, `L11107`, `L11108` and
  `L11109`, one value each, and reads no other bit. The second draw `R1854`
  (`TEXT-067`) repeats the four tests at `L11110`, `L11111`, `L11112` and `L11113` with
  the same operations.
- The tests are independent, so the effects add.

| Flag value | Effect on the origin |
|---|---|
| 1 | x = x - width of the string (`R0766`) |
| 2 | x = x - (width >> 1) |
| 4 | y = y - `vt+0x20(0)` of the glyph sprite |
| 8 | y = y - (`vt+0x20(0)` >> 1) |

- Slot `+0x20` of both sprite class tables, `L10048` (font1-3) and `L07521` (font4),
  read as raw dwords, is `R1787`. It returns the first dword of frame 0's record, its
  width. Slot `+0x24` is `R0817`, which returns the second dword, its height.
  `R0767` uses the height getter for the advance of a space (half of it) and for the
  underline row (`TEXT-079`), so the two vertical anchors take the width where the height would
  be expected.
- Font1 frame 0 measures 16 wide and 15 high on both roots (`evidence/metrics.tsv`). Value 4
  subtracts 16 and value 8 subtracts 8; the height would give 15 and 7.
- Value 10, the anchor of the dialogue button label (`DLG-BUTTON-039`), centres the string on x
  by its measured width and puts the top of a font1 string's cell at y - 8, so the cell spans
  rows y - 8 to y + 6.
- `R0571(x, y, string, anchor, ramp, d)` calls the font's draw slot twice with the same
  anchor: at (x + d, y + d) with the shadow ramp that the font's slot `+0x18` returns
  (`R1278`, `L03613`), then at (x, y) with `ramp`. Each call applies the anchors
  itself, so the shadow keeps the ink's alignment. `TEXT-068` stands: the offset pass is the
  caller's second call, not a pass inside the routine.

**Confidence.** High. Both routines are read whole, each test and both getters are named
instructions, and the class-table slots are raw dwords. The font1 frame 0 size is a decode of
`font1.16` on both roots.

**Unknown.** Which callers pass which flag values was not enumerated; the dialogue's own values,
0 for the text lines (`DLG-LINE-038`) and 10 for the button label, are the only ones established
here.

## Root corpora

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-ROOT-014 | On the text path the two installs are not variants of one corpus — they are two corpora, and the executable is not the difference. | High / Medium | ● active | [EXP-0103](../experiments/EXP-0103-ru-text-domain/) |
| TEXT-ITEMNAME-019 | Item names are a text corpus like any other, and `TEXT-ROOT-014`'s finding holds on them exactly: the two roots ship two item-name corpora and one key file. | High | ● active | **[EXP-0142](../experiments/EXP-0142-item-names/)** |
| TEXT-PATTERN-020 | The Russian root ships two nodes that look exactly like a name-composition table, and `rom.exe` names neither, so the composition model they support cannot be the live one. | High / Medium | ● active | **[EXP-0142](../experiments/EXP-0142-item-names/)** |
| TEXT-BATTLEROOT-063 | An owner-supplied pre-release root's battle-event corpus is confined to three missions; where it shares a scene, speakers differ only by same-length substitution, while EN and RU differ in all three ways. | High / Medium | ● active | [EXP-0393](../experiments/EXP-0393-inn-text-closure/EXP-0393.md); extends TEXT-ROOT-014 |

### TEXT-ROOT-014

`rom.exe` is byte-identical, sha256
`942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` on both, verified here by hashing
both files rather than taken from `TEXT-LANG-002`. Over the union of nodes with a text extension —
**no heuristic in this measurement at all**, membership is the extension and the verdict is a
payload SHA-256 — there are **437** nodes: **422 differ in bytes, 12 exist only on RU, 1 only on EN,
and 2 are identical.** The two identical ones are `main.res/text/cutpaths.txt` and
`main.res/text/heropicture.txt`, both configuration lists rather than prose; the EN-only one is
`graphics.res/version.txt`. The 12 RU-only nodes are three `text/battle/mNNN/eventNN.txt`, seven
`text/inn/npc/npc*.txt`, `text/material.txt` and `text/pattern.txt`. Over **all** nodes: 3 151
identical, 898 differing, 18 EN-only, 14 RU-only. This is the text-path counterpart of `AI-ROOT-049`
and it is a stronger result in the same direction: where the map path differed in a few files, the
text path shares essentially nothing. A consumer cannot treat one root's text as a translation of
the other's, and cannot key a mission's text off a node list taken from either root alone

**Confidence.** **High** for every count: the node sets come from the container walk already closed
in `claims/res.md`, membership is by extension, and every verdict is a SHA-256 of the payload on
each root (`evidence/diff-nodes.csv` carries both hashes for all 932 rows) / **Medium** for "reaches
something a player sees": the RU-only nodes sit under `text/battle/` and `text/inn/npc/` beside
nodes that plainly do, but no reader was traced to any of them this round

### TEXT-ITEMNAME-019

`main.res:text/itemname.txt` is 7 703 bytes and 416 lines on the EN root and 9 582 bytes and 416
lines on the RU root, and **0 of the 416 lines are identical** while `text/itemname.bin`, the 416
`u16` keys that pair them, is **byte-identical** (sha256
`adb09ccc7a210ead12812901f847e299747138030cdd085addb1a1895a7c1e24`). The RU corpus carries 8 035
high bytes over its 416 lines and the EN corpus **0**; the longest RU line is 44 bytes against 29
EN. Every one of those high bytes therefore reaches the screen through `TEXT-CONV-001`'s converter
under selector 1, which `TEXT-LANG-002` derives from `main\id` and not from the executable, and
`TEXT-CAP-018`'s 160-of-224 ceiling applies to item names unchanged. The store the display actually
reads is `ITEM-DISPNAME-036`'s map; `world.res:data/data.bin`'s own item row names are **identical**
on the two roots and are not the localisation seam (`DAT-ITEMNAME-010`)

**Confidence.** High: two node payloads compared byte for byte on both roots and a line-by-line
comparison of a complete 416-line corpus; the onward clause about the converter is inherited from
the TEXT ledger rather than re-derived here

### TEXT-PATTERN-020

`MAIN.RES` carries `text/pattern.txt` (14 144 B) and `text/material.txt` (143 B) which the EN
`main.res` does not. `pattern.txt` is an `English=English` table whose left column is the
composed-name form (`Bronze Plate Bracers=Bronze Plate Bracers`) and `material.txt` is the 15-line
English material list with `Wood` written `Wooden`, which is the very substitution the Armor and
Shield constructors' `R1858` performs. Together they are a complete composition worksheet.
The refutation is a **raw byte scan of the whole image**, not an xref sweep: the byte strings
`pattern.txt` and `material.txt` occur **nowhere** in `rom.exe`, which is byte-identical on the two
roots, so no build of the shipped executable can open either. They are localisation tooling left in
the archive

**Confidence.** High for the absence, the instrument being a raw scan of the whole file for the
literal rather than any sweep that can be blind to orphan code, a vtable or a static initialiser /
Medium for `pattern.txt` being a worksheet rather than data for some other consumer: nothing was
found that reads it, which is not the same as establishing what it was for

### TEXT-BATTLEROOT-063

A fourth, owner-supplied pre-release data root's battle-event corpus is not a subset of EN's or RU's
shape — it is confined to three missions end to end — and where a scene is shared with that root its
speaker assignment always differs by same-length substitution, never by reorder or length change; EN
and RU disagree with each other in all three ways.

Reproducing `TEXT-ROOT-014` from an independent registry+resource walk: EN 225, RU 228, RU-only
exactly `m100/event09`, `m130/event07`, `m150/event10` (matching that row's published count, now
named). The pre-release root's 23 files sit entirely inside missions 41, 51 and 91; every other
mission's battle events (all 225/228 of them) are absent from it, and three of its own 23
(`m41/event10`, `m41/event11`, `m41/event12`) exist on neither preserved install. Of 231 total rows
in the three-root union, 18 show a different `<npc=..>` tag sequence between roots that both ship
the file. Split by which roots are being compared: the 5 rows where the pre-release root disagrees
with EN or RU are all same-length substitutions, never a reorder or a length change (e.g.
`m91/event05`: EN/RU `25,23,21`, pre-release `21,22,21`). The remaining 13 rows are EN-vs-RU
disagreements, where the pre-release root ships nothing to compare, and there all three kinds occur:
3 are pure reorders of the same speaker multiset (e.g. `m10/event02`: EN `51,51,21`, RU `21,51,51`),
5 are same-length substitutions (e.g. `m131/event10`: EN `62,62,62,21,62` vs. RU `74,74,74,21,74`),
and 5 are outright length changes — RU's own sequence has a different element count from EN's, not
merely a different order or value (e.g. `m101/event06`: EN 1 element `21`, RU 2 elements `44,21`;
`m90/event06`: EN 3 elements, RU 4; `m70/event02`: EN 12 elements, RU 14; `m100/event05`: EN 10, RU
9 — the sole case in either direction where EN is longer)

**Confidence.** High for the file-set counts and the RU-only three-file reproduction of
`TEXT-ROOT-014` (both are closed-population node censuses) / High for the
same-length-substitution-only pattern on the pre-release comparisons and for the
reorder/substitution/length-change split on the EN-vs-RU comparisons — this is the `<npc=..>` markup
itself (`DLG-MARKUP-007`'s own vocabulary), directly parsed, not inferred, and the classification
(reorder = same multiset; substitution = same length, different multiset; length change = different
element count) is a mechanical comparison, not a reading / **Medium** for what a substituted,
reordered or lengthened speaker sequence means in play: no scene was traced to a consumer, only its
markup was compared

## String tables

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-STRTAB-023 | Sixteen text files are loaded into one shared line-pointer array, in a fixed order, and that order *is* the index space. | High | ● active (partially retracted) | [EXP-0143](../experiments/EXP-0143-actor-names/), amended [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |
| TEXT-NAMETAB-026 | Which of the sixteen tables localise, measured line by line on both roots — and the answer is *almost all of them*, with the exceptions naming themselves. | High / Medium | ● active (amended) | [EXP-0143](../experiments/EXP-0143-actor-names/), amended [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |
| TEXT-STRTAB-030 | `R1773(this,id)` is a two-field array-index accessor that returns an address, not a Win32 `STRINGTABLE` lookup, and no STRINGTABLE resource is read on the tip popup's caption path. | High | ● active | [EXP-0198](../experiments/EXP-0198-tip-popup-presentation/) |
| TEXT-STRTAB-031 | A caller census of the index accessor corroborates `TEXT-STRTAB-023`'s one-shared-array reading; a 2-site gap between two scan instruments resolves to two further thiscall thunks on the same object. | Medium | ● active | [EXP-0198](../experiments/EXP-0198-tip-popup-presentation/) |
| TEXT-UI-032 | The sixteen table paths and bases are shared, but the complete line-array length is root-specific: EN 1,568, RU 1,527. | High | ● active | [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |
| TEXT-UI-033 | The selected global and local string accessors have no unclassified static consumer or stored callback in the owned image. | Medium | ● active | [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |

### TEXT-STRTAB-023

`R0661(this, node)` reads the node's whole payload into one heap buffer, then walks it: it
appends the current line's start pointer to a growing pointer array at **`[L04369]`** (count
`[L11114]`, capacity `[L11115]`, grow-by `[L11116]`, doubling through
`R0747`/`R0525`), scans forward to the next `CR`, overwrites that byte with a NUL **in
place**, and advances the cursor by **2**; the loop ends when the cursor passes the buffer end, and
the table object keeps how many lines it added at `+0x08` and the index it started at at `+0x0c`.
Nothing validates a line, nothing counts them in advance, and no code-page pass runs at load — the
bytes are used exactly as shipped. `EnumRefs callto:R0661` returns **16 hits / 2 owners / 0
orphan**: fifteen consecutive calls in `R0326` at `L11117`…`L11118` and one in
`R1551` at `L11119`, each with its own `this` and its own path literal, read off the `PUSH`
of every site — in order, `main\text\` `main.txt`, `heropicture.txt`, `stats.txt`, `spells.txt`,
`spell.txt`, `dialogs.txt`, `unitname.txt`, `building.txt`, `itemname.txt`, `sites.txt`,
`npcnames.txt`, `cutscene.txt`, `cutpaths.txt`, `tunes.txt`, then `patch.res::patch.txt`, then
`main\text\credits.txt`. Two indexing styles coexist and a consumer must not confuse them:
`R0668(table, i)` adds the table's own `+0x0c` base, so a table's lines are numbered **from 0
within that table**; a direct load of the global `[L04369]` and of its entry `4·k` uses the **global**
subscript, and `main.txt` is loaded first so its own line numbers are the global ones. Measured
separately on both roots, the bases run `main.txt` 0, `heropicture` 274, `stats` 300, `spells` 350,
`spell` 374, `dialogs` 402, `unitname` 568, `building` 649, `itemname` 715, `sites` 1131, `npcnames`
1150, `cutscene` 1245, `cutpaths` 1259, `tunes` 1273, `patch` 1294, `credits` 1361. ~~The sixteen
files hold 1,568 lines on both roots.~~ **EXP-0228 refutes that total alone:** `credits.txt` has 207
EN lines and 166 RU lines, so the arrays hold **1,568 EN / 1,527 RU**; every earlier table count and
base stands (`TEXT-UI-032`). Three limits a consumer inherits: a file **must** end every line with
`CR` and the byte after it is skipped whatever it is (the scan has no end check, so an unterminated
last line runs off the buffer); the index space is **positional**, so inserting a line renumbers
everything after it *in every later file*; and no reader bounds-checks a subscript

**Confidence.** **High.** The loader is one routine read whole, the call-site count names its
instrument with 0 orphan, every path literal is read off its own `PUSH`, and the load order fixes
each root's bases arithmetically from its own line counts. The old equal-total clause was High and
wrong; it is recorded in [`retracted.md`](retracted.md). `main.txt` at 0 remains a read of the call
order

**Amended.** EXP-0228 refutes the both-root total of 1,568 lines alone (`TEXT-UI-032`;
[`retracted.md`](retracted.md), REFUTED). The loader, the file order, the bases, the array structure
and the two index forms stand.

### TEXT-NAMETAB-026

Per file, lines that are byte-identical `en` to `ru` (`evidence/string-tables.txt`, corrected by
EXP-0228): `spells` 0/24, `spell` 0/28, `building` 0/66, `itemname` 0/416, `sites` 0/19, `tunes`
0/21 — **completely** translated; `stats` 4/50, `npcnames` 16/95, `dialogs` 19/166, `main` 17/274,
`unitname` 42/81, `patch` 46/67 — translated except for structural, empty and format-only lines; and
two that are **not localised at all**, `heropicture` 26/26 and `cutpaths` 14/14, both of which hold
resource paths rather than prose (`HERO-APPEAR-052` already reads the first as a path list).
`credits` has unequal lengths: **15 equal positions of 166 paired, plus 41 EN-only positions**
(`TEXT-UI-032`), replacing the ambiguous old `15/207` ratio. The discriminator is not the ratio but
*what* stays identical: in `unitname` the 42 identical lines are exactly the 42 empty ones and all
39 that carry a name differ (`UNIT-NAMETAB-041`), and in `main.txt` the 17 identical lines are seven
structural ones plus the ten hall-of-fame names (`FAME-DEFAULT-008`). So a table that mixes
translated and untranslated lines is doing so deliberately, per line, not by omission. G1
consequence, stated plainly: **every word the program chooses about a person or a thing is authored
in these files and moves with the root** — the one naming surface that does not is the executable's
own default-hero literals (`SESS-DEFNAME-032`)

**Confidence.** **High** for the census — sixteen files, both roots, complete, compared positionally
on the loader's own split with unequal tails reported separately / **Medium** for calling
`heropicture` and `cutpaths` "paths rather than prose", which is read off their contents and one
prior claim, not off a consumer

**Amended.** EXP-0228 corrected the `credits` count: 15 equal positions of 166 paired plus 41
EN-only positions (`TEXT-UI-032`) replace the old `15/207` ratio.

### TEXT-STRTAB-030

Read whole (`evidence/disasm-strtab-loader-R1773.txt`, a return popping 4 argument bytes): the routine loads the object's own `+4` field (`this` is the saved receiver at frame offset −4), loads the sole stack argument `id`,
computes `+4field + id*4` by an address calculation and returns that address; the routine never
dereferences it, and every caller dereferences the returned address itself (a 32-bit load through it). For
the fixed table object `this=L09841` that the popup's two captions use, `+4` reads
`[L04369]`, the address `TEXT-STRTAB-023` already publishes as the base of the one shared
line-pointer array that `R0661` fills from sixteen text files. `TOWN-185` (`EXP-0197`)
recorded that resolving the two captions would need the Win32 `STRINGTABLE` format decoded, and that
this experiment did not build it; no STRINGTABLE resource exists on this call path. The id is a
plain subscript into the array `TEXT-STRTAB-023` already documents, and `TOWN-206` (`EXP-0198`)
resolves both captions through it, on both roots

**Confidence.** **High.** The routine is four instructions, read in full, with an unambiguous
address-calculation-only (no-dereference) return shape and a return popping 4 argument bytes matching its one stack argument. The alias
of `this+4` to `TEXT-STRTAB-023`'s own array base at `[L04369]` is a direct address match on the
fixed global `this=L09841`, not an inference

### TEXT-STRTAB-031

A caller census of the index accessor independently corroborates `TEXT-STRTAB-023`'s
one-shared-array reading, and a 2-site gap between two scan instruments resolves to two further
thiscall thunks on the same object, not a defect in either scan.

Ghidra's own reference index (`ScanField sym:R1773`,
`evidence/scan-R1773-callers/SCAN_SUMMARY.md`) finds **21** call sites to `R1773` through
`this=L09841`. A text-match scan for the immediate operand `L09841` (`ScanField imm:L09841`,
`evidence/scan-strtab-imm-L09841/SCAN_SUMMARY.md`) finds **23** sites setting up that same `this`.
The 2-site difference is `R1859` and `L11120`, each a five-byte load of the constant `L09841` into the receiver immediately
followed by an unconditional `JMP` (`evidence/disasm-strtab-candidate-loaders.txt`,
`evidence/disasm-strtab-thunk-L11120.txt`), to `L11121` and `L11122` respectively, neither
of which is `R1773` (`R1773`). `R1859` is called directly as `R1859`;
`L11120` is registered through `atexit`-shaped code at `L11123` (the push of `L11120` then
the call to `R1860`, a routine that converts its own argument call's return into `0` on success or
`-1` on failure). Both extra sites are thiscall setups for the same object reaching a method other
than the index accessor through a short forwarding thunk. This corroborates, from an instrument
independent of `TEXT-STRTAB-023`'s own `EnumRefs callto:R0661` load-site enumeration, that the
object at `L09841` is a small, fixed-shape struct reached through a handful of named accessor
and lifecycle routines rather than reconstructed ad hoc at each call site

**Confidence.** **Medium.** Corpus agreement between two scans is capped at Medium by this ledger's
own confidence rule. The 2-site discrepancy was traced to two disassembled, byte-confirmed thunks
rather than left unexplained, which is evidence for that resolution; the underlying shared-array
reading is `TEXT-STRTAB-023`'s own High-confidence claim and is not re-graded here

### TEXT-UI-032

The first fifteen tables have equal counts and bases in both roots. `credits.txt`, loaded last at
base 1361, has 207 EN lines and 166 RU lines. Of the 166 paired positions, 15 are byte-identical and
151 differ; EN has 41 additional trailing positions. Every EXP-0228 requested consumer addresses an
earlier table, so the correction changes no selected index

**Confidence.** **High.** Both complete archives were parsed independently with the loader's CR
split; hashes and every row are preserved in `input-manifest.json`, `table-summary.tsv`, and
`strings.tsv`

### TEXT-UI-033

The repaired 8,005-function project finds global accessor `R1773`: 21 direct calls / 8 owners /
0 orphan; local accessor `R0668`: 302 / 57 / 0; line-array address `L04369`: 230 references
/ 47 owners / 0 orphan. The table object's 23 immediate references resolve to the 21 accessor calls
plus the lifecycle thunks at `R1859` and `L11120`. A whole-file dword scan finds zero
stored pointers to either accessor, and neither occurs in an `.rdata` slot

**Confidence.** **Medium.** The named call, reference, orphan, pointer, callback, initializer, and
vtable representations are complete. A runtime-computed target or bulk copy that never stores either
accessor address remains outside the negative

## UI label consumers

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-UI-034 | The shared character/unit panel selects its displayed actor name as `unitname.txt[typeID]`. | High | ● active | [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |
| TEXT-UI-035 | The same panel's persistent statistic captions come from fixed global `main.txt` slots, not `stats.txt`. | High | ● active | [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |
| TEXT-UI-036 | The character/unit panel supplies its own numeric grammar and gates caption groups by visibility level. | High / Medium | ● active (amended) | [EXP-0228](../experiments/EXP-0228-ui-text-indices/), amended [EXP-0491](../experiments/EXP-0491-enemy-card-knowledge/) |
| TEXT-UI-037 | `stats.txt` has exactly three accessor calls, all in the item-description formatter, and none in the character/unit panel. | High | ● active | [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |
| TEXT-UI-038 | The item-description formatter uses ten executable-authored format literals around its selected `stats.txt` labels and values. | High | ● active | [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |
| TEXT-UI-039 | The shop hover consumer maps four stock rectangles to global slots 62..65 and the shopkeeper rectangle to slot 61. | High | ● active | [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |
| TEXT-UI-040 | The shop identify modal draws slots 79 and 80 as two raw lines, so the `%d` in slot 80 is literal on this consumer. | High | ● active | [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |
| TEXT-UI-041 | The shop control consumer chooses slots 72, 70, 71, and 73 for Undo, Buy, Sell, and Exit. | High | ● active (amended) | [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |
| TEXT-UI-042 | The client opcode `0xbe` save-acknowledgement arm selects global slot 203 for a town notice. | High / Medium | ● active | [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |
| TEXT-UI-043 | Mission outcome panels select global slots 140 and 141: success is `Mission Completed` / `Миссия выполнена`, failure is `Mission Failed` / `Миссия провалена`. | High | ● active (amended) | [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |
| TEXT-UI-044 | The mission Esc menu initializes its visible controls from local `dialogs.txt` slots 34, 35 or 76, 36, 37, 38, 39, and 40. | High | ● active (amended) | [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |
| TEXT-UI-045 | The town Esc menu uses local `dialogs.txt` slots 34, 35, 37, 77, and 40. | High | ● active | [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |
| TEXT-UI-046 | The world map uses three localized index forms. | High / Medium | ● active (partially retracted) | [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |
| TEXT-UI-047 | The selection status uses two fixed lines for root-specific grammar. | High | ● active | [EXP-0228](../experiments/EXP-0228-ui-text-indices/) |

### TEXT-UI-034

In `R0877`, `[actor+0x20]` supplies the local index, object `L11124` selects
`unitname.txt`, and `L11125` calls the local accessor before the draw. All 81 positions are
stable across roots; every non-empty name is localized

**Confidence.** **High.** The index load, object identity, accessor call, and draw are one retained
instruction path, and both roots were extracted positionally
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration. The agreement between the per-root
data stands as corroboration: the `unitname.txt` strings are separate files in each root.

### TEXT-UI-035

Slots 15..18 are the primary statistics; 19..20 Health/Mana; 21..22 Sight/Speed; 23..26 damage,
absorption, attack, defence; 27..28 group headings; 30..34 weapon skills; 36..40 magic schools;
41..45 resistances; 35 Weight; 46 XP; 190..191 the conditional spellcaster and armour-piercing
flags. The Russian root supplies the same indices with Russian bytes

**Confidence.** **High.** `R0877` was retained through its terminator and every selected slot
is independently reproduced from both archives

### TEXT-UI-036

Primary statistics require level above 4; Sight/Speed above 1; attack/damage above 2;
defence/absorption above 3; skills/resistances above 6. Positive pools gate Health/Mana, and actor
kind selects the skill family. The consumer uses `%d`, `%d/%d`, `%d.%d`, and `#%s: %d-%d`; none is a
line in `stats.txt`

**Confidence.** **High** for the comparisons and format operands, read from one complete retained
consumer, byte-checked in `format-literals.tsv` / **Medium** for calling the controlling value
“visibility level”; its provenance was not decoded in this experiment

**Amended.** The "skills/resistances above 6" clause is narrowed in `retracted.md`: resistances are drawn at level 6 and above, skills at 7, and the controlling value is the unit's knowledge level (`UNIT-145`, `UNIT-146`). The other thresholds, the pools and the format operands stand.

### TEXT-UI-037

Object `L04315` reaches `R0668` at `L11126`, `L11127`, and `L11128` inside
`R0964`; the local index comes from the item's encoded tag. The other local-accessor calls in
that function use different table objects

**Confidence.** **High.** The repaired-project immediate/object population and each call site's
receiver distinguish the three retained calls from same-function calls to other tables

### TEXT-UI-038

The forms are `#%s %+d`, `#%s %d`, `-%d`, `#%s: %d`, `#%s: %5.1f`, `#%s: +%d`, `#%s: +%d%%`,
`#%s %s%s`, ` %s %s%s`, and `#%s: %d-%d`. Thus the table supplies statistic names while code
supplies sign, punctuation, numeric precision, range, and suffix composition

**Confidence.** **High.** Every literal's address and raw bytes are in `format-literals.tsv`, each
push is inside the retained `R0964` range, and all 50 local labels are reproduced for EN and
RU
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

### TEXT-UI-039

The pairs are Armor/Броня, Weapons/Оружие, Magic items/Магические предметы, Scrolls, books &
potions/Свитки, книги и пузырьки, and Shopkeeper/Продавец. `R1861` computes `62+i` for the
four groups and uses fixed 61 for the shopkeeper

**Confidence.** **High.** Both call sites and their immediate/register arguments are in the complete
global-accessor population; the five slots are reproduced from both roots
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration. The agreement between the per-root
data stands as corroboration: the group-name strings are separate files in each root.

### TEXT-UI-040

`R1539` looks up `Do you want to identify this item` and `for %d gold coins?` and draws each
centered; no format call or price operand occurs between lookup and draw. Both roots ship the same
English bytes for both positions

**Confidence.** **High** for this consumer's lookup-to-draw path and both-root bytes. No claim is
made that another, unlocated consumer cannot format the same line

### TEXT-UI-041

`R1027` uses each slot twice while constructing the four controls; EN/RU pairs are
Undo/Отмена, Buy/Купить, Sell/Продать, Exit/Выход. Existing presentation evidence determines where a
separate or composed number is drawn; this row fixes the table selection

**Confidence.** **High.** All eight calls belong to one enumerated global-accessor owner and use four
fixed arguments

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the enumerated accessor calls and their fixed arguments; each root's own strings name the slots.

### TEXT-UI-042

At `L11129` it pushes 203, calls the global accessor at `L11130`, and passes
`Your character is saved` / `Ваш персонаж сохранен` to the notice routine with numeric argument
`0x7530`. The argument's unit is not established here

**Confidence.** **High** for the opcode arm, index, bytes, and numeric operand, all in one retained
path / **Medium** for the human label “save acknowledgement”, based on the arm's surrounding
save-data handling rather than a named symbol

### TEXT-UI-043

The message-handler arms construct the two panels from those fixed positions; neither phrase is
mission-script dialogue

**Confidence.** **High.** Both construction arms and fixed array reads are retained, and the string files of both roots
hold the quoted texts at those positions

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the two construction arms and the array reads; each root's own strings name the slots.

### TEXT-UI-044

The first branch offers Save Game and Load Game; the alternate mode offers Diplomacy in their place.
The remaining entries are Game Options, Sound Options, Quest Objectives, End Quest, and Return to
Game. Russian uses the same local positions, and the embedded tilde remains hotkey markup

**Confidence.** **High.** `R0362` was retained through all eight constructors and each receiver is the
dialogs table object

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the eight constructor calls of `R0362`.

### TEXT-UI-045

They are Save Game, Load Game, Sound Options, Abort Game, and Return to Game, with localized Russian
bytes at the same positions. This is a distinct five-control constructor, not a condition on the
mission menu

**Confidence.** **High.** `R0363` supplies five fixed indices to the dialogs accessor in one
retained constructor; the extracted roots agree on positions

### TEXT-UI-046

A non-zero mission payment selects global slot 262 and formats `%s: %d c`; the return entry
concatenates local `sites.txt[0]` then global slot 261; hit-tested marker `i` returns `sites.txt[i]`
only after its availability test. The fixed pairs are Payment/Оплата, Plagat/Плагат, and Return to
town/Вернуться в город; the sites table has 19 localized positions in both roots

**Confidence.** **High** for the indices, format operands, order, gate, and corpus / **Medium** for
the visible spacing of the return composition, because this experiment did not decode the string
helper's separator behaviour

**Amended.** By `TEXT-327`: the word "concatenates" is withdrawn. `sites.txt[0]` is the title of the town card and slot 261 its row; they are drawn apart.

### TEXT-UI-047

Zero selected draws slots 47 and 48: EN `No units` + `selected`, RU `Персонаж` + `не выбран`. Two or
more draws slots 49 and 50 plus the count: EN `Units` + `selected:`, RU `Выбрано` + `персонажей:`.
Exactly one selected actor takes the full unit-panel path instead

**Confidence.** **High.** The count branches and four direct global-array reads are inside one
retained routine, and the line pairs are reproduced byte for byte from both roots
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration. The agreement between the per-root
data stands as corroboration: the line-pair strings are separate files in each root.

## Hover help

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-HOVER-048 | Hover help crosses a shared 500 ms cursor-idle threshold, rather than being requested by each screen on every paint. | High | ● active | [EXP-0361](../experiments/EXP-0361-hover-tooltips/) |
| TEXT-HOVERSET-049 | The inspected base-widget family has 96 static tables and 28 distinct hover getters. | High / Medium | ● active | [EXP-0361](../experiments/EXP-0361-hover-tooltips/) |
| TEXT-HOVERCHAR-050 | Character labels and generator icons return shipped explanatory prose. | High | ● active | [EXP-0361](../experiments/EXP-0361-hover-tooltips/) |
| TEXT-HOVERROOM-051 | The same delayed route serves room hotspots, navigation and inventory areas. | High | ● active | [EXP-0361](../experiments/EXP-0361-hover-tooltips/) |
| TEXT-HOVERTEXT-052 | Hover content is a mixture of installed prose and formatted live information, not a single ready-made string per icon. | High | ● active | [EXP-0361](../experiments/EXP-0361-hover-tooltips/) |
| TEXT-HOVERPAINT-053 | Normal hover help preserves source-authored line breaks and has its own layout, separate from introductory tips. | High | ● active | [EXP-0361](../experiments/EXP-0361-hover-tooltips/) |
| TEXT-080 | Spellbook hover getter `R1207` joins a title and mana line with damage, range and duration lines and at most one caption of `main[182..187,217]`; the last caption with a value replaces earlier ones. | High | ● active | [EXP-0435](../experiments/EXP-0435-tooltip-sources/) |
| TEXT-081 | Spellbook values come from fold `R0082` over the selected actors: per cell, sums or minima and maxima of spell-record fields; captions follow level formulas for ten spell ids; in the spellbook, ids 17, 27 and 28 never fill a caption. | High / Medium | ● active (amended) | [EXP-0435](../experiments/EXP-0435-tooltip-sources/) |
| TEXT-082 | Generator attribute hover `R1211` tests five rectangles per attribute row: `main[155+i]`, `main[273]`, `%s = %d`, then `%+d` of the next-point cost and of the refund, the last two comma-grouped. | High / Medium | ● active (amended) | [EXP-0435](../experiments/EXP-0435-tooltip-sources/) |
| TEXT-083 | Map-list hover `L11131` chooses by cursor x alone: the row's description left of 300 px, then `dialogs.txt[134]`, `[135]`, `[136]` per column; no map field selects 135 or 136. | High | ● active (amended) | [EXP-0435](../experiments/EXP-0435-tooltip-sources/) |
| TEXT-084 | The inherited hover hint at `+0x3c` has writers found by the traced pattern in three base constructors and setter `L11132`; 252 vslot-6 call sites exist, of which 8 pass a `dialogs.txt` lookup. | High / Medium | ● active (amended) | [EXP-0435](../experiments/EXP-0435-tooltip-sources/) |
| TEXT-085 | The 172 hint-forwarding constructor call sites pass null (63), a static address (54) or a text-table entry (55, in `dialogs.txt` and `patch.txt`); 17 final classes inherit the getter. | High / Medium | ● active (amended) | [EXP-0435](../experiments/EXP-0435-tooltip-sources/) |
| TEXT-096 | Spell record byte +9 is Max Range plus a power term, bytes +0xe and +0xf are the damage minimum and spread scaled by power/30 + 1, while word +0x10 is a duration in sixteenths; `R0625` fills all four from Data.bin spell columns. | High | ● active (partially retracted) | [EXP-0454](../experiments/EXP-0454-hover-help/), [EXP-0535](../experiments/EXP-0535-cast-damage-source/) |
| TEXT-097 | In fold `R0082` an actor with +0x7c zero is skipped before it is counted; with +0x3dc not 1 and bit 2 clear a counted actor sets flags 8 and skips the cell fold; the record level wraps as a byte (sum below 30, or 286 and up). | High | ● active | [EXP-0454](../experiments/EXP-0454-hover-help/) |
| TEXT-098 | Routine `R0807` groups a decimal string in threes from the right with commas and keeps a leading sign with the first group: `-123` is unchanged, `-1234` becomes `-1,234` and `+1234567` becomes `+1,234,567`. | Medium | ● active | [EXP-0454](../experiments/EXP-0454-hover-help/) |
| TEXT-105 | Constructor `L11133` (class `L11134`, five uses, `dialogs.txt` 111..115) passes its hint to itself and two child controls but gives the third an empty one, and sets flag 0x20, which empties the getter's answer, on one child. | High / Medium | ● active | [EXP-0489](../experiments/EXP-0489-troll-hints/) |
| TEXT-106 | The hover hit test `R0791` and its 11 other callee routines read no `+0x18` flag word and make one indirect call, so no flag takes part in choosing the control; only the chosen control's getter can answer empty. | High / Medium | ● active | [EXP-0489](../experiments/EXP-0489-troll-hints/) |

### TEXT-HOVER-048

`R0370`, called on controller `L01181` by `L11135`, samples imported `timeGetTime` at
`L11136`; `+58` accumulates elapsed time using `+5c`. `L11137..L11138` requires signed new
elapsed >=500 and <25500, and unsigned old elapsed <500. With `+9c ==0`, `+a0 !=0` and a root at
frame `+cc`, `L11139` calls `R0791`, then `L11140` calls the result's vslot `+14`, copies the
text and raises nonempty help. The normal pointer-change route `L11141` clears elapsed/visibility
and refreshes the clock; the polling branch excludes a held right button. Elapsed >=25500 hides an
existing box. `R1202` hides without clearing elapsed; frame mouse-button cases201..206 call it,
while `L11142` enters a marquee and hides help. A failed crossing is not retried merely because
the pointer stays still

**Confidence.** **High for the identified static arithmetic and branches.** The
complete181-instruction poll has no unresolved jump and is checked by two decoders. Native polling
cadence, all focus paths, the outer rendering gate and arbitrary intervening field writers are not
claimed

### TEXT-HOVERSET-049

Aligned `.rdata`/`.data` tables matching vslots08/0c/10=`R0530/R0531/L06492` and carrying30
code pointers yield21 specialized text-return bodies, six local zero-return bodies and inherited
getter `L06345` in 69 tables. The inherited getter returns the owned CString at `+3c` unless
flag20 is set; vslot18 (`L11132`) copies the supplied hint. `R0791` searches children
recursively in reverse stored order, then the current widget's screen rectangle. `R0370` asks
exactly that widget and has no parent-text retry after an empty answer

**Confidence.** **High for the measured signature population and local bodies; Medium as a UI
inventory.** Tables with different base methods, computed replacement tables and all
setter/constructor bindings for inherited hints were not exhaustively recovered. A null getter does
not prove screen-wide absence. Source-level names are not original symbols

### TEXT-HOVERCHAR-050

Shared card helper `R0916`, reached from generator, tavern and mission character getters, selects
`main.txt[155..158]` for primary attributes,159/160 for health/mana,161/162 for
damage/attack,163/164 for armour/defence,165..170 for
weight/sight/speed/skills/resistance/experience,171..175 or 176..180 for weapon/magic skills and 188
for monster weapon resistance. Its disclosure level, actor kind, ownership and rectangle gates
remain part of the result. Generator getters `R1211`, `L06320`, `R1516` and `R1154` also
bind free points273, skill pictures171..180, difficulty/template/continue/back247..255 and
name-entry256. Attribute +/- and value rectangles additionally format current values instead of
returning only prose

**Confidence.** **High for the reached getters, source indices and bounded control branches.** Both
original roots contain the same indexed populations. Native reachability in every transient state
and every inherited button hint remain unproved

### TEXT-HOVERROOM-051

`R0739` binds town mask1/4/2/8/10hex to main233/234/236/237/235. `L11143` binds school
weapon/magic icons to 171..180 through helper `R1862`'s visual-slot permutation1,2,4,3,5.
`R1861` binds shopkeeper61 and stock groups62..65. Shop shelf/backpack/table getters
`R1020/R1021/R1022` and inventory bar `R0990` return scrolling/background labels54..60,
or call the item formatter for an occupied cell; inventory gold uses 74. Character getter `R0734`
selects book/backpack/doll/menu labels8..14 and hero/portrait arrows52..53 or 121..122, then
card/item descriptions. Tavern getter `R1018` likewise splits candidate card and worn-item mask
regions. Each getter retains its active, held-item, state-mask, selection and geometric conditions

**Confidence.** **High for local dispatch, text sources and source geometry.** The table does not
turn every visible room button into a hover target, and does not establish every full-screen
occlusion/focus state

### TEXT-HOVERTEXT-052

Spellbook getter `R1207` reads names from `spells.txt` via objectL11144, formats labels
main117/118/123/124/182..187/217 with present live fields, and requires its availability bit. Card
helper `R0916` builds a monster spell list from main192 plus `spell.txt` objectL11145.
Shop/equipment getters call the existing item formatter `R0964`; world-map getter `R1863`
reads `sites.txt` only for a discovered or offered marker. Map-list getter `L11131` returns
row-owned text or `dialogs.txt[134..136]`. Paired RES measurements reproduce eight relevant tables
with equal EN/RU counts: main274, stats50, spells24, spell28, dialogs166, unitname81, itemname416,
sites19. The two independent readers agree on all1742 selected line lengths/hashes

**Confidence.** **High for the specific getters, table bindings and measured inputs.** Exact
complete item-formatter semantics remain with their existing claims; arbitrary runtime values, all
inherited hints and a claim that every line is localized are excluded

### TEXT-HOVERPAINT-053

`L11146` splits the owned text on byte23hex (`#`), counts lines and measures their maximum width.
`L11147` places a width=maxWidth+11, height=14*lines+5 rectangle above the stored cursor, shifting
left for right overflow and down at the top bound. `R0371` draws split lines through `R0571`
using font globalL02677 (`font2`, TEXT-API-007), at insets5/4 and pitch14. No word-wrap pass
occurs in these three complete routines. Introductory tip constructor `R1261` and its TipsMode
gate are a different route; the hover controller reads its own `+a0` field rather than that
preference

**Confidence.** **High for the complete normal layout routines and separate gates.** Native pixels,
all redraw/focus paths and oversized/corrupt authored lines remain unproved

### TEXT-080

Getter `R1207` converts the cursor (`L01257`, `L01258`) with `L00202` to a cell index, which is -1
when x < 0, y < 0, y >= 75 or x > 0x1c7. It reads the object at the singleton view's `+0xd0` and returns null
unless the cell is not negative and bit `cell` of that object's dword `+0x148` is set. Five CStrings are built; each `R0567` call is
MFC-style `FormatV` (`L11148`: `GetBuffer`, `vsprintf`, `ReleaseBuffer(-1)`) and replaces its destination.

| Slot | Content | Template |
|---|---|---|
| A | `spells.txt[cell]` (object `L11144`), `main[117]`, dword `+0x2cc+4*cell` | `%s#%s: %d` |
| B | `main[118]`, pair `+0x14c`/`+0x1ac` | `#%s: %d` or `#%s: %d-%d` |
| C | `main[123]`, pair `+0x20c`/`+0x26c` | same |
| D | `main[124]`, pair `+0x38c`/`+0x3ec`, each value times 0.0625 | `#%s: %5.1f` or `#%s: %5.1f-%5.1f` |
| E | one caption block, below | below |

Slots B..D are skipped when the pair's max is 0; an equal pair formats one value, otherwise the range. The
seven caption blocks run in code order 182, 183, 184, 185, 187, 186, 217 and all write slot E, so the last
block with a value wins. A block runs when its max exceeds -65535 (182, 184) or is nonzero (the rest). Each
caption's label is `main[N]` for its own number. The pairs and templates, equal value then range, are:

| Caption | Pair (min/max) | Templates |
|---|---|---|
| 182 | `+0x44c`/`+0x4ac` | `#%s: %d`, `#%s: %d...%d` |
| 183 | `+0x50c`/`+0x56c` | `#%s: +%d`, `#%s: +%d...+%d` |
| 184 | `+0x5cc`/`+0x62c` | `#%s: %d`, `#%s: %d...%d` |
| 185 | `+0x68c`/`+0x6ec` | `#%s: +%d%%`, `#%s: +%d...+%d%%` |
| 187 | `+0x74c`/`+0x7ac` | as 185 |
| 186 | `+0x80c`/`+0x86c` | `#%s: %d`, `#%s: %d-%d` |
| 217 | `+0x8cc`/`+0x92c` | as 186 |

The result is `%s%s%s%s%s` of A, B, C, D, E into static buffer `L02754`, so the lines are `#`-separated
(TEXT-HOVERPAINT-053). The two roots run the same executable bytes (SHA-256 `942e9b72...7d03`).

**Confidence.** **High.** The routine `R1207..L11149` is read whole: every Format call, its destination
frame slot, template address and operand displacement is in the evidence, and the instruction facts listed
there are checked against the decoded listing. The single-caption rule follows from all seven blocks writing
one slot before one join.

**Unknown.** Which object sits at the singleton's `+0xd0` at run time is bounded by TEXT-081; the cell
geometry behind `L00202` beyond the bounds above was not decoded.

### TEXT-081

Fold `R0082` (30 call sites) clears, on its `this`, the unit count (`+0x140`), flags (`+0x144`) and spell
mask (`+0x148`), then initialises per-cell arrays of 24 dwords: sums `+0x14c`, `+0x1ac` to 0; minima
`+0x20c`, `+0x2cc`, `+0x38c`, `+0x44c`, `+0x50c`, `+0x5cc`, `+0x68c`, `+0x74c`, `+0x80c`, `+0x8cc` to 0xffff;
maxima `+0x26c`, `+0x32c`, `+0x3ec`, `+0x56c`, `+0x6ec`, `+0x7ac`, `+0x86c`, `+0x92c` to 0; maxima `+0x4ac`
and `+0x62c` to 0xffff0001. It walks the selection map at `+0x9b8` when `+0x9c4` is nonzero.

An actor with a zero `+0x7c` is skipped silently. Otherwise the unit count `+0x140` is incremented and the
mask `+0x148` ORs the actor's `+0x18` (`L11150..L11151`). Then, if the singleton view's `+0x3dc` is not 1
and lacks bit 2, flags become 8 and only the per-cell fold is skipped. For such an actor the getter's mask test
can pass while the mana dword stays at 0xffff, so no value lines show. The actor's class string must equal
`CUnit` for the spell loop; its `+0x20` must be 0x17 or 0x18 and its `+0x18` nonzero. For each set bit `b` of
`+0x18` (0..23) the spell id is the byte at `L00199+4*b`, and `R0463(id)` builds a record. The skill byte
is the actor's byte at `+0x14a` plus the index `[[record+4]+0xc]+8`, the stat byte is at `+0x139`,
`L11152(skill, stat)` fills the record, and level `L` is skill plus stat minus 30, clamped to 0..100.

Per cell: record byte `+0xe` is summed into `+0x14c`, bytes `+0xe` and `+0xf` into `+0x1ac`; the word at
record `+0xc` is stored, not folded, into `+0x2cc` and `+0x32c`, so the last actor visited sets the mana value
shown; min and max of record byte `+0x9` and of word `+0x10` fill the 123 and 124 pairs. The seven accessors
take `L` and return a value only for their spell ids, else 0:

| Caption | Accessor | Spell ids | Value for level L |
|---|---|---|---|
| 182 | `L11153` | 24; 7, 28 | L/15+1; -(L/15+1) |
| 183 | `L11154` | 5, 16, 10, 22 | L/2 |
| 184 | `L11155` | 12, 17 | -(L/30+1) |
| 185 | `L11156` | 23 | 4L/5+20 |
| 187 | `L11157` | 27 | 4L/5+20 |
| 186 | `L11158` | 14 | min(L/20+2, 7) |
| 217 | `L11159` | 18 | L/10+3 |

The id table holds ids 1..10, 12..16 and 18..26 in 24 cells; ids 17, 27 and 28 are not in it. Caption 187
therefore cannot receive a value from this fold, and 182 and 184 receive none for ids 28 and 17. Cells
carrying captions: 182 cells 6 and 13; 183 cells 4, 7, 16, 19; 184 cell 11; 185 cell 5; 186 cell 9;
217 cell 23.

**Confidence.** **High** for the arrays, accessors, formulas, id table and cell mapping, read at instruction
level. **Medium** that the fold's `this` is the object the getter reads at the singleton's `+0xd0`: both use
the same field displacements, but the 30 callers were not all traced. Which spell each id names was not
re-derived.

**Unknown.** What `+0x20` values 0x17 and 0x18 and the `+0x3dc` bits name; the callers' firing times; whether
any state yields an actor counted and masked that fails the `+0x3dc` test; the meaning of record bytes `+0x9`,
`+0xe`, `+0xf` plus word `+0x10` beyond their use here. A second consumer of the accessors exists: twelve
calls at `L11160..L11161`, in the item formatter family (TEXT-HOVERTEXT-052), call six of the seven
accessors, including `L11157`, and format `main[182..187]`; what it shows for ids outside the book was not
read. Stores to `+0x74c` and `+0x7ac` occur only at `L11162`, `L11163`, `L11164` and `L11165`, all in
the fold (store-pattern scan of the code map).

**Amended.** `TEXT-097` corrects two clauses: in the `+0x3dc` arm the flags are assigned 8 (not ORed) and the class-name tests are skipped as well as the per-cell fold; the level of the caption formulas is the signed 0..100 clamp, while the record fill wraps below skill plus stat 30. `TEXT-096` states what record bytes `+0x9`, `+0xe`, `+0xf` plus word `+0x10` hold.

### TEXT-082

Getter `R1211` returns null unless `[[view+0x5c]+0x104]` is nonzero. For attribute row `i` = 0..3 it
point-tests five rectangles, advancing a rectangle-table pointer by 0x30 and a second pointer by 0x10 per
row, and returns at the first hit; after row 3 it returns null.

| Rectangle | Returned text |
|---|---|
| 1 | `main[155+i]` |
| 2 | `main[273]` |
| 3 | `%s = %d`: the label CString `[view+0x1c0][i]` (set from `main[15..18]`), then the value dword `view+0x1d0+4*i` |
| 4 | `%+d` of -(T(v+1)-T(v)), v the same value dword, from `R0828` |
| 5 | `%+d` of T(v)-T(v-1), from `R0829` |

`T` is `R0824` (HERO-COST-002). Both signed texts go to static `L11166` and then through `R0807`,
which keeps the string when its length is 3 or less, or 4 when the first character is `-` or `+`, and
otherwise loops, taking the right three characters and joining them to the rest with `,`. Rectangles 1, 2
and 3 return without grouping. The EN `main[155..158]` lines carry 2, 5, 3 and 4 `#` separators;
`main[15..18]` and `main[273]` carry none.

**Confidence.** **High** for the rectangle order, indices, templates, values read and the cost functions,
read in the complete getter and callees. **Medium** for the grouping output shape: the loop and constants
are read, but no output string was produced.

**Unknown.** The rectangles' pixel positions were not measured; the owner of `[view+0x5c]+0x104` was not
named.

**Amended.** `MENU-066` gives the rectangle positions, shows that the second rectangle is one record shared by the four rows, and names the owner of `[view+0x5c]+0x104`; `TEXT-098` states the grouped output. The five tests per row stand.

### TEXT-083

Getter `L11131` reads the control's screen left `L` and cursor x `L01257`. If x < L+0x12c it takes the row
under the cursor, `[control+0x84]` plus the row from `L11167(y)`, and returns its record's CString at `+8`
(the description, below) when the vslot `+0x78` validity call accepts the row, else null. If x < L+0x186 it
returns `dialogs.txt[134]`; if x < L+0x1a4, `dialogs.txt[135]`; otherwise `[136]`. No record field enters
the test.

The row text `%s#%dx%d#%d#%d` (at `L11168`) takes the record's name (`+4`), `+0x14` minus 16, `+0x18` minus
16, `+0xc` and `+0x10`. The draw routine's column advances (0x1e plus 0x10e, 0x5a, 0x1e) equal the getter's
thresholds, so 134, 135 and 136 caption the size, `+0xc` and `+0x10` columns. The loader `R0479` fills
the record from a `.alm`: it compares the tag with `M7R`, then width and height go to `+0x14` and `+0x18`,
a 40-byte seek follows, then the 64-byte name (payload `+0x30`) to `+4`, two dwords (payload `+0x70`, `+0x74`)
to `+0xc` and `+0x10`, and a 512-byte block from payload `+0x78` whose line feeds become `#` before its leading
C string is stored at `+8`. The reads run only when the `M7R` compare matches and a header dword is at least
2 (`L11169..L11170`). The loader has one return-1 path, which tests `+0xc` > 1, and three return-0 paths;
`L11171` drops a map whose loader returns 0.

The EN `dialogs.txt[134..136]` lines are 11, 26 and 20 bytes, RU 12, 32 and 28, none with a `#`.

**Confidence.** **High.** The getter and loader are read whole, the thresholds equal the drawn column advances,
and both roots share the executable. The column-to-field pairing follows draw order and arguments, not a
label.

**Unknown.** What values
`+0x74` takes beyond ALM-META-026 is outside this read.

**Amended.** `ALM-CORP-315` states the values of `+0x74` in the shipped files (1..5 over 72 maps; browser population
EN 10 maps, RU 5), which answers the Unknown above for them. `ALM-MAPLIST-310` reads the chain from the entry the
loader fills to the displayed row; the hover text for the fourth column is `dialogs.txt[136]` (text 0x88 of table
`L06197`). The reads of this card stand.

### TEXT-084

Three base constructors, `R1219`, `R1218` (three stack parameters) and `R0773` (six), construct the
CString at `+0x3c` and set flags `+0x18` to 1. The latter two call `CString::operator=(LPCSTR)` when their
text parameter (the third, respectively sixth) is nonzero; `R1219` assigns the static `L11172`.
Setter `L11132` (vslot 6 in all 96 widget tables) assigns its argument to `+0x3c`; getter `L06345`
returns it unless flag 0x20 is set (TEXT-HOVERSET-049). The instrument's pattern finds ten CString
construct, assign or copy calls on a `+0x3c` receiver: six in the three base constructors, one in the setter
and three in other functions (`L11173`, `L06373`, `L06371`) whose receiver class was not resolved.

The call `[reg+0x18]` occurs at 252 sites image-wide with unresolved receivers. Eight sit within one routine,
`L06329`: four pairs, each passing `dialogs.txt[23]` and then `[75]` to vslot 6. No other site has a
text lookup within the 14 preceding instructions.

**Confidence.** **High** for the constructors, setter, getter and the listed sites, read from the code map
(11 788 entry points, 454 310 instructions). **Medium** for the absence of other writers: the 252 receivers
and three other functions were not classified.

**Unknown.** What the 244 other vslot-6 receivers are and what text they pass; whether a lookup stored in a
local before the call is missed by the 14-instruction window.

**Amended.** `MENU-068` names the controls behind the eight setter sites, and `MENU-069` the population of vslot-6 receivers: a backward trace resolves 9 of the 252: 8 in reached classes and 1 constructing a class with no widget table. The function the instrument names `L11173` has its entry at `L06369` and constructs class `L06370`, outside the 96 tables; `L06371` constructs class `L06372`.

### TEXT-085

From the two base constructors with a text parameter, the parameter was traced backwards through 24
forwarding constructors to 172 call sites in 72 functions that call 23 distinct constructors, by the
argument's source:

| Source | Sites |
|---|---|
| null | 63 |
| address of an uninitialised data cell | 51 |
| address of a literal in initialised data | 3 |
| `dialogs.txt` lookup | 52 |
| `patch.txt` lookup | 3 |

The 51 data cells are single addresses at four-byte strides, 50 in `L06391..L06392` and one at `L06393`;
no instruction other than the argument push references them, so they read as empty strings. The three
literals (`L11174`, `L11175`, `L11176`; 18, 21, 20 bytes, not read from a text resource) are passed
by `R1190`. The 52 `dialogs.txt` sites use 51 distinct indices; the three `patch.txt` sites (object
`L06351`, from `patch.res`, 67 lines) use 52, 53 and 54, all in `R1217`. One site (`L06348`) resolves
only by hand, to `dialogs.txt[117]`, because overlapping decodes hide its push. One site, `L11177`, builds
the map list with `dialogs.txt[118]`, and its class `L11178` has its own getter `L11131` (TEXT-083).
The other 171 sites construct 17 final classes, all carrying getter `L06345`; 29 of the 171 sites construct
the base class itself with null. These are 17 of the 69 inherited-getter tables; the other 52 are not reached
by this trace.

**Confidence.** **High** for the counts under the stated trace: the code map, table reader and operand facts
are reproduced from both roots, the two roots share the executable, and the table lines exist in both.
**Medium** that the uninitialised cells hold empty strings, since a pointer-based writer is not excluded.

**Unknown.** The population of the 52 tables not reached; which constructed controls are ever shown; whether
the literal-text controls are reachable in play.

**Amended.** `MENU-068` names the controls behind the `patch.txt` 52..54 and `dialogs.txt[117]` sites, and `MENU-069` classifies the 52 tables this trace does not reach.

### TEXT-096

`R0625(power)` runs on the record built by `R0463`/`R0624` (MAGIC-SPELL-001) and takes the power as a byte (`ebp+8 & 0xff`). Parameter `p` is the Data.bin spell column at schema title `p+1`: 6 is Max Range, 11 Area Effect Duaration, 14 Spell Duration, 16 damageMin, 17 damageMax, 18 Defensive.

- `+9`: low byte of parameter 6 (`L03041`). Id `0x1a` then adds `power / 3` (`L05074`); any other id adds `power / 30` when `+9` is nonzero (`L05073`), so a Max Range of 0 stays 0.
- `f = power / 30 + 1` as a double (`L11179`, `L11180`; constants `[L05069]` = 30.0 and `[L04115]` = 1.0).
- `+0xe`: parameter 16 above 0 gives the low byte of `ftol(p16 * f)` (`L11181`), else 0 (`L05188`). `+0xf`: parameter 17 above 0 gives the low byte of `ftol(p17 * f - byte(+0xe))` (`L11182`), else 0 (`L05190`). `+0xe` is the minimum and `+0xe + +0xf` the maximum the fold sums (TEXT-081).
- `+0x10` (word), in sixteenths of the Spell Duration unit: parameter 14 above 0 and id `0xf`: `1.05^power * 3.0 * 16.0` when below 65000.0, else 65000 (`L11183`..`L11184`; the power helper is `pow` with the base first and `R0279` the truncating conversion, HERO-COST-002; constants `[L05234]` = 3.0, `[L05072]` = 16.0, `[L11185]` = 65000.0). Parameter 14 above 0, other ids: `ftol(1.025^power * p14 * 16.0)` (`L11186`..`L11187`). Otherwise parameter 11 above 0: `(p11 << 4) + ((power << 4) / 10)` in integers (`L11188`..`L11189`). Otherwise 0 (`L11190`). The hover prints it times 0.0625 (TEXT-080).
- `R0904` (the cast path) clamps the signed power to 0..100 before the call; `L11152` (the fold's path) does not (TEXT-097).

Data.bin spell rows, parsed with `tools/placedb` from both roots (the 28-row tables are identical): the base of `+9` is nonzero for 26 ids and 0 for ids 4 and 18. `+0xe` and `+0xf` are nonzero at power 0 for ids 1, 2, 3, 6, 9, 11, 13, 14 and 21 and 0 for the other 19; parameter 17 exceeds parameter 16 in all nine. `+0x10` takes the parameter 14 path for ids 5, 8, 10, 15, 16, 18, 20, 22, 23, 24, 27 and 28, the parameter 11 path for ids 3, 7, 12, 17, 19 and 21 and 0 for ids 1, 2, 4, 6, 9, 11, 13, 14, 25 and 26.

The fold `R0082` reads `+9` plus word `+0x10` for the Range and Duration pairs (TEXT-081); `+0xe` and `+0xf` feed the damage sums. The hover uses scaled record numbers rather than raw Data.bin columns. Popup byte power can differ from ordinary signed cast power (TEXT-117).

**Confidence.** **High** for every branch, formula and constant: the whole of `R0463`, `R0624`, `R0904`, `L11152` and `R0625` is listed and the sites are reproduced from both roots, which share one executable. The row populations are exact applications of the branch conditions to the parsed table.

**Unknown.** The per-id parameter values behind the two `+0x10` paths are in the private evidence only. Whether `+0x10` has a reader outside the spellbook fold in a routine that takes no `Spell*`.

**Amended.** The universal per-cast-at-actor-power clause is partially retracted. TEXT-117 establishes the byte-power counterexample and other application conditions; the retraction entry withdraws only that clause. The record fields, encoded formulas and remaining High observations stand.

### TEXT-097

The session object (the call to `R0347`, then its vslot `+0x7c`) is read once at `L11191` into a frame local; the +0x3dc test uses that one value for every actor of a fold call.

- Actor `+0x7c` equal to 0 (`L11192`, `L11193`, `L11194`): jump to `L01338`, back to the loop head. The actor is not counted (`+0x140`), not ORed into the mask (`+0x148`), not stored as the first actor (`+0x138`, `+0x13c`), sets no flag bit and runs no spell loop.
- Otherwise the actor is counted (`L01333`), its `+0x18` is ORed into the mask (`L11195`) and the first such actor is stored (`L01339`).
- Session `+0x3dc` not equal to 1 and `(+0x3dc & 2) == 0` (`L11196`..`L11197`): jump to `L11198`, which assigns flags `+0x144` = 8 (`L00702`) and returns to the loop. For that actor the class-name tests that set flag bits 1, 2, 0x20 and 0x200 and the `+0x18c & 1` bit 8 do not run, nor does the per-cell fold. The mana dword and cell arrays keep their initial values.
- Tail: flag 4 is ORed when the first actor's `+0x14` differs from `[view+0x9b4]` (`L00706`..`L00707`). A count of 0 or `flags & 0x24` posts message `0x40a` (`L11199`); otherwise `0x409` is posted with the `R0093` value (`L11200`).
- Record fill versus caption level: the fold calls `L11152(skill, stat)` for the record (`L11201`), which adds in byte arithmetic (`L11202`..`L11203`: `skill + (stat - 30)` kept in a byte) before the compare with 100 (`L11204`). A sum below 30 wraps to 226..255 and is clamped to 100; a sum of 286 or more keeps only its low eight bits, so the level is (sum - 30) modulo 256 before the clamp, for example sum - 286 for 286 to 386; the compare with 0 at `L11205` tests an unsigned byte and never fires. The caption accessors take a separate 32-bit signed level (`L11206`..`L11207`: `skill + stat - 30` clamped to 0..100). The cast path `R0904` clamps signed.

**Confidence.** **High**: every cited address is an instruction row reproduced from both roots, and the session value is stored once before the loop.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

**Unknown.** What actor `+0x7c` and the `+0x3dc` bits mean. Whether any shipped character has skill plus Mind below 30 (record power 100) or at 286 or more (record power wrapped). How the single-actor branch at `L11208` (count 1 and flag 8) uses the first actor.

### TEXT-098

The routine takes a `CString` by reference and replaces it. With `S` a copy of the argument and `R` empty, it loops while the length of `S` is above 3 and not (length 4 with first character `-` or `+`) (`L11209`, `L11210`, `L11211`, `L11212`): `R = ',' + Right(S, 3) + R` (`L11213`, `L11214`, `L11215`), then `S = Left(S, len - 3)` (`L11216`, `L11217`); the result is `S + R` (`L11218`). The helpers are identified by their shapes: `R1777` Right, `R1257` Left, `R1778` character plus string, `R1776` string plus string, `R0906` assign.

A model of the loop (`group.py`) equals thousands grouping with the sign kept in front of the first group for every `%+d` and `%d` text from -1000000 to 1000000 (0 mismatches over 4000002 strings), and the table in the evidence lists `-5`, `+999`, `-999`, `1000`, `-1000`, `-1234`, `-100000` and `+1234567`. The two signed numbers of the attribute hover (TEXT-082) pass through it.

**Confidence.** **High** for the loop shape and the exit test, read in the whole routine. **Medium** for the string helpers' identities and so for the output text: the model transcribes the listing and no output was produced by running the original.

### TEXT-105

- Constructor `L11133` takes the hint as its sixth parameter (`[ebp+0x1c]`). It passes it to base constructor `R0773` for the control's own `+0x3c` (`L11219`..`L11220`), to child constructor `L11221` (`L11222`..`L11223`; class `L06366`, base `L06347`, a text edit box per `MENU-068`; stored at `+0x60`) and to child constructor `L11224` (`L11225`..`L11226`; class `L06365`, base `R0762`; stored at `+0x5c`). The third child, `L11227` (class `L11228`, base `R0700`, a button), receives the zero cell `L06393` (`L11229`), so its hint is empty. All four classes carry getter `L06345`.
- Five call sites, all in builder `L06385`, pass `dialogs.txt` 111, 112, 113, 114 and 115 (`L11230`, `L11231`, `L11232`, `L11233`, `L11234`).
- Flag 0x20 is set on the child at `+0x5c` by the constructor (`L11235`..`L11236`; vslot 7 `R1864` with mask 0x20, value 1). Three methods write the same flag on the same child: `L11237` (`L11238`) and `L11239` (`L11240`) set it, and the method containing `L11241` (`L11242`) clears it. Each is paired with a vslot 10 call (`R0777`, which writes flag 4 of the child) on that child: value 0 with each setting (`L11243`, `L11244`) and value 1 with the clearing (`L11245`).
- Getter `L06345` returns the CString unless flag 0x20 is set (`TEXT-HOVERSET-049`). The `+0x5c` child therefore answers an empty hint whenever flag 0x20 is set, and the poll raises nothing for empty text (`TEXT-HOVER-048`). There is no ancestor retry, so a point over the third child shows nothing although the control has a hint.
- Among the 24 forwarding constructors of `TEXT-085` and the two base constructors, only `L11133` calls the allocator `R1147`.

**Confidence.** High for the constructor, the five call sites, the arguments and the flag writes: each is a cited instruction in a body read whole (168, 44, 60 and 63 instructions). Medium for the child roles beyond constructor identity and for the meaning of the pairing with flag 4, which is only written through vslot 10 here.

**Unknown.** The rectangles of the three children against the control's own, which decide where each hint can show. What flag 4 means. Whether the dialog built by `L06385` is reachable in single-player play. The entry of the method containing `L11241`, which is not a code-map function start.

### TEXT-106

- The routines are `R0791`, `R1865`, `L11246`, `R1866`, `R1867`, `L03643`, `R1212`, `R1224`, `R1213`, `R1868`, `R1869` and `L11247` (65, 8, 14, 8, 9, 14, 30, 23, 17, 9, 11 and 11 instructions, no unresolved branch). No instruction reads displacement `+0x18` through a register other than `esp` or `ebp`. The one indirect call is `L11248`, through import slot `L01178`; it passes a point and a rectangle pointer (`L11249`..`L11248`) and its answer is tested for zero at `L11250`.
- The routine reads the child count from the list at `this+0x1c` (`L11251`, `R1868`), starts at count-1 (`L11252`) and decrements (`L11253`), so the last stored child is tried first. It fetches each child through `R1869` (`L11254`), recurses (`L11255`) and returns a nonzero answer (`L11256`..`L11257`). With no child hit it builds the control's screen rectangle from `this+8` (`L11258`..`L11259`) and tests the point against it (`L11260`): a hit returns this control, else 0.
- Callers are the poll at `L11139`, the routine itself (`L11255`) and `L11261` in `R0790`, the tavern click handler of `TOWN-013`. The poll makes one vslot 5 call, to the returned control (`L11140`); it has no backward branch.
- A control whose flag 4 is clear can therefore be returned when the point lies in its rectangle, and `TEXT-105` shows its hint is then removed only by flag 0x20 in the getter.

**Confidence.** High for the enumeration: 12 bodies read whole and listed in the evidence. Medium for the conclusion that no flag takes part: it covers these routines only, the poll's own gate is `TEXT-HOVER-048`'s, and a flag word passed as a parameter would not show as a `+0x18` read.

**Unknown.** The meaning of flag 4 and whether any caller filters the returned control after the poll.

## Character-generation labels

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-CHARGEN-027 | The final character generator has a mixed resource-to-control contract: three text-overlay navigation buttons, one localised caption bitmap, and two five-entry pictorial skill banks. | High | ● active | [EXP-0157](../experiments/EXP-0157-chargen-labels/) |
| TEXT-CHARGEN-028 | The earlier precreation screen binds the name prompt directly, but sex and class are one four-way pictorial choice with no separate text labels. | High | ● active | [EXP-0157](../experiments/EXP-0157-chargen-labels/) |
| TEXT-CHARGEN-029 | Character-generation localisation selects content by root, not label index, and none of the requested static labels is executable-authored. | High | ● active | [EXP-0157](../experiments/EXP-0157-chargen-labels/) |

### TEXT-CHARGEN-027

`R1870` constructs the statistic, card, navigation and skill children and initialises them at
`L11262..L11263`. Navigation construction reads global string slots **238, 239 and 260** at
`L11264..L11265`; the measured EN/RU pairs are `Accept` / `Принять`, `Reset` / `Сбросить`, and
`Back` / `Назад`. Click indices 0/1/2 call continue, reset and back at `L11266`, `L11267`,
`L11268`. The statistic panel instead loads `main.res::graphics\chrgen\leftup.bmp` at `L11269`,
blits it, then draws four formatted statistic values and the remaining-points number. The 160×238
bitmap itself carries EN `Body`, `Agility`, `Mind`, `Spirit`, `Free pool` or RU `Сила`, `Ловкость`,
`Разум`, `Дух`, `Свободные очки`; its hashes differ by root. Slots 15..18 are metadata and slots
155..158 plus 273 are hover prose, not the persistent caption draw. `R0133` constructs
exactly five fighter images (`sword`, `axe`, `Mace`, `Pike`, `Bow`) or five mage images (`fire`,
`water`, `air`, `earth`, `astral`); `R1871` draws images with no font call. Hover index `i`
alone returns slots **171..175** or **176..180** at `L11270..L11271`

**Confidence.** **High for the static draw contract.** The executable binding and event paths
discriminate an overlaid-text model from a bitmap/picture model, while the complete both-root
resource comparison and decoded bitmap provide an independent content witness. No runtime frame is
claimed; transient tooltip reachability remains unwitnessed

### TEXT-CHARGEN-028

the push of 0x464 at `L11272` and the call to `R1481` at `L07730` construct the name-entry child and `L11273`
stores it at owner `+0x1bc`, closing `TEXT-NAMEIN-024`'s Medium surface identification. The draw
reads `[L04369]+0x1f4`, global slot **125**, at `L11274..L11275`: EN `Character name:`, RU
`Имя персонажа:`. The same child's tooltip getter returns slot **256**, EN
`Type character name here`, RU `Введите здесь имя персонажа`. `R1672` loads four
`PreCreate\Heroes` image families (`mf`, `mm`, `ff`, `fm`) and `R1474` draws their states
without a class- or sex-string read. Hit testing produces one value 0..3; acceptance passes the
selected field to `R0591`, which masks `0xc0` and dispatches four character templates. The
earlier confirmation is a byte-identical `PreCreate\ButtonOk.bmp` with baked `OK`; a non-empty name
lets it emit continue message `0x445`

**Confidence.** **High for construction, draw and four-way dispatch.** A model with two labelled
selectors predicts two label sources or text draws and is refuted by the complete control
constructor and draw. The semantic gloss of what the `OK` confirms is not encoded and remains
interpretation

### TEXT-CHARGEN-029

Both roots use the same global string slots and resource paths in the same byte-identical
executable. Their active `main.res` supplies different bytes at every cited label/help slot and
different pixels in `graphics\chrgen\leftup.bmp`; the pictorial class/sex and skill resources and
`ButtonOk.bmp` are byte-identical. `R0616` opens `main\id`, reads its last character and
stores digit-minus-`0` at `[L06203]`: `english 0` → 0, `russian 1` → 1. That value gates byte
conversion (`TEXT-LANG-002`, with `TEXT-CONV-001`'s injectivity clause explicitly retracted by
`TEXT-DOM-010`); it does not branch any cited consumer to another index. Static wording is therefore
table bytes or bitmap pixels. Typed names and numbers are generated values, not labels. The seams
differ: wording is positional data; persistent statistic captions require editing a fixed 160×238
image; replacing one of five skill images is data-only, while adding a sixth choice, a third class
bank or separate sex/class controls changes the fixed consumer loops and executable behaviour

**Confidence.** **High for the source and selector mechanism.** Same-index/different-root bytes,
same-path/different-root pixels, identical executable and direct consumers discriminate the
bilingual-table and code-literal rivals. The customisation classification follows the named fixed
loops and files; no save or command format implication was examined

## Character-name entry

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-NAMEIN-024 | The typed-name field is a text-entry class with a hard ten-character cap applied *before* conversion — and `TEXT-IN-005`'s six owners are now all read. | High / Medium | ● active (amended, partially retracted) | [EXP-0143](../experiments/EXP-0143-actor-names/), amended [EXP-0406](../experiments/EXP-0406-precreate-name/EXP-0406.md) |
| TEXT-COLL-025 | A typed name *can* reach a colliding byte at runtime: of 192 reachable glyph records, 48 collide, and 16 of those three ways. | High / Unknown | ● active | [EXP-0143](../experiments/EXP-0143-actor-names/) |
| TEXT-073 | Both traced openings of the pre-create screen load the name field from `main+0x430` after replacing `Unnamed` or `npcnames.txt` entries 20..23 with entry 20, so a new campaign without `-name` opens at EN `Danath`, RU `Данас`. | High / Unknown | ● active (amended) | [EXP-0406](../experiments/EXP-0406-precreate-name/EXP-0406.md) |
| TEXT-074 | A left-button press on hero slot 0, 1, 2 or 3 writes `npcnames.txt` entry 20, 21, 23 or 22 into the name field only when the slot differs from the last pressed one and the text is `Unnamed` or one of entries 20..23. | High / Medium / Unknown | ● active (amended) | [EXP-0406](../experiments/EXP-0406-precreate-name/EXP-0406.md) |
| TEXT-075 | The name field only appends: a byte from `0x20` up goes to the end while the text is under 10 bytes, key 8 removes the last. Nothing selects or replaces, so the first key typed extends the offered name, with no click before (Medium). | High / Medium / Unknown | ● active (amended) | [EXP-0406](../experiments/EXP-0406-precreate-name/EXP-0406.md), [EXP-0808](../experiments/EXP-0808-gaps-town/) |
| TEXT-076 | The caret is `\|` (`0x7c`) appended to the drawn copy of the name, in the name's font and colour; it flips at the first paint more than 500 ms after the last flip, character message under the cap or construction, with no focus test. | High / Unknown | ● active (amended) | [EXP-0406](../experiments/EXP-0406-precreate-name/EXP-0406.md) |
| TEXT-077 | The prompt `main.txt[125]` and the name are left-aligned font4 draws at origin + (224,305) and + (224,321); full-level inks are RGB(65,47,20) and RGB(101,39,61) on the normal ramp, (57,41,17) and (89,34,54) on the low-memory `/18` ramp. | High / Unknown | ● active | [EXP-0406](../experiments/EXP-0406-precreate-name/EXP-0406.md) |

### TEXT-NAMEIN-024

The class's vtable is ~~**`L07728`**~~ **`L07729`** (30 slots, `+0x00..+0x74`);
~~slot 23 (`+0x5c`)~~ slot 29 (`+0x74`) is
`R1480`, eighteen instructions read whole: `L11276` loads the string pointer at `+0x60` (the MFC
`CString`'s `m_pchData`), `L11277` compares the 32-bit length field at offset −0x8 with 0xa (its `nDataLength`) and exits on greater-or-equal →
**return 0, the keystroke is discarded**; otherwise `L11278` calls `R1517` — the input converter
— and `L11279` calls `R1872`, which sets a caret-blink pair (`+0x70 = 1`,
`+0x74 =` ~~`GetTickCount`~~ `timeGetTime`), tests the byte against 0x20 with a carry exit so **every byte below `0x20` is dropped**, and
appends through `CString::operator+=` at `L11280`. `R1873` is backspace — `Left(len-1)` —
dispatched from `R1874` on key **8** and no other. `R1154` on the same class returns
`stringTable[256]` when its owner's `+0x1e0` is non-zero, and index 256 of `TEXT-STRTAB-023`'s table
is the character-name hint. So the cap is on the **stored byte length**, and because the converter
is one byte in, one byte out, ten characters and ten bytes are the same limit in either language.
**The six owners of `R1517`** (`EnumRefs callto:R1517`: 6 hits, 6 owners, 0 orphan), each
read: `R0780` and `R1852` convert a keystroke only to compare it with `this+0x74`
(`R1852` also accepts `0x0d`) — hotkey matchers that store nothing; `R1223` converts
whole strings out of an array of **0x104**-byte records into a list control ~~— a file browser, so one
owner really is a file read~~; `R1267` ~~appends into a width-measured, wrapping multi-line
buffer~~; `R1258` appends any byte `>= 0x20` with **no** length cap; and `R1480` is the
capped field. That closes the Medium `TEXT-IN-005` published about itself

**Confidence.** **High** for the cap, the drop-below-`0x20` rule, the backspace key and the six
owners' shapes (every one is a cited instruction from a routine read end to end, and the enumeration
names its instrument with 0 orphan) / **Medium** that this class is the *character-name* field: the
tie is `R1154`'s tooltip index plus the corpus fact that all ten shipped hall-of-fame names
are nine characters or fewer, which is consistent with a cap of ten but does not discriminate it
from any larger cap. A screen that instantiates the class was not traced

**Amended.** EXP-0406 (`TEXT-075`, `TEXT-076`; [`retracted.md`](retracted.md), PARTIALLY
RETRACTED) corrects three words of the mechanism. The 30-slot table starts at `L07729`
(`EnumRefs vt:L07729:30`); `L07728` is its slot 6, so the entry `L11281` that holds
`R1480` is slot 29 (`+0x74`), the character slot of `TOWN-211`'s message map. The caret
stamp calls `[L00849]`, which the image's import table binds to WINMM `timeGetTime`;
`GetTickCount` is `[L11282]`, which neither `R1875` nor `R1872` calls. The cap,
the drop below `0x20`, the backspace key, the tooltip index and the six owners stand. The Medium
surface identification was closed by `TEXT-CHARGEN-028`'s `L07730` construction; `TEXT-075`
reads that construction against this vtable.

**Amended.** By `TEXT-242`: `R1267` inserts at the caret of a one-line field and refuses a byte that no longer fits; `R1223` lists connection names and reads no file. The two former descriptions are withdrawn ([`retracted.md`](retracted.md), PARTIALLY RETRACTED).

### TEXT-COLL-025

Composing the input map (`TEXT-IN-005`) with the display map (`TEXT-DOM-010`) over what a keystroke
can store under selector 1: `0x00..0x7F` passes both untouched; `0x80..0xBF` is stored unchanged;
`0xC0..0xEF` is stored as `0x80..0xAF`; `0xF0..0xFF` is stored as `0xE0..0xEF`. Stored `0xC0..0xDF`
and `0xF0..0xFF` are therefore **unreachable** through the keyboard. At the draw, stored
`0x80..0xAF` becomes records 144..191, stored `0xB0..0xBF` becomes records 144..159, stored
`0xE0..0xEF` becomes records 208..223. Enumerated over all 256 typed values: **192** distinct
records are reachable and **48** of them collide. Records **160..191** take two typed preimages
each, `0x90..0xAF` and `0xD0..0xEF`; records **144..159** take **three**, `0x80..0x8F`, `0xB0..0xBF`
and `0xC0..0xCF` — the first and third colliding at the *input* converter and the first and second
at the *display* converter, and the third is the CP1251 block carrying the first sixteen Cyrillic
capitals. So 64 typed values are lost, the same 64 `TEXT-ALIAS-011` counts, but spread over 48
records rather than 64 pairs, because the input converter folds a second pair on top of the display
converter's. Two different names can be drawn identically, with no clamp and no substitute. The two
cross-language cases fall out of the same table: **a Latin name on the Russian install is safe**
(every byte below `0x80`, both maps identity), and **a Cyrillic name on the English install** takes
the non-1 selector where both maps are the identity, so a CP1251 byte `0xC0..0xFF` is stored raw and
drawn as record `0xA0..0xDF` — inside the 224-record atlas, so a glyph appears and nothing faults.
This closes the open item `docs/status/text.md` carried, positively

**Confidence.** **High** for the composition and the reachable set (both maps are already published
at High from routines read end to end, and the composition is an exhaustive enumeration over 256
inputs with no free parameter, taken through the one storage path `TEXT-NAMEIN-024` reads) /
**Unknown** which *glyph* each colliding record draws, which is `SPR16A-FONT-020`'s question, and
therefore whether a player would notice. The prediction that would settle it, and what refutes it,
is in the experiment

### TEXT-073

The pre-create screen is `main+0x360`, constructed at `L07694` by `R1473`, which stores
vtable `L07691` (`L07692`) and runs the create routine `R0597` (`L11283`). Its opener
`R0909` has two callers (`EnumRefs callto:R0909`: 2 hits, 2 owners, 0 orphan): `L11284`
in the `0x425` new-campaign arm of `R0701`, and `L11285` in the result router
`R0709`, reached from its detailed-generation arm (`L11286`) and by fall-through from its
`+0x35c` arm when that result is not `0x446` and `main+0x490` bit 2 is clear
(`L11287..L11288`). The opener sets `pre+0x1c4` to a copy of the string at
`main+0x430` (`L11289..L11290`), `pre+0x1d0` to `main+0x65c` (`L11291`) and `pre+0x1cc` to
`main+0x494 >> 6` (`L07690`), then calls `vt+0x80` (`L11292`), the enter routine
`R1475`.

The enter clears both button groups, sets `pre+0x1cc = 0` (`L04519`), lights hero element 0
(`L11293`) and lights difficulty element `pre+0x1d0` (`L11294`). It compares `pre+0x1c4` byte
for byte with `npcnames.txt` entries 20, 21, 22 and 23 and with `Unnamed` (`L11295`); any match
replaces `pre+0x1c4` with entry 20 (`L11296..L11297`). The entries come from `R0668` on
the table object `L11298`, which `L11299..L11300` loads from `main\text\npcnames.txt`; the
index counts CR-terminated lines from 0 (`TEXT-STRTAB-023`). The enter then sets
`pre+0x1d8 = pre+0x1cc` (`L11301`), copies `pre+0x1c4` into the name field through `R1876`
(`L11302`) and sets `pre+0x1e0 = 1` (`L11303`).

On a new campaign `main+0x430` is written by `R1382` (`L09568`) and again by
`R1553` on `main+0x420` with three zero arguments (`L11304..L11305`; `EDI` is zeroed at
`R0701`'s entry, `L11306`, in EXP-0208's committed export, and the path to the switch
does not write it). Both copy the bytes after `-name` in the string `SESS-HERO-013`
reads as the command line, at most 31 bytes, cut at the first space (`L11307..L11308`,
`L11309..L11310`), or `Unnamed` when `-name` is absent (`L11311..L11312`,
`L11313..L11314`). Without `-name` the first opening therefore shows entry 20: EN `Danath`
(`44 61 6e 61 74 68`), RU `Данас` (`84 a0 ad a0 e1`). With `-nameX` it shows `X`; `-name X` stores
an empty string, which the enter keeps.

The detailed screen's Back reopens through `L11285` with `main+0x430` holding the text the
pre-create forwarded (`L11315..L11316`). The enter keeps a typed name, turns any of the five
default texts into entry 20, keeps the difficulty and resets the hero to slot 0, whatever
`pre+0x1cc` the opener copied.

`Master Oberic` (`L11317`) has one reference, `L11318` in `R0597`, which writes it into
`pre+0x1c4`. Both openers overwrite `pre+0x1c4` before the enter, so no traced path displays it.

**Confidence.** **High** for the two traced openings, the replacement rule, the seeding and the
per-root bytes: each step is a cited instruction in a routine read end to end, the caller census of
`R0909` is complete for direct calls, and the entry bytes come from both roots'
`main.res::text/npcnames.txt`.

**Unknown.** What object `R1877` returns: this experiment reads only its `+4`, `+0x70` use
and takes the command-line identity from `SESS-HERO-013`. Whether a path outside `R0909`
dispatches the pre-create's `vt+0x80`: no census of `+0x80` virtual calls was run. The `0x425` arm
posts `0x42f` instead of opening when `main+0x6bc` is 3 (`L11319`); `R1382` stores 2 there
(`L09316`), and the three calls between (`L08431`, `L11320`, `L09569`) were not read. What
`main+0x430` holds when the `+0x35c` route opens the screen was not traced.

**Amended.** By `TEXT-230`: on the new-campaign arm the name is written by `R1382` and again by `R1553` before the page opens. None of the nine stores of `+0x6bc` lies in the three calls between.

### TEXT-074

The pre-create's left-button slot `vt+0x54` is `R1878` (`TOWN-211` maps message `0x201` to
`+0x54`). It calls `R1879(x, y, 1)` at `L11321`, which reads the region code under the
point from `Mask.bmp` (`R1880`) and, for the four hero codes, lights that element and stores
its slot in `pre+0x1cc`: `0x50` → 0 (`L09349`), `0x64` → 1 (`L09350`), `0x78` → 2 (`L09351`),
`0x8c` → 3 (`L09352`). The click routine then switches on the same code (`L11322`). Each hero
arm tests the last pressed slot `pre+0x1d8`, reads the field text (`R1881`) and writes an
`npcnames.txt` entry through `R1876` only when the text equals entry 20, 21, 22 or 23 or
`Unnamed`:

- `0x50`, slot 0, male fighter: skipped when `pre+0x1d8` is 0 (`L11323`); writes entry 20
  (`L11324..L11325`); stores 0 (`L11326`).
- `0x64`, slot 1, female fighter: skipped when it is 1 (`L11327`); writes entry 21
  (`L11328..L11329`); stores 1 (`L11330`, `L11331`).
- `0x78`, slot 2, female mage: skipped when it is 2 (`L11332`); writes entry 23
  (`L11333..L11334`); stores 2 (`L11335`).
- `0x8c`, slot 3, male mage: skipped when it is 3 (`L11336`); writes entry 22
  (`L11337..L11338`); stores 3 (`L11339`).

The store runs whether or not the text was written. `EnumRefs disp:1d8` finds 33 hits in 20
owners; the hits in pre-create routines are these arms and the enter, which stores the entered
slot 0 there (`L11301`), so `pre+0x1d8` holds the last pressed slot. The other 18 owners were not
traced to a pre-create pointer. The field text has five writers (`EnumRefs callto:R1876`: 5 hits,
2 owners, 0 orphan): the enter and these four arms. A typed name survives
every press. The slot meanings are `SESS-HERO-013`'s. From the first opening's text the four
presses leave: slot 0 EN `Danath`, RU `Данас` (no write); slot 1 `Naira`, `Найра`; slot 2
`Reniesta`, `Рениеста`; slot 3 `Fergard`, `Фергард`. The probe reads each entry's bytes on both
roots.

The pointer-move slot `vt+0x4c`, `R1882`, calls `R1879(x, y, flags & 1)` at
`L11340`. A move with bit 0 set over a portrait therefore stores its slot in `pre+0x1cc` without
entering a name arm and without updating `pre+0x1d8`.

**Confidence.** **High** for the four arms, their tests, the written entries and the writer census:
every branch is a cited instruction and the switch table is decoded from the image. **Medium** for
the pointer-move clause: it rests on `TOWN-211`'s `0x200` → `+0x4c` slot and on reading bit 0 of
the move's flags as the Win32 left-button bit, and no drag was observed.

**Unknown.** Whether any of the 18 `disp:1d8` owners outside the pre-create routines writes
`pre+0x1d8` through a pre-create pointer.

**Amended.** EXP-0684 (`TEXT-152`): stores of `pre+0x1d8` in the code zone are 16: 6 in the pre-create enter and arms, 10 in routines of unidentified class (8 through the routine's own `this`, 2 unresolved); the Unknown on a store through a pre-create pointer stands for all ten.

### TEXT-075

The name field is the class whose 30-slot vtable is `L07729` (`EnumRefs vt:L07729:30`: no slot
without a function). Three instructions store that address (`imm:L07729`, `refto:L07729`: 3 hits,
3 owners, 0 orphan): the constructors `R1883` (`L11341`) and `R1481` (`L11342`)
and the destructor `R1884` (`L11343`). `R1883` has no caller. `R1481` has
one, `L07730` in the pre-create's create routine, which builds the field with id `0x464` and rect
(224,310)-(362,337) (`L11344..L11272`) and stores it at `pre+0x1bc` (`L11273`). The text is
the MFC `CString` at `+0x60`.

The class's own slots, each read whole:

- `+0x74`, `R1480` (`TOWN-211`: message `0x102`): returns 0 when the length at `[+0x60]-8`
  is 10 or more (`L11277`); otherwise converts the byte with `R1517` (`TEXT-IN-005`) and
  calls `R1872`, which drops a byte below `0x20` (`L11345`) and appends any other with
  `CString::operator+=` (`L11346`).
- `+0x6c`, `R1874` (message `0x100`): on key 8 calls `R1873`, which replaces the text
  with its `Left(length - 1)` (`L11347..L11348`); every other key returns 0.
- `+0x54`, `R1472`: when the point is inside the field, calls `R1885` on the owner
  with the field (`L11349`), which gives the field the owner's `+0x38` focus; the text is
  untouched.
- `+0x4c`, `R1886`: sets the draw table `+0x64` to `+0x68` when the point is inside the
  field and to `+0x6c` when it is not; `R1875` stores the same table in both.
- `+0x2c` paints (`TEXT-076`); `+0x14` returns tooltip slot 256 (`TEXT-NAMEIN-024`).

The inherited slots `+0x30`, `+0x50`, `+0x58..+0x68` and `+0x70` return without a store
(`R1887`, `R1888`, `R1812..R1889`, `R1890`, `R1891`).
The only other writer found is the setter `R1876` (`TEXT-074`). No routine selects
text, moves an insertion point or replaces the text on a keystroke, so the first accepted keystroke
extends the seeded name. From each seed, typing stops at 10 bytes: EN `Danath` takes 4 more bytes,
RU `Данас` 5; `Naira` and `Найра` 5; `Fergard` and `Фергард` 3; `Reniesta` and `Рениеста` 2. The
cap limits typing only: the setter and the `-name` seed (`TEXT-073`) are not capped.

**Confidence.** **High** for the class identity, the construction census and the edit model: every
class slot is read end to end and every reference census names its instrument with 0 orphan.

**Unknown.** Whether another child of the page takes the key first: the buttons and pictures that `R0597` adds were not read one by one.

**Amended.** EXP-0808 Q19. The frame forwards characters to the root and the page uses the ordinary router. The page `R0597` never sets a focus, so the router asks the children in turn (`R0642`), the name field first among them (Medium, `MENU-086`). With tips on, the tip window is added after the field (`L22654`).

### TEXT-076

`R1892` is the field's paint slot `+0x2c` (`callto:R1892`: the vtable entry `L11350`
only). It reads `timeGetTime` (`L11351`, import slot `L00849`) and, when the caret flag
`+0x70` is set, draws a copy of the text with `|` (`0x7c`) appended by MFC's
`operator+(CString, char)` (`L11352..L11353`); otherwise it draws the text alone
(`L11354..L11355`). The draw is one font4 `vt+0x14` call with the field's table `+0x64`
(`L11356..L11357`, `TEXT-077`), so the caret is a glyph of the drawn string: it starts at the
text's advance sum and takes the text's colour. Font4 record 92 (`0x7c - 0x20`) inks columns 0..2
of rows 0..14, 45 pixels with 13 at level 15, and advances 4. The advance sums of the seeds are EN
`Danath` 54, `Naira` 42, `Fergard` 59, `Reniesta` 63 and RU `Данас` 47, `Найра` 50, `Фергард` 66,
`Рениеста` 72 pixels (`font4.dat` plus spacing 2, `SPR16A-FONT-018`).

After the draw, when `now - [+0x74]` exceeds 500 (`L11358..L11359`, a compare with 0x1f4 then
an exit on below-or-equal), the paint stores `now` in `+0x74` and flips `+0x70` (`L11360..L11361`). The pair is set
to (1, now) at construction by `R1875` (`L11362`, `L11363`; `callto:R1875`: the two
constructors) and by `R1872` before its `0x20` test (`L11364`, `L11365`;
`callto:R1872`: `L11279` only). Every character message under the cap, a dropped control byte
included, therefore shows the caret and restarts its phase; a character message at the cap, the key
8 handler and the setter do not. The paint reads no focus state: its fields are the owner's
`+0x08` and `+0x0c` and the field's `+0x08`, `+0x14`, `+0x60`, `+0x64`, `+0x70` and `+0x74`, so
the caret blinks whether or not the field holds focus.

**Confidence.** **High** for the caret glyph, its position and colour, the 500 ms rule and the
reset sites: the paint and both reset routines are read whole, and the census of each reset routine
is complete.

**Unknown.** How often the pre-create repaints. The flip happens only inside a paint, so each
visible phase lasts 500 ms plus the wait for the next paint.

**Amended.** EXP-0684 (`TEXT-151`): the image imports none of `SetTimer`, `KillTimer`, `timeSetEvent`, `timeKillEvent` (`SESS-TIMER-022`); no idle arm read calls the page; a `CreateThread` thread and `WM_TIMER` handling were not read; the rate stays Unknown.

### TEXT-077

The pre-create paint `R1474` (`vt+0x2c`) draws the prompt at `L11366..L11275`: string
`[[L04369]+0x1f4]`, global slot 125 (`TEXT-CHARGEN-028`), at x = field `+0x08` + screen `+0x08`
and y = field `+0x0c` + screen `+0x0c` - 5, flags 0, table `[[L11367]+8]`, through
`[L06186]`'s `vt+0x14`. `[L06186]` is font4 (`TEXT-API-007`), and its vtable `L11368`
holds `R1854` at `+0x14`. The field paint (`TEXT-076`) draws the name through the same
routine at x = field `+0x08` + screen `+0x08` and y = field `+0x14` + screen `+0x0c` - 16, where 16
is what the glyph sheet's `vt+0x24(0)` returns for font4's 16x16 record 0, with flags 0 and table
`+0x64` = `[[L11369]+8]` (`R1875`). With the field rect (224,310)-(362,337) (`TEXT-075`)
the prompt's cells start at screen origin + (224,305) and the name's at + (224,321).
`R1854` moves x only for flag values 1 (right) and 2 (centre) and y only for 4 and 8, so
flags 0 is left and top alignment and no text width enters either position. The screen origin is
`[L09808]`, `[L09809]` (`L11370..L07694`, the pre-create's construction), which is
`((W-640)/2, (H-480)/2)` (`SHOP-VIEW-044`): (0,0) at 640x480 and (192,144) at 1024x768, the two
sizes `L11371..L11372` selects.

Every inked literal word of `font4.16a` indexes palette entry 255 except four words at 254 in
record 6 (11,261 words and 4; 193 of 224 records carry ink), and the file is byte-identical on both
roots. The table pointer passed as the fourth argument selects the source table (`SPR16A-078`).
`R0572` fills two 256-entry palettes and builds each ramp with
`R1107(palette, 16, 4, 0)`: `L11373` bytes 0, 1, 2 = (20, 47, 65)·i/255 (`L11374`,
`L11375`, `L11376`) into `[L11367]` (`L11377`), and `L11378` bytes 0, 1, 2 =
(61, 39, 101)·i/255 (`L11379`, `L11380`, `L11381`) into `[L11369]` (`L11382`). Mode 4
(`L10380`) scales every entry by level/16 for levels 1..16, or by level/18 when `[L03346]` is
non-zero (`PAL-MODE4-010`), and packs the three bytes in the order `SPR16A-PAL-008` reads as
`[B,G,R,0]`. A level-15 word reads the table row built with level 16 (`SPR16A-ALPHA-025`). With the
`/16` table (`[L03346]` = 0) that row is `pal · 16/16` and the normal-memory blit adds no
destination term, so the prompt's opaque ink is RGB(65,47,20) and the name's RGB(101,39,61) before
packing; lower levels blend these with the background. `[L03346]`'s only writer sets it when
`GlobalMemoryStatus` reports less than 24,000,000 bytes of physical memory (`PAL-MODE4-010`). A
level-15 word then reads RGB(57,41,17) and RGB(89,34,54) from the `/18` table before packing, and
that branch's blit reads destination row `L` rather than `1+L` (`SPR16A-080`), so it also adds row
15, a sixteenth of the quantized background (`SPR16A-ALPHA-025`). The strings differ by root, EN
`Character name:` with 127 pixels of advance and RU `Имя персонажа:` with 132; placement, font and
colours do not, because the executable and both font4 files are byte-identical across the roots.

**Confidence.** **High** for placement, alignment, font, the two tables, the palette values and
both ramps' level-15 entries: each is a cited instruction or a decoded byte, and the channel order
follows `SPR16A-PAL-008` through the mode-4 arm that also serves file palettes.

**Unknown.** The pixel a display shows: packing uses the framebuffer's channel widths, which are
runtime state. Whether a native original runs with `[L03346]` set, which `PAL-MODE4-010` leaves
Unknown.

## Save-label chooser

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-SAVELABEL-054 | The two-level direct-caller search for the converter and its wrapper finds none of the nine named SAVE/LOAD dialog functions; the later virtual list-row path reaches the converter. | Medium | ● active (amended) | [EXP-0372](../experiments/EXP-0372-save-label-encoding/EXP-0372.md) |
| TEXT-SAVELABEL-055 | Withdrawn: the capped name class was said to be constructed nowhere by a literal vtable store; its vtable is `L07729`, three instructions store it, and `TEXT-075` finds its one construction at `L07730`. | — | ✖ retracted | [EXP-0372](../experiments/EXP-0372-save-label-encoding/EXP-0372.md), retracted by [EXP-0406](../experiments/EXP-0406-precreate-name/EXP-0406.md) |
| TEXT-SAVELABEL-057 | The SAVE label's copy primitive `R1604`/`R1893` (`SAV-LABELTAIL-236`'s NUL-bounded copy into application storage) filters no byte value other than `0x00` within the disassembled range read. | High | ● active (amended) | [EXP-0372](../experiments/EXP-0372-save-label-encoding/EXP-0372.md) |
| TEXT-SAVELABEL-058 | The nine SAVE/LOAD bodies contain no direct call to the catalogued draw entries; the list painter reaches the font renderer and one font1 load is the list's font argument, retracting the reachability and all-fixed-caption clauses. | High | ● active (partially retracted) | [EXP-0376](../experiments/EXP-0376-save-label-draw/EXP-0376.md) |
| TEXT-SAVELABEL-059 | The four MFC `CDC` GDI-wrapper stubs sit at matching offsets in the `CDC`, `CClientDC`, `CWindowDC` and `CPaintDC` tables; `imm:`/`disp:`/`refto:` find no reference to `L11383`/`L11384`/`L11385`/`L11386`, slot 11 of each. | High / Unknown | ● active (partially retracted) | [EXP-0376](../experiments/EXP-0376-save-label-draw/EXP-0376.md), partially retracted by [EXP-0406](../experiments/EXP-0406-precreate-name/EXP-0406.md) |
| TEXT-SAVELABEL-060 | `R0375`, the child-vector-by-id accessor `TOWN-354` reads, sits immediately before the copy `SAV-SAVELABEL-1017` traced into `dialog+0x68`, and it is a system-wide utility, not SAVE/LOAD-specific. | High / Medium | ● active | [EXP-0376](../experiments/EXP-0376-save-label-draw/EXP-0376.md) |
| TEXT-SAVELABEL-061 | The native-control painting inference and outside-image-only EN/RU conclusion are retracted; MENU-122 traces the saved title through the internal list-row font painter. | — | ✖ retracted | [EXP-0376](../experiments/EXP-0376-save-label-draw/EXP-0376.md), amended [EXP-0406](../experiments/EXP-0406-precreate-name/EXP-0406.md) |

### TEXT-SAVELABEL-054

`callto:R0793` finds 3 direct callers; through its only wrapper `R0766`
(`callto:R0766`), 14 more callers, 15 distinct owning functions total (`R0767` and
`R1854` call both the converter directly and the wrapper, so they are counted once, not
twice). None of the nine SAVE/LOAD dialog functions this experiment and `SAV-LABELTAIL-236` traced —
`R1246`, `R1220`, `R0737`, `R1245`, `R1221`, `R0738`, `R0701`, `R1284`,
`R0084` — is among the 15. `callto:` also scans every `.rdata` dword for a literal match to
either function's address; none is found, so vtable-dispatched entry to either is excluded

**Confidence.** **Medium.** A bounded, reproducible, two-levels-deep reverse-direct-call search
(direct callers of the converter, plus callers of its one known wrapper) over a named function
population, with vtable-dispatched entry ruled out by the same scan. It does not establish what
mechanism, if any, draws the label instead — no paint/`WM_DRAWITEM` call chain was traced, and a
caller reached only through a third level, or an indirect call through a pointer not stored in
`.rdata`, would not appear

**Amended.** MENU-122 identifies the additional virtual list-row and font layers
that reach the converter. The named two-level direct-caller census stands; it
is not an absence result for the complete chooser paint path.


### TEXT-SAVELABEL-055

- What stands is the search. No disassembled instruction references `L07728` in the
  1,977,344-byte EN `rom.exe` (`imm`, `disp`, `refto` and `text` modes; EXP-0406 repeats `imm` and
  `refto` with 0 hits), and the same modes find the SAVE dialog's vtable `L06376` at
  `L11387`.
- What fell is the address. `L07728` is slot 6 of the class's 30-slot vtable, which starts at
  `L07729`. That address is stored by the literal-vtable-store idiom in both constructors
  (`L11341`, `L11342`) and in the destructor (`L11343`), and the constructor `R1481`
  is called once, at `L07730`, where the pre-create screen builds its name field (`TEXT-075`).
- The class is not the save-label producer for that reason instead: its one direct construction
  belongs to the pre-create screen (`callto:R1481` 1 hit, `callto:R1883` 0 hits).

**Confidence.** The High was earned for the absence of `L07728` and stated about the class; it
stands only for that address. See [`retracted.md`](retracted.md).

**Amended.** Retracted as a whole by EXP-0406 (`TEXT-075`, [`retracted.md`](retracted.md)). The
withdrawn headline read: "`TEXT-NAMEIN-024`'s capped text-entry class is not constructed anywhere
in the image by the literal-vtable-store idiom every other read constructor in this codebase uses."
Its Medium clause, that a class built by another means would escape the search, was not the gap;
the searched address was.

### TEXT-SAVELABEL-057

The SAVE label's own copy primitive, `R1604`/`R1893` (the function `SAV-LABELTAIL-236`
already named as the NUL-bounded copy into application storage), filters no byte value other than
`0x00` within the disassembled range read.

The byte-wise fallback loop has exactly one value comparison, the zero test of the loaded byte with a zero branch, at
`L11388..L11389`, testing only for the terminator; every byte `0x01..0xFF` it copies is stored
unchanged. Its aligned-dword path uses a separate mechanism, the CRT's standard
`0x7efefeff`/`0x81010100` zero-byte detector plus four byte selectors
(a test of each of the four bytes of the loaded dword: the low byte, the next byte, and the masks 0xff0000 and 0xff000000) — five value-bearing tests,
not one, each locating the terminating `0x00` rather than filtering byte content; this detector's
full shape is visible within the committed evidence in the adjacent routine at `L11390..L11391`,
syntactically identical CRT machinery not itself on this call's executed path. The committed
disassembly range (`R1604..L11392`) stops before the primitive's own executed instance of this
detector (beginning `L11393`) completes; the function's own tail through its `RET` was not read
here. This is the opposite of `TEXT-NAMEIN-024`'s capped field, which drops every byte below `0x20`
and caps stored length at ten — the SAVE label path has neither rule in the range read. A live
corpus witness is `SAV-SAVELABEL-1018`

**Confidence.** **High** for the instruction read within the captured range: every test located is a
terminator/zero-byte-position test, none a value filter, and the byte-wise loop's single
zero test of the loaded byte is the only comparison gating what gets stored. The primitive's own tail beyond
`L11392` was not read

**Amended.** `SAV-1576` (`EXP-0681`) narrows the sentence "the SAVE label path has neither rule": the key route `L19793` drops codes below `0x20` before the character reaches the label text; the copy primitive of this card does not.

### TEXT-SAVELABEL-058

The literal-reference and font-global observations below are a bounded
search record. They do not exclude the virtual list-row painter MENU-122
positively traces to the internal font renderer. The struck classification
of the eighteen font-global loads is partially retracted.

`callto:R0767`/`callto:R1854`/`callto:R1250` (the font-atlas draw functions and glyph blit
already established for other text surfaces) find, in the whole 1,977,344-byte image, exactly one
reference each — the function's own vtable slot on its owning font object's table
(`L11394`/`L11395`/`L11396`), never a literal call site; the same `.rdata` scan that catches
vtable-slot stores finds no second reference. `refto:` (validated against a known-good control
before use: `callto:L11397` finds 0 hits for `GetDC`, whose caller `R1894` is already named
in `EXP-0355`'s own committed evidence, showing `callto:` alone would silently miss every import
call — `refto:` correctly finds it) for the six GDI-text imports this image actually links
(`ExtTextOutA`, `TextOutA`, `TabbedTextOutA`, `DrawTextA`, `GetTextExtentPoint32A`,
`GetTextExtentPointA`) finds callers in seven functions system-wide — four MFC `CDC` wrapper stubs
(`R1895`/`R1896`/`R1897`/`R1898`), `CDC::FillSolidRect` (`L11398`, itself implemented
with `ExtTextOutA`, an MFC idiom not this codebase's own), and two further unidentified functions —
`R1899` (reached only from `R1900`, four literal sites) and `R1901` (the sole
caller of `GetTextExtentPointA`; its own callers were not searched by this experiment) — none of the
nine SAVE/LOAD dialog functions among them, and neither `R1900`'s own callers nor
`R1901`'s were searched, so an unsearched path from the nine reaching either through a
further level is unfound, not excluded. Within the nine functions, the only references to any of the
four known font-object globals (`font1`..`font4`, `L03615`/`L02677`/`L10053`/`L06186`) are
eighteen occurrences (six in `R1220`, seven in `R1221`, five in `R0701`)~~ of one
repeated idiom — load the font1 pointer, then a compile-time-constant caption selector (a pushed
index `0x97`/`0x1d`/`0x90` into the caption-lookup accessor `R0668`, or, for `R0701`,
a fixed `+0x34c` displacement off a second string-table global) into a control-construction helper —
a fixed-caption/warning control, not a per-item draw call; none reads a loop variable, list index,
or the label buffer~~. The remaining two of the nine dialog functions, `R1246` and
`R1245`, carry no reference to any of the four font-object globals at all
(`evidence/disasm-ctors.txt`)

**Confidence.** High for the recorded literal-reference counts. The former
Medium inference that neither catalogued renderer is reached is retracted.
The classification of all eighteen loads as fixed-caption controls is
retracted.

**Amended.** MENU-122 follows the chooser list vtable and font vtable to the
internal glyph path. In `R1221` the font1 load at `L13391` is pushed
as the font argument of list constructor `R0762`, called at
`L13378`; the constructor stores it in list `+78` at `L13392`, and the
list row painter later draws each saved title with it (MENU-121, MENU-122).
That load is a construction-time font argument, not a fixed-caption control
and not a direct per-item draw call. The other seventeen loads are not
reclassified. The raw search counts stand.


### TEXT-SAVELABEL-059

The four MFC `CDC` GDI-wrapper stubs this image links (`R1895`/`R1896`/`R1897`/`R1898`,
wrapping `TextOutA`/`ExtTextOutA`/`TabbedTextOutA`/`DrawTextA`) sit at matching offsets across four
near-identical vtables (`L11383`/`L11384`/`L11385`/`L11386`), identical over the 20 slots
read (`vt:` dumped 20 slots per base, spacing `0x80` between bases; 20 is what was read, not a
measured total table length)~~, and none of those four vtables is constructed anywhere in the
image — extending `TEXT-SAVELABEL-055`'s vtable-never-constructed pattern from the character-name
class to this GDI-wrapper family~~.

`callto:` for three of the four wrappers (`R1896`/`R1897`/`R1898`) finds exactly four
`RDATA-SLOT` entries each (one per vtable, at matching offsets) and no literal caller; the fourth,
`R1895` (the `TextOutA` wrapper), was not reverse-searched by `callto:` in this experiment, but
the same four `vt:` dumps place it at slot `+0x38` in all four vtables. `imm:`/`disp:`/`refto:` for
all four ~~vtable base~~ addresses find 0 hits each across the whole image, the same three-mode
idiom `TEXT-SAVELABEL-055` used for its own control case. `refto:L11398` (`CDC::FillSolidRect`, the one
function in this family with a real body) also finds 0 callers anywhere

**Confidence.** **High** for the search (three modes times four addresses, one reproducible
process, zero hits; the `vt:` slot pattern shown for all four wrappers, and `callto:` literal-caller
absence measured for three of the four; `R1895`'s own literal-caller count was not separately
measured). ~~**Medium** that this makes the family unreachable: the same caveat
`TEXT-SAVELABEL-055` already named applies unchanged — an immediate in undisassembled bytes, or a
class constructed some other way, would not appear~~

**Unknown.** Whether a constructed `CDC`, `CWindowDC` or `CPaintDC` object reaches one of the four
text wrappers on a save-label path.

**Amended.** EXP-0406 ([`retracted.md`](retracted.md), PARTIALLY RETRACTED) withdraws the
never-constructed clause and its Medium. The four searched addresses are slot 11 (`+0x2c`) of
tables that start `0x2c` lower, at `L07723`, `L07724`, `L07725` and `L07726`
(`vt:` 31 slots each). The dword before each start is an RTTI locator whose type descriptor names
`.?AVCDC@@`, `.?AVCClientDC@@`, `.?AVCWindowDC@@` and `.?AVCPaintDC@@`, and the four wrappers are
slots 25..28 (`+0x64..+0x70`) of every table. Each start is stored by its constructor (`L11399`,
`L11400`, `L11401`, `L11402`) and its destructor (`L11403`, `L11404`, `L11405`,
`L11406`). `callto:` finds six calls to the `CDC` constructor `L11407`, three of them from the
other three constructors; three to the `CWindowDC` constructor `L11408`; two to the `CPaintDC`
constructor `L11409`; and none to the `CClientDC` constructor `L11410`. The `CPaintDC` call at
`L07727` is in `R1479`. `callto:R1479` finds only the `.rdata` dword `L11411`, the
last of six dwords at `L11412` that read `0x0f`, 0, 0, 0, `0x0c`, `R1479`: the layout of
an MFC message-map entry binding message `0x0f` (`WM_PAINT`) to that routine.
`TEXT-SAVELABEL-055`, the pattern this card extended, is retracted. The zero-hit search stands for
the four interior addresses only.

### TEXT-SAVELABEL-060

`R0375` — the child-vector-by-id accessor `TOWN-354` already reads (walks the child vector at
`this+0x1c`, returns the child whose `+0x4` equals the passed id) — sits immediately before the copy
`SAV-SAVELABEL-1017` already traced into `dialog+0x68` at the SAVE dispatcher's rename-commit
handler. This experiment adds that the same accessor is a system-wide utility, not
SAVE/LOAD-dialog-specific.

`callto:R0375` finds 189 call sites across 54 distinct owning functions image-wide,
`R0738` among them (three sites: `L11413`/`L11414`/`L11415`, using tags `4`/`1`/`3`);
at the `L11414` site the returned child's own vtable slot `+0x3c` is then called indirectly
(an indirect call through offset +0x3c) before the already-published copy into `dialog+0x68` at `L08783`
(that copy's fixed-capacity source is `SAV-LABELTAIL-236`'s 256-byte stack buffer, not re-measured
here). The returned child's concrete class/vtable identity — narrower than `TOWN-354`'s own scope,
which already places it in the dialog's own child vector — and the `+0x3c` method's own body were
not located in this experiment

**Confidence.** **High** for the accessor's body, established by `TOWN-354`. **Medium** for the
genericness count measured here (a named, reproducible, whole-image `callto:` search) and for "this
accessor feeds the already-published copy": the call ordering and tag values are a direct
instruction read, but the returned child's concrete class and the `+0x3c` method's own body were not
traced, so whether it reads back already-rendered widget state or something else remains open

### TEXT-SAVELABEL-061

The native-control elimination is retracted. MENU-122 traces the saved
header title into the list string bank and through its virtual row painter
to the internal font renderer and byte converter. Identical executable
bytes do not exclude locale-dependent font or text resources.

**Amended.** The native-control inference and the claim that locale differences
must occur outside this image are withdrawn. The prior statement and grades
are recorded in [`retracted.md`](retracted.md); the positive path is MENU-122.


## Help text

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-086 | `main\text\help.txt` is read once at startup as one NUL-terminated string into the global string object at `L06232`, outside the sixteen-file line table, with no code-page pass at load. | High | ● active | [EXP-0437](../experiments/EXP-0437-f1-help/) |
| TEXT-087 | Both roots' `help.txt` are CRLF-terminated paragraph lines with no other control byte and no NUL; EN is 965 bytes of 7-bit text in 35 pieces, RU 1313 bytes with 837 high bytes of 34 values in 39 pieces. | High | ● active | [EXP-0437](../experiments/EXP-0437-f1-help/) |
| TEXT-088 | Help is wrapped at 408 px by the dialogue splitter and wrapper, overflows the 12-line body on both roots, and is rewrapped at 382 px beside a scroll bar; it is not paged. | High / Medium | ● active (amended) | [EXP-0437](../experiments/EXP-0437-f1-help/) |
| TEXT-089 | Each root's `help.txt` holds exactly one doubled tilde and no lone tilde, so help draws one literal `~` glyph and never reaches the underline arm; the OK label holds no tilde. | High | ● active | [EXP-0437](../experiments/EXP-0437-f1-help/) |

### TEXT-086

- The startup routine `R0326` pushes `L06232` and the literal at `L11416` (`main\text\help.txt`, between the `main\text\heropicture.txt` and `main\text\main.txt` literals) at `L11417`/`L06250` and calls `R1293` (`L11418`). The sixteen-file table loads that follow (the table receiver, the path push and the call to `R0661`, `TEXT-STRTAB-023`) do not include it.
- `R1293` opens the node (`R0535`), takes its size (`R0721`), allocates size plus 1 (`R0722`), reads the whole payload (`R0533`), stores a NUL at `buffer[size]` and copies the buffer into the string object (`R1774`, `R0525`). Nothing splits the text into lines, and no `R0793` call lies in the routine.
- `L06232` has four references image-wide (`EnumRefs refto:L06232`, 4 hits, 4 owners, 1 in orphan code): the load push, two stubs that load the receiver `L06232` at `L11419` and `L11420` (the object's destructor call), and the single read at `L06231`, the help case of `MENU-051`. Help is the only consumer.
- The converter acts at draw time (`TEXT-CONV-001`), so the stored bytes are the file's bytes.
- Each root's `main.res` holds exactly one entry named `text/help.txt` (`tools/helptxt`).

**Confidence.** High: the load routine is read whole, the reference enumeration names its instrument and returns one reader, and the file population is a listing of both roots' archives.

### TEXT-087

- Instrument: `tools/helptxt` over each root's `main.res`, which prints counts, never text. Both files end with `CRLF`; bare CR 0, bare LF 0, NUL 0, other control bytes 0.
- EN: 965 bytes, 34 `CRLF`, 35 pieces on splitting at `CRLF`, 131 space bytes, no byte at or above `0x80`. The two empty pieces are the last two (a blank line before the final `CRLF`). Longest piece 60 bytes.
- RU: 1313 bytes, 38 `CRLF`, 39 pieces, 157 space bytes, 837 bytes at or above `0x80` taking 34 distinct values, and the first byte is above `0x80`. The two empty pieces are piece 1 (a blank line after the first line) and the last (the file ends after one `CRLF`). Longest piece 61 bytes.
- The files therefore share terminator, container and markup, and differ in language bytes, blank-line placement (EN trailing, RU after the first line) and line counts. All 837 RU high bytes lie in the converter's source set for the Russian selector, `0x80..0xAF` and `0xE0..0xEF` (`TEXT-DOM-010`, `TEXT-FIT2-013`): 0 occurrences fall outside it.
- `help.txt` carries no section, page or escape marker other than the doubled tilde of `TEXT-089`.

**Confidence.** High for the census: each figure is a direct count over the archive entry of each root, with the output committed. The meaning of a byte (which glyph a high byte draws on the Russian selector) is `TEXT-CONV-001`'s, not re-derived.

### TEXT-088

- The body control of `MENU-052` gives the text to `R0726`: the splitter `R0792` cuts at `CRLF` and trims left, the wrapper `R0727` fits words to the width with the measure `R0766` over font 1's `.dat` advances plus spacing 2 (`DLG-LINE-038`, `TEXT-079`).
- Instrument: a transcription of that splitter, wrapper and measure in `tools/helptxt`, over each root's `font1.dat` and `help.txt`, no emulation. Wrap width 408 (body rectangle width). EN: 33 non-empty pieces wrap to 35 lines; RU: 37 pieces wrap to 47 lines. No wrapper stall on either.
- `R1184` compares the line count times the line height with the body height 211 (`MENU-052`): 35 lines against 211 EN, 47 against 211 RU, a scroll bar on both. The width then drops by `0x1a` to 382 and the text is rewrapped: EN 35 lines (widest 376 px), RU 48 lines (widest 365 px). The comparison does not change with the line height read (15 or 17): 35 lines times 15 is 525.
- Arithmetic only: with 12 visible lines, lines minus visible would be 23 (EN) and 36 (RU). No routine read sets the scroll bar's range, so that formula is an assumption.
- Each paragraph's first line is indented 10 px and every line except a paragraph's last and the final line is justified (`DLG-LINE-038`), with a 1 px shadow. No key or marker pages the text.

**Confidence.** High for the pipeline and the scroll decision (routines read whole, the decision holds for any line height read). Medium for the exact line counts and the 12-line window: the wrapper is transcribed from its listing and checked against the dialogue rules, not emulated, and the body height is derived arithmetic (`MENU-052`).

**Unknown.** Native floating-point justification (`DLG-LINE-038`'s Unknown applies). The scroll bar's range and initial position are read in `MENU-079`.

**Amended.** The scroll bar's range is read: `R0730` passes lines minus visible plus 1 to the bar (`MENU-079`), so the top position runs 0..23 for EN and 0..36 for RU, starting at 0. The 23 and 36 above are no longer an unread formula.

### TEXT-089

- Instrument: `tools/helptxt` byte census. EN `help.txt` holds two `~` bytes at offsets 103 and 104; RU holds two at offsets 95 and 96. Each pair is adjacent, so the file holds one doubled tilde and no lone tilde.
- By `TEXT-079` a doubled tilde draws one literal `~` glyph and the loop skips the partner, and the underline arm runs only for a lone tilde. Help never reaches the arm. The measurer counts a doubled tilde once, so the wrap widths of `TEXT-088` treat the pair as one glyph.
- The first line of `dialogs.txt`, the OK label, holds no tilde in either root (length 2 EN, 7 RU).
- This extends the tilde census of `TEXT-079`, which covered the five dialogue families and one button label: it adds `help.txt` and the OK label for both roots.

**Confidence.** High: a direct byte count over the file of each root. The glyph drawn follows `TEXT-079`'s High clause.

## Spellbook item card

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-090 | For an item whose stream carries kind 42, the formatter appends a spell fragment to the name line, ` of <spell>` EN and ` с заклинанием <spell>` RU, and adds no prefix to the buffer it composes. | High / Medium | ● active | [EXP-0438](../experiments/EXP-0438-resolver-regen-card/) |
| TEXT-091 | The spell name in that fragment is line `spell id - 1` of `main\text\spell.txt` (28 lines on both roots), inserted unchanged; EN and RU differ only in text-file content, since `rom.exe` is identical and holds the one format literal. | High / Medium | ● active | [EXP-0438](../experiments/EXP-0438-resolver-regen-card/) |
| TEXT-092 | The formatter gives classes other than `0xe00` a new spell line and magic header; packed class `0xe00`, including Scrolls, takes the inline fragment and suppresses that header. | High / Medium | ● active (partially retracted) | [EXP-0438](../experiments/EXP-0438-resolver-regen-card/), [EXP-0578](../experiments/EXP-0578-scroll-descriptions/) |

### TEXT-090

- `R0964` sets the buffer at `L04995` to the empty string
  (`L11421`). It looks the item's code word `item+0x06` up in the name map
  `L04790` (`L11422`..`L11423`, `ITEM-DISPNAME-036`), copies the found
  name into the buffer (`L11424`..`L11425`), then loops over the attribute
  stream once per entry, the count being the byte at `item+0x09`
  (`L04992`..`L11426`, `L04924`..`L04994`). Each pass reads a tag byte,
  forms `tag - 1`, indexes the byte table `L04646` (limit `0x32`,
  `L11427`) and jumps through the dword table `L04647` (`L11428`).
- Tag 42 (`teachSpell`, `ITEM-EFFKEY-147`) is table entry 4, `L11429`. The
  arm reads one stream byte, the spell id; loads `main[90]` and `main[91]`
  from the shared string array `[L04369]` at `+0x168` and `+0x16c`; takes
  the spell name as line `id - 1` of the table object `L11145` through
  `R0668` (`L11430`..`L11431`); and calls the formatter
  `R1196` with the literal `L11432`, ` %s %s%s`
  (`L11433`, `L11434`). The arguments are `main[90]`, the spell name,
  `main[91]`. The result is appended to the end of the buffer
  (`L11435`..`L04996`). The literal has a leading space and no `#`, and the
  name line carries no text before the name from this arm, so the fragment
  continues the name line.
- Strings (`tools/spellcard`, both roots, 274 `main.txt` lines): EN `main[90]`
  is `of` and RU `main[90]` is `с заклинанием`; `main[91]` is empty on both. The
  five book codes `0xe13`..`0xe17` name `Book` in EN and `Книга` in RU. An
  item named Book that carries kind 42 therefore reads `Book of <spell>` in EN
  and `Книга с заклинанием <spell>` in RU.
- The formatter has four call sites: `L04927`, `L04925`, `L04926` and
  `L04928` (`EnumRefs callto:R0964`, 0 orphan hits). The hover painter
  splits the buffer at `#` (`TEXT-HOVERPAINT-053`). The other three painters
  were not read.

**Confidence.** High for the composition: the arm, its pushes, the literal and
the append are cited instructions read whole, and the name copy precedes the
loop. Medium for what a player sees, because only the hover painter's
treatment of `#` is established and that painter was not traced for this card.

**Unknown.** Whether a non-hover painter inserts a title or a break around the
buffer; the three other callers were not read. Which shipped item rows carry
kind 41 or kind 42: no evidence file lists the stream of any row, so which kind
a shipped book uses, and so whether a shipped book card shows this fragment, is
open.

### TEXT-091

- The spell id byte is one-based: the arm decrements it (`L11430`)
  before the table call. The table object `L11145` is
  `main\text\spell.txt` (`L11436`; `L11437` is `spells.txt`,
  `L03191` `stats.txt`, `L11438` `main.txt`; `TEXT-STRTAB-023`). The
  accessor `R0668(table, i)` returns that table's line `i`
  (`UNIT-NAME-039`).
- Both roots carry 28 `spell.txt` lines; row lengths are 4..21 characters EN
  and 4..23 RU, one line per spell and no per-case column. The formatter has
  no second index, so the RU row is shown in the form it is stored in, after
  `с заклинанием`.
- `rom.exe` has one SHA-256 on both roots (`inputs.tsv`), so the format
  literals `L04998`..`L04649` are identical; the only EN/RU difference
  in the card is the content of the text files.

**Confidence.** High for the row selection and for the absence of a case-form
choice. Medium for the grammatical form of any one RU row: the rows were
counted and hashed, not read for inflection, and the card shows whatever form
a row holds.

### TEXT-092

**Amended.** TEXT-128 partially retracts the Book-only and non-Book classification. The test is packed class 14, which also includes ordinary Scrolls. The retained instruction, literal and painter-scope facts below stand; references to a Book identify an example of that class rather than its entire membership.

- Tag 41 (`castSpell`) is table entry 3, `L11439`. It reads the spell id and
  tests the item class `item+0x06 & 0xf00` against `0xe00`
  (`L11440`..`L11441`). For class `0xe00` it takes the ` of` form of
  `TEXT-090` (`main[90]`, `main[91]`, literal `L11432`;
  `L11442`..`L11443`). For any other class it loads `main[92]` and
  `main[93]` (`+0x170`, `+0x174`) and the literal `L11444`, `#%s %s%s`
  (`L11445`..`L11446`), which starts a new line with the verb word. EN
  `main[92]` is `casts` and RU `main[92]` is `с заклинанием`; `main[93]` is
  empty on both.
- The marker tag `0x33` (51) is table entry 7, `L11447`. For class `0xe00`
  it skips to the loop tail (the zero branch to `L04924` at `L11448`). For any other class it
  appends the literal `L11449`, `#`, then `main[189]` (`+0x2f4`,
  `L11450`): EN `Magic:`, RU `магия:`. The writer emits the marker first in
  every stream built by `R0998` (`ITEM-152`), so a non-book card
  carries `#Magic:` before its spell lines.
- The other literals the arms use are `L04998` `#%s %+d`, `L11451`
  `#%s: %d` and `L04649` `#%s %d`; they are not part of this question.

**Confidence.** High for the arms and literals, read whole. Medium for the
on-screen result, for the reason in `TEXT-090`.

**Unknown.** Which other effects a Book row carries, and so whether a shipped
book card has lines beyond the fragment.

## Notice and pause lines

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-094 | `main.txt[119]` is the Pause panel's body text: one load of slot 119 exists among the 30 hits for displacement or immediate `0x1dc`, in the Pause arm; it is a modal panel, not a message-line line. | High / Medium | ● active | [EXP-0446](../experiments/EXP-0446-toggle-notice/) |
| TEXT-095 | Slots 94..107 and 218..220 are read by the seven setting arms and slots 108..116 by the speed arms; two other routines have scaled-index loads at those displacements, not traced to their base. | Medium | ● active | [EXP-0446](../experiments/EXP-0446-toggle-notice/) |

### TEXT-094

- Population: `EnumRefs disp:1dc` (25 hits, 20 owners) and `imm:1dc` (5 hits, 5 owners) over the EN `rom.exe`, 0 hits in orphan or undisassembled code, and `refto:L04369` (230 hits, 47 owners, `TEXT-STRTAB-023`). A function can read slot 119 from the shared array only if it is one of those 47 owners; three of the 30 hit owners are (`R1210`, `R0231`, `R1902`).
- `R1210` stores the constant `0x22` into the field at `+0x1dc` (`L11452`), a field write. `R1902` takes the address of `+0x1dc` (`L11453`), the address of a field of its own object. `R0231` loads `[[L04369]+0x1dc]` at `L11454`, inside the Pause arm: it allocates `0x78` bytes, calls `R1179` with rectangle (0x20, 0x30, 0x260, 0x1b0) and shows the panel through `R0361`, the panel `MENU-052` describes. The arm requires `campaign+0x6bc == 2` and `campaign+0x3dc == 1` (`L11455`, `L11456`).
- No toggle or speed arm loads slot 119, and none draws on the Pause panel: the two use unrelated surfaces (`MENU-059`).

**Confidence.** High for the Pause load and for the surface (named instructions). Medium for "the only load": the owner rule excludes the other 27 hits but misses a pointer copied out of the array before use and a load through an index register with another displacement.

**Unknown.** Loads of slot 119 through a copy of the array pointer or a computed index.

### TEXT-095

- Indexed loads at the notice displacements, from `EnumRefs disp:` at 0x178..0x1d0 step 4 and 0x368..0x370, in owners of `refto:L04369`: `R0819` at `L11457`, `L11458`, `L11459`, `L11460`, `L08820`, `L11461` and `L11462` (the seven setting arms), and `R0231` at `L11463` and `L11464` (the speed arms).
- Four further `[base + index*4 + disp]` loads exist at those displacements: `L11465` in `R1207` (`0x1ac`) and `L11466`, `L11467`, `L11468` in `R1211` (`0x1d0`). Those routines are the spellbook hover getter and the generator attribute getter, whose array loads `TEXT-080` and `TEXT-082` read at other displacements (`main[182..187,217]`, `main[155+i]`). The register that holds the base of these four loads was not traced.
- The remaining owner hits at these displacements are stores or fixed-field accesses (for example in `R1474`, `R1902`, `R1210`); they were classified by operand shape, not each traced.

**Confidence.** Medium: the nine arm loads are named instructions; the exclusion of the other hits rests on the owner rule, operand shape and two earlier claims.

**Unknown.** The base register of the four indexed loads in `R1207` and `R1211`, and any array read with a computed index outside the swept displacements.


## Settings dialog strings

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-099 | Game Options reads 28 `dialogs.txt` rows and `patch.txt` rows 52 to 54, and Sound Options reads 20 `dialogs.txt` rows; every cited row exists on both roots. | High / Medium | ● active (amended) | [EXP-0457](../experiments/EXP-0457-settings/), [EXP-0831](../experiments/EXP-0831-options-tips/) |
| TEXT-100 | `tunes.txt` has 21 lowercase `name.wav` keys with titles, identical on both roots; `cutscene.txt` and `cutpaths.txt` have 14 rows each, and the `cutpaths.txt` rows are identical on both roots. | High / Medium | ● active (amended) | [EXP-0457](../experiments/EXP-0457-settings/) |

### TEXT-099

Game Options (MENU-073) reads these `dialogs.txt` local rows: 0, 1, 50 to 59, 60 to 67, 78, 150, 156, 159 to 162 and 164 (28 distinct rows), and `patch.txt` rows 52, 53, 54. Sound Options (MENU-075) reads rows 0, 7 to 21, 23, 75, 143 and 165 (20 distinct rows). Row 0 is the OK caption and row 1 the Cancel caption. The rows come from the text accessor `R0668` on the dialogs object `L06197` and the patch object `L06351`.

Both roots hold 166 `dialogs.txt` rows and 67 `patch.txt` rows, and every cited slot is present in both. Per-slot byte lengths differ by language (for example row 0 is 2 bytes on EN and 7 on RU), so the controls are sized by rectangle, not by text. Slot plus byte-length rows are in `textrows.txt` of the experiment evidence.

**Confidence.** **High** for the slot indices and the presence on both roots (the instruction pushes and the string tables of both roots were compared by index and length). **Medium** for the hint-versus-caption order of each pair, which follows the constructor-argument order of the control classes (MENU-068).
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration. The agreement between the per-root
data stands as corroboration: the string tables are separate files in each root.

**Unknown.** The text of the rows is not compared between languages beyond length; several hint and caption pairs have equal lengths on each root and may be the same string.

**Amended.** By EXP-0831: for the Game Options check boxes the order hint then caption is read to the store of the hint and to the caption setter (`MENU-073`), so it is High there; the pairs of Sound Options stay Medium. In each root lines 52 and 53, 54 and 55, and 56 and 57 are byte-identical.

### TEXT-100

`main/text/tunes.txt` holds one `key=title` row per music track: 21 rows on each root, the keys lowercase and ending `.wav`, identical on EN and RU, every row with a nonempty title. The Sound Options list resolves each candidate name of the player's bank, without its six-character `music\` prefix, to a title through a dictionary built from this table (VIDEO-OPTIONS-057, VIDEO-076). `cutscene.txt` holds the 14 cutscene titles shown in the cutscene list and `cutpaths.txt` the 14 directory names of the movie parts; the latter is not localised (identical rows on both roots, lengths 3 to 7 bytes) and the former has 14 nonempty rows on both. Both are loaded at start (`L11469`, `L11470`) into objects `L11471` and `L11472` (VIDEO-075). The three tables sit in global string order after `npcnames.txt`, at global bases 1245, 1259 and 1273.

**Confidence.** **High** for the row counts, key identity and the load calls. **Medium** that the key lookup is case-folded, which rests on the identity of the lowercase routine and was not traced.

**Unknown.** Behaviour for a candidate with no dictionary row; whether the lookup compares case-sensitively.

**Amended.** `TEXT-344`: a candidate without a row gets an empty line in the list. The name asked for is in small letters and the key is kept as written, so a key with a capital letter is not found (Medium: the comparison of the look-up is the library's).


## Typed byte to font record

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-108 | On the Russian selector a typed `CP1251` byte reaches record `byte − 0x30` over `0xC0..0xEF` and `byte − 0x20` over `0xF0..0xFF`; the offset is not one constant, and font3's 64 records hold none of the 64 bytes. | High | ● active (amended) | [EXP-0488](../experiments/EXP-0488-chargen-atlas/) |
| TEXT-109 | The records the Russian rule reaches draw the typed letter in font1 and font2 (17 of 18 homoglyph pairs pixel-identical, against 4 of 18 at `byte − 0x20`); font4 and font5 follow the same arrangement on advance evidence only. | High / Medium | ● active | [EXP-0488](../experiments/EXP-0488-chargen-atlas/) |
| TEXT-110 | On the English selector a typed byte reaches record `byte − 0x20`; of the 64 `CP1251` bytes `0xC0..0xFF`, 16 draw their own letter, 32 another Cyrillic letter, 16 reach records 192..207 (blank except `ß`). | High / Medium | ● active | [EXP-0488](../experiments/EXP-0488-chargen-atlas/) |

### TEXT-108

- Input conversion `R1517` (`R1517..L11473`, one image on both roots) returns a byte below `0x80` unchanged. At selector 1 (`[L06203]`, `TEXT-LANG-002`) it adds `0xC0` to `0xC0..0xEF` (`−0x40`) and `0xF0` to `0xF0..0xFF` (`−0x10`). The display conversion `R0793` adds `0x30` to `0x80..0xAF` and `0x10` to `0xE0..0xEF` (`TEXT-CONV-001`). The record is the display result minus `0x20` (`L07943`).
- Composed for a typed byte `t` at selector 1: `0xC0..0xEF` is stored `t − 0x40`, drawn `t − 0x10`, record `t − 0x30` (144..191). `0xF0..0xFF` is stored `t − 0x10`, drawn `t`, record `t − 0x20` (208..223). `evidence/cp1251-map-ru.tsv` lists all 128 typed bytes `0x80..0xFF` per font with the stored byte, the drawn byte and the record.
- The input conversion covers only bytes typed through the six owners `TEXT-NAMEIN-024` counts. A shipped string byte reaches the display conversion alone: stored `0x80..0xAF` gives record `byte + 0x10`, `0xE0..0xEF` gives `byte − 0x10`, other bytes `byte − 0x20`.
- Fonts 1, 2, 4 and 5 have 224 records (`font3.16` has 64: trailer `0x40`, 1073 bytes), so all 64 typed Cyrillic bytes reach a record inside those four tables. In font3 all 64 reach records 144..223, outside its table, with no clamp (`TEXT-INDEX-003`).
- Over the 18 Latin and Cyrillic homoglyph pairs of `SPR16A-FONT-020`, the best single constant `k` in `record = t − k` over `k = 0..255`, counting records 96..223, is `0x30` with 13 of 18 pixel-identical in font1 and font2. The converters as read give 17 of 18 (`TEXT-109`).

**Confidence.** **High** for the arithmetic: both converters are read whole and the table is enumerated over all 256 typed values.

**Unknown.** The code page of the byte the keyboard layer hands to the input conversion. The image names none. The two input ranges equal the Cyrillic positions of `CP1251`, and the stored result equals the positions of `CP866`, so `CP1251` is a naming convention for the measured ranges. Whether a given Windows installation delivers `CP1251` bytes to the field was not observed.

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the two converters read whole and the enumeration of all 256 values.

### TEXT-109

- Method: for each of the 18 pairs (A/А through x/х), the record reached by the typed Cyrillic letter under a rule is compared cell by cell with the Latin letter's record in the same font. `evidence/cp1251-test-ru.txt` lists every pair.
- font1: the converters as read give 17 of 18 pixel-identical (`М` differs by 2 cells), `byte − 0x20` gives 4 of 18, `byte − 0x30` 13 of 18, `byte − 0x10` 0 of 14, `byte − 0x40` 0 of 18. font2: 17 of 18 (`М` differs by 25 cells), 4, 13, 6 of 14 and 0 of 18.
- font4 and font5 draw Cyrillic in a different style from Latin: 5 of 18 and 0 of 18 under the converters, 3 of 18 and 0 of 18 under `byte − 0x20`. The pair test does not discriminate there. The `.dat` advance of the 64 Cyrillic records correlates with font1's at the same record (Pearson r 0.822 font4, 0.593 font5) more than at any of the 63 other cyclic alignments (largest 0.553 and 0.336). The Latin control over 52 records gives 0.833 and 0.724. For font2 the same-record r is 0.370 and the shift-by-32 alignment, which swaps the capitals with the lowercase, gives the same 0.370, so the advance test does not discriminate there and font2 rests on the pixel pairs.
- The arrangement is the same on both roots. The 64 Cyrillic records (144..191, 208..223) have identical decoded glyph hashes and advances in all five fonts on EN and RU. RU `font2` differs from EN `font2` at 35 records, 96..122, 128..133, 193 and 207, each blank with advance 0 in RU; none is a Cyrillic record. The RU `font2.dat` therefore differs from the EN file.
- `font5` is loaded by nothing in the install (`SPR16A-FONT-018`); its row is a property of the file.

**Confidence.** **High** for font1 and font2: 17 pixel-identical pairs at the converter records against 4 at the unconverted records, with the capitals in alphabet order over `0xB0..0xCF` (`SPR16A-FONT-020`). **Medium** for font4 and font5: the advance profile of the 64 records matches font1's at the control's strength, but a correlation does not name a letter. The pair identity of `М` is not exact in font1 or font2.

**Unknown.** The letter drawn at each record in font4 and font5 by pixel evidence. Which text surface draws with font3, which holds no Cyrillic record.

### TEXT-110

- Selector 0, the English `main/id` (`english 0`): both conversions return their argument, so a typed byte `t` reaches record `t − 0x20`. A typed `CP1251` byte `0xC0..0xCF` reaches records 160..175, which hold Р..Я. `0xD0..0xDF` reaches 176..191 (а..п). `0xE0..0xEF` reaches 192..207. `0xF0..0xFF` reaches 208..223 (р..я).
- Counts over the 64 typed bytes `0xC0..0xFF`: 16 draw their own letter (`0xF0..0xFF`), 32 draw another Cyrillic letter (А..п draw Р..п of the arrangement, shifted by 16 letters), and `0xE0..0xEF` reach the blank region. In font1, font4 and font5 records 192..207 are blank except 193 (`ß`): 15 blank and one `ß`. In EN `font2` record 207 also carries a glyph, so 14 blank, `ß` and one other glyph.
- Reading `0xC0..0xFF` as the 64 Latin-1 characters `À..ÿ`, none reaches a record whose arrangement label is that character: 0 own, 15 blank, 49 another label (`evidence/cp1251-test-en.txt`).

**Confidence.** **High** for the records and the blank states, which are measured. **Medium** for the letter named at each record in font4 and font5 (`TEXT-109`).

**Unknown.** Whether any shipped EN text holds a byte `0xC0..0xFF`: the census of `TEXT-ALIAS-011`'s evidence found 58 high bytes in two EN text nodes, which this experiment did not re-run.

## Tip text nodes and the text-node reader

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-111 | Each installed locale ships 20 tip nodes in `main.res`: 11 under `text/tips/` and `text/battle/m10/tips01..07` and `m20/tips01..02`; every tip popup text is one of them, and `patch.res` holds no tip node. | High | ✔ promoted (branch candidate) | [EXP-0506](../experiments/EXP-0506-tips-state-machine/) |
| TEXT-112 | The text-node reader `R1293` has 16 rel32 call sites in 14 functions: 11 read a tip node and 5 read the title, briefing map, help, objectives and document nodes. | High | ✔ promoted (branch candidate) | [EXP-0506](../experiments/EXP-0506-tips-state-machine/) |

### TEXT-111

The nodes, per locale, with size in bytes (EN/RU):

- `text/tips/`:
  - `chrgen1f` 416/323, `chrgen1m` 415/376, `chrgen2` 258/321;
  - `chrsel1` 168/149, `chrsel2` 199/165, `chrsel3` 160/147;
  - `inn` 443/421, `shop1` 208/150, `shop2` 222/183;
  - `town` 444/493, `training` 505/368.
- `text/battle/m10/tips01..07`: 161/150, 119/94, 111/96, 220/223, 101/111, 161/155, 125/146.
- `text/battle/m20/tips01..02`: 77/82, 61/81.

Hashes and line counts are in the evidence. Each of the 11 room and generator paths is one image string with exactly one reference, a push before the reader. The battle nodes are reached only through the format `main\text\battle\m%d\tips%02d.txt` at `L13519`, which also has one reference (`TRIG-TIPS-087`). `patch.res` holds only `patch.txt` on both roots. The popup's own captions are `main.txt` lines 127 "Close" and 128 "Show tips next time" (`MENU-137`). No installed `tips` node exists for another mission. A `tips=N` value for which no node ships reads nothing.

**Confidence.** High: complete container walk on both roots and complete raw dword scans of the 13 tip string addresses.

### TEXT-112

The tip sites are:

| site | node |
|---|---|
| `L13520` | `chrgen1m` or `chrgen1f` |
| `L13521` | `chrgen2` |
| `L13522` | `chrsel1` |
| `L13523` | `chrsel2` |
| `L13524` | `chrsel3` |
| `L13525` | battle tips |
| `L13526` | `inn` |
| `L13527` | `shop1` |
| `L09824` | `shop2` |
| `L13528` | `town` |
| `L13529` | `training` |

The other five sites:

- `L13530`: title;
- `L13531`: briefing map;
- `L11418`: `help.txt`;
- `L13532`: objectives, into `L13533`;
- `L13534`: documents.

The image holds no raw pointer to `R1293`. This count corrects TOWN-188's "remaining callers" clause ([`retracted.md`](retracted.md)).

**Confidence.** High: a byte-level rel32 scan of `.text` with every hit inside the recursive map.

## ROM1 cast damage and duration sources

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-117 | The ROM1 popup can disagree with applied damage or lifetime through byte power, target resolution, separate HP arms and separate counters; its record formulas do not prove cast equality. | High / Medium | ✔ promoted (branch candidate) | [EXP-0535](../experiments/EXP-0535-cast-damage-source/) |

### TEXT-117

For the fold's client skill/Mind bytes, popup power is
min(u8(skill+Mind-30),100). For ordinary caster+68 zero, Apply power is
clamp(s16(skill)+s16(Mind)-30,0,100), using live actor values. With unchanged
values in 0..100, sums 0..29 give popup power 100 and cast power 0; sums 30..200
give equal power. For wider client bytes use the modulo 256 expression:
sums 286 and above can wrap again (TEXT-097). The alternate caster+68
power is signed16 and unclamped; fill uses its low byte while status arms
use the full signed value. A changed caster/client snapshot can also differ.

For equal power 0..100, the row-driven harmful ids 1,2,3,9,13,14,21 copy the
same encoded B/S formula that feeds the popup's minimum B and maximum B+S.
That is agreement on the pre-resistance pair, not on HP removed: the
Fire Ball 2 area path first divides a copied B/S by the product of two
target virtual+1c byte results; the unit path uses MAGIC-301's target resistance; the building path tests
spread and subtracts five. Random draws and word HP storage further
separate a range caption from a landed result. Pure elemental accuracy
does not veto this damage. For Heal 6 and positive S, the minimum requested
amount is B+1, and missing-HP capping can reduce it. Fire Sacrifice 4 and
Poison 8 display no positive damage pair but use MAGIC-302's separate HP
operands. Non-book Drain 11 is outside the offered-id answer.

For ordinary protections 5/10/16/22, Shield 18, Bless 23, Haste 24 and
Invisibility 15 with equal inputs, popup and applied word use the same
encoded duration formula. Equality of exact floating boundaries is not
proved without the native pow/control-state contract. Stone 20 additionally
applies signed target Earth resistance; for ordinary r0..100 the resulting
word can differ by floor(D*(100-r)/100), replacing zero by one.

Wall 3/19 and Freezing 7 have an area counter 240+trunc(16*power/10).
Light 12 has 320+trunc(16*power/10). These agree with their popup counter
formula at equal inputs, but Freezing's inner status counter is 320 and
Light's is 16. Poison 8 instead shows u16(T(5*16*pow(1.025,popupPower)))
while its area counter is 240+trunc(16*power/10) and inner continuous
counter 128. Meteor 21 has a popup counter 160+trunc(16*popupPower/10),
but distribution 5 explicitly starts a staged area at counter zero; its
total lifetime is Unknown. Fire Sacrifice 4 and Acid 9 also use that staged
path and have no popup duration. Others have no duration line.

The conditional counter mismatches are arithmetic inequalities between
these named operands, not evidence of native elapsed seconds. Even when
the initial words agree, refresh/last area attachment or the ordinary
timer's counter>9600 guard can change the applied lifetime (MAGIC-304).

**Confidence.** High for encoded power conditions, local formula inputs
and counter stores. Medium for full popup/cast/parser/receiver joins,
reusing TEXT-080, TEXT-081, TEXT-096 and TEXT-097. No engine comparison
or runtime population is part of this result.

**Unknown.** Reach of the low-sum/wrapped actor population, native pow
boundary outputs, client-refresh chronology and staged total lifetimes.
An admitted character/client trace, bounded pow/control-state witness and
stage-helper decode would settle these.

## Map header text fields and tag outputs

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-MAPCORP-119 | The 38 EN and 34 RU maps have 90 and 91 nonempty, non-default slot fields. | High | ● active | [EXP-0567](../experiments/EXP-0567-map-texts/) |
| TEXT-TAGFIELDS-120 | The part parser passes five-byte numeric substrings and retains absent tips. | High / Medium | ● active | [EXP-0567](../experiments/EXP-0567-map-texts/) |
| TEXT-BROWSER-121 | The map browser rewrites description LF to # up to NUL without selecting a slot. | High / Medium | ● active | [EXP-0567](../experiments/EXP-0567-map-texts/) |

### TEXT-MAPCORP-119

The fixed walk covers every loose recursive ALM and every scenario.res ALM
member in both measured installs: 38 EN and 34 RU, with 28 archive members
per root. All 72 record chains tile; all 72 type-0 payloads are 632 bytes.
The measurement uses seven 64-byte fields at payload+0xb8+64*i, numbered
0..6, with the text measurement limited to 52 bytes from field+12.
It stops at the first NUL or the field boundary. It does not establish that
these bytes reach a text consumer.

- EN: 266 slots, 14 exact program-text "<None>" defaults, 162 empty,
  90 other nonempty fields; 252 non-default fields when empties count.
- RU: 238 slots, 10 defaults, 137 empty, 91 other nonempty fields;
  228 non-default fields when empties count.
- Nonempty/non-default counts by slot 0..6 are EN 9, 10, 9, 11, 23, 8, 20 and
  RU 9, 10, 9, 11, 23, 9, 20. Each root has 32 fields without NUL inside 52 bytes,
  on the same six archive members: 31, 71, 81, 90, 121, 131.
- EN names/descriptions have maximum lengths 21/36; RU 14/11. All names
  and descriptions terminate inside 64 bytes. Slot lengths span0..52.
  These are measured lengths, not authored or accepted limits.
- Both roots have five tilde bytes: one in slot 2 and four in slot 3.
  Each is the last byte of its measured span. That span can end at NUL
  or the fixed field boundary; this is not proof of a terminal tilde sent
  to a draw routine. No name or description contains tilde.
- ASCII-lowercased closed angle spans in these fields contain zero
  occurrences of each of the fifteen parser token names. The 14 EN/10 RU
  closed spans are the default marker. There are zero unterminated angle
  spans. CR counts are 13/13; LF counts are 0/1.
- All EN loose slots are default or empty. RU LUMOIR.ALM has one nonempty
  byte in slot 5, which corrects ALM-META-028's standalone generalization.

**Confidence.** High for this fixed, bounded byte measurement: every selected
input is hashed, every record and field is retained, and all zero counters
are emitted. The generator output reproduces against committed Git blobs.
No grade is assigned to a slot's authoring intent or runtime visibility.

**Unknown.** Slot consumers outside the previously measured holder set;
whether any measured nonempty or unterminated field is interpreted as text.

### TEXT-TAGFIELDS-120

The complete body R0712 reads panel+0x74 and scans NUL-terminated
bytes for angle tags. Its fifteen program-text search literals are part=%d,
npc=, iamfemale, iammale, iammage, iamfighter, npcalive=, npcdead=, female,
male, mage, fighter, sound=, tune= and tips=. The full literal table and
body were read from the EN image, byte-equal to the RU image.

The npc= arm passes a substring length 5 starting at match+4 to L16002.
The npcalive=/npcdead= arms pass length 5 at match+9. The tune=/tips=
arms pass length 5 at match+5. Each numeric path calls R1270 with program
text "%d"; none checks that call's return. The parser does not preinitialize
the supplied tune output on its matched arm. When its tune search returns
-1, it stores -1 to that output. When its tips search is negative, it leaves
panel+0x80 unchanged. Successful tag processing can therefore update outputs
before the later LF scan returns 0 for an absent header LF.

A missing closing '>' before NUL returns 0 before the tag copy. Unknown tag
content has no dedicated rejection branch; the fixed substring predicates
still determine whether the part is accepted. Missing LF returns 0. For an
accepted part, the body begins after LF and ends at NUL or the backward-found
CR before the next '<'; the backward scan has no body-start check
(DIALOGUE-068). No local byte path interprets a multibyte encoding.

**Confidence.** High for own-body branches, constants, stores and unchecked
helper returns. Medium for interpreting substring/search/conversion results:
L16002, R0996, R1270 and lowercase helper R0723 were not read here.
The previously established tag vocabulary and its conditional grades stand.
A five-byte request is not proof of five successful numeric digits.

**Unknown.** Malformed numbers, absent delimiters inside sound values,
locale-sensitive lowercasing and helper allocation failures. Audible tune
selection remains VIDEO-MUSIC-009's existing result; the music player was
not re-read. No new end-to-end High rests on these unread helpers.

### TEXT-BROWSER-121

The complete R0479 body requests a 64-byte name and 512-byte text
block, then calls R1774 for entry+4 and entry+8 respectively. Its text
rewrite loop at L16003 stops at the first NUL; LF becomes byte 0x23.
Every other byte passes that loop unchanged. No branch selects one of
the seven metadata slots. R1774 was also read whole: it computes a
length through IATL16001 for a non-null source and passes source/length
to R2037; TOWN-393 already establishes the owned-string copy at High.

**Confidence.** High for the complete browser body's rewrite and absence
of a slot selector in that body. Medium for the complete file-to-display
route, which depends on unread virtual stream methods and the message
delivery boundary retained by ALM-MAPLIST-310. Both program images are
byte-equal, so this is one code population.

**Unknown.** Other slot readers. The fresh scans retain952 displacement,
247 immediate, 184 direct-call and 2 dword matches, mostly unclassified.
They cover linear decoded .text and unaligned dwords in .rdata/.data.
They are not a reader census and do not strengthen the prior holder-set
negative to an image-wide absence. Copied pointers, computed offsets,
indirect calls, computed jumps, bulk copies and other tables remain open.

## Ordinary Scroll description contract

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-127 | The ordinary Scroll description writer transports the low bytes of spell and stored power; tag 50 fills its own Spell directly, without the actor-power fold or a 0..100 clamp. | High | ✔ promoted (branch candidate) | [EXP-0578](../experiments/EXP-0578-scroll-descriptions/) |
| TEXT-128 | Ordinary Scrolls take the packed-class-14 inline spell fragment and suppress the magic heading; localized names and fragments come directly from retained itemname.txt, spell.txt and main.txt rows. | High | ✔ promoted (branch candidate) | [EXP-0578](../experiments/EXP-0578-scroll-descriptions/) |
| TEXT-129 | The complete retained Scroll arm appends damage, range, duration and one special caption in that order, with distinct zero tests and literal formatting; it has no mana or caption-217 call. | High | ✔ promoted (branch candidate) | [EXP-0578](../experiments/EXP-0578-scroll-descriptions/) |
| TEXT-130 | Scroll damage uses the filled byte minimum B and spread S from TEXT-096 and emits main[118] as B-(B+S) only when S is nonzero; exact native floating boundary outputs remain unproved. | High / Medium | ✔ promoted (branch candidate) | [EXP-0578](../experiments/EXP-0578-scroll-descriptions/) |
| TEXT-131 | For class-14 Scrolls, main[123] displays the nonzero filled range byte: the row's low-byte base plus floor(bytePower/30), or floor(bytePower/3) for spell 26, with byte wrapping. | High | ✔ promoted (branch candidate) | [EXP-0578](../experiments/EXP-0578-scroll-descriptions/) |
| TEXT-132 | Scroll duration prints the filled word times 0.0625 with %5.1f; spell 20 first takes floor(D/7)+10 when `L06743` is 4, own TCP/IP. Leaving the session keeps the 4 (High), so a later campaign in the same run shows that value (Medium). | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-0578](../experiments/EXP-0578-scroll-descriptions/), [EXP-0808](../experiments/EXP-0808-gaps-town/) |
| TEXT-133 | The Scroll arm calls six TEXT-081 helpers in order 182,185,187,183,186,184; each nonzero result replaces one shared caption, so the last wins, and helper 217 is absent from this arm. | High | ✔ promoted (branch candidate) | [EXP-0578](../experiments/EXP-0578-scroll-descriptions/) |
| TEXT-134 | The 27-by-100 ordinary Scroll matrix yields 5400 localized static predictions; two arithmetic models disagree on 76 spell/power pairs, so neither a native numeric oracle nor a stock distribution is established. | High / Medium | ✔ promoted (branch candidate) | [EXP-0578](../experiments/EXP-0578-scroll-descriptions/) |

### TEXT-127

ITEM-152's complete retained writer emits marker 51, then kind 41 with byte Effect+0x40, followed by tag 50 with byte Effect+0x42. The formatter's kind-41 arm saves the unsigned spell byte; tag 50 reads an unsigned power byte, constructs that Spell and calls its fill directly (L05001..L16147). It does not call either actor-power preparation path. The stored signed16 Effect power therefore supplies p = storedPower & 255 to this descriptor, independently of ordinary-constructor eligibility.

**Confidence.** High for this writer-to-formatter transport and the complete local tag-50 call path. A full-word display-power model contradicts both byte loads. The source population is the retained whole item formatter, effect writer and Spell fill family, not an image-wide producer search.

**Unknown.** Other descriptor producers and runtime reachability of arbitrary descriptors. Wider stored-word values are synthetic transport controls, not ordinary generated stock.

### TEXT-128

The five retained Scroll templates use MagicItems rows 14..18 and packed class 14. Their name-key rows resolve through the retained raw EN/RU text bytes. Both kind 41 and marker 51 test packedCode & 0xf00 against 0xe00. Class 14 selects the inline literal ` %s %s%s`, using main.txt[90], spell.txt[spellByte-1] and main.txt[91]; the marker adds no magic heading. Both locale suffix rows 91 are empty. Other packed classes use main[92]/[93] with `#%s %s%s` and the marker's main[189] heading. TEXT-092's Book-subtype restriction is partially retracted; its literal and branch facts stand.

The text-identity evidence binds all selected raw CP866 strings by locale, table, index, byte count and SHA-256. No case inflection or reconstructed translation is part of this path. The localized name tables, including singular spell.txt rather than spellbook spells.txt, are the authority. The input executable SHA-256 is shared by both locales and supplies one code witness.

**Confidence.** High for the retained key-to-class join, byte-table selection, literal arguments and localized raw-text identities. A Book-only subtype model contradicts the packed-class comparison and the Scroll keys.

**Unknown.** Actual caller/painter framing and visibility. A composed string is not a native screenshot.

### TEXT-129

Tag 50 constructs four CStrings at baseline stack slots 0x34 (damage), 0x1c (range), 0x38 (duration) and 0x10 (special). The append sequence at L16148, L16149, L16150 and L16151 concatenates them in that order. Each value literal begins with `#`, which is a separator in the established hover painter. Damage tests byte +0xf, not B or B+S. Class-14 range tests byte +9. Duration tests word +0x10. Zero omits the corresponding line; a caption helper runs only for its nonzero result.

Damage uses `#%s: %d-%d`; range `#%s: %d`; duration `#%s: %5.1f`. A duration below 100 may therefore have an extra padding space after the literal's existing space. The complete retained arm has no mana-label lookup and no call to the caption-217 helper. These negative clauses cover this arm, not every original description producer.

**Confidence.** High because the complete local control flow, destinations, literal pushes and append order discriminate all-field, spellbook-equivalent and differing-order models. Source labels are main[118], [123] and [124].

### TEXT-130

Let p be unsigned byte power, f = binary64(p/30+1), and T the inherited truncating conversion of TEXT-096. For positive row parameter 16, B=u8(T(p16*f)), else zero. For positive parameter 17, S=u8(T(p17*f-B)), else zero. The subtraction uses the already narrowed B. The formatter reads B and S unsigned, computes B+S without narrowing their sum, and formats main[118] with those two endpoints only if S != 0.

The selected EN/RU Spells populations contain 28 matching numeric rows; damage bases are positive for ids 1,2,3,6,9,11,13,14,21 and absent for the other 19. The matrix uses the stored binary64 factor and preserves an independent decimal80 countermodel. For id 3/power 10 its predicted S differs, 3 versus 2. No model is labelled native output.

**Confidence.** High for the encoded formula, widths, row selection, predicate and endpoints. Medium for numeric binary64/decimal80 predictions because native intermediate precision is not established. The two data queries are one locale comparison, not two independent code proofs.

**Unknown.** Native x87 entry/control state and exact conversion-boundary results. Applied damage and popup equality are separate questions; TEXT-096's universal cast clause remains partially retracted under TEXT-117.

### TEXT-131

The range base is u8(p6). For spell 26 the fill adds floor(p/3); for other ids it adds floor(p/30) only when the base is nonzero. The result is stored as a byte. The formatter's class-14 branch displays that nonzero byte under main[123], without a min-max range or actor-selection fold. For the selected rows the base is zero for ids 4 and 18 and nonzero for the other 26. The ordinary 5/99 witness predicts range 8.

For other packed classes the retained branch constructs an item by the packed code and reads its +0x50 byte instead. It does not read the filled Spell range for that branch. That path and custom-code reachability are not a Scroll eligibility rule.

**Confidence.** High for the branch, integer division, byte stores and finite selected row population. The byte-power and filled-record alternatives are directly discriminated by retained instructions.

### TEXT-132

The filled duration word D follows TEXT-096. With positive p14, id 15 uses u16(T(min(1.05^p*3*16,65000))); other ids use u16(T(1.025^p*p14*16)). Otherwise positive p11 gives u16((p11<<4)+floor((p<<4)/10)); otherwise zero. The retained positive-p14 ids are 5,8,10,15,16,18,20,22,23,24,27,28, and the p11-path ids are 3,7,12,17,19,21.

After fill, the formatter tests global dword L06743 == 4 and spell id == 20. On that branch it replaces D with u16(floor(D/7)+10). Only then does it test the word for zero and format main[124] using `#%s: %5.1f`. The item-specific multiplier was independently queried at VA L16152 in the shared image: .rdata, file offset 1674856, binary64 0.0625. The prior spellbook scalar occupied another address and was not substituted as evidence.

The completed existing-project reference query returns five READ references in four owners and no orphan references for this address. It supplies no writer, initializer, semantic name or ordinary-single-player link. The immediate-text view returned zero with a zero-padding blind spot and is not an absence proof. Partial-overlap, computed-pointer and bulk-copy routes remain outside that bounded search.

**Confidence.** High for encoded formulas, the scalar, the local global/id predicate, integer transform, literal precision/width and the writers of the global. Medium for exact floating and one-decimal predicted outputs and for the campaign after a network game, which is composed and not seen.

**Unknown.** Nothing the question asks.

**Amended.** EXP-0808 Q23. What the player sees: after own TCP/IP was chosen, a campaign started in the same run of the program shows Stone Curse with the short duration (Medium). At power 99 the two values of the word are 1844 and 273. Start-up join and host by TCP pass 4 to the setter `L24985`, the connection page the kind chosen. The global has four stores: `L27947` and `L27948` with the argument, `L27949` and `L27950` with 5. The one with 5 at the end of an object runs from the setter and the destructor `L27951`; the end of a session (`R1668`) does not write the global.

### TEXT-133

The item arm calls helpers L11153, L11156, L11157, L11154, L11158 and L11155. These select labels 182,185,187,183,186,184, respectively. TEXT-081 supplies their ordinary power 0..100 arithmetic: id 24 returns floor(p/15)+1 and ids 7/28 its negative for 182; ids 5/10/16/22 return floor(p/2) for 183; ids 12/17 return -(floor(p/30)+1) for 184; id 23 returns floor(4p/5)+20 for 185; id 27 the same for 187; id 14 returns min(floor(p/20)+2,7) for 186. Other ids return zero. In particular the item path can show id 17 and 27 captions, unlike the narrower spellbook cell table.

All six Format calls replace baseline slot 0x10. At the first call the displayed stack displacement 0x18 follows two PUSHes, so it is the same destination. The last nonzero result wins. Labels 185/187 use `#%s: +%d%%`, 183 uses `#%s: +%d`, and 182/184/186 use `#%s: %d`. The six finite helper id sets are disjoint on the selected rows, so corpus agreement alone cannot distinguish a shared destination from six independent appended destinations; stack data flow does.

No call to helper L11159 (217, id 18) occurs in this complete local arm. Powers above 100 in the separate descriptor controls do not acquire a new helper-domain guarantee from the ordinary formula authority.

**Confidence.** High for the item call/label/destination/format contract and the reused TEXT-081 formula scope. No new full-helper census is claimed.

### TEXT-134

The constructor authority is SHOP-CONSUME-073/074: ids 1..27, price-window admission, stored powers 1..min(100,10*floor(max/base)) and later stock draws. The 27*100 matrix spans the constructor-candidate envelope, not every individual price window or observed generated stock. Both locale predictions use raw retained CP866 names and labels. The instrument emits numeric fields, text identities and card hashes as derived evidence; complete localized strings remain private.

The matrix has 2700 spell/power pairs and 5400 localized predictions, plus 200 private id-20/global-4 variants. There are 140 separate transport/fill controls across ids 1..28 and powers 0,101,255,256,-1. Slow 28 and those stored-power values are not asserted ordinary stock. ITEM-192/193's named 5/99 placed/saved inputs are not a broader census. For 5/99 both arithmetic models predict range 8, word 5532 and caption 183 value 49; its formatted duration prediction is 345.8.

There are exactly 76 matrix rows where binary64 versus decimal80 intermediate arithmetic changes a minimum, spread or duration word. Both values are retained. A matching pair outside this population is agreement of two models, not proof of native precision or printf tie behavior. Native generation timing, exact x87 outputs, all placed/save identities, custom/malformed reachability and painter framing remain Unknown.

**Confidence.** High for finite output counts, controls, source identity and model disagreement. Medium for numerical predictions as a possible native outcome. Constructor facts retain their prior independent authority and scope.

## Spellcaster caption condition

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-135 | The shared unit card draws main.txt slot 190 exactly when the selected drawable has no hero bit, its +0x1c dword is nonzero and the local disclosure selector equals 7. | High | ✔ promoted | [EXP-0627](../experiments/EXP-0627-inn-spellcaster/) |
| TEXT-136 | A raw linear .text decode (554,699 instructions, 23 bytes skipped) has one non-stack +0x2f8 operand, the shared card's slot-190 read; no second direct caption site was found in that population. | Medium | ✔ promoted | [EXP-0627](../experiments/EXP-0627-inn-spellcaster/) |

### TEXT-135

In `R0877` (R0877), EBP is the drawable passed as ECX at entry. Bit 0
of `drawable+0x18c` is tested at `L17079`. A clear bit enters `L17080`.
A set bit passes through the hero rows and reaches `L17081`, whose branch
skips the caption to `L17082`.

At `L17080..L17083`, dword `drawable+0x1c == 0` and local selector
`L != 7` each skip to `L17082`. Otherwise `L17084` reads
`[global text object+0x2f8]`, offset `190*4`, and `L17085` calls text draw
`R0571`. Every nonzero dword qualifies; no mana, mage-bit or class-name
comparison occurs in this caption block. L=15 skips just as L=0..6 do.

`evidence/card-flow-census.tsv` enumerates branch edges and writes overlapping
`[esp+0x14]` over all `R0877..R0916`, including the middle omitted
from the instruction excerpts: 950 instructions, 3,120 bytes, none skipped.
The local entry edges into `L17080` are the taken branch at `L17086`
and fall-through at `L17087`. The four dword selector-slot stores are
`L17088`, `L17089`, `L17090` and `L17091`; none occurs later in
this routine. The census retains the selector reload at `L17092`.

The selector's owner, visibility, table-nibble and global-override inputs are
those of SAV-996. In the inn, `R1804` selects a mercenary or talk-object
pointer; `R0892` calls this shared card only for a non-null pointer with
`+0x18c & 0x40` clear (`L17093`, `L17094`, `L10185`). These are
additional outer gates. The separate flag at slot 191 is not slot 190.

**Confidence.** High for the local branch predicate: raw instruction operands
and branch destinations were checked with Capstone 5.0.7 and GNU objdump
2.45.1 against executable SHA-256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`.
Both installs contain that one image. This is a static drawing condition;
resource success and actual screen publication are separate boundaries.

### TEXT-136

Capstone 5.0.7 ran a raw linear decode of 1,660,928 `.text` bytes:
554,699 instructions, with 23 bytes skipped. Six operands have displacement
`+0x2f8`: the card read `L17084`, stack LEAs `L17095`, `L17096`,
`L17097` and stack stores `L17098`, `L17099`. The latter five do not
read the global caption object.

A raw scan of every PE section finds five E8 calls to the shared card,
including inn call `L10185`, and no absolute dword naming its entry or
absolute address `L17100`. This complements the direct-displacement
search but does not establish global absence of another caption path.

**Confidence.** Medium for the bounded search result. No repaired Ghidra
project was present in this checkout, and this is not a function-completeness
claim. Linear decoding can miss alternate instruction streams and skipped
bytes. An aliased text pointer, computed slot address, generic indexed
accessor or another resource can evade this search. No second direct site
was found; absence of every indirect or bitmap-rendered copy remains Unknown.

## Pickup refusal text

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-137 | The pickup refusals are program text, the same bytes in EN and RU: `Sack not found at ` with the decimal column, a comma and the decimal row, or `Invalid pickup order - no sack there.`; no text table is read. | High / Medium | ✔ promoted (branch candidate) | [EXP-0632](../experiments/EXP-0632-sack-pickup/) |

### TEXT-137

- Order `0x21`'s refusal converts `cmd+0x0c` and `cmd+0x0a` with `R2208`
  (`_itoa` radix 10, `L17221`) and joins `"Sack not found at "`
  (`L04634`, 18 bytes), the column `cmd+0x0a`, `","` (`L17222`) and the
  row `cmd+0x0c` through `L09565`, `L17223` and `R1776`. Session source
  3 passes `"Invalid pickup order - no sack there."` (`L17224`, 37 bytes)
  unchanged.
- Both texts are literals in `rom.exe`; EN and RU share the image (SHA-256
  `942e9b72...`), so a phase-3 Russian host would show the English text. Where
  they go is `ITEM-250`.

**Confidence.** High for the literals, the integer conversion and the pushed
arguments. Medium that the three calls are MFC string concatenations: they
are identified by their argument shape, not read.

## Pre-create repaint source and the command-line hero name

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-151 | The image imports no `SetTimer`, `KillTimer`, `timeSetEvent`, `timeKillEvent` (`SESS-TIMER-022`); the idle selector `R0560` reaches a pacer arm, `L09412` or no arm, and none read calls the pre-create paint: repaint source Unknown. | Medium / Unknown | ● active (branch candidate, amended) | [EXP-0684](../experiments/EXP-0684-rom1-client-editor/) |
| TEXT-152 | `pre+0x1d8` is the last pressed slot, not the name; with no page open the campaign start `R1382` copies the text after `-name` (up to 0x1f bytes, cut at the first space) or `Unnamed` into `main+0x430`. | High / Medium | ● active (branch candidate) | [EXP-0684](../experiments/EXP-0684-rom1-client-editor/) |

### TEXT-151

Instrument: Capstone linear decode of the EN image, passes N21, N23, N24, N25 and N27; counts in `evidence/derived/b5-b14-counts.tsv`.

- Statement. The image imports none of `SetTimer`, `KillTimer`, `timeSetEvent`, `timeKillEvent` (`SESS-TIMER-022`); the idle selector `R0560` reaches a pacer arm, the repaint-only path `L09412`, or no arm (mode 2 with bit `0x4008`).
- No timer import. `SESS-TIMER-022` records no `SetTimer`, `KillTimer`, `timeSetEvent` or `timeKillEvent` in the import table. The message pump sites of the image are `GetMessageA` (IAT `L03393`) at 3 call sites (`L20509`, `L20510`, `L20511`) and `PeekMessageA` (`L09434`) at 14 (`evidence/n23/dwordrefs.tsv`).
- The idle selector. `R0560` (window `w R0560`) loads the frame's `+0x6bc` and tests `3` with `[L00285] != 0` (`L09410`, `L20512`, `L20513`) and sends that case to `R0455`. Otherwise it tests bit 0 of `+0x3dc` (`L03387`); when clear it runs the repaint-only path at `L09412`: `R0192` when `+0x6b8` and the singleton are nonzero, `R0509(0)`, and a virtual call `[obj+0x48](0x402,0,0)` on `[frame+0xbc]`'s object (`L02963..L02964`). When bit 0 is set and `+0x6b8` is zero it calls `R0640` (`L20514`); when `+0x6b8` is nonzero and the mode is 2 with a bit of `0x4008` it runs no arm (`L03332`, `L03333`, `L03334`); otherwise `R0260` or `R0454`.
- The pre-create mode. `R1382` stores 2 in `+0x6bc` at `L09316`. The arms read (`R0260`, `R0454`, `R0455`, `R0640`) and the repaint-only path call no routine of the pre-create page: their calls are `R0147`, `R0509`, virtual `+0x48` and `+0x34` calls, `R0640`'s `0x446` send, `0x45c` post (`PostMessageA`, `L20515`) and `L06753`, `R0611`. The pre-create paint at `L13559` (`TOWN-523`) was not traced to a caller.
- What follows. The caret's phase length (`TEXT-076`) cannot be given in milliseconds. The alternatives named by those four imports are excluded; a thread started through `CreateThread` (`SESS-TIMER-022`, Medium; `SESS-DEFEAT-065`) and `WM_TIMER` handling were not read for pre-create repaints. Idle-driven, message-driven and input-only repaint stay open.

**Confidence.** High for the absence of a timer import (`SESS-TIMER-022`) and for the selector's branches (the routine whole). Medium for "no arm read repaints the page": four arms and one path read whole, but the virtual calls `[obj+0x48]` and `[ecx+0x34]` were not followed into their targets.

**Unknown.** How often the pre-create repaints. The run that settles it: the EN original on the pre-create page with no input, a breakpoint or counter on the page's paint routine (`L13559` lies in it), the count over 10 seconds, then the same with the pointer moving.

**Amends.** `TEXT-076` (its Unknown on the repaint rate is narrowed: no timer, and no idle arm read calls the page).

**Amended.** `MENU-236` (EXP-0703): the repaint-only path's call with 0x402 at `L02963`..`L02964` goes to the
object at `campaign+0xcc` (loaded at `L21678`); `campaign+0xbc` is only the gate tested at `L21677`. The rest stands.

### TEXT-152

Instrument: Capstone linear decode of the EN image, passes N21, N23 and N24; strings by `--cstr`.

- What `pre+0x1d8` holds. `TEXT-074` found the field is the last pressed slot (0..3). Its stores in the code zone are 16 (`evidence/n21/dispstores.tsv`): six lie in the pre-create enter and the four arms (`L11301`, `L11326`, `L11339`, `L11330`, `L11331`, `L11335`) and store a slot; ten lie elsewhere. In those ten the base register is the routine's own `this` copy (`mov esi,ecx` at entry; `L20516`, `L20517`, `L20518`, `L20519`, `L20520`, `L20521`, `L20522`) or `ecx` itself at entry (`L20523`); `L20524` stores through `edx` loaded from `[esi+0x70]` and `L20525` through `eax` loaded from `[esp+0x14]`, unresolved (`evidence/n23/regdefs.tsv`). No store found goes through a pre-create pointer.
- The name with no page. `R1382` (windows `w R1382` and `w L20526`, `R1382..L20527` whole) stores 2 in `+0x6bc` (`L09316`) and tests the command-line text (`[[R1877()+4]+0x70]`) with `R1282` for the three literals `-female` (`L09360`, sets bit `0x80` of `+0x494`), `-mage` (`L09363`, bit `0x40`) and `-name` (`L20528`). When `-name` is found it passes the address of the match plus 5, the buffer `this+0x430` and the count `0x1f` to `L20529` (`L11307..L20530`; `TEXT-073` reads the copy as at most 31 bytes, cut at the first space, and records a second writer of `main+0x430`, `R1553` at `L11304..L11305`), then calls `R1282` for the string at `L20531` (one space) in the buffer and, when found, stores a byte 0 there (`L11308`). When it is not found it copies the string at `L11295`, `Unnamed`, into `this+0x430` (`L11311..L11312`). The routine that writes the name is `R1382`; the buffer is `main+0x430`, where `TEXT-073` and `TEXT-074` place the pre-create's name text.
- The posting arm. After `R1382` the arm at `L20532` tests `[ebp+0x6bc] == 3` (`L11319`) and posts `0x42f` with `PostMessageA` to the window in `[ebp+0x1c]` (`L20533`). `R1382` stored 2 there at `L09568`'s call, and the three calls between (`R0757`, `R1659`, `R0755`) were not read; stores of 3 to `+0x6bc` exist at `L09314`, `L09319` and `L09320`. Whether the posting arm is reached from that arm stays Unknown.

**Confidence.** High for the three literals, the call-site operands of the copy and its cut at the first space as `TEXT-073` grades them, and `pre+0x1d8` being a slot (`TEXT-074`) (each from the listing). Medium that `L20529` copies at most 0x1f bytes and `R1282` finds a substring (named by their argument shape; bodies not read) and that no `disp:1d8` store goes through a pre-create pointer (two stores unresolved; loads were not part of the census).

**Unknown.** Whether `L11319` is reached with 3. The run that settles it: the EN original started from the command line with `-name`, a breakpoint at `L11319`, reading `[ebp+0x6bc]`.

**Amends.** `TEXT-074` (its Unknown on the 18 `disp:1d8` owners: the 10 stores outside the pre-create arms are censused here; the other owners are loads, not read). The slot meaning is `TEXT-074`'s and the `-name` copy is `TEXT-073`'s.

## Documents panel text and typed-character byte

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-139 | The documents panel draws wrapped lines through R1159 with font4, not R0764: width 456, first-line indent 14 px; same justification and no shadow pass (Medium); one font draw per word of a justified line. | High / Medium | ● active | [EXP-0679](../experiments/EXP-0679-rom1-client-ui/) |
| TEXT-140 | In the read route the byte is the WM_CHAR wParam; the import directory has no ToAscii, MapVirtualKey, VkKeyScan or layout entry (CharUpperA, OemToCharA, CharToOemA are imported); thunk callers not enumerated; layout dependence Medium. | High / Medium | ● active | [EXP-0679](../experiments/EXP-0679-rom1-client-ui/) |

### TEXT-139

- Wrap: `R1292` (window `R1161`-`L19641`, the first 256 of the 295 instructions printed; the rest is not cited) sets the document rectangle at `element+0x24` to `(0x5c, 0x48, 0x224, 0x1a0)` = `(92,72)-(548,416)`, 456 wide (`L19642`-`L19643`), reads the text with `R1293` and calls `R0726` at `L19644` with `ECX = [L06186]` (font4, `TEXT-API-007`) and the rectangle pointer; the result is stored in the array at `element+0x10` (`L19645`). The wrapper's own rule is `DLG-WRAP-009`.
- Paint: `R1158` (88 instructions to its `RET`) calls `R2322` at `L19646` with the element `[this+0x68]+0x148 + [this+0xb8]*60` and the panel origin. `R2322` copies the rectangle (`CopyRect`, `OffsetRect` by the origin, imports `L01508` and `L09783`) and calls `R1159` at `L19647` with `ECX = [L06186]`, first line `element+0x38`, last line `first + 0x15` (21 lines), the array at `element+0x10`, ink `[[L11367]+8]` and pitch 0.
- `R1159` (190 instructions, read to its `RET 0x18`): with pitch 0 the pitch is the result of slot `+0x24` of the object at `font+0x4`, the glyph sprite (`TEXT-API-007`) (`L19648`-`L19649`); `y = rect.top + pitch*(i - first)`. A line gets bit 2 (justified) when it is not the last array line and does not end in `0x0d` (`L19650`-`L19651`), bit 1 (paragraph first) when `i = 0` or the previous line ends in `0x0d` (`L19652`-`L19653`). A justified paragraph-first line is drawn by `L19654` at `x = rect.left + indent` with width `rect.width - indent` (`L19655`-`L19656`); a justified other line at `rect.left` through `L19654` (`L19657`-`L19658`); an unjustified paragraph-first line at `rect.left + indent` and others at `rect.left`, through the font's vtable `+0x14` (`L19659`). `indent` is the dword at `[[font+8]+0x80]` (`L19655`, `L19660`).
- The indent value: `font4.dat` dword 32 is 14; `font1.dat` dword 32 is 10, equal to `DLG-LINE-038`'s indent; fonts 2, 3, 5 give 6, 0, 16 (`evidence/pass7-fontdat.txt`, both roots equal). So the documents panel indents a paragraph's first line 14 px, with the justify width reduced by 14.
- Not the dialogue routine: the dialogue lines are drawn by `R0764` through `R0765` and `R0571` (`DLG-LINE-038`). `L19654` (148 instructions) and `R0765` (147) were compared line by line (`evidence/derived/justify-diff.txt`): they differ in the draw call (the font's vtable `+0x14` directly, against `R0571`, which `DLG-LINE-038` reads as shadow then ink), its argument set-up and relocated branch targets. Justification arithmetic was read in `R0765` by `DLG-LINE-038`; for `L19654` it is the equal instruction stream, not a separate arithmetic read.

**Confidence.** High for the call chain, the rectangle, the per-line flags, the indent source and the value 14 (instructions plus a data read of both roots). Medium for "same justify rule" and "no shadow": they rest on the instruction comparison, not on a separate trace of `L19654`'s floating-point path; the draw slot `+0x14` body was not read. The draw count is one font draw per word of a justified line and one per other line, with no shadow pass (Medium: the draw slot `+0x14` body and `L19654`'s arithmetic were not read separately).

**Amends.** None. It adds the first-line indent and the routine identity to `MENU-DOC-009`, which states font 4 and the pitch from the glyph sprite.

### TEXT-140

- Byte path: the frame message map entry for `0x102` is `R0774` (`TOWN-487`), which forwards `0x102` and the character to the root object (window `R0774`); `R0390` routes it (`MENU-179`); the menu button's slot `R1852` converts the byte with `R1517` then `R1173`; the generic button slot `R0780` converts with `R1517` (`MENU-116`, registry).
- `R1517` returns a byte below `0x80` unchanged, then reads `[L06203]`, decrements it and returns unchanged unless it was 1; with 1 it adds `0xc0` to `0xc0`-`0xef` and `0xf0` to `0xf0`-`0xff`. `R1173` branches on the same word: not 1 goes to the CRT `tolower` (`R1174`); 1 adds `0x20` to `0x80`-`0x8f`, `0x50` to `0x90`-`0x9f`, else the CRT (`evidence/pass6.txt`, `TEXT-IN-005`, `TEXT-LOWER-006`). The brief's `[L06203]` was taken to be this word; the listing label was not resolved.
- The word has 4 dword references in the image: loads in `R0793`, `R1517`, `R1173` and one store at `L11052` in `R0616`, which stores `(last character of a string) - 0x30` after a string copy and a `REPNE SCASB` length (`evidence/pass8.txt`, `evidence/pass9.txt`). The string comes from `R0721`/`R0533`, not read. The selector is data-driven, not read from the keyboard.
- Import directory (471 entries, read from the import descriptors): no `ToAscii`, `ToUnicode`, `MapVirtualKey*`, `VkKeyScan*`, `GetKeyboardLayout*`, `GetKeyboardState`, `GetKeyNameText` or `LoadKeyboardLayout`. `TranslateMessage` has 11 slot references: 9 in 8 game-range routines (`R0644`, `L06382` holds two, `R0099`, `R1664`, `R2036`, `R0719`, `R0821`, `R0736`) and 2 in the MFC range (`L19661`, `L19662`); `GetKeyState` has 7, all in `L19663`-`L19664`; `GetAsyncKeyState` has 2 references: the call at `L19665` and a thunk jump at `L19666`, whose callers were not enumerated (`evidence/pass6.txt`). The image does import and call `CharUpperA`, `OemToCharA` and `CharToOemA`; thunk callers and dynamically resolved entries were not enumerated.
- In the read route the byte is the `wParam` that `TranslateMessage` posts as `WM_CHAR`. No table read in that route maps a scancode or virtual key to it. The selector `R1517`/`R1173` converts bytes of `0x80` and above and folds every byte to lower case before the accelerator compare (`TEXT-IN-005`, `TEXT-LOWER-006`).

**Confidence.** High for the import absence set and the selector code. Medium that the byte depends on the active layout: that follows from `TranslateMessage` and the window's ANSI class, which are the operating system's behaviour and were not read from the program; `GetProcAddress`-resolved calls were not enumerated. Unknown for the string behind the selector.

**Unknown.** Which string sets the selector and whether the EN install gives 1. A run of the original with a Russian and a US layout, typing one Cyrillic letter in a text field, settles the layout dependence.

**Amends.** None. It extends `TEXT-IN-005` and `TEXT-LOWER-006`, which left the callers' use open; both are cited in the body.

## The message panel without a first page (EXP-0746)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-266 | A message file with no page 1 opens the panel on the English text `Nothing to say`, in the Russian game too: the literal is in the shared `rom.exe`, font1 draws it, and the letter converter leaves ASCII unchanged. | High | ● active | [EXP-0746](../experiments/EXP-0746-rom1-client-8/) |

### TEXT-266

Listings `evidence/nav/r3-rom1/q6-*.txt`.

- The panel builder `R0695` gives text child 10 a literal. With panel `+0x7c` nonzero it is `L03300` in the rectangle
  128,36,428,172, otherwise `L03301` in 48,36,428,172. Both hold the same 14 characters, `Nothing to say`.
- The show slot `R0710` calls the pager `R0711` and ignores its result. When the lookup for page 1 fails, the pager
  returns 0 at `L23944`, before the one call that would replace the text (`L03673`).
- The literal is not a line of a text resource and no language test guards it. EN and RU run the same `rom.exe`.
- The font is `[L03615]`, font1 (`MENU-084`), whose glyphs and advances are the same in both installs.
- The converter `R0793` changes a byte only with selector `[L06203]` = 1, and then only `0x80..0xaf` and `0xe0..0xef`.
  The 14 characters are below `0x80`, so the Russian game draws the same glyphs as the English one.
- The next click asks for page 2. If the file has one, it replaces the literal (`DIALOGUE-049`).

**Confidence.** High: the literal's two references, the failing path, the converter and the draw are read whole.

**Unknown.** Native pixels, as no shipped file takes this path (`DLG-EMPTY-004`).

**Extends.** `DLG-EMPTY-004`, `DIALOGUE-049`.

## Typed letters and the string comparison's locale branch (EXP-0742)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-242 | Of the letter converter's six callers three store typed text, two match a hot letter, one converts list names. The compare `R0751` pairs lead bytes only under a multi-byte system code page (Medium) and folds no case. | High / Medium | ● active | [EXP-0742](../experiments/EXP-0742-rom1-client-6/) |

### TEXT-242

Listings `evidence/nav/r2-rom1/q5-*.txt` and `evidence/nav/r4-rom1/q5-*.txt`.

| Call | Routine | What it does with the converted byte |
|---|---|---|
| `L11278` | `R1480`, name field `L07729`, slot `+0x74` | appends it while the name is under ten bytes |
| `L23423` | `R1258`, chat line `L06361`, slot `+0x74` | appends it when it is 0x20 or more |
| `L19797` | `R1267`, generic edit `L06349` | inserts it at the caret, after removing the selection |
| `L23424` | `R0780`, push button | equal to `+0x74`: posts the command `+0x70` |
| `L23425` | `R1852`, menu row and Esc-panel button | lowers it with `R1173`; Enter or a match posts `0x47a` |
| `L23426` | `R1223`, connection list | converts each byte of the shown names; nothing is typed here |

- The generic edit measures the new text and drops the byte when the text width plus 8 reaches the width of the field
  (`L23427`..`L19799`). It is a one-line field.
- The push button does not lower the letter. The menu row does.
- `R1517` changes a byte only when it is 0x80 or more and the text selector `[L06203]` is 1.
- Comparison. `R0751` tests `[L03507]`. At 0 it compares bytes and returns -1, 0 or 1.
- At any other value it takes the lock 0x19 and reads units: a byte whose bit 2 is set in the table at `L13237`
  joins the next byte into one 16-bit unit; a lead byte before the end of the string counts as the end. Units are compared
  as numbers. No case is folded in either branch.
- The list's names come from `L23113`: a first entry "TCP/IP" and the entries that the callback `L23220` adds through
  slot `+0x8c` of the object at `+0x188`.
- The program's other compare, `R0911`, does fold case: with `[L23428]` at 0 it folds the letters A to Z
  (`L23429`..`L23430`). Its locale branch was not read.
- `[L03507]` is set by `L23431`. Its two direct calls both pass -3, the system code page (`L23432`, `L23433`). It
  becomes nonzero only for a code page with multi-byte characters. Under a single-byte page such as 1251 or 1252 the
  byte branch runs.

**Confidence.** High for the six routines and both branches, all read whole. Medium for the names of the surfaces: "chat"
and "connection" come from the function registry and older cards. Medium that no other call sets the code page.

**Amends.** `TEXT-NAMEIN-024`, `MENU-107`.

## Console record text, document line ends, the tune tag and the creature card headings (EXP-0733)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-206 | The client dispatcher `R0509` draws the text of record 0x91 as a map message line for 10000 ms, a console reply (sender 0) in ramp `L03668`. The server sends it to each connection whose word `+8` is nonzero (a player id: Medium). | High / Medium | ● active | [EXP-0733](../experiments/EXP-0733-rom1-client-3/) |
| TEXT-207 | No `.txt` document of the RU (435) or EN (424) archives has a bare CR or a bare LF. 258 RU and 273 EN documents end in CRLF, one to seven of them, and the splitter `R0792` makes no line of that ending. | High / Medium | ● active | [EXP-0733](../experiments/EXP-0733-rom1-client-3/) |
| TEXT-208 | A part tag `tune=N` with N >= 0 sends no message: `R2331` starts a fade and fixes music track N for each later track change, until the next music-list replace or the sound dialog clears the mode. No shipped part has it. | High / Medium | ● active | [EXP-0733](../experiments/EXP-0733-rom1-client-3/) |
| TEXT-209 | With no bit of 0x11 in `+0x18c` (a creature) both card headings are `main.txt` slot 28, the left one from level 7; with one (hero, Human) the left is slot 27. Hover from level 6: left 188 or 168, right 169. | High / Medium | ● active (amended) | [EXP-0733](../experiments/EXP-0733-rom1-client-3/) |

### TEXT-206

Windows `evidence/nav/r1-rom1/q2-win-*.txt`; tables `q2-dw-*.txt`; censuses `q2-disp-18b0.txt`, `r2-rom1/q2-callers-R0443.txt`.

- Client: byte `L23434` is 27 for opcode 0x91 and entry 27 of the jump table `L02524` is `L23435`. In single
  player the same client dispatcher drains the local queue.
- Sender dword `+0xa` equal to 0, not below the count `[view+0x9a8]`, or naming no player in `[view+0x9a4]`: the text at
  `+0xf` goes to `R0588` on the message list `view+0xa10` with colour ramp `L03668` and lifetime 0x2710
  (`L23436`..`L06579`). `MISSION-MSGLINE-056` reads the painter of that list.
- A known sender: nothing when mask 4 of the word `[[view+0x9b4]+0x38][sender]` is set, else the player's name, a
  separator and the text in the ramp `L02665 + 32*[player+8]`, for the same 10000 ms.
- Server filter: with the record's `+7` equal to 0, `R0217` walks the connection list `+0x18b8`. When the object's
  `+0x18b0` is set it skips every entry whose word `+8` is 0 (`L13193`); when clear it skips none. `+0x18b0` has one
  nonzero writer, the constructor argument: 1 for the server object `L00522` (`L23437`), 0 for the client object
  `L00625` (`L23438`). A nonzero `+7` selects one entry by id.
- So a console reply goes to every connection with a nonzero word, not only to the one that typed the command.

**Confidence.** High for the arm, the constants and the filter. Medium for the reading of word `+8` as the player id of
the connection: its writer was not read.

**Amends.** `AI-398` (the filter and the client drawer). **Extends.** `MISSION-MSGPOST-058`.

### TEXT-207

`docs.py census` over the `.res` archives of each install: `evidence/data/ru/ends.tsv`, `families.tsv` and the same under
`en`. Windows `evidence/nav/r2-rom1/q3-win-*.txt`, `r3-rom1/q3-win-*.txt`; callers `r3-rom1/q3-callers.txt`.

- Trailing CRLF by count: RU 1 in 244 documents, 2 in 11, 3, 4 and 7 in one each, none in 177; EN 1 in 261, 2 in 11, 3 in
  one, none in 151. The tables name every document. They are `main.res` text (event, inn, shop, tips, training, help
  and table files) and one document of `patch.res`; `graphics.res` of EN holds one without.
- Splitter `R0792`: it finds CR; when LF follows it cuts the piece through the CR, trims leading blanks of piece and
  remainder (`R0799`, the left trim) and appends the piece. It stops when the remainder is empty and appends a last
  piece only when one is left. A tail of any number of CRLF becomes an empty remainder: no piece, no line.
- The same left trim removes blank lines inside a text: CRLF CRLF between two paragraphs gives two pieces, not three.
  Only a CRLF at the very start gives one empty line; 154 RU and 6 EN documents start so.
- A CR not followed by LF sends the loop back to the same search with the text unchanged (`L23439` to `L23440`), so
  it never ends. No shipped document reaches that case.
- Wrapper `R0727`: it trims both ends of each piece, so the CR kept by the splitter does not reach the measure
  `R0766`, and it appends CR to the paragraph's last line itself.

**Confidence.** High for the counts, the splitter and the wrapper. Medium that no bare CR reaches them: strings built at
run time and texts inside `.alm` maps were not searched.

**Extends.** `DIALOGUE-060`, `TEXT-088`, `DLG-LINE-038`.

### TEXT-208

Windows `evidence/nav/r1-rom1/q4-win-*.txt`, `r2-rom1/q4-win-R1233.txt`, `r3-rom1/q4-*.txt`, `r6-rom1/q4-*.txt`.

- Parser `R0712`: a missing tag gives -1 (`L23441`); otherwise `%d` over the five bytes after `tune=`.
- Pager `R0711`: after the part's speech has started, a value of 0 or more goes to `R2331` on the music player
  `[campaign+0xc8]` (`L23442`..`L23443`). A value below 0 does nothing, so a part without the tag leaves the music.
- `R2331`: stores 1 at `+0x18`, calls the fade `L06448(2000, 8000)`, stores N at `+0x1c`. It does not start N itself.
- The player's track-change routine `R1233` tests `+0x18`: when set, it selects N through `R1232`, applies the music
  volume `[L22960]` and sets `+0x18` to 1 again. `R1232` looks N up in the play order `+0x2c`; for an N outside the
  list it leaves the current index. The tune therefore repeats after the dialogue until
  the mode is cleared.
- `+0x18` is cleared by the Random Order setter `R1230`. A track picked in the sound dialog (`R1232` from
  `L23444`) goes through that setter too, so it also ends the fixed mode.
- The list replace `R2050`, called by nine screen routines (`MAGIC-286`), calls the stop first and then `R1232` with a
  random start track (`L23445`, `L23446`). The same setter clears `+0x18` and nothing in it sets the word again. So
  entering the town, the tavern or another such screen ends the mode when it replaces the list.
- `R1232`, `R2331` and the parser have no other caller that takes a value from a document.

**Confidence.** High for the path and the stored state. Medium for the moment of the switch: the fade routine's end, which
leads to `R1233`, was not read. The shipped absence is `DLG-MARKUP-007`'s and `VIDEO-MUSIC-009`'s.

**Unknown.** What `tune=` with a non-numeric value stores (`TEXT-TAGFIELDS-120`).

**Extends.** `VIDEO-MUSIC-009`, `TEXT-TAGFIELDS-120`, `DLG-MARKUP-007`, `MAGIC-286`.

### TEXT-209

Windows `evidence/nav/r1-rom1/q11-win-*.txt`, `r2-rom1/q11-win-*.txt`, `r3-rom1/q11-win-L23447.txt`,
`r6-rom1/q11-win-L23448.txt`; slots
`evidence/data/ru/slots.tsv`, `evidence/data/en/slots.tsv`. RU and EN run one executable, so the slots are the same; the
bytes are each install's own.

- Card `R0877`, detail level 7: with a bit of 0x11 in `+0x18c` the left heading at (x+6, y+0x70) is slot 27, else slot
  28 (`L23449`..`L23450`), both in ramp `L03617`. From level 6 the right heading at x+0x4a is slot 28 for every
  unit. A creature at level 7 therefore shows the slot-28 word twice. Bit 0x10 is `Human`
  (`DLG-SPEAKER-041`), so a Human who is no hero has slot 27.
- Under the left heading a creature has the same rows as a hero or a Human: captions 30..34, or 36..40 for type ids 0x17 and 0x18,
  over the bytes from `+0x14b`; under the right one 41..45 over the bytes from `+0x150` (`L23451`..`L23452`).
- RU slot 28 is 10 bytes long and no other RU slot has the same bytes; EN slot 28 is 10 bytes and equals EN slot 183.
- Hover `R0916` (from the mission column's slot `+0x14`, `R2332`), x and y from the card's corner:
  - y 0x70..0x79, x below 0x4a, level 6 or more: slot 188 for a creature, 168 with a bit of 0x11 set;
  - the same y, x from 0x4a: slot 169;
  - y 0x7a..0xab, x below 0x50, level 7: slot 171 + row, or 176 + row for type ids 0x17 and 0x18.
- At level 6 the left heading is not drawn, but its hover text already answers.
- The hover returns nothing while an item is held (`[campaign+0x3cc]`).

**Confidence.** High for the slots, the conditions and the byte identities. Medium for the exact pixel rows: the caller
shifts y by the column's geometry and a constant of 2, which was not checked against a run.

**Extends.** `TEXT-UI-035`, `TEXT-HOVERCHAR-050`, `UNIT-147`.

**Amended.** `MENU-593` adds the right column: slot 176 + row from level 6 for every type; at level 7 the row "x below 0x50" of the left column wins over it.

## Wrapper width and the string measure (EXP-0702)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-179 | The wrapper `R0727` fits every line, a paragraph's first included, against one width W = rect right minus left and reads no indent; the paint adds the 10 or 14 px indent (`DLG-LINE-038`, `TEXT-139`). | High | ● active | [EXP-0702](../experiments/EXP-0702-rom1-misc-1/) |
| TEXT-180 | The measure `R0766` sums, per byte, the `.dat` advance plus the font spacing, the last glyph included, and adds half the sprite's slot `+0x24` value per space; digits and commas give the advance sum plus 2 per byte. | High | ● active | [EXP-0702](../experiments/EXP-0702-rom1-misc-1/) |

### TEXT-179

Population: window `evidence/n1/listings/w-R0727-0.txt` (191 instructions, entry to `ret 8` at `L21636`).
Older claims used: `DIALOGUE-060`, `TEXT-139`, `DLG-LINE-038`, `TEXT-API-007`, `DLG-WRAP-009`. `R0726` and the
splitter `R0792` were not read in this experiment; the rectangle handed to `R0727` is `DLG-LINE-038`'s read
(full width) and `DIALOGUE-060`'s controls.

- `L21637`..`L21638`: the rectangle argument in `eax`, `ebp = [eax + 8] - [eax]`. The window writes `ebp` only
  there (`L21639`, `L21638`) and restores it at `L21640`.
- Every fitting test compares the measure `R0766`'s result with `ebp`: `L21641` (`jl L21642`), `L21643`
  (`jl L21644`), `L21645` (`jge L21646`), `L21647` (`jge L21648`), `L21649` (`jle L21650`). The
  strict-fitting result of these tests is `DIALOGUE-060`'s.
- No operand of the window has displacement `0x80`, the indent dword's offset in the font's `.dat` table
  (`TEXT-139`); the font object reaches the window only as the measure's `ecx`.
- So a paragraph's first line is fitted to the same W as every other line. The paint adds the indent p (10 for
  font 1, 14 for font 4) to x and justifies over W - p (`DLG-LINE-038`, `TEXT-139`).

**Confidence.** High: the complete body is read; the width register has two writes, both at entry.

**Amends.** None. **Extends.** `DIALOGUE-060`, `TEXT-139`.

### TEXT-180

Population: windows `evidence/n1/listings/w-R0766-0.txt` (72 instructions, entry to `ret 4`) and
`evidence/n2/listings/w-R0793-0.txt` (16 instructions, whole). Older claims used: `SPR16A-FONT-018`,
`TEXT-API-007`, `TEXT-TILDE2-017`, `TEXT-079`.

- Length by `repne scasb` (`L21651`..`L21652`); the loop runs byte index 0 to length - 1 (`L21653`..`L21654`,
  `jl`). The result starts at 0 in `ebp` and is returned in `eax` (`L21655`).
- A byte other than `~` (`cmp al, 0x7e`, `je` at `L07939`, `L21656`): `g` = converter result minus 0x20 as a
  byte; the sum gains `[[font+8] + 4*g] + [font+0xc]` (`L21657`..`L21658`). When `g` is 0 (the space, `test al,
  al`, `jne` at `L21659`, `L21660`) it also gains slot `+0x24`(0) of `[font+4]` shifted right by 1 (`sar`,
  `L21661`..`L21662`).
- `~~` adds one `~` glyph the same way and skips both bytes (`L11094`..`L21663`); a lone `~` adds nothing.
- Converter `R0793`: unless `[L06203]` is 1 the byte is returned unchanged; with 1, only 0x80..0xaf (+0x30)
  and 0xe0..0xef (+0x10) change (`L11045`..`L21664`, `jb`/`ja` pairs). Bytes 0x2c and 0x30..0x39 are returned
  unchanged on both selectors.
- The spacing `+0xc` is 2 for each of the four constructed fonts (`TEXT-API-007`, `SPR16A-FONT-018`). For a string
  of n digits and commas the measure returns the sum of their `.dat` advances (entries 0x0c and 0x10..0x19) plus 2n.
- Against a plain per-glyph advance sum it adds the spacing after every glyph, the last included, and per space
  half of slot `+0x24`, which `SPR16A-FONT-018` reads as the frame height; tildes follow the rule above. These are
  the draw's pen steps (`SPR16A-FONT-018`, `TEXT-079`). The index `g = 32` (byte `0x40`) is the dword `TEXT-139` reads
  as the indent, `[[font+8]+0x80]`, so the measure adds that dword for `@`.
- The advances (`evidence/derived/g1-fontadv.tsv`, both roots' `graphics.res`, EN equal to RU), as comma; digits
  0..9: font 1: 2; 6 6 7 6 8 6 6 6 6 6. Font 2: 1; 4 2 4 4 4 4 4 4 4 4. Font 3: 0; 3 2 3 3 3 3 3 3 3 3. Font 4: 2;
  7 5 7 7 7 7 7 7 7 7. So each byte measures its advance plus 2: in font 1 a comma 4, a digit 8 (2 gives 9, 4 gives
  10), and "1,000" 36.

**Confidence.** High for the sum (complete bodies) and for the advance values (a data read of both roots).

**Amends.** None. **Extends.** `SPR16A-FONT-018` (the measure follows the draw's advance rule).

## Hero name without a page, word breaks and the tip indent (EXP-0738)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-230 | With no pre-create page a new hero keeps the text joined to `-name` (`-nameX`) or `Unnamed`; the page writes the `npcnames.txt` default (Medium: only it does). A campaign start opens the page (Medium: three calls unread). | High / Medium | ● active (amended) | [EXP-0738](../experiments/EXP-0738-rom1-client-5/) |
| TEXT-231 | There is no discretionary hyphen in the word wrapper `R0727`: it breaks a line only at byte 0x20, and a word wider than the box stays whole. A lone `~` gives no break. That no other routine wraps words is Medium. | High / Medium | ● active | [EXP-0738](../experiments/EXP-0738-rom1-client-5/) |
| TEXT-232 | The tip painter is a method of the font, and its paragraph spacing is a field of that font's own table: advance entry 32 of the font the list control holds at `+0x78`. No font number is looked up. | High / Medium | ● active | [EXP-0738](../experiments/EXP-0738-rom1-client-5/) |

### TEXT-230

Listings `evidence/nav/r1-rom1/q4-*.txt` and `evidence/nav/r6-rom1/q4-*.txt` and `q3-shown-*.txt`. The hero's name is
`campaign+0x430`.

- New campaign, message `0x425` (`L20532`). `R1382` stores phase 2 and writes the name: at most 31 bytes from 5
  bytes after the start of the switch `-name`, cut at the first space, so `-nameTest` gives `Test` and `-name Test`
  stores an empty string (`TEXT-073`); without the switch `Unnamed` (`L11295`, `L11311`). Then `R1553(0, 0, 0)`
  (`L11305`) applies the same rule again.
- The arm then opens the page (`L11284`). The only way past it is phase 3 at `L11319`, which posts `0x42f`.
- The page's own entry `R1475` replaces `Unnamed`, or one of the four default names, by the default name
  (`TEXT-073`). No other routine that writes a default name was found.
- `Unnamed` has seven references: the two writers above, the page entry, and four in the page's routine `R1878`.
- Character page, close with an accept (`L11287`): when bit 2 of `campaign+0x490` is set it posts `0x451`
  (`L23459`) and opens no page. The character then keeps the name it was stored with.

**Confidence.** High for the two writers and the arm. Medium that only the page writes a default name: the other
readers of `npcnames.txt` were not listed. Medium that the page always opens: `R0757`, `R1659` and `R0755`,
called between the store of 2 and the test for 3, were not read; none of the nine stores of `+0x6bc` lies in them
(`evidence/nav/r1-rom1/q2-fields.txt`).

**Unknown.** Run: EN original started with `-nameTest`; New Game; read the name field on the page and `campaign+0x430`
after the start.

**Extends.** `HERO-240`, `TEXT-152`. **Amends.** `TEXT-073`: the route from the new-campaign arm.

**Amended.** `TEXT-278` answers the run line.

### TEXT-231

Listings `evidence/nav/r4-rom1/q8-*.txt`.

- `R0727` is the word wrapper; its one direct caller is `R0726`, at `L23460`. It measures the rest of the line
  with `R0766`. While the width is not below the box it looks for byte 0x20 (`L23461`), moves the text up to and
  including the space to the current line, and tries again.
- When there is no further space the whole rest is taken as one word (`L23462`). Nothing cuts a word and nothing
  adds a hyphen; the kept word is `DIALOGUE-060`'s and `ANIM-260`'s too. Whether the part beyond the box is drawn or
  clipped was not read (`ANIM-260` names the run).
- The wrapper and the measurer compare a text byte with no other break mark. The `-` sign is an ordinary glyph with
  its own width.
- `~` has no width when single (`TEXT-079`). It underlines the next glyph and is not looked for by the wrapper.
- Byte 0xAD, a soft hyphen in some code pages, is a Russian letter in the game's code page 866.
- Its caller `R0726` serves eleven call sites, among them the list controls, the documents and the message line.
  The hover box splits its text at `#` in a routine of its own, `L11146` (`TEXT-HOVERPAINT-053`, `MENU-128`).

**Confidence.** High for the three bodies and the caller census. Medium that no other routine wraps words: the other
callers of the measurer were named from the function registry, not read.

**Extends.** `TEXT-079`, `DLG-WRAP-009`, `DIALOGUE-060`, `ANIM-260`.

### TEXT-232

Listings `evidence/nav/r4-rom1/q9-*.txt`.

- The painter `R0764` has one direct caller, `L23463`, in the list control's paint `R0763`. The call loads ECX
  from the control's `+0x78` (`L23464`), the font. So the font is the receiver, not a number among the arguments.
- The painter reads the entry through the same object: the table at font `+0x8`, dword 32, byte offset 0x80
  (`L23465`, `L23466`).
- It adds that number of pixels to the left of the first line of a paragraph. It is an indent, not a gap between
  lines.
- The tip builder `R1974` creates the control with font2 (`[L02677]`), so a tip uses font2's entry: 6 px by
  `TEXT-139`.

**Confidence.** High for the two bodies and the call. Medium for the 6 px, taken from the cited claim.

**Extends.** `TEXT-139`.

## Runs of the original: town rooms, menu, mission 10 to its win (EXP-0755)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-278 | EN run with `-nameTest`: the character page shows Test as the name, `campaign+0x430` holds Test, and the first mission shows the hero as Test. The page did not replace it by a default name. | High / Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |

### TEXT-278

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 3, New Game, the opening values accepted. The page replaces
`Unnamed` and its own default names only, as `TEXT-230` reads `R1475`.

**Confidence.** High for the shown name and the field. Medium for other names.

**Amends.** `TEXT-230`.

## The skill-gain line and the class name on the unit card (EXP-0730)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-194 | ROM1 posts the skill-gain line only for the player's primary hero, with no level or name. Bit 1 of `+0x18c` of the first registered drawable picks the text set; that drawable is the hero, after LOAD and in a new game (Medium in play). | High / Medium | ● active (amended) | [EXP-0730](../experiments/EXP-0730-rom1-client-2/EXP-0730.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| TEXT-195 | ROM1 centres a class name on column 72 of the unit card with no fit test, wrap or shortening, so a wider name would run past both sides (clip: Medium). No `unitname.txt` line does: the widest is 88 px (RU) and 79 px (EN). | High / Medium | ● active | [EXP-0730](../experiments/EXP-0730-rom1-client-2/EXP-0730.md) |

### TEXT-194

Windows `evidence/nav/r1-rom1/q5-*.txt`; censuses `q5-callers-builder.txt`, `q5-disp-3f54.txt`;
the pushes before the other calls `evidence/nav/r4-rom1/q5-push-*.txt`.

- Server. `R0810` raises a skill at two places. Each posts message 0x92 with subtype 2 and the skill index only when
  the gaining actor is the one at `Player+0x34` (`L23453`, `L23454`), to that player. A companion's gain posts
  nothing. The message carries no level and no unit id. The other 23 callers of the builder
  `R1343` push subtype 1 or 3 to 7.
- Client. The arm `L18814`, subtype 2 (`L23455`), loads the drawable at `view+0x3f54` without a null test. With bit
  1 of its `+0x18c` set (a mage) it posts main.txt string 134 + k, else 129 + k, k being the skill index, for 3000 ms in
  the ramp `L03614`. The string goes to `R0588` directly; no format routine is called.
- The word holds the first drawable registered on an empty client map, with nine stores in the image (`FAME-026`). The
  class test so reads that drawable and not the gaining actor; they agree when it is the primary hero.

**Confidence.** High for the sender's guard, the text choice and the missing format. Medium after
LOAD, Unknown in a new game, that `view+0x3f54` is the primary hero (`FAME-026`, `FAME-034`).

**Extends.** `MISSION-MSGPOST-058`, `FAME-026`.

**Amended.** EXP-0810. The first drawable of a new game is the participant's own primary hero. The create arm `R0823` calls `R0059` with (hero, Player, -1) at `L03848`; the recipient argument is the Player who joins. The client loop `R0821` waits until `view+0x3f54` is not 0 (`L27899`) before it sends entry. The store `L03713` runs only when the map holds one drawable. After a clear (`R1301`) entry sends the hero first again (`R0131`, `L03114`). The class bit read at `L27952` is his: a fighter gets the fighter words, a mage the mage words.

### TEXT-195

Windows `evidence/nav/r2-rom1/q9-*.txt`; widths `evidence/data/cardname-ru.txt`, `cardname-en.txt` (`tools/cardname`).

- The card `R0877` fetches `unitname.txt` by class id (`TEXT-UI-034`) and draws it by `R0571` with x = right - 0x58,
  y = top + 0x1c and anchor flag 2, in font 2. On the 160-wide panel that x is column 72. An actor with its own name draws
  its two strings in the same way at top + 0x12 and top + 0x1c.
- Flag 2 subtracts half the measured width from x (`R0767`, `TEXT-078`). Neither the card head, `R0571` nor
  `R0767` compares the width with anything. Each glyph is bounded only by the global clip rectangle (`TERR-SPR-140`).
- The panel's background and its icons are drawn before the text: a 28-wide icon at column 0 and one from column 128
  (`q9-icons.txt`). A name wider than 88 px would reach over the first, one wider than 112 px over the second, and one
  wider than 144 px would leave the panel on the left.
- Shipped data. 39 of 81 lines are not empty. By the measure of `R0766` the widest is line 7 in RU, 88 px, columns 28
  to 116, and line 64 in EN, 79 px. No line reaches an icon or an edge.

**Confidence.** High for the draw and the missing test, and for the widths of the shipped `unitname.txt`. Medium for the
clip in force: the map painter saves and restores it, and what it restores was not traced.

**Unknown.** The width of actors' own names, which come from saves, maps and the player. Run: name a hero with 20 wide
letters and capture the card.

**Extends.** `TEXT-UI-034`, `TEXT-078`.


## Hover text of the figure, options and statistics (EXP-0735)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-218 | Yes: with one unit selected whose player is 0 or has relation mask 0x8, no item held and the figure shown, resting on a worn item returns its text from the figure widget's getter; the one shared hover box shows it. | High | ● active | [EXP-0735](../experiments/EXP-0735-rom1-client-4/) |
| TEXT-219 | The hints of `dialogs.txt` 23 and 75 sit on four disabled Sound Options controls, 75 replacing 23; `patch.txt` 52..54 on three Game Options boxes; 117 on an address edit outside both. The hover test ignores the disabled state. | High / Medium | ● active | [EXP-0735](../experiments/EXP-0735-rom1-client-4/) |
| TEXT-220 | The statistic panel's hover text, including the price under + and -, is returned to the shared hover controller, whose box is the only receiver found; that no pane of the page gets it is Medium. | High / Medium | ● active | [EXP-0735](../experiments/EXP-0735-rom1-client-4/) |

### TEXT-218

Listings `evidence/nav/r1-rom1/q2-*.txt`.

- Getter `R0734` returns 0 while session `+0x3cc` (the held item) is nonzero or `+0x3dc` has mask 0x8 (bit 3, a modal). It needs
  exactly
  one selected object (`view+0x140 == 1`) and takes the primary `view+0x138`.
- A unit whose player number is nonzero and lacks mask 0x8 in `[[view+0x9b4]+0x38]` gives no text in figure mode
  (`L23456..L23457`).
- In figure mode (`this+0x70` nonzero) it reads a mask byte at the pointer from the 160-wide picture `[this+0x78]+0x10`.
  0 gives no text. Otherwise the byte is a slot number and the item is `[drawable + 4*slot + 0x158]`; a nonzero item goes
  to the item formatter `R0964` (`L04926`). In card mode the text is `R0916`'s.
- The controller `R0370` asks the child under the pointer once the pointer has rested 500 ms, copies the text and
  draws the box. The widget itself draws none.

**Confidence.** High: complete bodies.

**Extends.** `TEXT-HOVER-048`, `TEXT-HOVERPAINT-053`.

### TEXT-219

Listings `evidence/nav/r2-rom1/q5-*.txt`. Lines are 0-based and read from both installs.

| Line | EN text | Control |
|---|---|---|
| `dialogs.txt` 23 | "Music is not available." | Sound Options ids 2 (Random Order), 4 (Play), 5 (Stop), 6 (music slider), when config `+0x20` is 0 |
| `dialogs.txt` 75 | "Music options are not available now" | the same four, when the player's track list is empty |
| `dialogs.txt` 117 | "Enter computer name#or IP address,#or leave this field#blank to search." | an edit, id 2, built by `L06350` for another dialog |
| `patch.txt` 52, 53, 54 | "Shadows", "Dynamic lighting", "Object animations" | Game Options boxes 0x1f, 0x20, 0x21: caption and hint |

- Each of the four is one local pointer from constructor to both setter pairs (`[ebp-0x1c]` for id 2, `L23458` to
  `L06331`). Under each condition the control is disabled by slot `+0x1c(1,0)` and its hint replaced by slot `+0x18`.
  Condition 23 is tested first, so 75 stands when both hold.
- The getter `L06345` returns `+0x3c` unless flag 0x20 is set; the child test `R0791` compares rectangles only. So
  the hint of a disabled control is shown.

**Confidence.** High for the bindings, the conditions and the two hover bodies. Medium that no hover shows the older
hint: a stored text can be replaced only by the setter calls read.

**Unknown.** The dialog that holds the edit of line 117 was not read beyond its builder.

**Amends.** `MENU-068` (its Medium on the four receivers).

### TEXT-220

Listings `evidence/nav/r3-rom1/q9-*.txt` and `r1-rom1/q2-*.txt`. Getter `R1211`, slot `+0x14` of the statistic panel.

- It returns 0 unless the page's `+0x104` is nonzero. Over a label it returns `main.txt` line 155 + k, over the pool line
  273, over a value the number formatted into the static string `L11166`.
- Over `+` it formats the cost (`R0828`), over `-` the refund (`R0829`), into the same string, then groups the
  digits by `R0807`. The pointer to that string is the return value.
- `R0791`, which finds the child whose getter is asked, has three callers: the hover controller (`L11139`), itself,
  and the modal dialog's mouse-down (`L11261`), which asks for no text. The controller copies the text to its box.

**Confidence.** High for the getter and the controller. Medium for "only": indirect calls of slot `+0x14` were not listed.

**Extends.** `TEXT-HOVERCHAR-050`, `TEXT-098`, `MENU-138`.

## EXP-0745: x87 precision of justified lines

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-254 | The program asks for 53-bit x87 precision at start-up; that justified lines are placed with it is Medium (runtime or system code can change the word). On the shipped dialogue texts 53-bit and 64-bit give the same x (Medium). | High / Medium | ● active | [EXP-0745](../experiments/EXP-0745-rom1-client-7/) |

### TEXT-254

Windows and tables `evidence/nav/r2-rom1/q6-*.txt`, `evidence/nav/r4-rom1/q6-coop-2.txt`.

- The start-up hook `L03697` calls `L03714`, which asks the setter `L03715` for precision value 0x10000 under mask
  0x30000: 53-bit (`MISSION-107`). The caller census shows one other call of `L03714`, at `L03763`, in an
  entry with no direct reference (`FAME-027`).
- The justification `R0765` holds no instruction that changes the control word. It keeps the gap and the running x as
  doubles and calls `R0279`, which sets truncation for one store and restores the word. The
  runtime requests 64-bit at four places (`FAME-027`); whether the word is restored on every path was not read here.
- Under 53-bit each addition is rounded to a double at once. The one-pixel difference of `DIALOGUE-061` needs 64-bit
  sums, so it does not arise. `DIALOGUE-062` found no difference on 20965 word positions of the shipped texts.
- The cooperative level of DirectDraw is set with flags 8 (`L20355`) and 0x11 (`L20358`); neither asks it to preserve
  the FPU word.
  The installs' own `ddraw.dll` holds no x87 instruction (`evidence/scans/libraries.tsv`). Its strings name the system
  `\ddraw.dll`, which was not read.

**Confidence.** High for the request, the placement body and the restored word. Medium that no runtime or
foreign code changes the word before a dialogue is drawn. Medium for the shipped texts (`DIALOGUE-062`).

**Unknown.** The word in play. The run: EN original, read the x87 control word at `L03659` in the mission 10 opening
dialogue.

**Extends.** `DIALOGUE-061`, `DIALOGUE-062`, `MISSION-107`.

## The title of the restart save (EXP-0762)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-314 | ROM1 titles `game9999.sav` with row 55 of `patch\patch.txt`: EN "Restart last mission", RU "Начать миссию сначала". The arm of message 0x442 copies it after a new mission start, never after a LOAD. | High | ✔ promoted | [EXP-0762](../experiments/EXP-0762-rom1-client-10/EXP-0762.md) |

### TEXT-314

Windows `evidence/nav/r1-rom1/q1-*.txt`, `r2-rom1/q1-tableload2.txt`, `r3-rom1/q1-phase.txt`; censuses `r3-rom1/q1-senders.txt`,
`evidence/saves/selection.tsv`.

- Post. The mission start `R0099` posts `0x442` at `L03825` when its argument is 0 (`L14106..L24327`) and the phase is 2
  (`L24328`). A LOAD passes a nonzero argument, so it posts nothing. It is the only literal sender: the other `0x442` of the image is a control id
  (`L03826`). The name `game9999.sav` has one reference, this arm (`q1-filerefs.txt`).
- Arm. The frame's table (`L12997`, `L12998`) sends `0x442` to `L03823`. It takes row `0x37` of the table object `L06351` with
  `R0668`, copies it to `frame+0x134`, copies the literal `game9999.sav` (`L03822`) to `frame+0x234` and calls the save
  driver `R0084` (`L03821`).
- Table. `L24329..L11118` loads the archive text `patch\patch.txt` into `L06351`.
- Driver. `R0084` opens the file named by `frame+0x234` (`L24330`) and writes from `frame+0x134` (`L08786..L08787`). It writes only
  in phase 2 (`L16219`).
- Rows. `tools/uitext` reads row 55 of `patch.txt` in both roots with the two texts above.
- Saves. The title of six distinct `game9999.sav` files that `tools/savdoc -mode authorship` marks original-authored equals row 55 of one
  of the two roots in all six.

**Confidence.** High: the arm is read whole, the table load is read, and six files agree.

**Extends.** `SAV-1360`.

## Hover colour and world-map cards (EXP-0765)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-326 | ROM1 hover hints of items, spells and commands share one box and one colour, (160,120,50) at full strength down to (10,8,3), with a shadow of (8,8,8) one pixel right and down. The corner picture `Ball.bmp` is drawn with black transparent. | High | ✔ promoted | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| TEXT-327 | ROM1 world-map town card: "Plagat"/"Плагат" (`sites.txt[0]`) is the card's title, and "Return to town"/"Вернуться в город" (global slot 261) is its row. They are two texts drawn apart, not one string. | High | ✔ promoted | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| TEXT-328 | ROM1 world map: one row of scrolls from x 4 in steps of 166, no limit in the code, the town card last, over the fourth. Shipped offers announce at most three missions at once (High for ordinary play; reaching three is Medium). | High / Medium | ✔ promoted (amended) | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md), [EXP-0808](../experiments/EXP-0808-gaps-town/) |

### TEXT-326

Windows `evidence/nav/r1-rom1/q2-*.txt`; ramps `evidence/census/ramps.tsv`; picture `evidence/census/pictures-and-rows.txt`.

- `R0371` is the only painter. Its two direct callers are `R0345` (`L24444`) and `L11147` (`L24445`). Both text draws use ramp `L13390`, whatever widget
  gave the text.
- Shade k of `L13390` is trunc(k * (160,120,50) / 15), k = 0..15: 14 is (149,112,46). The shadow ramp `L03613` holds (8,8,8) in all 16 entries.
- `Ball.bmp` is 4x4, 24 bits. The blit skips a source word of 0 (slot `+0x38`, `R1426`, `R0798`). Three of its pixels are (0,0,0). Pixel (6,4,2) also becomes
  word 0 on a 5-5-5 surface, not on a 5-6-5 surface.

**Confidence.** High: painter, ramp builder and blit read to their ends; ramps computed from the program's constants; the picture read in both roots.

**Extends.** `MENU-128`.

### TEXT-327

Windows `evidence/nav/r1-rom1/q4-builder-*.txt`, `q6-painter.txt`.

- The builder `R1409` stores row 0 of `sites.txt` in the title `+0x30` and slot 261 in the row array.
- The painter `R1950` draws the title in the font `[L06186]`, (65,47,20), at the middle of the first middle piece, 2 pixels low.
- It draws the row in the second font `[L02677]` with ramp `L20679`, centred in the second rectangle, only when the card is unrolled (`+0x20` above 1).

**Confidence.** High: builder and painter read to their ends.

**Amends.** `TEXT-UI-046` (the word "concatenates").

**Extends.** `TOWN-607`.

### TEXT-328

Windows `evidence/nav/r1-rom1/q4-*.txt`. Picture sizes `evidence/census/pictures-and-rows.txt`.

- Mission card i: left 4 + 166 * i, top 0. At rest it shows the top piece, one middle piece and the bottom piece (`Scroll01/02/03`, 164 wide, 12, 16 and 12 high).
- Middle pieces when unrolled: trunc(rows * fontHeight / 16 + 0.9) + 1. The first piece is behind the title, the others behind the text.
- Rows: the wrapped `briefmap.txt`, then the payment row when the payment is not 0. That row ends in a CR.
- `+0x28` is the mission number; 0 marks the town card. It uses `ScrollP1/P3/P2` (120 wide), starts at 640 - 120 and is drawn last.
- Pointer: `R1946` sets the drawn piece count to the full count for the card under the pointer. With an overlap the last card wins. There is no unroll
  animation in the count.
- The cards are the announced missions (`R1416`, `R1408`: entries with `+0x18` nonzero).

**Confidence.** High for the original layout: the builder, hover and painter were read to their ends. High for the bound by the shipped offers on chapters played in order. Medium for the visit with three.

**Unknown.** A changed save or map; no visit with three was run.

**Extends.** `TOWN-607`, `TOWN-122`, `TOWN-118`.

**Amended.** EXP-0808 Q24. Each ordinary chapter adds at most one side offer. Age two removes an unfinished child. With the main mission that bounds announced entries at three. Medium for reaching three by carrying 31 into chapter 40 and accepting 40 and 41.

## The scroll title record (EXP-0767)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-338 | ROM1 scroll title record (`R1409`, 0x4c bytes): the rolled rectangle, the unrolled rectangle, middle-piece counts 1 and n, mission, map object, title text and an array of wrapped rows. The town card is the last record. | High / Medium | ✔ promoted | [EXP-0767](../experiments/EXP-0767-rom1-client-routes/EXP-0767.md) |

### TEXT-338

Windows `evidence/nav/r1-rom1/q2-*.txt`. `V` is the card's left edge, from 0 in steps of the head piece's width + 2. The art here is 164 wide with heights 12, 16, 12 (mission) and 120 wide with heights 12, 16, 12 (town).

| offset | content | shipped mission card |
|---|---|---|
| `+0x00` | rectangle, rolled | (V+4, 0)-(V+154, 40) |
| `+0x10` | rectangle, unrolled part | (V+8, 28)-(V+158, 12+16n) |
| `+0x20` | middle pieces drawn | 1 |
| `+0x24` | middle pieces when unrolled, n | trunc(rows * font height / 16 + 0.9) + 1 |
| `+0x28` | mission number | |
| `+0x2c` | index of the map object, from `R1324`; -1 makes no card | |
| `+0x30` | title: the row of `title.txt` without its last two characters | |
| `+0x34` | row array | |
| `+0x48` | 0 | |

- Rows: the mission's `briefmap.txt` text wrapped by `R0726` to the width of the first rectangle (150 with this art). A nonzero payment adds one row in the format `%s: %d%c` with global text 262, the sum and character 0x0d.
- Town card, appended after the missions: mission 0, object 0, n = 2, title `sites.txt[0]`, one row, global text 261. Its rectangles are (520, 0)-(640, 40) and (524, 28)-(631, 44).
- There is no rectangle per text line. The rows are one array and one rectangle holds them.

**Confidence.** High for the fields, the arithmetic and the order. Medium for the numbers with shipped art: they use the picture headers read by an earlier pass over the same files, not a drawn card.

**Extends.** `TEXT-328`, `TEXT-327`, `TOWN-122`.

## Titles of the music tracks (EXP-0781)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-344 | ROM1 Sound Options: a music file without a row in `tunes.txt` gets an empty line that can be chosen and played. Keys must be in small letters (Medium), the title starts after the first "=", and the last of two equal keys counts. | High / Medium | ● active (branch candidate) | [EXP-0781](../experiments/EXP-0781-unread-client/) |

### TEXT-344

Windows `q8-*` of `evidence/windows.tsv`; the rows of `tunes.txt` in both installs.

- **Table.** At the start of the program `main\text\tunes.txt` is read line by line (`L25031`) and `L25032` cuts each line at the first "=": the key before it, the title behind it. A later line with
  the same key replaces the title. The key is kept as it is written.
- **No "=".** The search gives -1. The left part of length -1 is the empty text, and the tail from 0 is the whole line. So the line is stored under the empty key and shown nowhere.
- **Row.** The builder (`L25033..L25034`) takes each name of the player's music list, makes it small, drops six characters (`music\`) and looks it up. It does not test the result: with no entry the text stays empty
  and an empty row is added. The row numbers therefore stay equal to the track numbers, and Play on the empty row plays its file (`VIDEO-OPTIONS-057`).
- A key with a capital letter is never found, because the name asked for has none.
- Both installs hold 21 keys, all small, each with a title: an empty row needs a changed file.

**Confidence.** High for the cutter, the row loop, the left and tail routines and the store. Medium that the look-up compares bytes, and so for the small letters: its comparison is the library's.

**Unknown.** Nothing the question asks.

**Extends.** `VIDEO-OPTIONS-057`, `TEXT-100`, `TEXT-STRTAB-023`.

## Unread routines of the client, third part (EXP-0785)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-356 | ROM1 reads its 15 global text tables once, at the program's start, and drops them at its end. The credits, the one other table of this reader, are read at each opening. A change in the 15 files needs a restart; one in credits.txt does not. | High | ● active (branch candidate) | [EXP-0785](../experiments/EXP-0785-unread-c/) |
| TEXT-357 | ROM1: a dialog with the text "Static text" and 15 more routines of 0x400000 to L25697, mostly second constructors of live windows and records, have no call and no stored address; no way for a player to reach them was found (Medium). | Medium | ● active (branch candidate) | [EXP-0785](../experiments/EXP-0785-unread-c/) |

### TEXT-356

Windows `q4-*` of `evidence/windows.tsv` (plan r4).

- **The 15 tables.** They are global objects, made empty by `L25698` before the program's start (constructors at `L25699` to `L25492`). The start routine reads them in one row of calls of `R0661` (`L11117` to `L11118`).
- **Credits.** The sixteenth call of the reader is `L11119`, in the opening of the credits (`R1551`). Closing them drops the table (`L25238`). Other text files have other readers: `title.txt` and `briefmap.txt` are read at each opening of the global map (`TOWN-842`).
- **Drop.** `R2342`, at the end of the program, drops the 15 through `L25490`. No other routine calls the reader or the drop on them.
- **So** neither a new game, a LOAD, a language of a dialog nor a return to the main menu reads a text file of these tables again.

**Confidence.** High: the reader and the drop have only these callers in a census of direct calls and stored addresses, and each call names its table.

**Extends.** `TEXT-STRTAB-023`.

### TEXT-357

Windows `q13-*` of `evidence/windows.tsv` (plan r13); census `q13-callers-L25700`.

| Routines | What they are | The one in use |
|---|---|---|
| `L25700` | dialog of the class `L06363` with one line, "Static text" | none; the class is made nowhere else |
| `L25701`, `L25702`, `L25703` | default constructors of three panels of the detailed page | `R2001`, `R2002`, `R2003` |
| `L25704`, `L25705` | default constructors of two panels of the network page | `L21329`, `L21330` |
| `L25706` | default constructor of the credits | `L08082` |
| `L25707` | second constructor of the global map | `L25708` |
| `L25709`, `L25710`, `L25711`, `L25712` | empty constructors of the picture records of map objects, units, shots, structures | the constructors used by their readers |
| `L25713`, `L25714` | copy constructors of two groups of such records | the plain ones, `L25715`, `L13647` |
| `L25716` | turns two flag bits into 16, 4 or 8 | none |
| `L25717` | redraw of the server console on a flag | none |

- `L25718`, which adds the line, is called by `L25700` alone; the class table holds it as the build slot.
- No player meets the text "Static text" or a window of these routines by a way found here.

**Confidence.** Medium. The census sees direct calls, jumps and stored addresses in aligned dwords; an unaligned immediate or an address computed at run time is outside.

## Unread routines of the client and the network (EXP-0786)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-361 | ROM1 plain dialog texts stand at the upper edge of their rectangle: 21 calls place them at its left edge and 24 centred. Right and bottom are possible and never used. A text wider than its rectangle is neither cut nor wrapped (Medium). | High / Medium | ● active (branch candidate) | [EXP-0786](../experiments/EXP-0786-unread-d/) |

### TEXT-361

Table `evidence/census/texts.tsv` (45 calls of the two constructors `L18594` and `L25719`); windows `q15-*`. The class is `L25720`.

- **Flags.** The last argument is the flag word `+0x68`. The paint `L25721` chooses the point: 1 right edge, 2 middle, else left edge; 4 lower edge, 8 middle of the height, else upper edge. 1 goes before 2 and 4 before 8.
- **The same word goes to the font**, which moves the text by its width or half of it (`TEXT-078`). So 2 centres the text on the middle and 1 ends it at the right edge.
- **In use.** 21 calls pass 0 and 24 pass 2.
- **Width.** The paint passes a point, no rectangle. A long text runs over the left edge, the right edge or both.
- **Shadow.** `R0571` draws the text twice: first one point right and down in the shadow colour, then in place.

**Confidence.** High for the point, the flags and the 45 calls. Medium for "not cut": the font's draw routine was not read again here; it could stop at the edge of the screen.

**Unknown.** Nothing the question asks.

**Extends.** `TEXT-078`, `DLG-LINE-038`.

## Unread routines of the client, fourth part (EXP-0788)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-371 | ROM1's class names ("CUnit") and picture descriptions ("Spirtes(16 colors)") serve kind tests and debug text only. No key, switch or file was found that shows them, and no file can make such an object (Medium). | High / Medium | ● active (branch candidate) | [EXP-0788](../experiments/EXP-0788-unread-f/) |

### TEXT-371

Windows `q5-*` of `evidence/windows.tsv` (plan r5).

- **Records.** Eight records at `L25722` (cursor, palette, pictures) and nine at `L10352` (map things) hold name, size, schema 0xffff, create routine 0 and the base record. With this schema and without a create routine the library cannot
  make such an object from a file. So a save cannot hold one of them as an object with a class name (Medium).
- **Use of the names.** The accessors stand in slot `+0` of the class tables. The program asks for the record to test a kind, for example at `L23089`.
- **Descriptions.** The routines that write "Spirtes(16 colors) Amount:" and its relatives stand only in slot `+0x10` of the class tables. The one library call of that slot found is `L25723`, inside `L25724`. Its one call stands in
  `L25725`, which nobody calls. The text would go to the debugger output, not to the screen or a file.

**Confidence.** High for the records and the bodies. Medium for the absence of a route: the census sees direct calls and aligned addresses, not a call through a computed address.

**Unknown.** None for a player.

**Extends.** `TEXT-357`.

## Unread routines of the client, sixth part (EXP-0792)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-391 | ROM1 hero name field: every accepted letter and every Backspace plays one sound, Letter1, unless it still sounds. Letter2 and Letter3 are loaded and never chosen ("never": Medium). | High / Medium | ● active (branch candidate) | [EXP-0792](../experiments/EXP-0792-unread-j/) |

### TEXT-391

Windows and census `q13-*` of `evidence/windows.tsv` (plan r13).

- **Choice.** `R2118` takes the sound at page `+0x1ac` + 4 x `+0x1b8`. The one store to `+0x1b8` of this page is the 0 of its constructor (`L25726`). So the first of the three is taken always.
- **Loaded.** `R2000` binds `SFX\Letter1.wav`, `Letter2.wav` and `Letter3.wav` by name.
- **While it plays.** `R1476` looks for a playing copy. If there is one, the start is left out. Quick typing therefore has fewer sounds than letters.
- **Letters.** `R1480` lets a letter in while the name is shorter than 10. The sound stands before the letter is added. At 10 letters there is neither letter nor sound.
- **Silent keys.** Characters below 0x20 give no sound. They still show the caret and set its clock again (`R1872`).
- **Backspace.** `R1873` removes the last letter and calls the same sound, without a test for an empty name.
- **OK.** The page's OK plays `SFX\ChrGen\Ok.wav` only when the name is not empty (`R2116`); the page is left in that case only.

**Confidence.** High for the choice, the playing test and the keys. Medium for "never": the census holds stores with this offset, not block copies.

**Unknown.** None for a player.

**Extends.** `TEXT-075`, `TOWN-836`.

## Unread routines at L13259 to L15278 (EXP-0795)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-406 | ROM1's compare R0911 ignores the case of A to Z, not of Russian letters (Medium: no locale is set): names Self and Computer, `Gold`, table words, a map name. The hot-key lower case is another routine and folds CP866 on RU. | High / Medium | ● active (branch candidate) | [EXP-0795](../experiments/EXP-0795-unread-m/) |

### TEXT-406

Windows `q6-*` of `evidence/windows.tsv`; censuses `q6-callers`, `q6-locale`, `q6-setter`; texts `q6-gold`, `q6-name1`, `q6-name2`.

- **Compare.** `L25727` hands its two texts to `R0911`. While the flag at `L23428` is 0, that routine folds the bytes 0x41 to 0x5a and no others, so two spellings of a Russian word differ. With the flag set it would ask the runtime's table for each byte.
- **The flag.** It is one place of the runtime's table of locales at `L25728`. The routines that store there have no caller outside the runtime's own locale routine, and that has none.
- **Callers of this compare.**

| Place | Compared with |
|---|---|
| `R0910`, a join | the two names of the table at `L04520`, `Self` and `Computer`; a match refuses the join |
| `R0430`, a typed command | `Gold` |
| `L24520`, three compares | the words of a column of the text tables |
| `R0526` | the name of a map in the host's list, to put the mark back on it |
| `L25729` | the runtime's own patterns for a time |

- **Not this compare.** `R1173` folds CP866 capitals on RU (`TEXT-LOWER-006`), so letter case of Russian is ignored for hot-key letters. File names in archives have their own folds (`RES-CASE-036`, `RES-LOOKUP-023`). The library's and runtime's
  other case routines (string class, `lstrcmpiA`, `CharUpperA`) were not censused.
- `R1391` is the same for a given number of letters; `R0505` uses it for names in the archives (`RES-LOOKUP-023`).

**Confidence.** High for the compare and its callers. Medium that the flag stays 0: a computed call of the locale routine is outside the census.

**Unknown.** Nothing the question asks.

**Extends.** `HERO-CHARGEN-084` (its exact test of the forbidden names ignores Latin case), `DAT-CELLTEXT-033`, `RES-LOOKUP-023`, `RES-CASE-036`, `TEXT-LOWER-006`, `UNIT-344`.

## Unread routines of the client, seventh part (EXP-0796)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-411 | ROM1 hover box: its under-picture buffer is 640 by 117, room for 8 lines, and no test guards it. No item of the shipped tables, maps or shops has more, name included (Medium: sources). From 9 lines the copy would write before the buffer. | High / Medium | ● active (amended, branch candidate) | [EXP-0796](../experiments/EXP-0796-unread-n/), [EXP-0808](../experiments/EXP-0808-gaps-town/) |
| TEXT-412 | ROM1: a font picture missing at the start shows the box "FATAL ERROR: can't load" and ends the program; a missing width table (.dat) ends it without the game's box (Medium). A damaged one is used unchecked. The base font never draws. | High / Medium | ● active (branch candidate) | [EXP-0796](../experiments/EXP-0796-unread-n/) |

### TEXT-411

Windows and tables `q7-*` of `evidence/windows.tsv` (plan r7); lines of the shipped texts in `evidence/census/hintlines.tsv`, made by `hintlines.py`. The object is the pointer's, static at `L01181`.

- **Fields.** `+0x60` is 1 while the hover box stands. `+0x9c` is 1 while the drag frame stands. These are the two that `AI-CURSOR-223` left open.
- **Buffers.** The constructor `L22988` makes two pictures of 640 by 117 for the box and eight strips of 1600 by 2 or 2 by 1600 for the four sides of the frame.
- **Box.** It is 14 pixels per line and 5 more high (`TEXT-HOVERPAINT-053`): 8 lines give 117, 9 give 131. The layout `L11147` moves the box in at the right and the top edge and limits neither side.
- **Copy.** `R0352` cuts at the edges of the screen only. It fills the buffer from its last row towards the first. So the rows past the 117th go to the memory before the buffer, 1,280 bytes each: 14 rows for 9 lines. The box is then drawn whole, and the ground comes back only
  from the rows that are there.
- **Width.** A box wider than 640 pixels would run into the neighbouring rows of the buffer. That needs a screen wider than 640.
- **Frame.** A side of up to 1,600 pixels fits. No screen of the game is wider, so the frame has no such limit in play.
- **Both.** The poll `R0370` makes no box while the frame stands. When both fields were set, the box is drawn and the frame is skipped (`L01447`).
- **Can it happen?** No row of the shipped text tables has more than 6 lines. An item's box has its name and one line per property (`ITEM-154`), with no limit in the formatter. Eight property lines on one item are needed; the most found is 7, which fills the buffer exactly.

**Confidence.** High for the sizes, the copy without a test, the order of the two pictures and the counts of lines in the sources named. Medium that these are all the sources of items, that a made weapon has no elemental base pair (`ITEM-157`), and for what follows a box of 9 lines: the write goes into other blocks of the heap, which may end the program at once, later or not at all.

**Unknown.** An item made only by a changed map or save.

**Amends.** `AI-CURSOR-223`: its Unknown on the two fields. **Extends.** `TEXT-HOVERPAINT-053`, `ITEM-154`.

**Amended.** EXP-0808 Q13. The most property lines below the name are 7: a shop weapon with 3 base lines, the heading and 3 effects, or 3 base lines, the heading, the spell and its 2 lines; and one weapon of map `110.alm`. The starting equipment has at most 6. Counts are in `evidence/itemlines.tsv`. The shop puts at most three effects on a thing, or one spell alone (`R1031`), and gives a fighter's weapon only spell 20 or 11.

### TEXT-412

Windows and tables `q8-*` of `evidence/windows.tsv` (plan r8); exception tables in `evidence/census/trymap.tsv`, made by `trymap.py`.

- **Order.** `R1788` makes the four fonts once, at `L26580` in the start, after the text tables and before the game data. Fonts 1 to 3 read `.16` and `.dat` (`R1789`), font 4 `.16a` and `.dat` (`R1790`).
- **Picture missing.** The sprite loaders `R1511` and `R0753` test the opening, show the box with the file's name and call the abort.
- **Width table missing.** The answer of the opening is not tested. The first read then throws a file exception (`SESS-339`). The start has four try blocks, all for the archives of videos, music and speech; the call of the fonts lies outside them, and `R1788` and the two
  constructors have none. So the exception leaves the start and the program ends.
- **Damaged.** The width table is read at the length it has, with no check of a count. The pictures are read by the lengths they name. A short or false file gives wrong widths or wrong glyphs, or a crash later; no text says so.
- **Base class.** `L26581` has a draw slot that does nothing and a slot that answers 0 (`L26582`, `L26583`). Its table stands in a font only while one is made or destroyed (`L11086`, `L26584`). No object of the base class alone is made, so no text vanishes through it.

**Confidence.** High for the tests, the try blocks and the base class. Medium for the look of the end after a missing `.dat`: no catch was found, and what the library shows then was not read.

**Unknown.** That look. Run: a copy of the EN install whose `graphics.res` lacks `font2.dat`; start it and read the box.

**Extends.** `SESS-339`, `TEXT-066`, `SESS-284`.

## Unread routines at L26095 to L26096 (EXP-0797)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-416 | ROM1: a missing text table file ends the program at its start. An empty file starts (Medium) and shifts the whole-list number of every later table's line. A last line without a line end runs on into the memory behind it. | High / Medium | ● active (branch candidate) | [EXP-0797](../experiments/EXP-0797-unread-o/) |

### TEXT-416

Windows `q1-*` of `evidence/windows.tsv` (plan r1); census `q1-readers`.

- **Tables.** Fifteen starters (`L25699` to `L26585`) make 15 empty tables before the main routine, each followed by a routine that registers its clean-up (`L26586` to `L26587`). The start then calls the reader `R0661` 15 times (`L11417`..`L11118`): main, heropicture, stats,
  spells, spell, dialogs, unitname, building, itemname, sites, npcnames, cutscene, cutpaths, tunes, patch.
- **Missing.** `R0535` gives 0 and `R0661` does not look at it. The read `R0533` finds nothing open and raises file error 6 (`R1455`). The start has four guarded parts (record `L26588`); none of them covers these calls, and the frames above (`L22607`, `L20330`, `L03695`) have none.
  The filter for errors nobody takes, `L22304`, recognizes the error and calls `L22330`, which goes to the abort `L16707`: the library's box, then exit code 3.
- **What is lost.** Everything. The tables read before it stay in memory and are of no use; the settings, the title of the window, the fonts, the global map and the persons are read later in the start and are not reached.
- **Empty.** The length is 0 and the loop runs once. It makes one line out of the memory behind the block and ends it at the first carriage return it finds there. The game then starts (Medium). All tables share one list of lines. A number inside a table still finds the right line of that table; a number over the whole list is
  too small by the missing lines for every later table.
- **No line end after the last line.** The search for the carriage return leaves the block, stops at the next one in memory and writes 0 there. The last line shows its own text and then that tail.
- **Reading a line.** `R0668` gives a line by its number in the table and tests nothing.

Parts of the 15 tables: `L26589`, `L26590`, `L26591`, `L26592`, `L26593`, `L26594`, `L26595`, `L26596`, `L26597`, `L26598`, `L26599`, `L26600`, `L26601` (make); `L26602`, `L26603`, `L26604`, `L26605`, `L26606`, `L26607`, `L26608`, `L26609`, `L26610`, `L26611`,
`L26612`, `L26613`, `L26614` (register the clean-up).

**Confidence.** High for the missing tests, the frames, the abort and the loops. Medium for what stands in the tail, and for the start after an empty file: the search for the line end runs through whatever memory holds and writes 0 there; the effect of that write was not assessed.

**Unknown.** How the abort box looks. Run: a copy of the install in which the text archive lacks `building.txt`; start `rom.exe` and read the box.

**Extends.** `TEXT-356`, `TEXT-STRTAB-023`, `SESS-339` (the frames above these loaders).

## Text holder copies

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-461 | ROM1 uses two paths for the leading text in these holders. The short forms clear +4 while the larger copy preserves eight following dwords. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### TEXT-461

ROM1 uses two paths for the leading text in these holders. The short forms clear +4 while the larger copy preserves eight following dwords.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27667` | Initialize via 572871, assign via R1774, clear +4. | call L27668 |
| `L27669` | Initialize via 572871, assign via R0906, clear +4. | call L27670 |
| `L27671` | Initialize and assign via L18410 and R0906, copy dwords +4 through +20. | unresolved |
| `L27672` | Advance by 24 per record and call R0587 on each, skipping zero count. | call 456127 |
| `L27673` | Copy from receiver+1c4 to supplied holder via 572881 and return that holder. | call L11315 |

**Unknown.** Whether the 24-hex stride walk and the larger copy run on the same live array.

## Font deletion

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-462 | Three ROM1 font slots reach the same body, which releases +8 before dispatching on a non-null +4. The wrappers test bit 0 before freeing the receiver. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### TEXT-462

Three ROM1 font slots reach the same body, which releases +8 before dispatching on a non-null +4. The wrappers test bit 0 before freeing the receiver.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27674` | Run 456290, then 572860 on flag bit 0. Return receiver. | pointer L27675 |
| `L27676` | Run 458980, then 572860 on flag bit 0. Return receiver. | pointer L27677 |
| `L27678` | Jump to 456290. It installs 599108, calls 554460 on +8, then virtual +4(1) on the held object and sets L00575. | call 458963 |
| `L27679` | Run L27680, then 572860 on flag bit 0. Return receiver. | pointer L27681 |
| `L27680` | Jump to 456290. It installs 599108, calls 554460 on +8, then virtual +4(1) on the held object and sets L00575. | call 458993 |


## Indexed holders

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-456 | In ROM1, indexed holders separate the reset of embedded storage from final teardown and use four-byte source slots for text copies. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### TEXT-456

The reset retains the embedded object at +0x1c. Final cleanup calls its destructor. The slot wrappers return the incoming address.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27682 | 401630, empty +0x1c, destroy +0x1c, free nonnull +0x4, install L00575 | 6 (L11543) | - |
| L27683 | Empty +0x1c, free +0x4, zero +0x4/+0x8/+0xc/+0x14, set +0x18 to −1 | 1 (401000) | - |
| L27684 | Pass [+0x4] + 4i to 572881 with output as receiver, return output | 4 (L27685) | - |
| L27686 | Install L00575, delete self on bit 0 | 0 | L00575+0x4 |
| L27687 | Run 401990 (free nonnull +0x4), then delete self on bit 0 | 0 | 597058+0x4 |
| L27688 | Zero count dwords starting at argument one | 20 (401120) | - |
| L27689 | Run R1199 (R1197, then members +0x2c/+0x18/+0x4), then delete self on bit 0 | 0 | 597070+0x4 |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** The separate call to R2040 and the final table store distinguish teardown from the zero-count request to R0728.

**Unknown.** Which rows the caller displays.

## Record cleanup

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TEXT-457 | In ROM1, three cleanup helpers act on a stack argument, three adjacent members or a deletable receiver. A fourth routine, L27690, clears the bytes at +0x0 and +0x100 without releasing anything. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### TEXT-457

The three-field path visits members in reverse address order. The initializer at L27690 clears the first byte of each of two regions and returns the receiver.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27691 | Run R0587 (tail to R1687), then delete self on bit 0 | 4 (L09211) | - |
| L27692 | Transfer to R1687 with the address of the first stack argument | 8 (R0065) | - |
| L27690 | Clear bytes at zero and +0x100, return receiver | 1 (471790) | - |
| L27693 | Call R1687 on +0x8, +0x4, then receiver | 1 (448350) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** Receiver adjustment distinguishes three calls to the same target. The two initial stores are byte wide.

**Unknown.** Contents of the two regions beyond their first bytes.
