# General Rules

* Tabs are the one true way.  Anyone who uses spaces to indent their code is Literally Hitler, and death is too good for them.

# Macro Rules

* %define-d macros are generally all uppercase, with the possible exceptions of:
  * Macros that have an N (in the "for some value N" sense) at the end (or similar), e.g. `REG_n` meaning some register "N."
  * Macros that expand to code and are expected to look like assembly instructions when used.  (Still on the fence about this one, the uppercase would make it obvious that it's not *actually* an instruction, which could be useful.)
* Use underscores to separate words in a macro, since camel case is out due to the allcapsness, and it's not easy to read words bunched together.
* Prefix with something related to the module name to prevent name collisions and make it easier to understand what that macro is used for

# Auto-Documentation Comments:


# Contents

* [ASM Module Files](#ASM Module Files)
* [INC Module Files](#INC Module Files)
* [INC Non-Module Files](#INC Non-Module Files)
* [Makefile](#Makefile)

# ASM Module Files

# INC Module Files

# INC Non-Module Files

# Makefile