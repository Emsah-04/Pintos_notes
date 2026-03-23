---
tags:
  - Pintos
  - Pintos/Processes/Scheduling
  - Pintos/Processes/Scheduling/Algorithms
  - Pintos/Processes
---
Shortest Job First (SJF) is a CPU scheduling algorithm where the process with the shortest burst
time is scheduled first. It aims to minimize waiting time (optimal) by prioritizing smaller tasks,
improving overall system efficiency.
Comes in two variants:
- Non-pre-emptive SJF: Once CPU given to the process, it cannot be pre-empted until it completes its CPU burst
	![[Pasted image 20260320132645.png|300]]
- Pre-emptive SJF: Pre-empt if a new process arrived with CPU burst length less than remaining time of current executing process. Also known as Shortest-Remaining-Time-First (SRTF)
	![[Pasted image 20260320132722.png|300]]
Unfortunately, there is no way of knowing the length of the next burst. Need to estimate based on previous CPU bursts using [[Exponential averaging]]. The algorithm also suffers from the risk of starvation. For example, long processes might wait indefinitely if short processes keep arriving. SJF is an example of [[Priority Scheduling]].