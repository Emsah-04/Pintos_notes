---
tags:
  - Pintos
  - Pintos/Processes
  - Pintos/Processes/Scheduling
  - Pintos/Processes/Scheduling/Algorithms
---
Co-scheduling (gang scheduling) is a technique used in multiprocessor and parallel computing systems where related processes (or threads) are scheduled to run simultaneously on different processors. It is particularly useful for parallel applications that require frequent communication and synchronization.
- One global round-robin ready queue
- Place threads from same task in adjacent entries in the global queue
- All threads within same window execute in parallel for at most 1 time quantum.
This is fair and programs designed to run in parallel benefit from multiprocessor. But may reduce processor affinity!
![[Pasted image 20260320134342.png]]
