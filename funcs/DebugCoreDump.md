# Function [Debug](mods/Debug.md).DebugCoreDump

Dumps a block of memory to the screen in hex/ascii

## Detail:

output looks like this:

`xxxxxxxxxxxxxxxx yy yy yy (. . .) yy zzz...z`

x - address

y - hex data

z - ascii data

FIXME: will crash if address is bad


## Pass:

|location||description|
|:---|:---:|:---|
|`rdi`|->|memory to dump|
|`rcx`|=|number of 16-byte blocks to dump|

## Return:

None

## Side Effects:

None

## Callgraph:

![Callgraph](funcs/DebugCoreDump.dot.png)

## Functions called by DebugCoreDump

* [DebugNewLine](funcs/DebugNewLine.md) - Puts the cursor on the next line
* [DebugPutChar](funcs/DebugPutChar.md) - Prints a character, handling special characters
* [DebugPutRaw](funcs/DebugPutRaw.md) - Prints a character, not handling special characters
* [DebugPrintHexB](funcs/DebugPrintHexB.md) - Prints a (8-bit) byte in hex
* [DebugPrintHexQ](funcs/DebugPrintHexQ.md) - Prints a (64-bit) qword in hex

## Functions that call DebugCoreDump


