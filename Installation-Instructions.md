You can follow these instructions to get the preprocessing script up and running on your machine. (If you just want to try out the visualization side of the tool without installing anything just yet, you can access a demo of MetagenomeScope's viewer interface at [mgsc.umiacs.io](http://mgsc.umiacs.io/).)

1. **Clone this repository** to your machine:

    - *Option 1:* If you have [`git`](https://git-scm.com/) installed on your machine:
        1. Open a terminal window.
        2. Run `git clone https://github.com/marbl/MetagenomeScope.git`
    - *Option 2:* If you don't have `git` installed:
        1. Download a .zip archive for the repository's source code from this link.
        2. Extract the contents of this .zip archive to somewhere on your machine.

   After you've completed this step, all of the files in this repository will be downloaded to your machine. This means that the preprocessing script will be located in the `graph_collator` directory of this repository. Similarly, the "viewer interface" will be located in the `viewer` directory of this repository.

## Fast Installation Instructions

(Note that we recommend using a version of graphviz of at least `2.41.20170712.0019`; if your version is earlier, then some of the edge routings may look a bit off. However, everything else should be ok.)

Also, these assume you have [pip](https://pypi.python.org/pypi/pip) and Python 2.7 installed.

For Debian/Ubuntu Linux:
```bash
sudo apt-get install graphviz
pip install pygraphviz numpy
```

## More Detailed Installation Instructions

2. **Install required dependencies**:

    In order to get MetagenomeScope's preprocessing script running on your system, you will likely need to install a few other software dependencies (depending on what software is already installed on your system). See the [System Requirements](https://github.com/marbl/MetagenomeScope/wiki/System-Requirements) page for an up-to-date list of all dependencies and instructions for installing them.

    Almost all of MetagenomeScope's preprocessing script is written in Python, so you shouldn't need to compile anything in order to start using it. Just installing the necessary dependencies (under "General Requirements" on the System Requirements page) should be enough.

    However, if you want to use the preprocessing script to generate SPQR tree decompositions via the `-spqr` option, you will need to follow the instructions in the "`-spqr` Requirements" section of the System Requirements page. Note that this is *optional* -- following these instructions are only required if you want to create SPQR tree decompositions of your graphs.

3. **Verify** that the dependencies were correctly installed:

    To make sure that the preprocessing script's dependencies were correctly installed on your system, navigate to the root directory of the repository in the terminal and run `make test`. This shouldn't show any errors along the way.

    If any errors do get thrown, then a dependency was likely not installed on your machine correctly. Double-check that each of the main dependencies in [System Requirements](https://github.com/marbl/MetagenomeScope/wiki/System-Requirements) has been installed properly. If you run into problems with this, feel free to [contact us](https://github.com/marbl/MetagenomeScope/wiki/Contact) and we'll try to help out.

4. **Start using** the preprocessing script:

    If you've gotten to this point, great! The preprocessing script has been installed on your machine. You can start generating visualizations of your own sequence assembly graphs using the preprocessing script.

    There are a lot of options available for the preprocessing script, which are detailed [here](https://github.com/marbl/MetagenomeScope/wiki/Preprocessing-Script-Options). However, the only required options are `-i` (to specify an input assembly graph file) and `-o` (to specify an output .db file prefix).