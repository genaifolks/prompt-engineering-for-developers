# Design a REST API

**Your task:** Your team needs an endpoint that cancels orders safely.

## Example input (HTTP / OpenAPI)
```text
PENDING -> CANCELLED   allowed
SHIPPED -> CANCELLED   forbidden
CANCELLED + repeat     policy to agree
Concurrent ship and cancel -> one valid terminal transition
```

## Before: vague prompt
```text
Design an API for order cancellation.
```
**What's missing:** It does not specify rules for cancelled orders, permission checks, compatibility or repeat requests.

## After: clear prompt
```text
Context: You need an API to cancel an order. Only PENDING orders can be cancelled; SHIPPED cannot. Clients may retry after a timeout. The current API is /v1.
Task: Compare REST resource/action options and recommend one with reasons. Define method, path, authorization, input, responses, allowed status changes, repeat requests and concurrent ship/cancel conflicts. Use the existing error format. Mark missing policy. Return an OpenAPI fragment for our spec version and contract tests. Don't assume POST can automatically be retried safely.
```

## Why it works better
The contract (what clients can expect) comes first. Repeat requests and state changes are explicit [R12–R13].

## What you should check
Validate the API spec with our tools. Test repeated cancellation, concurrent shipping/cancellation and existing client compatibility. Agree on the response to a repeated successful cancellation. Test it.

> **Watch out:** An API document cannot prevent two requests from changing state at the same time. The code/database must enforce the rule.

**Example note:** Synthetic input; the proposed checks have not been run.
