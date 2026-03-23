---
tags:
  - Pintos
  - Pintos/Processes
---
An interrupt is a signal sent to the processor by hardware or software to temporarily halt its current
execution and redirect its attention to a different task. After handling the interrupt, the [[Process]]
resumes its previous task.
1. When a hardware device or software sends an interrupt signal to the CPU, the processor's current task is paused
2. The processor saves its state (like program counter and registers) and jumps to a predefined Interrupt Service Routine (ISR) or Interrupt Handler. This runs in kernel mode
3. The ISR is a special function that handles the interrupt
4. After the interrupt is handled, the processor restores the saved state and continues executing the original task from where it left off
![[Pasted image 20260320123228.png|300]]

There are multiple typs of interrupts, one of them is software interrupts that are sometimes called a trap.
A trap is a software-generated interrupt caused either by an error or a user
request. Examples: Division by zero, or a [[System call]]
