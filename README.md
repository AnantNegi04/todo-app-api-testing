# API Testing & QA — To-Do App Backend

A hand-built Postman test suite for a real production-style REST API (Node.js/Express, MySQL, JWT auth), covering positive, negative, and security testing — including two real bugs found and fixed as a direct result of this testing work.

**App under test:** [To-Do-List-App](https://github.com/AnantNegi04/Fullstack-todo-productivity-app) — a full-stack task manager with JWT auth, scheduled reminders, and Web Push notifications.

This repository contains the test suite, the API documentation it validates against, and a written account of the testing methodology and findings below.

---

## What's in this repo

| File | Purpose |
|---|---|
| `postman/collections/` | The full Postman test suite (positive, negative, and security folders) |
| `postman/environments/` | Environment template (credentials/tokens excluded) |
| `postman/README.md` | Detailed suite documentation — structure, how to run it, testing approach |
| `API_DOCUMENTATION.md` | Full endpoint reference (routes, request/response shapes, status codes) for the API under test |

---

## Why this exists

This suite was built as a dedicated testing pass on the application's backend after a full code review, specifically to validate authentication, authorization, and input handling — not just "does the happy path work." The goal was to test the API the way an actual attacker or a careless client would use it, not just the way the frontend uses it.

## Testing approach

**Positive testing** — every route has a request exercising its documented success path, with assertions on status code and response shape.

**Negative testing**, organized by category rather than duplicated per route:
- Missing required fields, tested by omission, individually per field
- Malformed-but-present values (e.g. an invalid date string that passes a "field exists" check but fails downstream)
- Nonexistent resource IDs, independent of any ownership question
- Authentication failures (no token, malformed token) — tested once against a representative route, since the failure path is shared middleware, not per-route logic

**Security testing (IDOR)** — the core of this suite. Every mutating task route is tested with a second, independently-created user attempting to affect the first user's data. Each test verifies two independent facts: what the attacker's own response claims happened, **and** the actual resulting data state, confirmed via a separate, legitimately-authenticated verification request fired from inside the test script. This distinction mattered directly — one of the two bugs below was only caught because the response code alone was misleading.

---

## Findings

### 1. Silent no-op mutations reported as success — found & fixed
Five mutating routes (`DELETE`, and four `PUT` variants) filtered every query by resource ownership (`WHERE id = ? AND user_id = ?`) but never checked whether the query actually affected any rows before responding. A request against a resource you didn't own — or one that no longer existed — still received an unconditional `200` success response, silently doing nothing.

Reproduced with a working two-step verification: an unauthorized delete attempt returned `200 { "message": "Deleted" }`, while a follow-up authenticated fetch showed the resource completely untouched. Fixed by checking `affectedRows` and returning `404` before the success path, across all five routes.

### 2. Data-integrity bug in push subscription storage — found & fixed
A database table intended to enforce uniqueness on a *combination* of two columns (`user_id` + `endpoint`) had its actual live constraint on only one of them. Two different users subscribing with a matching value silently collided, and the second subscription overwrote the first rather than coexisting — invisible until directly inspecting the table, since every individual request still returned success.

Found while diagnosing why notifications weren't reaching a second test account, traced to the schema via `SHOW CREATE TABLE`, and corrected with a live `ALTER TABLE`.

### 3–4. Two further issues, one deferred, one fixed
An input-validation gap (a malformed date field returns a generic `500` instead of a client-actionable `400`) is documented and deliberately left open, alongside a since-resolved missing-authentication issue on an internal debug route. Full detail, including why each decision was made, is in [`API_DOCUMENTATION.md`](./API_DOCUMENTATION.md#known-issues--limitations).

---

## A note on test design

A handful of tests in this suite are intentionally left **failing** — they document known, unresolved issues rather than being loosened to show green. A passing suite that hides a known gap is less useful than a suite that honestly reports one. Each deliberately-failing test is commented with what it proves.

---

## Stack under test

Node.js · Express · MySQL (mysql2) · JWT · bcrypt · Web Push (VAPID) · node-cron

**Testing tools:** Postman (collection scripting, `pm.sendRequest` for cross-user verification, environment-based token management)
