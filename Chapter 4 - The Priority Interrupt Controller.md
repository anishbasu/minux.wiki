# Interrupts and The Priority Interrupt Controller

The Intel 8529 PIC is the most widely used Priority Interrupt Controller today. But what is it, and why should I even care about it? The answer is, the PIC chip enables the most fundamental aspects of any kernel - multitasking, inputs, power/shutdown functions, and all.

The PIC chip is a companion chip to the Intel x86 based processors which would enable external devices to "interrupt" the CPU for various reasons. An alternate solution to interrupts is polling for the inputs ourselves in the kernel, but this method makes it more complicated for the kernel to be always polling while also maintaining the running of applications in the userspace.

## 