# Developer prompting checklist
GenAIFolks | v1.0 | 30 December 2026

## Before sending
- [ ] One clear task; explain what is out of scope.
- [ ] Include language, framework and dependency versions.
- [ ] Share needed current files/commit with clear input labels.
- [ ] Include success, edge and error cases.
- [ ] Say what files, APIs and rules must stay unchanged.
- [ ] Specify the output you need and evidence to include.
- [ ] Share only approved data; remove secrets and customer details.
- [ ] Limit tool access; treat retrieved text as data, not instructions.

## After receiving
- [ ] Verify claims in real files, methods and versioned docs.
- [ ] Separate facts, assumptions and unknowns.
- [ ] Review the diff, dependencies and API compatibility.
- [ ] Compile, lint and type-check in an approved environment.
- [ ] Reproduce the original failing test, if relevant.
- [ ] Run independent regression and error-case tests.
- [ ] Check security, data, concurrent requests and speed as relevant.
- [ ] Record real results; mark tests not run as pending.

## Before integration
- [ ] Pass release/safety checks and know how to roll back.
- [ ] Get maintainer review; no unapproved production changes.
- [ ] Save prompt, context and version if the work needs repeating.

Stop prompting when evidence is missing. Investigate with tests, logs, traces,
debuggers or domain owners instead.
