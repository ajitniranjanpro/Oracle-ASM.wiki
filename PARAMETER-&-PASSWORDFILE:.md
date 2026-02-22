# PARAMETER FILE (Initialisation Parameter File)

A Parameter File is an initialisation file used by Oracle Database during startup to define instance configuration settings, such as memory allocation, processes, the database name, and database behaviour.

It tells Oracle how the database instance should run.

## Types of Parameter Files

Oracle supports two types:

## PFILE (Parameter File)

* Text-based initialisation file

* Editable manually

* Extension: .ora

Default naming: init<SID>.ora

### Characteristics

* Human-readable

* Manual updates required

* Used mainly for troubleshooting or recovery

## SPFILE (Server Parameter File)

* Binary file managed by Oracle

* Not manually editable

* Changes can be dynamic

* Default name: spfile<SID>.ora

# Note: <SID> = your database name (example: ORCL, PROD, TEST)


### Characteristics

* Oracle updates automatically

* Supports dynamic parameter changes

* Recommended for production

<html>
<body>
<!--StartFragment--><html><head></head><body>
Type | Description
-- | --
Static Parameters | Require database restart
Dynamic Parameters | Can change without restart
Deferred Parameters | Apply to new sessions only

</body></html><!--EndFragment-->
</body>
</html>


# Startup Priority (Interview Favourite Question)

When the database starts, Oracle searches in this order:

1. spfile<SID>.ora

2. spfile.ora

3. init<SID>.ora (PFILE)


Common DBA Operations

Create PFILE from SPFILE:
CREATE SPFILE FROM PFILE;


# Why Parameter Files are Important

* Controls database performance

* Memory management

* Process handling

* Recovery configuration

* Instance behaviour

-----------------------------------------------------------------------

# PASSWORD FILE


Oracle uses a Password File to authenticate privileged administrative users remotely.

It allows users to connect with special privileges, such as:

SYSDBA
SYSOPER

without requiring OS authentication.

## Why is a Password File Needed

### Without password file:

Remote SYSDBA login is NOT possible.

### With password file:

sqlplus sys/password@ORCL as sysdba

Password File Location : $ORACLE_HOME/dbs/orapw<SID>

# Creating Password File

Using the orapwd utility: orapwd file=$ORACLE_HOME/dbs/orapwORCL password=oracle entries=10

<html>
<body>
<!--StartFragment--><h3 data-start="2784" data-end="2799">Parameters:</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Parameter | Meaning
-- | --
file | Password file name
password | SYS user password
entries | Number of privileged users

</div></div><!--EndFragment-->
</body>
</html>

Important Initialisation Parameter: REMOTE_LOGIN_PASSWORDFILE

<html>
<body>
<!--StartFragment--><p data-start="3034" data-end="3041">Values:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Value | Meaning
-- | --
NONE | No password file
SHARED | Multiple DBs share file
EXCLUSIVE | One DB uses a file (most common)

</div></div><!--EndFragment-->
</body>
</html>

Check Value :: SHOW PARAMETER password;

# Granting SYSDBA Privilege

GRANT SYSDBA TO username;

User entry gets added to the password file.


<html>
<body>
<!--StartFragment--><h2 data-start="3367" data-end="3398">Interview Difference Table</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Feature | Parameter File | Password File
-- | -- | --
Purpose | Database configuration | Admin authentication
Used During | Instance startup | Privileged login
Editable | Yes (PFILE) | No (binary)
File Type | Text/Binary | Binary
Controls | Memory, processes, DB behavior | SYSDBA access

</div></div><!--EndFragment-->
</body>
</html>

# NOtes: Parameter file controls how Oracle starts and runs, while password file controls who can start and administer Oracle remotely.




