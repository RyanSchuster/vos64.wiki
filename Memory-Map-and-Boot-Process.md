# Memory Map

(TODO: autogenerate)

# Boot Process

1. GRUB loads the kernel binary and jumps to the beginning of the strapon code in 32-bit mode.
1. Extra Bootloader (strapon) Process
  1. The strapon sets up a temporary stack and saves off some multiboot stuff.
  1. The strapon sets up amd64 paging structures to identity map the strapon memory and map the kernel memory to upper memory.
  1. The strapon enters 64-bit long mode using its temporary paging tables and a temporary GDT.
  1. The strapon restores the important multiboot stuff, clears out all the general-purpose registers, and jumps to the kernel entry point in upper memory.
1. Kernel Initialization Process
  1. Kernel sets up temporary stack