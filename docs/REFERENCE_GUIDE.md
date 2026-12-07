# Kanekata 1.0.0-beta – Reference Guide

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

**Four steps.** The tabs at the top are **1 Align → 2 Repair → 3 Export → 4 Sketches**.
You can jump between them at any time (Ctrl+1 … Ctrl+4). *Back*, *Next* and *Send to
Fusion* stay at the bottom of the panel. **Quick Extract** (toolbar) is a short cut:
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
the design so features land on it (when started from *Align Mesh*, the raw body is hidden
meanwhile and *Send to Fusion* swaps in the full-resolution aligned mesh).

**Side by side with Fusion.** *Mesh → Modify → Kanekata Align Mesh* opens Kanekata straight
away (a pre-selected mesh needs no confirmation) and returns control to Fusion: you can keep
modelling, edit the timeline and push features at the same time. Close the Kanekata window
to cancel; the original body is shown again.

**The side panel** sizes itself to your screen (about 30% of the window, never so narrow
that text is cut off). Drag the divider to change it; Kanekata remembers the width.

**Sessions.** Ctrl+S saves everything as a `.kanekata` file (a zip of JSON and NumPy
arrays, no executable code). Autosave runs every 3 minutes by default; after a crash Kanekata offers to restore.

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

### 3.1 Step 1 – Align

**Crop (turntable, putty, clutter).** Press **Crop box**, drag the orange box's handles
around the part (face handle = resize, middle = move, edge = turn), then **Apply**. Tick
*Remove what is inside the box instead* to cut away one lump. **Undo crop** brings the full
scan back. Crop before aligning: alignment picks start again after a crop.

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

### 3.2 Step 2 – Repair and prep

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

### 3.3 Step 3 – Export

**Save aligned mesh…** writes STL, PLY or OBJ in design coordinates. **Show deviation
from the raw scan** colours the result by how far the repairs moved it (tolerance
0.1 mm by default). *Inspect → Compare with CAD…* aligns a reference STL / OBJ / PLY to the
scan and colours the difference; *Fit only on the marker-painted area* limits the fit to a
trusted region; *Save report…* writes the numbers.

### 3.4 Step 4 – 3D primitives and design intent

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

### 3.5 Step 4 – Sketches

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

### 3.6 Step 4 – Organic auto-surfacing

Paint or smart-grow a free-form area and press **Surface painted area**. A curve net is
drawn on the scan with the RMS and largest deviation. **Push to Fusion** builds a bicubic
B-spline surface body; tick **Stitch patches** to join neighbouring patches.

If Fusion cannot build the B-spline face, Kanekata falls back to a **loft through the curve
net**: you get the same surface as a loft feature, its curves in a hidden sketch
("Kanekata Surface N curves") that you can show and edit, and the push message says so. If
the loft fails too, nothing is left behind. Best results: one curved area per patch; a
patch that wraps more than about 120° (for example three sides of a U) is better split in
two.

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

**I updated Kanekata but Fusion behaves as before.** Fusion loads the add-in at start-up:
close and reopen Fusion after installing an update.

**Editing a surface's curve sketch shows the curves flattened.** Fusion turns the view to
look straight at the sketch plane; the curves are still 3D. Orbit the view to see them.

**Kanekata says the graphics driver lacks OpenGL 3.2.** Update the driver from NVIDIA,
AMD or Intel, run Kanekata on the computer itself rather than over Remote Desktop, or on
a two-GPU laptop choose the faster GPU in *Windows Settings → System → Display →
Graphics*.

**Recovering work.** After a crash, Kanekata offers the autosave on the next start.
Sessions are in your `.kanekata` files; the autosave lives in `%LOCALAPPDATA%\Kanekata`.

**Reporting a bug.** Use **v1.0 Beta — Report bug** in the toolbar. It opens a GitHub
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
