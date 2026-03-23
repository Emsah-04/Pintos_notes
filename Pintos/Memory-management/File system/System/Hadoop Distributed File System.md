---
tags:
  - Pintos
  - Pintos/Memory
  - Pintos/Memory/FileSystem
---
The Hadoop Distributed File System (HDFS) is a scalable, fault-tolerant, distributed file system
designed to store and process large datasets across many machines
![[Pasted image 20260323111018.png|400]]
- Stores data across a cluster of machines. Breaking large files into smaller blocks
- Replicates each block of data on multiple nodes to ensure that if one fails, the data is not lost