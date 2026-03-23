---
tags:
  - Pintos
  - Pintos/Memory/Paging
  - Pintos/Memory
---
Page Fault Frequency (PFF) Control is a dynamic memory allocation strategy used to optimize
paging performance and prevent thrashing. It ensures that each process gets the right number of
page frames based on its actual memory needs.
It works by adjusting the number of allocated frames based on the rate of page faults.
- If actual rate too low, process loses frames
- If actual rate too high, process gain frames
![[Pasted image 20260320150311.png|400]]
If many processes are experiencing high page fault rates, the OS reduces multiprogramming by
swapping out some processes.