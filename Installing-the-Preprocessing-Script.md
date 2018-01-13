These instructions are for installing the preprocessing script component
of MetagenomeScope, which can be used to generate .db files that can be
visualized in MetagenomeScope's viewer interface. In particular, these instructions are for installing the "SPQR version" of the script, which (in addition to visualizing the literal assembly graph) also generates SPQR tree decompositions of the assembly graph's biconnected components using the Open Graph Drawing Framework (OGDF). (The non-SPQR version of the script is just Python code, so it should be runnable on any system with Python and the other system requirements installed.)

Hopefully these instructions should be sufficient for getting everything up
and working, but if you run into any problems please feel free to [contact us](https://github.com/marbl/MetagenomeScope/wiki/Contact) with any questions.

## Compiling the SPQR Script

The bulk of MetagenomeScope's preprocessing script's functionality
is contained within its Python code (which is generally easily portable across
different platforms). However, the "SPQR script" in MetagenomeScope (written
in C++) requires compilation, since it uses the Open Graph Drawing Framework
(OGDF) to generate SPQR trees.

The version of the SPQR script binary provided with MetagenomeScope (located
in `graph_collator/spqr`) was compiled for 64-bit Linux systems. It should work
for those, but for other operating systems you will need to compile the script
to run on your particular system.

Compiling the script has four primary steps:

1. Download and install OGDF on your system.
    -Instructions for doing this are located here:
        https://github.com/ogdf/ogdf/blob/master/doc/build.md

2. Modify the `OGDF_INCL` variable in `Makefile` to point to your include/ 
   directory of OGDF.

3. Modify the `OGDF_LINK` variable in `Makefile` to point to your _release/
   directory of OGDF.

4. Run `make` to compile the SPQR script.
  * On Linux and Mac systems, this should be doable by just running `make` in the root directory of MetagenomeScope, assuming the aforementioned changes have been made.
  * On Windows systems, something like CMake or Cygwin may be needed to run `make`. (I don't have enough experience with Windows to say, sorry; I'll try to test this out on a Windows system eventually.)
  * You may also need to modify the `COMPILER` and `CFLAGS` variables in `Makefile` if you're using a different C++ compiler than g++.
