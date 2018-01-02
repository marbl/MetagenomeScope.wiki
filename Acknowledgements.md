* The preprocessing script (in `collate.py`) uses
  [Graphviz](http://www.graphviz.org/)' `dot` and `sfdp` layout programs
  via [PyGraphviz](http://pygraphviz.github.io/).
* The preprocessing script (in `collate.py`) also uses
  [NumPy](http://www.numpy.org/) to calculate percentiles during edge thickness
  scaling.
* The preprocessing script (in `spqr.cpp`) uses
  [OGDF](http://www.ogdf.net/doku.php) to construct SPQR trees.
  * `spqr.cpp` also uses [cmdline.h](https://github.com/tanakh/cmdline) to
    parse command-line arguments.
* Both the preprocessing script and the viewer interface use
  [sqlite3](https://sqlite.org/).
  In particular, the preprocessing script uses the built-in
  [Python sqlite3 module](https://github.com/ghaering/pysqlite)
  while the viewer interface uses [sql.js](https://github.com/kripken/sql.js/).
* The viewer interface uses [Cytoscape.js](https://js.cytoscape.org/) to render
  graphs on the client side.
    * Also, the toggling protocol used for the control panel of the
      viewer interface was inspired by a similar mechanism used in
      [this Cytoscape.js
      demo](http://js.cytoscape.org/demos/2ebdc40f1c2540de6cf0/).
* The viewer interface uses [jQuery](https://jquery.com/) and
  [Bootstrap](http://getbootstrap.com/) for various stylistic and functional
  purposes in the application.
    * The icons used to theme various controls in the viewer application are
      from the [Glyphicon](http://glyphicons.com/) Halflings set,
      included with Bootstrap.
    * The color selection functionality in the viewer interface uses the
      [Bootstrap Colorpicker](https://farbelous.github.io/bootstrap-colorpicker/) plugin.