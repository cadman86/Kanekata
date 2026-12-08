# Changelog

All notable changes to Kanekata. Versions follow [Semantic Versioning](https://semver.org/).

## [1.2.0-beta] – 2026-12-08

Speed and polish for very large scans.

### Added
- **Sketch on face** (Step 4 → 3D primitives, next to Fit primitive): Smart grow a flat face, click it, and its outline becomes a fitted sketch on the face's plane. Each straight edge is put on the wall beside it (the true sharp edge, not the ragged edge of the selection), holes become circles measured from their wall, rounded corners become arcs and rounded-end shapes become arcs joined by straight lines. Bits of the face the selection missed are taken in and noise "holes" are dropped. If the selection runs over curves, the largest flat face in it is used.
- **Fusion deviation for surfaces:** Fusion → Sync Fusion deviation now compares visible surface bodies too (trimmed or not), not only solids. Areas no surface covers, and anything past a trimmed edge, stay grey. The add-in must be reloaded once (or Fusion restarted) after updating.

### Changed
- **History panel** (toolbar button or Ctrl+Shift+H): every alignment feature, repair step, sketch, fitted feature and surface in the order you made them. Click to go to it, double-click to edit (surfaces open in push/pull), Delete or Remove to take it out. Removing a repair step in the middle re-runs the steps after it. Undo brings anything back.
- **Much faster on big scans.** On an 8-million-triangle scan: Auto align went from about 50 s to under 8 s, Find holes and bosses from about 40 s to under 6 s, a new push/pull surface from about 7 s to 3 s. Opening a big file is quicker and far lighter on memory (vertex welding rewritten).
- **CAD-style view axis.** The orientation marker in the corner is now a thin X / Y / Z triad like other CAD programs, in place of the round-tipped one.
- Picking data for a repaired mesh is prepared in the background right after the step, so the first click on it answers at once.
- Saving or sending measures the deviation from the raw scan in the background: the window no longer pauses before the progress bar appears.
- Closing the window with unsaved work asks whether to save it as a session first.
- File dialogs open in the folder used last.

### Fixed
- CAD exports (a box, a faceted cylinder) were taken for very noisy scans and shown as a smoothed, misshapen copy. They now open exactly as they are.
- Sharp edges were shaded soft, so a box looked like a pillow. Edges sharper than about 35° stay crisp; scans still shade smoothly.
- Push/pull surface crashed ("argmax of an empty sequence") on a face made of a few big triangles; Fit primitive, Surface painted area and Sketch on face refused them. A selection like that is now cut into smaller triangles for the fit.
- The highlight of a selected face floated millimetres above a CAD face with big triangles.
- Send to Fusion left the list of surfaces sent out of the report when repair steps were sent too.
- Surfaces stay editable after reopening a session (their control nets and scan points are saved with it).
- STEP export: each surface gets its own representation, so more CAD programs read the file.

## [1.1.0-beta] – 2026-12-08

First feature update of the beta.

### Added
- **Push/pull surface:** one editable bicubic B-spline over a painted area. Drag control points in and out (with adjustable influence), push or pull by a set step with `]` / `[`, smooth, refit, undo, and extend it past the painted edge to trim in Fusion. A live heatmap on the surface shows the scan within tolerance (green), in front (red) or behind (blue), with RMS, max and % within tolerance.
- **Surface section** in Step 4 brings Auto-surface, Push/pull and the surface list together; any listed surface can be edited again. **Edge slider** per edge or all edges: extend outwards or trim inwards by a distance, edges stay parallel to the originals and to the painted area's plane, non-destructive with Reset.
- **GD&T checks** (Measure → GD&T checks): flatness, cylindricity, parallelism, perpendicularity, angularity and coaxiality against a datum, each with a robust value (outer 0.5 % of scan points ignored) and the strict all-points value; copy or save a GD&T report.
- **Wall-thickness map** (Measure → Wall thickness map): colours the part from red (at or below your limit) through yellow to green, with minimum and median thickness and the thin-wall area.
- **2D Measure** (Measure → 2D Measure): flatbed scans or square-on photos (PNG, JPG, TIFF, BMP). Scale from the file's DPI or a two-point calibration, sub-pixel outline tracing, fitted lines, arcs, circles, slots and bolt circles, click-to-measure distances, export DXF or SVG at true scale, push to Fusion as a sketch.
- **STEP export** (Export page and Step 4): extruded sketches and fitted cylinders as exact solids (true cylindrical bores), fitted planes and surfaces as faces. Opens in any CAD program.
- Surfaces reach Fusion as exact surface bodies built straight from their control nets, in every Fusion document type (Part Design included). STEP is the fallback, then a loft.
- Fusion add-in loads in under 1 ms at startup (Autodesk App Store requirement) and, without the desktop app installed, offers the download instead of a path error.

- **View quality** setting (Settings → View quality): big scans keep more detail on screen. Auto picks 150k / 400k / 750k triangles from the computer's memory (was always 150k); Fast to Full resolution can be chosen. Saving, exporting and sending always use the full scan.

### Fixed
- *Send to Fusion* now includes surfaces not yet pushed (they were dropped), and they arrive in Fusion Part Design documents too (Fusion refused the STEP import there).
- Pushing to Fusion no longer piles up copies of the scan: the reference scan is a light 150k-triangle copy and replaces the previous one completely.
- Smart grow and Paint lost the selection on a scan with repair steps (Paint left a single blob, Surface painted area asked to paint again).
- Smoothing brush was too weak and recoloured the whole part; it now smooths only under the brush, 2-12 passes per dab by strength.
- Picking a hole or boss could fail silently after using a brush, leaving no axis options in the Picked feature box.
- Hole size slider in Repair could be hidden or squeezed to a narrow column.
- Smoothing brush appeared to smooth the whole part and to undo itself on release (a shading artefact).
- Auto-surface no longer produces runaway curves when the curve count is too high for the scan density.
- "Fusion: connected" shows in green, "not connected" in red.
- Painted and Smart-grown areas could be invisible on thin sheet-metal scans (drawn behind the surface).
- Push/pull control nets were irregular and the surface hid under the scan. The net is now an even grid square to the area's plane, the scan fades while you edit, and the fit is much tighter. Hold Shift while dragging for fine moves; dragging a point up on screen always moves it outwards.
- Extending surface edges no longer floods the surface with control points or curls the edge up or down.
- Fast Paint, marker and sculpt strokes left a dotted trail of blobs; strokes are continuous now.
- The view jumped out to the whole scene the first time an area was painted or a surface was made.
- Ctrl+Z did nothing while editing a surface when there was no other history.
- From Fusion, picking the mesh (or having it selected) opens Kanekata at once, and the window comes up in front of Fusion.
- Reopening an already aligned scan to add surfaces: Send to Fusion sends the new surfaces live instead of saying there is nothing to send, and no second copy of the scan is added in Fusion.
- Surface bodies in Fusion keep their Kanekata names; push/pull surfaces in the list show their area.
- Stitching joins only the surfaces sent together, and a stitch that cannot close no longer reports the surfaces as failed.
- Cut + fit sketch on a plane lying on a face of the scan (XY at 0 on a part aligned to the floor) sliced the face's noise into hundreds of lines and giant circles. The cut now goes just inside the material and the sketch is put back on the plane; arcs and circles bigger than the part become lines or are dropped.
- Wall-thickness map: stray triangles inside a noisy scan were read as walls (minimum 0.00 mm) and faces near an edge read too thin. They are stepped over now, and the headline value is the thinnest 1 % instead of one bad triangle.
- The Export page could open blank after scrolling down on step 4; every step page now opens at its top and is only as tall as its own content.
- The side panel stopped scrolling while the mouse was over a number box, a list or a slider; sliders (hole size, edges) no longer change by accident while scrolling.
- Editing an Auto-surface bent one end of it away from the scan (its uneven knot spacing was read as even).
- Surfaces reopened from a saved session lost their control net (could not be edited, sent exactly or exported to STEP). The net and the scan under it are saved now; older sessions take the scan under the surface for the heatmap.
- File dialogs opened in the program folder. They now open in the last folder used, else the scan's folder, else Documents\Kanekata.
- Opening another scan left the previous part's surfaces and holes listed and its undo history active.

## [1.0.0-beta] – 2026-12-07

First public release (beta).

### Licence
- Kanekata is **free closed-source software (freeware)**; see LICENSE.txt.
- Hole filling with curvature-following (bi-Laplacian) fairing is built in; only LGPL Qt modules ship, keeping the installer about 90 MB smaller.
- The program files are installed as compiled bytecode. Third-party licences are listed in THIRD_PARTY_NOTICES.txt and in *Help → License & Third-Party Notices*.

### Added
- **Side-by-side with Fusion:** *Align Mesh* no longer blocks Fusion. Kanekata opens at once (no OK click with a pre-selected mesh), Fusion stays usable, closing Kanekata cancels.
- The aligned scan replaces the raw mesh in Fusion as soon as you push something from an *Align Mesh* session.
- Surface patches fall back to a loft through the curve net when Fusion refuses the B-spline face; the curve sketch is hidden, nothing is left behind on failure, and the push message says why.
- Side panel sizes itself to the screen (high-DPI safe) and remembers its width; larger up/down and drop-down arrows.
- **Quick Extract** mode: three clicks set the datum, then straight to fitting primitives.
- **Crop box** in Step 1 for turntables, putty and clutter, with undo.
- **Slot and bolt-circle recognition** in sketches: obround slots rebuilt exactly with a standard width; bolt circles (3+ equal holes) snapped to a 0.5 mm BCD, centred on a concentric bore, sent to Fusion as a dimensioned construction circle.
- **Preview in Fusion**: a see-through ghost of the fitted primitive and current sketch, nothing in the timeline until you push.
- **Keyboard workflow**: B paint, G grow, P push, D deviation; H or ? shows a key list in the 3D view.
- **Report Bug / Export Diagnostics**: one zip with system details, logs, screenshot and session, and a pre-filled GitHub issue; also from error and crash-restore dialogs.
- **Update check** against GitHub Releases with an in-window banner, one-click download and install, skip-version and Settings options.
- **Startup checks**: x86-64 and Windows build, memory hint, OpenGL 3.2 probe with a clear driver message instead of a silent crash. Installer checks 64-bit Windows and 1.5 GB free space.
- **Help menu** with the offline Reference Guide, two sample scans in `samples/`.
- **Auto-surface:** organic areas become a bicubic B-spline surface patch in Fusion, with an RMS / max deviation readout.
- **Design intent across the whole part:**
  - 0/45/90° square-up;
  - coaxial grouping;
  - metric and imperial nominal sizes;
  - symmetry mirroring;
  - `scene_intent.json` export.
- **Fillet and chamfer detection**, pushed to Fusion as native features.
- **3D primitives:** paint or smart-grow an area and fit a plane, cylinder, cone or sphere, with nominal overrides and a see-through preview.
- **Live link with Fusion:**
  - push sketches, features, planes, blends and surfaces into the open design;
  - CAD-vs-scan deviation pulled back from the Fusion bodies;
  - the aligned scan placed automatically under live features.
- Multi-section loft, one-click holes and bosses, datum targets, region-locked fit for inspection.
- Session files as safe zip archives, autosave with crash recovery, settings, guided tour, view cube.

### Fixed
- Clicks made while a background job ran were dropped. They now run when the job ends.
- Scrolling the side panel no longer changes number boxes or drop-down lists.
- Painted areas are always visible on the scan, and the camera no longer jumps after a selection.
- Feature errors in Fusion are reported in Kanekata instead of blocking the live link with a message box.
- Items are marked as "in Fusion" only after Fusion confirms them.
- The desktop shortcut's file picker always opens in front.
