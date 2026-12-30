---
title: "Testing and wrap-up"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---



# 5.9. Testing and wrap-up

This section summarizes how to check the PlavSky workflows covered in the workshop. Start with functional tests in demo mode, then compare the AWS flow when a deployed environment is available.

## Functional testing

| Step | Action | Expected result |
|---|---|---|
| 1 | Student opens a lesson and completes a quiz. | Quiz results and progress appear. |
| 2 | Teacher creates a classroom and publishes an assignment. | The assignment appears for the selected class. |
| 3 | A Student in the class submits work. | The submission is recorded. |
| 4 | Teacher reviews and grades the submission. | The grading result is updated. |
| 5 | A connected Parent opens progress. | The student's information appears. |

## Run local tests

Open a terminal in the PlavSky folder containing `package.json`. After installing dependencies, run representative functional tests.

```powershell
npx vitest run tests/unit/student-learning-workflow.test.js tests/unit/grading-progress.test.js
npm run test:e2e -- tests/student-flows.spec.ts
```

Vitest checks learning and progress behavior at the unit level. Playwright checks user workflows in the browser. Record actual results and any failures.

## Compare the AWS architecture

In a deployed AWS environment, follow a trial submission through the components discussed in the workshop.

- React sends requests to API Gateway and Lambda processes business logic.
- DynamoDB stores the related submission record.
- Cognito provides the sign-in experience.
- S3 and CloudFront deliver the frontend in the hosting design.
- SQS and EventBridge support the notification flow in the design.
- AWS SAM describes infrastructure in `backend/template.yaml`.

Local tests do not establish that AWS services are running in the deployed environment.

## Summary

The workshop covered the React interface, serverless backend, storage, accounts, hosting, notifications and AWS SAM. Include the results of tests actually run and identify the environment in the report.
