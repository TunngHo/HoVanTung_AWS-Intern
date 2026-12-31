---
title: "Notifications with SQS and EventBridge"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---



The PlavSky documentation describes asynchronous notifications for activities such as publishing an assignment. Amazon SQS supports a work queue. Amazon EventBridge supports event routing in the architecture design.


## Reference flow

1. A teacher publishes an assignment to a classroom.
2. The backend records notification work.
3. A notification processor distributes information to the relevant students.
4. Students open the application to view notifications.
{{< static-image src="images/5-Workshop/5.8-notifications/noti.drawio.png" alt="PlavSky assignment notification flow" >}}

*Figure 5.8.1. PlavSky assignment notification processing flow.*

The diagram follows an assignment notification from publication to display. A teacher publishes an assignment in the frontend, which sends a request to the backend. The backend Lambda records the assignment and an outbox record in DynamoDB.

In the reference design, EventBridge schedules outbox processing and SQS holds messages for the notification worker. The worker processes each message and saves notifications for the relevant students in DynamoDB. When a student opens notifications, the frontend requests them from the backend and displays the returned results.

The scheduled trigger represents a planned processing step. It does not mean that DynamoDB directly invokes EventBridge. The live event flow remains subject to AWS Staging verification.

The source code includes `backend/src/notificationOutboxWorker.js` for outbox processing. The specific connections between event services should be checked against the deployed environment.

{{< static-image src="images/5-Workshop/5.8-notifications/noticode.jpg" alt="PlavSky assignment notification flow" >}}

*Figure 5.8.2. Source code assignment notification processing.*

## Exercise

In an environment with working notifications, publish a trial assignment, switch to a student in the classroom and open the notification list. Record the message and when it appears.

## Expected result

The assignment notification appears for the relevant student. In demo mode, the result reflects the demo data mechanism.

