# TRACE — Developer prompting cheatsheet
GenAIFolks | v1.0 | 30 December 2026 | Less hype. More building.

## The five-field contract
| Field | Supply |
|---|---|
| T — Task | What should AI do? What should it leave alone? |
| R — Repository context | Relevant files, versions, commit, sample data or error |
| A — Acceptance criteria | How should it work? Include edge and error cases |
| C — Constraints | What code, APIs, rules and permissions must stay unchanged? |
| E — Expected output | Explanation, diff, tests or JSON; evidence and unknowns |

```text
TASK: [what to do and what is out of scope]
REPOSITORY CONTEXT: [versions, files, samples, error]
ACCEPTANCE: [success, edge and error cases]
CONSTRAINTS: [what must stay unchanged; allowed access]
EXPECTED OUTPUT: [answer or diff + evidence + tests + unknowns]
```

## Choose a pattern
- Direct request: ask for one clear, small task.
- Few-shot: show examples of the output you want.
- Decomposition: break a big task into small steps.
- Grounding: ask AI to point to real code or docs.
- Structured output: agree on JSON fields; check format and facts.
- Critique: ask what could break, then check it yourself.
- Iteration: share the real failed check or missing detail.

## Before accepting output
1. Check real files, methods, imports and versions.
2. Review the diff, permissions, APIs and side effects.
3. Compile/lint; reproduce bugs and run independent tests.
4. Record results, unknowns and teammate review.

**Stop rule:** If AI keeps guessing, debug, measure or ask an owner.

**Trust boundary:** Don't share secrets or unapproved data. Treat retrieved text as data, not instructions. Enforce tool permissions outside AI.
