# 🏢 Employee Management System | DevOps CI/CD Project

A full-stack Employee Management web application with an automated CI/CD pipeline using **GitHub, Jenkins, and Docker**. The application allows users to manage employee records through a simple web interface while demonstrating automated build and deployment workflows.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Node.js, Express.js |
| Frontend | HTML, CSS, Vanilla JavaScript |
| Data Storage | JSON file |
| Containerization | Docker |
| CI/CD | Jenkins (Declarative Pipeline) |
| Version Control | Git, GitHub |

## 🚀 Features

- ➕ **Add Employees:** Add employee details such as name, role, department, email, and status.
- 📋 **View Employees:** Display all employee records in a table.
- 🔍 **Search Employees:** Search by name, role, or department.
- ❌ **Delete Employees:** Remove employee records.
- 📊 **Dashboard Statistics:** View total employees, active employees, employees on leave, and department statistics.

## 🏗️ CI/CD Pipeline Workflow

The project automates the application deployment process using Jenkins, GitHub, and Docker.

```text
Developer Pushes Code to GitHub
              ↓
     GitHub Webhook Trigger
              ↓
        Jenkins Pipeline
              ↓
        Clone Repository
              ↓
       Install Dependencies
              ↓
       Build Docker Image
              ↓
     Stop Existing Container
              ↓
      Deploy New Container
              ↓
         Health Check
              ↓
    Application Live on Port 3000
```

### Pipeline Stages

1. **Source Code Management:** Jenkins retrieves the latest source code from GitHub.
2. **Dependency Installation:** Installs the required Node.js packages.
3. **Docker Image Build:** Builds a Docker image containing the application and its dependencies.
4. **Deployment:** Stops the existing application container and starts the updated container.
5. **Health Check:** Verifies that the application is responding after deployment.

## 📁 Project Structure

```text
employee-mgmt-devops/
├── app.js                  # Express server and REST API
├── package.json            # Project dependencies and scripts
├── Dockerfile              # Docker image configuration
├── Jenkinsfile             # Declarative CI/CD pipeline
├── data/
│   └── employees.json      # Employee data storage
└── views/
    └── index.html          # Frontend user interface
```

## ⚙️ Prerequisites

Ensure the following tools are installed:

- Node.js and npm
- Git
- Docker
- Jenkins
- A GitHub account

## 💻 Run Locally Without Docker

**1. Clone the repository**

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd employee-mgmt-devops
```

**2. Install dependencies**

```bash
npm install
```

**3. Start the application**

```bash
node app.js
```

**4. Open the application**

Visit [http://localhost:3000](http://localhost:3000) in your browser.

## 🐳 Run Using Docker

**1. Build the Docker image**

```bash
docker build -t employee-mgmt .
```

**2. Run the container**

```bash
docker run -p 3000:3000 employee-mgmt
```

**3. Access the application**

Visit [http://localhost:3000](http://localhost:3000) in your browser.

## ⚙️ Jenkins CI/CD Setup

### 1. Install Jenkins

Follow the official installation guide:

https://www.jenkins.io/doc/book/installing/linux/

### 2. Install Required Plugins

Install the relevant Jenkins plugins:

- Git
- Pipeline
- GitHub integration
- Docker Pipeline, if required by your Jenkinsfile

### 3. Configure the Pipeline

1. Open the Jenkins dashboard.
2. Select **New Item**.
3. Enter a project name and select **Pipeline**.
4. Configure the GitHub repository URL.
5. Select **Pipeline script from SCM**.
6. Choose Git as the SCM and specify the repository URL.
7. Set the script path to `Jenkinsfile`.
8. Save the configuration.

### 4. Configure the GitHub Webhook

In your GitHub repository:

1. Navigate to **Settings → Webhooks → Add webhook**.
2. Enter your reachable Jenkins URL followed by `/github-webhook/`.

Example:

```text
http://YOUR_JENKINS_IP:8080/github-webhook/
```

3. Select the appropriate push event.
4. Save the webhook.

**Note:** Jenkins must be reachable from GitHub for webhook-triggered builds. Configure the required network access and secure the Jenkins instance before exposing it publicly.

### 5. Configure Docker Access

Ensure Docker is installed on the Jenkins execution machine and that the Jenkins agent has the required permissions to build images and manage containers.

### 6. Test the Pipeline

1. Push a code change to GitHub.
2. Verify that Jenkins starts the pipeline.
3. Check the build logs for each stage.
4. Confirm that the updated application is accessible on port `3000`.

## 🎯 Project Objectives

- Understand CI/CD automation using Jenkins.
- Integrate GitHub with Jenkins using webhooks.
- Containerize a Node.js application using Docker.
- Automate application builds and deployments.
- Implement basic application health checks.
- Gain practical experience with DevOps workflows.

## 🔮 Future Enhancements

- Integrate a database such as MySQL or MongoDB.
- Add employee update and authentication features.
- Deploy the application to AWS.
- Add automated testing to the Jenkins pipeline.
- Integrate monitoring using Prometheus and Grafana.
- Use Docker volumes or persistent storage to protect employee data during container replacement.

## 👨‍💻 Project

**Project Name:** Employee Management System  
**Category:** DevOps / CI/CD Automation  
**Technologies:** Node.js, Express.js, GitHub, Jenkins, Docker

Automated CI/CD deployment test - November 2026.

CI/CD pipeline verification - November 28, 2026.

Automated CI/CD deployment test - November 30 2026.


---

*This project demonstrates how a web application can be integrated with an automated CI/CD pipeline to streamline building, containerization, and deployment.*
