---
tags:
  - Pintos
  - Pintos/Synchronization
---
A concurrency technique where multiple threads access and modify shared data without using locks. Instead, it relies on atomic operations to ensure consistency and prevent race conditions.
Lock-free synchronisation has the following advantages:
- Avoid deadlocks – no risk of circular waits or threads blocking indefinitely
- Better performance - no thread is ever put to sleep (non-blocking), reducing context switching overhead
The CAS (Compare and Swap) atomic instruction is usually used to achieve lock-free synchronisation.
- Blocking: Uses locks and mutexes. A thread may wait indefinitely
- Lock-free: At least one process can make progress within a finite time
- Wait-free: Every process make progress within some finite time (difficult)
![[Pasted image 20260320161220.png|400]]
Lock-free algorithms usually perform best, followed by blocking. Wait-free algorithms often perform worst because of the high overhead due to the progress guarantee.