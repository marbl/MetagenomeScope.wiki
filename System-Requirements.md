As of January 11, 2018, there are two versions of the script: one which generates SPQR trees for biconnected components of assembly graphs to be used in the "SPQR Decomposition Mode" of MetagenomeScope, and one which does not. Both versions produce output that works with MetagenomeScope's "standard mode," but the SPQR version of the script has a few more requirements due to its use of OGDF

## General Requirements

* [Python 2.7](https://www.python.org/)
  * Installed by default with many systems. Installation instructions for Python (as well as instructions for checking
   to see if you already have Python installed) are located [here](https://wiki.python.org/moin/BeginnersGuide/Download).
* [NumPy](http://www.numpy.org/)
  * Installation instructions are located [here](https://www.scipy.org/scipylib/download.html).
* [Graphviz](http://graphviz.org/), with the `dot` and (for the SPQR mode) `sfdp` layout programs installed
  * Using a version after `2.41.20170712.0019` is recommended (see
    [this issue](https://github.com/fedarko/MetagenomeScope/issues/235)
    for details).
  * Download links and installation instructions are located [here](http://www.graphviz.org/download/).
* [PyGraphviz](https://pygraphviz.github.io/)
  * Installation instructions are located [here](https://pypi.python.org/pypi/pygraphviz).
  * Depending on your system, it may be easiest to install PyGraphviz through [pip](https://pypi.python.org/pypi/pip) or another Python package manager.

## Requirements specific to the SPQR version (`graph_collator/collate.py`)

* [OGDF](http://www.ogdf.net/doku.php)
  * Linux/Mac OS installation instructions are located [here](http://www.ogdf.net/doku.php/tech:installgcc).
  * Windows (with Visual Studio) installation instructions are located [here](http://www.ogdf.net/doku.php/tech:installvcc).