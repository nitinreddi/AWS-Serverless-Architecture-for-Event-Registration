# 🚀 Serverless Registration Portal

A scalable, event-driven registration portal built on AWS using a serverless architecture. This project demonstrates how modern cloud-native applications can eliminate traditional server management while providing secure, reliable, and highly available user registration services.

---

## 📌 Overview

The Serverless Registration Portal enables users to register through a web interface while leveraging AWS managed services for backend processing, monitoring, and notifications.

Instead of maintaining dedicated application servers, the backend logic is executed using AWS Lambda, making the application highly scalable and cost-efficient.

---

## ✨ Features

- 🔐 Secure user registration
- ⚡ Serverless backend using AWS Lambda
- 🌐 Responsive frontend
- 📈 CloudWatch monitoring
- 🔔 SNS alerts for failures/events
- 🔒 IAM-based access control
- 🌍 VPC configured cloud infrastructure
- 📊 Event-driven architecture
- 🚀 Highly scalable and low maintenance

---

## 🏗️ Architecture

```
                User
                  │
                  ▼
        HTML / CSS / JavaScript
                  │
                  ▼
            API Request
                  │
                  ▼
          AWS Lambda Function
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
 CloudWatch Logs        SNS Notifications
        │
        ▼
 Monitoring & Alerts

Infrastructure Security
-----------------------
IAM
VPC
EC2 (Management/Bastion)
```

---

## 🛠️ Tech Stack

### Frontend

- HTML5
- CSS3
- JavaScript

### AWS Services

- AWS Lambda
- Amazon EC2
- Amazon VPC
- Amazon CloudWatch
- Amazon SNS
- AWS IAM

---

## 📂 Project Structure

```
Serverless-Registration-Portal/
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── lambda/
│   └── registrationFunction.js
│
├── screenshots/
│
├── architecture/
│   └── architecture-diagram.png
│
├── README.md
│
└── LICENSE
```

---

## ⚙️ Workflow

1. User opens the registration portal.
2. User fills out the registration form.
3. Form submits request to AWS Lambda.
4. Lambda validates the request.
5. CloudWatch logs every execution.
6. SNS sends alerts if any failure occurs.
7. Registration process completes successfully.

---

## 🔐 Security

- IAM Roles for least privilege access
- VPC for network isolation
- Cloud monitoring through CloudWatch
- SNS notifications for operational visibility

---

## 📈 Scalability

Unlike traditional applications, this project:

- Requires no backend server management.
- Automatically scales with incoming requests.
- Reduces operational overhead.
- Optimizes infrastructure cost through serverless execution.

---

## 📊 AWS Services Used

| Service | Purpose |
|----------|---------|
| AWS Lambda | Backend business logic |
| Amazon EC2 | Management/Bastion Instance |
| Amazon VPC | Secure networking |
| CloudWatch | Logging & Monitoring |
| Amazon SNS | Alerts & Notifications |
| IAM | Authentication & Authorization |

---

## 🎯 Learning Outcomes

This project helped me gain practical experience in:

- Serverless Computing
- AWS Cloud Architecture
- Event-Driven Design
- IAM Security Best Practices
- Cloud Monitoring
- Infrastructure Management
- Scalable Web Application Development

---

## 🚀 Future Improvements

- API Gateway integration
- Amazon DynamoDB for persistent storage
- S3 for document uploads
- Cognito Authentication
- Email verification
- CloudFormation/Terraform deployment
- CI/CD using GitHub Actions
- Dockerized local testing

---

## 📸 Screenshots

> Add screenshots of:

- Registration Page
- Successful Registration
- AWS Lambda Console
- CloudWatch Logs
- SNS Notification
- AWS Architecture Diagram

---

## 👨‍💻 Author

**Vemula Venkata Pardhu**

- LinkedIn: https://www.linkedin.com/in/vemulavenkatapardhu/
- GitHub: https://github.com/vemula-venkata-pardhu

---

## ⭐ If you found this project useful

Give it a ⭐ on GitHub!
