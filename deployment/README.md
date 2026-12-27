# Lab Deployment

Build order:

1. [`wazuh/`](wazuh/) - central stack (Docker on WSL2)
2. [`sysmon/`](sysmon/) - Windows endpoint telemetry
3. [`linux-auditd/`](linux-auditd/) - Linux endpoint telemetry
4. Agent enrollment and log-flow verification

Record the version of every component in `architecture/architecture.md` as you go. A lab that
cannot be rebuilt is not evidence.
