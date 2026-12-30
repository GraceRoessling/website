# Crops with transparent backgrounds

20 self-contained SVG sheets containing 481 cutouts. Original crop numbers are retained. Each sheet corresponds to the same-named file in `../cropped-patterns/`.

Each motif is an embedded RGBA PNG in its own named SVG group. Background pixels are transparent, and invisible RGB pixels are cleared. Artwork is grouped in the **Transparent cutouts** layer. The separate **Labels (hide for artwork only)** layer contains headings and crop labels; hide that layer to work with just the artwork. There is no sheet background rectangle.

The reversed ornamental studies contain white artwork. Use a checkerboard or contrasting canvas color to see those forms clearly.

## Background rules applied

- Chintz: remove the burgundy field, including enclosed gaps, while retaining flowers, foliage, stems, pods, wheat, and ribbons.
- Paintings: isolate the named bloom or other subject; remove neighboring flowers and surrounding foliage.
- Line drawings and engravings: remove exterior paper while retaining opaque light interiors within motifs. Aged paper color is neutralized in retained engraving interiors.
- Reversed Morris and peacock ornament: remove the black field and retain white ornament. The socialism frame uses this treatment for its reversed corner panels and retains black leafy details outside those panels.
- Interior engraved studies: isolate visible botanical or object details and exclude intersecting figures and scenery.
- Tapestry: isolate visible animals and botanical subjects, removing surrounding vegetation. Vegetation overlapping an animal leaves a transparent gap.
- Trees: retain tree, root, ribbon, and medallion forms; remove surrounding paper, distant scenery, and ground hatching.
- Remove source lettering and structural straight frames. Keep blank scroll/ribbon forms and ornamental curved contours.

Color separation, source-coordinate masks, and locally run [MobileSAM ONNX subject masks](https://huggingface.co/Acly/MobileSAM) were used, with boundary refinement and manual corrections. Painted and textile colors remain source pixels wherever visible; white lettering removal and paper neutralization are deliberate exceptions in the engravings.

The original rectangular crop boundaries are retained. A motif cut off by that original crop remains cut off; hidden or occluded parts are not reconstructed. Very small painted/textile details retain the limitations of their source resolution.

[`extraction-manifest.json`](extraction-manifest.json) records source paths/checksums, original crop bounds, treatment methods, crop numbers, and exclusions. The source images and original crop sheets are unchanged.

## Sheet index

| Source | SVG | Cutouts | Excluded |
| --- | --- | ---: | ---: |
| atin-cymochles-1600 | [SVG](atin-cymochles-1600.svg) | 16 | 1 |
| fights-cymochles-1600 | [SVG](fights-cymochles-1600.svg) | 13 | 0 |
| guileful-great-enchaunter-1600 | [SVG](guileful-great-enchaunter-1600.svg) | 14 | 0 |
| ex-libris-peacock-1600 | [SVG](ex-libris-peacock-1600.svg) | 14 | 0 |
| william-morris-king-florus | [SVG](william-morris-king-florus.svg) | 9 | 0 |
| william-morris-land-of-living-men | [SVG](william-morris-land-of-living-men.svg) | 9 | 2 |
| willliam-morris-love-is-enough-vines | [SVG](willliam-morris-love-is-enough-vines.svg) | 6 | 0 |
| william-morris-love-is-enough-more-vines | [SVG](william-morris-love-is-enough-more-vines.svg) | 4 | 0 |
| william-morris-socialism-frame | [SVG](william-morris-socialism-frame.svg) | 12 | 0 |
| vintage-engraved-tree-with-ribbons | [SVG](vintage-engraved-tree-with-ribbons.svg) | 14 | 2 |
| antique-tree-engraving-with-medallions | [SVG](antique-tree-engraving-with-medallions.svg) | 17 | 2 |
| spanish-tree-of-knowledge | [SVG](spanish-tree-of-knowledge.svg) | 15 | 0 |
| original-tree-of-knowledge | [SVG](original-tree-of-knowledge.svg) | 15 | 0 |
| joseph-nigg-blumenst-ck | [SVG](joseph-nigg-blumenst-ck.svg) | 70 | 0 |
| clara-peeters-bouquet | [SVG](clara-peeters-bouquet.svg) | 58 | 0 |
| floral-arrangement-joseph-nigg | [SVG](floral-arrangement-joseph-nigg.svg) | 86 | 0 |
| vintage-floral-border | [SVG](vintage-floral-border.svg) | 13 | 0 |
| red-flowers-brown-background-v1 | [SVG](red-flowers-brown-background-v1.svg) | 13 | 0 |
| flora-fauna-tapestry-deer | [SVG](flora-fauna-tapestry-deer.svg) | 24 | 0 |
| chintz-pattern-1600 | [SVG](chintz-pattern-1600.svg) | 59 | 0 |

## Excluded studies

7 entries are excluded instead of retaining unwanted lettering, figures, or scenery. Their numbers are reserved in the corresponding sheets.

- **atin-cymochles-1600 / 017 — Interior trailing garland at left**: The old crop is dominated by a figure and drapery rather than an independently isolatable garland.
- **william-morris-land-of-living-men / 010 — Title floral ground and lettering**: The decorated title/initial is interwoven with letter strokes; removing the lettering leaves no reliable standalone ornament.
- **william-morris-land-of-living-men / 011 — Decorated initial**: The decorated title/initial is interwoven with letter strokes; removing the lettering leaves no reliable standalone ornament.
- **vintage-engraved-tree-with-ribbons / 015 — Left horizon miniature trees**: Distant horizon scenery excluded by the agreed tree rule.
- **vintage-engraved-tree-with-ribbons / 016 — Right horizon miniature trees**: Distant horizon scenery excluded by the agreed tree rule.
- **antique-tree-engraving-with-medallions / 015 — Left horizon miniature trees**: Distant horizon scenery excluded by the agreed tree rule.
- **antique-tree-engraving-with-medallions / 016 — Right horizon miniature trees**: Distant horizon scenery excluded by the agreed tree rule.
