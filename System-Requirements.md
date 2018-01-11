As of January 11, 2018, there are two versions of the script: one which generates SPQR trees for biconnected components of assembly graphs to be used in the "SPQR Decomposition Mode" of MetagenomeScope, and one which does not. Both versions produce output that works with MetagenomeScope's "standard mode," but the SPQR version of the script has a few more requirements due to its use of OGDF

## General Requirements

* [Python 2.7](https://www.python.org/)
* [NumPy](http://www.numpy.org/)
* [Graphviz](http://graphviz.org/), with the `dot` and `sfdp` layout programs installed
  * Using a version after `2.41.20170712.0019` is recommended (see
    [this issue](https://github.com/fedarko/MetagenomeScope/issues/235)
    for details).
* [PyGraphviz](https://pygraphviz.github.io/)

## Requirements specific to the SPQR version (`graph_collator/collate.py`)

* 64-bit Linux system (in order to run the C++ binary contained in
  `graph_collator/spqr`) -- however, I'm working on getting a makefile set up
  to make this platform-independent eventually (see
  [#55](https://github.com/marbl/MetagenomeScope/issues/55))
* [OGDF](http://www.ogdf.net/doku.php)