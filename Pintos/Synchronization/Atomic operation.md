---
tags:
  - Pintos/Synchronization
  - Pintos
---
An atomic operation is an operation that will always be execute without any other process being
able to read or change state that is read or changed during the operation.
- For primitive datatypes atomic access if often supported by hardware
- For composite datatypes atomic access needs to be implemented in software