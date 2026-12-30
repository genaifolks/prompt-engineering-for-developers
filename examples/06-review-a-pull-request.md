# Review a pull request

**Your task:** A teammate adds a retry to an order event handler. You need to review it.

## Example input (Distributed order processing)
```diff
- handler.handle(message);
+ try {
+     handler.handle(message);
+ } catch (TimeoutException ex) {
+     handler.handle(message);
+ }
```

## Before: vague prompt
```text
Review this PR.
```
**What's missing:** AI might comment on formatting and miss the risk of processing the same order twice.

## After: clear prompt
```text
Context: A pull request (PR) adds a retry when an event handler times out. The message broker can also deliver an event more than once.
Task: Review the diff, original handler, database schema and consumer config. Look for behavior changes, duplicate effects, lost events and transaction boundaries. For each finding give severity, file/method, evidence, trigger, impact and a test or fix. Separate proven problems from possible risks. Skip unimportant style comments; say if no supported issue is found.
```

## Why it works better
The review looks for things that can break real behavior, not just code style.

## What you should check
Simulate duplicate delivery locally. Check the deduplication key (the ID used to spot repeat events), which writes commit together and the cited lines. Check if the first handler already committed before the timeout. Use the same event ID across retries.

> **Watch out:** Retrying does not guarantee exactly-once processing. Broker settings alone cannot guarantee that repeated handling has no extra business effect (idempotency).

**Example note:** Synthetic input; the proposed checks have not been run.
