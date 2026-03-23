---
tags:
  - Pintos/Synchronization
  - Pintos
---
Allows thread to wait for certain conditions to be true or to signal other threads when those
conditions are met. Have two operations:
- wait: suspend the calling process
- signal/notify: if there are suspended processes on this variable, wake one up
When a suspended thread wakes up, the lock will be acquired again to check the condition.

![[Pasted image 20260320160356.png]]