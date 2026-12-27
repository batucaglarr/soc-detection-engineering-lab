# UC-006 - Suspicious Process Tree

| Field | Value |
|---|---|
| Use case ID | `UC-006` |
| Platform | Windows |
| MITRE ATT&CK | T1059 - Command and Scripting Interpreter |
| Rule status | planned |
| Validation status | not tested |
| Last updated | |

## Objective

Detect unexpected parent-child process relationships, for example an Office application or a browser spawning a command interpreter.

## Log source and required telemetry

Sysmon Event ID 1 provides ParentImage and Image. Event ID 3 is correlated when the child process makes an outbound connection.

Confirm this telemetry is actually arriving in the Wazuh dashboard **before** writing the
rule. A rule written against a log source that is not being collected will appear correct and
detect nothing.

## Detection logic

Match on parent-child pairs from a defined list of improbable relationships. This detection depends entirely on Sysmon; the Windows Security log does not reliably provide parent process lineage.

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

- Legitimate macro-enabled business documents in environments that use them
- Software updaters spawning helper shells
- Developer tooling launching interpreters from editors

## Validation plan

Spawn a command interpreter from a controlled parent process in the lab VM and confirm the lineage is captured.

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
