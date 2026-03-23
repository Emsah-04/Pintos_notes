---
tags:
  - Pintos
  - Pintos/Memory
  - Pintos/Memory/Paging
---
Thrashing is a condition where a system spends more time swapping pages in and out of memory
than executing actual processes, leading to severe performance degradation. Causes can be:
- Insufficient physical memory
- Poor page replacement algorithms
- If the working set (active memory needs of processes) is larger than available RAM, thrashing occurs
Symptoms can be:
- High page fault rate
- Slow system performance
- Low CPU utilization
![[Pasted image 20260320145107.png|400]]
Solutions to prevent thrashing:
- Working Set Model
- [[Page Fault]] Frequency (PFF) control
- [Virtual memory](Logical%20memory.md) [[Compression]]
- Better [[Page replacement]] algorithms (LRU or working set algorithms)
- Reduce multiprogramming, limit number of active processes to match available RAM