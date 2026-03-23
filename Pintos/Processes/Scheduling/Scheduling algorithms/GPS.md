---
tags:
  - Pintos
  - Pintos/Processes
  - Pintos/Processes/Scheduling
  - Pintos/Processes/Scheduling/Algorithms
---
Generalized Processor Sharing (GPS) is an idealized scheduling algorithm with guarantees
proportional fairness. It works by giving each process a fraction of the CPU time proportional to its
weight.
To implement this practically is impossible because the CPU is allocated to processes in fixed time
slices (quantum). Since the time quantum is non-zero, a higher-priority process may have to wait
until the current time slice ends, leading to delays.
One more limitation is the fact that we do not know when the next high-priority job will arrive,
this makes it impossible to schedule tasks in an optimally efficient manner.
![[Pasted image 20260320133757.png|400]]
Approximations have been done, for example:
- Weighted Fair Queueing (WFQ)
- Completely Fair Scheduler (in Linux)