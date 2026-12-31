---
title: "Frontend with React and Vite"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 5.3.  </b> "
---



The PlavSky frontend is a single-page application built with React, React Router and Vite. Pages cover learning paths, practice, quizzes, classrooms, assignments and role-specific workspaces.

## Main folders

`src/pages/` contains feature pages. The example below shows the Assignments interface, where students can view work from their classes.

{{< static-image src="images/5-Workshop/5.3-frontend/pagee.jpg" alt="PlavSky Assignments interface" >}}


- `src/components/` contains reusable interface components. The example below shows reusable AI chatbot manytime:

{{< static-image src="images/5-Workshop/5.3-frontend/compo.jpg" alt="PlavSky Mejin interface" >}}

- `src/context/` manages shared state.

{{< static-image src="images/5-Workshop/5.3-frontend/contextt.jpg" alt="PlavSky Mejin interface" >}}

- `src/repositories/` and `src/services/` support data and API interactions.

{{< static-image src="images/5-Workshop/5.3-frontend/apii.jpg" alt="PlavSky Mejin interface" >}}

- `src/App.jsx` defines application routes. The below show the route interface:

{{< static-image src="images/5-Workshop/5.3-frontend/Apppp.jpg" alt="PlavSky App interface" >}}


## Run the interface

1. Open a terminal in the PlavSky folder containing `package.json`.
2. Install dependencies and start Vite.

```powershell
npm install
npm run dev
```

3. Open the Local address shown by Vite.
4. In demo mode, visit Learning Paths, Practice and Quizzes.

## Expected result

The corresponding pages appear. Demo mode stores data in the browser. In AWS mode, the application exchanges data with the deployed backend.

