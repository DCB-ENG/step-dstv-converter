# DCB ENG STEP / DXF to DSTV (NC1) Converter — Experimental

**[Open the free browser converter](https://dcb-eng.github.io/step-dstv-converter/)** ·
[DCB ENG engineering tools](https://dcb-eng.github.io/)

DCB ENG's experimental STEP/DXF to DSTV converter generates NC1 files for CNC
structural steel processing from supported geometry. It runs locally in a web
browser. Imported workshop files stay in the browser.

## Recent reviewed changes

Supported planar angle and rounded RHS/SHS mitres include both physical
cut edges in the normal NC1 download. Other supported tube end profiles retain
their verified exterior-envelope export.

The problem report can include a selected STEP, DXF or NC1 file and a captured
or saved screenshot in a local ZIP. Attach the reviewed ZIP to the GitHub issue
if you choose to share it publicly.

Flat plates support diagonals up to 3,400 mm, including 1,500 × 3,000 mm stock.
Square-ended I-sections support up to 32 separate round through-holes. I-sections
with mitres or copes support up to 16 round through-holes. See the
[source and format notes](SOURCE-NOTICE.md) for the geometry checks and limits.

13 November 2026 reviewed marking update: SI text appears inside its blue
reserved box. Drag inside the box to update X/Q on the selected face, or enter
coordinates directly. Preview lettering scales to fit; the machine font may
differ and still requires confirmation. Moving the marking clears the previous
NC1 result. Export rechecks the entire envelope against current material and
refuses placements over cuts or beyond an edge. Geometry and WASM are unchanged.

13 November 2026 reviewed update: Report a problem is always available, with an
additional action beside failures. Review safe local diagnostics, copy or download
without a GitHub account, or open a public GitHub issue draft to paste and submit
yourself. Automatic diagnostics exclude job identifiers, raw errors and file
contents. Optional attachments are added manually by the user on GitHub; nothing
is uploaded automatically. Worker and application failures remain reportable.

12 November 2026 reviewed update: staged STEP previews, adaptive stock recognition
and faster section checks; black/silver/orange controls; filename-derived part
marks linked to SI text; SI face/X/Q help; steel-grade presets/custom entry; and
a clear Replace file button. Eligible imported I-root/end trim approximations
have a separate bounded 0.50 mm allowance while the normal mitre comparison stays
at 0.02 mm by default. Software verification and machine acceptance remain separate.

## [Open converter](https://dcb-eng.github.io/step-dstv-converter/)

Use the converter online — no installation or GitHub account required.

This repository contains the prebuilt browser app and its dependency notices.
STEP solids and selected DXF plate outlines are processed in the visitor's browser,
in a dedicated WASM worker.
No server-side conversion, file-upload service or database is used.

Supported geometry and provenance limits are in [SOURCE-NOTICE.md](SOURCE-NOTICE.md).
Output is experimental; software checks and ProCAM/machine acceptance are separate.
This is a user-maintained preview, separate from the official SolidCraft website.

## Supported conversion paths

- STEP: axis-aligned RHS/SHS, PFC, angle or symmetric parallel-flange I solids.
  Square-ended I-sections support up to 32 round through-holes. Other supported
  member routes support up to 16 round through-holes. Bounded angle edge slots,
  simple/compound planar I mitres and full-width square-end I copes are supported
  within the documented geometry limits. STEP automatically checks section and
  flat-plate geometry, and refuses ambiguous or unsupported solids.
- STEP assemblies: up to 16 solid occurrences, including nested rigid product
  placements. Each member is retained, reviewed and verified independently in
  its part frame, with individual NC1 and complete ZIP output. Unsupported members
  remain listed and block complete ZIP export. Occurrences stay separate;
  assembly quantity grouping and non-rigid/mirrored placements are refused.
- Recognition: rounded angle toes at half the leg thickness use complete boundary
  curves to disambiguate coincident corner circles. Failures retain per-axis
  geometry diagnostics, and the preview stays beside the measured dimensions.
- Plates: one constant-thickness STEP solid or explicitly selected 2D ASCII DXF
  cutting layers, with line/arc outlines, round holes and internal through-cuts.
  DXF shows a drawing preview before checks, with detected cutting-layer checkboxes.
  Confirm units, cutting layers and thickness before checking cutting geometry.
  Plate limits are 3,400 mm diagonal and 32 internal contours. STEP plates can
  have coplanar patches on either broad face, up to 1,024 faces, 4,096 edges
  and 1,024 line or arc spans per cap boundary.
  Plate records use 2-5 decimal places as needed
  inside fixed columns, with the same total 0.002 mm geometry check.
  An optional rule replaces round holes at or below the plate thickness with
  face-V PU crosses for later drilling. Custom thickness and diameter limits
  are available.
- DXF batches: up to 16 disjoint plates, with a numbered layout, separate origin
  confirmations and individual NC1/ZIP download. Matching unmarked parts can be
  explicitly combined with detected quantities. Full contours, holes and thickness
  must match, and every occurrence is rechecked. Keep separate is the default.
- Machining additions: explicit SI text / closed PU contour marking, standard
  obround and rectangular through-holes, and bounded flat-wall notches/windows.
  The newer section-cut route needs an intact square stock end and a maximum
  400 mm body diagonal. Unknown, blind, bevelled or ambiguous cuts remain blocked.
- I copes: top/bottom flange copes at either/both square ends, with sharp or
  tangential circular reliefs. Partial-width, shallow flange-only, stepped,
  blind, bevelled and combined mitre/cope cuts are refused.
- Tube end profiles: a measured RHS/SHS stock frame and four H/U/V/O projected
  exterior envelopes, including corners, in ProCAM mode. Whole-curve/subdivision
  bounds and rounded records must fit the bounded 0.25 mm projection allowance. End-wall
  bevels are encoded for supported single-axis planar cuts. Other supported
  profiles retain their exterior envelopes. Strict output refuses the non-V external cuts.

The converter checks the current imported solid before output. Plate, I-mitre
and I-cope output also reconstructs actual rounded NC1 geometry. Unsupported or
ambiguous geometry blocks export. Material/job details and the coordinate frame
require operator review; geometry does not identify the material grade.

The 5 November 2026 coordinate correction follows the DSTV seventh-edition
piece frame. RHS top/under coordinates measure from back toward front; channels
and angles use one common piece X, and angle U uses the outside working face.
The preview exposes each face's zero point and positive directions. Dimension
references, signed arcs and contour winding follow the same mapping. Historical
Fusion mapping is preserved locally as unverified regression evidence.

Software verification for the reviewed 9 November 2026 release includes
VERIFY_PROJECT.ps1 (37 Python tests, all 111 native section builds and protected
baseline/upstream checks), all 79 native converter tests and the complete
independent export, JavaScript and WASM regression suites. Twenty compound I-end
and six assembly native/WASM byte comparisons passed. Half-thickness angle
strict/ProCAM outputs match independently calculated complete NC1 references;
actual browser downloads match those references. Automatic input classification,
confirmation gates, unsupported-geometry refusal and the previously accepted
Base Main reference remain verified. The final preview layout passed camera-fit
and visual checks. These are software results; new ProCAM/machine acceptance
remains pending.

## Publish with GitHub Pages

In this repository's Settings > Pages, select **Deploy from a branch**,
then **main** and **/(root)**. Save and wait for the Pages deployment to finish.
The empty `.nojekyll` file keeps the prebuilt assets unchanged.

Open the published HTTPS URL, wait for WASM ENGINE READY, load an analytic
sample, confirm its orientation, enter a grade and download a test NC1.

## Update

Build and verify the converter in the separate SolidCraftDSTV development project.
Prepare a fresh deployment bundle, then commit its site files here. The
`bundle.json` manifest records SHA-256 for each original browser asset.
Keep all notices and the pkg/ folder. Do not add customer STEP/NC1 files or
workshop reference data to this deployment repository.

Build and GitHub Pages instructions are documented in
https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
