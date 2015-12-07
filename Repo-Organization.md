# Repositiory Folder/File Organization

* [src](#src)
* [inc](#inc)
  * [defs](#defs)
* [doc](#doc)
* [obj](#obj)
* [bin](#bin)
* [media](#media)
* [LICENSE.txt](#LICENSE.txt)
* [link.ld](#link.ld)
* [Makefile](#Makefile)

#### src

This directory contains *.asm assembly source files

See also:
* (TODO: Link to source tree page)
* (TODO: Link to *.asm code style guide)

#### inc

This directory contains *.h assembly header files.  The directory structure mirrors that of the src directory, with one xxx.h header file for each xxx.asm source file that makes up a module.  Source files that do not make up a module (e.g. entry.asm) do not have corresponding xxx.h files.  Some xxx.h files don't specify module interfaces (and so don't have corresponding xxx.asm files), see the next section on [inc/defs](#defs).

See also:
* (TODO: Link to source tree page)
* (TODO: Link to *.h code style page)

#### defs

This directory contains *.h assembly header files that contain lists of definitions rather than module interfaces.

See also:
* (TODO: Link to source tree page)
* (TODO: Link to *.h code style page)

#### doc

This directory contains documentation and source scanning scripts.

#### obj

This directory contains *.o intermediate object files.

#### bin

This directory contains the final binary build product, kernel.bin

#### media

This directory contains stuff for making bootable media, as well as the final bootable media images

#### LICENSE.txt
#### link.ld
#### Makefile