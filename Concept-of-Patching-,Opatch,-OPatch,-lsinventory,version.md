
**## What is Patching in Oracle Database**

<img width="691" height="448" alt="image" src="https://github.com/user-attachments/assets/22a16260-9ba2-4942-b1e8-693036a020de" />
<img width="624" height="689" alt="image" src="https://github.com/user-attachments/assets/485a8149-6568-4a99-93b1-7927458bed55" />
<img width="691" height="448" alt="image" src="https://github.com/user-attachments/assets/36dc330d-3012-4c9e-87dd-1649daecf407" />


Think of Oracle Database like Windows OS on your laptop. Sometimes Oracle releases updates (patches) to fix:

* Bugs
* Security vulnerabilities
* Performance issues
* Stability problems

These updates are called PATCHES.

_**Oracle releases patches like:**_

* RU (Release Update)
* RUR (Release Update Revision)
* One-off Patch

_**What is OPatch?**_

OPatch is a utility tool provided by Oracle to apply patches to the Oracle software.

It works on ORACLE_HOME.

Location usually: $ORACLE_HOME/OPatch

<img width="592" height="49" alt="image" src="https://github.com/user-attachments/assets/b961b61f-fa74-49db-8762-0c7a3c7f9873" />


_`**What is OPatch Version?**`_

Before applying patch, DBA must check OPatch version.

$ORACLE_HOME/OPatch/opatch version


<img width="440" height="96" alt="image" src="https://github.com/user-attachments/assets/5d052775-5846-4e01-b66b-526a81c18142" />

_**What is lsinventory?**_

lsinventory command shows all patches applied to Oracle Home.

$ORACLE_HOME/OPatch/opatch lsinventory

<img width="1126" height="414" alt="image" src="https://github.com/user-attachments/assets/2a4cdd80-96a4-4ce8-8904-c5126c43b781" />

<img width="822" height="543" alt="image" src="https://github.com/user-attachments/assets/63222b9e-01d6-4c16-9fa3-5fb6b25bee76" />

<img width="690" height="493" alt="image" src="https://github.com/user-attachments/assets/34402c55-920d-4769-ba37-799ac55c7d05" />


***


_**Practical Patching Process (Real Production Steps)**_

Step 1 — Check Oracle Home   : echo $ORACLE_HOME

Step 2 — Check OPatch Version: $ORACLE_HOME/OPatch/opatch version

Step 3 — Check Current Patches: $ORACLE_HOME/OPatch/opatch lsinventory

Step 4 — Download Patch From Oracle Support (MOS)

Step 5 — Unzip Patch

Step 6 — Stop Database   :  shutdown immediate;

Step 7 — Apply Patch : Move to patch directory: cd 34765931   $ORACLE_HOME/OPatch/opatch apply

Step 8 — Start Database   : startup

Step 9 — Run datapatch (important)  :  $ORACLE_HOME/OPatch/datapatch -verbose


Q: How do you check which patches are applied?

1.  $ORACLE_HOME/OPatch/opatch lsinventory 
 

2.  SELECT * FROM dba_registry_sqlpatch;










