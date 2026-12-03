# devops-app

Small Flask app with a /health endpoint, taken through a full DevOps flow.

## Stack
- Flask (Python)
- Docker
- Jenkins pipeline (Jenkinsfile)
- Kubernetes (minikube, deployment.yaml)

## Run locally
    docker build -t devops-app .
    docker run -p 5000:5000 devops-app

## Deploy to minikube
    minikube image load devops-app
    kubectl apply -f deployment.yaml
    kubectl port-forward deployment/devops-app 5000:5000
