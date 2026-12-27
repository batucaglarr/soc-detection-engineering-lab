# False Positive Analysis

> Not yet populated. Filled in after benign administrative activity has been run against each
> validated detection.

## Method

For each detection that passed validation, ordinary administrative activity is performed in
the lab and the alert output examined. The purpose is to find out what the rule catches that
it should not.

Activity exercised:

- Account provisioning and password reset by an administrator
- Software installation and update
- Scheduled maintenance tasks
- Routine remote administration sessions
- Configuration management changes to monitored files

## Findings

| Use case | Benign activity | Alerted | Tuning applied | Residual risk |
|---|---|---|---|---|
| | | | | |

## Tuning decisions

Each tuning change records what was excluded, why, and what detection capability was given up
as a result. An exclusion that is not written down is a silent blind spot.
