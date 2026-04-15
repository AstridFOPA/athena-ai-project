# ATHENA Infra Deployment

ATHENA is a pedagogical management and backend automation platform built around a `Next.js` application, an `n8n` backend, an `AWS` infrastructure provisioned with `Terraform`, and a `CI/CD` pipeline orchestrated by `Jenkins`.

This repository centralizes:

- the frontend/backend Node.js application code;
- the AWS infrastructure for the application and `n8n`;
- the Jenkins server infrastructure;
- the Jenkins pipelines used to automate build and deployment.

## Project Overview

The target architecture of the project is based on the following components:

- `Next.js` for the user interface and application routes;
- `n8n` for business workflow orchestration;
- `AWS ECS Fargate` for container hosting;
- `AWS ECR` for the Docker image registry;
- `AWS RDS PostgreSQL` for persistence;
- `AWS ALB + Route 53 + ACM` for HTTPS exposure;
- `AWS Cognito` for authentication;
- `AWS Secrets Manager` for application secrets;
- `Jenkins` for the CI/CD pipeline;
- `Terraform` for infrastructure as code.

## Infrastructure Diagram

![ATHENA Infrastructure Diagram](images/ATHENA-INFRA.jpeg)

## CI/CD Diagram

![ATHENA CI/CD Pipeline](images/ATHENA-PIPELINE.jpeg)

## Repository Purpose

This project allows you to:

- provision a dedicated Jenkins server;
- provision the ATHENA cloud infrastructure on AWS;
- build and publish the application Docker image;
- deploy the application and `n8n` on ECS Fargate;
- industrialize quality and security checks inside the pipeline.

## Repository Structure

```text
.
|-- ECR-TF/                  # AWS infrastructure for the ATHENA application
|-- Jenkins-server-TF/       # Terraform infrastructure for the Jenkins server
|-- Jenkins-Pipeline-Code/   # Jenkins CI/CD pipelines
|-- docs/                    # Additional technical documentation
|-- images/                  # Diagrams referenced by this README
|-- image/                   # Existing source folder for the images
|-- src/                     # Next.js application code
|-- public/                  # Public assets
|-- Dockerfile               # Production image for the application
|-- Dockerfile.n8n           # Local image for n8n
|-- docker-compose.yml       # Local runtime for n8n + PostgreSQL
|-- app.js                   # Node/Express server associated with the project
|-- env.example              # Example environment variables
```

## Main Components

### 1. ATHENA Application

The application is based on `Next.js` with `React` and `TypeScript`. It exposes the user interface, consumes webhooks/backend services, and handles presentation logic.

Useful scripts:

```bash
npm install
npm run dev
npm run build
npm run start
npm run typecheck
```

### 2. n8n Backend

`n8n` is used for backend workflows and automation. Locally, it can be started with `docker-compose` together with a PostgreSQL database.

### 3. AWS Infrastructure

The `ECR-TF/` directory deploys, among other things:

- the `ECR` repository;
- the `ECS` cluster;
- the `ECS Fargate` services for the application and `n8n`;
- the `RDS PostgreSQL` databases;
- the `Load Balancer`;
- `Route 53`, `ACM`, `Cognito`, `Secrets Manager`, `EFS`, and networking components.

### 4. Jenkins Server

The `Jenkins-server-TF/` directory provisions the Jenkins server on AWS. This server then hosts the build, security analysis, and deployment pipelines.

## Prerequisites

Before any execution or deployment, make sure you have:

- `Node.js 20+`
- `npm`
- `Docker Desktop`
- `Terraform`
- an AWS account with appropriate permissions
- an EC2 key pair created in AWS
- an `S3` bucket and a `DynamoDB` table for the Terraform backend
- Jenkins with the required plugins/tools if you are using CI/CD

## Local Run

### Web Application

1. Copy the environment file:

```bash
cp env.example .env.local
```

2. Install dependencies:

```bash
npm install
```

3. Start the application:

```bash
npm run dev
```

The application will be available at `http://localhost:3000`.

### n8n + PostgreSQL Locally

```bash
docker-compose up --build
```

To stop the environment:

```bash
docker-compose down
```

## Important Variables

The `env.example` file shows the expected variables. The most important ones for a working deployment are:

- the `NEXT_PUBLIC_N8N_*` URLs
- the `COGNITO_*` variables
- the `NEXT_PUBLIC_COGNITO_*` variables
- the database and webhook secrets

For the infrastructure, also update:

- `ECR-TF/variables.tfvars`
- `Jenkins-server-TF/variables.tfvars`

The values currently present are sample or working values. They must be reviewed before any real environment deployment.

## Deployment Procedure

### Step 1. Prepare the Terraform Backend

The `Jenkins-server-TF/` and `ECR-TF/` directories use a remote `S3` backend with `DynamoDB` locking.

Before running Terraform:

1. create the S3 bucket for the state;
2. create the DynamoDB table for the lock;
3. verify the `backend.tf` files;
4. fill in the `variables.tfvars` values;
5. create the EC2 key pair used by Jenkins.

### Step 2. Deploy the Jenkins Server

From `Jenkins-server-TF/`:

```bash
terraform init
terraform validate
terraform plan -var-file=variables.tfvars
terraform apply -var-file=variables.tfvars
```

Once the server is created:

- connect to Jenkins;
- install/configure the `JDK`, `Node.js`, `Docker`, `SonarScanner`, `Trivy`, `OWASP Dependency Check`, `Terraform`, and `AWS CLI` tools;
- configure Jenkins credentials, especially:
  - `aws-key`
  - `docker`
  - `sonar-token`
  - `nvd-api-key`

### Step 3. Create Jenkins Jobs

The `Jenkins-Pipeline-Code/` directory contains the following pipelines:

- `Jenkinsfile-infra`
  Application build pipeline, quality/security analysis, Docker build, and image push.
- `Jenkinsfile-ECR-Terraform`
  Terraform pipeline for provisioning or destroying the AWS application infrastructure.

In Jenkins:

1. create a pipeline job linked to the Git repository;
2. point it to the desired Jenkinsfile;
3. define the target branch;
4. provide AWS and Docker credentials;
5. run the pipelines according to your delivery strategy.

### Step 4. Deploy the AWS Application Infrastructure

The `ECR-TF/` directory deploys the ATHENA target infrastructure:

```bash
terraform init
terraform validate
terraform plan -var-file=variables.tfvars -out=tfplan
terraform apply tfplan
```

Or through Jenkins using `Jenkinsfile-ECR-Terraform`.

This infrastructure provisions, among other things:

- an `ECR Repository`;
- an `ECS Cluster`;
- an application `ECS Fargate` service;
- an `n8n` service on `ECS Fargate`;
- the `RDS` databases;
- `ALB`, `ACM`, `Route 53`;
- `Cognito`, `Secrets Manager`, `EFS`.

### Step 5. Build and Publish the Docker Image

Locally:

```bash
docker build -t athena .
```

The Jenkins application pipeline then takes over to:

- install dependencies;
- run SonarQube analysis;
- run OWASP and Trivy scans;
- build the Docker image;
- tag and push the image to the target registry.

### Step 6. Post-Deployment Verification

After deployment, verify:

- application accessibility through the public domain;
- availability of the `n8n` service;
- ECS service health;
- `CloudWatch` logs;
- `Route 53` DNS resolution;
- database and secret connectivity;
- `Cognito` authentication.

## Useful Commands

```bash
# application
npm install
npm run dev
npm run build
npm run typecheck

# local containers
docker-compose up --build
docker-compose down

# terraform jenkins
cd Jenkins-server-TF
terraform init
terraform plan -var-file=variables.tfvars
terraform apply -var-file=variables.tfvars

# terraform application infrastructure
cd ../ECR-TF
terraform init
terraform plan -var-file=variables.tfvars
terraform apply -var-file=variables.tfvars
```

## Important Notes

- Several historical documents in `docs/` still use the name `ClassPulse`. The current repository corresponds to the `ATHENA` project.
- The `variables.tfvars` files contain values that must be customized before real environment usage.
- The `images/` folder was added to provide clean references to the visuals used in this `README`.

## Additional Documentation

Also refer to:

- `docs/ARCHITECTURE.md`
- `docs/DEPLOYMENT.md`
- `docs/SETUP_LOCAL.md`
- `docs/DOCKER.md`
- `docs/SECURITY_NOTES.md`
- `docs/WEBHOOK_CONTRACT.md`
