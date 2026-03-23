---
tags:
  - Pintos/Memory/FileSystem
  - Pintos
  - Pintos/Memory
---
Each file has an index block that stores pointers to all its blocks. The file system looks up the index to find the required data blocks.
Advantages
- Fast random access (can directly locate any part of the file)
- No external fragmentation (files do not need to be contiguous)
Disadvantages
- Overhead of index block
- Extra space needed for index blocks
- Limited file size (fixed number of pointers per index block)
![[Pasted image 20260323104937.png|300]]
The problem becomes, how large should the index block be?
- Too small: Limits file size
- Too large: Wastes space for small files
Solution is to use multi-level indexed allocation. Instead of one large index block, the system creates a hierarchy of index blocks. This allows file systems to support very large files without wasting space.
![[Pasted image 20260323104955.png|400]]
