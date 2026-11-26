# Serverless Event-Driven Data Pipeline

> **Capstone Project (Cluster A — Software Systems Engineering)**  
> **Portal Use-Case ID:** `CLOUD-09` | **Team No.:** `C2C-102` | **Academic Year:** 2026–2027  
> **Institution:** Department of Computer Science and Engineering, Koneru Lakshmaiah Education Foundation (KLEF / KL University)  
> **Faculty Guide:** Dr. Muppidi Somasundara Rao (Assistant Professor, Dept. of CSE)  
> **Full Report:** [final_report.pdf](./final_report.pdf)

---

## Overview

Always-on server deployments incur continuous 24x7 provisioning costs during low-traffic or idle periods while experiencing scaling bottlenecks and manual recovery overhead during sudden traffic spikes. This project designs, provisions via declarative **single-stack AWS CloudFormation (`template.json`)**, verifies, and empirically evaluates an end-to-end **Serverless Event-Driven Data Pipeline** against a controlled **24x7 always-on reference baseline** under identical synthetic workloads.

Synchronous CRUD request handling is decoupled from asynchronous domain-event fan-out across:
- **Amazon API Gateway HTTP API v2** (`UserServiceApi`)
- **AWS Lambda (`Node.js 22.x`, 128 MB)** (`UserService` & `UserEmailServiceBrevo`)
- **Amazon DynamoDB** (`Users`, `PAY_PER_REQUEST`)
- **Amazon EventBridge** (Custom bus `${AWS::StackName}-user-events`)
- **Brevo Transactional Email SMTP REST API v3**
- **Amazon CloudWatch** (`ServerlessDashboard` with 60-second live cost math)
- **Least-Privilege AWS IAM** with `NoEcho` secret masking

### Key Verification Highlights (`T1`–`T6`)

| Metric / Outcome | Verified Result |
|---|---|
| **Event Persistence Across `T1`–`T6` Bursts & Retries** | **100% (`0%` data loss)** in DynamoDB; `FailedEntryCount = 0` on EventBridge |
| **Idle Compute Billing (Zero-Traffic Windows)** | **`$0.00`** compute & `$0.00` DynamoDB `PAY_PER_REQUEST` billing (`T5`) |
| **Single-Stack Declarative IaC** | **18 AWS resources**, **3 parameters**, **10 stack outputs** (`template.json`) |
| **Live Cost Observability** | **60-second** CloudWatch Metric Math (`GB-s + invocation fee`) |
| **Runtime AI/ML Usage** | **None** — 100% deterministic Node.js 22.x & EventBridge rule logic |

---

## System Architecture

```text
Workload Simulator / REST Clients
        │  HTTPS JSON (POST, GET, PUT, PATCH)
        ▼
UserServiceApi (API Gateway HTTP API v2, $default stage, AWS_PROXY 2.0)
        │
        ▼
UserService (AWS Lambda, Node.js 22.x, 128 MB)
  ├── Input & Email Regex Validation (/^\S+@\S+\.\S+$/)
  ├── Conditional Update Guard (ConditionExpression: attribute_exists(userid))
  │
  ├──▶ UsersTable (DynamoDB, PAY_PER_REQUEST, PK: userid [S])
  │
  └──▶ UserEventsBus (Custom EventBridge Bus: ${AWS::StackName}-user-events)
          │  DetailType: "UserCreated" | "UserUpdated"
          ▼
       UserCreatedSubscriberBrevo (Rule: detail-type = ["UserCreated"])
          │  (Async Invoke + Managed Exponential Backoff Retries up to 24h)
          ▼
       UserEmailServiceBrevo (AWS Lambda, Node.js 22.x, 128 MB, 15s timeout)
          │  HTTPS POST + NoEcho BrevoApiKey
          ▼
       Brevo SMTP REST API v3 (https://api.brevo.com/v3/smtp/email)

Observability & Governance:
  ServerlessDashboard (CloudWatch 60s period: Errors, Invocations, Duration, Cost Math)
  Least-Privilege IAM Roles (UserServiceRole, UserEmailServiceBrevoRole)
```

### Design Principles & ADRs (`ADR-01` – `ADR-06`)
- **`ADR-01` Serverless Ingress & Compute:** HTTP API v2 + Node.js 22.x Lambda (bundled AWS SDK v3) eliminates idle charges and reduces deployment footprint.
- **`ADR-02` Asynchronous Decoupling:** Custom EventBridge bus isolates synchronous `POST /user` response times from external Brevo HTTP latency (`150–400 ms`).
- **`ADR-03` On-Demand Persistence:** DynamoDB `PAY_PER_REQUEST` eliminates provisioned RCU/WCU idle costs.
- **`ADR-04` Live Cost Telemetry:** Embedded CloudWatch Metric Math replaces error-prone manual spreadsheets.
- **`ADR-05` Single-Stack IaC:** Atomic CloudFormation deployment (`template.json`) with automatic rollback on failure.
- **`ADR-06` Controlled Scope Boundary:** Single-region AWS evaluation using identical synthetic payloads against a 24x7 always-on baseline.

---

## API & Domain Event Contracts

### HTTP API v2 Endpoints (`UserServiceApi`)

| Method & Route | Request Contract | Success Response | Error Guards |
|---|---|---|---|
| `POST /user` | `{ "userid": "...", "name": "...", "email": "..." }` | `201 Created` `{message, user, event}` | `400` Missing fields / malformed JSON / invalid email; `500` Internal |
| `GET /user` | No body (or optional `?userid=` query param) | `200 OK` `{count, users: [...]}` (or `{user}` when `?userid=` is passed) | `404` User not found (with `?userid=`); `500` DynamoDB / IAM error |
| `GET /user/{userid}` | Path param `userid` | `200 OK` `{user: {...}}` | `404` User not found |
| `PUT /user/{userid}` | Path `userid` + JSON `{name?, email?}` | `200 OK` `{message, user, event}` | `400` Missing `userid` / empty update / invalid email; `404` `ConditionalCheckFailedException` |
| `PATCH /user/{userid}` | Path `userid` + partial JSON `{name?, email?}` | `200 OK` `{message, user, event}` | `400` Invalid payload; `404` `ConditionalCheckFailedException` |
| *Other Methods* | Any unsupported HTTP method | — | `405` `Method ${method} not allowed` |

### EventBridge Domain Events (`${AWS::StackName}-user-events`)
- **Source:** `user.service`
- **DetailType:** `UserCreated` (triggers `UserCreatedSubscriberBrevo`) or `UserUpdated` (available for audit/extensibility without re-sending welcome email)
- **Detail Payload:** `{ "userid": "...", "name": "...", "email": "..." }`
- **Integrity Guard:** Throws immediately if `PutEventsCommand` returns `FailedEntryCount > 0`.

---

## CloudFormation Stack ([`template.json`](./template.json))

The single-stack CloudFormation template (`AWSTemplateFormatVersion: "2010-09-09"`) provisions **18 AWS resources**, accepts **3 parameters**, and exports **10 stack outputs**.

### Stack Parameters (3)

| Parameter | Type | Constraints / Default | Description |
|---|---|---|---|
| `BrevoApiKey` | `String` | `NoEcho: true`, `MinLength: 1` | Brevo API key supplied at deploy/update time (never stored in template source) |
| `BrevoSenderEmail` | `String` | Required | Verified/authorized sender email address in Brevo |
| `BrevoSenderName` | `String` | Default: `UserService` | Display name shown as the email sender |

### Complete Resource Inventory (18 Resources)

| # | Logical Resource ID | AWS Type | Key Configuration & Wiring |
|---:|---|---|---|
| 1 | `UserEventsBus` | `AWS::Events::EventBus` | Custom bus `${AWS::StackName}-user-events` |
| 2 | `UsersTable` | `AWS::DynamoDB::Table` | `TableName: Users`, `BillingMode: PAY_PER_REQUEST`, `HASH` key `userid` (`S`) |
| 3 | `UserServiceRole` | `AWS::IAM::Role` | `RoleName: UserServiceLambdaRole`; inline policies `DynamoDBAccess` (`PutItem`, `GetItem`, `Scan`, `UpdateItem` on `UsersTable` ARN), `EventBridgePutEvents` (`events:PutEvents` on `UserEventsBus` ARN), and `CloudWatchLogsAccess` |
| 4 | `UserService` | `AWS::Lambda::Function` | `FunctionName: UserService`, `nodejs22.x`, `128 MB`, inline `ZipFile` handler, env vars `TABLE_NAME`, `EVENT_BUS_ARN` |
| 5 | `UserServiceApi` | `AWS::ApiGatewayV2::Api` | `Name: UserServiceApi`, `ProtocolType: HTTP` |
| 6 | `UserServiceIntegration` | `AWS::ApiGatewayV2::Integration` | `AWS_PROXY`, `PayloadFormatVersion: "2.0"` targeting `UserService` ARN |
| 7 | `GetAllUsersRoute` | `AWS::ApiGatewayV2::Route` | `RouteKey: GET /user` → `UserServiceIntegration` |
| 8 | `GetUserByIdRoute` | `AWS::ApiGatewayV2::Route` | `RouteKey: GET /user/{userid}` → `UserServiceIntegration` |
| 9 | `CreateUserRoute` | `AWS::ApiGatewayV2::Route` | `RouteKey: POST /user` → `UserServiceIntegration` |
| 10 | `UpdateUserRoute` | `AWS::ApiGatewayV2::Route` | `RouteKey: PUT /user/{userid}` → `UserServiceIntegration` |
| 11 | `PatchUserRoute` | `AWS::ApiGatewayV2::Route` | `RouteKey: PATCH /user/{userid}` → `UserServiceIntegration` |
| 12 | `UserServiceStage` | `AWS::ApiGatewayV2::Stage` | `StageName: $default`, `AutoDeploy: true` (depends on all 5 routes) |
| 13 | `UserServiceLambdaPermission` | `AWS::Lambda::Permission` | Grants `apigateway.amazonaws.com` `lambda:InvokeFunction` scoped to `UserServiceApi/*` ARN |
| 14 | `ServerlessDashboard` | `AWS::CloudWatch::Dashboard` | `DashboardName: ${AWS::StackName}-Dashboard`, 3-hour window, 60s period, 4 widgets |
| 15 | `UserEmailServiceBrevoRole` | `AWS::IAM::Role` | Least-privilege role with `CloudWatchLogsAccess` only |
| 16 | `UserEmailServiceBrevo` | `AWS::Lambda::Function` | `FunctionName: UserEmailServiceBrevo`, `nodejs22.x`, `128 MB`, `Timeout: 15`, env vars `BREVO_API_KEY`, `BREVO_SENDER_EMAIL`, `BREVO_SENDER_NAME` |
| 17 | `UserCreatedSubscriberBrevo` | `AWS::Events::Rule` | `State: ENABLED`, `EventBusName: UserEventsBus`, pattern `detail-type: ["UserCreated"]`, target `UserEmailServiceBrevo` |
| 18 | `UserCreatedSubscriberBrevoPermission` | `AWS::Lambda::Permission` | Grants `events.amazonaws.com` `lambda:InvokeFunction` scoped to `UserCreatedSubscriberBrevo` ARN |

### Inline Lambda Runtime Behavior

- **`UserService` (`nodejs22.x`, `128 MB`):** Uses native AWS SDK v3 (`@aws-sdk/client-dynamodb`, `@aws-sdk/lib-dynamodb`, `@aws-sdk/client-eventbridge`) to handle `GET /user`, `GET /user/{userid}`, `GET /user?userid=...`, `POST /user`, `PUT /user/{userid}`, and `PATCH /user/{userid}`. Enforces JSON syntax parsing, email regex `/^\S+@\S+\.\S+$/`, DynamoDB `ConditionExpression: 'attribute_exists(userid)'` (`ReturnValues: 'ALL_NEW'`), and EventBridge `FailedEntryCount` checks.
- **`UserEmailServiceBrevo` (`nodejs22.x`, `128 MB`, `15s` timeout):** Processes single or array-wrapped EventBridge events, ignores non-`UserCreated` detail types, validates `{userid, name, email}` and email format, and sends a `POST` request to `https://api.brevo.com/v3/smtp/email` (`Subject: "Welcome to UserService"`). Throws on non-`2xx` HTTP responses so EventBridge/Lambda automatically retry transient faults.

### Stack Outputs (10 Outputs)

| Output Key | Value | Description |
|---|---|---|
| `LambdaFunction` | `UserService` | Ingestion & CRUD Lambda function name |
| `DynamoDBTable` | `Users` | DynamoDB table name |
| `ApiEndpoint` | `https://{api-id}.execute-api.{region}.amazonaws.com` | Base API Gateway HTTP API URL |
| `GetAllUsersURL` | `${UserServiceApi.ApiEndpoint}/user` | `GET` all users endpoint |
| `CreateUserURL` | `${UserServiceApi.ApiEndpoint}/user` | `POST` create user endpoint |
| `GetUserByIdURL` | `${UserServiceApi.ApiEndpoint}/user/{userid}` | `GET` user by ID endpoint |
| `UpdateUserURL` | `${UserServiceApi.ApiEndpoint}/user/{userid}` | `PUT` update user by ID endpoint |
| `DashboardName` | `${AWS::StackName}-Dashboard` | CloudWatch dashboard name |
| `BrevoEmailLambda` | `UserEmailServiceBrevo` | Brevo transactional email Lambda name |
| `EventBusArn` | `UserEventsBus` ARN | ARN of the stack-managed EventBridge bus |

### Deployment & Teardown

```bash
# 1. Validate CloudFormation template
aws cloudformation validate-template --template-body file://template.json

# 2. Deploy single stack
aws cloudformation deploy \
  --stack-name cloud09-serverless-pipeline \
  --template-file template.json \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides BrevoApiKey="<SECRET>" BrevoSenderEmail="noreply@example.com"

# 3. Clean teardown (zero residual billing)
aws cloudformation delete-stack --stack-name cloud09-serverless-pipeline
```

---

## Live CloudWatch Cost Telemetry (`ServerlessDashboard`)

`ServerlessDashboard` (`${AWS::StackName}-Dashboard`, `start: "-3h"`, `periodOverride: "auto"`) defines four 60-second widgets in `template.json`:
1. **Errors** (`singleValue`, `8×6`, `AWS/Lambda` `Errors` `Sum`)
2. **Invocations** (`singleValue`, `8×6`, `AWS/Lambda` `Invocations` `Sum`)
3. **Duration** (`singleValue`, `8×6`, `AWS/Lambda` `Duration` `Average`)
4. **Duration, Invocations, Estimated Cost** (`timeSeries`, `24×8`, left axis `Duration` `Sum` + `cost`, right axis `Invocations` `Sum`)

Live per-60-second Lambda cost is calculated via **Equation (4.1)** for `128 MB` (`0.125 GiB`) memory allocation:

$$C_{\text{run}} = \left(\frac{D_{\text{ms}}}{1000}\right) \times \left(\frac{128}{1024}\right) \times 0.0000166667 + N_{\text{inv}} \times 0.0000002$$

- At **0% idle duty cycle**, serverless compute cost is strictly **`$0.00`**.
- Processing **100,000 events** at **50 ms** average duration costs approximately **`$0.03`** in AWS Lambda compute and request fees.

---

## Verification Suite (`T1`–`T6`) & Evaluation Summary

| Test ID | Category | Verified Outcome | Mapped Requirements |
|---|---|---|---|
| `T1` | End-to-End Functional | All CRUD routes (`201`/`200`/`400`/`404`), `FailedEntryCount = 0`, and Brevo HTTP `201`/`202` verified | `REQ-F01`–`REQ-F07` |
| `T2` | Load-Ramp Performance | Stepwise low-to-high arrival rates executed with `0%` dropped events | `REQ-NFR01` |
| `T3` | Burst-Spike Elasticity | Sudden post-idle arrival burst absorbed automatically with `0` HTTP `5xx` drops | `REQ-NFR02` |
| `T4` | Fault Injection & Retry | `400`/`404` validation, automatic EventBridge/Lambda retries on transient faults, clean stack rollback | `REQ-F04`, `REQ-NFR03` |
| `T5` | Cost & Idle Billing | `$0.00` idle compute verified; 60s Metric Math formula validated | `REQ-F08`, `REQ-F09`, `REQ-NFR04` |
| `T6` | Observability & Security | 4 live dashboard widgets, ARN-scoped IAM policies, and `****` `NoEcho` masking verified | `REQ-NFR05`, `REQ-NFR06` |

### Serverless vs. Always-On Architectural Trade-Offs
- **Idle Cost & Bursts:** Serverless eliminates 24x7 idle compute/DB charges and scales automatically across sudden bursts without pre-warming guesswork.
- **Cold Starts & Sustained Saturation:** First invocation after idle windows incurs Node.js 22.x cold-start latency (whereas warm runs execute in tens of milliseconds). At sustained near-`100%` (`>80%`) duty cycles, provisioned compute/containers can achieve lower amortized unit cost and zero cold starts.

---

## Security, Privacy & SDG Alignment

- **Least-Privilege IAM:** Zero wildcard (`*`) data-plane permissions; `UserServiceRole` is scoped strictly to `UsersTable` and `UserEventsBus` ARNs, and `UserEmailServiceBrevoRole` is restricted to CloudWatch Logs.
- **Secret Protection:** `BrevoApiKey` uses CloudFormation `NoEcho: true` (`MinLength: 1`).
- **Synthetic Data Only:** All test suites (`T1`–`T6`) strictly prohibit real PII and use synthetic identifiers/addresses.
- **UN SDG 9 (Target 9.4):** Aligns compute allocation directly with workload demand (`$0.00` idle billing proxy, `E-SDG-001`).

---

## Known Limitations & Prioritized Next Work

### Current Validation Boundaries
- Evaluated in a **single AWS region** using **synthetic JSON workloads** (not multi-cloud or longitudinal enterprise production traces).
- `GET /user` uses DynamoDB `ScanCommand` (linear scaling on large datasets).
- `UserCreatedSubscriberBrevo` relies on EventBridge's 24-hour retry policy without a dedicated SQS Dead-Letter Queue (DLQ).

### Future Work Roadmap
1. **Priority 1:** Attach an Amazon SQS Dead-Letter Queue (DLQ) and CloudWatch alarm to `UserCreatedSubscriberBrevo`.
2. **Priority 2:** Replace `GET /user` `ScanCommand` with paginated `Query` operations and add JWT/IAM authorization + WAF rate limiting on `UserServiceApi`.
3. **Priority 3:** Benchmark against a container baseline (AWS Fargate) and replay anonymized production traffic traces.

---

## Weekly Engineering Reports (15 Weeks)

| Week | Phase / Milestone | Report |
|---|---|---|
| Week 1 | Engineering Planning & Problem Definition | [WEEK_1_README.md](./Weekly_Reports/WEEK_1_README.md) |
| Week 2 | Requirement & Technology Analysis | [WEEK_2_README.md](./Weekly_Reports/WEEK_2_README.md) |
| Week 3 | Literature Review, Standards Alignment & SRS Freeze (`Gate R1`) | [WEEK_3_README.md](./Weekly_Reports/WEEK_3_README.md) |
| Week 4 | Architecture Selection, ADRs & Always-On Reference Baseline | [WEEK_4_README.md](./Weekly_Reports/WEEK_4_README.md) |
| Week 5 | Core CloudFormation IaC, API Gateway & DynamoDB Persistence | [WEEK_5_README.md](./Weekly_Reports/WEEK_5_README.md) |
| Week 6 | Extended CRUD Lifecycle (`CHG-01`), Input Validation & Data-Quality Guards | [WEEK_6_README.md](./Weekly_Reports/WEEK_6_README.md) |
| Week 7 | Asynchronous Event-Driven Decoupling with Amazon EventBridge (`CHG-02`) | [WEEK_7_README.md](./Weekly_Reports/WEEK_7_README.md) |
| Week 8 | Transactional Email Subscriber (Brevo v3) & Secrets Isolation | [WEEK_8_README.md](./Weekly_Reports/WEEK_8_README.md) |
| Week 9 | Security Hardening, Least-Privilege IAM & Single-Stack Freeze | [WEEK_9_README.md](./Weekly_Reports/WEEK_9_README.md) |
| Week 10 | Observability & Live CloudWatch Cost-Per-Run Telemetry (`CHG-03`) | [WEEK_10_README.md](./Weekly_Reports/WEEK_10_README.md) |
| Week 11 | Functional, Contract & Schema-Integrity Verification (`Test T1`) | [WEEK_11_README.md](./Weekly_Reports/WEEK_11_README.md) |
| Week 12 | Load-Ramp & Burst-Spike Elasticity Benchmarking (`Tests T2 & T3`) | [WEEK_12_README.md](./Weekly_Reports/WEEK_12_README.md) |
| Week 13 | Fault Injection, Cost Verification & Security Audit (`Tests T4–T6`) | [WEEK_13_README.md](./Weekly_Reports/WEEK_13_README.md) |
| Week 14 | Comparative Performance Evaluation, Cost Scaling & SDG 9 Assessment | [WEEK_14_README.md](./Weekly_Reports/WEEK_14_README.md) |
| Week 15 | Final Integration Closure, Evidence Packaging & Defence Readiness | [WEEK_15_README.md](./Weekly_Reports/WEEK_15_README.md) |

---

## Team Contributions (`Team C2C-102`)

| Team Member | Roll No. | Owned Objectives | Core Engineering Contributions | Evidence IDs |
|---|---|---|---|---|
| **Kamesh Prasad Sakalabattula** *(Lead)* | `2300031070` | `O1`, `O2`, `O3`, `O5` | Single-stack CloudFormation `template.json` (18 resources, 10 outputs), HTTP API v2 routes, EventBridge bus wiring, baseline parity protocol, final synthesis | `E-IAC-001`, `E-EVL-001`, `E-G0-001`, `E-FD-001` |
| **Alapati Vikas** | `2300033507` | `O2`, `O3`, `O4` | `UserService` Node.js 22.x CRUD handlers, email regex validation, DynamoDB conditional update guards, `UserEmailServiceBrevo` integration | `E-IAC-001`, `E-TST-001`, `E-CDR-001` |
| **Vallangi Rakesh** | `2300033463` | `O1`, `O2`, `O5` | `ServerlessDashboard` 60s widgets, embedded GB-second + invocation cost math formula, IAM least-privilege audit, cost-per-event tables | `E-OBS-001`, `E-SEC-001`, `E-R1-001` |
| **T Venkateswararao** | `2300031165` | `O1`, `O4`, `O5` | `T1`–`T6` workload generator scripts, load-ramp (`T2`), burst-spike (`T3`), fault-injection (`T4`) tests, ADR trade-off analyses | `E-TST-001`, `E-EVL-001`, `E-PDR-001` |

---

## References

1. D. Kelly, F. G. Glavin, and E. Barrett, "Serverless Computing: Behind the Scenes of Major Platforms," *Proc. IEEE 13th Int. Conf. Cloud Computing (CLOUD)*, Oct. 2020, pp. 304–312.
2. S. Lavoie, A. Garant, and F. Petrillo, "Serverless Architecture Efficiency: An Exploratory Study," *arXiv:1901.03984*, Jan. 2019.
3. J. Scheuner and P. Leitner, "Function-as-a-Service Performance Evaluation: A Multivocal Literature Review," *J. Syst. Softw.*, vol. 170, p. 110708, Dec. 2020.
4. A. Mathew et al., "Pattern-Based Serverless Data Processing Pipelines for Function-as-a-Service Orchestration Systems," *Future Gener. Comput. Syst.*, vol. 154, pp. 87–100, May 2024.
5. T. Bodner et al., "An Empirical Evaluation of Serverless Cloud Infrastructure for Large-Scale Data Processing," *arXiv:2501.07771*, Jan. 2025.
6. ISO/IEC/IEEE Standards `29148:2018`, `42010:2022`, `29119-3:2021`, `12207:2017`; ISO/IEC `25010:2023`, `27001:2022`.
7. AWS Well-Architected Serverless Applications Lens, AWS Lambda Pricing Model, and Brevo Transactional Email SMTP REST API v3 Reference.
