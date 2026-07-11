# Practice Module — Implementation of the Entire Advanced CI/CD Pipeline with Major DevOps Tools

A hands-on lab to reproduce the real, committed part of this pipeline: a Spring Boot app built by Maven, quality-gated by SonarQube, published to JFrog Artifactory as both a JAR and a Docker image, then deployed to Kubernetes (EKS) with Helm and observed with Prometheus/Grafana. The Terraform/Ansible infrastructure-provisioning steps described in `Steps/step1.md`-`step4.md` are narrative only in this repo (no `.tf`/playbook files are committed), so this lab treats a cluster + Jenkins agent as already available and focuses on the parts you can actually run from the files here.

## Prerequisites

- A Kubernetes cluster (kind/minikube for local practice, or a real EKS cluster for the full experience) with `kubectl` configured
- Helm 3
- Docker
- A Jenkins instance with a Maven-labeled agent, Maven 3.9.4 available at a known path, the SonarQube Scanner plugin, the Artifactory plugin, and the Docker Pipeline plugin
- A SonarCloud (or self-hosted SonarQube) account/org
- A JFrog Artifactory instance (or the free JFrog Cloud tier) with a `maven-libs-release-local` repo and a Docker local repo

## Part A — Build and test the app locally

1. `cd DevOps-Project-06`
2. `mvn clean package -Dmaven.test.skip=true` — confirm it produces `target/demo-workshop-2.1.2.jar`
3. `mvn test` and then check `target/site/jacoco/jacoco.xml` was generated — this is the coverage report `sonar-project.properties` expects at `sonar.coverage.jacoco.xmlReportPaths`.
4. Run it: `java -jar target/demo-workshop-2.1.2.jar` and confirm `http://localhost:8000/` (per `application.properties`'s `server.port=8000`) returns the "This is the sample DevOps Project" string.

**Checkpoint:** the JAR builds, tests pass, and JaCoCo produces a report before any Jenkins/cloud infrastructure is involved.

## Part B — Wire up SonarQube quality gate

1. Update `sonar-project.properties` with your own `sonar.organization`/`sonar.projectKey` (the committed values point at the original author's SonarCloud org).
2. In Jenkins, configure a SonarQube server connection named to match `withSonarQubeEnv('satish-sonarqube-server')` (or edit the `Jenkinsfile` to use your own name) and a scanner tool named to match `tool 'satish-sonarqube-scanner'`.
3. Run the `SonarQube analysis` + `Quality Gate` stages from the `Jenkinsfile` manually first: `sonar-scanner` from the CLI against your local build.

**Checkpoint:** your SonarCloud/SonarQube project shows an analysis with a Passed quality gate before you let Jenkins gate the pipeline on it.

## Part C — Publish JAR to Artifactory and build/push the Docker image

1. Update the `Jenkinsfile`'s `registry` and `imageName` variables to point at your own JFrog instance/repo instead of `satishk.jfrog.io`.
2. Add a Jenkins credential `jfrog_cred` for your Artifactory user.
3. Run the `build` stage (`mvn clean deploy -Dmaven.test.skip=true`) and confirm the JAR lands under `jarstaging/` locally, then the `Jar Publish` stage uploads it to `maven-libs-release-local`.
4. Confirm the Dockerfile's `ADD` path matches your build output: `ADD jarstaging/com/satish/demo-workshop/2.1.2/demo-workshop-2.1.2.jar sample_app.jar` — this only works because the `dev` `distributionManagement` repository in `pom.xml` points Maven's `deploy` goal at `file://jarstaging`.
5. Run the `Docker Build`/`Docker Publish` stages and confirm the tagged image lands in your registry.

**Checkpoint:** `docker pull <your-registry>/sample_app:2.1.2` succeeds from a separate machine, proving the push actually completed.

## Part D — Deploy to Kubernetes with Helm

1. `kubectl apply -f namespace.yaml`
2. Create your own `.dockerconfigjson` for pulling from your private registry and populate `secret.yaml`'s `data` field with it (base64-encoded), then `kubectl apply -f secret.yaml`.
3. Edit `deployment.yaml`'s `image:` to your own pushed tag, and replace the `ChangeMe-*` Twitter API env values with your own credentials supplied via a real `Secret` (do not hardcode them in the Deployment spec — see Review Question 2).
4. `kubectl apply -f deployment.yaml -f service.yaml`, or use the Helm chart: `helm install sample-app sample-app-1.0.1.tgz` (this is the exact command the `Jenkinsfile`'s `Deploy` stage runs).
5. `kubectl get pods -n sample-app` and `kubectl get svc -n sample-app` — the Service is `NodePort` on `30082`.

**Checkpoint:** `curl http://<node-ip>:30082/` returns the sample app's response, and `curl http://<node-ip>:30082/trends?placeid=1&count=5` exercises the Twitter-trends endpoint (it will return a stub `{"test":"MyTweet"}` if your Twitter credentials aren't valid — read `RepositoryDetailsController.java`'s catch block to see why).

## Part E — Monitoring

1. `helm repo add prometheus-community https://prometheus-community.github.io/helm-charts && helm repo add grafana https://grafana.github.io/helm-charts && helm repo update`
2. `helm install prometheus prometheus-community/prometheus`
3. `helm install grafana grafana/grafana --set service.type=LoadBalancer` (or use `kubectl port-forward svc/grafana 3000:80` instead of a public LoadBalancer, which is the safer option for a lab)
4. Add Prometheus as a Grafana data source and import a Kubernetes dashboard (e.g. ID `315`).

**Checkpoint:** Grafana shows live CPU/memory metrics for the `sample-app` pod.

## Clean up

Tear down in this order:

1. `helm uninstall grafana prometheus` (or `helm uninstall sample-app` if deployed via Helm)
2. `kubectl delete -f service.yaml -f deployment.yaml -f secret.yaml -f namespace.yaml` (deleting the namespace also removes anything left inside it)
3. Delete the pushed image tags from your Artifactory Docker repo and the JAR from `maven-libs-release-local`
4. If you provisioned a real EKS cluster for this: `terraform destroy` (or `eksctl delete cluster`), and confirm the associated VPC/NAT Gateway/ELBs are gone in the AWS console
5. Remove the Jenkins credentials (`jfrog_cred`) and SonarQube token if created solely for this lab

## Review Questions

1. `deployment.yaml` as originally committed to this public collection hardcoded plaintext Twitter API credentials directly in the container spec's `env.value` fields. Even with a proper Kubernetes `Secret` and `envFrom`, what's still exposed to anyone who can run `kubectl describe pod` or `kubectl get pod -o yaml` in that namespace, and what would you use instead (consider mounting as a file, or a secrets manager with IRSA)?
2. The Dockerfile does `ADD jarstaging/.../demo-workshop-2.1.2.jar` — a path that only exists because Maven's `deploy` goal was configured to write to a local `file://jarstaging` repo instead of a real remote one. Why is baking the JFrog "publish" and "docker build" steps together like this fragile compared to pulling the already-published artifact from Artifactory in a separate stage?
3. The `Jenkinsfile` runs `mvn clean deploy -Dmaven.test.skip=true` in the `build` stage, then a *separate* `test` stage runs `mvn surefire-report:report`. Why does skipping tests during `deploy` but generating a surefire report afterward not actually give you test coverage protection before the artifact is published?
4. The Quality Gate stage calls `waitForQualityGate()` with a 1-hour timeout and aborts the pipeline on failure — but the `Jar Publish` and `Docker Build`/`Publish` stages run in the same pipeline. What's the operational validation you'd want to add to guarantee a failed quality gate can never let a Docker image reach the registry?
5. `service.yaml` uses a fixed `NodePort: 30082` in a single-replica Deployment (`replicas: 1`). What actually happens to in-flight requests during a rolling update or pod crash, given there's no readiness probe defined in `deployment.yaml`?
6. Why does the `Jenkinsfile` pin the Maven install path (`/opt/apache-maven-3.9.4/bin`) directly in the `environment` block instead of using Jenkins' Global Tool Configuration (as the README's Step 3 describes doing on the agent)? What's the tradeoff between pipeline-as-code portability and relying on agent-level tool configuration?
