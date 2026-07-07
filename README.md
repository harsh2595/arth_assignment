## Deployment Process of a Web Application

1. The developer writes the application code.
2. The code is uploaded to a GitHub repository.
3. Jenkins downloads the latest code from GitHub.
4. Jenkins builds a Docker image using the Dockerfile.
5. Docker starts a container from the image.
6. Nginx serves the web application to users on port **8080**.
7. Finally, we check that the application is working by opening it in a browser and checking the container logs.
