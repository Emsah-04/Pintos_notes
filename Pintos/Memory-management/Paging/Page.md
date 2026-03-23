---
tags:
  - Pintos
  - Pintos/Memory
  - Pintos/Memory/Paging
---
A page is a pre determined size, and a process den takes upp as many pages as it needs.
#### Pros & cons
- Physical address space of a process can be noncontiguous
- Process is allocated physical memory whenever the latter is available – no external fragmentation
- Internal fragmentation

When a process need to access memory it will send:
- Page number (p) – index into a page table that contains the base address of each page in physical memory
- Page offset (d) – combined with base address to define the physical memory address that is sent to the memory unit
The page number then gets translated to a frame through the [[Page table]], and the frame and the page offset can then together be used to find the physical address.

Segmentation and paging can be combined. This is done by organizing each segment as a set of
pages. The segment table entries refer to a page table for each segment.
![[Pasted image 20260320141837.png|400]]