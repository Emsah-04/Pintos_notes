---
tags:
  - Pintos
  - Pintos/Memory
  - Pintos/Processes
---
Memory compression is a technique used to reduce the amount of [[Physical memory]] (RAM)
consumed by storing data in a compressed form within RAM instead of swapping it out to disk. It
helps improve system performance by reducing the need for slower disk-based [paging](Page.md).
This is possible to do in hardware but mostly done by OS
 ![[Pasted image 20260317131720.png]]
 ![[Pasted image 20260317131736.png]]