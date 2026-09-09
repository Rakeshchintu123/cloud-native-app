This project demonstrates an end-to-end **CI/CD pipeline** for deploying a containerized Python Flask application using **Jenkins, Docker, Kubernetes and Minikube**.

The application is automatically tested, containerized with Docker, loaded into Minikube, and deployed using Kubernetes manifests.

 🏗️ Architecture

Developer
    │
    ▼
  GitHub
    │
    ▼
  Jenkins
    │
    ├── Test Python Application
    │
    ├── Build Docker Image
    │
    └── Deploy to Minikube
             │
             ▼
       Kubernetes Cluster
             │
      ┌──────┼──────┐
      ▼      ▼      ▼
     Pod    Pod    Pod
      │      │      │
      └──────┼──────┘
             ▼
      Kubernetes Service
        Port 80 → 5002
             │
             ▼
          Browser
```

🛠️ Technologies Used

* **Python / Flask** – Application
* **Docker** – Containerization
* **Kubernetes** – Container orchestration
* **Minikube** – Local Kubernetes cluster
* **Jenkins** – CI/CD automation
* **GitHub** – Source code management
* **kubectl** – Kubernetes management

 📂 Project Structure


cloud-native-app/
│
├── app/
│   ├── app.py
│   ├── requirements.txt
│   └── templates/
│       └── index.html
│
├── kubernetes/
│   ├── deployment.yaml
│   └── service.yaml
│
├── Dockerfile
├── Jenkinsfile
└── README.md
```

 🚀 Application

The Flask application runs on **port 5002**.

Home Page

```text
/
```

### Health Check

```text
/health
```

Returns:

```text
Application is healthy
```

## 🐳 Docker

### Docker Port

The application listens on:

```text
Container Port: 5002
```

Build the Docker image:

```bash
docker build -t aws-devops-app:14 .
```

Run locally:

```bash
docker run -d -p 5002:5002 --name cloud-native-app aws-devops-app:14
```

Port mapping:

```text
Host Port 5002 → Container Port 5002
```

Test locally:

```text
http://localhost:5002
```

Health check:

```text
http://localhost:5002/health
```

## ☸️ Minikube Setup

Start Minikube:

```bash
minikube start --driver=docker
```

Check the cluster:

```bash
minikube status
```

Check nodes:

```bash
kubectl get nodes
```

## 📦 Load Docker Image into Minikube

```bash
minikube image load aws-devops-app:14
```

Verify:

```bash
minikube image ls
```

## 🚢 Kubernetes Deployment

Deploy the application:

```bash
kubectl apply -f kubernetes/deployment.yaml
```

Deploy the service:

```bash
kubectl apply -f kubernetes/service.yaml
```

Check pods:

```bash
kubectl get pods
```

Check services:

```bash
kubectl get services
```

### Kubernetes Port Mapping

The Kubernetes deployment exposes the application on:

```text
Container Port: 5002
```

The Kubernetes Service exposes:

```text
Service Port: 80
        ↓
Target Port: 5002
        ↓
Application Container
```

Therefore:

```text
Browser → Service :80 → Pod :5002
```

## 🌐 Access the Application

Run:

```bash
minikube service cloud-native-app-service
```

Or get the service URL:

```bash
minikube service cloud-native-app-service --url
```

Open the generated URL in your browser.

## 🔄 CI/CD Pipeline

Jenkins automates the following process:

```text
GitHub
  ↓
Jenkins Checkout
  ↓
Python Testing
  ↓
Docker Build
  ↓
Load Image into Minikube
  ↓
Kubernetes Deployment
  ↓
Deployment Verification
```

## 📈 Kubernetes Scaling

Scale the application to 5 replicas:

```bash
kubectl scale deployment cloud-native-app --replicas=5
```

Check:

```bash
kubectl get pods
```

Scale back to 3 replicas:

```bash
kubectl scale deployment cloud-native-app --replicas=3
```

## ❤️ Health Checks

Kubernetes uses health checks to monitor the application.

Health endpoint:

```text
/health
```

Health check port:

```text
5002
```

The deployment includes:

* Readiness Probe
* Liveness Probe

This helps Kubernetes identify whether the application is ready to receive traffic and whether the container is healthy.

## 🔍 Useful Commands

Check all resources:

```bash
kubectl get all
```

Check deployment:

```bash
kubectl get deployment
```

Check pods:

```bash
kubectl get pods -o wide
```

View pod logs:

```bash
kubectl logs <pod-name>
```

Describe a pod:

```bash
kubectl describe pod <pod-name>
```

Check rollout:

```bash
kubectl rollout status deployment/cloud-native-app
```

## 🎯 Key Features

* Automated CI/CD using Jenkins
* Docker-based application containerization
* Kubernetes deployment using Minikube
* Multiple application replicas
* Kubernetes health checks
* Service-based application access
* Automated deployment verification
* Local cloud-native development environment

## 💼 Resume Description

**CI/CD Deployment of a Dockerized Python Application on Kubernetes Using Jenkins and Minikube**

* Automated CI/CD using Jenkins.
* Containerized application using Docker.
* Deployed application on Minikube Kubernetes.
* Configured Kubernetes scaling and health checks.
* Managed deployments using kubectl.

## 👨‍💻 Project Workflow

```text
Code → GitHub → Jenkins → Test → Docker Build
                                      ↓
                              Minikube Image Load
                                      ↓
                              Kubernetes Deploy
                                      ↓
                                  Pods :5002
                                      ↓
                            Service :80 → :5002
                                      ↓
                                  Browser
```
