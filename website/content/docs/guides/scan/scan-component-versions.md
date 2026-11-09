---
title: "Scan Component Versions"
description: "Scan OCM component versions for security vulnerabilities and generate detailed security reports."
weight: 10
toc: true
---

## Goal

Scan OCM component versions for security vulnerabilities, license compliance issues, and other quality concerns.

## You'll end up with

- A security scan report for your OCM components
- Identified vulnerabilities with severity levels
- Actionable remediation recommendations

**Estimated time:** ~10 minutes

## Workflow

```mermaid
flowchart LR
    A[Component Version] --> B[ocm scan] --> C[Security Report]
```

Scan a component version to identify security vulnerabilities and compliance issues.

## Prerequisites

- [OCM CLI]({{< relref "docs/getting-started/ocm-cli-installation.md" >}}) installed
- Access to a component repository
- Component version to scan

## Steps

### Scan a component version

Use the OCM CLI to scan a component for vulnerabilities:

```bash
ocm scan componentversion <component-name>:<version>
```

You should see: a scan report with identified issues and their severity levels.

{{< details "Expected output">}}

```text
Scanning component: example.com/myapp:1.0.0
Found 3 vulnerabilities:
  - HIGH: CVE-2024-1234 in package foo@1.2.3
  - MEDIUM: CVE-2024-5678 in package bar@2.3.4
  - LOW: CVE-2024-9012 in package baz@3.4.5
```

{{< /details >}}

### Review scan results

Examine the scan output to identify critical issues that need immediate attention:

```bash
ocm scan componentversion <component-name>:<version> --format json
```

This provides detailed information about each vulnerability, including descriptions and remediation steps.

### Apply fixes

Based on the scan results, update vulnerable dependencies or apply security patches as recommended.

## Next steps

- [Sign Component Versions]({{< relref "docs/guides/sign" >}})
- [Deploy Components]({{< relref "docs/guides/deploy" >}})

## Related documentation

- [Concept: Canonical Components]({{< relref "docs/concepts/canonical-components.md" >}})
- [Reference: OCM CLI]({{< relref "docs/reference/ocm-cli" >}})
