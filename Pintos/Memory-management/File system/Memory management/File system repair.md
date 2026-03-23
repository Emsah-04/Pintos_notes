---
tags:
  - Pintos/Memory/FileSystem
  - Pintos
  - Pintos/Memory
---
File system repair refers to the process of identifying and correcting inconsistencies or corruption in a file system that may occur due to various factors such as system crashes, power failures, hardware malfunctions, or improper shutdowns.
The goal of file system repair is to restore the file system to a consistent state.
1. For each block, find which files use the block:
	1. If used by two files, duplicate
	2. If used but marked as free, remove from free list
	3. If block not marked as free but not used, mark as free.
There are also more modern alternatives, for example journaling or snapshot-based solutions.