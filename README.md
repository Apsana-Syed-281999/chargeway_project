# ⚡ ChargeWay: EV Charging Platform on AWS EKS

A microservices application for finding and booking EV chargers, delivered with Terraform, Jenkins, Amazon EKS and Argo CD.

**Stack:** React · Vite · Spring Boot (Java 21) · MySQL · Docker · Terraform · Jenkins · SonarQube · OWASP Dependency-Check · Trivy · Amazon ECR, EKS, RDS, ALB, S3 · Kubernetes · Argo CD

## Highlights

- AWS infrastructure defined in Terraform, with remote state in S3 and manual approval before each apply
- Jenkins pipeline with code quality gates, dependency scanning and image scanning before images are pushed
- EKS workers and RDS in private subnets
- Autoscaling (HPA), disruption budgets, health probes and zero-unavailable rolling updates
- Default-deny network policies
- GitOps-style deployment with Argo CD

## The application

ChargeWay helps EV drivers sign in, find a charger on a live map, book a bay and follow a simulated charging session in real time.

| Service | Port | Responsibility |
|---|---|---|
| frontend | 80 | React dashboard served by Nginx, which forwards `/api` calls to the services |
| user-service | 8081 | Registration, login (JWT, BCrypt), profiles and vehicles |
| station-service | 8082 | Charging stations, search and bay availability |
| booking-service | 8083 | Reservations, cost estimates and overlap checks |
| charging-service | 8084 | Live sessions, history, statistics and notifications |

Each backend service has its own MySQL database. A shared `common` module handles authentication, errors, health checks and service-to-service calls.

## Architecture

```mermaid
flowchart LR
  U[User] --> ALB[Application Load Balancer]
  subgraph EKS[Amazon EKS - private subnets]
    FE[frontend] --> US[user-service]
    FE --> SS[station-service]
    FE --> BS[booking-service]
    FE --> CS[charging-service]
    BS --> US
    BS --> SS
    CS --> BS
  end
  ALB -->|NodePort 30080| FE
  US & SS & BS & CS --> RDS[(Amazon RDS MySQL)]
```

## Delivery flow

```mermaid
flowchart LR
  TF[Terraform via Jenkins] --> AWS[AWS infrastructure]
  GH[GitHub] --> J[Jenkins CI]
  J --> S3[S3 artifacts]
  J --> ECR[Amazon ECR]
  GH -->|manifests| A[Argo CD]
  A --> K[Amazon EKS]
  ECR -->|images| K
```

## 1. Infrastructure (`terraform/`, `Jenkinsfile-terra`)

The pipeline provisions the VPC first, then passes its outputs to the EKS stack. Each stage runs `init` and `plan`, waits for approval, then applies.

| Component | Configuration |
|---|---|
| VPC | 2 public and 2 private subnets across 2 availability zones, internet gateway, regional NAT gateway |
| EKS | Private managed node group (2–4 nodes), API endpoint restricted to an admin CIDR, access entries |
| EKS add-ons | VPC CNI with network policy, Pod Identity Agent, EBS CSI driver, Metrics Server |
| ALB | Public load balancer forwarding HTTP to the frontend NodePort, restricted to a trusted CIDR |
| RDS | MySQL 8.4, private, encrypted storage, deletion protection |
| S3 | Terraform state with lock files (the same bucket stores build artifacts) |

The S3 bucket must exist before the first `terraform init`.

## 2. CI pipeline (`Jenkinsfile`)

| Stage | What happens |
|---|---|
| Checkout | Pulls the `main` branch from GitHub |
| Build | Maven (`mvn clean verify`) and npm build, in parallel |
| Code quality | SonarQube analysis of frontend and backend, waiting on the quality gate |
| Dependency scan | OWASP Dependency-Check report |
| Artifact backup | Service JARs and the frontend bundle uploaded to S3 |
| Docker build | Six images: MySQL, four services and frontend |
| Image scan | Trivy fails the build on HIGH or CRITICAL findings |
| Publish | Images pushed to Amazon ECR |

## 3. Kubernetes manifests (`manifests_EKS/`)

| File | Purpose |
|---|---|
| `00-namespace.yml` | `chargeway` namespace |
| `10-resource-quota.yml` | CPU, memory, pod and storage limits |
| `20-configmaps.yml` | Backend and frontend settings |
| `30-storageClass.yml` | Encrypted gp3 EBS storage class |
| `50-dply-applications.yml` | Deployments, Services, HPAs and PodDisruptionBudgets |
| `60-network-policies.yml` | Default-deny with explicit allow rules |
| `kustomization.yml` | Ties the manifests together |

Each of the five workloads starts with 2 replicas and scales to 5 at a 65% utilisation target. Startup, readiness and liveness probes are configured, and init containers hold back services until their dependencies are ready.

## 4. Deployment with Argo CD

Argo CD deploys the `manifests_EKS/` Kustomize directory from this repository to the `chargeway` namespace, keeping Git as the source of truth for the manifests.

Before the first sync:

1. Provision the infrastructure.
2. Create the application database user and databases on RDS (see `database/init.sql`).
3. Create the `chargeway-db` and `chargeway-app` Kubernetes secrets outside Git.
4. Set the RDS endpoint and ALB origin in `20-configmaps.yml`.

Then create an Argo CD application with these settings and sync it:

| Field | Value |
|---|---|
| Repository | `https://github.com/Apsana-Syed-281999/chargeway_project.git` |
| Revision | `main` |
| Path | `manifests_EKS` |
| Namespace | `chargeway` |

## Run locally

Requires Java 21, Maven 3.9+, Node.js 18+ and MySQL 8.

```bash
mysql -u root -p < database/local-dev-user.sql
mysql -u root -p < database/init.sql
./start-backend.sh                      # Windows: start-backend.cmd
cd frontend && npm install && npm run dev
```

Open http://localhost:5173.

## Future improvements

- Add unit and integration tests
- Use versioned image tags and let CI update the manifests
- Serve HTTPS through ACM
- Move secrets to AWS Secrets Manager
