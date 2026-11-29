---
title: "Testing, validation and operations"
date: 2026-11-26
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### Test results

- **Local:** 30 automated tests, TypeScript check and builds pass; the smoke suite on a local build passes 41 HTTP checks (reservation, resubmission, admin authorization, image upload). The DynamoDB transaction is tested with a mock.
- **Backend on AWS:** 14 checks pass, covering Cognito access token, rejection of an ID token, saving and reading reservations, status change, idempotency, real S3 PUT/GET and contact messages.
- **Release checks:** the public and admin APIs both return 100 dishes, the 7 pages return HTTP 200, and images match byte for byte. These are HTTP checks, not browser automation.

Negative requests that anyone can repeat (expected results in brackets):
```sh
curl -i "$API_URL/admin/reservations"                              # 401
curl -i -X POST "$API_URL/reservations" -H 'Content-Type: application/json' --data '{}'         # 400
curl -i -X POST "$API_URL/reservations" -H 'Content-Type: application/json' --data '{bad-json'  # 400
```
Not done yet: a real concurrency test on DynamoDB, a load test (target p95 under 2 s at 5 requests/s for 5 minutes) and a point-in-time-recovery drill. They are planned, not claimed as passed.

### Monitoring setup
On 03/11/2026 an aurel-observability stack was added with a dashboard, four alarms and its own log group. The access log of the API stage is switched on by a script. That setting is not part of the original backend template, so it must be applied again whenever the stage is changed.

<a href="/fcj-workshop-sieg/images/5-Workshop/5.5-validation/monitoring.png" target="_blank"><img src="/fcj-workshop-sieg/images/5-Workshop/5.5-validation/monitoring.png" alt="Monitoring flow: API Gateway and Lambda send metrics and logs to CloudWatch" style="max-width:100%; width:900px;"></a>

API Gateway sends access metadata to CloudWatch Logs and request metrics (count, 4xx, 5xx, latency) to CloudWatch Metrics. Lambda sends invocations, errors and throttles. The metrics feed a dashboard and four alarms.

### Reproduce the setup
Put the template and the script in one folder. API_ID is the API name part of ApiUrl, and FUNCTION_NAME comes from the Lambda function of the lab stack.
```sh
aws cloudformation deploy --stack-name aurel-observability \
  --template-file observability.json \
  --parameter-overrides ApiId=YOUR_API_ID FunctionName=YOUR_FUNCTION_NAME
python3 configure-api-logs.py --api-id YOUR_API_ID
aws cloudwatch describe-alarms --alarm-name-prefix aurel-observability-
aws logs tail /aurel/aurel-observability/http-api --since 10m
aws logs tail /aws/lambda/aurel-backend-api --since 10m
```

### Logs
- The API access log keeps only requestId, requestTime, routeKey, status, responseLength and integrationLatency, with 14-day retention. It does not record cookies, the Authorization header or request bodies.
- Lambda keeps its own log group. requestTime is the value given by API Gateway, so compare it with the event time in CloudWatch.
- A real check of the log showed GET /menu returning 200, an admin route without a token returning 401, and two invalid reservation bodies returning 400. The saved sample has IDs removed and no customer content.
- FilterLogEvents may not show new events immediately even when the stream already has data; use GetLogEvents to confirm.

### Metrics and alarms
| Alarm | Metric and statistic | Condition | How to handle |
| --- | --- | --- | --- |
| LambdaErrors | Lambda Errors, Sum | 1 or more in 5 minutes | Look for timeouts or runtime failures in the Lambda log |
| LambdaThrottles | Lambda Throttles, Sum | 1 or more in 5 minutes | Compare with concurrency and quota, reduce bursts |
| Api5xx | API Gateway 5xx, Sum | 1 or more in 5 minutes | Match the requestId in the API and Lambda logs |
| ApiLatency | API Gateway Latency, Average | 2000 ms or more in 2 consecutive 5-minute windows | Check cold start, DynamoDB, SES and load |

- Missing data is treated as not breaching, so a system with no traffic can still show OK. This does not prove availability.
- The alarm uses the average, which is not the p95 target.
- A handler that returns a JSON 500 may not increase Lambda Errors; the API 5xx alarm adds visibility for errors the handler already caught.
- In the test, 4xx included requests without a token or with a wrong body that were sent on purpose, so they are not customer incidents.

### Alert limits
A SetAlarmState test moved Api5xx to ALARM and back to OK to confirm that the state path works. This is a simulation: the threshold has not been tested with a real 5xx incident, and there is no evidence that a notification was delivered. AlarmActions and OKActions are still empty and there is no SNS subscription, so the alarms evaluate in CloudWatch but do not send email. To alert outside the Console, add an SNS topic and subscription after the email owner agrees, confirm the AWS email, and test delivery. Creating an alarm alone is not an email alert.

### Runbook
1. Identify the alarm, the time window and the traffic; separate 4xx caused by wrong input from system 5xx.
2. Find the requestId in the access log, then compare the time with the Lambda log, Duration and Throttles.
3. If a new deployment caused the error, match the commit and job and push a stable commit through the pipeline; do not delete the database to retry.
4. If SES fails, check the sandbox, the identity and the quota; the request stays in the admin, so do not create a new UUID just to resend the email.
5. After the fix, repeat a valid and an invalid request, check the metric and the alarm state, and record the cause and the preventive action.

[HTTP API metrics](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-metrics.html) · [HTTP API access logs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-logging.html) · [SetAlarmState](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_SetAlarmState.html)
