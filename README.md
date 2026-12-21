# n8n-workflow-patterns

Two small, importable n8n workflows that each solve one common production problem: concurrency control and null-safe webhook handling.

Both are written from scratch with invented endpoints. Every credential is a placeholder, and no workspace, account or webhook identifiers are included.

## Why it exists

Webhook-driven automations tend to break in the same two ways: overlapping runs hit a rate-limited API at once, and an incoming payload is missing a field the next node assumed was there. These are minimal examples of the fix for each.

## How to run

1. In n8n, choose Workflows, then Import from File, and select a JSON file from `workflows/`.
2. Replace `REPLACE_WITH_YOUR_WEBHOOK_PATH` in the Webhook node.
3. For the concurrency workflow, create a Header Auth credential and select it on the HTTP node (the file ships with `REPLACE_WITH_CREDENTIAL_ID`). Change the placeholder URL `https://api.example.invalid/v1/records` to an endpoint you control.
4. Use the test URL with a POST request, then activate the workflow to use the production URL.

| Workflow | Problem | File |
|---|---|---|
| Concurrency control | Overlapping runs hit the same limited resource | `workflows/concurrency-control.json` |
| Null-safe webhook | Missing or malformed fields break downstream nodes | `workflows/null-safe-webhook.json` |

---

## 1. Concurrency control

**Problem.** Several webhook calls arrive together and each starts a run. The runs hit the same rate-limited API at once and some fail or create duplicates.

**Fix.** A single-flight lock. The first Code node checks a timestamp in workflow static data. If a lock is held and younger than 2 minutes, the run is turned away with a 429 and a retry hint. Otherwise it takes the lock, does the work, and a second Code node always releases it. The HTTP node is set to continue on error, so a failed call still reaches the release step. The 2-minute expiry means a crashed run cannot block the workflow forever.

**Limits.**
- Static data is saved only in production (active) executions, so test it by activating the workflow.
- It is per workflow and per n8n instance. In queue mode with several workers, use an external lock (for example Redis) instead.
- For a global cap rather than a per-workflow one, n8n also has an instance-level concurrency setting for production executions; check the docs for your version.

## 2. Null-safe webhook handling

**Problem.** A sender omits `contact`, sends `email` as null, or sends an employee count as text. A later node reads `body.contact.email` and the run errors on an undefined property.

**Fix.** One Code node reads every field defensively with `??` and optional chaining, trims and lowercases strings, coerces numbers or falls back to `null`, and builds a `problems` list. An IF node then answers 200 (with warnings) or 422 (with the reasons), so the sender gets a useful response instead of a 500.

**Try it.**

```
# valid, with a warning
{"contact": {"email": "a.person@example.com"}}

# rejected with 422
{"contact": {"email": null}}

# rejected with 422
{}
```

## Licence

MIT.
