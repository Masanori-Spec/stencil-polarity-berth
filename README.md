# StencilPolarityBerth

[配布ZIPをダウンロード](./StencilPolarityBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Repair shared PDF stencil polarity while retaining protected references.**

One-bit PDF ImageMask data is a stencil. Decoded zero marks the current color; decoded one leaves existing content. Reversing /Decode on a shared XObject affects every reference. This bounded planner minimizes original flips, same-byte opposite-polarity clones and use-site rebindings under explicit per-cell requirements; generates a new comparison PDF rather than editing existing arbitrary PDF.

## Run
Python 3.10+ (planner uses standard library).

    python3 stencil_polarity_berth.py examples/label-kit.json my-plan.json

READY means the finite catalog and clone budget contain a feasible assignment. HOLD means no feasible choice. Report includes original/clone polarities, selected references, all coverage grids, mismatch counts, weighted cost, changed cells and catalog counts. No overwrite.

Generate proof with pypdf, Pillow, Ghostscript 10.05.1 and Poppler pdftoppm:

    python3 pdf_export.py examples/label-kit.json my-plan.json my-proof

Use a nonexistent output directory. The exporter recomputes the plan, constructs before/after pages, strictly audits PDF resource identities, ImageMask, Decode, packed sample bytes, transform and paint operators, and rasterizes each page using both actual installed applications at 72/144 dpi. Writes the new directory only after success. Original XObject definitions remain defined even if all uses move to clones. Clone streams have identical sample bytes. Output proof.pdf, native-proof.json and eight actual PNGs.

**Renderer distinction:** Ghostscript png16m required exact full page pixel equality. Poppler with AA disabled still produces occasional neighboring-color pixels at affine bitmap boundaries. A differing Poppler pixel is accepted only when actual RGB occurs within one pixel of that expected position (8-neighborhood including center) and there are at least two expected colors in the neighborhood. Every such edge difference is counted. Homogeneous interiors or non-neighbor-color mismatch is rejected. This is a bounded qualification, not pixel-identical cross-renderer output. Inspect PNGs.

## Schema
Use the seven bundled synthetic inputs as templates: schema stencil-polarity-berth-v1; name; masks; uses; max_clones.

- masks (1–6): unique ASCII id, rectangular binary rows (width/height 1–12, top to bottom), old (integer 0 or 1: raw **painted bit**, not displayed color; actual Decode=[old,1−old]), allow_flip Boolean, flip_weight, clone_weight (integer 1–20). Packed MSB-first rows with right zero padding, no alteration to sample bytes. Each mask has at least one use. Reverse clone is allocated iff referenced.
- uses (1–12): unique id, mask ID, orientation (normal, flip-x, flip-y, rot90/rot180/rot270 clockwise), ink and background (distinct three-character binary RGB strings, e.g. "001" blue, "111" white). Each output use occupies its own nonoverlapping slot; one bit cell is 4 PDF points. Rows after orientation top to bottom.
- goal: oriented rectangular rows of I (ink), B (background/clear), K (retain baseline coverage), ? (unconstrained). A single Decode cannot invert only selected bits. Colors and positions fixed. Changed cells include unconstrained cells.
- allow_clone Boolean: if false this use must still reference original, whose permitted flip can affect it. weight 1–20 for rebind. max_clones caps total opposite clones (0..mask count). Original definitions stay in catalog even when unused.
- Objective lexicographic: weighted cost of flips+clones+rewires, clone count, flip count, rewire count, original polarity vector in mask order, per-mask rewire vector in use order. Exact finite local enumeration + DP over clone count.

## Cases
- label-kit: 66 mismatches→0, weight 9, original 2→3 resources; both originals reverse, one crest clone preserves two uses, two rewires. Odd-width 5 and 9 bitstream unchanged.
- all-clone: locked old polarity 0, all uses need 1; clone used while original remains defined even with zero uses. Cost 4.
- cheap-flip: flip original and rewire preserved minority, cost5, one clone.
- already-ok: no edits.
- budget-hold: clone cap zero; locked-hold: original cannot flip and primary reference cannot rebind; conflict-hold: two identical raw bits demand different paint states, impossible.

## Replay
    bash tests/verify_release.sh /tmp/stencil-polarity-proof-new

Full replay requires Python/pypdf/Pillow/Ghostscript/pdftoppm/ReportLab. See VERIFICATION.md. No network or paid service.

## Limits and existing-work distinction
Only opaque binary RGB fills, 1-bit ImageMask/Interpolate false, specified orthogonal transforms and independent integer cell slots. No soft masks, spot ink, CMYK, ICC, arbitrary PDF ingestion, clipping, transparency, color accuracy, re-encoding, print registration or all-viewer compatibility. PlateOverBerth addresses process-CMYK overprint, AlphaHinge alpha compositing, and PatternMoor SVG pattern placement; this repairs shared **PDF image-stencil Decode polarity plus resource references**. No novelty/patent assertion. MIT.

Primary sources: [Adobe PDF 1.7 Reference, stencil masking](https://opensource.adobe.com/dc-acrobat-sdk-docs/pdfstandards/pdfreference1.7old.pdf), [Ghostscript output devices](https://ghostscript.readthedocs.io/en/gs10.05.1/Devices.html), [Poppler](https://poppler.freedesktop.org/).
