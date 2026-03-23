---
tags:
  - Pintos/Memory
  - Pintos
---
The MMU is the hardware device that menages the mapping of [[Logical memory]] memory to [[Physical memory]]. 
The [User program](User.md) can only use the logical memory and never gets direct access to the physical memory address.
![[Pasted image 20260317125807.png|400]]

The “chunks” of memory that can be given different locations by the MMU can be:
- Process level
- [[Segmentation]]
- [[Page]]
The MMU also provides protection mechanisms to prevent processes from interfering with each
other. This is by the MMU reading the active [[Page table]]. It also distinguishes between [[User]] mode and [[Kernel]] mode memory.
- If a process tries to access privileged memory, the CPU generates a segmentation fault
- If a process tries to execute data from a non-executable page, the MMU triggers a [[Page Fault]] (done using the protection bits in the page table)

![[Pasted image 20260320141022.png|400]]