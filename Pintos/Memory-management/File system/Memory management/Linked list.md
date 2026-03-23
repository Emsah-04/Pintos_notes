---
tags:
  - Pintos/Memory
  - Pintos
  - Pintos/Memory/FileSystem
---
Free disk blocks are linked together i.e. a free block contains a pointer to the next free block. The
block number of the very first disk block is stored at a separate location on disk and is also cached
in memory.
- Advantages: Only need to store the pointer to the first free block, beneficial for systems with limited memory. Dynamic allocation is easy. New free space can be added easily.
- Disadvantages: Overhead of maintaining pointers. Not efficient when we need to reach every block of memory.
![[Pasted image 20260323105824.png|200]]