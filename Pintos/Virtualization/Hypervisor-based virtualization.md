---
tags:
  - Pintos/Virtualization
  - Pintos
---
Hypervisor-based virtualization is a method of virtualization where a hypervisor (also known as a
Virtual Machine Monitor, or VMM) manages virtual machines on a single physical machine.
Thera are different types of hypervisors:
- Type 0
	Hypervisor implemented in firmware or hardware, full separation between guest OSes. This approach offers even better performance and efficiency by minimizing software overhead
- Type 1
	Basic OS that just provides OS switching capabilities. Runs directly on the hardware (no host OS) and is therefore more efficient. For example, Hyper-V
- Type 2
	Virtualization at software level (runs as a process). Runs on top of a host OS. Easier to use but slightly less efficient due to OS overhead. For example, VMWare Workstation, VirtualBox
![[Pasted image 20260323111713.png|500]]

Example:
- VMWare / VirtualBox provides a Virtual Machine Manager (VMM) for guests. It runs as an application installed on the host operating system (type 2). A virtualization layer abstract underlying
- HW, providing guest with its own virtual CPUs, memory, disk drives, network interfaces, etc. Physical disks can be provided to the guests, or virtual physical disks (just files within host file system).