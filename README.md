# ToDo-App-with-Helm-and-GitOps-deployment
# Kubernetes TODO App (Full Stack)

A full-stack TODO application deployed on Kubernetes using GitOps, Helm, and modern DevOps practices.

## Stack

- **Frontend**: React
- **Backend**: FastAPI
- **Database**: PostgreSQL
- **Cache**: Redis
- **Ingress**: NGINX
- **TLS**: cert-manager (Let's Encrypt)
- **GitOps**: ArgoCD
- **CI/CD**: GitHub Actions
- **Local Cluster**: k3d

---

## Features

- Helm charts for each service
- GitOps with ArgoCD
- TLS via cert-manager
- CI/CD pipeline for auto deployment
- Local development with `k3d`

---

## Prerequisites

```bash
brew install k3d helm argocd kubectl mkcert
pip install poetry
