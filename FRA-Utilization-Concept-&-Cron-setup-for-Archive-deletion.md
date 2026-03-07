## FRA Utilization Concept (Fast Recovery Area)

Fast Recovery Area (FRA) is a special disk location in Oracle where recovery-related files are automatically stored and managed.

These files are required for backup and database recovery.

## Files Stored in FRA

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ajitn/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ajitn/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl64
	{vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


File   Type | Purpose
-- | --
Archived Redo Logs | Used   for database recovery
Flashback Logs | Used   for flashback database
RMAN Backups | Backup   sets & image copies
Control File Autobackups | Backup   of control files
Foreign Archived Logs | From   standby DB



</body>

</html>


***

## Important FRA Parameters

_**1. FRA Location**_

<img width="679" height="291" alt="image" src="https://github.com/user-attachments/assets/a458984c-be8b-494e-89f6-247b19048392" />

_**2. FRA Size**_

<img width="603" height="119" alt="image" src="https://github.com/user-attachments/assets/dc679ac9-2dae-47f5-b4e9-f9138dd8ffb0" />

_**3. Check FRA Usage**_

<img width="1116" height="406" alt="image" src="https://github.com/user-attachments/assets/cd61ae5b-cd5e-47fa-bebe-08ab87c88ffd" />

_**4. Detailed FRA Usage by File Type**_

<img width="739" height="317" alt="image" src="https://github.com/user-attachments/assets/0440cbfc-7ebd-4641-adff-126d3c700259" />

_**5. What Happens When FRA is Full?**_

When FRA reaches 100%:

Oracle throws an error:

ORA-19809: limit exceeded for recovery files

ORA-19804: cannot reclaim space from recovery area

The database may stop archiving. This can cause a database hang.

Solutions When the FRA is Full

1️⃣ Delete archive logs
2️⃣ Increase FRA size
3️⃣ Backup and delete old files

Syntax:  alter system set db_recovery_file_dest_size=100G;


***

## Cron Setup for Archive Log Deletion

In Oracle Database, archive logs can quickly fill the Fast Recovery Area (FRA) if they are not deleted regularly. To automate deletion, we use a cron job in Linux that runs an RMAN command/script at scheduled intervals.

When the database is in ARCHIVELOG mode, every redo log switch creates an archive log file.

If we don't delete them:Disk (FRA) becomes 100% full ,Database may hang or stop transactions

So we schedule automatic deletion like: Delete archive logs older than 2 days , Delete archive logs already backed up

This is done using:

1. RMAN script

2. Cron scheduler


### Create RMAN Script for Archive Deletion


Login as oracle user   : su - oracle

Create a script file. :  vi /home/oracle/delete_arch.sh

#!/bin/bash

export ORACLE_SID=ORCL
export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export PATH=$ORACLE_HOME/bin:$PATH

rman target / <<EOF

crosscheck archivelog all;

delete noprompt archivelog until time 'sysdate-1';

exit;

EOF
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ajitn/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ajitn/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl66
	{vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Command | Meaning
-- | --
crosscheck archivelog | check   if logs exist physically
delete archivelog until time 'sysdate-1' | delete   archive logs older than 1 day
noprompt | delete   without asking confirmation



</body>

</html>

---------------
Give Execute Permission:  chmod 755 /home/oracle/delete_arch.sh

To check 
ls -ltr /home/oracle/delete_arch.sh

Test Script Manually :/home/oracle/delete_arch.sh

----------






