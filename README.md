## Overview of the Project

The project follows these major steps:

1. Create Docker configuration files
2. Build a Docker image
3. Push the Docker image to Docker Hub
4. Push source code to GitHub
5. Deploy the service to Render

---

## 1. Create Docker Configuration

### Dockerfile

A `Dockerfile` was created to define the application environment and build instructions.
It includes:

* Base image selection (in this case: python:3.11-slim)
* Working directory setup
* Dependency installation (installing requirements.txt)
* Copying project files
* Exposing required ports
* Defining the startup command

### .dockerignore

A `.dockerignore` file was added to exclude unnecessary files from the Docker build context
This reduces image size and improves build performance.

---

## 2. Build the Docker Image

The Docker image was built locally using:

```bash
docker build -t <image-name> .
```

Example:

```bash
docker build -t calculator-app .
```

To verify the image:

```bash
docker images
```

---

## 3. Push Docker Image to Docker Hub

After building the image:

### Login to Docker Hub

```bash
docker login
```

### Push the Image

```bash
docker tag calculator-app:latest <dockerhub-username>/<repository-name>:<tag>
docker push <dockerhub-username>/<repository-name>:<tag>
```

Example:

```bash
docker tag calculator-app:latest shikharm31/devops-assignment:latest
docker push shikharm31/devops-assignment
```
This will create a new repository and upload your docker image to docker hub.
The image is now publicly available on Docker Hub.

---

## 4. Push Code to GitHub

The project source code was pushed to a GitHub repository.

### Initialize Git (if not already initialized)

```bash
git init
git add .
git commit -m "Initial commit"
```

### Connect to Remote Repository

```bash
git remote add origin https://github.com/<username>/<repository-name>.git
git branch -M main
git push -u origin main
```

The source code is now version-controlled and available on GitHub.

---

## 5. Deploy to Render

The application was deployed to Render using the following steps:

1. Create a new Web Service.
2. Connect the GitHub repository.
3. Configure build and start commands (if required). Here we are directly deploying a docker image, so no additional steps needs to be taken
4. Deploy the service.

### Render Deployment Link

```
https://devops-assignment-0wgp.onrender.com/
```

## Deployment Architecture Summary

* Source Code → GitHub
* Containerized App → Docker Image
* Image Repository → Docker Hub
* Hosting Platform → Render

---

## Useful Commands Summary

| Action                | Command                                       |
| --------------------- | --------------------------------------------- |
| Build Image           | `docker build -t app:latest .`       |
| List Images           | `docker images`                               |
| Login to Docker Hub   | `docker login`                                |
| Image tag to repo     | `docker tag <image-name>:<tag> <username>/repo-name:<tag>`|
| Push Image            | `docker push <username>/<repo>:latest`        |
| Run Container Locally | `docker run -it -p 3000:3000 <image-name>:latest` |

* -it : is used for interactive terminal, otherwise it will run in background

---

