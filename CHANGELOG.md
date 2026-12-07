# Changelog

All notable changes to Kanekata. Versions follow [Semantic Versioning](https://semver.org/).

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
