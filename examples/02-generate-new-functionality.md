# Generate new functionality

**Your task:** Your next ticket is to add status filtering and pagination to the order list.

## Example input (Spring Boot / REST)
```http
GET /orders?status=PENDING&page=0&size=20
Authorization: Bearer <synthetic-token>
Expected response: existing paged OrderSummary shape
Negative case: size=101 -> existing validation error envelope
```

## Before: vague prompt
```text
Add a search endpoint.
```
**What's missing:** It leaves page size, sort order, response and data permissions up to AI.

## After: clear prompt
```text
Context: Your ticket asks for status filtering and paging on GET /orders. Java 17, Spring Boot 3.4, existing OrderSummary DTO and trusted server-side caller tenant (customer/account group).
Task: Extend GET /orders with status, page and size. Follow the existing controller, service and repository. Keep OrderSummary and tenant filtering. Default size 20; allow 1-100; reject bad status. Sort by createdAt then id. No new dependencies. Show changed files and diff, plus tests for invalid input, empty page and access across tenants.
```

## Why it works better
The task has clear inputs, output, rules and tests. AI is less likely to build an unrelated API.

## What you should check
Check methods and imports, compile, then test page size 101, empty results, same-timestamp orders and two different tenants. Verify that orders with the same timestamp are consistently sorted by id.

> **Watch out:** A tenant ID sent by the client is not proof they can access that tenant.

**Example note:** Synthetic input; the proposed checks have not been run.
