# Cloud Resume Challenge - Backend (AWS SAM)
This repository contains the Serverless backend for a Cloud Resume project. It manages the infrastructure for a visitor counter using AWS SAM (Serverless Application Model) to implement Infrastructure as Code (IaC).

---

## Architecture
The backend is designed to be cost-effective and highly scalable:

* **API Gateway**: Acts as the RESTful endpoint for the frontend.

* **AWS Lambda**: Handles the logic to increment the visitor count in the database.

* **Amazon DynamoDB**: Stores the visitor count in a persistent NoSQL table.

## Project Structure
hello_world/app.py: The Python Lambda handler that interacts with DynamoDB.

template.yaml: The SAM template that defines the AWS resources and IAM permissions.

samconfig.toml: Stores deployment parameters like the stack name and AWS region.

## Deployment Steps
This project uses the SAM CLI for automated packaging and deployment.

### First-time Setup:
Bash
sam build
sam deploy --guided
Subsequent Updates:
Once the samconfig.toml is generated, simply run:

### Bash
sam build
sam deploy

## Key Features
CORS Configuration: The API is configured to allow requests from my resume frontend.

Atomic Counters: Uses the UpdateExpression='ADD #v :inc' to ensure the count is accurate even with simultaneous visitors.

Least Privilege: The Lambda function is granted only the minimum necessary permissions to access the DynamoDB table.

## Live API Endpoint
The backend is currently live at: https://sxhyoqf9nf.execute-api.us-east-1.amazonaws.com/Prod/counter