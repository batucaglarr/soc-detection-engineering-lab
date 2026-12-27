# Detection Use Cases

Each use case is documented before any rule is written. The order is deliberate: behaviour
first, then the log source that would reveal it, then the rule, then the test.

Writing the rule first tends to produce detections that match whatever the available sample
log happened to contain.

| ID | Use case | Platform | Rule | Validated |
|---|---|---|---|---|
| [UC-001](UC-001-brute-force-authentication.md) | Brute Force Authentication | Windows | planned | not tested |
| [UC-002](UC-002-password-spraying.md) | Password Spraying | Windows | planned | not tested |
| [UC-003](UC-003-suspicious-powershell-execution.md) | Suspicious PowerShell Execution | Windows | planned | not tested |
| [UC-004](UC-004-new-user-account-creation.md) | New User Account Creation | Windows | planned | not tested |
| [UC-005](UC-005-privileged-group-modification.md) | Privileged Group Modification | Windows | planned | not tested |
| [UC-006](UC-006-suspicious-process-tree.md) | Suspicious Process Tree | Windows | planned | not tested |
| [UC-007](UC-007-registry-run-key-persistence.md) | Registry Run Key Persistence | Windows | planned | not tested |
| [UC-008](UC-008-ssh-brute-force.md) | SSH Brute Force | Linux | planned | not tested |
| [UC-009](UC-009-anomalous-sudo-activity.md) | Anomalous Sudo Activity | Linux | planned | not tested |
| [UC-010](UC-010-file-integrity-change.md) | File Integrity Change | Linux | planned | not tested |
| [UC-011](UC-011-scheduled-task-creation.md) | Scheduled Task Creation | Windows | planned | not tested |
| [UC-012](UC-012-account-modification.md) | Account Modification | Windows | planned | not tested |
