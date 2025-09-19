# Docker + Kubernetes Deployment

This project demonstrates containerizing a Flask app and deploying it on Kubernetes.

## Steps
1. Build Docker image:
   ```bash
   docker build -t your-dockerhub-username/flask-app .
   docker push your-dockerhub-username/flask-app
   ```
2. Apply Kubernetes manifests:
   ```bash
   kubectl apply -f k8s/
   ```
