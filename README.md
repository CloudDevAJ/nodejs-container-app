
# Dockerized Node.js Application with CI/CD

A containerized Node.js web application using Express, Docker, GitHub Actions, and Docker Hub.

This project demonstrates how application packaging and container image publishing can be automated through a CI/CD workflow.

## Project Overview

The application runs a lightweight Express web server inside a Docker container.

GitHub Actions automatically builds and publishes the Docker image to Docker Hub whenever changes are pushed to the main branch.

The project was developed to gain practical experience with containerization, version control, and deployment automation.

## Technologies Used

| Technology | Purpose |
|---|---|
| Node.js | Application runtime |
| Express.js | Web server framework |
| Docker | Application containerization |
| Docker Hub | Container image registry |
| GitHub Actions | Build and publishing automation |
| Git | Version control |

## Key Features

- Lightweight Express web application.
- Configurable application port.
- Docker-based application packaging.
- Automated Docker image builds.
- Automated image publishing to Docker Hub.
- GitHub Secrets for registry authentication.
- Dependency management using npm.
- Optimized Docker build context using .dockerignore.

## Architecture

```mermaid
flowchart TD
    Dev[Developer] -->|Git Push| GitHub[GitHub Repository]
    GitHub -->|Trigger Workflow| Actions[GitHub Actions]
    Actions --> Build[Build Docker Image]
    Build -->|Push Image| Hub[Docker Hub]
    Hub -->|Pull Image| Container[Docker Container]
    Container --> App[Node.js Express Application]
    User[Web Browser] -->|HTTP Port 3000| App
```

## How It Works

1. The developer modifies the application source code.
2. Changes are committed and pushed to the main branch.
3. GitHub Actions automatically starts the workflow.
4. The workflow checks out the repository.
5. GitHub Actions authenticates with Docker Hub using GitHub Secrets.
6. Docker builds the application image.
7. The image is published to Docker Hub.
8. The published image can be pulled and executed in a Docker environment.

## Repository Structure

```text
nodejs-container-app/
├── .github/
│   └── workflows/
│       └── docker-deploy.yml
├── .dockerignore
├── .gitignore
├── Dockerfile
├── package.json
├── package-lock.json
├── server.js
└── README.md
```

## Setup and Usage

### Prerequisites

- Docker
- Git
- Node.js and npm for local execution without Docker

### Clone the Repository

```bash
git clone https://github.com/CloudDevAJ/nodejs-container-app.git
cd nodejs-container-app
```

### Build the Docker Image

```bash
docker build -t nodejs-container-app .
```

### Run the Container

```bash
docker run --rm -p 3000:3000 nodejs-container-app
```

Open the application at:

http://localhost:3000

### Run Using Docker Hub

```bash
docker pull vermanuj01/ajvirtuallab:latest
docker run --rm -p 3000:3000 vermanuj01/ajvirtuallab:latest
```

## GitHub Actions Workflow

The workflow is defined in:

`.github/workflows/docker-deploy.yml`

It automatically performs the following operations:

- Checks out the source code.
- Authenticates with Docker Hub.
- Builds the Docker image.
- Publishes the image to Docker Hub.

The workflow also contains a placeholder deployment stage. Actual deployment to a remote server has not yet been implemented.

## Security and Repository Management

- Docker Hub authentication is managed through GitHub Secrets.
- Registry credentials are not stored directly in the workflow.
- Node.js dependencies are excluded from version control using .gitignore.
- Unnecessary local files are excluded from Docker builds using .dockerignore.
- package-lock.json is retained for dependency management.

### Required GitHub Secrets

| Secret | Purpose |
|---|---|
| DOCKER_USERNAME | Docker Hub username |
| DOCKER_PASSWORD | Docker Hub authentication token or password |

A Docker Hub access token is recommended instead of an account password.

## What I Learned

This project helped me understand how containerization and automation work together in a software development workflow.

I gained practical experience with:

- Creating a basic Express application.
- Writing and understanding Dockerfiles.
- Building and running Docker containers.
- Publishing container images to Docker Hub.
- Configuring GitHub Actions workflows.
- Managing credentials using GitHub Secrets.
- Automating container image builds and publishing.
- Managing project dependencies and repository files.

## Project Limitations

- The application is a basic demonstration web server.
- Automated application testing has not been implemented.
- Remote server deployment is not implemented.
- The Dockerfile currently uses an older Node.js base image.
- Compatibility testing of future runtime upgrades remains pending.

## Future Improvements

- Upgrade to a supported Node.js LTS release.
- Add automated application tests.
- Add Docker image vulnerability scanning.
- Implement automated deployment to a remote server.
- Add versioned Docker image tags.
- Introduce container health checks.
- Deploy the application using Kubernetes.

## Project Background

This project originated from a Virtualization course lab at Sheridan College and was refined as part of my cloud computing portfolio.
