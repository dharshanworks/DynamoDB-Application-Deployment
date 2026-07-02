# DynamoDB Application Deployment using IRSA

## Project Overview

This project demonstrates how to securely deploy a Node.js application on Amazon EKS that performs CRUD operations on Amazon DynamoDB using **IAM Roles for Service Accounts (IRSA)**.

The application accesses DynamoDB **without AWS Access Keys**, following AWS security best practices.

---

# Objective

Deploy a Kubernetes application that performs:

- Read Customer
- Write Customer
- Update Customer

using Amazon DynamoDB through IRSA.

---

# Architecture

```
                User
                  │
                  ▼
        Kubernetes Service
                  │
                  ▼
        Customer Service (Node.js)
                  │
                  ▼
      Kubernetes ServiceAccount
                  │
                  ▼
        IAM Role (IRSA)
                  │
                  ▼
 AWS STS AssumeRoleWithWebIdentity
                  │
                  ▼
          Amazon DynamoDB
```

---

# Technologies Used

- Amazon EKS
- Amazon DynamoDB
- IAM Roles for Service Accounts (IRSA)
- Amazon ECR
- Docker
- Node.js
- Express.js
- AWS SDK v3
- Kubernetes
- eksctl
- kubectl

---

# Project Structure

```
DynamoDB-Application-Deployment/
│
├── app/
│   ├── server.js
│   ├── dynamodb.js
│   ├── package.json
│   ├── package-lock.json
│   ├── Dockerfile
│   └── .dockerignore
│
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── serviceaccount.yaml
│
├── dynamodb-policy.json
│
└── README.md
```

---

# Features

- Secure AWS authentication using IRSA
- No AWS Access Keys
- REST API
- Dockerized application
- Amazon ECR integration
- Kubernetes Deployment
- Kubernetes Service
- DynamoDB CRUD Operations

---

# Prerequisites

- AWS CLI
- kubectl
- Docker
- eksctl
- Amazon EKS Cluster
- Amazon ECR Repository
- Amazon DynamoDB Table

---

# DynamoDB Table

Table Name

```
Customer
```

Partition Key

```
customerId (String)
```

Billing Mode

```
PAY_PER_REQUEST
```

---

# IAM Policy Permissions

The application is allowed to perform only:

- dynamodb:GetItem
- dynamodb:PutItem
- dynamodb:UpdateItem

using least privilege access.

---

# IRSA Configuration

The Kubernetes ServiceAccount is associated with an IAM Role using OIDC.

No AWS credentials are stored inside:

- Source code
- Docker image
- Kubernetes Secret
- ConfigMap

Authentication is automatically performed using:

```
Pod
 ↓
ServiceAccount
 ↓
IAM Role
 ↓
STS
 ↓
DynamoDB
```

---

# Build Docker Image

```bash
docker build -t customer-service:v1 .
```

---

# Push Image to Amazon ECR

```bash
docker tag customer-service:v1 <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/customer-service:v1

docker push <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/customer-service:v1
```

---

# Deploy Application

```bash
kubectl apply -f deployment.yaml

kubectl apply -f service.yaml
```

---

# Verify Deployment

```bash
kubectl get pods

kubectl get svc

kubectl get deployment
```

---

# REST APIs

## Create Customer

POST

```
/customer
```

Example

```json
{
  "customerId":"101",
  "name":"Dharshan",
  "city":"Coimbatore"
}
```

---

## Read Customer

GET

```
/customer/101
```

---

## Update Customer

PUT

```
/customer/101
```

```json
{
  "name":"Dharshan R",
  "city":"Chennai"
}
```

---

# Validation

Verify:

- Application Pods Running
- Service Created
- IRSA Working
- Customer Created
- Customer Retrieved
- Customer Updated
- DynamoDB Updated Successfully

---

# Security

- No AWS Access Keys
- No Secret Keys
- No IAM Users
- IAM Role attached through IRSA
- Least Privilege IAM Policy

---

# Learning Outcomes

- Amazon EKS
- Amazon DynamoDB
- Docker
- Amazon ECR
- Kubernetes
- IAM Roles for Service Accounts (IRSA)
- OIDC
- AWS SDK v3
- Express.js
- REST API Development

---

# Future Enhancements

- Delete Customer API
- List Customers API
- API Authentication
- Swagger Documentation
- Prometheus Metrics
- Helm Chart
- GitHub Actions CI/CD
- ArgoCD GitOps Deployment

---

# Author

**Dharshan R**

B.Tech Information Technology

DevOps & Cloud Enthusiast

GitHub: https://github.com/dharshanworks
