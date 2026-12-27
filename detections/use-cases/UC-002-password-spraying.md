# UC-002 - Password Spraying

| Field | Value |
|---|---|
| Use case ID | `UC-002` |
| Platform | Windows |
| MITRE ATT&CK | T1110.003 - Password Spraying |
| Rule status | planned |
| Validation status | not tested |
| Last updated | |

## Objective

Detect a single source attempting authentication against many distinct accounts with a low number of attempts per account, which evades per-account lockout thresholds.

## Log source and required telemetry

Event ID 4625, grouped by source rather than by target account. Logon type is recorded to distinguish interactive from network authentication.

Confirm this telemetry is actually arriving in the Wazuh dashboard **before** writing the
rule. A rule written against a log source that is not being collected will appear correct and
detect nothing.

## Detection logic

Count distinct TargetUserName values per IpAddress over a window. Alert when the distinct-account count passes the threshold, independently of the per-account failure count.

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

- Vulnerability scanner or asset discovery tool authenticating broadly
- A misconfigured application retrying with a shared service identity
- Domain controller replication or monitoring probes

## Validation plan

Atomic Red Team T1110.003. Attempt one or two logons each against several lab test accounts from one source.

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
