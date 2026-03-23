---
tags:
  - Pintos
  - Pintos/Processes/Scheduling
  - Pintos/Processes/Scheduling/Algorithms
  - Pintos/Processes
---
Multilevel Queue (MLQ) Scheduling is a CPU scheduling algorithm that divides processes into
multiple queues based on their priority or type, with each queue using a different scheduling
algorithm.
For example:
- Foreground (interactive) - RR
- Background (batch) – FCFS
![[Pasted image 20260320133405.png]]

Inter-queue scheduling needs to be done. There are two types:
- Fixed priority scheduling
	Serve all from foreground queue, then from background queue. Possibility of starvation.
- Time slice
	Each queue gets a certain share of CPU time which it can schedule amongst its processes. For example, 80% foreground, 20% background.