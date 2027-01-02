# Changelog

All notable changes to Kanekata. Versions follow [Semantic Versioning](https://semver.org/).

## [1.6.1-beta] – 2027-01-02

### Added
- **Rounded corners say what they are.** Click the round part of a corner or fillet with *Round* and it reads *Rounded corner R 8.01*, measured on the round part only. Works on scans and on CAD-made files.

### Fixed
- **A rounded corner could be read as a hole or boss of the wrong size.** The flat sides beside it were fitted with it: an R8 corner came out as an 18 to 25 mm boss.
- **Auto align left some CAD-made files turned by a degree or two.** A side made of only a few large triangles was not seen, so nothing squared the part up.
- **A flat-face pick on a curved wall** was accepted as flat and could tilt the part. It is now refused, with a hint to pick it as a round feature.
- **Picking the edge of a hole** near other edges could fit their outline instead (8.33 mm beside an 8.00 mm hole). Edges that are not round are left out.
- A click on a hole that is already in the list now always gives the size shown in the list.

## [1.6.0-beta] – 2026-12-28

### Changed
- **A cleaner window.** One orange button at a time shows the natural next step; headings and thin lines replace the boxes; long explanations moved behind a small "?". Every button keeps its place and name.
- **Holes and bosses are set out as a table:** measured size, length, the size that will be used and the fit. Rough fits wait behind a line that says how many there are.
- **The strip along the bottom** is laid out like a drawing's title block: part, step, view quality, CAD program and triangles. Click *not connected* to get to the add-in settings.
- **Holes and bosses that are not round say so:** the list shows the widest and narrowest diameter (*not round: 30.07 x 28.52*) instead of one size, starts from the measured size, and asks before it adds an oval as a round hole or boss.

### Fixed
- **Hole and boss sizes on scans** were pulled by grooves, lips and other surfaces beside the clean part: on a carburettor scan a 34.8 mm spigot read 34.4. The size now comes from the clean straight run.
- **Smart grow also selected loose specks** elsewhere on a scan that had not been cleaned, so *Fit primitive* gave a meaningless size: a 30 mm bore came out as 130.8 mm. Only the clicked surface is selected now.
- **Fit primitive no longer shows a size that means nothing.** When the selection has spread past the round wall you clicked, only that wall is fitted; when no shape comes near, it says so and makes nothing. A bore that is not round shows both diameters, and asks before it is added as a round one.
- **Clicking one side of an oval bore** could report half of it as a round hole (28.0 or 30.5 mm for a 30.1 x 28.5 bore). The whole wall is read now.
- **Sketch on face follows rounded lugs.** The outline of a cast or machined face on a scan is now fitted as a whole: on a water pump's gasket face the round lugs came out as sharp corners, up to 14.8 mm off; it now follows the edge within 0.4 mm and every joint is closed.
- **FreeCAD: outlines with inward arcs** were folded up, so the extrude gave no solid or the wrong one.
- **Whole plane** takes all of a big machined face that bows slightly. A 250 mm gasket face with 0.2 mm of bow lost its ends.
- The orange highlight of a selected inside wall no longer shows through onto the outside of a thin part.
- A spigot beside a housing could be missing from the list, or be shown much longer than it is.

## [1.5.0-beta] – 2026-12-27

### Added
- **FreeCAD live link** (FreeCAD 1.0 and newer, Windows and Linux). A FreeCAD add-on builds what Kanekata pushes in the open document: constrained sketches, extrusions, revolves and lofts, holes drilled into the solid (counterbore and drill point included), fillets and chamfers, datum planes, axes and points, B-spline surfaces, the scan mesh and preview ghosts. *Compare with FreeCAD* pulls FreeCAD's solids back for the deviation map. Each push is one Undo step. The add-on loads with FreeCAD (tested with 1.0.2 and 26.3) and puts *Kanekata link status* and *Reconnect to Kanekata* in the Tools menu.
- **Choose the CAD program** in the status bar (Fusion or FreeCAD). Buttons and messages name the chosen program, and Kanekata switches to whichever one connects when the chosen one is not running. Both can be connected at once.
- **Settings > CAD connections** shows which CAD programs are found and installs or updates their add-ins. The Windows installer ticks the Fusion and FreeCAD add-ins only when the program is on the computer, and the uninstaller removes both.

### Changed
- **Huge scans show at once:** a scan of over 1.5 million triangles opens with a rough view in a few seconds (an 8-million-triangle STL: about 6 s instead of about 30 s) and is refined to the chosen view quality straight after; the view can be turned meanwhile.
- **Changing the view quality keeps your work:** sketches, surfaces and planes stay, the alignment is kept and repair steps are re-run on the new view (it used to apply only to the next scan).
- **View quality is in the status bar** (the View box at the bottom of the window), so a big scan can be switched between a light view and full detail without opening Settings. Every start opens at Balanced: a full-resolution view left on from last time made a 400 MB scan take minutes to open.

### Fixed
- **Windows: ordinary hints were shown as a "something went wrong" window.** About 20 common clicks (*Kane Clean* on a clean scan, *STEP file* with nothing to export yet, *Fit primitive* with nothing painted...) opened the error report instead of saying what to do first. They are now one plain line at the top, as intended.
- **Push all sketches** sent sketches that were already there a second time, leaving two bodies on top of each other. It now sends only what is new, and pushing the same sketch twice asks first.
- A **Push to Fusion** (or FreeCAD) button appears at the bottom of every step when there is something new to send. Before, holes added to the list were said to go "on Send" with no such button in sight.
- **Hole and boss sizes:** a hole measuring 6.50 mm was sent as 6.4, the nearest size on the list, and a 50.5 mm one as 51. Half millimetres now count as sizes and the closest one wins, so a good measurement is never rounded to a worse one.
- **Fusion: some holes came in as plain extruded cuts** instead of editable Hole features, when the first drilling direction led out of the part. The add-in now tries the other direction, and says so if Fusion still refuses.
- **2D Measure (flatbed scans and photos)** measured outlines a few pixels too small on clean images, about 0.4 mm on a 40 mm circle at 300 dpi: the automatic threshold sat at the dark side of the edge instead of halfway.
- **Extruding an outline with gaps:** Kanekata now says how many pieces are open and will be left out, before and after the push. In Fusion, an outline that is not closed at all was dropped without a word.
- Leaving *Prepare* with an unanswered **Auto align** proposal threw it away silently. Kanekata now asks for Accept or Discard first.
- The **sample bracket** had over a thousand small gaps, so a first cut came out in pieces. It is now a whole scan that cuts into one clean outline.
- **Fusion link:** one surface that cannot be built no longer stops the others, the preview goes away when Kanekata closes, and Kanekata says when Fusion is still running an older add-in and needs a restart.
- **Cuts through CAD files:** a round with a flat (a D-shaft) came back as a full circle; a box with one side missing could come back as one arc; round corners on an open cut were split into several arcs; and a plane lying on the face of one part of an assembly left out the other parts.
- **Fillets next to a very short edge** could run past the end of that edge.
- **Long shallow curves** (a panel edge with a radius bigger than the part) were drawn as straight lines. They are now arcs, on scans too.
- **Linux: Kanekata crashed at start on Ubuntu 20.04** and could do so on other distributions: only one of two keyboard libraries that must be the same version was in the AppImage. It now uses the system's pair, or its own where there is none.
- **Sketch on face accepted gently curved areas** (a helmet shell, a domed panel) as flat and drew an outline up to 2 mm off the part. It now refuses them and says how far the area bows. Scanner grain and the slight bow of a printed face still count as flat, and a selection that runs from a flat face into a curve keeps only the flat part.
- **Cuts through assemblies** (circuit boards, parts that touch or share edges) were 0.3-1 mm off in places: where several parts meet, the lines of the cut were joined in the wrong order. Each part now gives its own outline.
- **Open cuts** (a hole in the scan, a part with a missing face): design intent pulled the two loose ends together and could draw a line or an arc across the gap. The gap now stays open, and cuts through incomplete scans follow the scan more closely.
- **Sketch on face on CAD exports** was up to 0.85 mm off: the outline was fitted with the scan tolerance, so a straight edge ran into a corner round and one arc stood in for it. An exact face (flat to the last digit) is now fitted through its own vertices; a round met at an angle (an ellipse) becomes a chain of arcs that stays on it. All faces of a 164-triangle test part now sketch within 0.01 mm.
- **Smart grow with Whole plane on CAD exports** crept over the steps of a tessellated fillet next to a flat face (a "flat" face read 0.3 mm off). It now takes exactly the triangles on the clicked face's plane.
- **Cut + fit sketch on CAD exports** could return one circle 5-16 mm off the part: the uneven point spacing of a clean cut read as scanner noise and raised the tolerance. Clean cuts are now fitted tightly (within 0.025 mm on the test part); scans are unchanged.
- **Smart grow / paint highlights** disappeared when the view was turned to the other side of an open scan (a panel) and came back only at the old angle. Highlights now show from every side.
- Linux: the guided tour and the Model page hint no longer mention Fusion.
- **Fit primitive on CAD holes** read about 1 % small (r 3.27 for a D6.6 hole) when the hole had few, large triangles: the fit used points on the flat facets, which lie inside the round. It now fits the vertices, which lie on it, and gives the exact size.
- **Auto align on CAD exports** showed a cylinder datum RMS of up to 0.025 mm on coarse holes. That was the facet sag of the mesh, not an error of the datum; the RMS shown is now the vertices' own (0.000 on a CAD export).
- **Cut + fit sketch on coarse CAD meshes** reported up to 0.30 mm deviation for a circle that passes exactly through every vertex. Exact cuts are now measured at their vertices.
- **Exact circle sizes were rounded** to a nearby standard size (D10.4 became D10.5) when two equal circles were found. On a CAD export a size is now snapped only when the points stay within the exact tolerance; scans are unchanged.
- **A hole cut at an angle** (an ellipse) or a cone cut along its side came out as a run of short straight lines. It is now a chain of arcs through the vertices.
- **Small fillets** (pad corners a few hundredths of a millimetre round) came out as straight lines because they are smaller than the sketch tolerance; they are now arcs.
- **CAD exports with touching bodies** (circuit boards and assemblies) could show several millimetres of deviation on a cut that was fitted correctly: where two bodies share an edge, the cut runs out along it and back. These zero-width spurs are now left out, and open cuts through such files are fitted through their vertices instead of with the scan tolerance.
- On an exact fit, design intent could move a corner up to 0.1 mm where two nearly parallel lines meet; corners now move only within the exact tolerance.
- **The part looked cut in half** (or a scan's bottom face showed as orange scraps) on going from Repair to Model: Section view stayed on from earlier and clipped the part at XY 0. The Model page now always opens with Section view off, and a live cut at a plane lying on a face is shown a little inside the part.
- **Cut + fit sketch at a plane lying on a face of a CAD export** (XY at 0 on a part aligned to its base) cut 0.6 mm inside the part, which misses the rounds along the face's edges. It now gives that face's exact outline. A plane set a little off the face (0.3 mm, say) is a real cut, as set.
- **Sketch on face after Smart grow ran onto the rounds** (Whole plane off) read the selection as a 0.24 mm RMS "flat" face and fitted it up to 0.63 mm off. On a CAD export it now takes the exact flat face inside the selection.
- **Sketch on face dropped small holes** in a large CAD face (any hole under 3 % of the outline's length, e.g. D4 holes in a 120 mm plate). On an exact face every hole is kept; scans still drop edge scraps.
- **Round corners on scans came out too big** (an R6 corner read R6.1-6.4, the sketch 0.2 mm off on a scan with 0.01 mm grain): a straight side ran on into each round, the symmetry step and the corner rebuild moved the arc ends. Corners are now fitted as side - round - side and read their true radius; the reported deviation follows the scan's grain.
- **A slot on a scan** could sit 0.1 mm off its points (its centre came from the box of the points); it is now fitted to all of them.
- **Thin-wall scans (helmets, covers) got a 2.5 mm sketch tolerance:** the grain was measured across both sides of the wall. The grain is now read from one side only (a 2 mm shell with 0.02 mm grain: tolerance 0.2 mm, cut within 0.19 mm instead of 2.2 mm).
- **Big scans were sketched as CAD:** on a large part a little grain passed for an exact mesh, and a cut came back as hundreds of pieces. Only an exact mesh is fitted as one now.
- **Small holes and features on rough scans** could come out as one circle or two lines 1-3 mm off (the curve of a small round read as noise and loosened the fit). Every profile is now checked against its points and refitted when it does not follow them; a slot, a profile with a side across two part rounds and a chamfer are told apart correctly.
- **Design intent** (squaring, equal radii, symmetry, slots) is now undone for a profile it would push past the sketch tolerance.
- **Smart grow on a CAD export** takes the clicked flat face without crossing onto the rounds beside it, with Whole plane off too.

## [1.4.3-beta] – 2026-12-26 (Linux only)

### Fixed
- **Linux: Kanekata did not start on some systems** ("no Qt platform plugin could be initialized"): the AppImage relied on an X11 library (libxcb-xkb) that not every distribution installs. It is now in the AppImage, with two more that minimal systems may lack. Nothing else changed since 1.4.2-beta, and the Windows version stays at 1.4.2-beta.

## [1.4.2-beta] – 2026-12-24

### Added
- **Linux version** (beta): one AppImage for x86-64 distributions with glibc 2.29 or newer (Ubuntu 20.04+, Debian 11+, Fedora 30+ and their relatives). Download, make it executable, run. Autodesk Fusion does not run on Linux, so there is no live link: Kanekata runs standalone and *Export STEP* takes the result to FreeCAD, Onshape or another CAD program. Updates replace the AppImage in place.

### Fixed
- **3MF files did not open** in the Windows build: the 3MF reader needed a library that is not bundled. Kanekata now reads 3MF itself, including multi-object projects from Bambu Studio, PrusaSlicer and Orca Slicer, object transforms, and files saved in inches or other units.
- **Fillet / chamfer gauge** could fail with a technical message when the section ended right at the clicked spot.
- Errors inside the maths libraries were shown as hints instead of with the error report, so they went unreported. They now open the report window.
- A batch run (`--no-gui`) to a folder that cannot be written now stops at once with a plain message instead of failing after the alignment.
- Kanekata keeps working when the user profile cannot be written (settings and autosave go to a temporary folder).
- **Damaged files** (a cut-off download, a broken export) of every type now give one plain message saying the file is damaged or incomplete, instead of a crash report or a technical error. A missing or empty file, and a glTF whose separate .bin file is missing, are named as such.
- **Open session** on a file that is not a session (or a damaged one) now says so instead of showing a crash report.
- **Point clouds with a decimal comma** (`12,5;3,25;8,0` or `12,5 3,25 8,0`, as European scanner software writes them) were read as wrong points. The format is now detected.
- **Compare with CAD** could not open 3MF files.
- **Very large scans:** before opening a scan that may not fit in the free memory, Kanekata now says how much it needs and lets you close other programs first (Linux used to stop the program without a word).
- **Side panel cut off on the right** on some displays: it was sized for the first page only. It now fits the widest page.
- A damaged settings file, recent-files list or autosave note no longer stops the start-up.
- Batch runs: a wrong `--frame`, `--angle`, `--ransac-thresh` or output file type is reported at once in plain words.
- Linux: controls that only work with the Fusion link are hidden, and the Model tools say where their results go (STEP file, SVG).
- **Big sketches froze the window:** every loop of a section sketch was drawn on its own, so a plate with hundreds of holes took seconds per redraw and a large grainy part could hang for many minutes. Sketches now draw as one, and the sketch tolerance grows with the grain of a very rough scan.
- **Undo clean-up after opening a session** brought back the scan that was open before it.
- **Ctrl+Z and clean-ups:** a View quality change is now undone in its turn, clean-ups stay reachable after long edit histories, and Ctrl+Y redoes an undone clean-up.
- **Point clouds with stray points** (reflections, background, turntable) were stretched over metres of empty space. Stray points are now dropped before the surface is made, and the surface detail follows the point spacing.
- **Bent tubes, rings and handles** were listed as straight bosses (with a thread suggested). A bend in the centre line now rules them out.
- **Memory spike on CAD exports** with large fans of thin triangles (end caps): the shading could take hundreds of MB to several GB. It is now worked out in small batches and stays under about 200 MB.
- **Scan quality read too rough** on some files (an inside-out scan, some STLs): it was measured on the simplified working copy. It is now measured on the scan itself.
- A scan far from the origin now gets a note that an STL loses precision there.
- **Very small parts** (under 20 mm across): holes were missed and the sketch tolerance was far too coarse for the part, because several limits were fixed in millimetres. Holes are now searched on a copy scaled to 100 mm, the scan quality and sketch tolerance are judged relative to the part's size, and small sizes are no longer rounded up to D0.2.

### Changed
- Point clouds open several times faster: the normals are turned with a spanning tree over the point graph (a 30,000-point cloud went from about 55 s to 3 s).
- Merge another scan lines up about a third faster (only the most promising starting poses get the full check).
- Auto align on a part with no flat faces (symmetry plane) is about three times faster.

## [1.4.1-beta] – 2026-12-18

### Added
- **More file types.** GLB / glTF from phone and photogrammetry scanning apps (read as metres, the glTF unit, so no question is asked), OFF, and point clouds: ASC, XYZ, PTS and TXT text files and PLY files with points only. A point cloud is turned into a closed surface when it opens. Opening, drag and drop, Merge another scan and Compare with CAD all take the new types; 3MF now works in Merge and Compare too.

### Fixed
- **Undo (Ctrl+Z) did not undo a lasso cut** or any other clean-up (crop, cut plane, loose bits, Kane Clean, scale correction, merge); only the *Undo clean-up* button did. Ctrl+Z now steps back through clean-ups in order with other edits.
- **CAD exports looked low quality:** big flat facets were shaded with normals bent by small steep facets at their corners. Flat faces now shade flat; scans look as before.
- **Clicking a face of a CAD export picked the wrong thing:** a side of a board could pick its top or bottom, or a spread of facets round it. Flat faces of a CAD export are now picked exactly.
- **A small flat face came out tilted** (13.5° on a reported part) when used for alignment: its plane was fitted over the sloping faces round it. A CAD export's flat face now gives its exact plane, however few facets it has.

## [1.4.0-beta] – 2026-12-14

### Added
- **Thread sizes for holes and bosses.** Pick a hole or boss in the list and choose what it is: the measured size, the nearest standard size, a thread or an ISO 273 clearance hole. A bore right on a tap drill is marked, for example *M6 x 1 tapped?*. A tapped hole goes to Fusion at the tap-drill size with a cosmetic Thread (M6x1 6H) on its wall. Metric coarse and common fine threads; UNC / UNF in inch mode. Nothing is rounded without it showing in the list.
- **3D print clearance** for holes and bosses: added to plain hole diameters and taken off bosses (threads keep their size), so printed replacement parts fit first time.
- **Correct scale…** (Prepare, clean-up): type what Kanekata measures and what the caliper reads; the scan is scaled about the design origin, so the alignment is kept. Undo clean-up brings it back.
- **Fillet / chamfer size** (Measure menu): click a rounded or bevelled edge to read its radius or legs, the standard size and the fit RMS.
- **Patch-over brush** (Repair, hand tools): rebuilds the surface under the brush from the scan around it, for glue blobs, cracks, dents, stickers and scanning markers. Only the brushed surface is touched.
- **Automatic line-up when merging two scans.** The second scan is lined up by shape alone, with **Try next fit (N)** and **Pick 3 points** if it guessed wrong. Merges can now be undone with Undo clean-up.
- **Scan quality** shown when a scan opens (clean mesh, fine, normal or rough, with the measured grain and point spacing). The sketch tolerance follows it unless you set your own.
- Japanese README on GitHub.

### Changed
- *Merge another scan…* is also on the Prepare step's clean-up box, next to *Correct scale…*.
- *Open* also opens a session (.kanekata) picked or dropped on the window.

### Fixed (found by the new random-click and real-scan tests)
- Holes and bosses found on one part stayed in the list after opening a session or another part, and every redraw of the view then failed. The list now clears whenever the part changes (new scan, session, clean-up, merge, scale).
- Picking the wrong kind of file showed a programmer's error: a scan in *Open session*, a session or STEP file in *Merge another scan* or *Compare with CAD*. Each now says plainly what the file is and where to open it.

### Testing
- Every release now also runs: thousands of random clicks through the whole window (any button, menu, setting or click on the part, in any order); 23 real scans from 4 thousand to 2.3 million triangles through the full workflow; 14 awkward files (point clouds, inch parts, parts far from the origin, Japanese and Arabic file names, damaged STLs, inside-out meshes, hundreds of loose pieces).

## [1.3.1-beta] – 2026-12-11

### Fixed (found by the new accuracy tests)
- A bore split by a cross hole, or running through a plate and a boss, was listed twice; it is one hole now.
- The curved end of a rim or slot was offered as a part-round "hole".
- Section sketches on grainy scans: a round bore came back as arcs and lines, and square corners got short stub lines. Now a circle and sharp corners.
- Auto align could put a plate's top face on the floor (the plate then sat below it) when the middle of its underside was a bore.
- Small holes on rough scans were rejected as "too rough", and a bore could go missing after Kane Clean.
- Hole and boss axes within 1 degree of X, Y or Z go to Fusion exactly square (a scan reads them a few tenths off).
- Clicking a face for a sketch plane on a grainy scan, on a low curved wall, or on the narrow edge of a thin sheet could give a tilted plane.
- Smoothing of very noisy scans (and Kane Clean's smoothing) could push corners and edges out by up to 1 mm; it is now capped.

### Added (tests)
- Accuracy bank: 16 test parts with known geometry at three noise levels, scored for holes, bosses, sections, clicked planes, Auto align and Kane Clean (tests/accuracy_bank.py, tests/accuracy_report.py, tests/test_accuracy.py).
- A stand-in for Fusion that runs the add-in's own sketch and Hole code and checks the result against the true geometry (tests/fake_adsk.py, tests/test_fusion_fake.py).

## [1.3.0-beta] – 2026-12-09

A clearer workflow, one-click scan clean-up, and holes that arrive in Fusion as real Hole features.

### Added
- **Kane Clean** (Step 1, Prepare): every scan is checked as it opens for floating dust, duplicate vertices, zero-area and non-manifold faces, mixed-up or inside-out face directions, pinholes, scanner grain and a turntable slab. One click fixes what was found. Real holes, bores and open undersides are never filled, and light smoothing keeps the part to size. It works on the full-resolution scan and Undo clean-up brings the scan back.
- **Clean-up tools** next to Crop box: **Lasso delete** (L, draw round what to delete; Shift keeps only what you drew round; cuts straight through, or the front side only), **Remove loose bits** (pieces under a set share of the main part) and **Cut plane** (choose the side to remove, slide the plane into place, Cut). The alignment is kept and every clean-up can be undone.
- **Simple / Advanced view** (switch at the top right). Simple keeps the main tools on each step; Advanced shows every tool and setting. The choice is remembered.
- **Holes as Fusion Hole features:** holes and bosses found on the part go to Fusion as native Hole features (simple or counterbore, through or blind, drill tip) placed on sketch points, with the drilling direction checked. Falls back to an extruded cut if Fusion refuses a hole.
- **Parametric sketches:** sketches pushed to Fusion carry named, rounded dimensions (diameters, radii, lengths, positions), equal sizes are dimensioned once, sketches sit on offset construction planes, and revolve angles are named. Change a value in Fusion's Parameters and the model rebuilds.
- **Holes on the part:** Find holes and bosses highlights them all (holes blue, bosses orange); clicking one in the list flies the view to it and shows its axis and size; the part turns see-through so a bore inside it is still visible.
- **Smart grow control:** a strength slider (tighter or wider) and a "whole plane" option that takes every face lying in the clicked plane.
- **Mesh colour and opacity:** pick the mesh colour (light grey by default) and set how see-through it is with the slider on the side of the view, on every step.
- **Opening from Fusion:** a small window shows straight away while the mesh opens in Kanekata.
- **Compare with Fusion** button at the top of Check & Export.
- **Start screen:** open a scan, drop one on the window, try a bundled sample, or pick a recent scan.
- **STL / OBJ units:** these files carry no units, so Kanekata guesses (mm, inch or metre) from the size and asks once; the answer can be remembered in Settings.
- **Model tool tiles:** Section, Smart grow, Paint, Holes and STEP file as one-click tiles at the top of the Model step (Surface, Loft and Intent in Advanced).
- **Drag and drop** a scan onto the main window to open it.

### Changed
- **Hole finding on noisy scans** is much more reliable (all six holes on the bracket sample, before only three).
- **Auto align** turns the part over when needed so it stands on the floor instead of hanging below it.
- **Kane Clean smoothing** is lighter and no longer hides holes; the part keeps its size.
- **Friendlier Fusion messages:** sending holes to a design with no solid yet adds the hole sketches with one plain note instead of error boxes; a cut that has nothing to cut says why.
- **Fusion link:** opening Kanekata again from Fusion now always links to the newest window, and a second window no longer offers to "restore" the first one's work.
- **Steps renamed and reordered:** 1 Prepare → 2 Repair (optional) → 3 Model → 4 Check & Export. Back, Next and Ctrl+1 to Ctrl+4 follow the new order. Send to Fusion is at the bottom of every step.
- **Deviation in Repair:** "Show deviation from the raw scan" is now under Apply this step as well, and turns on by itself after Flatten / round to fit.
- **View quality** changes apply to the open scan straight away (before, only to the next scan opened).
- **Auto align on organic parts:** when a part has no flat faces, Auto align now aligns it on its symmetry plane by itself.
- Hole and boss finding now also works on CAD exports (STL from a CAD program), and on large CAD-like scans both methods are combined.

### Fixed
- Hole and boss reading: a tilted, partly scanned boss gave a wrong reading; a carburettor scan gave nonsense large bosses and missed most cylinders; the four corners of a rectangle were read as one big hole; meshes with inward-facing normals showed holes as bosses and bosses as holes; pressing Add twice added a hole twice.
- Send to Fusion asked to align first on a part that was already aligned and unchanged.
- Holes were not cut through sketches pushed to Fusion when the sketch was a hair off its plane.
- The chosen mesh colour was replaced by amber or green on the Repair step after a repair.
- Number boxes could clip their value (the loft "Sections" count, the loose-bit size and others): the arrow buttons' space was reserved twice.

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
