# Lab Architecture

## Topology

```mermaid
flowchart LR
    subgraph HOST["Host machine (Windows, 32 GB RAM)"]
        subgraph WSL["Docker / WSL2"]
            WM["Wazuh Manager"]
            WI["Wazuh Indexer"]
            WD["Wazuh Dashboard"]
        end
        subgraph VBOX["VirtualBox (NAT / host-only)"]
            WIN["Windows endpoint VM<br/>Sysmon + Windows Event Logs"]
            LNX["Ubuntu Server VM<br/>auditd"]
        end
    end

    WIN -->|"Wazuh agent (1514/udp)"| WM
    LNX -->|"Wazuh agent (1514/udp)"| WM
    WM --> WI
    WI --> WD
    ART["Atomic Red Team"] -.->|"controlled test activity"| WIN
    ART -.->|"controlled test activity"| LNX
```

## Data flow

```mermaid
flowchart TD
    A["Endpoint activity"] --> B["Telemetry source<br/>Sysmon / Windows Event Log / auditd"]
    B --> C["Wazuh agent"]
    C --> D["Wazuh Manager<br/>decoders"]
    D --> E["Rule evaluation<br/>custom + built-in"]
    E --> F{"Match?"}
    F -->|yes| G["Alert"]
    F -->|no| H["Indexed event only"]
    G --> I["Wazuh Indexer"]
    H --> I
    I --> J["Dashboard / investigation"]
    G --> K["Validation record<br/>tests/validation-results"]
```

## Resource allocation

| Component | vCPU | RAM | Disk |
|---|---|---|---|
| Wazuh stack (Docker / WSL2) | 2 | 6 GB | ~15 GB |
| Windows endpoint VM | 2 | 6 GB | ~50 GB |
| Ubuntu Server VM | 1 | 3 GB | ~12 GB |

`vm.max_map_count` must be raised to at least `262144` for the Wazuh Indexer to start. On
Windows this is set inside the WSL2 distribution, not on the host.

## Network isolation

Both endpoint VMs use NAT or host-only networking. They are not bridged onto the physical
network. Test activity is confined to the VM it is executed on.

## Versions

Recorded during build so the lab can be rebuilt reproducibly.

| Component | Version | Date recorded |
|---|---|---|
| Wazuh (manager, indexer, dashboard) | 4.14.12 | 2026-12-27 |
| Docker Compose source | `wazuh/wazuh-docker`, tag `v4.14.12` | 2026-12-27 |
| Sysmon | to be recorded | |
| Sysmon config | to be recorded | |
| Windows endpoint | to be recorded | |
| Ubuntu Server | to be recorded | |
| Atomic Red Team | to be recorded | |

### Why Wazuh 4.x rather than 5.0

Wazuh 5.0.0 was the latest release at the time this lab was built, eleven days old. The 4.x
line was chosen instead, at its most recent patch release, for two reasons. First, detection
rule syntax, decoder behaviour and troubleshooting material are documented far more widely
for 4.x, which matters in a lab whose output is rules rather than infrastructure. Second, a
major release that recent carries a higher chance of behaviour changes that would be hard to
distinguish from mistakes in a detection under test.

The trade-off is accepted deliberately: this lab is not demonstrating currency with the
newest release, it is demonstrating detection engineering on a stable platform.
