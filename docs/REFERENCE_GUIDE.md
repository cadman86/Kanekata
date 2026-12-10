# Kanekata 1.2.0-beta – Reference Guide

This guide is organised by task. It is also inside the program: **Help → Reference Guide**
(works offline). For the Fusion add-in in detail see [FUSION_ADDIN.md](FUSION_ADDIN.md).

**Contents**
1. [How Kanekata works](#1-how-kanekata-works)
2. [Which tool should I use?](#2-which-tool-should-i-use)
3. [Feature reference](#3-feature-reference)
4. [Scan-type presets and tolerances](#4-scan-type-presets-and-tolerances)
5. [Keyboard and mouse](#5-keyboard-and-mouse)
6. [Troubleshooting and FAQ](#6-troubleshooting-and-faq)
7. [System requirements](#7-system-requirements)

---

## 1. How Kanekata works

**Four steps.** The tabs at the top are **1 Prepare → 2 Repair (optional) → 3 Model →
4 Check & Export**: clean and align the scan, repair it only if you need a closed mesh,
model the features into Fusion, then check your Fusion model against the scan and send or
save. You can jump between them at any time (Ctrl+1 … Ctrl+4). *Back*, *Next* and *Send
to Fusion* stay at the bottom of the panel on every step.

**Start screen.** Started without a scan, Kanekata opens on a start screen: drop a scan
on it (STL, PLY or OBJ), press **Open a scan…**, try one of the sample scans, or
double-click a recent scan. A scan can also be dropped onto the main window at any time.

**Units of STL and OBJ files.** These formats do not record a unit, so Kanekata asks which
one the file is in (millimetres, centimetres, metres or inches), shows the size the part
would have in each, and suggests the likeliest. Tick *Don't ask again* to always use that
unit; *Settings → STL / OBJ units* brings the question back. Scans sent from Fusion are
always in millimetres and are never asked about.

**Simple or Advanced view.** The switch at the top right sets how much is shown. *Simple*
(the default) keeps the main tools on each step: Kane Clean, lasso and cut plane, Auto
align and face / edge / corner picks, the repair types, holes, primitives, sketches,
Compare with Fusion and Send. *Advanced* adds scan-type presets, round and marker-plane
picks, symmetry and region sensitivity, repair hand tools, surfaces, loft, design intent,
the Inspect menu and every *Advanced ▸* setting. Kanekata remembers your choice; the keys
work in both. **Quick Extract** (toolbar) is a short cut:
click three faces or holes for the datum and go straight to fitting primitives.

**Two meshes.** A scan is loaded twice:
- a **working proxy** of at most 150,000 triangles, which is what you see, pick and paint
  on, so the view stays fast whatever the scan size;
- the **full-resolution mesh**, which is kept untouched. Alignment and every repair step
  are replayed on it when you save, export or *Send to Fusion*.

Very noisy scans are detected on load. Faces, holes and edges are then found on a lightly
smoothed copy (same triangles, Taubin smoothing); the scan itself is not changed.

**Live link with Fusion.** When the KanekataBridge add-in runs in Fusion, Kanekata
connects to it by itself over a local connection (`127.0.0.1`, random token). The status
bar shows *Fusion: connected*. Every *Push to Fusion now* button then adds the feature to
the open design straight away, and Fusion's bodies can be pulled back to colour the
CAD-vs-scan deviation. Before the first live feature, Kanekata places the aligned scan in
the design so features land on it.

**Sessions.** Ctrl+S saves everything as a `.kanekata` file (a zip of JSON and NumPy
arrays, no executable code). Older `.scantrue` sessions from the development builds still
open. Autosave runs every 3 minutes by default; after a crash Kanekata offers to restore.

---

## 2. Which tool should I use?

| What the scan shows | Kanekata tool (step) | Settings that matter | Becomes in Fusion |
|---|---|---|---|
| Large flat faces, flanges | **Auto align** (1), then **3D primitives → Smart grow + Fit primitive** (4) | Region sensitivity (crease angle) | Construction plane |
| Bolt holes, bores, bosses | **Find holes and bosses** (4), or Smart grow + Fit | *Std* snaps to standard metric diameters | Circle sketch + extrude (cut for holes, new body for bosses) |
| Holes on a pitch circle, slots | **Cut + fit sketch** (4) through them | Sketch tolerance | Sketch with a dimensioned bolt circle / exact slot, constraints applied |
| Cones, countersinks, spheres, domes | Smart grow + **Fit primitive** (4) | Nominal cone angle / diameter override | Half-section sketch + revolve |
| Sharp edges and corners for the datum | **Pick → Edge / Corner** (1) | – | Datum (construction axis / point with references) |
| Profiles, cross-sections | **Cut + fit sketch** (4), *Send as an extrude*, revolve axis or **Cut sections + loft** | Sketch tolerance (0.2 mm default) | Sketch + extrude / revolve / loft |
| Rounded or bevelled edges | **Find fillets + chamfers** (4) | Nominal sizes (metric / imperial / off) | Native Fillet / Chamfer features |
| Organic, compound curves | **Auto-surface → Surface painted area** (4) | Stitch patches | B-spline surface body |
| Warped or worn reference faces | **Marker plane** (1), *Touching* fit, or datum targets | Fit: best fit / touching | Datum plane |
| Symmetric organic parts | **Auto symmetry** (1, *More*) | – | Mirror plane at X = 0 |
| Half a part scanned | **Symmetry Mirror Stitch** (2) | Mirror plane and side | – (mesh repair) |
| Turntable, putty, clutter in the scan | **Crop box** (1) | Keep inside / remove inside | – (removed before aligning) |

---

## 3. Feature reference

### 3.1 Step 1 – Prepare (clean and align)

**Kane Clean (one-click scan check and pre-clean).** Each scan is checked as soon as
it opens, and the result shows at the top of step 1, for example *Found: 14 floating
fragments, noisy surface (11.2°), 320 bad faces* or *Scan looks clean*. It looks for:
- floating fragments (pieces under 2 % of the main part);
- duplicate vertices, zero-area faces, non-manifold edges, mixed-up or inside-out face
  directions;
- scanner grain (median angle between neighbouring faces over 9°; CAD exports are not
  flagged);
- a turntable or base slab: a flat plate on the lowest level that is wider than the part
  standing on it;
- pinholes (open loops under 2 mm round), counted apart from real holes and open
  undersides.

Press **Kane Clean** to fix what was found. **Options** shows the five fixes (*Remove
floating noise*, *Fix topology and normals*, *Smooth scanner grain*, *Fill micro-pinholes*,
*Trim turntable base*); the ones the check found are ticked for you. Real holes, bores and
open undersides are never filled, and smoothing does not shrink the part. The fix runs on the
full-resolution scan, the working copy is rebuilt straight away, and **Undo clean-up**
brings the scan back as it was. Scans over 2 million triangles are checked on the working
copy so opening stays quick; the fix itself always works on the full scan.

**Clean up (crop, lasso, loose bits, plane cut).** Use these for anything Kane Clean
leaves. Every one works on the full-resolution scan, keeps the alignment, and can be
undone with **Undo clean-up**. They work on the raw scan, before step 2 repairs.
- **Crop box**: drag the orange box's handles around the part (face handle = resize,
  middle = move, edge = turn), then **Apply**. Tick *Remove what is inside the box
  instead* to cut away one lump.
- **Lasso delete (L)**: draw round what to delete with the left mouse button; it goes when
  you let go. Hold **Shift** as you let go to keep only what you drew round. The lasso cuts
  straight through the part; tick *Front side only* to take just the faces turned towards
  you. It stays on until you press **L** again. Right / middle mouse still turn the view.
- **Remove loose bits**: deletes floating pieces smaller than the set share (default 5 %)
  of the biggest piece.
- **Cut plane**: shows an orange plane. Choose the side to remove (below, above, ±X, ±Y,
  or the side facing you), slide the plane into place, then press **Cut**. The arrow
  points at what is removed.

**Scan type preset.** Sets crease angle, sketch tolerance and repair defaults for
*Machined*, *Organic* or *Damaged* scans (see section 4).

**Auto align (A).** Proposes an alignment from the biggest flat faces and the main hole.
Nothing changes until you press **Accept**; **Discard** drops it.

**Manual 3-2-1.** Choose the pick mode, click a feature, then say what it becomes:
- *Face / hole*: a flat face becomes the **XY floor (Z = 0)**, **XZ plane (Y = 0)** or
  **YZ plane (X = 0)**; a hole or boss becomes the **X / Y / Z axis** or, with **O**, the
  origin at its centre.
- *Edge (E)*: where two flat faces meet. *Corner (C)*: where three meet.
- *Round (Q)*: a round feature, with a choice of outer end, inner end or middle.
- **X / Y / Z** keys assign the picked feature; **right-click** picks and assigns in one go.
- *Mid-plane*: pick a face, choose *Mid-plane with another face…*, then click the
  opposite parallel face.

**Marker plane.** Paint an area and press **Make plane** for a best-fit or **Touching**
plane (rests on the high points – good on worn faces), or click three or more datum
targets and press **Use these points**.

**Alignment adjustments.** **Flip**, **Offset…**, **Rotate…**, **Move…** and **Reset
alignment**. *More → Auto symmetry (organic parts)* finds the mirror plane of a part with no
flat faces and puts it on X = 0. *Advanced → Region sensitivity* (3–45°) controls how faces
are split: raise it if one face is split into pieces, lower it if faces merge.

### 3.2 Step 2 – Repair (optional)

Each repair is a **step**: check the green preview, press **Apply this step**. Steps
stack and can be undone (**Undo last step**). They are replayed on the full mesh later.

| Repair | What it does |
|---|---|
| Standard Clean | Fills small holes, removes floaters, light smoothing |
| Symmetry Mirror Stitch | Rebuilds one half from the other across the mirror plane |
| Heavy Poisson Wrap | Watertight re-skin of a torn or dirty scan |
| Open Shell | Keeps open edges (surface body) |
| Reduce | Fewer triangles for a lighter file in Fusion |
| Flatten / Round to Fit | Makes flat faces truly flat and holes truly round |

**Hand tools (optional):** *Brush edit* (paint, then **Delete painted** or **Smooth
painted**), *Fill picked holes*, and the *Smoothing brush*. A ring shows the brush size;
Ctrl + wheel resizes it.

### 3.3 Step 3 – Model: 3D primitives and design intent

**Tools.** The tiles at the top of Model start each tool and scroll to its settings:
*Section* (cut a sketch), *Smart grow* and *Paint* (select an area to fit), *Holes* (find
every hole and boss), *STEP file* (export), and in Advanced view *Surface*, *Loft* and
*Intent*.

**3D primitives (paint + fit).**
1. **Paint (B)** or **Smart grow (G)** – the active mode turns orange. Smart grow takes the
   whole smooth area under one click; Ctrl-click or Ctrl-paint removes.
2. **Fit primitive**: you get the plane, cylinder, cone or sphere, its RMS error and how
   well the other shapes would fit.
3. Optional: type a nominal diameter or cone angle, or press **Std** for the nearest
   standard metric size.
4. **Add as feature** (sent with *Send to Fusion*) or **Push to Fusion now** (**P**).

Tick **Preview in Fusion** to see the fitted primitive and the current sketch in Fusion's
viewport as a see-through blue ghost while you adjust them. Nothing enters the timeline
until you push.

**Holes and bosses.** **Find holes and bosses** lists every round feature with its size;
tick the ones you want and **Add ticked as features**.

**Design intent (whole part).** **Apply to all sketches**:
- squares planes and axes within 2° to 0/45/90° of the datums;
- puts coaxial features (within 0.3 mm and 1.5°) on one shared axis;
- snaps diameters and depths to metric or imperial nominal sizes (or *Off*);
- mirrors features across the symmetry plane (within 0.5 mm).

Every change is listed and **Undo** restores the fitted values. The limits are under
*Intent settings*. **Find fillets + chamfers** lists rounded and bevelled edges with their
sizes; **Push ticked to Fusion** applies them as native features. **Export
scene_intent.json** saves sketches, planes, blends, surfaces and every relation found.

### 3.4 Step 3 – Model: sketches

1. Choose the plane: XY, XZ, YZ, a flat face you click, or a plane through a revolve axis.
2. Set the offset, or press **Middle**. *Section view (live cut)* shows the cut as you move it.
3. **Cut + fit sketch**. The cut becomes lines, arcs and circles within the sketch
   tolerance (0.2 mm default), with design intent applied:
   - horizontal / vertical, parallel / perpendicular, tangent;
   - equal radii, concentric centres, left-right or top-bottom symmetry;
   - holes and radii snapped to standard sizes when they fit;
   - **obround slots**: two parallel sides and two half circles, width snapped to a
     standard size and length to 0.5 mm;
   - **bolt circles**: three or more equal holes evenly spaced on a pitch circle; the
     bolt-circle diameter snaps to 0.5 mm, the centre onto a concentric bore, the start
     angle to 15° steps. Fusion gets a dimensioned construction circle with the hole
     centres locked on it.
4. Tick *Send as an extrude (new body)* – depths are measured from the scan and can be
   edited – or set a revolve axis. **Cut sections + loft** cuts parallel sections and lofts
   through them.

Each sketch shows its deviation from the cut (for example *98% of the cut within ±0.2 mm,
worst 0.31 mm (arc 2 of profile 1)*).

### 3.5 Step 3 – Model: organic auto-surfacing

Paint or smart-grow a free-form area and press **Surface painted area**. A curve net is
drawn on the scan with the RMS and largest deviation. **Push to Fusion** builds a bicubic
B-spline surface body; tick **Stitch patches** to join neighbouring patches.

### 3.6 Step 4 – Check & Export

**Compare with Fusion (D)** reads the visible bodies of the open Fusion design and colours
the scan by their distance (see 3.7). **Save aligned mesh…** writes STL, PLY or OBJ in
design coordinates. **Show deviation from the raw scan** (also under *Apply this step* in
Repair, and switched on by itself after *Flatten / round to fit*) colours the result by how far the repairs moved it (tolerance
0.1 mm by default). *Inspect → Compare with CAD…* aligns a reference STL / OBJ / PLY to the
scan and colours the difference; *Fit only on the marker-painted area* limits the fit to a
trusted region; *Save report…* writes the numbers.

### 3.7 Live CAD-to-scan deviation

*Fusion → Sync Fusion deviation now* (**D**) pulls the visible solid bodies from Fusion and
colours the scan by its distance to them. With *Auto-sync when Fusion saves*, saving in
Fusion refreshes it.

| Colour | Meaning |
|---|---|
| Green | Within ±0.05 mm (default green band) |
| Yellow → red | CAD is **proud** of the scan (too much material); full red at +0.5 mm |
| Cyan → blue | CAD is **undercut** (too little material); full blue at −0.5 mm |
| Grey | No CAD there yet |

Change the bands with *Fusion → Deviation colours…*. The status line gives the share
within tolerance, the share of the scan modelled, the worst proud and undercut values and
the RMS.

---

## 4. Scan-type presets and tolerances

| Preset | Crease angle | Sketch tolerance | Other changes | Use for |
|---|---|---|---|---|
| Machined / prismatic | 15° | 0.10 mm | Repair suggests *Flatten / Round to Fit* | CNC parts, brackets, housings |
| Organic / cast / moulded | 30° | 0.30 mm | Softer smoothing brush; try Auto symmetry or Marker plane | Castings, handles, mouldings |
| Damaged / incomplete | 20° | 0.25 mm | Bigger holes filled; Marker plane set to *Touching* | Worn parts, partial scans |

A preset is only a starting point; every value stays editable. Typical scanner noise is
0.02–0.1 mm, so keep the sketch tolerance at roughly 2–3 times the noise.

**Units.** Geometry is always in millimetres (the unit of the scan file and of the Fusion
link). *Nominal sizes* in *Design intent* chooses whether sizes snap to **metric** or
**imperial** values, or not at all.

---

## 5. Keyboard and mouse

Press **H** (or **?**) to show this list in the corner of the 3D view.

| Key | Action |
|---|---|
| A | Auto align |
| X / Y / Z | Assign the picked feature to an axis / plane |
| E / C / Q | Pick mode: edge / corner / round |
| O | Origin at the picked hole or point |
| L | Lasso delete on / off (step 1 clean-up) |
| B | Paint brush (3D primitives) |
| G | Smart grow region |
| P | Push the current item to Fusion (primitive, else sketch, else datums) |
| D | Sync deviation from Fusion |
| F | Zoom to part |
| R | Show detected regions |
| Ctrl+1 … Ctrl+4 | Go to step 1–4 |
| Ctrl+O / Ctrl+S / Ctrl+Shift+O | Open scan / save session / open session |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Esc | Cancel the current pick or measurement |
| H or ? | Show / hide the key list |
| F1 | Guided tour |

**Mouse styles** (*Settings → Mouse*):

| Style | Rotate | Pan | Zoom |
|---|---|---|---|
| Kanekata (default) | Left-drag on the background | Middle-drag | Wheel |
| Fusion 360 | Shift + middle-drag | Middle-drag | Wheel |
| SolidWorks | Middle-drag | Ctrl + middle-drag | Wheel |

In every style: left-click picks, right-click picks and assigns, Ctrl + wheel resizes the
active brush.

---

## 6. Troubleshooting and FAQ

**A hole is noisy or only half scanned.** Use Smart grow on the inner wall and *Fit
primitive*, then type the nominal diameter. For holes in a sketch, the circle snaps to a
standard size when the cut supports it. *Flatten / Round to Fit* (Repair) cleans the mesh
itself.

**Smart grow takes both sides of a thin wall.** Lower *Region sensitivity* (Step 1,
*More → Advanced*), or switch to **Paint** and paint only the side you want (Ctrl erases).

**The scan has open borders.** That is fine for aligning and fitting. For a closed mesh,
use *Standard Clean* (small holes) or *Heavy Poisson Wrap* (large gaps); *Open Shell*
keeps the borders on purpose.

**Auto align picked the wrong faces.** Discard it and use the Crop box first if there is
clutter, or pick faces by hand (right-click assigns in one go).

**"Fusion: not connected".** Check that *KanekataBridge* is running in Fusion (*Utilities
→ Add-Ins → Scripts and Add-Ins*, **Run**, *Run on Startup* ticked). The add-in finds
Kanekata through `%LOCALAPPDATA%\Kanekata\bridge_port.json`; restart Kanekata if that file
is stale. Only one copy of the add-in may run.

**A push reports an error.** The reason is in the status line and nothing else in the
design changed. Push the body before cuts and fillets.

**Kanekata says the graphics driver lacks OpenGL 3.2.** Update the driver from NVIDIA,
AMD or Intel, run Kanekata on the computer itself rather than over Remote Desktop, or on
a two-GPU laptop choose the faster GPU in *Windows Settings → System → Display →
Graphics*.

**Recovering work.** After a crash, Kanekata offers the autosave on the next start.
Sessions are in your `.kanekata` files; the autosave lives in `%LOCALAPPDATA%\Kanekata`.

**Reporting a bug.** Use **v1.3 Beta — Report bug** in the toolbar. It opens a GitHub
issue with the version and system details filled in (no file names or geometry). Attach
a scan if you can share it, and name the scanner.

---

## 7. System requirements

| Component | Minimum | Recommended (2M+ triangle scans) |
|---|---|---|
| OS | Windows 10, 64-bit, build 1903 or newer | Windows 10 / 11, 64-bit |
| CAD host | Autodesk Fusion (Personal, Commercial or Education) | Latest Fusion release |
| CPU | 4-core x86-64 (Intel Core i5 / AMD Ryzen 5) | 6+ cores (Core i7/i9, Ryzen 7/9) |
| RAM | 8 GB (scans up to ~500k triangles next to Fusion) | 16–32 GB (3M+ triangle scans next to Fusion) |
| Graphics | OpenGL 3.2+ (dedicated or modern integrated GPU) | Dedicated GPU (GTX 1660 / RTX 3060 or better) |
| Storage | 1.5 GB free | 5 GB+ free on an SSD |
| Display | 1280 × 800 | 1920 × 1080, or two screens for Kanekata and Fusion |

- **Architecture:** a 64-bit x86 (x86-64) processor is required. Windows on ARM
  (Snapdragon) is not supported, because some native libraries exist only for x86-64.
- **Why modest computers cope:** the 3D view always works on the 150,000-triangle proxy;
  the full-resolution mesh is only processed when it is saved, exported or sent.

Kanekata checks the processor, Windows build, memory and OpenGL on start and explains any
problem instead of closing silently.
