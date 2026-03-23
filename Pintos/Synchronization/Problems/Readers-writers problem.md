---
tags:
  - Pintos
  - Pintos/Synchronization
---
A classic synchronization problem in concurrent programming that deals with shared data access
by multiple threads. It ensures that multiple readers can read simultaneously, but writers get
exclusive access to avoid data corruption.
![[Pasted image 20260320161002.png|300]]
There are three different variants of the problem:
- First reader-write problem
	- Once the reader has access, readers will be prioritized over writers
	- Writers starve
- Second reader-writer problem
	- Once a writer is ready to write, no “newly arrived reader” is allowed to read
	- Readers starve
- Third reader-write problem
	- Implement a service queue
	- Complex
Solution for the first problem:
![[Pasted image 20260320161028.png|400]]