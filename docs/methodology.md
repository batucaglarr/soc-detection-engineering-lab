# Detection Engineering Methodology

## Why this order

Each detection in this lab follows the same sequence:

1. **Behaviour** - state the activity to be detected, in words, before touching a tool
2. **Telemetry** - identify the log source that would reveal it, and confirm it is collected
3. **Rule** - write the logic against that source
4. **Test** - run controlled activity and record whether the alert fired
5. **Tune** - run benign activity and record false positives
6. **Document** - state what the detection misses

The common failure is to start at step 3. A rule written against whichever sample log was at
hand matches that sample and little else. Starting at step 1 also forces an honest answer to
the question that decides whether the detection is possible at all: is the telemetry even
being collected?

## Telemetry confirmation

Before a rule is written, the event it depends on is confirmed present in the Wazuh
dashboard. Several use cases here depend on Sysmon rather than the Windows Security log,
because the Security log does not reliably provide process lineage or registry writes. Where
a detection depends on a non-default audit subcategory (UC-011 needs object access auditing),
that dependency is recorded in the use case file.

## Severity

Severity reflects the expected investigative response, not how interesting the technique is:

| Level | Meaning |
|---|---|
| Low | Context for an investigation; not actioned alone |
| Medium | Worth triage; benign explanation is common |
| High | Requires investigation; benign explanation is uncommon |
| Critical | Requires immediate investigation |

In a two-endpoint lab the expected baseline rate for several events is zero, which inflates
apparent signal quality. Severity assigned here would need to be revisited against a real
baseline.

## Validation

Validation means a controlled test was run and the outcome recorded, including which stage
failed when the alert did not fire. Three numbers are tracked separately and never merged:

- rules written
- rules tested
- rules that passed

A rule that was written but not tested is reported as untested.

## False positives

Each use case lists the benign activity that would trigger it. These are written from the
behaviour, not discovered by accident, and are then checked by running benign administrative
activity in the lab. A detection with an empty false-positive section has not been thought
through.

## What this methodology does not do

This lab tests whether a detection fires for a known test. It does not establish that the
detection would survive an evasion attempt, nor that the threshold suits a production
environment. Those limits are recorded in `limitations.md`.
