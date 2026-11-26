# Serverless Event-Driven Data Pipeline

## Week 3 — Literature Review, Standards Alignment & SRS Freeze

**Project Phase:** Week 3  
**Milestone:** Literature Gap Synthesis, Standards Mapping & Gate R1 SRS Freeze  
**Objective:** Conduct a structured review of peer-reviewed serverless literature and industry standards, establish an evidence-backed engineering gap, and freeze formal functional, quality-attribute, data, interface, and security requirements.

---

## 1. Week 3 Objective

Building on the Week 1 planning definition and Week 2 initial requirement analysis, Week 3 formalizes the academic and industrial foundation of **CLOUD-09 (Team C2C-102)** prior to architectural design:

- Complete the structured literature survey across IEEE Xplore, ACM Digital Library, ScienceDirect, arXiv preprints, and AWS Well-Architected documentation (2019–2025).
- Align engineering specifications with ISO/IEC/IEEE software engineering standards and OWASP Serverless Top 10 security controls.
- Articulate the specific engineering gap addressed by the project.
- Freeze the formal Software Requirements Specification (`REQ-F01` through `REQ-F11` and `REQ-NFR01` through `REQ-NFR07`).

---

## 2. Literature Review Protocol & Synthesis

### Review Protocol
- **Period Covered:** 2019–2025
- **Sources:** IEEE Xplore, ACM Digital Library, ScienceDirect, arXiv, Official AWS Documentation
- **Inclusion Criteria:** Empirical FaaS evaluation, cold-start latency characterization, event-driven pipeline orchestration patterns, or normalized cost-performance comparisons against traditional server-based baselines.
- **Exclusion Criteria:** Proprietary hardware accelerator studies or evaluations lacking reproducible workload definitions.

### Foundational Literature Summary

| Study | Core Focus | Key Engineering Insight for CLOUD-09 | Identified Gap |
|---|---|---|---|
| **Kelly, Glavin, & Barrett (2020)** [1] | FaaS container lifecycle, VM isolation, cold starts | Memory allocation directly governs vCPU share and cold-start initialization duration | Focuses on runtime internals; lacks full end-to-end event pipeline |
| **Lavoie, Garant, & Petrillo (2019)** [2] | Stateless FaaS vs. Apache Spark cluster efficiency | Serverless wins on intermittent/bursty loads; sustained 100% utilization favors provisioned capacity | Batch-oriented; omits real-time HTTP CRUD + EventBridge routing |
| **Scheuner & Leitner (2020)** [3] | Multivocal Literature Review of 112 FaaS studies | Exposes over-reliance on isolated micro-benchmarks and omission of downstream latencies | Demonstrates lack of standardized end-to-end benchmarks |
| **Mathew et al. (2024)** [4] | Pattern-based serverless data processing pipelines | Recommends asynchronous event buses to isolate ingress API latency from downstream services | Pattern templates lack controlled cost-per-event baseline comparison |
| **Bodner et al. (2025)** [5] | Large-scale serverless compute & storage evaluation | Pay-per-request eliminates idle waste, requiring normalized cost-per-event accounting | Analytics-heavy; omits transactional webhook/SMTP fan-out |

---

## 3. Evidence-Backed Engineering Gap

Existing FaaS performance studies predominantly evaluate isolated functions or batch analytics jobs, leaving an unresolved engineering gap:

> The absence of a **single-stack, Infrastructure-as-Code reproducible serverless pipeline** that integrates synchronous CRUD persistence, asynchronous domain-event fan-out to an external API, and live CloudWatch metric-math cost-per-run telemetry evaluated under identical workloads against an always-on reference baseline.

---

## 4. Applicable Engineering Standards

| Standard / Framework | Applied Scope in CLOUD-09 |
|---|---|
| **ISO/IEC/IEEE 29148:2018** | Verifiable functional (`REQ-F01`–`REQ-F11`) and quality requirements |
| **ISO/IEC/IEEE 42010:2022** | Multi-view architecture descriptions and Architecture Decision Records (ADRs) |
| **ISO/IEC/IEEE 12207:2017** | Two-semester life-cycle review-gate governance (G0, R1, PDR, CDR, Final) |
| **ISO/IEC/IEEE 29119-3:2021** | Structured verification test suite specifications (`T1`–`T6`) |
| **ISO/IEC 25010:2023** | Quality attributes: performance efficiency, reliability, security, maintainability |
| **ISO/IEC 27001:2022 & OWASP Serverless Top 10** | Least-privilege IAM scoping and `NoEcho` secret isolation |
| **AWS Well-Architected Serverless Lens** | Asynchronous decoupling, on-demand persistence, and native observability |

---

## 5. Frozen Software Requirements Specification (SRS)

### Functional Requirements (`REQ-F01` – `REQ-F11`)

| Req. ID | Requirement | Expected System Behavior | Objective Link |
|---|---|---|---|
| `REQ-F01` | User Creation & Persistence | Validate required fields & email format on `POST /user`; persist item; return HTTP `201` | O1, O3 |
| `REQ-F02` | Single & Bulk User Retrieval | Query single user (`200`/`404`) or scan all users returning `{count, users}` (`200`) | O1, O3 |
| `REQ-F03` | Full & Partial User Update | Enforce existence check (`attribute_exists(userid)`) on `PUT`/`PATCH`; return `200` or `404` | O3 |
| `REQ-F04` | Input & Email Syntax Validation | Reject malformed JSON or invalid email before DB write; return HTTP `400` | O3, O4 |
| `REQ-F05` | Domain Event Publication | Publish `UserCreated` or `UserUpdated` event; fail if `FailedEntryCount > 0` | O3, O4 |
| `REQ-F06` | Event Filtering & Routing | Match `detail-type = ['UserCreated']` to trigger downstream email subscriber | O3 |
| `REQ-F07` | Transactional Email Dispatch | Validate event fields and invoke external transactional email REST API | O3, O4 |
| `REQ-F08` | On-Demand Storage & Compute | Auto-scale across zero-to-burst transitions with `$0.00` idle compute cost | O2 |
| `REQ-F09` | Live CloudWatch Cost Math | Compute 60-second GB-s + invocation cost expression in dashboard | O2, O5 |
| `REQ-F10` | Declarative IaC Deployment | Single CloudFormation template provisions all resources and outputs cleanly | O3, O5 |
| `REQ-F11` | Controlled Baseline Execution | Identical synthetic payloads and arrival rates execute on both baseline and serverless | O1, O4 |

### Non-Functional Requirements (`REQ-NFR01` – `REQ-NFR07`)

| NFR ID | ISO 25010 Characteristic | Measurable Target | Verification |
|---|---|---|---|
| `REQ-NFR01` | Performance Efficiency | Synchronous CRUD latency in ms; `0%` dropped events in load ramps | `T2` |
| `REQ-NFR02` | Scalability & Elasticity | Automatic spike absorption without manual capacity changes | `T3` |
| `REQ-NFR03` | Reliability & Fault Tolerance | `100%` accepted event durability; automated retries on transient faults | `T4` |
| `REQ-NFR04` | Resource & Cost Efficiency | `$0.00` idle compute billing; normalized USD/event tracked | `T5` |
| `REQ-NFR05` | Observability & Maintainability | 60-second dashboard granularity; single-file declarative IaC | `T6` |
| `REQ-NFR06` | Security & Confidentiality | Resource-scoped IAM ARNs; `NoEcho` API key masking | IAM/Template Audit |
| `REQ-NFR07` | Portability & Reproducibility | Parameterized via `${AWS::StackName}` across regions without code edits | Clean Redeploy |

---

## 6. Week 3 Completion Status

| Item | Status |
|---|---|
| Structured literature survey (5 core papers [1]–[5]) | ✅ Completed |
| Engineering standards crosswalk | ✅ Completed |
| Evidence-backed gap statement | ✅ Completed |
| Formal SRS (`REQ-F01`–`F11`, `REQ-NFR01`–`NFR07`) | ✅ Frozen (Gate R1) |
| Evidence Artifact (`E-R1-001`) | ✅ Logged |

---

## 7. Next Week — Week 4

1. Evaluate candidate system architectures (Always-On vs. Direct Synchronous vs. Asynchronous Event-Driven).
2. Formalize Architecture Decision Records (`ADR-01` through `ADR-06`).
3. Establish the controlled 24x7 always-on reference baseline and workload parity protocol.

---

## Week 3 Definition of Done

**Literature synthesized → engineering gap proven → standards mapped → functional and non-functional requirements frozen for Gate R1.**
