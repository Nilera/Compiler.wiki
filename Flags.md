# Flags
Source file:
* Compiler.py

## Help (-h)
To get usage instructions, try typing

`python3 Compiler.py -h`

## Format (-f \<format\>)
To compile a program, you issue a command of the form

`python3 Compiler.py -f <format> <filename>`

Where _format_ is one the following values:
* [elf32](https://github.com/Nilera/Compiler/wiki/Linux-32-bit) (default value)
* [elf64](https://github.com/Nilera/Compiler/wiki/Linux-64-bit)
* [win32](https://github.com/Nilera/Compiler/wiki/Windows-32-bit)

## Output file (-o \<filename>\)
To specify output file, for example:

`python3 Compiler.py -o output.out my_program`

## Optimization (-O \<level\>)
To optimize use flag `-O` with one of level:
* 0 (default value) to disable optimization
* 1 to use [constant folding and constant propagation](https://github.com/Nilera/Compiler/wiki/Optimization#optimization-of-1st-level)

For example:

`python3 Compiler.py -O 1 my_program`