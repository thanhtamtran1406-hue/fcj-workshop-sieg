---
title: "Cost estimate and optimization"
date: 2026-11-26
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### Assumptions and method
The estimate was prepared on 03/11/2026 for the Singapore Region, in USD per month, before VAT, credits, free tier and discounts. It is an independent model built from AWS price lists, not a bill.

Assumed load per month: 10,000 visits, 100,000 API requests and 100,000 SSR requests (SSR about 200 ms and 0.5 GB, Lambda about 200 ms and 0.25 GB), 20 GB of frontend content, 5 admin users, 1,000 emails, a 0.1 GB table, 2 GB in S3, 0.25 GB of log ingestion, 4 alarms and 1 dashboard. The SSR latency and memory figures are assumptions, not benchmarks.

The 3.2 million read units already allow for one menu request returning 100 items with strong consistency, so one HTTP request is not assumed to cost one unit. The 20,000 write units cover the limiter counters and the transaction cost, and should be replaced by measured ConsumedCapacity.

### Estimate by service
| Service | Monthly cost (USD) |
| --- | --- |
| Amplify (build, storage, transfer, SSR) | 3.91 |
| Lambda (arm64 compute and requests) | 0.09 |
| API Gateway (HTTP API requests) | 0.13 |
| DynamoDB (reads, writes, storage, point-in-time recovery) | 0.52 |
| S3 (storage and requests) | 0.06 |
| Cognito Essentials (5 users) | 0.08 |
| SES (1,000 emails) | 0.16 |
| CloudWatch (logs, 4 alarms, 1 dashboard of 3.00) | 3.58 |
| Report site on Amplify (transfer and storage) | 0.15 |
| Budget allowances (API and S3 transfer 2.00, CodeCommit 1.00, report build and SSR 0.50) | 3.50 |
| **Total** | **12.17** |
| **Budget with a 25% reserve** | **15.21** |

The service figures are rounded, so they add up to 12.18; the exact total is 12.17. The allowance lines are budget reserves, not AWS prices. The dashboard is budgeted at 3 USD even though the account may have a free quota, and the CodeCommit allowance should be replaced by the real user and storage quota of the account.

### AWS Pricing Calculator result
A workload estimate named AUREL-FCAJ-20261103 was created through the official AWS Pricing Calculator API. Its status is VALID, all 20 usage lines are VALID, the rate type is BEFORE_DISCOUNTS and the price list is dated 03/11/2026. It is a cost model: it creates no infrastructure and is not a bill.

| AWS service | AWS monthly cost (USD) |
| --- | --- |
| Amplify | 4.4194 |
| Lambda | 0.0867 |
| API Gateway | 0.1250 |
| CloudWatch | 0.5780 |
| Cognito | 0.0750 |
| DynamoDB | 0.4930 |
| S3 | 0.0590 |
| SES | 0.1600 |
| **Total of the 20 lines** | **5.9961** |

The result of about 6.00 USD covers only the 20 lines that were entered, for 8 services, so it is not the full running cost. It is lower than the 12.17 USD budget because the budget adds the dashboard allowance (3 USD), API and S3 transfer (2 USD), CodeCommit (1 USD), a report-site reserve and rounding. AWS also charges 0.1 GB of DynamoDB storage at 0 USD under the current tier, while the budget keeps a small marginal rate as a reserve.

Not included in either figure: WAF, NAT, SQS, a custom domain and DNS, paid support, DynamoDB restore or export, email attachments, large log queries, and the proposed upgrade architecture. There is no multi-Region setup or SMS MFA in the estimate.

### Optimization and control
- Serve WebP images and thumbnails and host fonts yourself, to cut delivered bytes and external dependencies.
- Avoid unnecessary builds: documentation-only changes should not be pushed to the application repository.
- Expire the uploads prefix after 30 days and keep log retention at 14 days.
- Keep DynamoDB on-demand for lab load; do not buy provisioned capacity only to fill the service list.
- Do not create NAT gateways or VPC endpoints without a private-connectivity need.
- If visits grow tenfold, do not multiply the whole total by 10: variable costs (requests, transfer) grow, while alarms and the dashboard stay roughly fixed. Measure p95, quotas and consumed capacity before extrapolating.
- AWS Budgets can notify but cannot stop spending at once, and there is no evidence yet that a Budget has been enabled.
- Tag resources and check Cost Explorer after each lab.

[Amplify pricing](https://aws.amazon.com/amplify/pricing/) · [CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/) · [SES pricing](https://aws.amazon.com/ses/pricing/)
