## 1. What is a Tablespace?

A tablespace is a logical storage unit in Oracle that stores database objects like:

* Tables

* Indexes

* LOBs

* Partitions

Physically, tablespaces store data in datafiles (.dbf files).


> Tablespace → Datafiles → Segments → Extents → Blocks


## 2. Multitenant Database Structure

CDB (Container Database)

│
├── CDB$ROOT (Root Container)

│
├── PDB$SEED (Template for new PDBs)

│
├── PDB1

│
└── PDB2

Each container has its own tablespaces.

In a Multitenant Container Database (CDB), tablespaces exist at two primary levels: the Root Container (CDB$ROOT) and the individual Pluggable Databases (PDBs).

## CDB-Level Tablespaces (The Root)

**The Root container holds the overhead for the entire system. It includes:**

****SYSTEM/SYSAUX:** Stores the central data dictionary for the entire CDB.**

****Undo Tablespace:** In a standard configuration (Local Undo), the Root has its own undo tablespace, but PDBs typically manage their own.**

****Temporary Tablespace:** Used for global operations; however, each PDB usually defines its own to avoid contention.**


**## PDB-Level Tablespaces**

**Each PDB is a "private" environment. When you create a tablespace while connected to a PDB, it is invisible to other PDBs.**

SYSTEM/SYSAUX: Each PDB has its own local data dictionary for user-defined objects.

User Tablespaces: This is where the actual application data resides.
