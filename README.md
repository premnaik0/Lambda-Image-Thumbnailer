# Serverless Image Thumbnailer — Build Log

## 1. Project Overview

This project automatically generates three resized thumbnails (small, medium, large) whenever an image is uploaded to an S3 bucket. It uses a fully serverless pipeline: S3 event notifications trigger a Python Lambda function that uses Pillow to resize images, writes processing metadata to DynamoDB, and routes failed invocations to an SQS Dead-Letter Queue. Thumbnails are served publicly and quickly through a CloudFront distribution.

### Why this project

Beyond a basic "resize on upload" demo, this build includes:

- Multiple thumbnail sizes generated per upload (not just one)
- Structured metadata tracking (success/failure, timestamps, error messages) in DynamoDB
- Proper async error handling via an SQS DLQ
- Least-privilege IAM permissions (no wildcard access)
- CDN delivery via CloudFront with Origin Access Control (no public S3 access)

---

## 2. Architecture

```
                 ┌───────────────────────┐
  Image Upload → │  S3: uploads-bucket   │
                 └───────────┬───────────┘
                              │ S3 Event Notification
                              ▼
                 ┌───────────────────────┐
                 │   Lambda: image-       │
                 │   thumbnailer          │
                 │   (Python 3.12 +       │
                 │    Pillow layer)       │
                 └─────┬──────┬──────┬───┘
                        │      │      │
          ┌─────────────┘      │      └─────────────┐
          ▼                    ▼                     ▼
 ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
 │ S3: thumbnails-   │ │ DynamoDB:        │ │ SQS: image-       │
 │ bucket            │ │ ImageMetadata    │ │ thumbnailer-dlq   │
 │ (small/medium/    │ │ table            │ │ (on failure)      │
 │  large folders)   │ └──────────────────┘ └──────────────────┘
 └─────────┬─────────┘
           │ Origin Access Control (OAC)
           ▼
 ┌──────────────────┐
 │   CloudFront      │  →  Public thumbnail delivery
 │   Distribution    │
 └──────────────────┘
```

---

## 3. AWS Services Used

| Service             | Purpose                                                                                    |
| ------------------- | ------------------------------------------------------------------------------------------ |
| **S3** (x2 buckets) | `uploads-bucket` for raw images, `thumbnails-bucket` for resized outputs                   |
| **Lambda**          | Python 3.12 function, resizes images into 3 sizes using Pillow                             |
| **Lambda Layer**    | Community-maintained Pillow layer (Klayers) — avoided local/Docker builds                  |
| **DynamoDB**        | `ImageMetadata` table tracking every processing attempt (SUCCESS/FAILED)                   |
| **SQS**             | Dead-letter queue for failed Lambda invocations                                            |
| **IAM**             | Scoped execution role — only the specific S3, DynamoDB, SQS, and CloudWatch actions needed |
| **CloudFront**      | CDN in front of the thumbnails bucket, secured with Origin Access Control                  |
| **CloudWatch Logs** | Execution logs and tracebacks for debugging                                                |

---

## 4. Build Steps

1. Created two S3 buckets (`uploads-bucket`, `thumbnails-bucket`) with Block Public Access enabled on both.
2. Created a DynamoDB table `ImageMetadata` (partition key `imageId`, on-demand capacity).
3. Created an SQS standard queue `image-thumbnailer-dlq` as the dead-letter target.
4. Created an IAM role (`image-thumbnailer-role`) with an inline policy scoped to:
   - `s3:GetObject` on the uploads bucket only
   - `s3:PutObject` on the thumbnails bucket only
   - `dynamodb:PutItem` / `UpdateItem` on the `ImageMetadata` table only
   - `sqs:SendMessage` on the DLQ only
   - CloudWatch Logs permissions for execution logging
5. Sourced a pre-built **Pillow Lambda layer** from the Klayers open-source project (`us-east-2`, Python 3.12) instead of building one locally — avoided installing Docker entirely.
6. Created the Lambda function `image-thumbnailer`, attached the execution role, the Pillow layer, set memory to 512 MB and timeout to 30 seconds, and configured the DLQ under Asynchronous invocation settings.
7. Added an S3 trigger on the uploads bucket for all `ObjectCreated` events.
8. Created a CloudFront distribution in front of the thumbnails bucket using the newer 5-step console wizard (Get started → Specify origin → Enable security → Get TLS certificate → Review and create), with an Origin Access Control securing the bucket.
9. Uploaded test images and validated the full pipeline end-to-end.

_(Full click-by-click console instructions were documented separately during the build.)_

---

## 5. Issues Encountered & Fixes

This section is the most valuable part of the log — real console-based serverless builds rarely go perfectly the first time.

### Issue 1 — `sqs:SendMessage` permission denied when configuring the DLQ

**Symptom:** Attaching the SQS queue as the Lambda's dead-letter destination failed with _"The provided execution role does not have permissions to call SendMessage on SQS."_

**Root cause:** The inline IAM policy either had a placeholder `YOUR_ACCOUNT_ID` left unreplaced, or the queue ARN didn't exactly match the region/account/queue name.

**Fix:** Re-verified the exact queue ARN from the SQS console, corrected the `Resource` field in the inline policy to match it exactly, saved the policy, and re-attempted the DLQ configuration successfully.

### Issue 2 — All test uploads resulted in `status: FAILED` in DynamoDB

![DynamoDB showing 3 FAILED items](screenshots/01-dynamodb-failed-items.png)

Opening one of the failed items showed the exact error:

![Error detail: NoSuchBucket on PutObject](screenshots/02-error-detail-nosuchbucket.png)

**Symptom:** `errorMessage: An error occurred (NoSuchBucket) when calling the PutObject operation: The specified bucket does not exist`

**Diagnosis:** Cross-checked against the Lambda's environment variable and the actual bucket in S3:

![Lambda environment variables](screenshots/07-lambda-env-vars.png)

The `THUMBNAILS_BUCKET` environment variable value didn't match the real thumbnails bucket name at the time of the failed runs — CloudWatch Logs confirmed the same traceback across multiple invocations:

![CloudWatch log group for the function](screenshots/13-cloudwatch-log-group.png)
![CloudWatch log streams showing repeated errors](screenshots/14-cloudwatch-log-streams.png)
![Traceback: NoSuchBucket on PutObject](screenshots/16-cloudwatch-log-traceback.png)

**Fix:** Corrected the `THUMBNAILS_BUCKET` environment variable to exactly match the real bucket name (`lambda-image-thumbnail-bucket`), redeployed, and re-tested.

### Issue 3 — Confirming the fix

After correcting the environment variable, a fresh upload produced all three thumbnail sizes correctly:

![Thumbnails bucket with small/medium/large folders](screenshots/05-thumbnails-bucket-folders.png)
![small/ folder object](screenshots/08-small-folder-object.png)
![medium/ folder object](screenshots/09-medium-folder-object.png)
![large/ folder object](screenshots/10-large-folder-object.png)

And DynamoDB recorded a `SUCCESS` item alongside the earlier `FAILED` ones (kept intentionally to show the debugging history):

![DynamoDB scan showing 3 FAILED + 1 SUCCESS](screenshots/11-dynamodb-scan-4-items.png)
![DynamoDB SUCCESS item detail with thumbnails map](screenshots/19-dynamodb-success-item.png)

---

## 6. End-to-End Test Result

Final verification — the thumbnail served directly from CloudFront, both small and large sizes:

![Small thumbnail served via CloudFront](screenshots/17-thumbnail-small-render.png)
![Large thumbnail served via CloudFront](screenshots/18-thumbnail-large-render.png)

The pipeline was confirmed working end-to-end:
**Upload → S3 event → Lambda resize (Pillow) → 3 thumbnails in S3 → DynamoDB metadata → CloudFront delivery**

---

## 7. Key Takeaways / Learnings

- **Pillow's native C bindings** make it one of the trickiest Python libraries to package for Lambda manually on Windows. Using a community-maintained layer (Klayers) instead of a local/Docker build was faster and avoided platform-compatibility issues entirely.
- **Environment variable / resource name mismatches** are one of the most common (and easy-to-miss) causes of Lambda failures — the `NoSuchBucket` error here wasn't a permissions problem at all, despite initially looking like one.
- **Writing failure state to DynamoDB before re-raising the exception** (rather than only relying on the SQS DLQ) made debugging much faster, since the exact error message was queryable directly from the DynamoDB console without digging through logs first.
- **IAM least-privilege policies** required care to get exactly right — a single incorrect ARN (wrong bucket name, wrong account ID placeholder) is enough to block execution even when the policy _looks_ complete.
- The **CloudFront console changed to a 5-step wizard** since earlier documentation was written — worth noting for anyone following older tutorials.
