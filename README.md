
# Dockerized Python Flask Application with GitHub Actions CI

A DevOps project demonstrating containerization of a Python Flask application using Docker and automated Continuous Integration (CI) using GitHub Actions.

## Project Overview

This project packages a Flask web application into a Docker container to provide a consistent runtime environment.

GitHub Actions automates the CI process by building the Docker image, running the container, and checking the application's health whenever code is pushed to the main branch or a pull request is created.

## Technologies Used

- **Python 3.11** – Application development
- **Flask** – Python web framework
- **Docker** – Application containerization
- **Git & GitHub** – Version control and code hosting
- **GitHub Actions** – CI automation
- **Ubuntu Linux** – Development environment

## Getting Started

### Prerequisites

- Docker
- Git

### 1. Clone the repository

```bash
git clone https://github.com/ReehaFathima/devops-python-app.git
cd devops-python-app
```

### 2. Build the Docker image

```bash
docker build -t devops-python-app .
```

### 3. Run the container

```bash
docker run -d -p 5000:5000 --name devops-container devops-python-app
```

### 4. Access the application

- Application: http://localhost:5000
- Health Check: http://localhost:5000/health

### 5. Stop and remove the container

```bash
docker stop devops-container
docker rm devops-container
```

## Continuous Integration with GitHub Actions

GitHub Actions automates the CI process whenever code is pushed to the `main` branch or a pull request is created targeting `main`.

### CI Pipeline Steps

1. **Checkout Repository:** Retrieves the project source code.
2. **Build Docker Image:** Builds the Docker image using the Dockerfile.
3. **Run Container:** Starts the application inside a Docker container.
4. **Health Check:** Sends a request to the `/health` endpoint to verify that the application is running successfully.

The workflow runs on GitHub-hosted Ubuntu runners and reports whether the build and health check succeed or fail.

Workflow configuration: `.github/workflows/ci.yml`

## Project Structure

```text
devops-python-app/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── app.py
├── requirements.txt
├── Dockerfile
├── README.md
└── .gitignore
```
