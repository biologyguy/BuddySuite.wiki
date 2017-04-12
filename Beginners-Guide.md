# Getting started with BuddySuite
This guide assumes you have already [installed BuddySuite](https://github.com/biologyguy/BuddySuite/wiki/Installation-Guide). There is also a much more comprehensive [tutorial](Tutorial) once you are comfortable with the very basics.
 
You can print a help file for each module with the -h flag:

```bash
$: seqbuddy -h
$: alignbuddy -h
$: phylobuddy -h
$: databasebuddy -h
$: buddysuite -h
```

This will list all of the available functions and some basic usage instructions. For a more detailed descriptions of any particular function, please refer to the appropriate [wiki page](https://github.com/biologyguy/BuddySuite/wiki).

## Usage Examples
#### Short form aliases are used for the BuddySuite tools in the following usage examples, as explained in the [Installation Guide](Installation-Guide#creating-aliases-on-unix-systems).

The BuddySuite modules are used in the following fashion:

`$: sb "path to file" <command> <arguments>`

For instance, the command

`$: sb Mnemiopsis_cds.fa -tr`

will take DNA sequences from _Mnemiopsis\_cds.fa_ and [translate](https://github.com/biologyguy/BuddySuite/wiki/SB-Translate) them to amino acid sequences, outputting the results to the terminal window. 

To save the output to a file, use the unix redirect operator:

`$: sb Mnemiopsis_cds.fa -tr > Mnemiopsis_pep.fa`

You could than calculate the [molecular weight](https://github.com/biologyguy/BuddySuite/wiki/SB-Molecular-weight) of the newly translated sequence file with the -mw flag:

`$: sb Mnemiopsis_pep.fa -mw`

Although, if you do not require the intermediate protein sequences, you can simply pipe the information from one seqbuddy call into another using the '|' character:

`$: sb Mnemiopsis_cds.fa -tr | sb -mw`

By chaining commands and tools using pipes, you can build sophisticated pipelines without worrying about format conversion or storing unnecessary intermediate files:

`$: sb Mnemiopsis_cds.fa -tr | alb -ga clustalo | alb -trm gappyout | pb -gt raxml -o nex > Mnemiopsis_tree.nex`

The previous sequence of commands uses SeqBuddy to [translate](https://github.com/biologyguy/BuddySuite/wiki/SB-Translate) DNA sequences into amino acid sequences; AlignBuddy to [generate a multiple sequence alignment](https://github.com/biologyguy/BuddySuite/wiki/AB-Generate-alignment) with ClustalOmega and then clean that alignment with the [gappy-out algorithm](https://github.com/biologyguy/BuddySuite/wiki/AB-TrimAl) (originally popularized by trimAl); and PhyloBuddy to [infer a phylogenetic tree](https://github.com/biologyguy/BuddySuite/wiki/PB-Generate-tree) with RAxML. The final tree is then converted to the nexus format with the -o (out\_format) flag and redirected to a file.

Please note, you __cannot__ combine commands without the pipe character: 

`$: alb align.fa -ga -trm` 

would only do the alignment, and not the trimming.

Please see the [Tutorial](Tutorial) for a detailed workflow example, and complete listings of all available BuddySuite functions can be found on their respective [wiki pages](https://github.com/biologyguy/BuddySuite/wiki).