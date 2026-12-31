---
title: "AWS system architecture"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---



The reference architecture separates the web interface, business processing and data storage. The browser loads the React interface and sends data requests to the API. Lambda processes requests and reads or writes DynamoDB records. The architecture consists of two main sections: Main Flow and Support Components:




{{< static-image src="images/5-Workshop/5.3-frontend/AWS-Arrchitecture2.png" alt="PlavSky AWS reference architecture" >}}

*Figure 5.2 – PlavSky AWS Serverless system architecture (reference design).*

## Components

| Component | Role |
|---|---|
| S3 and CloudFront | Store and distribute frontend files in the hosting design. |
| API Gateway | Receives HTTP requests from the application. |
| Lambda | Processes learning, classroom and assignment operations. |   
| DynamoDB | Stores account and business records. |
| Cognito | Provides sign-in in AWS mode. |
| SQS and EventBridge | Support notification and event processing in the design. |
| CloudWatch | Provides logs and operational metrics. |
| IAM | Manages roles and permissions for AWS components. |
| AWS SAM | Describes serverless infrastructure in a template and supports building and deployment. |


## AWS component screenshots

These console screenshots illustrate the resources and states visible at the time of capture.

### 01. CloudFormation stack resources

The stack resource list includes notification queues, a scheduled rule and an alarm. The visible entries show CREATE_COMPLETE.

{{< static-image src="images/5-Workshop/5.2-components/01-cloudformation.jpg" alt="CloudFormation stack resources" >}}

*Figure 5.2.1 – CloudFormation stack resources.*

### 02. Amazon EventBridge

The console displays the default event bus. This view does not show the notification schedule itself.

{{< static-image src="images/5-Workshop/5.2-components/02-eventbridge.jpg" alt="Amazon EventBridge" >}}

*Figure 5.2.2 – Amazon EventBridge.*

### 03. Amazon SQS

The list shows the notification outbox queue and its dead-letter queue. Both display zero available messages at the time of capture.

{{< static-image src="images/5-Workshop/5.2-components/03-sqs.jpg" alt="Amazon SQS" >}}

*Figure 5.2.3 – Amazon SQS.*

### 04. Amazon CloudWatch

The overview shows an SQS alarm in the OK state in the displayed time range.

{{< static-image src="images/5-Workshop/5.2-components/04-cloudwatch.jpg" alt="Amazon CloudWatch" >}}

*Figure 5.2.4 – Amazon CloudWatch.*

### 05. Amazon API Gateway

The API list shows a regional HTTP API named plavsky003.

{{< static-image src="images/5-Workshop/5.2-components/05-api-gateway.jpg" alt="Amazon API Gateway" >}}

*Figure 5.2.5 – Amazon API Gateway.*

### 06. AWS Lambda dashboard

The regional dashboard shows two event functions and charts for errors, invocations and concurrent executions.

{{< static-image src="images/5-Workshop/5.2-components/06-lambda-dashboard.jpg" alt="AWS Lambda dashboard" >}}

*Figure 5.2.6 – AWS Lambda dashboard.*

### 07. AWS Lambda functions

The list identifies the PlavSky API function and the notification outbox worker function.

{{< static-image src="images/5-Workshop/5.2-components/07-lambda-functions.jpg" alt="AWS Lambda functions" >}}

*Figure 5.2.7 – AWS Lambda functions.*

### 08. Amazon S3

The bucket list includes buckets with PlavSky frontend names and a SAM-managed bucket. The list alone does not establish which bucket serves the active site.

{{< static-image src="images/5-Workshop/5.2-components/08-s3.jpg" alt="Amazon S3" >}}

*Figure 5.2.8 – Amazon S3.*

### 09. Amazon CloudFront

The distribution list shows one enabled distribution associated with the PlavSky hosting design.

{{< static-image src="images/5-Workshop/5.2-components/09-cloudfront.jpg" alt="Amazon CloudFront" >}}

*Figure 5.2.9 – Amazon CloudFront.*

### 10. Amazon DynamoDB tables

The table list shows four active tables, including accounts and records tables with PK and SK keys.

{{< static-image src="images/5-Workshop/5.2-components/10-dynamodb-tables.jpg" alt="Amazon DynamoDB tables" >}}

*Figure 5.2.10 – Amazon DynamoDB tables.*

### 11. Amazon DynamoDB dashboard

The regional summary reports four tables and 18 indexes at the time of capture.

{{< static-image src="images/5-Workshop/5.2-components/11-dynamodb-dashboard.jpg" alt="Amazon DynamoDB dashboard" >}}

*Figure 5.2.11 – Amazon DynamoDB dashboard.*

### 12. AWS IAM console

The console displays the IAM user list. Identifying details have been obscured in this report image.

{{< static-image src="images/5-Workshop/5.2-components/12-iam.jpg" alt="AWS IAM console" >}}

*Figure 5.2.12 – AWS IAM console.*

### 13. Amazon Cognito

The PlavSkyUsers pool shows six user entries with different confirmation and account statuses. Personal identifiers have been obscured.

{{< static-image src="images/5-Workshop/5.2-components/13-cognito.jpg" alt="Amazon Cognito" >}}

*Figure 5.2.13 – Amazon Cognito.*

## Submission flow

1. A student enters answers in the interface.
2. The frontend sends the submission through API Gateway.
3. Lambda processes the submission and updates a DynamoDB record.
4. The interface displays the response. The teacher can open the submission list for review.

This is a reference architecture. Frontend delivery and event flows should be checked against the deployed AWS environment.

