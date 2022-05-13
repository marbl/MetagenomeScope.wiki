This page describes the various libraries and programs used in (and used by) MetagenomeScope's code.

## Preprocessing Script

* [Graphviz](http://www.graphviz.org/) and [PyGraphviz](http://pygraphviz.github.io/)
* [NumPy](http://www.numpy.org/)
* [NetworkX](https://networkx.org/)
* [Click](https://click.palletsprojects.com/en/7.x/)
* [GfaPy](https://github.com/ggonnella/gfapy)
* [pyfastg](https://github.com/fedarko/pyfastg)
* [Jinja](https://jinja.palletsprojects.com/en/2.11.x/)
* [futurize](https://python-future.org/futurize.html)
  * Was used as a starting point when converting code from Python 2 to Python 3.
* [pytest](https://docs.pytest.org/en/latest/), [pytest-cov](https://pytest-cov.readthedocs.io/en/latest/)
* [Flake8](http://flake8.pycqa.org/en/latest/), [Black](https://black.readthedocs.io/en/stable/)

## Viewer Interface
* [Cytoscape.js](https://js.cytoscape.org/)
  * Also, the toggling protocol and code used for the control panel of the viewer interface was inspired by a similar mechanism used in [this Cytoscape.js demo](http://js.cytoscape.org/demos/2ebdc40f1c2540de6cf0/) (code repository [here](https://github.com/cytoscape/cytoscape.js/tree/master/documentation/demos/colajs-graph)).
  * For collapsing/uncollapsing patterns, the ["cytoscape-expand-collapse" extension](http://ivis-at-bilkent.github.io/cytoscape.js-expand-collapse/) is used.
* [jQuery](https://jquery.com/)
* [RequireJS](https://requirejs.org/)
* [Underscore.js](https://underscorejs.org/)
* [Bootstrap](http://getbootstrap.com/)
    * The icons used to theme various controls in the viewer application are
      from the [Glyphicon](http://glyphicons.com/) Halflings set,
      included with Bootstrap.
    * The color selection functionality in the viewer interface uses the
      [Bootstrap Colorpicker](https://farbelous.io/bootstrap-colorpicker/v2/) plugin.
    * Also, the markup used for the base of the modal dialogs in the viewer
      interface was adapted from Bootstrap's [documentation on modals](https://getbootstrap.com/docs/3.3/javascript/#modals).
* [Mocha](https://mochajs.org/), [Chai](https://www.chaijs.com/), [mocha-headless-chrome](https://github.com/direct-adv-interfaces/mocha-headless-chrome), [nyc](https://istanbul.js.org/)
* [Prettier](https://prettier.io/), [jshint](https://jshint.com/)

## [Info Site](https://marbl.github.io/MetagenomeScope)

See [the README](https://github.com/marbl/MetagenomeScope/blob/master/docs/README.md) in the `docs/` folder of this repository, where the code for the info site is stored.

## Test Data

See [the README](https://github.com/marbl/MetagenomeScope/blob/master/metagenomescope/tests/README.md) in the `tests/` folder of this repository.

## Miscellaneous

* [Travis-CI](https://travis-ci.org/)
* [Codecov](https://codecov.io/)

## Code Links

There are a couple of locations throughout MetagenomeScope's source code
(in addition to the places mentioned above) where the solution was non-trivially based on an
article or example. These places should be marked in the source code with a comment
including the string `CODELINK:` -- at the very least, they should all contain a URL to their
original source.