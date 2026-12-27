# UC-010 - File Integrity Change

| Field | Value |
|---|---|
| Use case ID | `UC-010` |
| Platform | Linux |
| MITRE ATT&CK | T1565.001 - Stored Data Manipulation |
| Rule status | planned |
| Validation status | not tested |
| Last updated | |

## Objective

Detect modification of critical configuration and identity files on the Linux endpoint.

## Log source and required telemetry

Wazuh FIM on monitored directories, plus auditd write watches on identity files. FIM reports the change; auditd attributes it to a process and user.

Confirm this telemetry is actually arriving in the Wazuh dashboard **before** writing the
rule. A rule written against a log source that is not being collected will appear correct and
detect nothing.

## Detection logic

Alert on any change to a monitored path. Combine the FIM event with the auditd record to establish which process and account made the change.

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

- Package manager updates rewriting configuration files
- Configuration management applying an approved change
- Log rotation or scheduled maintenance touching monitored paths

## Validation plan

Modify a monitored configuration file in the lab VM and confirm both the FIM alert and the auditd attribution.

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
