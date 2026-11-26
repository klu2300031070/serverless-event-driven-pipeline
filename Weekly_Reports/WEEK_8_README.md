# Serverless Event-Driven Data Pipeline

## Week 8 — Transactional Email Subscriber & Secrets Isolation

**Project Phase:** Week 8  
**Milestone:** Brevo SMTP REST API v3 Integration & `NoEcho` Credential Protection  
**Objective:** Implement the asynchronous `UserEmailServiceBrevo` Lambda subscriber, connect it to the Brevo v3 transactional email endpoint, protect API secrets using CloudFormation `NoEcho` parameters, and leverage EventBridge/Lambda retry policies for transient faults.

---

## 1. Week 8 Objective

With EventBridge decoupling active from Week 7, Week 8 completes the asynchronous downstream leg of the pipeline (`CHG-02`):

- Implement `UserEmailServiceBrevo` (`AWS::Lambda::Function`, Node.js 22.x, `128 MB`, `15s` timeout).
- Integrate outbound HTTPS `POST` requests to `https://api.brevo.com/v3/smtp/email`.
- Parameterize credentials (`BrevoApiKey`, `BrevoSenderEmail`, `BrevoSenderName`) in `template.json` with `NoEcho: true`.
- Ensure transient HTTP `5xx` or network errors throw descriptive errors to trigger managed AWS asynchronous retries.

---

## 2. Asynchronous Subscriber Execution Flow

```text
EventBridge Rule (UserCreatedSubscriberBrevo)
        │
        ▼ (Async Invoke)
UserEmailServiceBrevo Lambda (Node.js 22.x | 128 MB | 15s Timeout)
        │
        ├── 1. Parse & validate {userid, name, email} from EventBridge detail
        ├── 2. Build welcome email JSON payload
        ├── 3. HTTPS POST https://api.brevo.com/v3/smtp/email
        │       Header: api-key: process.env.BREVO_API_KEY
        │
        ├── HTTP 201 / 202 ──▶ Log acceptance in CloudWatch
        │
        └── HTTP 4xx / 5xx ──▶ Throw Error("Brevo email API returned HTTP ...")
                                    │
                                    ▼
                        AWS EventBridge / Lambda Retry Policy
                        (Exponential backoff, up to 24 hours)
```

By decoupling this `150–400 ms` external HTTP call onto EventBridge, synchronous `POST /user` API response latency remains unaffected by third-party SMTP latency or temporary Brevo outages.

---

## 3. CloudFormation Parameters & Secret Isolation

| Parameter Name | Constraints | Default | Security Purpose |
|---|---|---|---|
| `BrevoApiKey` | `NoEcho: true`, `MinLength: 1` | None (required at deploy) | Masks secret with `****` in AWS Console, `describe-stacks`, and logs; never hardcoded in `template.json` |
| `BrevoSenderEmail` | String | Required at deploy | Configurable verified sender address |
| `BrevoSenderName` | String | `'UserService'` | Configurable display name on welcome emails |

---

## 4. Fault Isolation & Operational Boundaries

1. **Primary Data Durability:** Even if Brevo returns HTTP `5xx` or credentials are temporarily invalidated, the user record is already durably committed in DynamoDB `UsersTable`.
2. **Managed Retry Semantics:** Throwing an uncaught error on non-`2xx` responses triggers EventBridge's asynchronous retry mechanism (exponential backoff up to 24 hours).
3. **Explicit Delivery Boundary:** Brevo API HTTP `201`/`202` confirms receipt by the Brevo SMTP relay, which serves as the verified integration boundary (distinct from downstream end-user mailbox placement).

---

## 5. Week 8 Completion Status

| Item | Status |
|---|---|
| `UserEmailServiceBrevo` Lambda implemented (`128 MB`, `15s` timeout) | ✅ Completed |
| Brevo SMTP REST API v3 integration (`api-key` header auth) | ✅ Verified |
| `BrevoApiKey` (`NoEcho: true`, `MinLength: 1`), `BrevoSenderEmail`, `BrevoSenderName` parameters | ✅ Configured |
| Descriptive error throw on HTTP `5xx` for EventBridge retry | ✅ Implemented |
| `CHG-02` closed and verified | ✅ Closed |

---

## 6. Next Week — Week 9

1. Finalize all **18 CloudFormation resources** and **10 stack outputs** in `template.json`.
2. Conduct a formal IAM least-privilege audit (`UserServiceRole`, `UserEmailServiceBrevoRole`, and `AWS::Lambda::Permission` ARN locks).
3. Verify ISO/IEC 27001:2022 and OWASP Serverless Top 10 threat mitigations.

---

## Week 8 Definition of Done

**`UserCreated` events asynchronously trigger `UserEmailServiceBrevo` → Brevo v3 API accepts synthetic welcome emails with `NoEcho`-protected keys → transient failures trigger automated retries without impacting `POST /user` persistence.**
