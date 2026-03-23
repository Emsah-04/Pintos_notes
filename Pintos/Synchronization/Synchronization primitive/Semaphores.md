---
tags:
  - Pintos/Synchronization
  - Pintos
---
A semaphore is a non-negative integer variable on which only two atomic operations can be
performed:
- wait/down: Wait until positive, then decrement
- signal/up: Increments
A semaphore with maximum value 1 is called a binary semaphore, useful to implement lock.
![[Pasted image 20260320160105.png]]