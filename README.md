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
![01_minikube_start](./assest/status.png)
![get node](./assest/get%20nodes.png)
![logs](./assest/logs.png)
![describe](./assest/describe.png)
![URL](./assest/URL.png)
![deployment](./assest/deployment.png)
![01_minikube_delete](./assest/delete.png)
![kubectl](./assest/kubectl.png)





### **Step 1 — Install Minikube & Start the Cluster**
```bash
minikube start --driver=docker
minikube status
kubectl get nodes




## ✅ Conclusion
- Local Kubernetes cluster successfully set up using **Minikube** with **Docker** driver.
- Deployed and exposed an Nginx application.
- Verified deployment through browser access.
- Scaled pods and verified new replicas.
- Checked pod details and logs.
- All deliverables for **Task 5** completed.
EOF