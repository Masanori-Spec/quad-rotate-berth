# QuadRotateBerth 1.0

[配布ZIPをダウンロード](./QuadRotateBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Bake PDF page rotation into page coordinates and keep editable text-markup annotations aligned.**

A scanner or layout tool often leaves page rotation in the PDF /Rotate entry and a nonzero MediaBox origin. A downstream operation that normalizes the page content alone can move highlights or underlines to another place. This bounded offline utility rewrites the page coordinate frame, annotation Rect and ordered QuadPoints together. When an existing normal appearance Form stream is present, the tool reorients its Matrix without changing its drawing bytes; shared appearance streams are cloned only when needed for a distinct quarter-turn. The source PDF remains unchanged.

**Important:** geometric preservation is not universal raster equality. In our actual tests Poppler's highlight shape differs after some quarter-turns even though the QuadPoints and saved appearance placement are geometrically correct. Strict mode (default inspect template) runs two native renderers and withholds the candidate if any tested pixels or extracted word boxes differ. Review mode explicitly permits a geometrically verified candidate with the measured differences reported. Use strict when appearance must match.

## Try it

Python 3.10+, pypdf 6.21.4 (verified version). Strict/review also require installed Poppler pdftoppm and pdftotext, Pillow and PyMuPDF. No accounts, API, network or fees at runtime. Dependencies are not bundled; they have their own licenses. Work with trusted local PDFs only.

    python3 quad_rotate_berth.py inspect examples/strict-lines/source.pdf
    python3 quad_rotate_berth.py repair examples/strict-lines/source.pdf examples/strict-lines/plan.json my-result

The example passes strict review. Open candidate.pdf in my-result. For the visibly different case:

    python3 quad_rotate_berth.py repair examples/shared/source.pdf examples/shared/strict-plan.json my-hold
    python3 quad_rotate_berth.py repair examples/shared/source.pdf examples/shared/plan.json my-review

my-hold/report.json explains the actual differences; no candidate.pdf appears. The second plan is explicitly review mode. Its PDF preserves coordinates/streams but can look different in some viewers. The shared folder includes comparison PNGs from both tested renderers and a pypdf built-in rotation-only baseline PDF.

Copy just the plan_template object printed by inspect into a separate JSON file, then select pages and policy:

    {
      "source_sha256": "<from inspect>",
      "pages": [1, 3],
      "render_policy": "strict"
    }

Pages are **1-based physical page numbers**, distinct and nonempty. All pages are inspected; only selected pages are transformed. Other pages and their annotation states remain unchanged. Even a selected page with Rotate=0 has its MediaBox origin normalized. No page reorder, raster resampling, page merging, redaction, annotation flattening or removal occurs. Repair requires a new output folder. Exit 0 = candidate and report, 2 = HOLD. Source hash binds the exact PDF.

Policies:

- **strict:** compare decoded 72-dpi RGB before/after in Poppler MediaBox and CropBox and MuPDF CropBox (with and without annotations). Also compare Poppler's extracted word texts and bounding-box coordinates rounded to 0.001 pt. Require every compared pixel/word box to match, otherwise HOLD report with per-page metrics and no candidate. The source + candidate render budget is at most 12 million source MediaBox pixels at 72 dpi (per image set).
- **review:** do the same native comparison, but keep the geometrically verified candidate even if actual render differences are measured. The report says DIFFERENCE; review the PDF in the intended viewer before use.
- **geometry:** only exact coordinate, stream, and native PDF serialization/readback receipts using pypdf. No pixel claims; report explicitly says NOT_CHECKED. Useful if the native renderers are unavailable or if geometry is your explicitly chosen authority.

## Coordinate and appearance model

PDF Rotate is clockwise; PDF page user space has Y up. For an ordered MediaBox [l,b,r,t], a quarter-turn with an origin-normalized result is:

    0:   (x-l, y-b)
    90:  (y-b, r-x)
    180: (r-x, t-y)
    270: (t-y, x-l)

Use the same transform for every point of every ordered QuadPoints array, and the bounding rectangle of all four transformed corners for MediaBox, explicit CropBox/BleedBox/TrimBox/ArtBox and each annotation Rect. Preserve the QuadPoints sequence order (including Adobe-style crosswise and four-point boundary orders); do not guess which convention the viewer prefers.

For existing AP normal Form: its Matrix M maps the appearance BBox; a viewer axis-aligns the transformed bounding box to Rect per the PDF reference. Let R be just the linear quarter-turn of the page map T. Use M' = R∘M, keep BBox and stream bytes, and set Rect' = T(Rect). The page translation is absorbed by the annotation-rectangle fitting transform. Quarter-turns swap or negate axes, so the positive axis fit after R is the rotated equivalent of the original fit. The resulting full placement maps every appearance point to the transformed original placement; the implementation checks rational sample points independently at readback. General source Matrix reflection, scaling, translation and shear are supported within the numeric bounds. Multiple annotations sharing the same source AP keep sharing for the same applied quarter-turn; distinct rotations receive independent copies. Original source or unselected APs are not overwritten. Missing AP stays missing; no recreated appearance is silently substituted.

A selected page gets explicit Rotate=0. If its transform is nonidentity, add two content streams: a leading q plus cm transform and a trailing Q, around the original list of indirect streams, rather than parsing and rewriting each drawing operator. Original encoded and decoded content stream hashes are checked on readback. Page resources, other page fields, annotation attributes, appearance resource/dictionary fields and encoded/decoded appearance bytes are compared in a bounded object-number-independent receipt. Page/annotation geometry and shared appearance relationship are verified after writing/reopening with pypdf before any candidate is accepted.

## Bounded input and limitations

- Unencrypted, local PDF ≤64 MiB, ≤64 pages, ≤512 text-markup annotations, page width/height ≤2,000 pt, UserUnit=1 only. Geometry inputs must be finite numbers within ±10,000 and exact multiples of 0.0001; derived values are serialized with exact decimal representation and must pass readback/range checks. Ordered nondegenerate boxes within MediaBox; QuadPoints 1–32 convex quads contained in Rect. Rotate must be a multiple of 90 (negative rotations normalized). Normalized origin uses MediaBox, not CropBox. All pages inspected including unselected ones.
- Page original contents are indirect streams (≤64, ≤62 when wrapping), balanced q/Q and BT/ET required; ≤16 MiB per decoded stream, ≤32 MiB per page, ≤128 MiB document decoded content/AP accounting. Supported page/resource/profile is conservative; cyclic resource graph, external content streams, external Form references, signature dictionaries in resource graph, unsupported PDF values or too-large resources hold.
- Catalog limited to Type/Pages/Metadata/Lang. No AcroForm, named destinations, outlines, tagged structure, actions, links, file attachments, page transitions, widgets or other unsupported annotation types. Text markup only: Highlight, Underline, StrikeOut, Squiggly. Annotation must have ordered Rect and convex QuadPoints, ordinary supported metadata and color/opacity/flags; no NoZoom or NoRotate flags, no replies/popups/actions. Shared annotation objects across pages rejected (shared AP allowed). Existing /P if present must point to that page. AP if present must be a single normal indirect Form stream with a nondegenerate BBox and nonsingular optional Matrix and whitelisted dictionary fields; no multiple appearance states or rollover/down. No AP generated for missing AP.
- Trusted source only, not a malicious-PDF sanitizer. File headers, comments, metadata/Info serialization, object numbers, signatures, incremental history and exact complete PDF bytes are not preserved. Original content/AP encoded bytes and decoded bytes are checked, not the entire input file layout. Output remains a vector PDF, still containing original underlying information; **not redaction or flattening**.
- Exact rational geometry is specific to the bounded quarter-turn model. Native strict is a finite 72-dpi test on the installed renderer versions, not a claim of exactness on other viewers, DPI, print modes, color profiles or display settings. Some viewers generate their own markup appearances from QuadPoints or ignore an explicit Highlight appearance; some raster differences can persist with perfect geometry. Review/geometry candidates require explicit choice; they are not labeled as strict visual passes.
- Pypdf 6.21.4 is pinned for the tested encoded-stream-copy behavior; other releases unverified. Strict/review use Poppler and MuPDF locally only; no private file is sent anywhere.

## Measurements

- Independent rational oracle: 1,800 seeded transformation cases; 14,400 display-coordinate, 14,400 QuadPoints-coordinate and 18,000 appearance-coordinate comparisons, all exactly equal (46,800 total). Includes reflections/shear and arbitrary translation in source AP matrices.
- Eight actual synthetic PDF documents, 21 pages (18 selected), 74 annotations, 42 original content streams preserved encoded/decoded, 54 existing AP placements (540 exact component checks), 23 rotated AP copies; 13 input appearance sharing groups → 33 output groups. Includes negative Rotate, inherited MediaBox/CropBox/Rotate, quarter-point origins, slanted convex ordered quad, unselected pages, shared appearances, missing AP, no CropBox and identity.
- Strict passes on three files / six pages (content-only, identity, strict-lines with asymmetric explicit line annotation appearances under 90/180/270°): Poppler media 115,200 pixels, Poppler crop 94,374 pixels, MuPDF crop 94,374 pixels, MuPDF body-only 94,374 pixels, all exact. All extracted text boxes equal.
- Review results on five geometrically valid files: differences recorded, not claimed exact. Across all eight files, Poppler crop 337,251 pixels with 4,731 different pixels (11/21 pages exact); the built-in pypdf transfer_rotation_to_content baseline has 63,797 differing pixels. MuPDF crop 337,251 pixels with 386 different (16/21 pages exact); built-in baseline 49,749. MuPDF annotations-hidden body comparison: all 337,251 exactly equal. All 42 extracted words and rounded bounding boxes equal. No size mismatches.
- Poppler shared 90° example visibly changes highlight end geometry, including a Highlight with an explicit source AP; MuPDF renders the same explicit AP accurately in that case. This observed engine-specific behavior motivates strict withholding instead of universal appearance claims. On the tested versions, maximum 8-bit channel difference was 196 in Poppler and 25 in MuPDF across review examples. Native Poppler sources and existing markup engines can interpret/generate appearance geometry differently. No forced point reordering or AP replacement is used.
- 19 HOLD cases: incorrect hash, invalid/duplicate page, bad policy, native strict difference, invalid rotation, UserUnit, NoRotate/NoZoom, unsupported annotation, bad/degenerate/outside quads, singular AP, named AP state, catalog form, unbalanced content, repeated annotation object, incorrect page pointer. Explicit geometry-only replay produces the same native PDF geometry as review output and reports NOT_CHECKED.
- Archived eight source/candidate PDFs replayed, including exact strict rejection receipt, serialized coordinate/stream and native render comparisons. Shipped file hashes are verified; fresh writer bytes can differ without changing the bounded receipt.

Re-run in fresh directories:

    python3 tests/test_oracle.py --output oracle-replay
    python3 tests/test_native.py --output native-replay
    python3 tests/test_replay.py --output actual-example-replay

## Primary references and distinction

- [Adobe PDF Reference 1.5, annotation appearance mapping](https://opensource.adobe.com/dc-acrobat-sdk-docs/pdfstandards/pdfreference1.5_v6.pdf#page=589)
- [PDF Association ISO 32000-2 errata: interactive features](https://pdf-issues.pdfa.org/32000-2-2020/clause12.html)
- [pypdf PageObject API](https://pypdf.readthedocs.io/en/stable/modules/PageObject.html)
- [pypdf issue #2592](https://github.com/py-pdf/pypdf/issues/2592) and [#2784](https://github.com/py-pdf/pypdf/issues/2784) report the rotation/annotation issue.
- [MuPDF PDF appearance implementation](https://github.com/ArtifexSoftware/mupdf/blob/master/source/pdf/pdf-appearance.c) illustrates generated markup and crosswise QuadPoints handling.

The existing pypdf rotation transfer is useful for page content/boxes. On the installed version the native baseline does not make the corresponding annotation correction. This tool's measured difference is synchronized editable annotation/AP coordinate transformation, source-stream preservation, explicit page selection, and a two-renderer fail-closed visual gate. No novelty, patentability, all-tool superiority, market demand or universal appearance claim.

MIT for the original code and synthetic examples. 日本語: README.ja.md.
