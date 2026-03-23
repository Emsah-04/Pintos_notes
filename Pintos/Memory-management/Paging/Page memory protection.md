---
tags:
  - Pintos
  - Pintos/Memory
  - Pintos/Memory/Paging
---
- Implemented by associating protection bit with each
frame
- valid-invalid bit attached to each entry in the page table:
	- “valid”: the associated page is in the process’ logical address space, and is thus a legal page
	- “invalid”: the page is not in the process’ logical address space
- Allows dynamically sized page tables

