---
tags:
  - Pintos/Processes/Threads
  - Pintos
  - Pintos/Processes
---
One way to address the difficulties and better support the design of multithreaded applications is to transfer the creation and management of threading from application developers to compilers and run-time libraries. This, termed implicit threading, is a popular trend today.

**Implicit threading** is mainly the use of libraries or other language support to hide the management of threads. The most common implicit threading library is OpenMP, in context of C.
- Growing in popularity as numbers of threads increase, program correctness more difficult with explicit threads
- Creation and management of threads done by compilers and run-time libraries rather than programmers
- Examples
	- Thread Pools (Android, Grand Central Dispatch)
	- Fork-Join (cf. MapReduce)
	- OpenMP
	- Execution policies (C++)