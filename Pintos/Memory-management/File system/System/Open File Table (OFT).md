---
tags:
  - Pintos
  - Pintos/Memory
  - Pintos/Memory/FileSystem
---
The Open File Table (OFT) is a data structure maintained by the operating system to keep track of all currently open files. It helps manage file access by different processes and ensures efficient file handling. There are two levels:
- System wide
	Managed by the OS. Tracks all open files across all processes.
- Per-Process
	Each process has its own table (part of PCB). Stores file descriptors pointing to the system-wide table.
![[Pasted image 20260323102523.png|400]]