## 1. Automatic Workload Repository (AWR)

Purpose: Provides a comprehensive "health check" of the database over a specific time range (usually 1 hour). Use this to compare performance between two points in time or to investigate a slowdown that happened earlier in the day.


## How to Generate?

Log in as SYSDBA and run the following script:

@$ORACLE_HOME/rdbms/admin/awrrpt.sql

> Format: Choose HTML (recommended for readability) or text.

> Days: Enter the number of days of snapshots you want to list.

> Snapshots: Select the Begin and End Snap IDs that cover the period of interest.

> Filename: Accept the default or provide a custom name (e.g., awr_prod_mar27.html).


***
## Default Retention Period

Retention: 8 days (default)

Interval: 60 minutes (default)

So:
➡️ Oracle keeps performance data for 8 days, then purges older snapshots automatically.

## Retention depends on:

> Disk space (SYSAUX tablespace)

> Performance needs

> Longer retention = more historical analysis

> Short retention = saves space


##  Snapshot Interval (Time Duration)

👉 It is the time gap between two AWR snapshots.

✅ Default Value:
60 minutes (1 hour)

So Oracle automatically takes a snapshot every 1 hour.