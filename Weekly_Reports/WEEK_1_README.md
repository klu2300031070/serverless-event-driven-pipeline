# Serverless Event-Driven Data Pipeline

## Week 1 Engineering Planning Report

**Project Phase:** Week 1  
**Status:** Planning and Engineering Definition  
**Objective:** Convert the approved project problem into a clear, measurable, and implementable engineering plan.

---

## 1. Problem Statement
Organizations increasingly rely on real-time event processing for applications such as log analytics, IoT monitoring, e-commerce transactions, and enterprise systems. Most traditional data pipelines use continuously running servers that consume resources even during periods of low traffic, leading to unnecessary infrastructure costs and inefficient resource utilization. Furthermore, scaling these systems to handle sudden traffic spikes requires manual provisioning or complex autoscaling configurations.
Existing approaches often struggle with:
•	High infrastructure costs due to always-on servers. 
•	Limited scalability during unpredictable workloads. 
•	Increased operational complexity in server management. 
•	Delayed event processing under heavy load. 
•	Difficulty monitoring pipeline performance and failures. 
•	Limited fault tolerance and recovery during system failures. 
There is a need for a cloud-native, serverless event-driven data pipeline capable of processing events efficiently while automatically scaling with demand, minimizing operational costs, ensuring reliable processing, and providing real-time monitoring and analytics.
The proposed solution addresses these challenges by building an event-driven pipeline using serverless compute, message queues, cloud storage, monitoring services, and analytics dashboards. The system will be evaluated by comparing its throughput, cost per event, processing latency, fault recovery, and scalability against a conventional always-on architecture.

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



---

## 3. Stakeholders

### Primary roles beneficiaries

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

### 1: Event Ingestion
The system shall accept simulated streaming events and validate the required event structure.

### 2: Serverless Ingestion
The system shall implement event-driven serverless ingestion using AWS Lambda.

### 3: Queue-Based Processing
The system shall support asynchronous buffering through a message queue.

### 4: Event Transformation
The system shall validate and transform incoming events before persistence.

### 5: Data Storage
The system shall persist processed events/results in cloud storage.

### 6: Analytics
The system shall provide analytics over processed event data and pipeline telemetry.

### 7: Dashboard
The system shall provide an operational/analytical dashboard for observing pipeline behavior.

### 8: Failure Handling
The system shall detect and handle processing failures using retries, queue-based recovery, and idempotent processing where applicable.

### 9: Benchmarking
The system shall support controlled workloads for comparing the baseline and serverless implementations.

### 10: Evidence Collection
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

## 8. Technology Services

| Layer | Service | Purpose |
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

## 9. Week 1 Completion Status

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

## 10. Next Week — Week 2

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
