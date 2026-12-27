# UC-001 - Brute Force Authentication

| Field | Value |
|---|---|
| Use case ID | `UC-001` |
| Platform | Windows |
| MITRE ATT&CK | T1110.001 - Password Guessing |
| Rule status | planned |
| Validation status | not tested |
| Last updated | |

## Objective

Detect repeated failed authentication attempts against a single account or from a single source host within a short time window.

## Log source and required telemetry

Event ID 4625 (failed logon). Event ID 4624 is correlated to establish whether a failed sequence was followed by a success.

Confirm this telemetry is actually arriving in the Wazuh dashboard **before** writing the
rule. A rule written against a log source that is not being collected will appear correct and
detect nothing.

## Detection logic

Count 4625 events grouped by TargetUserName and IpAddress over a sliding window. Alert when the count passes the configured threshold. Raise severity when a 4624 for the same account follows within the window.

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

- Service account with a stale cached password looping on failures
- Mapped network drive or scheduled task holding an outdated credential
- A user locked out after a password change on another device

## Validation plan

Atomic Red Team T1110.001. Generate a controlled sequence of failed logons against a lab test account, then one successful logon.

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
