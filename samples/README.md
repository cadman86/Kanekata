# Sample scans

Two small test scans to try Kanekata within a couple of minutes of installing.
Both are **synthetic**: they are modelled shapes with scanner-like noise (about 0.02 mm),
and an arbitrary position and rotation so that alignment has real work to do. The bracket
is closed all round, like a scan merged from two sides. They are not scans of a real product.

| File | What it is | Try this |
|---|---|---|
| `bracket_scan.ply` | Prismatic angle bracket: two legs, two gussets, four Ø8 and two Ø6.5 holes (60 × 88 × 70 mm) | **Align** → Auto align → Accept. Then **Primitives**: paint a leg face and fit a plane, smart-grow a hole and fit a cylinder. With Fusion or FreeCAD open, push them and run the CAD-vs-scan deviation. |
| `organic_scan.ply` | Smooth palm-sized shell with a flat sole (about 100 × 72 × 40 mm) | **Align** on the sole, then **Auto-surface** the top to get B-spline patches, and push them to Fusion. |

Open a sample with **Open** (Ctrl+O) in Kanekata, or drag it onto the Kanekata shortcut.

The sample files are released under CC0 1.0 (public domain); use them for anything.
