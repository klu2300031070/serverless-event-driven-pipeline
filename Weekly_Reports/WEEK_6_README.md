# Serverless Event-Driven Data Pipeline

## Week 6 — Extended CRUD Lifecycle, Input Validation & Data-Quality Guards

**Project Phase:** Week 6  
**Milestone:** Complete CRUD Routes (`CHG-01`), Schema Validation & Conditional Updates  
**Objective:** Close the CRUD lifecycle by adding `PUT` and `PATCH` routes, enforce strict JSON parsing and email syntax validation at the ingestion boundary, and guard updates against non-existent user IDs.

---

## 1. Week 6 Objective

During PDR/CDR design reconciliation (`CHG-01`), partial and full user updates were identified as essential for a complete enterprise CRUD lifecycle and clean domain-event separation (`UserCreated` vs. `UserUpdated`). Week 6 focuses on:

- Adding `UpdateUserRoute` (`PUT /user/{userid}`) and `PatchUserRoute` (`PATCH /user/{userid}`) to `template.json`.
- Implementing deterministic input and email validation before any database write.
- Enforcing DynamoDB `ConditionExpression: 'attribute_exists(userid)'` on updates.
- Verifying error contracts (`HTTP 400` and `HTTP 404`) across edge cases.

---

## 2. Change Request `CHG-01` — Complete CRUD Contract

| Method & Route | Request Contract | Success Response | Error Responses & Guards |
|---|---|---|---|
| `POST /user` | JSON `{userid, name, email}` | `201 Created` `{message, user, event}` | `400` Missing fields / invalid JSON / bad email regex; `500` Internal |
| `GET /user` | No body (table scan) | `200 OK` `{count, users: [...]}` | `500` DynamoDB / IAM error |
| `GET /user/{userid}` | Path param `userid` | `200 OK` `{user: {...}}` | `404` User not found |
| `PUT /user/{userid}` | Path `userid` + JSON `{name?, email?}` | `200 OK` `{message, user, event}` | `400` Missing `userid` / empty update / bad email; `404` `ConditionalCheckFailed` |
| `PATCH /user/{userid}` | Path `userid` + partial JSON | `200 OK` `{message, user, event}` | `400` Invalid payload; `404` `ConditionalCheckFailed` |

---

## 3. Data-Quality & Validation Guards

Three deterministic guards operate inside `UserService` before invoking DynamoDB or EventBridge:

1. **Strict JSON Parsing:** Request bodies pass through a `JSON.parse` `try/catch` block; malformed payloads immediately return `HTTP 400` with a descriptive JSON error.
2. **Whitespace Trimming & Email Regex:** Strings are trimmed and email addresses are validated using:
   ```javascript
   const validEmail = value => typeof value === "string" && /^\S+@\S+\.\S+$/.test(value.trim());
   ```
   Invalid values (e.g., `'invalid-email'`, `'user@domain'`, or whitespace-only strings) are rejected with `HTTP 400` prior to database access.
3. **Conditional Update Integrity:** Both `PUT` and `PATCH` invoke DynamoDB `UpdateCommand` with:
   ```text
   ConditionExpression: 'attribute_exists(userid)'
   ```
   When a caller targets a non-existent `userid`, DynamoDB raises `ConditionalCheckFailedException`, which `UserService` maps to `HTTP 404` (`'User not found'`) without writing phantom items or emitting spurious `UserUpdated` events.

---

## 4. Component Boundary Verification

Unit-level checks verified every validation branch in `UserService`:
- Missing `userid`, `name`, or `email` on `POST /user` → `HTTP 400`.
- Malformed email strings → `HTTP 400` before DynamoDB invocation.
- Empty `PUT` / `PATCH` update body → `HTTP 400`.
- Non-JSON request payload → `HTTP 400`.
- Non-existent `userid` on `PUT` / `PATCH` → `HTTP 404`.

---

## 5. Week 6 Completion Status

| Item | Status |
|---|---|
| `UpdateUserRoute` (`PUT /user/{userid}`) added to `template.json` | ✅ Completed |
| `PatchUserRoute` (`PATCH /user/{userid}`) added to `template.json` | ✅ Completed |
| Deterministic email regex & JSON syntax guards | ✅ Verified |
| `attribute_exists(userid)` conditional update guard | ✅ Verified |
| `CHG-01` logged and approved | ✅ Closed |

---

## 6. Next Week — Week 7

1. Execute Change Request `CHG-02`: transition asynchronous decoupling from the Week 2 generic SQS concept to a custom **Amazon EventBridge** bus (`UserEventsBus`).
2. Implement `PutEventsCommand` emission for `UserCreated` and `UserUpdated` domain events with `FailedEntryCount` checking.
3. Configure the `UserCreatedSubscriberBrevo` event rule filtering `detail-type = ['UserCreated']`.

---

## Week 6 Definition of Done

**All five HTTP API v2 CRUD routes are operational → malformed JSON and invalid emails are rejected at the ingress boundary → updates strictly enforce `attribute_exists(userid)`.**
