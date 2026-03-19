Backup Policy

A Backup Policy outlines the strategies and guidelines for performing regular data backups, ensuring data recovery in case of failures.

Here's a simple backup policy overview:

## Backup Frequency:

**Full Backup:** Daily or Weekly (depending on criticality)

**Incremental Backup:** Daily (captures only changes since the last backup)

**Differential Backup:** After each full backup, capturing all changes

## Storage:

Store backups on remote servers, cloud storage, or external drives to ensure data safety.

Maintain offsite backups for disaster recovery.

## Retention Policy:

Keep daily backups for the past 7 days, weekly backups for 1 month, and monthly backups for up to a year.

Archive older backups as required.

## Backup Verification:

Regularly check and validate the integrity of backups using checksum or restore tests.

## Security:

Encrypt backup files to ensure data confidentiality.



***

## Cron Setup for Backup

To automate the backup process, you can use cron jobs. Below is a step-by-step guide to set up cron for backing up your data:

**Step 1: Create a Directory for Backups**

SSH into the Oracle server where the backups will be stored.

Create a directory to store RMAN backups:

> mkdir -p /u01/rman

> chmod 755 /u01/rman

This directory will store all your RMAN backups, logs, and scripts.


**Step 2: Create the RMAN Backup Script**

Create the backup script that will trigger the full backup. Let's name the script full_backup.sh.

> vi /u01/rman/full_backup.sh> 

**In the full_backup.sh script, add the following RMAN commands:**

> #!/bin/bash
> export ORACLE_SID=your_oracle_sid
> export ORACLE_HOME=/u01/app/oracle/product/19/db
> export PATH=$ORACLE_HOME/bin:$PATH

> rman target / <<EOF
> RUN {
>     BACKUP DATABASE PLUS ARCHIVELOG;
>     DELETE OBSOLETE;
> }
> EOF

Replace your_oracle_sid with your Oracle SID.

Save and exit the script.

**Make the script executable:**

> chmod +x /u01/rman/full_backup.sh


**Step 3: Set Up the Cron Job to Automate the Backup**

Edit the crontab for the user running the backup.

> crontab -e

Add the following cron job entry to run the backup script every day at 2 AM:

> 0 2 * * * /u01/rman/full_backup.sh > /u01/rman/backup.log 2>&1


> This means:

> 0 2 * * * — The script will run at 2 AM every day.

> /u01/rman/full_backup.sh — The script to run.

> > /u01/rman/backup.log 2>&1 — Redirecting output (standard output and error) to the backup log file.

Save and exit the crontab.


**Step 4: Verify the Cron Job**

Check the cron jobs to verify that your backup job is listed:

> crontab -l


**Step 5: Monitor the Backup**

You can monitor the backup process by checking the log file:

> cat /u01/rman/backup.log


