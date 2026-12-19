# End-to-End Java CI/CD Pipeline Using Jenkins

## Project Overview

This project demonstrates an end-to-end Continuous Integration and Continuous Deployment (CI/CD) pipeline for a Java web application using Jenkins and DevOps tools.

The pipeline automates source code integration, application build, code quality analysis, artifact management, Docker image creation, vulnerability scanning, image publishing, and application deployment using Docker Swarm.

## Technologies Used

- GitHub – Source Code Management
- Jenkins – CI/CD Automation
- Apache Maven – Build Management
- SonarQube – Static Code Analysis
- Nexus Repository – Artifact Management
- Docker – Containerization
- Trivy – Container Vulnerability Scanning
- Docker Hub – Container Image Registry
- Docker Swarm – Container Orchestration
- AWS EC2 – Infrastructure

## CI/CD Pipeline Stages

1. **Code Checkout:** Pull application source code from GitHub.
2. **Build:** Compile and package the Java application using Maven.
3. **Code Quality Analysis:** Perform static code analysis using SonarQube.
4. **Quality Gate:** Validate code quality and stop the pipeline if the quality gate fails.
5. **Artifact Management:** Upload the generated WAR file to Nexus Repository.
6. **Docker Image Build:** Build application and database Docker images.
7. **Security Scanning:** Scan Docker images using Trivy.
8. **Image Registry:** Tag and push Docker images to Docker Hub.
9. **Deployment:** Deploy the application using Docker Stack on Docker Swarm.

## Pipeline Architecture

GitHub → Jenkins → Maven Build → SonarQube → Quality Gate → Nexus → Docker Build → Trivy Scan → Docker Hub → Docker Swarm Deployment

## Key Implementations

- Automated CI/CD pipeline using Jenkins Declarative Pipeline.
- Integrated SonarQube for code quality analysis.
- Configured Quality Gate validation.
- Automated WAR artifact upload to Nexus.
- Built separate application and database Docker images.
- Integrated Trivy for container vulnerability scanning.
- Automated Docker image publishing.
- Deployed application services using Docker Swarm Stack.

## Project Outcome

Successfully implemented an automated DevOps workflow that integrates build automation, code quality validation, artifact management, container security scanning, image publishing, and deployment.

## Learning Outcomes

Hands-on experience with Jenkins pipeline automation, Maven, SonarQube, Nexus, Docker, Trivy, Docker Hub, and Docker Swarm.

## Repository Structure

dockerwebapp/
│
├── src/
├── pom.xml
├── Jenkinsfile
├── Docker-app/
│   └── Dockerfile
├── Docker-db/
│   └── Dockerfile
├── compose.yml
├── README.md
├── .gitignore
└── screenshots/
    ├── jenkins-pipeline.png
    ├── sonarqube.png
    ├── nexus.png
    ├── trivy-scan.png
    └── docker-swarm.png

## Repository

Source code and pipeline configuration are maintained in this GitHub repository.
