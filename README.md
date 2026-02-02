# Cloud Resume Challenge - Backend (AWS SAM)
This repository contains the Serverless backend for a Cloud Resume project. It contains the **Infrastructure as Code (IaC)** and source code for the visitor counter API. Built with **AWS SAM**, this backend powers the dynamic portion of my Cloud Resume project.

---

## System Architecture
The backend is designed to be cost-effective and highly scalable:

* **API Gateway**: Acts as the RESTful endpoint for the frontend.

* **AWS Lambda**: Handles the logic to increment the visitor count in the database.

* **Amazon DynamoDB**: Stores the visitor count in a persistent NoSQL table.

## Project Structure
* **hello_world/app.py**: The Python Lambda handler that interacts with DynamoDB.

* **template.yaml**: The SAM template that defines the AWS resources and IAM permissions.

* **samconfig.toml**: Stores deployment parameters like the stack name and AWS region.

## Deployment & Workflow
This project uses the **AWS SAM CLI** to manage the lifecycle of this application.

### 1. Build the Code
This packages the Python dependencies and prepares the CloudFormation transform.

<pre>
Bash

sam build
</pre>

### 2. Deploy to the Cloud
This synchronizes the local template with the live AWS environment.

<pre>
Bash

sam deploy
</pre>
[!TIP] Use sam logs -n CounterFunction --stack-name cloud-resume-backend --tail to see live traffic logs in your terminal.

## Technical Highlights
* **CORS Configuration**: The API is configured to allow requests from my resume frontend.

* **Atomic Counters**: Uses the UpdateExpression='ADD #v :inc' to ensure the count is accurate even with simultaneous visitors.

* **Least Privilege**: The Lambda function is granted only the minimum necessary permissions to access the DynamoDB table.

## Live API Endpoint
The backend is currently live at: https://sxhyoqf9nf.execute-api.us-east-1.amazonaws.com/Prod/counter