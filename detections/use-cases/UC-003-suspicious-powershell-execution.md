# UC-003 - Suspicious PowerShell Execution

| Field | Value |
|---|---|
| Use case ID | `UC-003` |
| Platform | Windows |
| MITRE ATT&CK | T1059.001 - PowerShell |
| Rule status | planned |
| Validation status | not tested |
| Last updated | |

## Objective

Detect PowerShell execution patterns associated with obfuscation, download-and-execute behaviour or execution policy bypass.

## Log source and required telemetry

Sysmon Event ID 1 for the command line. Script block logging is required to see the decoded content of encoded commands; without it, encoded payloads are opaque.

Confirm this telemetry is actually arriving in the Wazuh dashboard **before** writing the
rule. A rule written against a log source that is not being collected will appear correct and
detect nothing.

## Detection logic

Match on command-line indicators such as encoded command flags, execution policy bypass, hidden window style and in-memory download patterns. Correlate with the parent process from Sysmon Event ID 1.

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

- Legitimate administration and deployment scripts that use bypass flags
- Software installers and management agents that invoke encoded PowerShell
- Developer and CI tooling on an engineering workstation

## Validation plan

Atomic Red Team T1059.001. Execute a controlled encoded command and a controlled bypass-flag invocation in the lab VM only.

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
