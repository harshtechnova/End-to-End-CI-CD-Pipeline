# 🚀 End-to-End CI/CD Pipeline Automation

![CI/CD](https://img.shields.io/badge/CI%2FCD-Automated-brightgreen?style=flat&logo=jenkins&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat&logo=jenkins&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apache-maven&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat&logo=sonarqube&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazon-aws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)

A fully automated 3-pipeline CI/CD system for a student registration application — covering code build, quality gates, infrastructure provisioning, Docker image builds, and Kubernetes deployment on AWS EKS.

---

## 📌 Full Pipeline Flow

```
┌─────────────────────────────────────────────────────────┐
│                    PIPELINE STAGE 1                      │
│                  CI — Build & Quality                    │
│                                                          │
│  PULL → MAVEN BUILD → SONARQUBE SCAN →                  │
│  QUALITY GATE → DELIVER ARTIFACT TO S3                  │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                    PIPELINE STAGE 2                      │
│              Infrastructure Provisioning                 │
│                                                          │
│  PULL → TERRAFORM PLAN → MANUAL APPROVAL →              │
│  TERRAFORM APPLY → KUBECTL CONFIG (EKS)                 │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                    PIPELINE STAGE 3                      │
│          Docker Build & Kubernetes Deployment            │
│                                                          │
│  PULL → FRONTEND DOCKER BUILD → BACKEND DOCKER BUILD →  │
│  DOCKER PUSH → DOCKER CLEAN → KUBECTL DEPLOY            │
└─────────────────────────────────────────────────────────┘
```

---

## 🗂️ Repository Structure

```
CICD-Pipeline-Automation-Project/
│
├── 📁 PipelineStage-1/         # CI — Build, Test & Artifact Delivery
│   └── Jenkinsfile              # Pull → Maven Build → SonarQube → S3
│
├── 📁 PipelineStage-2/         # Infra — Terraform & EKS Setup
│   └── Jenkinsfile              # Pull → Terraform Plan → Approve → Apply → kubectl config
│
├── 📁 PipelineStage-3/         # CD — Docker Build & Kubernetes Deploy
│   └── Jenkinsfile              # Pull → Docker Build → Push → Clean → kubectl apply
│
└── README.md
```

---

## ⚙️ Stage Breakdown

---

### 📁 PipelineStage-1 — CI: Build & Quality Gate
> Jenkins · Maven · SonarQube · Amazon S3

| Step | What happens |
|---|---|
| `PULL` | Clones source code from `HarshCraft/studentapp-project` |
| `BUILD` | Runs `mvn clean package -DskipTests` inside `/backend` |
| `TEST` | SonarQube scans code — project key: `sonarp` |
| `QUALITY-GATES` | Waits up to 5 mins for SonarQube result — aborts if failed |
| `DELIVERY TO S3` | Uploads `student-registration-backend-0.0.1-SNAPSHOT.jar` to `s3://diamond-head/student-artifact.jar` |

```groovy
// Key snippet
stage('QUALITY-GATES') {
    steps {
        timeout(time: 5, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: true
        }
    }
}
```

---

### 📁 PipelineStage-2 — Infrastructure Provisioning
> Terraform · AWS EKS · kubectl

| Step | What happens |
|---|---|
| `PULL` | Clones infra code from `HarshCraft/Infrastructure-repp` |
| `PLAN` | Runs `terraform init -reconfigure` + `terraform plan` |
| `APPROVAL` | Manual approval gate — waits up to 30 minutes |
| `APPLY` | Runs `terraform apply --auto-approve` |
| `KUBECTL CONFIG` | Configures kubectl: `aws eks update-kubeconfig --region eu-west-1 --name my-cluster-19` |

```groovy
// Key snippet
stage('APPROVAL') {
    steps {
        timeout(time: 30, unit: 'MINUTES') {
            input message: 'Approval is required. Shall we proceed?, OK : "Approve"'
        }
    }
}
```

---

### 📁 PipelineStage-3 — Docker Build & Kubernetes Deployment
> Docker · DockerHub · Kubernetes · kubectl

| Step | What happens |
|---|---|
| `PULL` | Clones app code from `HarshCraft/Thirdstagepipeline` |
| `FRONTEND-DOCKER-BUILD` | Builds `harshhdockerhub/easy-frontend:latest` from `/frontend` |
| `BACKEND-DOCKER-BUILD` | Builds `harshhdockerhub/easy-backend:latest` from `/backend` |
| `DOCKER-PUSH` | Pushes both frontend & backend images to DockerHub |
| `DOCKER-CLEAN` | Removes local images to free up disk space (`docker rmi -f`) |
| `DEPLOY` | Applies Kubernetes manifests: `kubectl apply -f simple-deploy/` |

```groovy
// Key snippet
stage('DEPLOY') {
    steps {
        sh 'kubectl apply -f simple-deploy/'
    }
}
```

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| CI/CD Orchestration | Jenkins |
| Source Control | Git, GitHub |
| Build Tool | Apache Maven |
| Code Quality | SonarQube |
| Artifact Storage | Amazon S3 |
| Infrastructure as Code | Terraform |
| Cloud Platform | AWS (EKS, S3, EC2, IAM, VPC) — Region: `eu-west-1` |
| Containerisation | Docker |
| Container Registry | DockerHub |
| Orchestration | Kubernetes, AWS EKS (`my-cluster-19`) |
| OS | Linux (Ubuntu, Amazon Linux) |

---

## 🚀 How to Run

### Prerequisites

- Jenkins server with the following plugins installed:
  - Git, Maven Integration, SonarQube Scanner, Docker Pipeline, Kubernetes CLI, AWS CLI
- AWS CLI configured with IAM permissions for EKS, S3, EC2
- Terraform `>= 1.0` installed on Jenkins agent
- Docker installed on Jenkins agent
- DockerHub account credentials added to Jenkins

### Step 1 — Run Pipeline Stage 1 (Build & Quality)

- Create a Jenkins pipeline job pointing to `PipelineStage-1/Jenkinsfile`
- Trigger manually or via GitHub Webhook
- Pipeline will build, scan, and upload artifact to S3

### Step 2 — Run Pipeline Stage 2 (Infrastructure)

- Create a Jenkins pipeline job pointing to `PipelineStage-2/Jenkinsfile`
- Review Terraform plan output in Jenkins console
- Approve the manual gate to provision EKS cluster on AWS (`eu-west-1`)
- kubectl will be automatically configured after apply

### Step 3 — Run Pipeline Stage 3 (Deploy)

- Create a Jenkins pipeline job pointing to `PipelineStage-3/Jenkinsfile`
- Jenkins builds frontend & backend Docker images
- Images pushed to DockerHub (`harshhdockerhub`)
- Local images cleaned up
- App deployed to EKS via `kubectl apply -f simple-deploy/`

---
---

## 👨‍💻 Author

**Harsh Nitin Chaudhari** — DevOps Engineer

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
