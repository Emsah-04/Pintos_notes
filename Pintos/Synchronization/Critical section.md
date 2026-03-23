---
tags:
  - Pintos
  - Pintos/Synchronization
---
A segment of code executed by multiple concurrent threads or processes that accesses shared
resources. It is essential to ensure proper synchronization and mutual exclusion in the critical section using mechanisms like locks and semaphores.
This introduces the “Critical Section Problem”:
- Mutual exclusion:
	Only one process can execute in the critical section at a time.
- Progress:
	If no process is executing in the critical section, the selection of the process that will enter next cannot be postponed indefinitely
- Bounded waiting:
	There must be a limit on the number of times other processes are allowed to enter the critical section after a process has made a request to enter and before the request is granted (avoids starvation).