# Production AI Engineering Roadmap

## 1. Objective

Build the skills required to take an AI application beyond development and operate it as a production-grade system.

The focus is the complete AI product lifecycle:

1. Application development
2. Packaging
3. Infrastructure provisioning
4. Cloud deployment
5. CI/CD automation
6. Monitoring and observability
7. Reliability and scaling
8. Security
9. Maintenance and troubleshooting
10. Deployment recovery and rollback

**Learning philosophy:** Learn technologies by implementing real use cases. Prefer hands-on work over theory-heavy learning and tutorial-driven progress.

## 2. Starting Point: Existing Application

Use the existing RAG / Agentic RAG application as the foundation rather than starting a new project.

### Current technology stack

| Component | Current technology |
|---|---|
| Frontend | Streamlit |
| Backend | Python + FastAPI |
| Vector database | Chroma |
| AI framework | LangGraph / LangChain |
| Deployment | Docker |

The goal is to evolve this application into a robust, full-stack AI application and deploy it to AWS.

## 3. Target Technology Stack

| Component | Selected technology |
|---|---|
| Frontend | React + TypeScript |
| Backend | Python + FastAPI |
| Relational database | PostgreSQL |
| Vector store | pgvector |
| AI framework | LangGraph + LangChain |
| Object storage | AWS S3 |
| Containerization | Docker |
| Container registry | AWS ECR |
| Cloud platform | AWS |
| Deployment | ECS Fargate |
| Load balancing | Application Load Balancer (ALB) |
| CI/CD | GitHub Actions |
| Infrastructure as Code | Terraform |
| Application monitoring | Amazon CloudWatch |
| Distributed tracing | OpenTelemetry |
| AI observability | Langfuse |
| Security and secrets | AWS IAM + Secrets Manager |
| Load testing | Locust or k6 |

### Architectural decisions

- Migrate the frontend from Streamlit to React + TypeScript.
- Retain FastAPI as the backend.
- Use PostgreSQL for relational application data.
- Use pgvector for embedding storage and similarity search.
- Use S3 for document storage.
- Use ECS Fargate for deployment; do not introduce Kubernetes/EKS in the initial scope.
- Avoid adding Redis, Kafka, or a separate vector database initially.

## 4. Target Architecture

```text
                       Users
                         |
                         v
              Application Load Balancer
                         |
              +----------+----------+
              |                     |
              v                     v
        React Frontend         FastAPI Backend
                                  |
                         +--------+--------+
                         |        |        |
                         v        v        v
                      LangGraph  RDS      S3
                      RAG/Agent  Postgres Documents
                                  |
                                  v
                               pgvector
                                  |
                                  v
                              LLM APIs
```

### Asynchronous document ingestion

Document ingestion should not be handled entirely within a long-running API request.

Target workflow:

```text
Document Upload
      |
      v
FastAPI
      |
      v
S3
      |
      v
Ingestion Job
      |
      v
Background Worker
      |
      v
Text Extraction
      |
      v
Chunking + Embedding
      |
      v
PostgreSQL + pgvector
```

Initially, use a separate Python worker container. Consider SQS later to manage ingestion jobs reliably.

## 5. Three-Month Implementation Roadmap

### Month 1 — Packaging, Infrastructure & Deployment

**Objective:** Take the application from local development to AWS deployment.

| Week | Focus | Technologies / activities |
|---|---|---|
| 1 | Production-ready application structure | FastAPI, configuration, structured logging, exception handling, health checks, tests |
| 2 | Containerization | Docker, Docker Compose, ECR |
| 3 | Infrastructure as Code | Terraform, IAM, ECS, ALB |
| 4 | CI/CD and deployment | GitHub Actions, ECR, ECS Fargate |

**Month 1 deliverable:** A containerized AI application deployed to AWS through an automated CI/CD pipeline.

### Month 2 — Monitoring, Reliability & Scaling

**Objective:** Make the deployed application observable and reliable.

| Week | Focus | Technologies / activities |
|---|---|---|
| 5 | Application monitoring | CloudWatch, OpenTelemetry |
| 6 | AI observability | Langfuse |
| 7 | Reliability and scaling | ECS, ALB, Auto Scaling, Locust/k6 |
| 8 | Alerts and operational readiness | CloudWatch Alarms |

**Month 2 deliverable:** An application with monitoring, tracing, alerting, health checks, and scaling capabilities.

### Month 3 — Production Operations & Maintenance

**Objective:** Learn to maintain and operate the application after deployment.

| Week | Focus | Technologies / activities |
|---|---|---|
| 9 | Security and configuration management | IAM, Secrets Manager, security scanning |
| 10 | Deployment strategies and rollback | ECS, Docker, deployment strategies |
| 11 | Maintenance and incident management | CloudWatch, logs, debugging |
| 12 | Production readiness | Documentation, dashboards, runbooks |

**Month 3 deliverable:** A production-style AI application that can be deployed, monitored, troubleshot, maintained, and recovered from failures.

## 6. AWS Cost Management Strategy

A key constraint is keeping AWS expenditure under control while gaining practical experience with AWS services.

### Agreed approach: Local-first, AWS-on-demand

Maintain two environments.

#### Environment 1: Local development

Run the application using Docker Compose:

```text
React
  |
FastAPI
  |
LangGraph
  |
PostgreSQL + pgvector
  |
LLM API
```

Use this environment for approximately 70–80% of development. Develop frontend features, backend APIs, RAG and agent workflows, database schema, authentication, document ingestion, and tests locally.

#### Environment 2: AWS validation

Deploy only when cloud-specific implementation or testing is required:

```text
ALB
 |
ECS Fargate
 |
+-------+-------+
|       |       |
RDS     S3     LLM APIs
```

Deploy, test, validate, and stop or destroy resources that are no longer needed.

### Resource management

| AWS service | Cost-management approach |
|---|---|
| ECS Fargate | Run only during cloud testing |
| ALB | Create when needed; delete afterward |
| RDS PostgreSQL | Stop when not needed |
| S3 | Retain documents and test data |
| ECR | Retain necessary images; periodically clean old images |
| CloudWatch | Configure short log retention |
| NAT Gateway | Create only for specific networking exercises |
| Secrets Manager | Keep only necessary secrets |
| Terraform | Keep infrastructure definitions in Git |

**RDS note:** RDS automatically restarts after seven consecutive days of being stopped. Storage and applicable backup charges continue while stopped.

### Networking strategy

For cost-optimized development:

- ALB in a public subnet.
- ECS task in a public subnet with a public IP.
- Restrict ECS inbound traffic to the ALB security group.
- RDS in private subnets.
- Avoid a continuously running NAT Gateway.

For production networking practice, implement ECS in private subnets and validate NAT Gateway connectivity during a dedicated exercise. Destroy the NAT Gateway afterward.

## 7. AWS Budget

**Planning budget: ₹3,500 per month before taxes**, plus LLM API usage.

AWS Region: Mumbai (`ap-south-1`).

### Estimated monthly infrastructure cost

| Component | Estimated monthly cost |
|---|---:|
| ECS Fargate | $3–5 |
| ALB + public IPv4 | $8–12 |
| RDS instance hours | $3–6 |
| RDS storage | $2–4 |
| S3, ECR, CloudWatch | $3–10 |
| **Estimated total** | **$19–37** |

Approximate INR: ₹1,800–₹3,450 per month.

These are planning estimates, not guaranteed AWS bills. Actual charges depend on resource configuration, usage, region pricing, data transfer, taxes, and exchange rates. LLM API usage is additional.

### Three-month budget

Approximately ₹5,400–₹10,350 before taxes, based on the estimated monthly range.

### Mandatory cost controls

Before deploying:

1. Create an AWS Budget of $25/month.
2. Configure alerts at 50%, 80%, and 100%.
3. Enable Cost Anomaly Detection.
4. Tag resources:
   - `Project = ProductionAI`
   - `Environment = Learning`
   - `Owner = Personal`
5. Maintain a resource cleanup checklist.

**Important:** AWS Budget alerts do not automatically stop resources.

## 8. Weekly Learning Schedule

Target: Approximately 7–9 hours per week.

| Activity | Daily time |
|---|---:|
| Learn the technology required for the current task | 20 minutes |
| Implementation | 45 minutes |
| Testing, debugging, and documentation | 20 minutes |
| **Total** | **85 minutes** |

### Learning principles

- Learn only what is required for the current milestone.
- Prefer implementation over theory.
- Finish each week with a working deliverable.
- Use local development wherever possible.
- Deploy to AWS for specific validation exercises.
- Document implementation decisions and operational learnings.
- Avoid introducing additional technologies without a clear requirement.

## 9. Expected Outcomes

By the end of three months, the expected capabilities are:

| Area | Expected capability |
|---|---|
| Packaging | Build secure, versioned Docker images |
| Infrastructure | Provision AWS infrastructure using Terraform |
| Deployment | Implement automated CI/CD |
| Monitoring | Track logs, metrics, traces, and AI usage |
| Reliability | Configure health checks, scaling, and alerts |
| Security | Manage secrets and IAM permissions |
| Maintenance | Investigate and fix production issues |
| Recovery | Roll back failed deployments |
| Cost optimization | Identify and reduce infrastructure costs |

The goal is to move from:

> I can develop an AI application.

To:

> I can develop, package, deploy, monitor, maintain, and operate an AI application in a cloud environment.

## 10. Decisions and Next Steps

### Decisions finalized

- [x] Three-month learning initiative.
- [x] Existing RAG / Agentic RAG application will be the foundation.
- [x] React + TypeScript frontend.
- [x] FastAPI backend.
- [x] PostgreSQL + pgvector.
- [x] AWS ECS Fargate deployment.
- [x] Terraform for infrastructure.
- [x] GitHub Actions for CI/CD.
- [x] CloudWatch, OpenTelemetry, and Langfuse for observability.
- [x] Local-first, AWS-on-demand deployment strategy.
- [x] AWS budget: ₹3,500/month before taxes, plus LLM API usage.

### Immediate next step: Month 1, Week 1

Start with **Production-ready application structure**.

1. Review the existing project structure.
2. Improve configuration management.
3. Implement structured logging.
4. Implement exception handling.
5. Add health and readiness endpoints.
6. Add unit and integration tests.
7. Prepare the application for Docker-based deployment.

Do not start the React migration, Terraform, or AWS infrastructure work yet.

---

## Working Agreement

Build one capability at a time. Implement it in the existing application, validate it, and then move to the next milestone.

Keep the scope focused on the current week. Prefer the next actionable implementation step over broad theory or additional technologies.
