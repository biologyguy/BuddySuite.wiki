<p align="center"><img src="https://raw.githubusercontent.com/biologyguy/BuddySuite/master/images/PhyloBuddy-logo.gif" width=40%/></p>
___
## A friend to tend to your trees 
[placeholder-text]

## Command line sequence manipulation tools
### Modifying flags
*Flag* | *Brief Description*
------ | ----------
-f --format | Force read a [specific BioPython format](http://biopython.org/wiki/AlignIO#File_Formats). This may allow you to use some of the tools on some formats not auto-read by AlignBuddy, but no promises.
-i --in_place | Rewrites the FIRST input file with the final output. Be careful!
-k --keep_temp | Specify a directory to store files produced by a tree-building tool (for generate_tree)
-o --out_format | Specify the format you want the output returned in.
-p --params | Specify additional parameters (for generate_tree) as a string containing flags
-q --quiet | Suppress stderr messages.
-t --test | Run the function and return any stderr/stdout other than the alignment

### Functions
*Function* | *Flag* | *Parameters* | *Brief Description*
---------- | -------- | ---------- | ----------
[consensus_tree](https://github.com/biologyguy/BuddySuite/wiki/PB-Consensus-tree) | FOO | BAR | Blahh
[display_trees](https://github.com/biologyguy/BuddySuite/wiki/PB-Display-trees) | -dt | None | Opens the trees in a GUI window.
[distance](https://github.com/biologyguy/BuddySuite/wiki/PB-Distance) | -cd | \<comparison method\> | Calculates tree distance using weighted/unweighted Robinson-Foulds, or euclidean distance.
[generate_tree](https://github.com/biologyguy/BuddySuite/wiki/PB-Generate-tree) | -gt | \<tree_tool\> -p\<params\> | Generate a phylogenetic tree using the provided sequences.
[list_ids](https://github.com/biologyguy/BuddySuite/wiki/PB-List-IDs) | -li | \<columns (int)\> optional | Output all the taxa/leaf identifiers in a file. Supply an integer value to organize IDs into that many columns.
[print_trees](https://github.com/biologyguy/BuddySuite/wiki/PB-Print-trees) | -ptr | None | Prints an ASCII representation of each tree.
[prune_taxa](https://github.com/biologyguy/BuddySuite/wiki/PB-Prune-taxa) | -pt | \<regex pattern\> | Remove taxa with matching labels/IDs.
[split_polys](https://github.com/biologyguy/BuddySuite/wiki/PB-Split-polytomies) | -sp | None | Randomly resolves polytomies.