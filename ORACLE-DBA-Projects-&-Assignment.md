###   PARAMETER & PASSWORDFILE:

**___1. Create pfile from spfile to location '/home/oracle/init<sid.ora>'___**

CREATE PFILE='/home/oracle/initPROD.ora' FROM SPFILE;

<img width="574" height="412" alt="image" src="https://github.com/user-attachments/assets/3cde155e-9533-45df-ba7c-a2401da7b56f" />


SHOW PARAMETER spfile;

<img width="649" height="88" alt="image" src="https://github.com/user-attachments/assets/1118229d-3154-4111-9871-c451dcef10af" />


***
**_2. Create a password file with sys password as oracle1_**

To create a password file for PROD instance with the password oracle1, you will use the Oracle Password Utility (orapwd) from the operating system command line (not from within SQL*Plus).

<img width="896" height="283" alt="image" src="https://github.com/user-attachments/assets/28ddd972-9b0d-46f2-8492-4bd349150ee5" />

<img width="571" height="287" alt="image" src="https://github.com/user-attachments/assets/c0d14ea9-96ed-40c9-b8ed-91bf5e8803e6" />


***

**_3.Create parameterfile in different location /u01 & start the DB to up and running condition._**

Step 1: Create the PFILE in the New Location

CREATE PFILE='/u01/initPROD.ora' FROM SPFILE;

<img width="604" height="307" alt="image" src="https://github.com/user-attachments/assets/15e4f9e1-0896-417b-86cd-d2381277702a" />
<img width="502" height="277" alt="image" src="https://github.com/user-attachments/assets/429197b0-a4fe-49d6-98af-cd548fa831ed" />
<img width="465" height="79" alt="image" src="https://github.com/user-attachments/assets/7b9aa087-4185-4d7b-9442-f85df256febc" />

Step 2: Shut Down the Database

SHUTDOWN IMMEDIATE;

Step 3: Start the Database using the new PFILE

STARTUP PFILE='/u01/initPROD.ora';

Step 4: Verify the Database Status

SELECT status FROM v$instance;
SHOW PARAMETER spfile;

<img width="730" height="479" alt="image" src="https://github.com/user-attachments/assets/e1ac14d7-d71c-47dd-b4fe-15850860b4ea" />


***

_**4.How to check all parameters associated with the database?**_

1. Display All Parameters (SQL*Plus Command)

SHOW PARAMETER;

<img width="700" height="402" alt="image" src="https://github.com/user-attachments/assets/e8a0606a-7430-4fb5-aaa4-28722e525303" />


2. View Running Parameters (Memory)

Query dynamic performance view: 
Shows parameters currently loaded into memory.

SELECT name, value FROM v$parameter 
ORDER BY name;

<img width="559" height="452" alt="image" src="https://github.com/user-attachments/assets/78129c59-40b7-4785-a516-ef9abbc8550f" />


3. View Persistent Parameters (SPFILE)

Displays parameters stored in SPFILE: 

SELECT name, value FROM v$spparameter
ORDER BY name;

4. Identify Modified Parameters

Identifies parameters modified after instance startup :

SELECT name, value, ismodified FROM v$parameter
WHERE ismodified <> 'FALSE';

5. Check Specific Parameter

SHOW PARAMETER db_name;


***


_**5.How to change specific parameters with Scope=both/spfile/memory?**_

To change a parameter, use the ALTER SYSTEM command. The SCOPE clause determines where the change is applied:

SCOPE=MEMORY: The change takes effect immediately but is lost when the database restarts.

SCOPE=SPFILE: The change is written to the binary SPFILE but does not affect the currently running instance. It takes effect only after a DB bounce (restart).

SCOPE=BOTH: The change is applied to both the running instance and the SPFILE. This is the default for most dynamic parameters.

ALTER SYSTEM SET parameter_name=value SCOPE=MEMORY;

ALTER SYSTEM SET parameter_name=value SCOPE=SPFILE;

ALTER SYSTEM SET parameter_name=value SCOPE=BOTH;

***

**_6. How to check which parameter files required DB bounce for the changes to get reflected?_**

Identifying Parameters Requiring a "DB Bounce"

Parameters that cannot be changed while the database is running are called static parameters. If you try to change them with SCOPE=MEMORY or BOTH, Oracle will throw an error.

To check which parameters require a restart:

SELECT name, value FROM v$parameter 
WHERE isses_modifiable = 'FALSE' 
  AND issys_modifiable = 'FALSE';

If ISSYS_MODIFIABLE is FALSE, a DB bounce is required for the change to take effect.

***

**_7. How to check which parameter files which can be change dynamically ?_**

Identifying Dynamic (Changeable) Parameters:
Dynamic parameters can be changed without stopping the database. You can identify them by querying the v$parameter view:

SELECT name, value, issys_modifiable FROM v$parameter 

WHERE issys_modifiable != 'FALSE';


***


8.How to check which parameter files cannot be changed?

Oracle initialization parameters are classified based on whether they can be modified dynamically while the database is running or require a database restart (bounce).

Parameters that cannot be changed dynamically are called Static Parameters. These parameters require instance restart to take effect.

DBAs must identify these parameters before performing configuration changes.

Using V$PARAMETER View (Recommended)

Oracle provides metadata describing whether a parameter is dynamically modifiable.

SELECT name, value,issys_modifiable FROM v$parameter
ORDER BY name;

List Only Static Parameters (Cannot Be Changed)
SELECT name, value
FROM v$parameter
WHERE issys_modifiable = 'FALSE'
ORDER BY name;

Check if Parameter Requires Database Bounce
ALTER SYSTEM SET processes=500 SCOPE=BOTH;

Check Session Modifiability

SELECT name,
       isses_modifiable,
       issys_modifiable
FROM v$parameter;


***

### PROCESS & SESSION:

Managing sessions and processes is a core responsibility of an Oracle DBA, especially in a PROD environment where resource contention can impact performance.

**_**1. How to check total/active/inactive sessions?**_**

Checking Total/Active/Inactive Sessions
You can query the V$SESSION view to get a real-time count of users and background processes.

SELECT COUNT(*) FROM v$session;

<img width="468" height="86" alt="image" src="https://github.com/user-attachments/assets/ee2dda4e-9552-4d48-aad3-ce2ef6724caf" />


SELECT status, COUNT(*) FROM v$session 
GROUP BY status;

<img width="563" height="96" alt="image" src="https://github.com/user-attachments/assets/4a566539-cfaa-4d30-ba17-6acdf4a7156f" />


SELECT , serial#, username, status, last_call_et/60 AS minutes_idle
FROM v$session
WHERE username IS NOT NULL;

<img width="1013" height="185" alt="image" src="https://github.com/user-attachments/assets/81e2c9bb-5d0b-4b55-bfe4-1d8ac0ff05b2" />


**_**2. How to identify and kill inactive sessions?**_**

An "Inactive" session is still connected but not currently executing a SQL statement. If it stays idle for too long, it may hold onto locks or memory.

Identify: Look for sessions with a high LAST_CALL_ET (seconds since the last activity).

Kill Command: You need the SID and SERIAL# to uniquely identify the session.

-- Syntax: ALTER SYSTEM KILL SESSION 'sid, serial#';
ALTER SYSTEM KILL SESSION '123,4567';


**_**3. How to kill multiple inactive sessions via a script?**_**

In a professional setting, you don't kill sessions one by one. You generate a "kill script" using SQL.

SELECT 'ALTER SYSTEM KILL SESSION ''' || sid || ',' || serial# || ''' IMMEDIATE;'
FROM v$session
WHERE status = 'INACTIVE'
AND last_call_et > 3600 -- Longer than 1 hour
AND username = 'APP_USER';



**_**4. Commands to check the blocking session?**_**

Blocking occurs when one session holds a lock on a row/table, and another session is waiting for it.

SELECT sid, serial#, username, blocking_session, wait_class, seconds_in_wait
FROM v$session
WHERE blocking_session IS NOT NULL;

**_**5. How to increase process parameters?**_**

The PROCESSES parameter is static, meaning it requires an SPFILE and a database restart (bounce).

Step 1: Check Current Limit

SHOW PARAMETER processes;

Step 2: Update the SPFILE

-- Setting a higher value to allow more concurrent connections
ALTER SYSTEM SET processes=500 SCOPE=SPFILE;

Step 3: Restart the Database

SHUTDOWN IMMEDIATE;
STARTUP;

<img width="654" height="543" alt="image" src="https://github.com/user-attachments/assets/dc306816-16ef-48d8-b9a9-f0bf27a6a2f8" />

<img width="493" height="332" alt="image" src="https://github.com/user-attachments/assets/c1843052-a19d-48dc-a44f-8868182191c0" />


***


## ARCHIVELOG:

To manage your PROD database recovery settings, you will work with the Fast Recovery Area (FRA) and the database's logging mode. Since these parameters affect the instance globally, we will use ALTER SYSTEM commands.

_**1.How to set recovery file destination to '/u01/app/oracle/FRA'?**_

This defines the physical location where Oracle will store backups, multiplexed control files, and archived redo logs.

ALTER SYSTEM SET db_recovery_file_dest = '/u01/app/oracle/FRA' SCOPE=BOTH;

_**2.How to set the recovery file destination Size to 8900 MB?**_

You must set the size before or at the same time as the destination. Oracle will not allow the destination to be set if the size is 0.

ALTER SYSTEM SET db_recovery_file_dest_size = 8900M SCOPE=BOTH;

_**3.How to enable archivelog?**_

Switching to ARCHIVELOG mode requires a database "bounce" because the database must be in a MOUNT state (not OPEN) to change this setting.

* Shutdown the database: SHUTDOWN IMMEDIATE;

* Mount the database: STARTUP MOUNT;

* Enable Archiving: ALTER DATABASE ARCHIVELOG;

* Open the database: ALTER DATABASE OPEN;

* Verify: archive log list;

_**4.How to disable archivelog?**_

This is rarely done in PROD but is common in test environments to save space.

1. Shutdown: SHUTDOWN IMMEDIATE;

2. Mount: STARTUP MOUNT;

3. Disable Archiving: ALTER DATABASE NOARCHIVELOG;

4. Open: ALTER DATABASE OPEN;

_**5.How to Check size of the archive generation per day ?**_

This is a favorite interview question for capacity planning. You can query V$LOG_HISTORY to see the volume of logs generated daily.

SELECT TRUNC(first_time) AS "Date", 
       COUNT(*) AS "Total_Logs", 
       ROUND(SUM(blocks*block_size)/1024/1024/1024, 2) AS "Size_GB"
FROM v$log_history
GROUP BY TRUNC(first_time)
ORDER BY 1 DESC;

_**6.How to check FRA Usage?**_

To see how much of your 8900MB is actually used and what is taking up space (backups vs. logs), query the V$RECOVERY_AREA_USAGE view.

SELECT file_type, 
       percent_space_used, 
       percent_space_reclaimable, 
       number_of_files
FROM v$recovery_area_usage;


***
## Startup & Shutdown Stages:

Starting a database in Restricted Mode is like putting a "Do Not Disturb" sign on the front door. It allows only users with the RESTRICTED SESSION privilege (typically administrators) to connect, while preventing regular users from logging in.

Since you are using PROD as your SID, here is the step-by-step process.

_**1.How to start DB in restricted mode.**_

Starting PROD directly into Restricted Mode

If the database is currently shut down and you want to start it up specifically for maintenance (like dropping the DB or performing a migration):

_Set your environment:_

export ORACLE_SID=PROD

sqlplus / as sysdba

_Start up with the restrict flag:_

STARTUP RESTRICT;

Changing an "Open" Database to Restricted Mode

If PROD is already running and you want to kick out/prevent new non-admin users:

Enable Restriction:

ALTER SYSTEM ENABLE RESTRICTED SESSION;

Disconnect existing users:

The command above prevents new users from joining, but it doesn't automatically kick out people already logged in. You would need to identify and kill their sessions or perform a SHUTDOWN IMMEDIATE and then STARTUP RESTRICT.

_**2.How to bring DB to no restricted mode.**_

To bring your PROD database out of restricted mode and allow normal users to log back in, you use the DISABLE command. Think of this as "opening the gates" for the public.

Depending on how you started the database, there are two ways to do this:

1. The Standard Method (While the DB is Open)

If you started the database with STARTUP RESTRICT or used ENABLE RESTRICTED SESSION earlier, simply run this command while logged in as SYSDBA:

ALTER SYSTEM DISABLE RESTRICTED SESSION;

How to verify it worked:

Run this query to check the current status of your PROD instance:

SELECT instance_name, logins FROM v$instance;

ALLOWED: Normal users can now log in.

RESTRICTED: Only administrators can log in.

2. The "Fresh Start" Method
If you want to be 100% sure all previous restricted settings and any lingering administrative sessions are cleared, you can simply restart the database normally:

Shut it down: 

SHUTDOWN IMMEDIATE;

Start it up normally (without the restrict keyword):

STARTUP;

***

## Tablespace and datafiles

Managing tablespaces and datafiles is a core responsibility for any Oracle DBA. It’s essentially the bridge between the logical database structure and the physical storage on your disk.

_**1. Create a tablespace sha_tb01.& Create a datafile named as shadb01.dbf in '/opt/stage/shadb01.dbf' with size 2GB**_

To create the tablespace sha_tb01 with the specific 2GB datafile in your stage directory:

<img width="607" height="287" alt="image" src="https://github.com/user-attachments/assets/a429b0bf-b88d-4d03-b3cc-d739ebc72d3a" />


<img width="516" height="470" alt="image" src="https://github.com/user-attachments/assets/8d7641a5-ad9b-4f22-ab2e-a83d80bc884e" />


_**2. How to resize the datafile shadb01.dbf to 4GB**_

To increase the size of your datafile from 2GB to 4GB, use the ALTER DATABASE command:

ALTER DATABASE DATAFILE '/opt/stage/shadb01.dbf' RESIZE 4G;

<img width="557" height="62" alt="image" src="https://github.com/user-attachments/assets/e2c8b610-1b58-435b-99cf-0167ab193771" />

_**3. How to check list of datafiles and tablespaces in database.**_

To check the list of datafiles and tablespaces in an Oracle database, DBAs usually query the data dictionary views.

SELECT tablespace_name FROM dba_tablespaces;

SELECT file_name FROM dba_data_files;

SELECT tablespace_name, file_name FROM dba_data_files;

<img width="762" height="519" alt="image" src="https://github.com/user-attachments/assets/91f9f63a-379b-4b82-a3e0-814bd5c4c0a4" />


_**4. Command to check tablespace utilization (%free,%used)**_

This is a standard script used by DBAs to monitor health. It compares the allocated space against the actual bytes used by segments.

SELECT 
    tablespace_name,
    round(used_space * 8192 / 1024 / 1024, 2) "Used (MB)",
    round(tablespace_size * 8192 / 1024 / 1024, 2) "Total (MB)",
    round(used_percent, 2) "% Used",
    round(100 - used_percent, 2) "% Free"
FROM dba_tablespace_usage_metrics;

<img width="594" height="413" alt="image" src="https://github.com/user-attachments/assets/2c30a55b-3eed-48ac-9e7b-bd4d919a5c49" />


_**5. How will you check the number of datafile & its size which belongs to spcific tablespace.**_

To check the number of datafiles and their sizes for a specific tablespace, Oracle DBAs query the DBA_DATA_FILES view:

SELECT file_id, file_name, bytes/1024/1024 AS size_mb, status
FROM dba_data_files
WHERE tablespace_name = 'SHA_TB01';

<img width="607" height="204" alt="image" src="https://github.com/user-attachments/assets/1b79cefc-32ad-4b01-88df-cac5ab2bfa9a" />


_**6.How to Drop non-default datafile?**_

First check the datafile:

SELECT file_name FROM dba_data_files WHERE tablespace_name='SHA_TB01';

Then drop the datafile:

ALTER TABLESPACE sha_tb01 DROP DATAFILE '/opt/stage/shadb01.dbf';

## TEMP TABLESPACE:

Temporary tablespaces are handled slightly differently than permanent ones because they use Tempfiles instead of Datafiles. These files are used for sorting operations and hash joins that don't fit in memory (PGA).

_**1. Create temp datafile sha_tmp with a size of 200 M.**_

To create a dedicated temporary tablespace with a 200MB file:

CREATE TEMPORARY TABLESPACE sha_tmp
TEMPFILE '/opt/stage/sha_tmp.dbf'
SIZE 200M;

<img width="705" height="58" alt="image" src="https://github.com/user-attachments/assets/5016f90d-ed5d-4a6c-b6a4-ce8338821c4d" />


<img width="759" height="114" alt="image" src="https://github.com/user-attachments/assets/df6d9d6c-6db1-4556-a76e-3117ffc9e519" />

_**2. Check number of temp datafiles with size.**_

To check the number of temporary datafiles and their size, Oracle DBAs query the DBA_TEMP_FILES view.

SELECT tablespace_name, file_id, file_name, bytes/1024/1024 AS size_mb 
FROM dba_temp_files;

<img width="858" height="135" alt="image" src="https://github.com/user-attachments/assets/d610818b-93a3-44e0-a16c-84cbb4e35978" />

_**3. Command to check temp tablespace Utilization (%free,%used)**_

Monitoring temp usage is critical to prevent "Out of space" errors during large queries. The V$TEMP_SPACE_HEADER view shows how much space is currently allocated and used.

SELECT 
    tablespace_name,
    tablespace_size/1024/1024 AS total_mb,
    allocated_space/1024/1024 AS allocated_mb,
    free_space/1024/1024 AS free_mb,
    round((allocated_space/tablespace_size)*100, 2) AS percent_used
FROM dba_temp_free_space;

<img width="713" height="195" alt="image" src="https://github.com/user-attachments/assets/4d0d246d-3fdc-4477-9087-4b7097ad14bb" />

_**4.How to Drop temp (Default) datafile?**_

If you need to remove a specific tempfile from a tablespace, use the following command. Note that Oracle allows you to drop a tempfile even while the database is open.

ALTER TABLESPACE sha_temp_ts 
DROP TEMPFILE '/u01/app/oracle/oradata/prod/sha_tmp.dbf';

