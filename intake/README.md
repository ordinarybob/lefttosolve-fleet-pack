# Optimization Harvest Intake

Community submissions arrive via GitHub Issues labeled `optimization-harvest` (created from the in-app **Harvest Optimizations** modal in LeftToSolve Fleet or the structured issue form).

## Review Lifecycle

1. **Automated CI triage** scans every submission for privacy leaks, secrets, hidden Unicode, prompt-injection wording, dangerous shell commands, untrusted URLs, and unguarded Lean soundness violations.
2. Clean submissions receive `needs-security-review`; flagged submissions receive `security-flagged` with rule references (never echoing secrets).
3. Maintainers manually verify quality, mathematical/Lean soundness, and generalization before applying `approved-for-pack` and folding entries into canonical Markdown/JSON files.
4. Nothing in the intake queue is ever auto-merged or auto-applied to solver fleets.
