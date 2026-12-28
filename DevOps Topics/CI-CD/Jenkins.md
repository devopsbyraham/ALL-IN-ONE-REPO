# JENKINS COMPLETE NOTES
## Beginner to Advanced | Practical DevOps | Real-World CI/CD

**Author:** DevOpsByRaham  
**Technology:** Jenkins, Git, GitHub, Maven, Docker, Terraform, AWS, Nexus, Tomcat  
**Level:** Beginner → Intermediate → Advanced

---

# TABLE OF CONTENTS

1. CI/CD Fundamentals
2. Jenkins Introduction
3. Jenkins Architecture
4. Jenkins Installation on AWS EC2
5. Jenkins Dashboard and Configuration
6. Jenkins Jobs and Workspaces
7. Maven Integration
8. Build Triggers – Cron, Poll SCM and Webhooks
9. Build Executors and Throttling
10. Jenkins Controller and Agents
11. Tomcat Installation and Deployment
12. Jenkins Pipeline Fundamentals
13. Declarative vs Scripted Pipeline
14. CI Pipeline Using Maven
15. Pipeline Parameters and Approval
16. Terraform Integration with Jenkins
17. Nexus Integration
18. AWS S3 Integration
19. Tomcat Deployment Through Jenkins
20. Jenkins Credentials and RBAC
21. Jenkins Backup and Recovery
22. Slack Notifications
23. Prometheus and Grafana Monitoring
24. Real-World End-to-End Project
25. Jenkins Interview Preparation
26. Production Best Practices

---

# MODULE 1: CI/CD FUNDAMENTALS

## 1. What is CI?

**CI = Continuous Integration**

### What is Continuous Integration?

Continuous Integration is a practice where developers frequently integrate their code into a shared repository, and automated builds and tests validate every change.

### Why do we use CI?

- Identify bugs early.
- Reduce manual testing.
- Validate new code with existing code.
- Improve development speed.
- Maintain code quality.

### Real-world example

Imagine three developers working on the same Java application.

| Day | Developer Code | CI Activity |
|---|---|---|
| Day 1 | 100 lines | Build + Test |
| Day 2 | 200 lines | Build + Test |
| Day 3 | 300 lines | Build + Test |

Every time developers push code, Jenkins can automatically build and test the application.

**Without CI:** Developers manually build and test.

**With CI:** Build and testing happen automatically.

**Interview takeaway:** CI = Automatically build and test code whenever developers integrate changes.

## 2. What is CD?

CD has two meanings.

### Continuous Delivery

Continuous Delivery ensures that application changes are automatically built, tested and prepared for production deployment.

Production release generally requires a manual approval or business decision.

### Continuous Deployment

Continuous Deployment automatically deploys every qualifying change that passes the required pipeline checks into production.

### Difference

| Continuous Delivery | Continuous Deployment |
|---|---|
| Production-ready application | Automatically released application |
| Manual production approval is common | No manual approval required for each release |
| Deployment is controlled | Deployment is automated |
| Human release decision | Automated release decision |

**Interview takeaway:**
- Continuous Delivery = Ready to deploy.
- Continuous Deployment = Automatically deployed.

## 3. What is a Pipeline?

A pipeline is a sequence of automated steps used to build, test and deploy an application.

### Real-world example

Think about your daily routine:

Wake up → Breakfast → Work → Lunch → Class.

Each activity happens in a sequence.

Similarly, a DevOps pipeline works like this:

```text
Developer Code
      |
      v
GitHub Checkout
      |
      v
Build
      |
      v
Test
      |
      v
Code Quality
      |
      v
Artifact Creation
      |
      v
Artifact Storage
      |
      v
Deployment
```

**Interview takeaway:** Pipeline = A sequence of automated activities.

---

# MODULE 2: JENKINS INTRODUCTION

## 4. What is Jenkins?

Jenkins is a free, open-source automation server used to automate software building, testing and deployment.

### Why do we use Jenkins?

- Automate CI/CD.
- Reduce manual work.
- Integrate development tools.
- Execute pipelines.
- Automate infrastructure deployment.
- Deploy applications to different environments.

### Important characteristics

| Property | Details |
|---|---|
| Type | Open-source automation server |
| Language | Java |
| Architecture | Controller-Agent |
| Extensibility | Plugins |
| Default HTTP port | 8080 |
| Default Jenkins Home | `/var/lib/jenkins` |
| Pipeline language | Groovy-based DSL |
| Community | Jenkins community |

**Important:** Jenkins is written in Java. It uses Groovy-based pipeline syntax.

### History

- Jenkins originally started as Hudson.
- Kohsuke Kawaguchi created Hudson.
- Jenkins emerged as a fork of Hudson in 2011.
- Jenkins is maintained as an open-source project.

### Jenkins alternatives

- GitLab CI/CD
- Bamboo
- CircleCI
- GitHub Actions
- Azure Pipelines
- Harness
- TeamCity

**Interview takeaway:** Jenkins = Automation server for CI/CD.

---

# MODULE 3: JENKINS ARCHITECTURE

## 5. What is Jenkins Architecture?

Jenkins follows a Controller-Agent architecture.

### Controller

The controller is the central Jenkins server responsible for managing jobs, pipelines, configurations and build scheduling.

### Agent

An agent is a machine that executes the build and deployment tasks assigned by the controller.

### Why do we use agents?

Imagine 100 developers triggering builds.

If all builds run on the Jenkins controller, its CPU and memory can become overloaded.

Instead, we distribute builds across multiple agents.

### Architecture

```text
             DEVELOPER
                 |
                 v
              GITHUB
                 |
                 v
        JENKINS CONTROLLER
                 |
          -----------------
          |       |       |
          v       v       v
       AGENT-1 AGENT-2 AGENT-3
          |       |       |
          v       v       v
        BUILD   TEST   DEPLOY
```

### Important components

| Component | Purpose |
|---|---|
| Controller | Manages Jenkins |
| Agent | Executes workloads |
| Executor | Runs one build task |
| Node | Machine connected to Jenkins |
| Label | Identifies an agent |
| Workspace | Stores job files |
| Plugin | Adds functionality |

### Important interview points

1. The controller schedules builds and coordinates agents.
2. Agents can run on Linux, Windows and other supported platforms.
3. Agents can connect through SSH or inbound agent connections.
4. Labels help schedule workloads on suitable agents.
5. Executors control how many builds a node can execute concurrently.

**Interview takeaway:** Controller = Brain; Agent = Worker.

---

# MODULE 4: JENKINS INSTALLATION

## 6. Install Jenkins on AWS EC2

### Prerequisites

- AWS EC2 instance.
- Ubuntu 24.04.
- Minimum 2 vCPU and 4 GB RAM as a learning starting point.
- Java 17 or another version supported by your selected Jenkins release.
- Security Group configuration.
- SSH access.

### Step 1: Create EC2

1. Open AWS Console.
2. Launch EC2.
3. Select Ubuntu 24.04.
4. Select an appropriate instance size.
5. Configure the Security Group.
6. Launch the instance.

### Step 2: Configure Security Group

| Port | Purpose |
|---|---|
| 22 | SSH |
| 8080 | Jenkins Web UI |

**Production recommendation:** Do not expose port 8080 publicly. Use a private network, VPN, reverse proxy or restricted administrator access.

### Step 3: Install Java

```bash
sudo apt update

sudo apt install -y openjdk-17-jdk

java -version
```

### Step 4: Add Jenkins Repository

```bash
sudo mkdir -p /etc/apt/keyrings

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian/jenkins.io-2023.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian binary/" \
| sudo tee /etc/apt/sources.list.d/jenkins.list
```

### Step 5: Install Jenkins

```bash
sudo apt update

sudo apt install -y jenkins
```

### Step 6: Start Jenkins

```bash
sudo systemctl enable jenkins

sudo systemctl start jenkins

sudo systemctl status jenkins
```

### Step 7: Access Jenkins

Open:

```text
http://YOUR_PUBLIC_IP:8080
```

Get initial administrator password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

### Step 8: Complete Initial Setup

1. Enter initial password.
2. Install suggested plugins.
3. Create administrator account.
4. Configure Jenkins URL.
5. Start using Jenkins.

### Important Jenkins paths

| Path | Purpose |
|---|---|
| `/var/lib/jenkins` | Jenkins home |
| `/var/lib/jenkins/jobs` | Job configuration |
| `/var/lib/jenkins/workspace` | Default job workspace |
| `/var/lib/jenkins/plugins` | Installed plugins |
| `/var/log/jenkins` | Logs, where configured |

**Interview takeaway:** Jenkins installation requires Java, Jenkins packages and appropriate network access.

---

# MODULE 5: JENKINS JOBS AND WORKSPACES

## 7. What is a Jenkins Job?

A Jenkins Job is a configured task that Jenkins executes.

### Why do we use it?

- Build applications.
- Execute shell scripts.
- Run automated tests.
- Deploy applications.
- Schedule repetitive activities.

### Types of Jenkins Jobs

1. Freestyle Project.
2. Pipeline.
3. Multibranch Pipeline.
4. Maven Project (legacy job type).

### Create a Freestyle Job

1. Open Jenkins Dashboard.
2. Select New Item.
3. Enter name: `ci-job`.
4. Select Freestyle Project.
5. Configure Source Code Management.
6. Select Git.
7. Enter repository URL.
8. Configure Build Steps.
9. Save.
10. Select Build Now.

### Example Git Repository

```text
https://github.com/devopsbyraham/jenkins-java-project.git
```

### Execute Shell

To execute Linux commands:

```bash
echo "Hello Jenkins"

date

hostname

pwd

ls -l
```

### What is a Workspace?

A workspace is a directory where Jenkins checks out source code and executes job-related tasks.

Default path:

```text
/var/lib/jenkins/workspace
```

### Custom Workspace

You can configure a different workspace from:

Job → Configure → Advanced → Use custom workspace.

Example:

```text
/var/jenkins-workspace/raham
```

Create directory:

```bash
sudo mkdir -p /var/jenkins-workspace/raham

sudo chown -R jenkins:jenkins /var/jenkins-workspace
```

**Production note:** Avoid placing Jenkins workspaces inside `/root`. Jenkins should use dedicated directories with appropriate permissions.

**Interview takeaway:** Job = Task; Workspace = Working directory.

---

# MODULE 6: MAVEN INTEGRATION

## 8. What is Maven?

Maven is a Java build automation and dependency management tool.

### Why do we use Maven?

- Compile Java code.
- Download dependencies.
- Run unit tests.
- Package applications.
- Generate JAR and WAR artifacts.

### Important Maven file

`pom.xml`

It contains:
- Project information.
- Dependencies.
- Plugins.
- Build configurations.
- Packaging information.

### Important Maven commands

| Command | Purpose |
|---|---|
| `mvn validate` | Validate project |
| `mvn compile` | Compile source code |
| `mvn test` | Run unit tests |
| `mvn package` | Create JAR/WAR |
| `mvn clean` | Remove previous build output |
| `mvn install` | Install artifact into local repository |
| `mvn clean package` | Clean and package application |

### Configure Maven in Jenkins

1. Open Manage Jenkins.
2. Select Tools.
3. Find Maven installations.
4. Add Maven.
5. Name: `maven`.
6. Configure installation.
7. Save.

### Use Maven in Freestyle Job

1. Open job.
2. Configure.
3. Add build step.
4. Select Invoke Top-Level Maven Targets.
5. Select Maven version.
6. Goals:

```bash
clean package
```

7. Save and Build Now.

**Interview takeaway:** Maven = Build and dependency management tool for Java applications.

---

# MODULE 7: BUILD TRIGGERS

## 9. What is a Build Trigger?

A build trigger is a mechanism that starts a Jenkins job automatically.

### Types of build triggers

1. Build periodically.
2. Poll SCM.
3. GitHub Webhook.
4. Remote trigger.
5. Upstream/downstream job triggers.

## 9.1 Build Periodically

### What is it?

It schedules Jenkins jobs at a fixed time or interval.

### Why do we use it?

- Nightly builds.
- Scheduled testing.
- Periodic maintenance.
- Daily reports.

### Cron syntax

```text
MINUTE HOUR DAY MONTH DAY_OF_WEEK
```

Example:

```text
32 18 15 7 2
```

This means 18:32 on July 15 when the day-of-week field also matches Tuesday, according to the cron schedule.

Example every five minutes:

```text
H/5 * * * *
```

### Important Jenkins feature

Jenkins supports `H` (hash) to distribute scheduled jobs instead of running every job at exactly the same minute.

**Limitation:** Build periodically does not check whether Git code changed.

## 9.2 Poll SCM

### What is Poll SCM?

Poll SCM periodically checks the source repository for changes.

### Why do we use it?

To trigger a build only when Jenkins detects source changes.

Example:

```text
H/5 * * * *
```

Jenkins checks approximately every five minutes.

### Limitation

- It introduces polling overhead.
- Changes are not detected instantly.
- It depends on the polling interval.

## 9.3 GitHub Webhook

### What is a Webhook?

A webhook is an event-driven mechanism that sends a notification from one system to another when an event occurs.

### Why do we use it?

Instead of Jenkins repeatedly checking GitHub, GitHub notifies Jenkins when a relevant repository event occurs.

### Flow

```text
Developer Push
      |
      v
    GitHub
      |
      v
   WEBHOOK
      |
      v
    JENKINS
      |
      v
 BUILD STARTS
```

### Jenkins configuration

1. Open Jenkins job.
2. Select Configure.
3. Enable GitHub hook trigger for GITScm polling.
4. Save.

### GitHub configuration

1. Open GitHub repository.
2. Settings.
3. Webhooks.
4. Add Webhook.
5. Configure payload URL.

Example:

```text
https://jenkins.example.com/github-webhook/
```

Content type:

```text
application/json
```

Save.

**Important:** Jenkins must be reachable by GitHub through a secured and correctly configured endpoint. Configure webhook secrets and verify webhook delivery.

## 9.4 Remote Trigger

### What is it?

It allows an external system to trigger a Jenkins job using an authenticated remote request.

### Why do we use it?

- External automation.
- Custom scripts.
- Integration with other systems.

Use a dedicated authentication token and restrict access.

### Comparison

| Trigger | Purpose |
|---|---|
| Build Periodically | Run at scheduled times |
| Poll SCM | Check repository changes |
| Webhook | Receive event notification |
| Remote Trigger | External system starts build |

**Interview takeaway:** Webhook = Event-based build trigger.

---

# MODULE 8: EXECUTORS AND THROTTLING

## 10. What is an Executor?

An executor is a slot that allows a Jenkins node to execute a build task.

### Why do we use executors?

To control the number of builds running simultaneously.

### Example

Suppose the controller has:

```text
Executors = 4
```

It can execute up to four build tasks concurrently on that node, subject to available resources and workload scheduling.

### Configure Executors

1. Open Manage Jenkins.
2. Select Nodes.
3. Select Built-In Node.
4. Configure.
5. Set number of executors.
6. Save.

### What is Concurrent Build?

Concurrent builds allow multiple instances of the same job to execute simultaneously.

Enable it only when the job is safe to run concurrently.

### What is Throttling?

Throttling limits the number of concurrent builds based on configured rules.

### Why do we use it?

- Prevent resource overload.
- Protect shared infrastructure.
- Avoid simultaneous deployment conflicts.
- Control build execution.

### Important interview point

Jenkins does not have a universal default of two builds. The available concurrency depends on the configured executors and other scheduling restrictions.

**Interview takeaway:** Executor = Build execution slot; Throttling = Limit concurrent execution.

---

# MODULE 9: CONTROLLER AND AGENT CONFIGURATION

## 11. Why do we need Jenkins Agents?

Agents distribute build workloads across different machines.

### Benefits

- Reduce controller workload.
- Run builds in parallel.
- Isolate workloads.
- Use different operating systems.
- Support specialized build environments.

### Setup architecture

```text
         JENKINS CONTROLLER
                 |
        -------------------
        |                 |
        v                 v
     AGENT-1           AGENT-2
      Maven             Docker
        |                 |
        v                 v
    Java Build        Image Build
```

### Step 1: Create Agent Server

Create another Ubuntu EC2 instance.

Install Java:

```bash
sudo apt update

sudo apt install -y openjdk-17-jdk

java -version
```

Install Maven if required:

```bash
sudo apt install -y maven
```

### Step 2: Configure SSH

Ensure:
- Controller can connect to agent.
- SSH connectivity is working.
- Appropriate SSH credentials exist.
- Network access is restricted.
- The Jenkins agent user has required permissions.

### Step 3: Add Agent in Jenkins

1. Manage Jenkins.
2. Nodes.
3. New Node.
4. Enter name.
5. Select Permanent Agent.
6. Configure.

### Important configurations

| Field | Example |
|---|---|
| Name | agent-1 |
| Remote Root Directory | `/home/ubuntu/jenkins` |
| Number of Executors | 2 |
| Labels | `linux maven` |
| Usage | Use this node as much as possible |
| Launch Method | Launch agents via SSH |

### Step 4: Configure Credentials

Add SSH credentials:

- Kind: SSH Username with private key.
- Username: Agent SSH user.
- Private key: Appropriate private key.

Configure the host key verification strategy securely.

### Step 5: Restrict Job to Agent

1. Open Jenkins job.
2. Configure.
3. Enable Restrict where this project can be run.
4. Enter agent label.
5. Save.

### Pipeline example

```groovy
pipeline {
    agent {
        label 'linux'
    }

    stages {
        stage('Build') {
            steps {
                sh 'hostname'
                sh 'java -version'
            }
        }
    }
}
```

**Interview takeaway:** Agent = Separate machine that executes Jenkins workloads.

---

# MODULE 10: TOMCAT SERVER

## 12. What is Apache Tomcat?

Apache Tomcat is an open-source Java web application server and servlet container.

### Why do we use it?

- Deploy Java web applications.
- Run servlet-based applications.
- Host WAR files.
- Serve Java-based web applications.

### Important concepts

| Component | Purpose |
|---|---|
| Tomcat | Java application server |
| WAR | Web application archive |
| Servlet | Handles HTTP requests |
| Connector | Handles network requests |
| Manager | Application deployment interface |

### Important ports

Default HTTP connector port:

```text
8080
```

### WAR file location

```text
apache-tomcat/webapps/
```

Tomcat deploys supported WAR files placed in the webapps directory, subject to its configuration.

**Correction:** JAR files do not generally belong in Tomcat's `lib` directory. A JAR may be an executable Java application or a library, depending on its purpose.

## Install Tomcat

Install Java:

```bash
sudo apt update

sudo apt install -y openjdk-17-jdk
```

Download Tomcat using an approved Apache distribution:

```bash
wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.109/bin/apache-tomcat-9.0.109.tar.gz
```

Extract:

```bash
tar -xzf apache-tomcat-9.0.109.tar.gz
```

Start:

```bash
sh apache-tomcat-9.0.109/bin/startup.sh
```

Stop:

```bash
sh apache-tomcat-9.0.109/bin/shutdown.sh
```

Check:

```bash
ps aux | grep tomcat
```

### Access Tomcat

```text
http://YOUR_SERVER_IP:8080
```

### Production security

- Run Tomcat using a dedicated non-root user.
- Do not expose the Manager application publicly.
- Use strong credentials.
- Restrict Manager access by IP.
- Use HTTPS.
- Keep Tomcat patched.
- Avoid hardcoding deployment passwords.

**Interview takeaway:** Tomcat = Java web application deployment server.

---

# MODULE 11: JENKINS PIPELINES

## 13. What is a Jenkins Pipeline?

A Jenkins Pipeline is a collection of automated stages that define the software delivery process as code.

### Why do we use it?

- Automate CI/CD.
- Track execution stages.
- Maintain pipeline code in Git.
- Support approval processes.
- Improve repeatability.

### Pipeline flow

```text
CODE
  |
  v
BUILD
  |
  v
TEST
  |
  v
CODE QUALITY
  |
  v
ARTIFACT
  |
  v
DEPLOY
```

### Important characteristics

- Pipelines are written using Groovy-based syntax.
- Pipeline code can be stored in a `Jenkinsfile`.
- Failed stages generally prevent subsequent stages from running unless explicitly handled.
- Pipelines can execute on controllers or agents.

### Two types of pipelines

1. Declarative Pipeline.
2. Scripted Pipeline.

## 13.1 Declarative Pipeline

Declarative Pipeline provides a structured syntax with predefined sections.

Example:

```groovy
pipeline {
    agent any

    stages {
        stage('Hello') {
            steps {
                echo 'Hello Jenkins'
            }
        }
    }
}
```

### Important keywords

| Keyword | Purpose |
|---|---|
| pipeline | Defines pipeline |
| agent | Defines execution environment |
| stages | Contains stages |
| stage | Defines a stage |
| steps | Contains commands |
| tools | Configures build tools |
| environment | Defines environment variables |
| parameters | Defines inputs |
| post | Defines post-build actions |

### Easy shortcut: PASS

- P = Pipeline
- A = Agent
- S = Stages
- S = Stage
- S = Steps

## 13.2 Scripted Pipeline

Scripted Pipeline provides more flexibility through Groovy programming constructs.

Example:

```groovy
node {
    stage('Build') {
        echo 'Building application'
    }

    stage('Test') {
        echo 'Testing application'
    }
}
```

### Difference

| Declarative | Scripted |
|---|---|
| Structured syntax | Flexible Groovy syntax |
| Uses `pipeline {}` | Usually uses `node {}` |
| Easier for beginners | Requires more programming knowledge |
| Built-in validation rules | More control over flow |

**Interview takeaway:** Declarative = Structured; Scripted = Flexible.

---

# MODULE 12: SINGLE-STAGE AND MULTI-STAGE PIPELINES

## 14. Single-Stage Pipeline

A pipeline with one stage.

```groovy
pipeline {
    agent any

    stages {
        stage('Create File') {
            steps {
                sh 'touch file1'
            }
        }
    }
}
```

## 15. Multi-Stage Pipeline

A pipeline containing multiple stages.

```groovy
pipeline {
    agent any

    stages {
        stage('System Info') {
            steps {
                sh 'lscpu'
            }
        }

        stage('Storage') {
            steps {
                sh 'lsblk'
            }
        }

        stage('Memory') {
            steps {
                sh 'free -h'
            }
        }
    }
}
```

### Why do we use multiple stages?

- Better visibility.
- Easy troubleshooting.
- Separate responsibilities.
- Identify the exact failure stage.

**Interview takeaway:** Multi-stage Pipeline = Separate automated activities into logical stages.

---

# MODULE 13: COMPLETE CI PIPELINE

## 16. Java Application CI Pipeline

### Objective

Build and test a Java application using Jenkins and Maven.

### Required tools

- Git
- GitHub
- Jenkins
- Java
- Maven

### Pipeline

```groovy
pipeline {
    agent any

    tools {
        maven 'maven'
    }

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/devopsbyraham/jenkins-java-project.git'
            }
        }

        stage('Compile') {
            steps {
                sh 'mvn compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn clean package'
            }
        }
    }

    post {
        success {
            echo 'Build completed successfully'
        }

        failure {
            echo 'Build failed'
        }

        always {
            echo 'Pipeline execution completed'
        }
    }
}
```

### Explanation

| Stage | Purpose |
|---|---|
| Checkout | Download code |
| Compile | Compile Java code |
| Test | Execute unit tests |
| Package | Create artifact |
| Post | Handle final pipeline actions |

**Interview takeaway:** CI Pipeline = Checkout + Build + Test + Package.

---

# MODULE 14: PIPELINE AS CODE

## 17. What is Pipeline as Code?

Pipeline as Code means defining the complete CI/CD process in a version-controlled file.

Usually, this file is named:

```text
Jenkinsfile
```

### Why do we use it?

- Version control.
- Reusable pipelines.
- Code reviews.
- Consistent deployment.
- Easier maintenance.

### Example

Create a Jenkinsfile:

```groovy
pipeline {
    agent any

    tools {
        maven 'maven'
    }

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/devopsbyraham/jenkins-java-project.git'
            }
        }

        stage('Build and Test') {
            steps {
                sh '''
                    mvn compile
                    mvn test
                '''
            }
        }

        stage('Package') {
            steps {
                sh 'mvn clean package'
            }
        }
    }
}
```

### What is a Multibranch Pipeline?

A Multibranch Pipeline automatically discovers branches containing a Jenkinsfile and creates corresponding pipeline jobs.

### Why do we use it?

- Support multiple branches.
- Automate feature branch validation.
- Support development and release workflows.

**Interview takeaway:** Jenkinsfile = CI/CD workflow stored as code.

---

# MODULE 15: PARAMETERS AND APPROVALS

## 18. What are Pipeline Parameters?

Parameters allow users to provide input values before executing a Jenkins job.

### Why do we use parameters?

- Select deployment environments.
- Select Git branches.
- Choose application versions.
- Avoid hardcoded configuration.

### Types of parameters

| Parameter | Purpose |
|---|---|
| String | Single-line text |
| Choice | Select one predefined value |
| Boolean | True or false |
| Text | Multiline text |
| Password | Masked input |
| File | Upload a file |

### Example

```groovy
pipeline {
    agent any

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'test', 'prod'],
            description: 'Select deployment environment'
        )
    }

    stages {
        stage('Deploy') {
            steps {
                echo "Deploying to ${params.ENVIRONMENT}"
            }
        }
    }
}
```

## 19. What is Manual Approval?

Manual approval pauses the pipeline until an authorized person approves or rejects the action.

### Why do we use it?

- Production deployment control.
- Change management.
- Risk reduction.
- Business approval.

### Example

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Build completed'
            }
        }

        stage('Production Approval') {
            steps {
                input message: 'Approve production deployment?',
                      ok: 'Approve'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
            }
        }
    }
}
```

**Interview takeaway:** Parameters = User input; Approval = Human authorization.

---

# MODULE 16: TERRAFORM INTEGRATION

## 20. What is Terraform Integration with Jenkins?

Terraform integration allows Jenkins to automate infrastructure provisioning through pipelines.

### Why do we use it?

- Automate cloud infrastructure.
- Build repeatable environments.
- Execute Terraform plans.
- Manage infrastructure changes.
- Integrate infrastructure and application delivery.

### Required tools

- Jenkins.
- Terraform.
- AWS CLI or Azure CLI.
- Cloud identity and permissions.
- Git.

### Terraform pipeline flow

```text
GitHub
   |
   v
Jenkins
   |
   v
Terraform Init
   |
   v
Terraform Validate
   |
   v
Terraform Plan
   |
   v
Manual Approval
   |
   v
Terraform Apply
```

### Jenkins Credentials

Store credentials in Jenkins Credentials or use short-lived cloud authentication.

**Preferred production approach:** Use an IAM role, workload identity or another supported short-lived identity mechanism instead of long-lived access keys.

### Example AWS Terraform Pipeline

The following example assumes the Jenkins agent has an appropriately configured AWS IAM role.

```groovy
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/RAHAMSHAIK007/rahamterrarepo.git'
            }
        }

        stage('Terraform Init') {
            steps {
                sh 'terraform init'
            }
        }

        stage('Validate') {
            steps {
                sh 'terraform validate'
            }
        }

        stage('Plan') {
            steps {
                sh 'terraform plan -out=tfplan'
            }
        }

        stage('Approval') {
            steps {
                input message: 'Approve infrastructure changes?'
            }
        }

        stage('Apply') {
            steps {
                sh 'terraform apply tfplan'
            }
        }
    }
}
```

### Important interview concepts

- Terraform state.
- Remote backend.
- State locking.
- Plan and Apply.
- Drift detection.
- IAM permissions.
- Workspace management.
- Secret management.

**Interview takeaway:** Jenkins + Terraform = Automated Infrastructure as Code deployment.

---

# MODULE 17: NEXUS INTEGRATION

## 21. What is Nexus Repository?

Sonatype Nexus Repository is an artifact repository manager used to store and distribute build artifacts and software packages.

### Why do we use it?

- Store JAR files.
- Store WAR files.
- Manage application versions.
- Share artifacts between pipelines.
- Support release and rollback processes.

### What is an Artifact?

An artifact is a build output generated from source code.

Examples:

- JAR
- WAR
- EAR
- Docker Image
- ZIP

### Architecture

```text
Developer
    |
    v
 GitHub
    |
    v
 Jenkins
    |
    v
 Maven Build
    |
    v
 Artifact Creation
    |
    v
 Nexus Repository
    |
    v
 Deployment
```

### Important concepts

| Concept | Purpose |
|---|---|
| Repository | Stores packages |
| Hosted | Stores internally published artifacts |
| Proxy | Caches remote artifacts |
| Group | Combines repositories |
| Version | Identifies artifact release |

### Common repository types

- Maven Hosted.
- Maven Proxy.
- Maven Group.

### Installation considerations

Your original notes use:
- Ubuntu server.
- Java 17.
- Nexus Repository.
- Port 8081.

Use the official Nexus Repository distribution and its supported Java/runtime requirements for the selected release.

**Important correction:** The original installation example mixes Ubuntu and Amazon Linux commands. `yum` is not the normal package manager for Ubuntu. Also, do not run Nexus as root.

### Configure Nexus

1. Start Nexus.
2. Open the Nexus interface.
3. Access the initial administrator password from the configured data directory.
4. Set a strong password.
5. Disable anonymous access unless explicitly required.
6. Create a Maven Hosted repository.
7. Configure deployment permissions.

### Jenkins integration

Install the required Nexus integration plugin if using plugin-based publishing.

Add credentials through:

Manage Jenkins → Credentials → Global.

### Example pipeline

```groovy
pipeline {
    agent any

    tools {
        maven 'maven'
    }

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/devopsbyraham/jenkins-java-project.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Publish') {
            steps {
                echo 'Publish artifact to Nexus using configured repository credentials'
            }
        }
    }
}
```

**Interview takeaway:** Nexus = Central repository for storing build artifacts.

---

# MODULE 18: AWS S3 INTEGRATION

## 22. What is Amazon S3?

Amazon Simple Storage Service is an object storage service used to store files and application artifacts.

### Why do we use it?

- Store WAR files.
- Store JAR files.
- Store build artifacts.
- Store backups.
- Maintain versioned artifacts.

### Jenkins integration

Your original notes cover the S3 Publisher plugin.

The general integration process is:

1. Create an S3 bucket.
2. Configure an IAM role or secure AWS credentials.
3. Configure the Jenkins agent with AWS access.
4. Build the application.
5. Upload the artifact.
6. Verify the object in S3.

### Recommended authentication

Use an IAM role attached to the EC2 agent where possible.

Avoid hardcoding access keys inside Jenkinsfiles.

### Upload through AWS CLI

```bash
aws s3 cp target/application.war \
s3://YOUR-BUCKET/artifacts/application.war
```

### Enable S3 Versioning

```bash
aws s3api put-bucket-versioning \
  --bucket YOUR-BUCKET \
  --versioning-configuration Status=Enabled
```

### S3 vs Nexus

| S3 | Nexus |
|---|---|
| Object storage | Artifact repository manager |
| Stores files and objects | Manages software packages |
| Highly scalable storage | Package and repository management |
| Versioning available | Package version management |

**Interview takeaway:** S3 = Store artifacts as cloud objects; Nexus = Manage software artifacts and packages.

---

# MODULE 19: TOMCAT DEPLOYMENT THROUGH JENKINS

## 23. What is Continuous Deployment to Tomcat?

It is the automated process of deploying a generated WAR file to a Tomcat application server.

### Architecture

```text
Developer
    |
    v
  GitHub
    |
    v
  Jenkins
    |
    v
 Maven Build
    |
    v
  WAR File
    |
    v
  Tomcat
    |
    v
 Application Live
```

### Required components

- Jenkins.
- Maven.
- Java.
- Tomcat.
- Deploy to Container plugin or another deployment mechanism.
- Secure deployment credentials.

### Steps

1. Install Tomcat.
2. Create a dedicated deployment account.
3. Restrict access to the Manager interface.
4. Configure Jenkins credentials.
5. Install the deployment plugin if required.
6. Configure the Tomcat endpoint.
7. Build the WAR file.
8. Deploy the WAR.
9. Verify application health.

### Important production note

Do not remove Tomcat's default security restrictions simply to make deployment work.

Configure access through the appropriate remote deployment permissions and trusted network restrictions.

**Interview takeaway:** Jenkins + Tomcat = Automate Java application deployment.

---

# MODULE 20: CREDENTIALS AND RBAC

## 24. What are Jenkins Credentials?

Jenkins Credentials securely store sensitive information required by jobs and pipelines.

### Why do we use them?

- Store passwords.
- Store SSH keys.
- Store API tokens.
- Authenticate to Git.
- Authenticate to cloud platforms.
- Connect to deployment servers.

### Credential types

| Type | Purpose |
|---|---|
| Username and Password | Login authentication |
| Secret Text | API token |
| Secret File | Sensitive configuration file |
| SSH Username with Private Key | SSH authentication |
| Certificate | Certificate authentication |

### Pipeline example

```groovy
pipeline {
    agent any

    stages {
        stage('Use Secret') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'my-api-token',
                        variable: 'API_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        ./deploy.sh
                    '''
                }
            }
        }
    }
}
```

Do not print secrets in console logs.

## 25. What is RBAC?

RBAC stands for Role-Based Access Control.

It allows administrators to assign permissions based on user roles.

### Why do we use RBAC?

- Restrict unauthorized access.
- Separate responsibilities.
- Improve security.
- Control job permissions.
- Manage teams.

### Real-world example

| User | Role | Permission |
|---|---|---|
| Developer | Developer | Read and build assigned jobs |
| Tester | QA | Run testing jobs |
| Admin | Administrator | Manage Jenkins |
| Manager | Viewer | Read job status |

### Jenkins implementation

1. Create Jenkins users.
2. Install Role-based Authorization Strategy plugin if required.
3. Configure authorization strategy.
4. Create global or item roles.
5. Assign permissions.
6. Map users or groups to roles.
7. Test access.

### Important concept

Global roles control Jenkins-wide permissions.

Item roles restrict permissions to matching jobs or folders.

**Interview takeaway:** RBAC = Give users only the permissions required for their roles.

---

# MODULE 21: JENKINS BACKUP AND RECOVERY

## 26. What is Jenkins Backup?

Jenkins backup is the process of preserving Jenkins configuration and required data so that it can be restored after a failure.

### Why do we use it?

- Recover from server failures.
- Protect job configurations.
- Recover pipeline definitions.
- Restore credentials and plugins.
- Support disaster recovery.

### Important Jenkins data

The Jenkins home directory contains important information such as:

- Job configurations.
- Pipeline configuration.
- Plugin data.
- Credentials and encrypted secrets.
- User configurations.
- Build metadata.

### Backup approach

1. Identify Jenkins home directory.
2. Back up required configuration and data.
3. Encrypt backup files.
4. Store backups in secure remote storage.
5. Define retention policies.
6. Test recovery regularly.

### Example backup command

For a consistent backup, stop Jenkins or use an appropriate backup procedure that handles concurrent changes.

```bash
sudo systemctl stop jenkins

sudo tar -czf jenkins-backup.tar.gz \
  -C /var/lib jenkins

sudo systemctl start jenkins
```

**Important:** Protect the Jenkins encryption keys and credentials configuration. A backup that contains encrypted secrets without the corresponding key material may not be restorable.

### Backup plugin

Your original notes mention Periodic Backup Manager.

A plugin-based backup is an option, but verify compatibility and backup completeness before relying on it.

**Interview takeaway:** Jenkins Backup = Protect Jenkins configuration and recover it after failures.

---

# MODULE 22: SLACK NOTIFICATIONS

## 27. What is Slack Integration?

Slack integration sends Jenkins pipeline notifications to a Slack channel.

### Why do we use it?

- Notify teams about build failures.
- Share deployment status.
- Improve collaboration.
- Reduce manual status updates.

### Architecture

```text
Jenkins Pipeline
       |
       v
 Slack Plugin
       |
       v
 Slack Channel
       |
       v
 Team Notification
```

### Setup

1. Configure Slack integration securely.
2. Install Jenkins Slack Notification plugin.
3. Configure Jenkins credentials.
4. Select the channel.
5. Add notification steps.

### Pipeline example

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building application'
            }
        }
    }

    post {
        success {
            slackSend(
                channel: '#devops',
                message: "Build successful: ${env.JOB_NAME}"
            )
        }

        failure {
            slackSend(
                channel: '#devops',
                message: "Build failed: ${env.JOB_NAME}"
            )
        }
    }
}
```

**Interview takeaway:** Slack Integration = Send automated pipeline notifications.

---

# MODULE 23: MONITORING JENKINS

## 28. What is Jenkins Monitoring?

Jenkins monitoring is the process of tracking server health, performance and pipeline execution.

### Why do we use it?

- Identify CPU bottlenecks.
- Monitor memory consumption.
- Track disk usage.
- Monitor build performance.
- Detect application failures.

### Important metrics

| Metric | Purpose |
|---|---|
| CPU | Processor utilization |
| Memory | RAM consumption |
| Disk | Storage utilization |
| Build Duration | Pipeline execution time |
| Queue Length | Pending jobs |
| Executor Utilization | Build execution capacity |

### Monitoring tools

- Prometheus.
- Grafana.
- Node Exporter.
- Jenkins Prometheus metrics plugin.

### Architecture

```text
      JENKINS SERVER
            |
            v
      METRICS EXPORT
            |
            v
       PROMETHEUS
            |
            v
         GRAFANA
            |
            v
        DASHBOARDS
```

### Important Prometheus configuration

The Prometheus configuration file is commonly:

```text
/etc/prometheus/prometheus.yml
```

Example scrape configuration:

```yaml
scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['localhost:9100']
```

**Interview takeaway:** Prometheus collects metrics; Grafana visualizes them.

---

# MODULE 24: END-TO-END REAL-WORLD PROJECT

## 29. Netflix Application CI/CD Project

### Project Objective

Build, test, package, store and deploy a Java web application using Jenkins.

### Tools Used

| Tool | Purpose |
|---|---|
| Git | Version control |
| GitHub | Source code repository |
| Maven | Application build |
| Jenkins | CI/CD automation |
| Nexus | Artifact repository |
| AWS S3 | Artifact storage |
| Tomcat | Application deployment |
| Terraform | Infrastructure provisioning |
| Slack | Notifications |
| Prometheus | Metrics collection |
| Grafana | Monitoring dashboards |

### Architecture

```text
                 DEVELOPER
                     |
                     v
                  GITHUB
                     |
                     v
               JENKINS CI/CD
                     |
           ----------------------
           |         |          |
           v         v          v
         BUILD     TEST     CODE QUALITY
           |         |          |
           ----------------------
                     |
                     v
               WAR ARTIFACT
                     |
             ----------------
             |              |
             v              v
           NEXUS             S3
             |              |
             ----------------
                     |
                     v
                  TOMCAT
                     |
                     v
              LIVE APPLICATION
                     |
                     v
             PROMETHEUS + GRAFANA

             SLACK NOTIFICATIONS
```

### Implementation Steps

**Step 1: Infrastructure**

Create:
- Jenkins server.
- Application server.
- Tomcat server.
- Monitoring server.
- Required networking and security configurations.

Use Terraform to provision the infrastructure.

**Step 2: Jenkins Setup**

- Install Java.
- Install Jenkins.
- Configure administrator access.
- Install required plugins.

**Step 3: Configure Jenkins Agent**

- Create agent server.
- Install Java and Maven.
- Configure SSH.
- Register the agent.
- Configure labels.

**Step 4: Configure Source Code**

Connect Jenkins to GitHub.

**Step 5: Configure CI**

- Checkout.
- Compile.
- Test.
- Package.

**Step 6: Configure Artifact Storage**

Upload the WAR artifact to Nexus or S3.

**Step 7: Configure Deployment**

Deploy the artifact to Tomcat.

**Step 8: Configure Slack**

Send build and deployment notifications.

**Step 9: Configure Monitoring**

Monitor:
- Jenkins.
- Application server.
- CPU.
- Memory.
- Disk.
- Application health.

**Step 10: Validate**

Test:
- Successful builds.
- Failed builds.
- Deployment.
- Application access.
- Rollback.
- Monitoring.
- Notifications.

### Production improvements

- Use separate development, staging and production environments.
- Add automated security scanning.
- Add artifact versioning.
- Use immutable artifacts.
- Add health checks.
- Require production approval.
- Use rollback strategies.
- Use restricted cloud permissions.
- Protect Jenkins with HTTPS and appropriate network controls.

---

# MODULE 25: IMPORTANT JENKINS INTERVIEW QUESTIONS

## Beginner Level

1. What is Jenkins?
2. What is CI/CD?
3. Difference between Continuous Delivery and Continuous Deployment?
4. What is a Jenkins Job?
5. What is a Jenkins Workspace?
6. What is a Jenkins Plugin?
7. What is a Jenkins Executor?
8. What is Maven?
9. What is a Jenkins Pipeline?
10. What is a Jenkinsfile?

## Intermediate Level

11. What is the difference between Freestyle and Pipeline jobs?
12. What is the difference between Poll SCM and Webhooks?
13. What is the difference between Build Periodically and Poll SCM?
14. What is the difference between Declarative and Scripted Pipelines?
15. What is Controller-Agent architecture?
16. How do you configure a Jenkins agent?
17. What are Jenkins Credentials?
18. How do you configure RBAC?
19. What is a Multibranch Pipeline?
20. What are Pipeline Parameters?

## Advanced Level

21. How do you scale Jenkins?
22. How do you manage concurrent builds?
23. How do you secure Jenkins?
24. How do you implement a production Terraform pipeline?
25. How do you manage Jenkins backup and recovery?
26. How do you troubleshoot an agent connection failure?
27. How do you integrate Nexus with Jenkins?
28. How do you implement artifact versioning?
29. How do you monitor Jenkins using Prometheus and Grafana?
30. How do you implement zero-downtime deployments?
31. How do you handle pipeline failures?
32. How do you prevent secrets from appearing in logs?
33. How do you implement Jenkins disaster recovery?
34. How do you manage Jenkins plugin upgrades?
35. How do you troubleshoot slow Jenkins pipelines?

---

# MODULE 26: PRODUCTION TROUBLESHOOTING

## 30. Common Jenkins Issues

| Issue | Possible Reason | Troubleshooting |
|---|---|---|
| Jenkins not starting | Java or configuration issue | Check service logs |
| Jenkins UI unavailable | Port or firewall issue | Check network and port |
| Git checkout failure | Credentials or network issue | Verify Git access |
| Maven build failure | Dependency or Java issue | Check Maven logs |
| Agent offline | SSH or connectivity issue | Check agent logs |
| Permission denied | Incorrect ownership | Check file permissions |
| Pipeline failure | Syntax or execution error | Review console output |
| Disk full | Workspace or build accumulation | Check disk usage |
| Builds stuck | Executor or queue issue | Inspect queue and nodes |
| Deployment failure | Tomcat or credentials issue | Check deployment logs |

### Useful commands

Check service:

```bash
sudo systemctl status jenkins
```

Restart:

```bash
sudo systemctl restart jenkins
```

View logs:

```bash
sudo journalctl -u jenkins -f
```

Check Java:

```bash
java -version
```

Check disk:

```bash
df -h
```

Check memory:

```bash
free -h
```

Check processes:

```bash
ps aux | grep jenkins
```

Check ports:

```bash
sudo ss -tulpn
```

Check permissions:

```bash
ls -ld /var/lib/jenkins
```

---

# MODULE 27: IMPORTANT PRODUCTION BEST PRACTICES

1. Never expose Jenkins directly to the public internet without appropriate protection.
2. Use HTTPS.
3. Enable RBAC.
4. Use secure credentials management.
5. Avoid storing passwords in Jenkinsfiles.
6. Prefer short-lived cloud credentials.
7. Use dedicated build agents.
8. Avoid running builds on the controller.
9. Monitor CPU, memory and disk.
10. Clean old workspaces and build artifacts.
11. Maintain Jenkins backups.
12. Test backup restoration.
13. Keep plugins updated.
14. Avoid unnecessary plugin installations.
15. Use Git-based Jenkinsfiles.
16. Add automated tests.
17. Use artifact versioning.
18. Add deployment approvals.
19. Implement rollback strategies.
20. Monitor application health after deployment.

---

# MODULE 28: QUICK ONE-LINE REVISION

| Topic | One-line Explanation |
|---|---|
| Jenkins | Automation server for CI/CD |
| CI | Automatically build and test code |
| CD | Prepare or automatically release software |
| Pipeline | Sequence of automated activities |
| Job | Task executed by Jenkins |
| Workspace | Working directory of a job |
| Plugin | Extends Jenkins functionality |
| Maven | Java build automation tool |
| Artifact | Output generated from a build |
| Controller | Manages Jenkins |
| Agent | Executes Jenkins workloads |
| Executor | Build execution slot |
| Label | Identifies an agent |
| Cron | Schedules jobs |
| Poll SCM | Periodically checks repository changes |
| Webhook | Event-based notification |
| Freestyle | GUI-configured Jenkins job |
| Jenkinsfile | Pipeline stored as code |
| Declarative | Structured pipeline syntax |
| Scripted | Flexible Groovy-based pipeline |
| Parameter | Input provided to a job |
| Approval | Manual authorization |
| Tomcat | Java web application server |
| WAR | Java web application archive |
| Nexus | Artifact repository manager |
| S3 | Cloud object storage |
| Terraform | Infrastructure as Code |
| RBAC | Role-Based Access Control |
| Credentials | Securely stored authentication data |
| Backup | Copy of important Jenkins data |
| Slack Integration | Automated team notifications |
| Prometheus | Metrics collection |
| Grafana | Metrics visualization |

---

# FINAL LEARNING ROADMAP

| Level | Topics | Learning Outcome |
|---|---|---|
| Level 1 | CI/CD Fundamentals | Understand automation |
| Level 2 | Jenkins Installation | Install and configure Jenkins |
| Level 3 | Jobs and Maven | Build Java applications |
| Level 4 | Build Triggers | Automate job execution |
| Level 5 | Agents | Distribute workloads |
| Level 6 | Pipelines | Write Jenkinsfiles |
| Level 7 | Terraform | Automate infrastructure |
| Level 8 | Nexus and S3 | Manage artifacts |
| Level 9 | Tomcat | Deploy applications |
| Level 10 | RBAC and Security | Secure Jenkins |
| Level 11 | Monitoring | Monitor Jenkins |
| Level 12 | End-to-End Project | Implement production-style CI/CD |

---

## FINAL MESSAGE

**Don't just learn Jenkins commands. Understand why each stage exists, how the components communicate, and how to troubleshoot failures.**

Your target should be to independently design, implement, secure, monitor and troubleshoot a complete CI/CD pipeline.

**DEVOPSBYRAHAM**

*LEARN IT. BUILD IT. AUTOMATE IT.*