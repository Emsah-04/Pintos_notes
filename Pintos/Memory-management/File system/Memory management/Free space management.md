---
tags:
  - Pintos/Memory
  - Pintos/Memory/FileSystem
  - Pintos
---
Free space management is the method a file system uses to track unused storage blocks on a disk.
There are two main strategies, bit vector or linked list. Free-space map (bit vector) It represents the status of each block on the disk (whether it is free or allocated) using a bit array or bitmap, where each bit corresponds to a disk block. Each block is represented by one bit.
- Advantages: Simple. Finding the first free block is efficient. It requires scanning the words (a group of 8 bits) in a bitmap for a non-zero word. Easy to get contiguous files.
- Disadvantages: Requires extra space. Inefficient when on large disks.
![[Pasted image 20260323105708.png|500]]