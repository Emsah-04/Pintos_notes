---
tags:
  - Pintos
  - Pintos/Memory
  - Pintos/Memory/FileSystem
---
The process of mapping a disk block to a page in memory.
A page-sized portion of the file is read from the file system into a physical page. Subsequent reads/writes to/from the file are treated as ordinary memory accesses. Simplifies file access by treating file I/O through memory rather than read() / write() system calls.
- Efficient data access for large files. Makes access faster because no explicit I/O operations are required for reading or writing.
- Memory-mapped files allow different processes to share data efficiently.
![[Pasted image 20260323110424.png|400]]