<!--
title: 'AWS NodeJS Example'
description: 'This template demonstrates how to deploy a NodeJS function running on AWS Lambda using the traditional Serverless Framework.'
layout: Doc# Serverless Email Service on AWS

A serverless email application built using **AWS Lambda**, **Amazon API Gateway**, **Amazon SES**, **Serverless Framework**, and **Next.js**.

This project demonstrates how to deploy a serverless backend on AWS and integrate it with a frontend application to send emails using Amazon SES.

---

## 🚀 Project Overview

The application allows users to send emails through a simple contact form.

The frontend sends a POST request to Amazon API Gateway, which triggers an AWS Lambda function. The Lambda function processes the request and sends the email using Amazon SES.

---

## 🏗️ Architecture

```
Next.js Frontend
        │
        ▼
Amazon API Gateway
        │
        ▼
AWS Lambda
        │
        ▼
Amazon SES
        │
        ▼
Recipient Email
```

---

## 🛠️ Technologies Used

- AWS Lambda
- Amazon API Gateway
- Amazon SES
- IAM
- Amazon CloudWatch
- Serverless Framework
- Node.js
- Next.js
- Postman

---

## ✨ Features

- Send emails using Amazon SES
- Serverless backend deployment
- REST API using API Gateway
- CloudWatch logging for debugging
- CORS enabled for frontend communication
- Infrastructure deployment using Serverless Framework

---

## 📂 Project Structure

```
aws-serverless-email-service/
│
├── screenshots/
├── mymailform/
├── handler.js
├── serverless.yml
├── package.json
├── package-lock.json
├── README.md
└── .gitignore
```


## ⚙️ Deployment Steps

1. Clone the repository

```bash
git clone <repository-url>
```

2. Install dependencies

```bash
npm install
```

3. Deploy the backend

```bash
serverless deploy
```

4. Run the frontend

```bash
cd mymailform
npm install
npm run dev
```

---

## 🧩 Challenges Faced

### IAM Permission Issue

**Problem**

The Lambda function could not access Amazon SES due to missing IAM permissions.

**Solution**

Configured the required IAM policy and verified the execution using Amazon CloudWatch Logs.

---

### CORS Issue

**Problem**

The frontend was unable to communicate with API Gateway because of CORS restrictions.

**Solution**

Enabled CORS in the API Gateway configuration.

---

### Deployment Package Size Issue

**Problem**

The deployment package exceeded AWS Lambda size limits because the frontend files were included.

**Solution**

Excluded the frontend directory from deployment using `package.patterns` in `serverless.yml`.

---

## 📚 Learning Outcomes

Through this project I learned:

- Deploying AWS Lambda using Serverless Framework
- Configuring Amazon API Gateway
- Sending emails using Amazon SES
- Managing IAM permissions
- Debugging using Amazon CloudWatch
- Handling CORS
- Optimizing Lambda deployment packages

---

## 🔮 Future Improvements

- Store contact requests in DynamoDB
- Add input validation
- Deploy the frontend to AWS
- Configure a custom domain
- Implement CI/CD using GitHub Actions
- Improve security using AWS Secrets Manager

---

## 👨‍💻 Author

Hemant Harry

GitHub: https://github.com/hemant-harry
framework: v3
platform: AWS
language: nodeJS
priority: 1
authorLink: 'https://github.com/serverless'
-->
