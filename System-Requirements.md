If you just want to generate layouts for the "standard mode" of MetagenomeScope (i.e. without using the `-spqr` option), you'll just need the [General Requirements](#general-requirements) listed below.

However, if you want to generate layouts for the SPQR "decomposition mode" of MetagenomeScope (i.e. using the `-spqr` command-line option), there are some extra system requirements you'll have to follow in order for the preprocessing script to work properly. In this case, you'll need **both** the [General Requirements](#general-requirements) and [`-spqr` Requirements](#-spqr-requirements) listed below.

## General Requirements

* [Python 2.7](https://www.python.org/)
  * Installed by default with many systems. Installation instructions for Python (as well as instructions for checking
   to see if you already have Python installed) are located [here](https://wiki.python.org/moin/BeginnersGuide/Download).
  * Other versions of Python 2.x should be ok, but Python 2.7 is recommended.
* [NumPy](http://www.numpy.org/)
  * Installation instructions are located [here](https://www.scipy.org/scipylib/download.html).
* [Graphviz](http://graphviz.org/), with the `dot` layout program installed
  * Using a version of at least `2.41.20170712.0019` is recommended (see
    [this issue](https://github.com/fedarko/MetagenomeScope/issues/235)
    for details), but not required.
  * Download links and installation instructions are located [here](http://www.graphviz.org/download/).
    * As this mentions, older versions of Graphviz are available through many package management systems. This can make installing Graphviz a bit easier, if you don't want to bother with building anything from source.
* [PyGraphviz](https://pygraphviz.github.io/)
  * Installation instructions are located [here](https://pypi.python.org/pypi/pygraphviz).
  * Depending on your system, it may be easiest to install PyGraphviz through [pip](https://pypi.python.org/pypi/pip) or another Python package manager.
  * From personal experience, I found that installing `pkg-config` before installing PyGraphviz helped resolve issues I had with importing it. If you're having trouble getting PyGraphviz installed, looking over the comments in [this issue](https://github.com/pygraphviz/pygraphviz/issues/54) in the PyGraphviz repository might be helpful.

### Fast Installation

(Note that we recommend using a version of Graphviz of at least `2.41.20170712.0019`; if your version is earlier, then some of the edge routings may look a bit off. However, everything else should be ok.)

This assumes you have [pip](https://pypi.python.org/pypi/pip) and Python 2.7 installed.

For Debian/Ubuntu Linux:

```bash
sudo apt-get install graphviz
pip install pygraphviz numpy
```

## `-spqr` Requirements

* The `sfdp` layout program contained in Graphviz
  * `sfdp` should usually be installed by default with Graphviz, fortunately.
* The GTS library (`libgts-dev` on Debian/Ubuntu systems)
  * The triangulation functionality provided by GTS is used by `sfdp` when generating layouts in the SPQR mode, in order to smooth things out.
  * If you don't want to install GTS, you can pass the `-nt` flag to the preprocessing script to disable triangle smoothing in the SPQR mode. (This might make certain layouts in the SPQR mode appear more cluttered, though.)
* [OGDF](http://www.ogdf.net/doku.php)
  * OGDF is linked with the "SPQR script" (`graph_collator/spqr.cpp`) that is used by the preprocessing script to generate SPQR tree information.
  * Installation instructions are located [here](https://github.com/ogdf/ogdf/blob/master/doc/build.md).

If you're not using a 64-bit Linux system, you're going to need to compile your own binary of the SPQR script using the `Makefile` included in the root of MetagenomeScope. See [this wiki page](https://github.com/marbl/MetagenomeScope/wiki/Building-SPQR-Functionality-for-the-Preprocessing-Script/) for information on how to do that.