---
tags:
  - Pintos/Processes/Threads
  - Pintos/Processes
  - Pintos
---
## Many-to-One
- Many [[User]]-level threads mapped to single [[Kernel]] thread
- :) Low overhead, very portable
- :( Not scalable to multiprocessors, does not handle blocking calls well
- Example:
	- GNU Portable Threads
![[Pasted image 20260320100843.png|200]]
## One-to-One
- Each [[User]]-level thread maps to one [[Kernel]] thread
- :) more concurrency; scalable to multiprocessors
- :( overhead of creating a kernel thread for each user thread
- Examples
	- Windows
	- Unix
![[Pasted image 20260320101540.png|200]]

## Many-to-Many Model
- Allows many [[User]] level threads to be mapped to many [[Kernel]] threads
- Allows the OS to create a sufficient number of kernel threads
- Abandoned by most OS:s
	- But used by threading libraries
	- Android, Java, ...
![[Pasted image 20260320101653.png|200]]
