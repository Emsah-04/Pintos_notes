---
tags:
  - Pintos
  - Pintos/Design
---
The [[operating system]] is divided into several layers (levels, rings), each built on top of lower layers.
Functions in layer i call only function/services in layers <= i. For strict layering, only i or i -1 is
allowed.
![[Pasted image 20260323113456.png|200]]
Problems:
- Cyclic dependencies between different OS components
- Less efficient: Long call chains (e.g. IO) down to system calls, possibly with parameter copying/modification at several layers
One solution to this problem is to have few layers.