BuddySuite requires Python 3.5 or higher to run. The easiest way to get it up and running is to use Anaconda, but you can also just [install it directly](https://www.python.org/downloads/).

## Installing Python3 with Anaconda
Anaconda is a free Python distribution that bundles a package manager and virtual environment platform. Installation is usually straightforward, so begin by following the instructions on the main [Anaconda download page](https://www.continuum.io/downloads) for your specific operating system.

### Getting started with conda
Once installed, you should be able to access the `conda` program from the command line (make sure you restart your terminal). It's often a good idea to set up a virtual environment to prevent dependency conflicts, allowing you to safely experiment with new software without fear of interfering with other key system functionality. While completely optional, if you do decide to create a dedicated environment for BuddySuite you can set it up as follows:

```
$: conda create -n buddy python=3.5
$: source activate buddy
```
To go back to your original environment:

`$: source deactivate`

### Installing BuddySuite
If running a Debian/Ubuntu-based linux distribution, ensure `python-dev` is installed:

`$: sudo apt-get update; sudo apt-get install python-dev`

Assuming you have set up Anaconda, use the program 'pip' to download/install BuddySuite and all its dependencies

`$: pip install buddysuite`

Then run the small buddysuite setup script, which will finish a few final installation steps:

`$: buddysuite -setup

Now the BuddySuite tools should all run from your command line!

```
$: seqbuddy -h
$: alignbuddy -h
$: phylobuddy -h
$: databasebuddy -h
$: buddysuite -h
```

## Dependencies
Some of the BuddySuite modules rely on optional third-party packages and tools to unlock all of their functionality: 

####SeqBuddy
Certain BLAST binaries (makeblastdb, blastcmd, blastp, and blastn) from the [NCBI C++ tool kit](http://www.ncbi.nlm.nih.gov/IEB/ToolBox/CPP_DOC/) are required for several tools in SeqBuddy. Download the binaries, make sure they are called makeblastdb, blastcmd, blastp, and blastn (or have aliases) and put them [somewhere in your PATH](https://quickleft.com/blog/command-line-tutorials-path/).

####AlignBuddy
AlignBuddy wraps the following third party alignment programs: 

- [PAGAN](http://wasabiapp.org/software/pagan/)
- [PRANK](http://wasabiapp.org/software/prank/)
- [MAFFT](http://mafft.cbrc.jp/alignment/software/)
- [ClustalW2](http://www.clustal.org/clustal2/)
- [Clustal Omega](http://www.clustal.org/omega/)
- [MUSCLE](http://www.drive5.com/muscle/)

These are not necessary for most AlignBuddy functions, and you only need to install the programs that fit your needs. As with BLAST for SeqBuddy, these need to be somewhere in your path. For more information, check out the AlignBuddy [generate_alignment](https://github.com/biologyguy/BuddySuite/wiki/AB-Generate-alignment) function page.

####PhyloBuddy
PhyloBuddy wraps the following phylogenetic inference packages:

- [RAxML](http://sco.h-its.org/exelixis/web/software/raxml/index.html)
- [PhyML](http://www.atgc-montpellier.fr/phyml/binaries.php)
- [FastTree](http://www.microbesonline.org/fasttree/)

These programs are not necessary for most PhyloBuddy functions, and you only need to install the programs that fit your needs. As with BLAST for SeqBuddy, and the programs for AlignBuddy, these need to be somewhere in your path. For more information, check out the PhyloBuddy [generate_tree](https://github.com/biologyguy/BuddySuite/wiki/PB-Generate-tree) function page.

## Installing from GitHub
Alternatively, you can download or clone the git repository, add it to your path, and make aliases or links (or simply call ```python3 [Seq/Align/Phylo/Database]Buddy.py``` from its directory). Doing this requires that you manually install the following python dependencies first:

* pytest
* numpy
* scipy
* six
* dill
* suds-py3
* biopython
* dendropy
* ete3