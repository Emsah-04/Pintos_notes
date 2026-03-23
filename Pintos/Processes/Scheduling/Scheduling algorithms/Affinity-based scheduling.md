---
tags:
  - Pintos
  - Pintos/Processes/Scheduling
  - Pintos/Processes/Scheduling/Algorithms
  - Pintos/Processes
---
The main objective of affinity-based scheduling is to avoid migration to other CPU if possible. When
a process is rescheduled to a different CPU, the cache will not be brought along which will cause a
lot of cache misses when restarting on the new CPU. Leads to the CPU having to get the data from
the main memory which is slower and increases the bus traffic.
- Hard affinity: Migration to other CPU is forbidden
- Soft affinity: Migration possible but undesirable
![[Pasted image 20260320134133.png|400]]