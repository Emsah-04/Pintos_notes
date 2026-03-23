---
tags:
  - Pintos/Processes/Scheduling
  - Pintos/Processes/Scheduling/Algorithms
  - Pintos/Processes
  - Pintos
---
A CPU scheduling algorithm where each process is assigned a priority value (integer), and the
CPU executes the process with the highest priority first. It can be pre-emptive (interrupt lower-
priority processes) or non-pre-emptive (once a process starts, it runs until completion).
Problems:
- Starvation: low-priority processes may never execute
- Long jobs: even if delayed will monopolize the CPU