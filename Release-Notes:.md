
Unix SPITBOL 15.01 (Jan 2015)

This version adds support 
for [x86-64](http://en.wikipedia.org/wiki/x86-64), so that both 32-bit and 64-bit versions of Spitbol are now available.

Downloads in the traditional form are no longer directly supported, since both "Google Code" and "Github" no longer provide downloads built by the project.

Spitbol is now available only from its home: [github.com/hardbol/spitbol](http://github.com/hardbol/spitbol)

To use git to work with the project files, use:

$ git clone http://github.com/hardbol/spitbol

If you just want to use the system, then select "Download ZIP" from the project home page, and extract the files from that.

The binaries for 32-bit and 64-bit versions can be found in ./bin/spitbol.m32 and ./bin/spitbol.m64, respectively.

This 64-bit version is built by default, as 32-bit processors are no longer widely used.

Three tools are needed to build Spitbol:

* A C compiler
* A C runtime library
* An assembler



Previous versions used _gcc_ and _glibc_ for the compiler and runtime support, and the [nasm assembler](http://www.nasm.us).

This version uses [tcc](http://bellard.org/tcc) for the compiler, [musl](http://musl-libc.org) for the runtime support, and continues the use of nasm.

The make file  makefile now uses tcc and musl to build (only) the 64-bit version. To build the 32-bit
version and/or to use gcc, use makefile.gcc.

This version rescinds the support for Unicode added in version 13.05. (This caused enough problems that it was deemed best to abandon this experiment.)

Known problems:


The SAVE function doesn't work. (This loss of function occurred  whilst adding 64-bit support).
Note that SAVE mode was mainly of interest back in the day when Spitbol was proprietary, 
so that one could distribute a program written in Spitbol without having to disclose the source.
