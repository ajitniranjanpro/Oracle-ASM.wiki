# PARAMETER & PASSWORDFILE:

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

Step 2: Shut Down the Database

SHUTDOWN IMMEDIATE;

Step 3: Start the Database using the new PFILE

STARTUP PFILE='/u01/initPROD.ora';

Step 4: Verify the Database Status

SELECT status FROM v$instance;
SHOW PARAMETER spfile;

