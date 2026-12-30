# Identify security vulnerabilities

**Your task:** You need to check that users can only read orders they are allowed to see.

## Example input (Multi-tenant REST service)
```java
// Simplified excerpt, not complete security context:
@GetMapping("/orders/{id}")
OrderSummary get(@PathVariable UUID id) {
    return service.findById(id);
}
```

## Before: vague prompt
```text
Make this API secure.
```
**What's missing:** It is too broad. AI might invent a fix or claim the endpoint is now fully secure.

## After: clear prompt
```text
Context: GET /orders/{id} calls findById(id). Authentication provides a trusted tenant identity, but you cannot see the authorization check in the service yet.
Task: Review only the authorized local code for tenant isolation, input validation and sensitive logging. Trace the caller's identity and order ID from controller to database. Point to checks and flag missing code as unknown. Suggest minimal defensive changes and bad-input or cross-tenant tests with synthetic data. No secrets, exploit steps or full-security claims. Flag security review.
```

## Why it works better
The key question is whether one tenant can see another tenant's order. The prompt asks for evidence and a test.

## What you should check
Use two fake tenants in a controlled environment. Verify access is denied and no sensitive data is logged. Run approved security checks and get review. Use the authenticated identity, not a tenant ID supplied by the caller.

> **Watch out:** The check could exist in another layer. Follow the full request path before claiming a confirmed issue.

**Example note:** Synthetic input; the proposed checks have not been run.
