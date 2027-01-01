> File cleanup: SVGs have since been deduplicated and given descriptive names. Current working files are listed in [the design README](../README.md); distinct experimental SVGs are in [alternatives](../alternatives/README.md). Names, measurements and hashes below are historical. See `page_drafts/file-renaming-map.json` for the complete mapping.

> Historical benchmark: all retained SVGs have since been converted to Level 3 Solid. The measurements and 400% comparison images below document the earlier optimization experiment; they do not describe the current SVG contents. Original source hashes are historical. The Light/Strong crisp variants and oversized standard vectorized files have been removed.

# SVG optimization benchmark

## Recommendation

Use the three `-vectorized-recommended.svg` files in the parent folder. Earlier SVGs are unchanged. These are the best balance I found in this sweep, rather than a claim of a global minimum or lossless equivalence.

| Design | Previous 5 MB version | Recommended | Reduction | Mean RGB channel difference / 255 |
| --- | ---: | ---: | ---: | ---: |
| b4-c-fine-vines | 3.717 MB | 0.267 MB | 92.8% | 0.354 |
| c2-e-fine-vines | 4.951 MB | 0.703 MB | 85.8% | 0.572 |
| c3-e-fine-both | 4.949 MB | 0.728 MB | 85.3% | 0.599 |

## Why stop here?

The b4 motif is already a small opaque trace after its blur repair, so I preserved that geometry exactly and reduced only the paper/frame tonal layering. Its uneven contours remain. For c2 and c3, eight unevenly spaced tonal samples keep extra detail near white, preserving the faint texture inside the white artwork. Four samples suffice for the background and outline.

Uniform four-tone versions were smaller (about 0.48 MB and 0.46 MB for c2/c3), but the 400% vector crops revealed flattened near-white texture. I rejected them despite reasonable whole-page error scores. The selected uneven sampling restores that texture.

Reducing the selected c2/c3 motifs from eight to six samples saves only about 0.10–0.11 MB per file, while raising edge error roughly 38–40% and making tonal steps more apparent around fine stems. Four/five-sample variants were worse. I judged those savings insufficient for the quality tradeoff. For b4, moving from four to three frame samples saves about 49 KB but increases edge error by about a third.

The absolute smallest tested files were approximately 0.124 MB, 0.165 MB, and 0.160 MB. They are visibly flatter, with more pronounced contour/edge changes. I do not recommend them for preserving the artwork’s character.

Coordinate rounding was also swept from 0.01 to 2 source-image pixels. The recommendation uses a 0.1-pixel grid for traced geometry, bounding each control/endpoint rounding error to 0.05 source pixels per axis; the b4 peacock itself is exempt. Coarser rounding gave diminishing size savings and increasingly visible changes. Original lettering and manually drawn frame paths were preserved exactly.

## How the sweep was evaluated

- 77 candidate configurations plus three reference runs (80 measured full-page renders).
- Reference: each current `-vectorized-5mb.svg`, preserving the accepted appearance and b4 blur repair.
- Every candidate was rendered at 1000 × 1600 with librsvg/Cairo. Additional shortlisted vector crops were rendered directly at 400%; these are true vector zooms, not enlarged screenshots.
- Stages: uniform tonal samples (16, 8, 4, 2, 1), coordinate precision, intermediate sample counts (6 and 3), uneven sampling concentrated near white, and tonal representative adjustment.
- Metrics: file bytes; one-pass render time; mean absolute RGB channel difference; RGB RMS difference; mean difference over an edge mask derived from the reference; percentage of pixels with luminance-weighted absolute difference above 20. Lower difference is better, but visual review decided the selection.
- Render times are single-run observations, not statistically averaged benchmarks. Comparison images and metrics are specific to this renderer, page size and reference. Differences remain visible at high zoom; the recommended files are not lossless copies.
- Work ran sequentially with memory limits, without opening a batch of SVGs in the editor.
- Final checks: valid XML, original object IDs and hierarchy preserved, clipping and clone references valid, no embedded raster images, original lettering geometry unchanged, b4 motif opaque and unchanged, and SHA-256 verification that every earlier SVG remained unchanged.

## Downward sampling sweep

All sizes below use compact coordinates and the retained paper shade. Uneven sampling in the recommended c2/c3 versions differs from the uniform rows.

| Sampling profile | b4 MB | c2 MB | c3 MB |
| --- | ---: | ---: | ---: |
| Uniform 8 | 0.462 | 0.898 | 0.863 |
| Uniform 6 | 0.362 | 0.685 | 0.658 |
| Uniform 4 | 0.267 | 0.478 | 0.460 |
| Uniform 3 | 0.218 | 0.373 | 0.360 |
| Uniform 2 | 0.173 | 0.270 | 0.261 |
| Uniform 1 | 0.124 | 0.165 | 0.160 |

## Inspection files

- `results.csv` contains every measured configuration; `results.json` includes the selections and source hashes.
- The three `*-400-percent.png` images compare the reference, recommendation and next-smaller candidate. The second row checks frame texture and lettering.
- `candidates/` includes a larger quality-oriented alternative, the next-smaller candidate and the smallest tested candidate for each design. These are review samples, not the recommendations.
