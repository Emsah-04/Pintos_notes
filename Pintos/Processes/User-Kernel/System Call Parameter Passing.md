---
tags:
  - Pintos
  - Pintos/Processes
---
- Three general methods used to pass parameters to syscalls:
	- Parameters in registers
	- Parameters in a block in memory, and address to block in a register
		- This approach taken by Linux
	- Parameters pushed onto the stack