---
tags:
  - Pintos/Memory/FileSystem
  - Pintos
  - Pintos/Memory
---
A file system used by older Windows and is a variant of linked allocation.
The FAT resides in a reserved section at the beginning of each disk volume. One entry for each disk
block, indexed by block number, points to successor. When the last cluster of the file is reached, the
FAT entry for that cluster contains a special marker. Unused blocks have table value 0, which makes
![[Pasted image 20260323104730.png|500]]