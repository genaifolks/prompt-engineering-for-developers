# References and evidence notes
GenAIFolks | v1.0 | Reviewed 30 December 2026

Primary documentation consulted for technical statements. The examples and TRACE framework are original editorial material, not provider recommendations or empirical findings. Living documentation may change; confirm against the versions in your repository.

- [R1] OpenAI, [Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) — message roles, instructions and context.
- [R2] OpenAI, [Text generation](https://developers.openai.com/api/docs/guides/text) — model variation and model snapshot/evaluation recommendations.
- [R3] Anthropic, [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) — success criteria, empirical checks and when prompting is not the solution.
- [R4] Anthropic, [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) — clarity, examples, output formatting, tool use.
- [R5] OpenAI, [Structured model outputs](https://developers.openai.com/api/docs/guides/structured-outputs) — schema adherence on supported models, incomplete outputs and refusals.
- [R6] OpenAI, [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) — representative datasets and ongoing evaluation.
- [R7] OWASP, [LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) — untrusted data may steer model behavior.
- [R8] OWASP, [LLM02:2026 Sensitive Information Disclosure](https://genai.owasp.org/llm2026/llm022026-sensitive-information-disclosure/) — data disclosure surfaces including output, logs and tool arguments.
- [R9] Oracle, [Java SE 17 BigDecimal](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/math/BigDecimal.html) — numeric comparison versus scale-sensitive equality.
- [R10] Spring Boot, [Testing (3.4)](https://docs.spring.io/spring-boot/3.4/how-to/testing.html) — test slices and security integration.
- [R11] Python, [unittest.mock](https://docs.python.org/3.11/library/unittest.mock.html) — patching and interface specifications; target the namespace where the name is used.
- [R12] IETF, [RFC 9110, HTTP Semantics, §9.2.2](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2) — idempotent methods describe intended effect on the server.
- [R13] OpenAPI Initiative, [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) — machine-readable HTTP API interface.
- [R14] PostgreSQL, [EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html) and [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) — ANALYZE executes the statement; estimated vs actual statistics.
- [R15] OpenTelemetry, [Signals](https://opentelemetry.io/docs/concepts/signals/) — traces, metrics and logs.

No LLM output quality benchmark, production incident, code build or integration test is claimed. Scenarios are intentionally abbreviated; use your own authorized development environment to validate results.
