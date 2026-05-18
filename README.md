# 💬 Real-Time Full-Stack Chat Application on Kubernetes

This project delivers a secure, highly scalable, and production-ready real-time chat infrastructure orchestrated inside a Kubernetes cluster. 

## 📝 Introduction
The application is designed using a decoupled microservices architecture, ensuring high availability, automated service discovery, and persistent cloud-native state management.

---

## 🏗️ Detailed Architecture & Workflow

Manager Workflow Image Link: https://github.com/user-attachments/assets/f845a188-8e70-42f7-8577-30af38e83053

* **Frontend (React & Nginx Proxy):** Renders the UI and routes browser traffic. Communicates via REST APIs and handles instant bi-directional messaging over WebSockets.
* **Backend (Node.js/Express & Socket.io):** Manages server-side routing, payload structures, session controls, and tokens.
* **Database (MongoDB Stateful Node):** Serves as the persistent storage layer for user states, authentication mapping, and message logs.

---

## ✨ Enterprise Features
* **Real-time Synchronization:** Instant data exchange using low-latency Socket.io layers.
* **Secure Auth Handshake:** Robust session mapping driven by JWT encryption.
* **Isolated Environments:** Centralized metadata control through K8s ConfigMaps & Secrets.
* **Dynamic UI Framework:** Modern viewport design using React, TailwindCSS, and DaisyUI.
* **State Integrity:** Smooth profile uploads and persistent online/offline state checks.

---

## 🛠️ Infrastructure Tech Stack
* **Orchestration Engine:** Kubernetes (Minikube Core)
* **Web Ingress/Proxy:** Nginx
* **Runtime Environments:** Node.js, Express, Zustand (State Management)
* **Database Stack:** MongoDB (Secured via Cluster RBAC)
* **Container Runtime:** Docker

---

## 🔧 Production Setup & Deployment Sequence

Follow this precise execution order to initialize the microservices mesh within the cluster namespace:

### 1. Security & Configuration Initialization
Inject configurations and database encryption properties ahead of the runtime lifecycle:
```bash
kubectl apply -f k8s/app-configmap.yml
kubectl apply -f k8s/mongo-secret.yml


2. Database Deployment
Launch the stateful database layer inside the cluster network:

Bash
kubectl apply -f k8s/mongodb-deployment.yml

3. API Core Engine Deployment
Deploy the backend server. The pod auto-injects dynamic tokens using JWT_SECRET and MONGO_URL definitions from the ConfigMap:

Bash
kubectl apply -f k8s/backend-deployment.yml
4. User Interface Deployment
Spin up the front-end web engine to expose routing endpoints:

Bash
kubectl apply -f k8s/frontend-deployment.yml
🔍 Verification & Network Access
Monitor deployment stability until all pod runtimes hit the active status:

Bash
kubectl get pods -n chat-app -w
Establish a secure network bridge to expose the containerized frontend to your local host:

Bash
kubectl port-forward svc/frontend-service 9005:80 -n chat-app
Local Domain Endpoint: http://localhost:9005


Maintained by: Pawan Jaiswal