---
tags:
  - Pintos
  - Pintos/Virtualization
---
Emulation is the process of mimicking the behaviour of one system or hardware on a different
system, allowing software or applications designed for a specific platform or hardware architecture
to run on a different platform.
Emulation allows guest to run on a different CPU. Because of this, it is necessary to translate all
guest instructions from guest CPU to native CPU, which is a performance challenge.
Examples:
- Playing old Nintendo games
- Running x86 software on an ARM processor using an emulator (such as QEMU), where the emulator mimics the x86 architecture to make the software run on an ARM processor