---
tags:
  - Pintos
  - Pintos/Virtualization
---
An older virtualization method to improve performance. A shadow page table is hypervisor-
managed page table that translates from Guest Virtual Address (GVA) to Host Physical Address (GPA). When executing guest code, this is the page table that will be used by the MMU. The hypervisor must continuously keep the shadow page table up to sync with the guest’s page table. This is done by using memory protecting the guests table and using traps. While this avoid extra translations and interventions, the updating of the shadow page tables is slow.
![[Pasted image 20260323112605.png|400]]