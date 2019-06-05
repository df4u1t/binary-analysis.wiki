# **Assembly Syntax:**
There are 2 popular syntax formats used to represent x86 machine code: _Intel syntax_ and _AT&T syntax_.  
Moving a constant into the edi register looks like this:
`mov    edi, 0x6`  
# **Anatomy of a binary:**
Modern computers perform computation using binary numerical system, which expresses all numbers as strings of ones and zeros. This machine code is called _binary code._ Every program is made up of binary code (machine instructions) and data (variables, constants, etc.)
# **C Compilation Process:**
Binaries are produced through _compilation_, which is the process of translating source code into machine code. Compiling C involves four phases. These phases are _preprocessing_, _compilation_, _assembly_, and _linking_.
## **Preprocessing:**
Starts with a number of source files that you want to compile. C source files contain macros (denoted by `#define`) and `#include` directives. You use `#include` directives to include _header files_ (using the _.h_ extension) which source file depends on. Preprocessing expands these directives in the source file so what's left is pure C code. To stop compilation at the preprocessing phase use `gcc -E -P example.c`.
## **Compilation:**
Compilation phase takes preprocessed code and translates it into assembly language. The compilation phase produces assembly language because of the variety of other programming languages available. To stop compilation at the compilation phase use `gcc -S -nasm=intel example.c` then cat the outfile `cat outfile.s`
## **Assembly:**
In this phase you finally get to generate real machine code. The input of the assembly phase is the assembly language files generated from the compilation phase and outputs a set of _object files_, also known as _modules_.  Object file contain machine instructions that are executable by the processor. Typically, each source file corresponds with one assembly file, and each assembly file corresponds to one object file. To generate an object file use `gcc -c example.c`. To confirm your object file is in fact an object file look at the output from the file command. Relocatable file don't rely on being placed in any particular memory address; rather, they can be moved around at will without this breaking any assumptions in the code. When you see _relocatable_ in the `file` output, you know you're dealing with an object file and not an executable.
## **Linking:**
The final phase of the compilation process. This phase links together all the object files into a single binary executable. In modern systems, the linking phase uses _link-time optimization (LTO)_ to provide additional optimization. The _linker_ or _link editor_ performs the linking phase and is usually separate from the compiler. Before the linking phase, the addresses at which the referenced code and data will be placed ar not yet known. Therefore, the object files only contain _relocation symbols_ that specify how functions and variables should be resolved.