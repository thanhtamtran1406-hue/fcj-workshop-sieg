---
title: "Clean-up"
date: 2026-11-26
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

### Principles and inventory
This guide is for your own lab account. Do not run it on the demo that is in use unless you have decided to stop the service. Deleting a stack does not remove everything: the DynamoDB table, the media and artifacts buckets and the CodeCommit repository use the Retain policy.

Before deleting, export the physical resources of each stack and write down who owns them. Back up the data you need to a private place and check that the copy can be read. There has been no real restore drill, so no recovery time or recovery point is claimed.
```sh
aws cloudformation list-stack-resources --stack-name aurel-backend
aws cloudformation list-stack-resources --stack-name aurel-frontend
aws cloudformation list-stack-resources --stack-name aurel-artifacts
aws cloudformation list-stack-resources --stack-name aurel-observability
```

### Clean-up sequence
1. Stop new pipelines and builds, and note the Amplify AppId and the resource IDs before deleting anything.
2. If you created a separate report branch stack, save the report source and build, then delete only that stack and its source branch. Do not delete a shared Amplify app or the main branch of the restaurant. Check any empty buckets left from earlier CloudFront tests by stack.
3. Delete the frontend stack and wait for DELETE_COMPLETE. CodeCommit has the Retain policy and still needs its own step.
4. Delete the backend stack and wait for it to finish. Cognito users, the SES identity and the log group owned by the stack are removed; the table and the media bucket remain.
5. Delete the observability stack to remove the alarms, the dashboard and the API access log. Do this only if the logs are no longer needed for an investigation.
6. For each Retain bucket, check versioning, all versions, delete markers and multipart uploads. After the backup, empty the bucket and delete it. A plain recursive remove does not delete every version of a versioned bucket.
7. Delete only the DynamoDB table and the repository that appear in your inventory. Check any manual backup or export you still keep and the cost it causes.
8. Empty the artifacts bucket, then delete the artifacts stack; deal with the Retain bucket if the stack no longer manages it.
9. Check Amplify logs outside the stacks, any SNS subscription or Budget you added later, and resources outside the main Region. Never touch resources of other projects.

### Sample delete commands
Run these only after you decided to end the lab and made a backup.
```sh
aws cloudformation delete-stack --stack-name aurel-frontend
aws cloudformation wait stack-delete-complete --stack-name aurel-frontend
aws cloudformation delete-stack --stack-name aurel-backend
aws cloudformation wait stack-delete-complete --stack-name aurel-backend
aws cloudformation delete-stack --stack-name aurel-observability
aws cloudformation wait stack-delete-complete --stack-name aurel-observability
```

### Notes
- Do not automate the Retain steps with wildcards, because they can delete data outside the scope.
- Compare with the real state and check Billing after the data updates. Closing the browser does not stop charges.
- This report does not claim that the infrastructure serving the demo has been cleaned up.

[Retain in CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html) · [Empty an S3 bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html)
