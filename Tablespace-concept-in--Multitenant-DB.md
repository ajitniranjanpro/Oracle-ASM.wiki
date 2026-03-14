1. What is a Tablespace?

A tablespace is a logical storage unit in Oracle that stores database objects like:

* Tables

* Indexes

* LOBs

* Partitions

Physically, tablespaces store data in datafiles (.dbf files).


> Tablespace → Datafiles → Segments → Extents → Blocks


2. Multitenant Database Structure

CDB (Container Database)

│
├── CDB$ROOT (Root Container)

│
├── PDB$SEED (Template for new PDBs)

│
├── PDB1

│
└── PDB2


