# Hi, I'm Narendra Ghule 👋

### Lead DevOps & Platform Engineer · Pune, India

I build **GitOps delivery pipelines, multi-environment Kubernetes platforms and developer self-service portals** on AWS and GCP.
I've spent 9+ years in IT, 8+ of them building, automating and supporting production cloud workloads. I enjoy removing manual work from releases and making platforms that are safe, auditable and cheap to run.

![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?logo=googlecloud&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?logo=argo&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Backstage](https://img.shields.io/badge/Backstage-9BF0E1?logo=backstage&logoColor=black)

---

## 📈 Impact at a glance

| Result | How |
|---|---|
| **60% faster releases** | Moved Jenkins CI/CD jobs to GitHub Actions workflows with better security, maintainability and self-service |
| **70% faster deployments** | Replaced manual deployment steps with GitOps on ArgoCD and two custom Config Management Plugins |
| **80% faster provisioning** | Replaced manual infrastructure setup with reusable Terraform modules |
| **Self-service platform** | Built a Backstage portal for day-to-day operations, GitOps actions and ArgoCD health across environments |
| **Lower cloud cost** | Rightsized AWS and Amazon EKS capacity to match real usage without hurting availability |
| 🏆 **STAR Award** | Synechron, February 2026 and September 2026 |

---

## 🏗️ How I build delivery platforms

This is the GitOps model I run in production across four environments:

```mermaid
flowchart LR
    Dev[Developer] -->|push / PR| GH[GitHub repo]
    GH -->|CI: build, test, SonarQube, scan| GHA[GitHub Actions]
    GHA -->|image| REG[(Container registry)]
    GHA -->|bump Helm values| CFG[GitOps config repo]
    BS[Backstage portal] -->|self-service actions| CFG
    CFG --> ARGO[ArgoCD]
    SSM[(AWS SSM Parameter Store)] -->|params at deploy time| CMP[Custom CMP plugin]
    CMP --> ARGO
    ARGO --> EKS[Amazon EKS · 4 environments]
    EKS -.metrics.-> PROM[Prometheus / Grafana]
    EKS -.logs.-> OS[OpenSearch]
    ARGO -.health.-> BS
```

**What's special about it**

- 🔐 **Config stays out of Git:** a custom ArgoCD Config Management Plugin reads parameters from AWS SSM Parameter Store while it renders manifests.
- ⏱️ **Hundreds of CronJobs, one sync:** a second CMP templates and deploys hundreds of Kubernetes CronJobs together instead of keeping copy-pasted manifests.
- 🧭 **Self-service:** engineers run routine GitOps operations and check ArgoCD application health from Backstage, without opening tickets.
- 📊 **Observability built in:** Prometheus and Grafana handle metrics, dashboards and alerting, and OpenSearch handles log search.

---

## 💼 Experience

<details open>
<summary><b>Lead – IT Operations (DevOps & Platform Engineering)</b> · Synechron · Jun 2025 – Present</summary>

- Led the move from Jenkins to **GitHub Actions** and cut release time by 60%.
- Brought **ArgoCD** into existing Helm-based environments for declarative, auditable and repeatable releases.
- Built two **custom ArgoCD CMPs**: one injects SSM parameters at deploy time, and one templates hundreds of CronJobs into a single sync.
- Built a **Backstage** developer portal with GitOps actions and ArgoCD monitoring across environments.
- Run **Prometheus, Grafana and OpenSearch** observability for proactive monitoring and faster troubleshooting.
- Support production **AWS and Amazon EKS** across four environments and own end-to-end releases with development and QA teams.
- Use **AI-assisted development** to write and review scripts, workflows, plugins and portal components faster.
</details>

<details>
<summary><b>DevOps Consultant – Cloud</b> · Pentagon System and Services · Sep 2022 – May 2025</summary>

- Designed standard CI/CD pipelines for client workloads on **AWS and GCP** using Jenkins, CodeBuild, CodeDeploy and GitHub.
- Added **SonarQube quality gates** with blocker-violation profiles so bad builds fail early.
- Provisioned infrastructure with **Terraform** and automated configuration with **Ansible**.
- Ran containerized microservices on **Docker, ECS, EKS and GKE**.
- Set up separate **dev, staging and prod** environments, with auto scaling and rightsizing for cost and availability.
- Advised partners and customers on architecture, code reviews, DevOps and ALM practices.
</details>

<details>
<summary><b>Senior Specialist – Cloud / Cloud Specialist</b> · Pentagon System and Services · Feb 2018 – Aug 2022</summary>

- Administered production AWS across many client accounts: EC2, S3, IAM, VPC, RDS, ELB, CloudFront and Route 53.
- Wrote **reusable Terraform modules** that cut average deployment time by 80%.
- Built a **Python tool** that automates CloudWatch log retrieval for customer reports.
- Set up CloudWatch-agent monitoring with custom plugins, ran security audits, and tuned cost and performance.
</details>

<details>
<summary><b>Executive – Business Development (Cloud)</b> · Pentagon System and Services · Jul 2017 – Jan 2018</summary>

- Advised customers on AWS and Azure architecture, including SAP S/4HANA hosting, and led **AWS Well-Architected reviews**.
</details>

---

## 🎓 Certifications

![AWS DevOps Engineer – Professional](https://img.shields.io/badge/AWS-DevOps_Engineer_Professional-FF9900?logo=amazonaws&logoColor=white)
![AWS Security – Specialty](https://img.shields.io/badge/AWS-Security_Specialty-FF9900?logo=amazonaws&logoColor=white)
![GCP Professional Cloud DevOps Engineer](https://img.shields.io/badge/Google_Cloud-Professional_Cloud_DevOps_Engineer-4285F4?logo=googlecloud&logoColor=white)
![HashiCorp Terraform Associate](https://img.shields.io/badge/HashiCorp-Terraform_Associate_003-844FBA?logo=terraform&logoColor=white)

---

## 🛠️ Tech stack

| Area | Tools |
|---|---|
| **Cloud: AWS** | EC2, EKS, ECS, S3, IAM, VPC, RDS, ELB, CloudFront, Route 53, CloudWatch, SSM Parameter Store, CodeBuild, CodeDeploy |
| **Cloud: GCP** | GKE, Compute Engine, Cloud Build, Artifact Registry, Cloud Deploy, Cloud Storage, VPC, IAM, Cloud Monitoring & Logging |
| **GitOps & Containers** | Kubernetes, ArgoCD (custom CMP plugins), Helm, Docker |
| **CI/CD** | GitHub Actions, Jenkins, AWS CodeBuild / CodeDeploy, SonarQube |
| **IaC & Automation** | Terraform, Ansible, Python, Shell |
| **Developer Platform** | Backstage |
| **Observability** | Prometheus, Grafana, OpenSearch, Amazon CloudWatch |
| **Security** | IAM policy design, encryption, security audits, AWS Well-Architected reviews |
| **Operations** | Incident & problem management, RCA, change & release management, on-call, backup & DR |
| **OS** | Linux (RHEL, CentOS, Ubuntu), Windows |

---

## 🌱 What I'm focused on now

- Making platform engineering easier with **internal developer portals** (Backstage) and **GitOps** at scale
- Using **AI-assisted engineering** to cut operational toil: automated triage, runbooks and pipeline authoring
- Making **Kubernetes cost efficient** through rightsizing and capacity planning on EKS

---

## 🎓 Education

- **M.M.S.** · Chetana's R.K. Institute of Management & Research, Mumbai University · 2017
- **B.E. (Information Technology)** · D.Y. Patil College of Engineering, Pune University · 2015

---

## 📫 Let's connect

[![Email](https://img.shields.io/badge/Email-nrghule%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:nrghule@gmail.com)
![Location](https://img.shields.io/badge/Location-Pune%2C_India-555?logo=googlemaps&logoColor=white)

Open to conversations about **platform engineering, GitOps, Kubernetes and cloud cost optimization**.
