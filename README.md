# test-invariant-apps

Repository 1 of the 3-repo split architecture.

## Contains

- `apps/` - All 10 applications with source code and Dockerfiles
- `K8s/` - Kubernetes deployment manifests
- `.github/workflows/build-trigger.yml` - Notifies Repo 2 when code changes

## Quick Start

```bash
# Local testing
docker build -f apps/app-1-go-api/Dockerfile -t app-1:test apps/app-1-go-api
docker run -p 8080:8080 app-1:test

# Push changes
git push origin main
```

## How It Works

1. Code changes pushed to main
2. build-trigger.yml validates and notifies Repo 2
3. Repo 2 builds and pushes Docker images
4. Repo 3 updates manifests and triggers ArgoCD
5. Cluster auto-deploys with new code

## Related Repos

- **Repo 2** (test-invariant-build): Build configs & CI/CD
- **Repo 3** (test-invariant-argocd): ArgoCD configs & deployment
