---
tags:
  - Pintos
  - Pintos/Processes/Scheduling
  - Pintos/Processes/Scheduling/Algorithms
  - Pintos/Processes
---
When scheduling jobs on multiprocessor systems, scheduling becomes more complex.
- Common queue: All processors share the same ready queue of jobs
- Local queue: Each processor has its own queue of jobs
When using processor-local queues, load balancing is done using task migration. This can be done
in two ways:
- Push migration: If a processor is overloaded, the scheduler pushes tasks to a less-loaded processor
- Pull migration: Idle processors pull work from overloaded processors
![[Pasted image 20260320133958.png|600]]
Frequently communicating threads / processes should be scheduled simultaneously on different CPUs to avoid idle times.
See [[Affinity-based scheduling]]
See [[Co-scheduling]]
See [[Energy-aware scheduling]]