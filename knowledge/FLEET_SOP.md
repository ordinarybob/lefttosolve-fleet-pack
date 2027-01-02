# LeftToSolve Fleet — Standard Operating Process (`FLEET_SOP`)

> **In plain English:** This rulebook keeps AI solver agents rigorous, resource-safe, and cumulative across attempts. The core principles are: **(1)** work unsolved problems systematically through direct closures, genuine structural decompositions, and preserved helper lemmas — never dismiss problems with subjective labels, **(2)** read prior upstream notes (`agent.txt`), fleet attempt notes (`fleet_notes.md`), and open rescue checkpoints before drafting so work builds forward, **(3)** reserve permanent skips strictly for objective defects (`false`, `sorryAx`, `ZFC`-independent, `misstated`, `OOM`), logging non-defect barriers to `attempt_notes.jsonl` with a short progressive cooldown, and **(4)** hand off verified proofs immediately and sweep remaining siblings to close trees.
>
> *Audience: AI solver agents read this directly before starting, and operators can skim it to understand how agents make decisions.*

---

## 0. Hard Survival Laws

1. **Banned Git Operations on Blobless Partial Clones & Shared Ref Stores:**
   - **NEVER** run `git log ... -- <path>` on `open-math-agents`.
   - **NEVER** run `git show upstream/main:<path>` in loops or one-offs.
   - **NEVER** run `git ls-tree -l` (forces lazy promisor fetch of 20,000+ blobs over HTTPS — always use `git ls-tree --name-only`).
   - **NEVER** run `git fetch upstream`, `oma.sh sync`, or `oma.sh send` from a solver worktree while the background submitter is running (all worktrees share `refs/remotes/upstream/main` and concurrent fetches collide on ref locks).
   - **Instead:** Use `lts-fleet discover next` (reads the pre-refreshed queue in `<0.5s`) and `lts-fleet stage` (fetches exact files via raw HTTPS and surfaces prior notes).
2. **Check Pre-Crash Claims & Always Claim Before Spending >60s Analyzing or Drafting:**
   - On startup or restart, run `lts-fleet claim list` first to see whether your worker ID already holds an active pre-crash claim lock (resume it or cleanly release it before claiming a new target).
   - **Codex startup on Windows:** Check `lts-fleet pool status --pool default` separately from the refresher, hygiene, and submitter daemons. If multiple workers fail before loading `AGENTS.md`, inspect `logs/daemons/pool_default_<worker>.log` for sandbox setup helper or `cannot enforce deny-read restrictions` host errors. Preserve drafts, keep managed read restrictions enabled, avoid repeated pool restarts, and confirm one worker reaches its inbox before resuming the full pool.
   - Run `lts-fleet claim claim --worker <x> --problem <id>` before deep research or drafting.
   - **Open PR overlap screening (429-safe):** Before deep drafting on high-value roots, optionally check open PRs on `lefttosolve2/open-math-agents` (`is:pr is:open base:main in:title "<root>"`) and verify changed filenames for `proofs/<id>.lean` or direct parent proofs. Never spam GitHub API requests, and **never** set a worker cooldown or exit on GitHub HTTP 429s — fall back to normal local race checks and queues.
   - **Pre-claim anti-churn screening:** Read `claims/attempt_notes.jsonl` and parent docstrings for up to 3 top candidates before calling `claim` so you skip already-noted open-conjecture tails without claim-release churn loops. Do not claim a leaf solely to inspect it, and aim to hold each claimed closable target long enough to compile real progress.
   - **Correction ancestor statements (`-c2+`):** Check whether the target is a corrected `-c2+` statement before drafting, verify against the exact corrected target (and open PR duplicates), and prefer atomic bundles when a newly added statement is not yet present on the remote checker checkout.
   - **Pending paths and statement PRs:** When `/api/pending` names a proof path whose linked PR changes only `statements/`, respect the temporary pending reservation and move on. Do not add a permanent `skip_targets.jsonl` entry for a statement-only or open-PR reservation (open PRs route to TTL `raced_cache.jsonl`).
   - `claim` atomically enforces max-1 claim per worker, blocks parallel-reduction self-competition (`P.Rm.Hj` vs `P.Rn.Hi`) across all nesting depths, checks `claims/skip_targets.jsonl` (objective defects only), `claims/attempt_notes.jsonl` (progressive 2h/6h/24h cooldown unless an open helper-bearing rescue exists), `claims/raced_cache.jsonl`, sibling batches + submitter handoffs, local upstream ref + `data/twins.json`, and live `/api/pending?view=earliest` + `/api/desk/taken` + `/api/problems/<id>`.
   - **External-solution guard (`reported_solved_elsewhere`):** `lts-fleet claim` automatically checks `/p/<root>/agent.txt` for an active `== STATUS: REPORTED SOLVED ELSEWHERE` banner (override only intentionally via `discovery.allow_reported_solved_elsewhere: true`). If only `oma.sh next` / `lts-fleet stage --lease` returns `steps_paused`, `reported_solved_elsewhere`, or lease-cap refusal while `/api/problems/<id>` is open (`solved=false`, `blocked=false`), proceed lease-free under your local `lts-fleet claim` lock.
3. **Single-System Resource Safety, 1 Compile Per Worker & Search Offload Caps:**
   - Always compile via `lts-fleet compile` (never spawn uncapped parallel `lake env lean` processes). Run **at most 1 interactive `lts-fleet compile` at a time per worker** (mechanically serialized per worker across local, SSH, and HTTP compile workers, with shipping-lane slot reservation so verified-proof submissions are never starved by exploratory compiles). `CompileSlotGate` checks live OS available RAM against the configured aggressiveness profile (`quiet` | `balanced` | `max` — **local PC checking only; never throttles remote compile nodes**), enforces `-j` / `-M` / OS priority caps automatically, and derives compile, verify, and orphan RSS caps from `resources.lean_memory_mb`. Automated parity checks compare configured `resources.lean_memory_mb` against the hardcoded `16384` MB CI ceiling (keep `< 12 GB` peak verification RSS as a manual headroom target).
   - **Local heavy-search CPU/RAM offload cap:** Cap local search threads (`<= 4` threads) and container sizes (`if len(state) > 50000: raise MemoryError(...)`), or offload heavy searches to a remote compute node under explicit RAM and timeout limits.
   - **Windows note:** Never rely on the Microsoft Store MSIX `WindowsApps\python.exe` alias for cancellable search scripts — killed parent shells can leave MSIX Python children running as orphans. Use a standard/uv Python install and optionally run `extras/windows/local_orphan_guard.ps1` (guards rooted `.py` script launches only, not relative launches or inline `-c` invocations).
4. **Cloudflare & `/api/pending` API Hygiene:**
   - Prefer `curl` over bare Python `urllib` when querying `lefttosolve.com` directly.
   - Preserve literal commas in `/api/pending?view=earliest&paths=...` (encoding `,` to `%2C` returns HTTP 400). `lts-fleet` handles this automatically (plus shared `Retry-After` backoff and short-TTL caching).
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
| `5` | `RC_TIER3_BLOCKED` | Matches explicit operator `discovery.exclude_keywords` or an active exact-scoped `safety_triggers` block (unless `--allow-tier3`) |
| `6` | `RC_SKIP_LISTED` | Objective defect in `claims/skip_targets.jsonl` OR active attempt-note cooldown in `claims/attempt_notes.jsonl` (unless `--force-skip` or helper-bearing rescue exists) |
| `7` | `RC_DEEP_SPAM_BLOCKED` | Reduction depth `>= discovery.block_depth_gte` (default `4`, unless `--allow-deep` or near-closure tree) |
| `8` | `RC_PARALLEL_SIBLING` | Parallel reduction branch collision (`P.Rm.Hj` vs `P.Rn.Hi`, unless `--allow-overlap`) |
| `9` | `RC_PAUSED` | `PAUSED.flag`, `PROJECT_PAUSED.flag`, `BLOCKED_EXTERNAL.flag`, or active worker cooldown |
| `10` | `RC_MAX_CLAIMS` | Worker already holds the maximum active claim lock (`1`) |
| `11` | `RC_SKIP_TRANSIENT` | `claim skip` refused a transient, non-defect, or non-objective reason (unless `--allow-transient`) |

---

## 1. Target Selection, Objective Filtering & Continuity

> **Core Principle:** Every problem is either solved or unsolved. The queue orders work objectively to maximize cumulative verified progress and tree closures — never by subjective difficulty labels.

- **No Subjective Exclusions:** Valid mathematical problems are never hidden by fame or raw difficulty scores. Only active exact-scoped `safety_triggers` blocks (plus any explicit operator-configured `discovery.exclude_keywords`) block targets by default.
- **Scoped `safety_triggers`:** Workspace `pack/rules/safety_triggers.json` (Cargo-Pack-managed metadata-only baseline; `rules/safety_triggers.json` in the Cargo Pack repo) and `claims/safety_triggers.jsonl` (local append log) apply temporary exact `(target_id, harness, model)` blocks triggered **only** by `>= 2` independent API-level refusals — never solver prose or topic keywords. Entries on `"default"` model aliases carry a mandatory `1..30`-day TTL (default `30` days). Auto-widening to `root_statement` triggers only after `>= 2` distinct targets under the same root trigger on the same `(harness, model)`. Pass `--allow-tier3` to override explicitly.
- **`steps_paused` Behavior:** When `/api/desk/next` reports `steps_paused`, only optional server desk leases are paused. Both `tree` and `root` queues remain live and submittable lease-free via `lts-fleet claim` and `lts-fleet stage` (without `--lease`). Reduced roots remain visible in `root` queue behind unsplit roots.
- **Helper-Bearing Rescue Checkpoints (ON by Default):** `include_rescues: true` surfaces open `claims/rescue/` bundles that contain at least 1 verified compiled helper lemma (`proven_helper_count >= 1`) so teams build directly on proven Lean progress. Helper-bearing rescues bypass attempt-note cooldowns automatically.
- **Priority Ordering (Overseer-Steered via `claims/strategy.json`):**
  1. Own partial trees (`P0_own_partial`) and near-closure trees (`P0a_known_closers`), plus verified helper-bearing rescues (`claims/rescue/`).
  2. Active reduction leaves (`--mode tree`) and compact unsplit roots (`--mode root` / `both`), ordered objectively by verified boundedness/compactness tags (strict `FINITE` detection excludes unbounded quantifiers, large exponents/constants, and `Fin > 32`), in-flight batch exclusion (never re-queuing roots already in `sent.tsv`), and closed-loop family telemetry weights.
  3. Deep reduction chains (`depth >= block_depth_gte`) are allowed automatically for near-closure trees (`allow_deep_closers`) or via Overseer strategy tuning.

### Closed-Only Submissions & Internal Decomposition
- **Closed-only submission gate:** Every submission to LeftToSolve must close its target completely — a direct root proof (`proofs/<root>.lean`), a true last-leaf closure, or a complete atomic bundle closing **all** declared `H1..Hk` sub-lemmas. Unclosed partial reductions (including 2/3 or 3/4 textbook setup ramps parked in front of an open conjecture) and degenerate splits (single-hypothesis re-wraps, tautological `True` leaves, bare connective re-packs, or small finite-prefix peel-offs) are refused by `lts-fleet atomic-submit` (exit `2`).
- **Inline when compact (`lts-fleet inline`):** When a `depth = 0` root proof uses 2–4 clean helper lemmas totaling `<= 1,600 KiB`, inline them deterministically into one standalone `proofs/<root>.lean` (validates balanced namespaces/sections and rejects `sorry`/`axiom`/`_root_` collisions).
- **Checkpoint unfinished progress locally (`--rescue`):** When a proof does not close in one pass but `>= 1` non-trivial helper lemma compiled cleanly, save it via `lts-fleet claim release --rescue` (within the active open-rescue cap, default `150`). If the rescue cap is reached and no lower-priority slot can be freed, keep the verified helper file in `scratch/` and record its path and `breaks_at` note on release:
  - **Routine hygiene pruning:** Removes only unlocked rescues whose target or ancestor has a verified objective defect (or is already solved/merged) or that have zero proven helpers past 36h — it **never** deletes valid, defect-free helper-bearing rescues solely for age while under the `150` open-rescue cap.
  - **150-cap automatic eviction:** Only when the `150` open-rescue cap is exceeded does automatic eviction free slots, strictly in order: (1) objectively defective or solved targets, (2) zero-helper bundles, (3) lowest-value oldest unclaimed bundles (fewest helpers, deepest, oldest) while logging evicted IDs and a compact salvage note.
  - **Blind Critic & operator pruning:** Blind Critic `STALE_SETUP_NOISE` verdicts record zero-cooldown advisory notes (never auto-deleting open rescue `.lean` files). Explicit operator `lts-fleet rescue prune` supports `--dry-run` and `--defect-only`, and requires `--force` below 1 hour.

---

## 2. Feasibility, Prior-Notes Continuity & Objective Skip Rules (Hard Cap: 5 Minutes)

Before writing production Lean code:
1. **Stage Once & Read All Prior Context:** Run `lts-fleet stage --worker <x> --target <id>` (add `--lease` only when requesting an optional desk lease). Staging downloads missing statements/reductions, saves `$SITE/p/<id>/agent.txt` into `scratch/`, writes any prior fleet attempt notes from `claims/attempt_notes.jsonl` to `scratch/<id>.fleet_notes.md`, hydrates any open rescue checkpoint into `proofs/<id>.lean`, generates a starter skeleton if missing, and builds prerequisite `.olean`s. Move any fresh untouched `sorry` starter to a unique `scratch/` file before drafting so re-staging cannot overwrite work.
   - If lint reports `unknown reduction target`, check parent reductions and required `statements/<root>.lean` in sparse checkouts before assuming a statement defect.
2. **Sibling & Ancestor Check:** Read all siblings `H1..Hk` of your reduction (checking edge cases like `0`, `∅`, disconnected objects) and parent reduction definitions. If an objective defect breaks the target (`false`/CEX on a reduction leaf, `sorryAx_tainted`, `misstated`/`unfaithful`, `ZFC`-independent), record that exact objective defect so it lands in `skip_targets.jsonl` (for a false **root**, submit `OMA.disproof`).
3. **10-Second Python Reality Check:** Test small finite cases to verify the formal statement matches mathematical intent before investing Lean effort.
4. **3-Case Lean Micro-Benchmark (Computational Proofs):** Time a 3-case standalone micro-benchmark before generating large certificate tables (`>10` cases or `>50 KiB`). Target `< 120s` runtime and `<= 1,600 KiB` for `proofs/` (`<= 512 KiB` for `reductions/` and `statements/`).
5. **Objective Skip List vs. Shared Attempt Notes (`release_problem` routing):**
   - **Transient infra/tool errors** (`HTTP 429`, `502`/`503`/`504`, `timeout`, `steps_paused`, `reported_solved_elsewhere`): never skipped or cooled down permanently.
   - **Open GitHub PRs**: routed automatically to temporary TTL `claims/raced_cache.jsonl`.
   - **Objective defects** (`false`/`disproved`/`counterexample`, banned `sorryAx` axiom dependency, `ZFC`-independent/undecidable, `misstated`/`unfaithful`, `OOM`/kernel-infeasible, `already solved/merged`): persisted permanently in `claims/skip_targets.jsonl` (with reduction-prefix propagation only on objective tree-breaking defects).
   - **Non-defect barriers / timeouts / approach notes**: routed automatically to **`claims/attempt_notes.jsonl`** with progressive cooldowns (**2h → 6h → 24h**) and surfaced automatically to future solvers via `claim` and `stage` (`<id>.fleet_notes.md`). Never permanently blacklist an unsolved problem just because an attempt hit a barrier.

---

## 3. Fast Lean Authoring & Compilation Loop (Hard Cap: 20 Minutes)

1. **Check Mathlib Signatures & Reuse Sibling Generators First:**
   - Before writing a bespoke Python/C++/Lean generator for a structured family, check sibling workspaces read-only for an existing verified generator; copy it into your `scratch/` and run your disjoint claimed leaves.
   - Put `#check` probes in `workers/solver-<x>/scratch/probe.lean` and run `lts-fleet compile --worker <x> --file workers/solver-<x>/scratch/probe.lean`.
2. **Modular Authoring & Monolithic-Scratch Cap (`<= 1,850 KiB` Proofs / `<= 512 KiB` Reductions & Statements):**
   - Split large proofs into clean scratch parts (`<= 300` lines each), compile incrementally, and assemble into `<= 1,600 KiB` `proofs/<id>.lean` via `lts-fleet inline` or a small Python script.
   - Never iterate `> 2` benchmark passes on a `> 1,850 KiB` scratch `.lean` file.
3. **Compile Finished Production File:**
   ```bash
   lts-fleet compile --worker <x> --file workers/solver-<x>/open-math-agents/proofs/<id>.lean
   ```
   - Fix all diagnostics from one pass together before recompiling.
   - **Remote compile timeouts:** Exit `75` with zero Lean runtime gives no proof verdict. Match worker, filename, and timestamp against `claims/events.jsonl` before retrying, and never skip a target over a transient exit `75`.
   - Before emitting a large generated batch (20+ files), run a 5-second `sorry`-stubbed template typecheck in `scratch/` (Pattern 24), and cap individual leaf complexity for `~90–150s` CI-safe verification (Pattern 23).
   - Consult [`docs/LEAN4_PATTERNS.md`](LEAN4_PATTERNS.md) and [`docs/ANTI_PATTERNS.md`](ANTI_PATTERNS.md) (Cargo-Pack-managed baselines; `lts://docs/anti-patterns` serves managed + local), plus `docs/LOCAL_PATTERNS.md` and `docs/LOCAL_ANTI_PATTERNS.md` (if present — local workspace addenda).
4. **Pivot, Preserve Progress & Document Barriers:**
   - If errors fail to decrease across **3 compile passes**, or wall time hits `overseer.claim_warn_minutes` (default **20 minutes**) without convergence, stop churning and hand off cleanly:
     - **`>= 1` compiled non-trivial helper lemma:** run `lts-fleet claim release --worker <x> --problem <id> --rescue --reason "<approach>; breaks_at: <step>; salvage: <facts>"` so the next agent continues from verified Lean code.
     - **No compiled helper lemma yet:** run `lts-fleet claim release --worker <x> --problem <id> --reason "<approach>; breaks_at: <step>; salvage: <facts>"` (lands in `attempt_notes.jsonl` with a progressive cooldown, or `skip_targets.jsonl` if objectively defective).

### Systemic Wedge Mode (`claims/wedges/<pid>.jsonl`)
When work stalls broadly or a target accumulates repeated barriers, run a bounded 3-step asynchronous dossier via `lts-fleet wedge ...` (`status`, `detect`, `open`, `recon`, `synthesize`, `outcome`) or MCP `fleet_wedge_action`:
- **Step A (trigger):** Automatic wake requires **both** pool gridlock (`>= 3` idle, zero-compile, or cycling workers) **and** a nominated target (`P0_own_partial` with 1–2 open leaves or `>= 2` `breaks_at` notes). Manual Overseer nomination (`lts-fleet wedge open --trigger-kind overseer_nomination`) can also open a dossier directly without pool gridlock.
- **Step B (recon, ~10m):** Dispatch 2–4 workers with disjoint `empirical` / `structural` / `reformulation` lenses (max 1 recon round per cycle, strictly read-only, 4-field entry).
- **Step C (synthesis / outcome):** The Overseer selects 1–2 concrete seams (`rescue_helper` or `r1_reduction`); the closing worker exits immediately with `compiled_helper`, `accepted_reduction`, or `new_barrier` (writing any `new_barrier` back to `claims/attempt_notes.jsonl`).

---

## 4. Non-Blocking Submitter Handoff & Sibling Sweep

1. **Instant Handoff (`<1s`):** Once `lts-fleet compile` exits `0` with `DIAGNOSTICS=0`, hand off immediately:
   ```bash
   lts-fleet handoff --worker <x> --problem <id>
   ```
   The background `lts-fleet submitter` daemon verifies via full `oma.sh submit` (`tools/check.sh`) in its isolated worktree, normalizes CRLF->LF on batch TSVs, pre-syncs `upstream/main` bloblessly, and auto-flushes batches via `OMA_SUBMIT=site` (automatically resetting `site_hold_active` whenever a new verified proof arrives or a stuck row is quarantined).
   - **Shared `site_pending_cap` / `60 submissions/hr` HTTP 429 backoff:** When LeftToSolve returns HTTP 429 for the rolling `100 MB` daily upload cap or `60 submissions/hr` cap, `claims/site_upload_backoff.json` pauses uploads cleanly across all submitters (including deferred stranded offline flushes) — keep proof files lean (`< 100 KB` target) and do not treat this as an AI provider quota error.
   - **Shared MCP listener recovery:** If a daemon restart moves the loopback MCP port during an active session, use matching `lts-fleet` CLI subcommands (and read back lock/handoff state before retrying any write whose reply was lost) until the client reconnects.
2. **Immediate Sibling Sweep & Zero-Idle Multi-Wave Protocol:**
   - After `handoff` exits `0`, claim and prove the next open sibling leaf of the same reduction tree while context is warm.
   - When upstream requires an initial scaffold reduction (`R1`) to merge before filing child reductions, submit `R1`, persist staged follow-up batches in `scratch/`, and pivot immediately to unblocked targets until `raw.githubusercontent.com/.../<R1>.lean` resolves (`HTTP 200`).
3. **Atomic Multi-File Splits & No Redundant `--verify-only` Churn:**
   - Live `lts-fleet atomic-submit` runs zero-network `oma.sh check` with an **8-hour live exact-SHA256 verification cache** across items so late fixes only re-verify changed files.
   - Reserve `--verify-only` for one-off sanity checks on unverified custom reduction layouts:
   ```bash
   lts-fleet atomic-submit --worker <x> --items <root>.R1 <root>.R1.H1 <root>.R1.H2
   ```
   - On multi-file `[batch]` PRs, `check: SKIPPED` is normal because multi-file batches run under `batch-check`.

---

## 5. Strict Provider-Boundary & Cross-Harness Coordination

- **Harness-local Overseers (`overseer.per_harness: true`):** Each AI harness / provider pool runs its own harness-local Overseer. Never reach directly across separate harness sessions or inspect another provider's private prompt/runtime state.
- **Blind Step-Back Critic:** A periodic, stateless cross-harness Critic audits sampled closed bundles and rescue growth strictly from mathematical substance (without worker IDs, pool names, or throughput vanity metrics). Unclosed partial splits are permanently excluded from auto-harvesting into `docs/LOCAL_PATTERNS.md`, and `STALE_SETUP_NOISE` verdicts record zero-cooldown advisory notes (never auto-deleting open rescue `.lean` files).
- **Local-Only GUI Transcript Rail Exception:** The local `127.0.0.1` dashboard's read-only transcript viewer (`lts_fleet/transcript_feed.py`, serving `GET /api/feeds/transcript`) is the sole owner-approved exception for showing live harness session feeds in the operator's local GUI rails. AI agents, Overseers, CLI commands, and MCP tools never read cross-harness transcripts.
- **Neutral `lts-fleet` Coordination Bus:** All cross-harness knowledge flows exclusively through the neutral workspace bus:
  - `claims/armada_bus.jsonl` — neutral advisories, structural warnings, and cross-pool handoffs,
  - `docs/LEAN4_PATTERNS.md`, `docs/FLEET_SOP.md`, `docs/ANTI_PATTERNS.md`, & `pack/rules/safety_triggers.json` — **Cargo-Pack-managed baselines** (`rules/safety_triggers.json` inside the Cargo Pack repo),
  - `docs/LOCAL_PATTERNS.md`, `docs/LOCAL_SOP_NOTES.md`, & `docs/LOCAL_ANTI_PATTERNS.md` — **local workspace addenda** (never overwritten by Cargo Pack updates; `lts://docs/anti-patterns` serves managed + local),
  - `claims/skip_targets.jsonl` — objective defect blocks only,
  - `claims/safety_triggers.jsonl` — local append log of API-level refusal incidents scoped to `(target_id, harness, model)`,
  - `claims/attempt_notes.jsonl` — shared approach history, `breaks_at` barriers, and salvaged facts (surfaced automatically on `claim` & `stage`),
  - `claims/wedges/<pid>.jsonl` — bounded 3-step asynchronous Wedge Mode dossiers,
  - `claims/rescue/` — structured partial-work Lean checkpoints with verified helper lemmas.
