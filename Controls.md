## Drawing

The buttons here can be used to select and draw a [weakly connected component](http://mathworld.wolfram.com/WeaklyConnectedComponent.html) in the graph.

Components are ordered by the number of nodes they contain: so component 1 will contain the most nodes, followed by component 2, and so on.

The two "draw" buttons draw the component in either "standard" or "decomposition" mode. Additionally, the decomposition mode has two possible variations: implicit and explicit decomposition.
See the [Viewer Interface Overview](https://github.com/marbl/MetagenomeScope/wiki/Viewer-Interface-Overview#getting-started) page for a description of what these modes mean.

## Selected Elements

As you select elements (nodes, edges, node groups/clusters) in the graph, they'll show up here. You can click each of these sections' headers to toggle a table showing all selected elements of a given type, as well as these elements' various properties.

_Note_ that, for LastGraph files, statistics are generated from the DNA sequences provided in the file. Since these sequences are at an offset (see Velvet's PDF manual [here](https://www.ebi.ac.uk/~zerbino/velvet/Manual.pdf) and Bandage's wiki [here](https://github.com/rrwick/Bandage/wiki/Assembler-differences#velvet) for more details), this may cause things like the GC content to be slightly off.

_Also note_ that the formula used for calculating depth in LastGraph files is `$O_COV_SHORT1 / $COV_SHORT1` -- the `$COV_SHORT2` and `$O_COV_SHORT2` values are not taken into account by MetagenomeScope (mostly because I don't know how you'd go about using them). (These values' names are based on the [Velvet manual](https://www.ebi.ac.uk/~zerbino/velvet/Manual.pdf).)

## Searching
_Not supported in the decomposition modes._

You can search for nodes (using either ID or label) using this field.

## Collapsing and Uncollapsing Node Groups

### Individual Node Groups

You can collapse or uncollapse individual node groups in the graph by right-clicking on them (using a device that supports mouse controls). On mobile devices, you can collapse/uncollapse individual node groups by tapping on them with two fingers.

### All Node Groups
_Not supported in the decomposition modes._

The `Collapse all Node Groups` button can be used to collapse or uncollapse all node groups in the currently drawn connected component. Its label and function (collapse all vs. uncollapse all) changes as you collapse or uncollapse node groups in the connected component.

## Straighten non-collapsed edges

The `Straighten non-collapsed edges` button changes the styling on all edges (outside of collapsed structural patterns) in the graph to simple straight lines (with the exception of certain uncommon types of edges, e.g. [loops](https://en.wikipedia.org/wiki/Loop_(graph_theory))).

This can be useful for reducing edge occlusion, in uncommon cases where edges with different thicknesses are laid out in a way that covers other edges. See [#127](https://github.com/marbl/MetagenomeScope/issues/127) for an example of this -- ideally this wouldn't be a problem at all, but for the time being checking ambiguous regions with straightening is a defense against this.

*Note* that this functionality is under development, and might not function perfectly (e.g. leaving some edges un-straightened) for certain cases.

## Filter edges by weight
_Not supported in the decomposition modes._

This button opens a dialog with three elements: 1) a histogram of edge weights in the currently drawn component, 2) an option to change the suggested bin count on the histogram, and 3) a control to hide all edges in the component below a certain weight.

This functionality is only supported for graphs where edge weights are present. So .db files produced from GFA or FASTG files, where edge weights aren't provided by default, won't have access to this functionality. (If your GFA/FASTG files contain edge weights as an optional property and you'd like MetagenomeScope to support this, [let us know](https://github.com/marbl/MetagenomeScope/wiki/Contact)!)

*Note* that this functionality is under development, and might not function perfectly (e.g. not hiding certain edges) for certain cases.

## Node Colorization

The various radio buttons here can be used to select a property to be used for node colorization in the currently drawn connected component. The color gradient used for colorization is defined in the [color settings](https://github.com/marbl/MetagenomeScope/wiki/Viewer-Interface-Settings#color-settings).

*Note* that—at least right now—some of these properties aren't fully supported by the viewer interface, and even some supported properties aren't available for certain types of graphs (e.g. GML files don't support GC content colorization due to sequence information not being included in those files by default). This situation will hopefully change in the future.

## Viewing Scaffolds
_Not supported in the decomposition modes._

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
_Not supported in the decomposition modes._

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

These controls can be used to download a screenshot of what's currently displayed on the screen in the graph.

## Test Layouts
_Not supported in the decomposition modes._

This field can be used to apply various layout algorithms supported by Cytoscape.js to the currently drawn component. [Here's](http://js.cytoscape.org/#layouts) a list of the default layouts.

This is an experimental feature—we recommend sticking with the default layouts for most cases.