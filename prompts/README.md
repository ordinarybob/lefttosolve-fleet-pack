# Prompt Refinements

Proposed improvements to solver and overseer prompt instructions are tracked in [`prompts/PROPOSALS.md`](PROPOSALS.md) after automated intake screening and maintainer review.

- `prompt_refinement` cargo items target `prompts/PROPOSALS.md` (not this README).
- Entries in `prompts/PROPOSALS.md` are **never** auto-synced via `DOC_APPLY_MAP`; maintainers review and manually port accepted proposals into [LeftToSolve Fleet](https://github.com/ordinarybob/lefttosolve-fleet).

## Safety Requirements

- Keep proposals strictly generic (no local file paths, usernames, hostnames, emails, API tokens, or private backend/plugin names).
- Avoid untrusted external URLs, hidden Unicode/bidi/tag characters, shell download-and-execute pipes, or credential commands.
- Never propose relaxing Lean kernel soundness rules (zero custom axioms, zero unverified shortcuts).
