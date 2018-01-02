## Preprocessing Script
* 64-bit Linux system (in order to run the C++ binary contained in
  `graph_collator/spqr`) -- however, I'm working on getting a makefile set up
  to make this platform-independent eventually (see
  [#55](https://github.com/marbl/MetagenomeScope/issues/55))
* [Python 2.7](https://www.python.org/)
* [NumPy](http://www.numpy.org/)
* [Graphviz](http://graphviz.org/), with the `dot` and `sfdp` layout programs installed
  * Using a version after `2.41.20170712.0019` is recommended (see
    [this issue](https://github.com/fedarko/MetagenomeScope/issues/235)
    for details).
* [PyGraphviz](https://pygraphviz.github.io/)

## Viewer Interface

* Any modern internet browser (with JavaScript enabled) should be
  fine. At present, Google Chrome and Mozilla Firefox are recommended,
  since I haven't done a lot of testing on other browsers yet.
  (If you run into any problems using the viewer interface on
  your browser of choice, please let me know and I can look
  into it.)