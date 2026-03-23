---
tags:
  - Pintos
  - Pintos/Virtualization
---
Modern CPUs come with hardware-assisted virtualization. These hardware features reduce the
burden of the hypervisor and provide additional support for key operations. Improves performance.
For example:
- Intel’s VT-x instructions and AMD-V instructions.
	- Removes the need for binary translation
	- Defines more CPU modes
	- In guest mode, guest OS thinks it is running natively
- [[Nested Page Tables (NPT)]]
