These instructions are for installing the SPQR script (located in this repository as `graph_collator/spqr.cpp`) included with MetagenomeScope.

When the `-spqr` flag is passed to the preprocessing script, the SPQR script is used to generate SPQR tree information. However, since it's written in C++, you will need to compile it to get it to work on your particular system (the binary contained in MetagenomeScope's repository was compiled on a 64-bit Linux system, so it won't work on others). **If you don't want to use the `-spqr` option now, you don't need to follow this page's instructions.** And if you decide not to follow these instructions right now, you can always change your mind and install the SPQR script later.

Hopefully these instructions should be sufficient for getting everything up
and working, but if you run into any problems please feel free to [contact us](https://github.com/marbl/MetagenomeScope/wiki/Contact) with any questions.

## Prerequisites

You should have all of the [`-spqr` requirements](https://github.com/marbl/MetagenomeScope/wiki/System-Requirements#-spqr-requirements) installed before beginning this process.

## Compiling the SPQR Script

The version of the SPQR script binary provided with MetagenomeScope (located
in `graph_collator/spqr`) was compiled for 64-bit Linux systems. It should work
for those, but for other operating systems you will need to compile the script
to run on your particular system.

MetagenomeScope provides a base [`Makefile`](https://github.com/marbl/MetagenomeScope/blob/master/Makefile) for compiling the SPQR script (it's located in the root directory of the repository). You can compile the SPQR script using the following command (replacing the values in brackets based on your system's installation of OGDF):

```bash
make IDIR=[include/ directory of OGDF] RDIR=[release/ directory of OGDF]
```

### Caveats
  * On Windows systems, something like CMake or Cygwin may be needed to run `make`. (I don't have enough experience with Windows to say, sorry; I'll try to test this out on a Windows system eventually.)
  * You may also need to modify the `COMPILER` and `CFLAGS` variables in `Makefile` if you need to use a different C++ compiler than g++.
     * For reference, I ran into some trouble with this when compiling the script on macOS 10.13 (I kept getting an error for "undefined symbols for architecture x86_64"). Per a few Stack Overflow answers (notably [1](https://stackoverflow.com/a/7533380), [2](https://stackoverflow.com/a/19535525)) I ended up installing the `gcc49` package via [Homebrew](https://brew.sh/) and using `g++-4.9` instead of g++, which solved the problem.