# Serverless Event-Driven Data Pipeline

## Week 4 — Architecture Selection, ADRs & Always-On Reference Baseline

**Project Phase:** Week 4  
**Milestone:** Candidate Architecture Evaluation, ADR Definition & Baseline Parity Setup  
**Objective:** Compare candidate system architectures against weighted engineering criteria, codify key design trade-offs into Architecture Decision Records (`ADR-01`–`ADR-06`), and build the controlled 24x7 always-on reference baseline.

---

## 1. Week 4 Objective

Following the SRS freeze in Week 3, Week 4 transitions the project into system architecture design (ISO/IEC/IEEE 42010:2022):

- Evaluate three architectural candidates across idle cost, elasticity, fault isolation, extensibility, and observability.
- Document binding architectural decisions (`ADR-01` through `ADR-06`).
- Implement the controlled 24x7 always-on reference baseline and parity rules for unbiased experimentation.
- Define the three-tier trust boundary model.

---

## 2. Candidate Architecture Evaluation

| Evaluation Criterion | Option A: 24x7 Always-On Server (Baseline) | Option B: Synchronous Lambda + Direct Email API | Option C: HTTP API + Lambda + DynamoDB + EventBridge (Selected) |
|---|---|---|---|
| **Idle Cost Behavior** | Continuous 24x7 compute & DB billing | `$0.00` idle compute billing | `$0.00` idle compute & on-demand DB billing |
| **Burst Elasticity** | Manual scaling / pre-warmed capacity | Auto-scales, but couples API latency to SMTP | Auto-scales API & isolates email via EventBridge |
| **Fault Isolation** | Single-process failure risks data loss | Email API timeout fails user `POST` request | DB write & event publish succeed independently |
| **Extensibility** | Requires monolith code redeployment | Hardcoded downstream webhook calls | New subscribers attach to EventBridge via rules |
| **Role in Project** | Retained as Controlled Reference Baseline | Rejected (tight coupling in `ADR-02`) | Selected for As-Built Serverless Pipeline |

---

## 3. Architecture Decision Register (`ADR-01` – `ADR-06`)

| ADR ID | Architectural Decision | Alternatives Evaluated | Selected Option & Rationale | Trade-Off / Residual Risk |
|---|---|---|---|---|
| `ADR-01` | Serverless HTTP Ingress & Compute | 24x7 EC2 Server vs. API Gateway HTTP API v2 + Lambda | HTTP API v2 + Node.js 22.x Lambda for `$0` idle cost & auto-scaling | Cold-start latency on first invocation after idle |
| `ADR-02` | Asynchronous Event Decoupling | Synchronous Brevo call vs. Custom EventBridge Bus | Custom EventBridge bus (`${Stack}-user-events`) + subscriber | Adds asynchronous hop delay before email send |
| `ADR-03` | Serverless Persistence Layer | Provisioned RDS/RCU vs. DynamoDB `PAY_PER_REQUEST` | DynamoDB `PAY_PER_REQUEST` keyed by `userid` | `GET /user` `Scan` scales linearly with table size |
| `ADR-04` | Live Cost Telemetry | Manual post-hoc spreadsheet vs. CloudWatch Metric Math | Embedded 60s CloudWatch cost formula in `dashboard.json` | Covers `UserService` Lambda; Brevo metered separately |
| `ADR-05` | Infrastructure Provisioning | Manual AWS Console setup vs. Single CloudFormation Stack | Declarative `template.json` (18 resources, 10 outputs) | Requires interactive `NoEcho` parameter at deploy |
| `ADR-06` | Evaluation Scope Boundary | Multi-cloud FaaS vs. Controlled Single-Region AWS | Controlled AWS single-stack run for baseline parity | Metrics specific to AWS runtime environment |

---

## 4. Context View & Trust Boundaries

The target architecture enforces three explicit trust boundaries:

```text
[ Boundary 1: Public TLS Ingress ]
  REST API Client / Workload Simulator
         │ HTTPS (JSON Payloads)
         ▼
[ Boundary 2: Internal AWS IAM Execution ]
  UserServiceApi (HTTP API v2)
         │ AWS_PROXY 2.0
         ▼
  UserService (Lambda, Node.js 22.x) ──▶ UsersTable (DynamoDB PAY_PER_REQUEST)
         │
         ▼ PutEvents
  UserEventsBus (EventBridge) ──▶ UserCreatedSubscriberBrevo ──▶ UserEmailServiceBrevo
         │
         ▼ Logs & Metrics
  ServerlessDashboard (CloudWatch 60s)
         │
[ Boundary 3: Outbound Third-Party Integration ]
         ▼ HTTPS POST + NoEcho api-key
  Brevo SMTP REST API v3 (https://api.brevo.com/v3/smtp/email)
```

---

## 5. Controlled Always-On Reference Baseline & Parity Protocol

To ensure fair empirical comparison (Objectives `O1`, `O2`, `O4`), a controlled 24x7 always-on server and persistent database baseline is retained under strict fairness rules:

- **Identical Payloads:** Both systems process the exact same deterministic synthetic JSON schema (`{userid, name, email}`).
- **Identical Arrival Profiles:** Both systems receive equivalent request rates across constant, ramp, and burst traffic windows.
- **Regional Network Parity:** Executed within the same single-region AWS environment.
- **Unbiased Cost Accounting:** Baseline cost includes continuous 24x7 compute/DB provisioning charges during idle intervals, while serverless cost tracks actual invocation, duration (GB-s), and on-demand request fees.

---

## 6. Week 4 Completion Status

| Item | Status |
|---|---|
| Architectural candidate evaluation matrix | ✅ Completed |
| Architecture Decision Register (`ADR-01`–`ADR-06`) | ✅ Documented |
| Trust boundary specification | ✅ Defined |
| Always-on reference baseline & parity rules | ✅ Configured |
| Synthetic workload payload contract | ✅ Verified |

---

## 7. Next Week — Week 5

1. Initialize the single-stack AWS CloudFormation template (`template.json`).
2. Provision `UserServiceApi` (HTTP API v2), `UsersTable` (DynamoDB `PAY_PER_REQUEST`), and the core `UserService` Lambda.
3. Implement `POST /user`, `GET /user`, and `GET /user/{userid}` CRUD handlers.

---

## Week 4 Definition of Done

**Architecture selected → ADRs frozen → trust boundaries mapped → always-on reference baseline and workload parity protocol established.**
