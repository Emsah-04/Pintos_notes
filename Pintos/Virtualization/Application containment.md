---
tags:
  - Pintos
  - Pintos/Virtualization
---
Application containment is a technique used to isolate applications from the underlying system, often to improve security, portability, and efficiency. It is commonly seen in virtualization, emulation, and containerization technologies.
- Virtualization
	App runs inside a Virtual Machine (VM)
- Emulation
	App runs in a fully emulated environment that mimics another system 
- Containerization
	App runs in a container, which includes only the dependencies it needs

Docker is a containerization platform that provides lightweight application containment without
full virtualization. Instead of running a full OS per app, Docker shares the host OS kernel but
isolates apps using namespaces and cgroups. This is something that is support by the OS, the
container gets its own process tree, file system mount point, etc.

![[Pasted image 20260323113144.png|500]]