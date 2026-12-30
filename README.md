<p align="center">
  <img src="assets/genaifolks-logo.webp" width="220" alt="GenAIFolks">
</p>

# Prompt Engineering for Software Developers

**Practical patterns, real-world examples, and reusable prompts for better software engineering.**

A hands-on GenAIFolks playbook for developers who know how to code but want to work more effectively with AI. Written for engineers with 1–2 years of experience, with enough depth to use in professional teams.

[Read the playbook](manuscript.md) · [Browse 27 prompts](prompt-library.md) · [Cheatsheet](cheatsheet.md) · [Checklist](checklist.md) · [GenAIFolks.com](https://genaifolks.com)

<p align="center">
  <a href="manuscript.md"><img src="assets/cover.png" width="340" alt="Playbook cover — Prompt Engineering for Software Developers"></a>
</p>

## What you will learn

- Write a clear engineering prompt using the TRACE framework.
- Give AI the right source files, tests, errors and constraints.
- Apply eight practical prompting patterns to everyday development.
- Debug, refactor, test and review code without relying on AI's guesses.
- Check generated responses, protect sensitive data and know when to investigate manually.

## Start here: TRACE

| Field | What to include |
| --- | --- |
| **T — Task** | What should AI do? What is out of scope? |
| **R — Repository context** | Which files, logs, versions or rules matter? |
| **A — Acceptance criteria** | What would success look like? |
| **C — Constraints** | What must remain unchanged? |
| **E — Expected output** | Explanation, code diff, tests, JSON or another format? |

Instead of asking **"Fix this bug"**, try:

```text
TASK: Explain why the invoice equality test fails.
REPOSITORY CONTEXT: Java 17, attached InvoiceMatcher and failing test.
ACCEPTANCE: 2.0 and 2.00 represent the same amount.
CONSTRAINTS: Preserve currency, null and rounding rules.
EXPECTED OUTPUT: Explain the cause, propose a minimal change
and list regression tests. Flag any missing information.
```

Verify the proposed change against the source, requirements and tests. Never assume a test passed just because AI says it did.

## Read the playbook

| Chapter | Topic |
| --- | --- |
| 1 | [Thinking in prompts](manuscript.md#01--thinking-in-prompts--write-a-prompt-like-a-good-jira-ticket) |
| 2 | [Anatomy of an effective prompt](manuscript.md#02--anatomy--trace-five-things-to-put-in-your-prompt) |
| 3 | [Essential prompting patterns](manuscript.md#03--essential-patterns--four-simple-ways-to-ask-ai) |
| 4 | [Prompting across engineering tasks](manuscript.md#04--engineering-tasks--01-understand-unfamiliar-code) |
| 5 | [Context engineering](manuscript.md#05--context-engineering--give-ai-the-right-files-not-every-file) |
| 6 | [Improving and evaluating AI outputs](manuscript.md#06--evaluation--ai-gave-you-a-patch-now-prove-it-works) |
| 7 | [Developer prompt library](manuscript.md#07--prompt-library--understand-and-plan) |
| 8 | [Developer prompting checklist](manuscript.md#08--developer-checklist--the-last-check-before-merge) |

Read the [complete manuscript](manuscript.md) in sequence or choose a scenario below.

## Ten practical examples

1. [Understand unfamiliar code](examples/01-understand-unfamiliar-code.md)
2. [Generate new functionality](examples/02-generate-new-functionality.md)
3. [Debug a defect](examples/03-debug-a-defect.md)
4. [Refactor legacy code](examples/04-refactor-legacy-code.md)
5. [Write tests that catch defects](examples/05-write-tests-that-catch-defects.md)
6. [Review a pull request](examples/06-review-a-pull-request.md)
7. [Design a REST API](examples/07-design-a-rest-api.md)
8. [Generate technical documentation](examples/08-generate-technical-documentation.md)
9. [Identify security vulnerabilities](examples/09-identify-security-vulnerabilities.md)
10. [Investigate performance problems](examples/10-investigate-performance-problems.md)

Each scenario has a weak prompt, an improved prompt, an explanation and concrete validation steps. Examples use Java, Spring Boot, REST APIs, Python, SQL and distributed systems. They are synthetic and have not been executed or benchmarked.

## Quick references

- [27 copy-ready prompt templates](prompt-library.md)
- [One-page TRACE cheatsheet](cheatsheet.md)
- [Developer prompting checklist](checklist.md)
- [Workflow diagrams](diagrams/README.md)
- [Primary documentation references](references.md)

## Download the designed edition

Visit [GenAIFolks.com](https://genaifolks.com) for the branded playbook and companion resources when published. This repository contains the editable Markdown edition.

## Contributing

Found an unclear explanation, a missing edge case or a better way to validate an example? Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## License

Original educational content is offered under [CC BY 4.0](LICENSE), with code snippets separately available under [MIT](LICENSE-CODE). The GenAIFolks branding is excluded from these licenses. Third-party references retain their own rights.

**Version 1.0 · 30 December 2026**

**Less hype. More building.**
