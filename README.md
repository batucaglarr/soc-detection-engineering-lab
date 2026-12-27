# SOC Detection Engineering Lab

A self-hosted security monitoring lab built to practise **detection engineering**: defining
the behaviour to detect, identifying the required log source, writing the rule, validating it
with controlled test activity, and documenting what the detection does and does not cover.

The focus of this repository is not the Wazuh installation itself. The installation is a means
to an end. What is being demonstrated is the detection lifecycle: hypothesis, telemetry,
rule, test, result, limitation.

> **Project status: in progress.** Detections and test results are published as they are
> actually completed. The status tables below reflect real state, not intent. Nothing is
> marked as validated unless a controlled test was run and recorded under `tests/`.

## Lab architecture

A single-node Wazuh stack collects security telemetry from one Windows endpoint and one
Linux endpoint. Both endpoints are virtual machines isolated from the host network.

See [`architecture/architecture.md`](architecture/architecture.md) for the diagram and data flow.

| Component | Role |
|---|---|
| Wazuh Manager / Indexer / Dashboard | Central collection, rule evaluation, alerting |
| Windows Server/Client VM | Endpoint telemetry via Sysmon and Windows Event Logs |
| Ubuntu Server VM | Endpoint telemetry via auditd |
| Atomic Red Team | Controlled detection validation activity |
| Sigma | Platform-agnostic rule representation |
| MITRE ATT&CK | Behaviour-to-technique mapping |

## Repository layout

```text
deployment/      Lab build instructions: Wazuh stack, Sysmon, auditd
architecture/    Architecture and data-flow diagrams
detections/      Use case definitions, Wazuh rules, Sigma rules
hunting/         Hypothesis-driven hunting queries (KQL, SPL)
tests/           Validation test matrix, test events, recorded results
mitre/           ATT&CK coverage mapping
reports/         Detection coverage and false-positive analysis
docs/            Methodology and limitations
```

## Detection use cases

Twelve use cases are defined in [`detections/use-cases/`](detections/use-cases/). Each one
documents its objective, required log source, rule logic, ATT&CK mapping, expected alert
fields, false-positive scenarios and test outcome.

| ID | Use case | Platform | ATT&CK | Rule | Validated |
|---|---|---|---|---|---|
| UC-001 | Brute Force Authentication | Windows | T1110.001 | planned | not tested |
| UC-002 | Password Spraying | Windows | T1110.003 | planned | not tested |
| UC-003 | Suspicious PowerShell Execution | Windows | T1059.001 | planned | not tested |
| UC-004 | New User Account Creation | Windows | T1136.001 | planned | not tested |
| UC-005 | Privileged Group Modification | Windows | T1098 | planned | not tested |
| UC-006 | Suspicious Process Tree | Windows | T1059 | planned | not tested |
| UC-007 | Registry Run Key Persistence | Windows | T1547.001 | planned | not tested |
| UC-008 | SSH Brute Force | Linux | T1110.001 | planned | not tested |
| UC-009 | Anomalous Sudo Activity | Linux | T1548.003 | planned | not tested |
| UC-010 | File Integrity Change | Linux | T1565.001 | planned | not tested |
| UC-011 | Scheduled Task Creation | Windows | T1053.005 | planned | not tested |
| UC-012 | Account Modification | Windows | T1098 | planned | not tested |

Status values: `planned` / `written` / `tested` and `not tested` / `pass` / `fail`.

## Getting started

Build instructions are in [`deployment/`](deployment/). The lab is intended to be
reproducible: resource requirements, versions and configuration sources are documented so
the environment can be rebuilt from this repository.

## Detection methodology

See [`docs/methodology.md`](docs/methodology.md) for how use cases are selected, how rules
are written and how validation is recorded.

## Validation and test results

Test activity, expected telemetry and actual outcome are recorded in
[`tests/atomic-test-matrix.csv`](tests/atomic-test-matrix.csv) and
[`tests/validation-results/`](tests/validation-results/). Coverage is summarised in
[`reports/detection-coverage.md`](reports/detection-coverage.md).

Rules that were written but not tested are counted separately from rules that passed a
controlled test. They are not presented as working detections.

## Limitations

See [`docs/limitations.md`](docs/limitations.md). Summary: this is a two-endpoint lab, not an
enterprise environment. Baselines are synthetic, data volume is small, and thresholds tuned
here would not transfer unchanged to a production SOC.

## Safety and scope

All activity in this repository is performed in an isolated lab environment on hardware owned
by the author. No production system is scanned or tested. Test virtual machines use NAT or
host-only networking and are not bridged to any other network. No real credentials, personal
data, customer data or API keys are committed; see `.gitignore` and `.env.example`.

## References

- [Wazuh Documentation](https://documentation.wazuh.com/)
- [Sysmon](https://learn.microsoft.com/sysinternals/downloads/sysmon)
- [Sigma](https://github.com/SigmaHQ/sigma)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)
