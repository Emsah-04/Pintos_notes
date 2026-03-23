---
tags:
  - Pintos
  - Pintos/Memory
  - Pintos/Memory/Paging
---
[[Page]] replacement is used when there are no free frames in the [[Physical memory]], otherwise we use [[Demand Paging]]
Page replacement happens when a requested page is not in memory (page fault) and there is no free frame that can be used to satisfy the allocation. Then need to replace an existing page which is done by finding some page in memory, but not really in use, and swap it out. Write-back is only necessary if victim page was modified, which reduces overhead of page transfers.
The modify (dirty) bit is used to achieves this.
![[Pasted image 20260320143449.png|300]]
Thera are different algorithms to achieve this:
- FIFO (First-In-First-Out)
	Victim is the “oldest page”. Suffers from [[Belady’s Anomaly]].
- Belady’s Algorithm
	An optimal algorithm. Replace page that will not be used for the longest period of time. How do you know this?
- Lest Recently Used (LRU)
	Replace the page that has not been used for the longest period of time.
- Secound chans
	A modified form of the FIFO page replacement algorithm, known as the Second-chance page replacement algorithm, fares relatively better than FIFO at little cost for the improvement. It works by looking at the front of the queue as FIFO does, but instead of immediately paging out that page, it checks to see if its referenced bit is set.

There are two different policies / strategies:
- Local replacement
	A process can only replace its own pages when a page fault occurs. Prevents a single process from starving others of memory. A process with insufficient allocated frames may experience thrashing, reducing overall system efficiency
- Priority replacement
	System allows higher-priority processes to take frames from lower-priority processes. Ensure performance for high-priority tasks. Can starve lower-priority tasks.