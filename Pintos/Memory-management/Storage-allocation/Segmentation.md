---
tags:
  - Pintos
  - Pintos/Memory
---
- Memory-management scheme that supports a user view of memory
- A program is a collection of segments.
- A segment is a logical unit such as:
	- main program, procedure, function, method,
	- object, local variables, global variables,'
	- common block, stack,
	- symbol table, arrays
- Idea: allocate memory according to such segments

### Pros and cons of segmentation
- More fine grained than process-level memory management
- Minimal internal fragmentation
- External fragmentation
- Allocation potentially difficult


Segmentation and paging can be combined. This is done by organizing each segment as a set of
pages. The segment table entries refer to a page table for each segment.
![[Pasted image 20260320141837.png|400]]