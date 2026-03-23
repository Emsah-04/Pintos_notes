---
tags:
  - Pintos
  - Pintos/Synchronization
---
Banker’s algorithm is a [[Deadlock]] avoidance algorithm. It assumes that you have multiple instances
of each resource.
1. The system has a fixed number of resources
	1. a. The current number of available resources are stored in Available
2. Track each process
	1. Max (maximum need)
	2. Allocated
	3. Need = Maximum need – Allocated
3. Check before granting requests
	1. If the request is within limits, assume it’s granted temporarily and check if the system remains in a safe state
4. Grant or deny
	1. If safe -> Grant
	2. If unsafe -> Make the process wait

A system is in a safe state if there exists a safe sequence of all processes. If a system in in an unsafe
state, there is possibility of deadlock. Deadlocks are avoided by ensuring that a system will never
enter an unsafe state.
Weaknesses:
- Assumes fixed number of resources
- Assumes fixed number of processes
- Assumes that processes state maximum need in advance