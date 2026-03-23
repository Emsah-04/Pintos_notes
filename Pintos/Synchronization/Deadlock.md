---
tags:
  - Pintos
  - Pintos/Synchronization
---
Two or more processes are waiting indefinitely for an event that can be caused only by some of the
waiting processes. But they cannot cause the event when waiting. Deadlock occurs when a group of processes are lock in a circular wait.

Four necessary conditions for deadlock, called Coffman conditions:
1. Mutual exclusion:
	Access to a resource is limited to one (or a limited number of) process(es) at the same time
2. Hold & wait:
	A process may hold a resource and wait for another resource at the same time
3. Voluntary release
	Resources can only be released by a process voluntarily
4. Circular wait
	There is a chain of processes where each process holds a resource that is required by another process

There are 4 strategies to get rid of deadlocks:
5. Prevention
Ensure at least one of the Coffman conditions can never occur
6. Avoidance
For 1 instance resources, use resource allocation graph algorithm
Otherwise, use Banker’s algorithm.
7. Detection
	For 1 instance resources, find cycles in wait graph. For several instances, use a detection algorithm. If a deadlock is detected processes may be aborted sequentially until the deadlock is released, choosing the first to be aborted based on certain conditions (priority, etc.)
8. Do nothing
![[Pasted image 20260320154437.png|400]]