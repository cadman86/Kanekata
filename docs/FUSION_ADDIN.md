# The Fusion add-in (KanekataBridge)

The add-in connects Kanekata with Autodesk® Fusion. It uses only the public Fusion
API and the Python standard library. The add-in's own file is part of the Kanekata installation and is covered by the Kanekata licence agreement.

## Installing

- **With the installer (recommended).** `Kanekata-Setup` and `Kanekata-Update` copy the add-in to `%APPDATA%\Autodesk\Autodesk Fusion 360\API\AddIns\KanekataBridge` and set it to run on startup. Restart Fusion after installing.
- **Manually:** reinstall with `Kanekata-Setup`, which puts the add-in back in place. In Fusion, *Utilities → Add-Ins → Scripts and Add-Ins* lists it as **KanekataBridge**; tick *Run on Startup*.

Keep only **one** copy of the add-in. If *Scripts and Add-Ins* shows two
KanekataBridge entries, remove the older one.

## Align a mesh from Fusion

1. In the **Mesh** tab, choose **Modify → Kanekata Align Mesh**.
2. Pick the mesh body (or select it before you click the button). Kanekata opens at once, with no OK to press. Fusion stays fully unlocked for side-by-side modelling while Kanekata is open; close the Kanekata window to cancel (the original body is shown again).
3. Align, repair and sketch, then press **Send to Fusion**.
4. Fusion imports:
   - the aligned mesh, named `<body>_Aligned`;
   - the datum planes, axes and points;
   - the sketches with their extrude, revolve and loft features.

   The original body is hidden, not deleted.

## The live link

When Kanekata and Fusion are both running, they connect automatically over a local
socket on `127.0.0.1` with a random token. Kanekata's status bar shows
**Fusion: connected (document name)**.

**What you can push:**

| From Kanekata | Becomes in Fusion |
|---|---|
| Sketch (Push to Fusion now) | Sketch, plus its extrude / revolve / loft; slots get tangent / equal constraints, bolt circles a dimensioned construction circle with the hole centres on it |
| Preview in Fusion (checkbox) | Temporary see-through ghost (custom graphics), nothing in the timeline; cleared when you push |
| Fitted plane | Construction plane |
| Fitted cylinder | Circle sketch + extrude (cut for holes, new body for bosses) |
| Fitted cone or sphere | Half-section sketch + revolve |
| Fillets and chamfers | Native Fillet and Chamfer features on the matching sharp edges |
| Auto-surface patch | Surface body (bicubic B-spline) |
| Alignment references | Construction planes, axes and points |

**Notes:**
- **Aligned scan.** Before the first live feature, Kanekata places the aligned scan in the design ("Kanekata scan (name)") so the features sit on it; it is replaced, not duplicated, after a re-alignment. When Kanekata was opened from *Align Mesh*, the raw body is hidden meanwhile; *Send to Fusion* replaces the live scan with the full-resolution `<body>_Aligned` mesh, and closing Kanekata without sending removes it and shows the raw body again.
- **Preview ghost.** With *Preview in Fusion* ticked, the fitted primitive and the current sketch are drawn as a see-through blue ghost (custom graphics, not in the timeline) until you push.
- **Surfaces.** A B-spline surface body is tried first; if Fusion refuses it, the patch is built as a loft through the curve net (the curve sketch is hidden) and the push message names the reason.
- **Deviation.** *Fusion → Sync Fusion deviation now* (key **D**), or saving the Fusion document when auto-sync is on, pulls the visible solid bodies back into Kanekata. They are coloured by distance to the scan: green within tolerance, warm colours where the CAD is proud of the scan.
- **Fillets and chamfers** are applied only to edges that are still sharp in Fusion. Edges your sketch already rounds are reported and skipped.
- **Errors.** If Fusion cannot build a feature (for example, a cut with no body to cut yet), the reason appears in Kanekata's status bar and nothing else in the design changes.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Status bar says "Fusion: not connected" | Make sure the add-in is running: *Scripts and Add-Ins*, KanekataBridge, **Run**. Then restart Kanekata. |
| "Kanekata Align Mesh" is missing | Restart Fusion after installing, and check that *Run on Startup* is ticked. |
| An update changed nothing in Fusion | Fusion loads the add-in at start-up: restart Fusion after every update. |
| Two KanekataBridge entries | Remove the older one. Only one copy may run. |
| A push reports an error | Read the reason in the status bar. Push the body first, then cuts and fillets. |
