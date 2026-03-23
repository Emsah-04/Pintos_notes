---
tags:
  - Pintos
  - Pintos/Virtualization
---
A software-based technique that transforms code meant for direct-hardware access into a version that can be safely executed within the VM. Depending on which mode the VCPU is in:
- User mode: run instructions natively
- Kernel mode: hypervisor examines instructions in advance. Non-special instruction run natively, but special instructions are translated into equivalent instructions
![[Pasted image 20260323112322.png|400]]