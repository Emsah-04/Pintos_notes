---
tags:
  - Pintos
  - Pintos/Design
---
A monolithic kernel is an operating system (OS) architecture where the entire OS, including core
services like memory management, process scheduling, file systems, and device drivers, runs in
kernel mode. This means all essential OS functions are tightly integrated into a single, large kernel.
Pros:
- Fast: Since all services run in kernel mode, they communicate using direct function calls instead of message passing (as in microkernels)
Cons:
- Difficult to modify: Since everything is tightly coupled, modifying or adding features requires recompiling the entire kernel
- Less isolation: If a kernel component crashes, it can bring down the entire OS. Makes monolithic kernels less stable
![[Pasted image 20260323113346.png|500]]