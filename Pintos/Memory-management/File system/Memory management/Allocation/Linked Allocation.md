---
tags:
  - Pintos
  - Pintos/Memory
  - Pintos/Memory/FileSystem
---
Each file is stored as a linked list of disk blocks. Each block contains a pointer to the next block.
Used in FAT file systems.
Advantages
- Simple (need only starting address)
- No external fragmentation (files can be stored in scattered locations)
- Easier file growth (block can be allocated dynamically)
Disadvantages
- Slow access time (must follow pointers block by block)
- Extra overhead (each block needs space for a pointer)
- No random access
- Reliability
![[Pasted image 20260323104652.png|400]]