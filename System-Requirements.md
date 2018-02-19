As of January 11, 2018, there are two versions of the script: one which generates SPQR trees for biconnected components of assembly graphs to be used in the "SPQR Decomposition Mode" of MetagenomeScope, and one which does not. Both versions produce output that works with MetagenomeScope's "standard mode," but the SPQR version of the script has a few more requirements due to its use of a C++ script for generating SPQR trees.

## General Requirements

* [Python 2.7](https://www.python.org/)
  * Installed by default with many systems. Installation instructions for Python (as well as instructions for checking
   to see if you already have Python installed) are located [here](https://wiki.python.org/moin/BeginnersGuide/Download).
* [NumPy](http://www.numpy.org/)
  * Installation instructions are located [here](https://www.scipy.org/scipylib/download.html).
* [Graphviz](http://graphviz.org/), with the `dot` layout program installed
  * Using a version after `2.41.20170712.0019` is recommended (see
    [this issue](https://github.com/fedarko/MetagenomeScope/issues/235)
    for details).
  * Download links and installation instructions are located [here](http://www.graphviz.org/download/).
* [PyGraphviz](https://pygraphviz.github.io/)
  * Installation instructions are located [here](https://pypi.python.org/pypi/pygraphviz).
  * Depending on your system, it may be easiest to install PyGraphviz through [pip](https://pypi.python.org/pypi/pip) or another Python package manager.
  * From personal experience, I found that installing `pkg-config` before installing PyGraphviz helped resolve issues I had with importing it. If you're having trouble getting PyGraphviz installed, looking over the comments in [this issue](https://github.com/pygraphviz/pygraphviz/issues/54) in the PyGraphviz repository might be helpful.

## Requirements specific to the SPQR version (`graph_collator/collate.py`)

* The `sfdp` layout program contained in Graphviz
  * `sfdp` should usually be installed by default with Graphviz, fortunately.
* The GTS library (`libgts-dev` on Debian/Ubuntu systems)
  * The triangulation functionality provided by GTS is used by `sfdp` when generating layouts in the SPQR mode, in order to smooth things out.
  * If you don't want to install GTS, you can use the `-nt` argument to disable triangle smoothing in the SPQR mode. (This might make certain layouts in the SPQR mode appear more cluttered, though.)
* [OGDF](http://www.ogdf.net/doku.php)
  * If you're using a non-64-bit Linux system, you're going to need to compile your own binary of the SPQR script. See the [installation page](https://github.com/marbl/MetagenomeScope/wiki/Installing-the-Preprocessing-Script/) of this wiki for information on downloading and building OGDF to do that.