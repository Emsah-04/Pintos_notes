---
tags:
  - Pintos/Memory/FileSystem
  - Pintos
  - Pintos/Memory
---
Journaling works by keeping a log (journal) of changes that are about to be made to the file system.
This log records the metadata and sometimes data modifications before they are written to the file
system, ensuring that in case of a failure, the file system can be recovered to a consistent state.
- Each modification is made as a transaction
- Keep a journal (log) of all pending transactions
- Interrupted transactions can be rolled back
- Every update requires two writes
- NTFS, EXT4
![[Pasted image 20260323110226.png|500]]