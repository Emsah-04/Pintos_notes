---
tags:
  - Pintos/Processes/Scheduling
  - Pintos/Processes/Scheduling/Algorithms
  - Pintos
  - Pintos/Processes
---
Round Robin (RR) is a pre-emptive CPU scheduling algorithm where each process gets a fixed
time slice (quantum) to execute before being moved to the back of the queue. It ensures fairness.
After this time has elapsed, the process is pre-empted and added to the end of the ready queue.
Choosing the right time quantum is critical:
- Too small: too many context switches
- Too large: behaves like FCFS
![[Pasted image 20260320133246.png|300]]