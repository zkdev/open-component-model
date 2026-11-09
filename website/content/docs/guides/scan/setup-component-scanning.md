---
title: "Setup Component Scanning"
description: "Install and configure Open Delivery Gear (ODG) in a local Kubernetes cluster using KinD for component scanning."
weight: 10
toc: true
---

## Goal

Set up Open Delivery Gear (ODG) in a local Kubernetes cluster using KinD to scan OCM component versions and track findings.

## You'll end up with

- A running KinD cluster with ODG deployed
- ODG services accessible on localhost
- Database configured for storing scan results
- Verification that ODG is operational

**Estimated time:** ~20 minutes

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running
- [KinD](https://kind.sigs.k8s.io/docs/user/quick-start/#installation) installed
- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed
- [Helm](https://helm.sh/docs/intro/install/) installed
- [OCM CLI]({{< relref "docs/getting-started/ocm-cli-installation.md" >}}) installed
- GitHub account for OAuth authentication

## Steps

### Configure credentials

Create a `values.yaml` file with your credentials. ODG requires three types of credentials:

```yaml
secrets:
  # OCI registry credentials for accessing component descriptors
  oci-registry:
    username: "your-registry-username"
    password: "your-registry-password"
  
  # GitHub authentication (choose one method)
  github:
    token: "your-github-token"
  
  # OR use GitHub App
  github-app:
    id: "your-app-id"
    privateKey: "your-private-key"
```

{{< callout type="info" >}}
For GitHub OAuth, configure your GitHub App with callback URL: `http://localhost:3000`
{{< /callout >}}

### Set ODG version

Export the ODG version you want to install:

```bash
export ODG_VERSION=v1.0.0
```

{{< callout type="warning" >}}
⚠️ **Version required:** An explicit version MUST be set via `ODG_VERSION` environment variable.
{{< /callout >}}

### Create the cluster and deploy ODG

Deploy ODG to a new KinD cluster:

```bash
make kind-up
```

This command will:

- Create a KinD cluster
- Deploy ODG with your configuration
- Set up port forwarding for services
- Create a kubeconfig file

You should see: cluster creation progress, Helm deployment output, and service URLs.

### Access ODG services

ODG services are automatically forwarded to localhost:

- **Delivery Service**: `http://localhost:5000`
- **Delivery Dashboard**: `http://localhost:3000`

Verify the dashboard is accessible by opening `http://localhost:3000` in your browser.

### Verify the installation

Check that ODG pods are running:

```bash
kubectl get pods -n delivery-gear
```

You should see: all ODG pods in Running status.

{{< details "Expected output">}}

```text
NAME                                  READY   STATUS    RESTARTS   AGE
delivery-service-xxx                  1/1     Running   0          2m
delivery-dashboard-xxx                1/1     Running   0          2m
delivery-db-xxx                       1/1     Running   0          2m
```

{{< /details >}}

## Updating and managing ODG

### Update configuration

Apply configuration changes without recreating the cluster:

```bash
make kind-update
```

### Stop ODG

Stop the ODG services while preserving data:

```bash
make kind-down
```

{{< callout type="info" >}}
The database persists in `/var/delivery-db` and will be available when you restart ODG.
{{< /callout >}}

### Use external database (optional)

To use an external PostgreSQL database instead of the built-in one, add the hostname to your `delivery-db` secrets in the values file.

### Enable observability (optional)

Deploy observability tools for monitoring:

```bash
make kind-observability-on
```

This provides:

- **Prometheus**: `http://localhost:9090`
- **OpenSearch**: `http://localhost:5601`
- **Perses dashboards**: `http://localhost:8080`

## Troubleshooting

### Symptom: Port already in use

**Cause:** Services on ports 3000, 5000, or database port are already occupied.

**Fix:** Stop conflicting services or modify port mappings in your configuration.

### Symptom: GitHub OAuth callback fails

**Cause:** GitHub App callback URL not configured correctly.

**Fix:** Ensure your GitHub App settings include callback URL `http://localhost:3000`.

## Next steps

- [Scan a Component Version]({{< relref "docs/guides/scan/scan-component-version.md" >}})

## Related documentation

- [ODG Documentation](https://open-component-model.github.io/open-delivery-gear/)
- [Concept: Canonical Components]({{< relref "docs/concepts/canonical-components.md" >}})
