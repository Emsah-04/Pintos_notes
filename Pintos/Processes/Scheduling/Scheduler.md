---
tags:
  - Pintos
  - Pintos/Processes
  - Pintos/Processes/Scheduling
---
Resides inside the kernel and is responsible for managing processes. Is periodically called by a timer interrupt. Length of the timer determines how frequent context switching can occur.
- Pre-emptive: The operating system can interrupt or pre-empt a running process to allocate CPU time to another process
- Non-pre-emptive: A running process cannot be interrupted; it must voluntarily give back control of the CPU

Furthermore, the scheduling can be either dynamic or static:
- Dynamic (on-line): Scheduler only has partial knowledge and must do runtime predictions. This is commonly used for best-effort systems.
- Static (off-line): Complete priori knowledge of the task set and its constraints. Used in safety-critical systems

Processes can be treated as a set of bursts (jobs). Each job has an execution time (burst time) and can be either CPU-bound or IO-bound.

The following criteria can be used to evaluate the performance of a scheduler:
- CPU utilization: Keep the CPU as busy as possible
- Energy usage: Mobile and cloud computing
- Turnaround time: Total time taken to execute a particular job, from submission to completion
- Waiting time: Time spent waiting in the ready queue before execution (excluding execution time)
- Response time: Time from the job submission to when it starts execution