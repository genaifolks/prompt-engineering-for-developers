# Debug a defect

**Your task:** A unit test says two equal invoice amounts are different.

## Example input (Java / BigDecimal)
```java
boolean sameAmount(BigDecimal expected, BigDecimal actual) {
    return expected.equals(actual);
}
// Expected: sameAmount(new BigDecimal("2.0"),
//                      new BigDecimal("2.00")) == true
```

## Before: vague prompt
```text
Fix wrong totals.
```
**What's missing:** It doesn't say how to reproduce the problem. AI may change the rounding rule and damage correct billing behavior.

## After: clear prompt
```text
Context: InvoiceMatcher should consider 2.0 and 2.00 equal in value, but returns false. You don't yet have the null-handling rule.
Task: Inspect the attached method and failing assertion in Java 17. Explain the smallest likely cause. Keep the exact numeric precision, currency rules and rounding behavior. If null policy is needed, ask for it. Suggest a small diff and tests for equal values with different scales, and unequal values.
```

## Why it works better
The prompt focuses on the failing comparison instead of changing unrelated calculations.

## What you should check
Run the test on old code and see it fail. Apply the fix locally and rerun it. Check zero, negative, unequal and null cases per the contract. Read the BigDecimal docs [R9]. Use this snippet to test the bug, not as a complete billing implementation.

> **Watch out:** Fixing this comparison does not prove the entire billing flow works.

**Example note:** Synthetic input; the proposed checks have not been run.
