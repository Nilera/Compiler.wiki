# Windows 32-bit (tested on Windows 10)

`python3 Compiler.py -f win32 -o <output file>`

Unfortunately generated `*.asm` file only (no `*.exe`), so to run resulted `*.asm` file use combination of MS VS2010 and yasm1.2.0 (http://yasm.tortall.net/Download.html)

To build asm file for Windows 32-bit you need to install the follow:
* `python3`
* `antlr4`
* `yasm`
* `VC`