# STEP / DXF to DSTV — experimental browser converter

12 November 2026 publication approval: after reviewing the local program and
the clearer Replace file button, the user explicitly requested committing this
update to the website. Reviewed build `51e1359c8d2b` includes the loading and
stock-recognition improvements below, the bounded I-root trim allowance, the
black/silver/orange interface, filename-derived part marks, linked SI text,
coordinate help and steel-grade selection. Software and browser checks passed.
Historical local-review statements below describe the state before this approval.
No customer files, upstream/development sources or new machine-acceptance claims
are included in this website publication.

12 November 2026 local details UI: SI text follows the active part mark by
default, with explicit custom text and the existing 40-character limit. Text
changes clear font-fit confirmation. Information buttons explain SI face, X
and Q. A required steel-grade dropdown includes custom entry; the operator
supplies the job's material grade. Geometry verification and core output modes
retain their existing behaviour. This update remains local pending review.

11 November 2026 local I-root trim update: imported root/end trim curves may be
normalized to their verified cylinder/plane intersections after a complete
0.50 mm correction certificate. Endpoints, stock, cut planes, holes and ordinary
boundaries retain the selected comparison (default 0.02 mm). Source spline-net
checks remain. Analysis reports the separate allowance and affected NC1 files
record it in a comment. Rounded output is reconstructed and checked again.
A local kernel projection API permits tighter caller budgets without a coarser
fallback. Existing exports passing the ordinary comparison keep their bytes.
This update remains local pending review; earlier CAM acceptance of one trial
file does not constitute physical machine validation.

11 November 2026 local section-performance review: a guarded local kernel
reader transports actual end-boundary curves through intact straight swept
walls. Ambiguous or complex sections retain the half-solid/cap route. Every
sampling station is read; exact complete 2D-region equality can reuse stock
classification within that sampling operation. Spline-source checks, complete
current-solid machining checks, strict/ProCAM separation and rounded NC1
verification remain. No new geometry family, publication or machine approval
is added by this local performance change.

11 November 2026 local performance review: multi-slot angle reconstruction
joins adjacent pieces in balanced rounds to reduce repeated Boolean work.
All cutters, whole-solid and trim-boundary comparisons, geometry tolerances,
stock sampling and rounded-output checks remain in place. Native opt-in timing
and a local WASM-worker profiler explain the remaining costs. This local change
has no publication or new machine-acceptance approval.

11 November 2026 local UI review: the browser offers one NC1 export using the
existing complete ProCAM format. The strict and ProCAM core writers remain
separate and unchanged for explicit API/CLI use. Filenames supply editable,
NC1-safe part marks, including numbered member/plate suffixes. The black,
silver and orange theme changes display only. Geometry checks and tolerances
remain unchanged; this UI increment has no publication or new machine approval.

10 November 2026 local stock-recognition review: bounded transverse sections
propose RHS/SHS, angle, PFC and I stock with 75% agreement over four/eight/sixteen
divisions. Plates remain separate. Straight spline-encoded tube corners require
supported repeated sections; original whole-solid machining checks and rounded
NC1 verification still control output. Tube tangent cleanup has explicit bounds
within the existing 0.25 mm exterior-profile contract. I spline-root evidence,
strict/ProCAM separation and assembly evidence restrictions remain. These local
changes have no new publication or machine-acceptance approval.

9 November 2026 local loading review: STEP display meshes can appear before
geometry checks, with details and NC1 locked until verification completes.
Unverified display has no DSTV origins or working-face guides. Successful
recognition details are retained for the immutable solid's display; export
still rechecks current geometry. This loading increment has no publication or
new machine-acceptance approval. The approval below records the preceding release.

9 November 2026 publication approval: after reviewing the local browser build,
the user explicitly requested committing it to GitHub. Build `78cbad292e4b`
includes the assembly and compound I-end scopes below, the half-thickness angle
toe recognition fix, per-axis failure diagnostics and the bounded preview layout.
Rounded-corner ambiguity is resolved using the actual complete boundary curves;
current-solid and rounded-output verification remain mandatory. The software
checks passed all 79 converter tests, all 111 native section builds, independent
NC1 comparisons and browser/WASM checks. No new ProCAM/machine acceptance is claimed.

9 November 2026 compound-cut scope: planar I ends may have nonzero web
and flange slopes at either/both ends. Total 3D inclination is limited to 65°;
both signed projected angles are retained in the existing header representation.
The current solid and actual rounded NC1 must pass the same selected mitre budget.
Source spline certification is unchanged. Multi-plane ends, combined cope/mitres,
weld preparations and other section families are not added. New machine
acceptance remains pending.

9 November 2026 assembly scope: up to 16 STEP solid occurrences retain
their names, paths and nested rigid product placements. Each retained B-rep is
verified independently in its part frame. Individual NC1 and complete unmarked
ZIP downloads require explicit member orientation checks; unsupported members
remain listed and block the complete ZIP. No assembly quantity grouping or new
compound-cut geometry is added. Assembly spline evidence and non-rigid/mirrored
placements remain blocked. Single-solid conversion retains its established path.
The 9 November approval above includes this browser assembly slice. The
6 November approval below records the preceding hosted release.

6 November 2026: the user explicitly approved updating the public converter to
this verified version. The following review notes describe features included
in the approved browser bundle. ProCAM/machine acceptance of these additions
remains pending; publication does not establish machining acceptance.

Dense-plate follow-up: the bounded plate path accepts up to 512 faces and
2048 edges, retaining 512 analytic spans, 32 internal loops and a 400 mm body
diagonal. Plates above the former topology limits require strictly axial through-thickness
surfaces. Both original broad-face boundaries are compared directly with actual
decoded NC1 contours; thickness rounding, axis error and both projection bounds
share the unchanged total 0.002 mm budget. Current-solid and decoded-solid
support/trim reconstruction still run. Earlier small-plate output is unchanged.
Unsupported geometry stays blocked. These are software verification results.

Local identical-part review: checked unmarked DXF parts can be explicitly
combined after complete analytic geometry/thickness matching in their current
orientation. Every original occurrence still requires review and native export
verification; verified output bytes must agree before duplicates are omitted.
Quantities are summed without changing the geometry or writer tolerance. Keep
separate is the default. This grouping layer has no new machine acceptance.

Local separate-part review: selected DXF layers can contain up to 16 disjoint
plates. Intersections, touching contours, gaps and nested islands are refused.
Every part is independently reconstructed, verified and assigned a local origin.
The preview exposes original drawing bounds and separate orientation checks.
ZIP download produces one unmarked NC1 per confirmed part; individual marking
remains available. Optional duplicate grouping is described above; the newer
STEP assembly slice is described at the top of this notice. ProCAM/machine
acceptance remains pending.

Local layer-selection follow-up: detected DXF layers are chosen with checkboxes
and highlighted in the drawing. No layers are preselected, and opening a new
file clears the selection. Changing a selection clears cutting approval.
The unchanged geometry reader independently verifies every selected layer.

Local drawing review, 6 November: DXF loads show an unverified XY outline
preview before plate checks. Layer coverage and omitted entities are listed;
text is not drawn. Explicit Check DXF still uses the unchanged conservative
Rust geometry reader. The drawing preview never supplies cutting geometry to
the writer. Failed checks keep the drawing visible and block NC1 export.

Local input review, 6 November: STEP automatically checks both supported steel
section and flat-plate geometry categories, accepting exactly one. Ambiguous or
unsupported solids block export. DXF uses the separate plate/batch path with
explicit units, thickness and cutting layers. This browser-only routing change
does not change the geometry runtime, writers or their verification limits.

Local feature review, 5 November: optional SI text and closed PU contour marking,
standard obround/rectangular BO holes and a 400 mm-diagonal flat-wall section-cut
slice are available in this build. Markings are explicit operator input,
checked against current material; the SI preview reserves a machine-font box.
New machining requires an intact square stock end and full source/rounded-NC1
reconstruction. Unsupported or ambiguous geometry remains refused. Existing
longer tube/cope routes retain their own limits. These new features have not
received ProCAM/machine acceptance.

This is a user-maintained preview, separate from the official SolidCraft website.
It processes files locally in a browser worker. No conversion backend or file
upload service is included. Publication to SolidCraft upstream requires separate
authorisation and an independent provenance review.

## Runtime, provenance and licences

The geometry runtime uses the existing public API of SolidCraft v0.23.0,
commit 7770f8982de8bf00cabfe421b7f563b34c7af90f. The pinned STEP reader and kernel
are unmodified. Their licences and third-party notices remain bundled. The
THIRD-PARTY-LICENSES.txt inventory is the upstream distribution's full inventory,
a superset of this smaller kernel-only build's dependencies.

I-section name verification embeds 41 UB/UC dimension records (28 UB, 13 UC)
derived from the SteelInfo Australia public DXF catalogue, https://steelinfo.au/.
Its [terms](https://steelinfo.au/terms/), checked 3 November 2026, permit
incorporating its data/drawings in software. Names are accepted only when measured
depth, width, flange/web thickness and root radius agree. This is nominal
identification, not certification of the member or material.

The restricted Rust writer is a separate port. Historical serialization checks
use a preserved, unchanged Python writer for regression evidence, not as proof
of coordinate correctness or as an I-section or plate oracle. New I, mitre, plate, cope
and tube-profile cases have independent analytic expectations. This compatibility provenance is
not claimed to satisfy upstream independence rules. No blanket licence for the
older FusionDSTV package is assigned here.

Format reference: Deutscher Stahlbau-Verband, July 1998, seventh edition,
"Standard description for steel structure pieces for the numerical controls":
https://www.tktn.com/prosteel/defects/DSTV%20Format.pdf

STEP exchange syntax, ISO 10303-21, public editor-hosted edition:
https://steptools.com/stds/step/IS_final_p21e3.html

DXF cutting entities follow the public Autodesk DXF reference. A separate strict
ASCII reader is used because the pinned display reader defaults units and can
omit unsupported entities/layer provenance. No additional DXF parser dependency
was introduced.

All built-in samples use independent analytic dimensions, not customer CAD or
commercial-CAD-generated reference files. The prebuilt deployment excludes
customer STEP/NC1 files, workshop records and development/upstream checkouts.

## Shared geometry and output rules

One supported solid per STEP conversion, at most 10 MiB and a 10 m body
diagonal. Section recognition allows up to 512 imported faces. The separate
plate budgets are described below. Stock axes must align with perpendicular signed
world axes, except for the bounded measured RHS/SHS stock frame described below.
Importer warnings, unknown surfaces, assemblies, unaccounted cuts and ambiguous
recognition block export. General rotations, CHS, tapered/asymmetric I sections,
blind machining and bevel-aware cutting remain outside this slice.

The converter recognises current analytic surfaces and complete trim boundaries,
reconstructs the stock and supported machining, and compares both directions
for the existing section, plate, I-mitre and I-cope paths. The separate four-face
tube route below verifies projected exterior profiles rather than a 3D end solid.
Meshes provide topology indices and display only. Ordinary square-section and
cope comparison uses 0.002 mm; the inherited whole-curve projection bound is
reported separately. It must not be interpreted as a tighter total machine
accuracy. Plate and mitre budgets below use their separately documented bounds.

Strict DSTV and ProCAM compatibility remain explicit separate modes. Fixed-width
ASCII/CRLF, reserved face/reference columns, signed radii and closed contours
are preserved. Grade, quantity, mark, designation and working direction require
operator review. No kerf, trim allowance or material grade is inferred.

RHS/SHS strict output uses the single V-face M-profile outline and refuses an
unrepresentable non-V cut. Compatibility output uses one outline per physical
tube face. Outside-radius metadata is tube-only. Channels retain V/O/U working
faces. All supported families now use the DSTV 7th-edition piece frame. RHS/SHS
O/U q starts at the back edge, toward the front. Channel/angle X is shared by all
faces in a right-handed frame; angle U is the outside of the second leg. Arc
signs/winding are transformed consistently. Historical Fusion coordinates are
retained only for internal writer-parity checks, not normal output.
Square-ended I-sections support up to 32 separate round through-holes. Standard
tube, channel and angle routes, and mitred or coped I-sections, retain the
16-hole limit. Up to 16 bounded angle edge slots are supported. Enclosed section
pockets and other unrecognised cuts are refused.

## Planar angle and tube mitres

The normal download action checks for planar mitres on supported equal- and
unequal-leg angles and rounded-corner RHS/SHS. The matching NC1 uses signed ST
end angles and explicit AK through-wall bevel fields. The export rechecks the
actual rounded records against both physical cut edges. Angle mitres require
a single-axis plane at each end and continuous, unmachined legs. Rounded tube
mitres require single-axis planar ends and continuous walls. The capability is
limited to the verified ProCAM export path. Fabrication acceptance is separate.

## Profiled RHS/SHS ends: four-face ProCAM route

A separate bounded route measures a unique rigid stock frame, constant walls
and all inside/outside corner pairs. It projects the current exterior flat and
corner patches to one H/U/V/O cutting envelope per physical face. Planar carriers
must certify complete boundary curves; unknown or nonplanar intersections are
refused. Positive-weight rational controls bound chord subdivision, not a display
mesh. The outside radius and opposite-face transverse conventions are preserved.

This is the user-selected ProCAM exterior-profile contract, with a 0.25 mm total
projection allowance. The source projection error, 0.002 mm carrier allowance,
0.025 mm stroke bound, 0.002 mm joins and 0.008 mm coordinate-rounding reserve
must fit that allowance. Actual rounded fixed-width AK records are checked for
all four faces, closure, unique points, simple loops and geometry correspondence.
The I-mitre tolerance control does not change this route.

Limits: 128 faces, 512 edges, length 10-5000 mm and a source whole-curve bound at
most 0.01 mm. Supported machining remains in the first/last 35% of the length.
Every machining component must reach both skins, with supports represented at
the exterior or matched as constant-wall/tangent cutter partners. Hidden pockets,
separate bores, internal loops, side cuts, ambiguous frames and unknown surfaces
are refused. Strict M output refuses these non-V external cuts.

For other supported end profiles this route certifies the projected
exterior cutting envelopes, not a reconstructed 3D machined-end solid. The
preview shows the measured source frame and an orange envelope on each face
view; explicit orientation confirmation is required. New NC1 comments identify
this contract. Real ProCAM/machine acceptance remains outstanding.

## Symmetric I sections and simple mitres

Square I stock uses an I header, measured flange/web thicknesses and root radius,
V/O/U AK contours and separate web/top/bottom BO holes. V q rises from the nominal
bottom stock edge; O/U q runs from +Y toward -Y. All faces share the same X datum;
the angle U mirror does not apply. References are u on V and s on O/U in both
modes. Markings, grade and nominal mass are not recovered from STEP.

Simple and compound planar I mitres at either or both ends extend through 65
degrees total inclination from square. Restricted rational spline roots and
bounded small end remnants have whole-net/curve checks. Multi-plane ends,
combined cope/mitres and weld preparations remain unsupported.
The normal mitre comparison allowance is adjustable from 0.002 to 1.000 mm,
default 0.020 mm. Larger values permit larger discrepancies. Source geometry and
actual rounded NC1 must pass the same selected allowance, including projection
and curve uncertainty; non-default output records the setting in a comment.
Eligible imported I-root/end trim approximations have the separate fixed
0.50 mm normalization allowance described above; both current-solid recognition
and rounded-output reconstruction enforce this policy.

Pure supported mitres use signed header angles and finished overall X extent,
without redundant AK or inferred saw allowance. An analytic ruled reconstruction
is used where a plane-cut Boolean was insufficiently accurate for rounded roots.

## Flat plates from STEP or DXF

One flat constant-thickness plate with an external line/arc outline, round
through-holes and closed internal through-cuts. The plate path allows a
3,400 mm body diagonal, covering 1,500 × 3,000 mm stock. The other budgets
are 0.1–200 mm thickness smaller than both broad-face spans and 32 internal
loops. STEP plates allow up to 1,024 faces, 4,096 edges and 1,024 line or arc
spans per broad-face boundary. Either of the two opposing broad faces may
consist of coplanar patches. The shared seams are removed from the cap boundary,
and the complete source solid is verified against the reconstructed prism.
The plate path caps each edge projection tolerance at 0.0004 mm and verifies
both original cap boundaries against rounded NC1 on larger or denser plates
within the total 0.002 mm budget. Bevels, countersinks, blind pockets and
unsupported curves are refused.

ASCII DXF is limited to 2 MiB, 256 selected entities and 512 line or arc spans.
Supported entities are LINE, ARC, CIRCLE and
closed 2D LWPOLYLINE with signed bulges. Units (mm/inch), exact cutting layers and
positive thickness must be supplied; present nonzero INSUNITS must agree.
Unknown selected entities/groups, gaps, crossings, touching loops, nested islands,
nondefault OCS, elevation and wide polylines block conversion. Other layers are
excluded by the operator's explicit cutting-layer selection. Select 1-16 exact
layer names, one per line; every selected layer must have cutting entities.

Selected drawing curves are checked against the constructed thickness-aware
solid. Both input paths then use the same geometry-backed B-profile output:
length/enclosing width, zero flange dimensions, web field = plate thickness,
and local designation PLthickness*width. V is toward -Y; X/q start at the minimum
X/up of the enclosing rectangle. AK is counterclockwise. Strict IK is clockwise
with explicit first-row references. Compatibility IK also uses clockwise
winding and retains no first-row suffix. Round holes use BO.

Both projection bounds and comparison errors share the total 0.002 mm plate
budget. Actual NC1 is decoded, rebuilt and compared before download. Plate
coordinates use 2-5 decimal places as needed inside the existing fixed columns;
two-decimal output is retained wherever it passes the same geometry check.
Excessive rounding loss blocks output. This does not add plate NC1 import,
nesting, bending or sheet-metal unfolding.

### PU crosses for small plate holes

The optional browser rule defaults to a maximum round through-hole diameter
equal to the measured thickness of each plate. Custom limits let the operator
set a minimum plate thickness and maximum hole diameter. Thresholds are
inclusive and the cross span is adjustable in millimetres. Matching holes are
omitted from BO and get two open, perpendicular PU strokes centered on the
measured hole on face V. The preview overlays the
strokes on the original geometry. The same rule applies to all plates in a batch.

The original plate and every hole are verified first. The remaining cutting
geometry is then checked from the rounded NC1 records, and the rounded mark
strokes must clear the plate edge, retained openings and other generated crosses.
This is a ProCAM-format preview. Open-stroke PU handling requires confirmation
in ProCAM and on the marking equipment.

## Full-width I end copes

At most four copes: top and/or bottom flange at either/both square ends, retaining
an intact common middle section. Back walls/floors are straight; explicit inside
reliefs are tangential quarter circles with radius at least 0.5 mm, or sharp
corners. Cuts must clear section roots and leave a supported web. Two copes at
one end leave more than 1 mm of web, and the common intact middle band is longer
than 2 mm. Setback exceeds relief radius by more than 1 mm. These are software
limits, not structural design rules. Drills clear every cope X interval by more
than 1 mm, including their radius.

Partial-width, shallow flange-only, stepped, drill-style corner-relief, bevelled
and combined mitre/cope cuts are refused. Stock, all roots, copes and drills must
match the complete current B-rep. Local machining windows reduce long-member
Boolean drift. Shaped V AK and shortened O/U AK preserve their shared nominal
datum; explicit finished arcs do not invent t/w notch-tool instructions. Actual
rounded V/O/U AK and BO are decoded and reconstructed before output.

## Viewer and acceptance

**Report a problem** and **Report this problem** open the same dialog. The report
ZIP can include one loaded or selected STEP/STP, DXF or NC1 file and one captured
or selected screenshot. The file keeps its original bytes. Review the report
and screenshot before attaching the ZIP to a public GitHub issue. The ZIP is
created and downloaded in the browser.

Three.js and OrbitControls 0.187.0 (MIT) are vendored locally from the official
npm archive, verified by its published SHA-512 integrity. Their licence and file
hashes are under vendor/three. OrbitControls' module import alone is rewritten
to the adjacent pinned module. Normal use requires no CDN. Camera movement
does not transform the solid, working axes or NC1 frame. WebGL 2 is required.

The 4 November 2026 software checks include 48 native converter tests; original
section parity plus independent I, mitre, plate and cope NC1 expectations;
twelve plate and twelve cope WASM byte comparisons; and actual local browser
downloads matching references. The companion project also passed all 111
original section builds and protected-baseline/upstream integrity checks.

**ProCAM import and machine acceptance of these new output paths remain
outstanding.** Software verification and a compatibility-mode download are not
machine approval. Route compatibility, including RoboRail/XDM-630, is unvalidated.
