---
tags:
  - Pintos
  - Pintos/Processes
  - Pintos/Memory
---
#### Memory types
A typical [[Process]] uses different types of [[Logical memory]] during execution, mainly divided into three sections:
- Heap
	The heap is used for dynamically allocated memory (e.g. memory allocated using malloc). Is typically slower than the stack because of the manual allocation and deallocation.
- Stack
	The stack is used for function calls, local variables, and control flow. It follows a Last-In-First-Out (LIFO) structure.
- Static memory / Data memory
	This section stores global variables, static variables, and constants. Is allocated at compile time.

![[Pasted image 20260320122930.png|400]]
