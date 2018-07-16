These instructions are for installing the SPQR script (located in this repository as `graph_collator/spqr.cpp`) included with MetagenomeScope. When the `-spqr` flag is passed to the preprocessing script, the SPQR script is used to generate SPQR tree information. **If you don't want to use the `-spqr` option now, you don't need to follow this page's instructions.** (Amd if you decide not to follow these instructions right now, you can always change your mind and build this functionality later.)

Hopefully these instructions should be sufficient for getting everything up
and working, but if you run into any problems please feel free to [contact us](https://github.com/marbl/MetagenomeScope/wiki/Contact) with any questions.

## Compiling the SPQR Script

The version of the SPQR script binary provided with MetagenomeScope (located
in `graph_collator/spqr`) was compiled for 64-bit Linux systems. It should work
for those, but for other operating systems you will need to compile the script
to run on your particular system.

MetagenomeScope provides a base [`Makefile`](https://github.com/marbl/MetagenomeScope/blob/master/Makefile) for compiling the SPQR script (it's located in the root directory of the repository), but you'll need to change at least a few variables in it depending on your system.

Compiling the script involves four primary steps:

1. Download and install OGDF on your system.
    * Instructions for doing this are located [here](https://github.com/ogdf/ogdf/blob/master/doc/build.md).

2. Modify the `OGDF_INCL` variable in `Makefile` to point to your include/ 
   directory of OGDF.

3. Modify the `OGDF_LINK` variable in `Makefile` to point to your _release/
   directory of OGDF.

4. Run `make` to compile the SPQR script.
    * On Linux and Mac systems, this should be doable by just running `make` in the root directory of MetagenomeScope, assuming the aforementioned changes have been made.
    * On Windows systems, something like CMake or Cygwin may be needed to run `make`. (I don't have enough experience with Windows to say, sorry; I'll try to test this out on a Windows system eventually.)
    * You may also need to modify the `COMPILER` and `CFLAGS` variables in `Makefile` if you're using a different C++ compiler than g++.
