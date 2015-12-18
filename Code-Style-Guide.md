# General Rules

* Tabs are the one true way.  Anyone who uses spaces to indent their code is Literally Hitler, and death is too good for them.

# Macro Rules

* %define-d macros are generally all uppercase, with the possible exceptions of:
  * Macros that have an N (in the "for some value N" sense) at the end (or similar), e.g. `REG_n` meaning some register "N."
  * Macros that expand to code and are expected to look like assembly instructions when used.  (Still on the fence about this one, the uppercase would make it obvious that it's not *actually* an instruction, which could be useful.)
* Use underscores to separate words in a macro, since camel case is out due to the allcapsness, and it's not easy to read words bunched together.
* Prefix with something related to the module name to prevent name collisions and make it easier to understand what that macro is used for

# INC Module Files

* Module auto-documentation comment block goes at the beginning of the file
* Two blank lines, followed by guard %ifndef and %define to prevent the file from being included multiple times
* Two blank lines, followed by guard %ifndef to prevent [extern]s from being included in the module asm file
* Two blank lines, followed by function auto-documentation comment blocks, each with an [extern] directly below
* Two blank lines between function declarations and guard %endif
* Two blank lines before more things happen
* Two blank lines between each thing that happens
* Two blank lines before guard %endif at the end of the file

## Example Inc File:

	;------------------------------------------------------------------------------
	; module: <ModuleName>
	;
	; brief: Modules are similar to functions
	;
	; detail:
	; But they only have two sections, brief and detail.
	;
	; Module documentation blocks go at the top of module inc files.
	; /
	;------------------------------------------------------------------------------


	%ifndef __<MODNAME>_INC__
	%define __<MODNAME>_INC__


	%ifndef MOD_<MODNAME>


	;------------------------------------------------------------------------------
	; function: <FuncName>
	;
	; brief: Brief, one-line description of the function
	;
	; pass:
	; regA	-> description of input, "->" means "points to"
	; regB	= description of input, "=" means value is contained in the register
	; /
	;
	; return:
	; regC	= description of output
	; regD	-> same rules as input
	; /
	;
	; sideeffects:
	; /
	;
	; detail:
	; Multiple line description of the function.
	;
	; This is dropped directly into the markdown wiki, so use a blank line to start
	; a new paragraph.
	;
	; Block comments (pass, return, sideeffects, and detail) are terminated by a
	; line containing only a "/".
	;
	; Put function documentation above the label in the asm file for internal
	; functions.
	; /
	;------------------------------------------------------------------------------
	[extern FuncName]	; (Put function docs above the `extern` in module inc files)


	%endif ;MOD_<MODNAME>


	; %defines and strucs go here


	%endif ;__<MODNAME>_INC__

# ASM Module Files

* The first line defines a macro indicating that this is module code so the module inc file won't define externs when %included.
* The second line is a comment to indicate the module for the comment documentation scanner.
* Two blank lines between that and the %include of the module's inc file.  Then one blank line before the other includes, with blank lines between groups of %includes however you feel best organizes them.
* Three blank lines before `[section .text]`, the .text section is first, followed by .data and .bss.
* Label rules
  * Label names are `UpperCamelCase`.
  * Labels are prefixed with the name of their module.
  * Local labels (within a function) begin with a "." and are in `.lowerCamelCase`.
* Assembly code rules
  * All instructions are intended with a single, 8-character width tab.
  * Instructions and registers are lower case.
  * Put two blank lines between functions for visual separation.
  * Put three blank lines between the last line of one section and the `[section]` declaration of the next
  * Individual blank lines wherever you feel they improve readability within a function.
* Comment rules
  * Comments have a space between the semicolon and comment text.
  * Code comments are indented with the code, comments not describing code are not indented.
  * calls: comment used to explicitly mark a dependency for the dependency scanner when a function is called some way other than the call instruction

## Example Asm File

	%define MOD_<MODNAME>
	; module: ModName
	
	
	%include "<modname.inc>"
	
	%include "<...>"
	<...>
	
	
	
	[section .text]
	
	
	FuncName:
		; Code comment
		mov	a, b
		mov	c, d
	
		; Code comment
	.localLabel:
		call	Foo
		jmp	.localLabel
	
		; If code uses another function by register or with a jmp instruction,
		; mark it explicitly with a calls: comment for the dependency scanner

		; calls: Foo
		mov	ebx, Foo
		call	ebx

		; calls: Bar
		jmp	Bar
		ret
	
	<...>
