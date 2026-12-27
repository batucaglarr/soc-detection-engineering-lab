# UC-011 - Scheduled Task Creation

| Field | Value |
|---|---|
| Use case ID | `UC-011` |
| Platform | Windows |
| MITRE ATT&CK | T1053.005 - Scheduled Task |
| Rule status | planned |
| Validation status | not tested |
| Last updated | |

## Objective

Detect creation of a scheduled task, a common persistence and execution mechanism.

## Log source and required telemetry

Event ID 4698 (scheduled task created) requires the object access audit subcategory to be enabled. Sysmon Event ID 1 provides the schtasks command line as a secondary source.

Confirm this telemetry is actually arriving in the Wazuh dashboard **before** writing the
rule. A rule written against a log source that is not being collected will appear correct and
detect nothing.

## Detection logic

Alert on 4698 and on schtasks process creation. Record the task name, the action it executes and the account that created it.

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

- Software installers registering update tasks
- Administrative maintenance jobs
- Backup software creating its own schedule

## Validation plan

Atomic Red Team T1053.005. Create and then remove a controlled scheduled task in the lab VM.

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
