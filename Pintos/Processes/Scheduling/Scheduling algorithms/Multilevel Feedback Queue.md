---
tags:
  - Pintos
  - Pintos/Processes
  - Pintos/Processes/Scheduling
  - Pintos/Processes/Scheduling/Algorithms
---
Multilevel Feedback Queue (MFQ) is a scheduling algorithm that extends MLQ by allowing processes to move between queues based on behaviour and execution time. For example:
- Q0 – RR q=8ms
- Q1 – RR q=16ms
- Q2 – FCFS
![[Pasted image 20260320133546.png|300]]
Uses a feedback mechanism to adjust the priority of a process based on its behaviour over time. If
a process in a higher-priority queue arrives, it will pre-empt any process currently running in lower-
priority queue
For example, if a process:
- uses too much CPU time, it will be moved to a lower-priority queue
- is I/O-bound or an interactive process, it will be moved to a higher-priority queue
- is waiting too long in a low-priority queue and starving, it will be aged to a higher-priority queue