#!/bin/bash

# Fetch zone and region
ZONE=$(gcloud compute project-info describe \
  --format="value(commonInstanceMetadata.items[google-compute-default-zone])" 2>/dev/null)
REGION=$(gcloud compute project-info describe \
  --format="value(commonInstanceMetadata.items[google-compute-default-region])" 2>/dev/null)
PROJECT_ID=$(gcloud config get-value project 2>/dev/null)

if [ -z "$ZONE" ] || [ -z "$REGION" ] || [ -z "$PROJECT_ID" ]; then
    echo "Failed to get Google Cloud configuration. Please check your gcloud setup."
    exit 1
fi

echo "Zone: $ZONE"
echo "Region: $REGION"
echo "Project ID: $PROJECT_ID"

# Set compute zone
gcloud config set compute/zone $ZONE

# Copy Kubernetes files
gcloud storage cp -r gs://spls/gsp053/kubernetes .
cd kubernetes

# Create GKE cluster
gcloud container clusters create bootcamp \
  --machine-type e2-small \
  --num-nodes 3 \
  --scopes "https://www.googleapis.com/auth/projecthosting,storage-rw"
echo "GKE cluster created successfully!"

# TASK 2 - Deployments
kubectl create -f deployments/fortune-app-blue.yaml
kubectl create -f services/fortune-app.yaml

kubectl scale deployment fortune-app-blue --replicas=5
COUNT=$(kubectl get pods | grep fortune-app-blue | wc -l | tr -d ' ')
echo "Current replicas: $COUNT"

kubectl scale deployment fortune-app-blue --replicas=3
COUNT=$(kubectl get pods | grep fortune-app-blue | wc -l | tr -d ' ')
echo "Current replicas: $COUNT"

# TASK 3 - Canary Deployment
kubectl set image deployment/fortune-app-blue fortune-app=$REGION-docker.pkg.dev/qwiklabs-resources/spl-lab-apps/fortune-service:2.0.0

kubectl set env deployment/fortune-app-blue APP_VERSION=2.0.0

kubectl create -f deployments/fortune-app-canary.yaml
echo "Canary deployment created successfully!"

# TASK 5 - Blue-Green Deployment
kubectl apply -f services/fortune-app-blue-service.yaml

kubectl create -f deployments/fortune-app-green.yaml

kubectl apply -f services/fortune-app-green-service.yaml

kubectl apply -f services/fortune-app-blue-service.yaml

echo "Blue-Green deployment setup completed!"

# Final message
echo "All tasks completed successfully!"
echo "Current deployments:"
kubectl get deployments
echo ""
echo "Current services:"
kubectl get services
echo ""
echo "Current pods:"
kubectl get pods