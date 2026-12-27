# UC-008 - SSH Brute Force

| Field | Value |
|---|---|
| Use case ID | `UC-008` |
| Platform | Linux |
| MITRE ATT&CK | T1110.001 - Password Guessing |
| Rule status | planned |
| Validation status | not tested |
| Last updated | |

## Objective

Detect repeated failed SSH authentication attempts against the Linux endpoint.

## Log source and required telemetry

Authentication log entries for failed password and invalid user events. Note that SSH failures are written to the authentication log, not to auditd.

Confirm this telemetry is actually arriving in the Wazuh dashboard **before** writing the
rule. A rule written against a log source that is not being collected will appear correct and
detect nothing.

## Detection logic

Count failed authentication entries grouped by source address over a window. Correlate a subsequent accepted authentication from the same source to raise severity.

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

- Automated backup or monitoring jobs using an expired key or password
- A user mistyping a passphrase repeatedly
- Internet-facing hosts receiving constant background scanning

## Validation plan

Generate a controlled sequence of failed SSH logons from the host or the Windows VM against the Ubuntu VM, then one successful logon.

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
