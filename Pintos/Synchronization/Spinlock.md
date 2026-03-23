---
tags:
  - Pintos
  - Pintos/Synchronization
---
A spinlock is a type of lock that a thread continuously "spins" (busy-waits) while trying to acquire.
Unlike mutexes, a spinlock does not put the thread to sleep when it fails to acquire the lock.
Instead, it keeps trying in a loop until the lock becomes available.
- Lightweight: No OS context switch overhead
- Fast for short critical sections: Avoids the cost of blocking
- Inefficient under contention: Wastes CPU cycles when waiting
Example of CAS-based spinlock:
![[Pasted image 20260320162611.png|500]]