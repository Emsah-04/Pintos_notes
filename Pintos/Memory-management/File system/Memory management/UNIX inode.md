---
tags:
  - Pintos/Memory/FileSystem
  - Pintos
  - Pintos/Memory
---
An inode (index node) is a data structure used in UNIX and Linux file systems to store metadata
about file and directories. Each inode contains metadata and pointers to the actual file data blocks.
Block size is 4KB. These pointers are structured using direct, indirect, double indirect and triple
indirect addressing. In this way, small files can be accessed quickly via direct pointers, while large
files use extra layers of indirection.
![[Pasted image 20260323105221.png|400]]
![[Pasted image 20260323105243.png|400]]