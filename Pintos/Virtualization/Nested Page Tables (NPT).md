---
tags:
  - Pintos
  - Pintos/Virtualization
---
This method is a hardware-assisted feature available in modern processor and helps improve
efficiency of memory management in virtualization. It eliminates the need for shadow page tables
by allowing the CPU to handle both levels of address translation in hardware.
With nested paging we have two page tables:
- Guest Page Table (controlled by the Guest OS) 
	Maps Guest Virtual Address (GVA) → Guest Physical Address (GPA)
- Host Page Table (managed by the hypervisor) 
	Maps Guest Physical Address (GPA) → Host Physical Address (HPA)
The MMU automatically looks up both the guest’s page table and the hosts. This makes memory
translation much faster and significantly reduces overhead
![[Pasted image 20260323112742.png]]
