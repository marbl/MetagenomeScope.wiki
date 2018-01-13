MetagenomeScope's "preprocessing script" is a program that takes as input an assembly graph file and produces a SQLite database file that can be visualized in MetagenomeScope's viewer interface.

The preprocessing script is located in the `graph_collator/` directory of MetagenomeScope. The script can be run with the command `python graph_collator/collate.py`.

## Subpages

* [System Requirements](https://github.com/marbl/MetagenomeScope/wiki/System-Requirements): a list of the various libraries needed to run the preprocessing script
* [Installation](https://github.com/marbl/MetagenomeScope/wiki/Installing-the-Preprocessing-Script): a guide to installing the SPQR version of the script on your system
  * The non-SPQR version of the script is written solely in Python, so assuming the necessary system requirements are present running the script is fairly portable.
  * However, the SPQR version of the preprocessing script uses OGDF (a C++ library) and a C++ script to interface with it. So there are a few extra steps to compiling the C++ script to work on your system, in order to make the SPQR version of the preprocessing script work.
* [Settings](https://github.com/marbl/MetagenomeScope/wiki/Preprocessing-Script-Settings): information about the various options available when running the script