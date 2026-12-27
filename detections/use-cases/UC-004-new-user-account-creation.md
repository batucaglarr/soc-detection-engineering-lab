# UC-004 - New User Account Creation

| Field | Value |
|---|---|
| Use case ID | `UC-004` |
| Platform | Windows |
| MITRE ATT&CK | T1136.001 - Local Account |
| Rule status | planned |
| Validation status | not tested |
| Last updated | |

## Objective

Detect creation of a local or domain user account, which is a common persistence step following initial access.

## Log source and required telemetry

Event ID 4720 (user account created). Event ID 4722 (account enabled) is correlated to see whether the account was activated.

Confirm this telemetry is actually arriving in the Wazuh dashboard **before** writing the
rule. A rule written against a log source that is not being collected will appear correct and
detect nothing.

## Detection logic

Alert on any 4720. In a lab the expected rate is zero, so this is a low-volume, high-signal detection. Enrich with the SubjectUserName that performed the creation.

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

- Routine provisioning by IT during onboarding
- Application or service installers creating a local service account
- Image build and deployment automation

## Validation plan

Atomic Red Team T1136.001. Create a test local account in the lab VM, then confirm the alert and the recorded creating account.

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
