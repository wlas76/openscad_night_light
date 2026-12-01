# Night light holder

Parametric OpenSCAD holder and upper lid. Dimensions are in millimeters.
All geometry is self-contained in `night_light.scad`. Scan meshes remain visual
references only; mating geometry comes from dimensioned schematic models.

## Two-screw hinge

The hinge uses two purchased **M3 x 30 mm** screws, inserted from opposite ends.
No threads, tapped bores, inserts or nuts are modeled. Retention is provided
by thread engagement formed during assembly in the fixed plastic knuckles.
The moving lid knuckles retain running clearance so the hinge can rotate.

- Five knuckles: three fixed red and two moving blue. The former inner red
  knuckles R2 and R3 are joined across the removed center blue knuckle B2.
  The continuous center red knuckle is 33.99 mm long, with an undersized through pilot bore.
- Centered knuckle span: 79.72 mm along the 87 mm negative-X bracket edge.
- Barrel diameter: 7.5 mm; axis X = -31.25, Z = 43.05.
- Fixed bracket pilot bores: diameter 2.8 mm for light thread forming by M3 screws.
  This is an uncalibrated starting size; no helical thread is modeled or pre-tapped.
- Moving lid bores: diameter 3.4 mm for free rotation around the 3 mm screw shafts.
- Screw length: 30 mm measured from the underside of the head.
- Head diameter: 5.5 mm; measured head height: 3.14 mm.
- External heads bear on the end faces of the outer red knuckles; no counterbores.
- Each head projects 3.14 mm beyond its knuckle, ending 0.5 mm inside the bracket edge.
- Axial gap between neighboring knuckles: 0.3 mm.
- The shafts engage the two outer blue knuckles and extend into the next red ones.
  Each shaft enters the continuous center red knuckle by 7.14 mm.
  The opposing tips have a 19.72 mm gap inside that fixed knuckle.

The hardware in the assembly is a simplified, preview-only envelope without
threads or a modeled drive socket. Purchased screws are not included in STL
exports. The obsolete connecting-pin STL has been removed.
`u_bracket.stl` and `upper_lid.stl` contain the current screw-hinge geometry.
The bracket and lid PDF drawings include the current five-knuckle hinge, screw
envelopes, 2.8 mm fixed pilots and 3.4 mm moving bores (updated 2026-12-01).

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
- `hinge_screw_head_diameter`, `hinge_screw_head_height`: measured head envelope.
- `hinge_screw_radial_clearance`: moving-bore clearance, initially 0.2 mm radially.
- `hinge_fixed_pilot_diameter`: fixed pilot diameter, initially 2.8 mm; calibrate in the intended material.
- `hinge_end_margin`: 3.64 mm at each end, derived from head height plus a 0.5 mm outer margin.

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

Target printer: Bambu Lab X2D. Material, nozzle, layer height and process profile
have not been selected for this project. Record them before printing a fit sample;
do not assume that TPU tolerances or settings apply to a rigid material.

Recommended starting orientations:

- Bracket: short end on the build plate, hinge axis vertical. The `bracket` export
  supplies this orientation to avoid a large horizontal roof and supported bores.
- Lid: flat underside on the build plate, retaining wall upward. The `lid` export
  supplies this orientation. Horizontal hinge bores and the curved wall overhang
  still need inspection; this is not yet a validated support-free print.
- Fit coupon: hinge axis vertical. The two tabs test an undersized fixed pilot bore and one
  moving knuckle without committing to a complete part.
- Assembly and `print_layout` are inspection layouts; orient parts separately
  before slicing rather than assuming the layout is a validated print job.

Before printing full parts, export `hinge_coupon`, print it using the intended
material and process, align the two separate sample tabs coaxially by hand, and drive a real M3x30 screw with a hand tool, without pre-tapping. Check the
external head seating, installation torque, thread retention, cracking, and free lid rotation.
Adjust the fixed pilot diameter and moving running clearance independently, then repeat.
Do not force a binding screw; enlarge the pilot if needed. Avoid overtightening or repeated
assembly that strips the plastic. Validate retention in the intended material; the ordinary
M3 machine screws are not purpose-made plastic thread-forming screws. Test that the
formed plastic threads retain the screws without binding the moving lid knuckles.

In Bambu Studio, use `Preview` to inspect `Layer height`, `Wall loops`, bridges,
undersides, the horizontal lid bores, external head contact faces and the retaining wall.
If `Support` / `Enable support` is required, keep it away from mating surfaces
where possible and remove all residue before checking fit. Do not interpret
successful rendering or printing as proof of physical fit, load capacity or wear
resistance. The assembly remains a fit prototype until physically validated.
The existing 55 mm bracket opening versus the 55.5 mm schematic battery width
also remains a fit issue to resolve before relying on the complete holder.

## Screw-revision CAD checks

The bracket and lid rendered as simple closed solids after merging the center
fixed knuckles. The updated pilot-bore coupon renders as two separate closed tabs.
The 3 mm schematic shaft intentionally overlaps the 2.8 mm fixed pilot bore by
0.1 mm radially; this represents material displaced during thread forming, not a
modeled helical thread. Earlier empty-intersection checks applied to the previous
clearance-bore revision and do not validate this interference fit. A real screw
fit sample, retention test and slicer-layer inspection remain necessary.
