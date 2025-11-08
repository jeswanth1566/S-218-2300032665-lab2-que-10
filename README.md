# E-Store Management System Deployment

## Project Overview
This project is part of Tech Mahindra's cloud-native modernization initiative to deploy an E-Store Management System Fullstack Application on a Kubernetes cluster. The application facilitates efficient management of:
- Product listings
- Customer orders
- Payments
- Inventory

## Application URLs
- E-Store Management System Fullstack Application: https://tinyurl.com/38rkvjd5
- Frontend and Backend Dockerfiles and Kubernetes Templates: https://tinyurl.com/2wp83x8m

## Repository Structure
```
├── backend/
│   └── Dockerfile
├── frontend/
│   └── Dockerfile
└── k8s/
    ├── backend-deployment.yaml
    ├── frontend-deployment.yaml
    └── mongodb-secret.yaml
```

## Deployment Features
1. High Availability
   - Multiple replicas for both frontend and backend
   - Health checks and probes
   - Load balancing

2. Scalability
   - Resource management
   - Horizontal scaling capability
   - Load balancer integration

3. Security
   - Secure credential management
   - Internal service communication
   - Protected database access

4. Monitoring
   - Health check endpoints
   - Resource monitoring
   - Traffic management