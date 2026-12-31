---
title: "Backend with Lambda and API Gateway"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---



In the AWS architecture, API Gateway exposes an HTTP API to the frontend. AWS Lambda runs business logic on request. PlavSky backend code is organized under `backend/src/`, with `handler.js` as the entry point and business domains under `domains/`.

## Request flow

1. The frontend calls the API when a user views or updates data.
2. API Gateway forwards the request to Lambda.
3. Lambda dispatches it to the relevant domain, such as classrooms or assignments.
4. The domain reads or writes data and returns a response.

{{< static-image src="images/5-Workshop/5.4-backend/backendflow.png" alt="PlavSky Backend API Request Flow" >}}

*Figure 5.4.1. PlavSky backend API request flow.*

The diagram illustrates how PlavSky processes backend API requests in AWS mode. For example, when a student submits an assignment, the React frontend sends an HTTP request to Amazon API Gateway. API Gateway forwards the request to AWS Lambda, where the application processes the submission and handles the related business logic.

AWS Lambda then stores the submission data in Amazon DynamoDB. Once the operation is completed, the backend returns a response through API Gateway to the frontend. The frontend displays the result so that the student can confirm the submission status.

This serverless architecture separates the user interface, request processing, and data storage into distinct components. It allows PlavSky to handle different application operations, such as retrieving lessons, managing classrooms, submitting assignments, and displaying learning progress
## Assignment example

When a teacher publishes an assignment, the backend processes classroom and question information. When a student submits work, the backend records the submission and handles automatically graded responses. The teacher can review answers requiring manual assessment.

## Explore the code

Open `backend/src/domains/` and locate assignment-related functionality. Compare it with `AssignmentPages.jsx` in the frontend to identify user input and displayed results.

`backend/src/domains/`:
{{< static-image src="images/5-Workshop/5.3-frontend/domainn.jpg" alt="PlavSky Assignments interface" >}}

`AssignmentPages.jsx`:
{{< static-image src="images/5-Workshop/5.3-frontend/AssigmentPages.jpg" alt="PlavSky Assignments interface" >}}
## Describe infrastructure with AWS SAM

The project includes a template at `backend/template.yaml`. AWS SAM describes serverless infrastructure as code and supports the build and deployment process. When reading the template, compare the Lambda, API and data components with the diagram in section 5.2.

Open the template and `backend/src/` to distinguish infrastructure definitions from business logic. The expected result is to identify where resources are described and where application logic runs.

## Expected result

Readers can identify the interface, API entry point and business processing in the assignment workflow.

