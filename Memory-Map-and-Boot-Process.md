# Memory Map

(TODO: autogenerate?)

|Phys Addr|Output Sections|Source Sections|Description|
|---|---|---|---|
|`0x00000000`|||Basic PC stuff, probably also used by GRUB during boot|
|`0x00100000`|`strapon`|`straponHeaders`|Contains the multiboot header, placed at the beginning of the binary so GRUB can find it|
|||`straponText`|Strapon code, mix of 32- and 64-bit|
|||`straponData`|Initialized data for the strapon|
||`straponBss`|`straponBss`|Contains uninitialized data for the strapon|
|`0x00200000`|`.text`|`.text`|64-bit code for the kernel proper|
||`.data`|`.data`|Initialized data for the kernel proper|
||`.bss`|`.bss`|Uninitialized data for the kernel proper|
||`.reclaim`|`.reclaimText`|Code only used for startup that can be reclaimed as free memory|
|||`.reclaimData`|Initialized data only used for startup that can be reclaimed as free memory|
||`.reclaimBss`|`.reclaimBss`|Uninitialized data only used for startup that can be reclaimed as free memory|

# Boot Process

1. GRUB loads the kernel binary and jumps to the beginning of the strapon code in 32-bit mode.
1. Extra Bootloader (strapon) Process
  1. The strapon sets up a temporary stack and saves off some multiboot stuff.
  1. The strapon sets up amd64 paging structures to identity map the strapon memory and map the kernel memory to upper memory.
  1. The strapon enters 64-bit long mode using its temporary paging tables and a temporary GDT.
  1. The strapon restores the important multiboot stuff, clears out all the general-purpose registers, and jumps to the kernel entry point in upper memory.
1. Kernel Initialization Process
  1. Kernel sets up temporary stack