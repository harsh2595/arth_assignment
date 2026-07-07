# Deployment Process of a Web Application

This project demonstrates a simple CI/CD workflow for deploying a web application using **Git**, **GitHub**, **Docker**, **Docker Compose**, **Jenkins**, and **Nginx**.

## Deployment Workflow

1. **Develop the Application**
   - The developer writes the application code and stores all project files locally.

2. **Push Code to GitHub**
   - The project is committed and pushed to a GitHub repository for version control.

3. **Jenkins Retrieves the Source Code**
   - Jenkins clones the latest version of the repository from GitHub using the configured pipeline.

4. **Build the Docker Image**
   - Jenkins builds a Docker image using the provided `Dockerfile`.

5. **Deploy the Docker Container**
   - A Docker container is created and started from the newly built image.

6. **Serve the Application**
   - Nginx serves the web application and makes it accessible on **port 8080**.

7. **Verify the Deployment**
   - The deployment is verified by:
     - Opening the application in a web browser (`http://localhost:8080`)
     - Checking the running Docker container
     - Viewing the container logs to ensure the application is running successfully.

## Deployment Flow

```text
Developer
    │
    ▼
GitHub Repository
    │
    ▼
Jenkins Pipeline
    │
    ▼
Docker Build
    │
    ▼
Docker Container
    │
    ▼
Nginx Web Server
    │
    ▼
Users (Browser)
```