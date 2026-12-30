# Understand unfamiliar code

**Your task:** You've joined a new team. Before changing an order feature, find out where the request goes.

## Example input (Java / Spring Boot)
```java
// OrderService.java (excerpt)
@Transactional
public Order create(OrderDraft draft) {
    Order saved = repository.save(Order.from(draft));
    publisher.publishEvent(new OrderCreated(saved.getId()));
    return saved;
}
```

## Before: vague prompt
```text
Explain this service.
```
**What's missing:** AI may guess what happens after a method call. You need to know exactly where the request goes and what it changes.

## After: clear prompt
```text
Context: You're new to a team. Your first task is to understand how a new order is saved. You have the controller, service, repository interface and event publisher, but not the listener.
Task: Use only the attached code. Trace OrderController.create -> OrderService.create -> OrderRepository.save. For each step name the file and method. Explain where the transaction starts, what is saved, which event is sent and what can fail. Mark missing listener behavior as unknown. Return a numbered flow and two questions to answer before editing.
```

## Why it works better
You learn the request flow, database changes and events before touching code.

## What you should check
Open each cited method. Check transaction settings and event listeners. Run the existing create-order integration tests. Check whether event publishing and listener execution are in the same transaction; the snippet alone cannot tell you.

> **Watch out:** A call-flow diagram cannot prove how Spring proxies, events or transactions behave at runtime.

**Example note:** Synthetic input; the proposed checks have not been run.
