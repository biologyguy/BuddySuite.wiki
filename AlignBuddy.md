<p align="center"><img src="https://raw.githubusercontent.com/biologyguy/BuddySuite/master/images/AlignBuddy-logo.gif" width=40%/></p>
___
## A friend to help manage your columns and rows
AlignBuddy is a command line program and Python3 API for quickly and easily reading, writing, analyzing, and manipulating alignment files in common formats including NEXUS, PHYLIP, and Stockholm. There is an emphasis on simplicity and interoperability, as formats are automatically detected and the input can be file paths, handles, or pipes. The AlignBuddy tools can be broadly grouped into two classes; tools that manipulate your data and return a new alignment and tools that perform some analysis and return a non-alignment result. Each of the tools currently implemented in the command line UI have been documented in these wiki-pages, including use cases to demonstrate the tools in action. The flags chosen are hopefully rational, and care has been taken to minimize the number of positional arguments to make the learning curve as shallow as possible.

## Command line sequence manipulation tools
### Modifying flags
*Flag* | *Brief Description*
------ | ----------
-f --format | Force read a [specific BioPython format](http://biopython.org/wiki/AlignIO#File_Formats). This may allow you to use some of the tools on some formats not auto-read by AlignBuddy, but no promises.
-i --in_place | Rewrites the FIRST input file with the final output. Be careful!
-k --keep_temp | Specify a directory to store files produced by an alignment tool (for generate_alignment)
-o --out_format | Specify the format you want the output returned in.
-p --params | Specify additional parameters (for generate_alignment) as a string containing flags
-q --quiet | Suppress stderr messages.
-t --test | Run the function and return any stderr/stdout other than the alignment

### Functions
*Function* | *Flag* | *Parameters* | *Brief Description*
---------- | -------- | ---------- | ----------
[alignment_lengths](https://github.com/biologyguy/BuddySuite/wiki/AB-Alignment-Lengths) | -al | None | Returns a list of alignment lengths.
[back_transcribe](https://github.com/biologyguy/BuddySuite/wiki/AB-Back-transcribe) | -r2d | None | Convert RNA alignments to DNA
[clean_seq](https://github.com/biologyguy/BuddySuite/wiki/AB-Clean-sequence) | -cs | ['strict'][replacement char] | Strip out ambiguous and/or non-sequence characters
[concat_alignments](https://github.com/biologyguy/BuddySuite/wiki/AB-Concatenate-Alignments) | -cta | \<regex pattern\> | Concatenates two or more alignments by splitting and matching the sequence identifiers
[consensus](https://github.com/biologyguy/BuddySuite/wiki/AB-Consensus) | -con | None | Condense alignments into simple majority-rule consensus sequences
[delete_records](https://github.com/biologyguy/BuddySuite/wiki/AB-Delete-Records) | -dr | \<regex pattern(s)\> [columns (int)] | Remove selected rows from alignments
[enforce_triplets](https://github.com/biologyguy/BuddySuite/wiki/AB-Enforce-Triplets) | -et | None | Shift all gaps so that all sequences are organized by triplet 
[extract_range](https://github.com/biologyguy/BuddySuite/wiki/AB-Extract-range) | -er | \<start (int)\> \<end (int)\> | Pull out sub-sequences
[generate_alignment](https://github.com/biologyguy/BuddySuite/wiki/AB-Generate-alignment) | -ga | \<align_tool\> -p\<params\> | Generate an alignment using the provided sequences.
[list_ids](https://github.com/biologyguy/BuddySuite/wiki/AB-List-IDs) | -li | \<columns (int)\> optional | Output all the sequence identifiers in a file. Supply an integer value to organize IDs into that many columns.
[lowercase](https://github.com/biologyguy/BuddySuite/wiki/AB-Lowercase) | -lc | None | Convert all sequences to lowercase
[num_seqs](https://github.com/biologyguy/BuddySuite/wiki/AB-Number-of-sequences) | -ns | None | Counts how many sequences are present in each alignment
[order_ids](https://github.com/biologyguy/BuddySuite/wiki/AB-Order-IDs) | -oi | None | Sort all sequences by id in alpha-numeric order. Use -p 'rev' for reverse order.
[pull_rows](https://github.com/biologyguy/BuddySuite/wiki/AB-Keep-Rows) | -pr | \<regex pattern(s)\> | Keep selected rows from alignments
[rename_ids](https://github.com/biologyguy/BuddySuite/wiki/AB-Rename-IDs) | -ri | \<regex pattern\> \<subst string\> | Replace some pattern in ids with something else.
[screw_formats](https://github.com/biologyguy/BuddySuite/wiki/AB-Screw-formats) | -sf | \<new format\> | Change the file format to something else
[split_to_files](https://github.com/biologyguy/BuddySuite/wiki/AB-Split-to-files) | -stf | \<out_dir\> \<out file\> | Put each alignment into its own file.
[transcribe](https://github.com/biologyguy/BuddySuite/wiki/AB-Transcribe) | -d2r | None | Convert DNA alignments to RNA
[translate](https://github.com/biologyguy/BuddySuite/wiki/AB-Translate) | -tr | None | Convert coding sequences into amino acids
[trimal](https://github.com/biologyguy/BuddySuite/wiki/AB-TrimAl) | -trm | \<Threshold (int or float) \| "all" \| "clean" \| "gappyout" \| "strict" \| "strictplus"\> | Trim away columns containing gaps (set a threshold, or use an automatic method)
[uppercase](https://github.com/biologyguy/BuddySuite/wiki/AB-Uppercase) | -uc | None | Convert all sequences to uppercase