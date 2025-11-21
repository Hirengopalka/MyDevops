# MyDevops
Devops Project By Me
What is Devops ?
# What is DevOps — explained clearly, step-by-step

DevOps is a set of practices, culture, and tools that unify **software development (Dev)** and **IT operations (Ops)** so teams can build, test, and release software faster, more reliably, and with better quality. Below I’ll break it down into digestible sections: principles, practices, common tools, a sample workflow, concrete examples, KPIs, and a learning roadmap.

---

## 1) Core idea (in one line)

**DevOps = culture + automation + measurement + sharing.**
It encourages collaboration between developers and operations, automates repetitive tasks (builds, tests, deploys), continuously measures system health, and shares knowledge across teams.

---

## 2) Key principles (the mindset)

* **Collaboration & shared responsibility:** Dev and Ops share goals (uptime, features, speed). No blame — only shared ownership.
* **Automation first:** Automate builds, tests, deployments, infra provisioning, and monitoring.
* **Continuous everything:** Continuous Integration (CI), Continuous Delivery/Deployment (CD), Continuous Testing, Continuous Monitoring.
* **Small, frequent changes:** Ship small increments to reduce risk.
* **Infrastructure as Code (IaC):** Treat infra like software — version it, review it, test it.
* **Measure and learn:** Use metrics, logs, and alerts to learn and improve.
* **Security by design (DevSecOps):** Integrate security checks into pipelines.

---

## 3) Core practices (what teams actually do)

* **Source control**: Everything (app code, infra code, config) in Git.
* **CI (Continuous Integration)**: Every commit triggers automated build + tests.
* **CD (Continuous Delivery/Deployment)**: Automate releasing to staging/production; in Delivery a human may approve production, in Deployment it’s automatic.
* **Automated testing**: Unit, integration, contract, end-to-end tests in pipelines.
* **Infrastructure as Code**: Terraform / CloudFormation / Pulumi to create infra reproducibly.
* **Configuration management**: Ansible/Chef/Puppet for server state or use container images.
* **Containers & orchestration**: Docker + Kubernetes for packaging and running apps.
* **Observability**: Logging (ELK/EFK), metrics (Prometheus), tracing (Jaeger), dashboards (Grafana).
* **Feature flags & canaries**: Gradual rollout and quick rollback.
* **ChatOps**: Integrate ops into chat (Slack/MS Teams) for commands/alerts.

---

## 4) Common tools by category

* **Source control**: Git, GitHub, GitLab, Bitbucket
* **CI/CD**: GitHub Actions, GitLab CI, Jenkins, CircleCI, Azure Pipelines
* **IaC**: Terraform, AWS CloudFormation, Pulumi
* **Config management**: Ansible, SaltStack
* **Containers**: Docker (build images), Podman
* **Orchestration**: Kubernetes, Docker Swarm, Nomad
* **Monitoring/Observability**: Prometheus, Grafana, ELK (Elasticsearch+Logstash+Kibana), Loki, Jaeger
* **Security / SCA / SAST**: Snyk, Trivy, SonarQube, OWASP ZAP
* **Artifact / registry**: Docker Hub, GitHub Packages, Harbor, Nexus

---

## 5) A typical DevOps workflow (step-by-step)

1. Developer creates a feature branch and pushes code to Git.
2. Push triggers CI pipeline:

   * Checkout code
   * Build (compile / docker build)
   * Run unit tests, static analysis (linting, security scans)
   * Build artifacts (Docker image) and push to registry
3. Pipeline deploys to staging (automated) and runs integration/e2e tests.
4. If tests pass and approvals (if any) are done, CD deploys to production (blue/green or canary).
5. Monitoring & alerts detect issues. If rollback needed, pipeline performs it.
6. Postmortem / blameless retrospective for continuous improvement.

---

## 6) Concrete examples

### Docker build & run (basic)

```bash
# build
docker build -t myapp:1.0 .

# run locally
docker run --rm -p 8080:8080 myapp:1.0
```

### Simple GitHub Actions CI (build, test, push Docker)

```yaml
name: CI

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up JDK
        uses: actions/setup-java@v4
        with: distribution: 'temurin', java-version: '17'
      - name: Build and test
        run: ./gradlew build
      - name: Build Docker image
        run: docker build -t ghcr.io/${{ github.repository_owner }}/myapp:${{ github.sha }} .
      - name: Push image
        uses: docker/login-action@v3
        with: registry: ghcr.io, username: ${{ github.actor }}, password: ${{ secrets.GITHUB_TOKEN }}
      - run: docker push ghcr.io/${{ github.repository_owner }}/myapp:${{ github.sha }}
```

### Terraform snippet (provision an AWS EC2 instance)

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "web" {
  ami           = "ami-0abcdef1234567890"
  instance_type = "t3.micro"
  tags = { Name = "example-web" }
}
```

---

## 7) Observability & incident flow (short)

* **Logs** → centralized (e.g., ELK/Loki)
* **Metrics** → Prometheus + Grafana dashboards (CPU, latency, error rate)
* **Tracing** → Jaeger for request flows
* **Alerting** → Alertmanager or PagerDuty
* **Incident response** → Pager alerts → runbook → rollback/patch → postmortem

---

## 8) Security in DevOps (DevSecOps)

* Shift-left security: scan dependencies during CI (SCA), static code analysis (SAST), dynamic scans in staging (DAST).
* Use secrets management (HashiCorp Vault, AWS Secrets Manager).
* Enforce RBAC, least privilege for cluster & cloud roles.
* Automate patching and vulnerability remediation in pipelines.

---

## 9) Metrics & KPIs to measure success

* **Deployment frequency**: How often you deploy to production.
* **Lead time for changes**: Time from commit to production.
* **Change failure rate**: Percent of deployments causing failures.
* **Mean time to recovery (MTTR)**: Time to restore service.
* **Error rates / latency / SLA compliance**.

These are the DORA metrics — they indicate high-performing teams.

---

## 10) Best practices & anti-patterns

**Best practices**

* Keep pipelines fast and reliable.
* Test infra changes in non-prod first.
* Use immutable infrastructure (replace instead of patch).
* Keep secrets out of code; use vaults.
* Write small commits and PRs; review/automate code review.
* Implement feature flags for risky releases.

**Anti-patterns**

* Manual deployments and one-person knowledge silos.
* Long-lived branches and huge PRs.
* Treating infra as “click ops” only (no versioning).
* No rollback plan.

---

## 11) Learning roadmap (practical, step-by-step)

**Beginner (1–2 months)**

* Learn Git basics (clone, branch, merge, PR).
* Learn Linux command line and basic networking.
* Learn Docker: build images, run containers.
* Basic CI: create a simple GitHub Actions or GitLab CI pipeline.

**Intermediate (2–4 months)**

* Learn Kubernetes basics: pods, deployments, services.
* Learn Terraform basics for IaC.
* Create a full CI/CD pipeline that builds an app, runs tests, and deploys to a Kubernetes cluster (Minikube / Kind / GKE free tier).
* Learn Prometheus + Grafana basics for monitoring.

**Advanced (ongoing)**

* Learn cluster-level security (RBAC, network policies).
* Practice canary deploys, blue/green.
* Learn advanced Terraform (modules, state, workspaces).
* Learn SRE practices: SLIs, SLOs, error budgets.
* Build end-to-end projects and maintain them.

---

## 12) Example mini-project (putting it together)

Goal: Deploy a simple web app with CI/CD and monitoring.

1. Create a simple Node/Flask app in Git.
2. Dockerize it and push image to registry.
3. Write GitHub Actions to run tests, build and push image.
4. Use Terraform to provision Kubernetes cluster (or use managed like GKE/EKS).
5. Use Helm or k8s manifests to deploy app.
6. Add Prometheus & Grafana, create dashboard for latency and error rate.
7. Add a GitHub Action job to run security scans (Trivy/Snyk) on the image.

---

## 13) Career paths & roles related to DevOps

* DevOps Engineer — builds pipelines, automates infra, deploys apps.
* Platform Engineer — builds internal PaaS/platform for developers.
* SRE (Site Reliability Engineer) — focuses on reliability, SLIs/SLOs, incidents.
* Cloud/Infrastructure Engineer — IaC, cloud architecture.
* DevSecOps Engineer — embeds security into DevOps.



## 14) Quick checklist to start applying DevOps at your workplace

* Put all code and infra in Git.
* Create a simple CI pipeline for builds & tests.
* Dockerize apps.
* Create a repeatable deployment process (CD).
* Add basic monitoring and alerts.
* Run blameless postmortems after incidents.

