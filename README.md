# 🚀 Implementation of the Entire Advanced CI/CD Pipeline with Major DevOps Tools

![DevOps Pipeline](https://imgur.com/WcCpKVU.png)

A comprehensive end-to-end CI/CD pipeline leveraging **Terraform**, **Ansible**, **Jenkins**, **SonarQube**, **JFrog**, **Docker**, **EKS**, **Prometheus**, and **Grafana**.

---

## Tech Stack

Based on the actual source in this repo (`pom.xml`, `Jenkinsfile`, `Dockerfile`, `deployment.yaml`/`service.yaml`/`namespace.yaml`/`secret.yaml`, `sonar-project.properties`):

| Layer | Tool / Service | Version / Notes |
|---|---|---|
| Language / Runtime | Java | `1.8` (`java.version` in `pom.xml`); Docker image base is `openjdk:8` (unpinned patch tag) |
| Application Framework | Spring Boot (`spring-boot-starter`, `-web`) | `2.2.0.RELEASE` (parent POM) |
| Build Tool | Maven | packaging `jar`, `maven-jar-plugin` 3.1.1, `maven-surefire-plugin` 2.22.2 |
| Coverage | JaCoCo (`jacoco-maven-plugin`) | 0.8.2 |
| Testing | JUnit, Spring Boot Test, Mockito (`mockito-junit-jupiter`) | JUnit 4.13.1 |
| Misc app deps | `org.kohsuke:github-api`, `org.twitter4j:twitter4j-core` | 1.99 / 3.0.6 |
| CI/CD | Jenkins Declarative Pipeline (`Jenkinsfile`), agent labeled `maven`, Maven pinned at `/opt/apache-maven-3.9.4` on the agent | Maven 3.9.4 |
| Code Quality | SonarQube/SonarCloud (`sonar-project.properties`, `waitForQualityGate()` in `Jenkinsfile`) | organization `satishketha01` |
| Artifact Repository | JFrog Artifactory (`Artifactory.newServer`, `maven-libs-release-local`) | — |
| Container | Docker (`docker.build`/`docker.withRegistry` in `Jenkinsfile`) | image `satishk.jfrog.io/satish-docker-local/sample_app:2.1.2` |
| Deployment | Helm (`helm install sample-app sample-app-1.0.1`) | chart packaged as `sample-app-1.0.1.tgz` (present in repo) |
| Orchestration | Kubernetes manifests: `namespace.yaml`, `secret.yaml` (`dockerconfigjson`), `deployment.yaml`, `service.yaml` (NodePort 30082) | apiVersion `v1`/`apps/v1` |
| Cloud (target) | AWS EKS, provisioned per `Steps/step10.md` via a community `terraform-aws-modules/eks/aws` example | no actual `.tf` files are committed in this repo — Terraform/Ansible steps in `Steps/*.md` are narrative/example snippets only |
| Monitoring | Prometheus + Grafana via Helm (`prometheus-community`, `grafana` chart repos), per `Steps/step12.md` | — |

> Discrepancies found: (1) `deployment.yaml` originally hardcoded what appear to be **live Twitter/X API credentials** (`CONSUMER_KEY`, `CONSUMER_SECRET`, `ACCESS_TOKEN`, `ACCESS_TOKEN_SECRET`) as plaintext env values — unlike this repo's other placeholder secrets (e.g. `secret.yaml`'s empty `.dockerconfigjson`), these were not obviously fake, so they have been **redacted to `ChangeMe-*` placeholders** before this repo was made public. Use a real Kubernetes `Secret` (or External Secrets) for these values instead of plaintext `env.value` in a Deployment spec. (2) Despite the README describing Terraform + Ansible provisioning of the Jenkins/EKS infrastructure, no `.tf` or Ansible playbook files are actually committed to this project folder — those steps are documented as narrative walkthroughs in `Steps/*.md` with illustrative snippets only.

## 🧩 Pipeline Architecture Overview

> Below is a step-by-step implementation breakdown of the complete DevOps CI/CD process.

<details>
<summary><strong>🔧 Step 1: Infrastructure Provisioning (Terraform)</strong></summary>

- Provisioned **VPC**, **Security Groups**, **Ansible Controller**, **Jenkins Master**, and **Agent Instances** using Terraform.  
🔗 [Step Details](https://github.com/NotHarshhaa/DevOps-Projects/blob/master/DevOps-Project-06/Steps/step1.md#L1)

</details>

<details>
<summary><strong>🔐 Step 2: SSH Configuration</strong></summary>

- Set up password-less authentication between Ansible Controller and Agent nodes.  
🔗 [Step Details](https://github.com/NotHarshhaa/DevOps-Projects/blob/master/DevOps-Project-06/Steps/step2.md#L1)

</details>

<details>
<summary><strong>⚙️ Step 3: Jenkins Setup (Ansible)</strong></summary>

- Configured Jenkins Master and Agent nodes.  
- Agent configured as **Maven Build Server**.  
🔗 [Step Details](https://github.com/NotHarshhaa/DevOps-Projects/blob/master/DevOps-Project-06/Steps/step3.md#L1)

</details>

<details>
<summary><strong>🔗 Step 4: Jenkins Master-Agent Integration</strong></summary>

- Connected Jenkins Master to Agent with credentials.  
🔗 [Step Details](https://github.com/NotHarshhaa/DevOps-Projects/blob/master/DevOps-Project-06/Steps/step4.md#L1)

</details>

<details>
<summary><strong>🌐 Step 5: GitHub Integration</strong></summary>

- Added GitHub credentials.  
- Created **Multibranch Pipeline Job**.  
🔗 [Step Details](https://github.com/NotHarshhaa/DevOps-Projects/blob/master/DevOps-Project-06/Steps/step5.md#L1)

</details>

<details>
<summary><strong>🚨 Step 6: Webhook Trigger Setup</strong></summary>

- Configured GitHub webhook trigger using **Multibranch Scan Webhook Trigger Plugin**.  
🔗 [Step Details](https://github.com/NotHarshhaa/DevOps-Projects/blob/master/DevOps-Project-06/Steps/step6.md#L1)

</details>

<details>
<summary><strong>🧪 Step 7: SonarQube Integration</strong></summary>

- Generated access token in SonarCloud.  
- Installed SonarQube scanner plugin.  
- Added SonarQube server and scanner to Jenkins.  
- Configured `sonar-project.properties`.  
- Added **code quality**, **unit test**, and **build** stages in `Jenkinsfile`.  
🔗 [Step-by-step Setup](https://github.com/NotHarshhaa/DevOps-Projects/blob/master/DevOps-Project-06/Steps/step7.md#L3)

</details>

<details>
<summary><strong>📦 Step 8: JFrog Artifactory Integration</strong></summary>

- Configured JFrog credentials.  
- Installed Artifactory plugin in Jenkins.  
🔗 [Details](https://github.com/NotHarshhaa/DevOps-Projects/blob/master/DevOps-Project-06/Steps/step8.md#L1)

</details>

<details>
<summary><strong>🐳 Step 9: Docker Image & Push to JFrog</strong></summary>

- Built Docker image from `.jar`.  
- Pushed to JFrog Artifactory using **Docker Pipeline Plugin**.  
- Added **Docker Build & Publish** stage to Jenkinsfile.  
🔗 [Details](https://github.com/NotHarshhaa/DevOps-Projects/blob/master/DevOps-Project-06/Steps/step9.md#L1)

</details>

<details>
<summary><strong>☸️ Step 10: EKS Cluster Setup</strong></summary>

- Created **EKS cluster** via Terraform.  
- Installed `kubectl` and AWS CLI in Jenkins slave.  
- Configured Kube credentials using:
  ```
  aws eks update-kubeconfig --region <region_name> --name <cluster_name>
  ```

🔗 [Details](https://github.com/NotHarshhaa/DevOps-Projects/blob/master/DevOps-Project-06/Steps/step10.md#L3)

</details>

<details>
<summary><strong>🚀 Step 11: Kubernetes Deployment</strong></summary>

- Pulled Docker image using Kubernetes secrets.  
- Deployed it to EKS cluster using **Deployment** and **Service** resources.  
- Exposed via LoadBalancer.  
🔗 [Details](https://github.com/NotHarshhaa/DevOps-Projects/blob/master/DevOps-Project-06/Steps/step11.md#L1)

</details>

<details>
<summary><strong>📊 Step 12: Monitoring (Prometheus & Grafana)</strong></summary>

- Added Prometheus Helm repo.  
- Enabled monitoring in EKS cluster.  
- Changed Prometheus and Grafana services to `LoadBalancer` for browser access.  
🔗 [Details](https://github.com/NotHarshhaa/DevOps-Projects/blob/master/DevOps-Project-06/Steps/step12.md#L1)

</details>

---

## 👨‍💻 Author & Community

This project is maintained by **[Harshhaa](https://github.com/NotHarshhaa)** 🚀

### 💬 Connect with Me:

- 🐙 **GitHub**: [@NotHarshhaa](https://github.com/NotHarshhaa)  
- 📝 **Blog**: [ProDevOpsGuy](https://blog.prodevopsguytech.com)  
- 💬 **Telegram**: [Join Community](https://t.me/prodevopsguy)  
- 👔 **LinkedIn**: [Harshhaa Vardhan Reddy](https://www.linkedin.com/in/harshhaa-vardhan-reddy/)

---

## ⭐ Support the Project

If you found this helpful:

- ⭐ Star this repo  
- 🔁 Share it with your peers  
- ✅ Follow for more DevOps content  

---

## 📢 Stay Updated

![Follow Me](https://imgur.com/2j7GSPs.png)
