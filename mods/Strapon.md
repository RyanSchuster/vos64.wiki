# Module Strapon

32-bit to 64-bit bootstrap code

## Detail:

Because the folks who wrote the multiboot standard are WAAAY behind in the
game.

This sets up the state that multiboot compatible bootloaders _should_ set up
for 64-bit images.

FIXME: This makes the assumption that all the multiboot data structures are
in the lower 2MB of ram.


## Callgraph:

![Callgraph](mods/Strapon.dot.png)

## Public Functions:

* [StraponEntry](funcs/StraponEntry.md) - Entry point for the 32-bit to 64-bit stage

## Modules called by Strapon

* [Entry](mods/Entry.md) - 

## Modules that call Strapon


