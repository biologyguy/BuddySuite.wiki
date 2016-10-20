<p align="center"><img src="https://raw.githubusercontent.com/biologyguy/BuddySuite/master/buddysuite/images/PhyloBuddy-logo.gif" width=40%/></p>
___
## A friend to tend to your trees 
PhyloBuddy is intended to assist in the management and manipulation of phylogenetic trees and as a wrapper for common phylogenetic inference programs. Currently supported formats are [Newick](https://en.wikipedia.org/wiki/Newick_format), [NEXUS](https://en.wikipedia.org/wiki/Nexus_file), and [NeXML](http://www.nexml.org/).

## Command line sequence manipulation tools
### Functions
*Function* | *Flag* | *Parameters* | *Brief Description*
---------- | -------- | ---------- | ----------
[collapse_polytomies](https://github.com/biologyguy/BuddySuite/wiki/PB-Collapse-polytomies) | -cpt | [threshold (float)] [{'bootstrap' \| 'length'}] | Remove nodes if their support value or branch length are below a threshold
[consensus_tree](https://github.com/biologyguy/BuddySuite/wiki/PB-Consensus-tree) | -ct | [min frequency (float)] | Generate a consensus tree (default 0.5)
[display_trees](https://github.com/biologyguy/BuddySuite/wiki/PB-Display-trees) | -dt | None | Visualize trees graphically
[distance](https://github.com/biologyguy/BuddySuite/wiki/PB-Distance) | -dis | [{'wrf'\|'uwrf'\|'ed'}] | Calculates tree distance using weighted/unweighted Robinson-Foulds, or euclidean distance (default wrf)
[generate_tree](https://github.com/biologyguy/BuddySuite/wiki/PB-Generate-tree) | -gt | [{'raxml' \| 'phyml' \| 'fasttree'}, \<tool specific parameters\>] | Accept alignment file as input, and perform phylogenetic inference with a third party program
[hash_ids](https://github.com/biologyguy/BuddySuite/wiki/PB-Hash-IDs) | -hi | [hash length (int)] | Rename all identifiers to random hashes
[list_ids](https://github.com/biologyguy/BuddySuite/wiki/PB-List-IDs) | -li | [num columns (int)] | Output all taxa/leaf identifiers in columns (default 1 column)
[num_tips](https://github.com/biologyguy/BuddySuite/wiki/PB-Num-tips) | -nt | None | Display the number of tips in each tree
[print_trees](https://github.com/biologyguy/BuddySuite/wiki/PB-Print-trees) | -ptr | None | Prints an ASCII representation of each tree.
[prune_taxa](https://github.com/biologyguy/BuddySuite/wiki/PB-Prune-taxa) | -pt | \<regex, [regex, ...]\> | Remove taxa with matching labels/IDs
[rename_ids](https://github.com/biologyguy/BuddySuite/wiki/PB-Rename-ids) | -ri | \<regex\> \<substitution\> | Replace matched regular expressions in ids with new text
[root](https://github.com/biologyguy/BuddySuite/wiki/PB-Root) | -rt | [taxa, [taxa, ...]] | (Re)root a tree at its midpoint or on specified taxa
[screw_formats](https://github.com/biologyguy/BuddySuite/wiki/PB-Screw-formats) | -sf | \<out format\> | Change the format of a tree file
[show_unique](https://github.com/biologyguy/BuddySuite/wiki/PB-Show-unique) | -su | None | Color leaf branches based on whether the taxa is present in both trees
[split_polytomies](https://github.com/biologyguy/BuddySuite/wiki/PB-Split-polytomies) | -sp | None | Randomly resolves polytomies
[unroot](https://github.com/biologyguy/BuddySuite/wiki/PB-Unroot) | -ur | None | Make trees unrooted

### Modifying flags
*Flag* | *Brief Description*
------ | ----------
-f --format | Force read a specific tree format (very rarely necessary)
-i --in_place | Rewrites the FIRST input file with the final output. Be careful!
-k --keep_temp | Specify a directory to send temporary files to (if any)
-o --out_format | Specify the format you want the output returned in.
-q --quiet | Suppress stderr messages.
-t --test | Run the function and return any stderr/stdout other than the alignment