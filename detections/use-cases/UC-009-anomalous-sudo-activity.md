# UC-009 - Anomalous Sudo Activity

| Field | Value |
|---|---|
| Use case ID | `UC-009` |
| Platform | Linux |
| MITRE ATT&CK | T1548.003 - Sudo and Sudo Caching |
| Rule status | planned |
| Validation status | not tested |
| Last updated | |

## Objective

Detect sudo usage that falls outside expected patterns, and any modification of the sudoers configuration.

## Log source and required telemetry

auditd execution events for the sudo binary and write/attribute watches on /etc/sudoers and /etc/sudoers.d.

Confirm this telemetry is actually arriving in the Wazuh dashboard **before** writing the
rule. A rule written against a log source that is not being collected will appear correct and
detect nothing.

## Detection logic

Alert on any write to the sudoers configuration. For sudo execution, alert on invocations by accounts not in the expected administrator set, or on failed sudo attempts.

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

- Configuration management tooling editing sudoers as designed
- A legitimate administrator working outside normal hours
- Package installation invoking sudo as part of a scripted build

## Validation plan

Modify a sudoers.d file in the lab VM and run sudo as a non-administrative test account; confirm both alerts.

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
