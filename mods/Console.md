# Module Console

Console output for out-of-band debugging

## Detail:

This is not meant as a device driver, only as one possible output for the
Debug module.


## Callgraph:

![Callgraph](mods/Console.dot.png)

## Public Functions:

* [ConsoleInit](funcs/ConsoleInit.md) - Sets up the console output
* [ConsolePutChar](funcs/ConsolePutChar.md) - Writes a character, handling special characters
* [ConsoleClrScr](funcs/ConsoleClrScr.md) - Clears console output and resets the cursor

## Modules called by Console


## Modules that call Console

* Debug - Useful routines for debugging

