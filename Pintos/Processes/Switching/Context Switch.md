---
tags:
  - Pintos
  - Pintos/Processes
---
A context switch occurs when the operating system switch between two processes or threads to allow execution of multiple processes simultaneously. This is done by storing the state of the old process or thread, so that it can be restored at a later point, while the new process/thread state is being loaded
![[Pasted image 20260319145502.png|300]]
- Consider a program has several processes P1, …, P4
- An execution of the concurrent program may look like:
![[Pasted image 20260319145350.png]]

![[Pasted image 20260319145434.png|400]]