# 🖥️ Task 5 — Build a Kubernetes Cluster Locally with Minikube

## 🎯 Objective
Deploy and manage an application in **Kubernetes** using **Minikube**, **kubectl**, and **Docker**.

---

## 🛠 Tools Used
- **Minikube** (v1.36.0)
- **kubectl** (v1.32.2)
- **Docker** (v28.3.2)
- **OS:** Ubuntu (WSL) / Windows 11

---

## 📋 Steps & Proof of Work

### **Step 1 — Install Minikube & Start the Cluster**
```bash
minikube start --driver=docker
minikube status
kubectl get nodes
