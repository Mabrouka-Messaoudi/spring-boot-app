<div align="center">

# 🚀 Spring Boot CI/CD Pipeline on AWS

### Jenkins · SonarQube · Docker · Argo CD · Kubernetes (minikube)

**A fully automated, GitOps-based pipeline: from `git push` to running pods, with zero manual steps.**

![Jenkins](https://img.shields.io/badge/Jenkins-CI-D24939?logo=jenkins&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-Quality%20Gate-4E9BCD?logo=sonarqube&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Hub-2496ED?logo=docker&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-GitOps-EF7B4D?logo=argo&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-minikube-326CE5?logo=kubernetes&logoColor=white)
![Java](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)

</div>

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Objectives](#-objectives)
3. [Architecture](#-architecture)
4. [Tech Stack](#-tech-stack)
5. [Repository Structure](#-repository-structure)
6. [Prerequisites](#-prerequisites)
7. [Step-by-Step Setup](#-step-by-step-setup)
8. [Pipeline Deep Dive](#-pipeline-deep-dive)
9. [GitOps with Argo CD](#-gitops-with-argo-cd)
10. [Verification and Results](#-verification-and-results)
11. [Accessing the Application](#-accessing-the-application)
12. [Security Considerations](#-security-considerations)
13. [Challenges and Lessons Learned](#-challenges-and-lessons-learned)
14. [Troubleshooting](#-troubleshooting)
15. [Cost and Cleanup](#-cost-and-cleanup)
16. [Future Improvements](#-future-improvements)
17. [Author](#-author)

---

## 📖 Project Overview

This project implements an end-to-end **CI/CD pipeline** for a Spring Boot application, hosted entirely on **one AWS EC2 instance**.

A single `git push` triggers the following chain, with no human intervention:

1. **Jenkins** checks out the code and launches a disposable Docker build agent.
2. The app is **built and unit-tested** with Maven (JDK 21).
3. **SonarQube** analyses the code and enforces a quality gate.
4. A **Docker image** is built and pushed to Docker Hub, tagged with the build number.
5. Jenkins **updates the image tag** in the Kubernetes manifest and commits it back to Git.
6. **Argo CD** detects the Git change and syncs it to the **minikube** cluster.
7. Kubernetes performs a **rolling update** of the application pods.

> **Key idea:** Jenkins does CI only. It never touches the cluster. Delivery is handled by Argo CD, which pulls the desired state from Git (the GitOps model).

---

## 🎯 Objectives

- Automate the full software delivery lifecycle (build, test, scan, package, deploy).
- Practice **GitOps**: Git as the single source of truth for the cluster state.
- Use **ephemeral Docker build agents**, so builds are clean and reproducible.
- Enforce **code quality** with a SonarQube quality gate before an image is published.
- Run a realistic DevOps toolchain on a **single, low-cost EC2 instance**.

---

## 🏗 Architecture

![Architecture](docs/images/architecture.gif)

### Flow, step by step

| Step | Action | From → To |
|:---:|---|---|
| 1 | Developer pushes code | Developer → GitHub |
| 2 | Jenkins checks out the repo, then starts the build agent | GitHub → Jenkins → Docker agent |
| 3 | `mvn clean package` (JDK 21, unit tests) | Docker agent |
| 4 | `mvn sonar:sonar`, scan results sent | Docker agent → SonarQube |
| 5 | `docker build` and `docker push` (tag = `<BUILD_NUMBER>`) | Docker agent → Docker Engine → Docker Hub |
| 6 | `sed` updates the image tag in `k8s/deployment.yml`, then commit and push | Docker agent → GitHub |
| 7 | Argo CD pulls the `k8s/` manifests | GitHub → Argo CD |
| 8 | Argo CD syncs the cluster | Argo CD → Kubernetes |
| 9 | Kubernetes pulls the new image | Docker Hub → minikube |
| 10 | Traffic reaches the pods through the Service | Service → Pods |

### Infrastructure details

| Component | Value |
|---|---|
| Cloud provider | AWS |
| Instance name | `jenkins-server` |
| OS | Ubuntu 24.04 LTS |
| Instance type | `m7i-flex.large` |
| Storage | 20 GB gp3 |
| Region / AZ | `us-east-1` / `us-east-1a` |
| Provisioning | `launch-ec2.sh` (AWS CLI script) |
| Security group | Ports `22`, `8080`, `9000` open to **my IP only** |
| Kubernetes | minikube v1.37, single node, Docker driver, 2 CPU, 3 GB RAM |

---

## 🧰 Tech Stack

| Tool | Version | Role | Port |
|---|---|---|:---:|
| Spring Boot | Java 21 | Sample application | 8080 |
| Maven | 3.9.9 | Build and test | n/a |
| Jenkins | 2.580.x | CI server | 8080 |
| SonarQube Community Build | v26.1 | Static analysis and quality gate | 9000 |
| Docker / Docker Hub | n/a | Image build and registry | n/a |
| Argo CD | v3.4.4 (operator install) | GitOps continuous delivery | 8443 (port-forward) |
| minikube | v1.37 | Single-node Kubernetes | n/a |

**Jenkins plugins:** Docker Pipeline, SonarQube Scanner for Jenkins (2.19.x), Git.

---

## 📂 Repository Structure

```text
spring-boot-app/
├── Jenkinsfile            # Declarative pipeline: all CI stages
├── Dockerfile.agent       # Ephemeral build agent (Maven 3.9.9 + JDK 21 + Docker CLI)
├── Dockerfile             # Application image
├── k8s/
│   ├── deployment.yml     # Deployment: 2 replicas, containerPort 8080
│   └── service.yml        # Service: NodePort, port 80 -> 8080
├── pom.xml                # Maven build + Sonar configuration
├── src/                   # Spring Boot source code
└── docs/images/           # Screenshots used in this README
```

<!-- TODO: adjust the tree if your layout differs -->

| File | Purpose |
|---|---|
| `Jenkinsfile` | Defines the six pipeline stages |
| `Dockerfile.agent` | Builds the disposable agent so no tools are installed on the Jenkins host |
| `Dockerfile` | Packages the compiled JAR into the runtime image |
| `k8s/deployment.yml` | Desired state of the app. The image tag in it is rewritten by Jenkins. |
| `k8s/service.yml` | Exposes the app inside and outside the cluster (NodePort) |

---

## ✅ Prerequisites

| Requirement | Notes |
|---|---|
| AWS account | With rights to create EC2 instances and security groups |
| AWS CLI | Configured locally (used by `launch-ec2.sh`) |
| GitHub account | Repo with write access for Jenkins (token) |
| Docker Hub account | Access token for pushing images |
| Browser | To reach Jenkins, SonarQube and Argo CD |

---

## 🛠 Step-by-Step Setup

> Replace every `<placeholder>` with your own value.

### Step 1: Launch the EC2 instance

```bash
chmod +x launch-ec2.sh
./launch-ec2.sh
```

The script creates the instance (`m7i-flex.large`, Ubuntu 24.04, 20 GB gp3) and a security group allowing ports **22, 8080, 9000 from your IP only**.

```bash
ssh -i <your-key>.pem ubuntu@<EC2_PUBLIC_IP>
```

### Step 2: Install Docker

```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo usermod -aG docker $USER
newgrp docker
docker --version
```

### Step 3: Install and start minikube

```bash
# install kubectl and minikube first (see the official docs)
minikube start --driver=docker --cpus=2 --memory=3072
minikube status
```

Expected result:

```text
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

![minikube status](docs/images/minikube-status.png)

### Step 4: Install Jenkins

<!-- TODO: add the exact install method you used (apt package or Docker container) -->

Open `http://<EC2_PUBLIC_IP>:8080`, unlock Jenkins and install the suggested plugins. Then add:

- **Docker Pipeline**
- **SonarQube Scanner for Jenkins**

Give the `jenkins` user access to Docker so the agent can use `docker.sock`:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

### Step 5: Run SonarQube

```bash
docker run -d --name sonarqube -p 9000:9000 sonarqube:community
```

1. Open `http://<EC2_PUBLIC_IP>:9000` (default login `admin` / `admin`, then change the password).
2. Create a project (here: `spring-boot-web`).
3. Generate a token: *My Account → Security → Generate Tokens*.

### Step 6: Add credentials in Jenkins

*Manage Jenkins → Credentials → Global → Add Credentials*

| Credential ID | Kind | Used for |
|---|---|---|
| `dockerhub-creds` | Username with password | Push images to Docker Hub |
| `github-creds` | Username with token | Push the updated `k8s/deployment.yml` |
| `sonar-token` | Secret text | Authenticate to SonarQube |

<!-- TODO: replace IDs with the exact ones used in your Jenkinsfile -->

Then add the SonarQube server under *Manage Jenkins → System → SonarQube servers*.

### Step 7: Create the Jenkins pipeline job

1. *New Item* → name it **`ultimate-demo`** → type **Pipeline**.
2. *Pipeline script from SCM* → Git → repo URL `https://github.com/Mabrouka-Messaoudi/spring-boot-app.git`.
3. Branch: `*/main`, script path: `Jenkinsfile`.

### Step 8: Install Argo CD on minikube

Argo CD was installed with the **Argo CD Operator**, using an `ArgoCD` resource named `example`. Check that it is running:

```bash
kubectl get deploy
```

```text
NAME                         READY   UP-TO-DATE   AVAILABLE
example-argocd-redis         1/1     1            1
example-argocd-repo-server   1/1     1            1
example-argocd-server        1/1     1            1
```

Expose the UI:

```bash
kubectl port-forward svc/example-argocd-server 8443:443
# https://localhost:8443
```

Get the admin password:

```bash
kubectl get secret example-argocd-cluster -o jsonpath='{.data.admin\.password}' | base64 -d
```

### Step 9: Create the Argo CD application

| Field | Value |
|---|---|
| Application name | `test` |
| Project | `default` |
| Sync policy | **Automatic** |
| Repository URL | `https://github.com/Mabrouka-Messaoudi/spring-boot-app.git` |
| Revision | `HEAD` |
| Path | `k8s` |
| Cluster | `https://kubernetes.default.svc` |
| Namespace | `default` |

---

## 🔬 Pipeline Deep Dive

The `Jenkinsfile` is a declarative pipeline with six stages:

![Jenkins stages](docs/images/jenkins-stages.png)

| # | Stage | Description |
|:---:|---|---|
| 1 | **Checkout** | Jenkins pulls the `main` branch from GitHub. |
| 2 | **Agent Setup** | The agent image is built from `Dockerfile.agent` and started. It contains Maven 3.9.9, JDK 21 and the Docker CLI, and is **deleted after every build**. |
| 3 | **Build and Test** | `mvn clean package` compiles the code and runs unit tests. |
| 4 | **Static Code Analysis** | The Maven Sonar plugin sends the analysis to SonarQube, using the token from Jenkins credentials. |
| 5 | **Build and Push** | `docker build` and `docker push` publish `mabroukamessaoudi1/spring-boot-app:<BUILD_NUMBER>` through the host Docker daemon (`docker.sock`). |
| 6 | **Update Deployment File** | `sed` rewrites the image tag in `k8s/deployment.yml`, then the pipeline commits and pushes to `main`. |

### Why an ephemeral agent?

- **Reproducible:** every build starts from the same clean image.
- **No tool sprawl:** Maven and the JDK are not installed on the Jenkins host.
- **Versioned tooling:** the build environment lives in Git (`Dockerfile.agent`).

### Image tagging

Each image is tagged with the Jenkins **build number**, so every deployment is traceable and rollback is a Git revert away.

---

## 🔄 GitOps with Argo CD

```text
Jenkins ──(commit new tag)──► GitHub (k8s/) ◄──(watch / pull)── Argo CD ──(sync)──► minikube
```

- Jenkins only writes to Git. It has **no cluster credentials**.
- Argo CD continuously compares the cluster with `k8s/` and **auto-syncs** any difference.
- Kubernetes performs a **rolling update** (2 replicas), so there is no downtime when a new tag is applied.
- **History and Rollback** in Argo CD (or a `git revert`) restores a previous version.

---

## ✔ Verification and Results

### Jenkins: build `#4` succeeded

![Jenkins build](docs/images/jenkins-build.png)

Build `#4` ran in 56 seconds, from revision `bd13090…` on `refs/remotes/origin/main`.

### SonarQube: quality gate passed

![SonarQube](docs/images/sonarqube.png)

Project `spring-boot-web`: **Passed**, 64 lines of code (Java and XML), **A** rating for Security, Reliability and Maintainability, 0 issues, 0.0% duplications.

### Argo CD: Synced and Healthy

![Argo CD](docs/images/argocd.png)

Application `test` is **Synced** and **Healthy**, last sync from commit `a3267a4`: *"Update deployment image to version 4"*. This commit was created automatically by Jenkins.

### Kubernetes: workloads running

![kubectl](docs/images/kubectl-deploy.png)

`spring-boot-app` shows **2/2** replicas ready and available.

### Jenkins plugins

| Docker Pipeline | SonarQube Scanner |
|---|---|
| ![Docker Pipeline](docs/images/plugin-docker-pipeline.png) | ![SonarQube plugin](docs/images/plugin-sonarqube.png) |

---

## 🌐 Accessing the Application

```bash
minikube service spring-boot-app --url
curl $(minikube service spring-boot-app --url)
```

<!-- TODO: add the endpoint and the expected response of your app -->

| Service | URL |
|---|---|
| Jenkins | `http://<EC2_PUBLIC_IP>:8080` |
| SonarQube | `http://<EC2_PUBLIC_IP>:9000` |
| Argo CD | `https://localhost:8443` (after port-forward) |

---

## 🔐 Security Considerations

- **Security group** restricted to a single IP for ports 22, 8080 and 9000.
- **No secrets in Git:** Docker Hub, GitHub and Sonar tokens live in Jenkins credentials.
- **Disposable agents** reduce the attack surface left behind after builds.
- **No cluster credentials in Jenkins:** deployment is pull-based through Argo CD.
- ⚠ Mounting `docker.sock` gives the agent root-equivalent access to the host. This is acceptable for a lab, but not for production (use rootless builds such as Kaniko or Buildah).
- ⚠ Jenkins is served over HTTP in this demo. Use HTTPS behind a reverse proxy in real environments.

---

## 💡 Challenges and Lessons Learned

| Challenge | What I learned |
|---|---|
| Running Jenkins, SonarQube and Kubernetes on one VM | Sizing matters: SonarQube and minikube are memory-hungry, so a larger instance was needed. |
| Agent could not reach Docker | The agent needs `docker.sock` access and the right group permissions. |
| Pods stayed in `ContainerCreating` right after a sync | The image pull takes time; the status settles once the image is downloaded. |
| Keeping Git and the cluster in sync | Letting the pipeline update the manifest makes Git the source of truth for Argo CD. |

---

## 🩺 Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `permission denied` on `/var/run/docker.sock` | Add `jenkins` to the `docker` group and restart Jenkins. |
| Sonar stage returns `401` | Token missing, wrong or expired. Regenerate it and update the credential. |
| Pods stuck in `ContainerCreating` or `ImagePullBackOff` | Check `kubectl describe pod <pod>` and confirm the tag exists on Docker Hub. |
| Argo CD shows `OutOfSync` | Press **Refresh**, and confirm the pipeline pushed the updated manifest. |
| Push to GitHub fails in the last stage | Check the GitHub token scope (`repo`) and the credential ID. |
| Jenkins rebuilds in a loop | Ignore commits made by the Jenkins user in your trigger or webhook. |
| SonarQube will not start | Increase the instance memory or set `vm.max_map_count=262144`. |

---

## 💰 Cost and Cleanup

The `m7i-flex.large` instance and its 20 GB volume are billed while running. **Stop or terminate them when finished.**

```bash
minikube delete
aws ec2 terminate-instances --instance-ids <INSTANCE_ID>
```

Also delete the security group and any leftover EBS volumes.

---

## 🔭 Future Improvements

- [ ] Add a GitHub webhook to trigger builds on push
- [ ] Fail the pipeline on a failed SonarQube quality gate (`waitForQualityGate`)
- [ ] Add unit-test coverage reporting (JaCoCo) to SonarQube
- [ ] Add image vulnerability scanning (Trivy) before the push
- [ ] Replace `sed` with Kustomize or Helm
- [ ] Add Ingress and HTTPS
- [ ] Add Prometheus and Grafana monitoring
- [ ] Provision the infrastructure with Terraform
- [ ] Add Slack or email notifications

---

## 👩‍💻 Author

**Mabrouka Messaoudi**
DevOps engineer in progress ☁️

[![GitHub](https://img.shields.io/badge/GitHub-Mabrouka--Messaoudi-181717?logo=github)](https://github.com/Mabrouka-Messaoudi)

⭐ If you found this project useful, please star the repository.
