# UC-005 - Privileged Group Modification

| Field | Value |
|---|---|
| Use case ID | `UC-005` |
| Platform | Windows |
| MITRE ATT&CK | T1098 - Account Manipulation |
| Rule status | planned |
| Validation status | not tested |
| Last updated | |

## Objective

Detect a user being added to a privileged group such as Administrators or Domain Admins.

## Log source and required telemetry

Event ID 4732 (member added to a security-enabled local group) and Event ID 4728 (security-enabled global group).

Confirm this telemetry is actually arriving in the Wazuh dashboard **before** writing the
rule. A rule written against a log source that is not being collected will appear correct and
detect nothing.

## Detection logic

Alert when the target group is in a watchlist of privileged groups. Record who performed the change, the account added and the group name.

## Expected alert fields

| Field | Description |
|---|---|
| `rule.id` | Custom rule identifier |
| `rule.level` | Severity assigned to this detection |
| `rule.mitre.id` | ATT&CK technique |
| `agent.name` | Endpoint the activity was observed on |
| `data.*` | Source-specific fields (account, source address, process, path) |
| `timestamp` | Event time in UTC |

## False positive scenarios

- Approved administrative change during a maintenance window
- Automated provisioning granting membership as part of a role
- Backup or monitoring software adding its service account

## Validation plan

Add a lab test account to the local Administrators group, confirm the alert fires and the group name is captured correctly.

Run test activity in the lab virtual machine only. Record the outcome in
`tests/validation-results/` and update the status table in this file and in the root README.

## Validation result

Not yet tested. This section is filled in only after a controlled test has been run, with the
date, the environment and the actual outcome.

| Date | Environment | Expected | Actual | Result |
|---|---|---|---|---|
| | | | | |

## Limitations

To be documented after validation: what this detection does not cover, which evasions it
would miss, and which conditions would cause it to fail.
