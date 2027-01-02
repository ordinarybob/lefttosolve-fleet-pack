# Lean 4 Kernel Speedup & Certificate Patterns

> **Who this guide is for:** You do **not** need to read this to run a fleet! This is a technical recipe book that your AI solver agents (and advanced Lean 4 proof authors) consult when a proof is mathematically right but runs too slowly or hits memory/heartbeat limits inside Lean 4's strict kernel checker.

A collection of **battle-tested Lean 4 proof engineering patterns** proven live on `lefttosolve.com` under strict kernel verification (**zero `native_decide`, zero custom axioms, `<= 1,850 KiB` proof cap / `<= 512 KiB` for `reductions/` and `statements/`**).

---

## General Kernel Hygiene (Patterns 1–4)

### 1. Split `OMA.solution` Into Standalone Helper Lemmas
Large monolithic proof terms frequently trigger `isDefEq` heartbeats timeouts when unified against the target signature. Isolate computational subgoals, algebraic identities, and case splits into small standalone lemmas and compose them cleanly inside `OMA.solution`.

### 2. Factor Repeated Subexpressions Into Top-Level `def`s
Inside kernel-evaluated terms, local `let` bindings are substituted repeatedly under call-by-name reduction, causing exponential term blowup. Hoist reusable constants, lookup tables, and step functions to top-level `def`s (or `private def`s).

### 3. Raw `Nat` Primitives Over Typeclass Arithmetic in Checkers
Inside computable boolean checkers evaluated by `decide +kernel`, prefer raw `Nat.add`, `Nat.sub`, `Nat.mul`, `Nat.div`, `Nat.mod`, `Nat.ble`, and `Nat.blt` rather than polymorphic `Ring`/`LinearOrder` typeclass instances, avoiding huge dictionary terms in the kernel reducer.

### 4. Eliminate Branching `max` Inside Recursive Accumulators
Standard `max a b` (`if a ≤ b then b else a`) duplicates the recursive call on `a` under Lean's call-by-name kernel reduction, turning linear loops into $O(2^n)$ blowups. Use the branch-free arithmetic identity `b + (a - b)` (for `Nat`) whenever computing running maxima inside recursive kernel functions.

---

## Native C/GMP Kernel Acceleration (Patterns 5–9)

### 5. `Nat.div` / `Nat.mod` by $2^k$ for Scalar Unpacking vs. Wide-Word Bit-Vector Propagation
Distinguish two distinct bit-manipulation regimes inside kernel-evaluated `Nat` checkers:
- **Scalar table/nibble unpacking & radix stream decoding (`30–50×` speedup):** **Never** use `>>>` (`Nat.shiftRight`), `<<<` (`Nat.shiftLeft`), or `&&&` (`Nat.land`) to unpack scalar nibbles/lanes (e.g., `(w >>> (4 * k)) &&& 15`). In Lean 4's kernel, `Nat.div` (`/`) and `Nat.mod` (`%`) dispatch directly to native C/GMP `mpz_fdiv_q` / `mpz_fdiv_r`, whereas bitwise operations reduce structurally. Replacing scalar bitwise masks/shifts with `/ (2 ^ k)` and `% (2 ^ k)` regularly cuts 80+ second table checks down to ~2 seconds.
- **Wide-word parallel bit-vector propagation:** Over 256–4096 bit state masks, `Nat.lor`, `Nat.land`, `Nat.xor`, `Nat.shiftLeft`, and `Nat.shiftRight` are clean and fast when paired with `Nat.testBit` soundness bridges and bounded lane counts (see Pattern 19).

### 6. Precomputed GMP Modular-Inverse Coprimality Witnesses
Instead of calling recursive Euclidean `Nat.gcd a p == 1` thousands of times inside the kernel, pass a precomputed inverse witness `inv` and check `a * inv % p == 1` (bridged to Mathlib via `Nat.coprime_of_mul_modEq_one`). Each check reduces in $O(1)$ native GMP multiply + modulo.

### 7. Kronecker Bit-Packing (SIMD-in-GMP) for Vector/DP/Polynomial Checks
Pack an entire $M$-element integer vector into one giant `Nat` with fixed $B$-bit lanes using an $O(M \log M)$ binary-tree packer (`lo + hi * 2 ^ (k * B)`). Bulk vector additions, lane shifts (`* 2 ^ B` / `/ 2 ^ B`), and truncated polynomial multiplications execute in single native C-speed GMP kernel calls (`Nat.add`, `Nat.sub`, `Nat.mul`, `Nat.div`, `Nat.mod`) — turning multi-minute list-based DP checks into `< 15s` proofs.

### 8. Single-GMP Primorial Primality + Packed Witness Tables + Balanced Binary Trees
For finite sweeps of `10k–50k` primality or composite checks:
- Precompute the primorial $P_B = \prod_{p \le B} p$. Any $B < m < \text{next\_prime}(B)^2$ with `Nat.gcd m P_B = 1` is certified prime in **one** GMP call.
- Pack witness tables into base-$B$ `Nat` blocks (e.g., 16 entries per `Nat`) and discharge case splits with balanced binary-tree `B_k` combinators instead of linear `Fin` recursion (avoids `maxRecDepth` and proves 25k+ cases in `< 45s`).

### 9. High-Degree Polynomial / Power-Series / ODE Congruences mod Fermat Primes
For degree $10^3\text{–}10^4$ polynomial or formal power-series identities modulo $p$ (especially Fermat primes $p = 2^w + 1$):
- Use Kronecker-GMP packed `Nat` multiplication (`4w`-bit limbs -> one `Nat.mul` + `Nat.mod` per product),
- Perform SWAR lane-wise parallel folding exploiting $2^w \equiv -1 \pmod p$, and
- Compute factorials / rising products via depth-$d$ balanced binary product trees (`prodPow2`).
Proven to certify degree-12,288 ODE identities mod `65537` in ~35s inside the kernel.

---

## Deep State Machines, Primality, Graphs & Automata (Patterns 10–14)

### 10. `forceNat` Strict WHNF Forcing + Binary Kleisli Iteration + Zero-Inversion ECPP
For deep iterative kernel state machines and 100+-digit primality certificates:
- **Prevent lazy-thunk blowup:** Force intermediate `Nat` accumulators to WHNF with `def forceNat (n : Nat) (f : Nat -> α) : α := match n with | 0 => f 0 | m + 1 => f (m + 1)`.
- **Logarithmic induction:** Compose `Option α` steppers via depth-$k$ binary Kleisli squaring (`comp2`, `comp4`, ..., `comp512`) so 512-step invariant preservation requires only 9 `comp2_rel` lemmas instead of $O(N)$ induction.
- **Zero-Inversion Jacobian ECPP:** Track a single accumulated denominator product `dProd` initialized to the curve discriminant $4A^3 + 27B^2 \pmod p$ across Jacobian doubling/addition (`ecDblJac`/`ecAddJac`), checking **one** final modular inverse witness `dOut * invProd % p == 1` and bridging directly to Mathlib's `WeierstrassCurve.Affine (ZMod ℓ)`. Certifies 130+ digit primes inside the kernel.

### 11. Hopcroft-Compressed Bitmask Automata + Exact Integer Perron Certificates
For self-avoiding-walk, transfer-matrix, or combinatorial growth-constant upper bounds:
- Minimize the transfer automaton offline (Hopcroft minimization to `~10k` states),
- Encode transitions as 4-bit GMP lookup tables,
- Certify the spectral radius upper bound with an explicit exact integer Perron eigenvector inequality $A v \le \lambda v$ checked in the kernel, and finish via Fekete's subadditive lemma.

### 12. Symmetry-Orbit Column-Generation Exact Rational SOS/LP Certificates
For symmetric homogeneous or quadratic inequalities over graphs, configurations, or polytopes:
- Quotient the problem offline by its automorphism group to collapse variables/constraints onto symmetry orbits,
- Run column-generation LP / SOS optimization offline to extract a compact sparse exact rational certificate (often `< 50` orbit terms), and
- Verify the algebraic SOS identity directly in Lean with `ring` / `positivity` / exact rational arithmetic.

### 13. Branchless 9-Op Morton Bit-Spreading for `GF(2)[x]` Squaring & Rabin Irreducibility
For binary polynomial arithmetic and irreducibility proofs in $\mathbb{F}_2[x]$:
- Implement $O(1)$ Frobenius squaring $f(x) \mapsto f(x^2)$ via 9-step Morton bit-interleaving written purely with `Nat.div`/`Nat.mod` power-of-2 splits (Pattern 5 — never bitwise shifts!), paired with Rabin's irreducibility test.

### 14. Fixed-Lane SWAR Bignum Steppers for Cellular Automata & Difference Triangles
When a `10^6+`-cell 2D cellular automaton, iterated absolute-difference triangle, or grid simulation OOMs Lean's kernel under `List Nat` representation:
- Pack an entire row into a single `Nat` with fixed bit-lanes (e.g., 15-bit lanes with guard bit to prevent borrow propagation), and
- Execute each entire row transition in $O(1)$ native GMP `Nat` operations — collapsing millions of list allocations into a few thousand C/GMP calls (`< 25s`, zero `set_option`).

---

## High-Throughput Kernel Engines, Memory Budgeting & Proof Factories (Patterns 15–26)

### 15. Structural-Fuel `fastGcd` + Small-Prime Pre-Filter + Structural Tail Checkers (`8×–20×` Speedup)
Mathlib's `Nat.gcd` and well-founded recursive checkers (`WellFounded.fix`) construct large accessibility proofs (`Acc.rec`) inside Lean's kernel reducer, causing severe slowdowns and heap OOMs under `decide +kernel`:
- Replace `Nat.gcd p sieveProduct` with a 3-line structurally recursive Euclidean `fastGcd` and reduce large primorials modulo `p` **once** first via native C/GMP `%`:
  ```lean
  def fastGcd : Nat -> Nat -> Nat -> Nat
    | 0, _, _ => 1
    | fuel + 1, a, b => if b = 0 then a else fastGcd fuel b (a % b)
  ```
- Pair with a small-prime trial pre-filter before calling `fastGcd fuel p (sieveProduct % p) != 1`, and rewrite recursive tail checkers from well-founded recursion to explicit structural-fuel recursion — eliminating `WellFounded.fix` heap OOMs and cutting kernel runtime `8×–20×`.

### 16. 8-ary Persistent `OTree` + Bitmask `filterMask` + Radix-Packed Resolution Streams
For SAT/RUP refutations that approach the `1,850 KiB` proof cap (or the `512 KiB` cap for `reductions/` and `statements/`) or hit `O(N)` list-indexing blowups:
- Store clauses in an **8-ary persistent tree (`OTree α`, depth $d \Rightarrow 8^d$ slots)** indexed via native C/GMP `Nat.div k 8` and `Nat.mod k 8` (Pattern 5) with compact tree-invariant lemmas.
- Filter the input CNF with a bitmask (`filterMask`) before loading so unused clauses never inflate tree depth.
- Encode clauses as `(posMask, negMask) : Nat × Nat` bitsets, check single-pivot resolution in $O(1)$ via `d &&& (d - 1) = 0` (`exists_pow_two_of_land_pred_zero`), and pack resolution streams into radix-encoded `List Nat` chunks unpacked via `Nat.mod`/`Nat.div` while overwriting dead clause slots in place (`t.set dst resolved`).
- Shrinks large SAT refutations by `40–55%` while keeping kernel verification around ~50–70s.

### 17. In-File Multi-Stage Sequential Certificate Chaining (Fixes Kernel OOM with Zero Extra Reductions)
Single monolithic `decide +kernel` DAG checkers (`~20k+` steps / `240–480 KiB`) can trigger `(kernel) excessive memory consumption detected` at `10–16 GiB` even when well under the `1,850 KiB` proof cap:
- Split the certificate stream inside the **same `.lean` file** into bounded stages (`STAGE_MAX_STEPS` ≈ `6500`, `CHUNK_STEPS` ≈ `160`), proving sequential stage theorems `h_k : check S_k cs_k ML_k = true` and chaining invariant preservation via `S_{k+1} := S_k ++ ML_k` and `List.forall_mem_append.mpr ⟨hS_k, check_sound ... h_k⟩`.
- Each completed theorem releases its kernel reduction heap before the next stage begins — eliminating `10–16 GiB` kernel OOMs without splitting into extra reduction files.

### 18. Grouped `decide +kernel` Lemmas + Scoped `maxRecDepth` + Exact Backward-Liveness GC + Binary-Search `lg`
For large reduction combiners (`350–460 KiB`) with hundreds of case checks or deep witness tables:
- Partition case verifications into **grouped `decide +kernel` helper lemmas**, annotating individual groups with scoped `set_option maxRecDepth 100000 in` instead of a global file-wide option.
- Run an **exact backward-liveness GC pass** offline on DAG/resolution witness streams so dead intermediate slots are immediately freed and reused.
- Replace linear-scan bit-length/log functions with **binary-search `lg`** to prevent $O(2^{20})$ reductions on large powers of 2.

### 19. Multi-Round Lookahead Propagation & Symmetry-Reduced Wide-Bitmask Engines
When finite combinatorial case-split trees explode to megabytes:
- Tile fixed-width state lanes into a single `Nat` with guard margins so multi-round constraint propagation runs bit-parallel across $2^g$ simultaneous branches via `Nat.lor`/`Nat.land`/`Nat.shiftRight`/`Nat.shiftLeft` (bridged to semantics via `Nat.testBit`).
- Combine with offline symmetry-orbit quotienting, shared-prefix factoring, and multi-round lookahead schedules — compressing proof trees by `~25×` and roughly halving kernel check time.

### 20. CI Runner Peak-RSS Budgeting (`< 12 GB`) & Generator UB Hygiene
A `250–350 KiB` file that passes on a 32 GB workstation can spike past `16 GB` RSS and OOM standard 16 GB CI runners:
- Budget peak verification RSS strictly **`< 12 GB`** (ideally `< 10 GB`) per file by splitting multi-theorem certificate bundles into leaner single-theorem files or Pattern 17 in-file stages.
- Audit C/C++ offline certificate generators rigorously for undefined behavior (such as shift overflows like `__uint128_t >> 131`): enforce explicit bounds assertions, fixed edge arrays, and bit-exact Python cross-checks before emitting Lean.

### 21. Parameterized Universal Proof Factories Over One-Off Scripts
Authoring bespoke Lean scripts per leaf caps throughput on structured families:
- Once 2–3 leaves of a problem family share structure, factor out a **parameterized emitter script** supporting discrete structural modes (e.g. direct check, fixed split, bounded tail, gap table) with explicit complexity caps (e.g. `MAX_CALLS <= 6000`).
- Share verified generators **read-only fleet-wide** so sibling workers can immediately process disjoint claimed leaves in parallel without reinventing the engine.

### 22. `Elab.async` Top-Level `decide +kernel` Cap (`<= 20`) & `private noncomputable def` Sequential RAM Reduction (~10× Lower Peak RSS)
Lean 4's `Elab.async` elaborates top-level `theorem` bodies concurrently, so a file with dozens of heavy top-level `decide +kernel` theorems multiplies peak memory linearly (`10+ GiB` RSS spikes even on `< 450 KiB` files):
- Inline helper `decide +kernel` sub-proofs or keep **`<= 20` top-level `decide +kernel` declarations** per file.
- When emitting large multi-lemma proof spines, bind sequential proof helpers as **`private noncomputable def`** (which Lean elaborates sequentially rather than concurrently under `Elab.async`) — cutting peak `lake build` memory by **~10×** (`~10 GiB -> ~1 GiB`) and roughly halving compile time.

### 23. No-`foldM` Direct Structural Evaluators (~35% Faster) & CI-Safe Leaf Complexity Caps
Monadic loop abstractions (`foldM` / `StateM`) inside kernel-evaluated combinatorial verifiers add significant reduction overhead, while oversized leaf certificates (`~40k+` tree leaves) can stall CI runners for 8–10 minutes per file:
- Rewrite inner combinatorial verifiers as **direct structurally recursive evaluators** (zero `foldM` / monad transformers) — cutting Lean kernel check time by **~35%** across identical certificate trees.
- Cap individual leaf complexity budgets before emission (e.g. `<= 15,000` tree leaves / `<= 120 KiB` per leaf) so every leaf verifies cleanly in **`~90–150s`** within CI runner time and memory envelopes.

### 24. Zero-Cost `sorry`-Stubbed Template Typecheck Preflight Before Bulk Emission
Never emit 50–200 generated `.lean` files or enter an atomic verification queue without validating every generated binder, `let`-intro, and helper interface first:
- Emit a single tiny `scratch/` template file containing the exact generated imports, helper signatures, and theorem headers with `by sorry` bodies, and run `lts-fleet compile` in a few seconds (enable Lean/Lake option `-DautoImplicit=false` in your Lake config or `set_option autoImplicit false` inside the file if applicable — `-DautoImplicit=false` is not an `lts-fleet compile` flag).
- Catching binder, implicit-argument, or type mismatches in one 5-second template pass prevents failing halfway through a multi-file atomic batch.

### 25. `PLift` `Type`-Valued `decide +kernel` Chunking (Sequential Kernel GC Without `set_option`)
Under Lean 4's default `Elab.async`, sibling `Prop`-valued `theorem` declarations running `decide +kernel` elaborate concurrently and accumulate kernel `whnf` caches across chunks (`10+ GiB` OOM spikes even on modest files):
- Wrap each heavy `decide +kernel` chunk as a `Type`-valued `PLift` definition:
  ```lean
  private def chunk1_ok : PLift (Prop1) := ⟨by decide +kernel⟩
  private def chunk2_ok : PLift (Prop2) := ⟨by decide +kernel⟩
  ```
- Unpack `.down` when composing the final theorem (`exact ⟨chunk1_ok.down, chunk2_ok.down⟩`).
- Disables `Elab.async` sequentially with **zero forbidden `set_option`**, freeing each chunk's kernel `whnf` heap before starting the next (`10 GB OOM → ~27s`).

### 26. `Classical.choose` Encapsulation for Symbolic `Fin`/`Finset`/`Multiset.dedup` `whnf` Blowup
Proven in live fleet experience: when auxiliary values built from `Fin`, `Finset`, or `Multiset.dedup` sit transparently inside a proof term, Lean's kernel and elaborator can eagerly unfold them during `whnf` / `isDefEq` checks and time out past `200k` heartbeats even when the mathematical argument is short.
- Hide heavy auxiliary definitions behind `Classical.choose` (proved from a compact existence lemma) so `whnf` stops unfolding the underlying container construction. Do **not** use `opaque` definitions — fleet soundness scanners reject `opaque`.
- Expose only small characterizing specification lemmas and rewrite solely through those lemmas when completing the main theorem.
- Eliminates definitional unfolding blowups and cuts `> 200k`-heartbeat timeouts down to `~12s` under strict kernel verification.

---

## Analytic number theory

### 27. Find prime-rich intervals by comparing residues at the pole

Use this when the goal asks for **arbitrarily large** intervals with many primes in a fixed invertible residue class (the argument does not guarantee a count in every interval; proven via `oeis-a387231-c2.R3.H1` `ProgressionBoxes` lemmas).

1. **Prove the contradiction at the pole first.** For `q > 0`, let `L(s)` sum the von Mangoldt weights in the class −1 modulo `q`, divided by `n^s`. If `C * L(s) ≤ A + 64 * ζ(s)` for `1 < s ≤ 2` with `A` independent of `s`, then `C ≤ 64 * q.totient`. Use `LSeries_residueClass_lower_bound`, multiply by `s - 1`, and apply `ge_of_tendsto` with `tendsto_sub_mul_tsum_nat_rpow`. Choose `C = 64 * q.totient + 1`.
2. **Build the comparison on finite sums.** Assume a shortage beyond `B`. For `N > 2*B+10`, take `T = N - N/5`. Filter `Ico T N` to the primes with `q ∣ p+1`. Each prime contributes at most `2 * (Nat.log 2 T + 1) / T^s`, while each zeta term is at least `1 / (4 * T^s)`. The shortage `C * (Nat.log 2 T + 1) * S.card < T` and `T ≤ 8*(N-T)` give the factor `2*4*8 = 64`. Recompute these bounds if the interval changes.
3. **Pass to the series once.** Use `Nat.strong_induction_on` and `sum_range_add_sum_Ico` to peel off each final interval. Bound the initial segment uniformly. Fold the nonprime terms into the same constant with `summable_residueClass_non_primes_div`, then use `le_of_tendsto` on the partial sums. This keeps convergence arguments out of the induction.

---

## Sequences and limits

### 28. Construct an accumulation point from frequent blocks of carries

Use this when a bounded sequence admits a recurrence `f n = digit n / b + r * f (n+1)` with finitely many digits, `b > 0` and `0 < r < 1` (proven via `Equidistribution.isAccumulationPoint_three_halves_pow` `CarrySeries` using a noncomputable frequency test).

1. **Derive the digits.** For `z n = ⌊(3/2)^n⌋`, the integer `2 * z (n+1) - 3 * z n` equals `3 * f n - 2 * f (n+1)`. Since the fractional parts lie in `[0, 1)`, the four possible digits are −1, 0, 1, and 2.
2. **Choose compatible prefixes.** For an alphabet of size `q`, maintain `∃ᶠ N in atTop, N ≤ q^k * count P N`, where `P` selects starts of the chosen length-`k` prefix. Partition the count by the next digit. If every extension fails, `Filter.not_frequently` and `and_eventually` give a common cutoff contradicting the count identity. Pick the first qualifying digit in a fixed order so arbitrarily late occurrences of each prefix are guaranteed.
3. **Prove the error identity before taking limits.** Prove `approx` (prefix sum plus `r^k * f (n+k)` at every matching start), bound the series by geometric comparison, and make both the series tail and remaining term smaller than `ε/2`. For punctured closure, two distinct starts and injectivity yield a value distinct from the series sum; without injectivity, prove that condition separately.

---

## Shared inductions

### 29. Prove sibling goals with one induction and check the interfaces first

Use this when two goals need the same expensive invariant (proven via `oeis-a194696.R2`, where bounding all candidate edges reaching a fresh interior vertex replaced two aborted combined proofs with a verified split bundle).

1. **State the joint result.** In `chamberTests`, four hypotheses yield `P7R1.H1_x ∧ P7R1.H2_x`. Use `joint.1` for the shell bound and `cages joint.2` for the fixed snapshots, combining them with `diamond` and `straight` in `assembleChamberObservations`.
2. **Test the shared definitions before porting proofs.** Put both models in separate scratch namespaces and verify the evolution rule and each exported proposition with `rfl` examples such as `example : RootSide.H4 = ChildSide.H4 := rfl`. Prove any differing representation equalities explicitly.
3. **Keep each independent proof in its own file.** Import the common reduction and prove the exact exported goal (e.g., `oeis-a194696.R2.H4` via `fixedCageStep`). Preserve upstream credits, verify the root uses every hypothesis, and hand off the reduction with all its proofs as one bundle.

---

## Finite additive configurations

### 30. Encode real addition tables by rational row spans

Use this when the property of a finite set of reals depends only on distinctness and which sums equal another element (proven via `Erdos787.erdos_787`).

1. **Compress the table.** Label the elements by an injection `x : Fin n → ℝ`. In `Fin n → ℚ`, form the rows `eᵢ + eⱼ - eₖ`. In `compress`, intersect these rows with the kernel of the linear map sending `eᵢ` to `x i`. Use `Submodule.exists_finset_span_eq_linearIndepOn` to select at most `n` rows spanning all true relations.
2. **Prove the converse.** Discard any span containing `eᵢ - eⱼ` for distinct labels. In `realize`, use `rank_le_iff_exists_linearMap` to embed the quotient into `ℝ` over `ℚ`. Composing with the quotient map gives distinct labels and preserves both true and false sum tests. Prove this equivalence before counting.
3. **Transfer the bound.** In `count_iff`, transport subsets and cardinalities through the injection. In `threshold`, use `prod_ne_zero_iff` to express that every retained table has a valid subset of size greater than `k`. Counting the successful thresholds gives `exact_formula`.

This gives a finite characterization. The enumeration can be exponential and supplies no simplified asymptotic estimate. Order, signs and inequalities between real labels require separate arguments.

---

---

## Exact computation on consecutive integers

### 31. Reuse one polynomial evaluation across many blocks

When a goal needs a factorial and a sum of earlier factorials at the same large endpoint, compute both together (segment lemmas with a polynomial remainder evaluation).

1. **Record two numbers per block.** For the factors from `a + 1` through `a + n`, let `segment a n` return the product and the sum of all proper prefix products. Start with `(1, 0)`. Prove `segment_add` by induction. Adjacent blocks `(p, s)` and `(q, t)` combine as `(p * q, s + p * t)` because each prefix entering the right block includes the entire left block.
2. **Prove the size bound before decoding.** For endpoint `N` and fixed width `w`, choose `B > N^w + N`. Evaluate `segment B w` once. Since `B ≡ a` modulo `B - a`, the two entries agree with those of `segment a w` modulo `B - a` by `segment_congr`. For `a + w ≤ N`, `segment_bound` puts both entries below the modulus, so `Nat.mod_eq_of_lt` recovers their exact values.
3. **Join the blocks in a balanced tree.** For `N = 2^20`, use `w = 64`, `B = 2^1344` and depth 14. Prove `tree_eq` for every admissible start. Use `decide +kernel` on the single endpoint equality and rewrite with `segment_zero` to recover the original goal.

This handles the finite endpoint; unbounded or later dyadic endpoints require a separate bound.

---

## Finite field incidence bounds

### 32. Cancel cross terms by translating within a hyperplane

Use this when a second moment runs over the kernel of a linear form and the point set meets each line in at most two points (e.g., bounding a positive level set in four dimensions over `ZMod p`).

1. **Prove weighted cancellation once.** For prime `p`, take `J a = 1 - (if a = 0 then p else 0)` in `ℤ`. Its sum over `ZMod p` is zero. If `F z v = 1` and the weight is invariant under `h ↦ h + a • v`, use `Equiv.sum_comp` to translate the sum, then `Finset.sum_comm` to sum over `a` first. The result is `p` times the original sum equal to zero; cancel positive `p` in `ℤ`.
2. **Keep the translation inside the slice.** Write `I x h = J (F (1,x) h)`. For fixed `x`, choose `v` annihilated by both `F z` and `F (1,x)` with `F (1,y) v ≠ 0`. Rescale `v` and use `Finset.sum_filter` to absorb the slice condition into the invariant weight. Two coordinate vectors provide this witness whenever `dir z x ≠ 0` and `y` is off the line through `x` in that direction.
3. **Count the surviving terms.** Use `Finset.sum_subset` to keep only that line. At most two points remain; bound each cross term, expand the square with `Finset.sum_mul_sum`, and sum the row bounds.

Handle `dir z x = 0` before squaring: for nonzero `z`, such a point contributes `1 - p ≤ 0` on the slice, so dropping it preserves the lower bound on a positive level set.

---

## Hamiltonian cycles on growing graphs

### 33. Certify an interval of cycles with one insertion tree

When a cycle grows by inserting vertex `x` into an edge `(a,b)`, store the insertion history as a binary tree over bounded size intervals.

1. **Save the edge each insertion replaces.** Start an interval at `lo` with a cycle based at zero. A leaf certifies an edge; an internal node splits it at `x`. For insertions after `lo`, validate the old edge and require both endpoints to be smaller than `x`. Start a new interval when insertion fails.
2. **Prove the edge condition for every cutoff.** Filter the inorder list to labels at most `n` (`lo ≤ n ≤ hi`). If `x ≤ n`, glue the two child chains; otherwise both child lists are empty and the saved edge closes directly.
3. **Count vertices independently.** Include zero in a bit mask. The mask `2^(hi+1) - 1` proves coverage, and `hi` nonzero slots rule out duplicates, giving a permutation of `List.range (n+1)`. Use `decide +kernel` on each interval check and instantiate at the requested size.

Write a small parameterized Python emitter in `scratch/` that validates the edge test, excluded sizes, and bounds before emitting the tree literals.

---

## Sums of divisors

### 34. Fix the LCM with two divisors and fill the remaining sum

When you need a fixed number of positive divisors of `N > 0` with a prescribed sum and LCM exactly `N`, separate the two requirements.

1. **Reserve two positions.** Choose coprime divisors `d, e` of `N` and prepend `N/d, N/e` with `Fin.cons`. The LCM `L` divides `N` because every entry does; the reserved entries give `N ∣ L*d` and `N ∣ L*e`. Apply `Nat.dvd_gcd`, `Nat.gcd_mul_left`, and `hc.gcd_eq_one` to conclude `N ∣ L`.
2. **Choose the pair by the remainder it leaves.** For `N = (k+1)!` and `k ≥ 7`, fill the other `k-2` slots from a radix-style remainder lemma covering `[k-2, N/6]`. Use `Nat.find` for the least `d ≥ 3` with `N/d + N/(d+1) + (k-2) ≤ n` after showing `k` works.
3. **Check overlap and endpoints.** For `d > 3`, neighboring pair sums differ by `N/(d-1) - N/(d+1) ≤ 2*N/15`, which fits inside the remainder interval when `30*k ≤ N`. At `d = 3`, cover the remaining gap with explicit pairs `(2,5)` and `(2,3)`, proving lower bounds before subtracting in `ℕ`.

This covers `5*k! ≤ 2*n ≤ 2*k*k!`; extending the range requires a separate coverage argument.

---

## Divisibility and parity

### 35. Pin down an integer quotient before checking parity

Use this when two symmetric sums constrain three factors and one factor can be much larger than the others (e.g., odd factors with odd primes `p, q`, `11 ≤ q`, `2*q < p`).

1. **Separate factorization from arithmetic.** Sort the three prime factors as `a ≤ b ≤ c`, expand the totient and divisor sum using coprimality, use `zify` before subtraction, and combine linearly to obtain `a+b+c` and `a*b+a*c+b*c`.
2. **Eliminate the largest factor.** Set `P = p^2+p+1` and write `q = 2*t+1`. Use `linear_combination` with `P*(p-1) = p^3-1` to exhibit an integer `u` with `P*u = (a+b)^2-(a+b)-a*b+p+q-1`, avoiding division and rounding.
3. **Bound the product first.** Prove `5*(a+b) ≤ 7*p`, square with `pow_le_pow_left₀`, and apply `nlinarith only` for `0 < P*u < 2*P`. Cancel positive `P` before asking `omega` for `u = 1`.
4. **Check parity last.** Substitute odd witnesses, run `ring_nf`, and close with `omega`. If looser bounds admit another multiple of `P`, tighten the upper bound before parity checking.

---

## Finite binomial estimates

### 36. Check many exponents with one packed row

When a sum of powers must pass a divisibility test for many exponents, pack the exponents into fixed-width `Nat` lanes and check them together.

1. **Prove the coefficient bounds.** Give each coefficient an upper bound and a congruence modulo `p`. Repeated squaring/doubling gives a vector of consecutive powers in fixed-width bit lanes (e.g., 224 bits per lane, verifying no carry crosses lanes).
2. **Prove one implication.** With `H = 2^112`, multiply the packed row by `⌈H/p⌉` and XOR with the result of adding `H - L` in every lane. A set indicator bit certifies nondivisibility at that exponent; a clear bit draws no conclusion.
3. **Allow different witnesses per exponent.** Intersect the mask for taking a candidate prime with the recursive result for the increased product, union with skipping that prime, and stop at the threshold. Verify the resulting mask covers every required bit using distinct primes.
4. **Verify instruction tables in Lean.** Pack small per-row counts in base-8 digits and prove consecutive intervals before joining adjacent ranges. Recheck bounds and interval endpoints whenever changing the range.

---

## Greedy digit streams

### 37. Force a token boundary with a long run of zeros

When a greedy decimal digit-sum stream selects the least unused integer matching the next read sum, force a missing power of ten by creating a boundary where the reader must start a new token.

1. **Force the marker to appear.** Choose `m` larger than the length already read; a marker ends in `m` zeros followed by `1`. While absent, greedy minimality bounds chosen word lengths, and no-repetition caps how many such words can precede the marker (e.g., before `2^D` digits with `D = 10000*m^2`).
2. **Build enough alternatives to cross out all used values.** Prepend either `01` or `10` at each of `D` steps (injective via `Finset.card_image_of_injective`) to yield `2^D` words of length `2*D` and sum `D`, then attach a common LSB suffix to hit any prescribed sum `q ≥ 4*D+4`.
3. **Rule out crossing the marker.** Swallowing the final `1` after a nonempty prefix forces `q ≥ 10^m`; with `4*D+4 ≤ 10^m`, an unused alternative beats the greedy choice. At the resulting boundary, the missing power itself has digit sum 1 and is available.

---

## Permutation actions

### 38. Force agreement along an infinite orbit

When two permutations differ at finitely many points, both commute with a shift, and a point has an infinite forward orbit under that shift, the permutations agree there.

1. Define `Near p q` by finiteness of the disagreement set. Prove closure under products (union of inner disagreement set and injective preimage of outer) and inverses, then lift agreement from generators via `PresentedGroup.generated_by`.
2. Assume disagreement at `x`, commute each permutation past powers of the shift (`Commute.pow_right`), preserve disagreement along the orbit by injectivity, and apply `Set.infinite_range_of_injective` to contradict finiteness.
3. To test a central element, adjoin a fixed point (`X ⊕ Unit`) and conjugate one generator by a swap preserving the defining relations; comparing along an unchanged generator and the conjugated generator forces the central element to fix the original point.

---

## Coprimality

### 39. Check a residue restriction against coprimality

Before analyzing a limit under a residue class condition (e.g., `m % 2 = 0` with `Nat.Coprime m 10`), check whether the class and modulus share a divisor greater than one.

1. Form `have h := Nat.dvd_gcd (Nat.dvd_of_mod_eq_zero he) (by decide : 2 ∣ 10)`.
2. Run `rw [hc.gcd_eq_one] at h`, then close with `exact False.elim ((by decide : ¬ 2 ∣ 1) h)`.
3. Verify the contradiction applies strictly to that branch before assuming the broader problem is settled.

---

## Case splits

### 40. Check a case split against inherited hypotheses

> **Legacy leaf warning:** The examples below describe **existing upstream** leaves — do **not** author new `300 <` / small-prefix peel-off splits, which `lts-fleet atomic-submit` rejects with `DEGENERATE_REDUCTION_REFUSED` (Pattern 70 / AP-004).

When an existing reduction branch conflicts with a retained hypothesis (e.g., `0 ∈ A` alongside `0 ∉ A`):
1. Read the full binders of each upstream definition and introduce both terms (`intro A hmem hnot`).
2. Close immediately with `exact (hnot hmem).elim`.
3. Similarly, if an existing parent lemma fixes an initial value (e.g., `a 0 = 1` from `IsLexEarliest a`), rewrite with that lemma and close contradictory bounds with `omega`:
```lean
  intro a hlarge hlex
  rw [OMA.R_oeis_a375281_R2.start hlex] at hlarge
  omega
```

### 41. Check whether a legacy split leaves any integer in range

> **Legacy leaf warning:** Do **not** author new `300 <` / small-prefix peel-off splits (`DEGENERATE_REDUCTION_REFUSED`). Use this solely when discharging an existing upstream leaf with contradictory bounds.

1. Collect bounds on the same integer (`a < k` and `k < b` yields empty range when `b ≤ a + 1`).
2. Close directly with `omega` after introducing the bounds.

---

## Geometric sums

### 42. Split a geometric sum to find a factor coprime to a prime

When a large geometric sum divides a product containing a power of a prime `p`, factor out a piece guaranteed coprime to `p`.

1. Write `S(r,n) = ∑ i ∈ Finset.range n, r^i` and prove `S(r,u*q) = S(r,u) * S(r^u,q)` for `2 ≤ r` by multiplying by `r-1` (`geom_sum_mul_of_one_le`, `pow_mul`).
2. For `p.Prime` and `p.Coprime q`: if `p ∣ S(r,u)`, then `r^u ≡ 1 [MOD p]`, so `S(r^u,q) ≡ q [MOD p]` (`Nat.ModEq.sum`) is coprime to `p`; otherwise `S(r,u)` itself is coprime to `p`.
3. Bound **both** factors below via `Finset.single_le_sum` (`≥ r^(u-1)` for `u ≥ 1`, `q ≥ 2`) before cancelling `p`'s power.

---

## Divisibility in recurrences

### 43. Carry two divisibility facts through one induction

To rule out `D n = u * L n` across two recurrences, find a prime `p` and start index where `p ∣ L n ∧ ¬ p ∣ D n`, and induct via `Nat.le_induction`.

1. For updates `L' = L + M` and `D' = a * D + M` with `p ∣ M` and `¬ p ∣ a`, apply `dvd_add` for `L'`.
2. If `p ∣ D'`, subtract `M` to get `p ∣ a * D`, then apply `Nat.Prime.dvd_mul` for a contradiction.
3. Finally, `hl.mul_left u` contradicts `¬ p ∣ D` after rewriting `D = u * L`.

---

## Lexicographically least sequences

### 44. Replace a whole set of terms to contradict minimality

When modifying one term breaks neighbor coprimality in a lexicographically least sequence, modify an entire marked tail simultaneously so only the first changed index must strictly decrease.

1. Bound finitely many multiples of `p` below `p^E` (`E > 0`) and find a tail where no diagonal neighbor carries `p`.
2. At the first marked index `n`, set `v = p^E * x < a n` (`x > 0`); multiply later marked terms by `p^K > v` (preserving injectivity by cancellation and separating marked from unmarked values).
3. Verify orthogonal adjacency at `n` via a prime shared with `x` and diagonal coprimality via the clear tail and non-diagonal marking, then feed the competitor to `Nat.sInf_le` to contradict `v < a n`.

---

## Finite search with repeated values

### 45. Label values by first occurrence and filter assignments with bit masks

When bounding bounded-window walks with at most `k` distinct sums, branch on first-occurrence label patterns and track admissible numerical assignments in a bit mask.

1. Assign each new value the next label `0, 1, ...` (and distinct fresh values to unused labels) so equal labels correspond bijectively to equal values.
2. Pack values into base-`B` digits inside a `Nat` bit mask initialized by the pairwise inequality constraints.
3. On each step revisiting a label, intersect the mask with assignments advancing that label's digit according to the recurrence; on a first visit allow any valid digit.
4. Propagate bit-preservation via `Nat.testBit_and` and discharge each starting label pattern with `decide +kernel`.

---

## Restricting homotopies

### 46. Precompose a homotopy with a subtype inclusion

When a map on a punctured space cannot be homotopic to a constant because its restriction to the unit sphere is nontrivial:
1. Build the continuous inclusion `ι` via `continuous_subtype_val.subtype_mk` (using `norm_ne_zero_iff.mp`).
2. Compose any proposed homotopy `hfg` with `ContinuousMap.Homotopic.refl ι` to contradict the obstruction on the sphere.

---

## Certifying a greedy choice

### 47. Prove minimality by covering every smaller candidate

When each term is the least unused positive integer coprime to a modulus `p` (e.g., product of recent terms), certify acceptance and rejection of smaller candidates with bit masks.

1. Maintain a mask `s` of used values and a per-choice exclusion mask `b` containing only numbers not coprime to `p` (reset `b` whenever `p` changes).
2. Pack candidate `v` and witness `i` into fixed bit fields: for rejection check `i > 1` divides both `v` and `p` (batching multiples of 2 or 3); for acceptance check `v > 1`, freshness, `p*i % v = 1`, and coverage `(1 <<< v) - 1` against `s ∪ b` (seeding bit `0`).
3. End each block at an accepted term, chain blocks via a soundness lemma, and discharge each block with `decide +kernel`.

---

## Reachability along an iterated map

### 48. Compress repeated steps and join paths by a residue test

To compare reachability of `1` (`Hits n`) across two starting points without assuming termination:

1. Induct on `r` (`generalizing z`) to prove `Hits (2^r*z - 1) ↔ Hits (3^r*z - 1)` for `z > 0` by unfolding an odd step followed by halving.
2. Split `t % 16 = 10` as `t = 8*j + 2`, factor `6*j + 2 = 2^r*w` (`w` odd), and bridge equivalences with `z - 1` and `9*z - 1` (`z = 3^r*w`).
3. Handle `3*z - 1` by observing exactly one of `z`, `3*z` is `3 mod 4`, matching half-steps with `Iff.trans`/`Iff.symm`.

---

## Counting representations on a finite set

### 49. Pack a histogram into one sum and prove each digit counts a fiber

To count how often a form takes each value in `[1, cutoff]` over a finite box, enumerate the box once into a base-`B` packed sum with `B > box.card`.

1. Sum `B ^ (g v)` over the box (mapping out-of-range values to `0`).
2. For `1 ≤ k ≤ cutoff`, `(packed % B^(k+1)) / B^k` recovers the exact fiber count: higher terms vanish mod `B^(k+1)`, lower terms stay strictly below `B^k`, and `k ≥ 1` excludes zeroed negative inputs.
3. Discharge table equalities with `decide +kernel` and verify compact witnesses against decoded digits.

---

## Counting obstructions by residue class

### 50. Bound an exceptional set by counting incidences twice

To bound heights `T` having at least `h/g` higher obstructions in their residue class mod `g` (`g ∣ h`):

1. Define indicator `hit` per `(height, label)`: each height in `T` gives `≥ h/g` distinct labels (`row`).
2. Bound each label's source heights (`column`) by strong induction on smaller divisors when `g ∤ b` and an auxiliary smaller-divisor obstruction when `g ∣ b`.
3. Swap summations via `Finset.sum_comm`, sum the column weights, and cancel positive `h/g` before dividing in `ℕ`.

---

## Counting bits in bounded intervals

### 51. Count set bits in parallel by reducing modulo a Mersenne number

To count set bits in the low `k ≤ 2048` positions of a `Nat`:

1. Mask positions `0, 16, …, 16*(m-1)` (`m ≤ 128`) and reduce mod `65535`: each selected bit contributes `1` with no wraparound.
2. Sum over offsets `0..15` after truncating the input mod `2^k`.
3. For prime counts over an interval, shift a nonprime sieve mask, subtract the popcount from the interval length, and discharge with `decide +kernel`.

---

## Finite additive representations

### 52. Recover witnesses from two sets of guarded bit shifts

When a bounded existence claim involves sums of three terms where a constraint depends on only two, track intermediate sums in bit masks.

1. Build periodic masks using `((1 <<< (p*m)) - 1) / ((1 <<< p) - 1)` and prove the bit-membership formula.
2. Accumulate guarded shifts `src <<< (p + off)` only where bit `p` of the legal mask is set, proving a soundness lemma extracting `(p, i)` from any set bit.
3. Chain two shifts intersected with the target mask, verify coverage with `decide +kernel`, and recover all three witnesses.

---

## Simultaneous coprimality constraints

### 53. Build one factorial divisor from locally admissible primes

To construct a single divisor `g ∣ B!` whose product with a fresh prime avoids all adjacent values while sharing a prime with each two-step value:

1. Show each two-step value has at least one prime factor avoiding all adjacent values (checking small exceptions explicitly).
2. Let `P` be the product of primes `≤ B` avoiding all adjacent values, and set `g = Nat.gcd P B.factorial`.
3. Use `Nat.coprime_prod_left_iff` for exclusions and `Finset.dvd_prod_of_mem`, `Nat.dvd_factorial`, `Nat.dvd_gcd` for inclusions; any prime `> B` preserves coprimality with earlier values.

---

## Greedy walks on a grid

### 54. Certify the neighbors of each step with a longer coordinate table

Extend Pattern 47 to grid/spiral walks where each label must be coprime to earlier adjacent labels:

1. Store an oversized coordinate table covering boundary neighbor indices and verify coordinates against the step rule.
2. Supply explicit neighbor indices per step, validate offsets and bounds, and use injectivity to prove completeness (4 neighbors for orthogonal, 8 for diagonal).
3. Read labels only for indices below the current step (default `1` elsewhere), combine coprimality into one test against the neighbor product, and chain blocks with `decide +kernel`.

---

## Counting distinct witnesses

### 55. Detect two distinct witnesses with two bit masks

When each integer in a finite interval needs two representations with **distinct** values of one variable `x`:

1. Build a remainder mask `pairs` with a soundness lemma extracting valid auxiliary witnesses.
2. For each new `x`-shift `hit`, update `twice` **before** `seen`:
   ```text
   twice = twice OR (seen AND hit)
   seen  = seen OR hit
   ```
   (Reversing the order counts every first hit twice.)
3. Discharge coverage with `decide +kernel` (supplementing any residual uncovered indices with explicitly checked pairs).

---

## Lexicographic comparison at the first index

### 56. Bound the first term with a valid comparison sequence

> **Legacy leaf warning:** The `300 <` branch example illustrates discharging an existing upstream leaf — do **not** author new small-prefix peel-off splits (`DEGENERATE_REDUCTION_REFUSED`).

When a reduction splits on the first term of a lexicographically least sequence without a parent theorem fixing `f 0`, exhibit a valid competitor sequence starting at a small constant (e.g., `2, 4, 3, 9, 5, 25, …` via `Nat.nth Nat.Prime (i / 2)`). Comparing at the first differing index rules out large `f 0` directly.

---

## Divisor sums

### 57. Group a prime power’s divisor sum into triples

If `k ≠ 0` has `3^s` divisors and prime `p ∣ k`:
1. `Nat.card_divisors` and `Nat.dvd_prime_pow` show `k.factorization p + 1` is a power of 3 exceeding 1, hence `3*m`.
2. Split off the full `p`-power via `Nat.coprime_ordCompl` and `ArithmeticFunction.sigma_one_apply_prime_pow`.
3. Induct on `m` using `Finset.sum_range_add` to show `p² + p + 1` divides the divisor sum (giving mod 13 at `p = 3`).

---

## Ordered factors and greedy sequences

### 58. Bound the next factor and solve for the last one

For `a * ∏ (pᵢ - 1) + 1 = b * ∏ pᵢ` with ordered prime factors:
1. Updating `(a, b) ↦ (a*(p-1), b*p)` leaves `(a-b)*s = a-1` (`b < a`) at the last factor.
2. Working backward with `k` remaining factors bounds the next factor by `(a-b)*p < k*a`, yielding exclusive loop cap `k*a/(a-b) + 1` (prefixes with `a ≤ b` prune immediately).
3. Test divisibility before dividing for the last factor and specialize a `decide +kernel` Boolean sweep certificate.

### 59. Force recurrence with an unused prime power

For Yellowstone-style greedy permutations (unused, shares a factor with `a(n-2)`, coprime to `a(n-1)`):
1. Prove nonemptiness of candidates via a large power of `a(n-2)`, then apply `Nat.sInf_mem` / `Nat.sInf_le` and eventual growth from injectivity.
2. If prime `p` stops dividing terms, pick a `p`-power `d` larger than the finite prefix so `d*t` is always available for `t > 1` dividing `a(n-2)`.
3. At the first prime factor `q > d`, greediness contradicts `d*g ≤ d*k < q*k`, bounding late terms by `d²` against eventual growth.

---

## Finite certificates for counting arguments

### 60. Bound prime counts with a periodic correction

To upper-bound primes in every interval `(x, y]` above a wheel modulus `M` (e.g., `M = 210` with `48` coprime classes, density `8/35`):
1. Store shifted prefix discrepancies `F r` packed in fixed base digits (adding `35` on eligible residues, subtracting `8` each step, shifting the minimum to `0`).
2. Check the maximum bound and wraparound transition via `decide +kernel` on `Fin M`.
3. Induct via `Nat.le_induction` keeping both endpoints so the error bound applies only once, independent of interval length.

### 61. Prove coverage of a table with adjacent intervals

To check `Good a b` over `a ≤ p < b` across consecutive rows (even when most rows are empty):
1. Require empty rows to prove compositeness and populated rows to verify their product and entries.
2. Prove `cover_ok` by list induction yielding `Good s (s + rows.length)`, making missing rows fail endpoint unification.
3. Combine blocks in a balanced tree using `join : Good a b → Good b c → Good a c`. Write any generator into your own `scratch/` directory rather than hardcoded proof paths.

---

## Symmetry and endpoint bounds

### 62. Reflect a power sum without dividing by two

To show a power sum `S` over `Finset.Ico 1 n` satisfies `S = -S` in `ZMod n` for odd exponent `n - 1` (even composite `n > 1`) without special-casing `n / 2`:
1. Use the involution `i ↦ n - i` with `Finset.sum_bij'`.
2. Apply `Nat.cast_sub`, `ZMod.natCast_self`, and `Odd.neg_pow` to derive `S = -S`.
3. Substituting `S = -1` gives `2 = 0` in `ZMod n`, so `n ∣ 2`, contradicting compositeness.

### 63. Tighten interval sums when the summands must be distinct

For disjoint lexicographic intervals in `ℤ × ℤ` containing a unique sum `x + y` with `x < y`:
1. Prove separation of blocks via `Nat.le_induction` and recover witnesses using `Set.ncard_eq_one`.
2. When both summands lie in the same block, strict order tightens the lower sum by `+(0, 1)` and upper sum by `-(0, 1)`.
3. Unfold coordinates and close via `omega`.

---

## Bounds from divisibility and averaging

### 64. Bound a geometric sum's length by its prime divisors

If `q ≥ 2` and `g q k = ∑ i ∈ range k, q^i` divides `2^a * 3^b`, prove `k ≤ 2`:
1. Show `i ∣ k → g q i ∣ g q k` via `Finset.sum_range_add` and `pow_add`.
2. Rule out `3 ∣ k` and `4 ∣ k` by `interval_cases` on residues and `Nat.dvd_prime_pow`.
3. For `k > 2`, the odd divisor `d = k` or `k / 2` yields `g q d` coprime to `2` and `3`, forcing `g q d = 1` against the term `q`.

### 65. Clip the errors before taking a Cesàro mean

If `a n` is eventually bounded between `ΔP n - e n` and `ΔQ n + e n` with `P n / n`, `Q n / n`, and `e n` tending to `0` (`e ≥ 0` eventually):
1. Set `lo = min (a - ΔP) 0` and `hi = max (a - ΔQ) 0` so `ΔP + lo ≤ a ≤ ΔQ + hi` holds everywhere.
2. Squeeze `lo, hi → 0`, apply `Tendsto.cesaro`, telescope with `Finset.sum_range_sub`, and squeeze `a`'s mean.

### 66. Test uniqueness by moving both summands one step

For intervals `[l, r]` and `[m, n]` in lexicographic `ℤ × ℤ` with `δ = (0, 1)` where `w = x + y` (`x < y`) is unique:
1. Build an endpoint witness by splitting at `w ≤ l + n`.
2. Try `(x + δ, y - δ)`: `abel` preserves the sum, so uniqueness forces `x = x + δ`, a contradiction unless a boundary blocks the move.
3. For coincident intervals this forces `w` within 1–2 steps of a doubled endpoint; handle singleton intervals separately.

---

## Finite searches over indexed primes

### 67. Count primes and check their witnesses in one pass

To check a property of `Nat.nth Nat.Prime i` for bounded `i` in one pass:
1. For `p ≤ k^2`, use `2 ≤ p ∧ p.gcd (Nat.factorial (min (p - 1) k)) = 1` to decide primality in both directions (preserving exact indices).
2. Carry `(prime_count, all_checks_ok)` and induct with `Nat.count_succ` and `Nat.nth_count hp`.
3. Verify the bounded scan with `decide +kernel`.

---

## Finite length and finite solution sets

### 68. Minimize the image of an endomorphism fixing a submodule

To construct an injective hull inside a finite-length injective module `J` from an embedding `i : M →ₗ[A] J`:
1. Use Artinianity (`wellFounded_lt.has_min`) to pick a minimal range `N` among endomorphisms of `J` fixing every `i x` (witnessed by `id`).
2. Restrict codomain to `p : J →ₗ[A] N`; any endomorphism `e` of `N` fixing `p.comp i` is surjective by minimality and injective by `IsNoetherian.injective_of_surjective_endomorphism`.
3. Invert `p.comp N.subtype` and compose with `p` to retract `J` onto `N`, transferring injectivity from `J` to `N`.

### 69. Project finite tuples to bound an interval endpoint

From a finite set of harmonic solutions `(x, b, c)`:
1. Extract `⟨B, hB⟩` from `(hf.image (fun t => t.2.1)).bddAbove` before introducing interval endpoints (works even if empty).
2. Rewrite reciprocal sums over `Finset.Icc a b` (`1 ≤ a ≤ b`) as `harmonic b - harmonic (a - 1)` using `Finset.sum_Ico_eq_sub`.
3. Apply `hB` at `(a - 1, b, c)` and discharge endpoint inequalities via `omega`.

## Kernel-cheap finite certificates inside full proofs

### 70. Use kernel-cheap finite certificates inside COMPLETE proofs (`lts-fleet inline`)

> **CLOSED-ONLY & DEGENERATE-SPLIT GATE ACTIVE:** Do **NOT** submit unclosed partial reductions (leaving any `H1..Hk` open), trivial small-prefix peel-offs (e.g. proving `n ≤ 300` while leaving the unreduced tail in `H2`), single-hypothesis re-wraps, or tautological splits — `lts-fleet atomic-submit` mechanically refuses those (`exit 2`). Use these Lean 4 kernel speedup techniques inside standalone `proofs/<root>.lean` closures (inlined via `lts-fleet inline`) or complete atomic bundles that close every declared `H1..Hk`.

1. Pick any auxiliary bound `N` so every witness lies below a square `B²`. Prove one soundness lemma `tp_sound` or `tp_iff`: trial division by every `d < B` decides primality below `B²`, via `Nat.minFac_sq_le_self`.
2. State a `table : ∀ n < N+1, n = 0 ∨ ∃ witness < bound, <Bool checks>` and close it with `decide +kernel`. Derive the finite subgoal by unpacking `table` and applying the soundness lemma, then combine it with the proof of the remaining cases inside the same proof file.
3. Put `set_option maxRecDepth … in` inside the tactic (`by set_option maxRecDepth 100000 in decide +kernel`) or after a docstring.
4. Make large tables kernel-cheap:
   - Pack each witness tuple into one `Nat` (base 256/512) and state `∃ L : List ℕ, cover ∧ L.all check`. Typed tuple literals hit heartbeat limits near 2k entries; packed `Nat`s handle 20k.
   - Avoid `getD` and membership scans over long lists. Prove sortedness and gaps with `List.IsChain`, completeness with `Sublist` of mapped ranges, and soundness with `zipWith`, one `decide +kernel` per lemma (compact for thousands of entries).
   - Count primes with `count (fun m => 2 ≤ m ∧ m.minFac = m)` and convert by `filter` extensionality. `Nat.count Nat.Prime` through `decide` is kernel-memory heavy.
5. Keep case dispatch and `decide +kernel` inside kernel limits:
   - Explicit witnesses per case (`interval_cases m` with `⟨p, q, by norm_num, …⟩` per row) work for thousands of rows if grouped: one private block lemma per ~50 rows, then a two-level dispatcher (groups of ~1000 via `rcases Nat.lt_or_ge`, each calling its blocks). A flat 200-way `rcases` hits the whnf heartbeat limit.
   - Kernel `decide` over more than about 1500 rows runs out of memory. Split the table into bounded `PLift`-wrapped `decide +kernel` chunks (keeping `<= 20` top-level `decide +kernel` declarations per file — see Patterns 22 and 25) so each chunk frees its kernel heap sequentially.
   - `Decidable` synthesis fails for a bounded `∀` with three chained implications. Conjoin the antecedents into one hypothesis.
   - `norm_num` primality certificates hit kernel deep recursion once a witness exceeds about `2·10^8`.
   - Never put `List.range (m / c)` inside a decided per-row predicate: it materializes the list for every row and hits RSS caps. Use a fuel-recursive search (`srch m q f := check m q || srch m (q+1) f`); 500 rows per chunk then decide in 15–30 s.
6. **Direct closure & structural decomposition rules:**
   - Prefer `lts-fleet inline` into a single `proofs/<root>.lean` whenever a full proof fits `<= 1,600 KiB`.
   - Do **NOT** close unvetted community (`mo-*`/`oeis-*`/`arxiv-*`/`mse-*`) targets via vacuous/misstated formalizations (`0` points in review).
   - Do **NOT** submit degenerate threshold-on-threshold or small-prefix peel-off splits.

---

## Decimal digit products

### 71. Recover an odd suffix one digit at a time

Suppose `5^k ∣ t` and the last `k` decimal digits of `t` are odd. These conditions determine `t % 10^k` uniquely (for lengths 1–5: `5`, `75`, `375`, `9375`, `59375`).

1. Start with `s₀ = 0`. From `sⱼ = t % 10^j`, oddness of the next quotient gives `t ≡ sⱼ + 10^j [MOD 2 * 10^j]` (`Nat.mod_add_div`, `Nat.mod_mul_right_mod`, `Nat.mod_mul_right_div_self`).
2. Restrict to `2^(j+1)` (`Nat.ModEq.of_dvd`), combine with `0 mod 5^(j+1)` via `Nat.chineseRemainder`, and reduce mod `10^(j+1)` using `Nat.modEq_and_modEq_iff_modEq_mul`.
3. For odd digit products, verify digit lengths before calling `Nat.getD_digits` and `List.dvd_prod`, and before `Nat.digits_append_digits` (no zero digits prevents dropped places).

Pair this suffix lemma with the upper-digit argument inside a single complete proof or genuine structural decomposition.

---

## Practical numbers

### 72. Split a divisor sum into a quotient and a remainder

If `k` is practical and `1 ≤ m ≤ k + 1`, then `k * m` is practical. For each `n ≤ k * m`, both `n / m` and `n % m` are at most `k`; represent each by a subset of `k.divisors` (empty set for zero).

1. Scale the quotient subset by `m` via `Finset.image` so both subsets consist of divisors of `k * m`.
2. Prove disjointness by size: every scaled divisor is `≥ m`, while every remainder divisor is `≤ n % m < m` (`Finset.single_le_sum`).
3. Combine `Finset.sum_union`, `Finset.sum_image` (cancel positive `m`), `Finset.mul_sum`, and `Nat.mod_add_div`.

For `u ≤ v ≤ 2*u`, start from practical `2^u` and take `m = 1 + 2^(v-u)` to prove practicality of `2^u + 2^v` (use `le_total` for unordered exponents).

---

---

## Fast Tactic Profiling Checklist
- Expose slow lines immediately: `lts-fleet compile --worker <x> --max-heartbeats 60000 --file ...`
- Avoid broad `split_ifs at *` or `simp_all` in large proof contexts — target exact hypotheses (`split_ifs at h ⊢`).
- Prefer targeted Mathlib imports over monolithic `import Mathlib` to cut compile overhead from ~45s to ~10–15s.
- Always stay strictly under `1,850 KiB` for `proofs/` (`512 KiB` for `reductions/` and `statements/`) and verify legal `set_option` forms (`maxHeartbeats`, `maxRecDepth`, `synthInstance.*` with numeric value + `in`).
