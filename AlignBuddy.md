<p align="center"><img src="https://raw.githubusercontent.com/biologyguy/BuddySuite/master/buddysuite/images/AlignBuddy-logo.gif" width=40%/></p>

___

## A friend to help manage your columns and rows
AlignBuddy is a command line program and Python3 API for quickly and easily reading, writing, analyzing, and manipulating alignment files in common formats including NEXUS, PHYLIP, and Stockholm. There is an emphasis on simplicity and interoperability, as formats are automatically detected and the input can be file paths, handles, or pipes. The AlignBuddy tools can be broadly grouped into two classes; tools that manipulate your data and return a new alignment and tools that perform some analysis and return a non-alignment result. Each of the tools currently implemented in the command line UI have been documented in these wiki-pages, including use cases to demonstrate the tools in action. The flags chosen are hopefully rational, and care has been taken to minimize the number of positional arguments to make the learning curve as shallow as possible.

### Generalized usage
`$: alb file(s) <tool> <args> <modifier(s)>` 

**alb**: Alias for AlignBuddy used throughout the wiki (see [Creating Aliases](Installation-Guide#creating-aliases-on-unix-systems))

**file(s)**: One or more alignment files in any combination of [supported formats](AB-Screw-formats#format--str-). Note that the files argument must be left blank if piping data into AlignBuddy.

**tool**: A single flag that specifies which AlignBuddy tool is being run. All tools are listed in the [table below](AlignBuddy#tools).

**args**: If the tool being called accepts any additional arguments, they must be supplied here. All arguments are explained in detail in each tool's wiki page.

**modifier(s)**: These are additional flags that may be passed into AlignBuddy to modify general behavior, irrespective of the tool being called. All modifiers are listed in the [table below](AlignBuddy#modifying-flags).

### Tools
*Function* | &nbsp;&nbsp;*Flag*&nbsp;&nbsp; | *Parameters* | *Brief Description*
---------- | -------- | ---------- | ----------
[alignment_lengths](AB-Alignment-Lengths) | -al | None | Returns a list of alignment lengths.
[bootstrap](AB-Bootstrap) | -bts | [number bootstraps (int)] | Create bootstrap alignment(s)
[clean_seq](AB-Clean-sequence) | -cs | ['strict'][replacement char] | Strip out ambiguous and/or non-sequence characters
[concat_alignments](AB-Concatenate-Alignments) | -cta | \<regex\> | Concatenates two or more alignments by splitting and matching the sequence identifiers
[consensus](AB-Consensus) | -con | ['weighted', 'simple'] | Condense alignments into consensus sequences
[delete_invariant_sites](AB-Delete-Invariant-Sites) | -dinv | ['ambig'] | Remove columns where all residues are identical
[delete_records](AB-Delete-Records) | -dr | \<regex\> [regex] [columns (int)] | Remove selected rows from alignments
[enforce_triplets](AB-Enforce-Triplets) | -et | None | Shift all gaps so that all sequences are organized by triplet 
[extract_feature_sequences](AB-Extract-feature-sequences) | -efs | \<regex\> [regex ...] | Pull out specific features from annotated alignment
[extract_regions](AB-Extract-regions) | -er | \<positions (str)\> [positions] ... | Pull out sub-sequences
[faux_align](AB-Faux-Alignment) | -fa | [final length (int)] | Create a meaningless alignment from sequences
[generate_alignment](AB-Generate-alignment) | -ga | [align_tool] [args] | Create a new alignment from unaligned sequences
[generate_hmm](AB-Generate-HMM) | -gh | [hmmbuild alias] | Create a hidden Markov model
[hash_ids](AB-Hash-IDs) | -hi | [hash length (int)] | Rename all identifiers to random hashes
[list_ids](AB-List-IDs) | -li | [columns (int)] | Output list of all sequence identifiers
[lowercase](AB-Lowercase) | -lc | None | Convert all sequences to lowercase
[map_features2alignment](AB-Map-features2alignment) | -mf2a | \<unaligned file\> | Apply annotations from unaligned records to their aligned counterparts 
[num_seqs](AB-Number-of-sequences) | -ns | None | Count sequences in each alignment
[order_ids](AB-Order-IDs) | -oi | ['rev'] | Sort sequences by ID in alpha-numeric order (specify 'rev' to reverse order)
[percent_id](AB-Percent-ID) | -pi | None | Print a matrix of percent ids among sequences
[pos_freq_mat](AB-Position-Frequency-Matrix) | -pfm | None | Print a position frequency matrix
[pull_records](AB-Pull-Records) | -pr | \<regex\> [regex] ['full'] | Extract selected rows from alignments
[rename_ids](AB-Rename-IDs) | -ri | \<regex\> \<subst string\>  [num] | Replace some pattern in IDs with something else
[reverse_transcribe](AB-Reverse-transcribe) | -r2d | None | Convert RNA sequences to DNA
[screw_formats](AB-Screw-formats) | -sf | \<new format\> | Change the file format to something else
[split_to_files](AB-Split-to-files) | -stf | \<out dir\> [prefix] | Put each alignment into its own file
[transcribe](AB-Transcribe) | -d2r | None | Convert DNA alignments to RNA
[translate](AB-Translate) | -tr | None | Convert coding sequences into amino acids
[trimal](AB-TrimAl) | -trm | [{Threshold (int or float) \| "all" \| "clean" \| "gappyout"}] | Trim away columns containing gaps based on a threshold value or one of the automatic methods (default=gappyout)
[uppercase](AB-Uppercase) | -uc | None | Convert all sequences to uppercase

### Modifying flags
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Flag*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | *Brief Description*
------ | ----------
-f --format | Force read a [specific BioPython format](http://biopython.org/wiki/AlignIO#File_Formats). This may allow you to use some of the tools on some formats not auto-read by AlignBuddy, but no promises.
-i --in_place | Rewrites the FIRST input file with the final output. Be careful!
-k --keep_temp | Specify a directory to store any temporary files produced during execution.
-o --out_format | Specify the [supported format](Supported-formats) you want the output returned in.
-q --quiet | Suppress stderr messages.
-s --random_seed | Specify a random seed
-t --test | Run the function and return any stderr/stdout other than the alignment.