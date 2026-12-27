# Cow wisdom web server

## Prerequisites

```
sudo apt install fortune-mod cowsay -y
```

## How to use?

1. Run `./wisecow.sh`
2. Point the browser to server port (default 4499)

## What to expect?
![wisecow](https://github.com/nyrahul/wisecow/assets/9133227/8d6bfde3-4a5a-480e-8d55-3fef60300d98)

# Problem Statement
Deploy the wisecow application as a k8s app

## Requirement
1. Create Dockerfile for the image and corresponding k8s manifest to deploy in k8s env. The wisecow service should be exposed as k8s service.
2. Github action for creating new image when changes are made to this repo
3. [Challenge goal]: Enable secure TLS communication for the wisecow app.

## Expected Artifacts
1. Github repo containing the app with corresponding dockerfile, k8s manifest, any other artifacts needed.
2. Github repo with corresponding github action.
3. Github repo should be kept private and the access should be enabled for following github IDs: nyrahul


---

# DevOps Implementation

## Project Overview

The Wisecow application has been containerized using Docker
and deployed on Kubernetes using Minikube. GitHub Actions
is used to automate Docker image building, publishing and
deployment. TLS communication is implemented using NGINX
Ingress and a self-signed certificate.

## Technologies Used

- Docker and Docker Hub
- Kubernetes
- Minikube
- GitHub Actions
- NGINX Ingress Controller
- OpenSSL
- Windows 11 and WSL Ubuntu

## Architecture

```text
GitHub Repository
        |
        v
GitHub Actions (CI)
        |
        v
Docker Hub
        |
        v
GitHub Actions (CD - Self-hosted Runner)
        |
        v
Kubernetes Deployment (2 Replicas)
        |
Kubernetes Service
        |
NGINX Ingress (TLS)
        |
      User
```

## Docker Containerization

A Dockerfile was created to package the Wisecow application
and its required dependencies.

Build the Docker image:

```bash
docker build -t wisecow:v1 .
```

Run the Docker container:

```bash
docker run -d --name wisecow-container -p 4499:4499 wisecow:v1
```

Application URL:

http://localhost:4499

### Docker Image

![Docker Image](screenshots/docker-build.png)

### Docker Application

![Docker Application](screenshots/docker-app.png)

## Kubernetes Deployment

The application is deployed using Minikube with two replicas.

Kubernetes manifests are available in the `k8s` directory:

- deployment.yaml
- service.yaml
- ingress.yaml

Start Minikube:

```bash
minikube start --driver=docker
```

Apply the deployment and service:

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

Verify the deployment:

```bash
kubectl get pods
kubectl get svc
```

### Kubernetes Pods

![Kubernetes Pods](screenshots/kubernetes-pods.png)

### Kubernetes Service and Ingress

![Service and Ingress](screenshots/kubernetes-service-ingress.png)

## CI/CD Pipeline

The GitHub Actions workflow is available at:

`.github/workflows/ci-cd.yaml`

### Continuous Integration

- Triggered by pushes to the main branch.
- Builds the Docker image.
- Authenticates with Docker Hub using GitHub Secrets.
- Pushes images with latest and commit SHA tags.

### Continuous Deployment

- Runs after the build-and-push job succeeds.
- Uses a self-hosted Windows runner connected to Minikube.
- Updates the Kubernetes deployment with the commit SHA image.
- Verifies the deployment rollout status.

The self-hosted runner was used for local demonstration.
Deployment requires an active and configured runner.

### Self-hosted Runner Security

The CI/CD pipeline was successfully tested using a
self-hosted Windows runner connected to Minikube.

After successful testing, the personal laptop runner
was removed for security reasons.

Continuous Integration remains enabled by default.
The deployment job is controlled by the ENABLE_CD
repository variable.

To enable automated deployment:

1. Configure a secure self-hosted Windows runner
   with access to the Kubernetes cluster.
2. Navigate to Settings > Secrets and variables >
   Actions > Variables.
3. Create the repository variable ENABLE_CD
   with the value true.

When ENABLE_CD is not enabled, the deployment job
is skipped while Docker image building and publishing
continue normally.

The successful CI/CD execution before runner removal
is included in the project screenshots.

### Pipeline Execution

![GitHub Actions](screenshots/github-actions.png)

### Docker Hub Images

Docker Hub repository:

https://hub.docker.com/r/rahulkannan05/wisecow

![Docker Hub Tags](screenshots/dockerhub-tags.png)

## TLS Implementation

TLS communication is implemented using NGINX Ingress
and a self-signed certificate generated with OpenSSL.

Enable the Ingress controller:

```bash
minikube addons enable ingress
```

Generate the certificate:

```bash
mkdir -p certs

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/tls.key \
  -out certs/tls.crt \
  -subj "/CN=wisecow.local" \
  -addext "subjectAltName=DNS:wisecow.local"
```

Create the Kubernetes TLS secret:

```bash
kubectl create secret tls wisecow-tls \
  --cert=certs/tls.crt \
  --key=certs/tls.key
```

Apply the Ingress configuration:

```bash
kubectl apply -f k8s/ingress.yaml
```

Add the following entry to the Windows hosts file:

```text
127.0.0.1 wisecow.local
```

Start port forwarding from Windows PowerShell:

```powershell
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8443:443
```

Access the application:

https://wisecow.local:8443

Verify the HTTPS response from another PowerShell terminal:

```powershell
curl.exe -k -I https://wisecow.local:8443
```

The certificate is self-signed and intended for local
demonstration. Browser certificate warnings are expected.
The curl -k option bypasses certificate trust verification.

### HTTPS Verification

![HTTPS Verification](screenshots/https-wisecow.png)

### HTTPS Application

![HTTPS Application](screenshots/https-browser.png)

## Security

- Docker Hub credentials are managed using GitHub Secrets.
- TLS certificates and private keys are excluded from Git.
- Sensitive certificate files are excluded from the Docker build context.

## Conclusion

The Wisecow application was successfully containerized,
deployed on Kubernetes, integrated with a CI/CD pipeline
and configured for HTTPS communication.

## Implementation By

Rahul K

