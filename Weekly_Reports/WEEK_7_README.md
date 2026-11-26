# Serverless Event-Driven Data Pipeline

## Week 7 — Asynchronous Event-Driven Decoupling with Amazon EventBridge

**Project Phase:** Week 7  
**Milestone:** Custom EventBridge Bus, Domain Event Contracts & Rule Filtering (`CHG-02`)  
**Objective:** Decouple synchronous CRUD persistence from downstream processing using a custom Amazon EventBridge bus (`${AWS::StackName}-user-events`), structured `UserCreated`/`UserUpdated` domain events, and selective event-rule routing.

---

## 1. Week 7 Objective

Per `ADR-02` and Change Request `CHG-02`, Week 7 replaces the initial Week 2 generic SQS queue prototype with **Amazon EventBridge** to enable structured JSON pattern filtering, native multi-subscriber extensibility, and zero-code routing:

- Provision `UserEventsBus` (`AWS::Events::EventBus`) in `template.json`.
- Update `UserService` to emit `UserCreated` (on `POST`) and `UserUpdated` (on `PUT`/`PATCH`) events via `PutEventsCommand`.
- Enforce atomic publish verification (`FailedEntryCount > 0` error guard).
- Configure `UserCreatedSubscriberBrevo` (`AWS::Events::Rule`) to route only `UserCreated` events downstream.

---

## 2. Asynchronous Event Architecture

```text
UserService Lambda (POST / PUT / PATCH)
        │
        ├── 1. Persist to UsersTable (DynamoDB)
        │
        ├── 2. PutEventsCommand (Source: "user.service")
        │       └── Check result.FailedEntryCount === 0
        │
        └── 3. Return HTTP 201 / 200 to API Client
                │
                ▼ (Asynchronous)
UserEventsBus (${AWS::StackName}-user-events)
        │
        ├── DetailType: "UserCreated" ──▶ UserCreatedSubscriberBrevo ──▶ UserEmailServiceBrevo
        │
        └── DetailType: "UserUpdated" ──▶ Available for audit/extensibility subscribers (no email re-trigger)
```

---

## 3. Domain Event Schema & Publication Guard

### Event Envelope Specification
- **Event Bus:** `${AWS::StackName}-user-events`
- **Source:** `'user.service'`
- **DetailType:** `'UserCreated'` | `'UserUpdated'`
- **Detail Payload:**
  ```json
  {
    "userid": "user-001",
    "name": "Synthetic User",
    "email": "user001@example.com"
  }
  ```

### Publication Integrity Logic (`UserService`)
```javascript
async function publish(type, user) {
  const result = await events.send(new PutEventsCommand({
    Entries: [{
      EventBusArn: BUS,
      Source: "user.service",
      DetailType: type,
      Detail: JSON.stringify({ userid: user.userid, name: user.name, email: user.email })
    }]
  }));
  if (result.FailedEntryCount > 0) throw new Error("Could not publish " + type + " event");
}
```
Checking `result.FailedEntryCount > 0` guarantees that silent EventBridge rejections cannot pass unnoticed as successful API operations.

---

## 4. Event Filtering & Loop Prevention

The `UserCreatedSubscriberBrevo` rule (`AWS::Events::Rule`) declares an explicit event pattern matching:
- `source`: `["user.service"]` / `detail-type`: `["UserCreated"]` on `UserEventsBus`.

Two critical operational properties result from this rule design:
1. **Update Isolation:** `PUT` and `PATCH` operations emit `UserUpdated` for downstream auditability and future consumers without erroneously re-sending welcome emails.
2. **Rebound Loop Prevention:** Subscriber Lambdas never re-publish events back onto `UserEventsBus`, eliminating infinite recursive trigger loops.

---

## 5. Week 7 Completion Status

| Item | Status |
|---|---|
| `UserEventsBus` (`AWS::Events::EventBus`) added to `template.json` | ✅ Provisioned |
| `PutEventsCommand` publication for `UserCreated` & `UserUpdated` | ✅ Implemented |
| `FailedEntryCount > 0` failure guard | ✅ Verified |
| `UserCreatedSubscriberBrevo` rule filtering `detail-type = ['UserCreated']` | ✅ Configured |
| `UserCreatedSubscriberBrevoPermission` (`events.amazonaws.com` invoke lock) | ✅ Configured |

---

## 6. Next Week — Week 8

1. Implement the `UserEmailServiceBrevo` subscriber Lambda (Node.js 22.x, 128 MB, 15s timeout).
2. Integrate Brevo Transactional Email SMTP REST API v3 (`https://api.brevo.com/v3/smtp/email`).
3. Protect credentials via CloudFormation `NoEcho` parameter `BrevoApiKey` and verify asynchronous retry semantics.

---

## Week 7 Definition of Done

**Synchronous CRUD writes publish structured domain events to `UserEventsBus` → `FailedEntryCount === 0` is enforced → `UserCreatedSubscriberBrevo` selectively matches `UserCreated` events without slowing API responses.**
