# UC-012 - Account Modification

| Field | Value |
|---|---|
| Use case ID | `UC-012` |
| Platform | Windows |
| MITRE ATT&CK | T1098 - Account Manipulation |
| Rule status | planned |
| Validation status | not tested |
| Last updated | |

## Objective

Detect changes to existing user accounts such as password resets, enabling a disabled account or changing account properties.

## Log source and required telemetry

Event IDs 4738 (account changed), 4722 (account enabled), 4724 (password reset attempt) and 4725 (account disabled).

Confirm this telemetry is actually arriving in the Wazuh dashboard **before** writing the
rule. A rule written against a log source that is not being collected will appear correct and
detect nothing.

## Detection logic

Alert on modification of accounts in a watchlist, and on any password reset performed by an account other than the account owner. Record the subject and target accounts separately.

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

- Helpdesk performing an authorised password reset
- Scheduled account maintenance and expiry handling
- Identity management tooling synchronising attributes

## Validation plan

Reset the password of a lab test account from an administrative account and confirm the subject and target are both captured.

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
