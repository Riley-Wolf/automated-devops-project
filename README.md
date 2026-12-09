# Automated CI/CD Pipeline for a Dockerized Flask Application

A containerized Python Flask application with automated testing, a production-oriented WSGI server, and Docker health monitoring. This project is designed to demonstrate practical DevOps concepts, including application deployment, containerization, and infrastructure automation.

## Project Overview

This project implements a Flask web application packaged into a Docker container. Gunicorn serves the application using multiple worker processes, while Docker HEALTHCHECK monitors application availability through a dedicated health endpoint.

The long-term objective is to develop a complete CI/CD pipeline that automatically tests, builds, and deploys application updates using GitHub Actions and an Ubuntu Linux server.

## Project Objective

The objective of this project is to develop practical experience with DevOps workflows by progressively implementing application testing, containerization, deployment automation, and infrastructure management.

The completed implementation and future enhancements will demonstrate how application development and operational processes can be integrated into a repeatable and automated deployment workflow.

## Technologies

| Technology | Purpose |
|---|---|
| Python | Application development |
| Flask | Web application framework |
| Pytest | Automated application testing |
| Docker | Application containerization |
| Gunicorn | Production WSGI application server |
| Linux | Container runtime environment |
| Git & GitHub | Version control and source code management |
| YAML | Docker and future CI/CD configuration |

## Application Features

The Flask application provides four HTTP endpoints:

| Endpoint | Description |
|---|---|
| `/` | Returns the application homepage |
| `/health` | Returns application health status |
| `/info` | Returns application version and environment information |
| `/version` | Returns application version and name |

### Automated Testing

Pytest is used to validate application functionality and endpoint responses.

Current test coverage includes:
- Homepage response validation.
- Health endpoint status validation.
- Application version and name validation.

Run the test suite locally:

```bash
python -m pytest -v
```

**Current result:** 3 tests passing.

## Docker Implementation

The application is containerized using a custom Dockerfile based on the official `python:3.13-slim` image.

The Docker configuration:
- Establishes an isolated application working directory.
- Installs Python dependencies from `requirements.txt`.
- Copies application source files into the container.
- Exposes port `5001`.
- Starts the application using Gunicorn with two worker processes.
- Implements a Docker health check against the `/health` endpoint.

### Build the Docker Image

```bash
docker build -t automated-devops-project .
```

### Run the Container

```bash
docker run -d --name flask-devops-app -p 5001:5001 automated-devops-project
```

The application is accessible at:

```text
http://localhost:5001
```

### Monitor Container Status

```bash
docker ps
```

### View Application Logs

```bash
docker logs flask-devops-app
```

### Check Container Health

```bash
docker inspect --format='{{json .State.Health}}' flask-devops-app
```

The Docker health check periodically sends an HTTP request to the application's `/health` endpoint and reports the container's health status.

## Project Structure

```text
automated_devops_project/
│
├── .github/
│   └── workflows/       # Planned GitHub Actions workflows
│
├── tests/
│   └── test_app.py      # Automated application tests
│
├── .dockerignore        # Excludes unnecessary Docker build files
├── .gitignore           # Excludes unnecessary Git files
├── app.py               # Flask application
├── Dockerfile           # Docker image configuration
├── requirements.txt     # Python dependencies
└── README.md            # Project documentation
```

## Continuous Deployment & Cloud Hosting

### Overview

Extended the existing GitHub Actions CI workflow to implement a complete CI/CD pipeline. The application now automatically builds, publishes, and deploys its Docker image to Render whenever changes are pushed to the `main` branch.

The deployment process uses GitHub Actions, GitHub Container Registry (GHCR), and Render.

### Deployment Architecture

**Pipeline:**

1. Developer pushes changes to the GitHub repository.
2. GitHub Actions checks out the repository and installs Python dependencies.
3. Pytest executes the automated application tests.
4. Docker Buildx builds the application image for `linux/amd64`.
5. GitHub Actions authenticates with GitHub Container Registry.
6. The Docker image is published to GHCR.
7. GitHub Actions sends a POST request to the Render Deploy Hook.
8. Render pulls the updated Docker image and deploys the application.
9. Render starts the application and monitors its health endpoint.

**Technology Stack:**
- GitHub Actions – CI/CD workflow automation
- Docker Buildx – Multi-platform Docker image building
- GitHub Container Registry (GHCR) – Docker image storage
- Render – Cloud application hosting
- Gunicorn – Production WSGI server
- Flask – Python web application

### 1. GitHub Actions Workflow

Updated `.github/workflows/ci.yml` to extend the existing continuous integration workflow with automated Docker image publishing and deployment.

The workflow runs when:
- Code is pushed to the `main` branch.
- A pull request targets the `main` branch.

The workflow includes the following stages:

**Automated Testing**
- Checks out the repository using `actions/checkout@v6`.
- Configures Python 3.13 using `actions/setup-python@v7`.
- Installs dependencies from `requirements.txt`.
- Executes automated tests using `python -m pytest -v`.

**Docker Image Building**
- Configures Docker Buildx.
- Builds the Docker image using the repository's Dockerfile.
- Targets the `linux/amd64` architecture for compatibility with the Render hosting environment.

**Container Registry Authentication**
- Authenticates with GitHub Container Registry using GitHub's automatically provided `GITHUB_TOKEN`.
- Uses the `packages: write` permission to authorize package publishing.

**Image Publishing**
- Builds and publishes the Docker image to GHCR.
- Uses the following image name and tag:

```text
ghcr.io/riley-wolf/automated-devops-project:latest
```

- Publishes the image only when code is pushed to `main`.
- Pull requests execute the testing and Docker build stages without publishing an image.

### 2. GitHub Container Registry

Configured GitHub Container Registry to store the application's Docker image.

**Container Image:**

```text
ghcr.io/riley-wolf/automated-devops-project:latest
```

The package visibility was configured as **Public**, allowing Render to pull the image without additional registry authentication.

GitHub Actions automatically updates the `latest` image tag whenever a new successful push to `main` publishes an image.

### 3. Render Cloud Deployment

Deployed the containerized Flask application using Render's Docker-based Web Service hosting.

**Deployment Configuration:**

| Setting | Value |
|---|---|
| Service Name | automated-devops-project |
| Runtime | Docker |
| Container Registry | GitHub Container Registry |
| Docker Image | `ghcr.io/riley-wolf/automated-devops-project:latest` |
| Instance Type | Free |
| Application Port | 5001 |
| Health Check Path | `/health` |

**Environment Variables:**

Configured the following environment variable in Render:

```text
PORT=5001
```

This matches the port used by Gunicorn inside the Docker container.

**Health Monitoring:**

Configured Render to periodically check the application's existing `/health` endpoint.

The endpoint returns:

```json
{
  "status": "healthy"
}
```

No additional Docker command or pre-deployment command was required because the existing Dockerfile already defines the Gunicorn startup command.

### 4. Automated Render Deployment

Created a Render Deploy Hook to allow GitHub Actions to trigger new deployments automatically.

Stored the generated deploy hook URL as an encrypted GitHub repository secret:

```text
RENDER_DEPLOY_HOOK_URL
```

Added a deployment step to `.github/workflows/ci.yml` that executes after the Docker image has been successfully published.

The deployment step uses:

```yaml
# Trigger deployment on Render
- name: Deploy to Render
  if: github.event_name == 'push'
  run: |
    curl --fail --silent --show-error \
      -X POST "$RENDER_DEPLOY_HOOK_URL"
  env:
    RENDER_DEPLOY_HOOK_URL: ${{ secrets.RENDER_DEPLOY_HOOK_URL }}
```

This sends a POST request to Render's deploy hook after publishing the updated Docker image.

The deployment hook URL is stored securely in GitHub Secrets rather than hardcoded into the workflow.

### 5. Deployment Verification

Successfully executed the complete CI/CD pipeline and confirmed that Render deployed the updated Docker image.

**Deployment Results:**
- GitHub Actions workflow completed successfully.
- Automated Python tests passed.
- Docker image built successfully.
- Docker image published to GHCR.
- Render deployment hook executed successfully.
- Render completed the deployment and reported the service as Live.

**Deployment Commit:**

```text
ffc0ca1
```

**Public Application URL:**

https://automated-devops-project.onrender.com/

Verified that all four application endpoints were accessible through the public deployment:

| Endpoint | Expected Response |
|---|---|
| `/` | DevOps Demo App |
| `/health` | Application health status |
| `/info` | Application version and environment |
| `/version` | Application version and name |

All four endpoints returned the expected responses.

### Final Result

Implemented an automated CI/CD deployment pipeline that connects GitHub, GitHub Actions, GitHub Container Registry, Docker, and Render.

Application updates pushed to `main` automatically trigger testing, Docker image building, container registry publishing, and cloud deployment.

The project now demonstrates an end-to-end workflow for building, testing, containerizing, publishing, and deploying a Python web application.