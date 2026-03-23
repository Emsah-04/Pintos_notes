---
tags:
  - Pintos
  - Pintos/Processes
---
- Two modes:
	- Shared variables
	- Message passing
![[Pasted image 20260320102924.png|300]]

## Message passing model
- Resembles a distributed system
- Benefits
	- Clean separation of data
	- Easy to distribute across multiple computers
	- Low risk of data corruption
- Drawbacks
	- Distributed algorithms are difficult to construct
	- Might result in bad performance