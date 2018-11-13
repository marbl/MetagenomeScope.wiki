You can follow these instructions to get the preprocessing script up and running on your machine. (If you just want to try out the visualization side of the tool without installing anything just yet, you can access a demo of MetagenomeScope's viewer interface at [mgsc.umiacs.io](http://mgsc.umiacs.io/).)

**Note that these instructions are mostly intended for use for a terminal on a Linux or macOS system.** If you're using Windows, a few things will be slightly different -- plans for a Windows version of this page are in development, sorry. ([Let us know](https://github.com/marbl/MetagenomeScope/wiki/Contact) if you have any questions about installing this on Windows in the meantime.)

## If you're in a hurry

### Clone Repository and Install [General Requirements](https://github.com/marbl/MetagenomeScope/wiki/System-Requirements#general-requirements)
These commands assume you have [git](https://git-scm.com/) and [conda](https://conda.io/docs/) installed on your system.

```bash
git clone https://github.com/marbl/MetagenomeScope.git
conda create -n mgsc python=2.7 numpy graphviz=2.38.0 pygraphviz
```

### Example Usage: How to generate a .db file

Here's an example of generating a .db file that can be visualized in the [MetagenomeScope viewer interface](https://mgsc.umiacs.io/). This assumes you're still in the same location as you were in the previous step.

```bash
source activate mgsc
cd MetagenomeScope
python2.7 graph_collator/collate.py -i [input assembly graph location] -o [output file prefix]
```

### _Optional:_ Install OGDF and Build SPQR Script

This assumes you're still in the `MetagenomeScope` directory. Also note that this doesn't take care of installing GTS or `sfdp`, so you'll need to make sure these are installed before building the SPQR script.

```bash
wget -O ogdf.zip http://amber-v7.cs.tu-dortmund.de/lib/exe/fetch.php/tech:ogdf.v2015.05.zip
unzip ogdf.zip
cd OGDF
bash makeMakefile.sh
# you can use the -j option here to parallelize this, if your system supports it
make
cd ..
# Build SPQR script
make spqr IDIR=OGDF/include/ RDIR=OGDF/_release/
```

## More detailed explanation of the above

### 1. Clone this repository to your machine

- *Option 1:* If you have [`git`](https://git-scm.com/) installed on your machine:
    1. Open a terminal window.
    2. Run `git clone https://github.com/marbl/MetagenomeScope.git`
- *Option 2:* If you don't have `git` installed:
    1. Download a .zip archive for the repository's source code from [this link](https://github.com/marbl/MetagenomeScope/archive/master.zip).
    2. Extract the contents of this .zip archive to somewhere on your machine.

After you've completed this step, all of the files in this repository will be downloaded to your machine. This means that the preprocessing script will be located in the `graph_collator` directory of this repository. Similarly, the "viewer interface" will be located in the `viewer` directory of this repository.

### 2. Install [General Requirements](https://github.com/marbl/MetagenomeScope/wiki/System-Requirements#general-requirements)

In order to get MetagenomeScope's preprocessing script running on your system, you will likely need to install a few other software dependencies (depending on what software is already installed on your system). See the [System Requirements](https://github.com/marbl/MetagenomeScope/wiki/System-Requirements) page for an up-to-date list of all dependencies. If this is your first time using MetagenomeScope, just sticking to the "General Requirements" should be enough.

Although you have many options for installing these dependencies (e.g. using `pip`, or through building things from source), it's probably easiest to install all of the general requirements through [conda](https://conda.io/docs/). Once you've installed conda on your system, the following command will create a conda environment called `mgsc` that contains all of the general requirements:

```bash
conda create -n mgsc python=2.7 numpy graphviz=2.38.0 pygraphviz
```

### _Optional:_ Install OGDF and Build SPQR Script

If you want to generate and visualize SPQR tree decompositions of the biconnected components within your assembly graphs (via the `-spqr` option of MetagenomeScope's preprocessing script), there are a few extra requirements you'll need to install. This section details installing OGDF and then building the SPQR script; **note that this section currently doesn't focus on the other [`-spqr` Requirements](https://github.com/marbl/MetagenomeScope/wiki/System-Requirements#-spqr-requirements)**, which you should also install before running `-spqr` (that being said, you don't need to install those just to build the SPQR script).

Also, it's worth noting that the version of the SPQR script contained in MetagenomeScope's `graph_collator/` directory was compiled for a 64-bit Linux system. So, for other operating systems, you'll probably need to build this script yourself (which we show how to do in this section).

First, let's download OGDF. These commands will download OGDF to a directory (named `OGDF`) inside your current working directory, so make sure to navigate to where you want this directory to be installed before running these commands (although if you want you can move the `OGDF` directory using `mv` afterward, so it's not a huge deal).
 
```bash
wget -O ogdf.zip http://amber-v7.cs.tu-dortmund.de/lib/exe/fetch.php/tech:ogdf.v2015.05.zip
unzip ogdf.zip
```

Here we download the most recent (as of writing) stable release of OGDF. (Note that the installation methods have changed somewhat for later versions of OGDF, so using the v2015.05 release ("Baobab") is currently recommended.)

Next, let's build OGDF so that we can link it with the SPQR script. This might take a while, depending on your system.

```bash
cd OGDF
bash makeMakefile.sh
# you can use the -j option here to parallelize this, if your system supports it
make
```

Now we've built OGDF, and we're ready to build the SPQR script. Navigate to the `MetagenomeScope` directory (it should be located wherever you cloned the MetagenomeScope repository to in step 1), then run the following command to build the SPQR script (changing the directories in the brackets accordingly, based on wherever you installed OGDF to above):

```
make spqr IDIR=[OGDF/include/] RDIR=[OGDF/_release/]
```

If that all went successfully, congrats! You can now use the `-spqr` option in MetagenomeScope's preprocessing script (assuming the other [`-spqr` requirements](https://github.com/marbl/MetagenomeScope/wiki/System-Requirements#-spqr-requirements) have been properly installed).

If building the SPQR script in that last command failed: you may need to modify the `COMPILER` and `CFLAGS` variables in `Makefile` if you need to use a different C++ compiler than `g++`. For reference, I ran into some trouble with this when compiling the script on macOS 10.13 (I kept getting an error for "undefined symbols for architecture x86_64"). Per a few Stack Overflow answers (notably [1](https://stackoverflow.com/a/7533380), [2](https://stackoverflow.com/a/19535525)) I ended up installing the `gcc49` package via [Homebrew](https://brew.sh/) and using `g++-4.9` instead of g++, which solved the problem.

### _Optional:_ Verify that the requirements were correctly installed

To make sure that the preprocessing script's dependencies were correctly installed on your system, you can run MetagenomeScope's tests using the following commands:

```bash
# Depending on your system and shell, you may have to use different syntax
# for activating the environment (e.g. "conda activate mgsc" or "activate mgsc").
source activate mgsc
conda install pytest
make generaltest
# Optional -- will fail if the -spqr Requirements haven't been installed
make spqrtest
```

(For reference, you can also run `make test` to run both the general and SPQR tests.)

If any errors do get thrown, then a dependency was likely not installed on your machine correctly. Double-check that each of the general requirements (and `-spqr` requirements, if the SPQR tests are failing for you) in [System Requirements](https://github.com/marbl/MetagenomeScope/wiki/System-Requirements) has been installed properly. If you run into problems with this, feel free to [contact us](https://github.com/marbl/MetagenomeScope/wiki/Contact) and we'll try to help out.

### That's it!

MetagenomeScope's preprocessing script has now been installed on your machine. You can start using it to generate visualizations of your own sequence assembly graphs, by running the following command from within your `MetagenomeScope` directory (assuming you've first activated the `mgsc` environment):

```bash
python2.7 graph_collator/collate.py -i [input assembly graph location] -o [output file prefix]
```
(If you want, you can add the `MetagenomeScope/graph_collator` location to your `PATH` variable, which will let you directly run `collate.py` and the other executable files in `graph_collator/` from any directory on your system.)

There are a lot of options available for the preprocessing script, which are detailed [here](https://github.com/marbl/MetagenomeScope/wiki/Preprocessing-Script-Options). However, the only required options are `-i` (to specify an input assembly graph file) and `-o` (to specify an output .db file prefix).