# Build Toolchain

* GNU make 3.81
* yasm 1.3.0 (with modifications, see below)
* GNU ld 2.24
* grub-mkrescue 2.02b2
* VMWare Player 7.1.0 build-2496824
* python 2.7.6 (for out-of-band scripts - not part of the build process itself)

The sauce is written in x86_64 assembly in intel syntax with NASM precompiler syntax. Building with NASM has not been tested - only YASM has been used.

At the time of writing, YASM (version 1.3.0) has a bug where it will not produce sign extended 32-bit relocations (type R_X86_64_32S in objdump output and YASM source), only non-sign extended relocations (type R_X86_64_32). YASM needs to be compiled with a kludge to get around this and build the VOS binary.

The problem can be worked around by modifying (in the YASM source package) modules/objfmts/elf/elf-x86-amd64.c to always return R_X86_64_32S type relocations instead of R_X86_64_32. This is on line 185 in the 1.3.0 source package. If it's not there, then "grep -n -r R_X86_64_32 ." at the command line in the YASM source root directory should find it for you, wherever it is. If that grep command returns any instances of R_X86_64_32S anywhere other than header files in newer versions of YASM, then the bug has probably been fixed. In that case, don't modify the code or else it will be wrong. In fact, it's still wrong in version 1.3.0 after the mod, because then it never produces the R_X86_64_32 relocation. We just don't care about that for VOS.

If you don't want to install your new, differently-broken version of YASM, you'll need to modify the "AS = yasm" line of VOS's makefile to point to your new YASM build.

# Building From Sauce

Once YASM is ready to go, typing

`make`

from the command line in the root directory will build the binary,

`make clean`

will delete the binary and all object files, and

`make install`

will generate a bootable cd image with the contents of the media/cd/iso/ directory. It will output media/cd/vos_boot_cd.iso.  It has currently only been tested with VMWare Player 7.

GRUB at the time of writing (2.02b2) likes to choke on 64-bit elf files. It's entirely possible, and in fact likely, that it's my fault for doing something wrong. That being said, I haven't been able to get it to load, and the multiboot standard hasn't been updated to the amd64 arch anyway, so the final output binary is in elf32-i386 format. The 64-bit code is still linked-in just fine, but good luck debugging without a proper symbol table.