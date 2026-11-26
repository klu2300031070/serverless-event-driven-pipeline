# Serverless Event-Driven Data Pipeline

## Week 10 — Observability & Live CloudWatch Cost-Per-Run Telemetry

**Project Phase:** Week 10  
**Milestone:** `ServerlessDashboard` Codification & Embedded Metric Math (`CHG-03`)  
**Objective:** Implement live 60-second CloudWatch observability in `ServerlessDashboard` (`dashboard.json` / `template.json`), codify the AWS Lambda GB-second + invocation cost math formula, and enforce AWS Cost Management budget guardrails.

---

## 1. Week 10 Objective

Per `ADR-04` and Change Request `CHG-03`, manual post-hoc cost spreadsheets diverge from real execution durations when concurrency fluctuates. Week 10 replaces offline estimation with real-time observability (`E-OBS-001`):

- Configure `ServerlessDashboard` (`${AWS::StackName}-Dashboard`) with four live widgets over a **3-hour rolling window** at **60-second resolution**.
- Embed the exact AWS Lambda pricing formula directly as a CloudWatch Metric Math expression.
- Validate AWS Cost Management alerts and short test-window governance (`Risk R-01`).

---

## 2. `ServerlessDashboard` Widget Specification (`60s` Period)

| Widget | Tracked Metric(s) | Granularity | Operational Purpose |
|---|---|---|---|
| **Errors** | `AWS/Lambda` `Errors` (`Sum`) | 60 seconds | Detect validation/runtime failures or downstream faults immediately |
| **Invocations** | `AWS/Lambda` `Invocations` (`Sum`) | 60 seconds | Measure request throughput (`X_out`) and burst arrival absorption |
| **Average Duration** | `AWS/Lambda` `Duration` (`Average`, ms) | 60 seconds | Observe warm execution vs. cold-start initialization spikes |
| **Estimated Lambda Cost** | Combined Metric Math (`cost`) + `Duration` + `Invocations` | 60 seconds | Live per-run USD compute + request cost visibility |

---

## 3. Embedded CloudWatch Metric Math Cost Equation

For `UserService` configured at **128 MB (`0.125 GiB`)** memory allocation, live per-60-second window cost is computed via **Equation (4.1)**:

$$C_{\text{run}} = \left(\frac{D_{\text{ms}}}{1000}\right) \times \left(\frac{128}{1024}\right) \times 0.0000166667 + N_{\text{inv}} \times 0.0000002$$

Where:
- $D_{\text{ms}}$ = 60-second `Sum` of Lambda execution durations in milliseconds (`duration`)
- $N_{\text{inv}}$ = 60-second `Sum` of Lambda invocations (`invocations`)
- `0.0000166667` = AWS Lambda per-GB-second compute rate (USD)
- `0.0000002` = AWS Lambda per-request fee (`$0.20` per 1 million invocations)

### Embedded JSON Metric Math Expression (`template.json` / `dashboard.json`)
```json
{
  "expression": "(duration / 1000) * (128 / 1024) * 0.0000166667 + invocations * 0.0000002",
  "label": "Estimated Lambda Cost",
  "id": "cost",
  "yAxis": "left"
}
```

---

## 4. Budget Governance (`Risk R-01` Mitigation)

To prevent accidental cloud spend overrun during educational Free Tier / credit execution:
- **AWS Cost Management Alerts:** Configured to notify on any unexpected spend threshold.
- **On-Demand Persistence:** `UsersTable` uses `PAY_PER_REQUEST` (zero baseline RCU/WCU fees).
- **Bounded Test Windows:** Benchmark runs (`T1`–`T6`) execute deterministic short windows followed by clean CloudFormation teardown verification.

---

## 5. Week 10 Completion Status

| Item | Status |
|---|---|
| `ServerlessDashboard` (`60s` period, 3-hour rolling window) codified | ✅ Completed |
| Four telemetry widgets (Errors, Invocations, Avg Duration, Cost Math) | ✅ Active |
| Metric Math `Equation (4.1)` embedded in `template.json` & `dashboard.json` | ✅ Verified (`E-OBS-001`) |
| `CHG-03` & `Risk R-01` budget alerts configured | ✅ Closed / Mitigated |

---

## 6. Next Week — Week 11

1. Execute **Test Suite `T1` (End-to-End Functional Verification)** against the live CloudFormation stack.
2. Verify all CRUD contracts (`POST`, `GET`, `PUT`, `PATCH`), DynamoDB persistence, EventBridge `FailedEntryCount === 0`, and Brevo HTTP `201`/`202` delivery.
3. Run data-quality and schema-integrity tests (`ConditionExpression` & email regex enforcement).

---

## Week 10 Definition of Done

**`ServerlessDashboard` renders all four 60-second widgets → live Metric Math computes Lambda GB-s + request cost per run → AWS Cost Management alerts protect experimental budgets.**
