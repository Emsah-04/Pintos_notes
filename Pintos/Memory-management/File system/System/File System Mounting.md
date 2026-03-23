---
tags:
  - Pintos
  - Pintos/Memory
  - Pintos/Memory/FileSystem
---
- A file system must be mounted before it can be accessed. Mounting combines multiple file systems in one namespace.
- Mounting is the process of making a file system accessible to the operating system by attaching it to a directory (mount point). This allows users and applications to interact with files stored on a separate storage device as if they were part of the main file system.
- An unmounted file system is mounted at a mount point
- The OS links the file system of the device to a directory (e.g., /mnt or /media/usb in Linux, or a drive letter like D:\ in Windows).
