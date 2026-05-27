# Remote Agent Azure Bootstrap

This repository contains a starter implementation for running a VS Code remote agent container on Ubuntu and deploying it to Azure Container Instances (ACI).

## What is included

- `docker/Dockerfile` builds an Ubuntu-based remote agent container.
- `docker/start-agent.sh` configures SSH and or a VS Code tunnel at container startup.
- `azure/container-group.yaml` defines an Azure Container Instance deployment template.
- `azure/deploy-aci.sh` validates inputs and deploys the container group with the Azure CLI.
- `.github/workflows/ci.yml` validates scripts and builds the image.
- `.github/workflows/deploy-aci.yml` builds, pushes, and deploys the image to Azure.

## Architecture summary

The container is intended to run as a long-lived process and expose a VS Code tunnel so that the VS Code Agents window can connect to it remotely. SSH support is also included in the image for scenarios where you want to enable SSH separately.

## Prerequisites

1. An Azure subscription.
2. An Azure Container Registry.
3. A GitHub repository with Actions enabled.
4. OIDC credentials configured between GitHub Actions and Azure.
5. A VS Code tunnel access token stored as a GitHub secret.

## Required GitHub repository secrets

- `AZURE_CLIENT_ID`
- `AZURE_TENANT_ID`
- `AZURE_SUBSCRIPTION_ID`
- `AZURE_CONTAINER_REGISTRY_NAME`
- `ACI_TUNNEL_ACCESS_TOKEN`

## Example local deployment

```bash
chmod +x docker/start-agent.sh azure/deploy-aci.sh scripts/validate-env.sh
export ACI_TUNNEL_ACCESS_TOKEN="replace-me"
./azure/deploy-aci.sh \
  --resource-group rg-remote-agents \
  --location eastus \
  --container-group remote-agent-dev \
  --image myregistry.azurecr.io/remote-agent:latest
```

## Notes

- The deployment template defaults to tunnel mode.
- If you want SSH, update the environment values in `azure/container-group.yaml`.
- You should rotate tokens regularly and store secrets only in secure secret stores.
- For production workloads, consider adding persistent storage, diagnostics, and tighter network restrictions.
