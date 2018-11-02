You can follow these instructions to get the preprocessing script up and running on your machine. (If you just want to try out the visualization side of the tool without installing anything just yet, you can access a demo of MetagenomeScope's viewer interface at [mgsc.umiacs.io](http://mgsc.umiacs.io/).)

1. **Clone this repository** to your machine:

    - *Option 1:* If you have [`git`](https://git-scm.com/) installed on your machine:
        1. Open a terminal window.
        2. Run `git clone https://github.com/marbl/MetagenomeScope.git`
    - *Option 2:* If you don't have `git` installed:
        1. Download a .zip archive for the repository's source code from this link.
        2. Extract the contents of this .zip archive to somewhere on your machine.

   After you've completed this step, all of the files in this repository will be downloaded to your machine. This means that the preprocessing script will be located in the `graph_collator` directory of this repository. Similarly, the "viewer interface" will be located in the `viewer` directory of this repository.

2. **Install required dependencies**:

    In order to get MetagenomeScope's preprocessing script running on your system, you will likely need to install a few other software dependencies (depending on what software is already installed on your system). See the [System Requirements](https://github.com/marbl/MetagenomeScope/wiki/System-Requirements) page for an up-to-date list of all dependencies and instructions for installing them.

    Note that some of these dependencies are *optional* -- they're only required if you want to create SPQR tree decompositions of your graphs using the `-spqr` option for the preprocessing script. You can always skip these optional steps for now and come back to them later, if you want. If you want to go ahead and set up SPQR tree functionality, see [this page](https://github.com/marbl/MetagenomeScope/wiki/Building-SPQR-Functionality-for-the-Preprocessing-Script) after you've installed the optional SPQR dependencies.

3. **Verify** that the dependencies were correctly installed:

    To make sure that the preprocessing script's dependencies were correctly installed on your system, navigate to the root directory of the repository in the terminal and run `make test`. This shouldn't show any errors along the way.

    If any errors do get thrown, then a dependency was likely not installed on your machine correctly. Double-check that each of the main dependencies in [System Requirements](https://github.com/marbl/MetagenomeScope/wiki/System-Requirements) has been installed properly. If you run into problems with this, feel free to [contact us](https://github.com/marbl/MetagenomeScope/wiki/Contact) and we'll try to help out.

4. **Start using** the preprocessing script:

    If you've gotten to this point, great! The preprocessing script has been installed on your machine. You can start generating visualizations of your own sequence assembly graphs using the preprocessing script.

    There are a lot of options available for the preprocessing script, which are detailed [here](https://github.com/marbl/MetagenomeScope/wiki/Preprocessing-Script-Options). However, the only required options are `-i` (to specify an input assembly graph file) and `-o` (to specify an output .db file prefix).