# Claim registry — ROM2 asset identity

Level 2 ledger. Index: [registry.md](registry.md). Spec pages:
[`formats/rom2/`](../formats/rom2/README.md). Legend: `✔ promoted` (also cited by a
`formats/rom2-*/format.md` page) · `● active` · `✖ retracted`. IDs are permanent.

This ledger holds `R2-` claims about **Rage of Mages II** from one preserved Russian
installation. A ROM1 claim is a comparison reference, never the evidence for a ROM2
finding; these R2-ASSET claims likewise do not establish ROM1 behaviour.

The initial layout survey replays published ROM1 grammars on the ROM2 population:
the research archive reader (`internal/rom.OpenArchive`) is reused unmodified, and
record grammars are transcribed from promoted claims into `tools/r2asset`. Later
rows add the accepted ALM structural walks and static reads of dispatchers,
constructors, cross-references and compiled-function comparisons. Each row names
its actual instrument, population, controls and limits. A static code read is not
a runtime observation; a complete layout survey is not a complete semantic decoder.

The functional text retains the permanent IDs, confidence, amendments and private
evidence identities. Evidence-column experiment links locate the unabridged private
research record; named evidence files belong to that record, not to the public
snapshot. Public snapshots identify their exact source commit in `SOURCE.md`.
Unknown field meanings, consumers and codepage assignments remain Unknown.

| ID | Claim | Confidence | Status | Evidence |
|----|-------|-----------|--------|----------|
| R2-ASSET-001 | ROM2's `.res` container is byte-identical to ROM1's `&YA1` container (`RES-MAGIC-001`, `RES-HDR-002`, `RES-ACCEPT-031`, cross-reference only). | High | ✔ promoted | [EXP-2000](../experiments/EXP-2000-asset-identity/) |
| R2-ASSET-002 | ROM2's `.alm` file header uses ROM1's exact field layout (`ALM-FRAME-031`, `ALM-HDR-001`, cross-reference only), not byte-identical VALUES. | High | ✔ promoted (amended) | [EXP-2000](../experiments/EXP-2000-asset-identity/) |
| R2-ASSET-003 | Past record 0, ROM2's `.alm` record chain uses ROM1's exact ALM-FRAME-031 record framing (the 20-byte `[tag][hdrLen][payloadSize][typeId][f32]` header, `payloadSize` used unmodified to advance to the next record) — **all 83… | High | ✔ promoted | [EXP-2000](../experiments/EXP-2000-asset-identity/) |
| R2-ASSET-004 | `world.res:data/data.bin` and `world_srv.res:data/data.bin` (149 971 and 152 527 bytes) both parse under DAT-GRAM-003's wire grammar (cross-reference only) identically to ROM1 EN through group A's title array: the leading… | High | ✔ promoted | [EXP-2000](../experiments/EXP-2000-asset-identity/) |
| R2-ASSET-005 | The ROM2 root's `templates.bin` (61 802 bytes) is a distinct file from `world.res`'s own `data/data.bin` — different size, different content (`R2-ASSET-004`) — but whether it shares DAT-GRAM-003's own wire grammar at all is… | High / Unknown | ✔ promoted | [EXP-2000](../experiments/EXP-2000-asset-identity/) |
| R2-ASSET-006 | ROM2's nested inline registries are byte-identical to ROM1's REG-FMT-031 grammar (cross-reference only), found the same way RES-SCOPE-015 found ROM1's — by `&YA1` magic inside a container's file payloads, not by a `.reg` name. | High | ✔ promoted | [EXP-2000](../experiments/EXP-2000-asset-identity/) |
| R2-ASSET-007 | ROM2's `.16a` and `.256` sprite containers are byte-identical in framing to ROM1's (`SPR16A-STRUCT-001`, `SPR256-STRUCT-001`, cross-reference only), measured over the FULL population found by the extension census, not a… | High | ✔ promoted | [EXP-2000](../experiments/EXP-2000-asset-identity/) |
| R2-ASSET-008 | ROM2's `.pal` palettes match one of ROM1's two known shapes (BMP colour table at a fixed seek, or a flat 16×1024-byte block — `formats/pal/format.md`, cross-reference only) on **159/159** (100%) of the full population found… | High | ✔ promoted | [EXP-2000](../experiments/EXP-2000-asset-identity/) |
| R2-ASSET-009 | ROM2's `.16` bitmap font containers (the SPR16A-TRLR-012 no-palette variant, cross-reference only) are a complete population of 3 files, and 2 of the 3 do not tile exactly to the trailer despite every individual frame validating. | High | ✔ promoted | [EXP-2000](../experiments/EXP-2000-asset-identity/) |
| R2-ASSET-010 | ROM2's `main.res` still carries a `text/` directory of CRLF-delimited string-table files (TEXT-STRTAB-023, cross-reference only): all 15 of TEXT-STRTAB-023's named files (`main.txt` through `credits.txt`) are present under… | High | ✔ promoted | [EXP-2000](../experiments/EXP-2000-asset-identity/) |
| R2-ASSET-011 | ROM2's text-shaped nodes (`.txt`/`.ini`/`.lst`/extensionless payloads in any of the 11 `.res` containers — 69 nodes, 513 002 bytes: 68 `.txt` files corpus-wide plus 1 extensionless node, ROM2 having 0 `.ini`/`.lst` files… | High | ✔ promoted | [EXP-2000](../experiments/EXP-2000-asset-identity/) |
| R2-ASSET-012 | `world.res` and `world_srv.res` hold the identical 5 top-level `data/` entry names (`ai.reg`, `data.bin`, `itemname.bin`, `itemname.pkt`, `map.reg` — 0 client-only, 0 server-only entries), diffed with the unmodified ROM1… | High | ✔ promoted | [EXP-2000](../experiments/EXP-2000-asset-identity/) |
| R2-ASSET-017 | ROM2's per-map `typeId` set and record order strictly contain ROM1's own (Q1; `R2-ASSET-003` already publishes ROM2's own flat order and set — this row adds the cross-game RELATION and one population exception). | High | ✔ promoted | [EXP-2003](../experiments/EXP-2003-rom2-alm-records/) |
| R2-ASSET-018 | Nine of the ten shared `typeId`s parse ROM1's own unmodified per-type formula/walk to exactly 0 residue on all 83 ROM2 maps and both `formatVersion` groups (1300, 1600) uniformly, or fail on all 83 maps and both groups… | High | ✔ promoted | [EXP-2003](../experiments/EXP-2003-rom2-alm-records/) |
| R2-ASSET-019 | The condition that selects ROM2's 28-byte extended type-4 (placed object) record layout over the 20-byte base layout, read directly from `allods2.exe`'s decompiled dispatcher `R2.0002` (case 4), is `kind==0x21 ||…` | High | ✔ promoted (amended) | [EXP-2003](../experiments/EXP-2003-rom2-alm-records/) |
| R2-ASSET-020 | `allods2.exe`'s ALM record dispatcher `R2.0002` enforces a widened, code-verified acceptance ceiling, not merely a corpus that happens to ship higher values. | High | ✔ promoted | [EXP-2003](../experiments/EXP-2003-rom2-alm-records/) |
| R2-ASSET-021 | `R2.0002` (`allods2.exe`, entry `R2.0002`) is ROM2's own record-body dispatcher, the counterpart of ROM1's `R0478` (`ALM-META-024`). | High | ✔ promoted | [EXP-2003](../experiments/EXP-2003-rom2-alm-records/) |
| R2-ASSET-022 | ROM2-only types 10, 11 and 12's element counts are read from the type-0 (metadata) record's own version-gated fields, never from the type's own record payload. | High | ✔ promoted | [EXP-2003](../experiments/EXP-2003-rom2-alm-records/) |
| R2-ASSET-023 | ROM2 extended the dispatcher's existing generic per-element read/allocate mechanism to serve its 3 new types; it did not add a second dispatch mechanism. | High | ✔ promoted | [EXP-2003](../experiments/EXP-2003-rom2-alm-records/) |
| R2-ASSET-024 | `R2.0002`'s case 0, case 6, case 8 and case 9 each gate one or more field reads on `formatVersion` thresholds, read directly from the decompiled body in source order: case 0 has four (`0x47d`/1149, `0x4cd`/1229… | High | ✔ promoted (amended) | [EXP-2003](../experiments/EXP-2003-rom2-alm-records/) |
| R2-ASSET-025 | No literal reference to `templates.bin` (or two plausible variant spellings) exists anywhere in `allods2.exe`'s image, by direct string search — confirmed, and its bound corrected, below. | High | ✔ promoted | [EXP-2003](../experiments/EXP-2003-rom2-alm-records/) |
| R2-ASSET-026 | `allods2.exe` contains its own copy of the exact Data.bin loading shape `DAT-LOC-001` already publishes for ROM1's `rom.exe`: a guard flag at a fixed offset (`+0xf0`) on a long-lived object makes the load run at most once… | High | ✔ promoted | [EXP-2003](../experiments/EXP-2003-rom2-alm-records/) |
| R2-ASSET-027 | ROM2's own corpus does not exceed ROM1's own corpus maximum in `W`, `H`, or `#objects`/`#units` (record-0 metadata, `ALM-META-024`/`ALM-META-025`), and exceeds it in `#players` — but within an already-published structural… | High | ✔ promoted (partially retracted) | [EXP-2003](../experiments/EXP-2003-rom2-alm-records/) |
| R2-ASSET-029 | ROM1's DAT-GRAM-003 grammar, corrected only in group C's raw byte block (widened from ROM1's published 10 bytes to 14), replayed corpus-wide reaches EXACT 0 residue on both ROM2 `data.bin` files (client 149 971 B, server 152… | High | ✔ promoted | [EXP-2004](../experiments/EXP-2004-rom2-databin-schema/) |
| R2-ASSET-030 | The full 2556-byte client/server `data.bin` size delta (`R2-ASSET-012`) is located exactly, not merely bounded. | High | ✔ promoted | [EXP-2004](../experiments/EXP-2004-rom2-databin-schema/) |
| R2-ASSET-031 | ROM2's group title arrays, read via the corpus-wide-clean grammar (`R2-ASSET-029`) and diffed column-for-column against ROM1's own published `DAT-SCHEMA-007` list (`databin-slots.csv`), are IDENTICAL on 6 of 8 groups (A… | High | ✔ promoted | [EXP-2004](../experiments/EXP-2004-rom2-databin-schema/) |
| R2-ASSET-032 | Replaying the corpus-wide-clean grammar (`R2-ASSET-029`) against `templates.bin` reaches the same divergence point `R2-ASSET-005` already reported under the unmodified grammar — group A, `Shapes` collection, entry 112… | Medium | ✔ promoted | [EXP-2004](../experiments/EXP-2004-rom2-databin-schema/) |
| R2-ASSET-033 | Classifying `allods2.exe`'s Data.bin-reading population against `a2server.exe`'s own function census (`EXP-2001`'s already-published `allods2.tsv`/`a2server.tsv`, `tools/enginematch`'s strict… | High | ✔ promoted | [EXP-2004](../experiments/EXP-2004-rom2-databin-schema/) |

### R2-ASSET-001

ROM2's `.res` container is byte-identical to ROM1's `&YA1` container (`RES-MAGIC-001`, `RES-HDR-002`, `RES-ACCEPT-031`, cross-reference only). All 11 top-level `.res`/`.RES` files (`MUSIC.RES`, `graphics.res`, `main.res`, `movies.res`, `patch.res`, `scenario.res`, `sfx.res`, `speech.res`, `video.res`, `world.res`, `world_srv.res` — the population is **11**, not the 10 this experiment's own brief named; `MUSIC.RES` was the omission) open with `internal/rom.OpenArchive`, UNMODIFIED for this experiment, and every one carries magic `26 59 41 31` ("&YA1"). Applying RES-ACCEPT-031's stricter, non-engine-required corpus invariant (every file node's payload range inside `[24,regOff)`, exact contiguous tiling, printable-ASCII names) finds **0 violations across all 11 containers** — every file payload range tiles `[24,regOff)` exactly. The entry-extension vocabulary inside these containers is **not** a subset of ROM1's own: 12 of ROM2's 14 non-empty extension categories match ROM1's exactly (`.16`, `.16a`, `.256`, `.alm`, `.bin`, `.bmp`, `.dat`, `.pal`, `.reg`, `.txt`, `.wav`, plus the extensionless entry both roots have), but `.pkt` (2 files — `data/itemname.pkt` in `world.res` and in `world_srv.res`, `R2-ASSET-012`) and `.smk` (8 files, all in `video.res` — Smacker video) appear in **neither** ROM1 EN's nor ROM1 RU's own container population, measured by running this same extension census, unmodified, rooted at each ROM1 install as a positive control (`res-rom1-en/res-extensions-total.tsv`, `res-rom1-ru/res-extensions-total.tsv`: 12 categories each, identical set, no `.pkt`/`.smk` row in either)

**Confidence.** High (the discriminating fact is that the reader is the exact ROM1 package, unmodified, and the STRICT corpus check — which the engine itself does not require and which has no per-file tolerance — also passes with zero exceptions on all 11 files; a variant `.res` layout that merely LOOKS like `&YA1` at the header would not also satisfy exact byte-for-byte payload tiling on every one of 11 differently-sized archives). The extension-novelty finding is a direct census count run identically on both games, ruling out "ROM2's container reader/extension-splitting logic itself invents these two names" as an explanation

### R2-ASSET-002

ROM2's `.alm` file header uses ROM1's exact field layout (`ALM-FRAME-031`, `ALM-HDR-001`, cross-reference only), not byte-identical VALUES. Over the full population — 37 root `.alm` files + 46 `M7R\0`-magic payloads nested in `scenario.res` (named `<n>.alm`) = 83 maps, not the ~30 this experiment's own brief assumed — every one carries magic `4D 37 52 00` ("M7R\0") and header field `hdrLen=20` (83/83, both fields uniform with 0 exceptions), and every one's first record reads as type 0 with a payload `>= 0x28` bytes, from which `W`/`H` are read at `+0x00`/`+0x04` per ALM-HDR-001. Replaying ALM-HDR-001's own corpus arithmetic identity `dataSize = 4*W*H + 72` (an independent cross-check spanning 3 separately-read fields, unaffected by the correction below since `W`/`H` are read before it applies) holds on **83/83**, 0 exceptions. Record 0's own declared `payloadSize` is a corpus-wide constant **644** (ROM1's own constant: **632**, `ALM-SEC-004`) — a genuine 12-byte content difference — and separately, record 0's TRUE span (its header's end to record 1's header's start) is **660** bytes, 16 more than even the declared 644: a `type0PayloadOverhang` this survey had to add to its own cursor arithmetic to reach record 1 correctly. Replaying that same +16 correction against ROM1's own two preserved roots, as a falsification check, does NOT also produce a clean walk (`alm-control.txt`: ROM1 EN 0/38 clean, ROM1 RU 0/34 clean, both with `firstDivergent` at record 1 uniformly) — ruling out "this is a universal reader forgiveness that would clean up any file, ROM1 included." Before this correction, this survey's own tool carried the uncorrected 644-byte advance forward into every later record read, desyncing the cursor; the far-out `typeId` values that produced (e.g. `343807103`, `4292870144`) were an artifact of that desync, not a ROM2 grammar fact (`R2-ASSET-003`, Attempts to falsify)

**Confidence.** High (three independently-positioned fields — `dataSize` from the file header, `W` and `H` from record 0's payload — satisfying one fixed arithmetic identity on 100% of an 83-file corpus is not plausible if any of the three were being read from the wrong offset; this rules out "the offsets merely look right but are shifted". The 644-vs-632 and +16-overhang facts are direct, uniform, corpus-wide reads with 0 variance; the overhang specifically is confirmed by a targeted falsification control that rules out "any additive fudge factor would work here," not merely asserted by trial against ROM2 alone)

**Amended.** The constant 644 is no longer without a source: the editor's full-map writer declares it as an immediate
and writes 660 bytes (R2-ASSET-231). The writer of the constant is read; its reason is not.

### R2-ASSET-003

Past record 0, ROM2's `.alm` record chain uses ROM1's exact ALM-FRAME-031 record framing (the 20-byte `[tag][hdrLen][payloadSize][typeId][f32]` header, `payloadSize` used unmodified to advance to the next record) — **all 83 maps reach exact EOF with 0 residue**, once record 0's own 16-byte overhang (`R2-ASSET-002`) is applied to the cursor. The originally-reported divergence within the first four records, and the far-out `typeId` values read there, were this survey's own probe carrying record 0's undercounted declared size forward — a cursor desync, not a ROM2 grammar change (Attempts to falsify). Two corpus-wide CONTENT differences remain, distinct from framing: `recordCount` (file header `+0x0C`) is **13** on all 83 maps (ROM1: constant 10, ALM-HDR-001 — 3 more record types recorded, not 3 more framing fields); `formatVersion` (`+0x10`) is **1300** on 45 of the 46 `scenario.res`-nested maps and **1600** on the 37 root maps plus that one exception (ROM1: constant 990). All 13 `typeId` values `0..12` occur exactly once per map, corpus-wide, in one canonical order — `[0,1,2,3,5,11,4,9,8,6,7,10,12]`, 83/83 uniform. Replaying ROM1's own per-type payload-size formulas (`ALM-SEC-004`, `ALM-GRID-032`, `ALM-GRP-020`, `ALM-UNIT-018`, transcribed unmodified) against each record's declared `payloadSize`: types 1 (`2*W*H`), 2/3 (`W*H`), 5 (`76*nPlayers`) match exactly on **83/83**, 0 exceptions. Type 6 (ROM1's own formula, ALM-UNIT-018: `70*nUnits`) matches on **0/83** — but on all 83, the declared value instead equals exactly `48*nUnits` for the SAME `nUnits` read from record 0's own metadata (`alm-records.tsv`: `predicted = 70*nUnits` and `got = 48*nUnits` hold simultaneously and exactly on every one of the 83 rows checked) — a clean, corpus-uniform alternate constant, not scatter around 70. What accounts for 48 bytes/unit rather than ROM1's 70 was not decoded by this initial survey; that byte-width question is subsequently resolved by R2-ASSET-024, without assigning new field meanings. Types 4, 7, 8, 9, 10, 12 have no published ROM1 per-type formula to replay (581 of 1079 total records read corpus-wide are outside `{0,1,2,3,5,6}`)

**Confidence.** High for framing-past-record-0 being identical: reaching exact 0-residue EOF on 100% of an 83-file corpus, for all 13 record types, using ONLY ROM1's unmodified field layout plus one documented, falsifiably-scoped correction, is not plausible if the record BODY grammar had actually changed shape (an extra field or different stride would desync the chain somewhere across 83 varied files) — this rules out "the record framing itself changed," the alternative the original, uncorrected version of this row could not exclude. High also for `recordCount`/`formatVersion`/`typeId`-population/ordering (direct, uniform, 0-variance reads) and for the type-6 formula-mismatch FACT itself (an exact, corpus-uniform arithmetic identity, not a scatter plot); no confidence is asserted for the type-6 mismatch's own CAUSE, which this survey does not decode

### R2-ASSET-004

`world.res:data/data.bin` and `world_srv.res:data/data.bin` (149 971 and 152 527 bytes) both parse under DAT-GRAM-003's wire grammar (cross-reference only) identically to ROM1 EN through group A's title array: the leading **102 bytes** are byte-identical to ROM1 EN's own `world.res:data/data.bin`, confirmed two independent ways — a raw byte-for-byte common-prefix comparison from offset 0, and group A's own parsed title-array span landing on the same boundary, `[0,102)`, in both files independently. (An earlier review pass cited 32 bytes; that number does not reproduce — 102 is this survey's own, independently re-derived figure, matching the title-array span exactly.) Past that: `Materials` is fully consumed at count 16 (ROM1: 16, exact match) and `Shapes` at count 7 (ROM1: 5 — 2 additional rows, the one difference inside group A); group B's title array is 30 strings (ROM1: 30, exact match) with `Magic` fully consumed at count 50 (ROM1: 50, exact match); group C's title array is 18 strings (ROM1: 18, exact match) and the declared `Armors` count reads 31 (ROM1: 31, exact match) — three independent exact count matches beyond the shared prefix. Only 3 of 31 `Armors` entries are then consumed before a length-prefixed field read demands more bytes than either file has left, at an offset exactly equal to that file's own total size for BOTH files (149 971 and 152 527) — a fact about running out of bytes (any bounds-checked reader that overruns necessarily reports its failure at the file's own remaining-byte count), not independent evidence of anything past that. Per-entry byte spans for the 3 consumed `Armors` entries (`databin-walk.txt`): entry 0 spans 87 bytes (comparable to ROM1's own Armors-collection average of ~91.5 B/entry, `(11231−8486)/30`); entry 1 spans 15 bytes (already short of any plausible 18-field armor record); entry 2 spans 5135 bytes (about 56x the ROM1 average). The visible break in plausible per-entry sizing is at entry 1, not entry 0 or "after 3" — entry 0's own SPAN is not itself anomalous, though this survey reads no entry CONTENT, so whether entry 0 is already invalid by content cannot be determined from a span measurement alone. This initial replay's stopping point is superseded on reach by R2-ASSET-029, R2-ASSET-030 and R2-ASSET-031; the original measured spans and their confidence qualifications remain unchanged

**Confidence.** High for the schema/prefix match: rules out "this is a coincidentally similar but structurally unrelated container" — three independent exact count matches (16, 50, 31) plus a byte-identical 102-byte prefix (which, per the redacted title-length list, has the same 11 title lengths as ROM1's own visible title strings) would not survive an unrelated format by chance. The divergence-lands-at-EOF fact is reported but is NOT part of this rationale — it is true of any overrun read by construction and does not discriminate between hypotheses. Medium for the entry-1-onward characterization: the byte-span progression (87, 15, 5135) is directly observed and reproducible, but content is never read, so entry 0's own validity is Unknown, not asserted either way

### R2-ASSET-005

The ROM2 root's `templates.bin` (61 802 bytes) is a distinct file from `world.res`'s own `data/data.bin` — different size, different content (`R2-ASSET-004`) — but whether it shares DAT-GRAM-003's own wire grammar at all is **Unknown**, not "Data.bin-shaped": this survey's replay of that exact grammar (`u16` title count, then `u8`/`0xff+u16`-length-prefixed strings) reads a declared count of 54 and consumes to byte 1698 with 0 read errors, then its `Shapes` collection (declared count 2560) runs out of bytes at entry 112, offset 35 004 of 61 802. But the title-array READING itself is not trusted as templates.bin's real grammar: the first two of the 54 "title" lengths read as 0 (`alm`-style formula cross-checks find no such anomaly elsewhere in this survey; a real title string being 0 bytes twice in a row is implausible), and an independent, content-free alternate reading of the SAME head bytes fits at least as well and needs no 0-length titles: a `u32` count (54 — matching the `u16` reading's own value, since a small `u32`'s upper 16 bits are zero either way) followed by a `u32` length field (11) followed by 11 bytes that ARE printable ASCII (`databin-walk.txt`'s "alternate raw head reading"). This survey does not decode which reading, if either, is templates.bin's real grammar — so whether its title/collection LAYOUT is DAT-GRAM-003-shaped at all is left open. This row records only: the file is distinct from `world.res`'s data.bin; the DAT-GRAM-003 replay's own byte offset of divergence (35 004); and the two candidate head readings, both directly observed, neither asserted as correct

**Confidence.** **Unknown** for templates.bin's own wire grammar — two candidate head readings (`u16`-count/`u8`-length-prefix vs `u32`-count/`u32`-length-prefix) both fit the observed head bytes with 0 read errors, and this survey has no independent field cross-check (no `W`/`H`-style arithmetic identity, unlike `R2-ASSET-002`) to prefer one over the other. High only for the directly observed, reading-independent facts themselves: the file's distinctness from `world.res`'s data.bin, the DAT-GRAM-003 replay's own divergence offset, and the literal output of both head readings

### R2-ASSET-006

ROM2's nested inline registries are byte-identical to ROM1's REG-FMT-031 grammar (cross-reference only), found the same way RES-SCOPE-015 found ROM1's — by `&YA1` magic inside a container's file payloads, not by a `.reg` name. Across all 11 `.res` containers, **19** such payloads exist (`graphics.res` 5, `scenario.res` 1, `sfx.res` 1, `video.res` 8, `world.res` 2, `world_srv.res` 2) and **19/19 parse cleanly**: header fields read, `recordCount` 32-byte records read, and the payload tiles `0x18 + recordCount*32 + 4 + poolLen` exactly to the payload's own end, 0 exceptions. `world.res` and `world_srv.res` each nest the identical pair `data/ai.reg` (156 B) and `data/map.reg` (1020 B), matching `split.go`'s independent byte-for-byte size comparison (`R2-ASSET-012`)

**Confidence.** High (100% of the full population — an exhaustive by-magic search, not a sample — satisfies an exact-tiling grammar with a 4-field header, a record array, and a length-prefixed pool all agreeing to the byte; this is the same discriminating strength RES-ACCEPT-031 and REG-FMT-031 already carry on ROM1, replayed here without modification)

### R2-ASSET-007

ROM2's `.16a` and `.256` sprite containers are byte-identical in framing to ROM1's (`SPR16A-STRUCT-001`, `SPR256-STRUCT-001`, cross-reference only), measured over the FULL population found by the extension census, not a sample: `.16a` **623/623** (100%) walk with exact tiling from the trailer-derived frame count through every frame's `[w,h,dataSize,data]` header to the trailer boundary, 0 exceptions (ROM1 EN and RU: **542/542** each, same code, positive control). `.256` **1916/1929** (99.3%) walk exactly clean; of the remainder, 8 are 0-byte stub entries (not evaluable — e.g. `cursors/cast.256`, `cursors/defend.256`) and **5 show residue** (every frame internally consistent, but bytes remain between the last frame and the trailer). All 5 residue `.256` files are **sha256-identical** to the identically-named node in ROM1 RU (`spr-residue-identity.txt`, full population, not sampled: `interface/myitem.256`, `interface/shopframe.256`, `interface/shopitem.256`, `projectiles/goblin/arrow.256`, `projectiles/goblin/arrowb.256`) — the already-published `SPR256-EXC-017` Bucket-B pattern (a bracketed secondary section appended after the frame data, `0x80000001…0x80000001`, resolved by `SPR256-EXC-020` as loader-inert) reproduced byte for byte, not a ROM2-specific extension

**Confidence.** High for the framing match itself (full-population, not sample-limited, with the trailer/palette-flag/frame-tiling logic exercised on nearly 2500 files, a clean ROM1 positive control on `.16a`, and only the two named, separately-characterized exceptions on `.256`). High also for the residue files' identity: a full-population sha256 comparison against ROM1 RU, 0 exceptions on 5/5, directly rules out "this is new ROM2 content that happens to look similar" — the only alternative a shape/size match alone could not exclude

### R2-ASSET-008

ROM2's `.pal` palettes match one of ROM1's two known shapes (BMP colour table at a fixed seek, or a flat 16×1024-byte block — `formats/pal/format.md`, cross-reference only) on **159/159** (100%) of the full population found by the extension census — 0 files matching neither shape. Of the 156 matching the BMP-colour-table shape, all **156/156** also pass the strict structural test `bfOffBits == 0x436 && biBitCount == 8` (0 partial matches — no file has the outer BMP shape without also having the exact expected header field values); the other 3 match the flat 16×1024-byte shape. ROM1 EN and RU each show the identical breakdown proportionally on their own smaller population, run through the same code as a positive control: **82/82** total, **79/79** shape-A-and-strict, 3/3 shape B, 0 matching neither, on BOTH roots (`spr-rom1-en/spr-summary.txt`, `spr-rom1-ru/spr-summary.txt`)

**Confidence.** High (full population, binary shape test, 0 exceptions — the only way this could mislead is if a THIRD shape happened to alias one of the two structural tests, which a 100%-clean population of 159 varied-size files makes implausible without at least one visible outlier). The strict field-value test strengthens this further and is itself controlled: it also passes 100% on both ROM1 roots' own smaller population under the identical code, ruling out "the strict test is loose enough to pass almost any BMP-shaped blob"

### R2-ASSET-009

ROM2's `.16` bitmap font containers (the SPR16A-TRLR-012 no-palette variant, cross-reference only) are a complete population of 3 files, and 2 of the 3 do not tile exactly to the trailer despite every individual frame validating. All 3 have `hasPalette=false` (matching ROM1's own "a bare `.16` never carries a palette" rule) and the trailer-declared frame count is walked in full for every file with no single frame's `[w,h,dataSize]` header ever exceeding file bounds: `font3.16` (64 frames) consumes exactly to the trailer, 0 residue; `font1.16` (224 frames) leaves 17 716 bytes between the last frame and the trailer; `font2.16` (224 frames) leaves 32 bytes. Both residue files, `font1.16` and `font2.16`, are **sha256-identical** to the identically-named node in ROM1 RU (`spr-residue-identity.txt`, full population). This is the already-published `SPR16A-FONT-014`/`SPR16A-FONT-021` finding — older in-place-overwrite build layers of the same font, each boundary run the byte-suffix of a record cut by the next build's own end — reproduced byte for byte in ROM2, not a ROM2-specific phenomenon. What the residue bytes hold is not re-decoded here — that decoding is `SPR16A-FONT-014`/`-021`'s own, cross-referenced, not repeated

**Confidence.** High — a full-population sha256 identity against ROM1 RU (not a shape or size match) is a byte-for-byte proof this is the SAME file, not merely a similarly-shaped one, which resolves what an earlier pass left as an n=2 correlation ("residue correlates with 224 frames") into a direct identity check: these bytes are not new ROM2 content at all

### R2-ASSET-010

ROM2's `main.res` still carries a `text/` directory of CRLF-delimited string-table files (TEXT-STRTAB-023, cross-reference only): all 15 of TEXT-STRTAB-023's named files (`main.txt` through `credits.txt`) are present under `main.res:text/`, and `patch.res:patch.txt` is present, matching ROM1's own load-order population exactly by name. The directory is also substantially larger: **67** files live under `main.res:text/` (**52** beyond the 15 ROM1 names found there, not 54 beyond 14 — recount from `text-strtab.tsv`'s own per-container rows), plus the 1 file under `patch.res` (68 corpus-wide, matching `res-extensions-total.tsv`'s `.txt` row). Of the 52 beyond ROM1: **46** are `missionNN.txt` campaign files, `mission10.txt` through `mission110.txt` (not every number in between is present, 46 of a possible 101), and **6** are new non-mission names: `globalmap.txt`, `help.txt`, `itemserv.txt`, `quest.txt`, `town.txt`, `docs/1.txt`

**Confidence.** High (a presence/name check over a fully enumerated directory listing, not a parse-dependent measurement — every one of the 15 names either is or is not present, and all 15 are, alongside a directly counted, exhaustively-enumerated 52 additional files)

### R2-ASSET-011

ROM2's text-shaped nodes (`.txt`/`.ini`/`.lst`/extensionless payloads in any of the 11 `.res` containers — 69 nodes, 513 002 bytes: 68 `.txt` files corpus-wide plus 1 extensionless node, ROM2 having 0 `.ini`/`.lst` files anywhere; a broader, container-wide population than `R2-ASSET-010`'s text/-path-scoped 68, not the same count by coincidence of definition) do not stay inside TEXT-CONV-001's two source blocks `{0x80..0xAF, 0xE0..0xEF}` (cross-reference only) the way ROM1's own text does. Measured fresh with this survey's own tool and its own population definition, as a same-tool positive control (not cited from TEXT-FIT2-013's differently-scoped 87293/87293 figure, which also folds in `.reg` and `data.bin` embedded strings this survey counts separately): ROM1 EN scores 1/1 high bytes in-domain (100.0000%, 425 nodes) — with only 1 high byte total, this control carries no discriminating information and is reported for completeness only, not as support. ROM1 RU scores 87446/87446 (100.0000%, 436 nodes, corroborating TEXT-FIT2-013's conclusion independently): of those, 62933 fall in `0x80..0xAF` and 24513 in `0xE0..0xEF` — RU's in-domain share spans BOTH source blocks. ROM2 scores only 210405/317058 (**66.3617%**) in-domain, and its in-domain share does NOT span both blocks the way RU's does: **0 (zero)** of ROM2's 317058 high bytes fall in `0x80..0xAF` at all (against RU's 62933); ROM2's entire in-domain total of 210405 is inside the single shared `0xE0..0xEF` window. The remaining 106653 out-of-domain bytes (33.6%) populate 47 of the 64 values in the two blocks TEXT-CONV-001's converter never touches, `0xB0..0xDF` and `0xF0..0xFF`, and the populated values are not spread evenly across that range: all 16 of `0xF0..0xFF` are used, 31 of 32 of `0xC0..0xDF` are used (only `0xda` is absent), and **none** of the 16 values `0xB0..0xBF` appear at all — see `evidence/text/text-domain-census.txt` for the exact per-value histogram

**Confidence.** High, resting on the RU control alone (n=87446, not the uninformative EN n=1): a same-tool, same-population-definition comparison where ROM1 RU measures a clean, exact 100.0000% under this survey's own code rules out "the population or the domain test itself is biased toward a fit" as the explanation for ROM2's 66.3617% — the identical instrument finds a real, large, structured gap only on ROM2. The 0-of-317058-in-`0x80..0xAF` finding is a direct count, not an inference

### R2-ASSET-012

`world.res` and `world_srv.res` hold the identical 5 top-level `data/` entry names (`ai.reg`, `data.bin`, `itemname.bin`, `itemname.pkt`, `map.reg` — 0 client-only, 0 server-only entries), diffed with the unmodified ROM1 archive reader on both containers. 4 of the 5 are byte-identical in size (`ai.reg` 156, `itemname.bin` 982, `itemname.pkt` 7763, `map.reg` 1020); `data/data.bin` differs — client 149 971 bytes, server 152 527 bytes, the server copy 2556 bytes larger — consistent with `R2-ASSET-004`'s finding that both copies share groups A/B exactly and diverge only from group C onward, where the extra server-side bytes could live

**Confidence.** High (a direct entry-name-and-size diff over a fully enumerated 5-entry population on both sides; no parsing beyond what `R2-ASSET-001` already establishes for the container reader itself)

### R2-ASSET-017

ROM2's per-map `typeId` set and record order strictly contain ROM1's own (Q1; `R2-ASSET-003` already publishes ROM2's own flat order and set — this row adds the cross-game RELATION and one population exception). ROM1's own corpus (this survey's own instrument, run fresh against both preserved roots for the first time under one tool): all 38 EN maps and 33 of 34 RU maps carry `typeId` set `{0..9}` in one canonical order, `[0,1,2,3,5,4,9,8,6,7]`, uniform with 0 exceptions in that population. The one RU exception is `Horror.alm`: its own file header declares `recordCount=4` (types `{0,1,2,3}` only — no players/objects/units/triggers/loot/type-9 records at all), confirmed by a direct raw header read (`magic M7R\0, hdrLen 20, dataSize 262216, recordCount 4, formatVersion 990`, file size 262876 bytes), against the EN root's own same-named `Horror.alm` carrying the full 10-record set at 409386 bytes. **Correction, finding 7:** a byte comparison over the shared 262876-byte prefix (`horror-diff.txt`) finds exactly 2 differing offsets — file header `+0x0C` (`recordCount`, EN 10 → RU 4, the exception already published above) and payload offset 152 (record 0's own `+0x70`, value not reported per the install-byte boundary) — with every other byte identical, including `dataSize` and `formatVersion`. RU is 146510 bytes shorter than EN with no other divergence in what the two files share: the RU file is EN's own file with `recordCount` rewritten and the trailing bytes for the now-uncounted records cut off, not an independently authored 4-record map. This is still a ROM1-corpus population fact, not a ROM2 one, but it is one truncated copy of an EN map, not a second authored map — "38/38 EN and 33/34 RU" counts files that pass the typeId-set/order test, not 34 independently authored RU maps

**Confidence.** High for the order-containment relation (a full, 0-exception population comparison on both sides, not a sample; the alternative this rules out is H1-disjoint-in-part — a shared `typeId` number reused for unrelated ROM2 content would not also preserve ROM1's own relative record ORDER around it, and it does, on every file). High for the truncation reading: a 2-byte total divergence over a 262876-byte shared prefix, with the file's own declared `recordCount` explaining the size difference exactly, is not plausible as an independent re-encode producing the same byte stream by coincidence

### R2-ASSET-018

Nine of the ten shared `typeId`s parse ROM1's own unmodified per-type formula/walk to exactly 0 residue on all 83 ROM2 maps and both `formatVersion` groups (1300, 1600) uniformly, or fail on all 83 maps and both groups uniformly (Q2's H2-generation vs H2-format test). Types 1, 2, 3, 5, 7, 8, 9: pass 45/45 at `formatVersion` 1300 and 38/38 at 1600 (0 exceptions, both groups) — H2-identical. Types 0 and 6: fail 0/45 and 0/38 (both groups) against ROM1's own unmodified formula — already known to instead match a corpus-uniform alternate constant (`R2-ASSET-002`'s +16 record-0 overhang, `R2-ASSET-003`'s `48*nUnits` for type 6) — H2-extends, and the 0/45-and-0/38 split confirms this is NOT formatVersion-gated either. Type 4 is the tenth, and does not fit the same two-way split. **Correction, findings 5 and 6:** replaying three distinct rules independently, cross-tabbed by `formatVersion` (`type4-rule-crosstab.txt`) — ROM1's own unmodified literal `kind==0x21` test (`type4Walk`), a low-byte mask `(kind&0xff)==0x21`, and the dispatcher's own ground-truth condition `kind==0x21||(kind&0x1000000)!=0` (`R2-ASSET-019`) — only the FIRST of these three shows a `formatVersion` split: 45/45 at 1300, 19/38 at 1600 (this row's earlier draft misattributed these two numbers to "a first, empirically-derived low-byte-mask rule"; they are ROM1's own literal rule's numbers). The low-byte mask and the ground-truth condition both reach 83/83 at both groups — neither one splits by `formatVersion` on this corpus. The 19 files where ROM1's literal rule fails are exactly the 19 files carrying `kind` value `0x1000021` (`0x21` with bit 24 set), and all 19 are at `formatVersion` 1600; 0 of the 45 `formatVersion`-1300 files carry that value or any other kind sharing the `0x21` low byte (`type4-kind-partition.txt`). So type 4's own correct structural rule (the dispatcher's ground truth) is itself uniform across both `formatVersion` groups — H2-generation is excluded for the RULE, matching the other nine types — but the corpus CONTENT that exercises the rule's extension arm is completely `formatVersion`-partitioned: `0x1000021` is a `formatVersion`-1600-only kind value in this corpus, full stop, which the row's earlier flat "no shared `typeId` shows a split that tracks `formatVersion`" wording denied without stating

**Confidence.** High for the H2-generation-excluded-per-correct-rule finding: a real formatVersion-gated shape change in a type's own correct rule would show as a pass/fail split under that rule, and none of the ten types shows one under its own correct rule — verified for type 4 specifically by testing three distinct candidate rules independently rather than asserting the chosen one is correct. High, as a directly counted fact, for the `0x1000021`/`formatVersion`-1600 partition (19 of 19 exception files carry it, 0 of 45 non-1600 files do) — this is a population statement, not an inference, and is reported separately from the rule-uniformity finding, not folded into it

### R2-ASSET-019

The condition that selects ROM2's 28-byte extended type-4 (placed object) record layout over the 20-byte base layout, read directly from `allods2.exe`'s decompiled dispatcher `R2.0002` (case 4), is `kind==0x21 || (kind&0x1000000)!=0` — `kind` at the same record `+0x08` offset ROM1's own `ALM-CLS-036`/`ALM-OBJ-034` already document. `ALM-CLS-036` already publishes `kind==0x21` as ROM1's own extension trigger; ROM2's dispatcher extends that exact-match test with an independent bit-24 flag that also triggers the same 28-byte layout regardless of the low byte. Replaying this exact condition reaches 0 residue on 83/83 ROM2 records (`structure-summary.txt`). **Correction, finding 5:** the stated discriminator for this reading was wrong and is replaced, not merely softened. This corpus's own type-4 `kind` vocabulary is exactly two values, `0x21` and `0x1000021` (`type4-kind-census.tsv`), so a low-byte mask `(kind&0xff)==0x21` classifies every one of the 83 files identically to this ground-truth condition — both reach 83/83 at both `formatVersion` groups (`type4-rule-crosstab.txt`); the corpus cannot discriminate the two. What the corpus DOES separate this condition from is ROM1's own unmodified literal `kind==0x21` exact-match test, which reaches only 64/83 (`R2-ASSET-018`) — that is the one rule whose pass rate differs by `formatVersion`, not the low-byte mask

**Confidence.** High for the condition itself — read directly from the decompiled dispatcher body (cross-checked against the function's own raw, byte-free disassembly, not the decompiled C alone), and its own replay reaches 0 residue on the full 83-map/all-type-4-records population, which a materially wrong condition could not achieve by chance. Explicitly not claiming more: this experiment's own corpus cannot separate this exact condition from a simpler low-byte mask, since no observed record carries a kind that would make the two disagree (one sharing the `0x21` low byte with bit 24 clear, or vice versa) — the code read, not a corpus discrimination, is this row's basis

**Amended.** The sentence "This corpus's own type-4 `kind` vocabulary is exactly two values, `0x21` and `0x1000021`" holds for the files that census described and no wider. R2-ASSET-123 reads the same field (low word of dword 0x08) in the 46 campaign maps per root and finds kinds 0x46..0x4b on 13 records per root, in maps 10, 20, 21, 30, 40, 50 and 76. Both walks end at their payload end under the 20/28-byte rule, which is not in question. Whether those maps are in the 83-file population of this claim is not established here; the low-byte-mask remark stands for that population only. See retracted.md. R2-ASSET-237 censuses the root maps: they hold 8 Pointers, 50 Shops and 50 Inns (EN) and 8, 151, 132 (RU).

### R2-ASSET-020

`allods2.exe`'s ALM record dispatcher `R2.0002` enforces a widened, code-verified acceptance ceiling, not merely a corpus that happens to ship higher values. Before its per-record loop it runs `strcmp(<header>, [L2.00002])` where the global at `L2.00002` holds `"M7R"` (the printable prefix of ROM1's own `M7R\0` magic, `ALM-HDR-001`) — mismatch fails with error code 2; `recordCount<3` fails with error code 3, the identical threshold ROM1's own `ALM-META-024` gate uses (`>=3` accepted); `formatVersion > 0x640` (1600 decimal) fails with error code 4 — ROM1's own `ALM-META-024` gate on `rom.exe`'s equivalent function is `<=1001` (`0x3e9`). This reads the ENGINE'S OWN compiled boundary, not the corpus's observed values (`R2-ASSET-003` already reports those: 1300, 1600) — the ceiling sits exactly at the higher of the two shipped values, with no headroom measured above 1600

**Confidence.** High for the three gate facts themselves (magic substring, `recordCount` threshold, `formatVersion` ceiling), each read directly from one decompiled acceptance-gate block, not inferred from what ships; this discriminates "the engine's own limit widened" from "the shipped corpus just happens to use higher numbers than ROM1's own corpus, but an unwidened engine would still reject them" — the latter is excluded because the ceiling is read from the CODE'S own comparison, not backed out from what files exist

### R2-ASSET-021

`R2.0002` (`allods2.exe`, entry `R2.0002`) is ROM2's own record-body dispatcher, the counterpart of ROM1's `R0478` (`ALM-META-024`). Located by full-image cross-reference from EXP-2001's own already-`identical`-classified callee pair (`classification.tsv`: ROM1 `R0467`/`R0466` ↔ ROM2 `R2.0003`/`L2.00003`, ROM1's own header/record readers): a full xref scan (`callto:R2.0003`, `callto:L2.00003`) finds exactly 1 caller each, both `R2.0002` (call sites `L2.00004`, `L2.00005`). Its body is an outer acceptance gate (`R2-ASSET-020`), then a loop bounded by the header's own record count, each iteration reading one record header then a `switch` on its type field with exactly 13 cases — `0,1,2,3,4,5,6,7,8,9,10,0xb,0xc` — plus one `default` case that calls a single generic vtable slot (`+0x30`, distinct from every named case's own `+0x3c`) with no type-specific logic: the dispatcher does not hard-reject an out-of-range type id, it simply has no dedicated case for one. Independently, `tools/r2alm`'s full corpus enumeration finds every one of the 83 files uses exactly `typeId` `0..12` and no others (`population-table.tsv`) — the code's 13 dedicated cases and the corpus's 13 observed types match exactly

**Confidence.** High — a sole-caller convergence from TWO independently-already-verified-identical functions onto exactly one address rules out "one of several plausible dispatcher candidates was picked"; the case-count/corpus-population match (13 dedicated cases, 13 observed types, both independently derived) is a second, unrelated-instrument cross-check of the same identification

### R2-ASSET-022

ROM2-only types 10, 11 and 12's element counts are read from the type-0 (metadata) record's own version-gated fields, never from the type's own record payload. Read directly from `R2.0002`'s decompiled body: case 10's loop bound is the `u32` field case 0 reads once `formatVersion>=0x47e` (1150); case `0xb` (11)'s three loop bounds are the three `u32` fields case 0 reads once `formatVersion>=0x4ce` (1230); case `0xc` (12)'s loop bound is the `u32` field case 0 reads once `formatVersion>=0x514` (1300) — all three gated fields corpus-uniformly present, since every file's `formatVersion` (1300 or 1600, `R2-ASSET-003`) is at or above all three thresholds (`R2-ASSET-024`). **Correction, finding 4:** this row's own earlier contrast — "unlike every ROM1-documented type, whose own record supplies its own count" — is false and is withdrawn, not narrowed: case 0's own complete field-read table (`dispatcher-findings.md`) shows cases 4, 5, 6 and 8 also take their own loop bounds from type-0 fields read at payload `+0x20` (case 4's `nObjects`), `+0x1c` (case 5's `nPlayers`), `+0x24` (case 6's `nUnits`) and `+0x2c` (case 8's `nType8`) — all four unconditional, not gated. Types 1, 2 and 3 are likewise sized from type-0's own `W`/`H`. Record-0-supplies-the-count is the dispatcher's general mechanism, used by at least seven of the ten shared+new types read here (0 as source; 1, 2, 3, 4, 5, 6, 8 as consumers) plus 10, 11 and 12 — not a ROM2-only-type exception to an otherwise self-counted rule. `tools/r2alm/structure.go`'s own dispatch (`f.nObjects` to `type4Walk`, `f.nPlayers` to type 5, `f.nUnits` to type 6, `f.nType8` to `type8Walk`) and the already-promoted `ALM-META-025` (`+0x1c`=#type5, `+0x20`=#type4, `+0x24`=#type6, `+0x2c`=#type8, all ROM1) already said as much; the previous draft of this row did not check its own contrast against either. What IS distinctive about 10, 11 and 12: they are the only cases whose OWN count field is itself `formatVersion`-gated — zero below the threshold (case 0's own destinations are explicitly zero-initialized before the gates run), so an older-`formatVersion` file still runs the case but iterates zero times, where every other type-0-sourced count (4, 5, 6, 8, and case 0's own twelve unconditional fields) is populated on every accepted file regardless of `formatVersion`

**Confidence.** High — the count-field source (type-0's own payload, not the consuming type's own record) is read directly from the decompiled control flow linking case 0's field reads to case 10/11/12's own loop-bound locals, not inferred from any corpus size relationship. The corrected contrast (gated vs unconditional count fields, not type-0-sourced vs self-sourced) is read from the same case-0 field table, cross-checked against a second, independent source already in this repository (`ALM-META-025` for ROM1, `structure.go`'s own dispatch for this experiment)

### R2-ASSET-023

ROM2 extended the dispatcher's existing generic per-element read/allocate mechanism to serve its 3 new types; it did not add a second dispatch mechanism. Every per-element LOOP (shared type or ROM2-only), read directly from `R2.0002`'s decompiled body, follows the identical pattern: one call to an allocate/append accessor on the record's destination collection, then one or more reads through the same archive object's own vtable slot `+0x3c` into the newly allocated element — **correction, N5:** narrower than "every case": case 0 allocates nothing and reads into the record object's own fields, and cases 7, 9 and 12 each read one leading field (a count word for 7/9, a fixed 28-byte head for 12) before their first allocate call. Every case's per-element reads do route through the same `+0x3c` vtable slot with no differently-shaped reader anywhere in the switch. Type 11 (case `0xb`)'s body runs three separate loops, bounded respectively by the three counts case 0 reads at its own `0x4ce` gate (`R2-ASSET-022`), in the same order they are read. **Correction, N5 (related):** calling this a "three-counted-array record" — as an earlier draft of this row did, echoing ROM1's own type-7 name — inverts the analogy: type 7's three counts are read from its OWN payload (`ALM-TRIG-021`); type 11's three counts are in record 0, not in type 11's own payload at all, so type 11 is three flat arrays, not three *counted* arrays in type 7's sense. The two share a per-element shape (three back-to-back fixed-width loops), not the count-provenance property the retired name implied. **Correction, finding 2:** field widths, count-field offsets and destination collections for all three ROM2-only types ARE decompiler-legible and are published: type 10 is a flat array of 16-byte elements (its allocation call takes the literal element size 16) at `map+0x310`, count `meta+0x30`; type 11 is three back-to-back flat arrays of 12/84/12 bytes at `map+0x338`/`map+0x324`/`map+0x34c`, counts `meta+0x34`/`+0x38`/`+0x3c`; type 12 is one fixed 28-byte head at `map+0x374` (unconditional, one per record) then a flat array of 28-byte elements at `map+0x360`, count `meta+0x40` (`dispatcher-findings.md`, disassembly `L2.00006`-`L2.00007`). Replayed corpus-wide (`type0ext-identity.tsv`): **83/83 for type 10, 83/83 for type 11, 83/83 for type 12** — these are the first per-type size formulas published for these three types. Field-level SEMANTICS — what each byte of a type-10/11/12 element MEANS — are not decoded here and remain Unknown; the previous draft of this row conflated field width (now decoded) with field meaning (still Unknown) under one Unknown clause

**Confidence.** High for the mechanism-reuse structural fact itself (every per-element loop, shared and new, read as following the same two-step allocate-then-vtable-read pattern, with no branch to a differently-shaped reader anywhere in the switch), narrowed by N5 to the loops rather than every case's first instruction. High for the three per-type size formulas — each is a single pushed immediate at a fixed call site, replayed and matched 83/83 against every declared `payloadSize` in the corpus, not merely asserted from the disassembly read alone. Unknown, not guessed, for field content

### R2-ASSET-024

`R2.0002`'s case 0, case 6, case 8 and case 9 each gate one or more field reads on `formatVersion` thresholds, read directly from the decompiled body in source order: case 0 has four (`0x47d`/1149, `0x4cd`/1229, `0x513`/1299, `0x487`/1159, all "if `formatVersion>t` read one more field", no else) — one `u32` (4 B), three `u32` (12 B), one `u32` (4 B) and two `u32` (8 B) respectively, summing to exactly 28 bytes, which is exactly record 0's own TRUE span growth over ROM1 (632→660, `R2-ASSET-002`'s +16-over-declared overhang plus the +12 declared difference, `4+12+4+8=28=660-632`) — a directly-computable arithmetic check against already-published span numbers, not a new probe; this does not determine which specific bytes of that 28 the file's own declared `payloadSize` (644) counts and which land in the undeclared overhang, since that split is a property of the SAVE path this experiment's Ghidra pass (load path only, `R2.0002`) did not read; case 6 has six (`0x47e`/1150 and `0x3db`/987, both "if `formatVersion>t` read, else zero", same direction; `0x456`/1110, selects 2-byte vs 4-byte field width, wider above; and `0x44c`/1100, an outer branch taken only BELOW the threshold, with no else arm at all — the block it wraps, including two nested sub-thresholds `0x3b6`/950 and `0x3d8`/984, is emitted only when `formatVersion<0x44c` and is skipped entirely, not zero-filled, at or above 1100); case 8 and case 9 each gate one field on the same `0x3dd`/989 threshold (read only above it) — the identical numeric threshold `ALM-SACK-065` already publishes for ROM1's own type-8 20-byte-head gate, consistent with the same version-gated-growth lineage `ALM-META-024`/`ALM-SACK-065` document for ROM1, not a new mechanism (case 6's own `0x3db`/987 is close to but not identical to `ALM-META-024`'s listed `0x3da`/986; this experiment does not resolve whether that is a one-version difference or two coincident fields, and asserts neither). Every file in this corpus has `formatVersion` 1300 or 1600 (`R2-ASSET-003`) — above every threshold in this section except case 6's own `0x44c` (and its two nested sub-thresholds), so this corpus takes the newer/larger branch uniformly at every one of those gates, and takes the OTHER (absent) branch, uniformly, at `0x44c` and its nested sub-thresholds: that whole block is provably absent from every one of the 83 files' own type-6 records, not merely absent from some. **Correction, finding 1: the no-confidence clause below is closed.** Reading case 0's and case 6's raw disassembly straight through (not only their threshold gates) finds every field either case reads, in order (`dispatcher-findings.md`, "Case 0's complete field layout" and "Case 6's complete field layout" sections), and summing them closes both reconciliations this row previously declined to attempt. Case 0: twelve unconditional 4-byte fields (48) + the first three gated groups (4+12+4) + three further unconditional fields (64+4+4=72) + the fourth gated group at `0x488`/1160 (8) + one closing unconditional 512-byte field = **660 bytes at any `formatVersion` clearing all four gates** (every file in this corpus) and **632 bytes when none fire** (ROM1's own 990) — replayed per file against every declared type-0 `payloadSize` (`case0-width-check.tsv`): **155/155** (83 ROM2 + 38 ROM1 EN + 34 ROM1 RU, including RU `Horror.alm`'s own 4-record file; every file carries a type-0 record). 660 matches ROM2's own declared 644 plus exactly the already-published `rom2Type0Overhang` (16, `R2-ASSET-002`), now reproduced from the code rather than only fitted to the corpus; 632 matches ROM1's own declared constant (`ALM-SEC-004`) exactly, 0 slack. Case 6: eleven unconditional fields (36) + the `0x47e` and `0x3db` gated fields (4 each, fire uniformly on this corpus) + the `0x44c` block (0, corpus-uniformly absent, as already published) + the `0x456` width selector (4, wide branch) = **48 bytes/unit at this corpus's own `formatVersion`s**; at ROM1's 990, the `0x44c` block fires (28) and the `0x456` selector takes its narrow 2-byte form, giving `36+0+4+28+2=` **70 bytes/unit**: 990 clears the `0x3db`/987 gate, while the `0x47e`/1150 field is absent. Replayed per file against every declared type-6 `payloadSize`, both games (files with no type-6 record, i.e. RU `Horror.alm`, excluded from the denominator, not scored as failing) (`case6-field-check.tsv`): **154/154** (83 ROM2 at 48, 71 ROM1 at 70). The public-edition maintenance corrects three explanatory transcription errors above: the former ROM1 equation omitted the present `0x3db` field; the former case-0 prose counted its fourth gate twice as a fifth; and the former 155-file parenthetical mislabelled the population. The existing experiment summary, complete field table, canonical ALM equations and 155/154 result summaries already give these totals; no measurement or confidence changes. This closes `R2-ASSET-003`'s initial byte-width Unknown and `formats/rom2-alm/format.md`'s **Not yet surveyed** entry for the same question. What remains genuinely open is not the byte count but the semantics: why the writer's own declared `payloadSize` (644) omits exactly 16 of the 660 bytes the loader itself reads, and what (if anything) occupies that gap — this experiment reads the load path only and does not answer it; the declared/overhang split stays Unknown. **N6, checked, not narrowed:** case 0's own four `>`-form thresholds (decompiler-synthesized) each run exactly one below their own raw `>=`-form `JC` constant, confirmed on all four gates with no exception — a real candidate explanation for a one-apart pair, but case 6's OTHER two nested thresholds (`0x3b6`/950, `0x3d8`/984) are already published as EXACT matches to `ALM-META-024`'s own listed values, on gates in the same function and the same nested block as the disputed `0x3db`/`0x3da` pair — so the pattern that would explain the third does not hold for the two adjacent ones this pass could check directly. Whether case 6's `0x3db` and `ALM-META-024`'s `0x3da` are the same field stays Unknown

**Confidence.** High for every threshold value, its direction, and the corpus-uniform branch each one takes (all read directly from decompiled control flow, cross-checked against the corpus's own two `formatVersion` values by direct arithmetic). High for the case-0 and case-6 field-by-field reconciliation: both sums are read from the same raw disassembly already cited for the threshold facts, not fitted to the target numbers, and each is validated per file against the full declared-`payloadSize` population at 155/155 and 154/154 with 0 exceptions — a wrong field list could not reproduce both games' own constants simultaneously by chance. Unknown, unchanged, for whether case 6's `0x3db` and `ALM-META-024`'s `0x3da` are the same field, and for which specific bytes of case 0's 28-byte growth the writer's own declared `payloadSize` counts versus which land in the 16-byte undeclared overhang

**Amended.** The case 6 thresholds `0x47e`/1150, `0x3db`/987 and `0x456`/1110 are tested as `cmp`, `jb`: the two reads are present at the value and above, and the four-byte form is taken at `0x456` and above, not only above it (`ru-dispatcher.txt` `L2.02479`, `L2.02480`, `L2.02481`, read by R2-ASSET-119). The text "if `formatVersion>t`" for these three values is read as "at or above t". The case 0 values are not re-read here. No installed map (1300, 1600) is affected. The open question on the declared 644 is narrowed: the editor's full writer declares 644 as an immediate and writes 660 (the 16 bytes are the four type-0 dwords `+0x34..+0x40`); the reason remains Unknown (R2-ASSET-231).


### R2-ASSET-025

No literal reference to `templates.bin` (or two plausible variant spellings) exists anywhere in `allods2.exe`'s image, by direct string search — confirmed, and its bound corrected, below. Six raw-ASCII needles were originally searched against the whole `allods2.exe` image: `"templates.bin"`, `"templates"`, `"template.bin"`, `"data.bin"` (lowercase), `"data/data.bin"`, `"WorldDataData.bin"` — all six reported 0 hits, and a same-search case-sensitivity control showed the instrument distinguishing case correctly (`"Data.bin"`, capital D, found at four addresses; lowercase `"data.bin"` 0 hits). **Correction, finding 8:** that search covered one binary and exact-case ASCII only. Repeating the `templates.bin`-family and `Data.bin`-family needles across all 12 top-level `.exe`/`.dll` files under the ROM2 root and four encodings (ASCII exact, ASCII case-insensitive, UTF-16LE exact, UTF-16LE case-insensitive — `string-search.tsv`) confirms the `allods2.exe` absence is real under every encoding tested (0 hits, `templates.bin`/`templates`/`template.bin`, all four), so the "case-insensitive coverage was not run" caveat is dropped. But `templates.bin` is not absent from the ROM2 root as a whole: `ROM2 Map Editor.exe` carries the literal string `"templates.bin"` at file offset `0x7afdc`, the only hit anywhere in the 12 binaries. This row's own previous bound list named `engine32.dll`, `scenario.dll` and `a2server.exe` as unsearched — all three are now searched and also report 0 hits — but did not name `ROM2 Map Editor.exe`, which is the one binary in the same preserved root that does carry the string; the previous bound was drawn in the wrong place

**Confidence.** High for the absence AS SEARCHED, now over 12 root binaries and 4 encodings rather than 1 binary and exact-case ASCII only: `allods2.exe` carries no `templates.bin`-family string under any encoding tested. High, as a directly observed positive, that `ROM2 Map Editor.exe` — not `allods2.exe` — carries the string, at one fixed offset. Explicitly bounded to the population searched: 12 root binaries, 4 encodings, the 5 needles tested — not every binary, not every possible spelling, and not a claim about what a network-facing consumer might do with a value it never itself stores as this literal string

### R2-ASSET-026

`allods2.exe` contains its own copy of the exact Data.bin loading shape `DAT-LOC-001` already publishes for ROM1's `rom.exe`: a guard flag at a fixed offset (`+0xf0`) on a long-lived object makes the load run at most once; the fast path (`R2.0004`) opens a loose file at a fixed relative path ending `Data.bin`, falling back to the same relative path as an entry inside the `World.res` archive; on failure of both, it parses the same fixed, named set of 11 source tables `DAT-LOC-001` lists for ROM1 (`Spells`, `Armors`, `Materials`, `Shapes`, `Magic`, `Weapons`, `Shields`, `Magic Items`, `Units`, `Humans`, `Buildings`, here `.txt` not ROM1's `.csv`), then rewrites `Data.bin` (`R2.0005`) — both called only from the guarded once-only entry point `R2.0006`. **Correction, finding 9:** the eleven table names were previously stated as "read directly from three decompiled functions"; they were not — they came from a `.rdata` string dump of `[L2.00008,L2.00009)`, adjacent to but not inside any decompiled body. The function that actually reads them, `R2.0007` (called from `R2.0006` between its source-table parsing and binary-write diagnostics — the same position `DAT-LOC-001` gives ROM1's own `R0682`), is now decompiled directly: it calls the same table-reader helper, `R2.0008`, exactly eleven times with the successive table-name arguments in a nested early-exit chain (each table opened only if the previous one succeeded), in the same order the `.rdata` dump already showed — `Spells, Armors, Materials, Shapes, Magic, Weapons, Shields, Magic Items, Units, Humans, Buildings`. The conclusion is unchanged; what changes is the basis — a decompile of the actual reader, not adjacency in a 336-byte data window. `R2.0006`'s only two callers in the whole binary are `R2.0009` and `R2.0010`; the smaller reads a `"BaseDir"` value under an `"Allods Server"` profile section and takes an argument-count-shaped parameter, consistent with a one-time process/session-startup routine, not a per-map call site (a structural signal, not a full call-graph trace to a named entry point). This experiment did not locate ROM2's own counterpart of ROM1's `R0486` (`ALM-CLS-036`'s type-id-to-definition resolver) — the function that would actually consume an `.alm` record's raw type id against this Data.bin-built table is Unknown; the record dispatcher (`R2-ASSET-021`) stores raw ids into its record objects, and resolution against a type table, if it happens the same way ROM1's does, happens in code this experiment did not trace

**Confidence.** High that a Data.bin-shaped loading subsystem exists and runs in `allods2.exe` — now resting on a decompile of the table-name reader itself (`R2.0007`), not only on 11 names' adjacency to two already-decompiled `Data.bin` literals in `.rdata`, plus the matching guard-offset/fallback structure, which together make an unrelated, coincidentally similar subsystem implausible. Unknown, not H5-databin confirmed, for whether THIS is what an `.alm` record's type id actually resolves against — Q5's own consumer link was not traced, so alongside `R2-ASSET-025`'s templates.bin string-absence this makes H5-databin the structurally more plausible of the two named candidates without confirming it

### R2-ASSET-027

ROM2's own corpus does not exceed ROM1's own corpus maximum in `W`, `H`, or `#objects`/`#units` (record-0 metadata, `ALM-META-024`/`ALM-META-025`), and exceeds it in `#players` — but within an already-published structural capacity, not past it. Measured maxima, both games' own preserved-root corpora, full population: `W` ROM2 256 (`CROSS2.ALM`) vs ROM1 256 (EN `Beast.ALM`, RU `FORESTER.ALM`) — equal, not exceeded; `H` identical pattern; `#objects` ROM2 324 (`CROSS2.ALM`) vs ROM1 478 (EN `Beast.ALM`); `#units` ROM2 785 (`CROSS2.ALM`) vs ROM1 1815 — ROM2 under ROM1's own maximum on both. **Correction, finding 7 (smaller consequence):** the `#units` maximum was attributed to "`Horror.alm`, both roots"; RU's own `extents.tsv` row for `Horror.alm` reports the identical declared `#units`/`#objects` values (1815/415) only because RU `Horror.alm` is a truncation of the EN file with two differing prefix bytes and the same declared unit/object counts (`R2-ASSET-017`'s own correction) — RU's own copy carries no type-6 (units) or type-4 (objects) record at all, having been cut after record 3. The maxima themselves are unaffected: the EN full `Horror.alm` supplies the unit maximum, while EN `Beast.ALM` supplies the 478-object maximum. The former claim that Horror dominates both figures is partially retracted for that attribution only (see `retracted.md`). The unit-maximum attribution remains "`Horror.alm`, EN root — RU's own copy of the file declares the identical metadata value with no backing record, being a truncation of the EN file, not an independent measurement." `#players` ROM2 15 (`CROSS2.ALM`) vs ROM1's own separately-OBSERVED corpus maximum of 9 (`scenario.res:90.alm`, both roots) — exceeds. But ROM1's own type-5 per-player record already documents a fixed 16-slot diplomacy-row field (`ALM-GRP-041`: one `u16` for each of sixteen editor player slots; `AI-DIPLO-005`'s 38-map/191-player/3056-cell corpus replay found every shipped roster covered by that row) — a structural capacity ROM1's own shipped corpus never filled past 9. ROM2's own type-5 record size still matches ROM1's exactly, `76*nPlayers` on 83/83 (`R2-ASSET-003`). **Correction, finding 3: this Medium is closed.** ROM2's own type-5 record CONTENT, not only its overall size, is now directly read: case 5 of `R2.0002` reads four leading fields (widths 4, 4, 4, 32), then a loop whose own bound is the literal constant `0x10` (16) at `L2.00010`, ending iteration at that fixed slot count rather than at a file-supplied count, each iteration a 2-byte field at a destination reached through `R2.0011(player+0x38,i)` — ROM2's own counterpart of the `R0130(player+0x34,i)` `ALM-GRP-041` names for ROM1. Total: `4+4+4+32+16×2=76` bytes, the same arithmetic `ALM-GRP-020`/`ALM-GRP-041` publish for ROM1's own type-5 record, matched field for field (same four leading widths, same fixed sixteen-slot loop, same 2-byte slot width), not only by total size. ROM2's observed 15-player maximum is within that now-directly-read 16-slot capacity. Separately, and not scored as a hypothesis (a direct value comparison, per `HYPOTHESES.md`): 0 of 83 ROM2 files pass ROM1's own documented header gate (`magic` + `recordCount>=3` + `formatVersion<=1001`) — every file fails on `formatVersion` alone, since ROM2's own corpus-wide values (1300, 1600, `R2-ASSET-003`) are both above 1001; whether ROM1's loader enforces any hard reject specifically on `#players` above 9 (as opposed to the type-5 record's own 16-slot field capacity) is a separate question this experiment does not resolve, consistent with `HYPOTHESES.md`'s own scoping

**Confidence.** High for the five measured maxima and the 0/83 header-gate pass rate (direct, full-population value comparisons on both sides, both games read fresh by the same instrument). High, corrected from Medium, for the 16-slot-capacity framing of the `#players` finding: ROM2's own type-5 record content is now directly read (a literal `0x10` loop bound and the same field widths ROM1's own claims publish, not only a total-byte-count match), field for field against the two cited ROM1 claims, which check out for object and width

**Amended.** ✔ promoted (partially retracted: maxima attribution only; see retracted.md)

### R2-ASSET-029

ROM1's DAT-GRAM-003 grammar, corrected only in group C's raw byte block (widened from ROM1's published 10 bytes to 14), replayed corpus-wide reaches EXACT 0 residue on both ROM2 `data.bin` files (client 149 971 B, server 152 527 B) — resolving `R2-ASSET-004`'s own stopping point (3 of 31 `Armors` entries). All 7 other groups (A, B, D, E, F, G, H) use ROM1's unchanged entry shapes without modification. Negative control: the same 14-byte-widened grammar, replayed against ROM1's own EN/RU `data.bin` (88 327 B each), does NOT walk cleanly — diverges at offset 88 325/88 327 (needs 4 bytes, 2 available). Under the UNCHANGED (10-byte) grammar, by contrast, ROM1's own file walks to exact 0 residue at 88 327 — `DAT-GRAM-003`'s own already-published result, reconfirmed here by an independent walker — so 88 325/88 327 is a new divergence point this 14-byte grammar alone produces, not a reproduction of any offset `R2-ASSET-004` reports (that claim's own two divergence offsets are 149 971 and 152 527, ROM2's own file sizes, explicitly discounted there as non-discriminating; it says nothing about ROM1's file). Independently swept over every group-C raw width from 0 to 80 bytes: 14 is the ONLY width that reaches exact 0 residue on either ROM2 file (client 149 971 B, server 152 527 B), and 10 is the ONLY width that reaches exact 0 residue on either ROM1 file (EN and RU, 88 327 B each) — ruling out "this widened grammar is a universal read-any-Data.bin fix" by the width's own uniqueness in both directions, not merely a single before/after pair (`groupc-width-sweep.txt`). Instruction-level correlate in `allods2.exe`, independently triple-confirmed and tied together by a directly-read pointer, not by address order: the class whose real constructor (`R2.0012`) runs a 7-iteration `u16` zero-init loop (14 bytes) at offset `0x1c` also stamps vtable `L2.00011` at its own separate instruction, forty bytes from the loop's own store, in the same function; that vtable's own slot+8 entry is `R2.0013`; and `R2.0013`'s two raw-block helper calls each receive the literal length 14, supplied four instructions before the call in each direction. This class matches ROM1's own already-published `kArmor` shape (dwordArray, raw block, dwordArray — `tools/r2asset/databin.go`) and is tied to the letter C specifically by the dispatcher's own program-order call position (this row's own call-graph chain, below) — the same kind of argument this row already makes for group A — corroborated independently, on the wire rather than in Ghidra, by the group's already-published title array content (`Item \| Shape \| Material \| ...`). Group A is confirmed the same way: its own real constructor (`R2.0014`) has no zero-init loop; its Serialize body (`R2.0015`) calls one raw-block helper with a literal length of `0x48` (72), matching `kMatShape`'s raw-only shape exactly, no dwordArray or cstring call

**Confidence.** High for the wire-level fact (group C widened 10→14, all other 7 groups unchanged): a corpus-wide clean walk to exact 0 residue across two files totalling over 300 KB, from a grammar that changes exactly one number in one group, is not plausible by chance if any other group's shape had also silently changed, and an 81-value width sweep (0..80) shows 14 is the unique closing width for both ROM2 files while 10 is the unique closing width for both ROM1 files — ruling out both "some other nearby width would also close" and "any widened count would coincidentally also clean up ROM1's own file." High also for group C's and group A's own Ghidra-level identity: three independently-obtained facts (ctor loop trip count, vtable-stamp linkage, Serialize's own disassembled literal) agreeing on the same number, tied to the same compiled class via a directly-read vtable pointer, rules out "the Ghidra find and the wire-level find are two different, coincidentally-matching classes." High also, now, for the remaining six groups' (B, D, E, F, G, H) own Ghidra-level identity: one directly-read call-graph chain — the dispatcher's own program order names each `SetSize` address's letter; each `SetSize` body calls exactly one ctor-loop; each ctor-loop calls exactly one real constructor and passes it the class's own element byte size; each real constructor stamps exactly one vtable literal; each vtable's own slot+8 entry is that class's Serialize body — pins all six the same way A and C were already pinned, independent of address-list position (`serialize-addrs.tsv`). B and G are individually distinguished, not left as an unordered pair, by which construction chain reaches which vtable: B is `L2.00012` (Serialize calls the shared base body `L2.00013` directly), G is `L2.00014` (Serialize is a one-line forward to the same `L2.00013`) — told apart by the chain, not by shape, since both compile to the identical `kBase` behaviour. A ninth candidate vtable in the same slot-shape range, `L2.00015`, shares `L2.00013`'s own Serialize address but is reached by none of the eight construction chains and is excluded from the family on that ground, ruling out "`L2.00015` is a third, ambiguous B/G candidate." Every pinned body's own shape also matches ROM1's already-published kind table (`kMagicItem` for D, `kNStr2` for E, `kNStr10` for F, `kSpell` for H), corroborating the chain-based pin a second way

### R2-ASSET-030

The full 2556-byte client/server `data.bin` size delta (`R2-ASSET-012`) is located exactly, not merely bounded. Using the corpus-wide-clean grammar (`R2-ASSET-029`), the client and server files agree on every group's declared count and consumed span except two: `Units` — identical declared/stored count (242/241, both files) but a +10-byte span difference (50 594 client vs 50 604 server bytes for the collection); `Humans` — declared count 290 (client) vs 299 (server), 9 additional rows, and a +2546-byte span difference (68 070 vs 70 616). Every other group (A, B, C, D, E's title array, G, H) spans byte-identically between the two files. Sum of the two located deltas: 10 + 2546 = 2556, exactly matching `R2-ASSET-012`'s own independently-measured whole-file size difference, with no unaccounted remainder

**Confidence.** High — an exact arithmetic identity (10 + 2546 = 2556) between two independently-derived numbers (a per-group span accounting on one hand, a whole-archive size difference measured by a completely different method — a directory-entry size diff, `R2-ASSET-012`, on the other) is not plausible if any group besides Units/Humans also carried an unreported difference; this rules out "the delta is spread across several groups and only appears to concentrate in two by coincidence"

### R2-ASSET-031

ROM2's group title arrays, read via the corpus-wide-clean grammar (`R2-ASSET-029`) and diffed column-for-column against ROM1's own published `DAT-SCHEMA-007` list (`databin-slots.csv`), are IDENTICAL on 6 of 8 groups (A Shapes, B Magic, C Armors, D MagicItems, F Humans, G Buildings — exact text, exact column order, exact count). Group H (Spells) differs on exactly 1 of 23 titles by two literal double-quote characters only (ROM1: `Radius, Length/2`; ROM2: `"Radius, Length/2"` — confirmed as bytes genuinely present in ROM2's own title string, not a CSV-escaping artifact of either side's own extraction code, since ROM2's side comes directly from this survey's own non-CSV tool output). Group E (Units) grew from 56 to 63 slot titles (excluding the shared name-title): a shared 44-title prefix and a shared 1-title suffix (`EquipItem`) bracket a middle span where ROM1's 11 titles (`treasure.3 Magic`, `treasureMin.3`, `treasureMax.3`, `Power`, `Spell 1..3`+`Probability 1..3`, `Spell Power`) are replaced by ROM2's 18 (`treasureMask.2`, 2 unused-labelled slots, the same `Power`/`Spell 1..3`/`Probability 1..3`/`Spell Power` 8 titles ROM1 already has, plus 7 wholly new: `serverID`, `knownSpells`, `skillFire`, `skillWater`, `skillAir`, `skillEarth`, `skillAstral`) — net a smaller "treasure tier 3" replacement plus 7 new server/skill columns inserted before the pre-existing tail. The full ROM2 per-group title list is retained in the private evidence as `databin-slots-rom2.csv` (180 title rows across 8 groups; name-titles are excluded from slot numbering exactly as `databin-slots.csv` excludes them, DAT-SCHEMA-004's own convention, so the two files' slot numbers for the same column line up directly), title text only — no dest/width/site (that streamer cross-reference is not run by this survey). Separately, an independent walk of each collection's own per-entry PARAM ARRAY (the numeric `dwordArray` most entry kinds carry, distinct from title text) finds every collection's width unchanged between the two games except Units: Magic 28, Armors/Shields/Weapons 17, MagicItems 2, Humans 26, Buildings 6, Spells 22 identical on both sides; Units widens from 55 to 62 (`param-widths.txt`) — tracking this row's own 56→63 title-count growth net of the trailing `EquipItem` string column, which is not itself a numeric param on either side

**Confidence.** High for the direct comparison itself: rules out "the 2 differing groups are a parsing or transcription artifact of this survey's own tooling, not a genuine ROM2 content difference" — the underlying title arrays are independently confirmed to be read cleanly (`R2-ASSET-029`'s 0-residue corpus walk), and group H's own quote characters are traced specifically to this survey's non-CSV Go tool output, ruling out a CSV-escaping artifact on either side. The param-array width census adds a second, independent signal for group E specifically: the per-entry numeric array itself widens by the same count (net of the one non-numeric trailing column) that the title array grows by, ruling out "the extra titles are label-only, with no corresponding wire-level column" as a reading of the title diff. No confidence is asserted for WHY group E grew or WHY group H's one title gained quote characters — this survey reports the schema difference, not its authorial cause

### R2-ASSET-032

Replaying the corpus-wide-clean grammar (`R2-ASSET-029`) against `templates.bin` reaches the same divergence point `R2-ASSET-005` already reported under the unmodified grammar — group A, `Shapes` collection, entry 112, offset 35 004 of 61 802 — because group A's own shape is unaffected by the group-C-only correction; this independently reconfirms, but does not advance past, `R2-ASSET-005`'s own stopping point. Separately, an exhaustive ASCII string search (case-sensitive, both `templates.bin`/`Templates.bin`/`TEMPLATES.BIN` and the bare word `templates`) over `allods2.exe`'s and `a2server.exe`'s own loaded memory images (Ghidra headless, full default auto-analysis; `FindStrXref.java` scans every loaded memory block by a raw byte search, not a defined-data-only search — both halves of this row's own population description previously named the wrong scope) finds ZERO occurrences of any of the four spellings in EITHER binary. A same-search positive control, run in the identical pass, DOES find `Data.bin` (3 distinct string locations in `allods2.exe`, 4 in `a2server.exe`, each with at least one direct code cross-reference) and `World.res` (1–3 locations each) in both binaries — proving the search methodology locates a filename that IS present, so the `templates.bin` absence is not a search-methodology artifact. Independently widened to the whole preserved ROM2 root (all 12 `.exe`/`.dll` files, exact-case ASCII, case-insensitive ASCII, and UTF-16LE, not only `allods2.exe`/`a2server.exe` and not only exact-case ASCII): `templates.bin`/`Templates.bin`/`TEMPLATES.BIN`/bare `templates` remain at ZERO occurrences in both game binaries under every encoding tried, reproducing the same `Data.bin` (4 each) and `World.res` (1 in `allods2.exe`, 1–2 in `a2server.exe`) positive-control counts. The literal string `templates.bin` DOES occur, once, at file offset `0x7afdc` in `ROM2 Map Editor.exe` — a standalone NUL-terminated string among resource/configuration filenames, and in no other binary under the root — locating where the literal name is referenced textually; this pass does not check whether that editor binary's own code reads the file by that name (no cross-reference query was run there), so it is a location, not a confirmed reader (`templates-root-scan.txt`)

**Confidence.** Medium, properly bounded. The string search rules out "a literal filename string 'templates.bin' (in these four spellings, under exact-case, case-insensitive or UTF-16LE encoding) is referenced anywhere in either binary's own loaded memory image" — but does not rule out a dynamically composed path (a directory prefix concatenated with a stored extension, or a name built from a resource ID) reaching the same file by a route this search cannot see, nor does it identify which of `R2-ASSET-005`'s two candidate head readings is correct. Finding the literal string in `ROM2 Map Editor.exe` and nowhere else under the root narrows which binary COULD be its reader without confirming one: that binary's own code was not itself checked for a cross-reference to the string, so this is a location, not evidence the editor actually opens the file. This bounds the no-reader-found-in-the-game-binaries outcome as the best-supported of this experiment's four preregistered alternatives without confirming it outright, and is scoped exactly to the two game binaries, four spellings, and (after independent widening) three encodings and the twelve-binary root this pass searched — not to any other locale build or code path

### R2-ASSET-033

Classifying `allods2.exe`'s Data.bin-reading population against `a2server.exe`'s own function census (`EXP-2001`'s already-published `allods2.tsv`/`a2server.tsv`, `tools/enginematch`'s strict `mnemHash`+`instrCount`+`byteLen` tier) finds: the top-level Serialize dispatcher (`R2.0016`, 752 instructions) — 0 strict matches; the shared `CArchive::IsStoring()` helper (`R2.0017`) — exactly 1 strict match (`R2.0018`); 7 of the 8 group-level Serialize call sites (`R2.0015`, `L2.00013`, `R2.0013`, `L2.00016`, `L2.00017`, `L2.00018`, `L2.00019`) — 0 strict matches each; the 8th (`R2.0019`, an 11-instruction wrapper) — 81 simultaneous strict matches, which this survey does not count as positive evidence of identity (81 simultaneous exact matches for one specific compiled routine already rules out genuine multi-way identity; this is same-shape hash-collision noise against a short, generic instruction sequence, not a discriminating result); the 8 SetSize call sites — 3 or 4 strict matches each (two template-instantiation-shape buckets), the same collision-noise caveat applying (a generic 183-instruction MFC `CArray::SetSize` template shape, content-free of any Data.bin-specific logic). A same-population self-collision control (the identical strict triple, joined against `allods2.tsv` itself rather than `a2server.tsv`) measures the noise reading directly instead of arguing it: the dispatcher, the shared `IsStoring()` helper, and each of the 7 substantive group-level Serialize call sites match EXACTLY 1 function in `allods2.exe`'s own census — themselves — while the 11-instruction wrapper matches 102 and the two SetSize hash-buckets match 11 and 5; every address this row counts as discriminating is unique inside its own binary, every address it sets aside as noise is not (`q5-self-collision.txt`). A second, method-independent check corroborates the strict tier from the bytes rather than the census: a relocation- and `rel32`-tolerant raw search of `a2server.exe`'s whole file image (Ghidra-derived operand masking feeding a byte-level slide match, sharing no code with the `mnemHash` census) finds 0 matches for the dispatcher and all 7 substantive Serialize bodies, agreeing with the strict tier, and ALSO finds 0 matches for all 8 SetSize addresses individually — stronger than the strict tier's own 3–4-per-bucket count there, because the byte method is sensitive to the literal per-instantiation element-size operand `mnemHash` discards entirely. The wrapper and SetSize shapes remain non-discriminating under the byte method too: the wrapper self-matches 102 times (matching the census exactly) and cross-matches `a2server.exe` 82 times (close to, not identical to, the strict tier's own 81 — the two methods compare by different units, a raw byte offset versus a census-recognised function boundary); and the strict tier's two SetSize mnemHash buckets (A, B, D, E, F, G share `a318e0db7a995c24`, 11 self/4 cross; C, H share `00ed006553916876`, 5 self/3 cross) resolve further under the byte method into two true byte-identical pairs (`L2.00020`~`L2.00021`, i.e. B~G; `L2.00022`~`L2.00023`, i.e. E~F) plus four byte-unique singles (`L2.00024`=A, `R2.0020`=D, `L2.00025`=C, `L2.00026`=H) — sharper than either hash bucket alone, though this pass tests each single only against its own seven named siblings and `a2server.exe`, not against the two buckets' own unnamed members inside `allods2.exe` itself (5 further addresses in the six-member bucket, 3 further in the two-member bucket) (`mask-match.txt`)

**Confidence.** High for the dispatcher and the 7 substantive group-level Serialize call sites (all but the 11-instruction wrapper): two independent methods sharing no code — a function census keyed on mnemonic-sequence hash, instruction count plus byte length, and a raw relocation-tolerant byte search of the target's whole file image — both return 0 matches in `a2server.exe`, while the self-collision census shows every one of these addresses is unique even inside `allods2.exe`'s own function population. The byte-level method rules out the alternative the strict tier alone could not exclude: that a genuinely shared, byte-identical function is merely relocated differently between the two binaries and so hashes differently — a relocation-tolerant search would find that function anyway, and does not. Medium remains for the classification's treatment of the wrapper and the SetSize shapes specifically: both are now measured, not merely argued, as generic/multiply-instantiated within `allods2.exe` itself (self-collision 102, 11, 5; the byte method further resolves the two mnemHash buckets into 2 true byte-identical pairs (B~G, E~F) plus 4 byte-unique singles (A, C, D, H), all eight individually 0 in `a2server.exe`), so they are excluded from the positive count for a demonstrated reason rather than a structural assumption alone — but no non-Data.bin negative-control population was run, and the SetSize byte-pairing is not traced past this experiment's own 18 named addresses, so this pass does not independently establish which other MFC template instantiations, if any, they collide with beyond what is named here

## Second-game unread routines: which files become which class of sprite (EXP-2399)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-674 | ROM2 EN: .16, .256 and .16a sprites make three classes, chosen by the caller. CA16 is read like .256; only drawing differs, a brightness in each pixel. Flags, some missiles and town life use it (endings: Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-2399](../experiments/EXP-2399-unread-2u/EXP-2399.md), [EXP-2401](../experiments/EXP-2401-families-2a/) |

### R2-ASSET-674

EN `allods2.exe`.

| Class | Maker | Calls | Files | Table | Delete step, end |
|---|---|---|---|---|---|
| CSprite16 | `L2.24466` | 1 | `.16`, the letters | `L2.23590` | `L2.24467`, `L2.24468` |
| CSprite256 | `L2.00643` | 34, one of them for CA16 | `.256` | `L2.00855` | `L2.24469`, `L2.07293` |
| CA16 | `L2.00639` | 29 | `.16a` | `L2.00640` | `L2.24470`, `L2.24471` |

- **The maker chooses, not the file.** No maker looks at the ending or at a mark in the file. The caller names both. `evidence/sprites.tsv` lists the ending of the text before each call; the calls at `L2.24472` and `L2.24473` for the pointer's pictures take their text from a list.
- **Reading is the same.** `L2.00639` runs the maker of CSprite256 whole and then only sets its own table. Count, offsets, records and the palette of 1024 bytes at the front, when bit 31 of the count is set, are read by the same code.
- **What differs.** Of twelve slots compared only +4, the delete step, and +0x18, the drawing, are CA16's own (`L2.00641`). It passes the records to `L2.00642` or, mirrored, `L2.23596`, where each pixel is a word that holds colour and brightness (R2-ASSET-059, R2-ENGINE-5347). The other drawing slots are those of CSprite256 and would take each byte for a colour.
- **What is drawn through CA16:** the flags, crosses and marks of the global map, money, part of the missiles and their smoke, pictures of spells, people and birds of the squares, figures of the inn, the main menu's fire and the generator's cube.
- `L2.24474` is the delete step of the base picture `L2.23589`. All ends lead to `L2.23033`.

**Confidence.** High for the makers, the slots and the reading. Medium for the endings: they are the last text named before a call, not a value followed into it. The two missile makers choose between `.256` and `.16a` by a field of their record.

**Unknown.** None by reading.

**Builds on.** R2-ASSET-007, R2-ASSET-059, R2-ENGINE-5347, R2-ENGINE-6461, R2-ENGINE-6681.

**Evidence.** [EXP-2399](../experiments/EXP-2399-unread-2u/EXP-2399.md) question 15; `evidence/reads.tsv` rows 15001 and on; `evidence/pairs.tsv`; `evidence/named-refs.tsv`; `evidence/sprites.tsv`.

**Amended.** [EXP-2401](../experiments/EXP-2401-families-2a/) adds the EN operations below (High for the listed paths). The base writes table L2.23589, calls L2.19581 on +0xc then +0x10, then L2.23034 and L2.24832 on the member at +0x14 before L2.13855.

| EN entry | Role | EN reference site |
|---|---|---|
| L2.07293 | Pass self to L2.23033 | call L2.25823 |

## Second-game installed files: picture and time lists, numbers in map scripts, script checks of distance (EXP-2400)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-680 | ROM2 units.reg, objects.reg and structures.reg (the same files in EN and RU): every time list is as long as its picture list. One object, 7, names pictures past its phase number; its picture file is one of seven that the archive lacks. | High | ● active (branch candidate, amended) | [EXP-2400](../experiments/EXP-2400-unread-2v/EXP-2400.md) |
| R2-ASSET-681 | ROM2: in the 142 installed maps no two units, buildings, checks or actions share a number and no group has two owners, so "the last wins" decides nothing. Unit numbers over 10,000 aside, one is missing: a check in map 42. | High | ● active (branch candidate) | [EXP-2400](../experiments/EXP-2400-unread-2v/EXP-2400.md) |
| R2-ASSET-682 | ROM2 (EN; RU but one trigger of map 52): checks 15 and 16 stand in 51 campaign trigger conditions. 48 ask for nearness and are false with nobody there; three ask for distance and are then true (maps 21, 63, 85; in play: Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-2400](../experiments/EXP-2400-unread-2v/EXP-2400.md), [EXP-2405](../experiments/EXP-2405-runs-2a/EXP-2405.md), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-ASSET-680

Input: `graphics.res` of both installs; the three files are named by SHA-256 in `evidence/lists.tsv` and are equal in EN and RU.

| File | Sections | Pairs of lists looked at | Lists of unequal length | Picture number not below the phase number |
|---|---:|---:|---:|---:|
| `units/units.reg` | 61 | 183 | 0 | 0 |
| `objects/objects.reg` | 192 | 192 | 0 | 1 |
| `structures/structures.reg` | 179 | 179 | 0 | 0 |

- The lists were compared after the loaders' own step to the parent (R2-ENGINE-7036). No section mixes own times with a parent's pictures, no time is 0 or below, and no list is written as a single number.
- **Idle lists.** Five units have `IdleAnimTime` and `IdleAnimFrame`, and none of the five has or is a parent that lends them. So the wrong key of R2-ENGINE-7036 has no effect.
- **Object 7** has 35 times and pictures 0 to 16 and `Phases` 7. Its file number 7 names a burning bush. The archive holds no `.256` of that name. The same is true of the files 1, 4, 10, 13, 16 and 19 of `objects.reg`, seven of 142.

**Confidence.** High: a count over whole files, repeated by `lists.py`. The missing files were looked for in `graphics.res` alone.

**Unknown.** Whether the game ever shows one of the seven objects.

**Builds on.** R2-ASSET-180, R2-ENGINE-7036.

**Evidence.** [EXP-2400](../experiments/EXP-2400-unread-2v/EXP-2400.md) question 7; `evidence/lists.tsv`.

**Amended.** Per edition 100 installed type-3 cells select five of the seven missing files outside the copied rectangle. No copied cell selects any of the seven (R2-ENGINE-5587). Other effect producers remain Unknown. [EXP-2404 Q24](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q24).

### R2-ASSET-681

Input: per root the 46 maps of `scenario.res` and the loose maps of the root folder, 13 (EN) and 37 (RU).

| | EN campaign | EN loose | RU campaign | RU loose |
|---|---:|---:|---:|---:|
| units | 4,212 | 3,249 | 4,234 | 11,248 |
| buildings | 1,721 | 1,549 | 1,721 | 4,360 |
| checks | 986 | 0 | 986 | 8 |
| actions | 1,334 | 21 | 1,334 | 72 |
| triggers | 715 | 4 | 714 | 14 |
| equal numbers of units, buildings, checks or actions | 0 | 0 | 0 | 0 |
| one group number in units of two owners | 0 | 0 | 0 | 0 |
| units, groups, players, buildings named and not there | 0 | 0 | 0 | 0 |
| checks or actions named by a trigger and not there | 1 | 0 | 1 | 0 |

- **The one.** Trigger 16 of map 42 names check 4,294,967,295 (R2-ASSET-248). By R2-ENGINE-6521 such a check reads register 0.
- **What is counted as named.** The slots of type group, player, unit and building of all checks and actions, without the constants of word 65538. Unit numbers above 10,000 name heroes and companions and are left out; whether one of them is absent depends on the party (R2-ENGINE-5801).
- **Not covered.** A unit that stands in the map and is not built (R2-ENGINE-2283) is counted as there.

**Confidence.** High: a count over whole maps by `mapnumbers.py`.

**Unknown.** None.

**Amends.** R2-ENGINE-6521: its Unknown, whether an installed map holds equal numbers.

**Builds on.** R2-ASSET-237, R2-ASSET-248, R2-ENGINE-085, R2-ENGINE-2280, R2-ENGINE-2283, R2-ENGINE-5801, R2-ENGINE-6521.

**Evidence.** [EXP-2400](../experiments/EXP-2400-unread-2v/EXP-2400.md) question 8; `evidence/mapnumbers.tsv`.

### R2-ASSET-682

Input: the maps of R2-ASSET-681. RU has 50 conditions. The loose maps have none.

- **Check 15** (least distance of a player's grouped units from a point): 47 conditions, 46 for player 1 and one for player 4. 44 read "at most" 2 to 36 or "below" 3.
- **Check 16** (distance of a carrier): four conditions, "at most 4", for the hero and the two companions; map 21 for item 59, map 102 for item 60. With no carrier the value is 255 and the condition is false.
- **The three that ask for distance:**

| Map, trigger | Condition | Other conditions | Actions | With nobody there |
|---|---|---|---|---|
| 21, 6 | player 4 at least 10 cells from 20, 20 | the hero within 4 cells of 20, 20; no sack on 60, 18 | 2, 10, 8 | true once all units of player 4 (8 at the start) are gone or ungrouped |
| 63, 1 | player 1 more than 30 cells from 39, 135 | none | 6: an order for group 12 | true without a unit of player 1 |
| 85, 10 | player 1 at least 15 cells from 39, 10 | none | 8: register 72 | true without a unit of player 1 |

- **RU.** Map 52 lacks one of these triggers there, and in its trigger 11 the third condition is another.
- **What it means.** On map 21 it fits the sense: no unit of player 4 is near. On maps 63 and 85 the player must have lost his last grouped unit, and then the mission is lost in any case, so nothing changes for him (Medium). All three have the flag that lets them run once.

**Confidence.** High for the count and the conditions. Medium for play: missions 63 and 85 depend on successful local admission and placement.

**Unknown.** Actual first-save values after intervening movement or a late join.

**Amends.** R2-ENGINE-6581: its Unknown, which installed maps use the checks 15 and 16.

**Builds on.** R2-ASSET-379, R2-ENGINE-1316, R2-ENGINE-6581.

**Amended.** EN ordinary campaign entry places the party before either distance latch, assuming timely local join and successful placement near the drop. [Static case 21](../experiments/EXP-2407-runs-2c/EXP-2407.md#q21) (Medium).

**Evidence.** [EXP-2400](../experiments/EXP-2400-unread-2v/EXP-2400.md) question 9; `evidence/distance.tsv`; `evidence/reads.tsv` 901.

**Amended.** [EXP-2405](../experiments/EXP-2405-runs-2a/EXP-2405.md) Q44 (Medium). EN mission 63 normally processes local admission before the first script phase. A grouped hero at (38,131) gives distance 4, so the greater-than-30 condition fails.

## Second-game unread routines: the text tables of the client (EXP-2393)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-638 | ROM2 (EN; RU readers equal): 14 line tables and help.txt are read at the start; no read routine fills the map-hint table. A row number past a file's end reads the next file's lines. A missing file raises an exception (program ends: Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-2393](../experiments/EXP-2393-unread-2o/EXP-2393.md), [EXP-2420](../experiments/EXP-2420-client-questions/EXP-2420.md) |

### R2-ASSET-638

EN `allods2.exe`. The start routine `L2.01428` reads the files in this order; the close `L2.14582` lets them go in the reverse order. No other routine read fills them, so a changed file is seen at the next start only. credits.txt is a further table of the same kind, read at each opening of Credits (R2-ENGINE-6674).

| Order | File, in `main\text\` but the last | Table |
|---|---|---|
| 1 | help.txt, as one text | `L2.01477` |
| 2 | main.txt | `L2.24475` |
| 3 | heropicture.txt | `L2.03695` |
| 4 | stats.txt | `L2.24476` |
| 5 | spells.txt | `L2.24477` |
| 6 | spell.txt | `L2.24478` |
| 7 | dialogs.txt | `L2.04002` |
| 8 | unitname.txt | `L2.05451` |
| 9 | building.txt | `L2.24479` |
| 10 | itemname.txt | `L2.09500` |
| 11 | npcnames.txt | `L2.05411` |
| 12 | cutscene.txt | `L2.02066` |
| 13 | cutpaths.txt | `L2.24480` |
| 14 | tunes.txt | `L2.24481` |
| 15 | `patch\patch.txt`, of `patch.res` | `L2.00859` |

- **The table without a file** is `L2.21943`. Only the hint of the global map (`L2.21942`) reads it.
- **Lines** (`L2.02962`). The file is read whole and cut at each byte 0x0d. The byte after it is passed over without a look. Each line goes through CharToOemA (R2-ENGINE-5373). The lines of all files go to one common list, `L2.02397`; a table keeps its first place in that list and its count of lines.
- **Row number** (`L2.01929`). The row is taken from the common list at the table's first place plus the number. The count is not tested. So a number past the end of a file gives a line of the file read after it; after patch.txt, the last, there is none. The callers of the routine, 335 calls, were not read for a count test of their own.
- **A last line without 0x0d** enters the common list but not the count, is not converted and gets no end mark. At the close one entry is left in the list.
- **A file that is missing.** The answer of the opening (`L2.03656`) is not looked at. The reading (`R2.0111`) then finds no open file and raises the program's exception 6.

**Player effect.** Where a reader asks by row number without a test of its own, a shortened file shows lines of a later file.

**Confidence.** High for the order, the tables, the lines and the row number: bodies read whole, the reader and the row routine equal in RU under the address mask. The part of the start routine was read in EN only. Medium that nothing fills the hint table: it rests on a scan for its address (R2-ENGINE-6065). Medium for the end of the program: the exception was read, its handler was not, and the length asked for before it is not set, so the memory request may fail first.

**Unknown.** The text on the screen when a file is missing. Run: a copy of the EN install with one text file taken out of the archive; start it and read the box.

**Builds on.** R2-ENGINE-5373, R2-ENGINE-6065, R2-ENGINE-6557, R2-ENGINE-6674.

**Amended.** R2-ENGINE-6970: no routine catches the error of a missing file. The program ends with code 3 and the box "Runtime Error!" of the C library, without the file's name (the box as seen: Medium).

**Evidence.** [EXP-2393](../experiments/EXP-2393-unread-2o/EXP-2393.md) question 1; reads 1001 to 1024; `evidence/reads.tsv`, `evidence/named-refs.tsv`, `evidence/twins.tsv`.

**Amended.** EXP-2420, question 5: the one text of help.txt ends at its first zero byte (R2-ASSET-777).

## Second-game unread routines: short lines of the text tables (EXP-2391)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-626 | ROM2 (EN = RU) Shapes.txt and Materials.txt: a missing column is 0. Lines under 12 characters are passed over. Room is made for 7 shapes and 16 materials and never grows: one line more is written past the table's end. | High / Medium | ● active (amended, branch candidate) | [EXP-2391](../experiments/EXP-2391-unread-2m/EXP-2391.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-ASSET-627 | ROM2 (EN = RU) text tables: the text of Spells, Magic Items, Units and Humans is what follows the line's last tab. A line ending in a number gives that number as the text; a line without a tab gives the whole line, name included. | High | ● active (branch candidate) | [EXP-2391](../experiments/EXP-2391-unread-2m/EXP-2391.md) |

### R2-ASSET-626

EN `allods2.exe`. The text tables are read only without a data.bin (R2-ASSET-495). The eleven tables have eight routines for their heading line (`L2.22777`, `L2.22778`, `L2.21333`, `L2.22779`, `L2.22780`, `L2.22781`, `L2.22782`, `L2.22783`, all over `L2.22784`): Materials and Shapes share `L2.22778`; Weapons, Armors and Shields share `L2.22777`.

- **A short line.** The row reader `L2.22785` hands the row's own nine real numbers to the parser `L2.22411`. The parser writes one number for each tab it meets and stops at the end of the line. A column that the line does not have is not written. The rows were cleared when the table was made (`L2.22786`), so it stays 0. An empty cell is 0 too (`L2.22410`).
- **A line without a tab.** The parser puts a tab behind every line, so such a line of 12 characters or more is a row with a name and nine zeros.
- **Lines passed over.** In these two tables a line of fewer than 12 characters, or one that begins with a tab (`L2.22787`, `L2.22788`). In the other nine the limit is 2 characters.
- **First row.** Shapes and Materials fill from row 0, Units from row 64, the other eight from row 1.
- **Room.** The nine other tables ask before each line whether the row exists and make the table longer. The loops of Materials (`L2.22789`) and Shapes (`L2.22790`) do not. They get 16 and 7 rows of 0x68 bytes once, and the place of a row is computed without a test (`L2.22791`). The 17th material or the 8th shape is written behind the block.

**Confidence.** High for the parser, the cleared rows, the two limits and the missing growth. Medium for what the write behind the block destroys: the memory there was not laid out.

**Unknown.** The run of R2-ASSET-495 with an eighth line in Shapes.txt.

**Amends.** R2-ASSET-554: the short row of Shapes and Materials is read.

**Builds on.** R2-ASSET-495, R2-ASSET-578.

**Evidence.** [EXP-2391](../experiments/EXP-2391-unread-2m/EXP-2391.md) question 1; `evidence/reads.tsv` 101 to 109; `evidence/twins.tsv`.

**Amended.** [EXP-2408 Q23](../experiments/EXP-2408-runs-2d/EXP-2408.md#q23). EN, High for parsing. With both binary sources absent, missing trailing cells stay zero. Shapes lines shorter than 12 or starting with a tab are skipped. Blade in place of blade in weapon column 6 gives 0. Accepted Shapes row eight writes past seven rows. Completion after that write is Unknown because adjacent memory matters.

### R2-ASSET-627

EN `allods2.exe`. The tables of R2-ASSET-495, read only without a data.bin.

| Table | Row reader | Number columns | Text after the last tab |
|---|---|---:|---|
| Weapons, Armors, Shields | `L2.22792` | 17 | none |
| Shapes, Materials | `L2.22785` | 9 | none |
| Magic | `L2.22793` | 28 | none |
| Buildings | `L2.22794` | 6 | none |
| Units | `L2.22795` | 62 | 2 names |
| Humans | `L2.22796` | 26 | 10 names |
| Spells | `L2.22797` | 22 | one text |
| Magic Items | `L2.22798` | 2 | one text |

- **Two passes.** The numbers are read first, from the left. Then the last tab of the untouched line is looked for and the rest of the line taken, with no look at the number of columns.
- **One column too few.** The text itself then stands in the last number column. It is read as a number there, so a word gives 0 and an empty cell -1, and it is kept as the text as well.
- **The line ends after a number.** That number is the text: a unit's first item name is "12".
- **No tab.** The search gives -1 and the rest begins at character 0: the text is the whole line. All number columns are 0 (R2-ASSET-554).
- **More columns than numbers.** The columns between the last number and the last tab are lost.
- **Lists.** Units and Humans part the text at commas and braces (`L2.22413`); names beyond 2 or 10 are dropped (R2-ASSET-554).

**Confidence.** High: the four readers and the two passes were read whole; the RU bodies are equal.

**Unknown.** None in the bodies.

**Builds on.** R2-ASSET-495, R2-ASSET-554.

**Evidence.** [EXP-2391](../experiments/EXP-2391-unread-2m/EXP-2391.md) question 2; `evidence/reads.tsv` 101 to 106, 201; `evidence/twins.tsv`.

## Second-game rule texts: rows, titles and room (EXP-2390)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-620 | ROM2 (EN = RU) rule texts: a row is numbered by its place among the lines not passed over. Materials and Shapes hold 16 and 7 rows; a longer file runs past them. Column titles are saved in data.bin; only those of Humans are asked for. | High / Medium | ● active (branch candidate) | [EXP-2390](../experiments/EXP-2390-unread-2l/EXP-2390.md) |

### R2-ASSET-620

EN `allods2.exe`. The parser of the eleven tables `L2.14769` runs only without a data.bin (R2-ASSET-495).

| Table | First row | Rows at first | Grows | Lines passed over |
|---|---:|---:|---|---|
| Materials | 0 | 16 | no | see R2-ASSET-626 |
| Shapes | 0 | 7 | no | the same |
| Spells | 1 | 35 | yes | shorter than 2, or begun with a tab |
| Armors | 1 | 15 | yes | the same |
| Magic | 1 | 24 | yes | the same |
| Weapons | 1 | 20 | yes | the same |
| Shields | 1 | 4 | yes | the same |
| Magic Items | 1 | 10 | yes | the same |
| Buildings | 1 | 20 | yes | the same |
| Humans | 1 | 5 | yes | the same |
| Units | 64 | 64 | yes | the same |

- **The number is the place among the lines that count.** The name in the first column is stored with the row but gives no number. A counted line left out or put in moves all rows behind it, and with them every reference by number. In Spells, Units and Humans a line that begins with "rem" keeps its place empty; in the other tables "rem" is an ordinary name.
- **Too many rows.** Materials and Shapes set their length once and ask for no more. The limit of 12 characters for their lines and the write past the end, for a 17th material row or an 8th shape row: see R2-ASSET-626.
- **Too few rows.** The rows behind the last line stay as they were made, without a name.
- **Column titles.** The first line of each file goes into one of eight lists of titles; Armors, Weapons and Shields share one, Materials and Shapes another, so the last file read counts. The lists are written to data.bin and read from it. The instructions that name them lie in the start, the parser, the data.bin reader and the .reg route; only the list of Humans has another user, `L2.22013` (R2-ENGINE-6124). So other titles in the ten remaining files change nothing in play.
- **Other names.** No name for the rules is read from a second file here. When a file is missing the parser stops and there are no rules at all.

**Confidence.** High for the parser and the users of the lists. Medium for what a surplus row does: the memory behind the array was not laid out. RU: the parser and its helpers have equal masked bodies.

**Unknown.** None by reading.

**Amends.** R2-ASSET-495: a row takes its number from its place among the lines not passed over; Materials and Shapes take 16 and 7 rows at most.

**Builds on.** R2-ASSET-495, R2-ASSET-554, R2-ASSET-626, R2-ENGINE-6124.

**Evidence.** [EXP-2390](../experiments/EXP-2390-unread-2l/EXP-2390.md); reads 701 to 724; `evidence/twins.tsv`.

## Second-game rows that a data table lacks (EXP-2383)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-578 | ROM2 (EN; RU in part) data tables read from Data.bin: row 0 of weapons, armour and shields is empty. Getters test no bound: a weapon or building number past the end makes nothing, a spell's or armour's is read past it. | High / Medium | ● active (amended, branch candidate) | [EXP-2383](../experiments/EXP-2383-unread-2e/EXP-2383.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-ASSET-578

EN `allods2.exe`. The routines have equal RU bodies but for `L2.03904` (weapon) and `L2.01351` (armour), whose RU twins were not read.

- **A new row.** Setting the length of a table (`L2.22799` and its seven sisters) clears the new rows and runs a maker for each: `L2.22786`, `L2.22800`, `L2.22801`, `L2.22802`, `L2.22803`, `L2.22804` over the row makers `L2.22805`, `L2.06012`, `L2.06013`, `L2.22806`, `L2.22807`, `L2.22808`. A new row has an empty name at +4 and an array of values at +8 with no block and count 0. An item row also has seven words of 0 at +0x1c and an empty list at +0x2c. No default value of a class is written.
- **Row 0.** The reader of data.bin `L2.03916` fills shapes, materials and item effects from row 0, and the other kinds, weapons, armour and shields among them, from row 1. Row 0 of those stays as made. The text parser `L2.14769`, which fills the tables when no Data.bin is read, was not read for row 0.
- **Reading a row.** The getters `L2.22809`, `L2.22791`, `L2.22810` compute an address and compare nothing (R2-ENGINE-1514); the counts are `L2.22811` and `L2.22812`. The search by name (`L2.22813`, `L2.22814`) goes from the last row down to 1 and gives 0 when nothing fits, so a miss names the empty row.

| Maker | A number the table lacks |
|---|---|
| weapon `L2.03904` | log line "Invalid weapon N - no such ID", no row is taken; a material above 15 is refused too |
| armour `L2.01351` | the row number is not tested; only the slot value 4 must be at most 12, else "Invalid armor part ... created - discarded." |
| spell `L2.07100` | only 0 is refused ("Invalind spell #... - no such ID"); a number past the end is read past the table |
| building `L2.03611` | 0 and numbers past the count: returns without a row and without a line |

- **The end.** The tables' object is ended only with the program: `L2.22815` has one caller, at `L2.22816` in the end routine `L2.22817` that the program registers for the tables (Medium: the registration was not read). It ends eleven arrays in reverse order (`L2.22818`, `L2.22819`, `L2.22820`, `L2.22821`, `L2.22822`, `L2.22823`, `L2.22824`, `L2.22825`), each row through its own end (`L2.22826`, `L2.22827`, `L2.22828`, `L2.22829`, `L2.22830`, `L2.22831`, `L2.22832`).
- **Deleting forms and row ends** (free name, values and list, nothing else): `L2.22833`, `L2.22834`, `L2.22835`, `L2.22836`, `L2.22837`, `L2.22838`, `L2.22839`, `L2.22840`, `L2.22841`, `L2.22842`, `L2.02763`, `L2.22843`, `L2.22844`, `L2.22845`, `L2.22846`, `L2.22847`, `L2.22848`, `L2.22849`, `L2.22850`, `L2.22851`, `L2.22852`, `L2.22853`, `L2.22854`, `L2.22855`, `L2.22856`, `L2.22857`. `L2.22858` calls a row's reader with a text.

**Confidence.** High for the bodies, the empty row 0 and the four tests. Medium that a read of a value of an empty row faults: the block's address is 0, but the value reader `L2.02667` was read only to its call of `L2.04051`. That the installed files name existing rows only is R2-ASSET-298 and R2-ASSET-316, so play does not reach these cases there.

**Unknown.** What the game shows for a spell number past the table. Run: EN original, a map copy whose placed unit carries such a spell number, load it; note a fault, a wrong name or nothing.

**Builds on.** R2-ENGINE-1514, R2-ASSET-298, R2-ASSET-316, R2-ASSET-495.

**Evidence.** [EXP-2383](../experiments/EXP-2383-unread-2e/EXP-2383.md) question 1; `evidence/reads.tsv` 101 to 115; `evidence/twins.tsv`.

**Amended.** [EXP-2408 Q19](../experiments/EXP-2408-runs-2d/EXP-2408.md#q19). EN, High for unchecked address base + 32 times the spell byte. No bounds fallback at that getter. Fault versus displayed text is Unknown for an unspecified number and heap contents. A readable adjacent row and an invalid value pointer are different outcomes.

## Second-game sounds without a sample (EXP-2384)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-584 | ROM2 sfx.res (EN, RU): Din1, Din2, Ddruid5, Ddruid6 and dout hold no sample, so the Druids' shop greeting and keeper give no sound (Medium as heard). Kaarg's Kin2 is not in the archive. | High / Medium | ● active (amended, branch candidate) | [EXP-2384](../experiments/EXP-2384-unread-2f/EXP-2384.md) |

### R2-ASSET-584

`sfx.res` of the EN and the RU install; `names.py` reads every `.wav` entry's data chunk.

| Entry | Size | Samples | Asked for |
|---|---|---|---|
| `town_druid\shop\din2.wav` | 44 | 0 | opening of the Druids' shop |
| `town_druid\shop\ddruid5.wav`, `ddruid6.wav` | 44 | 0 | the keeper's idle move; `Ddruid6` also at a buy and a sale |
| `town_druid\inn\din1.wav` | 44 | 0 | opening of the Druids' Inn |
| `town_druid\dout.wav` | 44 | 0 | not traced here |

- **Population.** 445 sounds in EN, 555 in RU. These five are the only ones without a sample in either file, and they are the same bytes in both.
- **The shop's 17 files.** The Druids' loader `L2.22859` and Kaarg's `L2.22860` read 17 each. Five are shared with town 1: `buy`, `sell`, `nofit`, `Undo`, `Out`. The archive holds all but `Kin2`, the greeting of Kaarg's shop.
- **The loader** `L2.03661` takes the data chunk as it is; an empty one gives an empty sound.
- **Clocks.** The random voices and the random tools of both shops run on two clocks of 2000 + R(2000) ms each (`L2.22861`, `L2.00956`). A sound that still plays is not started again.
- **Freed** at the close, 17 by 17 (`L2.22498`, `L2.22499`).

So in the Druids' shop a player hears the forest loop, the birds, the tools, the change of category, and the common sounds of the deal, but no greeting and no keeper (Medium).

**The other routines of the question**, one of each body read that is equal once numbers of 0x400000 or more, call targets included, are masked: the text of the shop's folder `L2.22862`.

**Confidence.** High for the archive entries, the lists and the clocks. Medium for "silent" as heard: no run; the buffer of an empty sound was not followed into DirectSound.

**Unknown.** Whether an empty buffer gives an error line or a click. Run: EN original, any save in the Druids' town, enter the shop and wait for the keeper's move, sound recorded.

**Amends.** R2-ENGINE-6090 and R2-ENGINE-5194: these request sounds that hold no sample.

**Builds on.** R2-ASSET-073, R2-ENGINE-5194, R2-ENGINE-6090.

**Evidence.** [EXP-2384](../experiments/EXP-2384-unread-2f/EXP-2384.md); reads 201 to 211; `evidence/names.tsv`; `evidence/twins.tsv`.

**Amended.** EN Druid keeper contributes no sample on idle, buy or sale. The ordinary buy, sell, nofit and Dotdel cues are separate. Device clicks remain unknown. High / Unknown for this extension. [EXP-2409 Q31](../experiments/EXP-2409-runs-2e/EXP-2409.md#q31) gives the conditions and remaining limits.

## Second-game unread routines: a cut data table file, the counts of a map file (EXP-2385)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-590 | ROM2 (EN = RU) data.bin ending early gives "Invalid or outdated", result 2; a cut in the last row's values is silent. The program start ignores result 2, the server start reads again and gives up. Later bytes are not read. | High / Medium | ● active (amended, branch candidate) | [EXP-2385](../experiments/EXP-2385-unread-2g/EXP-2385.md), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-ASSET-591 | ROM2 (EN = RU) map file: units, buildings, sacks and script records have no limit but memory. With a count above the file, each missing building repeats the last; triggers are zeros, other records hold leftover memory (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-2385](../experiments/EXP-2385-unread-2g/EXP-2385.md), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-ASSET-590

EN `allods2.exe`. Reader `L2.03916` (RU `R2.0016`), opened by `L2.04071` (RU `R2.0004`), called by `L2.15043`.

- **Order.** Eleven tables: shapes, materials, item effects, then five tables of item kinds and items, units, humans, buildings, spells. Each has a count as a dword; the table is set to that length, then each row reads itself: name, number of values, the values; the rows of some kinds seven more words.
- **The end of the file.** A count, a word or a text that is not there raises the archive's error 3. `L2.04071` catches this one class of error, writes "Invalid or outdated ... Data.bin" to the log and returns 2.
- **A gap without an error.** The values of a row are taken as one block, and nobody looks at how many bytes came. A file cut inside the last row's values is taken as whole; the missing values are 0, for `L2.15070` clears new places.
- **After result 2** the mark "loaded" (+0xf0) stays 0 and the rows read so far stay in the tables. The program start (`L2.22863`) does not look at the result. The server start (`L2.22864`) reads the file again and leaves on any result but 0; what then follows is R2-ENGINE-5999.
- **A count above the rows in the file** ends the same way, at the first row that is not there. A count for which no memory can be had raises another class of error, which this place does not catch (Medium).
- **More bytes** than the tables take: the archive is closed, nothing compares.
- **The arrays' own save routines** `L2.22865`, `L2.22866`, `L2.22867`, `L2.22868`, `L2.22869`, `L2.22870`, `L2.22871`, `L2.22872`, with their movers `L2.22873`, `L2.22874`, `L2.22875`, `L2.22876`, `L2.22877`, `L2.22878`, `L2.22879`, `L2.22880`, would read whole tables as raw blocks. They stand only in slot +8 of the eight array classes and no call to it was found: the file is read row by row.

**Confidence.** High for the reader, the catcher and its class, and the two callers. Medium that the eight routines never run (R2-SESSION-995).

**Unknown.** What the partially initialized client can paint before the failed campaign start.

**Builds on.** R2-ASSET-026, R2-ASSET-495, R2-ENGINE-5999.

**Amended.** EN cannot start a campaign if the loose file is selected and ends inside Humans, assuming the same file on retry. [Static case 35](../experiments/EXP-2407-runs-2c/EXP-2407.md#q35) (Medium).

**Evidence.** [EXP-2385](../experiments/EXP-2385-unread-2g/EXP-2385.md) question 2; `evidence/reads.tsv` 201 to 227; `evidence/containers.tsv`, `evidence/twins.tsv`.

### R2-ASSET-591

EN `allods2.exe`, reader `L2.02484` (RU `R2.0002`). It builds on R2-ASSET-129 for the counts and R2-ENGINE-6298 for the short read.

- **Counts.** Each loop starts at 0 and runs while the index is below the count, signed: players, buildings, units, sacks, a sack's items, both lists of script nodes, special records with their short entries, and types 10 to 12. A count of 0 or below reads nothing. No separate count of groups is named in this list; the per-group entries are those of type 10 (R2-ASSET-120). No loop compares the count with the record's size or with a limit.
- **The triggers** are the exception. Their array is set to the count at once (`L2.12662`), 0xb8 bytes for each. A count below 0 asks for almost 4 GB there (Medium: the refusal was not read).
- **Growth.** The other arrays take one entry at a time. When full, an array grows by an eighth of its length, at least 4 and at most 1,024 places, and is copied. The script nodes are linked lists.
- **Past the end of the file** a read gives 0 bytes and no error (`R2.0111`).

  | Record | What a missing one holds |
  |---|---|
  | building | the reader's own variables, so kind, place and owner of the last building read |
  | unit, sack, script node, special record | the new block as memory gave it, less the fields the reader fills itself |
  | trigger | zeros |

- **Routines** of the arrays, eight of one text each: growth `L2.22881`, `L2.22882`, `L2.22883`, `L2.22884`, `L2.22885`, `L2.22886`, `L2.22887`, `L2.12664`; clearing of new places `L2.22888`, `L2.22889`, `L2.22890`, `L2.22891`, `L2.22892`, `L2.22893`, `L2.22894`, `L2.12800`; empty loops over the old `L2.22895`, `L2.22896`, `L2.22897`, `L2.22898`, `L2.22899`, `L2.22900`, `L2.22901`, `L2.12806`. The last of each group is equal in masked body and was not read.
- **Not used.** The arrays' save routines `L2.22902`, `L2.22903`, `L2.22904`, `L2.22905`, `L2.22906`, `L2.22907`, `L2.22908`, `L2.22909`, `L2.22910` and movers `L2.22911`, `L2.22912`, `L2.22913`, `L2.22914`, `L2.22915`, `L2.22916`, `L2.22917`, `L2.22918`, `L2.22919`, `L2.22920`, `L2.09255`: a loaded map file is never put into an archive (R2-SESSION-995).

**Confidence.** High for the loops, the growth and the building's variables. Medium for the content of the other missing records: the allocation clears nothing (R2-ENGINE-6298).

**Unknown.** Rendering of overlapping objects and a missing first record.

**Builds on.** R2-ASSET-120, R2-ASSET-129, R2-ENGINE-1324, R2-ENGINE-6298.

**Amended.** EN final type-4 section one ordinary building short appends the previous building twice on a successful map build. Duplicate rendering is unproved. [Static case 41](../experiments/EXP-2407-runs-2c/EXP-2407.md#q41) (Medium).

**Evidence.** [EXP-2385](../experiments/EXP-2385-unread-2g/EXP-2385.md) question 3; `evidence/reads.tsv` 301 to 311; `evidence/shapes.tsv`.

## Second-game unread routines, second choice: files and their names (EXP-2378)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-554 | ROM2 (EN = RU) text tables: a short row leaves 0, an empty cell -1 (Shapes, Materials: 0 for both), extra columns and members drop. Keywords count in small letters only. A row over 2,560 bytes overruns (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-2378](../experiments/EXP-2378-unread-world-2b/EXP-2378.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-ASSET-555 | ROM2 (EN = RU): the .reg string reader `L2.22409` cuts a text at 2,048 bytes and then leaves no end mark; lists have no limit; a list of numbers read as bytes keeps the low byte of each. In play it reads one text (Medium). | High / Medium | ● active (branch candidate) | [EXP-2378](../experiments/EXP-2378-unread-world-2b/EXP-2378.md) |
| R2-ASSET-556 | ROM2 (EN = RU) paths in an archive: both slashes part a path, only 15 characters of a name count, a doubled slash misses, a slash at the end is ignored. A folder's name opens as a false file, a root marked as sorted excepted. | High / Medium | ● active (branch candidate) | [EXP-2378](../experiments/EXP-2378-unread-world-2b/EXP-2378.md) |

### R2-ASSET-554

The parser of the eleven tables runs only without a data.bin (R2-ASSET-495). EN `allods2.exe`.

| In the row | Stored |
|---|---|
| fewer columns than the table has | the row's array has the table's length and is cleared first (`L2.15070`, `L2.08406`); the missing columns stay 0. Shapes and Materials write into the row itself, which was cleared too (R2-ASSET-626) |
| empty cell | -1 (`L2.22410`, `L2.22411`) |
| empty cell of Shapes and Materials, which hold real numbers | 0: the test for an empty cell stands only in the way of whole numbers |
| more columns | the loop ends at the table's number (`L2.22411`) |
| Weapons, Armors, Shields column 6 | compared byte for byte with ten words in small letters (`L2.22412`, `L2.04058`); "Blade" gives 0 |
| the same tables, columns 1 and 2 | 0 for any text in the cell |
| list after the last tab, too few members | the rest are empty texts (`L2.22413`) |
| the same, too many members | dropped |
| "{" without "}" | that member is empty; the rest is taken from one character further on |
| letter string of Units column 0x39 and Humans column 0x1a, 19 characters or less | 0 for any text |
| the same, 20 or more | blanks are taken out; character n (from 1) sets bit n when it is a letter; characters after the 31st are ignored; bit 0 is never set (`L2.22414`) |
| bit string of Buildings columns 5 and 6 | character n (from 0) sets bit n when it is "1"; at most 32 (`L2.22415`) |

- **So short and empty differ.** A row that ends early gives 0; a row with the tabs but no text gives -1.
- **Length of a row.** The row is copied without its quotation marks into the fixed text at `L2.22416` with no test of its length. The next object the program uses lies at `L2.22417` (a message object, R2-SESSION-939), 2,560 bytes further. The list routine uses the same text.
- **Missing file.** `L2.22418` writes "Error - file <name> not found" to the log and stops the parser.

**Confidence.** High for the converters and the clearing. Medium for the 2,560 bytes: no other object between the two addresses was found among the operands of the listed code. Medium for the tables of `L2.22412` (R2-ASSET-495).

**Amends.** R2-ASSET-495: a missing cell at the end of a row is 0, not -1; the keyword test is exact.

**Builds on.** R2-ASSET-495.

**Amended.** R2-ASSET-626: in Shapes and Materials a missing column is 0 as well; a line under 12 characters is passed over, and an eighth shape or a 17th material is written past the table. R2-ASSET-627: the text after the last tab does not look at the number of columns.

**Evidence.** [EXP-2378](../experiments/EXP-2378-unread-world-2b/EXP-2378.md) question 4; `evidence/reads.tsv` 401 to 404; `evidence/twins.tsv`.

**Amended.** [EXP-2408 Q23](../experiments/EXP-2408-runs-2d/EXP-2408.md#q23). EN, High for parsing. With both binary sources absent, missing trailing cells stay zero. Shapes lines shorter than 12 or starting with a tab are skipped. Blade in place of blade in weapon column 6 gives 0. Accepted Shapes row eight writes past seven rows. Completion after that write is Unknown because adjacent memory matters.

### R2-ASSET-555

EN `allods2.exe`.

- **Text** (`L2.22409`). `L2.03130` copies the value into a buffer whose size the caller gives; `L2.22409` gives 2,048 bytes on the stack. The sizes of the other callers of `L2.03130` were not read. A value of 2,048 bytes or more fills them without a zero, and the text made from them goes on into the bytes that follow.
- **Another kind read as text.** A whole number becomes its decimal digits. A real number is first written as such and then overwritten by the digits of its low 32 bits taken as a whole number. A list of numbers is appended to the 2,048 bytes, which are not cleared before, so rubbish can stand before it; it stops before the number that no longer fits. A list of texts is copied up to 2,046 bytes and ends in two zeros. A missing key gives the default, cut at 2,048 in the same way.
- **List of bytes** (`L2.22419`). The list takes as many places as the file has numbers; each keeps the low 8 bits, so 256 becomes 0. One whole number is a list of one. Any other kind raises an exception. No routine here compares the length with the one wanted, and the element routines (`L2.22420`, `L2.22421`, `L2.22422`) test no index.
- **List of pairs** (`L2.22423`) and **rectangle** (`L2.22424`). The first wants a list of real numbers. The second wants exactly four whole numbers, x, y, width, height, else it raises an exception with a text about the size. Neither has a direct caller.
- **Names of a group as one text** (`L2.22425`). They are put one after another with a zero between. When they do not fit, the last is cut, and one zero is written behind the end of the buffer.
- **Who uses them.** The text: the start-up, for the key Path (`R2.0058`), and a reader without a caller (R2-ENGINE-6124). The list of bytes and the joined names: only the text script loader, which nothing calls (R2-ENGINE-6035).

**Confidence.** High for the bodies. Medium for the use in play: a computed call is not excluded.

**Unknown.** None.

**Builds on.** R2-ENGINE-6002, R2-ENGINE-6035, R2-ENGINE-6124.

**Evidence.** [EXP-2378](../experiments/EXP-2378-unread-world-2b/EXP-2378.md) question 2; `evidence/reads.tsv` 201 to 207; `evidence/twins.tsv`.

### R2-ASSET-556

EN `allods2.exe`, look-up `L2.21878`, `L2.22426`, `L2.03131`, `L2.22427`, `L2.04828`.

| Path | Result |
|---|---|
| `\` or `/` as separator | the same |
| capitals | an ordinary opening turns the path into small letters first (`L2.03657`, R2-ENGINE-870). Inside the look-up the first part, the archive's own name, is compared byte for byte; a group without the sorted mark folds capitals, a sorted one does not |
| a name longer than 15 characters | only the first 15 count, so any longer ending finds the same entry |
| doubled separator inside | the empty name is looked up and not found |
| separator at the end | ignored, after a file too |
| first part shorter than the archive's name, or empty | accepted: only the characters given are compared. A path that begins with a separator is searched in every archive in turn |
| first part longer than the archive's name | the character after the name is skipped as if it were the separator |
| a folder | found. Its number of the first child is taken as the position of the file and its number of children as the length |
| a folder with the sorted mark 0x10 or the deleted mark 0x40000000 | not found |
| an entry marked by update.lst | R2-ENGINE-6001 |

- **In the installs** (ten archives EN, eleven RU). Only roots have the sorted mark: main, patch, scenario, speech and video in EN, scenario in RU. No folder below a root has it, so each of the 766 folders of EN opens as a false file of a few bytes. No name has a capital. No group holds a name twice. 791 EN entries fill all 15 characters, 753 of them in speech.res.
- `L2.22428`, a look-up that raises an exception for a missing entry, has no caller. `L2.22429` orders the values when a store is packed.

**Confidence.** High for the look-up and the census. Medium that no path of the program begins with a separator or names a folder: the paths it builds were not listed.

**Unknown.** None for the look-up.

**Builds on.** R2-ASSET-001, R2-ENGINE-870, R2-ENGINE-6001.

**Evidence.** [EXP-2378](../experiments/EXP-2378-unread-world-2b/EXP-2378.md) question 3; `evidence/reads.tsv` 301 to 307; `evidence/groups.tsv`; `evidence/twins.tsv`.

## ROM2 map records: unit, structure and sack field values and definition tables

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-313 | ROM2 type-6 0x0a is 0..7, 0x20 is 0..14, no reader found (Medium); EN 0x20 is even, 10 in 6,255 of 6,395 Units and all 1,066 Humans; no field is read as a level or experience in the two bodies read; level source Unknown. | High / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2186](../experiments/EXP-2186-rom2-map-records/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-ASSET-314 | ROM2 installed maps: type-6 owner is 1..15 with high word 0 and never above the map's player count; flags 0x0c are 0, 4, 16 or 20 and bit 0x10 selects the Humans arm (EN 1,066, RU 1,847). | High | ✔ promoted (branch candidate, amended) | [EXP-2186](../experiments/EXP-2186-rom2-map-records/RESULTS.md) |
| R2-ASSET-315 | ROM2 type-6 health words: EN 1,155 of 7,461 and RU 2,512 of 15,482 hold an equal pair; in 917 of 935 EN Units pairs the value is the row's healthMax; 5 records per root hold 0x24 only. | High / Medium | ✔ promoted (branch candidate) | [EXP-2186](../experiments/EXP-2186-rom2-map-records/RESULTS.md) |
| R2-ASSET-316 | ROM2 installed maps: every type-6 definition id resolves to a Data.bin Units row (flag 0x10 clear) or Humans row (set) by serverID; EN 241 and RU 250 distinct (arm, id) pairs, none matching two rows. | High / Medium | ✔ promoted (branch candidate) | [EXP-2186](../experiments/EXP-2186-rom2-map-records/RESULTS.md) |
| R2-ASSET-317 | ROM2 installed maps: type-4 kinds name Buildings rows 1..179 by position, EN 176 distinct kinds in 3,270 elements, RU 178 in 6,081; every kind has a row; the 28-byte elements are all kind 0x21. | High / Medium | ✔ promoted (branch candidate) | [EXP-2186](../experiments/EXP-2186-rom2-map-records/RESULTS.md) |
| R2-ASSET-318 | ROM2 type-4 word +0xc is zero on 203 EN and 312 RU elements. EN state 15 tests Building +0x42 on kinds 76 and 77. The total across generic readers is Unknown. | High / Unknown | ✔ promoted (branch candidate, amended) | [EXP-2186](../experiments/EXP-2186-rom2-map-records/RESULTS.md) |
| R2-ASSET-319 | ROM2 installed sack items (EN 139, RU 327) decode to weapon, shield, armour and magic-item rows in range (table names by use, Medium); for every weapon, shield and armour the row's Slot equals A; none has A of 0, 3, 11, 13 or 15. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2186](../experiments/EXP-2186-rom2-map-records/RESULTS.md) |
| R2-ASSET-320 | ROM2 Data.bin collections the map joins use: Units 241 entries (180 with 62 parameters, 61 empty), Humans 289 (284 with 26, 5 empty), Buildings 179, Weapons 27, Armors 30, Shields 9, MagicItems 96; EN, RU equal in counts and widths. | High | ✔ promoted (branch candidate) | [EXP-2186](../experiments/EXP-2186-rom2-map-records/RESULTS.md) |

### R2-ASSET-313

Population: the 59 EN and 83 RU maps of R2-ASSET-253 (root `.alm` files and `scenario.res` members), EN 7,461 and RU
15,482 type-6 records; tables `evidence/derived/census/{en,ru}-all.tsv`, instrument `evidence/census.py`, reproduced
byte-equal. Arm: flag 0x10 clear is the Units arm, set the Humans arm (R2-ASSET-314).

| Field | EN Units arm (6,395) | EN Humans arm (1,066) | RU Units arm (13,635) | RU Humans arm (1,847) |
|---|---|---|---|---|
| 0x0a | 1..6 | 0..7 (0: 133) | 1..7 | 0..7 (0: 133) |
| 0x20 | 0, 2, 4, 6, 8, 10, 12, 14 | 10 | 0..10, 12, 13, 14 | 0 (532), 10 (1,315) |

0x0a counts, EN: 1: 2,407, 2: 1,226, 3: 1,803, 4: 1,789, 5: 82, 6: 19, 7: 2; RU: 1: 4,259, 2: 2,498, 3: 3,691, 4:
4,000, 5: 770, 6: 126, 7: 5. 0x20 counts, EN Units arm: 0: 87, 2: 6, 4: 19, 6: 6, 8: 12, 10: 6,255, 12: 8, 14: 2; RU
Units arm: 0: 4,370, 1: 1, 2: 28, 3: 3, 4: 31, 5: 12, 6: 31, 7: 3, 8: 39, 9: 4, 10: 9,009, 12: 35, 13: 3, 14: 66.
EN has 28 distinct (0x0a, 0x20) pairs. 0x08 is 1..107 with 53 distinct values in both roots.

The two bodies read use neither 0x0a nor 0x20; a reader elsewhere is unread (R2-ENGINE-1510, Medium). No field of the 48-byte record is read as a level or an experience
value in the two bodies read; the Data.bin Units row holds healthMax (slot 4), XPvalue (slot 37) and serverID (slot 55)
(R2-ASSET-320). Where the game takes a placed unit's level from was not read.

**Confidence.** High for the counts: the census walks every record to its exact end. Unknown for the meaning of
0x0a and 0x20 and for the source of a unit's level; the value sets alone give no meaning.

**Unknown.** Meaning of 0x0a, 0x20 and the level source. Run: on copies of an installed map, set 0x20 of one Units
record from 10 to 3, and in another copy 0x0a by 1; load each in `allods2.exe` and compare the unit's colour,
palette, size and level with the unedited copy.

**Amended.** [EXP-2408 Q11](../experiments/EXP-2408-runs-2d/EXP-2408.md#q11). EN, Medium for the whole load. Changing file +0a or +20 alone predicts the same level, size and palette on these two construction paths. The expanded +20 health access does not read file +20. Aliases outside those bodies remain open.

### R2-ASSET-314

Same population as R2-ASSET-313. Owner (0x18), low word, EN: 1: 5, 2: 2,998, 3: 1,359, 4: 778, 5: 810, 6: 455, 7:
757, 8: 127, 9: 92, 10: 12, 11: 27, 12: 12, 13: 17, 14: 4, 15: 8; RU 1..15 with 2: 5,841 the largest. The high word
is 0 in all records. No owner is 0 or above the map's type-0 +0x1c player count (0 records, both roots). The game
skips a unit whose owner it does not find (R2-ENGINE-1325). Flags 0x0c: EN 0: 6,393, 4: 2, 16: 1,053, 20: 13; RU 0:
13,633, 4: 2, 16: 1,834, 20: 13. Bit 0x10 is set in EN 1,066 and RU 1,847 records and selects the Humans arm
(R2-ENGINE-513). Field 0x10: EN {0: 6,905, 1: 289, 2: 13, 3: 16, 4: 9, 5: 3, 8: 203, 9: 7, 11: 1, 12: 15}; RU {0:
14,045, 1: 708, 2: 62, 3: 67, 4: 22, 5: 3, 8: 534, 9: 7, 10: 1, 11: 1, 12: 32}. Group 0x2c is 0 in 3 EN and 22 RU
records (R2-ASSET-253).

**Confidence.** High for the counts. Mask 4 of the flags field remains Unknown.

**Amended.** EN type-6 bit index 4 (0x10) also suppresses equal non-default health overrides after construction. The mask 4 feeding actor +0x198 comes from file +0x10. Mask 4 of file +0x0c remains unresolved. [EXP-2404 Q15](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q15).

### R2-ASSET-315

Same population. The words 0x24 and 0x26 (R2-ENGINE-1511 for what the builder does with them).

| Class | EN all | EN Units | EN Humans | RU all | RU Units | RU Humans |
|---|---:|---:|---:|---:|---:|---:|
| both -1 | 6,301 | 5,458 | 843 | 12,965 | 11,465 | 1,500 |
| equal, not -1 | 1,155 | 935 | 220 | 2,512 | 2,168 | 344 |
| 0x24 only | 5 | 2 | 3 | 5 | 2 | 3 |
| 0x26 only | 0 | 0 | 0 | 0 | 0 | 0 |

Non-negative 0x24: 0..12,000 (RU maximum 18,432); non-negative 0x26: 5..12,000 (RU 18,432). The join with the
resolved row (`{en,ru}-units-health-join.tsv`, R2-ASSET-316): the equal value equals the row's healthMax in EN 917 of
935 Units and 194 of 220 Humans pairs, in RU 1,934 of 2,168 and 278 of 344. Equal pairs that differ from
healthMax: EN 18 Units, 26 Humans; RU 234 and 66.

**Confidence.** High for the counts. Medium for reading the pair as health: the join with healthMax supports it and
the builder stores it to the actor words R2-ENGINE-086 reads as health; no run was made.

### R2-ASSET-316

Same population; table `evidence/derived/census/{en,ru}-units-defs.tsv` (arm, id, row, name, record counts, maps),
published as a table in the ROM2 map definition tables page. The rule R2-ENGINE-1512: a Units row matches when its
serverID (slot 55) equals the id, a Humans row when its serverID (slot 24) does. EN 241 distinct pairs (Units arm 150
ids in 6,395 records, Humans arm 91 in 1,066), RU 250 (155 in 13,635, 95 in 1,847). Every record resolves; none falls
to row 0; no id matches two rows. Units has 180 rows with parameters and 180 distinct serverID values; Humans 284 rows
and 284 values. Units ids are 600..999 (R2-ASSET-239).

**Confidence.** High for the join as computed over the Data.bin of each root's `world.res`. Medium that the
collections the game scans are these tables (R2-ENGINE-038, R2-ENGINE-741), and that `world.res` is the Data.bin the
game loads for a map.

### R2-ASSET-317

Same population; table `{en,ru}-structure-kinds.tsv` (kind, row name, parameters, element counts per source), in the
definition tables page. The loader keeps a kind of 0x21 or with bit 24 as 0x21 (R2-ENGINE-1288); the effective kinds
are 1..179 in both roots, EN 176 distinct in 3,270 elements, RU 178 in 6,081, and the row at that position exists for
every kind (Buildings stores 179 serialized rows, R2-ASSET-320). The 28-byte elements are all kind 0x21 (row 33,
parameters 1;1;0;0;1;1): EN 41 (raw kind 0x21: 10, 0x1000021: 31), RU 170 (21 and 149).

**Confidence.** High for the join as computed. Medium that the position index is the one the building initialiser
uses and that the collection is Data.bin Buildings (R2-ENGINE-1289).

### R2-ASSET-318

Same population. The two extension dwords of the 28-byte elements (R2-ASSET-317): pairs (first, second), EN: (2,2)
3, (2,3) 2, (3,4) 4, (3,5) 1, (3,6) 1, (4,2) 1, (4,4) 1, (4,5) 2, (4,9) 1, (5,2) 4, (5,4) 2, (5,5) 1, (6,4) 2, (7,2)
4, (7,3) 2, (8,2) 4, (8,4) 1, (9,2) 1, (9,3) 1, (10,3) 2, (11,3) 1; RU 44 pairs with both values 2..17 in
`structure-extensions.tsv`. The loader replaces row parameters 0 and 1 with them when their low bytes sum above 0
(R2-ENGINE-1289). Word 0x0c: EN 0: 203, 10: 1, 20: 2, 50: 1, 90: 1, 100: 3,056, 200: 1, 300: 1, 500: 1, 1000: 2,
9999: 1; RU 0: 312, 1: 2, 100: 5,744, 300: 13 and the same other values. Zero clears Building +0x42 (R2-ENGINE-1289).
Owner: low word 1..15, high word 0, never above the player count.

**Confidence.** High for the counts. Unknown for the full set of readers of Building +0x42, +0x60, +0x61, +0x64 and +0x68, and so
for the footprint and any health the extension and word 0x0c set; not read. Run: load a copy of a map in
`allods2.exe` with one 0x21 element's extension changed from (2,3) to (5,5) and compare the footprint and what stops
a unit crossing; with word 0x0c set to 50 compare the structure's health bar.

**Amended.** Beyond wells and outposts, state 15 toggles +0x42 for kinds 76 and 77 (R2-ENGINE-1695). Generic checks and damage prevent treating two as an exhaustive count. [EXP-2404 Q20](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q20).

### R2-ASSET-319

Same population; tables `{en,ru}-items-decode.tsv` (A, table, D or low byte, row in range, name, count, B and C
values) and `-items-summary.tsv`, in the definition tables page. Items by A (R2-ENGINE-1513), EN: 1 weapons 5, 2
shields 4, 4..12 armours 41 (A 4: 4, 5: 4, 6: 10, 7: 5, 8: 7, 9: 3, 10: 4, 12: 4), 14 magic items 89; RU: 22, 6, 71 (7,
7, 15, 11, 12, 4, 6, 9), 228. Every item row index is below the table's count, and for every weapon, shield and armour
the row's Slot parameter equals A. The sack head, owners and binding values are in R2-ASSET-254.

**Confidence.** High for the decode and the join as computed. Medium for the names of the tables, which are by use (R2-ENGINE-1513; the weapon, shield and armour tables are named by admission use at High in R2-ENGINE-264, the magic-item table by use only).
The meaning of B and C values is shown only as counts in the table; their effect is read in the constructors by their
calls (R2-ENGINE-1513, Medium).

**Amended.** [EXP-2410](../experiments/EXP-2410-cited-second/EXP-2410.md): R2-ENGINE-7423: at run time the row's Slot alone decides; a kind A that differed from it would have no effect.

### R2-ASSET-320

Data.bin of each root's `world.res`, walked by `evidence/census.py` (`{en,ru}-databin-shape.tsv`): collection,
group, stored count, serialized entries, parameter widths. Armors C 31 / 30 (17 parameters), Shields C 10 / 9 (17),
Weapons C 28 / 27 (17), MagicItems D 97 / 96 (2), Units E 242 / 241 (61 with 0, 180 with 62), Humans F 290 / 289 (5
with 0, 284 with 26), Buildings G 180 / 179 (6). EN and RU are equal in the counts and parameter widths. Title slots used by the joins:
Units slot 4 healthMax, 37 XPvalue, 55 serverID; Humans slot 4 HealthMax, 24 serverID (EN and RU titles equal).

**Confidence.** High for the counts, parameter widths and titles as read from the files. Medium that the `world.res` Data.bin is the table the game loads. The identity of these collections with those the
program indexes is Medium (R2-ENGINE-038).

## Town and room art populations

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-049 | The declared ROM2 town/room art subtrees contain 1101 keys per locale; 1099 payloads match, and both differences belong to druid lizard BMPs. | High | ● active (branch candidate) | [EXP-2029](../experiments/EXP-2029-rom2-town-screens/) |
| R2-ASSET-050 | Both preserved Kaarg masks are 640x480 indexed BMPs with eight populated action values; native selector byte 80 has no pixel in either mask. | High | ● active (branch candidate) | [EXP-2029](../experiments/EXP-2029-rom2-town-screens/) |
| R2-ASSET-051 | The preserved Kaarg square has 218 numbered 24-bpp animation BMPs in seven series, plus a background, mask and two building highlights. | High | ● active (branch candidate) | [EXP-2029](../experiments/EXP-2029-rom2-town-screens/) |
| R2-ASSET-052 | Kaarg inn art contains a 320x480 background and five taverner series; shop art contains a 288x288 background, six fire series and two movie BMP keeper series. | High | ● active (amended, branch candidate) | [EXP-2029](../experiments/EXP-2029-rom2-town-screens/) |

### R2-ASSET-049

The complete selected population is ten graphics.res interface subtrees
and four movies.res subtrees. Each locale contains 1101 keys. The graphics
subtrees town, town_druid, town_kaarg, inn, inn_druid, inn_kaarg,
shop_druid, shop_kaarg, shopanim and townbirds contain respectively
42, 204, 222, 154, 82, 80, 19, 54, 47 and 41 entries. The movies
subtrees inn_kaarg, shop_kaarg, shop_druid and shopanim contain 0, 41,
61 and 54. The archive walker enumerates 4049 graphics file nodes and
156 movies file nodes on each root. All 1099 equal payloads are compared
by SHA256. The two differing keys are
interface/town_druid/lizard/a_a10013.bmp and a_a10042.bmp.

Evidence is measured/art/{archives,entries,populations,locales}.tsv.
Presence does not establish native selection. R2-ENGINE-231 supplies that
separate contract.

**Confidence.** High for the complete declared archive population and
per-key byte comparison, using the recorded RES walker and source hashes.
It does not depend on function recovery or sprite pixel interpretation.
The zero inn_kaarg movie count is bounded by both 156-node movie listings.

**Unknown.** Resources outside these subtrees and native uses outside
the selected town and room methods.

### R2-ASSET-050

The mask has 307200 pixels on each locale: 217863 zero and 89337
with one of eight nonzero bytes. Counts for bytes 32, 64, 96, 128,
144, 160, 176 and 192 are 10285, 4751, 3180, 18424, 3792, 4415,
40667 and 3823. The payloads match. Both are uncompressed 8-bpp BMPs.
The measurement reads the original indexed pixels, accounts for row
padding and reverses positive-height stored rows before computing boxes.
Exclusive rectangles are recorded in measured/art/masks.tsv.

The native byte-80 arm exists, but neither preserved Kaarg mask contains
that value. This absence is not asserted for another mask or another path.
R2-ENGINE-233 maps the whole byte domain to native selectors.

**Confidence.** High for every pixel in these two hashed resources.
The instrument enumerates all 307200 cells per resource rather than
inferring regions from visible color or animation bounds.

### R2-ASSET-051

The seven numbered series under interface/town_kaarg are:
dervish/d0000..d0029 (30, 112x148); guard/g0000..g0054 (55,
72x68 or 76x68); girl1/g1000..g1030 (31) and g2001..g2030 (30),
all 44x108; girl2 has the same two index ranges at 68x104; and
maingates/m0000..m0010 (11, 60x84). The 218 numbered entries and
four single pictures total 222. townmain and townmask are 640x480;
hili_shop is 40x76 and hili_tavern is 140x128. Every visible square
BMP is uncompressed 24-bpp. The indexed mask is separate.

Evidence is measured/art/{entries,sequences}.tsv. Native loader bounds
agree with these ranges in measured/square/bounds.tsv. Native frame
cursors index vectors: cursor 0 of a second girl subset selects file
g2001, not a missing g2000. R2-ENGINE-235 supplies advancement.

**Confidence.** High for header geometry, every filename and contiguous
range in the measured population. Both Kaarg art payloads agree.

**Unknown.** Runtime device color conversion and owner-observed pixels.
Stored RGB does not establish a fixed RGB565 display.

### R2-ASSET-052

interface/inn_kaarg/TavernMain.bmp is 320x480. Its taverner series
a1 has 15 frames, 0001..0015, at 248x296; a2 has 25, 0001..0025,
at 184x188; a3 has 3, 0001..0003, at 44x20; a4 has 7,
0000..0006, at 64x64; a5 has 29, 0000..0028, at 84x116.

interface/shop_kaarg/ShopMain.bmp is 288x288. ShopFrame.256 has
one indexed sprite envelope at 316x303; native pixel semantics are not
established by this envelope. Each of the fire/dark and fire/select
lite, burn and cicle BMP families has six frames, 1..6, at 80x88.
movies.res shop_kaarg/a1 has 21 BMPs, 0000..0020, and a2 has 20,
0001..0020, all 72x84. Every measured Kaarg room payload agrees
between locales.

Evidence is measured/art/{entries,sequences}.tsv. These are art
populations; R2-ENGINE-237 separately identifies native selection.

**Confidence.** High for the named resources, header measurements and
full sequence populations. No claim imports ROM1 room drawing behavior.

**Unknown.** Full room composition, animation destinations and scheduling,
and the original pixel decoder of the shop frame.

**Amended.** R2-ENGINE-277, R2-ENGINE-278 and R2-ENGINE-279 answer the inn and shop animation destinations, triggers and the 100 ms step rule; delivered paint cadence stays Unknown.

## First-town art

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|

| R2-ASSET-057 | The selected first-town ROM2 art contains 339 equal payloads per locale; both 640x480 town masks contain 150 index values. | High | ● active (branch candidate) | [EXP-2030](../experiments/EXP-2030-rom2-first-town/) |
| R2-ASSET-058 | The generic ROM2 square has 36 numbered animation BMPs and 41 own-palette sprite resources containing 1180 frames per locale. | High | ● active (branch candidate) | [EXP-2030](../experiments/EXP-2030-rom2-first-town/) |
| R2-ASSET-059 | Selected ROM2 .16a frames fit native WORD runs and BMP copy paths differ; the source-RGB composition remains Medium. | High / Medium | ● active (branch candidate) | [EXP-2030](../experiments/EXP-2030-rom2-first-town/) |
| R2-ASSET-060 | Generic ROM2 inn art has 154 keys; shop art has 47 graphics and 54 movie BMPs plus a ShopFrame.256 whose pixel stream remains unread. | High / Unknown | ● active (amended, branch candidate) | [EXP-2030](../experiments/EXP-2030-rom2-first-town/) |

### R2-ASSET-057

The declared population is graphics.res interface/town, townbirds, inn,
shopanim and ShopFrame.256, plus movies.res shopanim. Counts are
42, 41, 154, 47, 1 and 54 per locale: 339 keys. Every selected payload agrees
by SHA256 between the installed EN/RU resources. This is resource equality,
not a runtime comparison.

Each townmask.bmp contains 307200 pixels and 150 original index values.
Zero occupies 266003 pixels. Counts for native recognized bytes
32, 64, 80, 96, 128, 144, 160, 176, 192 are 17, 18, 4, 6, 5764, 5771, 7911, 5592, 14733.
Their total is 39816. The other 141 present values contain 267384 cells,
including zero. Nonzero default values contain 1381 cells. The native
selector mapping is a separate engine claim.

**Confidence.** High for the complete declared subtree population and
all mask pixels. The generator walks every file node, reads the indexed
pixels at the BMP offset, includes row padding and reverses positive-height
rows. It records every populated value and its exclusive box. This count
does not infer regions from visible color and makes no claim about the
intent behind minor index values.

**Unknown.** Resources outside the declared population and runtime use
outside the selected loaders. Evidence is measured/art/{archives,entries,
locales,populations,masks}.tsv.

### R2-ASSET-058

The 42 generic town BMPs comprise townmain/townmask at 640x480,
Tavern_l 28x64, Shop_l 52x76, Trener_l 140x116, Town_add 552x92 and 36
numbered pictures. Sign V00..09 has 10 frames at 40x32; door T00..08 has 9
at 36x48; stars S00..08 has 9 at 64x44; fluger F00..07 has 8 at 64x64.
The visible BMPs are uncompressed 24bpp; the mask is uncompressed 8bpp.

The 41 townbirds .16a resources contain 1180 frames. Birds1..9 each have 57 frames;
Guards has 8, Tavern has 10, Shopie has 30, Fighter has 11 and Mage has 11. Each Horse1..5/A1..3
has 15. Each Baba1..4/A1 has 31 and /A2 has 32. Each Dervish1..4 has 30.
Per-frame dimensions are recorded rather than inferred from file names.
Resource presence does not establish a paint or advance call.

**Confidence.** High for each header, sequence range and frame count
in both hashed populations. Every .16a palette flag and frame envelope
fits exactly through the final frame-count trailer. Evidence is
measured/art/{entries,frames,sequences}.tsv.

**Unknown.** Device conversion and live frame choices. R2-ASSET-059
separates native pixel-command semantics from owner RGB composition.

### R2-ASSET-059

The ROM2 EN bitmap table L2.00574 slot+18 calls L2.00575 then L2.00576
for opaque converted-WORD copying. Slot+38 calls L2.00704 then L2.00705
and skips source WORD zero. Town_add uses the second path. The loader
L2.00573 and converter L2.00577 use live display channel bit counts/shifts;
source RGB does not establish a fixed device pixel format.

The .16a constructor L2.00639 installs table L2.00640. Slot+18 calls
L2.00641 then L2.00642. Commands test 0x4000 first (skip rows), then 0x8000
(skip pixels); their low 14 bits are counts. Otherwise the WORD counts a
literal run followed by WORD palette addresses. All 1385 selected .16a
frames per locale, from 67 resources, fit these commands and their measured
extents. Literal addresses are even and confined to 16*256 WORD entries:
index = (word>>1)&255 and level = (word>>9)&15.

Generic square setup L2.00644 receives (16, 4, 0). Type 4 of the six-entry
palette dispatcher L2.00645 selects L2.00647. Normal mode source channels
use floor(channel*(level+1)/16); destination table L2.00649 uses
floor(quantized-channel*(15-level)/16). The reduced mode uses /18 for the
source and a smaller destination table. The owner composition uses normal
RGB factors before device conversion and explicit static frame selections.

**Confidence.** High for these selected native paths and all recorded
command-fit checks. Direct receiver tables, the finite type 4 dispatcher
and complete selected bodies are retained in measured/art/native-*.
The .16a decoder follows these ROM2 instructions. Medium for the resulting
RGB composition because device masks, reduced-mode state and live frame
choices are unobserved.

**Unknown.** Exact runtime framebuffer pixels, display masks and selected
palette mode. A lawful observed framebuffer paired with the native device
state would settle them; no original game was executed.

### R2-ASSET-060

Generic inn art contains 128 BMPs and 26 .16a resources with 205 frames.
CenterArea is 320x480. LeftStats and ButtonsArea are 160x238; LeftPicture
160x242; ManBack/ManBackTalk 48x64; LU/RUOver 16x238; LDOver/Tav_09 16x242;
the six main button pictures 140x46. Candle T0000..0009 is 80x120;
Cauldron T0000..0020 is 60x252; Tender drink DR0001..0040 and breath
BR0001..0024 are 180x212.

Generic shop graphics contain ShopMain 288x288, MyItem/ShopItem 80x80
and four subtrees 01..04 with 11 numbered BMPs each (1..11), at 112x88,
132x88, 80x112, 80x112. The 54 shopanim movie BMPs are 76x176: No1..12,
Pose2-3/1..29 and Yes1..13. Every named BMP is uncompressed 24bpp.

ShopFrame.256 has one palette-flagged frame header 316x303 and data-size
field 11015. Header-described bytes total 12051 and leave 1743 bytes before
the frame-count trailer. Their role and the palette 8 pixel stream remain
Unknown; this measurement does not claim an exact rendered shop frame.

**Confidence.** High for selected headers, sequence populations and hashes,
using measured/art/{entries,frames,sequences}.tsv. Unknown for ShopFrame.256
pixel semantics and its unclassified tail. The native palette 8 reader
would settle that bounded gap. Room composition is a separate engine claim.

**Amended.** R2-ASSET-070 and R2-ENGINE-270 decode the ShopFrame.256 pixel stream with the native byte reader and palette mode 1; the 1743-byte tail stays unread by that reader and its purpose remains Unknown.

## Druid archive population

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-063 | The four declared druid art subtrees contain 366 keys per locale; 364 payloads match, while two lizard source BMPs differ. | High | ● active (branch candidate) | [EXP-2031](../experiments/EXP-2031-rom2-town-views/) |
| R2-ASSET-064 | Both preserved druid town masks have 307200 identical indexed cells, with five populated nonzero action bytes: 80, 96, 128, 144 and 160. | High | ● active (branch candidate) | [EXP-2031](../experiments/EXP-2031-rom2-town-views/) |
| R2-ASSET-065 | The preserved druid square contains 113 person BMPs and 183/42-frame bug/lizard sprite envelopes; its inn and shop art contain the measured keeper and waterdrop series. | High | ● active (branch candidate) | [EXP-2031](../experiments/EXP-2031-rom2-town-views/) |
| R2-ASSET-066 | Selected ROM2 sprite code establishes the druid 16a envelopes and word-run geometry; owner compositions approximate its full-table memory-mode blend in source RGB. | High / Medium | ● active (branch candidate) | [EXP-2031](../experiments/EXP-2031-rom2-town-views/) |

### R2-ASSET-063

The complete selected archive population is graphics.res
interface/town_druid, interface/inn_druid and interface/shop_druid,
plus movies.res shop_druid. Each locale contains respectively 204, 82,
19 and 61 entries. Town has 202 BMPs and two 16a members. Inn has
82 BMPs. Shop has 18 BMPs and one 256 member. The movie subtree has
61 BMPs. Both archive registry traversals account for every node.

All 366 keys agree. SHA256 payload comparison identifies 364 equal
members. The two differences are graphics.res keys
interface/town_druid/lizard/a_a10013.bmp and a_a10042.bmp.
Presence does not establish native selection. These source BMPs are not
selected by the measured druid square loader, which loads sprites.16a.

Evidence: evidence/measured/assets/{archives,entries,populations,locales}.tsv.

**Confidence.** High within the four complete declared subtrees of the
two hashed resource installations. The RES walker reads registry nodes
and payload extents without depending on native function recovery or
sprite pixel decoding. This narrows and agrees with R2-ASSET-049.

**Unknown.** Art outside these prefixes and resource uses outside the
selected native square and room paths.

### R2-ASSET-064

Both interface/town_druid/townmask.bmp members are uncompressed 8-bpp
BMPs at 640x480. Original indexed bytes give 262188 cells of byte0,
5421 of byte80, 2144 of byte96, 3397 of byte128, 24098 of byte144
and 9952 of byte160. The sum is 307200. EN/RU payloads and every
indexed cell agree. There is no differing pixel bounding rectangle.

Exclusive nonzero rectangles are: byte80 (338,253)-(390,368);
byte96 (166,202)-(201,270); byte128 (120,189)-(169,274);
byte144 (375,223)-(570,395); byte160 (0,293)-(174,374).
No other byte occurs in either selected resource. This includes byte176,
although a native menu selector exists outside this populated mask.

Evidence: evidence/measured/assets/{masks,mask-locales}.tsv. Native action semantics
come from the separately measured druid sampler and click methods.

**Confidence.** High for all cells in these two hashed BMP members.
The probe accounts for BMP row padding and positive-height row reversal,
then counts raw indices before any palette or RGB conversion.

**Unknown.** Runtime pointer coordinates and any other mask resource.

### R2-ASSET-065

The town_druid background and mask are 640x480. hili_shop is
152x164; hili_tavern is 152x96. Man BMP series a1/a2/a3 contain
19/19/20 files, numbered from 1; a1/a2 are 48x72 and a3 is 60x88.
Woman a1/a2/a3 contain 15/20/20 files, numbered from 1; a1/a2 are
84x128 and a3 is 80x148. All six series have no internal missing
number. Their combined count is 113.

Bug sprites.16a contains 183 frames, all 640x268. Lizard sprites.16a
contains 42 frames, all 100x120. The lizard subtree also contains two
42-file BMP source series a1 and a_a1, all 100x120, and palette.bmp
at 102x122. These extra source BMPs are a resource census, not additional
layers inferred into the native square composition.

Inn TavernMain is 320x480. Inn taverner a1 contains 40 files at 128x196;
a2 contains 30 at 128x196; a30001 is 32x24. Waterdrop d0001..d0010
contains 10 files at 116x96.

ShopMain is 288x288; ShopInv is 164x303; ShopMenu is 176x238; ShopTable is 472x87.
ShopFrame.bmp and the one-frame ShopFrame.256 envelope are 316x303.
ShopArrow1..4 are 72x32. ShopButton1..4 use 120x52 or 140x46.
Elven and hili_elven are 96x104; hili_armor is 88x112;
hili_magic is 96x60; hili_potion is 72x112. The movies.res keeper a1/a2/a3
groups contain 30/30/1 BMPs, all 72x164, numbered from 1.

Evidence: evidence/measured/assets/{entries,frames,sequences}.tsv. Archive frame
counts and dimensions do not independently establish native schedules.

**Confidence.** High for the complete selected filename ranges, BMP
headers and sprite envelope geometry. EN/RU members agree except the
two source BMPs named by R2-ASSET-063. Native loader bounds and
cursor semantics are separate engine claims.

**Unknown.** Runtime device colors, the native indexed ShopFrame.256
pixel decoder, and resource consumers outside the measured classes.

### R2-ASSET-066

EN sprite constructorL2.00639 installs vtableL2.00640. Slot18 targets
L2.00641. The no-flag painter branch forwards the selected frame header
width/height, data at header+12 and palette table to L2.00642.
LoaderL2.00643 reads the final DWORD count, clears its high own-palette
bit, reads 1024 leading palette bytes when set, and walks12-byte
width/height/payload-length headers without remaining envelope bytes.

The selectedL2.00642 opcode order tests4000 for row skip, then 8000
for pixel skip, otherwise consumes that word's literal count. Skip
counts retain the low14bits. A completed width advances one row.
All450 bug/lizard frame streams across the two installations fit the
selected word-run geometry and own-palette offset bounds.

Druid configurationL2.00644(16,4,0) reaches palette builderL2.00645.
The six-entry tableL2.00646 positively selects L2.00647 for mode4.
For memory-table flag L2.00648=0, mode4 builds palette rows1..16 with
each source component multiplied by row and truncated after division16,
then packs the runtime color masks. The normal branch of destination
LUT builderL2.00649 and blitterL2.00642 gives foreground weight
(level+1)/16 and destination weight(15-level)/16 for literal bits9..12.

The owner render keeps source RGB and approximates those factors using
RGBA before native packing. It uses the separately measured square
destinations and frame selectors. It omits child overlays and device
presentation. No screenshot or original game execution is a witness.

The table-mode initializer calls the positively identified KERNEL32
GlobalMemoryStatus import at cellL2.00650. It compares result structure+8
with 24000000 and sets flag L2.00648 to 1 when that unsigned word is below
the threshold, otherwise 0. This selector is a memory-status-dependent
table mode, not a display-format selector. The result word's interpretation
and actual runtime value are not required by the conditional arithmetic.

Evidence: evidence/measured/assets/{entries,frames}.tsv and
evidence/measured/sprite/{bodies,controls,inputs}.json plus the nine native listings.

**Confidence.** High for selected EN loader, word-run, table and
conditional full-table memory-mode arithmetic, and for complete frame fits in
the hashed EN/RU resource population. Medium for source-RGB owner
composition: packing, truncation and the live memory-table flag are not
reproduced. EN/RU resource equality is one shared-content dependency,
not a second native execution witness.

**Unknown.** Live memory-table flag, original device packing/presentation,
compact-table pixel output, child drawing and the indexed shop
frame pixel decoder. Authorized device observation or a complete
measured presentation configuration would settle pixel identity.

## First-town shop keeper and frame

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-069 | The ROM2 generic shop keeper uses 29 Pose2-3, 13 Yes and 12 No 76x176 movie BMPs at center (113,112); the native loaders skip Yes 1, Yes 13 and No 1. | High | ● active (branch candidate) | [EXP-2032](../experiments/EXP-2032-rom2-first-town-shop/) |
| R2-ASSET-070 | ROM2 ShopFrame.256 is a 1024-byte palette and one 316x303 byte-RLE frame; 1743 residual bytes, equal to its skip-command count, precede the trailer unread by the shop reader. | High / Unknown | ● active (branch candidate) | [EXP-2032](../experiments/EXP-2032-rom2-first-town-shop/) |

### R2-ASSET-069

`movies.res` `shopanim/Pose2-3` holds files 1..29, `Yes` 1..13 and `No`
1..12 in both locales; each is an uncompressed 24-bit BMP, 76x176 with a
positive height. `graphics.res` `interface/shopanim/ShopMain.bmp` is
288x288, 24-bit. The center draws ShopMain at (5,8) and every keeper
image at (113,112), page (169,8) and (277,112) inside the center at
(164,0).

Loader slot +0x78 loads resting file Pose2-3 1. Slot +0x80 fills the Yes
array with Pose2-3 1 at index 0 and Yes 2..12 at 1..11; slot +0x84 fills
the No array the same way from No 2..12. Slot +0x88 loads Pose2-3 file
counter+1. No selected loader names Yes 1, Yes 13 or No 1. EN and RU
populations, dimensions and loader formats are equal.

**Confidence.** High for these two archive populations and the selected
loader formats.

### R2-ASSET-070

EN and RU `graphics.res` `interface/shopframe.256` are the same 13798 bytes.
Bytes 0..1023 are a 256-entry four-byte palette. At 1024 one frame header
gives width 316, height 303 and dataSize 11015; commands occupy
1036..12050. R2-ENGINE-270 reads them to exactly 12051 after 303 rows: 651
literal commands carrying 8621 palette-index pixels and 1743 horizontal
skip commands covering 87127 cells, with no row-skip command. The final
DWORD at 13794 is `0x80000001`.

The 1743 bytes 12051..13793 start with another `0x80000001`. The loader
creates one frame pointer and the selected reader stops before them, so
they supply no frame and no pixel to the shop paint. Among the top-level
.res archives of each install (ten EN, eleven RU), only `graphics.res`
holds .256 keys: 1929 per locale, eight of them empty
(`cursors/{cast,defend,move,patrol}.256` and
`equipment/{f,m}fighter/primary/0{0,1}05002.256`). A walk of the 1921
non-empty entries by the envelope of R2-ASSET-008 (trailer bit 31 selects
the palette, low bits count frames) decodes every frame to its dataSize.
1916 entries end exactly at the trailer. Five single-frame entries carry residual bytes:
`interface/{myitem,shopitem,shopframe}.256` and
`projectiles/goblin/{arrow,arrowb}.256`. In each the residual length
equals the frame's skip-command count (20, 20, 1743, 8, 11) and begins
with a copy of the trailer.

**Confidence.** High for the layout, the decode stop and the census
counts. Unknown for the residual purpose; the equal counts are an
observation, not a decoded structure.

**Unknown.** What produced or reads the residual bytes; a consumer outside
the selected paint or the producing tool's contract would settle it.

## Kaarg room and square sounds

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-073 | ROM2 sfx.res holds 35 town_kaarg WAV keys per locale; Kaarg loaders find all they name except Kin1 and Kin2, and every found file is mono 16-bit 22050 Hz PCM, equal between locales. | High / Unknown | ● active (amended, branch candidate) | [EXP-2034](../experiments/EXP-2034-kaarg-room-schedules/) |

### R2-ASSET-073

EN `sfx.res` has 446 entries and RU 556; in each, 35 keys contain
`kaarg`: 19 directly under `town_kaarg/`, 10 under `town_kaarg/inn/` and 6 under
`town_kaarg/shop/`. The selected Kaarg square, inn and shop sound loaders
push 35 distinct `Town_kaarg` keys (R2-ENGINE-277, R2-ENGINE-279,
R2-ENGINE-280). 33 are found. `SFX\Town_kaarg\Inn\Kin1.wav` (inn slot
+0xa4) and `SFX\Town_kaarg\Shop\Kin2.wav` (shop slot +0xac) are absent
from both archives. The two archive keys the loaders do not name are
`Kdoor1` and `Kdoor2`, which the gate arms request (R2-ENGINE-236).

Every found key is RIFF WAVE format tag 1, one channel, 16 bits,
22050 Hz. Durations are data-chunk bytes over the byte rate, rounded to milliseconds:

| Keys | Milliseconds |
|---|---|
| `Kvox1`, `Kvox2`, `Kvox3`, `Kvox4` | 3665, 1556, 1469, 1570 |
| `Kbird1`..`Kbird4` | 625, 657, 1016, 1599 |
| `Kman1`, `Kenter1`, `Kenter2` | 4365, 811, 549 |
| `Ksteps1`, `Ksteps11`, `Ksteps2`, `Ksteps21`, `Ksteps3`, `Ksteps31` | 50, 335, 52, 333, 610, 908 |
| inn `Kdish1`..`Kdish4` | 2159, 701, 1712, 1962 |
| inn `Kman2`, `Kman3`, `Kvox5`..`Kvox8` | 849, 615, 3665, 1469, 1570, 1016 |
| shop `Kman4`, `Kotdel`, `Ktools1`..`Ktools4` | 780, 893, 1518, 376, 1402, 2229 |

`Kvox1`, inn `Kvox5` and `SFX\Town\Crowd.wav` have the same bytes. Among
the found keys pushed by the selected bodies, no other pair is byte-equal.
EN and RU payloads are equal for every pushed key.

**Confidence.** High for the archive populations, absences and WAV fields.
Unknown for the effect of loading an absent key.

**Amended.** R2-ENGINE-687 narrows the absent-key Unknown: the slot holds a
sound object with the key and no data, and each start's lazy load ends
without data when stream open `L2.03656` returns 0. That archive lookup
`L2.03657` returns null for an absent key was not read.

**Amended.** EN failed Kin1 and Kin2 lookups never reach playback. Neither key exists in either installed sfx.res. Entry can still play Kvox5. High for this extension. [EXP-2409 Q37](../experiments/EXP-2409-runs-2e/EXP-2409.md#q37) gives the conditions and remaining limits.

## Character generator resources and templates

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-075 | ROM2 graphics.res holds 114 interface/chrgen keys, equal EN and RU; the detail stats art main.res graphics/chrgen/leftup.bmp is localized; generator buttons reuse 7 Inn keys and 17 sfx chrgen keys are equal. | High | ● active (branch candidate) | [EXP-2035](../experiments/EXP-2035-rom2-chargen/) |
| R2-ASSET-076 | The ROM2 Start_MF, Start_FF, Start_MM and Start_FM Humans rows carry attributes 40/36/25/17, 37/39/21/25, 28/20/41/32, 19/23/30/42, school skill 1 at 20 and fighter armour or mage robe items. | High | ● active (branch candidate) | [EXP-2035](../experiments/EXP-2035-rom2-chargen/) |

### R2-ASSET-075

`graphics.res` `interface/chrgen/` holds 114 keys in both locales with
equal bytes: pre-create `mainarea` 640x480, `mask` 640x480 8-bit,
`cancell` 64x76, `okl` 80x76, `tablol` 312x84, `blind\sprites.16a`,
heroes `h{1..4}on` 64x244 and `h{1..4}sel`, `h1sel2`, `h2sel1`,
`h3sel4`, `h4sel3` 268x340, levels `level{0..2}{on,l,lon}` 48x72, 15
frames each of `torch1` and `torch2` 48x72; stats buttons `{p,m}{lon,loff,
nlon,nloff,disable}` 20x20; `fullstatsl` 160x242, `fullstatsr` 16x242,
`rollstatsl` 160x238, `rollstatsr` 16x238, `buttonsarea` 160x238,
`centerarea` 320x480; per class `column` 320x480, `mask` 320x480 8-bit
and five skills of `on`, `shine_off`, `shine_on`; `cube\sprites.16a` and
`loader\*`. `main.res` `graphics/chrgen/leftup.bmp` 160x238 differs
between EN and RU. The detail buttons use `interface/inn/button{1,2,3}
{on,off}` and `buttonsarea`, 7 keys. `sfx.res` holds 17 `chrgen` keys
(`+_-`, `char`, `fire`, `level1..3`, `ok`, ten `skill\*`), equal in both
locales, one channel, 16 bits, 22050 Hz.

Mask censuses (raw indexes, bounding boxes half-open): pre-create values
20, 40, 60 at the three level rectangles, 80, 100, 120, 140 inside the
hero columns, 160 (16,400)-(80,476), 180 (548,400)-(628,476), 200
(173,404)-(480,478). The fighter mask holds 255, 191, 152, 127, 102 in
five bands at x 83..225; the mage mask holds 255, 191, 152, 127, 102 and
24 stray pixels of 103, 138 and 153.

**Confidence.** High for the populations, dimensions, equality and
censuses.

### R2-ASSET-076

Humans rows 26..29 of the client data.bin (EN and RU `world.res`, equal
bytes) and of RU `world_srv.res` hold the four rows with identical values. Parameter n carries
title n+1; the first title names the entry and the last (`EquipItem`) the
ten strings.

| Row | Body/Reaction/Mind/Spirit | HealthMax | ManaMax | Speed/Rotation | Scan/Defence | typeID/face/gender | serverID | knownSpells |
|---|---|---|---|---|---|---|---|---|
| Start_MF | 40/36/25/17 | 50 | −1 | 19/19 | 6/7 | 3/32/0 | 10210 | −1 |
| Start_FF | 37/39/21/25 | 20 | −1 | 20/20 | 6/8 | 14/11/1 | 10211 | −1 |
| Start_MM | 28/20/41/32 | 30 | 70 | 16/16 | 6/4 | 24/15/0 | 10212 | 150994944 |
| Start_FM | 19/23/30/42 | 30 | 70 | 17/17 | 6/5 | 24/6/1 | 10213 | 150994944 |

All four store Skill.General 0, school skill 1 (Blade or Fire) 20 and −1
for school skills 2..5. Start_FF stores AttackChargeTime 20 and
AttackRelaxTime 5; the mage rows DyingTime 12; other timing fields −1.
Fighter items: Iron Long Sword, Iron Plate Cuirass, Iron Plate Boots, Iron
Plate Bracers, Iron Scale Gauntlets, Hard Leather Mail. Mage items: Wood
Staff with castSpell Fire_Arrow:1, Uncommon Robe, Uncommon Cloak. Loader
`R2.0088` compares the requested name with each Humans row name
(R2-ENGINE-126 names the rows).

**Confidence.** High for the stored rows in the three payloads.

## Tip texts and popup art

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-080 | ROM2 ships tip text only as twelve sections #tips1..#tips12 of main.res text/town.txt, once each in EN and RU; no other archive entry, map, library or executable in either root holds a #tips key or a tips= value. | High | ● active (branch candidate) | [EXP-2037](../experiments/EXP-2037-rom2-tips/) |
| R2-ASSET-081 | ROM2 tip popups draw graphics.res interface/lm.256 frames 9..17 (48x32 and 32x32), interface/radiob.256 frames 4 and 5 (16x16) and the font2 8x10 font of 224 glyphs; the bytes are equal in EN and RU. | High | ● active (branch candidate, amended) | [EXP-2037](../experiments/EXP-2037-rom2-tips/), [EXP-2091](../experiments/EXP-2091-rom2-shop/) |

### R2-ASSET-080

The census reads every entry of every `.res` archive and every `.alm`,
`.dll` and `.exe` file under both roots as raw bytes and searches
`#tips` with optional digits and `tips=`, ignoring case. Mission and quest
texts are uncompressed `main.res` entries (`text/mission<N>.txt`,
`text/quest.txt`) and are inside that population.

| File | Entry | Keys |
|---|---|---|
| EN and RU `main.res` | `text/town.txt` | `#tips1`..`#tips12`, each once |
| EN and RU `allods2.exe`, RU `a2server.exe` | | the strings `#tips` and `tips=` |

Section lengths in bytes, from the key end plus two to the next `#`, after
CharToOemA with an assumed code page (EN 1252 to 437, RU 1251 to 866):

| Key | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| EN | 313 | 398 | 173 | 239 | 329 | 374 | 281 | 89 | 119 | 62 | 207 | 259 |
| RU | 284 | 335 | 150 | 183 | 389 | 396 | 321 | 94 | 92 | 70 | 205 | 281 |

Every section is one paragraph except RU `#tips12`, which has two.
R2-ENGINE-307 gives the code site of each key.

**Confidence.** High for the population searched. A text loaded from a
file outside the two roots, or a compressed payload, is outside it.

### R2-ASSET-081

`graphics.res` `interface/lm.256` holds 18 frames. The tip overlay
(R2-ENGINE-313) uses frames 9 (48x32 fill), 10, 12, 15 and 17 (32x32
corners), 11 and 16 (48x32 top and bottom edges), and 13 and 14 (32x32
left and right edges). `interface/radiob.256` frames 4 and 5 are 16x16.
`graphics\font2\font2.16` holds 224 frames of 8x10 pixels in 4-bit runs
(decoder EN `L2.01189`: control 0x40 skips rows, 0x80 skips pixels, any
other byte N copies N bytes of two pixels, low nibble first, ending at a
zero high nibble) followed by 32 bytes. `font2.dat` holds 224 dword
advances; entry 0x20 is 6 (labelled space here; corrected under Amended). Frame sizes, opaque counts and SHA-256
hashes are equal in EN and RU.

**Confidence.** High for the frame headers, the decoder rule and the
equality.

**Amended.** R2-ASSET-182 corrects the space label: the draw indexes
`font2.dat` by the mapped code minus 0x20, so entry 0x20 is '@'
(advance 6) and the space is entry 0 (advance 0), High. That the drawn
space width also adds half an image width through an unread vtable
+0x24 is Medium.

## Music archive and map music areas

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-083 | ROM2 EN and RU music.res are identical: 21 PCM keys b00..b16, chrgen, credit, map and menu, all stereo 22050 Hz 16-bit; Music.ini lists 17 titles; no game image holds music.ini or melody in ASCII. | High | ✔ promoted (branch candidate) | [EXP-2040](../experiments/EXP-2040-rom2-music/) |
| R2-ASSET-084 | ROM2 ALM type 12 holds music areas of seven int32 (x, y, radius in tiles, four themes, -1 for none); all 46 campaign maps per root carry a default record and 2..33 areas; themes are 0..16. | High | ✔ promoted (branch candidate) | [EXP-2040](../experiments/EXP-2040-rom2-music/) |

### R2-ASSET-083

EN `music.res` and RU `MUSIC.RES` are 140067844 bytes with equal SHA-256.
Each holds 21 file nodes at the root, in this order:

| Key | Bytes | Seconds | Key | Bytes | Seconds |
|---|---:|---:|---|---:|---:|
| b00.wav | 7688332 | 87.169 | b11.wav | 4619292 | 52.372 |
| b01.wav | 6920696 | 78.465 | b12.wav | 9261044 | 105.000 |
| b02.wav | 8564176 | 97.099 | b13.wav | 12170708 | 137.989 |
| b03.wav | 6669132 | 75.613 | b14.wav | 4467500 | 50.651 |
| b04.wav | 8899164 | 100.897 | b15.wav | 7404536 | 83.951 |
| b05.wav | 6655172 | 75.455 | b16.wav | 6050536 | 68.600 |
| b06.wav | 8874020 | 100.612 | chrgen.wav | 4565508 | 51.763 |
| b07.wav | 7371544 | 83.577 | credit.wav | 7835180 | 88.834 |
| b08.wav | 5924884 | 67.175 | map.wav | 3437504 | 38.973 |
| b09.wav | 4810760 | 54.543 | menu.wav | 3528496 | 40.005 |
| b10.wav | 4348964 | 49.307 | | | |

Every entry is a RIFF WAVE whose RIFF size equals the entry size minus 8,
with a 16-byte fmt chunk (format 1, 2 channels, 22050 Hz, 88200 bytes per
second, block align 4, 16 bits) and one data chunk of the entry size
minus 44 bytes.

Root `Music.ini` (399 bytes, equal in EN and RU) has one section
`[Global]` with `Count=17` and `Melody1`..`Melody17`. Each `MelodyN`
value has the length and SHA-256 of the EN `main.res` `text/tunes.txt`
name of `b(N-1).wav`. `text/tunes.txt` holds 21 `key=name` lines, one per
archive key, except that it names `credits.wav` for the archive key
`credit.wav`; the RU file has the same keys with other names.

A raw ASCII census of every file in both roots and every `.res` entry,
ignoring case, finds `music.ini` only in `ROM2 Map Editor.exe` and the
GOG installer files `goggame-galaxyFileList.ini` and `goglog.ini`, and
the token `melody` only in `Music.ini` and `ROM2 Map Editor.exe`. No game
image (`allods2.exe`, `Scenario.dll`, RU `a2server.exe`) contains either
string. A profile read of the `MelodyN` keys would need the token
`melody`, in full or composed from parts; its absence is the evidence
against a reader that builds the file name at run time. The map editor's
Help describes map music areas with up to four themes and a radius.

**Confidence.** High for the archive, header and file measurements and
for the ASCII census. UTF-16 strings and a key name composed entirely
from other parts are outside the census.

### R2-ASSET-084

Type 12 (R2-ASSET-023 gives its extent) is one 28-byte head record then
`meta[+0x40]` area records of the same shape:

| Offset | Type | Field |
|---:|---|---|
| 0x00 | i32 | x, tiles |
| 0x04 | i32 | y, tiles |
| 0x08 | i32 | radius, tiles |
| 0x0c..0x18 | 4 × i32 | themes 0..3: index into the mission list `B00`..`B16`, -1 for none |

The field meanings come from the loader and area select of
R2-ENGINE-336. The population is 142 maps: 46 `scenario.res` maps and
13 (EN) or 37 (RU) root `.alm` files, versions 1300 and 1600, parsed
with record 0 consuming 660 bytes.

| Population | Head | Areas |
|---|---|---|
| 46 campaign maps per root | (0,0,0) with 1..4 themes at least 0 (EN: 1, 7, 23 and 15 maps) | 470 per root, 2..33 per map; 10 have all themes -1 |
| EN `CROSS2.ALM`, `SHALLOW.ALM` | (0,0,0), themes -1 | 9, 7 |
| RU `CROSS2.ALM`, `Road.alm`, `shallow.alm`, `wsdesert.alm`, `wsenigma.alm`, `wsruined.alm` | (0,0,0), themes -1 | 9, 8, 7, 24, 6, 4 |
| other root maps (11 EN, 31 RU) | (0,0,0), themes -1 | 0 |

The campaign records are equal in EN and RU. Area radii are 4..25 (EN)
and 3..25 (RU). Every theme value 0..16 occurs; no value lies outside
-1..16. Root maps admit no head record, so until the hero first enters
an area their music follows the list order; campaign maps admit the head,
so their mission music is always a theme of an area or of the head
(R2-ENGINE-336).

**Confidence.** High for the record shape over the 142 maps and for the
field meanings, which the loader and area select read.

## Automatic-casting text

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-085 | EN/RU main.res dialogs.txt lines 171..173 name Minimum/Average/Maximum and Минимальный/Средний/Максимальный; RU options request those indices for control 0x8d. The main.txt autohealing labels are a separate population. | High / Medium | ✔ promoted (branch candidate) | [EXP-2042](../experiments/EXP-2042-rom2-autocast/) |

### R2-ASSET-085

The selected `main.res:text/dialogs.txt` nodes have label at physical line
170 (`AutoCast mode:` / `Автокастинг:`), followed by lines 171..173:
Minimum / Average / Maximum; Минимальный / Средний / Максимальный.
Lines 167..169 are Own / Allies / Neutral and Своих персонажей /
Союзников / Нейтральных. Indices are zero-based physical source lines.
Input and selected-node hashes are in the experiment evidence.

RU options request native table indices `0xab`, `0xac`, `0xad` for
control `0x8d` and apply indices 0/1/2 to masks 8/24/56. The table-loader
binding of object `L2.01500` to dialogs.txt was not read. A matching label
sequence and the explicit indices support the pairing, at Medium.

Both roots' `text/main.txt` lines 218..220 instead say Autohealing off /
Occasional autohealing on / Frequent autohealing on and Режим автолечения
выкл. / Режим автолечения редко / Режим автолечения часто. No control
binding for those main.txt lines was established. They are not the label
evidence for the three masks.

**Acquisition support.** The [clause table](../experiments/EXP-2042-rom2-autocast/evidence/support-other.tsv)
records first main.txt labels in navigation run 8 (run-end minimum 40),
options indices/masks by run 10 (55), and the selected dialogs.txt nodes in
generation (121). EN stored-source High and RU-view/native-binding Medium
remain; rendered glyphs remain Unknown. Late reproduction supplies no High
rationale.

**Confidence.** High for EN ASCII stored labels and source indices.
Medium for RU labels viewed with CP1251 and for the options-to-source
binding. The short-label population is two selected nodes per root,
not every installed text source.

**Unknown.** Native RU conversion/glyph identity, table-loader binding and
EN options construction. Read the loader and glyph conversion or observe
the original options dialog; a CP1251 viewing transform alone does not
prove native display encoding.

## Automatic-casting options and feedback pools

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-088 | RU options label access uses the dialogs pool, while selected key feedback uses the patch/patch.txt pool at indices 115..117; the actual feedback text was not read. | High / Medium / Unknown | ✔ promoted (branch candidate) | [EXP-2044](../experiments/EXP-2044-rom2-autocast-scope/) |

### R2-ASSET-088

RU selected loader sequence pushes the dialogs path at L2.01547 and
loads receiver L2.01500 through L2.01548. The acquired .data ASCII-string
pass identifies that path as main/text/dialogs.txt. Options construction uses
that receiver with indices 167..174 for target choices, levels and a combo
caption/tooltip argument. R2-ASSET-085 supplies the short EN/RU source labels;
new source row 174 is also measured, without asserting its visible role.

The same selected loader pushes L2.01549 to receiver L2.01550.
The bounded NUL-terminated string read at that address gives patch/patch.txt.
Accessor L2.01551 adds the argument to the pool's base index. The selected key
arm uses receiver L2.01550 with indices 0x73..0x75, not the main.txt pool.
No patch archive node or patch text file was acquired.

**Confidence.** High for local receiver/path operands, the explicit patch
path string and requested indices. Medium for complete source-to-native-label
binding and caption/tooltip role; live pool mutation and encoding are not
closed. Unknown for actual patch feedback text and rendered glyphs.

**Unknown.** Patch source values, runtime text conversion and display.
Acquire the named patch text population or inspect an owner screenshot after
the named cycle input. The unrelated main.txt autohealing labels cannot be
substituted as this feedback evidence.

## Shared inn lower-right literal resources

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-089 | Selected EN/RU shared loader chains bind HumanBackL.bmp and TextBackL.bmp to the two globals used by the druid inn lower-right crop; allocation and delivered pixels remain Unknown. | High / Unknown | ● active (branch candidate) | [EXP-2045](../experiments/EXP-2045-rom2-druid-town-remainder/) |

### R2-ASSET-089

The selected EN loader pushes `graphics\interface\HumanBackL.bmp`
at `L2.01601`, calls constructor `L2.00573` at `L2.01602`, and stores
its result at global `L2.00747` at `L2.01603`. The second chain pushes
`graphics\interface\TextBackL.bmp` at `L2.01604`, calls the same
constructor at `L2.01605`, and stores at `L2.00748` at `L2.01606`.
The allocation-null arms store zero instead.

RU pushes the same two literal keys at `L2.01607` and `L2.01608`, calls
`L2.01609` at `L2.01610` and `L2.01611`, and stores at globals `L2.01612`
and `L2.01613` at `L2.01614` and `L2.01615`. R2-ENGINE-368 maps the first
global to nonzero child+0x70 and the second to zero, with the same crop.

The four strings are in `.data`, at EN `L2.01616` / `L2.01617` and RU
`L2.01618` / `L2.01619`. A bounded 128-byte file window at each address
finds the NUL-terminated ASCII key. The first pair of window SHA256 hashes
agrees between locales, as does the second pair; this is not an archive
payload or whole-image equality claim.

Evidence: `evidence/measured/g2/` call-minus-8/11/16 listings preserve all
failed selection attempts and the constructor/store operands.
`evidence/measured/g3/strings.tsv` holds the literal keys and bounded
window hashes. The G2 selector rejected `.data` and emitted no strings.
G3 uses committed G1 section metadata and prior full-file identities,
opens each native file for exactly one 128-byte seek/read, and checks size.
It does not establish an independent current whole-file identity.

**Confidence.** High for the selected key pushes, result/store chains and
bounded literal contents. Unknown for allocation, later replacement and
delivered pixels. The leading partial instruction in some retained
attempts supports no fact; the named push/call/store sequence is decoded.

**Unknown.** Constructor failure, later global replacement, actual archive
payload selection and live crop appearance. Trace these bounded dependencies
or have the owner toggle the inn panel and observe its lower-right crop.

## Generator presentation

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-090 | ROM2 graphics.res has 24 interface BMP keys per locale matching basename button/buttonsarea/panel; their EN/RU pairs agree, with 160x238 panels and Inn or four-button shop image sets. | High | ● active (branch candidate) | [EXP-2048](../experiments/EXP-2048-rom2-generator-look/) |

### R2-ASSET-090

The full graphics.res registry is traversed in each locale. Reduction selects interface/ entries whose basename contains button, buttonsarea or panel; all 24 hits per locale are BMPs and every selected header was read. EN/RU payload SHA-256 agrees for every pair. The header safety cap48 is not reached.

Panels interface/chrgen/buttonsarea.bmp and interface/inn/buttonsarea.bmp are 160x238. Inn button{1,2,3}{on,off}.bmp are 140x46; lbutton/rbutton{on,off}.bmp are 32x28. The generic interface/shopbutton{1..4}.bmp, interface/shop_druid/shopbutton{1..4}.bmp and interface/shop_kaarg/shopbutton{1..4}.bmp use 120x52 for 1/4 and 140x46 for 2/3. All measured BMPs are 24bpp.

R2-ENGINE-286 and R2-ENGINE-246 bind three generator/selected inn slots; R2-ENGINE-249 binds four selected generic shop slots. R2-ENGINE-387 proves native generator captions are drawn separately. No absence of additional words in art is asserted.

**Confidence.** High for the exact filtered registry population, headers and equality. The RES traversal validates registry ownership and extents; unnamed filtered hits are retained. No function-discovery instrument is involved. The reduction excludes names without the three substrings and resources outside graphics.res:interface/, so it cannot exclude other command panels.

**Unknown.** Other panel names and archive roots, all town/menu consumers, druid/Kaarg command-slot binding and shop caption font/ink. A loader-key census and native caption painters would settle them.

## Global map resources

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-093 | ROM2 global-map art is GMap.bmp, Umoir.bmp and text/globalmap.txt in main.res and 17 global.map/ members in graphics.res; PathMap.bmp (EN, RU) and UmoirPath.bmp (EN) are 640x480 8-bit images with 100 and 81 index-2 pixels. | High / Medium | ● active (amended) | [EXP-2054](../experiments/EXP-2054-rom2-global-map/) |
| R2-ASSET-109 | ROM2 graphics.res `global.map/cross/sprites.16a` is 6690 bytes at offset 25578479, byte-equal in EN and RU, with 13 frames and its own palette. | High | ● active | [EXP-2058](../experiments/EXP-2058-rom2-map-presentation/RESULTS.md) |

### R2-ASSET-093

`main.res` (RU registry, EN offsets from the same reader):
`graphics/global.map/gmap.bmp` 921654 bytes in both roots,
`graphics/global.map/umoir.bmp` 921656 EN and 921654 RU, and
`text/globalmap.txt` 5179 bytes EN (184 CRLF rows, SHA256
`32e720979da07860fdc570436d0900c839de20b98ebe8e654a109586fc6baa21`) and
5403 RU (185 rows, the last empty, SHA256
`5a39b88acd42878875eddb73998ee8c1792a474ac64b8880e55cd8fab5294fdc`).

`graphics.res` lists 17 `global.map/` members at equal offsets and sizes
in both roots: ballmap, flag, hero, pathmap, umoirpath, scroll01..03 and
scrollp1..3 (`.bmp`), and cross, flag, flag1, flagonmap, missionflag and
yourflag (`sprites.16a`). `flag.bmp` has no path in the read string block of
the map (R2-ENGINE-429).

| Member | Size | Header | Index 0..3 pixels | SHA256 |
|---|---|---|---|---|
| `pathmap.bmp` (EN, RU) | 307272 | 640x480, 8 bit | 304548, 2552, 100, 0 | `d6f4f1a3c590fd6e66a11f8d74b32eaa072dd2241f16de2e53e89f298096e988` |
| `umoirpath.bmp` (EN) | 308278 | 640x480, 8 bit | 304042, 3077, 81, 0 | `c2b9357a647c36bcd253b70b7e609d2baca2e6c9e2db2ba5e95660bf789d2b86` |

The node coordinates are `out/code/nodes.tsv`.

**Confidence.** High for the RU registry listings, the path images and
the text files read by the final plan. Medium for the EN registry
listing, a navigation receipt (`evidence/navigation/nav2-registry.tsv`);
the EN members read at its offsets have the sizes it lists. Medium for
the backgrounds: their 640x480 24-bit headers
(EN SHA256 `4d4533eafc1772e4a1f84b54f3ced0ed9fb0342d3d85db8e937a58865f3ebb58`
GMap, `f80aaaa994886ae5fddd27b16b6caa93efdba229840ca17fadf22180b4db7c4e`
Umoir) are a navigation receipt (`evidence/navigation/nav3-members.tsv`).

**Unknown.** RU UmoirPath.bmp and the backgrounds' RU bytes; the .16a frame
counts.

**Amended.** R2-ASSET-109 gives Cross's frame count and its EN/RU byte
equality; the other five .16a frame counts stay Unknown.

**Evidence.** [EXP-2054](../experiments/EXP-2054-rom2-global-map/)

### R2-ASSET-109

The member is read at the registry offset and size R2-ASSET-093 lists, in
both roots. Its SHA256 is
`62d40f76601af4952822627cd776d0d6224050ba2e6a5818dc2542644aa005ab` in EN
and RU. Its last dword holds the frame count in the low 31 bits, 13, and
the own-palette flag in the top bit, set (the trailer R2-ASSET-008
describes and loader `L2.00643` reads, R2-ASSET-066). The map draws Cross with frames 0..12 during a travel and
holds frame 12 (R2-ENGINE-464).

**Confidence.** High for the size, hash and trailer values in both roots.

**Unknown.** The palette's colours and the frames' sizes.

**Evidence.** [EXP-2058](../experiments/EXP-2058-rom2-map-presentation/RESULTS.md)

## Main menu and save page resources

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-097 | ROM2 main.res MenuMask.bmp is a byte-equal 640x480 8-bit image in EN and RU whose values 128..240 in steps of 16 mark eight button regions (screen position Medium); the menu also loads menu_.bmp, button, text and sprite pictures. | High / Medium | ● active | [EXP-2055](../experiments/EXP-2055-rom2-menu-load/) |
| R2-ASSET-098 | ROM2 dialogs.txt holds 176 rows in EN and RU with the menu, load and save page texts at the same rows; patch.txt holds 119 EN and 214 RU rows, with the delete confirmation at rows 50 and 51 and the web list at rows 102 and 103. | High / Medium | ● active | [EXP-2055](../experiments/EXP-2055-rom2-menu-load/) |

### R2-ASSET-097

The menu art body EN `L2.01993` loads
`main\graphics\MainMenu\MenuMask.bmp`, `menu_.bmp`,
`graphics\interface\sprites.16a` and, for eight buttons,
`button%d.bmp` (normal), `button%dp.bmp` (pressed) and `text%d.bmp`.
main.res `graphics/mainmenu/menumask.bmp` is 308280 bytes in both
roots with SHA256
`c0fba12987dfca80f5406fe41129e556ee853cb1851eacf848cb29720af8700e`
(`out/code/members.tsv`). Its value regions (pixel count summary
`bbox8`, top-origin x0,y0-x1,y1):

| value | button | box |
|---:|---:|---|
| 128 | 0 | 203,49-303,136 |
| 144 | 1 | 123,153-231,220 |
| 160 | 2 | 124,250-220,331 |
| 176 | 3 | 207,340-310,427 |
| 192 | 4 | 343,54-427,142 |
| 208 | 5 | 424,150-501,227 |
| 224 | 6 | 411,258-508,339 |
| 240 | 7 | 337,345-417,422 |

Value 0 fills the rest. Values 16..30 form small regions that the
mouse rule maps to no button (R2-ENGINE-436).

**Confidence.** High for the paths, the hash, the size and the value
boxes as top-origin pixel counts. Medium for the box position on screen:
the loader's row order and the base constructor EN `L2.01470` are
unread, and the hit test reads the surface at x + 640*y.

**Unknown.** The button pictures' content and size were not read.

**Evidence.** [EXP-2055](../experiments/EXP-2055-rom2-menu-load/)

### R2-ASSET-098

main.res `text/dialogs.txt` is 3117 bytes EN and 3248 bytes RU, 176
rows each, every row ending in CRLF (`out/code/members.tsv` counts the
empty piece after the last CRLF as a 177th). The screens use rows 0 and 1
(Ok, Cancel), 24..28 (load page texts and the Empty Slot), 29..33
(save page texts), 34, 35, 37, 40 and 77 (in-game menu buttons), 144,
151, 153 (View Cutscenes), 157 and 158 (Delete and its tip). patch.res
`patch.txt` is 2786 bytes EN with 119 rows and 7521 bytes RU with 214
rows, counted the same way. EN rows 50 and 51 are the two halves of the
delete confirmation around the label; EN rows 102 and 103 are the web
list's status text and its address prompt. The row texts are not
quoted.

**Confidence.** High for the row counts, sizes and EN roles. Medium for
the RU roles: they rest on the same indices in RU bodies equal to EN.

**Unknown.** What the RU-only patch.txt rows 119..213 hold.

**Evidence.** [EXP-2055](../experiments/EXP-2055-rom2-menu-load/)

## Spell presentation resources

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-101 | ROM2 graphics.res projectiles.reg is byte-equal in EN and RU and defines 31 effect types by ID, File, Phases and draw flags; the 29 projectile .16a sprites are equal between roots and five of them no type names. | High | ● active | [EXP-2056](../experiments/EXP-2056-rom2-spell-presentation/) |
| R2-ASSET-102 | ROM2 sfx.reg is byte-equal in EN and RU; it names magic sounds at Sfx90 and at 30 slots from Sfx508 to Sfx566, and the 33 magic WAV keys are equal mono 16-bit 22050 Hz PCM in both roots. | High | ● active | [EXP-2056](../experiments/EXP-2056-rom2-spell-presentation/) |
| R2-ASSET-103 | ROM2 main.res spell.txt holds 29 spell names in spell-row order and spells.txt holds 24 hover entries whose spellbook-slot order is Medium (the names are not committed); both have the same line counts in EN and RU and differ in text bytes. | High / Medium | ● active (amended) | [EXP-2056](../experiments/EXP-2056-rom2-spell-presentation/) |

### R2-ASSET-101

`graphics.res` node `projectiles/projectiles.reg` is 9584 bytes with SHA256
`97dc39049a41b3709b0d1e199e3565ac2c6962a6bd1ce8af9316e6a159dd187a` in both
roots. It is an inline REG store (R2-ASSET-006): `Global/Count` = 31 and
sections `Projectile0`..`Projectile30`. The native loader (EN `L2.02132`,
RU in `L2.02133+0x800`) reads `File` and `A16`, then `ID` (default -1),
`Phases` (-1), `RotationPhases` (16), `Width` (64), `Height` (64), `Palette`,
`Homing`, `Flip` and `SFX` (0 each) into a 0x3c-byte type object and adds it
to the type map (EN `L2.02134`, RU `L2.02135`) under `ID`.

| ID | File | Phases | Size | RotationPhases | Homing | Flip |
|---:|---|---:|---|---:|---:|---:|
| 1, 2, 3 | archer, xbowman, orc `arrow` | 1 | 64x64 | 16 | 0 | 0 |
| 4 | goblin `arrow` | 1 | 64x64 | 1 | 0 | 0 |
| 5, 6, 7 | catap1, catap2, catap2 `sprites` | 1 | 64x64 | 16 | 0 | 0 |
| 8 | steam | 9 | 64x96 | 1 | 0 | 0 |
| 10 | firebolt | 4 | 64x64 | 16 | 1 | 1 |
| 12 | fireball | 4 | 128x128 | 16 | 0 | 1 |
| 13 | fireexpl | 11 | 128x128 | 1 | 0 | 0 |
| 15 | firewall | 11 | 128x128 | 1 | 0 | 0 |
| 16, 24, 34, 46 | p_fire, p_water, p_air, p_earth | 6 | 12x12 | 1 | 1 | 0 |
| 18 | icemissile | 6 | 16x16 | 1 | 1 | 0 |
| 20 | poison_d | 8 | 12x12 | 1 | 0 | 0 |
| 21 | poison | 15 | 64x64 | 1 | 0 | 0 |
| 23 | Meteor | 9 | 64x64 | 1 | 0 | 0 |
| 27 | acid | 9 | 64x96 | 1 | 0 | 0 |
| 28 | lightnin | 5 | 16x16 | 1 | 1 | 0 |
| 30 | chain | 35 | 16x16 | 1 | 1 | 0 |
| 40 | meteorit | 4 | 64x64 | 16 | 1 | 1 |
| 43 | wall | 1 | 32x64 | 1 | 0 | 0 |
| 48, 62, 64 | bless, shield, Curse | 5 | 12x12 | 1 | 1 | 0 |
| 54 | teleport | 21 | 96x96 | 1 | 0 | 0 |
| 56 | healing | 7 | 16x16 | 1 | 1 | 0 |
| 60 | Drain | 9 | 12x12 | 1 | 1 | 0 |

Every type from ID 8 up sets `Palette` 1 and `A16` 1; `SFX` is 1 for every
type from ID 8 up except 23 (Meteor). The `File` value is joined under
`graphics\projectiles\` with `.16a` when `A16` is set, else `.256` and
`b.256`.

`graphics.res` has 46 `projectiles/` keys in each root. The 29 `.16a`
sprites read (R2-ASSET-007 envelope) all set the palette bit and are
byte-equal between roots. Types 10, 12 and 40 (RotationPhases 16 with Flip)
have 36 frames, Phases 4 times nine directions. Every other named `.16a`
has Phases frames, except `healing` with 8 frames for Phases 7. Five `.16a`
sprites no type names: `diamonddust` (5 frames, 32x32), `freeze` (15,
64x64), `smallxpl` (11, 64x64), `smoke0` (6, 12x12) and `smoke1` (6, 24x24).

**Confidence.** High for the registry values, defaults, keys, frame counts
and root equality.

**Unknown.** Whether the executable names `diamonddust`, `freeze` or
`smallxpl` outside this registry; no executable string census was made.

**Evidence.** [EXP-2056](../experiments/EXP-2056-rom2-spell-presentation/)

### R2-ASSET-102

`sfx.res` node `sfx.reg` is 9864 bytes with SHA256
`ee0ecdc9bfc118e74ba79d446d3ee63661a0240e8ed9d2405e6ea0aaa8da2b06` in both
roots. `Global/SfxCount` is 660; the `Sfx` section holds 200 `Sfx<N>`
string entries, each a path under `sfx.res` without the `.wav` suffix. The
31 entries under `magic\` are:

| N | Key | N | Key | N | Key |
|---:|---|---:|---|---:|---|
| 90 | firewall | 528 | lightning | 548 | bless |
| 508 | ex-water | 530 | spray | 550 | haste |
| 510 | arrow | 532 | invisib | 552 | spirit |
| 512 | fireball | 534 | plight | 554 | teleport |
| 513 | explosion | 536 | darkness | 556 | heal |
| 516 | pfire | 538 | light | 558 | summon |
| 518 | icemissile | 540 | dust | 560 | drain |
| 520 | poison | 542 | wall | 562 | pfield |
| 523 | blizzard | 544 | stone | 564 | curse |
| 524 | pwater | 546 | pearth | 566 | slow |
| 526 | acid | | | | |

Between 508 and 566 the even slots 514 and 522 and every odd slot except
513 and 523 are absent. `sfx.res` holds 33 `magic/` WAV keys per root; no
`sfx.reg` entry names `freeze` or `sacrifice`. Every one is RIFF WAVE format
tag 1, one channel, 16 bits, 22050 Hz, byte-equal between roots. Durations
in milliseconds (data bytes over byte rate): acid 1892, arrow 505, bless
1949, blizzard 485, curse 1147, darkness 1738, drain 1403, dust 791,
ex-water 1799, explosion 856, fireball 888, firewall 1623, freeze 2559,
haste 946, heal 2093, icemissile 621, invisib 1614, light 1425, lightning
942, pearth 1065, pfield 1413, pfire 1025, plight 1100, poison 2552, pwater
696, sacrifice 1973, slow 1102, spirit 1929, spray 1384, stone 526, summon
516, teleport 1071, wall 881.

**Confidence.** High for the registry entries, the archive population, the
WAVE fields and root equality.

**Evidence.** [EXP-2056](../experiments/EXP-2056-rom2-spell-presentation/)

### R2-ASSET-103

`main.res` `text/spell.txt` splits on CRLF into 30 lines in both roots:
lines 0..28 are nonempty and line 29 is empty. EN line i names the client
`data.bin` Spells row i+1 for 26 of the 29 rows; line 1 reads `Fireball`
where row 2 is `Fire Ball`, line 15 reads `Stone Missile` where row 16 is
`Diamond Dust`, and line 21 reads `Animate Dead` where row 22 is `Control
Spirit`. RU line lengths differ from EN.

`text/spells.txt` splits into 25 lines in both roots: lines 0..23 are
nonempty and line 24 is empty. Each EN line is a spell name with a
parenthesized kind, a `#`, and a description. EN line order: Fire Arrow,
Fireball, Wall of Fire, Protection from Fire, Heal, Bless, Haste, Drain
Life, Protection from Air, Invisibility, Prismatic Spray, Lightning, Ice
Missile, Poison Cloud, Blizzard, Protection from Water, Summon, Animated
Dead, Teleport, Shield, Protection from Earth, Stone Curse, Wall of Earth,
Stone Missile. No line names Acid Stream, Darkness, Light, Curse or Slow.

`text/main.txt` EN lines used by spell text: 90 `of`, 92 `casts`, 91 and
93 empty, 117 `Mana cost`, 118 `Damage`, 123 `Range`, 124 `Duration`, 182
`Speed`, 183 `Resistance`, 184 `Sight`, 185 `Maximum Damage Probability`,
186 `rays`, 187 `Minimum Damage Probability`, 192 `Spells: `. RU lines 91
and 93 are also empty.

**Confidence.** High for line counts, empty lines, lengths, hashes and the
EN `spell.txt` and `main.txt` labels in the committed evidence. Medium for
the `spells.txt` line shape and name order, which were read from a
navigation pass whose text stays outside the repository. R2-ENGINE-444
supplies a slot table whose values fit that order; that fit is
consistency, not an independent read, so the join of hover lines to spell
rows is Medium.

**Unknown.** The 24 `spells.txt` names as a committed list, and the
consumer EN `L2.02136` of the 'A' key handler.

**Amended.** R2-ASSET-177 commits six `spells.txt` lines (slots 3, 5, 8, 15,
19 and 20) and joins them to spell rows by equal names in both roots; the
other 18 lines stay uncommitted.

**Evidence.** [EXP-2056](../experiments/EXP-2056-rom2-spell-presentation/)

## Spell rows 5, 16, 18 and 25 and the Summon units

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-107 | ROM2 client Spells rows 5 and 16 equal row 1 except Sphere (2, 4); row 18's Effects string opens with a quote before absorbtion; Units rows 109..123 hold Squirrel, Foot_Animated and Turtle, bare and .2 to .5. | High | ● active | [EXP-2057](../experiments/EXP-2057-rom2-spell-rules/RESULTS.md) |

### R2-ASSET-107

The client `data/data.bin` inside `world.res` (RU read in full; the EN and RU
world.res and data.bin hashes are equal, R2-ENGINE-395) holds 34 Spells rows
and 241 Units rows through the grammar of R2-ASSET-029. Parameter n carries
title n+1.

| Row | Name | Cost | Sphere | Target | Delivery | Max Range | Effect Speed | Distribution | damage | Defensive | Effects |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Fire Arrow | 3 | 1 | 1 | 2 | 7 | 200 | 1 | 5..10 | -1 | empty |
| 5 | Ice Missile | 3 | 2 | 1 | 2 | 7 | 200 | 1 | 5..10 | -1 | empty |
| 16 | Diamond Dust | 3 | 4 | 1 | 2 | 7 | 200 | 1 | 5..10 | -1 | empty |
| 18 | Stone Curse | 40 | 4 | 1 | 1 | 5 | 0 | 1 | -1..-1 | -1 | two pieces |
| 25 | Summon | 100 | 5 | 2 | 1 | 0 | 0 | 1 | -1..-1 | -1 | empty |

Rows 1, 5 and 16 agree in all 22 stored values except Sphere. Row 18's Effects
string has two comma pieces: the first opens with byte 0x22 (a quote), key
`"absorbtion`, value `+5:duration 8`; the second is key `defence`, value
`-20:duration 8` followed by a closing quote. Row 18 Spell Duration is 10 and
Apply on Unit Method 2.

Units rows 109..113 are Squirrel, Squirrel.2 .. Squirrel.5; 114..118
Foot_Animated and .2 .. .5; 119..123 Turtle and .2 .. .5. Units titles 49..54
are Spell 1, Probability 1, Spell 2, Probability 2, Spell 3, Probability 3.

**Confidence.** High: the committed derived rows reproduce byte for byte, and
the archive and table grammar leave zero residue.

## Weapons attack fields

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-111 | ROM2 client Weapons rows (27) give attackType 1 for swords and the dagger, 2 axes, 3 clubs, maces, hammers, staves and BareHands, 4 pole arms, 5 bows and the crossbow; range is 4 to 6 for bows, crossbow and staves, -1 for melee. | High / Medium | ● active | [EXP-2060](../experiments/EXP-2060-rom2-physical-combat/) |

### R2-ASSET-111

The client `data/data.bin` inside `world.res` (RU read; the EN and RU
world.res and data.bin hashes are equal, `out/inputs.tsv` of the experiment;
R2-ENGINE-395 corroborates) holds 27 Weapons
rows under the shared Armors/Shields/Weapons titles Item, Shape, Material,
Price, weight, Slot, @.attackType, @.physicalMin, @.physicalMax, @.toHit,
#.deIrnce, #.absorbtion, @.range, @.charge, @.relax, 2 handed, sutableFor and
Other Parameter (titles 0 to 17), read through the grammar of R2-ASSET-029.

- attackType 1: Dagger, Short Sword, Long Sword, Bastard Sword, Two Handed
  Sword, Plasma Sword; 2: Axe, Two Handed Axe; 3: BareHands, Club, Spiked
  Club, Mace, Morning Star, Pick Hammer, War Hammer, Staff, Shaman Staff;
  4: Pike, Halberd, Lance; 5: Short Bow, Long Bow, Crossbow, Sonic Beam,
  Boulder Thrower; 11: Flame Thrower. Row 23 (`rem`) holds -1 in every
  field.
- range: Short Bow 4, Long Bow 5, Crossbow 6, Staff 6, Shaman Staff 5,
  Sonic Beam 4, Flame Thrower 8, Boulder Thrower 20; every other row -1.
- The two staves carry physicalMin and physicalMax 0; BareHands 1 and 2.
- 2 handed is 2 for the Two Handed Sword, War Hammer, Two Handed Axe, both
  staves, the two bows and the crossbow, else -1.

The RU weapon fill `L2.02311` reads parameters 6, 7, 8, 9, 3 and 11 and
equip reads parameter 5 (R2-ENGINE-479); with parameter n carrying title n+1
(R2-ASSET-107) these are physicalMin, physicalMax, toHit, defence, weight,
range and attackType.

**Confidence.** High for the row values: committed derived rows reproduced
from the Git blobs. Medium for the parameter-to-title binding in the
Weapons table, which rests on R2-ASSET-107's rule and the eight parameter
reads agreeing with it; the parameter accessor `L2.02312` was not read.

**Evidence.** [EXP-2060](../experiments/EXP-2060-rom2-physical-combat/)

## Inn dialogue sections

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-115 | ROM2 text/town.txt finds every inn talk key exactly, holds about for hires 1..7 and accept/reject by hire and stage; RU lacks npc520talk7, its #npc2006talk110 is not line-leading, and five talk sections differ in headers. | High | ● active | [EXP-2062](../experiments/EXP-2062-rom2-inn-talk/) |

### R2-ASSET-115

The census reads `main.res:text/town.txt` in each root (EN 103816 bytes,
SHA256 `0b934e34987a372e55667f8aa83bfbd6f7e320b9099a4fb4d36020ca886880e7`;
RU 99082 bytes,
`a24079a569bf3e979681846ec16c1df8eb867cdcbad5c392b9f75a5248e24f56`). It
lists line-leading `#` tags matching `npc<digits><letters><digits>` and,
for each of the 46 talk keys the EnterInn constants form
(R2-ENGINE-494), the first `strstr`-shaped hit of `#<key>`.

| Family | EN sections | RU sections | Keys |
|---|---:|---:|---|
| talk | 47 | 45 | the 46 option keys; EN also `npc520talk7` |
| about | 7 | 7 | `npc1about`..`npc7about` |
| accept | 41 | 41 | hires 1, 2 at stages 30..110; 3, 6 at 60..110; 4, 5 at 70..110; 7 at 110 |
| reject | 41 | 41 | as accept |

In EN all 46 keys hit their own line-leading tag; none hits inside a longer
key. In RU 45 do. The first RU `#npc2006talk110` is at offset 98402 and is
not at a line start; the census assigns that offset to the
`npc2005talk103` span. RU lacks `npc520talk7`, which no EnterInn option
names. Header counts differ in `npc22talk40`, `npc2111talk42`,
`npc2022talk84`, `npc2003talk92` and `npc2005talk103`, the last because the
RU span includes the `npc2006talk110` headers. RU `npc5accept100` has one
`sound=` header. No header in either root's census carries `npcalive=`,
`npcdead=` or `tips=`.

**Confidence.** High for the counts, keys and offsets: a committed derived
census reproduced from Git blobs. The native lookup is not line-anchored
(R2-ENGINE-050); which RU body that lookup cuts for `npc2006talk110` is not
claimed.

**Evidence.** [EXP-2062](../experiments/EXP-2062-rom2-inn-talk/)

## Map records 10 and 11 and the unit record

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-119 | ROM2 ALM type 6: the loader moves each field of the 48-byte unit record to a fixed slot of a 0x54-byte row, equal in EN and RU allods2.exe; offsets, widths and slots are tabled for versions 1300 and 1600. | High | ✔ promoted (branch candidate) | [EXP-2064](../experiments/EXP-2064-rom2-map-records/) |
| R2-ASSET-120 | ROM2 ALM type 10 entries are four i32: group number, a percent scaling the slot-5 countdown reload value, flags 1/2/4/8 and a type-7 node position; the loader copies each entry whole and the group pass reads all four. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2064](../experiments/EXP-2064-rom2-map-records/) |
| R2-ASSET-121 | ROM2 ALM type 11 arrays key on a type-4 object id (file word 0x12): 11a holds flags and a word, 11b twenty i32 in four groups of five, 11c a nonzero gate and a type-7 node position. | High / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2064](../experiments/EXP-2064-rom2-map-records/) |
| R2-ASSET-122 | Over the 46 scenario.res campaign maps per root, types 10, 11a and 11b are empty, 11c has 40 entries in 10 maps and type-0 dword 0x84 is 1; EN and RU differ in dword 0x88 on 3 maps, in version on 4 and in unit counts. | High | ✔ promoted (amended, branch candidate) | [EXP-2064](../experiments/EXP-2064-rom2-map-records/) |

### R2-ASSET-119

The type-6 case of the map loader (RU `L2.02482`..`L2.02483` in the
dispatcher `R2.0002`; EN dispatcher `L2.02484`) reads each record into a
fresh 0x54-byte row and appends the row to map+0x3a4 (`L2.02485`). File
offsets are for the 48-byte record at versions 1300 and 1600, the two
versions in the installed campaign maps; the version-conditioned rows
below hold at those versions only, and the block read below version 0x44c
uses other fields (R2-ASSET-024).

| File offset | Width | Row slot | Transfer |
|---:|---|---:|---|
| 0x00 | i32 | +0x00 | x; the actor builder shifts it right by 8 into `L2.00313`, unread |
| 0x04 | i32 | +0x04 | y; shifted likewise |
| 0x08 | i16 | +0x08 | sign-extended to a dword |
| 0x0a | u16 | +0x0c | word |
| 0x0c | u32 | +0x48 | flags; bit 0x10 selects the person arm (R2-ENGINE-038) |
| 0x10 | u32 | +0x50 | read at version 0x47e and above, else 0 |
| 0x14 | u32 | +0x10 | definition id (R2-ENGINE-038); read at version 0x3db and above, else 0 |
| 0x18 | u32 | +0x14 | low word only; the high word is dropped |
| 0x1c | u32 | +0x44 | stored minus 1 |
| 0x20 | u32 | +0x1c | dword |
| 0x24 | i16 | +0x20 | word |
| 0x26 | i16 | +0x22 | word |
| 0x28 | u32 | +0x3c | four bytes at version 0x456 and above, else two |
| 0x2c | u32 | +0x40 | group number |

The three thresholds are tested as `cmp`, `jb`: below the value the field
is skipped (0x47e, 0x3db) or the two-byte form is read (0x456), so the
value itself takes the later form (`L2.02479`..`L2.02486`,
`L2.02480`..`L2.02487`, `L2.02481`..`L2.02488`).

After each row the loader sets map+0x90 to the largest row +0x40. When row
+0x44 is not -1 and is below the type-8 count, the type-8 element it
indexes (map+0x2e8, getter `L2.02489`) receives row WORD +0x3c,
sign-extended, at its +0x3c; otherwise row +0x44 becomes -1. The readers of
the row are in R2-ENGINE-513.

**Confidence.** High: the RU dispatcher body was read, and the EN body
matches it instruction for instruction after address masking (1623 of 1623
instructions). Medium that x and y are in 1/256 tile: the shift is read,
its consumer `L2.00313` is not, and R2-ENGINE-336 grades the same scale
Medium. Field names other than the transfers and the cited claims are not
established here.

### R2-ASSET-120

The loader reads each 16-byte type-10 entry in one read into a 16-byte
allocation and tail-appends it to map+0x310; it splits no field. The
type-10 group pass (R2-ENGINE-510) reads the fields of every entry whose
e0 matches a group:

| Offset | Field | Use |
|---:|---|---|
| 0x00 | e0 | compared with the group number (unit record 0x2c, R2-ASSET-119) |
| 0x04 | e1 | object +0xb0 and +0xb4 = e1 * S / 100, S the scale of R2-ENGINE-510; +0xb0 is the reload value of the slot-5 countdown on +0xb4 (Medium) |
| 0x08 | e2 | bit 1: object +0xb8 from e3, else -1; bit 4: object +0xc4 and group +0x48 = 1, else 0; bit 8: object +0xc8 and group +0x4c likewise; bit 2 clear: object +0xbc = 0 |
| 0x0c | e3 | type-7 first-array position: the number of leading nodes scanned; object +0xb8 = count of those with dword +0x40 below 0x10002, passed to `L2.02490` |

Every entry whose e0 matches applies in file order; a later entry
overwrites the fields an earlier one set. A group with no matching entry
keeps the object defaults of R2-ENGINE-510. The pass runs under the gate
of R2-ENGINE-509, whose "only" clause is Medium. The bit masks are the
dwords 1, 2, 4, 8 at RU `L2.02491` and EN `L2.02492`.

**Confidence.** High for the field use: the pass bodies RU `L2.02493` and
EN `L2.02494` were read in both roots. Medium that no other code reads the
entries: the census of map+0x310 is a displacement scan over the RU image
and a call-target scan of the RU element getters `L2.02495` and
`L2.02496`; its hits outside the map ctors, dispatcher, teardown and two
consumer passes were classified after the receipt was read, and rows on
other bases at 0x310..0x31c stay unclassified. Medium for the role of
+0xb0 as a countdown reload value: it rests on the slot-5 body, which
R2-ENGINE-510 grades Medium. The node-iterating helpers `L2.02497` and
`L2.02498` of the e3 count are unread.

**Unknown.** The EN image was not scanned for other readers of map+0x310.

**Amended.** R2-ENGINE-537: group +0x48 and +0x4c, set by e2 bits 4 and 8, select the groups of Inn offer blocks 3 and 5. R2-ENGINE-538 reads `L2.02502`. R2-ASSET-132 gives the root-map values. R2-ASSET-360 publishes the complete flag-mask, per-bit and position distributions across all 142 maps, and R2-ENGINE-1670 verifies EN/RU respawn parity (`L2.08237`/`L2.08238`) and reports 37 direct `.text` `0x310` hits per root (Medium for reader completeness).

**Amended.** R2-ENGINE-4503 reads the node-list helpers the type-10 count uses (RU `L2.02497`, `L2.02498`; EN
`L2.06998`, `L2.08201`) and the EN fetch: the count compares i < e3 unsigned and node `+0x40` < 0x10002 signed, and
the action runs only when `+0xb8` >= 0; with flag 1 (mask dword 1 at EN `L2.02492`) the count is not negative when the
loop ends, so the action runs, and an e3 above the list length is Unknown (no null test on the next pointer); without
flag 1 it does not run. The EN fetch has no bound test.

### R2-ASSET-121

The loader reads each type-11 entry whole, in three loops, and appends
11a (12 bytes) to map+0x338, 11b (84 bytes) to map+0x324 and 11c
(12 bytes) to map+0x34c. The type-4 object pass (R2-ENGINE-512) matches
entry e0 against the type-4 element id at element +0x10, which the
element ctor (RU `L2.02499`, EN `L2.02500`) takes from type-4 file word
0x12, sign-extended. The same ctor puts file word 0x0c at element +6 and
the low word of file dword 0x0e at element +8.

| Array | Offset | Use |
|---|---:|---|
| 11a | 0x00 | type-4 id |
| 11a | 0x04 | flags: 2 enables the 0x08 word; 0x10, 0x20, 0x40 and 4 each set one object field |
| 11a | 0x08 | low word, used only under flag 2 |
| 11b | 0x00 | type-4 id |
| 11b | 0x04..0x53 | five runs of four i32 (0x04, 0x14, 0x24, 0x34, 0x44), interleaved into four object groups of five |
| 11c | 0x00 | type-4 id |
| 11c | 0x04 | read only as nonzero; a zero entry is skipped |
| 11c | 0x08 | number of leading type-7 first-array nodes scanned |

The type-10 e3 and type-11c 0x08 fields refer to positions in the type-7
first array (map+0x40). The reverse reference was searched by a
displacement scan of map+0x310..+0x35f over the RU image: its classified
hits are the three map ctors, the dispatcher, the teardown, unwind
funclets and the two consumer passes, with no script compiler or action
site among them.

**Confidence.** High for the layout and the id join: the loader, the
element ctor and the type-4 pass were read in both roots. Unknown for what
the receiving objects do with these fields (R2-ENGINE-512). The node-iterating helpers
`L2.02497` and `L2.02498` of the 11c count are unread.

**Unknown.** Whether a script record refers to a type-10 or type-11
entry stays Medium-bounded for RU and unsearched for EN: scan rows on other
bases were left unclassified, and a pointer to an entry could pass through
a getter. A call-target scan of the eight type-10/11 element getters and a
displacement scan in EN would settle it for EN.

**Amended.** R2-ASSET-131 names the 11b fields (mask, minimum and maximum price, draws and quantity bound per category) and R2-ENGINE-536 a reader of the 11a fields. Flag 1 occurs in the root maps and no field receives it (R2-ASSET-132).

### R2-ASSET-122

The census reads the 46 maps of `scenario.res` in each root (EN 5548580
bytes, SHA256
`388c955f49c02ecfed765340ff3a5b3e8f37210e2c85c8d877bc04b949d60d7f`; RU
5549452 bytes,
`c19950690570d94b40c68acffd210cdab94c2a12b5d6ad5718730392c6b6e08b`) by
the ALM walk of R2-ASSET-002 and splits each type-10 and type-11 entry
into i32 fields at every fourth byte. These are the campaign maps; the
root `.alm` maps (R2-ASSET-084) are outside it.

- 46 maps per root; versions EN 1300 x41 and 1600 x5, RU 1300 x45 and
  1600 x1.
- Types 10, 11a and 11b: 0 entries in every map of both roots.
- Type 11c: 40 entries per root in maps 10, 20, 21, 30, 40, 50, 53, 62,
  76 and 86 (3, 11, 7, 3, 9, 2, 1, 1, 2, 1). 0x00 takes 17 values in
  10..170; 0x04 is 0 or 1; 0x08 takes 8 values in 0..48. Per-map type-10
  and type-11 hashes are equal in EN and RU.
- Type-0 payload dword 0x84 is 1 in all 92 maps. Dword 0x88 is 1 except
  EN 110 (4), 52 (2), 74 (3), 95 (3) and RU 95 (3): the roots differ on
  maps 110, 52 and 74; map 95 is equal. The roots also differ in the
  version of four maps and in unit counts.
- Type 6: EN 4212 records, RU 4234. Distinct values per field (EN; RU
  equal ranges): 0x08 53 in 1..107; 0x0a 6 in 1..6; 0x0c {0, 16};
  0x10 {0, 8}; 0x14 205 in 600..10230; 0x18 9 in 1..9; 0x1c 5 in 0..4;
  0x20 6 in 0..14, 10 in 4199 records; 0x24 and 0x26 -1 or 15..4992;
  0x28 EN 3834 and RU 3856 distinct dwords; 0x2c 39 in 0..38.

**Confidence.** High: a committed derived census reproduced byte for byte
from Git blobs. The counts bound which fields vary in the 46 campaign
maps per root; they are not format limits and do not extend to the root
`.alm` maps.

**Unknown.** The 13 EN and 37 RU root `.alm` maps were not read. The
committed census generator (`evidence/maps.py` through `regen.sh`) run
over those files would settle whether any of them has dword 0x84 above 1
or a type-10 or type-11 entry.

**Amended.** R2-ASSET-130 and R2-ASSET-132 census the root `.alm` maps this card's Unknown names: dword 0x84 is above 1 in all of them, and all carry type-10 and 11b entries.

## Map structure kinds and type-11c entries in the campaign

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-123 | The 46 ROM2 campaign maps per root hold 13 Pointer structures and no Shop or Inn; 35 gate-1 11c entries name 12 Pointers, each with its action node at index position present and of operation 2 (High); run-time selection is Medium. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2065](../experiments/EXP-2065-rom2-structure-actions/) |
| R2-ASSET-124 | ROM2 Data.bin Buildings (180 stored entries, EN = RU) names entries 0x46..0x4b "Pointer 1".."Pointer 6", 0x22/0x23 "Shop"/"Shop 2" and the other R2-ENGINE-512 Shop and Inn kinds as Multiplayer shops and inns. | High / Medium | ✔ promoted (branch candidate) | [EXP-2065](../experiments/EXP-2065-rom2-structure-actions/) |

### R2-ASSET-123

Population: the 46 `.alm` members of `scenario.res` in each of the EN and
RU ROM2 roots, walked as R2-ASSET-002/003, type-4 records as R2-ASSET-019
(20 bytes, or 28 when dword 0x08 is 0x21 or has bit 0x1000000; kind is the
low word of dword 0x08; the vocabulary sentence of that claim is amended
by this population, see its Amended paragraph), type-7 as 796-byte action and check nodes and
184-byte triggers, type 11 split as R2-ASSET-121.
Every walk ends exactly at its payload end.

Totals per root: 1721 type-4 records, 1334 action nodes, 986 check nodes,
40 type-11c entries (R2-ASSET-122); triggers 715 EN and 714 RU, the one EN/RU difference
being `52.alm` (25 EN, 24 RU). In all 92 maps the type-4 record count
equals type-0 header dword 8.

Of the kinds R2-ENGINE-512 builds as structures, only Pointer kinds occur:
0x46 three times, 0x48 four, 0x49 one, 0x4a four and 0x4b one, 13 records
per root. Kinds 0x22, 0x23, 0x43..0x45, 0x47, 0x5d..0x5f, 0x63..0x65,
0x69..0x6b and 0x6f..0x71 occur in no map of either root.

The 40 type-11c entries (id, gate, position) are in 10 maps. The 35 with
gate 1 name 12 Pointer records by type-4 id (file word 0x12); repeated entries carry the same id, gate
and position. For each, the type-4 record with that id is unique, action
node `position` exists, and its operation is 2 (instant 2, R2-ENGINE-047).
The count column is the number of action nodes before `position` whose
operation is below 0x10002 compared as unsigned. The type-4 pass and the
compiler count with a signed test (`jge`, R2-ENGINE-520), so the column
equals the value the pass stores only if no action node has operation
0x80000000 or above. The tables list the operation of the selected nodes
only; the operation range over the 1334 action nodes per root is not
committed, so that equality is an assumption.

| map | id | kind | x | y | entries | position | node ID | count |
|---|---|---|---|---|---|---|---|---|
| 10 | 42 | 0x4a | 3712 | 10368 | 3 | 25 | 26 | 24 |
| 20 | 87 | 0x4a | 9600 | 14208 | 4 | 23 | 25 | 22 |
| 20 | 88 | 0x48 | 9088 | 14208 | 3 | 24 | 26 | 23 |
| 20 | 89 | 0x48 | 12160 | 6784 | 4 | 25 | 27 | 24 |
| 21 | 30 | 0x4b | 13184 | 12160 | 2 | 23 | 24 | 22 |
| 21 | 31 | 0x48 | 12416 | 11392 | 3 | 21 | 22 | 20 |
| 21 | 32 | 0x46 | 11648 | 12160 | 2 | 22 | 23 | 21 |
| 30 | 74 | 0x46 | 7040 | 9088 | 3 | 48 | 50 | 47 |
| 40 | 168 | 0x4a | 15232 | 19584 | 4 | 48 | 49 | 47 |
| 40 | 169 | 0x49 | 21376 | 16512 | 3 | 48 | 49 | 47 |
| 40 | 170 | 0x48 | 25728 | 15232 | 2 | 48 | 49 | 47 |
| 50 | 46 | 0x46 | 33408 | 7296 | 2 | 35 | 36 | 34 |

The five gate-0 entries are `53.alm` id 29 (kind 0x4c), `62.alm` id 64
(0x4d), `76.alm` id 13 (0x4d), `76.alm` id 28 (0x4a) and `86.alm` id 10
(0x4c). The thirteenth Pointer, `76.alm` id 28, has only the gate-0 entry.
The three Pointers of `40.alm` select the same node. The tables are equal
in EN and RU.

**Confidence.** High for the counts, the join by node index (the node at
index `position` exists and has operation 2) and the EN/RU equality: one
census generator over the full `scenario.res` of each root, reproduced
against its committed output. Medium that a Pointer selects that node at
run time: it rests on the compiled-slot rule of R2-ENGINE-520 (Medium for a
campaign entry's node) and on the unread `L2.02565`. Medium that the count
column is the stored value, for the signed comparison above.

**Unknown.** The event ID each instant-2 node passes and its text: reading
the operation-2 arm of the executor and tabulating the fields of the 12
selected nodes would settle it. The behaviour of the gate-0 entries: the
copy body of R2-ENGINE-512 read for the gate test. The operation range of
the 1334 action nodes per root: one table from the committed generator
would settle the signed comparison. The root `.alm` maps (R2-ASSET-084) are
not censused; the same generator over them would settle which structure
kinds and 11c entries they hold.

**Amended.** R2-ASSET-237 censuses the root `.alm` maps: they hold 8 Pointers, 50 Shops and 50 Inns (EN) and 8, 151, 132 (RU).

**Amended.** R2-ASSET-130: the root `.alm` maps hold Shop and Inn kinds (every 11a entry names an Inn, every 11b entry but five per root a Shop), and all their 11c entries have gate 0.

### R2-ASSET-124

`world.res` is byte-identical in the EN and RU roots (SHA-256
`863b15ce6a304263d9ed97ca14426db42e07825b91165b39d5adf4054d9dd8a9`). Its
`data/data.bin`, walked with the grammar of R2-ASSET-029 to its exact end,
has a Buildings collection with titles Building, sizeX, sizeY, scanRange,
healthMax, Passability, BuildingPresent, Start ID and Tiles and a stored
count of 180. At the R2-ENGINE-512 structure kinds used as indices:

| index | name | parameters |
|---|---|---|
| 0x22, 0x23 | Shop, Shop 2 | 3,3,4,0,447,511 |
| 0x43..0x45 | Multiplayer Inn 1..3 | 3,3,3,0; 191, 511, 447; 511 |
| 0x46..0x4b | Pointer 1..6 | 1,1,0,0,1,1 |
| 0x5d..0x5f | Multiplayer Kaarg Shop 1..3 | 4,4,5,0; 61439, 28671, 65535; 65535 |
| 0x63..0x65 | Multiplayer Kaarg Inn 1..3 | 3,3,3,0; 447, 191, 511; 511 |
| 0x69..0x6b | Multiplayer Druid Shop 1..3 | 4,3,7,0; 3839, 4095, 4095; 4095 |
| 0x6f..0x71 | Multiplayer Druid Inn 1..3 | 4,3,7,0; 1791, 1791, 2047; 4095 |

The parameter array has six values; where they differ across a range, the
fifth value is listed per entry.

**Confidence.** High for the names and parameters at these indices. Medium
that a type-4 kind indexes Buildings: the names match the structure class
of R2-ENGINE-512 at every listed kind, but no read body was followed from
the kind to the collection.

**Unknown.** The meaning of the parameter values beyond the titles. The
code path from kind to Buildings entry: a call-target scan of the
Buildings collection accessor and a read of its callers in the type-4 pass
and the structure constructors would settle it.

## Hire template rows in world.res

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-125 | ROM2 world.res has hire-keyed rows only for hires 1..7, equal in EN and RU: Humans XBowman, Knight and Mage (typeID 15, 5, 23) and Units Druid, Troll, Orc and Catapult (100, 102, 101, 26). | High | ● active | [EXP-2066](../experiments/EXP-2066-rom2-hire-entry/) |

### R2-ASSET-125

A census of `data/data.bin` in each root's `world.res` lists every Humans
row whose parameter 24 and every Units row whose parameter 55 is in
10000..10399. The EN and RU payloads have one SHA-256, so the rows are
equal. Humans ordinals 263..272 are 2MercenaryXBowmanBase and
2MercenaryXBowman30..110 (serverIDs 10010..10019), 273..282 the Knight rows
(10020..10029) and 283..289 2MercenaryMageBase and 2MercenaryMage60..110
(10060, 10064..10069). Units ordinals 27 and 28 are CatapultBase (10070) and
MercenaryCatapult (10079), 221..227 MercenaryDruidBase and
MercenaryDruid60..110 (10030, 10034..10039), 228..233 the Troll rows (10040,
10045..10049) and 234..240 the Orc rows (10050, 10054..10059). The other rows
in the range are the hero rows Start_MF, Start_FF, Start_MM, Start_FM
(10210..10213), Fighter_Hero (10220) and Mage_Hero (10230). No row has a key
in 10080..10209, so hires 8..20 have no base row and no suffix row. RU
`world_srv.res` adds DM_ rows with serverIDs 10300..10308; EN has no
`world_srv.res`.

The typeID parameter (Humans parameter 16, Units parameter 29, each named by
the title at the following index) is 15 for XBowman, 5 for Knight, 23 for
Mage, 100 for Druid, 102 for Troll, 101 for Orc and 26 for both Catapult
rows. The Humans gender parameter is 1 for XBowman and 0 for Knight and
Mage. For comparison, the Start_ hero rows carry typeID 3 (MF), 14 (FF), 24
(MM) and 24 (FM), and Fighter_Hero 5 and Mage_Hero 23.

**Confidence.** High for the row census and the values: derived from the
committed census over both roots and reproduced byte for byte. The title
naming of each parameter follows R2-ENGINE-319.

**Unknown.** Rows of other archives the game might load in place of
`world.res` (the loader's archive list and a census of each archive's
`data.bin` settle it).

**Evidence.** [EXP-2066](../experiments/EXP-2066-rom2-hire-entry/)

## Map record loading and the root-map census

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-129 | The ROM2 ALM loader reads types 10, 11 and 12 by their type-0 counts in signed loops and never by payload size: a count of 0 or below reads nothing; a count that disagrees with the size misframes later records (Medium). | High / Medium | ✔ promoted (branch candidate) | [EXP-2068](../experiments/EXP-2068-rom2-map-records/) |
| R2-ASSET-130 | The 13 EN and 37 RU ROM2 root .alm maps are version 1600 with every counted payload exact; all hold type-10 and 11b entries, type-0 dword 0x84 is 4..16, and each EN file equals its RU namesake byte for byte. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2068](../experiments/EXP-2068-rom2-map-records/) |
| R2-ASSET-131 | A ROM2 ALM 11b entry is a shop stock record: for category i (0..3) mask 0x04+4i, minimum price 0x14+4i, maximum price 0x24+4i, draws 0x34+4i, quantity bound 0x44+4i; the Shop holds it in the Scenario.dll record layout. | High | ✔ promoted (branch candidate) | [EXP-2068](../experiments/EXP-2068-rom2-map-records/) |
| R2-ASSET-132 | In the ROM2 root .alm maps type-6 0x10 uses bits 1, 2, 4 and 8 and 0x0a takes 0..7; 11a flag 1 occurs although the type-4 pass stores nothing from it; the 11a word is 3661..3680 whenever flag 2 is set. | High | ✔ promoted (amended, branch candidate) | [EXP-2068](../experiments/EXP-2068-rom2-map-records/) |

### R2-ASSET-129

The record dispatcher (RU `R2.0002`, EN `L2.02484`) reads the 20-byte
file header and stores an error code in map+0x8c: 2 when the magic
differs from the string at RU `L2.00002`, 3 when the record count is below
3, 4 when the version is above 0x640 (1600), and 1 when the archive does
not open. After the record loop it stores 5 when map+0xc is 0 and 6 when
map+0x14 is 0. Map+0xd8 and map+0xdc stay 1 unless a type-0 record sets
them.

The record loop runs while its index is below the record count (unsigned
`jae`). The header reader (RU `R2.0003`, EN `L2.02735`) reads 20 bytes,
except at version 0x3e8 (1000), where it reads none. The type is header
+0x0c: a type above 12 takes the default, 0..12 go through a 13-entry
table (RU `L2.02736`, EN `L2.02737`). The default skips header +0x08
bytes through archive slot +0x30.

Type 0 reads the counts the later cases use, each only from a version on:
the type-10 count at version 0x47e and above, the three type-11 counts at
0x4ce and above, the type-12 count at 0x514 and above (unsigned `jb`
tests). The dispatcher zeroes the five counts before the loop, so a map
below those versions loads no element of those types.

| Case | Loop test | Element read | Destination |
|---|---|---|---|
| 10 | `cmp i, count; jge` (signed) | 0x10 bytes | appended to map+0x310 |
| 11 | three loops, each `jge` | 0x0c, 0x54, 0x0c bytes | map+0x338 (11a), map+0x324 (11b), map+0x34c (11c) |
| 12 | `jge` | a 0x1c head, then count x 0x1c bytes | head at map+0x374, elements to map+0x360 |

Each element is read whole through archive slot +0x3c into a new
allocation. A count of 0 or a negative count reads no element. After each
case control returns to the loop head; no instruction of these cases or
of the loop compares the bytes read with header +0x08 or seeks to the
record end. So a count above the payload reads into the next record
header, and a count below it leaves payload bytes that the loop reads as
the next header. In both map populations of R2-ASSET-122 and R2-ASSET-130
every type-6, 10, 11 and 12 payload has exactly its counted size, so no
installed map exercises a mismatch.

**Confidence.** High for the error codes, the version gates, the signed
count loops and the absence of a size check: the dispatcher (1740
instructions) and the header reader (14) were read in both roots and are
equal after address masking, and both jump tables were read. Medium for
the misframing: that slot +0x3c reads sequentially from the current
position is inferred from its use; the archive class and its slots +0x30
and +0x3c were not read.

**Unknown.** What the archive does on a read past the end of the file, and
whether the loader then refuses the map. Reading the archive slots +0x30
and +0x3c settles both.

**Evidence.** [EXP-2068](../experiments/EXP-2068-rom2-map-records/)

### R2-ASSET-130

Population: every file under each install root whose name ends in `.alm`
in any case and any subdirectory, walked with the record framing of
R2-ASSET-002 and R2-ASSET-003 and checked as in R2-ASSET-122.

| Root | Maps | Type 4 | Type 6 | Type 10 | 11a | 11b | 11c | Type 12 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| EN | 13 | 1549 | 3249 | 674 | 376 | 452 | 28 | 16 |
| RU | 37 | 4360 | 11248 | 1696 | 477 | 555 | 31 | 58 |

- Every map is version 1600. Every type-6, 10, 11 and 12 payload size
  equals the size its type-0 counts give, and every type-4 walk ends at
  its payload end.
- Maps holding entries, EN and RU: type 10 in 13 and 37, 11a in 12 and
  29, 11b in 13 and 37, 11c in 6 and 8, type 12 in 2 and 6.
- Type-0 dword 0x84: EN 4 in 7 maps, 8 in 3, 16 in 3; RU 4 in 15, 6 in 1,
  8 in 9, 16 in 12. Dword 0x88: EN 1 in 6, 2 in 3, 3 in 2, 4 in 2; RU 1
  in 10, 2 in 8, 3 in 7, 4 in 12.
- Every 11a entry names a type-4 record of an Inn kind (0x43..0x45,
  0x63..0x65, 0x6f..0x71). Every 11b entry names a type-4 record of a Shop
  kind (0x22, 0x23, 0x5d..0x5f, 0x69..0x6b), except five per root: entries
  1, 4, 11, 16 and 19 of the 11b array of `SHALLOW.ALM`, all with id 265,
  which no type-4 record of that map carries. Every root 11c entry has gate 0 and position 0, on kinds
  0x46..0x4d.
- Matched by name without case, each of the 13 EN files has the SHA-256
  of its RU namesake; 24 RU files have no EN namesake.

Dword 0x84 is above 1 in every root map. R2-ENGINE-509 runs the type-10
pass and sets Session+0x74 in the map build it reads, so the gate opens if
the root maps are built by that routine; that they are was not read
(Medium).

**Confidence.** High: a committed derived census over both roots,
reproduced byte for byte from Git blobs. The counts are installed values,
not format limits. Medium for the sentence on the gate: it rests on the
root maps passing through the map build of R2-ENGINE-509, which carries
Medium in R2-ENGINE-108.

**Unknown.** Maps inside archives other than `scenario.res`: searched every
`.alm` file under each install root and `scenario.res`; listing the other
archives' directories settles it. The loader of a root map: no read shows
which routine builds it; reading the callers of the build RU `L2.00113`
settles it.

**Evidence.** [EXP-2068](../experiments/EXP-2068-rom2-map-records/)

**Amended.** R2-ENGINE-1816 reads the callers of the map build: one direct call site per root, in the map caller of R2-ENGINE-152; which route a root map takes is Medium.

### R2-ASSET-131

The type-4 pass (R2-ENGINE-512) stores entry dword 0x14+4i at Shop
+0x70+0x14i, 0x24+4i at +0x74+0x14i, 0x34+4i at +0x78+0x14i, 0x44+4i at
+0x7c+0x14i and 0x04+4i at +0x80+0x14i. Shop +0x70..+0xbf is therefore
four 0x14-byte entries ordered minimum price, maximum price, draws,
quantity bound and mask: the category entry of the Scenario.dll
ordinal-15 record (R2-ENGINE-263). The Shop fill reads Shop +0x70 in place
of that record when Session+0x74 is not 0 (R2-ENGINE-539). The field roles
are those R2-ENGINE-263, R2-ENGINE-265 and R2-ENGINE-471 read for the
record.

Values in the root maps of R2-ASSET-130 (EN 452 entries, RU 555), over
the four categories:

| Field | EN | RU |
|---|---|---|
| minimum price | 0..1000000 | 0..5000000 |
| maximum price | 0..10000000 | 0..20000000 |
| draws | 0..100 | 0..100 |
| quantity bound | 0..20 | 0..20 |

Draws 20 is the most frequent value in every category, and the masks take
24 to 43 distinct dwords per category in EN and 56 to 110 in RU.

**Confidence.** High for the field order: the stores of R2-ENGINE-512 and
the record layout of R2-ENGINE-263 were read in both roots, and
R2-ENGINE-539 reads the source switch in both roots. The values are a
reproduced census. How each field acts in a draw is stated by the cited
fill claims, not read here.

**Evidence.** [EXP-2068](../experiments/EXP-2068-rom2-map-records/)

### R2-ASSET-132

Values over the root maps of R2-ASSET-130. Type 6 (EN 3249 records, RU
11248):

| Offset | EN | RU |
|---:|---|---|
| 0x0a | 0..7 | 0..7 |
| 0x0c | 0 x2786, 16 x448, 20 x13, 4 x2 | 0 x10004, 16 x1229, 20 x13, 4 x2 |
| 0x10, records with bit 1 / 2 / 4 / 8 | 316 / 30 / 27 / 218 | 786 / 131 / 57 / 567 |
| 0x18 | 2..15; high word 0 in every record | same |
| 0x1c | 0 in 3191, 1..58 once each | 0 in 10937, 1..58 |
| 0x20 | 0..14; 10 in 3122, 0 in 85 | 0..14; 10 in 6103, 0 in 4900 |
| 0x24, 0x26 | -1..12000, equal distributions | -1..18432, equal distributions |
| 0x2c | 0..360 | 0..555 |

Dword 0x10 never has a bit above 8. The high word of dword 0x28 has the
same number of distinct values, range and twelve most frequent values as
dword 0x00 in both roots; per-record equality was not computed. In the
campaign maps 0x10 is 8 in 8 records per root and 0 in the rest.

Type 10 (EN 674 entries, RU 1696): e1 takes 22 values in 5..7500 in EN
and 72 in 5..30000 in RU, 120 in 494 and 1009 entries. e2 is in {0, 2, 3,
6, 10, 14} in EN, and also 4 and 7 in RU; bit 1 is set in 7 EN and 26 RU
entries, each with e3 at 0 or above. e3 is -1 in 666 EN and 1668 RU
entries, otherwise 0..3 (EN) or 0..9 (RU).

11a (EN 376, RU 477): the flags dword uses only bits 1, 2, 4, 0x10, 0x20
and 0x40; bit 1 is set in 143 EN and 158 RU entries. The type-4 pass
stores no field from bit 1 (R2-ENGINE-512). With flag 2 set (223 EN, 250
RU) the word at 0x08 is 3662..3679 in EN and 3661..3680 in RU; without it
the word is -1, 0 or a value in the same range and is not used.

11c: the 28 EN and 31 RU root entries all have gate 0, which the type-4
pass skips, so no root-map Pointer takes a count from 11c.

**Confidence.** High: a committed derived census reproduced byte for byte
from Git blobs. These are installed values, not format limits.

**Unknown.** What the 11a word values 3661..3680 identify (R2-ENGINE-536
passes the word to an offer constructor): searched the 11a words of the 13
EN and 37 RU root maps and the generator's pass of the word to block 10;
reading the block-10 constructor `L2.02738` settles it.

**Amended.** R2-ENGINE-2341: the 11a word is read as the item word of the delivery offer (Medium: the ID reading, and the receiver of the entry method, R2-ENGINE-536); taking the offer builds an item of kind 0xe with that word through `L2.05637` (High, RU).

**Evidence.** [EXP-2068](../experiments/EXP-2068-rom2-map-records/)

## Route text as the EN original shows it

Runtime observation of the EN original `allods2.exe` in a 640x480 client
(EXP-2071 runs B6 and B6b). Steps are catalogue step ids; the
[receipt](../experiments/EXP-2071-rom2-route/evidence/receipt-en.tsv) gives
each step's screenshot name and PNG SHA-256. The tip panels and caption
boxes that carry this text are R2-ENGINE-563 and R2-ENGINE-564.

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-135 | EN route tips show 2 lines on pre-create, 8 on the detail page, 8 on the square, 10 in the inn and 4 in the shop, gold capitals, none clipped; the inn tip names a Hire button that its first visit never showed. | High / Medium | ● active | [EXP-2071](../experiments/EXP-2071-rom2-route/) |
| R2-ASSET-136 | EN route hover captions are capitals, a key hint in angle brackets (GUARD <G>, SWITCH TO STATS <TAB>); command buttons show mixed-case words (Accept, Talk, Undo); item texts give the name, then one line per stat. | High / Medium | ● active | [EXP-2071](../experiments/EXP-2071-rom2-route/) |

### R2-ASSET-135

Steps s2.01, s2.23, s2.90, s3.21, s3.60.

| Surface | Lines shown | Content |
|---|---|---|
| generator pre-create | 2 | choose class and sex by clicking a portrait |
| generator detail (male fighter) | 8 | Accept skips the screen; choosing one of five weapon classes gives that skill 20 |
| town-1 square | 8 | the town after a mission; the shop and the inn (hire mercenaries, receive missions); the game menu by Esc or the big statue |
| inn | 10 | patrons at the bottom; mercenaries on a greenish-gray back with a Hire button; Talk for a story; other patrons on light green give missions |
| shop | 4 | click a shelf, drag an item onto the table, Buy or Sell |

Every line is gold capitals; lines are justified to the panel width except
the last of a paragraph; no text runs past its panel. Key and button names
are in angle brackets (`<ESC>`, `<HIRE>`, `<TALK>`, `<ACCEPT>`, `<BUY>`,
`<SELL>`).

Relation to existing claims. It agrees with R2-ASSET-080 (the tips are
`town.txt` sections) and R2-ENGINE-314 (greedy wrap, justified non-final
lines, no shipped tip clips). Which section each panel shows follows
R2-ENGINE-289 and R2-ENGINE-308 (`#tips8`, `#tips5`, `#tips1`, `#tips2`,
`#tips3`), Medium: the text was not compared with the archive bytes. The
inn tip's Hire button and greenish-gray backs did not show at the first
visit (R2-SESSION-203).

**Confidence.** High for the line counts and look (each panel stayed until
Close). Medium for the section identity.

**Unknown.** The female and mage detail tip (`#tips6`), `#tips4`, `#tips7`,
`#tips9`, `#tips10`; the RU texts (the RU route was not run).

**Evidence.** [EXP-2071](../experiments/EXP-2071-rom2-route/)

### R2-ASSET-136

Steps s1.20, s2.04, s2.12, s2.25, s2.30, s2.35, s3.03, s3.05..s3.08, s3.24,
s3.29, s3.61, s3.64, s3.65, s3.72, s3.74, s5.05, s5.06.

| Screen | Captions in boxes | Words on buttons |
|---|---|---|
| main menu (pictures in the disc, not boxes) | NEW GAME, LOAD GAME, SERVER, HALL OF FAME, EXIT, CREDITS, CUT SCENES, MULTI PLAYER | none |
| generator | MALE FIGHTER, FEMALE FIGHTER, FEMALE MAGE, MALE MAGE, EASY, MEDIUM, HARD, RETURN TO MAIN MENU, CONTINUE, FREE POOL, signed numbers (-12, +10, +0) | Accept, Reset, Back |
| square | INN, SHOP, START MISSION, SCHOOL OF MAGIC AND MARTIAL ARTS, CLICK TO BRING UP THE MAIN MENU | none |
| inn | PREVIOUS HERO, NEXT HERO, SWITCH TO STATS <TAB>, SWITCH TO PICTURE <TAB> | Talk, Exit |
| shop | ARMOR, SHOPKEEPER, YOUR HERO'S INVENTORY | Undo, Buy, Sell, Exit |
| mission | GUARD <G>, DEFEND <D> | none |

Item texts: IRON PLATE CUIRASS / DEFENSE +12 / ABSORPTION +2; MITHRILL
CUIRASS / DEFENSE +26 / ABSORPTION +1 / MAGIC: / DEFENSE +23; LEATHER SMALL
SHIELD / DEFENSE +3. Weapon and attribute descriptions are capitals in
several lines with a blank line between a weapon list and its properties.

Relation to existing claims. It agrees with R2-ENGINE-384 (fixed help
lines for the generator's heroes and controls), R2-ENGINE-267 (item text
from attribute tags, a stat per line) and R2-ENGINE-437 (menu labels are
pictures).

**Confidence.** High for the case and bracket form across the 20 shots.
Medium for each single caption (one shot each).

**Unknown.** The RU wording; captions on controls not hovered (school
click, other mission icons, the minimap).

**Evidence.** [EXP-2071](../experiments/EXP-2071-rom2-route/)

## Game-menu, shop and mission text as the EN original shows it

Runtime observation of the EN original `allods2.exe` in a 640x480 client
(EXP-2072 runs C1, C2 and C3). Steps are catalogue step ids; the
[receipt](../experiments/EXP-2072-rom2-route-rest/evidence/receipt-en.tsv)
gives each step's screenshot name and PNG SHA-256. The boxes that carry
this text are R2-ENGINE-569 to R2-ENGINE-572 and R2-SESSION-215 to
R2-SESSION-217.

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-141 | EN game-menu boxes show mixed-case titles, labels and buttons and capital hover captions; the save box's Cancel caption is spelled CANCLE, the load box's CANCEL. | High / Medium | ● active | [EXP-2072](../experiments/EXP-2072-rom2-route-rest/) |
| R2-ASSET-142 | EN shop and mission captions add SCROLL UP, SCROLL DOWN, WEAPONS, SCROLLS, BOOKS & POTIONS, MAGIC ITEMS, OPEN SPELLBOOK <Q>,<B>, OPEN INVENTORY <~>,<I> and MAIN MENU <ESC>; an open panel's caption begins CLOSE. | High / Medium | ● active | [EXP-2072](../experiments/EXP-2072-rom2-route-rest/) |

### R2-ASSET-141

Steps ra.01, ra.05..ra.08, ra.10..ra.14, ra.16..ra.20.

| Box | Title, labels and buttons | Hover captions |
|---|---|---|
| game menu | Save Game, Load Game, Sound Options, Abort Game, Return to Game | none (the word is drawn gold) |
| save | Save Game, Saved Games, <<< Empty Slot >>>, Ok, Delete, Cancel | CONFIRM SELECTION; DELETE SELECTED / SAVED GAME; CANCLE |
| load | Load Saved Game, Load Game, Restart last mission, Abort mission and return to town, Ok, Delete, Cancel | CONFIRM SELECTION; DELETE SELECTED / SAVED GAME; CANCEL; RESTART LAST MISSION with a date and time |
| sound | Sound Options, Tracks, Plagat, Acknowledgments, Music volume, SFX volume, Speech volume, Play, Stop, Ok | RETURN TO GAME (Ok); PLAY; ACKNOWLEDGMENTS; MUSIC VOLUME |

CANCLE was read from a 4x zoomed crop of the caption box.

Relation to existing claims. It agrees with R2-ASSET-136 (capital
captions, mixed-case button words) and R2-ENGINE-441 (the menu's text
rows). R2-ENGINE-440 gives the save Cancel tip as dialogs row 33 and
R2-ENGINE-438 the load Cancel tip as row 27; CANCLE is then row 33's EN
text (Medium: the archive bytes were not compared). The row labels agree
with R2-ENGINE-271's `patch.txt` lines.

**Confidence.** High for the case pattern across the 15 shots. Medium for
each caption and label (one shot each), CANCLE included.

**Unknown.** The RU wording; the Stop, SFX and Speech captions (not
hovered). A read of EN and RU dialogs rows 26, 27, 32, 33 and 158 would
settle the row identity.

**Evidence.** [EXP-2072](../experiments/EXP-2072-rom2-route-rest/)

### R2-ASSET-142

Steps r2.02..r2.06, r2.25, r1.41, r1.44, r1.47, r1.48, r1.49.

| Screen | Control | Caption |
|---|---|---|
| shop | ornament above the grid | SCROLL UP |
| shop | gem below the grid | SCROLL DOWN |
| shop | room objects | ARMOR, WEAPONS, SCROLLS, BOOKS & POTIONS, MAGIC ITEMS |
| shop | top-left frame icon, open | CLOSE SPELLBOOK <D>,<B> (key hint an eye read) |
| mission | top-left frame icon | OPEN SPELLBOOK <Q>,<B> |
| mission | eye | SWITCH TO STATS <TAB> |
| mission | bottom-left frame icon, closed and open | OPEN INVENTORY <~>,<I>, CLOSE INVENTORY <~>,<I> |
| mission | bottom-right frame icon | MAIN MENU <ESC> |

Relation to existing claims. It agrees with R2-ASSET-136 (capitals, key
hints in angle brackets) and narrows its Unknown captions on other mission
icons.

**Confidence.** High for the capitals and the bracketed key hints across
the 11 shots. Medium for each caption (one shot each) and for the shop's
<D>.

**Unknown.** The RU wording; the shop key hint against the mission's <Q>.
A zoomed read of the shop caption would settle the letter.

**Evidence.** [EXP-2072](../experiments/EXP-2072-rom2-route-rest/)

## Inn card text and dialogue face sprites

Derived reads of the EN and RU `main.res` and `graphics.res` archives
(EXP-2073): CRLF line tables under R2-ASSET-010 and archive key censuses
(key, payload size, SHA-256; no payload byte). The routines that use these
lines and sprites are R2-ENGINE-577 to R2-ENGINE-583.

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-145 | ROM2 main.txt 83/84/190/191 are Enemy/Вражеский, Mercenary/Наемный, spellcaster/использует магию, Armor piercing/игнорирует броню; unitname.txt 1/15/24 Peasant, Crossbowman, Mage (RU Крестьянин, Арбалетчик, Маг). | High | ● active | [EXP-2073](../experiments/EXP-2073-rom2-town-persons/) |
| R2-ASSET-146 | The ROM2 graphics.res holds 116 two-level equipment/<class>/<file> keys and 185 infowindow/ keys, equal in name, size and SHA-256 in EN and RU; equipment/fmage/17.256 (11517 bytes) is byte-equal to equipment/mfighter/14.256. | High | ● active | [EXP-2073](../experiments/EXP-2073-rom2-town-persons/) |

### R2-ASSET-145

Zero-based CRLF line indexes of `main.res` `text/main.txt` and
`text/unitname.txt`, read in each root (RU decoded as cp1251):

| Table, line | EN | RU |
|---|---|---|
| main.txt 15..20 | Body, Agility, Mind, Spirit, Health, Mana | Сила, Ловкость, Разум, Дух, Жизнь, Мана |
| main.txt 83 | Enemy | Вражеский |
| main.txt 84 | Mercenary | Наемный |
| main.txt 190 | spellcaster | использует магию |
| main.txt 191 | Armor piercing | игнорирует броню |
| unitname.txt 1 | Peasant | Крестьянин |
| unitname.txt 15 | Crossbowman | Арбалетчик |
| unitname.txt 24 | Mage | Маг |

The card draws these in capital letters (R2-SESSION-203); the case
mapping is the font's, not the text's.

**Confidence.** High: both roots' tables read whole by the line reader.

**Evidence.** [EXP-2073](../experiments/EXP-2073-rom2-town-persons/)

### R2-ASSET-146

The census listed the keys of each root's `graphics.res` that fully match
`equipment/[^/]+/[^/]+` (two path parts below `equipment/`) and
`infowindow/.*`: 116 and 185 keys, equal in key, size and hash between EN
and RU. Deeper `equipment/` keys (three path parts, the item sprites under
`primary/` and `secondary/`) were not listed, and no EN/RU equality is
claimed for them. Five of the 116 equipment payload hashes occur more than
once; one pair is `equipment/fmage/17.256` and
`equipment/mfighter/14.256`, 11517 bytes, SHA-256
`bc1130885eb0b1a6616df37ce92c096ad2510e07b473a45c7a73eed5d2d8b04e`.

**Confidence.** High for the two listed key sets of the two installed
archives.

**Unknown.** The deeper equipment keys; the picture the sprite shows (no
sprite was decoded).

**Evidence.** [EXP-2073](../experiments/EXP-2073-rom2-town-persons/)

## Mission text at 1024x768 as the EN original shows it

Runtime observation of the EN original `allods2.exe` launched with
`-1024` (EXP-2074 run K1). Steps are catalogue step ids; the
[receipt](../experiments/EXP-2074-rom2-mission-1024/evidence/receipt-en.tsv)
gives each step's screenshot name and PNG SHA-256. Every text is an eye
read of the shot (crops at 2x or 3x).

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-148 | At 1024x768 the EN first mission's stats sheet shows the name line and 16 label lines from BODY to SPEED (17 lines in all); the mission game menu lists seven buttons from Save Game to Return to Game. | High / Medium | ● active (amended) | [EXP-2074](../experiments/EXP-2074-rom2-mission-1024/) |

### R2-ASSET-148

Steps k2.01, k2.04, k3.11.

The stats sheet below the portrait (R2-ENGINE-588), lines as drawn for
the new hero Aldor:

| Line | Left | Right |
|---|---|---|
| 1 | ALDOR | |
| 2 | BODY 40 | HEALTH |
| 3 | AGILITY 36 | 142/142 |
| 4 | MIND 25 | MANA |
| 5 | SPIRIT 17 | 0/0 |
| 6 | DMG 12-19 | ABSORB 4 |
| 7 | ATTACK 78 | DEFENSE 43 |
| 8 | SKILLS | RESISTANCE |
| 9 | BLADE 20 | FIRE 8 |
| 10 | AXE 0 | WATER 8 |
| 11 | BLUDGEON 0 | AIR 8 |
| 12 | PIKE 0 | EARTH 8 |
| 13 | SHOOTING 10 | ASTRAL 8 |
| 14 | WEIGHT 23.6 | |
| 15 | XP 7320 | |
| 16 | SIGHT 6.4 | |
| 17 | SPEED 19 | |

SKILLS and RESISTANCE are drawn in orange, the other labels in light
green.

The mission game menu box (MAIN MENU icon, R2-SESSION-221) lists Save
Game, Load Game, Game Options, Sound Options, Quest Objectives, End Quest
and Return to Game, top to bottom; the town-1 statue's box of
R2-ENGINE-569 lists five (no Game Options, Quest Objectives or End
Quest; Abort Game in their place).

Relation to existing claims. The body, agility, mind, spirit and blade
values and the health maximum equal the generator's opening values of
R2-SESSION-202.

**Confidence.** High for the presence of the sheet, the order of its
17 lines (the name line and 16 label lines from BODY to SPEED) and the
seven buttons (states that waited for input). Medium for
each number and word (eye reads of the small font).

**Evidence.** [EXP-2074](../experiments/EXP-2074-rom2-mission-1024/)

**Amended.** EN campaign missions at 640 by 480 and 1024 by 768 use the same seven controls and centred panel. The town uses five. High for this extension. [EXP-2409 Q33](../experiments/EXP-2409-runs-2e/EXP-2409.md#q33) gives the conditions and remaining limits.

## Mission-menu and item texts at 1024x768 as the EN original shows it

Runtime observation of the EN original `allods2.exe` launched with
`-1024` (EXP-2075 run L1). Texts are eye reads of the shots named by step;
the [receipt](../experiments/EXP-2075-rom2-screens/evidence/receipt-en.tsv)
gives each step's screenshot and PNG SHA-256.

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-150 | EN texts at 1024x768: the delete question, Game Options and Sound Options labels, the first quest objective, End Quest and Abort Game buttons, item captions and the first signpost's line. | Medium | ● active | [EXP-2075](../experiments/EXP-2075-rom2-screens/) |

### R2-ASSET-150

| Step | Where | Text as drawn |
|---|---|---|
| m1.02 | Save Game name field hover | ENTER A NAME FOR THE SAVED GAME |
| m1.08 | delete question | Are you sure you want to delete game 'exp75' ? · Yes · No |
| m1.15 | Game Options | Game Options · Game Speed · Day/Night changes · Smoothing · Shadows · Dynamic lighting · Object animations · Show Health · Display damage points · Tips · Alt. message colors · AutoCast for units: · Own · Allies · Neutral · Formation Mode: Off, Auto, On · Retreat Mode: Never, Low Health, Medium Health · AutoCast mode: Minimum, Average, Maximum · Ok · Cancel |
| m1.17 | Sound Options tracks in the mission | In Restless Waiting · Astral Threat · War of Druids · Tragedy of Battle |
| m1.19 | Quest Objectives | Quest Objectives and Hints: · Great Mage Skrakan · You must get to Rakhl-Uimoir tower and talk to Great Mage Skrakan. · Ok |
| m1.21 | End Quest box | Victory! · Exit to Main Menu · Exit to Windows · Return to Game |
| m1.32 | town Abort Game box | Exit to Main Menu · Exit to Windows · Return to Game |
| m2.07, m2.11 | buckler hover | BRONZE BUCKLER · DEFENSE +3 |
| m3.14, m2.26 | scroll hover | SCROLL OF HEAL · DAMAGE: 21-42 · RANGE: 7 |
| m2.13 | mission gold hover | MONEY |
| m2.01, m2.14 | empty or shop gold cell hover | YOUR HERO'S INVENTORY |
| m3.02, m3.04 | backpack end gems | SCROLL LEFT · SCROLL RIGHT |
| m2.28 | no hero selected | NO UNITS SELECTED (portrait) · NO HERO SELECTED (backpack row) |
| m2.06 | shop table hover | PUT ITEMS HERE TO BUY/SELL |
| m4.05 | first signpost box | To Great Mage Skrakan's Tower · Ok |

Menu labels draw one underlined letter each.

**Confidence.** Medium: eye reads of the small font, one shot each.

**Evidence.** [EXP-2075](../experiments/EXP-2075-rom2-screens/)

## First-mission signpost record and its event text

Derived measurements of the `10.alm` member of `scenario.res` and the
`text/mission10.txt` member of `main.res` in the owned EN and RU roots; no
member bytes.

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-152 | The first-mission signpost (10.alm Pointer id 42) selects event 19; `#event19` occurs once in each mission10.txt; the EN body's one text line equals R2-ASSET-150's drawn line, and the RU line is 23 bytes. | High / Medium | ✔ promoted (branch candidate) | [EXP-2077](../experiments/EXP-2077-rom2-signpost/EXP-2077.md) |

### R2-ASSET-152

`10.alm` is equal in both roots: 74298 bytes, SHA-256
`23d22542745ab0c101a60b2da5ea80b858eeb4e1840515bd8398ceb2ad9efeca`. Its
only Pointer (R2-ASSET-123) is the type-4 record id 42, kind 0x4a, x 3712,
y 10368: cell (14, 40), fraction (128, 128). No other type-4 record lies
within 3 cells. Its three 11c entries are equal: gate 1, node position 25;
24 of the 25 nodes before position 25 have signed dword +0x40 (operation)
below 0x10002 (node 0 has 0x10002), so Pointer +0x6c = 24
(R2-ENGINE-517). Node 25 (ID 26) has operation 2, type 1 and parameter 0 =
19: event 19 (R2-ENGINE-047), formatted as `event19` (R2-ENGINE-050).

| Root | mission10.txt | `#event19` at | Body | Body SHA-256 | Text line |
|---|---:|---:|---|---|---|
| EN | 9775 B | 9723 | 9733..9774, 41 B | `996f769ffa17beb25628a0a4073d3952da0bd2c23442d9a00f5bbf26df6d254f` | 29 B, `ec1b8c2b84796e4a8c595e730ba2de33716a482268e63db51d5094d9f4d8f9cc` |
| RU | 9390 B | 9342 | 9352..9387, 35 B | `003498ab2709b44c52a5aa93621934a78ad7703e18f30cbd8f332695b114bfff` | 23 B, `45572f371d4f992c17e4f02aa1a3303c76b41e78d983e5a1bc630e44edb8fdaf` |

Each body is one header line that begins with `<` and one text line, both
ended by CR LF. The EN text line is the 29 bytes of "To Great Mage
Skrakan's Tower", the line R2-ASSET-150 saw drawn in the box.

**Confidence.** High for the record, the node, the key counts, offsets,
lengths and hashes, and the EN equality. Medium that node 25 is the node the
Pointer runs (the node-to-slot step of R2-ENGINE-520) and that operation 2
parameter 0 is the event ID (R2-ENGINE-047).

**Unknown.** The RU line as the RU original draws it: no RU run was made.

## Spell row 29 names

`main.res` of the EN and RU installs, read through the repository archive
reader; RU bytes decoded as code page 1251.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-154 | ROM2 spell.txt line 28 names spell row 29: EN "Slow", RU "Замедление"; none of the 24 spells.txt hover lines in either root names it. | High | ● active | [EXP-2078](../experiments/EXP-2078-rom2-mission-load/) |

### R2-ASSET-154

`text/spell.txt` of `main.res` splits on CRLF into 30 lines in each of the
EN and RU roots (EN SHA-256
`33ab26bfa0d5ee632dac051cafca9d277650167fe423ca17bf2f429eb7102990`, RU
`8eb0fc59835ef1fbc575854506d6be98d250d3c3623d18019ba6b2b1bdb3d999`); line
28 is row 29 under the row r to line r-1 rule of R2-ENGINE-444.
`text/spells.txt` splits into 25 lines (EN
`8e2e1a3e9da40f74d44af7f84c6e2241ae966986098fc920c7e32d1b2a4b19c1`, RU
`9ba346dcd71347089ddb1562d284b42df60b631d724cb09ad033c13c65b31a8a`); for
each line the text before " (" was compared with every `spell.txt` line,
and none equals line 28 in either root.

**Confidence.** High: whole-file byte comparisons in both roots.

## Identity 21..30 rows and map literals

`world.res` of both roots, read through EXP-2047's `data.bin` walker, and
`scenario.res` of both roots, read through `tools/r2script`; numbers, row
names and SHA-256 only.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-160 | Both ROM2 world.res (one SHA-256) give identity 22 only to Humans Fighter_Hero (raw 10220) and hold no 10221..10229 row; the 46-map scripts of each root hold no 10220..10229 parameter and one 22 (map 96); 10001..10010 is withdrawn. | High | ● active (partially retracted, branch candidate) | [EXP-2080](../experiments/EXP-2080-rom2-iglez-join/) |

### R2-ASSET-160

Both `world.res` files have SHA-256
`863b15ce6a304263d9ed97ca14426db42e07825b91165b39d5adf4054d9dd8a9`. The
measure of a row:

- Humans: parameter 24, mapped to (w/10)%1000 when w is above 10000 (the
  template load's rule, R2-ENGINE-525);
- Units: the low word of parameter 55.

| Table | Rows | With the parameter | Identity in 21..30 |
|---|---:|---:|---:|
| Humans | 289 | 284 | 9 |
| Units | 241 | 180 | 0 |

| Humans row | Raw parameter 24 | Identity |
|---|---:|---:|
| `ManHorse_LanceShield` | 21 | 21 |
| `ManMage_Unarmed` | 23 | 23 |
| `ManMage_Staff` | 24 | 24 |
| `Start_MF`, `Start_FF`, `Start_MM`, `Start_FM` | 10210..10213 | 21 |
| `Fighter_Hero` | 10220 | 22 |
| `Mage_Hero` | 10230 | 23 |

No row holds raw 22 or a raw value in 10221..10229.

The r2script tables of the 46 maps per root were searched for parameters
holding 10001..10010 (R2-ENGINE-107's controlled literals for identities
21..30), 10220..10229 or 22. One parameter per root matches: map 96, check
list, operation 26, parameter slot 0, value 22, type 4. The EN and RU
results are equal.

**Confidence.** High for the counts, values and names in both roots. The
search covers parameter values only. A reference built at run time, or
through a unit record's template, is outside it.

**Amended.** R2-ENGINE-5801 corrects the clause on 10001 to 10010: the 46 map scripts of each root hold 347 type-4 slots with such a value (10001 158, 10002 103, 10003 86). The counts of the Humans and Units rows stand. The body's sentence "One parameter per root matches" holds for 10220..10229 and 22 only.

## First mission map planes and fog fields

`scenario.res:10.alm` of the EN and RU installs, read through the
repository resource and ALM readers.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-162 | ROM2 scenario.res:10.alm is byte-identical in EN and RU: version 1300, 80 x 80; byte plane 2 spans 0..127, plane 3 0..81; no type 1 word has 0x8000 or 0x4000; no type 5 entry has 0x8. | High | ✔ promoted (branch candidate) | [EXP-2081](../experiments/EXP-2081-rom2-fog-stamp/) |

### R2-ASSET-162

`scenario.res` differs between the roots (EN 5548580 bytes, SHA-256
`388c955f49c02ecfed765340ff3a5b3e8f37210e2c85c8d877bc04b949d60d7f`; RU
5549452 bytes,
`c19950690570d94b40c68acffd210cdab94c2a12b5d6ad5718730392c6b6e08b`); its
`10.alm` entry is 74298 bytes in both, SHA-256
`23d22542745ab0c101a60b2da5ea80b858eeb4e1840515bd8398ceb2ad9efeca`.

| Field | Value |
|---|---|
| version, W, H | 1300, 80, 80 |
| record order by typeId | 0, 1, 2, 3, 5, 11, 4, 9, 8, 6, 7, 10, 12 |
| type 1 words (6400) with 0x8000, 0x4000, 0xc000 | 0, 0, 0 |
| type 2 bytes, min and max | 0, 127 |
| type 3 bytes, min and max | 0, 81 |
| type 2 SHA-256 | `65788c11786050a685e789a7a0652455d460af5af1f2e0fb6214da4f9a3b078a` |
| type 3 SHA-256 | `e0238972bf618c0c64fcae451113489f8ebeb330081fdc0a9fcb9c39937e6aca` |
| type 2 cells within 20 of cell 11/41 unequal to that cell | 1206 |
| type 6 units | 29 |
| type 6 units within 20 cells of 11/41 | 6, all with owner byte 3, distances 16..20 |

Type 5 holds 8 records. u32 +0 is 1..8; +4/+8 are 0/0 in the first record
and 1/5000 in the others. Of the 16 u16 entries at +0x2c..+0x4a, entry k of
record k (k = 0..7) is 0x12 in records 0..6 and 0x10 in record 7; every
other entry is 0, 1 or 2. No entry has the value bit 0x8.

**Confidence.** High: whole-entry hashes and counts in both roots. The
names W, H, typeId and owner byte follow the ALM page's record layout.

## Units special-spell slots

The client `data/data.bin` inside `world.res` (RU read in full; both roots'
`world.res` have one SHA-256, R2-ASSET-160), read through the grammar of
R2-ASSET-029. Parameter n carries title n+1 (R2-ASSET-107): p48..p53 are
Spell 1, Probability 1 .. Spell 3, Probability 3, p54 Spell Power, p56
knownSpells.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-164 | In the one ROM2 data.bin, 38 Units rows, all .4 or .5, hold a Spell 1..3 above 0: 54 entries of 17 ids, Probability 10 (Spider 20) in slot 1, 1 and 3 in slots 2 and 3; 64 rows hold a knownSpells mask, none both. | High | ● active (branch candidate) | [EXP-2082](../experiments/EXP-2082-rom2-creature-aim/) |

### R2-ASSET-164

Of 241 Units rows, 180 have 62 values and 61 have none. A slot value of -1
counts as no spell (the loader tests above 0, R2-ENGINE-652): 142 rows have
Spell 1 = -1, 172 have Spell 2 = -1 and 172 have Spell 3 = -1. Each of these
base names has a slot spell at levels .4 and .5, and at no other level:

| Units base | Slot 1 (Probability) | Slot 2 | Slot 3 |
|---|---|---|---|
| Goblin_Pike | 29 Slow (10) | | |
| Goblin_Sling | 27 Shield (10) | | |
| Orc_Sword | 23 Teleport (10) | | |
| Orc_Bow | 20 Bless (10) | | |
| Ogre | 21 Haste (10) | | |
| Troll | 18 Stone Curse (10) | | |
| Bat_Sonic | 14 Darkness (10) | | |
| Ghost | 26 Drain Life (10) | | |
| Bee | 12 Invisibility (10) | | |
| Squirrel | 1 Fire Arrow (10) | | |
| Foot_Animated | 28 Curse (10) | | |
| Turtle | 9 Acid Stream (10) | | |
| F_Zombie | 6 Poison Cloud (10) | 18 (1) | 27 (3) |
| A_Zombie | 7 Blizzard (10) | 18 (1) | 27 (3) |
| F_Skeleton | 11 Prismatic Spray (10) | 26 (1) | 12 (3) |
| A_Skeleton | 14 Darkness (10) | 26 (1) | 12 (3) |
| Wolf | 16 Diamond Dust (10) | | |
| Spider | 6 Poison Cloud (20) | | |
| Dino | 5 Ice Missile (10) | | |

The 17 ids are 1, 5, 6, 7, 9, 11, 12, 14, 16, 18, 20, 21, 23, 26, 27, 28 and
29; no row holds 22 or an id above 29 in a slot. No row has Spell 1 at or
below 0 with Spell 2 or 3 above 0. 64 rows hold a knownSpells value other
than 0 and -1, and none of them holds a slot spell above 0. The Spells table
has 34 rows; rows 30..34 have no name and no value.

**Confidence.** High: committed derived rows that reproduce byte for byte;
EN equal by the `world.res` and `data.bin` hashes.

**Evidence.** [EXP-2082](../experiments/EXP-2082-rom2-creature-aim/RESULTS.md)

## Mission 40 persons and their sprite keys

The type-6 records of `scenario.res` `40.alm` through the field split of
R2-ASSET-119 (`w08` typeID, `d0c` flags, `d14` definition ID, `d18`
player); the Humans rows of `world.res` `data/data.bin` through the grammar
of R2-ASSET-029 (parameter 16 typeID, 17 face, 18 gender, 24 serverID, the
trailing item strings); the inline REG store `units/units.reg` and the keys
of `graphics.res`; `main.res` `text/globalmap.txt` and
`text/heropicture.txt`.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-172 | ROM2 `#title40` (EN The Astrologer, RU Звездочет.) matches 40.alm by number; of 108 type-6 records 35 carry flag 0x10 and Humans serverIDs 2104..2112 or 10230 (Mage_Hero, NPC 23), 73 flag 0 (units.reg types, no Units row read); EN = RU. | High / Medium | ● active (branch candidate) | [EXP-2086](../experiments/EXP-2086-rom2-villagers/) |
| R2-ASSET-173 | ROM2 units.reg gives person types 1, 8, 9, 10, 14, 23, 24 no Z key and the sprite files unarmed, axeman_sh, axeman_2hd, clubman, archer, mage, mage_st; heropicture.txt line 0 is unarmed; the selected keys exist; EN = RU. | High | ● active (branch candidate) | [EXP-2086](../experiments/EXP-2086-rom2-villagers/) |

### R2-ASSET-172

`#title40` is the only key with the EN label The Astrologer; its RU label is
Звездочет. `#title40` and 40.alm correspond by number: R2-ENGINE-434 formats
`#title%d` from a global-map record ID, and nothing read here shows that
record ID 40 loads the member `40.alm`. The shared NPC words support the
join: the map's placed NPC words 23, 694 and 2112 are the speakers of
`mission40.txt` (R2-ENGINE-679). The map census and the template census are
equal in both roots row for row.

| Humans row | serverID | Records | Player | typeID | face | gender | Item strings |
|---|---:|---|---:|---:|---:|---:|---|
| 2U_PeasantMale | 2108 | 25..29, 35 | 3 | 1 | 46 | 0 | none |
| 2U_PeasantFemale | 2109 | 30..34 | 3 | 1 | 13 | 1 | none |
| 2U_PeasantLeader | 2112 | 9 | 3 | 1 | 44 | 0 | Uncommon Silver Ring |
| 2F_PeasantGuard | 2110 | 10..17 | 3 | 10 | 45 | 0 | Wood Club |
| 2A_PeasantGuard | 2111 | 18..24 | 3 | 14 | 16 | 1 | Wood Short Bow |
| Mage_Hero | 10230 | 36 | 3 | 23 | 20 | 1 | Uncommon None Shoes, None Dress |
| 2F_Brigand2 | 2104 | 0, 39, 40 | 5 | 8 | 51 | 0 | Iron Axe, Leather Boots |
| 2A_Brigand2 | 2105 | 3, 4 | 5 | 14 | 17 | 1 | Wood Long Bow, Leather Boots |
| 2M_Brigand2 | 2106 | 2 | 5 | 24 | 15 | 1 | Uncommon Wood Shaman Staff |
| 2F_BrigandLeader2 | 2107 | 5 | 6 | 9 | 52 | 0 | Iron Two Handed Axe, Leather Boots |

Each record's `w08` equals its row's typeID. The NPC word of serverID 10230
is (10230 / 10) % 1000 = 23 (R2-ENGINE-072); the other rows keep their
serverID. Mage_Hero has ManaMax 70. Row names are internal and equal in both
roots. The other 73 records have `d0c` 0: types 66, 68, 69, 70, 73, 74, 75, 76,
99 and 103, players 2, 4 and 7; records 6..8 are type 99 with serverIDs 694
and 695. No Units row of `data.bin` was read for these 73 records; their
types are named from `units.reg` `DescText` (type 99 is a Necromancer), and
the flag-0 arm is the flag test of R2-ENGINE-038, read on RU only.

**Confidence.** High for the record and row values: committed derived rows
reproduced byte for byte. Medium for the record-to-row join: it is the
serverID match of R2-ENGINE-038, read on RU only. Medium for the
title-to-map join: a matching number, corroborated by the shared NPC words.

**Unknown.** The name the game shows for each person; `text/unitname.txt`
was not read.

**Evidence.** [EXP-2086](../experiments/EXP-2086-rom2-villagers/RESULTS.md), question 1.

### R2-ASSET-173

| units.reg | ID | Parent | File | `Files/File<n>` | InfoPicture |
|---|---:|---:|---:|---|---|
| Unit21 Unarmed Fighter | 1 | 3 | 21 | `humans\unarmed\sprites` | Bee |
| Unit4 Human AxeMan with shield | 8 | 3 | 4 | `humans\axeman_sh\axeman_sh` | AxeManSh |
| Unit5 Human AxeMan with 2-handed axe | 9 | 3 | 5 | `humans\axeman_2hd\axeman_2hd` | 2HAxeMan |
| Unit6 Human ClubMan | 10 | 3 | 6 | `humans\clubman\clubman` | ClubMan |
| Unit8 Human Archer | 14 | 3 | 8 | `humans\archer\archer` | Archer |
| Unit20 Unarmed Mage | 23 | 3 | 20 | `humans\mage\sprites` | Mage |
| Unit16 Human Mage | 24 | 3 | 16 | `humans\mage_st\mage_st` | Mage |

Unit0 (ID 3, Human Swordsman) has no Parent. Key `Z` occurs in three units
only: 70, 71 and 105, value 96. `Global/FileCount` is 60 and
`Global/UnitCount` 61.

`text/heropicture.txt` lines 0..25: unarmed, swordsman (1..4), swordsman2h,
clubman (6..9), axeman, axeman2h, mage_st (12, 13), pikeman (14..16),
axeman, axeman2h, archer (19, 20), xbowman, empty, Sonic Beam, Flame
Thrower, swordsman.

`graphics.res` holds `units/humans/<dir>/<name>.256` and `<name>b.256` for
the six human files above, `units/heroes/mage/` and
`units/heroes/mage_st/` `sprites.256` and `spritesb.256`, and the paperdoll
bodies `equipment/mfighter/44, 45, 46, 51, 52`, `equipment/ffighter/13, 16,
17` and `equipment/fmage/15, 20` (`.256`).

**Confidence.** High: committed derived rows reproduced byte for byte, equal
in both roots.

**Evidence.** [EXP-2086](../experiments/EXP-2086-rom2-villagers/RESULTS.md), questions 3 and 4.

## Support spell names and «Удача в бою»

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-176 | No node of ROM2 EN or RU main.res, patch.res or world.res and no htm, html or txt file of either install holds «удача в бою»; by meaning it names Bless, row 20, slot 5, RU «Благословение». | High / Medium | ● active (branch candidate) | [EXP-2088](../experiments/EXP-2088-rom2-held-marks/) |
| R2-ASSET-177 | ROM2 spell rows 4, 8, 13, 19, 20 and 27 are Protection from Fire, Water, Air, Earth, Bless and Shield in EN and RU spell.txt, at spells.txt slots 3, 15, 8, 20, 5 and 19 by equal names. | High | ● active (branch candidate) | [EXP-2088](../experiments/EXP-2088-rom2-held-marks/) |

### R2-ASSET-176

Needles, case-folded over cp1251 text: «удача в бою», «удача», «удач», «в
бою», «благослов», «магический щит», «защита от». Population per root: every
node of `main.res`, `patch.res` and `world.res`, and every `*.htm`, `*.html`
and `*.txt` file under the install (6 archives and 41 files in all). The
phrase has 0 hits. The «удача» and «удач» hits are mission and town
dialogue, the attack-accuracy help line of `text/main.txt`, two RU Manual
pages and the RU `readme.txt`; none names a spell.

Of the six spells, only Bless's hover line speaks of success in a blow: EN "Bless
(Homing)#Increases warrior's chances to do maximum damage with a hand-held
weapon", RU «Благословение (действует на цель)#Повышает воину шанс нанести
максимальный урон». The RU `readme.txt` describes «благословление» the same
way.

**Confidence.** High for the search over the named population. Medium for
the identity, which rests on meaning, not on a text that joins the phrase
to a row; the other 18 hover lines were not compared in RU. Editions, patches and fan translations outside the two installs
were not searched.

**Evidence.** [EXP-2088](../experiments/EXP-2088-rom2-held-marks/RESULTS.md), question 1.

### R2-ASSET-177

| Row | EN | RU | Slot | Kind, EN / RU |
|---:|---|---|---:|---|
| 4 | Protection from Fire | Защита от магии огня | 3 | Homing / действует на цель |
| 8 | Protection from Water | Защита от магии воды | 15 | Homing / действует на цель |
| 13 | Protection from Air | Защита от магии воздуха | 8 | Homing / действует на цель |
| 19 | Protection from Earth | Защита от магии земли | 20 | Homing / действует на цель |
| 20 | Bless | Благословение | 5 | Homing / действует на цель |
| 27 | Shield | Магический щит | 19 | Caster Only / действует на себя |

Row r is line r-1 of `text/spell.txt`; slot n is line n of
`text/spells.txt`, whose text before the parenthesis equals the row's name
in the same root. The six rows' identifiers are 16, 24, 34, 46, 48 and 62
(R2-ENGINE-445).

**Confidence.** High for the committed lines in both roots and the name
equality.

**Evidence.** [EXP-2088](../experiments/EXP-2088-rom2-held-marks/RESULTS.md), question 1.

## Spells records of data.bin and names of the other held-mark rows

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-178 | ROM2 world.res data/data.bin holds 29 named Spells records then 5 empty entries, equal in EN and RU; 14 carry an Effects string, and record k matches spell.txt row k by name except rows 2, 16 and 22. | High / Medium | ● active (branch candidate) | [EXP-2089](../experiments/EXP-2089-rom2-other-marks/) |
| R2-ASSET-179 | ROM2 spell rows 6, 12, 14, 15, 18, 21, 22, 24, 26, 28 and 29 are Poison Cloud, Invisibility, Darkness, Light, Stone Curse, Haste, Animate Dead, Heal, Drain Life, Curse and Slow in EN spell.txt, with the RU names of the card. | High | ● active (branch candidate) | [EXP-2089](../experiments/EXP-2089-rom2-other-marks/) |

### R2-ASSET-178

Record shape: CString name, u16 parameter count 22, 22 u32 values, CString
Effects (formats/rom2-databin). Both roots' `world.res` have SHA-256
`863b15ce6a304263d9ed97ca14426db42e07825b91165b39d5adf4054d9dd8a9` and its
`data/data.bin` node
`aa9952354f1cbc4329528dff49ed4a6d9c875877b3ce22fe2a1c48b12d3b84d6`; the 29
named records start at offsets `0x23cb3`..`0x2494a`. The last, Slow, ends at
`0x249bf`; the 20 bytes to the end of the node are zeros, which read as 5
empty entries of 4 bytes (empty name, parameter count 0, empty Effects), so
34 entries follow the stored count 35 (formats/rom2-databin).

| Record | Name | Effects |
|---:|---|---|
| 4, 8, 13, 19 | Protection from Fire, Water, Air, Earth | `protectionFire=+30: duration 30` and the like |
| 6 | Poison Cloud | `health=-2:continuous 8` |
| 12 | Invisibility | `Invisibility = ON` |
| 14 | Darkness | `scanRange=-2:duration 1` |
| 15 | Light | `scanRange=+2:duration 1` |
| 18 | Stone Curse | `"absorbtion=+5:duration 8,defence=-20:duration 8"` (the string is stored inside double quotes) |
| 20 | Bless | `toHit=+1:duration 30` |
| 21 | Haste | `speed=+2: duration 30` |
| 27 | Shield | `absorbtion=+5:duration 30` |
| 28 | Curse | `toHit=-1:duration 30` |
| 29 | Slow | `speed=-2: duration 30` |

The other 15 named records have an empty Effects string. Records 2, 16 and 22 are
named Fire Ball, Diamond Dust and Control Spirit where EN spell.txt rows 2,
16 and 22 read Fireball, Stone Missile and Animate Dead.

**Confidence.** High for the records and strings in both roots. Medium for
the join of records 2, 16 and 22 to those rows, which rests on order only.

**Evidence.** [EXP-2089](../experiments/EXP-2089-rom2-other-marks/RESULTS.md), question 1.

### R2-ASSET-179

| Row | EN | RU |
|---:|---|---|
| 6 | Poison Cloud | Ядовитый туман |
| 12 | Invisibility | Невидимость |
| 14 | Darkness | Тьма |
| 15 | Light | Свечение |
| 18 | Stone Curse | Каменное проклятие |
| 21 | Haste | Ускорение |
| 22 | Animate Dead | Перерождение |
| 24 | Heal | Исцеление |
| 26 | Drain Life | Вампиризм |
| 28 | Curse | Проклятие |
| 29 | Slow | Замедление |

Row r is line r-1, counted from 0, of `text/spell.txt` in each root's
`main.res` (EN node
`33ab26bfa0d5ee632dac051cafca9d277650167fe423ca17bf2f429eb7102990`, RU node
`8eb0fc59835ef1fbc575854506d6be98d250d3c3623d18019ba6b2b1bdb3d999`), as in
R2-ASSET-177.

**Confidence.** High for the committed lines in both roots.

**Evidence.** [EXP-2089](../experiments/EXP-2089-rom2-other-marks/RESULTS.md), question 1.

## Unit types' attack timing and selection boxes

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-180 | ROM2 units.reg is one file in EN and RU; mage types 23 and 24 have AttackPhases 6, AttackAnimTime 2 x 6, AttackDelay 8, ShootDelay 8, Center 64/78 and Selection 48, 48, 80, 90; 61 types are tabulated. | High / Medium | ● active (amended, branch candidate) | [EXP-2090](../experiments/EXP-2090-rom2-teleport/) |

### R2-ASSET-180

`units/units.reg` in EN and RU `graphics.res` has the same SHA256,
`335809b0672fdb796e8ae3399e176c7920167be8c7271b8abd7bbfaf76a0ac8a`
(`data/units-reg-inputs.tsv`). The reader takes the REG inline store of
R2-ASSET-006 and R2-ENGINE-614 (count at 0x10, 32-byte records from 0x18, type (flags & 0xe)
>> 1, type 3 an int array) and writes every section's ID, Parent, DescText,
File, Index, AttackPhases, Width, Height, CenterX, CenterY, SelectionX1, Y1,
X2, Y2, Palette, ShootDelay, AttackDelay, AttackAnimTime, AttackAnimFrame,
Homing and Projectile (`data/units-reg.tsv`). `data/teleport-unit-values.tsv`
resolves the scalar keys through Parent for the 61 types with an ID:

| Type | AttackPhases | AttackAnimTime sum | AttackDelay | ShootDelay | Center | Selection |
|---|---|---|---|---|---|---|
| 1 Unarmed Fighter | 7 | 14 | 0 | absent | 64, 78 | 48, 48, 80, 90 |
| 23 Unarmed Mage | 6 | 12 | 8 | 8 | 64, 78 | 48, 48, 80, 90 |
| 24 Human Mage | 6 | 12 | 8 | 8 | 64, 78 | 48, 48, 80, 90 |
| 71 Dragon | 7 | 14 | 8 | 8 | 80, 80 | 32, 32, 128, 128 |
| 107 WarSheep | 0 | none | 0 | absent | 64, 64 | 48, 48, 80, 90 |

The client loader EN `L2.03721` (RU `L2.03722`) reads each scalar through
`R2.0113` (unread) with a default: the parent's loaded field (type map
`L2.02969`) when Parent is not -1, else -1 for AttackPhases, Width, Height,
CenterX, CenterY and the four Selection keys, and 0 for ShootDelay and
AttackDelay (`L2.03824`, `L2.03825`). The table writes -1 where neither the
type nor an ancestor carries a key; for ShootDelay ("absent" above) the
loader's value is 0. It stores AttackPhases at type +0x1c, CenterX/Y at
+0x34/+0x38, Selection X1, Y1, X2, Y2 at +0x84..+0x90 (through `L2.01491`
and `L2.03826`), ShootDelay at +0x11c and AttackDelay at +0x120; +0x68 is the
length of the attack frame list built from AttackAnimTime and
AttackAnimFrame (R2-ENGINE-704). When a type has a Parent and its own
AttackAnimTime list is empty, the loader reads AttackAnimTime and
AttackAnimFrame again from the Parent's `Unit%d` section (`L2.03827`..
`L2.03828`; the section name is built from the Parent's type object at
`L2.03829`..`L2.03830`). Of the 61 types, 3 have no list of their own: types
4 and 2, whose Parent is type 3 with a list (sum 11), and type 107, which has
no Parent. The sum cells of those three are blank in
`data/teleport-unit-values.tsv`; the blank is the table's, which sums the
type's own list. AttackDelay is 0 for types 1, 2, 69, 74, 76, 103, 104, 106
and 107.

**Confidence.** High for the values read from the file and its equality in
both roots, and for the key-to-field stores in the EN loader. Medium for the
default rule: `R2.0113` returning its default for a missing key is inferred
from the call shape. High for the control flow of the Parent fallback, equal in both roots
(R2-ENGINE-708). Medium that types 2 and 4 therefore play type 3's 11
updates: the read of a key into a list is inferred from the call shape of
`L2.03128` (unread), and the Parent's section is its own section, so a
grandparent's list is not consulted by this read.

**Unknown.** The frame list of a type with neither a list of its own nor a
Parent, such as type 107 (AttackPhases 0, so it shows no cast).

**Format surface.** units.reg keys; `formats/rom2-reg/format.md`.

**Amended.** R2-ENGINE-7036: the number reader `R2.0113` and the list reader `L2.03128` are read. A missing key gives the default and leaves a list as it was.

**Evidence.** [EXP-2090](../experiments/EXP-2090-rom2-teleport/RESULTS.md), question 2.

## Shop cell plates, backs and font2 advances

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-182 | ROM2 graphics.res costs1..7 and costm1..7 are 60x10 24-bit with first drawn columns 45, 39, 33, 24, 18, 12, 3; backinvg/b/s are 80x80; font2.dat advances digits 4 ('1' 2), comma 1, space entry 0 (drawn width Medium); EN and RU are equal. | High | ✔ promoted (branch candidate) | [EXP-2091](../experiments/EXP-2091-rom2-shop/) |

### R2-ASSET-182

`graphics.res` members, each SHA-256 equal in EN and RU:

| Member | Size | Bits | First and last drawn column |
|---|---|---|---|
| `interface/costs1..7.bmp` | 60x10 | 24 | 45, 39, 33, 24, 18, 12, 3; last 59 |
| `interface/costm1..7.bmp` | 60x10 | 24 | the same columns |
| `interface/backinvg.bmp`, `backinvb.bmp`, `backinvs.bmp` | 80x80 | 24 | no pixel converts to 0 |

A drawn column holds a pixel that is not 0 after the 24-to-16-bit
conversion, by the 555 and by the 565 rule alike (R2-ENGINE-714). The
columns are those of the plate bitmaps; they say nothing about where a glyph's
ink lies.

`font2/font2.dat` holds 224 dword advances indexed by the mapped code
minus 0x20; map `R2.0060` returns codes below 0x80 unchanged, so the index is code
minus 0x20: '0' and '2'..'9' 4, '1' 2, ',' 1, space (entry 0) 0, '@'
(entry 32) 6. With spacing 2 a digit takes 6 px, '1' 4 px and a comma 3 px.
Space is the table entry; the width routine adds half of an image width for
entry 0 through the unread vtable +0x24 (`L2.03899`), so the drawn width of
a space is Medium (see the amendment of R2-ASSET-081).

**Confidence.** High for the headers, the columns, the advances and the
equality. Medium for the drawn width of a space.

**Evidence.** [EXP-2091](../experiments/EXP-2091-rom2-shop/RESULTS.md), question 5.

## Unit voice files

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-185 | ROM2 sfx.res holds unit voices as characters/<voice>/<gesture>/<n>.wav: EN 88 keys (gestures of six named voices, easy/hard/dead of twelve), RU 198 (gestures of twelve, easy/hard/dead of all eighteen voices). | High | ✔ promoted (branch candidate) | [EXP-2092](../experiments/EXP-2092-rom2-unit-voices/) |

### R2-ASSET-185

Census of the `characters/` keys of the installed `sfx.res` (EN 18,219,970
bytes, RU 25,041,450) against the names the voice init of R2-ENGINE-718
builds. EN / RU counts:

| Voice | select | attack | move | swarm | retreat, defend | pickup | easy, hard, dead |
|---|---|---|---|---|---|---|---|
| `m_`/`f_` + `fighter`, `mage`, `peasant` | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/1 each |
| aldor | 3/4 | 2/2 | 2/3 | 2/2 | 1/1 | 1/1 | 1/1 |
| sagita | 2/3 | 1/1 | 1/3 | 1/3 | 1/1 | 1/1 | 1/1 |
| hildarius | 2/3 | 1/1 | 1/3 | 1/3 | 1/1 | 1/1 | 1/1 |
| galinel | 2/4 | 1/1 | 1/2 | 1/3 | 1/1 | 1/1 | 1/1 |
| igles | 1/3 | 1/1 | 1/3 | 1/3 | 1/1 | 1/1 | 1/1 |
| dina | 1/4 | 1/1 | 1/3 | 1/2 | 1/1 | 1/1 | 1/1 |
| xbow | 0/2 | 0/1 | 0/3 | 0/2 | 0/1 | 0/0 | 1/1 |
| knight | 0/3 | 0/1 | 0/3 | 0/2 | 0/1 | 0/0 | 1/1 |
| druid | 0/2 | 0/1 | 0/2 | 0/3 | 0/1 | 0/0 | 1/1 |
| troll | 0/3 | 0/1 | 0/1 | 0/3 | 0/1 | 0/0 | 1/1 |
| orc | 0/3 | 0/1 | 0/2 | 0/3 | 0/1 | 0/0 | 1/1 |
| mage | 0/3 | 0/2 | 0/3 | 0/3 | 0/1 | 0/0 | 1/1 |

Every present numbered set starts at 1 without a gap and has at most 4
files. EN also holds `characters/aldor/defend/2.wav` and
`characters/aldor/pickup/2.wav`, which no built name reaches; every RU key is
a built name. EN files are 22050 Hz mono, 35 PCM 16-bit and 53 with format
tag 2 at 4 bits; RU files are all PCM 16-bit, 22050 Hz mono. No `speech.res`
key in either root lies under a voice-name directory.

**Confidence.** High: the complete key lists of both archives were read.

**Evidence.** [EXP-2092](../experiments/EXP-2092-rom2-unit-voices/RESULTS.md), question 2.
**Format surface.** `sfx.res` keys; `formats/rom2-res/format.md`.

## Druids' town speakers, fallback bodies and route-map scripts

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-187 | ROM2 graphics.res (EN = RU) holds 116 equipment keys, fmage 1..20, mmage 1..20, ffighter 1..22, mfighter 1..54 (High); that a fallback speaker has a body only for N = 81..100 also needs the open's name-to-key step (Medium). | High / Medium | ✔ promoted (branch candidate) | [EXP-2094](../experiments/EXP-2094-rom2-druids-state/) |
| R2-ASSET-188 | In ROM2 text/town.txt Druids' talks 70, 71 and Kaarg talks 61..63 name speakers 21, 22 or 23 (EN = RU), seven other town keys differ EN/RU; mission 60 event1 names 21, 22, 23; four mission keys differ and three are RU-only. | High | ✔ promoted (branch candidate) | [EXP-2094](../experiments/EXP-2094-rom2-druids-state/) |
| R2-ASSET-189 | In the 14 ROM2 route maps (21, 30..32, 40..43, 50..53, 60, 80) the only opcode-35 node is map 50's 780 = 1 and opcode-36 nodes take values 1..4; action header words and selected parameters are EN = RU; triggers differ in maps 42, 52, 74. | High | ✔ promoted (branch candidate) | [EXP-2094](../experiments/EXP-2094-rom2-druids-state/) |

### R2-ASSET-187

Key census of `graphics.res` with pattern `equipment/<dir>/<name>` (one
level), EN `5d22e7e4835347082052366d59b91c582fefb295141f1b8c0d1b6d7fe2c2817c` and RU
`3b4fa796838cd756a4b20bdaacb9d9362b0795e538b3c97176ef936e634cf3e1`:
116 keys per root (22 + 20 + 54 + 20), equal names, sizes and SHA-256.
Every name is `N.256`: `ffighter` 1..22, `fmage` 1..20, `mfighter` 1..54,
`mmage` 1..20, with no gap. The fallback actor of R2-ENGINE-582 uses
`fmage` and N-80 (R2-ENGINE-730), so the census holds a key for its body
only for N = 81..100; for 21, 22 and 23 the names `fmage\-59.256`,
`fmage\-58.256`, `fmage\-57.256` have no key of that form.

**Confidence.** High that `equipment/fmage/<N>.256` exists only for N =
1..20 in this one-level census of `graphics.res`, both roots. Medium that a
fallback speaker outside 81..100 has no body: the open's mapping from the
built name to an archive key sits in the unread registry lookup `L2.03657`
(R2-ENGINE-729). Keys deeper than one level below a class directory, other
archives and loose files were not searched.

**Evidence.** [EXP-2094](../experiments/EXP-2094-rom2-druids-state/RESULTS.md), question 3.

### R2-ASSET-188

Header census of `main.res` `text/town.txt` (all `npc<N>talk<T>` keys) and
of every key of `text/mission60.txt`, `text/mission70.txt` and
`text/mission71.txt`, EN and RU; npc= value x count:

| Key | EN | RU |
|---|---|---|
| `npc680talk70` | 22x1 23x1 680x7 | equal |
| `npc681talk71` | 21x5 681x6 | equal |
| `npc5talk79` | 5x2 21x1 22x1 | equal |
| `npc677talk83` | 23x1 677x2 | equal |
| `npc2006talk61` | 22x2 2006x3 | equal |
| `npc22talk62` | 21x2 22x4 23x1 | equal |
| `npc2109talk63` | 21x5 22x2 23x2 2109x7 | equal |
| mission 60 `event1` | 21x4 22x2 23x1 | equal |
| mission 60 `event2` | 22x1 23x1 | 23x2 |

Other differences. `text/town.txt` has 136 `npc*talk*` keys in EN and 134
in RU; seven keys differ: `npc2003talk92` (EN 12 headers, RU 13),
`npc2005talk103` (10, 16), `npc2022talk84` (6, 7), `npc2111talk42` (14,
15), `npc22talk40` (25, 28), and EN-only `npc2006talk110` and `npc520talk7`.
Missions: mission 70 `event3` and `event6`, mission 71 `event2` (EN names
22 once, RU not) and RU-only mission 71 `event10..12`.

**Confidence.** High for the census; that the npc= value is the number the
page passes is R2-ENGINE-582's Medium.

**Evidence.** [EXP-2094](../experiments/EXP-2094-rom2-druids-state/RESULTS.md), question 3.

### R2-ASSET-189

`tools/r2script` over the 46 maps of each root (`scenario.res` EN
`388c955f49c02ecfed765340ff3a5b3e8f37210e2c85c8d877bc04b949d60d7f`, RU
`c19950690570d94b40c68acffd210cdab94c2a12b5d6ad5718730392c6b6e08b`). Route maps: 21, 30, 31, 32, 40..43, 50..53,
60, 80. Opcode 35: map 50 action index 33 (ID 34), slot 780, value 1. Opcode 36: 52 nodes
per root with first values 1..4 and second 1 or 2; map 32, 43 and 51 have
none. Per-map opcode counts are in the evidence. Ignoring name hashes, the
node header words of all action and check nodes and the parameters of the
nodes `r2script` selects (actions 35 to 39, checks 23 to 27 and word 65538)
are
equal EN/RU; the parameters of the other nodes are not written and were
not compared. 7 trigger rows differ (map 42: 2, map 52: 3, map 74: 2).

**Confidence.** High for the population. The meaning of opcodes other than
35/36 is not assigned; party joins, item grants and hero changes by script
are Unknown.

**Unknown.** The lasting effects of the other opcodes. A run of the
original through missions 30 to 50 with the party and items recorded after
each settles it.

**Evidence.** [EXP-2094](../experiments/EXP-2094-rom2-druids-state/RESULTS.md), question 2.

## Party identity 23 in maps, scripts and texts

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-190 | Of the type-6 records of 46 maps per ROM2 root only 40.alm record 36 (10230, player 3) holds 23 or 10230..10239; no selected script parameter does; npc=23 headers occur in missions 40, 43 (EN), 50..110 and 10 town keys. | High | ✔ promoted (branch candidate) | [EXP-2096](../experiments/EXP-2096-rom2-member-23/) |

### R2-ASSET-190

- Maps: every `.alm` member of `scenario.res` (EN
  `388c955f49c02ecfed765340ff3a5b3e8f37210e2c85c8d877bc04b949d60d7f`, RU
  `c19950690570d94b40c68acffd210cdab94c2a12b5d6ad5718730392c6b6e08b`) through the EXP-2068 walker:
  46 maps per root, every size check passing, 4212 type-6 records EN and 4234 RU. One record per
  root has its definition word in {23, 10230..10239}: `40.alm` record 36, definition 10230
  (`Mage_Hero`), flag 0x10, player 3, type 23; EN = RU (R2-ASSET-172).
- Scripts: `tools/r2script` writes 4180 parameters per root (selected nodes only, R2-ASSET-189);
  none equals 23, 10003 or 10230..10239.
- Texts (`main.res` EN `27b841ab71e6132eff7acc4fb75a6a2294260c0696b93ceec7f96773fae2d857`, RU
  `d51b031c9fbc09d2b15bca837c615619d7987fa09f6daa3c2ef248b86cb4c3e2`): headers holding `npc=23`
  occur in mission 40 events 11..14, mission 43 event 8 (EN only), every mission from 50 to 110
  except 61, and none in missions 10..32, 41, 42. Town keys: `npc23talk49`, `kaargwoman60`,
  `npc22talk62`, `npc2109talk63`, `npc680talk70`, `npc677talk83`, `npc681talk91`,
  `npc2006talk100`, `npc6accept70`, `npc2019talk53` (13 headers, both roots). The `npc=23` counts
  differ EN/RU in missions 40, 43, 50, 60, 62, 71, 84, 92 and 103.

**Confidence.** High for the population read. Parameters of unselected script nodes are not
written, so a script that adds identity 23 through another opcode is not excluded.

**Evidence.** [EXP-2096](../experiments/EXP-2096-rom2-member-23/RESULTS.md), question 1.

## Map 50 trigger for bank 780

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-192 | In both ROM2 roots map 50's trigger 24 is the one trigger running action 34 (instant 35, bank 780 = 1), beside actions 35 and 43, under check 34 (opcode word 4) against check 17 (word 65538). | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2097](../experiments/EXP-2097-rom2-inn-offer-gates/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-ASSET-192

`tools/r2script` over the 46 installed maps of each root's `scenario.res` (EN 5548580 bytes, RU
5549452 bytes). In `50.alm`:

| Row | Values (EN = RU) |
|---|---|
| trigger index 24 | left0 check 34, right0 check 17, compare0 2; actions 35, 34, 43; word 0xb4 1 |
| action 34 (index 33) | opcode 35; parameters 780, 1 |
| actions 35, 43 (indexes 34, 42) | opcode word 2 |
| check 34 (index 33) | word 4, word48 1; the census writes no parameters for this unselected node |
| check 17 (index 16) | word 65538 (low 2, high 1); parameters 0 |

No other map-50 trigger lists action 34. Over both roots' maps, action 34 of map 50 is the one
instant-35 node with target 780 (R2-SESSION-114 counts four instant-35 nodes per root).

**Confidence.** High for the rows, read by the census tool in both roots. Unknown for what
check 34 with opcode word 4 and its parameters test and what compare 2 means, so for whether the trigger fires in
play.

**Unknown.** Whether unit 44 becomes healthy before a scan in a particular playthrough.

**Amended.** EN mission 50 can add 52 if unit 44 reaches positive health at a scan before departure. The initial zero does not unlock it. [Static case 22](../experiments/EXP-2407-runs-2c/EXP-2407.md#q22) (Medium).

**Evidence.** [EXP-2097](../experiments/EXP-2097-rom2-inn-offer-gates/RESULTS.md), question 3.

## Spellbook hover names against spell rows

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-198 | The ROM2 spellbook hover name of slot s equals spell.txt line table[s]-1 for all 24 slots in RU and 23 in EN; EN slot 17 (row 22) is that line with one letter added, a spelling variant. | High | ✔ promoted (branch candidate) | [EXP-2101](../experiments/EXP-2101-rom2-spellbook-slots/) |

### R2-ASSET-198

For each root, `main.res` `text/spells.txt` line s up to the first `" ("` was compared byte for
byte with every `text/spell.txt` line (`out/texts.tsv`, hashes only; `out/slots.tsv` columns
`hover_matches_line` and `row_minus_1`). In RU each of slots 0..23 matches exactly the line
table[s]-1, the line R2-ENGINE-444 gives row table[s]. In EN slots 0..16 and 18..23 do; slot 17
matches no line byte for byte. Its hover name is 13 bytes and the line of row 22 is 12; one ASCII
letter is deleted from the hover name at index 7 to reach that line (edit distance 1), and no other
`spell.txt` line is at distance 1 (`out/variant.tsv`; `evidence/variant.py` reads `main.res` once and
writes lengths, the edit and a byte class, no text). The 30 `spell.txt` line hashes of each root are
distinct. The slot table is the one the code uses (R2-ENGINE-766), so this establishes at High the
slot-to-row join that R2-ENGINE-444 held at Medium, for 47 exact slot names and, through the one-letter
variant, for EN slot 17.

**Confidence.** High for the byte comparisons and for the distance. That the EN slot 17 name is a
spelling variant of the line of row 22, and not another spell, is a reading of distance 1 to that line
alone, with the equal slot table and the exact RU name for the same slot beside it.

**Evidence.** [EXP-2101](../experiments/EXP-2101-rom2-spellbook-slots/RESULTS.md), question 1.

## Undead Units rows and spell 22 templates

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-202 | ROM2 data.bin Units rows 136..157 (F_Zombie, A_Zombie, F_Skeleton, A_Skeleton, M_Skeleton) are the 22 rows with typeID 82..98; F_Zombie.1, F_Skeleton.1 and Ghost are rows 136, 145 and 99, each name unique. | High | ● active (branch candidate) | [EXP-2105](../experiments/EXP-2105-rom2-spell22-raise/RESULTS.md) |

### R2-ASSET-202

The client `data/data.bin` in `world.res` (one SHA-256 in EN and RU; Units and Humans rows equal)
holds 241 Units rows of 62 values; parameter n carries title n+1 (R2-ASSET-107), typeID is
parameter 29 and serverID parameter 55. The rows with typeID 82..98 are 136..157: F_Zombie.1..5
(82..85), A_Zombie.2..5 (86..88), F_Skeleton.1..5 (89..92), A_Skeleton.1..5 (93..96) and
M_Skeleton.3..5 (97, 98). The 289 Humans rows carry typeID 1, 3..5, 7..15, 17..21, 23 and 24.

| Parameter | Ghost (99) | F_Zombie.1 (136) | F_Skeleton.1 (145) |
|---|---:|---:|---:|
| body, reaction, mind, spirit | 0, 10, 30, 50 | 40, 25, 5, 10 | 30, 35, 5, 10 |
| healthMax, HP regeneration | 50, 200 | 100, 100 | 80, 100 |
| speed, scanRange | 10, 6 | 16, 5 | 20, 6 |
| physical min, max, toHit, defence, absorbtion | 1, 8, 40, 50, 2 | 6, 12, 40, 60, 4 | 8, 16, 50, 45, 2 |
| protection fire, water, air, earth, astral | 0, 50, 0, 100, 0 | 0, 50, 0, 30, 0 | 30, 0, 50, 0, 0 |
| resistance blade, axe, bludgeon, pike, shooting | 0, 0, 0, 0, 0 | 30, 75, 0, 50, 50 | 50, 0, 75, 30, 50 |
| typeID, movementType, See invisible, XPvalue | 69, 2, 2, 120 | 82, 1, 1, 240 | 89, 1, 1, 330 |
| serverID | 628 | 657 | 664 |

The rows are data facts. That they are the rows the loader delivers rests on the binding of the
loader index to the data.bin ordinal (R2-ENGINE-754), Medium.

**Evidence.** [EXP-2105](../experiments/EXP-2105-rom2-spell22-raise/RESULTS.md), question 3.

## Client item records in itemname.pkt

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-207 | ROM2 world.res data/itemname.pkt holds 491 item records, equal in EN and RU: u16 ID, flag byte +4, length +6, attribute data; flag bit 0x2 is clear on 84 IDs (cloth armour, staffs, books, quest items). | High / Medium | ● active (branch candidate) | [EXP-2109](../experiments/EXP-2109-rom2-shop-shelves/) |

### R2-ASSET-207

Layout as client loader `L2.04786` (EN) walks it after `itemname.bin`: a
9-byte header, then per record a u16 item ID at +0, a flag byte at +4, a
byte at +5, a length byte L at +6 and L bytes of attribute data from +7;
the next record starts at +7+L. The 491 records end at byte 7763, the
payload's size, in both locales; every field but the names agrees. The
loader keys the records by ID in table `L2.04787` and, for kind 0xe
(MagicItems), replaces the value at +8 with MagicItems column 0 of row
ID&0xff.

Flag values by kind ((ID>>8)&0xf):

| Kind | 0x02 | 0x04 | 0x06 | other |
|---|---|---|---|---|
| 1 weapon | 141 | 13 (Staff, Shaman Staff) | | |
| 2 shield | 37 | | | |
| 4 ring, 5 amulet | | | 25 | |
| 6..12 armour | 132 | 47 (material 15: hats, caps, robes, dresses, cloaks, capes, gloves, shoes) | | |
| 14 MagicItems | | | | 0x07 13 potions and Quest Treasure, 0x17 58 scrolls, 0x05 5 books, 0x01 19 quest items |

The attribute data is the sequence client `L2.04788` reads: a tag byte,
then a u32 for tag 1 (price) or one byte for any other tag. For an item the
server sends without effects the record's tag-1 value is the price the
shop cell shows (R2-ENGINE-798). Of the 114 category 0 and 1 town-1
admitted equipment keys (R2-ENGINE-264), 25 show 1 more than their server
admission price (for example 2 and 3, 43 and 44, 112 and 113) and none
less. The four category 2 keys are enchanted staffs, always sent with
effects, and show the server's price (2 of the four have a record price 1
higher; derived/town1-shown-en.tsv). The flag byte of an item in the
decoder's third arm is as sent (0 or 0x40), so bit 0x2 comes only from the
record (R2-ENGINE-798).

**Confidence.** High for the layout, the counts and the EN/RU agreement
(the walk ends exactly at the payload end). Medium for any meaning of the
flag bits beyond the client shop comparator's use of bit 0x2.

**Evidence.** [EXP-2109](../experiments/EXP-2109-rom2-shop-shelves/), question 3.

## Speech archive keys and dialogue speech headers

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-208 | ROM2 speech.res holds 1133 EN / 1135 RU keys: 742 / 734 requested by town dialogue pages, 379 / 381 of shop formats, 12 / 20 no route requests; none requested is missing after the census's `\` to `/` and case fold (lookup unread, Medium). | High / Medium | ✔ promoted (branch candidate) | [EXP-2110](../experiments/EXP-2110-rom2-speech/) |
| R2-ASSET-209 | In the ROM2 dialogue files only town.txt sections carry a speech family (EN 176 of 188, RU 174 of 186); other files request none through this page route (census Medium); one RU header, no EN header, has sound=. | High | ● active (branch candidate) | [EXP-2110](../experiments/EXP-2110-rom2-speech/) |

### R2-ASSET-208

Keys of the `speech.res` archive of each root, grouped by digit pattern in
30 patterns: `about`, `accept`, `reject`, `talk` and `town` with letters `t`,
`a`, `f`, `m`, `s`, and `shop`, `shop_druid`, `shop_kaarg` with `books`,
`effects` and `s#i#p#`. A key is requested when the replay of the dialogue
page (R2-ENGINE-802) names it; it matches the shop formats of R2-ENGINE-803
or neither.

The unreachable keys and their causes:

| Keys | Root | Cause |
|---|---|---|
| `talk/0021{a,f,m,s}063p11`, `talk/0022{a,f,m,s}063p12` | both | `npc2109talk63` has no `part=10` |
| `talk/0023t063p09` | both | a second `part=9` header |
| `accept/0022t081p06` | EN | no section requests it |
| `accept/0022t100p99` | EN | no EN `sound=` header names it |
| `shop/s01i9p2` | EN | `%.2d` cannot give one digit |
| `talk/0021{a,f,m,s}110p05`, `talk/0022t110p0{2,4}`, `talk/2006t110p0{1,3,6}` | RU | no section `npc2006talk110` |
| `talk/0520t007p01` | RU | no section `npc520talk7` |
| `town/0097t010p01` | RU | `plagatguard` gives number 000 |

Request rows against keys: EN 743 rows name 742 keys, because
`accept/0022t100p02.wav` is requested by two sections; RU 734 rows name 734.

**Confidence.** High for the key population and the replay's results (counts).
Medium that every requested name is present in the archive for the lookup the
client makes: the census compares the name after mapping `\` to `/` and
folding case, while the file test body `L2.03656` and normaliser `L2.04013`
only copy the name (through `L2.04824` when `L2.04825` is set) and `L2.03657`
reaches the archive through unread callees (`L2.04826`, `L2.04827`,
`L2.04828`); this covers all 742 EN and 734 RU names. Medium that the
shop-pattern keys are reachable (item numbers from unread helpers).

**Evidence.** [EXP-2110](../experiments/EXP-2110-rom2-speech/RESULTS.md), question 2.
**Format surface.** dialogue text; `formats/rom2-text/format.md`.

### R2-ASSET-209

Sections are line-leading `#` keys of `text/globalmap.txt`,
`text/town.txt`, `text/quest.txt` and the 46 `text/mission*.txt` files of
each root's `main.res`. Family sections of `town.txt`: EN talk 47, about 7,
accept 41, reject 41, keeper 12, man 18, guard 10; RU the same but talk 45
(RU lacks `npc2006talk110` and `npc520talk7`). Twelve sections per root
carry no family. No family section's key meets another section first in the
substring find of R2-ENGINE-050. No header that requests a name carries
`npcalive=` or `npcdead=`. The one `sound=` header is RU `npc5accept100`
part 2.

**Evidence.** [EXP-2110](../experiments/EXP-2110-rom2-speech/RESULTS.md), question 1.

## ROM2 Teleport unit values

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-210 | Two EN/RU Units rows (>=54 parameters, spell id 23) store tokenSize/movementType 1; shorter rows unsearched. | High | ● active | [EXP-2111](../experiments/EXP-2111-rom2-spell-tests/) |

### R2-ASSET-210

The existing world.res/data.bin grammar parses 241 Units rows in each root.
The selection requires at least 54 numeric parameters and value 23 in
parameter 48,50 or 52. Exactly two selected rows are emitted: ordinal 77
Orc_Sword.4 and 78 Orc_Sword.5. Both roots store p31=1, p32=1, p29=80,
and p48,p50,p52=23,-1,-1. Measured titles call p31 tokenSize, p32
movementType and p29 typeID. This is an authored-value measurement, not
runtime proof that all later instances retain those fields.

**Confidence.** High for this two-file population, exact rows, titles and
counts, regenerated twice and reproduced twice as raw Git blobs. Full input
SHA256 values and member sizes are in out/inputs.tsv. The grammar is reused
from the ROM2 data instrument; no new stored layout is inferred.

**Unknown.** Shorter rows were not searched for partial spell slots by this
instrument; R2-ASSET-164 supplies the earlier shipped slot-carrier census.
Runtime mapping and later mutation do not follow from the
titles alone; R2-ENGINE-777 and R2-ENGINE-809 state the loader/mask link and
its Medium scope. No save or runtime instance was read here.

**Evidence.** [EXP-2111](../experiments/EXP-2111-rom2-spell-tests/RESULTS.md), ordered question 2.

## Treasure and adamantine map names

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-215 | ROM2 globalmap #title21 and #title31 name maps 21 and 31 Разбойничий клад / The Brigands Camp and Адамантиновые рудники / Adamantium Mines; no RU title contains сокровищ or шахт. | High | ✔ promoted (branch candidate) | [EXP-2125](../experiments/EXP-2125-rom2-quest-machine/RESULTS.md) |

### R2-ASSET-215

Population: every `text/*.txt` member of `main.res` in each root, read through the
R2-ENGINE-049 substring rule, with a case-folded substring census (cp1251) of the needles
сокровищ, адамант, шахт, клад (RU) and treasure, adamant, mine (EN). Section hits are
published per member and section in the evidence.

- Titles: RU #title21 holds клад, #title31 адамант; EN #title31 holds adamant and mine. No
  #title section holds сокровищ, шахт or treasure.
- сокровищ (RU, 17 hits) and treasure (EN, 34) occur in missions 21, 63, 84 and 86, in
  quest.txt `#treasureally`, `#treasureenchant`, `#treasureitem`, `#treasuremoney`,
  `#treasurexp`, and in itemname.txt and itemserv.txt; EN also in mission 20 `#event6` and
  globalmap `#briefing21`. Mission 21's `#subobjective1` holds the word in both roots.

**Confidence.** High for the census over this population; a substring census also counts
words that merely contain a needle (клад: 40 RU hits).

**Evidence.** [EXP-2125](../experiments/EXP-2125-rom2-quest-machine/RESULTS.md)

## NPC name lines and headman placements

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-218 | ROM2 main.res npcnames.txt has 2371 lines (EN 2030 empty, RU 2021): 0..19 Mercenary / Наемник (RU 6 Катапульта), 20..26 hero/companion names, 2107..2110 Peasant (RU Крестьянин, Крестьянка, Крестьянин, Крестьянка), 2111 Elder / Староста. | High | ● active (branch candidate) | [EXP-2127](../experiments/EXP-2127-rom2-names-voices/RESULTS.md) |
| R2-ASSET-219 | Each ROM2 root's 46 scenario.res maps hold 34 type-6 placements of Humans row 2U_PeasantLeader (ordinal 221) on 20 maps, all with d14 = 2112; the row's parameter 16 is 1 (unitname line 1). | High / Medium | ● active (branch candidate) | [EXP-2127](../experiments/EXP-2127-rom2-names-voices/RESULTS.md) |

### R2-ASSET-218

Zero-based CRLF line indexes of `main.res` `text/npcnames.txt` (EN member
SHA256 `f3d3f5b08099da4fd9aa032860e1842ee222b6cf0e85ae1d230474d73e8df3a1`, RU
`785495aa6e6183a9e3cdc93aef1f6f6e73a61af7f4521bbcb116714d0a1eff7c`), RU decoded
as cp1251. Labels for the indexes this experiment names:

| Line | EN | RU |
|---|---|---|
| 0..5, 7 | Mercenary | Наемник |
| 6 | Mercenary | Катапульта |
| 20, 23 | Aldor | Альдор |
| 21, 22 | Igles, Dina | Иглез, Дайна |
| 24, 25, 26 | Sagita, Gildarius, Galinel | Сагита, Гильдариус, Галенель |
| 28, 1999 | Skrakan | Скракан |
| 96, 206, 516 | (empty) | П.Стражник, Арбалетчица, Волшебница |
| 2000 | Requirt | Рекрут |
| 2107, 2109 | Peasant | Крестьянин |
| 2108, 2110 | Peasant | Крестьянка |
| 2111 | Elder | Староста |
| 2112 | Knight | Рыцарь |
| 2116 | Leader | Командир |

Lines 8..19 were not labelled; their EN and RU lengths and SHA256 equal line 0's
(`derived/texts/*-npcnames.tsv`). The headline's `Peasant` is the EN text for
lines 2107..2110; the RU texts are in the table.

**Confidence.** High: both roots' tables read whole by the R2-ASSET-145 line
rule.

**Evidence.** [EXP-2127](../experiments/EXP-2127-rom2-names-voices/RESULTS.md), question 2;
`derived/texts/en-npcnames.tsv`, `ru-npcnames.tsv`.

### R2-ASSET-219

Every type-6 record of every `.alm` member of `scenario.res` was walked with
the committed EXP-2068 walker and joined by the person-arm rule
(R2-ENGINE-742) to the highest-ordinal Humans row whose parameter 24 equals
d14, or to the Units row whose parameter 55 does. EN: 4212 records on 46 maps
(605 person, 3607 units); RU: 4234 (605, 3629); every record joined. 42 of the
46 maps are byte-equal across the roots; headman maps 42 and 52 differ (map version
EN 1600, RU 1300), and their headman records carry equal fields.

The 34 `2U_PeasantLeader` placements, map:record, equal in both roots: 20:12,
21:19, 30:5, 30:13, 31:0, 40:9, 42:3, 42:4, 43:54, 52:0, 61:4, 71:60, 73:2,
73:13, 75:4, 75:15, 85:0, 92:9, 92:18, 93:20, 93:21, 93:22, 94:3, 94:19, 94:20,
95:3, 95:18, 95:20, 96:3, 96:19, 96:20, 102:5, 103:96, 103:97. Each has d14 =
2112 and d10 = 0; d18 is 2 (8), 3 (13), 4 (4), 5 (5), 6 (1) or 7 (3); d1c is 0
(30), 1 (3) or 2 (1). Row 221's parameter 16, which R2-ENGINE-578 reads as
typeID, is 1; `unitname.txt` line 1 is 7 bytes EN, 10 bytes RU (R2-ASSET-145:
Peasant, Крестьянин).

On the 20 maps the other 316 person placements carry their rows' words; 8 of
them point to empty `npcnames.txt` lines (A_Knight3 1052 x2, F_Knight3 1051
x3, H_Knight3 1053 x1, U_FemalePeasant4 1086 x2). For every units-arm
placement of either root, line (d14 low 16) - 1 is empty.

**Confidence.** High for the census of the installed maps and the field
values. Medium for the join (R2-ENGINE-742) and for parameter 16 as typeID
(R2-ENGINE-578 shows it for three rows).

**Evidence.** [EXP-2127](../experiments/EXP-2127-rom2-names-voices/RESULTS.md), question 2;
`evidence/summary.txt`, `derived/maps/*-units.tsv`, `*-units-members.tsv`.

## Item-record speech projection

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-212 | Each ROM2 root's 491 itemname records project 852 distinct shop speech names: 283 keys present and 569 absent; this is not a census of shop-admitted or mutated items. | High / Medium | ✔ promoted (branch candidate) | [EXP-2121](../experiments/EXP-2121-rom2-voices/RESULTS.md) |

### R2-ASSET-212

For each root, the native directory instrument reads speech.res keys and
the 491 world.res:data/itemname.pkt records. The item payload is 7763
bytes, SHA256 932a2491ecb40b7e65f219e6528d72f4d866cf9f1bf0cac54ec5cc0bf0d33ad5
in both roots. The text analyzer applies R2-ENGINE-862's formulas to
each record under shop, shop_druid and shop_kaarg, and p=1,2,3 when no
effect/book is found. It forms 852 distinct lowercase slash-relative
names, 283 present and 569 absent in each root's key set. Effect tags
are 2,3,4,5,6,8,9,11; no nonzero book value occurs in this projection.

**Confidence.** High for these derived counts over the committed record
and key tables. Medium as coverage of real shop requests: admission,
decoded books and mutated attributes are not modeled. This neither
proves universal native key coverage nor 569 actual failed requests.

**Unknown.** Every name the actual shop can form on admitted live items.

**Evidence.** RESULTS question 1; derived inputs.tsv,
en/ru-item-speech-fields.tsv, en/ru-speech-keys.tsv,
record-speech-names.tsv, record-speech-summary.json, shop-keys.tsv;
evidence/analyze.py.

[EXP-2121](../experiments/EXP-2121-rom2-voices/RESULTS.md).

## Units treasure parameters

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-224 | ROM2 Units parameters 38..44 are treasure.1 Gold, treasureMin.1, treasureMax.1, treasure.2 Item, treasureMin.2, treasureMax.2, treasureMask.2; Ogre rows hold parameter 41 (treasure.2 Item) 40 and mask 0x21c7ffff, Dragon 100 and 0x2c0fffff. | High | ✔ promoted (branch candidate) | [EXP-2131](../experiments/EXP-2131-rom2-death-items/RESULTS.md) |

### R2-ASSET-224

`world.res` (SHA256
`863b15ce6a304263d9ed97ca14426db42e07825b91165b39d5adf4054d9dd8a9`, both
roots) `data/data.bin` (SHA256
`aa9952354f1cbc4329528dff49ed4a6d9c875877b3ce22fe2a1c48b12d3b84d6`, 149971
bytes) has 241 Units rows; 180 carry 62 values. Parameter n carries title
n + 1 (R2-ASSET-031). Parameters 38..44 (0x26..0x2c), by row:

| Row | 38 | 39 | 40 | 41 | 42 | 43 | 44 |
|---|---:|---:|---:|---:|---:|---:|---|
| Ogre | 90 | 150 | 750 | 40 | 300 | 1500 | `0x21c7ffff` |
| Ogre.2 | 90 | 1050 | 5025 | 40 | 2100 | 10050 | `0x21c7ffff` |
| Ogre.3 | 90 | 7350 | 33668 | 40 | 14700 | 67335 | `0x21c7ffff` |
| Ogre.4 | 90 | 51450 | 225572 | 40 | 102900 | 451145 | `0x21c7ffff` |
| Ogre.5 | 90 | 154350 | 676717 | 40 | 308700 | 1353434 | `0x21c7ffff` |
| Dragon | 100 | 3000 | 6000 | 100 | 1500 | 4500 | `0x2c0fffff` |
| Dragon.2 | 100 | 21000 | 40200 | 100 | 10500 | 30150 | `0x2c0fffff` |
| Dragon.3 | 100 | 147000 | 269340 | 100 | 73500 | 202005 | `0x2c0fffff` |
| Dragon.4 | 100 | 1029000 | 1804578 | 100 | 514500 | 1353434 | `0x2c0fffff` |
| Dragon.5 | 100 | 3087000 | 5413734 | 100 | 1543500 | 4060301 | `0x2c0fffff` |

Ogre rows have typeID (parameter 29) 66 and Dragon rows 71. Parameter 41 is
above 0 in 66 rows, 0 in 21 and −1 in 93; parameter 44 takes 14 values,
−1 in 77 rows (`creature-drops.tsv`). The EN and RU tables are equal.

**Evidence.** [EXP-2131](../experiments/EXP-2131-rom2-death-items/RESULTS.md), question 2; `data/units-titles.tsv`, `data/units-roll-parameters.tsv`, `data/creature-drops.tsv`, `data/inputs-data.tsv`.

## Unit shoot points

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-222 | ROM2 units.reg ShootOffset is a list of 16 integers, 8 (x, y) sprite points by draw direction, in 25 of 61 unit types; types 23 and 24 carry their own, within 28 px across and 45 px up of Center (64, 78, through Parent). | High / Medium | ✔ promoted (branch candidate) | [EXP-2129](../experiments/EXP-2129-rom2-cast-timing/RESULTS.md) |

### R2-ASSET-222

`graphics.res` `units/units.reg` (SHA256
`335809b0672fdb796e8ae3399e176c7920167be8c7271b8abd7bbfaf76a0ac8a` in both
roots, R2-ASSET-180) has a ShootOffset integer array in 25 of its 61 typed
sections (14, 15, 23, 24, 26, 27, 65, 70, 71, 72, 79, 81, 86, 87, 88, 93..101
and 105), each of 16 integers. The loader EN `L2.03721` (RU `L2.03722`)
reads it into type list +0x108 (`L2.05521`) and, for a type with a Parent and
an empty list, reads the Parent's section once more (`L2.05522`); no type
gains a list that way. The release (R2-ENGINE-930) reads pair k = (x, y) at
index 2k for draw direction k.

Pixel offsets from Center (64, 78, from Parent type 3) by direction k:

| k | Type 23 (dx, dy) | Type 24 (dx, dy) |
|---:|---|---|
| 0 | −7, −3 | −12, 1 |
| 1 | −19, −12 | −28, −14 |
| 2 | −20, −25 | −27, −32 |
| 3 | −12, −35 | −10, −45 |
| 4 | 4, −36 | 11, −44 |
| 5 | 16, −28 | 27, −32 |
| 6 | 17, −16 | 27, −13 |
| 7 | 9, −5 | 11, 1 |

`data/state8-frames.tsv` resolves per type MovePhases, MoveBeginPhases,
AttackPhases, Flip, the per-update attack frame list, AttackDelay and
ShootDelay through Parent: types 23 and 24 have Flip 0, sheet base 96, 12
updates and the release at counter 8 on attack frame 4; types 26 and 27
carry ShootOffset with ShootDelay 0.

**Confidence.** High for the values and their equality in both roots, and
for the list store and Parent fallback in both loaders. Medium for the
scalars resolved through Parent (the default rule of `R2.0113` is
inferred, R2-ASSET-180) and for the screen direction of k, which rests on
the unread client direction writer.

**Evidence.** [EXP-2129](../experiments/EXP-2129-rom2-cast-timing/RESULTS.md), question 3; `data/unit-shoot-values.tsv`, `data/shoot-points.tsv`, `data/reg-inputs.tsv`.

## Ordinary mission unit sprite colour

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-226 | ROM2 human.pal has sixteen 1024-byte colour tables and is byte-equal in EN and RU. | High | ✔ promoted (amended, branch candidate) | [EXP-2134](../experiments/EXP-2134-rom2-unit-colour/) |

### R2-ASSET-226

Both graphics.res entries units/humans/human.pal have 16384 bytes and
SHA256 ed8f0e6d64d6a955f65a208236f03d3f1a99072064dd92ea8ca16753c501cdf0.
The selected entry divides into sixteen consecutive 1024-byte tables,
each containing 256 four-byte B,G,R,X entries. The native source stride
and channel accesses are R2-ENGINE-957; this is a measured specialization
of R2-ASSET-008, not a new general palette-file census.

The output retains all sixteen table hashes and per-table distinct-entry
counts, not the palette bytes.
The selected units/units.reg entries are also SHA256-equal across roots.

**Confidence.** High for exact byte/hash equality, counted shape and the
listed measurements. No claim identifies a mission 42 unit with one of
these source tables or claims equality of the whole archives.

**Unknown.** The actual mission mage's owner colour and final pixel.
Close the native map-to-client producer and draw inputs before assigning
a source table to that unit.

**Evidence.** out/{en,ru}-data-inputs.tsv, human-pal.tsv and unit-reg.tsv;
out/paired-data.tsv. Full source archive and entry hashes are retained.

**Amended.** R2-ENGINE-975 and R2-ENGINE-976 identify mission 42's mages
with owner colour 3 and shared entry 3, equal to table 3 in the running EN
original (the draw's own resolution untrapped, Medium); R2-ENGINE-977 is the frame cross-check.

## Item card text entries

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-228 | ROM2 spell.txt line 17 is EN Stone Curse, RU Каменное проклятие; main.txt 92 is EN casts, RU с заклинанием, 93 is empty, and 123 and 124 are EN Range and Duration, RU Дистанция and Длительность. | High | ✔ promoted (branch candidate) | [EXP-2142](../experiments/EXP-2142-rom2-curse-card/RESULTS.md) |
| R2-ASSET-229 | ROM2 Units rows: 241 per root, 61 have zero columns for Withdraw and Wimpy; Withdraw is above 0 on 20 rows and Wimpy on 46; EN and RU equal in all 482 row-title pairs; -1 is stored on 4 rows. | High | ● active (branch candidate) | [EXP-2143](../experiments/EXP-2143-rom2-creature-thresholds/RESULTS.md) |
| R2-ASSET-230 | ROM2 type-9 map records with mode mask 4: 99 of 219 EN and 322 of 635 RU over 142 maps; maps 72 and 81 hold 27 and 3 in both roots; 9 mode-5 records lie at cell 0,0; element grammar read in RU, EN Medium. | High / Medium | ● active (amended, branch candidate) | [EXP-2144](../experiments/EXP-2144-rom2-structure-casters/RESULTS.md) |
| R2-ASSET-231 | ROM2 editor map writer: 13 or 11 records, header fields, type-0 sources; 644 is a constant | High / Medium | ● active (branch candidate) | [EXP-2171](../experiments/EXP-2171-rom2-map-writer/RESULTS.md) |
| R2-ASSET-232 | ROM2 editor terrain writer: records 0-3, 644-byte type 0, chosen by a global | High / Medium | ● active (branch candidate, amended) | [EXP-2171](../experiments/EXP-2171-rom2-map-writer/RESULTS.md) |
| R2-ASSET-233 | ROM2 editor save: version 0x640, scalar unset, one tag, tile transforms | High / Medium | ● active (branch candidate, amended) | [EXP-2171](../experiments/EXP-2171-rom2-map-writer/RESULTS.md) |
| R2-ASSET-234 | ROM2 map re-heading: 56 of 142 give the same file, 86 differ only in version 1300 | High | ● active (branch candidate) | [EXP-2171](../experiments/EXP-2171-rom2-map-writer/RESULTS.md) |

### R2-ASSET-228

The `main.res` members, split at CRLF and counted from line 0, give these entries:

| Member | EN SHA256 | RU SHA256 |
|---|---|---|
| `text/main.txt` (370 lines) | d6c525a9551f3a4e901c6f332762dda5396f78162e7d71b01dcebe2ce1d9e54d | c0d1081992aa0ec31f4749b100d6dded34d80c265f235f1ce1c0cdb6f4d7817a |
| `text/spell.txt` (30 lines) | 33ab26bfa0d5ee632dac051cafca9d277650167fe423ca17bf2f429eb7102990 | 8eb0fc59835ef1fbc575854506d6be98d250d3c3623d18019ba6b2b1bdb3d999 |

| Line | EN | RU |
|---|---|---|
| spell.txt 17 | Stone Curse | Каменное проклятие |
| main.txt 46 | XP | Опыт |
| main.txt 54 | Scroll left | Прокрутка влево |
| main.txt 55 | Scroll right | Прокрутка вправо |
| main.txt 58 | Your hero's inventory | Рюкзак вашего героя |
| main.txt 74 | Money | Деньги |
| main.txt 90, 92 | of, casts | с заклинанием, с заклинанием |
| main.txt 91, 93 | (empty string) | (empty string) |
| main.txt 118 | Damage | Урон |
| main.txt 123 | Range | Дистанция |
| main.txt 124 | Duration | Длительность |
| main.txt 182 | Speed | Скорость |
| main.txt 183 | Resistance | Сопротивление |
| main.txt 184 | Sight | Обзор |
| main.txt 185 | Maximum Damage Probability | Вероятность максимального урона |
| main.txt 186 | rays | Лучей |
| main.txt 187 | Minimum Damage Probability | Вероятность минимального урона |
| main.txt 189 | Magic: | магия: |
| main.txt 358 | Ally | Союзник |

spell.txt line 17 has 11 bytes in EN (SHA256
4e15ab4d620abc1d2797d0c13af39ccb1a4d086298c9ccbd2b9efb8ac33febc5) and 18 bytes in RU (SHA256
23552e351fb13316a7f0905e8c6c0b76b93f60c7aa97bbab04b1f7c2ed3f56dd). The card routine that prints
these entries is R2-ENGINE-998, and line 17 is spell 18 by the card's line v−1.

**Confidence.** High for the member hashes, the line split and each entry's bytes, read from
both roots' `main.res`. The per-line byte counts and hashes are in the evidence.

**Evidence.** [EXP-2142](../experiments/EXP-2142-rom2-curse-card/RESULTS.md),
`evidence/generated/texts.tsv`.

### R2-ASSET-229

The group E rows of `world.res` `data/data.bin` (241 rows per root) read by column title through the
EXP-2091 reader grammar give, in RU: Withdraw 100 on 8 rows, 90 on 4, 60 on 4, 15 on 4, 0 on 156, -1
on 4, absent on 61; Wimpy above 0 on 46 rows (values 1..137), 0 on 130, -1 on 4, absent on 61. EN
equals RU in all 482 row-title pairs.

**Confidence.** High for the values. A stored -1 keeps the constructor default (R2-ENGINE-777).

**Evidence.** [EXP-2143](../experiments/EXP-2143-rom2-creature-thresholds/RESULTS.md)

### R2-ASSET-230

The population is 142 maps (EN 59: 13 loose and 46 in `scenario.res`; RU 83: 37 and 46), every chain ending at end
of file. Type-9 elements number 219 EN and 635 RU; mask-4 records 99 on 9 EN maps and 322 on 29 RU maps (mode 4: 98
EN, 314 RU; mode 5: 1 EN, 8 RU); modes present are 0, 1, 2, 4, 5. Maps 72 and 81 of `scenario.res` hold 27 and 3
in both roots. The 9 mode-5 records are the only mask-4 records at cell 0,0 and the only ones with a key above 32767;
all 412 mode-4 records have a nonzero cell and a key in 2..863 that resolves to a type-4 id of the same file. An
element is, in file order: u32 `+0x00` (version at least 0x3de), u32 `+8`, u32 `+0xc`, u16 mode at `+0x10`, u32 key
at `+0x12`, u32 at `+0x16`, u32 count and count × (u32, u16) entries at `+0x1a`.

**Amends.** R2-ASSET-024's case 9: the field gated at `0x3dd/989` is the element's first u32 `+0x00` (read at
version 0x3de and above, `cmp ..., 0x3de / jb` at `L2.05945`), and the remaining fields are listed here; and the ALM
page's "ROM1 grammar" row for type 9.

**Confidence.** High for the counts (recomputed from `maps.tsv`, `type9-bit2.tsv`). High for the RU grammar (`L2.05946`
read); Medium in EN, whose arm was not read here (R2-ASSET-119 gives EN dispatcher coverage). The mask reading is an
interpretation of the question's "bit 4": mode 4 is tested by `and edx, 4` at `L2.05947`; a mask of 0x10 selects no
record.

**Unknown.** How many elements a type-8 record binds to a sack (+4 nonzero).

**Amended.** R2-ENGINE-1669 tabulates the trailing count at `+0x1a` across all 421 mask-4 elements (all 412 mode-4 elements have count 0; 7 of the 8 RU mode-5 elements have count 1..3; the 1 EN mode-5 element has count 0) and shows that the mode-4 stage arm and caster constructor never read `+0x1a` in EN or RU.

**Evidence.** [EXP-2144](../experiments/EXP-2144-rom2-structure-casters/RESULTS.md)

### R2-ASSET-231

`ROM2 Map Editor.exe` writes a full map in routine EN `L2.07267` (RU `L2.07268`, masked-equal over the 2,048-instruction
window that holds the 1,976 instructions of the routine, to its `ret 4` at EN `L2.07269`). It calls `L2.07270` (open),
`L2.07271` (write) and `L2.07272` (close), identified by argument shape, one field per write call. File
header: `M7R\0` (copied from the string at `L2.07273`), 0x14, `4*W*H+0x48` (W = map+0, H = map+4), record count
0xd when map+0x39c is nonzero and 0xb when it is zero, version 0x640. Records follow in the order
0,1,2,3,5,11,4,9,8,6,7,10,12; when map+0x39c is zero the type-4 section (`je` at `L2.07274`) and the type-6 section
(`je` at `L2.07275`) are skipped, which leaves 11 records. map+0x39c is also the loop bound over the placed-item
container at map+0x390 (container identity from loop shape, Medium).

Each record header is one 20-byte stack block. Its `+0` is map+8, stored once at `L2.07276`; `+4` is 0x14; `+0xc`
is the type, stored before each header `fwrite`; `+8` is the declared size: type 0 the immediate 0x284; type 1
`2*W*H`; types 2 and 3 `W*H`; type 5 `76*n`; type 6 `48*n`; type 10 `16*n`; type 11 `12*a+84*b+12*c`; type 12
`28*(n+1)`; type 4 the sum of 0x1c or 0x14 per element; type 9 4 plus `6*k+0x1a` per element; type 8 `20+10*k` per
element; type 7 `12+796*m+184*map[+0x80]`. Each `n`, `a`, `b`, `c` is the same stack value the type-0 record writes
below. The block's `+0x10` is not stored in the routine (R2-ASSET-233).

The type-0 payload is 660 bytes in 23 `fwrite` calls: `+0x00` W, `+0x04` H, `+0x08..+0x14` map+0x18, +0x1c, +0x20,
+0x24; `+0x18` map+0x94 after the tile pass of R2-ASSET-233; `+0x1c` map+0x30 (the type-5 `n`); `+0x20` a count
incremented once per placed item that passes the class test at `L2.07277` (the type-4 loop bound); `+0x24` a second
count kept in the routine (the type-6 `n`); `+0x28` map+0x4c + map+0x80 + map+0x68; `+0x2c` map+0x2f0 (the type-8 loop count); `+0x30`
the type-10 `n`; `+0x34`, `+0x38`, `+0x3c` the type-11 `a`, `b`, `c`; `+0x40` the type-12 `n`; `+0x44` 64 bytes at
map+0x98; `+0x84..+0x90` map+0xd8, +0xdc, +0xe0, +0xe4; `+0x94` 512 bytes at map+0xe8. map+0xdc is set to 1 at
`L2.07278` and rewritten in the placed-item loop at `L2.07279`.

Before the type-0 record, the routine removes list entries in place (`L2.07280..L2.07281`, `L2.07282..L2.07283`):
from the list at map+0x314 those whose first dword is not in a table held on the stack, from the lists at map+0x33c
and map+0x328 those for which `L2.07284` returns 0, each time decrementing the list's count. Type-0 `+0x30`, `+0x34`
and `+0x38` are the counts after the removal (the three tests' tables and the bodies of `L2.07284` and `L2.07285` are
not read: Medium).

The declared 0x284 (644) is an immediate; the routine writes 660 bytes. Both installed maps at version 1600 and at
version 1300 declare 644; that these editor builds wrote the installed maps is not shown (the 86 version-1300 maps
carry a version neither writer stores). Why the constant is 644 and not 660 remains Unknown.

**Amends.** The ALM page's Unknown "the writer's reason for declaring 644 bytes while the metadata programme
transfers 660" (cited to R2-ASSET-023, R2-ASSET-024): the editor's full-map writer declares 644 as a constant.
R2-ASSET-024: the open question is narrowed: the editor's full writer declares 644 as an immediate and writes 660
(the 16 bytes are the four type-0 dwords `+0x34..+0x40`); the reason remains Unknown. R2-ASSET-002: the writer of
the constant is read; its reason is not.

**Confidence.** High for the order, the header values, the type-0 field order and the size formulas: read from the
EN listings; RU is masked-equal. The mask hides call targets and string addresses; RU equality is of structure,
immediates under 0x400000 and offsets. The header-block offsets come from a stack-depth table (`espframe.py`) whose
callee pop counts are read from the argument pushes; all 13 header pointers resolve to the same block. Medium for
what the computed counts count (the type-10, 11 and 12 values and the two placed-item counters come from helpers
`L2.07285`, `L2.07286`, `L2.07284`, `L2.07287`, `L2.07288`, `L2.07289`, bodies not read), for map+0x390 being a
container (from its loop shape), and for the type-7 `m` term: `m` is map+0x4c + map+0x68 at `L2.07290..L2.07291`;
what those two fields mean is Unknown.

**Evidence.** [EXP-2171](../experiments/EXP-2171-rom2-map-writer/RESULTS.md)

### R2-ASSET-232

A second routine, EN `L2.07292` (RU `L2.07293`, masked-equal), writes records 0, 1, 2 and 3 only. File header:
`M7R\0`, 0x14, `4*W*H+0x48`, record count 4, version 0x640. Its type-0 payload is 644 bytes: W, H, map+0x18,
+0x1c, +0x20, +0x24, map+0x94, six zero dwords, 64 bytes at map+0x98, map+0xd8..+0xe4, 512 bytes at map+0xe8. It
declares 0x284, equal to what it writes. The full writer's type 0 carries four more dwords, `+0x34` to `+0x40`, than
this routine's (computed from the two field lists). Types 1, 2 and 3 are the planes at map+0xc, +0x14 and +0x10, as in
R2-ASSET-231. The EN save routine `L2.07294` (`this` = document, argument = file name) calls the full-map writer
on map = document+0x50 when the dword at `L2.07295` is zero and this routine otherwise, then calls the document's
virtual slot `+0x5c` with 0 and returns 1.

Inference: at version 0x640 the game loader consumes 660 bytes of type 0 (R2-ASSET-002, R2-ASSET-024), 16 more
than this routine writes, so the next record header is read 16 bytes late.

**Confidence.** High for the routine's output (EN read; RU masked-equal in structure, immediates under 0x400000 and
offsets; the mask hides call targets and string addresses). High for the EN save routine; in RU only
its two call sites (`L2.07296`, `L2.07297`) were found by scan, the body was not read. Medium for the load
consequence, a composition with R2-ASSET-024 that was not run.

**Evidence.** [EXP-2171](../experiments/EXP-2171-rom2-map-writer/RESULTS.md)

**Amended.** EN editor command 0x8064 sets L2.07295 around L2.26344, choosing terrain output. Command 0xe104 calls L2.26344 directly. Its identification as ordinary Save As is Medium. [EXP-2404 Q8](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q8).

### R2-ASSET-233

Both editor writers (R2-ASSET-231, R2-ASSET-232) store the version as the immediate 0x640 and the header length as
0x14; neither body holds another version store. Neither stores the record header's `+0x10` scalar: in the full-map
writer no instruction addresses that stack slot (stack-depth table over the whole routine, checked at all 13 header
writes). The tag `+0` is one value, map+8, for every record.
Before writing, both routines set the first `8*W` tile cells to the last cell's value, call `L2.07298(0)`, whose
argument-0 path clears bit 0x4000 of every cell and returns (`L2.07298..L2.07299`, `L2.07300..L2.07301`), and
mask every cell with 0x23ff. Both writers then OR `1<<((cell>>6)&15)` of every masked cell into the loaded value at
map+0x94 (EN `L2.07302..L2.07303` and `L2.07304..L2.07305`), OR in 0xf00 when the value exceeds 0xff, and above
0x1fff report the cap with a message and store 0x1fff. The routines do not clear map+0x94 first. The full-map writer's type-0 `+0x18` and the terrain writer's carry that
value.

**Confidence.** High for the immediates and the tile transforms (EN read; RU masked-equal in structure, immediates
under 0x400000 and offsets, including `L2.07298`; the mask hides call targets and string addresses). Medium that the
editor can write no other version: the population is these two writers and the EN save routine that selects between
them; other write paths were not searched. The EN immediate scans find the version 0x640 at the loader compare and
the two stores only; a version built from a table or a register is outside that scan. The scalar absence is High
within the two writers: in the full-map writer from the stack-depth table, and the terrain writer's four header
stores were read and none addresses the slot. Every installed map carries one scalar value on all 13 records, which
fits an unwritten stack slot; that it is leftover stack is an inference.

**Evidence.** [EXP-2171](../experiments/EXP-2171-rom2-map-writer/RESULTS.md)

**Amended.** EN editor loads the type-0 group mask into map +0x94. The argument-zero pre-save transform clears tile bit 0x4000 and leaves that header field intact. [EXP-2404 Q9](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q9).

### R2-ASSET-234

The population is 142 maps (EN 59: 13 loose and 46 in `scenario.res`; RU 83: 37 and 46), each named by SHA256 in
`roundtrip.tsv`; every `scenario.res` member has a registry node holding its offset and length. The 142 rows are 87
distinct contents, 55 of them shared by both roots. The census sees the loose `.alm` files of the two root folders
and the 46 `M7R\0` members of each `scenario.res`; maps in sub-folders, other archives and saved games were not
searched. Each map was parsed (type 0 660 bytes, other records their declared size) and re-headed with the writer's
header values of R2-ASSET-231: `M7R\0`, 0x14, `4*W*H+0x48`, 13 records, 0x640, the writer's order, record 0's tag on
every record, header length 0x14, 0x284 for type 0 and the payload length for the others, and the installed scalar;
payloads, tag and scalar are kept. 56 maps give the same file (EN 18, RU 38; all version 1600). The census tests the
file header, the record order and the header lengths, not any payload. The other 86 (EN 41, RU 45; all version 1300) differ at one field
only, file header `+0x10`: 1300 installed, 1600 rebuilt. Every map holds one tag (5 or 7) and one scalar value
across its 13 records (EN 11 distinct scalar values, RU 22; the value 0 is one of them in both roots). On 142 of 142
maps the first `8*W` cells equal the last cell, every cell is within 0x23ff, type-0 `+0x18` holds every
`1<<((cell>>6)&15)` bit (a superset test, not equality), and the type-0
counts match the sizes: `+0x1c*76` type 5, `+0x20` the type-4 element count, `+0x24*48` type 6, `+0x30*16` type
10, `12*[+0x34]+84*[+0x38]+12*[+0x3c]` type 11, `28+28*[+0x40]` type 12.

**Confidence.** High: direct byte comparison and counts over the whole installed population (`almrt.py`). That
every installed map, including the version-1300 maps, passed through a save with these transforms is an
inference from the fingerprints.

**Evidence.** [EXP-2171](../experiments/EXP-2171-rom2-map-writer/RESULTS.md)

## Map placement census (types 4, 5, 6 and 9)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-237 | ROM2 type-4 census, EN 59 / RU 83 maps: 3,270 / 6,081 elements, kind 1..179 after the loader, owner within the player count, no repeated id. | High | ✔ promoted (branch candidate) | [EXP-2172](../experiments/EXP-2172-rom2-map-placements/RESULTS.md) |
| R2-ASSET-238 | ROM2 type-5 census, EN 360 / RU 548 records: file +8 is 5000 or 0; diplomacy words 0, 1, 2, 16, 18 with high byte 0. | High | ✔ promoted (branch candidate) | [EXP-2172](../experiments/EXP-2172-rom2-map-placements/RESULTS.md) |
| R2-ASSET-239 | ROM2 type-6 census, EN 7,461 / RU 15,482 records: definition ids 600..999 without flag 0x10, 1..10230 with it; no id 0. | High | ✔ promoted (branch candidate) | [EXP-2172](../experiments/EXP-2172-rom2-map-placements/RESULTS.md) |
| R2-ASSET-240 | ROM2 type-9 census, EN 219 / RU 635: no mode 8; every mode-4 key is a type-4 id of its map; mode-0 keys are 0. | High | ✔ promoted (branch candidate) | [EXP-2172](../experiments/EXP-2172-rom2-map-placements/RESULTS.md) |

### R2-ASSET-237

Population: the loose `.alm` files of each root and the `.alm` members of its `scenario.res`, EN 13 + 46 =
59 maps, RU 37 + 46 = 83, each named by SHA-256 in `evidence/derived/census/inputs.tsv`. The census program
`evidence/census.py` walks every record chain to its exact end with the R2-ENGINE-1288 grammar; tables are
`evidence/derived/census/{en,ru}-{all,root,scenario}.tsv`, reproduced byte-equal.

| Measure | EN | RU |
|---|---:|---:|
| Elements | 3,270 | 6,081 |
| 28-byte elements (kind 0x21 / 0x1000021) | 41 (10 / 31) | 170 (21 / 149) |
| Kind bits other than bit 24 above 0xff | 0 | 0 |
| Kind after the loader outside 1..179 | 0 | 0 |
| Class by kind: Building / Shop / Inn / Pointer | 3,149 / 50 / 50 / 21 | 5,777 / 151 / 132 / 21 |
| File word +0x0c = 100 / = 0 / other | 3,056 / 203 / 11 | 5,744 / 312 / 25 |
| Owner word outside 1..player count; high word nonzero | 0; 0 | 0; 0 |
| x or y low byte nonzero | 3,270 | 6,081 |
| Tile outside the map | 0 | 0 |
| Id range; repeats within a map | 1..1146; 0 | 1..1146; 0 |
| 28-byte elements with extension byte sum above 0 | 41 | 170 |

The `scenario.res` members hold 1,708 Building and 13 Pointer elements in each root and no Shop or Inn
(R2-ASSET-123). Data.bin Buildings stores 180 entries (R2-ASSET-124), so every kind is at most count − 1
and passes the R2-ENGINE-1289 row test if the collection's count is the data.bin count (Medium).

The population is the `.alm` files of the root folder and the `.alm` members of `scenario.res`; other archives
(including `world.res`), saves and user maps are not in it.

**Amends.** R2-ASSET-123 and R2-ASSET-019: the root maps are censused; they hold 8 Pointers, 50 Shops and 50
Inns (EN) and 8, 151, 132 (RU).

**Confidence.** High for the counts: the walk consumes every payload exactly in all 142 maps. That each kind
names a Buildings row inherits R2-ENGINE-1289 (Medium).

### R2-ASSET-238

Same population and tables as R2-ASSET-237. Player records: EN 360, RU 548; players per map 2..15.

- File +0 (Player +0xa44 − 1, R2-ENGINE-1291): 0..15.
- File +4: values 0, 1 and 3; mask 0x2 set (value 3) in EN 13 and RU 42 records, all in root maps.
- File +8: 5000 in EN 301 and RU 465 records, 0 in the rest.
- Names: none empty, all terminated within 32 bytes.
- Diplomacy words: values 0, 1, 2, 16 and 18; no high byte set. Diagonal: 18 in EN 355 and RU 543
  records; 0, 2 and 16 in the other five. Entries beyond the player count are nonzero in 41 records
  per root.

Population limit: the `.alm` files of the root folder and the `.alm` members of `scenario.res`; other archives
(including `world.res`), saves and user maps are not in the population.

**Confidence.** High for the counts.

**Unknown.** What file +8 means: the game's Player builder does not read it (R2-ENGINE-1291).

### R2-ASSET-239

Same population and tables as R2-ASSET-237. Unit records: EN 7,461, RU 15,482.

- Flags +0x0c: 0, 4, 16 and 20; flag 0x10 set in EN 1,066 and RU 1,847 records.
- Definition id +0x14 with flag 0x10: 1..10230, 91 EN and 95 RU distinct values. Without it:
  600..999, 150 EN and 155 RU distinct values. Full value sets in the tables. No id is 0.
- Owner +0x18: within 1..player count in every record; high word 0.
- Tile: inside the map in every record.

Population limit: the `.alm` files of the root folder and the `.alm` members of `scenario.res`; other archives
(including `world.res`), saves and user maps are not in the population.

**Confidence.** High for the counts.

**Unknown.** Whether every flag-0 definition id equals a Units `serverID`: `world.res` was outside this
population. R2-SESSION-297 joins the flag-0x10 records of the 46 campaign maps to Humans.

**Amended.** R2-ASSET-316 joins every installed flag-0 and flag-0x10 id to a Data.bin row (EN 241, RU 250 distinct pairs); the Unknown on flag-0 ids is answered for the installed maps, Medium that `world.res` is the Data.bin the game loads.

### R2-ASSET-240

Same population and tables as R2-ASSET-237. Elements: EN 219, RU 635.

| Mode | EN | RU | Cell (+8, +0xc) zero | Key |
|---:|---:|---:|---|---|
| 0 | 117 | 309 | EN 80, RU 184 | 0 in all |
| 1 | 3 | 3 | all | nonzero |
| 2 | 0 | 1 | all | nonzero |
| 4 | 98 | 314 | none | a type-4 file +0x12 id of the same map in all |
| 5 | 1 | 8 | all | nonzero |

No element has mode 8 or a mode above 5. Counted 6-byte entries occur in modes 0, 1, 2 and 5 only.

Population limit: the `.alm` files of the root folder and the `.alm` members of `scenario.res`; other archives
(including `world.res`), saves and user maps are not in the population.

**Confidence.** High for the counts. The mask-4 totals (EN 99, RU 322) equal R2-ASSET-230. Type-9 owner check:
Unknown.

## Outcome page frame pieces and teleport movie header

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-243 | ROM2 video.res teleport/01.smk (EN and RU): SMK2, 640x360, 167 frames at 15 per second, header flags 0, one 22050 Hz 16-bit stereo compressed audio track; the member hashes differ. | High | ✔ promoted (branch candidate) | [EXP-2173](../experiments/EXP-2173-rom2-outcome-report/RESULTS.md) |
| R2-ASSET-244 | ROM2 graphics.res interface/lm.256 frames 0..8 (EN = RU): fill 0 96x64, corners 1, 3, 6, 8 48x48, edges 2 and 7 96x48, edges 4 and 5 48x64. | High | ✔ promoted (branch candidate) | [EXP-2173](../experiments/EXP-2173-rom2-outcome-report/RESULTS.md), [EXP-2037](../experiments/EXP-2037-rom2-tips/) |

### R2-ASSET-243

The header of `teleport/01.smk`, read through the RES walker from each
root's `video.res`, gives tag SMK2, width 640, height 360, 167 frames and
frame-rate word -6666 (66.66 ms a frame, 15 frames a second). Flags are 0,
so the header asks for no interlacing or line doubling. Audio track 0 has
rate word 0xf0005622: present, compressed, 16-bit, stereo, 22050 Hz; tracks
1..6 are empty. Both members are 6753596 bytes; their SHA-256 values differ
(EN `e2a9ceb0…`, RU `aeaf3860…`, full values in the evidence).

**Confidence.** High: header fields read from both installed members.
The SMK field layout is the published container layout; no frame was
decoded.

**Evidence.** [EXP-2173](../experiments/EXP-2173-rom2-outcome-report/RESULTS.md), question 4.

### R2-ASSET-244

`interface/lm.256` holds 18 frames (R2-ASSET-081). Frames 0..8, measured
with their opaque-pixel counts and SHA-256 values in EN and RU, are: 0
96x64, 1 48x48, 2 96x48, 3 48x48, 4 48x64, 5 48x64, 6 48x48, 7 96x48 and 8
48x48. The outcome-page frame (R2-ENGINE-1302) uses 0 as fill, 1, 3, 6 and
8 as corners, 2 and 7 as top and bottom edges and 4 and 5 as left and right
edges; with these sizes every placement size tiles exactly. Every value is
equal in EN and RU.

**Confidence.** High: one measurement of both roots' frame headers and the
draw positions of R2-ENGINE-1302 agree with the sizes.

**Evidence.** [EXP-2173](../experiments/EXP-2173-rom2-outcome-report/RESULTS.md), question 1;
the frame measurement is [EXP-2037](../experiments/EXP-2037-rom2-tips/)'s art table.

## ROM2 Kaarg taverner table, shop cells, gate sounds and inn pictures

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-269 | The ROM2 Kaarg taverner state 5 shows a5 elements 0..28 by a 95-entry index table, equal in EN and RU and ending in -1; a repeated index holds its picture one more step per repeat; the table is published as text. | High / Medium / Unknown | ✔ promoted (branch candidate) | [EXP-2177](../experiments/EXP-2177-rom2-town-shop-inn/) |
| R2-ASSET-270 | ROM2 shop loader EN L2.00771 reads myitem.256, shopitem.256, costs, costm, backinvg, backinvb and backinvs; hero, shelf and table cells share painter L2.00845, which draws backinvg or backinvs. | High / Medium / Unknown | ✔ promoted (branch candidate) | [EXP-2177](../experiments/EXP-2177-rom2-town-shop-inn/) |
| R2-ASSET-271 | ROM2 Kaarg gates request SFX\Town_kaarg\Kdoor1.wav when the sampled selector is 8 and the latch is 0, and Kdoor2.wav when it is not 8 and the latch is set; EN and RU read equal. | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2177](../experiments/EXP-2177-rom2-town-shop-inn/) |
| R2-ASSET-272 | The ROM2 generic inn candle container holds 10 pictures and the cauldron 21, as many as their names lists; the advance helper cycles over count-1 entries, so the last picture is not selected by it. | High / Medium / Unknown | ✔ promoted (branch candidate) | [EXP-2177](../experiments/EXP-2177-rom2-town-shop-inn/) |
| R2-ASSET-273 | ROM2 druid shop keeper shows movies\shop_druid a2 after a Buy or Sell, a1 for flag 0x10, and nothing after a refused Buy or a category press; EN and RU read equal. | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2177](../experiments/EXP-2177-rom2-town-shop-inn/) |

### R2-ASSET-269

The Kaarg inn taverner state 5 (R2-ENGINE-277) draws the a5 series element
given by the index table at EN `L2.00943` (RU `L2.07474`): 96 DWORDs, 95
element indexes and the terminator -1. The values are equal in EN and RU
(SHA-256 of the 96 values as decimal text, one per line with LF, `8b7691d7144f6063ba9c33fd3d3d3f84957517bec6ccbcf8b283f18d52a22e9c` in both). Each table entry is one step,
numbered from 0:

| Steps | Element |
|---|---|
| 0, 1, 2, 3 | 0, 1, 2, 3 |
| 4 to 12 | 4 (9 steps) |
| 13, 14, 15 | 5, 6, 7 |
| 16 to 27 | 8 (12 steps) |
| 28 to 35 | 5, 6, 7, 8, 9, 10, 11, 12 |
| 36 to 46 | 13 (11 steps) |
| 47 to 52 | 14, 15, 16, 17, 18, 19 |
| 53 to 63 | 20 (11 steps) |
| 64, 65, 66 | 21, 22, 23 |
| 67 to 76 | 24 (10 steps) |
| 77, 78, 79 | 5, 6, 7 |
| 80 to 90 | 24 (11 steps) |
| 91 to 94 | 25, 26, 27, 28 |
| 95 | -1, end of the episode |

The 29 elements are the files 0000..0028 of the a5 series. A step ends at the
first paint more than 100 ms after the previous advance (R2-ENGINE-277), so
a run of k equal entries keeps its picture for more than k times 100 ms,
and for at most that plus k paint intervals; the paint interval was not
measured. The shared time static is not reset at series start, so the first
interval of an episode can be shorter than 100 ms (Medium).

Input and program: EN and RU `allods2.exe` (sha256
`0eaa9673d74d26dcf245d7233da5757a88769ecfe3cc1a706f34fb4e93c1b0c7` and
`0bda594428a021a8def38c2a1844184d28071d0f5f6402946bd5f43242e9f109`), read
with `read_town.py` operation `dat` (generation run, reproduced byte for
byte in a second run).

**Amends.** R2-ENGINE-277: its table of 95 entries is now published as text
with the run lengths. R2-ENGINE-689: its statement that the 96 cells of
`L2.00943` are equal is extended with the published values, the run lengths and
the step rule.

**Confidence.** High for the 96 values in both roots. Medium for the length
of the first interval; Unknown for the milliseconds of each hold.

**Unknown.** The paint interval and so the hold in milliseconds. An original
run of EN `allods2.exe` in the Kaarg inn: wait for state 5 and record the
time of each picture change over one episode; compare the run lengths with
the table.

### R2-ASSET-270

Shop loader EN L2.00771 reads `graphics\interface\myitem.256`, `shopitem.256`,
`costs%d.bmp`, `costm%d.bmp`, `backinvg.bmp`, `backinvb.bmp` and
`backinvs.bmp` (R2-ENGINE-1356 gives the page fields and the callers;
R2-ENGINE-249 names these files; this card adds the stores, the release
routine and the painter's choice). The
three backs are 80x80 (R2-ASSET-182). The hero inventory, the shelf header
and the deal table paint their cells through the same routine L2.00845, which
draws backinvg or backinvs as the back and, in one arm, the picture at global
L2.03933. It does not read backinvb. R2-ENGINE-714 describes the cell layers
over that back.

**Confidence.** High for the names and the painter's picture choice in EN;
Medium for RU (field loads at EN+0x8160 only).

**Unknown.** Which cell state takes which back and where backinvb and
L2.03933 are used. An original run in
the Kaarg shop comparing equal items in a hero cell, a shelf cell and a
table cell against the three back bitmaps settles it.

### R2-ASSET-271

Gate advance EN L2.00600 (RU L2.00601) requests `SFX\Town_kaarg\Kdoor1.wav`
when the sampled selector is 8 and latch +0x1a4 is 0, and
`SFX\Town_kaarg\Kdoor2.wav` when the selector is not 8 and the latch is
nonzero. Each key string has one reference in each root, in this routine
(R2-ENGINE-1357).

**Amends.** R2-ENGINE-236: it left the key of each direction open.

**Confidence.** High for the request in both roots. Medium that selector 8 is
the pointer inside the gate (opening). Playback and file content are Unknown.

**Unknown.** Whether the wave files play. An original run in the Kaarg town,
moving the pointer onto and off a gate, settles it.

**Amended.** EN requests Kdoor1 once on entering selector 8 and Kdoor2 once on leaving. Both have samples in both editions. Audibility is device dependent. High / Unknown for this extension. [EXP-2409 Q36](../experiments/EXP-2409-runs-2e/EXP-2409.md#q36) gives the conditions and remaining limits.

### R2-ASSET-272

Generic inn builder L2.00761 sizes the candle container to the names-list
count, 10 pictures (`t0000..t0009`), and the cauldron container to 21
(`t0000..t0020`; R2-ENGINE-248, R2-ENGINE-1358). The wrap helper L2.00685
cycles over count-1 entries, so its cursor reaches `t0008` and `t0019` and
the last picture is not selected by it.

**Amends.** R2-ENGINE-685: the container's +8 equals the count passed in.

**Confidence.** High that the container holds the count passed from its names
list. Medium that the list count equals the appended names and for the wrap
reading.

**Unknown.** Whether `t0009` or `t0020` is ever drawn. An original run of a
generic inn over several candle cycles settles it.

### R2-ASSET-273

Druid shop keeper updater EN L2.00695 (RU L2.07475) selects the picture series
`movies\shop_druid\a1%04d.bmp` for flag 0x10, `a2%04d.bmp` for flag 0x20 and
`a10001.bmp` otherwise; the painter draws it only while flags & 0x30
(R2-ENGINE-1362). A Buy or Sell sets 0x20, a refused Buy 0x40, a category
press nothing. So a druid Buy or Sell shows the a2 series; a refused Buy and
a category press show none.

**Confidence.** High for the selection in both roots; Medium for the shared
button responses in the druid shop. The file counts of a1 and a2 and the
setter of 0x10 are not claimed here.

**Unknown.** Device output during a Druid transaction with effects enabled.

**Amended.** EN Druid keeper contributes no sample on idle, buy or sale. The ordinary buy, sell, nofit and Dotdel cues are separate. Device clicks remain unknown. High / Unknown for this extension. [EXP-2409 Q31](../experiments/EXP-2409-runs-2e/EXP-2409.md#q31) gives the conditions and remaining limits.

## Installed script operation and trigger census

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-247 | Each ROM2 scenario corpus uses 29 ordinary action IDs, 19 ordinary check IDs and full word 65538 in both lists; node counts agree between roots. | High | ✔ promoted (branch candidate) | [EXP-2174](../experiments/EXP-2174-rom2-script-arms/RESULTS.md) |
| R2-ASSET-248 | The 142 installed ROM2 maps parse exactly; trigger byte-value sets are measured at all 184 offsets, with 715 EN and 714 RU campaign triggers. | High | ✔ promoted (branch candidate) | [EXP-2174](../experiments/EXP-2174-rom2-script-arms/RESULTS.md) |
| R2-ASSET-249 | None of the 47,410 stored parameter DWORDs in the 142 censused ROM2 maps is in 8000..9999; the runtime dynamic-reference domain remains separate. | High | ✔ promoted (branch candidate) | [EXP-2174](../experiments/EXP-2174-rom2-script-arms/RESULTS.md) |

### R2-ASSET-247

Population: 46 `.alm` members of each root's `scenario.res`. `evidence/census.py`
parses both clients' maps independently with exact record-chain and type-7 EOF.
Each root has 1334 actions and 986 checks, including 46 action and 164 check
nodes whose full operation word is 65538. Ordinary counts per root:

| Action ID | Nodes | Check ID | Nodes |
|---:|---:|---:|---:|
| 2 | 448 | 1 | 58 |
| 3 | 48 | 4 | 8 |
| 4 | 46 | 5 | 62 |
| 5 | 81 | 6 | 205 |
| 6 | 102 | 7 | 62 |
| 8 | 197 | 8 | 14 |
| 10 | 60 | 9 | 5 |
| 12 | 8 | 10 | 50 |
| 13 | 21 | 14 | 1 |
| 16 | 20 | 15 | 46 |
| 17 | 2 | 16 | 5 |
| 18 | 2 | 17 | 37 |
| 19 | 10 | 18 | 1 |
| 20 | 7 | 19 | 209 |
| 21 | 5 | 21 | 24 |
| 22 | 4 | 23 | 5 |
| 23 | 10 | 24 | 3 |
| 24 | 3 | 25 | 24 |
| 25 | 9 | 26 | 3 |
| 28 | 18 | — | — |
| 29 | 4 | — | — |
| 30 | 3 | — | — |
| 32 | 13 | — | — |
| 33 | 9 | — | — |
| 34 | 1 | — | — |
| 35 | 4 | — | — |
| 36 | 140 | — | — |
| 38 | 7 | — | — |
| 39 | 6 | — | — |

Loose maps are a separate population: EN 13 maps, 21 actions, no checks;
RU 37 maps, 72 actions, eight checks. Their full-word operation counts are
in `evidence/derived/census/operations.tsv`; no loose-map operation adds an
ordinary ID to the campaign set. `arguments.tsv` preserves per-operation,
slot and type value sets; `inputs.tsv` names every map and archive by full SHA256.

**Amends.** R2-ENGINE-041: extends the selected-arm census to every full
operation word and separates the two roots' loose maps. The prior campaign
action/check totals and separate namespaces stand.

**Confidence.** High for the complete stated population, independently of
function recovery or a byte scan. This is a stored-node census, not a count
of executions or reachable nodes. Generator outputs reproduced byte-equal.

**Unknown.** Other archives, subdirectories, saves, user maps and arbitrary
operation words are outside this population.

### R2-ASSET-248

The same scanner reads 142 maps: EN 13 loose plus 46 scenario, RU 37 plus
46. Campaign triggers number EN 715 / RU 714; loose-map triggers number
EN four / RU fourteen. `trigger-bytes.tsv` gives every byte's exact decimal
value set and frequencies separately for root and population, at all offsets
0x00..0xb7. `trigger-words.tsv` gives DWORD sets for 0x80..0xb4;
`triggers.tsv` preserves numeric fields per map and trigger index, never labels.
The two corpora therefore do not have equal trigger counts even though their
action/check counts agree.

Campaign comparison fields 0xa8, 0xac and 0xb0 each contain only 0..5.
Flag 0xb4 contains 0 or 1. One installed campaign trigger (map 42, index 16,
both roots) names left check ID 0xFFFFFFFF, which is no check ID of its map
(`triggers.tsv` column `missing_check_ids`); every other nonzero left or
right ID is the ID of a node of the same map. No campaign trigger has a zero
first left ID; EN four and RU eleven loose-map triggers do. A byte's value set alone supplies no semantic
name. The prefix 0x00..0x7f is measured, but its label interpretation and
complete read coverage are separate from the numeric census.

**Amends.** R2-ENGINE-041 and R2-ENGINE-059: extends exact parsing and the
selected mission's trigger measurement to every trigger of both populations.
The former runner semantics are not changed.

**Confidence.** High for this exhaustive stored-byte measurement and the
record extents: every counted payload and map reaches exact EOF. The full
64-character map and archive SHA256s identify the population. No runtime
meaning follows solely from a value set.

**Unknown.** Malformed records, unused padding interpretation, editor-created
defaults and every reader of the 128-byte prefix remain outside the census.

### R2-ASSET-249

`dynamic.tsv` is header-only because no stored parameter DWORD lies in the
inclusive range 8000..9999. The instrument tests all ten slots of every
action and check, including inactive type-0 slots and full-word special nodes.
The population is 23,410 parameter DWORDs in EN and 24,000 in RU, including
23,200 campaign DWORDs per root. This covers 142 maps named in `inputs.tsv`.
The check is numeric, not a search for a text representation or instruction.

**Amends.** R2-ENGINE-044: bounds the dynamic-reference question for the
installed root/scenario population. The compiler's positive 8000..9999
branch remains; the census supplies no example that takes it.

**Confidence.** High for absence among these stored parameter values. This
does not exclude runtime synthesis, encoded values outside these fields or
other maps. Dynamic-reference execution is R2-ENGINE-1318, at its grade.

**Unknown.** Values returned by dynamic references in authored maps; no
occurring ID in this numeric range was available to resolve in the census.

## ROM2 cell planes and bridge elements: file census and editor bridge creator

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-261 | ROM2 installed maps, EN 59 / RU 83: types 1, 2, 3 hold 2WH, WH, WH bytes; type-1 words carry only bit 0x2000 above the tile index; type 2 spans 0..127; type 3 is nonzero in 108,099 EN / 173,349 RU cells, values 1..209. | High | ✔ promoted (branch candidate) | [EXP-2176](../experiments/EXP-2176-rom2-objects-planes-write/RESULTS.md) |
| R2-ASSET-262 | ROM2 installed type-4 elements of kind 0x21 (EN 10, RU 21) or 0x1000021 (EN 31, RU 149) carry two extra dwords (working label bridge); kind 0x25 is absent, and no type-1 bit marks their assumed footprint cells. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2176](../experiments/EXP-2176-rom2-objects-planes-write/RESULTS.md) |
| R2-ASSET-263 | ROM2 editor EN L2.07421 (256 instructions): x or y at most 7, or an extent reaching W - 8, H - 8, jumps outside the window; else builds a 0x11f-byte object, kind 0x21 or 0x25, at (cell<<8)+0x80; no cell-plane store seen, tail unread. | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2176](../experiments/EXP-2176-rom2-objects-planes-write/RESULTS.md) |

### R2-ASSET-261

Population: EN 59 and RU 83 maps (root `.alm` files and `scenario.res` members, the R2-ASSET-237 population),
named by full SHA-256 in `evidence/census/inputs.tsv`. Tables `evidence/census/planes-en.txt` and
`planes-ru.txt`, program `evidence/census.py`, reproduced byte-equal into a scratch directory.

- Types 1, 2 and 3 occur once in all 142 maps. Sizes: type 1 is 2 x W x H, type 2 and type 3 are W x H bytes
  in every map (EN 1,158,912 and RU 2,012,416 cells in total).
- Type 1 (u16 words): above the low 10 bits only bit 0x2000 occurs, in EN 1,927 and RU 2,155 cells; 40 of them
  in each root lie in the 8-cell border ring. The largest value of word & 0x3ff is 821 in both roots.
- Type 2: 128 distinct values, 0 to 127, in both roots (EN 13,101 and RU 98,240 zeros); all 128 also occur in
  the border ring. The format page names the plane signed; no value is negative, so the sign is not exercised.
- Type 3: nonzero in 108,099 EN cells (per map 281 to 7,360) and 173,349 RU cells (126 to 8,687); 191 distinct
  nonzero values from 1 to 209 in both roots; 3,451 EN and 4,535 RU nonzero cells lie in the border ring.

What the values mean to the game is stated by R2-ENGINE-1340, R2-ENGINE-1341 and R2-ENGINE-1338.

**Confidence.** High for the counts: the census walks every record of every map in the population. The census
gives value sets, not meanings.

### R2-ASSET-262

Population as R2-ASSET-261. A type-4 element has the 28-byte form when `kind == 0x21` or bit 24 is set
(R2-ASSET-019); the two extra dwords are called e0 and e1 here.

- Elements with the 28-byte form: EN 41 (kind 0x21: 10, kind 0x1000021: 31), RU 170 (21 and 149). No element
  of kind 0x25 exists in any of the 142 maps (the kind the editor creator can also produce, R2-ASSET-263).
- Footprint test (assumption): e0 columns by e1 rows from the anchor cell (x >> 8, y >> 8), 690 EN and 3,457 RU
  cells. In none of them does a type-1 word have a bit above the tile index; the type-3 byte is nonzero in
  19 EN and 92 RU of them and the type-2 byte in 543 and 2,338.
- `evidence/census/planes-en.txt` and `planes-ru.txt` list each element with its map, W, H, x, y, kind, e0, e1 and
  the type 1, 2, 3 values at the anchor cell.

Kind 0x21 and 0x1000021 elements carry an extent rectangle (the editor creator takes two extents and checks them
against W - 8 and H - 8, R2-ASSET-263); under the assumed footprint no type-1 bit marks its cells.

**Confidence.** High for the counts and for the 0x2000 absence under the stated footprint. Medium for the
footprint extent: that e0 is the extent along x and e1 the extent along y rests on the editor creator's bounds
test (x + e0 and y + e1, R2-ASSET-263), not on a game reader. That such an element is a bridge is the working label
of this experiment; no string or caller was read (Medium).

**Amends.** R2-ASSET-019: adds the installed counts of the 28-byte form.

**Unknown.** Whether the game reads e0, e1 or the kind when it makes a cell walkable: no game reader of the
element was read in this experiment. Run: a copy of an installed map with one bridge element moved over cells
the type-3 plane marks (19 EN / 92 RU installed footprint cells carry a nonzero byte), then lead a unit across
and compare with the original map.

**Amended.** R2-ENGINE-2137 reads the game reader in EN: the low bytes of e0 and e1 become the building size, columns
along x and rows along y from the anchor, every cell of that rectangle is registered and a refresh of a new cell entry
clears the plane bit values 1 and 4 (bit positions 0 and 2), the two that make up the value 5 (Medium for the
passability outcome). The EN game reader registers a by b cells from the low bytes of the two dwords (R2-ENGINE-2137);
the RU `a2server.exe` init takes the same bytes (R2-ENGINE-2136). The footprint is the game's for EN and the server's
init for RU, and no registration of RU `allods2.exe` is read, so the Medium footprint assumption stays for it.
R2-ENGINE-2138 reads the client drawing object that keeps e0 and e1.

**Amended.** R2-ENGINE-2658: the assumed footprint is the game's rectangle: e0 cells along +x by e1 cells along +y from the anchor cell (x >> 8, y >> 8), read in EN and, by routine equality, in RU allods2.exe; only kind 0x21 elements reach a reader with nonzero extents (Medium for the RU type-4 pass arguments).

### R2-ASSET-263

`ROM2 Map Editor.exe` (EN), `L2.07421`, one window of 256 instructions ending at `L2.07451` inside the function
(`evidence/nav1-out/listings/en-ed-bridge-create-L2.07421.txt`, SHA-256 of the image in
`evidence/nav1-out/inputs.tsv`).

- Arguments x, y, extents e0 and e1 and a kind. When x or y is at most 7, or x + e0 or y + e1 is not below W - 8 or
  H - 8, the function jumps to `L2.07452`, which is outside the window; what it does there was not read.
- It allocates 0x11f bytes. When e1 > e0 or the argument kind is 0x21 the vtable is `L2.07453` and the kind
  pushed to the object initialiser `L2.07428` is 0x21; otherwise the vtable is `L2.07454` and the kind is 0x25.
  Position x and y are (cell << 8) + 0x80 (R2-ASSET-256 states the same for units and structures).
- The argument of `L2.07428` is the lowest value from 1 not found in the document id list at +0x390/+0x39c
  (`L2.07455` to `L2.07456`; the id map is shared with units, structures and ground sacks, R2-ASSET-256). A second
  search from 1 over the hash at +0x394 (`L2.07457`) sets document +0x8c to its result + 1 when that reaches +0x8c;
  that its result is the new object's id is not read (`L2.07428` unread). A kind row is linked from the list at
  document +0x2c or created at +0x3c.
- No store into a cell plane occurs in the 256 instructions read. The function continues past `L2.07451`.

**Confidence.** High for the 256 instructions as read (EN only; RU not read). Medium for calling the function the
bridge creator: "bridge" is the working label of this experiment; R2-ASSET-257 holds only the listing name and
"kind 0x25 for one orientation", and no string, caller or menu entry linking kind 0x21 to a bridge was read.
Unknown for the whole editor path: the tail of the function, the bridge delete, and whether
the editor writes type 1, 2 or 3 or a type-0 count when a bridge is placed.

**Unknown.** The editor's bridge write to the cell planes and to the type-0 counts. Run: in the original editor
place one bridge on a copy of an installed map, save, and compare type 0, 1, 2, 3 and 4 byte by byte with the
unedited map; repeat after deleting it.

**Amends.** R2-ASSET-257: its line "kind 0x25 for one orientation" becomes: kind 0x21 when e1 > e0 or the argument kind
is 0x21, else 0x25.

**Amended.** `R2-ENGINE-5502` reads the EN tool: a click passes extents 2 and 3, and a drag raises each extent below 2 to 2.

## ROM2 placement records: file census and editor writes

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-253 | ROM2 installed maps, EN 59 / RU 83: type-6 +0x28 high word equals the x low word, the low word is never 0, ids of types 4 and 6 share no value and ascend; 90 EN / 343 RU units name a sack. | High | ✔ promoted (branch candidate) | [EXP-2175](../experiments/EXP-2175-rom2-placement-write/RESULTS.md) |
| R2-ASSET-254 | ROM2 type-8 census: owner +0x04 is a unit id or 0 (25 ground sacks per root, x low byte 128); item ids high word 0, item word 0, binding 0 or a type-9 position whose cell is 0. | High / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2175](../experiments/EXP-2175-rom2-placement-write/RESULTS.md) |
| R2-ASSET-255 | ROM2 type-0 +0x20, +0x24, +0x2c equal the type-4, 6, 8 record counts and +0x28 the type-7 sum in all 142 maps; the editor counts CStructure, CUnit and sack-list objects; +0x88 is map +0xdc (EN). | High / Medium | ✔ promoted (branch candidate) | [EXP-2175](../experiments/EXP-2175-rom2-placement-write/RESULTS.md) |
| R2-ASSET-256 | ROM2 editor: structures, units and ground sacks share one id map; a new element takes the lowest free id from 1, map +0x8c becomes id + 1, positions are cell x 256 + 0x80. | High | ✔ promoted (branch candidate) | [EXP-2175](../experiments/EXP-2175-rom2-placement-write/RESULTS.md) |
| R2-ASSET-257 | ROM2 editor new unit, structure and ground sack: stores read for each; dialog fields, default type-11 contents and the object tool unread; EN bodies; RU masked-equal for the document creators L2.07414, L2.07415, L2.07416 only. | High / Medium / Unknown | ✔ promoted (branch candidate, amended) | [EXP-2175](../experiments/EXP-2175-rom2-placement-write/RESULTS.md) |
| R2-ASSET-258 | ROM2 editor delete removes the element's sacks, bound type-9 elements and type-11 entries with renumbering; other ids, map +0x8c stay; no type-7 or type-10 store in the read bodies; move changes x and y only. | High / Medium | ✔ promoted (branch candidate) | [EXP-2175](../experiments/EXP-2175-rom2-placement-write/RESULTS.md) |
| R2-ASSET-259 | ROM2 editor map reader refuses a structure with x or y at most 7 or within 8 cells of the far edge and replaces the object of a repeated id; EN bodies. | High | ✔ promoted (branch candidate) | [EXP-2175](../experiments/EXP-2175-rom2-placement-write/RESULTS.md) |

### R2-ASSET-253

Population: EN 59 and RU 83 maps (root `.alm` files and `scenario.res` members), named by SHA-256 in
`evidence/derived/census/inputs.tsv`; table `evidence/derived/census/{en,ru}-all.tsv`, program
`evidence/census.py`, reproduced byte-equal.

- Type 6, 0x28: in all 7,461 EN and 15,482 RU records the high word equals the low word of x (+0x00), and the
  low word is never 0.
- Type 6, 0x1c: 90 EN and 343 RU records name a sack. Each named sack has +0x04 equal to that unit's id and
  +0x08, +0x0c equal to the unit's x, y. No sack is named twice.
- Type 6, 0x20: EN {0:87, 2:6, 4:19, 6:6, 8:12, 10:7321, 12:8, 14:2}; RU 0..14 (4,902 zeros, 10,324 tens).
  Type 6, 0x2c: 3 EN and 22 RU records hold 0.
- Ids of types 4 and 6 never share a value and never repeat within a map. Both arrays are in strictly
  ascending id order in every map. The largest id is 1,148 in both roots.

The editor writer stores the 0x28 high word from object +4 and +6 (R2-ASSET-231, at its grade). The game reads
the low word only and stores it as unit +8 (R2-ENGINE-1326).

**Amends.** R2-ASSET-239: adds the 0x28, 0x1c, 0x20 and id measurements. The definition-id census is unchanged.

**Confidence.** High for the counts: the census walks every record to exact end. The reader of 0x20 is not
found in the bodies read (format page, R2-ENGINE-513); the value set alone gives no meaning.

### R2-ASSET-254

Same population and tables as R2-ASSET-253.

- Owner +0x04: a unit id (EN 90, RU 343) or 0 (25 per root). Ground sacks (+0x04 = 0): x low byte 128 in all 25
  per root; no tile outside the map.
- +0x10: EN {0:106, 100:4, 5000:1, 10000:3, 250000:1}, RU {0:359, same nonzero values}. Meaning Unknown for
  unit-owned sacks. For ground sacks the game passes it on (R2-ENGINE-1328).
- Item: u32 id, u16 word, u32 binding. The id lies in 258..64,635 EN and 258..64,667 RU with high word 0 in
  every item. The word is 0 in all 139 EN and 327 RU items; no reader of it is identified.
- Binding: 0 (EN 93, RU 230) or a 1-based type-9 position (EN 46, RU 97). Every bound type-9 element has
  cell (+8, +0xc) zero and +0x00 equal to the item's 0-based position in its sack. Modes: EN {0:45, 1:1},
  RU {0:91, 1:1, 5:5}. No element is bound twice.

**Confidence.** High for the measured values. Unknown for the meaning of +0x10 on unit sacks and of the item
word. Run that settles the item word and +0x10: copy a map, set the word to 1 and a ground sack's +0x10 to 500,
load it in `allods2.exe` and inspect the bag and its items.

**Amended.** R2-ENGINE-1803 finds the reader of the item word: stage C (EN only when Session +0x74 is 0, RU always;
R2-ENGINE-1328) gives an item of a unit-owned sack whose word
is nonzero to the owner's slot +0x44 (equip, Medium) and otherwise to the owner's bag. The clause that no reader is
identified no longer holds; the effect in play stays Unknown.

**Amended.** Every type-8 item ID matches itemname.bin. There are zero misses among 139 EN and 327 RU occurrences. [EXP-2404 Q28](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q28).

### R2-ASSET-255

Census, 142 maps, both roots: +0x20 equals the type-4 element count, +0x24 the type-6 record count, +0x2c the
type-8 sack count, +0x28 the sum of the three type-7 array counts. High. `+0x2c` equals the type-8 sack count
including the ground sacks (`t0.+0x2c_equals_t8_sacks` 59 of 59 EN and 83 of 83 RU maps; `t8.f04_class` zero 25
per root).

Editor (writer `en-ed-b1`, `en-ed-b2` listings of R2-ASSET-231, read as text; RU by that claim's masked
equality): +0x20 counts container objects that pass IsKindOf CStructure, +0x24 those that pass CUnit, +0x28
is the sum of the three type-7 array counts, +0x2c is the sack-list count. Ground-sack objects (CBackPack)
are counted by neither `+0x20` nor `+0x24`; the type-8 record of a ground sack is counted by `+0x2c` (25 of 115
EN, 25 of 368 RU records).

Dword 0x88 is map +0xdc (EN). The EN map-properties routine `L2.07417` sets it to 1, raises it to the largest
level of the units whose owner's word at [+0x38] is 1, subtracts 1 when the result is above 1, and opens a
dialog (`en-ed-ui-L2.07417.txt`). Person-unit level is the largest of four stats of the matching table row
divided by 20; other units use the first digit '1'..'5' of the matching catalog string, else 1. Installed
0x88: EN {1:48, 2:4, 3:4, 4:3}, RU {1:55, 2:8, 3:8, 4:12}. The save routine also sets map+0xdc to 1 and
rewrites it in its placed-item loop (R2-ASSET-231); whether that loop gives the `L2.07417` value is not read.

**Amends.** R2-ASSET-231: the type-0 counts that size types 4, 6 and 8 now have their counted objects read.
The format page's earlier sentence on the two placed-item counts is narrowed. R2-ASSET-122: dword 0x88 has a
computing routine.

**Confidence.** High for the census and the EN computation. Medium for when `L2.07417` runs and for RU
(not compared). The dialog's write-back, the value the save loop (EN L2.07278, L2.07279) writes to map+0xdc and
the game meaning of 0x88 are Unknown. Run: open the
map-properties dialog of map 10 in the editor, change the value, save, compare type-0 +0x88.

**Amended.** R2-ENGINE-1842 reads one probable game use of 0x88: the EN join compares its receiver's +0x1cc with two
bounds of the joining character and refuses it as too strong or too weak; that the receiver is the Session whose +0x1cc
holds 0x88 is Medium, and the client's bounds are Unknown.

### R2-ASSET-256

One id map (CMapWordToOb at map +0x390, keyed by the id word) holds structures, units and ground-sack objects
(`en-ed-doc-L2.07418.txt`, `en-ed-doc-L2.07419.txt`, `en-ed-doc-L2.07420.txt`, `en-ed-doc-L2.07421.txt`). Each
creator takes the lowest id of 1 or more that no object holds; map +0x8c is raised to id + 1. Positions are
cell x 256 + 0x80. The structure creator treats id 0xffff as "assign a new id". In the census no type-4 or
type-6 id repeats and none is shared (R2-ASSET-253).

**Confidence.** High for the read stores (EN; RU `L2.07414`, `L2.07415`, `L2.07416` masked-equal to EN,
150/150, 256/256, 120/120). That the game needs the ids distinct is Unknown; the load of a shared id is not
read. Run: copy map 10, set a unit's 0x28 low word to a structure id, load it and click the structure.

### R2-ASSET-257

- Unit (`en-ed-ui-L2.07422.txt`, `en-ed-ui-L2.07423.txt`, `en-ed-doc-L2.07419.txt`): the template unit (a CUnit built
  by `L2.07424`) gets x, y, owner = the current player (players[map +0x3b4 - 1]) and an id; map +0x90 is raised to
  the template's group. A template sack is copied with +0x3c = the id, its bound type-9 elements are copied and
  appended, and the unit's sack index is set to the new sack's position. `L2.07419` copies the template,
  clears +0x0e, +0x72, +0x76 and +0x8a, sets +0x2a and +0x2e to x and y.
- Structure (`en-ed-ui-L2.07425.txt` L2.07426..L2.07427, `en-ed-doc-L2.07420.txt`): placed only after the footprint
  test; x, y, id 0xffff, word +0x102 (file +0x0c) from a view field, owner = the current player when the template
  has none. `L2.07420` calls the object initialiser (`en-ed-obj-init-L2.07428.txt`) and, for the classes that hold
  type-11 entries, creates a default 11a (12 bytes), 11b (84 bytes) or 11c (12 bytes) entry from a global default
  record, replacing an entry with the same id.
- Ground sack (`en-ed-ui-L2.07422.txt` L2.07429..L2.07430, `en-ed-doc-L2.05153.txt`, `en-ed-doc-L2.07431.txt`):
  created only when the sack dialog returns OK and the sack holds an item. A kind-3 object (`L2.07432`) with
  id, x, y and owner = the map's default player object; sack +0x3c = id, +0x40/+0x44 = x/y. The writer then
  writes +0x04 = 0 for a CBackPack owner.
- Bridge (`en-ed-doc-L2.07421.txt`): lowest free id and kind 0x25 for one orientation; the rest is not interpreted.

RU scope: `compare/editor.tsv` pairs only the document creators `L2.07414` (150/150), `L2.07415` (256/256) and
`L2.07416` (120/120). The UI bodies `L2.07422`, `L2.07423` and `L2.07425` (owner = current player, template sack
copy, footprint test, dialog OK condition) have no RU listing and are claimed for EN only.

**Confidence.** High for the stores read. Medium for the class-to-list link (by list identity). Unknown: the
fields the unit dialog sets (type, face, flags, definition id, group, words 0x24 and 0x26), the structure kind
from the catalog selection, the default record contents, +0x10 of a new sack (constructor `L2.07433`
unread), and which tool writes decorative objects (no separate object record or tool body found; in this
experiment an object is a type-4 element). Runs: save a map after placing each kind in the original editor
and compare the new record with the template.

**Amended.** EN placement writes unit +4, +6, +0xa and structure +4, +6, +0xa, +0x102. Sack +0x48 starts at zero. The amount after OK remains Unknown. [EXP-2404 Q7](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q7).

### R2-ASSET-258

Delete (EN bodies; RU as stated):

- Unit (`en-ed-doc-L2.07434.txt`): every sack whose +0x3c is the unit's id is emptied and removed; each bound
  type-9 element is removed with later bindings renumbered; later sacks' owners get their new sack positions;
  type-9 elements with +4 = 0, mode word 8 and key = the id are removed; the object and its id leave the map.
  RU `L2.07435` removes only the sack at the unit's sack index, when its +0x3c is the id.
- Structure (`en-ed-doc-L2.07436.txt`, RU `L2.07437` equal 200/200): type-9 elements with +4 = 0, mode word 4 and
  key = the id are removed with renumbering; 11a, 11b and 11c entries with the id are removed when the class
  predicates `L2.07284`, `L2.07286`, `L2.07287` hold; the object is deleted.
- Ground sack (`en-ed-doc-L2.07438.txt`, EN only): its sack, bound type-9 elements and object are removed.
- No other object's id changes, map +0x8c is not lowered, and these bodies store to no type-7 or type-10
  record: script references to a removed id are left in place.
- Move (`en-ed-ui-L2.07439.txt`, EN): a dragged structure or unit gets x, y = cell x 256 + 0x80 and +0x2a, +0x2e
  copies; occupancy bits are recomputed; nothing else changes. At save the unit's 0x28 high word and the
  x, y of its sack follow the new x, y.

Root scope: EN bodies read; RU removes only the sack at the unit's sack index (`compare/editor.tsv` `unit-delete`
equal 22 of 256); ground-sack delete and move are read in EN only.

**Confidence.** High for the stores in the read bodies. Medium for the class predicates and for "script
references stay": that is the boundary of the bodies read, not a read of the whole save. Unknown: RU
deletion of a second sack of the same owner; script node behaviour after a delete. Runs: in the RU editor
delete such a unit, save, reload; in the EN editor delete a unit named by a type-7 node, save, load in the game.

### R2-ASSET-259

The editor reader's structure add (`en-ed-doc-L2.07440.txt`, `en-ed-doc-L2.07441.txt`) refuses a structure with
x at most 7, y at most 7, x + width at least W - 8, or y + height at least H - 8, and replaces the object of an
id already in the map (read in EN only).

**Confidence.** High for the EN bodies. RU is not claimed.

## ROM2 item rows: the value 12 and the Slot of weapons

Terms: row = one entry of an Armors, Shields, Weapons or MagicItems collection of `data/data.bin` inside
`world.res`; parameter i carries title i + 1 (R2-ASSET-107); Slot = the title of parameter 4 in Armors,
Shields and Weapons (R2-ASSET-111).

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-297 | ROM2 data.bin item rows hold 12 only as Slot of Armors 27 to 30 (boots) and Price of Shields 1; no Weapons or MagicItems field is 12; Staff and Shaman Staff are Slot 1, attackType 3, range 6 and 5. | High / Medium | ● active (amended) | [EXP-2182](../experiments/EXP-2182-rom2-staff-flee/) |
| R2-ASSET-298 | ROM2 itemname.pkt kind (ID >> 8) & 0xf equals the data.bin Slot of the row for all 395 equipment records; kind 12 is 23 records of Armors rows 27 to 30; no record of kind 12 is a weapon. | Medium | ● active (amended) | [EXP-2182](../experiments/EXP-2182-rom2-staff-flee/) |

### R2-ASSET-297

Table `generated/derived/find12.tsv` and `summary.tsv` (program `evidence/itemcensus.py`, parser `dump.py` over
the grammar of `data.py` of EXP-2060; the `world.res` of the EN and RU roots hash to
`863b15ce6a304263d9ed97ca14426db42e07825b91165b39d5adf4054d9dd8a9`; reproduced byte-equal, run 1 against
`evidence/reproduction.tsv`). Population: every row of the four collections, every parameter, every u16 of the
14-byte raw block of an Armors, Shields or Weapons row, every element of its second dword array and the raw
byte of a MagicItems row. Fields examined per root (parameters, raw u16, second dwords, raw bytes): Armors 30
rows 510, 210, 0, 0; Shields 9 rows 153, 63, 0, 0; Weapons 27 rows 459, 189, 0, 0; MagicItems 96 rows 192, 0,
0, 96. Every collection is equal in EN and RU (names, parameters, raw values, strings).

- Value 12 occurs five times per root: Armors 27 Shoes, 28 Soft Boots, 29 Chain Boots and 30 Plate Boots in
  parameter 4 (title Slot), and Shields 1 Buckler in parameter 2 (title Price). It occurs in no Weapons field,
  no raw u16, no second dword and no MagicItems byte.
- Weapons Slot is 1 in 26 rows and -1 in row 23 (`rem`, -1 in every field, R2-ASSET-111). The armour Slot
  values are 4 (1 row), 5 (1), 6 (8), 7 (5), 8 (4), 9 (3), 10 (4) and 12 (4); all 9 Shields rows hold Slot 2.
- Staff (row 13) and Shaman Staff (row 14): Slot 1, attackType 3, physicalMin and physicalMax 0, range 6 and 5,
  2 handed 2, sutableFor 2. These are the R2-ASSET-111 values, re-read.

**Confidence.** High for the values, in both roots: the parser ends at the payload end and the two reads agree.
Medium that Slot is what the engine calls an item's type: the title name alone does not show it. R2-ASSET-298
joins Slot to the kind nibble of the item ID, and R2-ENGINE-1441 reads the engine side. The object `+0x44` type of
a built item is not read here (R2-ENGINE-711, R2-ENGINE-265).

**Unknown.** Any separate shop-specific interpretation of class beyond the equipment check.

**Evidence.** EXP-2182 `generated/derived/find12.tsv`, `slot-census.tsv`, `summary.tsv`; `evidence/dump.py`.

**Amended.** Equipment class comes from ID bits 5..7. EN L2.01054 tests material in descriptor word +0x1c + 2 times class. The seven raw mask offsets 0 through 12 by twos match the data. Direct loader provenance remains Unknown. [EXP-2404 Q10](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q10).

### R2-ASSET-298

Table `generated-itemname/{en,ru}-kind-slot.tsv`, `-summary.tsv`, `-find.tsv` and `-records.tsv` (program
`evidence/itempkt.py`, walking `data/itemname.pkt` with the record layout of R2-ASSET-207: a 9-byte header,
then per record u16 ID, flag, byte 5, length L and L attribute bytes; the walk ends at the payload end and no
record has a misaligned attribute list). 491 records in each root; the two roots' outputs are byte-equal. Kind
= (ID >> 8) & 0xf, the item factory's kind (R2-ENGINE-1141). Kind census: 1:154, 2:37, 4:11, 5:14, 6:56, 7:28,
8:30, 9:20, 10:22, 12:23, 14:96.

Join of an equipment record to its data.bin row (kind 1 Weapons, kind 2 Shields, any other kind except 14
Armors, row = ID & 0x1f): all 395 equipment records have Slot equal to kind and none differs. Kind 12 holds
23 records: rows 27 (5 records), 28 (6), 29 (3) and 30 (9), the four boots rows of R2-ASSET-297. No record of
kind 12 reaches a Weapons row; no record has 12 as flag or byte 5; 107 weapon records carry tag id 12 and 24
records carry the value 12 under another tag (tag ids and values are R2-ASSET-207 attribute data; their meaning
is not read here), listed in `*-find.tsv`.

The kind 14 (MagicItems) join in `evidence/itempkt.py` masks the ID with 0x1f, which is not the row the item
factory uses for kind 14: the factory passes the low byte, row = ID & 0xff (R2-ENGINE-1141, R2-ASSET-207). The
committed `*-kind-slot.tsv` rows `14 magic row 93` and `14 row absent 3` come from that mask; the 3 "absent"
rows are IDs 0x0e20, 0x0e40 and 0x0e60 (low byte 32, 64, 96). The 96 kind 14 IDs have low bytes 1 to 96, so with
the low byte all 96 records meet the 96 MagicItems rows; the counts 93 and 3 carry no meaning. The join result
for kinds 1, 2 and 4 to 12 stands.

**Confidence.** Medium. The itemname.pkt walk was generated once (the generation run of this experiment that
carries the item records), not reproduced, and R2-ASSET-207's layout is reused. The kind-Slot agreement is a
property of the rows read, not a rule the engine states; R2-ENGINE-1141 gives the kind split in the EN factory.

**Unknown.** A second run of `evidence/itempkt.py` into a scratch directory would reproduce or refute the byte
equality.

**Amended.** R2-ASSET-420 restates the Slot-kind join over the same 395 equipment records at High, from a census program of EXP-2223 whose tables are reproduced byte-equal; R2-ASSET-421 restates the kind census above. The grade of this card is not changed.

**Evidence.** EXP-2182 `generated-itemname/`; `evidence/itempkt.py`.

## ROM2 Spells delivery and speed, Units MP regeneration, and the building casters of maps 72 and 81

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-333 | EN world.res Spells: Delivery 2 on rows 1, 2, 5, 10, 11, 16, Effect Speed 200, 384, 200, 60, 60, 200; Max Range 0..10; Units MP regeneration 0 on 114 of 180 rows, 50..150 on 66 (one run, tables not reproduced). | High / Medium | ✔ promoted (branch candidate) | [EXP-2190](../experiments/EXP-2190-rom2-building-casters/RESULTS.md) |
| R2-ASSET-334 | The 27 building-caster records of map 72.alm (equal in EN and RU) have radius +0x00 of 5 (10), 6 (15), 7 and 8, spells 10 (7), 2 (6), 16 (5), 6 (5), 5 (2), 18 (2) and power 255, 30 or 50; map 81.alm holds 3 (radius 8, 6, 6). | High | ✔ promoted (branch candidate) | [EXP-2190](../experiments/EXP-2190-rom2-building-casters/RESULTS.md) |

### R2-ASSET-333

Input: EN `world.res` `data/data.bin` (full SHA256 `aa9952354f1cbc4329528dff49ed4a6d9c875877b3ce22fe2a1c48b12d3b84d6`), grammar
of the EXP-2144 probe, group H (Spells, 29 rows; `world.res` is the same file in both roots by R2-ASSET-178). Column c of a row carries
title c + 1. Columns used (row, name, Complication, Mana Cost, Delivery, Max Range, Effect Speed): 1 Fire Arrow 3, 3, 2, 7, 200;
2 Fire Ball 10, 30, 2, 10, 384; 5 Ice Missile 3, 3, 2, 7, 200; 10 Lightning 10, 10, 2, 7, 60; 11 Prismatic Spray 20, 80, 2, 7, 60;
16 Diamond Dust 3, 3, 2, 7, 200. The other 23 rows have Delivery System 1 and Effect Speed 0, except rows 20, 21, 28 and 29
(Bless, Haste, Curse, Slow) with -1. Max Range over the 29 rows: 7 10 6 5 7 6 10 5 3 7 7 5 5 6 6 7 6 5 5 5 5 5 1 6 0 7 0 5 5
in row order (0 on Summon and Shield, 1 on Teleport). The titles name Delivery System, Max Range and Spell Effect Speed
(by title; the meaning of a column is by its title and by the cast routine's reads, R2-ENGINE-1567).

Units group E, the column titled "MP regeneraton" (column 7): 180 rows, 0 on 114, 50 (1 row), 73 (16), 80 (5), 81 (11), 90 (7), 100 (16), 109 (4), 122 (2), 135 (2),
150 (2). The "HP regeneraton" column (column 5) holds 0 to 200. The Humans group F has no column whose title holds "regen" (0 columns).
The Units rows' value is the divisor `+0x9e` through the stat reader of R2-ENGINE-777.

**Confidence.** High for the values from one generation run; the table reads were not reproduced (a whole-file parse with no residue; EN only; RU world.res is equal by R2-ASSET-178). Medium for the
column-to-engine-field binding of Effect Speed and MP regeneration (by title and by the reads of R2-ENGINE-1567 and R2-ENGINE-777).

**Evidence.** [EXP-2190](../experiments/EXP-2190-rom2-building-casters/RESULTS.md) question 3.

### R2-ASSET-334

Derived from the committed type-9 table of R2-ASSET-230 (`type9-bit2.tsv`, columns `+0x00`, x, y, mode, key, spell byte `+0x16`, power byte `+0x18`), no new
read of the maps. Map `72.alm` of `scenario.res`: 27 mode-4 records in both roots (the rows are equal in EN and RU). Radius `+0x00`: 5 on 10 records, 6 on 15, 7 on 1, 8 on 1.
Spell rows (R2-ENGINE-1009): 10 Lightning on 7 (radius 6 on 5, 5 on 2), 2 Fire Ball on 6 (5 on 4, 6 on 2), 16 Diamond Dust on 5 (6 on 4, 5 on 1), 6 Poison Cloud on 5 (6 on 3,
5 on 2), 5 Ice Missile on 2 (radius 8 and 7), 18 Stone Curse on 2 (radius 6 with power 50, radius 5 with power 30). Power 255 on the other 25. Map `81.alm`: 3 records, radius 8
with spell 8 (power 99), radius 6 with spell 14 (99), radius 6 with spell 2 (99).

**Confidence.** High for the counts (a derived tally of a committed table, EN equals RU on the sorted rows for map 72).

**Evidence.** [EXP-2190](../experiments/EXP-2190-rom2-building-casters/RESULTS.md) question 1.

## ROM2 Units healers and break-off thresholds

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-293 | ROM2 Units: of 180 populated template rows (241 ordinals, 61 empty), 40 book Heal, all by a knownSpells mask and none by a Spell slot; of those only Succubus has Wimpy (33..137); Withdraw 100/90/60/15 on 20 rows. | High / Medium | ● active (amended) | [EXP-2181](../experiments/EXP-2181-rom2-heal-withdraw/) |

### R2-ASSET-293

Table `generated/derived/census.tsv` (program `evidence/census.py` over EXP-2143 `units.tsv` and EXP-2082
`known-spell-books.tsv` and `unit-slots.tsv`; both roots' `world.res` hash to
`863b15ce6a304263d9ed97ca14426db42e07825b91165b39d5adf4054d9dd8a9`; reproduced byte-equal). One row per
Units ordinal 1..241 with Withdraw, Wimpy, the knownSpells mask and whether Heal (24), Teleport (23) and
Invisibility (12) are booked. A knownSpells mask books its spells in a new book and sets the mage bit;
without one the Spell 1..3 slots are booked (R2-ENGINE-652).

- Heal booked (40 rows, all with knownSpells, none through a slot): Dragon 1..5, Orc_Shaman 1..5,
  M_Skeleton 3..5, Druid, Druid_Mercenary, Druid_Preacher, Druid_Male/Female/Leader 2..5, Succubus 1..5,
  MercenaryDruidBase and MercenaryDruid60..110. Withdraw and Wimpy are 0 on all of them except Succubus,
  Wimpy 33, 53, 85, 137, 137.
- Withdraw above 0 (20 rows): Goblin_Sling 1..4 60, Orc_Bow 1..4 90, Bat_Sonic 1..4 15, MercenaryOrc and
  MercenaryOrcBase, MercenaryOrc60..110 100.
- Wimpy above 0 (46 rows): Goblin_Pike 1..5 10, Goblin_Sling 1..5 8, Bat_Sonic 1..5 4, Bee 1..5 3,
  Squirrel 1..5 5, Wolf 20, 32, 51, 82, 82, Spider 5, 8, 13, 20, 20, Succubus as above, Dino 10, 16, 26, 41,
  41, Sheep 1.
- -1 in both (constructor default kept, R2-ENGINE-777): Catapult, CatapultBase, MercenaryCatapult, Human.
- Teleport booked: Orc_Sword 4 and 5 (slot 1). Invisibility booked: 23 rows.

The predicates compare health `+0x94` with these values as signed integers (R2-ENGINE-1003), so they are
hit points, not fractions of HPmax.

**Confidence.** High for the values and the booking rule over these tables. The census covers Units
template rows in RU (`known-spell-books.tsv` and `unit-slots.tsv` are RU). 61 of the 241 ordinals are empty
rows (blank name, no Withdraw or Wimpy value; `census.tsv` ordinals 1 to 25, 29 to 63, 130), so 180 rows
carry data. Medium: books of heroes, summons and loaded units are not read; the EN knownSpells loop is not
compared (R2-ENGINE-1247); Human-table books are outside the census. Medium that a row's values
reach a placed unit (the loader condition of R2-ENGINE-777 and R2-ENGINE-1001) and that a knownSpells row is
exactly a row of `known-spell-books.tsv` (EXP-2082 derived it; its rule is not re-read here).

**Evidence.** EXP-2181 `RESULTS.md` questions 3 and 4.

**Amended.** Orc_Sword.4 and Orc_Sword.5 both start with manaMax 0 in EN and RU. Neither can pay the Teleport cost of 60 at that maximum. [EXP-2404 Q14](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q14).

## ROM2 Units and Humans movementType

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-327 | ROM2 Units table (EN equals RU): movementType is 1 in 155 of 180 populated rows, 2 in 10 (Ghost, Bee) and 3 in 15 (Bat_Sonic, Dragon, Succubus); tokenSize is 1 in 155 rows, 2 in 20, 3 in the 5 Dragon rows. | High / Medium | ● active (branch candidate) | [EXP-2188](../experiments/EXP-2188-rom2-area-spells/RESULTS.md) |
| R2-ASSET-328 | ROM2 Humans table (EN equals RU): MovementType is -1 in all 284 populated rows (5 of 289 empty), so a Human keeps the Unit constructor's default kind 1. | High / Medium | ● active (branch candidate) | [EXP-2188](../experiments/EXP-2188-rom2-area-spells/RESULTS.md) |

### R2-ASSET-327

Both roots' `world.res` hash to `863b15ce6a304263d9ed97ca14426db42e07825b91165b39d5adf4054d9dd8a9`; the
table `data/data.bin` inside hashes to `aa9952354f1cbc4329528dff49ed4a6d9c875877b3ce22fe2a1c48b12d3b84d6`.
The Units table has 241 entries, 61 with no values and 180 rows of 62 values. The columns are, by value index,
typeID 29, tokenSize 31 and movementType 32 (title 33), named by the table's title list. The
derived tables `generated/derived/{en,ru}-units-movement.tsv` list every row; the two locales are equal on
ordinal, typeID, tokenSize and movementType.

| movementType | Rows | Names (five rows each) | typeID | tokenSize |
|---|---|---|---|---|
| 1 | 155 | every other row | many | 1 (135 rows), 2 (20 rows) |
| 2 | 10 | Ghost, Bee | 69, 73 | 1 |
| 3 | 15 | Bat_Sonic, Dragon, Succubus | 70, 71, 105 | 1, 3 (Dragon), 1 |

tokenSize is 1 in 155 rows, 2 in 20 rows (all movementType 1) and 3 in the 5 Dragon rows.

**Confidence.** High for the values and counts as stored in the table; both locales read. Medium that
column index 32 is the value the engine stores in byte +0x4a (R2-ENGINE-1213 and R2-ENGINE-482 state it; the
Units reader's store was not read here) and for what the values mean beyond the column's title
(R2-ENGINE-1530). The title strings name the columns; a name alone is not a fact about their effect.

**Amends.** R2-ENGINE-482: its Unknown on the value table of MovementType is read here (values 1, 2, 3 in 155,
10 and 15 Units rows); the writers of byte +0x4a remain unread.

**Evidence.** [EXP-2188](../experiments/EXP-2188-rom2-area-spells/RESULTS.md) question 1; program
`evidence/units_movement.py` over the grammar of `evidence/data.py`.

### R2-ASSET-328

The Humans table has 289 entries, 5 empty and 284 with 26 values. Column 22 (title MovementType) is -1 in all
284 (`generated/derived/{en,ru}-human-movement.tsv`; EN equals RU). The Humans reader stores a column value
only when it is not -1 (R2-ENGINE-319), and the Humanoid constructor runs the Unit constructor, whose
initializer stores byte +0x49 = 1 and byte +0x4a = 1 (EN `L2.01793`, RU `L2.01794`, EXP-2111 `en-q1-unit-init`
listings), before the template load. So a Human and a Humanoid have kind 1 unless another writer changes byte
+0x4a (R2-ENGINE-1530).

**Confidence.** High for the table counts in both locales. Medium for the default kind: the reader's skip rule
is taken from R2-ENGINE-319, and no census of every writer of byte +0x4a was made.

**Evidence.** [EXP-2188](../experiments/EXP-2188-rom2-area-spells/RESULTS.md) question 1.

## ROM2 Units rows: damage digits the sheet derives

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-343 | Of 180 ROM2 Units rows (EN equals RU) 165 carry attackKind -1 and 15 kind 3; the R2-ENGINE-1607 decode gives the row's min and max for 167 (Medium), other digits for 12, and 255..4035 for F_Skeleton.5, whose maximum is below its minimum. | High / Medium | ● active (amended, branch candidate) | [EXP-2193](../experiments/EXP-2193-rom2-combat-stats/RESULTS.md), [EXP-2427](../experiments/EXP-2427-char-figures/EXP-2427.md) |

### R2-ASSET-343

Both roots' `world.res` hash to `863b15ce6a304263d9ed97ca14426db42e07825b91165b39d5adf4054d9dd8a9` and the table
`data/data.bin` inside to `aa9952354f1cbc4329528dff49ed4a6d9c875877b3ce22fe2a1c48b12d3b84d6`. The Units table
has 241 entries, 61 without values and 180 rows. By column title, attackKind is -1 on 165 rows and 3 on 15 rows
(Bat_Sonic, Bee and Spider, five levels each); no row carries 1 or 2. The RU count of R2-ENGINE-483 is extended to EN: both locales equal. The derived tables
`evidence/generated/data/{en,ru}-units-card.tsv` (selected columns per row) and `{en,ru}-card-damage.tsv` are equal
between the roots apart from the locale column.

Stored bytes follow R2-ENGINE-483 (kind -1: raw min and spread when min < 128 and spread <= min + 255, else
min(min/15, 127) | 0x80 and min(spread/15, 255); kind 3: raw) and the sheet decodes them as R2-ENGINE-1607
(truncating division). Result: 153 of 165 kind -1 rows and 14 of 15 kind 3 rows read as the row's min..max; F_Skeleton.5
(min 262, max 197, spread -65) reads 255..4035 (Amended below); these 12 rows would differ (Medium):

| Row | attackKind | Row min..max | Sheet min..max |
|---|---:|---|---|
| Goblin_Pike.5 | -1 | 131..262 | 120..240 |
| Orc_Sword.5 | -1 | 262..517 | 255..510 |
| Orc_Bow.5 | -1 | 197..393 | 195..390 |
| Ogre.5 | -1 | 655..910 | 645..900 |
| Troll.5 | -1 | 492..747 | 480..735 |
| Dragon.5 | -1 | 328..492 | 315..465 |
| Orc_Shaman.5 | -1 | 131..262 | 120..240 |
| F_Zombie.5 | -1 | 197..393 | 195..390 |
| A_Skeleton.5 | -1 | 197..393 | 195..390 |
| Wolf.5 | -1 | 131..262 | 120..240 |
| Spider.5 | 3 | 131..262 | 45..2010 |
| Dino.5 | -1 | 262..517 | 255..510 |

**Confidence.** High for the row values and counts as stored in the table, both locales read. Medium for the sheet
column: it assumes the client bytes +0x154/+0x155 equal the server bytes +0xb4/+0xb5 and that the sheet's flags
object is the displayed object and its +0x1b8 & 0x11 is zero for a Units-row creature (R2-ENGINE-1607: the
committed typeID column avoids the types R2-ENGINE-805 reads, about 30 other stores of +0x1b8 are unread, and kind 3
sets server unit flag 0x10, R2-ENGINE-483, whose client counterpart is unread; for the 15 kind-3 rows the sheet
would show the raw bytes if it is, and Spider.5 would not show 45..2010), and it rests on R2-ENGINE-483 (RU
reader; EN not read).
F_Skeleton.5 stores a max below its min in the table; the reader's byte store of a negative spread is not modelled.

**Evidence.** [EXP-2193](../experiments/EXP-2193-rom2-combat-stats/RESULTS.md) question 1; programs
`evidence/units_columns.py` over the grammar of `evidence/data.py` and `evidence/card_damage.py`.

**Amended.** R2-ENGINE-5881, R2-ENGINE-5887: the digits are the row's pair. The blow of a row with a weapon of attack type below 10 adds the weapon's bytes to the coded pair, and
the sheet shows that sum (with the second and elemental parts) only to the creature's owner (Medium).

**Amended.** [EXP-2427](../experiments/EXP-2427-char-figures/EXP-2427.md) question 2 closes F_Skeleton.5 (High, EN = RU). The reader divides the spread -65 by 15 with sign and keeps the low byte of -4: the pair is 145, 252. The blow reads both bytes without a sign: 255 plus a draw of 0 to 3780, so 255 to 4035 before armour, mean 2145; the row has no weapon. The sheet decodes the same 255-4035 (Medium as for the other rows). Nothing swaps, clamps or refuses the pair, and nothing divides by it.
He stands once on mission map 110 in both editions, four times on loose `havec_2.alm` in EN and 22 times on five loose maps in RU.

## ROM2 map loot, group and shop records

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-359 | ROM2 ALM type-8 loot parser EN L2.08239 / RU L2.08240 (113/113 masked-equal) uses one version-gated grammar (>= 0x3dd) consuming all 142 installed maps (59 EN, 83 RU) with 0 bytes left over. | High | ● active | [EXP-2197](../experiments/EXP-2197-rom2-map-planes-records/RESULTS.md) |
| R2-ASSET-360 | ROM2 ALM type-10 census over 142 maps (674 EN, 1696 RU root entries; 0 campaign): flags take bits 1/2/4/8 only (masks 0..14), position takes -1..9; 1 EN and 2 RU have pos>=0 with bit 1 clear. | High | ● active | [EXP-2197](../experiments/EXP-2197-rom2-map-planes-records/RESULTS.md) |
| R2-ASSET-361 | ROM2 ALM type-11a census over 142 maps (376 EN, 477 RU root entries; 0 campaign): 23 EN and 30 RU distinct flag masks; bit 1 occurs in 143 EN / 158 RU; bit 0x08 and bits >=0x80 never occur. | High | ● active | [EXP-2197](../experiments/EXP-2197-rom2-map-planes-records/RESULTS.md) |

### R2-ASSET-359

The ALM type-8 dispatcher arm in EN (`L2.08239..L2.08241`) and RU (`L2.08240..L2.08242`) matches 113 of 113
instructions after address masking (`evidence/derived/q4-type8-loot.tsv`). It loops `type0[+0x2c]` times (R2-ASSET-255);
each sack reads `u32 itemCount`, `u32 ownerId`, `u32 x`, `u32 y`, then when `formatVersion >= 0x3dd` (`989`; EN arm
`L2.08243`: `cmp dword ptr [ebp - 0x44], 0x3dd` then `jb` over the read) reads `u32 +0x10`, then loops `itemCount` times reading `(u32 itemId, u16 word, u32 binding)` (10 bytes per item).

Across all 142 installed maps (59 EN: 46 `scenario.res` + 13 root, 27 with sacks, 115 sacks, 139 items; 83 RU: 46
`scenario.res` + 37 root, 36 with sacks, 368 sacks, 327 items; all versions 1300 (EN 41, RU 45 maps) or 1600 (EN 18,
RU 38), both above `0x3dd`), the
strict parser of R2-ASSET-254 (`c.at != end` aborts) consumes every map's type-8 payload with **0 bytes left over**
per map. Independent cross-check: R2-ASSET-018's `structure-walk.tsv` reports `residue = 0` on all 83 of 83 RU maps
for `typeId = 8`. (The strict parser's `version >= 0x3dd` check agrees with the code exactly; no installed map has
version `0x3dd`.) The EXP-2197 install census
(`evidence/census/type8-loot-per-map.tsv`, read-only, reproduced byte-equal) parses each of the 142 maps' type-8
payload with this grammar: consumed bytes equal the declared payload size on every map, leftover 0 on every map, 115
sacks and 139 items in 27 of 59 EN maps, 368 sacks and 327 items in 36 of 83 RU maps.

**Confidence.** High for the EN/RU dispatcher grammar parity and for 0 leftover bytes on all 142 installed maps.

**Evidence.** [EXP-2197](../experiments/EXP-2197-rom2-map-planes-records/RESULTS.md) `evidence/derived/q4-type8-loot.tsv`
(derived from committed EXP-2068 dispatcher listings, EXP-2175 census tables and EXP-2003 `structure-walk.tsv`).

### R2-ASSET-360

Over all 142 installed maps, the 46 campaign maps per root carry 0 type-10 entries (R2-ASSET-122), and the root `.alm`
maps carry 674 EN (13 maps) and 1,696 RU (37 maps) entries (R2-ASSET-132; recomputed from `t10-entries.tsv` into
`evidence/derived/q6-type10-groups.tsv`).

Flag dword (`+0x08`) values (no bit above 8 ever occurs):

| Mask | Bits set | EN count | RU count |
|---:|---|---:|---:|
| 0 | none | 6 | 26 |
| 2 | 2 | 268 | 649 |
| 3 | 1, 2 | 7 | 22 |
| 4 | 4 | 0 | 5 |
| 6 | 2, 4 | 326 | 881 |
| 7 | 1, 2, 4 | 0 | 4 |
| 10 | 2, 8 | 35 | 62 |
| 14 | 2, 4, 8 | 32 | 47 |

Per-bit totals: bit 1 in 7 EN / 26 RU; bit 2 in 668 EN / 1,665 RU; bit 4 in 358 EN / 937 RU; bit 8 in 67 EN / 109 RU.

Position dword (`+0x0c`) values: `-1` (666 EN / 1,668 RU), `0` (1 / 1), `1` (3 / 7), `2` (3 / 7), `3` (1 / 5), `4` (0 / 2),
`5` (0 / 2), `6` (0 / 1), `7` (0 / 1), `8` (0 / 1), `9` (0 / 1). Every entry with bit 1 set has `pos >= 0` (7/7 EN,
26/26 RU; 0 with `pos < 0`). Three entries carry `pos >= 0` with bit 1 clear: EN `CROSS2.ALM` index 1 (`flags=10, pos=0`)
and RU `CROSS2.ALM` index 1 (`flags=10, pos=0`) and `wsenigma.alm` index 5 (`flags=2, pos=2`); the type-10 pass sets
object `+0xb8 = -1` for those entries (R2-ASSET-120).

**Confidence.** High for all counts over the 142 installed maps.

**Amends.** none; extends R2-ASSET-132 (same totals, adds the per-mask and per-position tables).

**Evidence.** [EXP-2197](../experiments/EXP-2197-rom2-map-planes-records/RESULTS.md) `evidence/derived/q6-type10-groups.tsv`.

### R2-ASSET-361

Over all 142 installed maps, the 46 campaign maps per root carry 0 type-11a entries (R2-ASSET-122), and the root `.alm`
maps carry 376 EN (in 12 of 13 maps) and 477 RU (in 29 of 37 maps) entries (R2-ASSET-132; recomputed from
`t11a-entries.tsv` into `evidence/derived/q7-type11a-shops.tsv`).

Flag dword (`+0x04`) distinct masks (23 in EN, 30 in RU):

| Mask | Bits set | EN | RU | Mask | Bits set | EN | RU |
|---:|---|---:|---:|---:|---|---:|---:|
| `0x00` | none | 0 | 2 | `0x36` | 0x02,0x04,0x10,0x20 | 10 | 10 |
| `0x02` | 0x02 | 0 | 1 | `0x37` | 0x01,0x02,0x04,0x10,0x20 | 18 | 18 |
| `0x14` | 0x04,0x10 | 26 | 26 | `0x41` | 0x01,0x40 | 8 | 8 |
| `0x20` | 0x20 | 21 | 28 | `0x43` | 0x01,0x02,0x40 | 7 | 7 |
| `0x21` | 0x01,0x20 | 2 | 2 | `0x60` | 0x20,0x40 | 31 | 49 |
| `0x22` | 0x02,0x20 | 51 | 62 | `0x61` | 0x01,0x20,0x40 | 16 | 22 |
| `0x23` | 0x01,0x02,0x20 | 26 | 26 | `0x62` | 0x02,0x20,0x40 | 15 | 17 |
| `0x24` | 0x04,0x20 | 2 | 4 | `0x63` | 0x01,0x02,0x20,0x40 | 11 | 11 |
| `0x25` | 0x01,0x04,0x20 | 4 | 4 | `0x64` | 0x04,0x20,0x40 | 0 | 1 |
| `0x30` | 0x10,0x20 | 11 | 15 | `0x70` | 0x10,0x20,0x40 | 11 | 36 |
| `0x31` | 0x01,0x10,0x20 | 7 | 7 | `0x71` | 0x01,0x10,0x20,0x40 | 8 | 12 |
| `0x32` | 0x02,0x10,0x20 | 0 | 2 | `0x72` | 0x02,0x10,0x20,0x40 | 55 | 60 |
| `0x33` | 0x01,0x02,0x10,0x20 | 17 | 21 | `0x73` | 0x01,0x02,0x10,0x20,0x40 | 13 | 14 |
| `0x34` | 0x04,0x10,0x20 | 0 | 2 | `0x74` | 0x04,0x10,0x20,0x40 | 0 | 3 |
| `0x35` | 0x01,0x04,0x10,0x20 | 6 | 6 | `0x76` | 0x02,0x04,0x10,0x20,0x40 | 0 | 1 |

Per-bit totals: `0x01` in 143 EN / 158 RU; `0x02` in 223 / 250; `0x04` in 66 / 75; `0x08` in 0 / 0; `0x10` in 182 / 233;
`0x20` in 335 / 433; `0x40` in 175 / 241; bits `>= 0x80` in 0 / 0.

**Confidence.** High for all counts over the 142 installed maps.

**Amends.** none; extends R2-ASSET-132 (same totals, adds the per-mask and per-position tables).

**Evidence.** [EXP-2197](../experiments/EXP-2197-rom2-map-planes-records/RESULTS.md) `evidence/derived/q7-type11a-shops.tsv`.

## ROM2 Units rows: names and serverID low WORDs

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-371 | ROM2 Units (EN = RU): the 180 rows with typeID, face and serverID have 180 distinct names (the 61 others share the empty name); 157 serverIDs lie in 600..999, 22 in 10030..10079, and Human's is -1. | High | ✔ promoted (branch candidate) | [EXP-2200](../experiments/EXP-2200-rom2-creature-card/RESULTS.md) |

### R2-ASSET-371

`world.res` `data/data.bin` Units rows through the probe's units reader
(`evidence/derived/probe/units/en-rows.tsv`, `ru-rows.tsv`; the two tables are equal from the
header on): 241 rows. The 61 rows without parameters have the empty name; the 180 rows with
typeID, face and serverID have 180 distinct names. Their serverIDs are their own low WORDs except
Human's (-1, low WORD 0xffff), and no low WORD repeats.

- 157 serverIDs lie in 600..999.
- 22 lie in 10030..10079: CatapultBase 10070, MercenaryCatapult 10079, MercenaryDruidBase 10030
  and MercenaryDruid60..110 10034..10039, MercenaryTrollBase 10040 and MercenaryTroll70..110
  10045..10049, MercenaryOrcBase 10050 and MercenaryOrc60..110 10054..10059.
- Human (typeID -1) has serverID -1.

In the 13 typeID/face pairs that 64 rows share (R2-ENGINE-1273), 22 of the 23 values outside
1..0x9ff fall in four pairs and the other nine pairs have none: pair (26, 1) 2 of 3 rows,
(100, 4) 7 of 8, (101, 1) 7 of 8, (102, 3) 6 of 6. Human's pair is not shared. The per-pair table
is on the data.bin format page.

**Confidence.** High: the whole file parses in both roots.

**Amends.** R2-ENGINE-1273: the low WORDs and their ranges are computed.

**Evidence.** [EXP-2200](../experiments/EXP-2200-rom2-creature-card/RESULTS.md), question 4.

## ROM2 script nodes: type vectors of the installed maps

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-363 | In the 46 campaign maps of both ROM2 roots each ordinary action and check ID has one ten-code type vector in every node, except action 6 (six vectors) and check 65538 (two); EN and RU agree. | High | ✔ promoted (branch candidate) | [EXP-2198](../experiments/EXP-2198-rom2-script-operands-texts/) |
| R2-ASSET-364 | In the 46 campaign maps of both ROM2 roots every script node has a nonempty name and nonempty text in all ten 64-byte fields (at most 45 and 23 bytes), and every trigger has a nonempty prefix (at most 56 bytes). | High | ✔ promoted (branch candidate) | [EXP-2198](../experiments/EXP-2198-rom2-script-operands-texts/) |

### R2-ASSET-363

Population: the 46 `scenario.res` ALM maps of `rom2-en` and `rom2-ru` (1334 action and 986 check nodes per root) and the
loose ALM files (EN 3 action vectors; RU 7 action and 5 check vectors, not tabulated on the format page). Per node the
ten type codes at +0x74 are read. Scenario result: 35 action vectors and 21 check vectors per root, equal between roots.
Action 6 has the six vectors that `formats/rom2-alm/script.md` lists, told apart in the 46 maps by the value of slot 0
(3; 1; 15; 10; 11; 4, 5 or 14), and the compiler reads type codes only (R2-ENGINE-1680); check 65538 has two. No node has a value in
8000..9999 under type 2, 3 or 4. The compiled layout of each vector follows R2-ENGINE-1680 (checks: R2-ENGINE-044);
`evidence/derived/census/vectors.tsv` lists every vector with its layout and node count.

**Confidence.** High for the vectors and counts (full census of the population named; no other install archive).
The layout column depends on R2-ENGINE-1680 and R2-ENGINE-044.

**Evidence.** [EXP-2198](../experiments/EXP-2198-rom2-script-operands-texts/) `evidence/census_q1.py`,
`evidence/derived/census/vectors.tsv`.

### R2-ASSET-364

Population: the 46 `scenario.res` ALM maps of `rom2-en` and `rom2-ru`: 1334 action nodes, 986 check nodes and 715 (EN) or
714 (RU) triggers per root. Per node the name field (+0x00..+0x3f) and the ten 64-byte text fields (+0x9c..+0x31b), per
trigger the prefix (+0x00..+0x7f), are tested for a nonzero first byte. Result: every one of the 1334 and 986 nodes has a
nonempty name, and all 13340 action and 9860 check text fields are nonempty; every trigger prefix is nonempty. The longest
terminated lengths are 45 (action name), 34 (check name), 23 and 22 (action and check text field) and 56 (trigger prefix).
Bytes follow the first terminator in 1145 (EN) and 1143 (RU) action names, 893 and 891 check names, all trigger prefixes,
and in 11207 and 11171 action and 8573 and 8547 check text fields. The loose `.alm` files of the roots are separate rows of
`evidence/derived/census/text-fields.tsv` (per kind and operation ID). The census records lengths and counts only; it does
not say what the fields mean, and the program's use of them is R2-ENGINE-1681.

**Confidence.** High for the counts (full census of the population named; no other install archive).

**Evidence.** [EXP-2198](../experiments/EXP-2198-rom2-script-operands-texts/) `evidence/census_q4.py`,
`evidence/derived/census/text-fields.tsv`.
## ROM2 script authoring census: type-9 values, action 6 selectors, word 65538, registers, node words and triggers (EXP-2201)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-375 | In the 46 ROM2 campaign maps per root every trigger row with both sides set has a word-65538 check on its right (EN 1341, RU 1337); registers named by actions 3, 8 and check 19 are 70..83, above every check slot, in all but one node. | High | ● active (branch candidate) | [EXP-2201](../experiments/EXP-2201-rom2-script-authoring/RESULTS.md) |

### R2-ASSET-375

Population: the 46 campaign maps of each root's `scenario.res` and the loose `.alm` files (EN 13, RU 37), with
hashes in `inputs.tsv`. Counts are per root for the campaign maps; EN and RU campaign counts are equal unless both are
given. Each row cites its table under `evidence/derived/census/`.

| Measure | Count | Table |
|---|---|---|
| Check 21 type-9 values; all are type-4 ids of the same map, kinds 0x1c and 0x1d | 24 (12 + 12); RU loose 1 (0x1d) | `q1-type9-slots.tsv` |
| Action nodes with a type-9 slot | 0 | `q1-type9-slots.tsv` |
| Action 6 nodes by selector p0: 1, 3, 4, 5, 10, 11, 14, 15 | 1, 8, 20, 32, 1, 7, 19, 14 | `q2-action6.tsv` |
| Check nodes of word 65538; slot 0 of type 1 / type 7 | 164; 160 / 4 (value 0) | `q3-check65538.tsv` |
| Word-65538 checks named by a trigger; values | 153; 0..1229 | `q3-check65538.tsv` |
| Trigger rows with both sides set and a word-65538 right side: left other / left 65538 | EN 1278 / 63, RU 1275 / 62; RU loose 6 / 0 | `q3-trigger-sides.tsv` |
| Registers named by actions 3, 8 and check 19, p0 above the map's check slots: action 3, action 8, check 19 | 48, 197, 208 | `q3-register-operands.tsv` |
| Check 19 whose p0 is an ordinary check slot | 1 | `q3-register-operands.tsv` |
| Largest check-slot count of a map; register p0 range | 54; 0..83 | `q3-register-indices.tsv` |
| Action nodes of word 65538, slot types 5 and 6 | 46; EN loose 14, RU loose 40 | `q3-register-operands.tsv` |
| Node word +0x48: actions 0; checks 0 / 1 | 1334; 824 / 162 | `q4-word48.tsv`, `q4-word48-by-operation.tsv` |
| Check / action nodes; duplicate, zero or above-5000 IDs | 986 / 1334; 0 | `q4-nodes.tsv` |
| Triggers; flag 0 / 1 | EN 715, RU 714; EN 130 / 585, RU 129 / 585 | `q4-triggers.tsv` |
| Rows by comparison code 0..5 | EN 661, 159, 96, 24, 12, 389; RU 660, 158, 95, 24, 12, 388 | `q4-triggers.tsv` |
| Rows naming a check ID no node has | 1 | `q4-triggers.tsv` |
| Triggers whose first left check ID is 0 | campaign 0; EN loose 4, RU loose 11 | `q4-triggers.tsv` |
| Action 4 nodes, named by a trigger | 46, 46 | `q5-outcome-nodes.tsv` |
| Action 5 nodes, named by a trigger | 81, 75 | `q5-outcome-nodes.tsv` |
| Check 18 nodes, named by a trigger | 1, 0 | `q5-outcome-nodes.tsv` |
| Nodes of checks 2, 3, 22 or 27 in the 46 campaign maps of either root and the loose `.alm` files (EN 13, RU 37); no other install archive counted | 0 | `q6-coordinate-ops.tsv` |

Loose maps also use action 6 selectors 2, 3, 5, 14 and 17. Coordinate operands in the installed maps are type 5 and
type 6 pairs: checks 7, 14, 15, 16, 25 and actions 21, 24, 25, 29 (`q6-coordinate-ops.tsv`).

**Confidence.** High for the counts: a full parse of the population named; no other install archive is counted.
The check-register numbers of a map follow the compile rule of R2-ENGINE-1727 on the assumption that every ordinary
check compiles; reference resolution is not modelled.

**Evidence.** [EXP-2201](../experiments/EXP-2201-rom2-script-authoring/RESULTS.md) `evidence/census.py`,
`evidence/derived/census/*.tsv`.

## ROM2 shipped map.reg values

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-383 | ROM2 world.res map.reg (EN = RU): Path Finding values and ScanShift equal the code defaults; costs Flowers 8 and Savanna 8 differ. | High / Medium | ● active (amended) | [EXP-2203](../experiments/EXP-2203-rom2-fidelity-checks/) |

### R2-ASSET-383

The `world.res` entry `data/map.reg` of each root, read through the `&YA1` grammar (magic 0x31415926, 32-byte records), holds 28 integer keys under three sections; the two decoded tables are equal. Key names are stored at most 15 characters long (`StaticScanAhead`, `DynamicScanAhea`, `StaticRefreshRa`, `DynamicRefreshR`, `DynamicByStatic`, `StaticIsntNeede`).

- Path Finding: SpeedMultiplier 8, StaticScanAhead 5, DynamicScanAhead 3, StaticRefreshRate 16, DynamicRefreshRate 32, DynamicByStaticLookup 3, StaticIsntNeeded 5 (full names as the constructor of R2-ENGINE-1472 asks them).
- Scanning: ScanShift 7.
- Terrain, cost: Land 8, Grass 8, Flowers 8, Sand 14, Cracked 6, Stones 12, Savanna 8, Mountain 16, Water 8, Road 6. Flowers (code default 9) and Savanna (default 11) differ from R2-ENGINE-1472; the other eight equal it.
- Terrain, pass: Mountain, Water and Road 1; the other seven 0. The constructor of R2-ENGINE-1472 asks no Pass key.

**Confidence.** High for the keys and values of the entry in both roots. Medium for the value the engine uses: the opener and loader of R2-ENGINE-1472 are not interpreted, and whether the getter matches a 16-character key name against its 15-character stored form is not read. For Path Finding and ScanShift the effective value is the same either way; for Flowers and Savanna it is 8 when the file is applied, the code default otherwise.

**Unknown.** `world_srv.res` was not read. A run of the original that times a unit across a Savanna cell settles which Savanna cost applies.

**Amends.** R2-ENGINE-1472's "the values in the file are unread": read.

**Amended.** R2-ENGINE-5050 reads the lookup: it compares 15 characters without case, so a 16-character key matches its stored form; `world_srv.res` holds the same entry; that the values apply in play stays Medium.

## ROM2 cell event 23 in shipped maps: mission 53 and the census (EXP-2204)

Population: every `.alm` member of every top-level `.res` archive of the EN and RU roots (only `scenario.res` holds
maps; every archive's envelope parses), 59 EN and 83 RU maps. Arrays are read in file order: type-7 actions, checks,
triggers. A pad is a type-4 element of kind 48, the Data.bin Buildings row Teleport Pad (R2-ASSET-317).

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-386 | ROM2 53.alm (EN = RU) holds action node 37 (op 25: 23, 255, 15, 121, 15, 121, 13, 22) as the one action of trigger 25, whose one condition row compares check 38 (op 7: 89, 15, 121) with check 6 (op 65538: 4) under comparison code 5. | High | ● active (branch candidate) | [EXP-2204](../experiments/EXP-2204-rom2-cell-portal/RESULTS.md) |
| R2-ASSET-387 | ROM2 maps (59 EN, 83 RU) hold 9 action 25 nodes per root, all with p0 = 23, and 16 EN / 18 RU type-9 records (mode below 4, cell nonzero) with event byte 23 handed to the writer; 18 event-23 cells per root lie at a pad's base + (1, 1). | High | ● active (amended, branch candidate) | [EXP-2204](../experiments/EXP-2204-rom2-cell-portal/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-ASSET-386

`53.alm` has the same SHA256 in both roots,
`06ff7fd431b96ace1376f4491eea5d61d5230a7dc252dbd0a4c12b3656dc2c33`. It holds 87 type-4 elements, no type-9 element,
54 actions, 41 checks and 27 triggers.

- Trigger index 25 (latch flag 1) has one condition row: left check ID 38 (index 35, op 7, values 89, 15, 121)
  against right check ID 6 (index 5, op 65538, value 4) under comparison code 5 (the signed comparison codes are
  R2-ENGINE-059).
- Its one action is ID 44, action index 37, op 25, values 23, 255, 15, 121, 15, 121, 13, 22, 0, 0.
- Action 25 then writes event 23, power 255, source (15, 121), target (13, 22) on cell (15, 121) (R2-ENGINE-1775,
  R2-ENGINE-1776), and a unit that reaches the centre of (15, 121) is passed to the cell move with target (13, 22)
  (R2-ENGINE-1778; Medium, see below).
- The map has no pad, so the entry cell shows no Teleport Pad structure. Action index 9 (ID 14, op 21, values 15,
  121, 13, 22, 7, 100) is in no trigger.

Among the type-9 elements (none), the 27 triggers and the direct callers of `L2.03589` (R2-ENGINE-1776), the event on
cell (15, 121) is written only by trigger 25's action; before it fires that cell holds no event. Medium: the scan of
the callers is limited to E8/E9 and 4-byte values, a map state entered by load rather than from the start is not read,
and the cell-move callers in the script handler range are unread.

**Confidence.** High for the fields (census of the map; arrays in file order). Medium that a unit is moved
(R2-ENGINE-1778: High / Medium, refusal Medium). Medium for "unit 89 within 4 of the cell" and for "the register of
check 6 keeps 4": check op 7's helper `L2.03287` was not read (R2-ENGINE-1315), and the right operand is a map result
register initialised from parameter 0 (R2-ENGINE-043), not a constant; no committed table searches the actions of map 53
for a writer of register 6.

**Unknown.** When check 38 is true. A run of the original settles it: load a copy of mission 53 and record check 38's
result while unit 89 approaches cell (15, 121).

**Evidence.** [EXP-2204](../experiments/EXP-2204-rom2-cell-portal/RESULTS.md) `evidence/census.py`, `evidence/derived/census/a25-nodes.tsv`, `a25-trigger-checks.tsv`, `maps.tsv`, `inputs.tsv`.

### R2-ASSET-387

Action 25 nodes, both roots alike: 53 has one (index 37), and 93, 94, 95, 96 have two each (index 0 with cell
(102, 34) and target (74, 72); index 7 with its own cell). Every node has p0 = 23, p4 nonzero and (p4, p5) = (p2, p3),
and every node is the action of one trigger. No action 25 cell is also a type-9 event cell of its map. Eight per root
have a pad whose base cell is the event cell − (1, 1); the 53 node has none.

Type-9 records (R2-ASSET-230): the stage writes an event only for mode below 4 and a nonzero cell (R2-ENGINE-1776).

| Root | Mode < 4, cell, event 23 | Of them, target = own cell | Event 23 at cell (0, 0) | Mode 4, byte 23 |
|---|---|---|---|---|
| EN | 16 (93: 7, 94: 2, 95: 5, 96: 2) | 5 | 1 | Inout, sholotl |
| RU | 18 (the same and wsordeal: 2) | 6 | 3 | Inout, sholotl |

Records at cell (0, 0) are not written by the stage; mode-4 records are structure casters (R2-ENGINE-1006), not cell
events. Event-23 cells, type-9 and action 25 together: 25 EN, 27 RU; 18 per root lie at a pad's base + (1, 1).
Pads: 45 EN (27 with no event at base + (1, 1)), 56 RU (38).

So the moves a map can make are, at Medium: 11 EN / 12 RU type-9 records with a target other than their own cell,
handed to the event writer at load, and the 9 action 25 nodes per root, handed to it when their trigger fires; a move
needs the unrefused write, the unrefused cell move and a unit that reaches the step. A record whose target is its own
cell passes the unit's own cell to the cell move.

**Confidence.** High for the counts (generated, then reproduced byte for byte into scratch). Medium that a written
record moves a unit: it rests on R2-ENGINE-1778, and a write refused by bit 0 of the `+0x20000` byte map
(R2-ENGINE-1776) is not modelled. Medium that the pad offset is the pad's centre: the pad's size is not read here.

**Unknown.** Whether a pad without an event moves a unit. A run of the original settles it: in a copy of a map with
such a pad, walk a unit onto the cell at its base + (1, 1).

**Evidence.** [EXP-2204](../experiments/EXP-2204-rom2-cell-portal/RESULTS.md) `evidence/census.py`, `evidence/derive.py`, `evidence/derived/census/{summary,a25-nodes,t9-cell-events,t4-kind48}.tsv`, `evidence/derived/join/{event23-cells,kind48-events}.tsv`.

**Amended.** [EXP-2408 Q22](../experiments/EXP-2408-runs-2d/EXP-2408.md#q22). EN, Medium outside the traced step. A pad alone with no event and no pending command destination gives no teleport on arrival. The building centre supplies neither event 23 nor the target. An old pending ground move or a separate script can still move a unit.

## ROM2 script nodes: shipped caster actions 21 and 24 (EXP-2202)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-379 | Both ROM2 roots ship 5 action 21 nodes (4 in triggers of maps 60, 71, 95) and 3 action 24 nodes (map 96) in the scenario maps, RU also loose Valley2.alm node 2; 4 of their 5 triggers fire once, 3 on a constant check. | High / Medium | ● active (branch candidate, amended) | [EXP-2202](../experiments/EXP-2202-rom2-script-actions/RESULTS.md) |

### R2-ASSET-379

Census of the 46 scenario maps of each root and the loose maps in each root directory (`evidence/census/inputs.tsv` names every map by SHA256). EN and RU scenario rows are equal. Slot values are listed in operand order (R2-ENGINE-1741, R2-ENGINE-1742); spell names follow R2-ENGINE-1536 (Poison Cloud 6, Blizzard 7, Wall of Earth 17) and R2-ENGINE-025 (Stone Curse 18).

| Map | Node | Action | Operands | Trigger |
|---|---:|---:|---|---|
| 53 | 14 | 21 | from (15, 121) at (13, 22), Blizzard, power 100 | none |
| 60 | 6 | 21 | from (23, 66) at (23, 66), Poison Cloud, power 100 | 3, four times |
| 71 | 5 | 21 | from (66, 47) at (66, 50), Wall of Earth, power 99 | 28 |
| 95 | 26 | 21 | from (66, 25) at (66, 25), Poison Cloud, power 100 | 0 |
| 95 | 27 | 21 | from (69, 27) at (69, 27), Poison Cloud, power 100 | 0 |
| 96 | 15 | 24 | from (26, 69) at unit 20, Stone Curse, power 100 | 0 |
| 96 | 16 | 24 | from (26, 69) at unit 21, Stone Curse, power 32768 | 0 |
| 96 | 17 | 24 | from (26, 69) at unit 22, Stone Curse, power 32768 | 0 |
| Valley2 (RU loose) | 2 | 24 | from (105, 27) at unit 556, Stone Curse, power 255 | 0 |

Triggers (comparison codes and check results per R2-ENGINE-059 and R2-ENGINE-043; check bodies per R2-ENGINE-1315):

- Map 60 trigger 3 runs node 6 in all four action slots when check 5 (check 15: player 1, cell (23, 66)) is at most check 12 (constant 2); latch flag 1.
- Map 71 trigger 28 runs node 5 alone; constant 0 == constant 0; latch flag 1.
- Map 95 trigger 0 runs action 2, nodes 26 and 27, and an action 28 node; constant 0 == constant 0; latch flag 1.
- Map 96 trigger 0 runs action 2 and nodes 15, 16, 17; constant 0 == constant 0; latch flag 1.
- RU Valley2 trigger 0 runs node 2 and an action 8 node when check 1 (check 21 on the type 9 operand 551) == 0 and check 3 (R[74]) == 0; latch flag 0.

No EN loose map holds action 21 or 24. Action 21 has no node with p5 = 0 in either root, so the 99 default is never used by a shipped map.

**Confidence.** High for the census (generated, then reproduced byte for byte). Medium for the spell names (R2-ENGINE-025, R2-ENGINE-1536; that p4 is a Spells row number is not read). Medium for the plain meanings of checks 15 and 21 (R2-ENGINE-1315 helper results) and for when the latch flag 0 trigger repeats: it depends on whether the action 8 node changes R[74], which the census does not read.

**Unknown.** How often Valley2 returns to the enabling condition in play. The run that settles it: in the original RU program, load the loose Valley2 map, destroy object 551 and count the Stone Curse casts at unit 556.

**Evidence.** [EXP-2202](../experiments/EXP-2202-rom2-script-actions/RESULTS.md) `evidence/census.py`, `evidence/census/target-nodes.tsv`, `action21-24-triggers.tsv`, `action21-24-checks.tsv`, `inputs.tsv`, `evidence/README.md` (reproduction receipt).

**Amended.** RU Valley2 trigger 0 requests one Stone Curse on 556 and increments register 74. Repetition is blocked while check 1 stays zero. Trigger 1 can reset the register when both checks are nonzero. [EXP-2404 Q22](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q22).

## ROM2 loose root maps: census of type-0 dwords 0x84 and 0x88 (EXP-2209)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-403 | ROM2 loose root maps (EN 13, RU 37, version 1600, 13 records each) hold type-0 dword 0x88 of 1..4 and dword 0x84 above 1; the shipped `[Maps]` entry `monsters.alm` is among the loose root `.alm` files in RU and not in EN. | High / Medium | ✔ promoted (branch candidate) | [EXP-2209](../experiments/EXP-2209-rom2-mp-solo/RESULTS.md) |

### R2-ASSET-403

The probe's map table reads every loose `.alm` file in the root directory of each install (EN 13,
RU 37). All have version 1600 and 13 records. Type-0 payload dwords at 0x84 and 0x88 (file
offset 40 + the payload offset):

| Root | Maps | 0x84 = 4 | 6 | 8 | 16 | 0x88 = 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|---|---|---|---|
| EN | 13 | 7 | 0 | 3 | 3 | 6 | 3 | 2 | 2 |
| RU | 37 | 15 | 1 | 9 | 12 | 10 | 8 | 7 | 12 |

Every loose map has dword 0x84 above 1, the value the map build stores in Session +0x74 when that
routine builds the map (R2-ENGINE-509, R2-ASSET-130; the loader of a root map is Unknown). The map
build stores dword 0x88 in Session +0x1cc (R2-ENGINE-509); the join compares its receiver's
+0x1cc with the character's two bounds (R2-ENGINE-1842; Medium that the receiver is that
Session). R2-ASSET-255 counts dword 0x88 over all maps of each root; this table is the loose
root subset. The shipped `srv.cfg` names one map, `monsters.alm` (R2-SESSION-506); it is among
the loose root `.alm` files in RU and not in EN.

**Confidence.** High for the census of the loose root maps of both roots. Medium that dword 0x88
is a map level: the meaning rests on the join's comparison, whose receiver identity and client
bounds are unread. Maps in archives and in other directories are not in this population.

**Evidence.** [EXP-2209](../experiments/EXP-2209-rom2-mp-solo/RESULTS.md) question 2:
`evidence/generated/data/en-loose-maps.tsv`, `ru-loose-maps.tsv`.

## ROM2 type-10 entries per root map and their percent values (EXP-2207)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-397 | ROM2 type-10 entries per root map: CROSS2 holds 238 per root, SHALLOW 108; percent e1 is 120 in 494 of 674 EN and 1,009 of 1,696 RU entries, above 120 in 166 and 662, and spans 5..7500 EN, 5..30000 RU. | High / Medium | ✔ promoted (branch candidate) | [EXP-2207](../experiments/EXP-2207-rom2-outpost/RESULTS.md) |

### R2-ASSET-397

Population: the committed table `EXP-2068` `out/maps/t10-entries.tsv`, one row per type-10 entry of the 13 EN and 37
RU root `.alm` maps (R2-ASSET-360's population; the campaign maps have none). `evidence/derive.sh` counts it into
`evidence/derived/q1-maps.tsv` (entries per map and root), `q1-percent.tsv` (entries per e1 value) and `q1-flags.tsv`
(entries per e2 value); a second run into scratch was byte-equal.

| Root | Maps | Entries | e1 = 120 | e1 above 120 | e1 below 120 | Distinct e1 | e1 range |
|---|---:|---:|---:|---:|---:|---:|---|
| EN | 13 | 674 | 494 | 166 | 14 | 22 | 5..7500 |
| RU | 37 | 1,696 | 1,009 | 662 | 25 | 72 | 5..30000 |

CROSS2.ALM has 238 entries in each root and SHALLOW.ALM 108, the two largest. The e2 counts equal R2-ASSET-360's
flag table.

By R2-ASSET-120 and R2-ENGINE-1816 an entry that matches a group object sets its reload to e1 × S / 100; the tables
count entries, not group objects built (not counted). An entry changes a group object only when the owner's +0x2c is
nonzero, the group's `L2.02798` value is nonzero and the entry matches the group. By R2-ENGINE-1817 the countdown
counts container passes: with S = 100 a countdown of 120 fires on the 121st pass (about 1,936 session ticks, Medium),
and the largest values, 7500 EN and 30000 RU, give reloads of 7,500 and 30,000 container passes (Medium).

**Confidence.** High for the counts of entries: they are computed from the committed table and reproduced. Medium for
the pass and tick values: matching, S = 100 (R2-ENGINE-1819) and the rate (R2-ENGINE-1817) are Medium.

**Unknown.** None beyond those of R2-ENGINE-1817 and R2-ENGINE-1819.

**Evidence.** [EXP-2207](../experiments/EXP-2207-rom2-outpost/RESULTS.md) question 1;
`evidence/derive.sh`, `evidence/derived/q1-maps.tsv`, `q1-percent.tsv`, `q1-flags.tsv`.

## ROM2 item identifiers: names, groups and inventory pictures (EXP-2223)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-419 | ROM2 `itemname.bin` holds the 491 distinct u16 item IDs of `itemname.pkt` in the same order and `itemname.txt` has 491 lines per root; the program joins line i to ID i (R2-ENGINE-2060). EN and RU files agree in count. | High / Medium | ● active (amended, branch candidate) | [EXP-2223](../experiments/EXP-2223-rom2-item-groups/) |
| R2-ASSET-420 | A ROM2 item ID splits into kind (bits 8-11), class (5-7), material (12-15), row (0-4); for 395 of 395 equipment IDs kind is the Slot of Data.bin row `row` and bit `material` of the row's word `class` is set. | High / Medium | ● active (amended, branch candidate) | [EXP-2223](../experiments/EXP-2223-rom2-item-groups/) |
| R2-ASSET-421 | The 491 ROM2 item IDs use kinds 1, 2, 4 to 10, 12 and 14 (Weapons, Shields, Armors Slots 4 to 10 and 12, MagicItems); class values index the 7 Shapes rows and material values the 16 Materials rows by position (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-2223](../experiments/EXP-2223-rom2-item-groups/) |
| R2-ASSET-422 | Each ROM2 root's `graphics.res` holds 491 `inventory/*.16a` members, byte-equal in EN and RU. The name rule plus `.16a` maps 491 IDs onto them. Six of eleven direct EN calls build `graphics/inventory/<name>.16a` (computed calls excluded). | High / Medium | ● active (branch candidate, amended) | [EXP-2223](../experiments/EXP-2223-rom2-item-groups/) |
| R2-ASSET-423 | EN and RU agree in `world.res` and the inventory pictures; no RU `itemname.txt` line holds an English Data.bin row name (EN 343 of 395); only EN ships `itemname.pat`, named by no ASCII string of `allods2.exe`. | High / Medium | ● active (branch candidate, amended) | [EXP-2223](../experiments/EXP-2223-rom2-item-groups/) |

### R2-ASSET-419

Population: `world.res` `data/itemname.bin` (982 bytes), `data/itemname.pkt` (7763 bytes) and `main.res` `text/itemname.txt` of `rom2-en` and `rom2-ru`; table `evidence/derived/census/summary.tsv`.

- `itemname.bin` is 491 little-endian u16 values; read in order they equal the u16 at +0 of the 491 `itemname.pkt` records of R2-ASSET-207 (`bin_equals_pkt_order` 1 per root). The 491 values are distinct. The u16 at record +2 is 1 in every record.
- `itemname.pkt` carries a 9-byte header: three zero bytes, a u32 record count (491) and a u16 payload size (7754); the record walk ends at byte 7763 (R2-ASSET-207). R2-ASSET-012 (High) lists the two files with the sizes 982 and 7763 in `world.res` and `world_srv.res`; R2-ASSET-212 (High / Medium) reads the same 7763-byte payload as 491 records in both roots; the counts agree.
- `itemname.txt` has 491 CRLF lines in each root (`txt_lines` in `summary.tsv`). The program joins line i to ID i: the loader appends each line to a text pool and inserts ID i with line i into the name map (R2-ENGINE-2060, R2-ENGINE-581, R2-ENGINE-267).
- `world.res` of the two roots has the same SHA256, so both item tables are byte-equal (`en-ru.tsv`).

**Confidence.** High for the counts, the order equality and the file sizes. Medium for the line join: it rests on the EN loader and the pool routines `L2.02962` and `L2.01929` (R2-ENGINE-2060); the RU loader is equal to the EN one under the mask but its pool routines were not read. A name is never printed here; the join was checked on the data side only by counting how many EN lines contain the Data.bin row name (343 of 395 equipment lines) and the material name (346 of 348 nameable lines), which supports the join but does not prove each line.

**Unknown.** Nothing the question asked.

**Amends.** None. R2-ENGINE-267 (High / Medium) already states that `itemname.txt` lines join in order with `itemname.bin` identifiers into name map `L2.00840`; this card adds the order equality with `itemname.pkt`, the 491 distinct identifiers and the 491 lines per root, and R2-ENGINE-2060 reads the loader that makes the join, at Medium for the join and consistent with 267. R2-ASSET-012, R2-ASSET-207 and R2-ASSET-212 read the same two files and are not changed.

**Evidence.** [EXP-2223](../experiments/EXP-2223-rom2-item-groups/) `evidence/derived/census/summary.tsv`, `items.tsv`, `en-ru.tsv`.

**Amended.** EXP-2402 joins the sacks: all 139 item words of the installed EN maps (46 campaign, 13 loose) and all 327 of the RU maps (46 and 37) are among the 491 numbers. High.

**Amended.** Every type-8 item ID matches itemname.bin. There are zero misses among 139 EN and 327 RU occurrences. [EXP-2404 Q28](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q28).

### R2-ASSET-420

The ID is the u16 that the client item record keeps at +6 (R2-ENGINE-2061) and that a sack item word stores in its low word (R2-ENGINE-1327). Fields as the program's getters read them: kind `(w >> 8) & 0xf`, material `(w >> 12) & 0xf`, class `(w >> 5) & 7`, row `w & 0x1f`; kind 14 (MagicItems) takes the whole low byte as the row (R2-ENGINE-1513).

| Kind | Data.bin collection | Row index | IDs |
|---|---|---|---:|
| 1 | Weapons (27 rows) | `row`, 1-based | 154 |
| 2 | Shields (9 rows) | `row`, 1-based | 37 |
| 4 to 10, 12 | Armors (30 rows) | `row`, 1-based | 204 |
| 14 | MagicItems (96 rows) | low byte, 1 to 96 | 96 |

- The Slot parameter (parameter index 4, title `Slot`) of the Armors, Shields or Weapons row `row` equals the ID's kind for 395 of 395 equipment IDs (`slot_eq_kind` in `items.tsv`). R2-ASSET-298 (EXP-2182, Medium) reads the same join over the same 395 records with the same kind census (1:154, 2:37, 4:11, 5:14, 6:56, 7:28, 8:30, 9:20, 10:22, 12:23, 14:96, restated in R2-ASSET-421) and corrects its own kind 14 join to the low byte, as here; R2-ASSET-297 reads the Slot values of the rows (Armors 27 to 30 hold 12) and R2-ENGINE-1441 cites the join for type 12. The result is the same as 298's and the two readings do not disagree.
- The 14-byte raw block of those rows is seven u16 words, one per class value. Bit `material` of word `class` is set for 395 of 395 equipment IDs (`mask_bit` in `items.tsv`). R2-ENGINE-403 states that class indexes the row's mask words and material is the bit tested; this is a data-side correlation with that statement. The program's fill of the descriptor words from this block was not read (the descriptor `+0x1c` source of the validity test `L2.01054` is not stated by any card), so "class-mask word" is the name R2-ENGINE-403 gives the words, not a read of this experiment.
- All 491 IDs have a row inside the collection; no ID uses kind 0, 3, 11, 13 or 15 (R2-ASSET-319 finds the same for sack items).

**Confidence.** High for the counts and the join over the shipped data, EN and RU (the files are byte-equal). Medium for naming the fields by the program's own read: R2-ENGINE-1513 and R2-ENGINE-2061 read the splits, the constructors' reads of the mask words are R2-ENGINE-403 (Medium on its unread factories). The mask-bit match is a data correlation at High as a count; that the program fills its descriptor from these words is Unknown here.

**Unknown.** The program read that fills the descriptor mask words from the 14-byte block of a row. Settle it with a window on the routine that builds the descriptor read by `L2.01054`.

**Amends.** R2-ASSET-298 (Medium, EXP-2182): the Slot-kind join over the 395 equipment records is restated at High. Reason: this experiment's census program `census.py` computes it again from the archives (generation run `gen1`) and its tables, `items.tsv` among them, are reproduced byte-equal in the run `regen` (`budget.jsonl`, commit `d493fa815`); 298 records its own pkt walk as generated once and not reproduced. The part of 298 that stays Medium (the agreement is a property of the rows, not a rule the engine states) is unchanged here. Cites R2-ASSET-297 and R2-ENGINE-1441, which read the same data and stay as they are.

**Evidence.** [EXP-2223](../experiments/EXP-2223-rom2-item-groups/) `evidence/derived/census/items.tsv`, `rows.tsv`.

**Amended.** EXP-2402 reads the other way round: the set bits of all 14-byte mask blocks give 395 numbers in each root, and every one has a record in `itemname.bin`. So the masks hold no thing without a name. High.

**Amended.** Equipment class comes from ID bits 5..7. EN L2.01054 tests material in descriptor word +0x1c + 2 times class. The seven raw mask offsets 0 through 12 by twos match the data. Direct loader provenance remains Unknown. [EXP-2404 Q10](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q10).

### R2-ASSET-421

Counts per kind over the 491 IDs, per root (equal): kind 1 154, 2 37, 4 11, 5 14, 6 56, 7 28, 8 30, 9 20, 10 22, 12 23, 14 96. Kinds 4 and 5 are the Armors rows with Slot 4 (Ring) and 5 (Amulet); kinds 6 to 10 and 12 are the Armors rows with Slot 6 to 10 and 12 (`rows.tsv`). Over the 395 equipment IDs the class values 0 to 6 hold 79, 97, 82, 79, 38, 7 and 13 IDs, and the material values 0 to 12, 14 and 15 hold 25, 48, 35, 6, 7, 43, 61, 32, 18, 21, 14, 15, 7, 16 and 47 IDs; material value 13 occurs in no ID (`totals.tsv`; kind by class and kind by material counts are in `groups.tsv`). For kind 14 the class and material nibbles carry the low byte and are not groups.

- Shapes (7 rows, by Data.bin position): Common, Uncommon, Rare, Very Rare, Elven, Bad, Good. Materials (16 rows): Iron, Bronze, Steel, Silver, Gold, Mithrill, Adamantium, Meteoric, Wood, Magic Wood, Leather, Hard Leather, Dragon Leather, Bone, Crystal, None (`names.tsv`).
- Class value c is read as Shapes row c+1 and material value m as Materials row m+1. Support: the equipment rows carry exactly seven class words (one per Shapes row), a material has 16 bit positions (one per Materials row), and material 15 (None) is the value of hats, caps, robes, dresses, cloaks, capes, gloves and shoes (R2-ASSET-207). The program's read of the Shapes and Materials rows by class and material (factor tables, R2-ENGINE-1513) was not read in this experiment.

**Confidence.** High for the counts. Medium for naming a class value by a Shapes row and a material value by a Materials row: the join is by position and shape of the data; no body that reads a Shapes or Materials name was read.

**Unknown.** Class captions in windows outside the information panel and ordinary item card.

**Amends.** R2-ASSET-298 (Medium, EXP-2182) holds the same kind census (1:154, 2:37, 4:11, 5:14, 6:56, 7:28, 8:30, 9:20, 10:22, 12:23, 14:96); the counts here equal it and are restated at High on the generation and reproduction runs named in R2-ASSET-420. R2-ASSET-297 holds the armour Slot values 4, 5, 6, 7, 8, 9, 10 and 12, which agree with the kinds above.

**Evidence.** [EXP-2223](../experiments/EXP-2223-rom2-item-groups/) `evidence/derived/census/groups.tsv`, `names.tsv`, `rows.tsv`.

**Amended.** EN shows no separate Shapes class label in the inspected information panel and ordinary item card paths for classes 0 through 6. Medium for this extension. [EXP-2409 Q35](../experiments/EXP-2409-runs-2e/EXP-2409.md#q35) gives the conditions and remaining limits.

### R2-ASSET-422

- `graphics.res` has 491 members `inventory/<name>.16a` in each root; names and bytes are equal in EN and RU (491 of 491 members byte-equal; the two `graphics.res` files differ elsewhere).
- The name of an ID is `%02d%02d%1d%02d` of material, kind, class, row, except kind 14, which is `%02d%02d%03d` of material, kind and the low byte (R2-ENGINE-2061). Over the 491 IDs the rule, with the suffix `.16a` added by this census, names 491 existing members and no member is left over (`ids_with_program_rule_picture` 491, `inventory_members_unreferenced_by_rule` 0 per root in `summary.tsv`; the member list of `graphics.res` is not committed).
- For example the picture of the ID with kind 1, class 0, material 0 and row 2 is `0001002.16a`; the picture of MagicItems row 44 is `0014044.16a`.

**Confidence.** High for the member census (491 members, byte-equal in EN and RU) and for the data match of the formatted name plus `.16a` against the 491 members (491 of 491). High for the `.16a` suffix and the `graphics\inventory\` prefix at six direct EN call sites (EXP-2404 Q26, including the shop path in R2-ENGINE-2062). Medium that every item picture shown follows this rule. The census covers direct rel32 calls and the absolute address only.

**Unknown.** Calls through computed addresses outside the direct EN census.

**Amends.** None. R2-ENGINE-714 names the loader and the folder; R2-ENGINE-2062 reads the loader. R2-ASSET-059 and R2-ASSET-066 read the `.16a` frame format and are not changed.

**Evidence.** [EXP-2223](../experiments/EXP-2223-rom2-item-groups/) `evidence/derived/census/items.tsv`, `summary.tsv`, `en-ru.tsv`.

**Amended.** Six of eleven direct EN calls to L2.03708 build `graphics/inventory/<name>.16a`. Kind 14 changes the name, with the same directory and suffix as other kinds at these sites. [EXP-2404 Q26](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q26).

### R2-ASSET-423

Compared files: `world.res` (`data/itemname.bin`, `data/itemname.pkt`, `data/data.bin`: equal), `graphics.res` `inventory/` (491 equal members), `main.res` `text/itemname.txt` (491 lines each; the text of a line is not committed, and `summary.tsv` shows that 0 of the 395 RU lines of equipment contain the English Data.bin row name against 343 of 395 in EN), `main.res` `text/itemname.pat` (EN 526 non-empty lines of the form `Common Bronze Bracers=Bronze Bracers`; RU has no such member).

- Neither `allods2.exe` holds an ASCII string that names `itemname.pat` (scan of every section of `allods2.exe` of the two roots for NUL-terminated ASCII strings containing `.pat` or `itemname`, `probe.py` `strings`: only `itemname.bin`, `itemname.pkt` and `itemname.txt` match). No UTF-16 form was searched and no other executable of the installs was scanned. Which program reads the pattern file is Unknown.
- The name builder, loader and picture rule agree EN and RU under the mask (R2-ENGINE-2060, R2-ENGINE-2061).

**Confidence.** High for the file comparison. Medium for the absence of a reader of `itemname.pat`: the scan covers literal ASCII strings of `allods2.exe` only, not a name built from pieces, a UTF-16 form or another executable.

**Unknown.** The reader of `itemname.pat` and whether EN item names are composed from it. Settle it with a run of the EN original on a copy of the install without the member, comparing item names.

**Evidence.** [EXP-2223](../experiments/EXP-2223-rom2-item-groups/) `evidence/derived/census/en-ru.tsv`, `summary.tsv`, `evidence/derived/nav1/scans/en-strings-item.txt`, `evidence/derived/nav2/scans/en-strings-pat.txt`.

**Amended.** The EN item lookup reads the ID map built from BIN and TXT (R2-ENGINE-2060). Neither mapped client contains a literal itemname.pat in ASCII or UTF-16LE. Constructed paths remain Unknown. [EXP-2404 Q27](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q27).

## ROM2 new maps of the map editor, map text bytes and font1 advances (EXP-2273)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-469 | ROM2 Map Editor EN/RU new map: side 16 + size choice (32..240), every type-1 tile the land's item data, every type-2 byte the altitude (0..126), type 3 zero; defaults 64 and 64 and Grass 0x11 are Medium (sort order, track bar messages). | High / Medium | ● active (amended) | [EXP-2273](../experiments/EXP-2273-rom2-editor-rest/EXP-2273.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-ASSET-470 | ROM2 Map Editor EN/RU new map options, both off by default: Randomize alts adds rand / 2730 - 6 (-6..6) to each type-2 byte in 7..120; Randomize tiles replaces each tile by a random word of its row of the table at L2.15415. | High / Medium | ● active (amended) | [EXP-2273](../experiments/EXP-2273-rom2-editor-rest/EXP-2273.md) |
| R2-ASSET-490 | ROM2 Map Editor (EN = RU) Randomize tiles, table L2.15415: a row is a base tile and the other tiles of its row, 2 to 7 words, 0xffff for none. The first row that holds the tile is taken; a seventh word comes once in 32768 draws. | High / Medium | ● active (branch candidate) | [EXP-2362](../experiments/EXP-2362-rom2-client-net/) |
| R2-ASSET-471 | ROM2 installed maps, EN 59 and RU 83: no type-5 player name, type-7 node name, node text or trigger prefix holds a byte above 0x7f before its first zero byte; every field is nonempty. | High | ● active | [EXP-2273](../experiments/EXP-2273-rom2-editor-rest/EXP-2273.md) |
| R2-ASSET-472 | ROM2 EN and RU graphics.res font1/font1.dat hold 224 advances, equal by range: glyphs 0x90..0xbf and 0xd0..0xdf all nonzero, 0x60..0x8f 15 zero of 48, 0xc0..0xcf 15 zero of 16, 0x00..0x5f 1 zero. | High | ● active | [EXP-2273](../experiments/EXP-2273-rom2-editor-rest/EXP-2273.md) |

### R2-ASSET-469

EN and RU `ROM2 Map Editor.exe`. Listings under `experiments/EXP-2273-rom2-editor-rest/evidence/native/`: the new-map command in `07-en-editor/code-L2.15416.txt` (to its early return), `08-en-editor/code-L2.15417.txt` and `10-en-editor/code-L2.15418.txt` (to its return at `L2.15419`); the dialog `07-en-editor/code-L2.15420.txt`, `code-L2.15421.txt`, `code-L2.15422.txt`, `code-L2.15423.txt`, `08-en-editor/jumparm-L2.15424.txt`, `12-en-editor/dialog-82.txt`, `07-en-editor/strings.tsv`; the map `07-en-editor/code-L2.15425.txt`, `code-L2.15426.txt` (both whole). RU: `13-ru-editor/`, `14-ru-editor/`, `09-ru-editor/grepstr.tsv`. After masking, every RU listing equals its EN twin (`evidence/derived/pairs.tsv`; the command's 256 RU lines all match, the dialog template rows 20 of 20).

1. **Command** EN `L2.15416` (RU `L2.15427`). It returns 0 when `L2.15428` (unread) returns 0. It builds the dialog (`L2.15420`: template 0x82, +0x118 = +0x11c = 0), stores 0x10 at dialog +0x120 and +0x124 (`L2.15429`, `L2.15430`) and runs it (`L2.15431`, unread). A result other than 1 (`cmp eax, 1`, `je L2.15418` at `L2.15432`) frees the dialog and returns 0.
2. **Dialog** (template 0x82, `Create NEW Map`, the same in both editors). Track bar 0x521 `Map Size` with labels 32, 64, 128, 192, 240; track bar 0x3f8 `Default altitude` (Low, High); combo box 0x3fe `Default Land` with style 0x50210103 (drop-down list, sort bit 0x100 set); check boxes 0x430 `Randomize &alts` and 0x431 `Randomize &tiles`. The data exchange `L2.15421` binds the three controls to +0x64, +0xa0, +0xdc and the check boxes to +0x118, +0x11c. The initialisation `L2.15422` calls `L2.15433`(1, 5, 1) on the size bar (unread; a range by the registry) and sends it 0x414 with 1 and 0x405 with (1, 2); it calls `L2.15433`(0, 0x7e, 1) on the altitude bar and sends 0x414 with 6 and 0x405 with (1, 0x40). It adds nine strings to the combo box (message 0x143) and stores at each returned index the item data (message 0x151): `Land` 0x14, `Grass` 0x11, `Sand` 0x91, `Savanna` 0xd1, `Cracks` 0x51, `Flowers` 0x191, `Rocky` 0x111, `High Rocks` 0x1d1, `Water` 0x211. It then selects index 2 (message 0x14e).
3. **OK** `L2.15423`. +0x5c = the altitude bar's reply to message 0x400. The size bar's reply minus 1 (`dec eax`, `cmp eax, 4`, `ja L2.15434`) indexes the table at `L2.15424`: 0 stores 0x20, 1 stores 0x40, 2 stores 0x80, 3 stores 0xc0, 4 stores 0xf0, any other value 0x40, at +0x124; +0x120 = +0x124. +0x60 = the item data (message 0x150) of the selection (message 0x147).
4. **Map.** The accepted arm allocates 0x3b8 bytes and calls `L2.15425`(dialog +0x120 + 0x10, dialog +0x124 + 0x10, dialog +0x60, dialog +0x5c) (`L2.15435`..`L2.15436`); `L2.15425` passes the four arguments to the map constructor `L2.15426`, allocates two blocks of W × H bytes at +0x3ac and +0x3b0 and stores +0x3b4 = 1. `L2.15426` stores W at +0 and H at +4, allocates W × H bytes at +0x14, 2 × W × H at +0xc and W × H at +0x10, and in one loop over the W × H cells (`L2.15437`..`L2.15438`) stores the low byte of argument 4 at +0x14, the low word of argument 3 at +0xc and 0 at +0x10. The planes +0xc, +0x14 and +0x10 are the type-1, type-2 and type-3 records the writers save (R2-ASSET-232).

So a new map is square, side 16 plus the size choice: 48, 80, 144, 208 or 256, 80 by default. Every type-1 tile holds the chosen land's item data, every type-2 byte the altitude bar position (0..126, 64 by default), every type-3 byte 0. The combo box sorts its strings, so index 2 is `Grass` (0x11) rather than `Sand`, by the sort bit and the Windows sort order (Medium). The options of R2-ASSET-470 run next; then `L2.15439`(0, 0, 0, 0) and `L2.15440` (unread; a shading block at +0x3ac and its copy, by the registry) and a copy of the map (`L2.15441`) at document +0x54. At save the writers set the first 8 × W tiles to the last tile and mask every tile with 0x23ff (R2-ASSET-233), which leaves a uniform tile of 0x11 unchanged.

**Confidence.** High for the dialog code, the template, the map constructor and the fill, EN and RU. Medium for the default land: the combo box's sort order is Windows behaviour, not read. Medium for the track-bar ranges set through `L2.15433`. Medium for the defaults 64 and 64: the position messages 0x405 and 0x414 are read as the track bar's from their numbers, and `L2.15433` is unread.

**Unknown.** Run: EN original editor, File New with the defaults, save, and compare the type-1, type-2 and type-3 records of the file with 0x11, 64 and 0 over 80 × 80 cells.

**Builds on.** R2-ASSET-231, R2-ASSET-232, R2-ASSET-233.

**Evidence.** [EXP-2273](../experiments/EXP-2273-rom2-editor-rest/EXP-2273.md) question Q5; passes 07 to 14.

**Amended.** [EXP-2408 Q8](../experiments/EXP-2408-runs-2d/EXP-2408.md#q8). EN, Medium for standard slider replies and alphabetical combo order. The untouched 80 by 80 map predicts 6400 copies of tile 17, height 64 and object 0. Copying the last tile over the first eight rows and masking leave that tile unchanged.

### R2-ASSET-470

EN and RU `ROM2 Map Editor.exe`. Listings: `10-en-editor/code-L2.15418.txt`, `07-en-editor/code-L2.05741.txt`, `07-en-editor/code-L2.15442.txt`, `12-en-editor/code-L2.15443.txt` (all whole) under `experiments/EXP-2273-rom2-editor-rest/evidence/native/`; RU `14-ru-editor/code-L2.15427.txt` calls the twins `L2.15444` and `L2.15445`.

1. **Randomize alts** (check box 0x430, dialog +0x118, tested at `L2.15446`). For every cell whose type-2 byte b has 7 <= b < 0x79 (`cmp byte ptr [edx + ebp], 0x79`, `jge`; `cmp ..., 6`, `jle`), it adds q - 6, where q = r / 2730 by the multiply with 0xc00c00c1 and shift 11 (`L2.15447`..`L2.15448`), r from `L2.15443`. `L2.15443` steps a per-thread seed by seed × 0x343fd + 0x269ec3 and returns bits 16..30 (0..32767), so q is 0..12 and the step is -6..+6.
2. **Randomize tiles** (check box 0x431, dialog +0x11c, tested at `L2.15449`). With the global `[L2.15450]` set to 1 for the pass and restored after it, it calls `L2.05741` for every cell. `L2.05741` keeps bit 0x2000 and the low 12 bits of the tile, finds the first row of seven words of the table at `L2.15415` (130 rows) that holds the tile, and with the global 1 stores `L2.15442`(word 0 of that row). `L2.15442` counts the row's words up to the first 0xffff (7 counts as 6), takes index r × n / 32767 by the multiply with 0x80010003 and shift 14, retries while the word there is 0xffff, and returns it. A tile in no row keeps its masked value. Bit 0x2000 is ORed back.

The altitude pass runs before the tile pass; both run before the shading call of R2-ASSET-469. Both check boxes are 0 from the dialog constructor.

**Confidence.** High for the two passes as read, EN; RU by the calls of the masked-equal command. Medium for the table's contents and the values reached: the table at `L2.15415` was not read.

**Builds on.** R2-ASSET-469.

**Amended.** R2-ASSET-490 prints the table: 130 rows of a base tile and the other tiles of its row.

**Evidence.** [EXP-2273](../experiments/EXP-2273-rom2-editor-rest/EXP-2273.md) question Q5; passes 07, 10, 12, 14.

### R2-ASSET-490

EN and RU `ROM2 Map Editor.exe`; plans 13 and 14; all 130 rows, equal in both, in `tiles.tsv`.

- **Columns.** Word 0 is the base tile. Words 1 to 6 are the other tiles of its row, by the look of the numbers variants of one ground (Medium: a reading, not code); a free place is 0xffff. Every row has at least two words.
- **The row.** `L2.05741` takes the low 12 bits of the tile and walks the table word by word: the first row that holds the tile in any column wins. A tile in no row keeps its value.
- **The draw.** `L2.15442` finds the row by word 0 and counts its words, n; for 7 it uses 6. The index is r x n / 32767 for r in 0..32767; an index on an empty place draws again. So each of the first n words is equally likely, the base tile
  too. In a row of seven the last word comes only for r = 32767.
- **Tiles in two rows.** 0x191 stands in row 7 (base 0x11) and is the base of row 72; 0x14 is the base of row 9 and the last word of row 72. As the first row wins, a tile 0x191 is redrawn from the words of 0x11, not from its own.
- **Reach.** The tiles 0x30 to 0x34 and 0x191 of row 7, for example, all become one of 0x11, 0x30, 0x31, 0x32, 0x33, 0x34.

**Confidence.** High: the table is printed whole from both images and both routines are listed. Medium for the meaning of a row.

**Amends.** R2-ASSET-470: its Medium on the table's contents.

**Builds on.** R2-ASSET-470.

**Evidence.** [EXP-2362](../experiments/EXP-2362-rom2-client-net/EXP-2362.md) question 15; `evidence/native/13`, `14`, `evidence/derived/tiles.tsv`.

### R2-ASSET-471

Population: every `.alm` file of the root folder (EN 13, RU 37) and every `.alm` member of `scenario.res` (46 per root). Instrument: `experiments/EXP-2273-rom2-editor-rest/evidence/census.py`, tables `evidence/derived/map-text-bytes.tsv` and `map-text-population.tsv`. Each map is walked record by record (headers of 20 bytes, type 0 of 660 bytes, type 5 a multiple of 76, type 7 as three counted arrays of 796, 796 and 184 bytes, R2-ENGINE-041) and must end at the file's end; all 142 maps do. Each field is read up to its first zero byte.

| Field (offset in its element) | EN fields | RU fields | Bytes above 0x7f |
|---|---|---|---|
| type-5 player name (+0x0c, 32 bytes) | 360 | 548 | 0 |
| type-7 node name (+0x00, 64 bytes) | 2341 | 2400 | 0 |
| type-7 node text (+0x9c + 64 k, ten of 64 bytes) | 23410 | 24000 | 0 |
| type-7 trigger prefix (+0x00, 128 bytes) | 719 | 728 | 0 |

The `scenario.res` maps give equal rows in EN and RU except one trigger prefix fewer in RU (715 and 714, as R2-ASSET-248). The player-name counts equal the type-5 record census of R2-ASSET-238. Every field holds at least one byte before its zero.

So the installed maps fix no code page for these fields: their bytes are all below 0x80.

**Confidence.** High for the counts over this population. Bytes after a field's first zero byte were not counted.

**Builds on.** R2-ASSET-238, R2-ASSET-248, R2-ENGINE-041, R2-ENGINE-2288.

**Evidence.** [EXP-2273](../experiments/EXP-2273-rom2-editor-rest/EXP-2273.md) question Q6; generation run 2.

### R2-ASSET-472

Input: the member `font1/font1.dat` of `graphics.res` in each root, the only member of the root archives whose key ends in `font1.dat`, read as little-endian four-byte signed advances (R2-ENGINE-052). Instrument: `experiments/EXP-2273-rom2-editor-rest/evidence/census.py`; table `evidence/derived/font1-advances.tsv`.

| Glyph range | EN zero / nonzero | RU zero / nonzero |
|---|---|---|
| 0x00..0x5f | 1 / 95 | 1 / 95 |
| 0x60..0x8f | 15 / 33 | 15 / 33 |
| 0x90..0xbf | 0 / 48 | 0 / 48 |
| 0xc0..0xcf | 15 / 1 | 15 / 1 |
| 0xd0..0xdf | 0 / 16 | 0 / 16 |

The file holds 224 advances in each root, glyphs 0x00..0xdf; no glyph index above 0xdf has an advance. R2-ENGINE-052 reads that both font1 nodes hash equal across the roots; the equality of the advance members was not compared here.

**Confidence.** High for the counts. The glyph shapes of `font1.16` were not read.

**Builds on.** R2-ENGINE-052.

**Evidence.** [EXP-2273](../experiments/EXP-2273-rom2-editor-rest/EXP-2273.md) question Q3; generation run 2.

## ROM2 loose root maps: building kinds by state-15 arm (EXP-2214)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-415 | ROM2 loose root maps (EN 13, RU 37) place 172 building kinds; 29 have an EN state-15 arm (8 Shop, 9 Inn, 5 Pointer, Multiplayer Church, 4 toggles, 2 wells); 143 have none (Medium: EN code alone, RU client unread). | High / Medium | ✔ promoted (branch candidate) | [EXP-2214](../experiments/EXP-2214-rom2-mp-return-buildings/) |

### R2-ASSET-415

Population: the `elements_root` column of the committed EXP-2186 tables `{en,ru}-structure-kinds.tsv` (type-4 kinds of the loose root maps, R2-ASSET-237). `evidence/census.py` keeps every kind with a root element in either root: 172 kinds, EN 1,549 and RU 4,360 elements. It assigns each kind its type-4 object by the R2-ENGINE-512 split and its state-15 arm by R2-ENGINE-518, R2-ENGINE-1695 and R2-ENGINE-1913:

| Arm | Kinds | EN | RU |
|---|---|---:|---:|
| Shop, post 0x83: 34, 35, 93..95, 105..107 | 8 | 50 | 151 |
| Inn, post 0x84: 67..69, 99..101, 111..113 | 9 | 50 | 132 |
| Pointer, executor while +0x6c > 0: 70, 71, 72, 74, 75 | 5 | 8 | 8 |
| Multiplayer Church, kind 66 (0x42) | 1 | 28 | 109 |
| toggle word +0x42: Switch 28, 29, Altar 76, 77 | 4 | 18 | 35 |
| Magic Well 2 (15), Big Healing potion; Magic Well 3 (16), Big Mana potion | 2 | 26 | 85 |
| none | 143 | 1,369 | 3,840 |

The kinds with no arm include Church (11), Inn 1 (43), Inn 2 (44), Teleport Pad (48), Training School 1..3 (49..51), Kaarg Shop 1 and 2 (90, 91), Kaarg Inn 1..3 (96..98), Druid Inn 1..3 (108..110) and BlackSmith 1 and 2 (145, 146). Names are the Buildings row names of the census table; "Multiplayer Church" and "Church" are table names, not read functions. Nine of the 172 kinds have no EN element (44, 49, 50, 54, 62, 128, 129, 155, 179); for them the "none" rests on the EN code alone.

**Confidence.** RU columns count elements in the RU maps and class them by the EN arm: the RU client `allods2.exe` was not read, and the RU state-15 arm was read only for Shop, Inn, Pointer and kinds 15, 16, 76, 77 (R2-ENGINE-518, 1695), not kind 66. High for the counts, which `evidence/census.py` reproduces from the committed tables, and for the kind lists of the split. Medium that the 0xc4, 0xec and 0x70 objects carry the Shop, Inn and Pointer class records that the state-15 arm tests: R2-ENGINE-512 reads the constructors, not the class records. Medium that a kind with no state-15 arm has no entry action: other paths, such as a cell trigger for the Teleport Pad, were not searched.

**Evidence.** [EXP-2214](../experiments/EXP-2214-rom2-mp-return-buildings/RESULTS.md) question 4: `evidence/census.py`, `evidence/derived/root-building-census.tsv`, `evidence/derived/root-building-summary.tsv`.

## Text tables behind data.bin (EXP-2365)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-494 | ROM2 EN: the table turned into running sums is the item effect table (Magic), columns 4..27, only when read as text; the installed data.bin never falls there, so holds the sums already (Medium). Weights by item kind; a negative cell is 0. | High / Medium | ● active | [EXP-2365](../experiments/EXP-2365-rom2-net-files/EXP-2365.md) |
| R2-ASSET-495 | ROM2 EN: eleven text tables in `World\Data\` are read only when data.bin is neither loose there nor in world.res; all eleven must exist, then a loose Data.bin is written. The .reg route has no direct caller or stored address (Medium). | High / Medium | ● active (amended) | [EXP-2365](../experiments/EXP-2365-rom2-net-files/EXP-2365.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-ASSET-494

EN `allods2.exe` (of RU only the routine `L2.21830` is compared, equal); plan `13`; `evidence/derived/sums.tsv`.

- **Where.** `L2.21830` has one call, `L2.21831`, right after the reader of `Magic.txt` in the text parser `L2.14769`. Its table is `L2.00811` + 0x78 = `L2.03915`: 49 rows of
  28 numbers, row 1 "price", row 49 "damageBonus". The binary route does not call it.
- **What.** For columns 4 to 27 each cell becomes the larger of itself and 0, plus the cell above. Row 0 is made of zeros first. So a negative cell counts as 0, as an empty
  cell does (read as -1): the effect cannot occur for that item kind.
- **Installed data.** `world.res:data/data.bin` is the same in both installs: in 49 rows no cell of columns 4 to 27 is below the cell above it and none is negative. The other
  `world_srv.res:data/data.bin` of the RU install shows the same: 49 rows, no fall, no negative cell. So the sums were evidently made before the file was written (Medium). The
  numbers are drawn from as they are (R2-ENGINE-711: the first row whose sum exceeds the drawn number).
- If the cells are sums, a single weight is the cell less the cell of the row above.

**Confidence.** High for the call, the table and the arithmetic. High that the installed numbers never fall. Medium that they are sums made by this routine: a table that rises
by nature would look the same.

**Unknown.** None for the question.

**Builds on.** R2-ENGINE-711, R2-ENGINE-3111, R2-ENGINE-4731.

**Evidence.** [EXP-2365](../experiments/EXP-2365-rom2-net-files/EXP-2365.md); plans, windows and derived tables under `experiments/EXP-2365-rom2-net-files/evidence/`.

### R2-ASSET-495

EN `allods2.exe`; plans `13`, `14`, `19`; `evidence/derived/files.tsv`, `columns.tsv`.

- **Condition.** Start-up calls `L2.15043` with `World\Data\`. `L2.04071` tries the loose `World\Data\Data.bin`, then the entry of world.res. A loose Data.bin wins over the
  archive. Only when both fail, or world.res cannot be mounted there, does it return 1 and the text parser `L2.14769` runs. An exception inside the reading returns 2: no
  parser, a failed start (R2-ENGINE-5999).
- **Files.** Spells, Armors, Materials, Shapes, Magic, Weapons, Shields, Magic Items, Units, Humans, Buildings, each `.txt`. They are plain files, not archive entries. The
  first one missing stops the parser with a log line and an error result. After success `Data.bin` is written to the same folder, so the next start uses that and not the text.
  Neither install has any of the eleven tables; `main.res` holds a `text/spells.txt`, which is another path.
- **Lines.** Fields are parted by tabs, quotation marks are dropped. The first line holds the column names. A line that begins with a tab is skipped. In Spells, Units and
  Humans a line with "rem" passes over one row; in Units "goto" moves to row 26, and Units starts at row 64.
- **Numbers of columns** (after the name): Shapes and Materials 9, Weapons, Armors and Shields 17, Magic Items 2, Units 62, Humans 26, Magic 28, Buildings 6, Spells 22. Four
  tables have text after the last tab: Units two and Humans ten item names parted by commas, an effect list in braces kept with its name; Magic Items and Spells one text.
- **Empty cell.** -1. A word where a number is expected reads as 0.
- **Words.** Weapons, Armors, Shields column 6: blade 1, axe 2, crush 3, pike 4, shoot 5, fire 11, water 12, air 13, earth 14, astral 15, another word 0. Units: column 14
  Poison 1, Cold 2, AP 3; columns 0x31, 0x33, 0x35 the name of a spell; column 0x39 a string of more than 19 characters in which each letter sets a bit. Humans column 0x1a the
  same letters. Buildings columns 5 and 6 a string of 0 and 1, one bit each, at most 32. Spells: 3 the first letter of the sphere (F, W, A, G, I), 5, 6, 14 and 9 fixed phrases.
- **The .reg route.** `L2.21832` (Items.reg, Shapes.reg, Materials.reg, Buildings.reg, Spells.reg) and `L2.21833`, whose reader knows a `Parent` key, have no direct call and no
  stored address. So no way from the start of the program to them was found.

**Confidence.** High for the route, the file names, the converters and the missing callers. Medium: which table each converter belongs to for the armour kinds (read through the
constructor of the row class), the number of braces, and that no computed call reaches the .reg route. RU was not compared for the parser and the .reg readers.

**Unknown.** Whether a text set made by hand is accepted whole. Run: EN copy with world.res lacking data/data.bin and eleven files in World\Data; start, look for the written
Data.bin.

**Amends.** R2-ENGINE-4731: the return after the binary transfer is 0; the handler that returns 1 belongs to the mount of world.res; an exception in the transfer returns 2.

**Builds on.** R2-ASSET-026, R2-ENGINE-3111, R2-ENGINE-4731.

**Evidence.** [EXP-2365](../experiments/EXP-2365-rom2-net-files/EXP-2365.md); plans, windows and derived tables under `experiments/EXP-2365-rom2-net-files/evidence/`.

**Amended.** R2-ASSET-554: a column missing at the end of a row is 0 (Shapes and Materials were not followed), an empty cell is -1, an empty cell of Shapes and Materials is 0. The keywords are compared exactly, in small letters. The bodies equal their RU twins.

**Amended.** R2-ASSET-620: Materials and Shapes have room for 16 and 7 rows; a row is numbered by its place among the lines not passed over.

**Amended.** [EXP-2408 Q23](../experiments/EXP-2408-runs-2d/EXP-2408.md#q23). EN, High for parsing. With both binary sources absent, missing trailing cells stay zero. Shapes lines shorter than 12 or starting with a tab are skipped. Blade in place of blade in weapon column 6 gives 0. Accepted Shapes row eight writes past seven rows. Completion after that write is Unknown because adjacent memory matters.

## A zero byte in the help text

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-ASSET-777 | ROM2 (EN, RU): help.txt is read whole, a zero is put after it and it is taken as one C string, so a zero byte inside ends the help there. Neither installed help.txt (EN 2,108 bytes, RU 2,582) holds one. | High / Medium | ● active (branch candidate) | [EXP-2420](../experiments/EXP-2420-client-questions/EXP-2420.md) |

### R2-ASSET-777

EN `allods2.exe`; RU addresses in brackets.

- **Load.** Once, in the start-up routine (`L2.24482`..`L2.10086`): `main\text\help.txt` is given to `R2.0056` [`R2.0055`] with the string object at `L2.01477`. It takes the file's size, allocates one byte more, reads the whole file, writes 0 after the last byte, converts the buffer in place with `CharToOemA` (R2-ENGINE-5373) and assigns the string from it as a C string (`lstrlenA`). Nothing before the first zero byte is changed by one; every byte after it is lost.
- **Draw.** The help box takes that string (`L2.26724`..`L2.26725`, rectangle 32,48 to 608,432). Its text control splits it at CR LF, trims leading blanks of each line and wraps each to the width (`L2.01259` [`L2.26726`], `L2.01257`), with a scroll bar.
- **Lone CR.** In the splitter a CR that no LF follows sends the loop back without consuming it (`L2.26727`..`L2.26728`), so the routine does not return: a help.txt with such a byte would hang the game when the box opens (read, not run).
- **Installs.** `text/help.txt` in `main.res` of both roots: no zero byte; 61 CR LF pairs each and no other byte below 32.

**Player effect.** The shipped help shows in full. A translator's file with a stray zero byte shows only what stands before it.

**Confidence.** High for the load path and the two installed files. Medium that a lone CR hangs the game: one loop, read and not run.

**Unknown.** None for the shipped files.

**Builds on.** R2-ASSET-638, R2-ENGINE-5373, R2-ENGINE-1181.
