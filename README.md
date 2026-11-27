# Chromify – Node.js CI/CD Deployment using Jenkins and Webhooks

## Project Overview

This project demonstrates the deployment of a Node.js application on an AWS EC2 instance using a Jenkins CI/CD pipeline.

The application source code is maintained in GitHub. A GitHub webhook triggers Jenkins whenever changes are pushed to the repository. Jenkins retrieves the latest code and deploys the application to the EC2 instance.

## Technologies Used

- AWS EC2
- Linux
- Node.js
- Express.js
- Git
- GitHub
- Jenkins
- GitHub Webhook
- SSH
- SCP
- PM2

## Architecture

Developer
    |
    | Git Push
    v
GitHub Repository
    |
    | GitHub Webhook
    v
Jenkins Server
    |
    | Pipeline Execution
    v
Build and Deployment Stages
    |
    | SSH / SCP
    v
AWS EC2 Instance
    |
    v
Node.js Application

## Project Structure

nodejs-app/
│
├── app.js
├── package.json
├── jenkinsfile
│
└── public/
    ├── index.html
    ├── css/
    │   └── style.css
    └── js/
        └── app.js

## AWS EC2 Configuration

1. Launched an AWS EC2 instance.
2. Connected to the instance using SSH.
3. Installed Node.js and npm.
4. Installed PM2 to manage the Node.js application.
5. Configured the required security group rules.
6. Prepared the EC2 instance for application deployment.

## Jenkins Configuration

1. Installed and configured Jenkins.
2. Created a Jenkins Pipeline job.
3. Connected the GitHub repository to Jenkins.
4. Configured the pipeline using the Jenkinsfile.
5. Configured SSH access between Jenkins and EC2.
6. Configured a GitHub webhook to trigger Jenkins automatically.

## CI/CD Workflow

1. Developer makes changes to the application.
2. Changes are committed and pushed to GitHub.
3. GitHub webhook triggers Jenkins.
4. Jenkins starts the pipeline automatically.
5. Jenkins pulls the latest source code.
6. Application files are transferred to EC2 using SSH/SCP.
7. Dependencies are installed.
8. Application is restarted using PM2.
9. Deployed application is verified through the EC2 public address.

## Deployment Verification

- Checked Jenkins build status.
- Verified pipeline execution through Console Output.
- Checked the Node.js process using PM2.
- Accessed the application through the EC2 public address.

## 📸 Project Screenshots

### Instances
![Intances](./screenshots/instances.png)

### Jenkins Build
![Jenkins Build](./screenshots/Jenkins-build.png)

### Github Repositories
![Github Repositories](./screenshots/github-repo.png)

### Webhooks Automation
![webhooks](./screenshots/webhooks.png)

### Chromify Homepage
![Chromify Homepage](./screenshots/chromify-homepage.png)



```
## 🎯 Learning Outcomes

-   Building and deploying a Node.js application.
-   Working with Git branches, commits and pull requests.
-   Managing source code using GitHub.
-   Configuring GitHub Webhooks.
-   Creating Jenkins CI/CD pipelines.
-   Deploying applications on AWS EC2.
-   Understanding practical DevOps workflows.

## 👨‍💻 Author

**Aditya Pandit**

Cloud & DevOps Student

------------------------------------------------------------------------

⭐ If you find this project useful, feel free to explore the repository!
