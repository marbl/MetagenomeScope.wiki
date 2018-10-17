You can use these controls to load a .db file created by MetagenomeScope's preprocessing script into the viewer interface.

## `Demo .db file`: Load hosted files

This button can be used to load files stored on the server where the viewer interface is being hosted. This button will only work when the viewer interface is hosted on a server somehow: so, for example, if you download the viewer interface code and open it up locally in a browser, loading .db files using this button won't work (because demoed files are loaded using [XMLHttpRequests](https://en.wikipedia.org/wiki/XMLHttpRequest), which are generally restricted from performing cross-origin requests due to security reasons).

See [here](https://github.com/marbl/MetagenomeScope/wiki/Customizing-Your-Own-Demo) for a description of how to create a version of the viewer interface's HTML file with a custom set of .db files to be demoed.

## `Upload .db file`: Choose local files

This button opens a file selection dialog which you can use to upload a .db file to be visualized in the viewer interface.

## `Assembly info`: Display file information

This button opens a dialog showing some basic information about the assembly graph file. Once you draw a connected component, this dialog will show some extra information about the number of nodes and edges in the currently drawn component.