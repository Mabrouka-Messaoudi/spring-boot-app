<div align="center">

# Spring Boot CI/CD Pipeline on AWS

**From `git push` to running pods in about a minute: Jenkins, SonarQube, Docker, Argo CD and Kubernetes on a single EC2 VM.**

![AWS EC2](https://img.shields.io/badge/AWS-EC2-FF9900)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI-D24939?logo=jenkins&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-Quality_Gate-4E9BCD?logo=sonarqubeserver&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Agent_%26_Registry-2496ED?logo=docker&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-GitOps-EF7B4D)
![Kubernetes](https://img.shields.io/badge/Kubernetes-minikube-326CE5?logo=kubernetes&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-2.7-6DB33F?logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java-21_toolchain-ED8B00?logo=openjdk&logoColor=white)

<img src="docs/images/architecture.gif" alt="Animated architecture of the CI/CD pipeline" width="100%">

</div>

---

## Table of contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [Infrastructure on AWS](#3-infrastructure-on-aws)
4. [Platform setup](#4-platform-setup)
5. [The CI pipeline (Jenkins)](#5-the-ci-pipeline-jenkins)
6. [Code quality (SonarQube)](#6-code-quality-sonarqube)
7. [Continuous delivery with Argo CD (GitOps)](#7-continuous-delivery-with-argo-cd-gitops)
8. [Kubernetes runtime](#8-kubernetes-runtime)
9. [Results](#9-results)
10. [Troubleshooting log](#10-troubleshooting-log)
11. [Security notes](#11-security-notes)
12. [Roadmap](#12-roadmap)
13. [Repository structure](#13-repository-structure)
14. [Author](#14-author)

---

## 1. Overview

Shipping software by hand is slow and error-prone: someone builds on a laptop, someone else copies a file to a server, and nobody can say exactly what is running in production. This project replaces that with a fully automated path from a Git commit to a running Kubernetes workload.

A small **Spring Boot** web application is the payload. Around it I built the delivery platform end to end:

- **Continuous Integration.** On every run, Jenkins builds the application, runs its tests, analyses the code with SonarQube, builds a Docker image and pushes it to Docker Hub, tagged with the Jenkins build number.
- **Continuous Delivery with GitOps.** The pipeline writes the new image tag into `k8s/deployment.yml` and commits it to this repository. Argo CD watches that folder and syncs the cluster, so nobody ever runs `kubectl apply` by hand and Git always describes what is deployed.
- **Reproducible build environment.** Every pipeline run executes inside a throw-away Docker agent defined in this repository, so the VM stays clean and the toolchain is versioned like any other code.
- **Infrastructure as a script.** The EC2 VM that hosts everything is created by a re-runnable shell script, with a security group that only accepts connections from my own IP.

A full pipeline run takes about a minute (build #4: **56 s**).

### Key numbers

| | |
|---|---|
| Pipeline stages | 5 (checkout, build and test, static analysis, image build and push, manifest update) |
| Pipeline duration | about 1 minute for a full run |
| Code quality | SonarQube Quality Gate **Passed** (security, reliability and maintainability all rated A) |
| Deployment | 2 replicas on Kubernetes, **Synced** and **Healthy** in Argo CD |
| Hosting | 1 EC2 VM (2 vCPU, 8 GiB RAM, 20 GB gp3), 3 GB of it given to the Kubernetes cluster |
| Manual steps after `git push` | 0 for deployment (the build is started from Jenkins, see [Roadmap](#12-roadmap)) |

### What this project demonstrates

| Skill | Where to look |
|---|---|
| Cloud provisioning (AWS EC2, security groups, AMI lookup via SSM) | [Section 3](#3-infrastructure-on-aws) |
| Linux administration (services, users, kernel parameters) | [Section 4](#4-platform-setup) |
| CI pipeline as code (declarative Jenkinsfile, credentials, plugins) | [Section 5](#5-the-ci-pipeline-jenkins) |
| Containerisation (multi-purpose Dockerfiles, containerised build agent) | [Section 5](#5-the-ci-pipeline-jenkins) |
| Code quality and static analysis | [Section 6](#6-code-quality-sonarqube) |
| GitOps and declarative delivery | [Section 7](#7-continuous-delivery-with-argo-cd-gitops) |
| Kubernetes workloads and services | [Section 8](#8-kubernetes-runtime) |
| Debugging and root-cause analysis | [Section 10](#10-troubleshooting-log) |
| Security awareness and honest trade-offs | [Section 11](#11-security-notes) |

---

## 2. Architecture

The diagram above is animated: it replays the path of one change from the developer's `git push` to the pods running in the cluster. The editable source is `docs/architecture.drawio`.

### How one change travels through the system

| Step | What happens | Component |
|:---:|---|---|
| 1 | The developer pushes code to the `main` branch | GitHub |
| 2 | Jenkins checks out the repository, reads the `Jenkinsfile` and starts an ephemeral Docker agent built from `Dockerfile.agent` | Jenkins |
| 3 | Maven compiles the application, runs the tests and packages `spring-boot-web.jar` | Docker agent (Maven, JDK 21) |
| 4 | The SonarQube scanner analyses the source code and publishes the report | SonarQube |
| 5 | The agent builds the image through the VM's Docker daemon (`docker.sock`) and pushes `mabroukamessaoudi1/spring-boot-app:<build number>` | Docker Engine, Docker Hub |
| 6 | The pipeline writes the new tag into `k8s/deployment.yml` and commits it back to GitHub | Docker agent, GitHub |
| 7 | Argo CD detects the new commit in the `k8s/` folder | Argo CD |
| 8 | Argo CD syncs the manifests into the cluster | Argo CD, minikube |
| 9 | Kubernetes pulls the new image from Docker Hub and rolls out the Deployment | Kubernetes |
| 10 | The NodePort Service exposes the new version of the application | Kubernetes Service |

### Components

| Component | Role | Version | Where it runs |
|---|---|---|---|
| Spring Boot application | The deployable workload (one MVC page) | Spring Boot 2.7.18, Java 11 target | Pods in Kubernetes |
| Jenkins | CI orchestration | LTS, port 8080 | EC2 VM (systemd service) |
| Docker agent | Build toolchain: Maven 3.9.9, JDK 21, git, Docker CLI | `maven:3.9.9-eclipse-temurin-21` | Container, one per build |
| SonarQube | Static code analysis and quality gate | Community Build 26.1.0.118079, port 9000 | EC2 VM (service) |
| Docker Engine | Builds and runs containers | Ubuntu `docker.io` package | EC2 VM |
| Docker Hub | Image registry | repository `mabroukamessaoudi1/spring-boot-app` | Cloud |
| minikube | Single-node Kubernetes cluster | minikube 1.39, Kubernetes 1.37, Docker driver, 2 CPU, 3 GB | EC2 VM |
| Argo CD | GitOps controller | v3.4.4, installed with the Argo CD Operator | Inside minikube |

---

## 3. Infrastructure on AWS

### Why a single VM

The goal is to learn and demonstrate the whole delivery chain, not to run production traffic. One VM keeps the cost low and every component close together, while still behaving like the real thing: separate services, real credentials, real network rules.

### The VM

| Property | Value |
|---|---|
| Name | `jenkins-server` |
| Region and zone | `us-east-1`, `us-east-1a` |
| Instance type | `m7i-flex.large` (2 vCPU, 8 GiB RAM) |
| Operating system | Ubuntu 24.04 LTS |
| Disk | 20 GB gp3 |
| Network | Default VPC, public IP |

### Provisioning with `scripts/launch-ec2.sh`

The VM is created by a shell script instead of clicking in the console, so the result is repeatable and reviewable. The script is written to be **safe to run more than once**:

1. Looks up the latest official Ubuntu 24.04 AMI through the public SSM parameter published by Canonical, instead of hard-coding an AMI ID that goes stale.
2. Verifies that the AMI is available and that the SSH key pair exists locally and in AWS.
3. Discovers the default VPC and a subnet.
4. Detects my current public IP.
5. Creates the security group, or reuses it if it already exists, and adds each inbound rule only for my IP (`/32`).
6. Refuses to launch a second instance if one named `jenkins-server` is already running.
7. Launches the instance with a 20 GB gp3 root volume and waits until it is running.
8. Prints the instance ID, public IP and the exact SSH command.

<details>
<summary><b>Run it</b></summary>

```bash
chmod +x scripts/launch-ec2.sh
./scripts/launch-ec2.sh
```

The script expects the AWS CLI to be configured (`aws configure`) and a key pair named `test` with its private key file `test.pem` in the current folder. Adjust the variables at the top of the script (`REGION`, `INSTANCE_TYPE`, `KEY_NAME`, `KEY_FILE`) to your account.

</details>

### Network exposure

Nothing is open to the internet. Every port is restricted to the public IP of my workstation:

| Port | Service | Allowed source |
|:---:|---|---|
| 22 | SSH | my IP `/32` |
| 8080 | Jenkins UI | my IP `/32` |
| 9000 | SonarQube UI | my IP `/32` |

Traffic between components on the same VM (for example Jenkins reaching SonarQube) stays inside the machine and uses the VM's **private** IP, so it never needs a security group rule. The Argo CD UI is not exposed at all: I reach it through an SSH tunnel (see [Section 7](#7-continuous-delivery-with-argo-cd-gitops)).

> [!NOTE]
> The m7i-flex family is not offered in every Availability Zone of `us-east-1`. If `run-instances` answers that the instance type is not supported in the chosen zone, pick a subnet in a zone that offers it (here `us-east-1a`).

---

## 4. Platform setup

This section explains **why** each piece is installed the way it is. The commands are collapsed so the page stays readable; every block ends with a check you can run to validate it.

### 4.1 Jenkins and Docker

Jenkins runs as a normal systemd service on the VM. It needs a Java runtime and, because pipelines build images, access to the Docker daemon. The `jenkins` user is added to the `docker` group for that reason.

<details>
<summary><b>Commands</b></summary>

```bash
# Java 21 (Jenkins requires it) and Jenkins from the official LTS repository
sudo apt update && sudo apt install -y fontconfig openjdk-21-jre
sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update && sudo apt install -y jenkins
sudo systemctl enable --now jenkins

# Docker, and let the ubuntu and jenkins users talk to it
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker ubuntu
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Validate:

```bash
systemctl is-active jenkins            # active
sudo -u jenkins docker ps              # empty table, no permission error
sudo cat /var/lib/jenkins/secrets/initialAdminPassword   # first-login password
```

Then open `http://<EC2_PUBLIC_IP>:8080`, install the suggested plugins and add **Docker Pipeline** and **SonarQube Scanner for Jenkins**.

</details>

### 4.2 SonarQube

SonarQube is the quality gate of the pipeline. The Community Build **26.1** is used because the pipeline's toolchain is **Java 21**: older releases (such as 10.4) only run on Java 17, which would have forced two Java versions on the same VM. SonarQube refuses to start as root, so it gets its own system user, and its embedded search engine needs a higher kernel memory-map limit.

<details>
<summary><b>Commands</b></summary>

```bash
sudo apt install -y unzip openjdk-21-jdk        # a JDK, not only a JRE

# kernel limits needed by the embedded search engine
echo "vm.max_map_count=524288" | sudo tee /etc/sysctl.d/99-sonarqube.conf
echo "fs.file-max=131072"      | sudo tee -a /etc/sysctl.d/99-sonarqube.conf
sudo sysctl --system

# dedicated, non-root user and installation
sudo adduser --disabled-password --gecos "" sonarqube
cd /opt
sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-26.1.0.118079.zip
sudo unzip -q sonarqube-26.1.0.118079.zip
sudo mv sonarqube-26.1.0.118079 sonarqube
sudo chown -R sonarqube:sonarqube /opt/sonarqube
sudo chmod -R 775 /opt/sonarqube

sudo -u sonarqube /opt/sonarqube/bin/linux-x86-64/sonar.sh start
```

Validate (startup takes one to two minutes):

```bash
curl -s http://localhost:9000/api/system/status      # {"status":"UP", ...}
```

Then open `http://<EC2_PUBLIC_IP>:9000`, log in with `admin` / `admin`, change the password and generate a user token (My Account, Security) for Jenkins.

</details>

### 4.3 minikube and kubectl

Kubernetes is provided by **minikube** with the **Docker driver**: the whole cluster runs as one container on the VM, which is the lightest way to get a real Kubernetes API on a single machine. It is capped at 2 CPUs and 3 GB so Jenkins and SonarQube keep enough memory.

<details>
<summary><b>Commands</b></summary>

```bash
curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
sudo snap install kubectl --classic

minikube start --driver=docker --cpus=2 --memory=3072
minikube config set memory 3072 && minikube config set cpus 2

# use a kubectl that matches the cluster version (avoids client/server skew)
echo 'alias kubectl="minikube kubectl --"' >> ~/.bashrc && source ~/.bashrc
```

Validate (the node can take about a minute to become `Ready`):

```bash
minikube status
kubectl get nodes
kubectl version
```

</details>

### 4.4 Argo CD

Argo CD is installed inside the cluster with the **Argo CD Operator** (through Operator Lifecycle Manager). The operator manages an `ArgoCD` resource named `example`, whose server is exposed as a NodePort service. Details of how it is configured and used are in [Section 7](#7-continuous-delivery-with-argo-cd-gitops).

---

## 5. The CI pipeline (Jenkins)

The whole pipeline is defined as code in the [`Jenkinsfile`](Jenkinsfile) at the root of the repository, and the job in Jenkins (`ultimate-demo`) is simply a *Pipeline script from SCM* pointing at this repo. Changing the pipeline is therefore a normal commit that can be reviewed and reverted.

### Stages

| Diagram step | Stage | What it does |
|:---:|---|---|
| 2 | **Checkout** | Jenkins checks out `main` and builds the agent image from `Dockerfile.agent` |
| 3 | **Build and Test** | `mvn clean package` compiles the code, runs the MockMvc test and produces `target/spring-boot-web.jar`. A failing test stops the pipeline |
| 4 | **Static Code Analysis** | Runs the SonarQube scanner through Maven; the token comes from Jenkins credentials |
| 5 | **Build and Push Docker Image** | Builds `<user>/spring-boot-app:<BUILD_NUMBER>` and pushes it to Docker Hub |
| 6 | **Update Deployment File** | Rewrites the `image:` line in `k8s/deployment.yml`, commits and pushes to `main` |

![Jenkins stage view of build 4](docs/images/jenkins-stages.png)

### Why a Docker agent instead of installing the tools on the Jenkins VM

Every stage runs inside a container built from [`Dockerfile.agent`](Dockerfile.agent): Maven 3.9.9, JDK 21, git and the Docker CLI. The container is created when the build starts and **removed when it ends**.

| | Tools installed directly on the VM | Ephemeral Docker agent (this project) |
|---|---|---|
| **Reproducibility** | Versions depend on whatever was installed and when | The toolchain is defined in `Dockerfile.agent`, versioned in Git |
| **Isolation** | All builds share the same tools and leftovers | Each build starts from a clean container |
| **VM hygiene** | The VM slowly fills with packages, caches and stale files | The VM only runs Jenkins and Docker; the build container disappears |
| **Upgrading a tool** | Change the VM and hope no other job breaks | Edit one line, review it in a commit, roll back with Git |
| **Several versions side by side** | PATH juggling | A different image per job or branch |
| **Rebuilding after a disaster** | Reinstall everything by hand | The agent is rebuilt from the repository |
| **Cost** | Fast first run | Slower first run (image build), dependencies downloaded each time |

> [!WARNING]
> **Trade-off, stated honestly.** To let the agent build images, the pipeline mounts the host's `docker.sock` and runs the container as root. That gives the build container effective control over the VM's Docker daemon. It is acceptable for a single-user lab, but for a shared or production Jenkins the better options are rootless builders (BuildKit, Kaniko) or dedicated build nodes.

<details>
<summary><b>The agent definition</b></summary>

```groovy
agent {
  dockerfile {
    filename 'Dockerfile.agent'
    args '--user root -v /var/run/docker.sock:/var/run/docker.sock'
  }
}
```

```dockerfile
FROM maven:3.9.9-eclipse-temurin-21

# git for the "Update Deployment File" stage
RUN apt-get update \
 && apt-get install -y --no-install-recommends git \
 && rm -rf /var/lib/apt/lists/* \
 && git config --system --add safe.directory '*'

# Docker CLI only (the daemon is the VM's, reached through the mounted socket)
COPY --from=docker:27-cli /usr/local/bin/docker /usr/local/bin/docker
```

Only the Docker **client** is copied into the image. The daemon is the VM's, so images built by the pipeline are stored on the VM and pushed from there.

</details>

### Credentials

Secrets never appear in the repository. They live in the Jenkins credential store and are injected only into the stage that needs them.

| Credential ID | Kind | Used for |
|---|---|---|
| `sonarqube` | Secret text | SonarQube user token for the analysis stage |
| `docker-cred` | Username with password | Docker Hub login (username and access token) |
| `github` | Secret text | GitHub personal access token used to push the manifest update |

The Docker Hub username comes from the credential itself (`REGISTRY_CREDENTIALS_USR`), so the image name is never hard-coded.

![Jenkins Docker Pipeline plugin](docs/images/plugin-docker-pipeline.png)
![Jenkins SonarQube Scanner plugin](docs/images/plugin-sonarqube.png)

### Design details worth knowing

- **Immutable image tags.** Images are tagged with the Jenkins build number, never `latest`, so every deployment can be traced to one build and rolled back to a known image.
- **Idempotent manifest update.** The `sed` command replaces the whole `image:` line instead of a placeholder word. A placeholder only works on the first run; this version works on every run.
- **Private-IP Sonar URL.** The agent reaches SonarQube through the VM's private IP, which stays inside the machine and works with the restrictive security group.
- **Declarative and reviewable.** Credentials, agent, stages and environment all live in one file.

---

## 6. Code quality (SonarQube)

Static analysis runs on every build, right after the tests. SonarQube inspects the code for bugs, vulnerabilities, security hotspots, code smells and duplication, and gives the project a **Quality Gate** status.

![SonarQube project dashboard](docs/images/sonarqube.png)

Result for the `spring-boot-web` project: **Quality Gate Passed**, with **A** ratings for security, reliability and maintainability, **0** issues and **0.0 %** duplication on 64 lines of Java and XML.

> [!NOTE]
> Coverage shows 0.0 % because no coverage tool (JaCoCo) is wired into the build yet. The pipeline already runs a test, but SonarQube cannot see its coverage. Adding JaCoCo is on the [roadmap](#12-roadmap).

The analysis is started with the fully qualified Maven goal and a token, which avoids relying on the short `sonar:` prefix and the deprecated `sonar.login` property:

```bash
mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
    -Dsonar.token=$SONAR_AUTH_TOKEN \
    -Dsonar.host.url=http://<EC2_PRIVATE_IP>:9000
```

---

## 7. Continuous delivery with Argo CD (GitOps)

### The idea

In GitOps, **Git is the single source of truth** for what runs in the cluster. Instead of Jenkins pushing changes into Kubernetes (which needs cluster credentials inside the CI system), the cluster *pulls* its desired state from Git:

1. Jenkins builds and pushes an image, then records its tag in `k8s/deployment.yml` and commits it.
2. Argo CD compares the Git repository with the live cluster.
3. When they differ, Argo CD applies the change and reports the application as **Synced** and **Healthy**.

Benefits: every deployment is a Git commit (auditable), rollback is a revert or a click in *History and Rollback*, and Jenkins never holds Kubernetes credentials.

### Application settings

| Setting | Value |
|---|---|
| Application name | `test` |
| Project | `default` |
| Repository | `https://github.com/Mabrouka-Messaoudi/spring-boot-app.git` |
| Revision | `HEAD` (`main`) |
| Path | `k8s` |
| Destination cluster | in-cluster (`https://kubernetes.default.svc`) |
| Destination namespace | `default` |
| Sync policy | **Automatic** |

![Argo CD application tree](docs/images/argocd.png)

The screenshot shows the application **Synced** to the commit created by the pipeline ("Update deployment image to version 4"), with the Service, Deployment, ReplicaSet and the two Pods that Argo CD manages.

<details>
<summary><b>Install and access</b></summary>

Argo CD is installed through the **Argo CD Operator** from OperatorHub (see <https://operatorhub.io/operator/argocd-operator>). The operator then manages an `ArgoCD` resource; this one exposes the server as a NodePort so it can be reached from the VM:

```yaml
apiVersion: argoproj.io/v1beta1
kind: ArgoCD
metadata:
  name: example
spec:
  server:
    service:
      type: NodePort
```

Get the admin password and the NodePort:

```bash
kubectl get secret example-argocd-cluster -o jsonpath='{.data.admin\.password}' | base64 -d && echo
minikube service list          # note the https NodePort of example-argocd-server
```

The UI is not exposed on the internet. From my workstation I open an SSH tunnel and browse locally:

```bash
ssh -i <key>.pem -L 8443:192.168.49.2:<ARGOCD_HTTPS_NODEPORT> ubuntu@<EC2_PUBLIC_IP>
# then open https://localhost:8443  (user: admin)
```

The Application can also be declared as code instead of created in the UI:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: test
spec:
  project: default
  source:
    repoURL: https://github.com/Mabrouka-Messaoudi/spring-boot-app.git
    targetRevision: HEAD
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated: {}
```

</details>

---

## 8. Kubernetes runtime

Two small manifests describe the workload. They are the only files Argo CD watches.

| File | Resource | Key settings |
|---|---|---|
| [`k8s/deployment.yml`](k8s/deployment.yml) | Deployment `spring-boot-app` | 2 replicas, container port 8080, image updated by the pipeline on every run |
| [`k8s/service.yml`](k8s/service.yml) | Service `spring-boot-app` | Type NodePort, port 80 forwarded to container port 8080 |

Because the Deployment has two replicas, Kubernetes performs a **rolling update** whenever the image tag changes: new pods start and become ready before the old ones are removed.

![kubectl get deploy](docs/images/kubectl-deploy.png)
![minikube status](docs/images/minikube-status.png)

`spring-boot-app` shows `2/2` ready, next to the Argo CD components (`example-argocd-server`, `-repo-server`, `-redis`) that run in the same cluster.

<details>
<summary><b>Reach the application</b></summary>

```bash
kubectl get pods,svc
minikube service spring-boot-app --url      # prints the NodePort URL
curl $(minikube service spring-boot-app --url)
```

</details>

---

## 9. Results

Evidence from pipeline run **#4**:

| Check | Result |
|---|---|
| Jenkins build | **Success**, 56 s, all five stages green |
| Image | `mabroukamessaoudi1/spring-boot-app:4` pushed to Docker Hub |
| Manifest | `k8s/deployment.yml` updated and committed by the pipeline ("Update deployment image to version 4") |
| SonarQube | Quality Gate **Passed** |
| Argo CD | **Synced** to the pipeline's commit, **Healthy**, auto-sync enabled |
| Kubernetes | `spring-boot-app` Deployment **2/2** ready |
| minikube | host, kubelet and apiserver **Running** |

![Jenkins build 4](docs/images/jenkins-build.png)

---

## 10. Troubleshooting log

Real problems met while building this, with the root cause and the fix. Keeping this list is part of the value of the project.

| Symptom | Root cause | Fix |
|---|---|---|
| Launch script stops with `AMI is not available` | The Windows build of the AWS CLI used from MobaXterm ends output lines with `\r`, so `available` never equals `available\r` | Strip carriage returns from every `aws` call: `aws() { command aws "$@" \| tr -d "\r"; }` |
| `m7i-flex.large is not supported in us-east-1e` | The instance type is not offered in every Availability Zone | Select a subnet in `us-east-1a` |
| `InvalidPermission.Duplicate` on re-run | The "rule already exists" check did not match, so the script tried to add the rule twice | Make the authorize call tolerant of the duplicate error |
| Jenkins page not reachable | Browsing to my own IP (the allowed source) instead of the VM's public IP | Use the **VM** public IP on port 8080 |
| SonarQube 10.4 does not match a Java 21 toolchain | Older SonarQube servers run on Java 17 only | Use SonarQube Community Build 26.1 (Java 21) and install `openjdk-21-jdk` |
| `unzip: command not found` while installing SonarQube | Minimal Ubuntu image | `sudo apt install -y unzip` |
| `No plugin found for prefix 'sonar'` | The `sonar:` shortcut is no longer resolved by Maven's default plugin groups | Call the plugin with full coordinates: `org.sonarsource.scanner.maven:sonar-maven-plugin:sonar`, and use `-Dsonar.token` |
| Image tagged `null/spring-boot-app:3` and `Could not find credentials matching docker-cred` | `docker-cred` was created as *Secret text*, so there was no username | Recreate it as **Username with password** (Docker Hub user + access token) |
| minikube node `NotReady` right after start | The network plugin was still starting | Wait about a minute and re-check with `kubectl get nodes` |
| kubectl warning about version skew | Client 1.35 against server 1.37 | Alias `kubectl` to `minikube kubectl --` so the versions match |
| Argo CD UI unreachable from the browser | The NodePort lives on minikube's internal Docker network | Reach it through an SSH tunnel to the VM |

---

## 11. Security notes

What is done, and what a production setup would change:

- **Least exposure.** All inbound ports are limited to a single `/32` source. Argo CD is only reachable through an SSH tunnel.
- **No secrets in Git.** Tokens live in the Jenkins credential store. The GitHub token only needs the `repo` scope, the Docker Hub token only read and write on its repositories, and each can be revoked independently.
- **Non-root services where possible.** SonarQube runs under its own user; Jenkins runs as the `jenkins` service account.
- **Known compromise: Docker socket.** See the warning in [Section 5](#why-a-docker-agent-instead-of-installing-the-tools-on-the-jenkins-vm).
- **Not yet in place:** TLS in front of Jenkins and SonarQube, image vulnerability scanning, Kubernetes resource limits and probes, and a separate repository for manifests.

---

## 12. Roadmap

- [ ] **Automatic trigger.** A GitHub webhook to start the pipeline on push, with a path filter or a separate manifests repository so the pipeline's own manifest commit does not trigger another build.
- [ ] **Test coverage.** Add JaCoCo so SonarQube reports real coverage, and make the pipeline wait for the Quality Gate and fail when it does not pass.
- [ ] **Image scanning.** Add Trivy before the push stage.
- [ ] **Safer image builds.** Replace the Docker socket mount with a rootless builder (BuildKit or Kaniko).
- [ ] **Kubernetes hardening.** Resource requests and limits, readiness and liveness probes, an Ingress with TLS.
- [ ] **Infrastructure as Code.** Port the provisioning script to Terraform.
- [ ] **Notifications.** Slack or email message on failed builds.
- [ ] **Helm and environments.** Package the manifests as a Helm chart and promote through dev and prod with Argo CD.
- [ ] **Build speed.** Mount a Maven cache into the agent so dependencies are not downloaded on every build.

---

## 13. Repository structure

```text
.
├── Jenkinsfile                  # declarative CI pipeline (5 stages)
├── Dockerfile                   # application image (Java 11 JRE, fat jar)
├── Dockerfile.agent             # build agent image (Maven 3.9.9, JDK 21, git, Docker CLI)
├── pom.xml                      # Maven build, Spring Boot 2.7.18
├── src/
│   ├── main/java/com/mabrouka/StartApplication.java
│   ├── main/resources/
│   │   ├── application.properties
│   │   └── templates/index.html
│   └── test/java/com/mabrouka/StartApplicationTests.java
├── k8s/
│   ├── deployment.yml           # watched by Argo CD, image tag updated by Jenkins
│   └── service.yml              # NodePort service
├── scripts/
│   └── launch-ec2.sh            # idempotent EC2 provisioning script
└── docs/
    ├── architecture.drawio      # editable architecture diagram
    └── images/                  # animated diagram and screenshots used in this README
```

---

## 14. Author

**Mabrouka Messaoudi**: [github.com/Mabrouka-Messaoudi](https://github.com/Mabrouka-Messaoudi)

Feedback and questions are welcome, through an issue on this repository.
