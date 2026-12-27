# UC-007 - Registry Run Key Persistence

| Field | Value |
|---|---|
| Use case ID | `UC-007` |
| Platform | Windows |
| MITRE ATT&CK | T1547.001 - Registry Run Keys / Startup Folder |
| Rule status | planned |
| Validation status | not tested |
| Last updated | |

## Objective

Detect modification of autostart registry keys or the startup folder, used to maintain access across reboots.

## Log source and required telemetry

Sysmon registry events for the Run and RunOnce keys, and Event ID 11 for file creation in the startup folder.

Confirm this telemetry is actually arriving in the Wazuh dashboard **before** writing the
rule. A rule written against a log source that is not being collected will appear correct and
detect nothing.

## Detection logic

Alert on writes to the monitored autostart locations. Record the process that performed the write and the value written.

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

- Application installers registering legitimate autostart entries
- Software updates rewriting their own Run key
- User-installed utilities configured to start with Windows

## Validation plan

Atomic Red Team T1547.001. Write and then remove a controlled Run key value in the lab VM.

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
