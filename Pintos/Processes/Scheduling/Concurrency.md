---
tags:
  - Pintos
  - Pintos/Processes
  - Pintos/Processes/Scheduling
---
Concurrency refers to the ability of a system to execute multiple tasks or [processes](Process.md) simultaneously or in an overlapping time frame. It does not necessarily mean processes will be running at the same instant.
For example, multitasking on a single-core machine. Parallelism is when tasks literally run at the
same time, e.g. on a multicore processor

- A sequential program has a [[Single thread]] of control.
- A concurrent program has multiple threads of control allowing it perform multiple computations “in parallel” and to control multiple external activities which occur at the same time.

#### Related terms

| Concurrent programs  | Define actions that may be performed<br>simultaneously                        |
| -------------------- | ----------------------------------------------------------------------------- |
| Parallel programs    | A concurrent program that is designed<br>for execution on parallel hardware   |
| Distributed programs | Parallel programs designed to run on<br>network of autonomous processors that |
#### Concurrency on a single core CPU
- Concurrency can be achieved through preemptive multitasking
- Let each program run for a short while and then switch to the next one
- Improvement over the ”multiprogramming” paradigm