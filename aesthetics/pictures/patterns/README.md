# Pattern study library

20 source images, 488 motif crops, and 32 typography PNGs.

`references/` contains unmodified copies of the source artwork. The original subject folders remain in place. `cropped-patterns/` contains one SVG sheet per reference, with all of that source’s motif crops in one file.

Each numbered crop is a named, separately selectable SVG group. The original raster is embedded once and displayed through cropped viewports, so the sheets work without linked files. The crops retain the original pixels and backgrounds; they are not vector tracings, cleaned cutouts, or seamless repeats. Inkscape’s Objects panel exposes each motif group.

Flower sheets contain individual visible blooms, buds, and useful foliage details; tiny dense sprays are grouped. Border sheets include each distinct vertical column, corner or horizontal studies, and useful interior motifs. Some rectangular crops naturally include neighboring or overlapping details.

Typography is organized into grouped SVG sheets in [`fonts/samples/`](../../../fonts/samples/README.md), with matching transparent lettering in [`fonts/non-background-samples/`](../../../fonts/non-background-samples/README.md). The 32 original text PNGs are archived in `fonts/samples/original-pngs/`, and complete source images remain in `fonts/references/`. Original lettering that intersects an ornamental crop is retained in the background-retaining motif sheets.

[`crop-manifest.json`](crop-manifest.json) records the original source path, source dimensions and SHA-256, crop labels, original pixel bounds, and text sample filenames. Bounds use `[left, top, right, bottom]`, with right and bottom exclusive. SVG labels correspond to crop order in the manifest.

Derived templates, color studies, textures, palettes, the existing flower crop sheet, the pre-cropped chintz image, and the personalized `antique_drawing` SVG/JPG/PNG exports are excluded. The three unpersonalized engraved-tree reference variants are retained separately. The existing Blumenstück flower sheet remains intact; its 62 bloom crops are included in the new source sheet alongside eight foliage/object studies.

## Transparent cutouts

The [`non-background-crops/`](non-background-crops/README.md) library contains 20 matching SVG sheets with 481 isolated cutouts, using the agreed background rules. Original crop numbering is retained, labels are in a separate optional layer, and seven excluded studies are documented in its index. The original sheets below retain their backgrounds.

## Source index

| Reference | Motif sheet | Motifs | Text PNGs |
| --- | --- | ---: | ---: |
| [atin-cymochles-1600.jpg](<references/atin-cymochles-1600.jpg>) | [SVG](cropped-patterns/atin-cymochles-1600.svg) | 17 | 2 |
| [fights-cymochles-1600.jpg](<references/fights-cymochles-1600.jpg>) | [SVG](cropped-patterns/fights-cymochles-1600.svg) | 13 | 2 |
| [guileful-great-enchaunter-1600.jpg](<references/guileful-great-enchaunter-1600.jpg>) | [SVG](cropped-patterns/guileful-great-enchaunter-1600.svg) | 14 | 3 |
| [ex-libris-peacock-1600.jpg](<references/ex-libris-peacock-1600.jpg>) | [SVG](cropped-patterns/ex-libris-peacock-1600.svg) | 14 | 2 |
| [william_morris_king_florus.png](<references/william_morris_king_florus.png>) | [SVG](cropped-patterns/william-morris-king-florus.svg) | 9 | 2 |
| [william_morris_land_of_living_men.png](<references/william_morris_land_of_living_men.png>) | [SVG](cropped-patterns/william-morris-land-of-living-men.svg) | 11 | 2 |
| [willliam_morris_love_is_enough_vines.png](<references/willliam_morris_love_is_enough_vines.png>) | [SVG](cropped-patterns/willliam-morris-love-is-enough-vines.svg) | 6 | 1 |
| [william_morris_love_is_enough_more_vines.png](<references/william_morris_love_is_enough_more_vines.png>) | [SVG](cropped-patterns/william-morris-love-is-enough-more-vines.svg) | 4 | 2 |
| [william_morris_socialism_frame.png](<references/william_morris_socialism_frame.png>) | [SVG](cropped-patterns/william-morris-socialism-frame.svg) | 12 | 4 |
| [Vintage Engraved Tree with Ribbons.png](<references/Vintage Engraved Tree with Ribbons.png>) | [SVG](cropped-patterns/vintage-engraved-tree-with-ribbons.svg) | 16 | 1 |
| [Antique Tree Engraving with Medallions.png](<references/Antique Tree Engraving with Medallions.png>) | [SVG](cropped-patterns/antique-tree-engraving-with-medallions.svg) | 19 | 1 |
| [spanish_tree_of_knowledge.png](<references/spanish_tree_of_knowledge.png>) | [SVG](cropped-patterns/spanish-tree-of-knowledge.svg) | 15 | 1 |
| [original_tree_of_knowledge.jpg](<references/original_tree_of_knowledge.jpg>) | [SVG](cropped-patterns/original-tree-of-knowledge.svg) | 15 | 7 |
| [Joseph_Nigg,_Blumenstück.jpg](<references/Joseph_Nigg,_Blumenstück.jpg>) | [SVG](cropped-patterns/joseph-nigg-blumenst-ck.svg) | 70 | 0 |
| [clara_peeters_bouquet.jpg](<references/clara_peeters_bouquet.jpg>) | [SVG](cropped-patterns/clara-peeters-bouquet.svg) | 58 | 0 |
| [floral_arrangement_joseph_nigg.jpg](<references/floral_arrangement_joseph_nigg.jpg>) | [SVG](cropped-patterns/floral-arrangement-joseph-nigg.svg) | 86 | 0 |
| [vintage_floral_border.jpg](<references/vintage_floral_border.jpg>) | [SVG](cropped-patterns/vintage-floral-border.svg) | 13 | 0 |
| [red_flowers_brown_background_v1.png](<references/red_flowers_brown_background_v1.png>) | [SVG](cropped-patterns/red-flowers-brown-background-v1.svg) | 13 | 0 |
| [flora_fauna_tapestry_deer.jpg](<references/flora_fauna_tapestry_deer.jpg>) | [SVG](cropped-patterns/flora-fauna-tapestry-deer.svg) | 24 | 0 |
| [chintz-pattern-1600.jpg](<references/chintz-pattern-1600.jpg>) | [SVG](cropped-patterns/chintz-pattern-1600.svg) | 59 | 2 |
