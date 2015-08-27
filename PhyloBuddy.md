<p align="center"><img src="https://raw.githubusercontent.com/biologyguy/BuddySuite/master/images/PhyloBuddy-logo.gif" width=40%/></p>
___
## A friend to tend to your trees 
[placeholder-text]

## Command line sequence manipulation tools
### Modifying flags
*Flag* | *Brief Description*
------ | ----------
-o --out_format | Specify the format you want the output returned in.
-i --in_place | Rewrites the FIRST input file with the final output. Be careful!
-q --quiet | Suppress stderr messages.
-f --format | Force read a [specific BioPython format](http://biopython.org/wiki/AlignIO#File_Formats). This may allow you to use some of the tools on some formats not auto-read by AlignBuddy, but no promises.
-t --test | Run the function and return any stderr/stdout other than the alignment
-p --params | Specify additional parameters (for generate_tree) as a string containing flags
-k --keep_temp | Specify a directory to store files produced by a tree-building tool (for generate_tree)

### Functions
*Function* | *Flag* | *Parameters* | *Brief Description*
---------- | -------- | ---------- | ----------
[split_polys](https://github.com/biologyguy/BuddySuite/wiki/PB-Split-polytomies) | -sp | None | Randomly resolves polytomies.
[prune_taxa](https://github.com/biologyguy/BuddySuite/wiki/PB-Prune-taxa) | -pt | \<regex pattern\> | Remove taxa with matching labels/IDs.
[print_trees](https://github.com/biologyguy/BuddySuite/wiki/PB-Print-trees) | -ptr | None | Prints an ASCII representation of each tree.
[list_ids](https://github.com/biologyguy/BuddySuite/wiki/PB-List-IDs) | -li | \<columns (int)\> optional | Output all the taxa/leaf identifiers in a file. Supply an integer value to organize IDs into that many columns.
[display_trees](https://github.com/biologyguy/BuddySuite/wiki/PB-Display-trees) | -dt | None | Opens the trees in a GUI window.
[calculate_distance](https://github.com/biologyguy/BuddySuite/wiki/PB-Calculate-distance) | -cd | \<comparison method\> | Calculates tree distance using weighted/unweighted Robinson-Foulds, or euclidean distance.
[generate_tree](https://github.com/biologyguy/BuddySuite/wiki/PB-Generate-tree) | -gt | \<tree_tool\> -p\<params\> | Generate a phylogenetic tree using the provided sequences.