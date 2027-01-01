# LeftToSolve Fleet — Known Anti-Patterns (`ANTI_PATTERNS`)

> **Core Principle:** Every problem is either solved or unsolved. Differences in outcome come from diligence, tactics and methodology, and orchestration coherency — never from subjective labels about how easy or intractable a problem appears.

This managed Cargo Pack document catalogs recurring, falsifiable failure traps across Lean 4 kernel checking, fleet orchestration, submission gates, and verification loops. Positive proof techniques belong in `knowledge/LEAN4_PATTERNS.md`; operating procedures belong in `knowledge/FLEET_SOP.md`.

## Managed-vs-Local Split

- `knowledge/ANTI_PATTERNS.md` is the managed baseline synced into workspace `docs/ANTI_PATTERNS.md`.
- Local operator-authored notes live in `docs/LOCAL_ANTI_PATTERNS.md` and are never overwritten by pack updates.
- When serving `lts://docs/anti-patterns`, the runtime appends `docs/LOCAL_ANTI_PATTERNS.md` (if present) after the managed baseline.
- Retracted or corrected entries in newer Cargo Pack releases claw back automatically on pack update.

## Entry Format

```markdown
### AP-XXX: <Concise trap title>
- **Class:** `lean-kernel` | `fleet-ops` | `submission-gate` | `verification`
- **Symptom:** Observable error, timeout, exit code, or wasted loop signature.
- **Root cause:** Mechanical reason the approach fails.
- **Do instead:** Concrete replacement action or command.
- **Verified by:** Commit, log pattern, or CI check that detects/prevents recurrence.
```

---

## Lean 4 Kernel & Proof Traps

### AP-001: Running `decide` over tables exceeding ~1,500 rows
- **Class:** `lean-kernel`
- **Symptom:** Lean kernel timeout, heartbeat exhaustion, or peak RSS spike past 10-16 GiB during `decide` or `decide +kernel` over a large flat list or lookup table.
- **Root cause:** Kernel reduction expands the entire table structure and boolean predicate in memory at once without native compiled execution or incremental heap release.
- **Do instead:** Chunk the certificate into bounded sequential stages (such as `PLift`-wrapped `decide +kernel` chunks), compress rows into bit-packed `Nat` values checked with native GMP `/` and `%`, or prove the claim structurally with reusable helper lemmas.
- **Verified by:** `lts-fleet compile` peak-RSS monitoring and the `< 12 GB` CI runner verification headroom target (see `knowledge/LEAN4_PATTERNS.md` Patterns 7, 17, and 25).

### AP-002: Calling `List.range` inside `decide`
- **Class:** `lean-kernel`
- **Symptom:** Quadratic or unbounded kernel unfolding, `maxRecDepth` errors, or steep slowdowns when checking a finite sweep built with `List.range` inside `decide` / `decide +kernel`.
- **Root cause:** `List.range` constructs and traverses linked-list cons cells step-by-step under call-by-name kernel reduction, creating large intermediate terms and linear-depth recursion stacks.
- **Do instead:** Replace `List.range` checks with direct structural-fuel recursion, balanced binary-tree `Fin` indexing, or bit-packed row masks verified via `Nat.div` / `Nat.mod` power-of-2 splits and `Nat.testBit` bridges.
- **Verified by:** 3-case micro-benchmark timing before bulk emission and `knowledge/LEAN4_PATTERNS.md` Patterns 8, 15, and 23.

### AP-003: Uncontrolled `whnf` blowups from unfolding large transparent definitions
- **Class:** `lean-kernel`
- **Symptom:** `isDefEq` or `whnf` stalls past 200,000 heartbeats or triggers excessive memory consumption during `simp`, `rfl`, or definitional equality checks on short proofs.
- **Root cause:** Transparent auxiliary terms built from `Fin`, `Finset`, `Multiset.dedup`, or repeated local `let` bindings are eagerly unfolded and substituted by Lean's elaborator and kernel during type checking.
- **Do instead:** Hoist shared subexpressions to top-level `def`s, encapsulate heavy auxiliary constructions behind `Classical.choose` with small characterizing spec lemmas, and rewrite strictly through those lemmas. Do **not** use `opaque` definitions — fleet soundness scanners reject `opaque`.
- **Verified by:** `lts-fleet compile` heartbeat/memory diagnostics, fleet Lean soundness scanning, and `knowledge/LEAN4_PATTERNS.md` Patterns 2, 10, and 26.

---

## Fleet, Orchestration & Verification Traps

### AP-004: Degenerate prefix peel-offs and trivial reductions
- **Class:** `submission-gate`
- **Symptom:** `lts-fleet atomic-submit` exits with code `2` and `DEGENERATE_REDUCTION_REFUSED`.
- **Root cause:** The proposed partial reduction re-wraps a single hypothesis, splits off a tautological `True` leaf, or peels off a small finite prefix while leaving the complementary tail unreduced.
- **Do instead:** Inline compact 2-4 helper proofs into a standalone root proof with `lts-fleet inline`, or submit a genuine structural decomposition with at least two materially simpler sub-lemmas whose hypotheses cleanly divide the remaining work.
- **Verified by:** `DEGENERATE_REDUCTION_REFUSED` mechanical gate in `lts-fleet atomic-submit` (exit `2`).

### AP-005: False-positive permanent skipping from subjective prose or negated phrases
- **Class:** `fleet-ops`
- **Symptom:** An unsolved, valid problem is permanently blacklisted in `claims/skip_targets.jsonl` after a failed attempt, a negated phrase (such as "no counterexample found"), or an approach barrier note.
- **Root cause:** Conflating subjective difficulty assessments, non-defect barriers, or negated text matches with objective defects (`false`, banned `sorryAx` taint, `ZFC`-independent, `misstated`, or `OOM`).
- **Do instead:** Log non-defect barriers, timeouts, and negated observations via `lts-fleet claim release` into `claims/attempt_notes.jsonl` (progressive 2h -> 6h -> 24h cooldown) or preserve compiled helpers with `--rescue`; reserve `claims/skip_targets.jsonl` strictly for verified objective defects.
- **Verified by:** `RC_SKIP_TRANSIENT` (exit `11`) enforcement in `lts-fleet claim skip` and structured `attempt_notes.jsonl` routing.

### AP-006: Staging or editing target files without holding an atomic claim
- **Class:** `fleet-ops`
- **Symptom:** Duplicate effort across sibling workers, parallel-branch collisions (`P.Rm.Hj` vs `P.Rn.Hi`), overwritten scratch or proof drafts, or wasted compiles on targets already pending remotely.
- **Root cause:** Running `lts-fleet stage`, drafting, or editing `proofs/<id>.lean` before acquiring the atomic lock via `lts-fleet claim claim`.
- **Do instead:** Always run `lts-fleet claim list` after restarts and acquire `lts-fleet claim claim --worker <x> --problem <id>` (exit `0`) before spending more than 60 seconds analyzing, staging, or editing target files; release promptly on pivot or completion.
- **Verified by:** Atomic lock checks and exit codes (`RC_ALREADY_CLAIMED=2`, `RC_PARALLEL_SIBLING=8`, `RC_MAX_CLAIMS=10`) in `lts-fleet claim`.

### AP-007: Treating GitHub or LeftToSolve `HTTP 429` as AI provider cooldowns
- **Class:** `fleet-ops`
- **Symptom:** Workers stop claiming work, exit prematurely, or enter multi-hour AI quota cooldowns after an upstream GitHub API or LeftToSolve endpoint returns `HTTP 429`.
- **Root cause:** Confusing transient upstream HTTP rate limits with model-provider quota exhaustion.
- **Do instead:** Honor shared `Retry-After` backoff and short-TTL caching on upstream HTTP endpoints, fall back to the pre-refreshed local queue (`lts-fleet discover next`), and never place an AI worker on quota cooldown or permanent skip over HTTP 429 responses.
- **Verified by:** Upstream rate-limit separation in `lts-fleet` HTTP helpers and `claims/events.jsonl` cooldown audit rules.

### AP-008: Zero-compile queue shopping, private `seen.txt` lists, or sleep-poll scripts
- **Class:** `fleet-ops`
- **Symptom:** Active workers burn turns browsing queues without compiling Lean, hide valid targets inside private `seen.txt` files, or launch background sleep/poll loops watching remote endpoints or worker state.
- **Root cause:** Ad-hoc local suppression and busy-wait polling bypass the shared atomic queue, starve real proof progress, and break multi-worker coordination visibility.
- **Do instead:** Pull the next target directly from `lts-fleet discover next`, record objective defects or barriers exclusively on the neutral bus (`skip_targets.jsonl`, `attempt_notes.jsonl`, or `claims/rescue/`), execute a real compile or bounded check promptly, and rely on reactive wakeups/daemons rather than shell sleep-poll loops.
- **Verified by:** Hygiene telemetry zero-compile detection and Wedge Mode gridlock trigger monitoring.

### AP-009: Redundant `--verify-only` loops on unchanged proofs or unblocked submissions
- **Class:** `verification`
- **Symptom:** Repeated `lts-fleet atomic-submit --verify-only` invocations on identical proof files or normal submissions that already pass live verification, consuming compile slots and delaying handoffs.
- **Root cause:** Re-running full verification manually instead of relying on the live exact-SHA256 verification cache and the submitter daemon's isolated verification pass.
- **Do instead:** Hand off verified single proofs immediately via `lts-fleet handoff`, run live `lts-fleet atomic-submit` (which caches exact SHA-256 verification results for 8 hours so only changed files re-verify), and reserve `--verify-only` for one-off checks on unverified custom reduction layouts.
- **Verified by:** Exact-SHA256 verification cache hits in `lts-fleet atomic-submit` and `claims/events.jsonl` submission audit.

### AP-010: Speculative safety or topic keyword bans replacing API-level `safety_triggers`
- **Class:** `fleet-ops`
- **Symptom:** Valid mathematics problems are silently blocked across every harness and model simply because a statement, docstring, or prose note contains a sensitive-sounding word.
- **Root cause:** Using broad, static topic-keyword heuristics instead of structured provider API refusal telemetry scoped to the specific target, harness, and model that actually refused it.
- **Do instead:** Track refusals strictly via API-level incidents in `claims/safety_triggers.jsonl` and curated metadata-only baseline entries in workspace `pack/rules/safety_triggers.json` (stored at `rules/safety_triggers.json` in the Cargo Pack repo; strictly 8 keys with `incident_count >= 2`, no `worker`/`session_id`/`incidents`, and mandatory `1..30`-day TTL when `model == "default"`), allowing other harnesses/models and explicit `--allow-tier3` re-tests to proceed.
- **Verified by:** Deterministic schema validation of `rules/safety_triggers.json` in pack CI (`security-gate.yml` and `release-pack.yml`) and exact-tuple filtering in `lts-fleet claim`.
