# Serverless Event-Driven Data Pipeline

## Week 1 Engineering Planning Report

**Project Phase:** Week 1  
**Status:** Planning and Engineering Definition  
**Objective:** Convert the approved project problem into a clear, measurable, and implementable engineering plan.

---

## 1. Problem Statement

The project investigates how an event-driven serverless data pipeline can handle variable workloads while improving resource efficiency, scalability, and operational characteristics compared with an always-on baseline.

The system will use simulated streaming events and evaluate two approaches:

1. An always-on baseline implementation.
2. A serverless event-driven implementation using cloud-managed services.

The final system will include serverless ingestion, queue-based buffering, transformation, storage, analytics, and a dashboard. The project will compare the approaches using measurable performance, cost, latency, reliability, and recovery metrics.

> The problem statement has already been approved and submitted as part of the project charter. This README records the engineering definition derived from that approved problem.

---

## 2. Problem Validation

The problem statement and project context have already been validated and submitted in the project charter.

For the implementation phase, validation will be supported through controlled experiments rather than relying only on theoretical claims.

### Validation approach

- Build an always-on reference implementation.
- Build the serverless reference implementation.
- Apply equivalent workloads to both implementations.
- Collect repeatable telemetry.
- Compare throughput, latency, cost per event, error rate, and recovery behavior.
- Record experiment configurations and results in version-controlled evidence.

### Evidence structure

```text
evidence/
├── baseline/
├── serverless/
├── failures/
└── benchmarks/
```

---

## 3. Stakeholder / Beneficiary Definition

### Primary beneficiaries

- Cloud engineers
- DevOps engineers
- Software developers
- System/application maintainers

### Primary value

The project provides an experimentally evaluated reference architecture that helps engineers understand the trade-offs between always-on and event-driven serverless processing.

### Project stakeholder

The project guide/project team acts as the immediate project stakeholder for scope and acceptance review.

### Expected stakeholder outcome

The stakeholder should be able to review:

- Working baseline
- Working serverless pipeline
- Performance comparison
- Cost comparison
- Reliability/failure results
- Analytics
- Operational dashboard
- Reproducibility evidence

---

## 4. Functional Requirements

### FR-1: Event Ingestion
The system shall accept simulated streaming events and validate the required event structure.

### FR-2: Serverless Ingestion
The system shall implement event-driven serverless ingestion using AWS Lambda.

### FR-3: Queue-Based Processing
The system shall support asynchronous buffering through a message queue.

### FR-4: Event Transformation
The system shall validate and transform incoming events before persistence.

### FR-5: Data Storage
The system shall persist processed events/results in cloud storage.

### FR-6: Analytics
The system shall provide analytics over processed event data and pipeline telemetry.

### FR-7: Dashboard
The system shall provide an operational/analytical dashboard for observing pipeline behavior.

### FR-8: Failure Handling
The system shall detect and handle processing failures using retries, queue-based recovery, and idempotent processing where applicable.

### FR-9: Benchmarking
The system shall support controlled workloads for comparing the baseline and serverless implementations.

### FR-10: Evidence Collection
The system shall collect telemetry and experiment evidence required to evaluate the defined KPIs.

---

## 5. Non-Functional Requirements

### Performance
The system should sustain the defined workload without unacceptable degradation.

### Scalability
The architecture should support increasing event rates without requiring manual server provisioning for the serverless implementation.

### Reliability
The system should recover from supported transient failures without silently losing events.

### Data Integrity
The system should prevent incorrect duplicate processing and identify malformed/invalid events.

### Observability
Logs, metrics, errors, queue behavior, latency, and relevant execution information should be observable.

### Cost Efficiency
The project shall measure cost per accepted event and compare it between the baseline and candidate implementations.

### Security
Cloud resources should use appropriate IAM permissions and avoid unnecessary public access.

### Reproducibility
Experiments should use versioned configurations, workload definitions, scripts, telemetry, and documented execution procedures.

### Maintainability
Infrastructure and application components should be organized into clearly separated modules.

---

## 6. System Boundary

### In Scope

```text
Simulated Event Source
        |
        v
Serverless Ingestion
        |
        v
Message Queue
        |
        v
Transformation
        |
        v
Cloud Storage
        |
        v
Analytics
        |
        v
Dashboard
```

The project also includes:

- Always-on baseline
- Serverless reference implementation
- Performance benchmarking
- Cost measurement
- Failure injection
- Recovery testing
- Monitoring
- KPI evaluation

### Out of Scope

- Production certification
- High-stakes unattended operation
- Building an ML model
- General-purpose commercial platform development
- Unrelated microservices
- Replacing the engineering evaluation with a dashboard-only implementation
- Claiming universal performance results for all workloads

---

## 7. Initial Architecture

### 7.1 Always-On Baseline

```text
+--------------------+
| Simulated Events   |
+---------+----------+
          |
          v
+--------------------+
| Always-On Service  |
+---------+----------+
          |
          v
+--------------------+
| Cloud Storage      |
+--------------------+
```

### 7.2 O2 — Serverless Reference

```text
+--------------------+
| Simulated Events   |
+---------+----------+
          |
          v
+--------------------+
| AWS Lambda         |
| Ingestion          |
+---------+----------+
          |
          v
+--------------------+
| Cloud Storage      |
+--------------------+
```

### 7.3 O3 — Event-Driven Pipeline

```text
+--------------------+
| Simulated Events   |
+---------+----------+
          |
          v
+--------------------+
| AWS Lambda         |
| Ingestion          |
+---------+----------+
          |
          v
+--------------------+
| Amazon SQS         |
| Queue              |
+---------+----------+
          |
          v
+--------------------+
| AWS Lambda         |
| Transform          |
+---------+----------+
          |
          v
+--------------------+
| Cloud Storage      |
+---------+----------+
          |
          v
+--------------------+
| Analytics          |
+---------+----------+
          |
          v
+--------------------+
| Dashboard          |
+--------------------+
```

### Supporting services

```text
AWS CloudWatch
    |
    +-- Logs
    +-- Metrics
    +-- Errors
    +-- Latency

AWS IAM
    |
    +-- Access control

AWS Cost Management
    |
    +-- Cost monitoring
```

---

## 8. KPI Definitions

| KPI | Definition | Measurement |
|---|---|---|
| KPI-1: Sustained Throughput | Number of successfully processed events per second under a defined workload | events/sec |
| KPI-2: Cost per Event | Cloud processing cost divided by accepted/processed events | cost/event |
| KPI-3: Cold-Start Latency | Latency associated with cold serverless execution | milliseconds |
| KPI-4: Successful Recovery Rate | Percentage of injected failures successfully recovered | percentage |
| KPI-5: Service Error Rate | Percentage of failed requests/events | percentage |
| KPI-6: Request Latency p95 | 95th percentile request/processing latency | milliseconds |

### Comparison principle

```text
Always-On Baseline
        |
        | Same workload
        v
Serverless Candidate
        |
        v
Compare:
- Throughput
- Cost/event
- Latency
- Error rate
- Recovery
```

No KPI will be presented as an improvement until it is supported by measured experimental evidence.

---

## 9. Acceptance Criteria

### AC-1: Throughput
The system must demonstrate the ability to sustain the defined workload while maintaining acceptable error rates.

### AC-2: Cost
The project must calculate and report cost per accepted event for the evaluated implementations.

### AC-3: Reliability
The system must demonstrate recovery from the defined failure scenarios without unacceptable data loss or duplication.

### AC-4: Observability
The system must expose sufficient logs and metrics to reproduce the reported performance, latency, failure, and recovery results.

### AC-5: End-to-End Completion
The final implementation must demonstrate:

```text
Event
  -> Ingestion
  -> Queue
  -> Transformation
  -> Storage
  -> Analytics
  -> Dashboard
```

### AC-6: Reproducibility
Another team member should be able to reproduce the main experiment using the documented workload, configuration, deployment steps, and measurement procedure.

---

## 10. Risk Register

| Risk | Impact | Initial Mitigation |
|---|---|---|
| Lambda cold starts | High | Measure cold-start latency and recovery behavior |
| Duplicate queue delivery | High | Implement idempotency using event identifiers |
| Event loss | Critical | Use durable queueing, retries and reconciliation |
| Queue backlog | Medium | Monitor queue depth and processing latency |
| Unexpected cloud cost | High | Track cost/event and configure budget monitoring |
| Invalid event data | Medium | Schema validation and rejected-event handling |
| IAM misconfiguration | High | Least-privilege IAM policies |
| Storage failure | High | Retry/recovery mechanism and reconciliation |
| Vendor lock-in | Medium | Document AWS-specific dependencies and trade-offs |
| Insufficient benchmark data | Medium | Freeze workload definitions and repeat experiments |
| Non-reproducible results | High | Version configurations, workload traces and telemetry |

---

## 11. Negative-Test Plan

The negative-test plan will be executed during the later reliability and acceptance phase.

### NT-1: Cold-Start Latency

**Action:** Trigger serverless execution after an idle period.

**Measure:**
- Cold-start latency
- Request latency
- Error behavior

**Expected:** The event is processed correctly and the latency impact is recorded.

### NT-2: Vendor Lock-In Trade-Off

**Action:** Identify AWS-specific components and interfaces.

**Measure:**
- AWS-specific dependencies
- Portability constraints
- Migration effort/trade-offs

**Expected:** Documented assessment of portability and lock-in.

### NT-3: Cost Surprise at Higher Load

**Action:** Increase workload volume significantly.

**Measure:**
- Number of events
- Execution count
- Queue activity
- Cloud cost
- Cost/event

**Expected:** Cost behavior is measured and documented rather than assumed.

### NT-4: Defective Data / Data-Quality Failure

**Action:** Inject malformed, incomplete, invalid, and duplicate events.

**Measure:**
- Rejected events
- Successfully processed events
- Duplicate handling
- Data integrity

**Expected:** Invalid data is identified and does not silently corrupt downstream results.

### NT-5: Access / Retention Failure

**Action:** Test access restrictions and retention-related controls.

**Measure:**
- Unauthorized access attempts
- IAM behavior
- Data accessibility
- Retention behavior

**Expected:** Access is restricted according to the configured permissions and data handling policy.

---

## 12. Technology Candidates

| Layer | Candidate | Purpose |
|---|---|---|
| Event generation | Custom simulator | Generate controlled workloads |
| Serverless compute | AWS Lambda | Event-driven execution |
| Queue | Amazon SQS | Asynchronous buffering and decoupling |
| Object storage | Amazon S3 | Durable event/result storage |
| Analytics | DuckDB / Amazon Athena | Analytical processing |
| Monitoring | Amazon CloudWatch | Logs and metrics |
| Security | AWS IAM | Access control |
| Cost monitoring | AWS Cost Management | Cost measurement |
| Infrastructure | Terraform / CloudFormation | Reproducible infrastructure |
| Dashboard | CloudWatch dashboard / web dashboard | Operational visualization |
| Source control | Git + GitHub | Version control and collaboration |

Technology selection will be finalized during Week 2 based on scalability, cost, implementation complexity, observability, reproducibility, AWS integration, and suitability for controlled experiments.

---

## 13. Initial Project Structure

```text
serverless-event-driven-pipeline/
│
├── README.md
│
├── docs/
│   ├── scope.md
│   ├── architecture.md
│   ├── requirements.md
│   ├── kpis.md
│   ├── workload.md
│   ├── failure-tests.md
│   └── risk-register.md
│
├── baseline/
├── serverless/
├── queue/
├── transform/
├── storage/
├── analytics/
├── dashboard/
├── tests/
├── workloads/
├── infrastructure/
│
└── evidence/
    ├── baseline/
    ├── serverless/
    ├── failures/
    └── benchmarks/
```

---

## 14. Week 1 Completion Status

| Item | Status |
|---|---|
| Problem statement | ✅ Completed / Submitted |
| Problem validation | ✅ Completed / Submitted |
| Stakeholder / beneficiary definition | ✅ Defined |
| Functional requirements | ✅ Defined |
| Non-functional requirements | ✅ Defined |
| System boundary | ✅ Defined |
| Initial architecture | ✅ Defined |
| KPI definitions | ✅ Defined |
| Acceptance criteria | ✅ Defined |
| Risk register | ✅ Defined |
| Negative-test plan | ✅ Defined |
| Technology candidates | ✅ Identified |
| Initial project structure | ✅ Defined |

---

## 15. Next Week — Week 2

The next phase will focus on:

1. Finalizing AWS service selection.
2. Finalizing the architecture.
3. Creating the AWS development environment.
4. Setting up IAM roles and least-privilege permissions.
5. Creating the GitHub project and branch strategy.
6. Preparing Infrastructure as Code.
7. Designing the event generator.
8. Finalizing workload configurations.
9. Preparing monitoring and telemetry.
10. Preparing the Week 3 always-on baseline implementation.

---

## Week 1 Definition of Done

Week 1 is complete when the team has a reviewed and version-controlled engineering definition covering:

**Scope → Requirements → Architecture → Data/Workload → KPIs → Acceptance → Risks → Negative Tests → Technology → Repository Structure**

The implementation phase begins in Week 3 with the always-on baseline, followed by the serverless reference and queue-based event-driven pipeline.
