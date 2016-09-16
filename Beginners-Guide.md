# Getting started with BuddySuite
This guide assumes you have already [installed BuddySuite](https://github.com/biologyguy/BuddySuite/wiki/Installation-Guide).
 
You can print a help file for each module with the -h flag:

```bash
$: seqbuddy -h
$: alignbuddy -h
$: phylobuddy -h
$: databasebuddy -h
$: buddysuite -h
```

This will list all of the available functions and some basic usage instructions. For a more detailed descriptions of any particular function, please refer to the appropriate [wiki page](https://github.com/biologyguy/BuddySuite/wiki).

It is highly recommend that you create short-form aliases or sym-links for each buddysuite tool, because it makes it much quicker to call the programs from the terminal window. The following short-forms are used throughout the wiki pages:

*Tool* | *Short-form*
---------- | -------- 
AlignBuddy | alb
DatabaseBuddy | db
PhyloBuddy | pb
SeqBuddy | sb

Check that these commands are not currently used in your system path:

`$: which sb alb pb db`

If they are free (i.e., nothing is returned, or there is a note saying "command not found"), then simply copy the following into the _.profile_ or _.bashrc_ file in your root (usually ~/) directory:

```bash
alias sb="seqbuddy"
alias alb="alignbuddy"
alias pb="phylobuddy"
alias db="databasebuddy"
```

If there is a conflict, just select something else that makes sense to you.

##Usage Examples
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

For a complete listing of all the available BuddySuite functions, please refer to the appropriate [wiki pages](https://github.com/biologyguy/BuddySuite/wiki).