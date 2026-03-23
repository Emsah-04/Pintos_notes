---
tags:
  - Pintos/Memory
  - Pintos
---
Multi-partition allocation is a memory management technique in which the system divides the
available memory into multiple partitions. Each process gets one partition, protects processes from
each other.
[[Fragmentation]] occurs when memory is allocated inefficiently, leading to wasted space. 

There are two types of multi-partition allocation:
- Fixed partitioning
	All partitions are of same size. This is simple but assumes one size fits all. Leads to internal fragmentation
- [[Dynamic partitioning]]
	The size of the program decides partition size. Leads to external fragmentation