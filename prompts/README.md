# Prompt Refinements

Proposed improvements to solver and overseer prompt instructions live here before maintainers consolidate accepted entries into [LeftToSolve Fleet](https://github.com/ordinarybob/lefttosolve-fleet).

## Safety Requirements

- Keep proposals strictly generic (no local file paths, usernames, hostnames, emails, API tokens, or private backend/plugin names).
- Avoid untrusted external URLs, hidden Unicode/bidi characters, shell download-and-execute pipes, or credential commands.
- Never propose relaxing Lean kernel soundness rules (zero custom axioms, zero unverified shortcuts).
