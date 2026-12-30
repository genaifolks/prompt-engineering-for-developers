# Refactor legacy code

**Your task:** You've been asked to make a long method easier to read without breaking it.

## Example input (Java monolith)
```java
// Legacy method's visible side-effect sequence:
order.markFulfilled();
orderRepository.save(order);
audit.record(order.getId(), "FULFILLED");
notifier.send(order.getId());
```

## Before: vague prompt
```text
Clean up this 300-line method.
```
**What's missing:** AI may change the order of actions or how errors are handled, even if the new code looks cleaner.

## After: clear prompt
```text
Context: You need to make a long FulfillmentService method easier to read. It updates the order, saves it, writes an audit entry and sends a notification. Other code relies on the existing exceptions.
Task: First list everything the method does, including errors and the order of database/audit/notification actions. Suggest characterization tests (tests that record existing behavior). After review, extract small named methods. Keep the public signature, transaction boundary, exceptions and audit-before-notify order. No new libraries or patterns. Return small diffs and a rollback point.
```

## Why it works better
Refactoring means changing the structure without changing behavior. Tests protect the things callers depend on.

## What you should check
Run the behavior tests before and after; compare audit records, call order and exceptions. Ask a maintainer to review transactions. If the notification fails, confirm whether save and audit should remain or roll back. Do not invent that rule.

> **Watch out:** High line coverage can miss side effects. Test what the method actually does.

**Example note:** Synthetic input; the proposed checks have not been run.
