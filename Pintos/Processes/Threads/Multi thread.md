---
tags:
  - Pintos/Processes/Threads
  - Pintos
  - Pintos/Processes
---
![[Pasted image 20260320095531.png|300]]

## Benefits of Multithreading
- Responsiveness
	- Interactive application can continue even when part of it is blocked
- Resource Sharing
	- Threads of a process share its memory by default.
- Economy
	- Light-weight
	- Creation, management, context switching for threads is much faster than for processes
		- E.g. Solaris: creation 30x, switching 5x faster
- Utilization of multicore architectures
![[Pasted image 20260320100056.png|400]]