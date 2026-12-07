# Legal notes

This page is a plain-language summary. The [licence agreement](../LICENSE.txt) and
[THIRD_PARTY_NOTICES.txt](../THIRD_PARTY_NOTICES.txt) are what legally apply.

## Licence of Kanekata

Kanekata is **closed-source freeware**:

- Anyone may install and use it free of charge, for personal and commercial work, on any
  number of computers. The models and files you make with it are yours.
- The official, unmodified installers may be shared free of charge.
- It may not be decompiled, modified, resold, or bundled into another commercial product
  without written permission.
- It comes **as is**, without warranty (licence sections 6 and 7).

## Open-source components

The installer contains a private copy of Python and open-source packages (NumPy, SciPy,
VTK, Open3D, trimesh, Qt for Python and others). Each keeps its own licence, listed with
full texts in THIRD_PARTY_NOTICES.txt; the Kanekata licence does not limit your rights
under them. All bundled packages use permissive licences (MIT, BSD, Apache-2.0, PSF,
MPL-2.0, ISC) except **Qt for Python (PySide6, shiboken6)**, which is used under the
**GNU LGPL v3.0**:

- the Qt libraries are separate, unmodified, dynamically loaded files in
  `runtime\Lib\site-packages\PySide6` and `\shiboken6`, which you may replace with your
  own compatible build;
- only Qt modules that are available under the LGPL are shipped;
- their source code is available from the Qt project (links in THIRD_PARTY_NOTICES.txt),
  and on request through the project's GitHub issues for at least three years after a
  release.

No GPL or AGPL licensed component is included.

## The Kanekata name and logo

"Kanekata" and the Kanekata logo are trademarks of the project owner and are not
licensed by the licence agreement. They may not be used for other or modified software,
or to suggest endorsement, without written permission. See
[TRADEMARKS.md](../TRADEMARKS.md).

## Autodesk and other trademarks

Kanekata™ is an independent third-party co-pilot for Autodesk® Fusion™ and is not
affiliated with, endorsed by, or sponsored by Autodesk, Inc. Autodesk and Fusion are
registered trademarks or trademarks of Autodesk, Inc., and/or its subsidiaries and/or
affiliates in the USA and/or other countries.

Kanekata is described as "Kanekata for Autodesk Fusion". It works with all tiers of
Autodesk Fusion (Personal, Commercial and Education) using standard public Fusion API
modelling commands; you need your own valid Fusion licence. Scanner brands (Revopoint,
Creality, Einstar and others) are named only to describe compatibility.

## Privacy

Kanekata:
- has no telemetry, analytics, accounts or online licence check;
- reads and writes files only where you tell it to, plus its own settings and autosave in `%LOCALAPPDATA%\Kanekata`;
- runs the Fusion live link on `127.0.0.1` only, with a random per-session token, so other computers cannot connect;
- makes one network request of its own: the update check, which reads the public list of Kanekata releases from GitHub (`api.github.com`). No information about you or your scans is sent, and it can be turned off in *Settings*;
- builds a bug-report zip only when you press *Report Bug*. The zip stays on your computer; you decide whether to attach it to a GitHub issue.

## Disclaimer

Kanekata is provided "as is", without warranty of any kind, and without liability for
damages (licence sections 6 and 7). Geometry made from scans contains scanning and
fitting error. Check critical dimensions against the physical part or the original
specification before you manufacture anything.

## Reporting problems

Bugs and permission requests: https://github.com/cadman86/Kanekata/issues.
Security issues: see [SECURITY.md](../SECURITY.md).
