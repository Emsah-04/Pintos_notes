---
tags:
  - Pintos
  - Pintos/Memory
  - Pintos/Memory/Paging
---
Demand paging is used when the [[Logical memory]] is bigger then the [[Physical memory]] and the physical memory is not full, otherwise we use [[Page replacement]]. 
![[Pasted image 20260318132641.png|300]]
- Bring a page into memory only when it is needed
	- Less I/O needed
	- Less memory needed
	- Faster response
	- More users
- Page is needed if referenced (load/store, data/instructions)
	- invalid reference => abort
	- not-in-memory => bring to memory

Rather than swapping entire processes (cf. swapping), we page their pages from/to disk only when first referenced.