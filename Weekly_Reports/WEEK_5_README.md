# Serverless Event-Driven Data Pipeline

## Week 5 — Core CloudFormation IaC, API Gateway & DynamoDB Persistence

**Project Phase:** Week 5  
**Milestone:** Core Serverless Ingress & On-Demand Persistence Implementation  
**Objective:** Author the foundational AWS CloudFormation template (`template.json`), configure Amazon API Gateway HTTP API v2, provision the on-demand DynamoDB `Users` table, and implement core `POST` and `GET` handlers in `UserService` (Node.js 22.x).

---

## 1. Week 5 Objective

Week 5 starts the core Infrastructure-as-Code (IaC) and backend service build (`04_Product_Source_and_Release/template.json`):

- Establish declarative IaC structure (`AWSTemplateFormatVersion: "2010-09-09"`).
- Provision `UserServiceApi` (`AWS::ApiGatewayV2::Api`) with `AWS_PROXY` payload format `2.0` and auto-deployed `$default` stage.
- Provision `UsersTable` (`AWS::DynamoDB::Table`) using `PAY_PER_REQUEST` billing and partition key `userid` (`String`).
- Implement synchronous `POST /user`, `GET /user`, and `GET /user/{userid}` operations using AWS SDK for JavaScript v3.

---

## 2. Repository & Module Organization

| Package / Artefact | Engineering Responsibility | Mapped Objectives |
|---|---|---|
| `04_Product_Source_and_Release/template.json` | Single-stack declarative CloudFormation IaC | O2, O3, O5 |
| `UserService` (Inline Node.js 22.x) | Synchronous CRUD routing, validation & DynamoDB ops | O1, O3, O4 |
| `05_Data_Model_and_Experiment_Assets/` | Event schemas, baseline logs & KPI records | O1, O2, O4 |
| `06_Test_Security_and_Operations/` | Dashboard definitions, IAM audits & `T1`–`T6` scripts | O1, O2, O4, O5 |

---

## 3. Core CloudFormation Resources Implemented

| Logical Resource ID | AWS Resource Type | Key Configuration |
|---|---|---|
| `UsersTable` | `AWS::DynamoDB::Table` | `TableName: Users`, `BillingMode: PAY_PER_REQUEST`, PK: `userid` (`S`) |
| `UserService` | `AWS::Lambda::Function` | Runtime `nodejs22.x`, `128 MB` memory, inline handler |
| `UserServiceApi` | `AWS::ApiGatewayV2::Api` | `ProtocolType: HTTP`, `Name: UserServiceApi` |
| `UserServiceIntegration` | `AWS::ApiGatewayV2::Integration` | `AWS_PROXY`, `PayloadFormatVersion: 2.0` |
| `UserServiceStage` | `AWS::ApiGatewayV2::Stage` | `StageName: $default`, `AutoDeploy: true` |
| `CreateUserRoute` | `AWS::ApiGatewayV2::Route` | `POST /user` → `UserServiceIntegration` |
| `GetAllUsersRoute` | `AWS::ApiGatewayV2::Route` | `GET /user` → `UserServiceIntegration` |
| `GetUserByIdRoute` | `AWS::ApiGatewayV2::Route` | `GET /user/{userid}` → `UserServiceIntegration` |
| `UserServiceLambdaPermission` | `AWS::Lambda::Permission` | Allows `apigateway.amazonaws.com` to invoke `UserService` |

---

## 4. SDK v3 & Zero-Dependency Runtime Strategy

`UserService` targets the managed **Node.js 22.x** AWS Lambda runtime, which natively bundles:
- `@aws-sdk/client-dynamodb`
- `@aws-sdk/lib-dynamodb` (`PutCommand`, `GetCommand`, `ScanCommand`)
- `@aws-sdk/client-eventbridge`

This eliminates third-party `npm` packaging overhead, minimizes deployment artifact size for faster cold starts, and removes external supply-chain dependency risks.

---

## 5. Core Data Model & API Contracts

### DynamoDB Schema (`Users`)
- **Partition Key:** `userid` (`String`)
- **Attributes:** `name` (`String`), `email` (`String`)
- **Billing Mode:** `PAY_PER_REQUEST` (zero provisioned RCU/WCU idle fees)

### Initial Endpoints Verified
- `POST /user` — Validates `{userid, name, email}` and writes item via `PutCommand`, returning `HTTP 201` (`{message, user, event}`).
- `GET /user/{userid}` — Queries item via `GetCommand`, returning `HTTP 200` (`{user}`) or `HTTP 404` if absent.
- `GET /user` — Executes `ScanCommand` returning `HTTP 200` (`{count, users}`).

---

## 6. Week 5 Completion Status

| Item | Status |
|---|---|
| `template.json` skeleton & stack deployment validation | ✅ Completed |
| `UserServiceApi` HTTP API v2 + `$default` stage | ✅ Implemented |
| `UsersTable` DynamoDB `PAY_PER_REQUEST` table | ✅ Provisioned |
| `UserService` Node.js 22.x `POST` & `GET` handlers | ✅ Implemented |
| API Gateway → Lambda invocation permissions | ✅ Configured |

---

## 7. Next Week — Week 6

1. Implement Change Request `CHG-01`: add `PUT /user/{userid}` and `PATCH /user/{userid}` routes.
2. Enforce RFC-aligned email regex validation (`/^\S+@\S+\.\S+$/`) and whitespace trimming.
3. Enforce DynamoDB `ConditionExpression: 'attribute_exists(userid)'` to prevent phantom updates.

---

## Week 5 Definition of Done

**Declarative CloudFormation base stack deploys cleanly → `UserServiceApi` routes `POST` and `GET` requests to `UserService` → records persist in on-demand DynamoDB `Users` table.**
