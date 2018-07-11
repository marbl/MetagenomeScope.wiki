## Background

As mentioned in MetagenomeScope's README, you can host the viewer interface and some .db files on a
server. This will allow users to visualize these graphs (on the client side)
simply by accessing your server through a web browser.

In order to make a collection of .db files selectable via the "Demo .db"
dialog in the viewer interface, you would need to modify the actual markup in
`viewer/index.html` to include radio buttons in the demo dialog for selecting
these exact files. Fortunately, we've created a script to do this for you!

This repository contains a script included with the viewer interface
(`viewer/populate_demo.py`) that, when run, will create a version of the viewer
interface with a customized demo dialog based on a directory of .db files
created by MetagenomeScope's preprocessing script.

## Options

As with the preprocessing script, you can pass the `-h` option to `viewer/populate_demo.py` to show a help message describing each option available in the script.

(more documentation to come here)
