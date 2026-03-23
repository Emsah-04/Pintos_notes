---
tags:
  - Pintos
  - Pintos/Memory
  - Pintos/Memory/FileSystem
---
A snapshot is a read-only copy of a file system (or part of it) at a specific point in time. Snapshots
provide a way to preserve the state of the system for backup or rollback purposes.
- Snapshots create a copy of the file system at a particular moment in time. When a snapshot is taken, the system continues to work normally, but it keeps track of changes to the data that occur after the snapshot.
- Many snapshot systems use a technique called copy-on-write, where the original data is not modified when changes occur. Instead, new data is written to a new location, and the snapshot still references the original data. This allows for efficient snapshots.
![[Pasted image 20260323110315.png|500]]