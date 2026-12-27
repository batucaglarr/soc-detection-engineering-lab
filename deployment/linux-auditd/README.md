# auditd on the Ubuntu endpoint

auditd supplies the Linux telemetry for UC-008, UC-009 and UC-010.

## Install

```bash
sudo apt update && sudo apt install -y auditd audispd-plugins
sudo systemctl enable --now auditd
```

## Rules

A starter ruleset is provided in [`audit.rules`](audit.rules). Install it and reload:

```bash
sudo cp audit.rules /etc/audit/rules.d/soc-lab.rules
sudo augenrules --load
sudo auditctl -l
```

## Verification

Generate benign activity and confirm it is recorded before writing detections:

```bash
sudo cat /etc/shadow > /dev/null     # should produce a watch event
sudo ausearch -k shadow_access -i | tail
```

Then confirm the same events reach the Wazuh dashboard. A rule written against telemetry that
never arrives will look correct and detect nothing.

## Note on sudo and SSH

SSH authentication failures are written to the system authentication log, not to auditd.
UC-008 therefore reads `/var/log/auth.log` via the Wazuh agent, while UC-009 uses auditd.
Document which source each detection depends on.
