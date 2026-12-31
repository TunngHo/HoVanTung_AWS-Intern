---
title: "Data storage with DynamoDB"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---



Amazon DynamoDB stores data for PlavSky AWS mode. The project documentation describes account and business records, including classrooms, members, questions, assignments and submissions.

## Learning workflow records

| Record | General contents |
|---|---|
| Account | Display information and user role. |
| Classroom | Classroom details and teacher. |
| Membership | Link between student and classroom. |
| Assignment | Content, target classroom and questions. |
| Submission | Answers, status and grading results. |

{{< static-image src="images/5-Workshop/5.5-dynamodb/learningflow.png" alt="PlavSky Learning Workflow" >}}

*Figure 5.5.1. PlavSky learning workflow records.*

The diagram illustrates the relationships between the main records used in the PlavSky learning workflow. These records support classroom management, assignment publishing, student submissions and grading.
- Account — Represents a user, such as a Student or Teacher.
- Classroom — Contains classroom information and the reference to its responsible Teacher.
- Membership — Connects a Student account to a classroom.
- Assignment — Represents an assignment published for a particular classroom.
- Submission — Stores a Student's answers, submission status and grading results for an assignment.
For example, when a Teacher creates a classroom, a Student can become a member of that classroom. The Teacher can then publish an assignment for the class. When the Student completes the assignment, PlavSky records a submission associated with that Student and assignment.

In AWS mode, DynamoDB stores the relevant application records. These relationships help the application retrieve classroom assignments, student submissions and grading results The arrows in the diagram represent logical data relationships rather than the chronological order of operations

DynamoDB uses keys to identify and retrieve records. The data model supports common queries such as classroom assignments and a student's submissions.

## Model the data

1. Choose a trial classroom and an assignment.
2. Draw the relationships between the classroom, members, assignment and submissions.
3. List the data needed when the teacher opens submissions.
4. Compare the drawing with the PlavSky technical documentation.

## Expected result

The model shows which students belong to a classroom, which assignments target it and which student owns each submission.

