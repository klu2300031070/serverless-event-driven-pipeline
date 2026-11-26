# Serverless Event-Driven Data Pipeline

## Week 14 — Comparative Performance Evaluation, Cost Scaling & SDG 9 Assessment

**Project Phase:** Week 14  
**Milestone:** Quantitative Trade-Off Synthesis, Duty-Cycle Economics & Sustainability Review  
**Objective:** Consolidate all `T1`–`T6` empirical evidence comparing the serverless pipeline against the 24x7 always-on baseline, analyze analytical cost scaling across traffic duty cycles, and assess UN SDG 9 alignment and production readiness boundaries.

---

## 1. Week 14 Objective

Week 14 transforms raw benchmark logs (`E-EVL-001`, `E-OBS-001`) into decision-grade architectural guidance for cloud engineers and academic evaluators:

- Summarize objective-by-objective acceptance across `O1`–`O5`.
- Model duty-cycle cost scaling and per-10,000-invocation execution cost at `128 MB`.
- Present an unbiased architectural trade-off matrix (`Serverless` vs. `Always-On`).
- Assess UN SDG 9 (Target 9.4) resource efficiency, proxy evidence boundaries, and production translation steps.

---

## 2. Analytical Cost Scaling & Techno-Economic Feasibility

Using Equation (4.1) at **128 MB** memory (`$0.0000166667/GB-s` + `$0.20` per 1M invocations):
- **Zero-Traffic Idle (`0%` Duty Cycle):** Serverless compute billing is strictly **$0.00**, whereas an always-on baseline incurs `100%` of its fixed 24x7 compute and database reservation charges.
- **Intermittent / Low-to-Moderate Loads:** Processing **100,000 events** at a **50 ms** average duration costs approximately **$0.03** in AWS Lambda compute and request fees, with zero off-peak overhead.
- **Duration Scaling:** Per-10,000-invocation compute cost scales linearly with mean execution duration (`20 ms` → `500 ms`), while the request fee remains constant (`$0.20 / 1M`).
- **Sustained Saturation Break-Even:** At sustained high duty cycles (`>80%` to `~100%` continuous saturation), provisioned containers or reserved instances become economically competitive and must be evaluated against duty-cycle break-even curves.

---

## 3. Comparative Architectural Trade-Off Synthesis

| Architectural Dimension | Serverless Event-Driven Pipeline | Always-On Provisioned Baseline | Engineering Decision Guidance |
|---|---|---|---|
| **Idle Resource Cost** | `$0.00` compute & `$0.00` RCU/WCU when idle | Full 24x7 compute & DB reservation cost | Strongly favors serverless for bursty/intermittent traffic |
| **Sustained High-Load Cost** | Linear per-request + GB-second accumulation | Amortized fixed cost can be lower at `~100%` duty | Evaluate break-even duty cycle before migrating steady loads |
| **Tail Latency & Cold Starts** | Cold-start spike after idle; fast warm path | Predictable low latency; zero cold starts | Use provisioned concurrency if strict `<50 ms` p99 is mandatory |
| **Burst Absorption** | Automatic horizontal concurrency scaling | Queues or drops requests without auto-scaling | Serverless eliminates pre-warming capacity guesswork |
| **Failure Recovery** | Managed EventBridge/Lambda retries | Requires custom supervisor & retry workers | Decoupled event bus simplifies transient fault resilience |

---

## 4. UN SDG 9 Alignment & Honest Boundary Statement

- **SDG 9 Target 9.4 (Resource-Use Efficiency):** Eliminating idle compute allocation (`$0.00` during zero-traffic intervals, `E-SDG-001`) aligns infrastructure consumption directly with workload demand. AWS billing serves as an economic proxy for compute utilization; physical server kWh power draw and grid carbon intensity are not exposed by Lambda telemetry.
- **Validation Boundary:** All metrics represent controlled single-region AWS prototype tests under synthetic workloads (`CHG-04`), not longitudinal multi-month enterprise production TCO or multi-region failover telemetry.
- **Pathway to Production:** Full enterprise rollout requires: (1) adding an Amazon SQS DLQ to `UserCreatedSubscriberBrevo`; (2) adding JWT/IAM API Gateway authorization and AWS WAF rate limiting; (3) replacing `GET /user` `ScanCommand` with paginated `Query` operations; and (4) replaying anonymized production traffic traces.

---

## 5. Week 14 Completion Status

| Item | Status |
|---|---|
| Duty-cycle & duration cost scaling analysis completed | ✅ Completed |
| Serverless vs. Always-On trade-off synthesis finalized | ✅ Completed |
| UN SDG 9 Target 9.4 & honest boundary assessment documented | ✅ Completed (`E-SDG-001`) |
| Production translation roadmap (`Priority 1`–`3`) defined | ✅ Completed |

---

## 6. Next Week — Week 15

1. Close all capstone review gates (`G0`, `R1`, `PDR`, `CDR`, `Final Defence`) and Objectives `O1`–`O5`.
2. Reconcile the complete Master Evidence Register (`E-IAC-001` through `E-FD-001`).
3. Assemble the 8-folder Cluster A digital submission package and finalize `final_report.pdf`.

---

## Week 14 Definition of Done

**Empirical comparison, cost-scaling curves, architectural trade-offs, SDG 9 analysis, and explicit validation boundaries are fully synthesized for final defence review.**
