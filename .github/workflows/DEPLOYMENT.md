# GitHub Actions Deployment Configuration

## ✅ Configured Secrets

| Secret | Status |
|--------|--------|
| `AZURE_CREDENTIALS` | ✅ Configured |

## ✅ Configured Variables

| Variable | Value |
|----------|-------|
| `ACR_NAME` | `shkmacr19835` |
| `AZURE_WEBAPP_NAME` | `shkmwebapp` |

---

## Azure Resources

| Resource | Name | URL |
|----------|------|-----|
| Container Registry | `shkmacr19835` | `shkmacr19835.azurecr.io` |
| App Service | `shkmwebapp` | https://shkmwebapp.azurewebsites.net |
| Resource Group | `new-res-grp-1` | - |
| Subscription | `ME-MngEnvMCAP078213-shailmishra-1` | `17107fe3-5d6d-4cfb-940a-8eeb0e651e2e` |

---

## Triggering Deployment

The workflow runs automatically on:
- Push to `main` branch (when `src/` files change)
- Manual trigger via **Actions → Run workflow**

---

## Recreating Secrets (if needed)

### AZURE_CREDENTIALS

```bash
az ad sp create-for-rbac --name "github-actions-sp" \
  --role contributor \
  --scopes /subscriptions/17107fe3-5d6d-4cfb-940a-8eeb0e651e2e/resourceGroups/new-res-grp-1 \
  --json-auth
```

Copy the entire JSON output as the secret value.
