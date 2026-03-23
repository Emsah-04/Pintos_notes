---
tags:
  - Pintos
  - Pintos/Virtualization
---
Technique used by type-2 hypervisors or systems that rely on software emulation. When a guest OS need to execute privileged instructions, it is not safe to let the guest run in kernel mode. Instead, when attempting to run the privileged instruction in user mode, an error occurs that generates a trap which the hypervisor catches and reads. Control has been passed, and the hypervisor can emulate the action instead.
![[Pasted image 20260323111940.png|300]]
One problem with this is that it requires constant interception and emulation, with slows performance. Furthermore, CPU architectures are often not so clean. Not every privileged instruction generates a trap. For example, some instructions fail silently or behave differently when executed in user mode, for example POPF. These cases are solved with [[Binary translation]].