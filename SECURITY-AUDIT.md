# Security review — 2026-12-10

This updates the existing security PR. These changes have not been merged into the default branch. OSV advisory ranges were matched locally against lockfiles; no dependency inventory was uploaded to npm. Counts are advisory matches per package path, including development dependencies, not unique CVEs. High/moderate/low findings remain.

## angular-basics

Critical matches: 2 → 0. Remaining counts: {"HIGH": 30, "MODERATE": 32, "LOW": 4}.
Updates: cross-spawn, websocket-driver, tar.

- Resolved `cross-spawn` match: https://github.com/advisories/GHSA-ghv9-86vm-4v8m
- Resolved `websocket-driver` match: https://github.com/advisories/GHSA-v36f-rjg3-3v46

Build result: `{   "project": "angular-basics",   "manifest_sha256": "5c7490fc5f00d07d831656e53903af797b9d135e4d8407283f29671803c62035",   "lock_sha256": "5a9c83fb8f2a1ba9483e6ba824b8a59cc64a645df24ff4ce14ec52bf9730f375",   "install_exit": 0,   "build_exit": 0 }`.

Validation uses npm installs with --ignore-scripts --legacy-peer-deps --no-audit. Legacy web builds use Node.js 24 and NODE_OPTIONS=--openssl-legacy-provider. Private applications are tested without publishing inventory data. Browser E2E, signed native releases and real external email/API delivery are not certified.
