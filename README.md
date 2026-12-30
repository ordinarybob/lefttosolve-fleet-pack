# LeftToSolve Fleet Knowledge Pack

Data-only community optimization pack for [LeftToSolve Fleet](https://github.com/ordinarybob/lefttosolve-fleet).

Contains **zero executable code** — strictly Markdown and JSON (plus GitHub Actions CI security checks):

- `knowledge/LEAN4_PATTERNS.md` — verified Lean 4 proof-engineering and kernel-speedup patterns.
- `knowledge/FLEET_SOP.md` — operational guardrails, triage rules, and workflow hygiene.
- `rules/failure_clusters.json` — declarative failure and scratch-work classification regexes.
- `rules/discovery_priors.json` — declarative default discovery settings and family priors.
- `prompts/README.md` — guidance for proposing prompt refinements.
- `intake/README.md` — how community harvest submissions are reviewed and merged.
- `manifest.json` — pack version, minimum Fleet version, and SHA-256 digests for every canonical file.

## 3-Gate Security Model

Because AI solvers read Markdown knowledge files and prompts directly, **every optimization submission is treated as untrusted input until reviewed**:

1. **Client-side (`Harvest Optimizations` modal in LeftToSolve Fleet):** Local read-only scan → user selection and editing (**Litigate**) → automatic path, host, IP, email, token, and Unicode scrubbing (**Sanitize**) → full payload preview (**Review**) → explicit click to upload (**Upload**). Nothing leaves a user's machine silently.
2. **Automated CI Gate (`.github/workflows/security-gate.yml`):**
   - Blocks any symlink or non-data file outside `.md`, `.json`, `LICENSE`, `.gitignore`, and `.github/**/*.yml`.
   - Verifies JSON validity and `manifest.json` SHA-256 digests on every push and pull request.
   - Scans commits, PRs, and `optimization-harvest` issues for privacy leaks, secrets, hidden Unicode/bidi control characters, prompt-injection overrides, dangerous shell/credential commands, untrusted external URLs, and unguarded banned Lean shortcuts.
3. **Maintainer Review Before Consolidation:** Community submissions land as labeled intake issues (`needs-security-review` or `security-flagged`) and are **never** auto-merged or auto-applied.
