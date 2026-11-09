---
title: "Scan a Component Version"
description: "Use ODG to scan an OCM component version for security vulnerabilities and compliance issues."
weight: 20
toc: true
---

## Goal

Scan an OCM component version using Open Delivery Gear (ODG) to identify security vulnerabilities and compliance issues.

## You'll end up with

- A scan result showing identified vulnerabilities
- Severity levels and CVSS scores for each finding
- Detailed information about affected components

**Estimated time:** ~10 minutes

## Prerequisites

- [ODG installed and running]({{< relref "docs/guides/scan/setup-component-scanning.md" >}})
- An OCM component version to scan
- Access to the component repository

## Steps

### Trigger a component scan

Initiate a scan of your component version:

```bash
# Scan command TBD
```

You should see: scan progress and completion confirmation.

### Review scan results

View the scan findings:

```bash
# Command to view results TBD
```

You should see: a list of vulnerabilities with severity levels.

### Analyze findings

Examine the details of each finding:

```bash
# Command to view finding details TBD
```

This provides detailed information about each vulnerability, including CVE identifiers, affected packages, and remediation guidance.

## Next steps

- [Rescore a Finding]({{< relref "docs/guides/scan/rescore-finding.md" >}})

## Related documentation

- [Reference: OCM CLI]({{< relref "docs/reference/ocm-cli" >}})
