# Unknowns

[Reference](format.md)

## Unknowns

The six area-effect layer pointers and their cost/block consumers are specified
by `TERR-CELLREC-146`. Bit 4's damaging-effect producer and preservation are
`TERR-PASS-148`, its saved and transmitted readers `MAGIC-629`, seen over a SAVE and LOAD in `SAV-2221`; the old complete writer lists in `TERR-PASS-073` remain
retracted. `TERR-MOVE-057` supplies spawned footprint/domain values from Data.bin (the rows above size 1: `MAGIC-451`),
so the old universal 1×1/0x41 consequence is withdrawn. These facts do not remove the other limits below.

Reveal-permission writers include messages 0x97 and 0xb9 (`TERR-FOG-089`, partially
retracted: its numbers 33 and 45; `UNIT-673`). Bit 3 is
shared vision: the server sets it for each player who holds the recipient as an
ally (`UNIT-673`). The render fog save boundary follows `TERR-FOG-145`, not the
withdrawn save-absence clause in `TERR-FOG-087`.

- Full 8-bpp display behavior and palette quantization remain incomplete.
  Loader order and the two resource populations are specified by
  `TERR-FAMILY-187` and `TERR-FAMILY-188`. The optional mask-0x02 Direct3D
  branch has no discovered enabling writer in the complete embedded-address
  census. Native activation, computed-pointer/bulk-copy writers and complete
  graphics-mode lifecycle remain Unknown; source RGB is not a rendered-frame
  or perceived-brightness measurement.
- Runtime contents of the uncomputed brightness ring remain unobserved
  (`TERR-EDGE-025`). The camera clamp is specified by `SESS-VIEW-030`; it does
  not establish allocator residue.
- Custom edge differences `|Δh| >= 128` are outside the shipped maximum 127 and
  the geometry step table. The drawn/hit-test edge difference of up to 3 rows is
  measured but its reason remains open (`TERR-GEOM-036`).
- The map-stored light scalars' meanings remain Unknown. The consumer negatives
  and overwrite-order results retain the bounded Medium confidence, indirect-call
  limitations and skipped-relight/message-path caveats of `TERR-LIGHT-149`,
  `TERR-LIGHT-150` and `TERR-LIGHT-151`. The separate tile-group-mask consumer
  is specified by `TERR-LOAD-152`.
- Bit3 of the block plane remains open beyond the border value 0x1f. Bit4's
  producer is specified; this does not restore a universal writer enumeration.
- The object/unit shroud-level ratio's reason remains open (`TERR-LIGHT-126` (amended)); whether
  any consumer reads both cells in one frame is answered by `TERR-191`.
  The unit shadow routine's caller gates and the hero pair's frame guard field (`[sheet+0x4]`)
  remain open (`TERR-191`, `TERR-192`). The 68 displacement stores through drawable `+0x18c` are classified by receiver by hand, at Medium (`TERR-194`) and the flat-arm pairs of the two air-unit sheets do not overlap (`TERR-195`); variable-count copies of a containing structure remain unexamined (`TERR-194`).
  Sprite rectangle construction, the second `CMapView+0x9d4` dispatch and
  complete collection insertion/type population remain wider presentation
  questions. Registration storage and conditional cell/phase composition are
  specified by `ANIM-REGISTER-083`, `ANIM-CATEGORY-084`, `ANIM-CELL-085` and
  `ANIM-AIRPASS-086`; native refresh/collision order and pixel overlap remain
  Unknown. The existing placement and sweep contracts are retained with the
  amended count, bounds and population clauses of `TERR-SPR-137`, `TERR-SPR-138`
  and `TERR-SPR-139`, alongside `TERR-SPR-067`, `TERR-SPR-140`, `TERR-SPR-141`
  and `TERR-SPR-144`.
- The `vt+0x34` overlay blend consumer remains the separate sprite residual
  `SPR256-OVL-014` (its no-path-read clause superseded: the pair is loaded and
  drawn together). Runtime clip-rectangle values and the displaced-well-shadow
  boundary remain scoped by `TERR-SHDW-136` and `TERR-SPR-140`.

Read profile, save and registry values from the selected input; they are not universal state defaults.

The light-path selector word `L10964` has 12 direct references, all instruction operands; its two direct writes store 0 and OR 1, so no direct write sets bit 1. Three base loads of `L01509` (that address plus 0x80 is the word) and its pushed callees are unread, so the claim is Medium; the bolt draw's native framebuffer words are Unknown (`MAGIC-738`).

Unit health and mana bars: left = unit `+0x60` + class `+0x84` - class `+0x34`, right the same with class `+0x8c`, top = unit `+0x64` + class `+0x88` - class `+0x38` - unit `+0x10` - unit `+0x68`; the caps sit at top - 2 and the mana row at top + 4; no TileSize term enters (`UNIT-268`).

## Unread routines of the client, sixth part (first game)

- First game: of bodies in one draw plane on one cell one is drawn, the last written: the higher group (id/16 modulo 17), in a group the older. A stage-1 body is in the living units' plane, not in that of later corpses (in play: Medium) (ANIM-670, High / Medium).
