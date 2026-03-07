
Oracle Database 19.15 RU patching in the same way as in a real production environment.

We divide it into 3 phases:

1️⃣ Prechecks (Before Patching)
2️⃣ Patching Execution
3️⃣ Post-Patching Steps




***

1️⃣ Prechecks (Before Patching)

Before applying 19.15 RU, DBAs must ensure the environment is safe.

Step 1 — Check Current Database Version

SELECT * FROM v$version;

To check current RU level  :  SELECT * FROM dba_registry_sqlpatch;


Step 2 — Check OPatch Version

RU 19.15 requires the latest OPatch

cd $ORACLE_HOME/OPatch
./opatch version

If outdated → download latest from My Oracle Support

Step 3 — Check Disk Space

df -h

Step 4 — Backup ORACLE_HOME

In production always backup Oracle Home

cp -r /u01/app/oracle/product/19c/dbhome_1 \
/u01/backup/dbhome_backup

Step 5 — Backup Database

Use RMAN

rman target /

BACKUP DATABASE PLUS ARCHIVELOG;


Step 6 — Check Patch Conflict

Unzip patch first.

Step 7 — Check Active Processes

ps -ef | grep pmon

Confirm database instance.

Step 8 — Stop Listener & Database

lsnrctl stop

Shutdown database : shutdown immediate;


***


2️⃣ Patching Execution (Apply 19.15 RU)

Step 1 — Unzip Patch

unzip p33515361_190000_Linux-x86-64.zip


Step 2 — Apply Patch

Go to patch directory:  cd 33515361

Step 3 — Verify Patch Inventory

$ORACLE_HOME/OPatch/opatch lsinventory

***


3️⃣ Post-Patching Steps

After patching binaries, SQL changes must be applied.

Step 1 — Start Database

startup

Step 2 — Run Datapatch

This updates dictionary objects.

$ORACLE_HOME/OPatch/datapatch -verbose


Step 3 — Verify Patch Applied

Check using SQL

SELECT patch_id, status, action_time
FROM dba_registry_sqlpatch;


Step 4 — Check Alert Log

tail -100 $ORACLE_BASE/diag/rdbms/*/*/trace/alert*.log

Step 5 — Start Listener

lsnrctl start


***







