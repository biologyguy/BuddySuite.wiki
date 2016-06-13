If you are cloning the repository directly, you will not be getting all of the necessary dependencies to run the BuddySuite. Without exception, you must have access to [BioPython](http://biopython.org/wiki/Main_Page) in your python PATH. Note that versions of BioPython earlier than 16.6 have issues when dealing with SeqRecord features that will cause some unit tests to fail, so please ensure you are using the most up-to-date package. All other dependencies are module specific (listed below), so feel free to pick and choose depending on which module you are developing.

####SeqBuddy
Certain BLAST binaries (blastcmd, blastp, and blastn) from the [NCBI C++ tool kit](http://www.ncbi.nlm.nih.gov/IEB/ToolBox/CPP_DOC/) are required for several tools in SeqBuddy. These binaries are included in the BuddySuite repo, so just copy them from /workshop/build_dir/blast_binaries to [somewhere in your PATH](https://quickleft.com/blog/command-line-tutorials-path/).

####AlignBuddy
AlignBuddy wraps the following third party alignment programs: 

- [PAGAN](http://wasabiapp.org/software/pagan/)
- [PRANK](http://wasabiapp.org/software/prank/)
- [MAFFT](http://mafft.cbrc.jp/alignment/software/)
- [ClustalW2](http://www.clustal.org/clustal2/)
- [Clustal Omega](http://www.clustal.org/omega/)
- [MUSCLE](http://www.drive5.com/muscle/)

To run the full alignbuddy_test.py script, current versions all of these programs must be operational on your system. Alternatively, exclude the alignment tests:

```bash
$: py.test alignbuddy_test.py -m "not generate_alignments"
```

####PhyloBuddy
PhyloBuddy depends on the third party python packages [DendroPy](https://pythonhosted.org/DendroPy/) and [ETE3](http://etetoolkit.org/download/) (which depends on PyQt and six, ugh...), and also wraps the following phylogenetic inference packages.

- [RAxML](http://sco.h-its.org/exelixis/web/software/raxml/index.html)
- [PhyML](http://www.atgc-montpellier.fr/phyml/binaries.php)
- [FastTree](http://www.microbesonline.org/fasttree/)

Similar to AlignBuddy, the phylogenetics software is optional. Exclude them from the unit tests as follows:

```bash
$: py.test phylobuddy_test.py -m "not generate_trees"
```
