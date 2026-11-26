# Serverless Event-Driven Data Pipeline

## Week 12 — Load-Ramp & Burst-Spike Elasticity Benchmarking (Tests T2 & T3)

**Project Phase:** Week 12  
**Milestone:** Controlled Performance & Scalability Benchmarking (`T2` & `T3`)  
**Objective:** Execute identical synthetic load-ramp (`T2`) and sudden burst-spike (`T3`) workloads against both the serverless pipeline and the 24x7 always-on reference baseline to evaluate throughput, latency, cold-start sensitivity, and elastic concurrency.

---

## 1. Week 12 Objective

Week 12 executes the comparative performance experiments (`O1`, `O4`, `REQ-NFR01`, `REQ-NFR02`) using the Python/Node.js workload simulator (`06_Test_Security_and_Operations/tests_T1_T6/`) under strict fairness controls (`E-EVL-001`, `E-TST-001`):

- **Test `T2` (Load-Ramp Performance):** Stepwise increase in event arrival rate from low to high sustained throughput across identical time windows.
- **Test `T3` (Burst-Spike Elasticity):** Sudden concurrent request burst injected immediately after a zero-traffic idle period.
- Compare concurrency scaling, dropped events, and tail-latency behavior against the always-on baseline.

---

## 2. Controlled Evaluation KPIs & Fairness Rules

| KPI | Definition & Unit | Measurement Instrumentation | Fairness Control |
|---|---|---|---|
| **Throughput (`X_out`)** | Accepted and persisted events per second (`events/s`) | CloudWatch `Invocations` sum & simulator logs | Identical arrival rate & duration on both systems |
| **Latency (`L_e2e`)** | Synchronous request-to-response delay (`ms`) | Client send/receive timestamps & CloudWatch `Duration` | Same payload size & regional network path |
| **Error Rate (`%`)** | Percentage of valid requests failing persistence | CloudWatch `Errors` metric & HTTP status logs | Identical validation rules on both systems |

---

## 3. Observed Findings from `T2` & `T3`

### Load-Ramp Performance (`T2`)
- **Zero Data Loss:** `100%` of accepted events persisted cleanly in `UsersTable` with `0%` dropped events across low-to-high arrival ramps.
- **Warm Execution Path:** Once execution contexts were warm, `UserService` Lambda processed synchronous CRUD + EventBridge `PutEvents` within tens of milliseconds.
- **Asynchronous Hop Isolation:** Offloading Brevo REST API calls (`150–400 ms`) to EventBridge kept synchronous `POST /user` response times decoupled from third-party SMTP latency.

### Burst-Spike Elasticity (`T3`)
- **Serverless Burst Absorption:** Following an idle window, API Gateway HTTP API v2 and AWS Lambda automatically provisioned concurrent execution environments to absorb sudden arrival spikes with **zero HTTP `5xx` drops** and `0%` event loss.
- **Cold-Start Sensitivity:** Initial requests arriving after idle intervals incurred Node.js 22.x and AWS SDK v3 initialization overhead (consistent with Kelly et al. [1]), while subsequent concurrent/warm requests reused active execution environments.
- **Always-On Baseline Contrast:** The fixed-capacity 24x7 baseline exhibited steady low-rate latency without cold starts, but experienced queuing pressure as concurrency approached its provisioned ceiling, requiring manual scaling intervention.

### Scan Scaling Sensitivity Noted
- Bulk `GET /user` latency grows linearly with DynamoDB table item count due to `ScanCommand` (documented as an explicit bounded-dataset design constraint).

---

## 4. Week 12 Completion Status

| Item | Status |
|---|---|
| `T2` stepwise load-ramp executed on baseline & serverless | ✅ Completed (`E-EVL-001`) |
| `T3` post-idle burst-spike test executed | ✅ Completed (`0%` dropped events) |
| Cold-start vs. warm path & async hop separation characterized | ✅ Documented |
| `REQ-NFR01` & `REQ-NFR02` verified | ✅ Passed |

---

## 5. Next Week — Week 13

1. Execute **Test Suite `T4` (Fault Injection, Retry & Stack Rollback)** to test transient Brevo/runtime faults and malformed inputs.
2. Execute **Test Suite `T5` (Cost & Idle Billing)** to verify `$0.00` zero-traffic compute billing and `Equation (4.1)` accuracy.
3. Execute **Test Suite `T6` (Observability & Security Inspection)** across `ServerlessDashboard`, CloudWatch Logs, IAM ARNs, and `NoEcho` masking.

---

## Week 12 Definition of Done

**`T2` and `T3` benchmarks complete under identical workloads → serverless pipeline absorbs bursts with `0%` dropped events → baseline queuing limits and serverless cold-start characteristics are empirically recorded.**
