---
title: "Architecture and data flow"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### AUREL architecture diagram
The diagram shows AUREL as it runs in Singapore (ap-southeast-1): the Next.js site and BFF on Amplify Hosting, API Gateway, Lambda, DynamoDB, S3 media, SES, Cognito and CloudWatch, plus the deployment path from CodeCommit through Amplify Build and CloudFormation/SAM. The numbers 1 to 7 follow the main flow.

<a href="/fcj-workshop-sieg/images/5-Workshop/5.3-Architecture/architecture-en.png" target="_blank"><img src="/fcj-workshop-sieg/images/5-Workshop/5.3-Architecture/architecture-en.png" alt="AUREL website architecture on AWS" style="max-width:100%; width:900px;"></a>

**Visitor flow**
1. The browser loads pages, scripts, images and fonts from Amplify Hosting over HTTPS.
2. GET /menu goes straight to API Gateway; Lambda queries the menu partition and returns the dishes that are available.
3. POST /reservations is validated for schema, consent, a honeypot field, IP and email limits, and the Vietnam date and time.
4. DynamoDB saves the request and increases the seat counter in one transaction (maximum 24 seats per slot). Sending the same UUID again returns the stored request without adding seats.
5. After a new request is saved, Lambda tries to send an acknowledgement email through SES. If the email fails, the request is still stored. SES is in the sandbox, so only verified addresses or the mailbox simulator receive mail.
6. POST /contact stores the message. Visitor data cannot be read through the public API.

**Admin and media flow**
- The browser sends the sign-in to the Next.js BFF, which authenticates with Cognito and keeps the access token in an HttpOnly, SameSite=Strict cookie (Secure when deployed). The BFF forwards it in the Authorization header. The API Gateway JWT authorizer checks signature, issuer, audience and expiry; Lambda also checks token_use=access and the admin group.
- Dish photos (JPEG, PNG or WebP, up to 2 MB) go through the BFF and API Gateway to Lambda, which stores them under menu-images/ in a private S3 bucket and saves the path in DynamoDB. When a visitor views the menu, Lambda returns a signed GET URL for the current image version.
- Arrow 7 in the diagram: Lambda writes dish images to the private S3 media bucket with its IAM execution role, and the browser reads them with a signed GET URL. A separate test page /admin/media uses signed PUT (120 s) and GET (900 s) URLs, and files under uploads/ expire after 30 days.

**DynamoDB model:** one on-demand table with encryption and point-in-time recovery.

| pk | sk | Content |
| --- | --- | --- |
| menu | dish ID | Menu items, public query |
| reservations | UUID | Reservation data and status, admin only |
| contacts | UUID | Messages, admin only |
| slots | date#time | Seat counter with conditional update |
| limits | hash + time bucket | Request counters with TTL |

### Deployment flow
A Git push to the main branch of CodeCommit triggers an Amplify build that publishes the frontend and the Next.js BFF. The backend and infrastructure are updated separately with the AWS CLI, using SAM/CloudFormation templates. The Artifacts bucket holds the Lambda package and deployment files. The Media bucket serves the files uploaded from the application.

### Development option
The diagram below is a proposed upgrade, not yet deployed. It keeps the current frontend and media, and adds API protection, more reliable email delivery and better operations.

<a href="/fcj-workshop-sieg/images/5-Workshop/5.3-Architecture/proposed-architecture.png" target="_blank"><img src="/fcj-workshop-sieg/images/5-Workshop/5.3-Architecture/proposed-architecture.png" alt="Proposed upgrade architecture for AUREL (labels in Vietnamese)" style="max-width:100%; width:900px;"></a>

- **API protection:** move from the HTTP API to a Regional REST API with AWS WAF (managed rules and rate-based rules); Cognito with MFA, scopes and the admin group.
- **More reliable email:** DynamoDB writes an outbox record in the same transaction as the reservation; DynamoDB Streams triggers a Publisher Lambda that sends outbox events to SQS; an Email worker Lambda processes them idempotently and sends through SES; messages that exceed the retry limit go to a dead-letter queue. SES production access is needed.
- **Operations:** CloudWatch dashboard and alarms (5xx, duration, queue age, dead-letter queue) notify operators through SNS to a verified email address.
- **Deployment access and audit:** IAM Identity Center with MFA and temporary roles instead of everyday root use; a CloudTrail trail; CodeCommit, Amplify and SAM stay as they are.
- **Design limits:** delivery is at-least-once, so duplicate sending must be prevented; there is no multi-Region disaster recovery.
