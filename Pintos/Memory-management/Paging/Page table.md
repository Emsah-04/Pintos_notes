---
tags:
  - Pintos
  - Pintos/Memory
  - Pintos/Memory/Paging
---
Page table is a table that is used to exchange the Page number part of a page for the right frame in the physical memory.
There are a few indifferent ways to implement a page table:
- Hierarchical Paging: “page the page table”
	- ![[Pasted image 20260318125102.png|200]]
- Hashed Page Tables
	- ![[Pasted image 20260318125132.png|300]]
- Inverted Page Tables
	- ![[Pasted image 20260318125157.png|300]]


### Implementation of the Page Table
- Page table is kept in main memory
- Page-table base register (PTBR) points to the page table
- Page-table length register (PRLR) indicates size of the page table
- Every data/instruction access requires n+1 memory accesses (for n-level paging).
	- One for the page table and one for the data/instruction.
- Solve the (n+1)-memory-access problem
	- by using a special fast-lookup cache (in hardware): [[Translation look-aside buffer (TLB)]]
		- Implements an associative memory

#### Effective Access Time
- Memory cycle time: $t$
- Time for associative lookup: $\epsilon$
- TLB hit ratio: $\alpha$
	- percentage of times that a page number is found in TLB
- Effective Access Time (EAT):
	- $EAT = (t + \epsilon) \alpha + (2t + \epsilon)(1 - \alpha) = 2t + \epsilon - \alpha t$
Example: For $t =100 ns, \epsilon = 20 ns, \alpha = 0.8: EAT = 140 ns$
