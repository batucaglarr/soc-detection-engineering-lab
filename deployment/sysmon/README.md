# Sysmon on the Windows endpoint

Sysmon provides the process, network and registry telemetry that most of the Windows
detections in this lab depend on. The built-in Windows Security log alone is not sufficient
for process-lineage detections such as UC-006.

## Configuration source

A community modular configuration is used rather than a hand-written one, because a
hand-written config tends to silently omit event types that detections later depend on.
Record the exact configuration and its version in `architecture/architecture.md`.

Commonly used options:

- [SwiftOnSecurity/sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config)
- [olafhartong/sysmon-modular](https://github.com/olafhartong/sysmon-modular)

## Install

```powershell
# Run from an elevated PowerShell session on the Windows endpoint VM
.\Sysmon64.exe -accepteula -i sysmonconfig.xml
```

Verify the service and the event channel:

```powershell
Get-Service Sysmon64
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5
```

## Event types collected

Document which Sysmon event IDs the chosen configuration actually collects. Detections must
only rely on event types that are confirmed present. At minimum, the following are needed by
the use cases in this repository:

| Sysmon Event ID | Purpose | Used by |
|---|---|---|
| 1 | Process creation | UC-003, UC-006, UC-011 |
| 3 | Network connection | UC-006 |
| 11 | File create | UC-007 |
| 12 / 13 / 14 | Registry events | UC-007 |

## Wazuh agent integration

The Wazuh agent must be configured to forward the Sysmon operational channel. Add the
channel to the agent's `ossec.conf` localfile section and confirm events arrive in the
dashboard before writing any rule that depends on them.
