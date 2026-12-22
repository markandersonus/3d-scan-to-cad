---
name: "fdm-part-design"
description: "Use when designing or regenerating any 3D-printable part (STL/STEP/3MF/CadQuery/manifold3d) for FDM printing (written for a Bambu X2D): apply print-reliability design rules before export."
---

# FDM part design rules (Bambu X2D) - skill v5

## Lessons from failed prints (read first, every time)
These are real failures on the author's printer. Each one cost a print. Do not repeat them.
1. Shelf v5: printed on its back, so the arms bent ACROSS the layers and snapped in the first PETG test. Cause: the layer check covered only the legs. Rule: check EVERY member and junction (legs, arms, floor, corners) against the layer direction, not just the obvious one (section 1).
2. Shelf v6: inside corners between the floor and the legs were left sharp when the part was rebuilt for a new orientation. A person caught it, not the checks. Rule: when rebuilding or reorienting, carry forward a written feature list (fillets, gussets, chamfers, holes) and diff it against the new model; check every inside corner with cross-section renders (section 12).
3. Shelf v6/v7: designed supports were 1.2 mm thick, ~170 mm tall free-standing fins that started on a 0.3 mm air gap. They had nothing to bond to, the nozzle knocked them over, and the print failed twice in spaghetti and stringing. Rule: section 5 'Designed-support limits'. If an orientation needs tall supports, split the part or reorient instead.
4. Unproven features go to a small test coupon before a full print (section 0, step 8). Your time and filament are the cost of skipping this.

Apply these to every printable part before exporting. State in the reply which rules were applied and anything that could not be applied.

References:
- Slant 3D, "Brims, Rafts & Supports: The RIGHT Way to Design 3D Printed Parts", https://www.youtube.com/watch?v=3AZWuVRUh2c (checked against its transcript). Core idea: design brims, rafts and supports into the CAD model, because slicer-generated ones mar the bottom edge, warp, behave differently from slicer to slicer, and miss features. Items marked [video] come from it.
- 3d-print-designer skill (claudskills.com, full SKILL.md reviewed). Rules borrowed from it are marked [3dpd]; its OpenSCAD-specific steps are adapted to Python (manifold3d / CadQuery).
- Everything else is general practice.

## 0. Workflow
1. Printer is the Bambu Lab X2D, 0.4 nozzle, unless the user says otherwise.
2. Material: ASA by default (section 9). PETG for snap-fits and living hinges.
3. Restate the requirements as a numbered, measurable acceptance list (units and tolerances). Encode each one as an assert in the script [3dpd].
4. Choose the print orientation first (sections 1 and 7), then design in it.
5. Write the script early and refine it in the file rather than in your head: header (section 11), PARAMETERS, derived constants, geometry, checks, exports [3dpd].
6. Run the verification gate (section 12) and fix until it passes.
7. Design review: for initial designs, orientation changes, material changes and structural changes, run a fresh-context sub-agent on the renders plus the acceptance list. Triage its findings, fix and re-verify, and push back where it's wrong. After 3-5 small changes, offer a full review [3dpd].
8. Risk list: name every feature that is new or unproven on this printer (designed supports, tall thin walls, long bridges, tight fits, snap-fits). For each, deliver a small test coupon (a 10-20 minute print of just that feature) and tell the user to print it before the full part. Never send a full print whose success depends on an untested feature.
9. Prototype workflow: prototypes in PLA or PETG (ASA isn't kept loaded). Always deliver a draft and a final 3MF. Drafts are fast but load-bearing drafts get at least 4 walls and 20% infill so the fit test can actually carry the load; use a cut-down fit coupon when only the fit is being tested.
10. Deliver the versioned files plus a manifest (section 13).

## 1. Layer-line strength (check this first)
FDM parts are anisotropic: weakest between layers (Z), often around half their strength along the layers in ASA/ABS. They fail by delamination, and vibration makes this worse because cracks start at sharp steps.
- Choose the print orientation before designing features. Put the main loads (tension, and the tension side of bending) along the layers in XY [3dpd]. Printing on its back or side is fine when that aligns the load.
- Write down how the part sits in use versus how it prints, and name every load path that crosses the layers [3dpd]. Make a table of EVERY member and junction (each leg, arm, floor/plate, gusset, corner) with its bending direction and whether that runs along or across the layers. A single missed member is how parts snap.
- If no single orientation puts every loaded member along the layers without tall supports, split the part (bolted or keyed joints) so each piece prints flat along its load. Prefer a few bolts over a fragile print. Tell the user the trade-off before building.
- For each load path that crosses the layers, estimate the stress: bending stress = M / (b*h^2/6). Use the load x 4 for vehicle vibration. Require interlayer safety factor >= 5 (assume ASA interlayer ~10-15 MPa unless better data exist). Report the number in the reply.
- If the factor is too low: thicken the section in the bending direction (strength grows with thickness squared), add gussets or ribs, move bolts so the weak span is clamped, split the part so each piece prints along its load, or reorient.
- No sudden changes in cross-section where the load crosses the layers. Taper (45 deg) or fillet every step. A sharp step there is where fatigue cracks start.
- Put bolts through the layers (axis along Z) where possible, so the clamping pressure squeezes the layers together.
- Strength comes from walls, not infill: more walls before more infill on load-bearing parts. Prefer ribs over thick solid walls [3dpd].
- Print settings that improve layer bonding: nozzle at the upper end of the material range, enclosure/heated chamber on, part cooling low (ASA 0-20%), 0.2 mm layers (0.12 fine, 0.28 draft only for non-structural parts) [3dpd].
- Don't anneal ASA/ABS (amorphous: little gain, warps holes).

## 2. Edges and corners
- No sharp corners anywhere. Fillet vertical edges (2-3 mm outside, 1-2 mm inside; at least 1 mm on any inside corner) [video][3dpd]. Fillet or gusset every junction that carries load. Inside corners where load crosses the layers get the largest fillet the clearances allow (45 deg chamfer-fillet when the corner faces down in print).
- Keep the part symmetric: matching fillets and chamfers on both sides unless there's a stated reason.
- Bottom (bed) edge: 1 mm x 45 deg chamfer on every bed-face edge (this skill's standard; the video says 0.5 mm) [video][3dpd]. It stops elephant's foot. Where a brim is used, it moves the brim's contact point slightly inward, guides the trim blade, and creates a clean break line. Build it into convex bodies with a hull; stepped boolean cuts leave sliver edges.
- Downward-facing edges: 45 deg chamfers (they support themselves). Upward-facing edges: fillets [3dpd].
- Round any footprint corners that touch the bed, and the edges of brims and rafts. Sharp corners peel up on the first layer [video].

## 3. Brims and mouse ears: designed in CAD
- Use one when the part has sharp corners or thin tendrils touching the bed, is tall relative to its footprint, or is in ASA/ABS. SUGGEST it and ASK the user to confirm before adding it. Never add one silently.
- Thickness: 0.2 mm (one layer), 0.3 mm at most. Thicker stops being a brim and becomes part of the part [video].
- Shapes [video]:
  - Full brim: one round shape (a circle is better than a square: no peel points) under the whole part, extruded up into the part. It prints as one uniform first layer, but means more trimming.
  - Outer ring: holds only the perimeter. Use for symmetrical parts where only the outer points need holding.
  - Mouse ears: individual round tabs only at the specific corners or tendrils that lift. Least material and cleanup, but placed by hand.
- Emboss the word "REMOVE" on brims so anyone post-processing knows the feature isn't part of the part [video].
- Turn the slicer brim OFF when a CAD brim is used. Mouse-ear default diameter 15-22 mm. Recheck the footprint against the bed once the ears are added.

## 4. Rafts: designed in CAD (only if a brim isn't enough)
- A flat sheet under the part, with rounded outer edges (a circle is ideal) [video].
- Gap between raft and part = layer height (0.2 mm), slightly less for more grip [video].
- Tie the part's edges to the raft with 1 mm struts that snap or clip off [video].
- Prevent the raft warping: cut a circle or an X out of its first layer (one layer, 0.2 mm) so there are no long continuous lines of material to shrink. The outer edges stay stuck to the bed [video].
- Hemisphere (Velcro) interface, for high-warp ASA/ABS parts where struts aren't enough [video]:
  - Make the raft thick and rigid (with infill) so the raft itself can't warp.
  - Join it to the part's underside with a continuous row of hemispheres.
  - The connection between the hemispheres and the part is a single layer. Model it slightly thicker than one layer height (about 0.25-0.3 mm at 0.2 mm layers) so the slicer doesn't drop it as too thin.
  - It holds the part solidly while printing and breaks off along the row.
  - Always print a small test coupon first to tune the connection thickness for the material.

## 5. Supports: design them out, or design them in
- Default is no supports [3dpd][video]. Keep overhangs within 45 deg of vertical. Use 45 deg chamfers on undersides instead of flat ledges, teardrop horizontal holes, features tapered from below, pointed (gothic) arches, bridges over short spans, splits along overhang boundaries, and reorientation (for example, rotate 45 deg) [3dpd][video].
- If a part can be made both ways, ask the user: support-free (with some geometry compromises), or supports for a cleaner shape [3dpd].
- Where support is needed, design it in CAD and turn slicer auto-supports OFF:
  - Small overhangs: a 'thumbtack', a spike with a broad base touching the feature so it can't sag into the support [video].
  - Designed support blocks contoured to the part, offset 0.2-0.3 mm; test a couple of times on the material [video].
  - Support combs: small sprues from the main part hold tall, thin supports so the nozzle can't knock them over [video].
  - Long or tilted parts: a support fin (triangular prism) with horizontal prongs 0.5 mm thick x 0.5-1 mm wide, one layer into the part. Make it thin with a wide base, or thick with chamfers, so it can be twisted off [video].
  - Bridges: most printers bridge 1-2 in. unsupported [video]. If an insert is needed: 0.2 mm gap on top, 0.2-0.3 mm on the bottom, a hole through it so it crushes out with pliers, chamfered edges, and the word "SUPPORT" on it [video].
  - Explain every designed support, and why it couldn't be avoided, in the PRINT SETTINGS header [3dpd].
- Designed-support limits (hard rules, from the failed Shelf v6/v7 prints):
  - The air gap (0.2-0.3 mm) goes ONLY at the interface under the overhang. The base of every support must be fused to the bed, or to the part through breakaway prongs (0.5 mm thick x 0.5-1 mm wide, one layer in). Never start a support on an air gap.
  - No free-standing support wall taller than 8x its thickness or about 4x its base width. Tall supports must be a braced, closed structure (box or grid) with a wide base, or not used.
  - If designed supports would be taller than about 30 mm, do not design them in: reorient, split the part, or (last resort, with the user's OK) use Bambu tree supports.
  - Many thin supports means many travel moves; with PETG that means stringing. Count it as a risk.
  - Any designed support taller than a few millimetres goes on the risk list and gets a test coupon first (section 0).

## 6. Holes, fits, walls, mechanisms
- Holes 0.2-0.3 mm oversize (M5 = 5.5 mm, M6 = 6.6 mm) [3dpd]. Countersinks: 90 deg for metric flat heads (ISO 10642).
- Horizontal holes: teardrop or flat-top shape, or accept a slight droop on small holes and say so.
- Holes that split along the layers [holes video]: when a hole's axis lies IN the layer plane (a wall-mount tab printed upright, a bolt hole through a part printed on its side), screw pressure and countersink wedging push the layers apart and the hole splits out. List every such hole and, where it carries load, reinforce it by design, not slicer settings (they don't travel between slicers, machines or materials):
  - Solid ring by slits (preferred, invisible): around the hole, cut thin discs 0.1-0.2 mm thick (use 0.15 mm; Bambu's slice closing radius closes gaps under ~0.1 mm), concentric with the hole, radius about hole radius + 4 mm, kept at least 1.5 mm inside every outer face. The slicer puts perimeters on both sides of each slit, so the area around the hole prints solid. Disc planes must be perpendicular to the bed (the layers run along them). Repeat every 2 x (walls x line width) through thick sections.
  - Local boss: thicken only around the hole (more layer contact area). It also adds infill volume, so use it with the slit rings or when the part can grow.
  - Raised rings or struts on the face around the hole: a crack has to run through them before it reaches the body. Struts only need to run across the split direction.
  - Threads in the hole thicken the material beside it, but their points concentrate stress: last resort.
  - Countersunk heads wedge radially, so they are the first holes to reinforce. Socket heads on a flat seat, washers, and holes whose axis is perpendicular to the layers rarely need it.
  - New hole reinforcement goes on the risk list (section 0, step 8) and into the test coupon.
  - Reference: Slant 3D, "Holes That Won't Break: Design for 3D Printing" (transcript checked).
- Mating-part clearance by material: PLA 0.2 mm, PETG 0.3 mm, ABS/ASA 0.4 mm [3dpd]. Press fits about half of that.
- Nut traps: across-flats + 0.2 mm, depth = nut thickness + 0.2 mm.
- Walls in whole multiples of the extrusion width (nozzle x 1.125 = 0.45 mm for a 0.4 nozzle), no fractional perimeters [3dpd]. At least 1.2 mm, and at least 2 mm structural. Shelves at least 2x wall thickness [3dpd]. Avoid unsupported features taller than 8x their width.
- Snap-fits: PETG best, ABS/ASA good, PLA fragile. Living hinges: PETG only (0.4 mm thick). Threads: printed only for M4 and up; prefer heat-set inserts [3dpd].
- Boolean overlap (fudge) of 0.01 mm so faces don't coincide [3dpd].

## 7. Build volume and orientation
- X2D: 256 x 256 x 260 mm with one nozzle (extruder 1; the profile allows 261); 235.5 x 256 x 256 mm when both nozzles are used. Assert this in the script (including brims and ears) and fail loudly if the part won't fit.
- If a part doesn't fit, change the design (shorten it or split it with a strong joint). Don't rely on tilting it in the slicer.
- Model in print orientation (Z=0 = bed) [3dpd]. Put the largest flat face on the bed.

## 8. Explain support and strength features (every reply)
- For every support or strength feature added or changed in a model, explain in the reply what it is, where it is, why it was added, and which force it handles. That covers fillets, gussets, ribs, thickened sections, tapers, 45 deg chamfers for overhangs, designed-in supports, split lines, joints and fasteners.
- Give the forces as a simple hand calculation (and, for load-bearing parts, also run a linear FEA with tetgen + scikit-fem + pyamg: bolted faces fixed, load x 4, plot tension ACROSS the layers):
  - the load (weight x 4 for vehicle vibration, or the stated load) and the lever arm;
  - the moment or force at the critical section;
  - the stress (bending stress = M / (b*h^2/6), tension or shear = F / A);
  - the safety factor against the material's interlayer or in-layer strength.
- Present it as a short table: feature | purpose | load case | stress | safety factor.
- If a feature is there for printability rather than strength (designed-in supports, 45 deg chamfers, split lines), say so plainly, and say how to remove or hide it.

## 9. Material defaults (vehicle or outdoor use; change for your conditions)
- ASA by default: heat in a parked vehicle, UV, vibration. PETG creeps under sustained load and heat. Avoid PLA for anything structural.
- Suggested settings: 6 walls, 5 top/bottom layers, 40% gyroid (100% rectilinear for compression spacers), enclosure on, low part cooling, textured PEI plate.
- Plastic clamped by bolts creeps, so recommend rechecking torque after the first trips. No threadlocker on ABS/ASA/PC.

## 10. Bambu 3MF export (settings baked in)
- Deliver a Bambu Studio project .3mf alongside the STL, built from Bambu's official profiles (public repo bambulab/BambuStudio, resources/profiles/BBL, sparse-cloned read-only):
  - Resolve the inherits chains for the printer ('Bambu Lab X2D 0.4 nozzle'), the process ('0.20mm Standard @BBL X2D') and the filament ('Bambu ASA @BBL X2D 0.4 nozzle').
  - Apply the overrides and list them in different_settings_to_system.
  - Set filament_map to extruder 1 (full bed) and curr_bed_type.
- Generate it with a small script of your own that writes: [Content_Types].xml, _rels/.rels, 3D/3dmodel.model (Application = BambuStudio-<version>, Title = part name + version), Metadata/model_settings.config (object name, plate 1), Metadata/project_settings.config (JSON).
- Checks: the mesh is watertight, every XML parses, it fits the extruder's printable area, and the names match the version.
- Bambu Studio can't run in the cloud workspace, so say the 3MF hasn't been opened in Bambu Studio yet, and include the settings list as a fallback.
- If the user has a saved Bambu project, build from it as a template: keep their printer and filament settings untouched and override only the process keys (building presets from scratch can cause a 'Customized Preset' dialog).
- File names: part_vN.M_draft_<MATERIAL>.3mf and part_vN.M_final_<MATERIAL>.3mf, plus a package zip with everything.

## 11. Script header (every part script) [3dpd]
- DESCRIPTION:
  - What the part is, and where it mounts and what it touches (with product names/SKUs).
  - The loads it carries.
  - Design decisions, including the orientation reasoning.
  - A terminology map from the user's words to parameter names.
  - Common modifications and their limits.
  - Overall size, and the use-vs-print mapping.
- VERSION constant and a version history: one line per version saying what changed.
- PRINT SETTINGS: material, layer height, walls, infill, supports (target: none), orientation, brim/ears, notes.
- PARAMETERS at the top. No magic numbers [3dpd].

## 12. Verification gate
- Every exported mesh: watertight with zero non-manifold edges after an STL round trip. Simplify booleans (~0.005 mm) to drop sliver edges. Avoid vertices landing exactly on another body's face (extend sloped faces past the surface they meet) and rotate coaxial circles by half a facet so facets don't coincide.
- Cross-section renders through every joint (both sides) to confirm the fillets, chamfers and symmetry before export. Compare against the previous version's feature list so nothing is dropped.
- Simulate the print order mentally for supports and tall features: what is under each feature on its first layer, and can the nozzle knock it over?
- Bounding box within the bed (including ears), asserts pass, and layer-stress numbers printed.
- Slice the first layers (z = 0.1 / 0.3 / 0.6) to confirm the chamfer, ears and labels.
- Trace every acceptance criterion to a check. List anything that only a test print can confirm, such as fit on real hardware.

## 13. Versioning, file names, deliverables (always)
- Every output file name carries the version: part_vN.stl, part_vN_no_ears.stl, part_vN.3mf, part_vN_drawing.pdf/png, part_vN_preview.png. Bump N on every geometry change. Scripts keep a fixed name and carry VERSION inside.
- Write part_vN_MANIFEST.txt listing every file with its size and a short SHA-256, plus a name check: every output carries the tag, the script VERSION matches, and the 3MF object/title name matches. Report any mismatch.
- In the reply, list the exact file names delivered, the orientation, the load paths that cross the layers with their safety factors, and the rules applied or skipped.
- Include a dimensioned drawing (PDF/PNG) for anything mounted.
- Hardware list with lengths, and product links (to the retailer you prefer).