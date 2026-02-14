# AWS Static Cafe Website Hosting

Cloud Brew Cafe is a modern, responsive static website built with HTML, CSS, and JavaScript. This repo is organized for AWS S3 static website hosting.

## Folder Structure

aws-static-website/
|
|-- website/
|   |-- index.html
|   |-- style.css
|   |-- script.js
|   |-- images/
|
|-- architecture/
|   |-- architecture.png
|
|-- .github/
|   |-- workflows/
|       |-- deploy.yml
|
|-- README.md

## Local Preview

Open the file below in your browser:

- website/index.html

## AWS S3 Hosting (Manual)

1. Create an S3 bucket (public access enabled or via CloudFront).
2. In the bucket properties, enable Static website hosting.
3. Set index document to: index.html
4. Upload the contents of the website/ folder to the bucket.

Example AWS CLI sync:

aws s3 sync website s3://YOUR_BUCKET_NAME --delete

## GitHub Actions (Optional)

This repo includes a workflow template at .github/workflows/deploy.yml. To use it:

- Create GitHub Actions secrets:
  - AWS_ACCESS_KEY_ID
  - AWS_SECRET_ACCESS_KEY
  - AWS_REGION
  - S3_BUCKET
  - CLOUDFRONT_DISTRIBUTION_ID (optional, for cache invalidation)

Then push to main to deploy.

## Architecture

Add your diagram here:

- architecture/architecture.png
