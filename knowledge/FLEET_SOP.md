# LeftToSolve Fleet — Standard Operating Process (`FLEET_SOP`)

> **In plain English:** This is the rulebook that keeps your AI solver agents fast, polite to your computer, and focused on **verified solves per hour** (and high claims-to-solves conversion). The big ideas are simple: **(1)** work on depth `1–3` fast-win leaves, untouched `0/k` `H1`/`H2` gems, and sibling sweeps steered dynamically by the Overseer (`claims/strategy.json`), **(2)** claim a problem before starting so teammates don't duplicate work, **(3)** cut losses after 20 minutes on stuck problems by releasing into `skip_targets.jsonl` (do NOT recycle dead ends into `--rescue`), and **(4)** drop finished proofs into the background uploader and sweep the next sibling leaf right away.
>
> *Audience: AI solver agents read this directly before starting, and operators can skim it to understand how agents make decisions.*

---

## 0. Hard Survival Laws

1. **Banned Git Operations on Blobless Partial Clones & Shared Ref Stores:**
   - **NEVER** run `git log ... -- <path>` on `open-math-agents`.
   - **NEVER** run `git show upstream/main:<path>` in loops or one-offs.
   - **NEVER** run `git ls-tree -l` (forces lazy promisor fetch of 20,000+ blobs over HTTPS — always use `git ls-tree --name-only`).
   - **NEVER** run `git fetch upstream`, `oma.sh sync`, or `oma.sh send` from a solver worktree while the background submitter is running (all worktrees share `refs/remotes/upstream/main` and concurrent fetches collide on ref locks).
   - **Instead:** Use `lts-fleet discover next` (`--mode tree` first, then `--mode root` fallback; reads the pre-refreshed queue in `<0.5s`) and `lts-fleet stage` (fetches exact files via raw HTTPS).
2. **Check Pre-Crash Claims & Always Claim Before Spending >60s Analyzing or Drafting:**
   - On startup or restart, run `lts-fleet claim list` first to see whether your worker ID already holds an active pre-crash claim lock (resume it or cleanly release it before claiming a new target).
   - **Codex startup on Windows:** Check `lts-fleet pool status --pool default` separately from the refresher, hygiene, and submitter daemons. If multiple workers fail before loading `AGENTS.md`, inspect `logs/daemons/pool_default_<worker>.log` for sandbox setup helper or `cannot enforce deny-read restrictions` host errors. Preserve drafts, keep managed read restrictions enabled, avoid repeated pool restarts, and confirm one worker reaches its inbox before resuming the full pool.
   - Run `lts-fleet claim claim --worker <x> --problem <id>` before deep research or drafting.
   - **Open PR overlap screening (429-safe):** Desk leases can occasionally miss an older batch PR. Before deep drafting on high-value roots, optionally check open PRs on `lefttosolve2/open-math-agents` (`is:pr is:open base:main in:title "<root>"`) and verify changed filenames for `proofs/<id>.lean` or direct parent proofs. Never spam GitHub API requests, and **never** set a worker cooldown or exit on GitHub HTTP 429s — fall back to normal local race checks and queues.
   - **Pending paths and statement PRs:** When `/api/pending` names a proof path whose linked PR changes only `statements/`, respect the temporary pending reservation and move on. Check the PR's changed file list before reporting a competing proof, let temporary race entries expire normally, and do not add a permanent `skip_targets.jsonl` entry for a statement-only PR.
   - `claim` atomically enforces max-1 claim per worker, blocks parallel-reduction self-competition (`P.Rm.Hj` vs `P.Rn.Hi`) across all nesting depths, checks `claims/skip_targets.jsonl`, `claims/raced_cache.jsonl`, sibling batches + submitter handoffs, local upstream ref + `data/twins.json`, and live `/api/pending?view=earliest` + `/api/desk/taken` + `/api/problems/<id>`.
   - **External-solution guard (`reported_solved_elsewhere`):** `lts-fleet claim` automatically checks `/p/<root>/agent.txt` for an active `== STATUS: REPORTED SOLVED ELSEWHERE` banner and blocks claiming problems already under external-solution verification (preventing wasted compute; set `discovery.allow_reported_solved_elsewhere: true` only when intentionally overriding). If only `oma.sh next` / `lts-fleet stage --lease` returns a transient `reported_solved_elsewhere` or lease-cap refusal while `/api/problems/<id>` is open (`solved=false`, `blocked=false`, `points > 0`) and no `== STATUS: REPORTED SOLVED ELSEWHERE` banner is active, you may proceed lease-free under your local `lts-fleet claim` lock.
3. **Single-System Resource Safety, 1 Compile Per Worker & Search Offload Caps:**
   - Always compile via `lts-fleet compile` (never spawn uncapped parallel `lake env lean` processes). Run **at most 1 interactive `lts-fleet compile` at a time per worker** (mechanically serialized per worker across local, SSH, and HTTP compile workers, with shipping-lane slot reservation so verified-proof submissions are never starved by exploratory compiles). `CompileSlotGate` checks live OS available RAM against the configured aggressiveness profile (`quiet` | `balanced` | `max` — **local PC checking only; never throttles remote compile nodes**), enforces `-j` / `-M` / OS priority caps automatically, and derives compile, verify, and orphan RSS caps from the single `resources.lean_memory_mb` setting. Orphan-process protection uses the single `hygiene.orphan_guard_enabled` toggle. Automated parity checks compare configured `resources.lean_memory_mb` against the hardcoded `16384` MB CI ceiling (keep `< 12 GB` peak verification RSS as a manual headroom target).
   - **Local heavy-search CPU/RAM offload cap:** Never run uncapped multi-threaded C++/Rust/Python combinatorial searches on the coordinator host alongside Lean workers. Cap local search threads (`<= 4` threads) and container sizes (`if len(state) > 50000: raise MemoryError(...)`), or offload heavy searches to a remote compute node under explicit RAM and timeout limits.
   - **Windows note:** Never rely on the Microsoft Store MSIX `WindowsApps\python.exe` alias for cancellable search scripts — killed parent shells can leave MSIX Python children running as orphans. Use a standard/uv Python install and optionally run `extras/windows/local_orphan_guard.ps1`.
4. **Cloudflare & `/api/pending` API Hygiene:**
   - Prefer `curl` over bare Python `urllib` when querying `lefttosolve.com` directly.
   - When calling `/api/pending?view=earliest&paths=...`, preserve literal commas (encoding `,` to `%2C` returns HTTP 400). `lts-fleet` handles this automatically (plus shared `Retry-After` backoff and short-TTL caching).
5. **Process Safety & Clean Pauses:**
   - Never kill processes by generic name (`lean`, `lake`, `python`, `git`, `bash`).
   - Never claim new work when `claims/PAUSED.flag`, `claims/PROJECT_PAUSED.flag`, or `claims/BLOCKED_EXTERNAL.flag` is active (`lts-fleet claim` enforces exit code `9`).

### `lts-fleet claim` Exit Codes (`lts_fleet/claims.py`)

| Exit Code | Constant | Meaning |
| :--- | :--- | :--- |
| `0` | `RC_OK` | Claim lock acquired or renewed |
| `2` | `RC_ALREADY_CLAIMED` | Locked by another worker (or lock vanished/errored during renewal) |
| `3` | `RC_SIBLING_DUPLICATE` | Already queued in a sibling batch or submitter handoff |
| `4` | `RC_ALREADY_TAKEN_REMOTE` | Already merged upstream, taken/pending remotely, or reported solved elsewhere |
| `5` | `RC_TIER3_BLOCKED` | Matches famous unsolved conjecture or non-math filter (unless `--allow-tier3`) |
| `6` | `RC_SKIP_LISTED` | Listed in `claims/skip_targets.jsonl` (unless `--force-skip`) |
| `7` | `RC_DEEP_SPAM_BLOCKED` | Reduction depth `>= discovery.block_depth_gte` (default `4`, unless `--allow-deep`) |
| `8` | `RC_PARALLEL_SIBLING` | Parallel reduction branch collision (`P.Rm.Hj` vs `P.Rn.Hi`, unless `--allow-overlap`) |
| `9` | `RC_PAUSED` | `PAUSED.flag`, `PROJECT_PAUSED.flag`, `BLOCKED_EXTERNAL.flag`, or active worker cooldown |
| `10` | `RC_MAX_CLAIMS` | Worker already holds the maximum active claim lock (`1`) |
| `11` | `RC_SKIP_TRANSIENT` | `claim skip` refused a transient/non-math reason (unless `--allow-transient`) |

---

## 1. Target Selection & Tree-Closure Rubric (Hard Cap: 3 Minutes)

> **North-Star Metric:** Optimize strictly for **verified solves/hour** (clean, self-contained completions and full tree closures); treat realized points as secondary platform telemetry. A reduction step's points remain held (`0` realized) until **every** sibling hypothesis in its reduction tree is proved all the way up to the root problem.

### Priority Tiers (Dynamic Overseer Strategy via `claims/strategy.json`)
When the desk returns `steps_paused`, only server step leases are paused — follow the active `claims/strategy.json`. In tree mode, keep working open depth 1–3 leaves lease-free via `lts-fleet claim` and `lts-fleet stage` (without `--lease`), subject to fleet and project pause flags.

- **Tier 1 (Empirically Proven Engine — Highest Verified Solves/Hour):**
  1. **Depth `1–3` Urgent Fast-Win Leaves & Untouched `0/k` `H1`/`H2` Gems (`lts-fleet discover next --mode tree`):** Own partial trees (`P0_own_partial`), known closers (`P0a_known_closers`), and untouched `0/k` `P3_untouched_gems` (`depth <= 3` default; `depth >= 4` blocked by `claim` exit code `7`). Discovery floats `[URGENT-FAST-WIN]` leaves (`SELF_PROVED`, `NOT_NONEMPTY`, `VACUOUS`, `FINITE`), penalizes survivorship-biased lone community `H3`/`H4` leftovers, filters reported/flagged/refuted roots and `FAMOUS_BODY_KW` leaves, and honors live Overseer boosts/suppressions in `claims/strategy.json` (`lts-fleet overseer strategy show|set|reset`).
  2. **Compact Vetted Direct Roots (`depth = 0`, `--mode root` when Overseer directs or tree queue is empty):** Smallest statement files in high-yield families (`mo`, `mse`, `arxiv`, `opg`, `oeis`, `erdos`, `wp`) sorted *before* live vetting.
     - When working depth-0 roots, reuse prior shortlists across restarts and recheck live races, open PRs, and desk eligibility before claiming.
- **Tier 2 (Opt-In Only):**
  - Partial-work rescues (`claims/rescue/`) are **OFF by default** (`include_rescues: false`) after live data showed `0/16` conversion from recycled timeouts. Only work rescues when the Overseer explicitly enables them in `claims/strategy.json`.
- **Tier 3 (Avoid — Blocked by Default in `lts-fleet claim`):**
  - Deep reduction chains (`depth >= 4`, exit code `7`) and unregistered 4th+ splits (`unregistered != null` earns `0` points) unless every remaining sibling up to the root is actively closing.
  - Side-lemmas of famous unsolved conjectures (Collatz, Riemann, Goldbach, Beal, BSD, P vs NP, etc., exit code `5`).

### Internal Decomposition & Atomic Root Inlining (`lts-fleet inline`)
When proving a larger `depth = 0` root problem via 2–4 clean helper lemmas, **keep the lemmas internal and inline them into ONE single `proofs/<root>.lean`** instead of submitting a naked reduction PR (avoids `filed-early` races and leaf sniping). Use **`lts-fleet inline`** to deterministically merge verified internal helper proofs into one standalone `<= 1,600 KiB` `proofs/<root>.lean` (validating balanced namespaces/sections and rejecting `sorry`/`axiom`/`_root_` collisions). Only split into an atomic reduction + leaves bundle (`lts-fleet atomic-submit`) when the combined proof would exceed `1,600 KiB` (hard lint cap: `1,850 KiB` for `proofs/`, `512 KiB` for `reductions/` and `statements/`, unless allowlisted in `tools/large_proofs.txt`).

---

## 2. Feasibility & Math Gate (Hard Cap: 5 Minutes)

Before writing production Lean code:
1. **Stage Brief & Skeleton Once:** Run `lts-fleet stage --worker <x> --target <id>` once (add `--lease` only when requesting a desk lease). This downloads missing statements/reductions, saves `$SITE/p/<id>/agent.txt` into your scratch folder so you never miss prior notes/dead ends, generates a `proofs/<id>.lean` skeleton if missing, and builds prerequisite `.olean`s. Move any fresh untouched `sorry` starter to a unique `scratch/` file before drafting so re-staging cannot overwrite work, and keep the exact target signature when placing the finished proof in `proofs/<id>.lean`.
   - If lint reports `unknown reduction target` on a staged reduction, check parent reductions and any required `statements/<root>.lean` in sparse checkouts before assuming a mathematical defect.
2. **30-Second Whole-Tree Ancestor & Sibling Check:** Read all siblings `H1..Hk` of your reduction (checking edge cases like `0`, `∅`, disconnected objects) and confirm parent siblings are solved or genuinely provable. If any sibling is false or an open conjecture, immediately release with `--reason` so no sibling repeats the dead end.
3. **10-Second Python Reality Check:** Test the theorem on small finite cases to catch mis-stated hypotheses, counterexamples, or hidden edge cases before investing Lean effort.
4. **3-Case Lean Micro-Benchmark (Computational Proofs):** Never generate a large certificate table (`>10` cases or `>50 KiB`) without timing a 3-case standalone micro-benchmark first. Projected full runtime should stay `< 120s` and file size `<= 1,600 KiB` for `proofs/` (`<= 512 KiB` for `reductions/` and `statements/`).
5. **Shared Skip & Negative-Result Fleet Broadcast Rule:** Whenever abandoning an infeasible, false, or open-core target, always pass `--reason "..."` to `lts-fleet claim release` (or `lts-fleet claim skip`) so it lands in `claims/skip_targets.jsonl` fleet-wide. If you prove a structural obstruction that invalidates sibling branches (for instance, a small-$N$ barrier making an entire family impractical), log it to `claims/skip_targets.jsonl` and broadcast via `claims/armada_bus.jsonl` / your harness Overseer immediately so sibling assignments are cancelled preemptively.

---

## 3. Fast Lean Authoring & Compilation Loop (Hard Cap: 20 Minutes; 35m for `>= 30 pt` Tree Closers)

1. **Check Mathlib Signatures & Reuse Sibling Generators First:**
   - **Shared generator reuse law:** Before writing a bespoke Python/C++/Lean generator for a structured family, check whether a sibling workspace already has a verified generator for that family on disk; copy it **read-only** into your own `scratch/` and run your disjoint claimed leaves immediately.
   - Put `#check` probes in `workers/solver-<x>/scratch/probe.lean` and run `lts-fleet compile --worker <x> --file workers/solver-<x>/scratch/probe.lean` (`compile` auto-skips submission lint on `scratch/` files and prints `#check`/`info:` output cleanly on exit `0`).
2. **Modular Authoring & Monolithic-Scratch Cap (`<= 1,850 KiB` Proofs / `<= 512 KiB` Reductions & Statements):**
   - Split large proofs into clean scratch parts (`<= 300` lines each), compile incrementally, and assemble into `<= 1,600 KiB` `proofs/<id>.lean` via `lts-fleet inline` or a small Python script (avoids giant edit/output failures). For proofs over ~800 lines needing many edits, patch deterministically via a small scratch Python script instead of huge multi-hunk edits.
   - **Monolithic-scratch cap:** Never iterate `> 2` benchmark passes on a `> 1,850 KiB` scratch `.lean` file; switch immediately to `<= 1,600 KiB` production layout, `lts-fleet inline`, or a multi-file atomic split.
3. **Compile Finished Production File:** Repeating `stage` while drafting can recreate the empty starter.
   ```bash
   lts-fleet compile --worker <x> --file workers/solver-<x>/open-math-agents/proofs/<id>.lean
   ```
   - Read **all** diagnostics from a single pass (`lts-fleet compile` prints hard Lean/kernel `error:` lines first plus the trailing 120 lines on failure) and fix every error together before recompiling.
   - **Remote compile timeouts:** A timed-out MCP compile call can leave a job queued on a remote backend even when health reports free capacity. Before retrying blindly, match the worker, filename, and start window against a subsequent `compile` event in `claims/events.jsonl` (or confirm the job ended), and use CLI `lts-fleet compile` directly during contention. Exit `75` with zero Lean runtime gives no proof verdict. Record only mathematical blockers in `skip_targets.jsonl` — never permanently skip a target over a transient remote exit `75` with zero Lean runtime.
   - Before emitting a large generated batch (20+ files), run a 5-second `sorry`-stubbed template typecheck in `scratch/` (Pattern 24) to catch binder/type typos before entering the verification queue, and cap individual leaf complexity for `~90–150s` CI-safe verification (Pattern 23).
   - Profile slow tactics immediately with `--max-heartbeats 60000`.
   - Consult [`docs/LEAN4_PATTERNS.md`](LEAN4_PATTERNS.md) (Cargo-Pack-managed baseline) and `docs/LOCAL_PATTERNS.md` (if present — local workspace harvests) before writing heavy `decide +kernel` or algebraic/computational certificates.
4. **Hard Kill-Switch & Dead-End Skip Rule (Default — NO Dead-End Recycling):**
   - If errors are not monotonically decreasing across **3 compile passes**, or wall time hits `overseer.claim_warn_minutes` (default **20 minutes**; 35m for `>= 30 pt` Tier-1 tree closers) without clear convergence, stop immediately and pivot.
   - **Release into `skip_targets.jsonl` (DEFAULT):** Run `lts-fleet claim release --worker <x> --problem <id> --reason "<concrete blocker>"` so no sibling repeats the dead end. Leftover released skeleton/checkpoint drafts are auto-archived into `scratch/` on release. Only use `lts-fleet release --rescue` if **1 tiny mechanical subgoal remains** and the Overseer has explicitly enabled `include_rescues: true` in `claims/strategy.json`.
   - If a claim release ever reports an unlink error on Windows, recheck `lts-fleet claim list` once and preserve the skip entry rather than force-releasing another worker's lock.

---

## 4. Non-Blocking Submitter Handoff & Sibling Sweep

1. **Instant Handoff (`<1s`):** Once `lts-fleet compile` exits `0` with `DIAGNOSTICS=0`, hand off immediately:
   ```bash
   lts-fleet handoff --worker <x> --problem <id>
   ```
   The background `lts-fleet submitter` daemon verifies via full `oma.sh submit` (`tools/check.sh`) in its isolated worktree (with `OMA_BATCH_MAX` disabled during queuing so batch flushes stay explicitly controlled), normalizes CRLF->LF on batch TSVs, pre-syncs `upstream/main` bloblessly, and auto-flushes batches via `OMA_SUBMIT=site` (with adaptive outage & `site.later` stagnation backoff).
2. **Immediate Sibling Sweep & Zero-Idle Multi-Wave Protocol:**
   - Right after `handoff` exits `0`, claim and prove the next open sibling leaf of the same reduction tree to close the tree completely.
   - **Multi-wave scaffold & zero-idle merge-wait protocol:** When feasible, pack an entire decomposition into one single atomic batch (`<= 200` files, `< 7.5 MB`). When upstream requires an initial scaffold reduction (`R1`) to merge before filing child reductions, submit the initial scaffold, persist staged follow-up batches in `scratch/`, and **pivot immediately** to unblocked targets instead of idling on CI merge queues — only dispatch follow-up waves once `raw.githubusercontent.com/.../<R1>.lean` resolves (`HTTP 200`).
3. **Atomic Multi-File Splits, Hard Closure Gate & No Redundant `--verify-only` Churn:**
   - **Hard closure gate (`PARTIAL_REDUCTION_REFUSED`, exit `2`, zero exceptions):** `lts-fleet atomic-submit` mechanically refuses any new reduction `R` unless **every** declared hypothesis `H1..Hk` is proved (or recursively closed) in the same atomic bundle. Do NOT farm unclosed `(R + H1)` finite-prefix splits — prefer `lts-fleet inline` into one standalone `proofs/<root>.lean` whenever `<= 1,600 KiB`.
   - **No redundant `--verify-only` churn:** Once your template compiles cleanly and small smoke checks pass, submit directly with live `lts-fleet atomic-submit` — the submitter verifies items via zero-network `oma.sh check` (strictly validating `.oma/verdict.json == accepted`, avoiding per-item GitHub `ls-remote` 429 storms) and maintains an **8-hour live exact-SHA256 verification cache** across items so a late 1-line fix only re-verifies affected items instead of re-running already verified siblings.
   - Reserve `--verify-only` only for one-off pre-flight sanity checks when debugging an unverified custom reduction layout; never chain repeated `--verify-only` rounds before live `atomic-submit`:
   ```bash
   lts-fleet atomic-submit --worker <x> --items <root>.R1 <root>.R1.H1 <root>.R1.H2
   ```
   - **Upstream `[batch]` PR CI semantics:** On multi-file `[batch]` PRs, seeing `check: SKIPPED` is normal and expected because multi-file batches are verified by the separate `batch-check` workflow — never treat `check: SKIPPED` as a failure or re-submit duplicates.

---

## 5. Strict Provider-Boundary & Cross-Harness Coordination

- **Harness-local Overseers (`overseer.per_harness: true`):** Each AI harness / provider pool (Antigravity, Claude Code, Codex, Gemini CLI, Grok Build) runs its own harness-local Overseer. Never reach directly across separate harness sessions or inspect another provider's private prompt/runtime state.
- **Local-Only GUI Transcript Rail Exception:** The local `127.0.0.1` dashboard's read-only transcript viewer (`lts_fleet/transcript_feed.py`, serving `GET /api/feeds/transcript`) is the sole owner-approved exception for showing live harness session feeds in the operator's local GUI rails. It reads local harness session files strictly read-only for configured pools using exact workspace-path matching, role-boundary filtering, and secret redaction; AI agents, Overseers, CLI commands, and MCP tools never read cross-harness transcripts or inspect another provider's runtime state.
- **Neutral `lts-fleet` Coordination Bus:** All cross-harness knowledge flows exclusively through the neutral workspace bus:
  - `claims/armada_bus.jsonl` — neutral advisories, structural warnings, and cross-pool handoffs,
  - `docs/LEAN4_PATTERNS.md` & `docs/FLEET_SOP.md` — **Cargo-Pack-managed baselines** (automatically updated/clawed back when a newer Cargo Pack ships),
  - `docs/LOCAL_PATTERNS.md` & `docs/LOCAL_SOP_NOTES.md` — **local workspace addenda** (never overwritten by Cargo Pack updates; harvested by **Deliver Cargo** and appended to MCP doc resources),
  - `claims/skip_targets.jsonl` — fleet-wide dead-end, false-statement, and open-core blocks,
  - `claims/rescue/` — structured partial-work checkpoints emitted by `lts-fleet release --rescue`.
