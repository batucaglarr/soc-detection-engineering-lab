# Detection Validation

A rule that has not been tested is not a detection. This directory records what was tested,
how, and what actually happened.

## Process

1. Select a test for the use case. Use Atomic Red Team only for techniques that are safe and
   appropriate to run in this lab.
2. Record the prerequisites and the telemetry the test is expected to produce.
3. Run the test **in the lab virtual machine only**.
4. Confirm the event reached the endpoint log.
5. Confirm whether the Wazuh alert fired.
6. If no alert fired, determine which stage failed: telemetry not collected, decoder did not
   parse, rule did not match, or the test did not produce the expected behaviour.
7. Run benign administrative activity to check for false positives.
8. Record the outcome as `pass`, `fail` or `not-tested`.

Step 6 matters more than the pass rate. "The rule did not fire because Sysmon was not
forwarding registry events" is a more useful finding than a green row.

## Files

- `atomic-test-matrix.csv` - one row per planned test, with the actual result recorded
- `validation-results/` - per-test evidence and notes
- `test-events/` - small sample events used with `wazuh-logtest`

Large telemetry captures are not committed. See `test-events/README.md`.

## Honesty rule

Untested rules are never counted as working detections. The coverage report in
`../reports/detection-coverage.md` reports rules written, rules tested and rules passed as
three separate numbers.
