---
tags:
  - Pintos
  - Pintos/Processes
---
There are at least two ways to implement creating new processes.
The one that Linux uses is fork():
- Creates a clone of the parent process by running fork()
- exec() system call used after a fork() to replace the process memory space with a new program
- The parent continues with its function

The other implementation is what we have done in pintos, where we run a sys call to run a function as a child process.


Zombie process: The parent does not call wait()
Orphan process: The parent terminates before the child