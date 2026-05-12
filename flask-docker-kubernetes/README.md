# Containerized Flask App with Docker & Kubernetes

A Python Flask web service containerized with **Docker** and deployed to a local **Kubernetes** cluster (Minikube). Demonstrates the full container lifecycle: image build, deployment, service exposure, horizontal scaling, and zero-downtime rolling updates.

Course project for **CSCI 346 (Cloud Computing) at CUNY Queens College**, Spring 2026.

## What the project demonstrates

| Concept | How it's shown |
|---|---|
| Containerization | Dockerfile builds a Python 3.11-slim image with Flask and the app on port 8080 |
| Local image registry | `eval $(minikube docker-env)` builds images directly into Minikube's Docker daemon, avoiding `ImagePullBackOff` |
| Declarative Kubernetes config | `deployment.yaml` and `service.yaml` define resources as YAML |
| Multi-replica deployment | `replicas: 2` runs two pod instances of the Flask app |
| Service exposure | `NodePort` service on port 30080 exposes the cluster-internal app to the host |
| Load balancing | Repeated browser requests return different pod hostnames, proving traffic is distributed |
| Horizontal scaling | `kubectl scale deployment my-flask-app --replicas=4` scales from 2 pods to 4 |
| Zero-downtime rolling update | `kubectl set image` rolls out v2 of the image while v1 pods stay up |

## Files

| File | What it does |
|---|---|
| `app.py` | Flask app — returns "Hello, Cloud!" with the pod hostname so load balancing is visible |
| `Dockerfile` | Builds a `python:3.11-slim` image, installs Flask, exposes port 8080 |
| `deployment.yaml` | Kubernetes Deployment: 2 replicas, image `my-flask-app:v1`, `imagePullPolicy: Never` |
| `service.yaml` | Kubernetes Service: NodePort type, exposes the app on node port 30080 |

## Running the project

### Prerequisites

- Docker Desktop
- `kubectl` (`brew install kubectl`)
- Minikube (`brew install minikube`)

### Steps

```bash
# 1. Start a local Kubernetes cluster on Docker
minikube start --driver=docker

# 2. Point your shell at Minikube's Docker daemon
#    (so kubectl can use locally-built images without a registry)
eval $(minikube docker-env)

# 3. Build the v1 image inside Minikube's Docker
docker build -t my-flask-app:v1 .

# 4. Apply the Deployment and Service
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

# 5. Verify two pods are Running
kubectl get pods

# 6. Get a browsable URL for the service
minikube service my-flask-service --url
# Open the URL — refresh repeatedly to see different pod hostnames (load balancing)
```

### Demonstrating scaling

```bash
kubectl scale deployment my-flask-app --replicas=4
kubectl get pods   # should show 4 Running pods
```

### Demonstrating a rolling update

```bash
# Edit app.py to change the greeting, then rebuild as v2
docker build -t my-flask-app:v2 .

# Roll out the new image — Kubernetes replaces pods one at a time
kubectl set image deployment/my-flask-app my-flask-container=my-flask-app:v2
kubectl rollout status deployment/my-flask-app
```

### Teardown

```bash
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
minikube stop
minikube delete
```

## Skills demonstrated

- **Docker** — Dockerfile authoring, image builds, container lifecycle (build, run, stop, remove)
- **Kubernetes** — Deployment and Service manifests, replica management, NodePort exposure
- **Minikube** — local single-node Kubernetes cluster provisioning with Docker driver
- **kubectl** — applying configs, scaling deployments, rolling updates, monitoring rollout status
- **Cloud-native patterns** — multi-replica deployments, declarative configuration, zero-downtime updates, horizontal scaling
