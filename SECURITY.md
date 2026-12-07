# Security policy

Please report security problems **privately**. Use this repository's
*Security → Report a vulnerability* page (GitHub private vulnerability reporting).
Do not open a public issue for them.

Security fixes go into the latest release only.

**What Kanekata exposes:**
- **Fusion live link.** A local TCP socket bound to `127.0.0.1` only, on a random port, with a random per-session token. It accepts mesh and feature data in JSON and never executes received code.
- **Session files (`.kanekata`).** Zip archives of JSON and NumPy arrays, loaded with `allow_pickle=False` and a class allow-list. Old pickle-based sessions from early versions open only after an explicit warning. Open those only if you made them yourself.
