# Serverless Event-Driven Data Pipeline

## Week 2 — Requirement & Technology Analysis

**Project Phase:** Week 2  
**Milestone:** Requirement & Technology Analysis  
**Objective:** Finalize system requirements, technology stack, event structure, workload specification, KPI measurement methodology, and cloud-service requirements before detailed system design in Week 3.

---

## 1. Week 2 Objective

The objective of Week 2 is to convert the approved Week 1 project definition into concrete technical requirements.

By the end of this week, the team should know:

- What the system must do.
- What quality characteristics the system must satisfy.
- What technologies will be used.
- What data will flow through the pipeline.
- What workloads will be used for testing.
- How project performance will be measured.
- What AWS services are required.

---

## 2. Functional Requirements

###  1: Event Generation
The system shall generate controlled simulated streaming events for development and experimentation.

###  2: Event Ingestion
The system shall accept incoming events through the serverless ingestion layer.

###  3: Event Validation
The system shall validate incoming events against the defined event structure.

###  4: Queue-Based Processing
The system shall support asynchronous event processing through a message queue.

###  5: Event Transformation
The system shall validate and transform events before storing the processed data.

###  6: Data Storage
The system shall persist processed events/results in cloud storage.

###  7: Analytics
The system shall provide analytics over processed event data and relevant pipeline metrics.

###  8: Dashboard
The system shall provide a dashboard for viewing pipeline status and relevant performance information.

###  9: Failure Handling
The system shall support retry and recovery mechanisms for supported processing failures.

###  10: Benchmarking
The system shall support controlled workloads for comparison between the always-on baseline and serverless event-driven implementation.

---

## 3. Non-Functional Requirements

### Performance
The system should process the defined workload within acceptable latency and throughput limits.

### Scalability
The serverless architecture should support increasing workloads without manual server provisioning.

### Reliability
The system should recover from supported transient failures without silently losing events.

### Data Integrity
The system should identify malformed events and prevent incorrect duplicate processing.

### Observability
The system should provide logs, metrics, error information, latency measurements, and queue monitoring.

### Security
AWS resources should use appropriate IAM permissions and follow least-privilege principles.

### Cost Efficiency
The project shall measure and compare cost per accepted event.

### Reproducibility
Workloads, configurations, experiment procedures, and results should be version controlled and documented.

### Maintainability
The project should use a modular structure separating ingestion, queue, transformation, storage, analytics, and dashboard components.

---

## 4. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Event Generator | Custom simulator | Generate controlled workloads |
| Serverless Compute | AWS Lambda | Event-driven processing |
| Message Queue | Amazon SQS | Asynchronous buffering |
| Storage | Amazon S3 | Durable event/result storage |
| Monitoring | Amazon CloudWatch | Logs and metrics |
| Security | AWS IAM | Access control |
| Analytics | DuckDB / Amazon Athena | Data analysis |
| Dashboard | CloudWatch / Web Dashboard | Visualization |
| Infrastructure | Terraform / CloudFormation | Infrastructure automation |
| Version Control | Git + GitHub | Source control |

### Technology Selection Criteria

Technologies will be evaluated based on:

1. Scalability
2. Cost
3. Implementation complexity
4. Reliability
5. Observability
6. Reproducibility
7. AWS integration
8. Suitability for controlled experiments

---

## 5. Event Schema

The project will use simulated streaming events.

```json
{
  "eventId": "EVT-001",
  "timestamp": "2026-08-17T10:00:00Z",
  "source": "sensor-01",
  "eventType": "temperature",
  "value": 32.5
}
```

| Field | Description |
|---|---|
| `eventId` | Unique identifier |
| `timestamp` | Event generation/arrival time |
| `source` | Origin of the event |
| `eventType` | Type/category of event |
| `value` | Event payload/value |

The pipeline should identify missing IDs, invalid timestamps, missing fields, invalid values, duplicate IDs, and malformed events.

---

## 6. Workload Specification

Controlled workloads will be used to compare the baseline and serverless implementations.

Parameters to finalize:

- Events per second
- Total number of events
- Event size
- Test duration
- Number of repeated trials
- Concurrency
- Failure injection rate

### Initial Workload Categories

| Workload | Example Rate |
|---|---:|
| Low | 10 events/sec |
| Medium | 100 events/sec |
| High | 500 events/sec |
| Stress | 1000 events/sec |

> These are initial planning values and should be finalized before benchmarking.

The same workload configuration must be applied to both implementations for a meaningful comparison.

---


## 7. Base Process

### Always-On Baseline

```text
Simulated Events
       ↓
Always-On Processing Service
       ↓
Storage
```

### Serverless Event-Driven Pipeline

```text
Simulated Events
       ↓
AWS Lambda
       ↓
Amazon SQS
       ↓
AWS Lambda
       ↓
Storage
       ↓
Analytics
       ↓
Dashboard
```

Both implementations will be evaluated using equivalent workload conditions.

| Metric | Baseline | Serverless |
|---|---|---|
| Throughput | Measure | Measure |
| Cost/Event | Measure | Measure |
| Latency | Measure | Measure |
| Recovery rate | Measure | Measure |
| Error rate | Measure | Measure |
| p95 latency | Measure | Measure |

---

## 8. AWS Service Requirements

### AWS Lambda
- Serverless event ingestion
- Event transformation
- Event-driven execution

### Amazon SQS
- Asynchronous buffering
- Decoupling
- Retry/recovery support

### Amazon S3
- Raw events
- Processed events
- Experiment outputs
- Evidence data

### Amazon CloudWatch
- Logs
- Metrics
- Errors
- Latency monitoring
- Queue/function monitoring

### AWS IAM
- Lambda permissions
- S3 access
- SQS access
- Least-privilege security

### Cost Management
- Cloud cost tracking
- Cost/event calculation
- Budget monitoring

---

## 9. Requirements Traceability

| Requirement | Implementation Area | Measurement |
|---|---|---|
| Event ingestion | Lambda | Successful events |
| Queue processing | SQS | Queue depth, processing rate |
| Transformation | Lambda | Processed events |
| Storage | S3 | Stored event count |
| Analytics | Analytics layer | Query/aggregation results |
| Dashboard | Dashboard layer | Visualized metrics |
| Reliability | Retry/recovery | Recovery rate |
| Performance | Pipeline | Throughput/latency |
| Cost | AWS billing data | Cost/event |
| Observability | CloudWatch | Logs/metrics |



## Week 2 Definition of Done

**Requirements are finalized → technologies are identified → event schema is defined → workloads are specified → KPIs have measurable definitions → AWS service requirements are known → the project is ready for detailed system design in Week 3.**
