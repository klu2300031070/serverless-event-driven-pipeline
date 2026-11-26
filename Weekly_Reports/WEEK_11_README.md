# Serverless Event-Driven Data Pipeline

## Week 11 — Functional, Contract & Schema-Integrity Verification (Test Suite T1)

**Project Phase:** Week 11  
**Milestone:** End-to-End Functional Verification (`T1`) & Schema Integrity Validation  
**Objective:** Execute unit boundary tests and live end-to-end integration tests (`T1`) across API Gateway, `UserService`, DynamoDB, EventBridge, and `UserEmailServiceBrevo` using deterministic synthetic payloads.

---

## 1. Week 11 Objective

Aligned with ISO/IEC/IEEE 29119-3:2021, Week 11 validates functional requirements `REQ-F01` through `REQ-F07` (`E-TST-001`) against the live deployed CloudFormation stack:

- Verify component-level input validation and error branch handling.
- Execute end-to-end `POST`, `GET`, `PUT`, and `PATCH` workflows against `ApiEndpoint`.
- Confirm DynamoDB persistence accuracy and `ConditionalCheckFailedException` (`404`) behavior.
- Confirm EventBridge `UserCreated` / `UserUpdated` routing isolation and Brevo SMTP HTTP `201`/`202` acceptance.

---

## 2. Verification Test Matrix Executed (`T1`)

| Verification Area | Stimulus / Payload | Expected & Observed Outcome | Status |
|---|---|---|---|
| **User Creation (`POST /user`)** | Valid synthetic `{userid, name, email}` | Item persisted in `UsersTable`; `UserCreated` emitted (`FailedEntryCount = 0`); `HTTP 201` returned | ✅ Passed |
| **Single & Bulk Retrieval (`GET`)** | `GET /user/{userid}` & `GET /user` | Exact persisted record (`HTTP 200`); `{count, users}` scan (`HTTP 200`); missing ID (`HTTP 404`) | ✅ Passed |
| **Update & Routing Isolation (`PUT`/`PATCH`)** | Valid partial update on existing `userid` | Item updated in `UsersTable`; `UserUpdated` emitted without triggering welcome email; `HTTP 200` | ✅ Passed |
| **Non-Existent Update Guard** | `PUT /user/nonexistent-id` | DynamoDB `ConditionalCheckFailedException` mapped to `HTTP 404`; no orphaned `UserUpdated` event | ✅ Passed |
| **Input & Email Syntax Validation** | Missing fields, non-JSON body, `'invalid-email'`, `'user@domain'`, whitespace | Rejected by `JSON.parse` / `/^\S+@\S+\.\S+$/` prior to DynamoDB write; `HTTP 400` returned | ✅ Passed |
| **Asynchronous Email Delivery** | `UserCreated` event matched by `UserCreatedSubscriberBrevo` | `UserEmailServiceBrevo` invoked; CloudWatch Logs confirm Brevo API HTTP `201`/`202` acceptance | ✅ Passed |

---

## 3. Data-Quality & Privacy Audit

- **Synthetic Data Only:** All `T1` fixtures use synthetic `userid` strings and synthetic `@example.com` email addresses; zero real PII was transmitted or logged.
- **Event Lineage Integrity:** Identical `{userid, name, email}` fields were verified across the DynamoDB item and the EventBridge `Detail` JSON payload.
- **Zero Lost Events:** `100%` of valid `POST`, `PUT`, and `PATCH` requests persisted accurately (`0%` unexplained event loss).

---

## 4. Week 11 Completion Status

| Item | Status |
|---|---|
| Unit & boundary validation tests (`HTTP 400` / `404` branches) | ✅ Passed |
| Live E2E `T1` CRUD + EventBridge + Brevo integration | ✅ Passed (`E-TST-001`) |
| `REQ-F01` through `REQ-F07` acceptance confirmed | ✅ Passed |
| Zero PII compliance verified in logs and payloads | ✅ Verified |

---

## 5. Next Week — Week 12

1. Execute **Test Suite `T2` (Load-Ramp Performance)** across both the serverless pipeline and the 24x7 always-on baseline.
2. Execute **Test Suite `T3` (Burst-Spike Elasticity)** following zero-traffic idle intervals.
3. Capture throughput (`X_out`), end-to-end latency (`L_e2e`), cold-start vs. warm behavior, and baseline queuing pressure.

---

## Week 11 Definition of Done

**All `T1` functional and schema-integrity tests pass against the live stack → `FailedEntryCount = 0` and Brevo HTTP `201`/`202` are verified → `REQ-F01`–`REQ-F07` pass with zero waivers.**
