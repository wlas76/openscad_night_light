# Night light holder

Parametric OpenSCAD holder and upper lid. Dimensions are in millimeters.
All geometry is self-contained in `night_light.scad`. Scan meshes remain visual
references only; mating geometry comes from dimensioned schematic models.

## Current bracket-only revision

Outer fixed knuckles R1 and R4 are removed. Only the continuous 33.99 mm center
knuckle R2/R3 remains. Its through bore is replaced by two coaxial blind pockets,
one from each end, for M3 x 5 x 4 heat-set inserts (thread x length x outside
diameter). The printed lid and `upper_lid.stl` remain unchanged for reuse.

Each trial pocket is 3.8 mm in diameter and 5.5 mm deep, with a 0.4 mm entrance
chamfer opening to 4.2 mm. The insert is 5 mm long with 0.5 mm bottom allowance.
The solid web between pocket bottoms is 22.99 mm. Verify the supplier's
recommended pilot and test the actual insert in the intended material before
heat-setting; 3.8 mm is an unvalidated starting value. Install coaxially and
flush, without driving the insert into the blind bottom. Keep the existing
7.5 mm moving-interface envelope. The fixed knuckle is reinforced toward the
back and underside to a 9 mm diameter envelope. The lid sweep sector stays at
the original 3.75 mm radius, preserving the existing printed lid. Nominal radial
plastic around a 4 mm insert is up to 2.5 mm in the reinforced sector and remains
1.75 mm in the relieved moving-interface sector. This is not a full circular
9 mm boss and is not physically validated. Intended bracket material: PETG;
nozzle, layer height and process profile remain to be selected.

The former 2.8 mm pilot parameter is retained only for the historical screw-fit
coupon; that coupon does not validate these insert pockets. The insert pocket
parameters are exposed as `hinge_insert_*` in the SCAD source. With the bracket
short end on the bed, one pocket opens downward; inspect its blind roof/support
in the slicer and keep residue out of the insert seat.

The current hardware references are two fully threaded M3x16 socket head cap
screws to DIN 912 / ISO 4762, with nominal 5.5 mm head diameter and 3 mm head
height. Source: https://www.accu.co.uk/metric-cap-head-screws/3822-SSCF-M3-16-A2
Heads are positioned at the outer end faces of the two existing lid knuckles,
with their under-head faces at global Y = +/-28.4286. The old 3.64 mm layout
margin is preserved independently of head height so the printed lid still fits.

Each shaft crosses 11.1314 mm of lid knuckle and the 0.3 mm axial gap, then
extends 4.5686 mm into the 5 mm insert. Clearance to the 5.5 mm pocket bottom is
0.9314 mm. This is nominal geometric engagement; insert entrance chamfers,
screw-tip shape and actual thread length reduce effective engagement. M3x18
would bottom out; M3x16 is the selected standard length. Verify hardware and
free hinge motion physically; do not tighten the heads so hard that they clamp
the rotating lid knuckles. The existing upper lid geometry/STL is unchanged.
All three existing PDF drawings have been regenerated. The bracket and lid
drawings show the current reinforced insert hinge and M3x16 screw placement.
The battery drawing retains the unchanged schematic dimensions. Both printable
STLs are current; the regenerated lid mesh matches the previously printed mesh
exactly. Reference scan meshes are unchanged.
## Printed screw-fit feedback and future sizing

On 2026-12-01, the user reported that the printed `upper_lid.stl` did not
retain the M3 screws: they could be removed loosely despite the requested
screw-in fit. The exported lid still used 3.4 mm clearance bores; only the
bracket pilots had been reduced to 2.8 mm. This lid test therefore does not
establish whether the 2.8 mm bracket pilots retain the screws.

For future requests such as "drive in with a tool" or "let the screw form a
light thread in the plastic", use an undersized pilot bore rather than a
clearance fit. Choose tighter nominal bores than the previous loose-fit design
and validate them with the actual screws, material and print orientation.
For M3 retention trials, compare 2.5, 2.6 and 2.7 mm pilot diameters in a fit
coupon before selecting a production size. These are test candidates, not
validated dimensions or universal printer/material defaults.

When the request applies to all bores, do not silently retain clearance bores
in some knuckles. Explicitly resolve which part holds the screws and which part
rotates: making every knuckle grip the same screw can prevent hinge rotation.
Confirm that the exported mesh matches the agreed fit at every affected bore.
Acceptance requires tool-driven insertion, resistance to loose withdrawal,
no cracking or stripping, and the intended hinge movement. Record the selected
size and print settings after the physical test. This feedback note does not
change the current SCAD, STL or PDF dimensions.

## Controls and exports

- `lid_open_angle`: 0 closed, up to 110 degrees.
- `show_u_bracket`, `show_lid`, `show_hinge_screws`: assembly visibility.
- `show_led_light`, `show_model`, `show_scan`: preview references.
- `export_part`: `assembly`, `bracket`, `lid`, `hinge_coupon`, or `print_layout`.
- `hinge_screw_length`, `hinge_screw_diameter`: screw shaft envelope.
- `hinge_screw_head_diameter`, `hinge_screw_head_height`: nominal ISO 4762 head envelope.
- `hinge_screw_radial_clearance`: moving-bore clearance, initially 0.2 mm radially.
- `hinge_insert_*`: insert dimensions, pocket diameter/depth and entrance chamfer.
- `hinge_fixed_reinforced_diameter`: reinforcement envelope, initially 9 mm.
- `hinge_fixed_pilot_diameter`: legacy screw-fit coupon only; not the insert pockets.
- `hinge_end_margin`: frozen legacy layout margin, 3.64 mm, preserving the printed lid.

The removed `pin` export mode is no longer valid. Export parts independently and
run a final CLI render before using printable meshes. Overwrite existing exports
when explicitly updating them; do not generate numbered artifact copies.

## Lid and lamp retaining profile

The lid is 7.5 mm thick above the existing bracket roof with a 0.3 mm closed gap.
Its free-side through-slot is 6 mm wide, ends in R3, and lies between 24 and 30 mm
from the lower short edge. The deepest point is 40 mm from the retaining wall's
inner base edge. The slot opens to the positive-X plate edge.

`led_light.stl` is a preview-only reference with its sensor opposite the hinge.
The rear retaining contour is the schematic central X/Z lamp section, extruded
uniformly over 87 mm without lateral returns. It follows the lid when opening.
Wall height is 22 mm. Horizontal clearance is 0.8 mm; wall thickness is currently
4.2 mm, derived from `led_light_edge_offset - lamp_pocket_clearance`. Its outer
base is flush with the hinge-side plate edge. The shape does not follow the
lamp's rounded ends. Physical fit remains unverified.

## FDM print setup and validation

Target printer: Bambu Lab X2D. Bracket material: PETG. Nozzle, layer height and
process profile have not been selected. Record them before printing a fit sample;
do not assume that TPU tolerances or settings apply to a rigid material.

Recommended starting orientations:

- Bracket: short end on the build plate, hinge axis vertical. The `bracket` export
  supplies this orientation to avoid a large horizontal roof and supported bores.
- Lid: flat underside on the build plate, retaining wall upward. The `lid` export
  supplies this orientation. Horizontal hinge bores and the curved wall overhang
  still need inspection; this is not yet a validated support-free print.
- Legacy `hinge_coupon`: hinge axis vertical; two screw-fit tabs. This sample
  predates the heat-set inserts and must not be used to validate insert pockets.
- Assembly and `print_layout` are inspection layouts; orient parts separately
  before slicing rather than assuming the layout is a validated print job.

Before printing the complete bracket, validate a short section of the current
insert pocket using the intended PETG, nozzle, layer height and orientation.
Check heat-setting without cracking or distortion, insert pullout/rotation,
screw bottom clearance and free lid motion. The existing legacy coupon does
not include these pockets. Start with 4-5 `Wall loops` as a trial and inspect
that the small insert regions are solid in the actual slicer preview; this
count alone does not establish strength. The current 3.8 mm pocket diameter
is uncalibrated. Follow the actual insert supplier's installation guidance.

In Bambu Studio, use `Preview` to inspect `Layer height`, `Wall loops`, bridges,
undersides, the horizontal lid bores, external head contact faces and the retaining wall.
If `Support` / `Enable support` is required, keep it away from mating surfaces
where possible and remove all residue before checking fit. Do not interpret
successful rendering or printing as proof of physical fit, load capacity or wear
resistance. The assembly remains a fit prototype until physically validated.
The existing 55 mm bracket opening versus the 55.5 mm schematic battery width
also remains a fit issue to resolve before relying on the complete holder.

## Current CAD checks

Reinforcement CAD check: the complete bracket rendered as a simple closed solid;
the exported mesh has one connected component and closed manifold edges.
Fixed-half versus lid intersections were empty at 5-degree intervals from 0 to
110 degrees using 16-segment source geometry. This is a sampled, coarse CAD
check, not continuous-motion or physical validation. The printed lid STL hash
is unchanged. A direct imported-lid Boolean check hit a CGAL error and was
replaced by the source-geometry check.
