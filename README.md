# GitOps with Argo CD

Declarative application delivery examples using Git as the source of truth and Argo CD for continuous reconciliation.

## Examples
- Argo CD Application manifest
- Kustomize base and overlays
- Environment-specific image and replica configuration
- Sync, health, and drift troubleshooting notes

## Deploy
Install Argo CD in a Kubernetes lab, update the repository URL in `apps/sample-app.yaml`, then apply:
```bash
kubectl apply -f apps/sample-app.yaml
kubectl get applications -n argocd
```

Do not commit secrets. Use an external secret manager or an approved secrets integration.

## Author
Kedar Kulkarni · [GitHub](https://github.com/kedarkulkarni01)
