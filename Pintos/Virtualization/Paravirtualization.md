---
tags:
  - Pintos
  - Pintos/Virtualization
---
Is a type of virtualization where the guest operating system is aware that it is running in a
virtualized environment and cooperates with the hypervisor to improve performance.
The Guest OS is modified to communicate directly with the hypervisor, reducing the overhead of
emulating hardware. This leads to better performance but requires the guest operating system to
make modifications. This is less needed nowadays as hardware support for VMs grow.
![[Pasted image 20260323112950.png|400]]