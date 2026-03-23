---
tags:
  - Pintos
  - Pintos/Synchronization
---
The ABA problem occurs in lock-free algorithms using Compare-And-Swap (CAS) when a shared
variable is changed from A → B → A before another thread verifies it. Since CAS only checks if the
value is still A, it cannot detect that B happened in between.
Example of lock-free stack:
![[Pasted image 20260320161513.png]]