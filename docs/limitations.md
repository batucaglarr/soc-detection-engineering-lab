# Limitations

Stated up front, because a portfolio project that hides its limits is less credible than one
that names them.

## Environment

- Two endpoints, one Windows and one Linux. Not a domain environment, so detections that
  depend on domain controller telemetry (Kerberos ticket events, domain group changes) are
  either out of scope or approximated locally.
- Small data volume. Thresholds tuned here are tuned against near-zero background noise.
- Synthetic baseline. There is no real user population, so "unusual" is easy to define here
  and hard to define in production.

## Detection coverage

- Coverage is measured against the twelve documented use cases, not against ATT&CK as a
  whole. A technique not listed is not covered.
- Validation confirms a detection fires for a specific controlled test. It does not establish
  that the detection would catch a variant or a deliberate evasion.
- Atomic Red Team tests are selected for lab safety. Techniques inappropriate to run here are
  recorded as not tested rather than assumed covered.

## Telemetry

- Sysmon configuration determines which events exist. Detections depending on event types the
  configuration does not collect will silently never fire; the configuration in use is
  recorded for this reason.
- auditd rules are deliberately narrow. Broad syscall auditing floods the indexer and makes
  false-positive analysis harder, so most syscall logging is left disabled.
- Timestamp and time zone handling between Windows, Linux and the indexer is a known source
  of correlation error and is verified during build rather than assumed.

## Hunting queries

- KQL and SPL queries in `hunting/` are written against the schema of their respective
  platforms. Where they were not executed on that platform against real data, this is stated
  per hunt rather than implied.
- A negative hunt result means no evidence was found in the data and time range examined. It
  is not evidence of absence.

## What would change in production

Higher data volume, a real user baseline, domain telemetry, alert fatigue as a design
constraint, and change management for rule deployment. Thresholds, severities and several
rule designs here would not transfer unchanged.
