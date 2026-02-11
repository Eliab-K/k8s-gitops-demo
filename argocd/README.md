# Kubernetes GitOps Demo

Complete CI/CD pipeline demonstrating:
- GitHub Actions for building & testing
- Docker image creation & registry push
- Kustomize for environment management
- ArgoCD for GitOps deployments

## Architecture
```
GitHub Repo → GitHub Actions → Docker Registry → ArgoCD → Kubernetes
```

## Environments

- **Dev**: 1 replica, development environment
- **Prod**: 3 replicas, production environment

## Setup

1. Fork this repo
2. Set GitHub secrets:
   - DOCKER_USERNAME
   - DOCKER_PASSWORD
3. Deploy ArgoCD
4. Create ArgoCD applications
5. Push changes to trigger pipeline

## Files

- `app/` - Node.js application
- `kubernetes/base/` - Base Kubernetes manifests
- `kubernetes/overlays/` - Environment-specific overrides
- `.github/workflows/` - GitHub Actions pipelines
- `argocd/` - ArgoCD applications

## Deployment Flow

1. Push code to GitHub
2. GitHub Actions builds Docker image
3. Image pushed to Docker Hub
4. Manifests updated
5. ArgoCD detects changes
6. Automatic deployment to cluster
