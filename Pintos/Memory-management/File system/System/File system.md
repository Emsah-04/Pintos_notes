---
tags:
  - Pintos
  - Pintos/Memory
  - Pintos/Memory/FileSystem
---
File system consists of **interface + implementation**
- Primary memory is volatile
	- need secondary storage for long-term storage
- A disk is essentially a linear sequence of numbered blocks
	- With 2 operations: write block b, read block b
	- Low level of abstraction

#### Storing [[Open File Table (OFT)]] data
- Collected in a system-wide table of open files and process-local open file tables (part of PCB)
- Process-local open file table entries point to system-wide open file table entries
- Semantics of fork()?