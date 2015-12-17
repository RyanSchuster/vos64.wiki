# Repositiory Folder/File Organization

* [src](#src)
* [inc](#inc)
  * [defs](#defs)
* [scripts](#scripts)
  * [doc](#doc)
    * [vos64.wiki](#vos64.wiki)
* [bin](#bin)
  * [obj](#obj)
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

#### scripts

This directory contains Python scripts for autodocumentation, code review, and whatever else I need.

* (TODO: Link to pages for scanners and suchlike)

#### doc

This directory contains the output of the autodox scripts before it gets prettified and dumped into vos64.wiki/

#### vos64.wiki

This is the git repo for this wiki included as a submodule.  Final output of the autodox scripts gets dumped here.

#### obj

This directory contains *.o intermediate object files.

#### bin

This directory contains the final binary build product, kernel.bin

#### media

This directory contains stuff for making bootable media, as well as the final bootable media images

#### LICENSE.txt

Software license for this project.  I think it's some flavor of the BSD license.  I don't know for sure; I didn't read it either.

#### link.ld

Linker script

* (TODO: link to linkerscript page)

#### Makefile

Makefile

* (TODO: link to makefile page)
