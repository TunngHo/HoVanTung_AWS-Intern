---
title: "User accounts with Cognito"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---



Amazon Cognito provides the sign-in experience in PlavSky AWS mode. After sign-in, the application loads the user profile to display the workspace for the Student, Teacher, Parent or Admin role.


## User experience

1. The user opens the PlavSky sign-in page.
2. In AWS mode, the application uses Cognito for sign-in.
3. The frontend loads the profile from the backend.
4. The interface displays the relevant role pages, such as learning paths or classroom management.

## Observe the workflow
In a provided test environment, sign in with an existing account. Record the role, dashboard and visible features. If another trial account is available, switch accounts to compare the two interfaces.

{{< static-image src="images/5-Workshop/5.6-cognito/cognitoo.png" alt="PlavSky user account flow" >}}
*Figure 5.6.1. PlavSky user account experience with Cognito.*

The diagram illustrates how users access their role-based workspaces in PlavSky when the application operates in AWS mode.
1. Open PlavSky — The user visits the application and opens the sign-in page.
2. Cognito — Amazon Cognito provides the sign-in experience for the user.
3. User Profile — After sign-in, PlavSky retrieves the user's profile and identifies the associated role.
4. Role Workspace — The application displays the appropriate workspace for the user.
Students can access learning paths and assignments, while Teachers can manage classrooms and assessments. Parents can view the progress of connected students, and Administrators can manage platform records.

This flow provides a consistent entry point while presenting different features according to each user's role.
## Note

Demo mode has a separate local account mechanism. Observing the Cognito flow requires a configured PlavSky AWS environment.

