---
title: "Rescore a Finding"
description: "Adjust the severity score of a security finding in ODG based on your specific context and risk assessment."
weight: 30
toc: true
---

## Goal

Rescore a security finding in ODG to reflect your organization's specific risk context and security requirements.

## You'll end up with

- An adjusted severity score for a finding
- Documentation of the rescoring rationale
- Updated risk assessment for your component

**Estimated time:** ~5 minutes

## Prerequisites

- [ODG installed and running]({{< relref "docs/guides/scan/setup-component-scanning.md" >}})
- [A component scan with findings]({{< relref "docs/guides/scan/scan-component-version.md" >}})
- Understanding of your organization's risk tolerance

## Steps

### Identify the finding to rescore

List findings from a scan:

```bash
# Command to list findings TBD
```

You should see: a list of findings with their current scores.

### Rescore the finding

Adjust the severity score based on your context:

```bash
# Rescore command TBD
```

You should see: confirmation that the score has been updated.

### Document the rationale

Add a justification for the rescoring:

```bash
# Command to add rationale TBD
```

This ensures that the rescoring decision is tracked and auditable.

### Verify the updated score

Check that the new score is applied:

```bash
# Command to view updated finding TBD
```

You should see: the finding with the new severity score and rationale.

## Troubleshooting

### Symptom: Rescore command fails

**Cause:** Insufficient permissions to modify findings.

**Fix:** Ensure you have the appropriate RBAC permissions in the ODG system.

## Related documentation

- [Concept: Canonical Components]({{< relref "docs/concepts/canonical-components.md" >}})
