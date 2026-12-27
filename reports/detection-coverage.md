# Detection Coverage Report

> Not yet populated. This report is generated from the validation results in `../tests/` once
> testing has been carried out. Figures below are placeholders showing the reporting format.

## Summary

| Metric | Count |
|---|---|
| Use cases defined | 12 |
| Rules written | 0 |
| Rules tested | 0 |
| Rules passed | 0 |
| Rules failed | 0 |
| Not tested | 12 |

Rules written, rules tested and rules passed are reported separately. An untested rule is not
counted as a working detection.

## Per use case

| ID | Use case | Rule | Tested | Result | ATT&CK |
|---|---|---|---|---|---|
| UC-001 | Brute Force Authentication | planned | no | - | T1110.001 |
| UC-002 | Password Spraying | planned | no | - | T1110.003 |
| UC-003 | Suspicious PowerShell Execution | planned | no | - | T1059.001 |
| UC-004 | New User Account Creation | planned | no | - | T1136.001 |
| UC-005 | Privileged Group Modification | planned | no | - | T1098 |
| UC-006 | Suspicious Process Tree | planned | no | - | T1059 |
| UC-007 | Registry Run Key Persistence | planned | no | - | T1547.001 |
| UC-008 | SSH Brute Force | planned | no | - | T1110.001 |
| UC-009 | Anomalous Sudo Activity | planned | no | - | T1548.003 |
| UC-010 | File Integrity Change | planned | no | - | T1565.001 |
| UC-011 | Scheduled Task Creation | planned | no | - | T1053.005 |
| UC-012 | Account Modification | planned | no | - | T1098 |

## Gaps

To be written after validation: which techniques have no coverage, which detections depend on
telemetry that proved unreliable, and which tests could not be run safely in this lab.
