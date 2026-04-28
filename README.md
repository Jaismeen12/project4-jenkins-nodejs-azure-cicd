Project 4: Jenkins CI/CD Pipeline for Node.js + MongoDB App on Azure

Aim: To build a CI/Cd pipeline where Jenkins will take code from GitHub, build it, package it, and deploy it to Azure App services. 

GitHub Repo
   |
   | 1. Jenkins CI Pipeline pulls code
   v
Jenkins Build Pipeline
   |
   | - npm install
   | - npm build
   | - npm test
   | - package app as artifact
   v
Jenkins Artifact Storage
   |
   | 2. Jenkins CD Pipeline retrieves artifact
   v
Jenkins Release Pipeline
   |
   | - Azure login using Service Principal
   | - deploy package to Azure App Service
   v
Azure App Service
   |
   | connects using connection string
   v
Azure Cosmos DB for MongoDB / MongoDB Database 

Tools & Technologies Used
Tool / Service	 - Purpose
GitHub - Source code repository
Jenkins	 - CI/CD automation
Docker - Running Jenkins container locally
Node.js - Application runtime
npm	 - Dependency management
Azure App Service  - Hosting Node.js application
Azure Cosmos DB for MongoDB	 - MongoDB-compatible database
Azure CLI	- Azure resource configuration
PowerShell	- Command-line execution
Kudu Zip Deploy	 - Deployment to Azure App Service

Jenkins Pipeline Stages
1. Clone Code
Clones the application source code from GitHub.

2. Install Dependencies
Installs Node.js dependencies using:
npm install

3. Build Validation
Validates installed dependencies using:
npm list --depth=0

4. Package Artifact
Packages the application into a ZIP file:

project4-build.zip
5. Archive Artifact
Stores the ZIP artifact inside Jenkins.

6. Deploy to Azure App Service
Deploys the ZIP artifact to Azure App Service using Azure publish profile credentials stored securely in Jenkins.

7. Verify Deployment
Checks whether the deployed Azure Web App is responding successfully.

Azure Resources Created: Resource Group, App Service Plan, Azure Web App, Azure Cosmos DB for MongoDB.

Final Outcome
The project successfully demonstrates a complete CI/CD workflow:
GitHub → Jenkins → Build Artifact → Azure App Service → Cosmos DB MongoDB

Skills Demonstrated
Jenkins pipeline creation
CI/CD automation
Azure App Service deployment
Azure Cosmos DB MongoDB integration
Docker-based Jenkins setup
Secure credential handling
Artifact packaging and deployment
Azure CLI usage
GitHub secret protection troubleshooting
Cloud deployment debugging

Author
Jaismeen Kaur
Cloud / DevOps Learner | Azure | Jenkins | Docker | CI/CD | GitHub
