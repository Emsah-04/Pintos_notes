---
tags:
  - Pintos
  - Pintos/Design
---
A minimalistic [[operating system]] kernel that provides only the essential core functionalities, such as [[process]] management, [memory management](Memory%20management%20unit%20(MMU).md), and [[inter-process communication (IPC)]]. Other
services, such as device drivers, [[file system]] and networking are implemented in user space.
![[Pasted image 20260323113623.png|500]]
Pros:
- Easier to extend: Easier to modify since new services can be added without modifying the core kernel
- Portable: Easier to port to new architecture
- More stable and secure: Less code is running in kernel mode and if a service crashes, the rest of the OS continues running
Cons:
 - Performance overhead of IPC communication and user-space to kernel space communication
- More complicated synchronization