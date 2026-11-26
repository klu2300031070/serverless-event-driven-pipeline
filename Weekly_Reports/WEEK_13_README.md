# Serverless Event-Driven Data Pipeline

## Week 13 — Fault Injection, Cost Verification & Security Audit (Tests T4, T5 & T6)

**Project Phase:** Week 13  
**Milestone:** Reliability, Cost-Per-Run & Security Verification (`T4`, `T5`, `T6`)  
**Objective:** Validate automated fault recovery and CloudFormation rollback (`T4`), prove `$0.00` idle compute billing and live cost-math accuracy (`T5`), and verify operator observability and IAM/secret controls (`T6`).

---

## 1. Week 13 Objective

Week 13 completes the remaining verification suites (`T4`–`T6`) defined in Table 6.1 of the verification plan:

- **Test `T4` (Fault Injection & Retry):** Inject malformed emails, missing user IDs, simulated invalid Brevo credentials / transient HTTP `5xx` errors, and invalid CloudFormation parameter constraints.
- **Test `T5` (Cost & Idle Billing):** Verify `Equation (4.1)` against active benchmark runs and confirm `$0.00` compute charges during zero-traffic idle windows.
- **Test `T6` (Observability & Security):** Inspect all four `ServerlessDashboard` widgets, CloudWatch Logs, scoped IAM ARNs, and `NoEcho` secret masking.

---

## 2. Verification Results (`T4`, `T5`, `T6`)

### Test `T4` — Fault Injection, Retries & Rollback
| Fault Scenario Injected | Observed System Behavior | Verification Outcome |
|---|---|---|
| Malformed JSON / invalid email syntax | Rejected by `UserService` before DynamoDB write (`HTTP 400`) | ✅ Clean rejection |
| `PUT` / `PATCH` on non-existent `userid` | `ConditionalCheckFailedException` mapped to `HTTP 404`; no `UserUpdated` emitted | ✅ Schema integrity preserved |
| Invalid Brevo key / transient HTTP `5xx` | `UserEmailServiceBrevo` throws descriptive error; EventBridge/Lambda retry automatically (up to 24h exponential backoff) while DynamoDB record remains safe | ✅ Automated retry verified |
| Invalid CloudFormation parameter constraint | CloudFormation cleanly reverts all stack resources with zero orphaned infrastructure | ✅ Atomic rollback verified |

### Test `T5` — Cost & Idle Billing
- **Zero-Traffic Idle Billing:** Verified **$0.00** serverless compute and `$0.00` DynamoDB `PAY_PER_REQUEST` billing during idle intervals, contrasting with continuous 24x7 always-on baseline provisioning costs.
- **Live Metric Math Accuracy:** The 60-second `ServerlessDashboard` expression `(duration / 1000) * (128 / 1024) * 0.0000166667 + invocations * 0.0000002` accurately matched AWS Lambda pricing for `128 MB` execution.

### Test `T6` — Observability & Security Inspection
- **Dashboard Readiness:** All 4 widgets (`Errors`, `Invocations`, `Average Duration`, and combined `Cost` time-series) rendered live metrics at 60-second granularity without manual log parsing.
- **IAM & Secret Verification:** `describe-stacks` confirmed `****` masking on `BrevoApiKey`, and template audit confirmed zero wildcard (`*`) data-plane permissions.

---

## 3. Defect Closure & Residual Operational Risks

All defects surfaced during earlier integration (missing `PUT`/`PATCH` routes resolved via `CHG-01` and missing existence checks resolved via `attribute_exists(userid)`) are closed and re-verified. Three residual operational risks are formally logged:
1. Absence of a dedicated SQS Dead-Letter Queue (DLQ) on `UserCreatedSubscriberBrevo` after EventBridge's 24-hour retry window expires.
2. Linear cost/latency growth of `GET /user` `ScanCommand` at large table sizes.
3. External rate-limit dependency on Brevo SMTP REST API v3 during extreme bursts.

---

## 4. Week 13 Completion Status

| Item | Status |
|---|---|
| `T4` fault injection, async retries & CloudFormation rollback | ✅ Passed (`E-TST-001`) |
| `T5` `$0.00` idle billing & 60s cost formula validation | ✅ Passed (`E-OBS-001`) |
| `T6` dashboard, IAM ARN & `NoEcho` inspection | ✅ Passed (`E-SEC-001`) |
| `REQ-NFR03` through `REQ-NFR07` verified | ✅ Passed |

---

## 5. Next Week — Week 14

1. Synthesize comparative performance, duty-cycle cost scaling, and break-even trade-offs between the serverless pipeline and always-on baseline.
2. Evaluate UN SDG 9 (Target 9.4) resource-use efficiency and techno-economic feasibility.
3. Document explicit limitations, boundary claims, and production translation pathways.

---

## Week 13 Definition of Done

**Test suites `T4`, `T5`, and `T6` pass → automated fault recovery and `$0.00` idle billing are empirically verified → security controls and residual risks are documented.**
