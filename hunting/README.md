# Threat Hunting Queries

Detection engineering asks "write me an alert for this behaviour". Threat hunting asks
"is this behaviour present even though no alert fired". This directory holds the second kind
of work.

Queries are written primarily in **Microsoft Sentinel KQL**, with Splunk SPL equivalents where
the logic translates. Each hunt is documented as a hypothesis, not as a conclusion.

## Hypotheses

| Hunt ID | Hypothesis | Query | Result |
|---|---|---|---|
| H-001 | Unexpected PowerShell execution exists on endpoints | planned | not run |
| H-002 | An account is authenticating from unusual sources or at unusual times | planned | not run |
| H-003 | Services not present in the baseline have been started | planned | not run |
| H-004 | DNS queries show unusual or suspicious patterns | planned | not run |
| H-005 | Improbable parent-child process relationships exist | planned | not run |
| H-006 | Unauthorised privileged group changes have occurred | planned | not run |
| H-007 | An endpoint is communicating with an external address at regular intervals | planned | not run |
| H-008 | Outbound data volume deviates from the baseline | planned | not run |

## Recording results

A negative result does not prove absence. It is recorded as "no evidence found in the data
and time range examined", with the data source, the window and the known gaps stated.

Each hunt records: hypothesis, data source, time range, query, result, false-positive
assessment, follow-up action.
