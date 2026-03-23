---
tags:
  - Pintos
  - Pintos/Memory
  - Pintos/Memory/FileSystem
---
Each file is stored in a single continuous block of storage. The file system keeps track of the starting address and length of each file. Useful for read-heavy workloads, like DVD storage.
Advantages
- Simple to implement
- Fast, sequential reads are efficient
- Allows random access
Disadvantages
- External fragmentation, over time free space gets scattered
- Files cannot grow easily, may not fit in its allocated space
![[Pasted image 20260323104236.png|300]]