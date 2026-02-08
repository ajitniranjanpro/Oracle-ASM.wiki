# What is Oracle ASM?
Oracle ASM is a volume manager and file system specifically designed for Oracle Database files. It provides an integrated solution for managing database storage, eliminating the need for third-party volume managers or file systems.
Key Point for Interviews: ASM is Oracle's recommended storage management solution that simplifies database file management while providing high performance and reliability.
# Core Concepts
ASM Disk Groups

Logical unit of storage made up of one or more physical disks
All files in a disk group are spread across all disks in that group (striping)
You can have multiple disk groups with different redundancy levels

# ASM Instances

Separate Oracle instance (not a database instance) that manages disk groups
Runs on each node in RAC environments
Manages metadata and coordinates disk group operations
Much smaller memory footprint than database instances

# Redundancy Levels
External Redundancy:

No mirroring by ASM (relies on hardware RAID)
Best when storage array provides protection

Normal Redundancy:

2-way mirroring (default)
Requires at least 2 failure groups
Can tolerate 1 disk/failure group loss

High Redundancy:

3-way mirroring
Requires at least 3 failure groups
Can tolerate 2 disk/failure group losses

Key Features & Benefits
Automatic Load Balancing

Files are evenly distributed across all disks
Automatic rebalancing when disks are added or removed
Improves I/O performance

Simplified Management

Single interface for storage management
No need to manage individual file systems or logical volumes
Automatic extent management

High Availability

Continues operations during disk failures
Automatic failure detection and recovery
Fast rebalancing and resynchronization

Performance

Stripe and mirror everything (SAME methodology)
Optimized for Oracle I/O patterns
Reduced file fragmentation

# Common Interview Questions & Answers
Q: What's the difference between ASM instance and Database instance?

ASM instance: Manages storage, smaller SGA, uses ASM parameter file
Database instance: Runs the database, larger SGA, uses database parameter file
Database instance depends on ASM instance for storage access

Q: How do you add a disk to ASM disk group?
sqlALTER DISKGROUP data ADD DISK '/dev/disk3';
ASM automatically rebalances data across all disks including the new one.
Q: What are ASM failure groups?

Logical groupings of disks that share a common failure point
Used for mirroring to ensure copies are on different failure groups
Example: Disks in the same storage controller = one failure group

Q: Can you resize ASM disks?

You cannot resize existing disks
You must add new disks and optionally drop old ones
ASM handles rebalancing automatically

Q: What files can ASM store?

Datafiles, control files, redo logs, archive logs
RMAN backup files
Flashback logs, SPFiles
NOT supported: Oracle binaries, trace files, alert logs

ASM Architecture Components
ASM Disk

Physical disk or partition used by ASM
Can be raw device, block device, or ASM disk

Allocation Unit (AU)

Basic allocation unit in ASM (default 1MB, can be 2/4/8/16/32/64MB)
Files are allocated in extents (multiples of AUs)

ASM Files

Fully qualified filename format: +DISKGROUP/database/file_type/file_name
Oracle automatically generates and manages filenames

Monitoring & Maintenance Commands
Check ASM instance status:
sqlSELECT instance_name, status FROM v$instance;
View disk groups:
sqlSELECT name, state, type, total_mb, free_mb FROM v$asm_diskgroup;
Check ASM disks:
sqlSELECT name, path, state, total_mb FROM v$asm_disk;
Rebalance operations:
sqlALTER DISKGROUP data REBALANCE POWER 5;
Best Practices

Use appropriate redundancy based on your hardware setup
Size disk groups appropriately - not too many small disk groups
Use failure groups correctly for true redundancy
Monitor rebalancing operations during maintenance
Keep ASM software at same or higher version than database
Use ASM for all database files for consistency
Plan AU size based on database workload characteristics

RAC Integration

Each node has its own ASM instance
All ASM instances access the same shared disk groups
Provides shared storage for all database instances
Coordinated through cluster synchronization services

Key Points to Remember

ASM simplifies storage management without sacrificing performance or availability
It's the recommended approach for both single-instance and RAC databases
ASM handles load balancing and redundancy automatically
Requires careful planning of disk groups and redundancy levels
Works seamlessly with Oracle Database and RMAN