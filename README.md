# Microservices CI/CD Project 🚀

This project demonstrates a **real-time CI/CD pipeline** for a microservices-based application using **Flask, Docker, Jenkins, and Kubernetes**.

---

## 📂 Project Structure
```
microservices-ci-cd/
│── service-a/               # Flask microservice A
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
│
│── service-b/               # Flask microservice B
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
│
│── jenkins/                 # Jenkins pipeline
│   └── Jenkinsfile
│
│── k8s/                     # Kubernetes manifests
│   ├── service-a-deployment.yaml
│   └── service-b-deployment.yaml
```
---

## 🛠 Prerequisites
- Docker 🐳  
- kubectl (Kubernetes CLI)  
- minikube or a Kubernetes cluster  
- Jenkins (with Docker + K8s plugins)  
- Git  

---

## 🚀 Step-by-Step Setup

### 1️⃣ Extract Project
```bash
unzip microservices-ci-cd.zip
cd microservices-ci-cd
```

### 2️⃣ Build Docker Images
```bash
docker build -t service-a:latest ./service-a
docker build -t service-b:latest ./service-b

# (Optional) Push to DockerHub or AWS ECR
docker tag service-a:latest <dockerhub-user>/service-a:latest
docker push <dockerhub-user>/service-a:latest

docker tag service-b:latest <dockerhub-user>/service-b:latest
docker push <dockerhub-user>/service-b:latest
```

### 3️⃣ Deploy to Kubernetes
```bash
minikube start  # if running locally

kubectl apply -f k8s/service-a-deployment.yaml
kubectl apply -f k8s/service-b-deployment.yaml

kubectl get pods
kubectl get svc
```

Access services locally:
```bash
minikube service service-a
minikube service service-b
```

### 4️⃣ Jenkins CI/CD
- Create a **Pipeline job** in Jenkins.  
- Point to `jenkins/Jenkinsfile`.  
- Pipeline stages:
  - **Build** → Build Docker images  
  - **Test** → Run unit tests  
  - **Push** → Push images to registry  
  - **Deploy** → Apply K8s manifests  

Run pipeline → Fully automated CI/CD 🚀

### 5️⃣ Verify Deployment
```bash
kubectl port-forward svc/service-a 8080:80
curl http://localhost:8080

kubectl port-forward svc/service-b 8081:80
curl http://localhost:8081
```

---

## 🔧 Optional Enhancements
- Add **Prometheus + Grafana** for monitoring  
- Add **SonarQube** for code quality  
- Use **Blue-Green / Canary Deployments**  
- Add **Slack/Email notifications** in Jenkins  

---

## 📌 Summary
This project covers:
- Microservices (Flask apps)  
- Dockerization  
- Jenkins CI/CD  
- Kubernetes deployment  

It’s a **real-world DevOps workflow** for practice and demos. 🎯
