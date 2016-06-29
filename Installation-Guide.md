BuddySuite requires Python3 to run. The easiest way to get it up and running is to use Anaconda, but you can also just [install it directly](https://www.python.org/downloads/).

## Installing Python3 with Anaconda
Anaconda is a free Python distribution that bundles a package manager and virtual environment platform. Installation is usually straightforward, so begin by following the instructions on the main [Anaconda download page](https://www.continuum.io/downloads) for your specific operating system.

### Getting started with conda
Once installed, you should be able to access the `conda` program from the command line. It's usually a good idea to set up a virtual environment to prevent dependency conflicts, allowing you to safely experiment with new software without fear of interfering with other key system functionality. Assuming you installed the Python 3 version of Anaconda, there isn't much reason to create a whole new environment for BuddySuite, but let's assume you defaulted to Python 2; you can set up a new BuddySuite environment as follows:

```
$: conda create -n buddy python=3.5
$: source activate buddy
```

Now BuddySuite tools will run from your command line. To go back to your original environment:

```
$: source deactivate
```

## Dependencies
BuddySuite relies on a few third-party packages and tools to work correctly. These vary by which modules you intend to use, but all of the modules depend on BioPython. If you are using the graphical installer (see [Installing BuddySuite](https://github.com/biologyguy/BuddySuite/wiki/Installation-Guide#installing-buddysuite)) then BioPython will be provided for you.

If you aren't using the installer but you are using Anaconda, the following command should install the latest version of BioPython:

```
$: conda install -c anaconda biopython=1.67
```

Otherwise, follow the instructions [here](http://biopython.org/DIST/docs/install/Installation.html#sec23).

The module-specific dependencies are as follows:

####SeqBuddy
Certain BLAST binaries (blastcmd, blastp, and blastn) from the [NCBI C++ tool kit](http://www.ncbi.nlm.nih.gov/IEB/ToolBox/CPP_DOC/) are required for several tools in SeqBuddy. Download the binaries, make sure they are called blastcmd, blastp, and blastn (or have aliases) and put them [somewhere in your PATH](https://quickleft.com/blog/command-line-tutorials-path/). If you are using the graphical installer (see [Installing BuddySuite](https://github.com/biologyguy/BuddySuite/wiki/Installation-Guide#installing-buddysuite)) then the BLAST binaries will be provided for you.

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
PhyloBuddy depends on the third party python packages [DendroPy](https://pythonhosted.org/DendroPy/) and [ETE3](http://etetoolkit.org/download/). If you are using the graphical installer (see [Installing BuddySuite](https://github.com/biologyguy/BuddySuite/wiki/Installation-Guide#installing-buddysuite)) then these packages will be provided for you. PhyloBuddy also wraps the following phylogenetic inference packages:

- [RAxML](http://sco.h-its.org/exelixis/web/software/raxml/index.html)
- [PhyML](http://www.atgc-montpellier.fr/phyml/binaries.php)
- [FastTree](http://www.microbesonline.org/fasttree/)

These programs are not necessary for most PhyloBuddy functions, and you only need to install the programs that fit your needs. As with BLAST for SeqBuddy, and the programs for AlignBuddy, these need to be somewhere in your path. For more information, check out the PhyloBuddy [generate_tree](https://github.com/biologyguy/BuddySuite/wiki/PB-Generate-tree) function page.

Similar to AlignBuddy, the phylogenetics software is optional. 

##Installing BuddySuite
At the moment, you can install BuddySuite by downloading _BuddySuite_installer.py_ from the git repository and running it from the command line and following the prompts. However, this will be discontinued in the next version of BuddySuite in favor of the [Python Package Index](https://pypi.python.org/pypi) (pypi), which will also install the python-based dependencies for you.

Alternatively, you can download or clone the git repository, add it to your path, and make aliases or links (or simply call ```python3 [Seq/Align/Phylo/Database]Buddy.py``` from its directory), however this requires that you manually install the dependencies like biopython. 