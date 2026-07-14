# Lambda-Image-Thumbnailer
This project automatically generates three resized thumbnails (small, medium, large) whenever an image is uploaded to an S3 bucket. It uses a fully serverless pipeline: S3 event notifications trigger a Python Lambda function that uses Pillow to resize images, writes processing metadata to DynamoDB
