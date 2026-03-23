---
tags:
  - Pintos
  - Pintos/Synchronization
---
A programming abstraction consisting of:
- A data structure on which programmer can define operations, which can only be run one at a time
- Condition variables for synchronisation. Programmer uses wait and signal inside the code that applies the operations on the shared data structure
In essence, a monitor guarantees safe access to shared resources and provides a way to wait for
certain conditions to be met without explicitly managing locks and conditions separately.
![[Pasted image 20260320160525.png|400]]
When signalling and waking up a process in the queue there are different alternatives:
- Wake up the process immediately and let it continue
- Let the signalling process continue and wake up the next process in the queue once the signaller suspends. This means that the process being waken up need to check the condition