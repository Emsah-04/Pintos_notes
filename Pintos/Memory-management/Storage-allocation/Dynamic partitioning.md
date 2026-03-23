---
tags:
  - Pintos/Memory
  - Pintos
---
There are two types of [[Fragmentation]] that can happen. 
To minimise this we can implement a few different solutions:
- [[First-fit]]
- [[Best-fit]]
- [[Worst-fit]]'

 When we don't have space for a process we can [[Compression]] the allocated processes to remove as much external fragmentation as we can. 

The last thing to do if the process don't fit we can swop the loaded processes in to [[Physical memory]].