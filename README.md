# Kanekata

**English** | [日本語](README.ja.md) | [www.kanekata.com](https://www.kanekata.com)

*矩形 — "kane", the carpenter's square, and "kata", form. Formerly ScanTrue.*

### High-Speed Reverse Engineering Co-Pilot for Autodesk® Fusion™

*Bridge the gap between raw 3D scanner meshes and native parametric CAD, without paying
thousands for standalone enterprise reverse-engineering suites.*

**Kanekata for Autodesk Fusion** runs side by side with Fusion (Personal, Commercial or
Education) over a live local bridge. It turns multi-million-triangle scans (`.stl`, `.ply`,
`.obj`, `.3mf`, `.glb`, or a raw point cloud) into native, editable timeline features: it aligns the scan to a proper
datum, fits the exact geometry under it and pushes sketches and features straight into
your open design, while colouring how far your CAD is from the scan. Free to use
(freeware).

**100% offline. Your scans never leave your computer.** No cloud, no uploads, no account
and no subscription, so it is fine for customer parts under NDA and for shops with no
internet on the floor.

**Not on Fusion?** FreeCAD 1.0 and newer has its own live link (Windows and Linux), and
**Export STEP** takes the result to SolidWorks, Onshape, Inventor or any other CAD program.
The STEP file carries the exact geometry (sketches extruded as solids, fitted cylinders,
planes and surfaces).

### Works with

| CAD program | Link | What arrives |
|---|---|---|
| Autodesk Fusion (Windows) | Live add-in | Parametric timeline features: sketches, extrudes, revolves, lofts, Hole features with threads, fillets, chamfers, planes, axes, surfaces; deviation pull-back and preview ghosts |
| FreeCAD 1.0+ (Windows, Linux) | Live add-on | Constrained sketches, extrusions, revolves, lofts, drilled / counterbored holes cut into the solid, fillets, chamfers, datum planes, axes and points, B-spline surfaces, preview ghosts, deviation pull-back |
| SolidWorks, Onshape, Inventor, Solid Edge, others | STEP file | The modelled solids and surfaces, exact |

The installer ticks the add-in for each program it finds. Add or update one later from
**Settings > CAD connections**, and pick the program to send to in the status bar.

**Opens:** STL, PLY, OBJ, 3MF, GLB / glTF (phone and photogrammetry apps) and OFF meshes,
and point clouds (ASC, XYZ, PTS, TXT, point-only PLY), which are meshed as they open.

[![Download](https://img.shields.io/github/v/release/cadman86/Kanekata?include_prereleases&label=download&color=ff7a1a)](https://github.com/cadman86/Kanekata/releases)
[![Downloads](https://img.shields.io/github/downloads/cadman86/Kanekata/total?label=downloads&color=ff7a1a)](https://github.com/cadman86/Kanekata/releases)
[![License: Freeware](https://img.shields.io/badge/license-freeware-blue)](LICENSE.txt)
[![Works offline](https://img.shields.io/badge/works-100%25%20offline-2ea44f)](#privacy)

<p align="center"><img src="docs/screenshots/10%20Whole%20gasket%20face%20selected.png" alt="The whole gasket face of a scanned water pump selected in Kanekata" width="900"></p>

> **This is a beta (1.6 Beta).** It works end to end but has been tested on a limited set
> of scanners and Fusion setups. Please report anything odd with the
> **v1.6 Beta — Report bug** button in the toolbar or on the
> [Issues](https://github.com/cadman86/Kanekata/issues) page. Test scans from Revopoint,
> Creality, Einstar and other scanners are very welcome.

> Kanekata™ is an independent third-party co-pilot for Autodesk® Fusion™ and is not
> affiliated with, endorsed by, or sponsored by Autodesk, Inc. Autodesk and Fusion are
> registered trademarks or trademarks of Autodesk, Inc.

---

## Contents

- [Why Kanekata, and not a converter?](#why-kanekata-and-not-a-mesh-to-step-converter)
- [FAQ](#faq)
- [Screenshots](#screenshots)
- [Why Kanekata + Fusion](#why-kanekata--fusion)
- [System requirements](#system-requirements)
- [Install](#install)
- [60-second quickstart](#60-second-quickstart)
- [Beta feedback and bug reports](#beta-feedback-and-bug-reports)
- [Documentation](#documentation)
- [Privacy](#privacy) · [License](#license) · [Trademarks](#trademarks) · [Disclaimer](#disclaimer)

---

## Why Kanekata, and not a mesh-to-STEP converter?

There are plenty of free tools that turn an STL into a STEP file in one go, and they do
that job well: a clean mesh of a simple part goes in, a solid comes out. Kanekata solves a
different problem: getting a real, noisy scan from a consumer scanner into a model you can
edit, with the sizes the part was designed to.

| | One-shot mesh → STEP converters | Paid scan-to-CAD suites | **Kanekata** |
|---|---|---|---|
| **Price** | Free | Paid licence or subscription | **Free** |
| **What you get** | A fixed solid with no history | A model in their own program, then exported | **Native Fusion timeline:** dimensioned sketches, Hole features with real threads, named parameters you can change |
| **Noisy consumer scans** | Often fall back to triangles, or refuse | Yes | **Yes:** Kane Clean, scan quality check, fit tolerances that follow the scan |
| **Alignment, clean-up, two scans** | The mesh must already be clean and in place | Yes | **Yes:** auto align, 3-2-1 datums, lasso and cut plane, two-scan merge that lines itself up, scale correction |
| **Design intent** (M6 tapped, R3 fillet, square faces) | Measured values, as found | Yes | **Yes:** standard sizes, threads, ISO clearance holes, fillet and chamfer gauge, squaring to 0/45/90° |
| **Checking the result** | A report at best | Yes | **Live deviation heatmap** of your Fusion bodies against the scan |
| **Control** | One click: take it or leave it | Full | **Every fit shown with its error before it goes to Fusion;** every step can be undone |
| **Offline** | Usually | Some need an account or online licence | **100% offline,** no account |

In short: if a converter gives you the part you need, use it. When it does not, or when
the part has to be changed afterwards, Kanekata is the free way to rebuild it properly in
Fusion.

## FAQ

**Is Kanekata open source?** No. It is free to use, for personal and commercial work, but
the source code is not published. This repository holds the installers (under
[Releases](https://github.com/cadman86/Kanekata/releases)), the documentation, the
changelog and the issue tracker. See [License](#license).

**Does it run on Mac or Linux?** Linux: yes, as a beta AppImage for x86-64 distributions
(see [Linux](#linux-beta)); Fusion does not run on Linux, so the live link goes to FreeCAD
there, and *Export STEP* covers other CAD programs. Mac: not yet.

**Which scanners does it work with?** Any scanner or app that exports one of the file types
above: STL, PLY, OBJ, 3MF, GLB / glTF, OFF or an ASC / XYZ / PTS point cloud. Reports from
your scanner are welcome in [Discussions](https://github.com/cadman86/Kanekata/discussions).

## Standout features

1. **Multi-million-triangle scans without lag.** An automatic 150k-triangle interactive
   proxy keeps the view fast; alignment and repairs are replayed on the full-resolution
   scan when you save, export or send.
2. **Native, editable timeline features, on every Fusion tier.** Real parametric
   sketches, extrudes, revolves, lofts, fillets and chamfers go straight into Fusion's
   timeline, not uneditable mesh conversions.
3. **Smart 3-2-1 datum alignment and Quick Extract.** Pick faces, bores, edges (`E`),
   corners (`C`), rounds (`Q`) and mid-planes; two-pass outlier-rejected fitting and
   automatic orthonormalisation; Quick Extract chains three clicks straight into fitting.
4. **Best-fit primitives and design-intent snapping.** Planes, cylinders, cones and
   spheres with nominal metric / imperial snapping, bolt-circle and slot recognition, and
   bicubic B-spline (NURBS) auto-surfacing for organic areas.
5. **Kane Clean and quick clean-up tools.** Every scan is checked as it opens for
   floating dust, broken topology, flipped faces, pinholes, scanner grain and turntable
   slabs, and fixed in one click, without sealing real holes and bores. A lasso, loose-bit
   remover, cut plane and crop box handle the rest, all undoable.
6. **Live CAD-to-scan deviation heatmaps and preview ghosts.** A ±0.05 mm tolerance
   heatmap from Fusion's solid bodies, refreshed on every save, plus translucent blue
   preview ghosts in Fusion before you commit a feature.
7. **Fully offline and private.** Everything runs on your PC: no cloud processing, no
   uploads, no telemetry and no account. Customer and NDA parts stay on your machine, and
   it works the same with no internet at all.
8. **Threads, print fit and fillet sizes.** Pick the real size of a hole: a tapped
thread (goes to Fusion with its Thread), an ISO clearance hole, or the measured value;
add a clearance for 3D-printed parts; click a rounded edge to read its fillet radius or
chamfer.
9. **Works with any CAD through STEP.** Export STEP with exact geometry for FreeCAD,
   SolidWorks, Onshape or any other CAD program, with or without Fusion installed.

## Screenshots

**Select a whole face with one click.** The gasket face of a scanned water pump, picked with *Smart grow* and *Whole plane*. The holes and pockets stay out.

![Whole gasket face selected](docs/screenshots/10%20Whole%20gasket%20face%20selected.png)

The pictures below were taken with version 1.4. The window has been tidied up since; the buttons are in the same places.

**Kane Clean checks every scan as it opens.** Floating dust, broken faces, pinholes and a turntable under the part are reported straight away.

![Kane Clean checks every scan](docs/screenshots/01%20Kane%20Clean%20checks%20every%20scan.png)

**One click cleans it.** The turntable and dust are gone; real holes and bores stay open. Every clean-up can be undone.

![One click clean](docs/screenshots/03%20One%20click%20clean.png)

**Cut plane, lasso, loose bits and crop** for anything else.

![Cut plane](docs/screenshots/02%20Cut%20plane.png)

**Auto align.** Flat faces and holes set the datum; organic parts with no flat faces are aligned on their symmetry plane.

![Auto align](docs/screenshots/04%20Auto%20align.png)

**Every hole and boss found and listed** (holes blue, bosses orange), ready to go to Fusion as native Hole features.

![Holes and bosses found](docs/screenshots/05%20Holes%20and%20bosses%20found.png)

**Click one to fly to it**, even a bore hidden inside the part.

![Hidden bore highlighted](docs/screenshots/06%20Hidden%20bore%20highlighted.png)

**Cut a section, get a clean sketch:** lines and arcs with real dimensions, coloured by how close they sit to the scan, sent to Fusion as a parametric sketch.

![Section to fitted sketch](docs/screenshots/07%20Section%20to%20fitted%20sketch.png)

**Repair with a deviation check** right where you make it: here 97 % of the part is within ±0.1 mm of the raw scan.

![Repair with deviation check](docs/screenshots/08%20Repair%20with%20deviation%20check.png)

**Simple or Advanced.** Simple keeps the main tools on each step; Advanced adds surfaces, loft, design intent, presets and every setting.

![Advanced view](docs/screenshots/09%20Advanced%20view.png)

## Why Kanekata + Fusion

| Task | Fusion mesh workspace on its own | Kanekata + Fusion |
|---|---|---|
| **Alignment** | Move the mesh by hand onto your construction geometry | Auto align, 3-2-1 datums from faces / edges / corners / holes, symmetry alignment, marker and touching planes, crop box for clutter |
| **Primitive extraction** | Section sketches and manual fitting, one feature at a time | Click a face: exact plane, cylinder, cone or sphere with RMS; standard-size snapping; pushed as construction plane, extrude or revolve |
| **Design intent** | Applied by hand while sketching | Squared to 0/45/90°, coaxial grouping, nominal metric / imperial sizes, symmetry, slots and bolt circles, fillets and chamfers detected |
| **Organic surfacing** | Manual surface modelling over the mesh | Paint an area: bicubic B-spline surface patch, stitched to its neighbours |
| **Live CAD-to-scan deviation** | Compare visually | Pull Fusion's bodies back and colour the scan: green in tolerance, warm proud, cold undercut, on every save |

*Fusion's own mesh tools differ by version and subscription; the left column describes the
manual route.*

## System requirements

| Component | Minimum | Recommended (2M+ triangle scans) |
|---|---|---|
| OS | Windows 10, 64-bit, build 1903 or newer; or Linux x86-64 with glibc 2.29+ (Ubuntu 20.04, Debian 11, Fedora 30 or newer) | Windows 10 / 11, 64-bit |
| CAD host | Autodesk Fusion (Personal, Commercial or Education) | Latest Fusion release |
| CPU | 4-core x86-64 (Intel Core i5 / AMD Ryzen 5) | 6+ cores (Core i7/i9, Ryzen 7/9) |
| RAM | 8 GB (scans up to ~500k triangles next to Fusion) | 16–32 GB (3M+ triangle scans next to Fusion) |
| Graphics | OpenGL 3.2+ (dedicated or modern integrated GPU) | Dedicated GPU (GTX 1660 / RTX 3060 or better) |
| Storage | 1.5 GB free (installer, runtime and temporary files) | 5 GB+ free on an SSD (fast session autosaves) |
| Display | 1280 × 800 | 1920 × 1080, or two screens for Kanekata and Fusion side by side |

- **Architecture:** a 64-bit x86 (x86-64) processor is required. Windows on ARM
  (Snapdragon) is not supported, because some native libraries exist only for x86-64.
- **Why modest computers cope:** Kanekata always works on a 150,000-triangle proxy of the
  scan in the 3D view and only processes the full-resolution mesh when it saves, exports
  or sends to Fusion.

Kanekata checks these on start and explains a problem (for example an old graphics driver
or a Remote Desktop session without OpenGL 3.2) instead of closing silently.

## Install

### Windows

1. Download **`Kanekata-Setup-1.6.0-beta.exe`** from
   [Releases](https://github.com/cadman86/Kanekata/releases). Everything is inside:
   Python, libraries, the program, the Fusion and FreeCAD add-ins and two sample scans. No internet is
   needed during the install.
2. Run it. It installs for your Windows user only (`%LOCALAPPDATA%\Programs\Kanekata`) and
   needs no administrator rights.
   - **SmartScreen:** the beta installers are not code-signed, so Windows may say
     "Windows protected your PC". Click **More info → Run anyway**. You can check the file
     against `SHA256SUMS.txt` on the release page:
     `certutil -hashfile Kanekata-Setup-1.6.0-beta.exe SHA256`.
   - An older *ScanTrue* development install is removed automatically.
3. Restart Fusion. The **KanekataBridge** add-in loads by itself and adds
   **Kanekata Align Mesh** to the **Mesh** tab under **Modify**. FreeCAD users: restart
   FreeCAD; the add-on connects by itself.

**Two ways to start:** from the desktop shortcut (then open a scan), or in Fusion select a
mesh body and choose *Mesh → Modify → Kanekata Align Mesh*. Either way, Kanekata connects to
Fusion by itself; the status bar shows *Fusion: connected*.

**Updates:** Kanekata checks GitHub for a newer release on start and shows a banner; one
click downloads and runs the small update installer. **Uninstall:** *Settings → Apps →
Kanekata → Uninstall* (removes the program and the Fusion and FreeCAD add-ins).

### Linux (beta)

1. Download **`Kanekata-1.6.0-beta-x86_64.AppImage`** from
   [Releases](https://github.com/cadman86/Kanekata/releases). It holds Python, the
   libraries and the program; nothing is installed system-wide.
2. Make it executable and run it:
   ```sh
   chmod +x Kanekata-1.6.0-beta-x86_64.AppImage
   ./Kanekata-1.6.0-beta-x86_64.AppImage
   ```
   Ubuntu 22.04 and newer need `libfuse2` (`sudo apt install libfuse2`), or start it with
   `--appimage-extract-and-run`.
3. Fusion does not run on Linux; the live link goes to **FreeCAD** instead. Open
   **Settings > CAD connections**, press **Install add-on** next to FreeCAD, then restart
   FreeCAD. The status bar shows *FreeCAD: connected* and **P** pushes into the open
   FreeCAD document. **Export STEP** covers every other CAD program.

On a Wayland desktop Kanekata runs through XWayland (the 3D view uses OpenGL via GLX).
**Updates** replace the AppImage in place and restart it. **Uninstall:** delete the file;
settings are in `~/.config/Kanekata` and `~/.local/share/Kanekata`, the FreeCAD add-on in
`~/.local/share/FreeCAD/Mod/Kanekata`.

![A part modelled in Kanekata, pushed live into FreeCAD: face sketch extruded, two holes cut](docs/screenshots/freecad%20live%20link.png)

## 60-second quickstart

Try it with `samples/bracket_scan.ply` (Start menu → Kanekata → *Sample scans*).

1. **Open** the scan: drop it on the start screen (or press Ctrl+O) – STL, PLY, OBJ, 3MF, GLB / glTF or OFF, or an ASC / XYZ / PTS point cloud. **Kane Clean** checks it straight away;
   if it reports dust, broken faces, pinholes or a turntable, press **Kane Clean** to fix
   them in one click. Use the lasso (**L**), **Cut plane** or **Crop box** for anything else.
2. **Align:** press **A** (Auto align) and **Accept**, or click three faces / holes with
   **Quick Extract** on. Right-click assigns a feature in one go.
3. **Model:** in step 3, press **G** (Smart grow), click a face or hole, then **Fit
   primitive**. Press **Std** to snap a hole to a standard size. Tick **Preview in Fusion**
   to see it as a ghost first.
4. **Push:** press **P**, or **Push to Fusion** at the bottom of the panel. The plane, hole or boss appears in Fusion's timeline as a native
   feature. For profiles, **Cut + fit sketch** gives a dimensioned, constrained sketch
   (slots and bolt circles included) with its extrude.
5. **Check:** model in Fusion, then go to step 4 (Check & Export) and press **Compare with
   Fusion**, or just press **D** (or save in Fusion with auto-sync on).
   The scan turns green where your CAD is within ±0.05 mm, warm where it is proud, cold
   where it is undercut.

Press **H** any time for the key list, **F1** for the guided tour. The **Simple /
Advanced** switch (top right) shows just the main tools or every tool.

## Beta feedback and bug reports

- **In the app:** **v1.6 Beta — Report bug** (toolbar) opens a GitHub issue already filled
  with the Kanekata version, Windows build, CPU, memory, OpenGL renderer and Fusion link
  state. It never sends file names or geometry, and you review it before submitting.
- **On GitHub:** [open an issue](https://github.com/cadman86/Kanekata/issues/new). Say
  which scanner made the scan and attach the scan if you can share it.
- **After an error:** the error window has **Copy details** with the same system summary
  and the technical trace; paste it into the issue.

## Documentation

- [Reference Guide](docs/REFERENCE_GUIDE.md) – every tool, by task (also under
  **Help → Reference Guide** in the app, offline)
- [Fusion add-in](docs/FUSION_ADDIN.md)
- [Licence agreement](LICENSE.txt)
- [Legal notes](docs/LEGAL.md) · [Name and logo](TRADEMARKS.md) · [Third-party software](THIRD_PARTY_NOTICES.txt) ·
  [Changelog](CHANGELOG.md) · [Security](SECURITY.md)

## Privacy

Kanekata works offline. It collects no data, sends no telemetry and has no accounts; your
scans never leave your computer. The Fusion link uses only a local connection
(`127.0.0.1`) protected by a random token. The only network request is the optional
update check, which asks GitHub for the list of Kanekata releases (it can be turned off in
*Settings*).

## License

Kanekata is **free to use**, for personal and commercial work, but it is **closed-source
software**: see the licence agreement in [LICENSE.txt](LICENSE.txt). In short, you may
install and use it anywhere and share the official installers unchanged; you may not
decompile, modify, resell or bundle it without permission. It comes **as is**, without
warranty.

The installer includes open-source components (Python, NumPy, SciPy, VTK, Open3D, Qt for
Python / PySide6 and others), each under its own licence; see
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt). The Qt for Python libraries are used
under the LGPL v3.0 and can be replaced by users as that licence allows.

The sample scans in `samples/` are released under CC0 1.0.

**The Kanekata name and logo** are trademarks of the project owner and may not be used
for other or modified software, or to suggest endorsement, without written permission.
See [TRADEMARKS.md](TRADEMARKS.md).

## Trademarks

Kanekata™ and the Kanekata logo are trademarks of the Kanekata project owner; see
[TRADEMARKS.md](TRADEMARKS.md).

Kanekata™ is an independent third-party co-pilot for Autodesk® Fusion™ and is not
affiliated with, endorsed by, or sponsored by Autodesk, Inc. Autodesk and Fusion are
registered trademarks or trademarks of Autodesk, Inc., and/or its subsidiaries and/or
affiliates in the USA and/or other countries. Kanekata works with all tiers of Autodesk
Fusion (Personal, Commercial and Education) through standard public Fusion API modelling
commands. Revopoint, Creality and Einstar are trademarks of their respective owners. All
other names belong to their respective holders and are used only to describe
compatibility.

## Disclaimer

Kanekata is provided **"as is", without warranty of any kind**. See sections 6 and 7 of
the [licence agreement](LICENSE.txt). Reverse-engineered geometry comes from measured data and always
contains scanning and fitting error. Check critical dimensions against the physical part
or the original specification before you manufacture anything.
