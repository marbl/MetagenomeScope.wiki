**NOTE: This page isn't finished yet, sorry. Please check back soon -- in the meantime, feel free to [contact us](https://github.com/marbl/MetagenomeScope/wiki/Contact) with any questions about MetagenomeScope.**

## Selecting a File

The `Demo .db` and `Choose .db file` buttons can be used to load graphs (represented as .db files) in the viewer interface.

### Demoing a File

The `Demo .db` button can be used to load files stored on the server where the viewer interface is being hosted. This button will only work when the viewer interface is hosted on a server somehow: so, for example, if you download the viewer interface code and open it up locally in a browser, loading .db files using this button won't work (because demoed files are loaded using [XMLHttpRequests](https://en.wikipedia.org/wiki/XMLHttpRequest)).

## Drawing

The buttons here can be used to select and draw a [weakly connected component](http://mathworld.wolfram.com/WeaklyConnectedComponent.html) in the graph.

Components are ordered by the number of nodes they contain: so component 1 will contain the most nodes, followed by component 2, and so on.

## Selected Elements

As you select elements (nodes, edges, node groups/clusters) in the graph, they'll show up here. You can click each of these sections' headers to toggle a table showing all selected elements of a given type.

## Searching

You can search for nodes (using either ID or label) using this field.

## Display Options

### Collapse all/Uncollapse all

### Reduce all edges to straight lines

### Filter edges by weight

## Node Colorization

## Edge Scaling

If the input assembly graph file has edge frequencies given (either as `bsize`
in GML files or as a multiplicity attribute in LastGraph files), then edges
in every connected component will be relatively scaled by their frequency.
That is, edges with relatively
higher frequency values than other edges in their connected component of the
graph will be made thicker than other edges in the viewer interface, and
edges with relatively low frequency values will be made thinner.

To account for "outlier" edges (which might be far more frequent or far less
frequent than other edges in a connected component, and therefore skew the
relative scaling process), we use
[Tukey fences](http://sphweb.bumc.bu.edu/otlt/mph-modules/bs/bs704_summarizingdata/bs704_summarizingdata7.html#headingtaglink_3)
to detect high and low outlier edge frequencies for each connected component.
High outlier edges are given the maximum edge thickness and colored red,
and low outlier edges are given the minimum edge thickness and colored blue.
(These color assignments can be modified in the color settings, though.)
The remaining non-outlier edges in a connected component are scaled relatively,
without taking detected outlier edges' frequencies into account.

## Viewing Scaffolds

You can use the `View Scaffolds` section of the control panel to visualize
scaffolds described within an
[AGP file](https://www.ncbi.nlm.nih.gov/assembly/agp/AGP_Specification/).
Clicking on a scaffold in this panel will select all the nodes contained within
it.

It's assumed that AGP files loaded for assemblies that were originally in the
GML format (i.e. MetaCarvel output) use node labels for the `component_id`
fields.
It's also assumed that AGP files loaded for other types of assemblies use
node IDs for the `component_id` fields.

In either case, the ID of a node group in standard mode can additionally be
used as a `component_id` in AGP files to refer to that node group as a part of
a scaffold.

## Manual Assembly Finishing

The buttons in the `Assembly Finishing` section of the control panel can be
used to select paths of contigs in the graph and export the resulting node
labels (if exporting an AGP file and the current .db file originated from
GML input) or IDs (if not exporting an AGP file, or if the current .db file
originated from other input filetypes).

Click `Start` to begin the finishing process, and then select any contig in the graph to begin finishing from that contig.

The finishing tools automatically progress along unambiguous connections in the graph. This minimizes the amount of clicking involved in selecting a path for finishing.

Once you're done with finishing, you can click `End` to stop. The finishing process will also end by default if you reach a dead end in the path.

By default, the finishing tools will pan the viewport to the tentative nodes to be added to the path. This behavior can be disabled in the [animation settings](https://github.com/marbl/MetagenomeScope/wiki/Viewer-Interface-Settings#animation-settings).

Paths can be exported as either a comma-separated
([CSV](https://en.wikipedia.org/wiki/Comma-separated_values)) list of node IDs,
or as a scaffold in the
[AGP](https://www.ncbi.nlm.nih.gov/assembly/agp/AGP_Specification/)
file format.

## Export Graph View

## Test Layouts