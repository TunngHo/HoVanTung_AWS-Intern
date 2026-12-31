---
title: "Frontend delivery with S3 and CloudFront"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---



In the reference hosting architecture, Amazon S3 stores built frontend files and Amazon CloudFront distributes content to browsers. This hosting design should be checked against the actual PlavSky deployment.

## Build the frontend

1. Open a terminal in the PlavSky directory.
2. Run the build command.

```powershell
npm run build
```

3. Inspect the `dist/` folder and its output files.
4. Preview the build locally with `npm run preview`.

## Reference hosting architecture

{{< static-image src="images/5-Workshop/5.3-frontend/alo.png" alt="PlavSky hosting architecture" >}}

*Figure 5.7.1. Proposed frontend hosting architecture.*

## Frontend deployment flow

{{< static-image src="images/5-Workshop/5.7-hosting/developer.png" alt="Developer deployment flow" >}}

*Figure 5.7.2. Proposed frontend deployment flow.*

A developer updates the source code in Git. In the proposed workflow, a pipeline builds the frontend, publishes the output files to S3 and updates content delivery through CloudFront. The team then checks that the website serves the new version. The project documentation has not confirmed that this pipeline is running on AWS.

## Browser content delivery flow

{{< static-image src="images/5-Workshop/5.7-hosting/browser.png" alt="Browser request flow" >}}

*Figure 5.7.3. Browser content delivery flow.*

When a browser opens PlavSky, DNS resolves the domain so the browser can connect to CloudFront. On a cache hit, CloudFront returns the cached content from the edge. On a cache miss, it retrieves files from the S3 origin, caches them when appropriate and returns them to the browser. Route 53 is shown as an example DNS service for a corresponding custom domain.

This flow describes frontend file delivery. Application data requests use the API described in section 5.4.

## Expected result

The build produces HTML, JavaScript and CSS files. With the corresponding hosting environment, users can open the web address and access PlavSky pages.

