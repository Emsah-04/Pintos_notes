---
tags:
  - Pintos/Memory/Paging
  - Pintos/Memory
  - Pintos
---
Working set is a concept which defines the amount of memory that a process requires in a given
time interval. The working set model is based on the concept of locality, which refers to the tendency of a process to access a specific subset of [pages](Page.md) repeatedly within a short period. It comes in two main forms:
- Temporal locality: If a page is accessed now, it is likely to be accessed again soon
	Example: Loop variables and recently used instructions
- Spatial locality: If a page is accessed, nearby pages are likely to be accessed soon.
	Example: Arrays, functions, and sequential memory accesses.
The Working Set (WSSᵢ) represents a process's current locality, the set of pages it needs to execute
efficiently.
- If Δ (working-set window) is chosen correctly:
	- It matches the locality size, ensuring necessary pages remain in memory.
- If Δ is too small:
	- It fails to capture the entire locality, causing frequent page faults.
- If Δ is too large:
	- It includes multiple localities, wasting memory.
[[Thrashing]] occurs when the system cannot hold all active localities in RAM.