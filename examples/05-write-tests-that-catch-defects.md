# Write tests that catch defects

**Your task:** You need to test a new order endpoint, including access permissions.

## Example input (Spring Boot / JUnit)
```text
GET /orders/ORDER-A
Caller tenant=T-A, order tenant=T-A -> authorized result
Caller tenant=T-B, order tenant=T-A -> deny per API policy
No authenticated caller -> authentication error
Unknown order ID -> existing not-found policy
```

## Before: vague prompt
```text
Write unit tests for this controller.
```
**What's missing:** AI may mock away the important security checks or write tests for only the success case.

## After: clear prompt
```text
Context: You need tests for GET /orders/{id}. The service returns an order DTO or not-found, with the normal exception handler. A user must be allowed to see the order's tenant.
Task: First list cases: 200 for an allowed user, missing order, unauthenticated user, wrong tenant and bad ID. Choose unit, MVC slice or integration tests using our setup; explain why. Use real security configuration for permission tests. Write tests with our versions. Don't invent Spring beans or test fixtures; name missing ones.
```

## Why it works better
The prompt asks which type of test is needed and covers bad inputs and denied requests.

## What you should check
Run the tests. In a disposable local copy, temporarily weaken tenant filtering and confirm the relevant test fails. Restore and rerun the full suite. Check Spring's test imports and security setup [R10]. Use the real application tenant identity mechanism and test server-side permission checks.

> **Watch out:** A controller test with a mocked service does not prove the database query filters tenants correctly.

**Example note:** Synthetic input; the proposed checks have not been run.
