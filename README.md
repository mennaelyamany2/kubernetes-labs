# Kubernetes Lab 1 – My First Pod and Service

## 📖 Scenario

As a new member of the platform team, the goal of this lab is to verify access to the Kubernetes cluster by deploying a simple **Nginx web application**.
The application will display a custom message and will be exposed internally using a Kubernetes Service so another team member can access it for testing.

---

## 🎯 Objectives

* Deploy a Pod using **imperative commands**
* Deploy a Pod using a **declarative YAML file**
* Inspect the Pod lifecycle and logs
* Expose the Pod internally using a **ClusterIP Service**
* Verify the application from inside the cluster

---

## 📂 Project Structure

```
.
├── index.html
├── pod.yaml
├── service.yaml
└── README.md
```

---

## 🚀 Tasks

### Task 1 – Create an Nginx Pod (Imperative)

Run an Nginx Pod using a kubectl command.

```
kubectl run nginx-pod --image=nginx
```

---

### Task 2 – Create an Nginx Pod (Declarative)

Create a Pod using a YAML configuration file.
The Pod should serve a custom **index.html** page with the message:

```
Hello from My First Lab
```

Apply the configuration:

```
kubectl apply -f pod.yaml
```

---

### Task 3 – Inspect the Pod

Check the status and lifecycle of the Pod.

List pods:

```
kubectl get pods
```

Describe the Pod:

```
kubectl describe pod nginx-pod
```

View logs:

```
kubectl logs nginx-pod
```

---

### Task 4 – Expose the Pod Using a Service

Create a **ClusterIP Service** to expose the Pod internally within the cluster.

```
kubectl apply -f service.yaml
```

Check the service:

```
kubectl get svc
```

---

### Task 5 – Verify the Application

Execute a command inside the Pod to confirm the custom HTML file and test the service endpoint.

Enter the Pod:

```
kubectl exec -it nginx-pod -- /bin/bash
```

Check the HTML file:

```
cat /usr/share/nginx/html/index.html
```

Test the service:

```
curl nginx-svc
```

---

## ✅ Expected Result

* The Nginx Pod should be running successfully.
* The custom **index.html** file should return the message:

```
Hello from My First Lab
```

* The application should be reachable internally through the **ClusterIP Service**.

---

## 🛠 Technologies Used

* Kubernetes
* Nginx
* kubectl
* YAML configuration files
