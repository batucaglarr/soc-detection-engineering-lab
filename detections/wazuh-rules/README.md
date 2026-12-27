# Wazuh Rules

Custom rules for this lab. Each rule file corresponds to one or more use cases in
`../use-cases/`.

## Conventions

- Custom rule IDs use the 100000+ range reserved for local rules
- One file per use case group, named after the use case ID
- Every rule carries a description, a level, and an ATT&CK technique reference
- The source event (Windows Event ID, Sysmon Event ID or auditd key) is stated in a comment

## Rule ID allocation

| Range | Use cases |
|---|---|
| 100100-100119 | UC-001, UC-002 (authentication) |
| 100120-100139 | UC-003, UC-006 (process execution) |
| 100140-100159 | UC-004, UC-005, UC-012 (account and group changes) |
| 100160-100179 | UC-007, UC-011 (persistence) |
| 100180-100199 | UC-008, UC-009, UC-010 (Linux) |

## Testing a rule before deployment

Use `wazuh-logtest` on the manager to evaluate a rule against a sample event without waiting
for live telemetry:

```bash
docker exec -it single-node-wazuh.manager-1 /var/ossec/bin/wazuh-logtest
```

Paste a sample event, confirm the decoder and rule that match, then record the result. Sample
events used for this belong in `../../tests/test-events/`.
