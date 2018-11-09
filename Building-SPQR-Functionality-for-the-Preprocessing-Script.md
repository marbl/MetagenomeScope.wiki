These instructions are for installing the SPQR script (located in this repository as `graph_collator/spqr.cpp`) included with MetagenomeScope.

When the `-spqr` flag is passed to the preprocessing script, the SPQR script is used to generate SPQR tree information. However, since it's written in C++, you will need to compile it to get it to work on your particular system (the binary contained in MetagenomeScope's repository was compiled on a 64-bit Linux system, so it won't work on others). **If you don't want to use the `-spqr` option now, you don't need to follow this page's instructions.** (And if you decide not to follow these instructions right now, you can always change your mind and build this functionality later.)

Hopefully these instructions should be sufficient for getting everything up
and working, but if you run into any problems please feel free to [contact us](https://github.com/marbl/MetagenomeScope/wiki/Contact) with any questions.

## Prerequisites

You should have all of the [`-spqr` requirements](https://github.com/marbl/MetagenomeScope/wiki/System-Requirements#-spqr-requirements) installed before beginning this process.

## Compiling the SPQR Script

The version of the SPQR script binary provided with MetagenomeScope (located
in `graph_collator/spqr`) was compiled for 64-bit Linux systems. It should work
for those, but for other operating systems you will need to compile the script
to run on your particular system.

MetagenomeScope provides a base [`Makefile`](https://github.com/marbl/MetagenomeScope/blob/master/Makefile) for compiling the SPQR script (it's located in the root directory of the repository), but you'll need to change at least a few variables in it depending on your system.

Compiling the script involves three primary steps:

1. Modify the `OGDF_INCL` variable in `Makefile` to point to your include/ 
   directory of OGDF.

2. Modify the `OGDF_LINK` variable in `Makefile` to point to your _release/
   directory of OGDF.

3. Run `make` to compile the SPQR script.
    * On Linux and Mac systems, this should be doable by just running `make` in the root directory of MetagenomeScope, assuming the aforementioned changes have been made.
    * On Windows systems, something like CMake or Cygwin may be needed to run `make`. (I don't have enough experience with Windows to say, sorry; I'll try to test this out on a Windows system eventually.)
    * You may also need to modify the `COMPILER` and `CFLAGS` variables in `Makefile` if you're using a different C++ compiler than g++.