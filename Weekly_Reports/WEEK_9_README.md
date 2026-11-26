# Serverless Event-Driven Data Pipeline

## Week 9 — Security Hardening, Least-Privilege IAM & Single-Stack Freeze

**Project Phase:** Week 9  
**Milestone:** Complete 18-Resource Stack Freeze & ISO 27001 / OWASP Serverless Audit  
**Objective:** Lock down all IAM roles and resource-based Lambda permissions to explicit ARNs, freeze the 18-resource / 10-output CloudFormation deployment specification, and verify security controls against ISO/IEC 27001 and OWASP Serverless Top 10 threats.

---

## 1. Week 9 Objective

Prior to full-scale observability instrumentation and verification suites `T1`–`T6`, Week 9 freezes the production-like CloudFormation infrastructure (`template.json`) and completes the security audit (`E-SEC-001`):

- Enforce least-privilege IAM policies with zero wildcard (`*`) data-plane permissions.
- Restrict invocation permissions (`AWS::Lambda::Permission`) to exact API Gateway and EventBridge Rule ARNs.
- Freeze the complete inventory of **18 CloudFormation resources** and **10 stack outputs**.
- Document reproducible CLI validation, deployment, and automatic rollback procedures.

---

## 2. Security & Least-Privilege IAM Architecture

### Role & Permission Scoping
- **`UserServiceRole` (`AWS::IAM::Role`):** Granted strictly `dynamodb:PutItem`, `dynamodb:GetItem`, `dynamodb:Scan`, and `dynamodb:UpdateItem` scoped to the specific `UsersTable` ARN, `events:PutEvents` scoped to the specific `UserEventsBus` ARN, and CloudWatch Logs emission.
- **`UserEmailServiceBrevoRole` (`AWS::IAM::Role`):** Restricted solely to CloudWatch Logs write permissions (no DynamoDB or EventBridge permissions).
- **`UserServiceLambdaPermission` (`AWS::Lambda::Permission`):** Grants `apigateway.amazonaws.com` `InvokeFunction` exclusively from `UserServiceApi`.
- **`UserCreatedSubscriberBrevoPermission` (`AWS::Lambda::Permission`):** Grants `events.amazonaws.com` `InvokeFunction` exclusively from `UserCreatedSubscriberBrevo` rule ARN.

### Threat, Control & Verification Crosswalk (ISO/IEC 27001 & OWASP Serverless)

| Threat / Abuse Scenario | Implemented Architectural Control | Verification Check | Status |
|---|---|---|---|
| Unauthorized API or Lambda Invocation | `AWS::Lambda::Permission` restricted to specific `UserServiceApi` & EventBridge Rule ARNs | Direct unauthenticated invoke rejected by IAM | ✅ Verified |
| Over-Privileged IAM Role Escalation | `UserServiceRole` scoped strictly to `UsersTable` ARN & `UserEventsBus` ARN; no wildcard data actions | CloudFormation IAM policy audit (`E-SEC-001`) | ✅ Verified |
| Third-Party API Key Leakage | `BrevoApiKey` declared with `NoEcho: true` & `MinLength: 1`; never hardcoded | `describe-stacks` output shows `****` masking | ✅ Verified |
| Malformed Payload / Injection Abuse | Strict `JSON.parse` `try/catch`, string coercion & email regex prior to DB/API calls | Malformed payload tests return `HTTP 400` | ✅ Verified |
| PII Exposure in Benchmark Logs | Exclusive use of synthetic `userid` and synthetic email addresses | Audit of test fixtures & CloudWatch logs | ✅ Verified |

---

## 3. Frozen CloudFormation Inventory (18 Resources & 10 Outputs)

### Complete 18-Resource Inventory (`template.json`)
1. `UserEventsBus` (`AWS::Events::EventBus`)
2. `UsersTable` (`AWS::DynamoDB::Table`)
3. `UserServiceRole` (`AWS::IAM::Role`)
4. `UserService` (`AWS::Lambda::Function`)
5. `UserServiceApi` (`AWS::ApiGatewayV2::Api`)
6. `UserServiceIntegration` (`AWS::ApiGatewayV2::Integration`)
7. `GetAllUsersRoute` (`AWS::ApiGatewayV2::Route`)
8. `GetUserByIdRoute` (`AWS::ApiGatewayV2::Route`)
9. `CreateUserRoute` (`AWS::ApiGatewayV2::Route`)
10. `UpdateUserRoute` (`AWS::ApiGatewayV2::Route`)
11. `PatchUserRoute` (`AWS::ApiGatewayV2::Route`)
12. `UserServiceStage` (`AWS::ApiGatewayV2::Stage`)
13. `UserServiceLambdaPermission` (`AWS::Lambda::Permission`)
14. `ServerlessDashboard` (`AWS::CloudWatch::Dashboard`)
15. `UserEmailServiceBrevoRole` (`AWS::IAM::Role`)
16. `UserEmailServiceBrevo` (`AWS::Lambda::Function`)
17. `UserCreatedSubscriberBrevo` (`AWS::Events::Rule`)
18. `UserCreatedSubscriberBrevoPermission` (`AWS::Lambda::Permission`)

### 10 Stack Outputs Exported
`LambdaFunction`, `DynamoDBTable`, `ApiEndpoint`, `GetAllUsersURL`, `CreateUserURL`, `GetUserByIdURL`, `UpdateUserURL`, `DashboardName`, `BrevoEmailLambda`, `EventBusArn`.

---

## 4. Reproducible Deployment & Rollback Commands

```bash
aws cloudformation validate-template --template-body file://template.json
aws cloudformation deploy \
  --stack-name cloud09-serverless-pipeline \
  --template-file template.json \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides BrevoApiKey="<SECRET>" BrevoSenderEmail="noreply@example.com"
```

If any resource fails creation or IAM validation, CloudFormation automatically rolls back the stack to a clean state without leaving orphaned tables, buses, or API gateways.

---

## 5. Week 9 Completion Status

| Item | Status |
|---|---|
| `UserServiceRole` & `UserEmailServiceBrevoRole` least-privilege audit | ✅ Verified |
| `AWS::Lambda::Permission` resource-ARN locks | ✅ Verified |
| 18-resource / 10-output `template.json` frozen | ✅ Frozen (`E-IAC-001`) |
| ISO 27001 & OWASP Serverless threat crosswalk completed | ✅ Verified (`E-SEC-001`) |

---

## 6. Next Week — Week 10

1. Implement Change Request `CHG-03`: finalize `ServerlessDashboard` (`dashboard.json`) with 60-second telemetry granularity.
2. Embed the CloudWatch Metric Math cost equation (`Equation 4.1`) combining `128 MB` Lambda GB-seconds and invocation fees.
3. Configure AWS Cost Management budget alerts to enforce `Risk R-01` spend controls.

---

## Week 9 Definition of Done

**All 18 CloudFormation resources and 10 outputs deploy atomically via CLI → zero wildcard data-plane IAM permissions exist → secrets are masked via `NoEcho` and security controls pass audit.**
