

“Oracle Database architecture can be explained as the journey of a user request from the client machine till the data is stored safely in the database files.”

1. User connects to the database

“When a user opens an application or SQL tool like SQL*Plus, the request first goes from the client side to the Oracle database server through the Oracle Net Listener.

The Listener is a network process that waits for incoming client connections and hands them over to the database instance.”

2. Server process is assigned

“Once the connection is accepted, Oracle creates or assigns a server process for that user session.

This server process becomes responsible for handling the user’s SQL statements like SELECT, INSERT, UPDATE, and DELETE.”


3. Oracle Instance comes into picture

“At the server side, Oracle works using something called an Instance.

1. The Instance (The "Brain" in RAM)
The instance is temporary. If you pull the plug, the instance vanishes. it consists of the SGA (System Global Area) and Background Processes.

> The SGA (Shared Memory)
This is a giant pool of RAM that all users share. It’s designed to minimize slow disk I/O.

> Database Buffer Cache: This holds copies of data blocks recently read from disk. If another user wants the same data, Oracle hands it over from RAM—which is thousands of times faster than fetching it from the disk again.

> Redo Log Buffer: This is a "diary" of every change made to the database. Before a change is permanently written to the data files, it's recorded here for recovery purposes.

> Shared Pool: Stores recently executed SQL queries and "execution plans" (the GPS route the database takes to find your data).

2. Background Processes (The Workers)
These are the "city employees" who keep everything running:

> DBWn (Database Writer): Writes modified data from the RAM cache to the disk.

> LGWR (Log Writer): Flushes the Redo Log Buffer to the disk. It is the most "stressed" worker because it ensures your transaction is "safe" once you hit commit.

> SMON (System Monitor): The janitor. It cleans up the database if it crashes and manages space.





