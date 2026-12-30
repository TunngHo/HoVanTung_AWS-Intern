---
title: "Blog 3"
date: 2026-12-25
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---

# How Amazon S3 and Amazon CloudFront Work Together to Deliver a Secure Static Website

## 1. Introduction

When building a website, developers need to consider more than just the frontend interface. Other important factors include where website files are stored, how users access the website, how content is efficiently delivered, and how the website is protected against unauthorized access.

Amazon Web Services (AWS) provides various cloud computing services that help developers address these requirements. Among them, two important services are Amazon Simple Storage Service (Amazon S3) and Amazon CloudFront.

Amazon S3 provides Object Storage, while Amazon CloudFront acts as a Content Delivery Network (CDN), distributing content to users through a global network of delivery locations.

By combining these two services, developers can build a secure, scalable, and efficient static website hosting solution without managing traditional web servers.

In this article, we will explore what Amazon S3 and Amazon CloudFront are, how these services communicate, and how they work together to deploy a secure static website.

## 2. What Is Amazon S3?

Amazon Simple Storage Service (Amazon S3) is an object storage service provided by AWS. It allows users to store and retrieve various types of data, including documents, images, videos, application files, and website resources.

For website deployment, Amazon S3 can be used to store static files such as:

- **HTML:** Defines the structure of a website.
- **CSS:** Controls the website's appearance and layout.
- **JavaScript:** Provides interactive functionality.
- **Images and icons:** Display visual content.
- **Other static resources:** Fonts, videos, and downloadable files.

For example, when developers build a frontend application, the build process generates the files required for deployment to an S3 Bucket.

An S3 Bucket acts as a container for storing these data objects. Developers can organize files, configure access permissions, and manage website resources through the AWS Management Console, AWS CLI, or other AWS tools.

### Why Use Amazon S3?

- Provides scalable storage capacity.
- Offers high data durability.
- Integrates easily with other AWS services.
- Eliminates the need to maintain traditional storage servers.

However, storing a website on S3 alone does not automatically provide all the security and content delivery capabilities required for a production website. This is where Amazon CloudFront becomes important.

## 3. What Is Amazon CloudFront?

Amazon CloudFront is a Content Delivery Network (CDN) service provided by AWS.

A CDN distributes website content through a network of delivery locations across different geographical regions. As a result, users can receive content from a location closer to them.

CloudFront uses a global network of Edge Locations to cache and deliver content, including HTML, images, CSS, JavaScript, and videos.

### How Does CloudFront Work?

CloudFront primarily uses caching to improve content delivery performance.

There are two important concepts:

**1. Cache Hit**

A Cache Hit occurs when the requested content is already available and valid in CloudFront's cache.

Instead of retrieving the file again from the S3 Bucket, CloudFront delivers the cached content directly to the user.

**2. Cache Miss**

A Cache Miss occurs when the requested content is not available in the cache or the cached content is no longer valid.

In this case, CloudFront retrieves the requested object from its configured Origin, such as an Amazon S3 Bucket. CloudFront can then cache the content for subsequent requests.

### Benefits of Amazon CloudFront

- Reduces content delivery latency.
- Reduces the number of requests sent directly to the Origin.
- Improves website performance through caching.
- Supports HTTPS connections with users.
- Integrates with other AWS security services.

CloudFront improves website performance while reducing the load on the S3 Origin.

## 4. How Do Amazon S3 and CloudFront Work Together?

Amazon S3 and CloudFront perform different but complementary roles.

Amazon S3 is responsible for storing website files, while CloudFront delivers those files to users.

### Architecture Overview

```text
          User / Web Browser
                  |
             HTTPS Request
                  |
                  v
           Amazon CloudFront
              (CDN / Cache)
                  |
              Cache Miss
                  |
                  v
         Origin Access Control
                 (OAC)
                  |
       Authenticated Request
                  |
                  v
             Amazon S3 Bucket
             (Website Files)
```

### Request Processing Workflow

**Step 1: The User Accesses the Website**

The user enters the website address in a web browser.

The request is directed to the CloudFront Distribution associated with the website.

**Step 2: CloudFront Receives the Request**

CloudFront receives the request and checks whether the requested content is already available in its cache.

**Step 3: CloudFront Checks the Cache**

Two scenarios may occur:

- If the requested file is available and valid in the cache, CloudFront delivers it directly to the user (Cache Hit).
- If the file is not available in the cache, CloudFront retrieves it from the S3 Origin (Cache Miss).

**Step 4: CloudFront Retrieves Content from S3**

When a Cache Miss occurs, CloudFront sends an authenticated request to the S3 Bucket through Origin Access Control.

S3 checks the permissions configured in the Bucket Policy before allowing access to the requested object.

**Step 5: S3 Returns the Requested Files**

After access is authorized, S3 returns the requested website files to CloudFront.

**Step 6: CloudFront Delivers the Content**

CloudFront can cache the retrieved content and deliver it to the user's browser.

When subsequent users request the same content from an Edge Location and the cached object is still valid, CloudFront can deliver the content directly without retrieving it from S3 again.

This process reduces latency and the number of requests sent to the Origin.

## 5. Understanding Origin Access Control (OAC)

Security is one of the most important considerations when deploying websites on cloud platforms.

If an S3 Bucket is configured to allow unrestricted public access, users may access its objects directly through S3 URLs.

To improve security, AWS provides a CloudFront feature called Origin Access Control (OAC).

OAC allows CloudFront to send authenticated requests to an S3 Bucket Origin.

Instead of allowing users to access the S3 Bucket directly, developers can configure the Bucket to accept requests only from a designated CloudFront Distribution.

### How Does OAC Improve Security?

- Keeps the S3 Bucket private.
- Allows the CloudFront Distribution to access the required website files.
- Restricts direct public access to the S3 Origin.
- Supports authenticated and signed requests between CloudFront and S3.

To establish a typical secure architecture, developers should:

1. Keep S3 Block Public Access enabled.
2. Configure Origin Access Control for the CloudFront Distribution.
3. Configure the S3 Bucket Policy to allow the CloudFront Service Principal to read the required objects.
4. Restrict access to the designated CloudFront Distribution.
5. Configure HTTPS for connections from users.

When OAC is configured with the Always Sign Requests option, communication between CloudFront and the S3 Bucket uses HTTPS.

**Important technical note:**

OAC is supported when using a regular S3 Bucket Origin (S3 REST API endpoint). It is not supported when the S3 Origin is configured as an S3 Static Website Endpoint.

Therefore, when designing a private S3 Origin protected by OAC, developers should select a regular S3 Bucket Origin instead of an S3 Website Endpoint.

This is an important distinction when choosing an appropriate website hosting architecture.

## 6. Website Deployment Process

After understanding how S3 and CloudFront work together, the next step is to explore how developers deploy a website using this architecture.

A typical deployment process includes the following steps:

**Step 1: Develop the Website**

Developers build a frontend application using technologies such as HTML, CSS, JavaScript, React, or Vue.js.

**Step 2: Build the Application**

The application is built into production-ready files. These files contain the resources required for the website to display and operate correctly.

**Step 3: Upload Files to Amazon S3**

Developers upload the generated build files to an S3 Bucket.

**Step 4: Configure Amazon CloudFront**

A CloudFront Distribution is created with the S3 Bucket configured as its Origin.

Origin Access Control is attached to the Origin to control access to the S3 Bucket.

**Step 5: Access the Website**

Users access the website through the CloudFront Distribution using HTTPS.

**Step 6: Update the Website**

When developers release a new version, the updated files are uploaded to S3.

If CloudFront still has the previous version stored in its cache, developers may need to perform Cache Invalidation for the relevant objects or use versioned filenames to ensure users receive the updated content.

This deployment approach allows developers to update website content without managing traditional web servers.

## 7. Advantages and Limitations

### Advantages

**1. Improved Performance**

CloudFront stores website content at Edge Locations, allowing users to receive content with lower latency.

**2. Enhanced Security**

OAC allows developers to keep the S3 Bucket private while providing website access through CloudFront.

**3. Scalability**

S3 provides scalable object storage, while CloudFront distributes content through a global network.

**4. Simplified Infrastructure Management**

Developers do not need to maintain traditional web servers solely for delivering static files.

**5. Integration with Other AWS Services**

Both services can integrate with other AWS services to support monitoring, security, automation, and deployment workflows.

### Limitations

Despite its advantages, this architecture still has several limitations:

- It is primarily designed to serve static website content.
- The architecture itself cannot execute server-side application code.
- Dynamic functionality requiring backend processing needs additional services such as AWS Lambda and Amazon API Gateway.
- CloudFront caching configurations must be managed carefully to avoid delivering outdated content.
- AWS charges are based on storage capacity, request volume, data transfer, and other resources depending on the services and configurations used.

For applications that require user authentication, database operations, or real-time processing, additional backend components must be introduced.

## 8. Conclusion

Amazon S3 and Amazon CloudFront are two important AWS services that can work together to provide a secure and efficient static website hosting solution.

S3 is responsible for storing website files, while CloudFront distributes those files to users through a content delivery network.

By combining caching, HTTPS, and Origin Access Control, developers can improve website performance while protecting the S3 Origin from direct public access.

Understanding how these two services communicate is an important step for developers who want to work with AWS Cloud architecture and modern website deployment workflows.

As cloud computing continues to evolve, knowing how to combine AWS services effectively will help developers build applications that are more scalable, secure, and reliable.

## References

1. AWS Documentation – Get Started with a Secure Static Website  
   https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/getting-started-secure-static-website-cloudformation-template.html

2. AWS Documentation – Restrict Access to an Amazon S3 Origin  
   https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html

3. AWS Documentation – Caching and Availability  
   https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/ConfiguringCaching.html

4. AWS Documentation – Require HTTPS for Communication with an S3 Origin  
   https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-https-cloudfront-to-s3-origin.html

5. AWS Documentation – Add, Remove, or Replace Content in CloudFront  
   https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/AddRemoveReplaceObjects.html

Blog Link:https://www.facebook.com/groups/660548818043427/user/100034406808567/
![alt text](943701885_1929499741540234_222610715575587650_n.jpg) ![alt text](943670173_1929499761540232_4663777435564576049_n.jpg) ![alt text](982030076_1929499791540229_8935264972523891037_n.jpg)