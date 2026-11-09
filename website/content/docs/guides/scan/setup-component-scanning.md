---
title: "Setup Component Scanning"
description: "Install and configure Open Delivery Gear (ODG) in a local Kubernetes cluster using KinD for component scanning."
weight: 10
toc: true
---

## Goal

Set up Open Delivery Gear (ODG) in a local Kubernetes cluster using KinD to scan OCM component versions.

## You'll end up with

- A running KinD cluster with ODG installed
- ODG configured and ready to scan components
- Verification that ODG is operational

**Estimated time:** ~15 minutes

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running
- [KinD](https://kind.sigs.k8s.io/docs/user/quick-start/#installation) installed
- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed
- [OCM CLI]({{< relref "docs/getting-started/ocm-cli-installation.md" >}}) installed

## Steps

### Create a KinD cluster

Create a local Kubernetes cluster with KinD:

```bash
kind create cluster --name odg-demo
```

You should see: cluster creation progress and confirmation.

### Install ODG

Install Open Delivery Gear in the cluster:

```bash
# Installation commands TBD
```

### Verify the installation

Check that ODG is running:

```bash
kubectl get pods -n odg-system
```

You should see: ODG pods in Running status.

## Next steps

- [Scan a Component Version]({{< relref "docs/guides/scan/scan-component-version.md" >}})

## Related documentation

- [Concept: Canonical Components]({{< relref "docs/concepts/canonical-components.md" >}})
