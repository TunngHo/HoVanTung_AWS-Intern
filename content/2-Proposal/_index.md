---
title: "Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# PlavSky – Coding and Computer Science Learning Platform
## An AWS Serverless Solution for Learning, Assessment and Progress Tracking


### 1. Executive Summary

#### Project Overview

PlavSky is an online learning and assessment platform focused on Coding and Computer Science education. The project aims to provide an interactive learning environment with programming exercises, assessment workflows, progress tracking, and AI-assisted educational support.

The platform consists of four role-based workspaces: Student, Teacher, Parent, and Admin. It also integrates Mejin AI Tutor to provide contextual learning assistance while maintaining server-side security controls.

At the time of this proposal, the project has completed a substantial local implementation and engineering hardening phase. Its frontend, role-based workflows, backend contracts, security boundaries, and AWS infrastructure definitions have undergone extensive automated local verification.

However, live AWS deployment and cloud integration testing remain pending due to AWS account provisioning constraints.

#### Proposal Purpose

This proposal documents the current technical status of PlavSky, presents its architectural decisions, summarizes engineering verification evidence, and proposes a controlled transition from local development to AWS Staging.

The immediate objective is not production release. It is to establish an isolated cloud environment for validating real AWS service integration, security, reliability, and operational behavior.

#### Overall Status

Status Definition:

LOCAL VERIFIED: Implemented and successfully validated in the local development environment.

STAGING PENDING: Implementation and configuration are prepared, but live AWS verification has not yet been completed.

| Document Information | Details |
| --- | --- |
| Project Name | PlavSky |
| Project Type | Coding & Computer Science Learning Platform |
| Prepared by Team PPSE | Hạ Nguyễn Quốc Trung / Hồ Văn Tùng / Nguyễn Bảo Minh |
| Repository | PlavSky-submain03 |
| Branch | main |
| Target Audience | OJT Mentor / Technical Supervisor |
| Document Type | Formal Technical Project Proposal |
| Document Date | 28 December 2026 |
| Default Execution Mode | VITE_APP_DATA_MODE=demo |
| Current Status | LOCAL VERIFIED |
| Cloud Deployment Status | STAGING PENDING – AWS Account Provisioning |

| Area | Status |
| --- | --- |
| Frontend & Four Role Workspaces | LOCAL VERIFIED |
| Demo/AWS Build Separation | LOCAL VERIFIED |
| Unit & Contract Testing | LOCAL VERIFIED |
| Playwright E2E Testing | LOCAL VERIFIED |
| AWS SAM Infrastructure Definition | LOCAL VERIFIED |
| S3 + CloudFront Infrastructure Definition | LOCAL VERIFIED |
| DynamoDB GSI & Outbox Implementation | LOCAL VERIFIED |
| Live AWS Deployment | STAGING PENDING |
| Cognito OAuth/PKCE Live Validation | STAGING PENDING |
| Live API Gateway & Lambda Integration | STAGING PENDING |
| Live DynamoDB & SQS Integration | STAGING PENDING |

#### System Scope

#### Implementation Status

The four role-based workspaces have been implemented and locally tested. Their primary workflows are organized around role-specific access boundaries.

The backend incorporates application data management, asynchronous notifications and Mejin integration.

AWS infrastructure is defined through AWS SAM templates and has successfully passed local infrastructure validation and build procedures.

#### Verification Boundary

Local verification and successful cloud deployment are separate milestones.

| Module | Main Responsibilities |
| --- | --- |
| Student Workspace | Learning, coding exercises, assignments, progress tracking |
| Teacher Workspace | Classroom management, assignments, assessment |
| Parent Workspace | Student progress and parent-teacher connection |
| Admin Workspace | Platform administration and governance |
| Mejin AI Tutor | Contextual AI-assisted learning |
| Backend Services | Authentication, APIs, business logic, persistence |
| AWS Infrastructure | Hosting, serverless execution, storage, messaging, monitoring |

| Content | Local | AWS Staging |
| --- | --- | --- |
| Frontend build | Verified | Pending |
| SAM validation/build | Verified | Pending deployment |
| Lambda execution | Local contract/syntax tested | Pending live execution |
| Cognito authentication | Integration prepared | Pending |
| DynamoDB indexes | Defined and tested locally | Pending live status |
| SQS/DLQ | Defined and tested locally | Pending |
| CloudFront/S3 | Infrastructure defined | Pending |
| CloudWatch monitoring | Configuration prepared | Pending live verification |

### 2. Problem Statement

#### Background

Coding education requires more than static learning materials. Students need interactive practice, assessment, and progress tracking. Teachers require classroom and assignment management tools, while parents need controlled visibility into student learning outcomes.

PlavSky addresses these needs through an integrated learning platform combining educational workflows, programming exercises, assessment, and AI-assisted tutoring.

From an engineering perspective, the project follows modular and serverless-oriented architectural principles to reduce traditional infrastructure dependencies, support scalability, and simplify operational management.

#### Objectives

#### Functional Objectives

Create a specialized learning environment for coding and computer science.

Provide content for learning programming and computer science.

Support classroom management and assignment handling.

Facilitate the assessment and tracking of student progress.

Enable communication between parents and teachers.

Integrate an AI Tutor capable of providing context-aware learning support.

#### Technical Objectives

Establish a maintainable frontend and serverless backend architecture.

Provide user accounts and role-specific workspaces.

Improve application responsiveness and database query efficiency.

Implement reliable asynchronous notification processing.

Separate local demo and AWS deployment configurations.

Prepare a reproducible AWS staging deployment process.

#### Operational Objectives

Maintain an independent, local demo environment.

Control AWS usage costs.

Establish operational monitoring and recovery documentation.

Develop declarative documentation and technical handovers.

### 3. Solution Architecture

![PlavSky solution architecture](../images/2-Proposal/solutionarchitecture.png)

*Figure 3 – User access and developer deployment flows (reference design).*

#### Architecture Overview

PlavSky employs a serverless-oriented architecture on AWS, with components decoupled based on their responsibilities.

Key layers include:

Frontend Presentation Layer.

User accounts and role-based workspaces.

API and Application Logic Layer.

Data Persistence Layer.

Asynchronous Processing Layer.

Monitoring and Observability Layer.

#### Local Demo Mode

Environment: VITE_APP_DATA_MODE=demo

Build output: dist/

Runs using an internal repository/state.

Does not require an AWS account.

Intended for development, demos, and regression testing.

#### AWS Mode

Build command: npm run build:aws

Build output: dist-aws/

Uses the AWS-integrated configuration.

#### AWS Static Hosting

The hosting design uses S3 for frontend assets and CloudFront for content delivery. Live hosting remains pending staging verification.

Lambda configuration:

Runtime: nodejs22.x

Architecture: arm64

| AWS Service | Technical Responsibility |
| --- | --- |
| API Gateway | HTTP API entry point and throttling |
| AWS Lambda | Application business logic |
| Amazon Cognito | User authentication and identity |
| Amazon DynamoDB | Persistent application records |
| Amazon SQS | Asynchronous message delivery |
| Amazon EventBridge | Scheduled workflow triggering |
| Amazon CloudWatch | Logging, metrics, alarms |
| Amazon S3 | Static frontend storage |
| Amazon CloudFront | Secure content delivery |

#### DynamoDB Data Architecture

The primary table is:

PlavSkyRecords

Three Global Secondary Indexes have been implemented:

#### Notification Processing Architecture

PlavSky implements a transactional outbox pattern.

Processing flow:

Assignment publication creates an outbox record atomically.

EventBridge triggers processing when enabled.

SQS receives processing messages.

NotificationOutboxWorker Lambda handles queued messages.

Failed messages are retried with retry/backoff mechanisms.

Messages exceeding five receive attempts are routed to DLQ.

CloudWatch alarms provide operational visibility.

The proposal reports that the EventBridge schedule is pending staging verification.

#### KEY ENGINEERING DECISIONS

#### Dual-Mode Architecture

Decision: Maintain demo as the default mode and isolate the AWS build pipeline.

The local demo supports development and regression testing independently of AWS.

Rationale:

No dependency on AWS for local development.

No cloud costs incurred during routine demo activities.

Maintains the ability to perform independent regression testing.

### 4. Technical Implementation

#### Key optimal decisions:

Lazy-load submission history.

Deduplicate concurrent requests.

Five-minute caching.

Cache invalidation after assessment.

Standardized Loading / Empty / Error / Retry states.

Keyboard-accessible global search.

Vietnamese and English localization.

Improved frontend interaction handling.

#### Backend Reliability & Scalability

Three DynamoDB GSIs support administrative queries.

Transactional notification outbox.

Retry and backoff mechanisms.

SQS Dead Letter Queue.

Bounded Parent overview pagination.

These improvements have been tested locally, but performance under actual cloud loads still needs to be verified in staging.

#### Automated Testing Results

The proposal reports a completed Playwright regression run.

#### Four-Role UI Audit

The UI audit covered the following dimensions.

Desktop and mobile.

Light and Dark themes.

Vietnamese and English localization.

Reported result: 0 findings.

#### Build Verification

| Test Gate | Result | Verification Scope |
| --- | --- | --- |
| Unit & Contract Tests | 173/173 PASS | 26 test files |
| Playwright E2E | 203 PASS | 29 spec files |
| Intentional E2E Skips | 122 SKIP | 325 total test cases |
| E2E Failures | 0 FAIL | No failed tests |
| Four-Role UI Audit | 0 findings | Four role workspaces |
| Demo Build | PASS | 141 modules |
| AWS Build | PASS | 139 modules |
| SAM Validation | PASS | sam validate --lint |
| SAM Build | PASS | 2 Lambda functions |
| Backend Syntax | PASS | 25 JavaScript files |

| Role | Audited Routes |
| --- | --- |
| Student | 17 |
| Teacher | 9 |
| Parent | 8 |
| Admin | 11 |
| Total | 45 |

#### Deployment Objective

The next phase aims to deploy PlavSky into an isolated AWS non-production environment for integration testing and operational evaluation.

This environment will not be treated as production and will not use real end-user data.

The proposal uses a two-pass deployment approach.

Staging will only be marked as verified after the following checks pass.

HTTPS access through CloudFront.

SPA deep links work correctly.

Browser refresh does not return unexpected 404 errors.

Three DynamoDB GSIs reach ACTIVE.

Database read/write operations work as expected.

Admin query paths use the intended indexes.

Notification outbox processing succeeds.

CloudWatch logs and alarms are observable.

Default demo mode remains functional.

npm run build succeeds.

npm run build:aws succeeds.

Unit and contract tests pass.

Playwright E2E regression passes.

Four-role UI behavior remains consistent.

#### Staging acceptance

Evaluate frontend navigation, API responses, database operations, notification delivery and monitoring in the deployed test environment. Record evidence before assigning STAGING VERIFIED.

### 5. Timeline & Milestones

#### Proposed Implementation Phases

Exact dates will be determined after AWS environment provisioning.

| Phase | Activities | Deliverables |
| --- | --- | --- |
| 1 | Prepare AWS staging environment | Accessible staging environment |
| 2 | SAM infrastructure deployment | CloudFormation stack |
| 3 | Frontend, Cognito and API integration | Working cloud application |
| 4 | DynamoDB and notification verification | Database and messaging test evidence |
| 5 | Security and regression testing | Verification report |
| 6 | Documentation and handover | Deployment and operational guide |

#### Project Deliverables

| Deliverable | Description |
| --- | --- |
| PlavSky Application | Four-role learning platform |
| AWS SAM Template | Infrastructure definitions |
| Backend Services | Serverless application logic |
| Mejin Integration | AI Tutor backend and security controls |
| Automated Test Suite | Unit, contract and E2E tests |
| Deployment Guide | AWS staging deployment instructions |
| Verification Report | Local and staging test evidence |
| Rollback Guide | Recovery and rollback procedures |

### 6. Budget Estimation

#### Budget Estimate

The AWS Pricing Calculator export dated **30 December 2026** estimates PlavSky infrastructure at **USD 14.37 per month**, with **USD 0.00 upfront** and **USD 172.44 for 12 months**. The 12-month figure assumes the same monthly usage throughout the year.

The estimate uses Asia Pacific (Sydney), consistent with the region shown in the project screenshots.

[Download the AWS Pricing Calculator export](../images/2-Proposal/estimation.pdf)

#### Estimate Screenshots

![AWS estimate, page 1](../images/2-Proposal/estimation-page-1.png)

*Figure 6.1 – AWS cost summary and service details, page 1.*

![AWS estimate, page 2](../images/2-Proposal/estimation-page-2.png)

*Figure 6.2 – SQS, EventBridge and estimate notes, page 2.*

#### Infrastructure Costs

| Service | Description and usage assumptions from the estimate | USD/month |
| --- | --- | ---: |
| Amazon S3 | Stores frontend files and assets. The estimate includes 2 GB of S3 Standard storage, 500 PUT/COPY/POST/LIST requests and 500 GET/other requests. S3 Select scans and returns 2 GB each. Inbound and outbound transfer are each 2 GB. | 0.24 |
| Amazon CloudWatch | Monitors Lambda and API Gateway logs and errors. The estimate includes 20 metrics, 1 GB of standard log ingestion, 70 mobile OpenTelemetry events/spans or spans per visit, and a sampling rate of 1. Other listed log ingestion and delivery volumes are 0 GB. | 6.67 |
| Amazon API Gateway | Handles requests for coding lessons, quizzes and learning progress. The estimate includes 0.1 million HTTP API requests per month with an average request size of 34 KB. No cache is selected. | 0.13 |
| AWS Lambda | Processes quiz submissions, calculates scores and tracks learning progress. The estimate lists 100,000 buffered invocations per month on x86 with 512 MB of ephemeral storage. The export does not show all execution-duration and memory assumptions. | 0.00 |
| Amazon DynamoDB | Stores quizzes, accounts, questions, results and progress. The estimate uses Standard tables, 1 KB average items and 3.5 GB of table storage. It also lists 20,000 Streams GetRecords requests, 10 GB of on-demand backups, 5 GB of point-in-time recovery storage, 10 GB restored, 2 GB full export, 2 GB incremental export and 1 GB import. | 5.73 |
| Amazon CloudFront | Delivers the learning website content. The estimate includes 100,000 HTTPS requests, 10 GB transferred to the internet and 1 GB transferred to the origin. | 1.38 |
| Amazon Cognito | Supports registration and sign-in. The estimate lists 100 monthly active users and 100 token requests. Advanced security features are disabled in the export. | 0.22 |
| Amazon SQS | Queues notification messages for asynchronous processing. The export lists a standard queue; the request quantity is not visible in the PDF. | 0.00 |
| Amazon EventBridge | Schedules periodic triggers for notification processing. The export lists a 1 KB payload; the number of invocations is not visible. | 0.00 |
| **Total** | **Estimated monthly cost** | **14.37** |

The amounts above are the values displayed in the PDF. A displayed USD 0.00 may reflect rounding or applicable allowances. The PDF does not provide every billing input. Actual charges depend on usage, region, applicable pricing terms and taxes. Additional AI, messaging or other services are outside this estimate unless separately included.

#### Budget Alerts

The proposal lists USD 5, 10 and 20 as initial alert thresholds. These thresholds do not cap spending. Review the thresholds against the revised regional estimate and actual usage.

### 7. Risk Assessment

| Risk | Severity | Proposed response |
| --- | --- | --- |
| AWS account provisioning unavailable | High | Maintain the local demo and request an approved staging environment. |
| Real workload performance unverified | Medium | Evaluate controlled workloads in staging. |
| AI service cost exposure | Medium | Monitor usage and budget. |
| Notification processing failures | Low | Monitor processing status and failed messages. |
| Configuration mismatch | Medium | Compare builds and functional results across environments. |

#### Contingency planning

If staging is unavailable, continue with the local demo. Pause a failed release and assess recovery from a previously verified version.

### 8. Expected Outcomes

#### Expected Outcomes

After completing the proposed AWS Staging phase, PlavSky is expected to achieve:

A deployed and accessible AWS staging environment.

Verified frontend hosting through S3 and CloudFront.

Verified Cognito authentication and API authorization.

Verified API Gateway and Lambda integration.

Verified DynamoDB indexes and database operations.

Verified notification outbox, SQS and DLQ behavior.

Operational monitoring through CloudWatch.

Documented deployment, cost management and rollback procedures.

The team requests support with architecture review, staging provisioning, deployment oversight and final technical evaluation.

PlavSky has completed a substantial phase of local development and engineering verification. The project now includes four role-based workspaces, a hardened backend, AI security controls, asynchronous notification processing, and AWS infrastructure definitions using SAM.

The results of 173/173 unit tests, 203/203 E2E passes, zero UI audit findings, and successful AWS build and infrastructure validation provide concrete evidence of the current implementation status.

However, live AWS integration remains pending until an isolated staging environment is provisioned.

The proposed next step is therefore to prioritize real AWS service integration, security validation, operational testing, and deployment verification before considering production release.

The project respectfully requests technical review and support for AWS Staging provisioning to proceed with the next engineering validation phase.

