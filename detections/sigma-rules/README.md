# Sigma Rules

Platform-agnostic representations of the detections in this lab, written for the use cases
where the logic translates cleanly.

Sigma is included because detection logic that only exists as a vendor-specific rule is hard
to review, share or port. Not every Wazuh rule in this repository has a Sigma equivalent;
threshold and correlation logic in particular does not always translate.

## Conventions

- File name matches the use case ID
- `status` reflects reality: `experimental` until validated in this lab
- `logsource` states the product and service the rule expects
- `falsepositives` is filled in, not left as a placeholder
- `level` is consistent with the Wazuh rule severity for the same use case

## Validation

Sigma rules are checked with `sigma-cli` before commit:

```bash
pip install sigma-cli
sigma check detections/sigma-rules/
```

A rule that fails schema validation is not committed.
