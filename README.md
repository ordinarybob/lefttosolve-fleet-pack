# LeftToSolve Fleet Cargo Pack

Data-only community optimization pack for [LeftToSolve Fleet](https://github.com/ordinarybob/lefttosolve-fleet).

Contains **zero executable code** — strictly Markdown and JSON (plus SHA-pinned GitHub Actions CI security and schema checks):

- `knowledge/LEAN4_PATTERNS.md` — battle-tested Lean 4 proof-engineering and kernel-speedup patterns (auto-synced to `docs/LEAN4_PATTERNS.md`).
- `knowledge/FLEET_SOP.md` — operational guardrails, triage rules, Wedge Mode workflow, and hygiene rules (auto-synced to `docs/FLEET_SOP.md`).
- `knowledge/ANTI_PATTERNS.md` — recurring Lean 4 kernel, fleet orchestration, submission-gate, and verification traps (auto-synced to `docs/ANTI_PATTERNS.md`).
- `rules/failure_clusters.json` — declarative, ReDoS-safe failure and scratch-work classification regexes.
- `rules/discovery_priors.json` — declarative default discovery parameters and family priors.
- `rules/safety_triggers.json` — metadata-only, exact-scoped provider API safety-trigger baseline (strictly 8 anonymized keys, `incident_count >= 2`, mandatory `1..30`-day TTL on `model == "default"`, no `worker`/`session_id`/`incidents`).
- `prompts/README.md` — guidance and safety rules for proposing prompt refinements.
- `prompts/PROPOSALS.md` — landing log for accepted `prompt_refinement` proposals (manually reviewed before porting into LeftToSolve Fleet; not auto-synced via `DOC_APPLY_MAP`).
- `intake/README.md` — how community harvest submissions are screened, reviewed, and merged (`custom` target).
- `manifest.json` — pack version, `min_fleet_version` (`0.7.0`), and LF-normalized SHA-256 digests and byte counts for every canonical file.

## CI Workflows (SHA-Pinned Actions)

All five workflows under `.github/workflows/` pin GitHub Actions to verified 40-char commit SHAs:

- `security-gate.yml` — repo-wide allowlist, git-mode (`160000`/`120000` rejected), reverse manifest coverage, recursive JSON-escape, privacy/secret, hidden Unicode/tag, URL (`https://` only), Lean tokenizer, and `rules/*.json` schema checks on `push`, `pull_request`, `workflow_call`, and `issues` (`opened`, `edited`, `labeled`).
- `lean-pattern-check.yml` — static Lean 4 tokenizer screening (including interpolated/raw strings) and fail-closed isolated Docker compilation/axiom checks on PRs and `deliver-cargo` issues (including JSON bundles).
- `adversarial-review.yml` — optional cloud LLM adversarial review (escalates oversized payloads to `needs_human`; prints `lts-fleet pack review --issue <N>` when no secret is configured).
- `aggregate-pack.yml` — manual `workflow_dispatch` consolidation of `approved-for-pack` (non-`security-flagged`, unedited-since-approval) bundles into a draft PR.
- `release-pack.yml` — gates GitHub Release publishing on `security-gate.yml` plus strict tag/manifest checks, and sets `--latest` only when the tag is at least the highest existing non-prerelease semver tag.

## 3-Gate Security Model

Because AI solvers read Markdown knowledge files and prompts directly, **every optimization submission is treated as untrusted input until reviewed**:

1. **Client-side (`Deliver Cargo` modal in LeftToSolve Fleet):** Local read-only scan → user selection and editing (**Litigate**) → automatic path, host, IP, email, token, and Unicode scrubbing (**Sanitize**) → full payload preview (**Review**) → explicit click to upload (**Upload**). Nothing leaves a user's machine silently.
2. **Automated CI Gate (`.github/workflows/security-gate.yml`):**
   - Rejects symlinks, submodules, unexpected paths, and non-data files outside `.md`, `.json`, `LICENSE`, `.gitignore`, `.gitattributes`, and `.github/**/*.yml`.
   - Verifies JSON validity, `rules/*.json` schemas, recursive JSON escapes, and complete bidirectional `manifest.json` LF-normalized SHA-256 digests on every push, PR, and release.
   - Scans files, PRs, and `deliver-cargo` issues (`opened`, `edited`, `labeled`) for privacy leaks, secrets, hidden Unicode/bidi/tag characters, prompt-injection overrides, dangerous shell/credential commands, untrusted or non-HTTPS URLs, and banned Lean constructs (without warning-word suppression inside Lean fences).
3. **Maintainer Review Before Consolidation:** Community submissions land as labeled intake issues (`needs-security-review` or `security-flagged`) and are **never** auto-merged or auto-applied.
