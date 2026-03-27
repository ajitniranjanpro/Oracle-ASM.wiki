## 1. Automatic Workload Repository (AWR)

Purpose: Provides a comprehensive "health check" of the database over a specific time range (usually 1 hour). Use this to compare performance between two points in time or to investigate a slowdown that happened earlier in the day.


## How to Generate?

Log in as SYSDBA and run the following script:

@$ORACLE_HOME/rdbms/admin/awrrpt.sql
