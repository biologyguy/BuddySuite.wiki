<p align="center"><img src="https://raw.githubusercontent.com/biologyguy/BuddySuite/master/buddysuite/images/SeqBuddy-logo.gif" width=40%/></p>

___

## A friend to take care of your sequence files 
SeqBuddy is a command line program and Python3 API for quickly and easily reading, writing, analyzing, and manipulating sequence files in common formats including FASTA, GenBank, and NEXUS. There is an emphasis on simplicity and interoperability, as formats are automatically detected and input can be file paths or handles, pipes, or even plain text typed right into your terminal window. The SeqBuddy tools can be broadly grouped into two classes; tools that manipulate your data and return a new sequence file and tools that perform some analysis and return a non-sequence result. Each of the 50+ tools currently implemented in the command line UI have been documented in these wiki-pages, including use cases to demonstrate the tools in action. The flags chosen are hopefully rational, and care has been taken to minimize the number of positional arguments to make the learning curve as shallow as possible.

### Generalized usage
`$: sb file(s) <tool> <args> <modifier(s)>` 

**sb**: Alias for SeqBuddy used throughout the wiki (see [Creating Aliases](Installation-Guide#creating-aliases-on-unix-systems))

**file(s)**: One or more sequence files in any combination of [supported formats](SB-Screw-formats#format--str-). Note that the files argument must be left blank if piping data into SeqBuddy.

**tool**: A single flag that specifies which SeqBuddy tool is being run. All tools are listed in the [table below](SeqBuddy#tools).

**args**: If the tool being called accepts any additional arguments, they must be supplied here. All arguments are explained in detail in each tool's wiki page.

**modifier(s)**: These are additional flags that may be passed into SeqBuddy to modify general behavior, irrespective of the tool being called. All modifiers are listed in the [table below](SeqBuddy#modifying-flags).

### Tools
*Tool* | &nbsp;&nbsp;*Flag*&nbsp;&nbsp; | *Parameters* | *Brief Description*
------ | ------ | ------------ | -------------------
[amend_metadata](SB-Amend-metadata) | -amd | \<attribute\> [substitution] [regex_pattern] | Add/Delete/Modify record metadata
[annotate](SB-Annotate) | -ano | \<name\> \<location\> [strand] [qualifiers] [regex_pattern] | Add a feature (annotation) to selected sequences
[ave_seq_length](SB-Average-sequence-length) | -asl | ['clean'] | Find the average length of all sequences in an input file
[back_translate](SB-Back-translate) | -btr | None | Convert amino acid sequences into codons. Select mode/species with -p flag [{'random', 'optimized'}] [{'human', 'mouse', 'yeast', 'ecoli'}]
[bl2seq](SB-Blast-2-seqs) | -bl2s | None | All-by-all blast among sequences using bl2seq. Only Returns top hit from each search
[blast](SB-BLAST) | -bl | \<BLAST database\> | BLAST your sequence file using common blast settings, return the hits from blastdb
[clean_seq](SB-Clean-sequence) | -cs | ['strict'] [replacement character] | Strip out non-sequence characters, such as stops (*) and gaps (-)
[complement](SB-Complement) | -cmp | None | Return complement of nucleotide sequence
[concat_seqs](SB-Concatenate-sequences) | -cts | ['clean'] | Concatenate a bunch of sequences into a single solid string
[count_codons](SB-Count-codons) | -cc | ['concatenate'] | Return codon frequency statistics
[count_residues](SB-Count-residues) | -cr | None | Generate a table of sequence compositions
[degenerate_sequence](SB-Degenerate-sequence) | -dgn | \<table (int)\> | Convert unambiguous codons to ambiguous degenerate codons
[delete_features](SB-Delete-features) | -df | \<regex\> [regex ...] | Remove specified features from all records
[delete_large](SB-Delete-large) | -dlg | \<threshold (int)\> | Delete sequences with length above threshold
[delete_metadata](SB-Delete-metadata) | -dm | None | Remove meta-data from file (only IDs are retained)
[delete_records](SB-Delete-records) | -dr | \<regex\> [regex ...] ['full'] [path] [cols (int)] | Remove records from a file (deleted IDs are sent to stderr)
[delete_recs_with_feature](SB-Delete-recs-with-feature) | -drf | \<regex\> [regex ...] | Remove all the records with feature names/IDs containing a given string
[delete_repeats](SB-Delete-repeats) | -drp | [scope {'all', 'ids', 'seqs'}] [columns (int)] | Strip out repeat records (ids and/or identical sequences)
[delete_small](SB-Delete-small) | -dsm | \<threshold (int)\> | Delete sequences with length below threshold
[delete_taxa](SB-Delete-taxa) | -dt | \<taxon\> [taxon ...] | Remove records from a given set of taxa
[extract_feature_sequences](SB-Extract-feature-sequences) | -efs | \<regex\> [regex ...] | Pull out specific features from annotated sequences
[extract_regions](SB-Extract-regions) | -er | \<positions (str)\> [positions] ... | Pull out sub-sequences
[find_CpG](SB-Find-CpG) | -fcpg | None | Predict regions under strong purifying selection based on high CpG content
[find_orfs](SB-Find-orfs) | -orf | [Min size (int)] [RevComp (false)] | Finds all the open reading frames in the sequences and their reverse complements
[find_pattern](SB-Find-pattern) | -fp | \<regex\> [regex ...] ['ambig'] | Search for sub-sequences, returning match start positions
[find_repeats](SB-Find-repeats) | -frp | [columns (int)] | Identify whether a file contains repeat sequences and/or sequence ids
[find_restriction_sites](SB-Find-restriction-sites) | -frs | [enzymes {'commercial', 'all', \<specific\>} ...] [min cuts (int)] [max cuts (int)] [order {'position', 'alpha'}]| Returns a dictionary of all of the restriction sites and their indices for each sequence in the file
[group_by_prefix](SB-Group-by-prefix) | -gbp | [Split Pattern [Split pattern ...]] [length (int)] [out dir] | Sort sequences into separate files based on prefix
[group_by_regex](SB-Group-by-regex) | -gbr | \<regex\> [regex ...] [Out dir (path)] | Group sequences by ID into new files based on some search criteria
[guess_alphabet](SB-Guess-alphabet) | -ga | None | Return the alphabet type found in the input file
[guess_format](SB-Guess-format) | -gf | None | Guess the flatfile format of the input file
[head](SB-Head) | -hd | [number (int)] | Extract record(s) from the top
[hash_ids](SB-Hash-IDs) | -hi | [hash length (int)] | Rename all identifiers to random hashes
[insert_seq](SB-Insert-sequence) | -is | \<sequence\> \<location {front, rear, index (int)}\> | Insert a sequence at the desired location
[in_silico_digest](SB-In-silico-digest) | -isd | [enzymes {\<name\>} ...] | Cut DNA with specific restriction enzymes
[isoelectric_point](SB-Isoelectric-point) | -ip | None | Calculate isoelectric points
[keep_taxa](SB-Keep-taxa) | -kt | \<taxon\> [taxon ...] | Pull records from a given set of taxa
[list_features](SB-List-feature) | -lf | None | Print a pretty list of sequence annotations
[list_ids](SB-List-IDs) | -li | [columns (int)] | Output list of sequence identifiers in one (default) or more columns
[lowercase](SB-Lowercase) | -lc | None | Convert sequences to lowercase
[make_ids_unique](SB-Make-ids-unique) | -miu | [separator (string)] [padding (int)] | Add a number at the end of replicate ids to make them unique
[map_features_nucl2prot](SB-Map-features-nucl2prot) | -fn2p | None | Transfer annotations from cDNA/mRNA sequences onto protein sequences
[map_features_prot2nucl](SB-Map-features-prot2nucl) | -fp2n | None | Transfer annotations from protein sequences onto cDNA/mRNA sequences
[max_recs](SB-Max-recs) | -max | [number (int)] | Find the longest record(s)
[merge](SB-Merge) | -mrg | None | Combine records with the same ID
[min_recs](SB-Min-recs) | -min | [number (int)] | Find the shortest record(s)
[molecular_weight](SB-Molecular-weight) | -mw | None | Computes the molecular weight of each sequence
[num_seqs](SB-Number-of-sequences) | -ns | None | Counts how many sequences are present
[order_features_alphabetically](SB-Order-features-alphabetically) | -ofa | ['rev'] | Change the output order of sequence features, based on sequence position
[order_features_by_position](SB-Order-features-by-position) | -ofp | ['rev'] | Change the output order of sequence features, based on sequence position
[order_ids](SB-Order-IDs) | -oi | ['rev'] | Sort all sequences by id in alpha-numeric order (reverse with 'rev')
[order_ids_randomly](SB-Order-IDs-randomly) | -oir | None | Randomly reorder the position of records in the file
[order_recs_by_len](SB-Order-recs-by-len) | -obl | ['rev'] | Sort records by sequence length
[prepend_organism](SB-Prepend-organism)| -ppo | [length (int)] | Prefix all IDs with unique organism identifier
[prosite_scan](SB-Prosite-scan)| -psc | ['strict'] | Annotate a DNA, RNA or protein sequence using ExPASy PROSITE website
[pull_random_record](SB-Pull-random-record) | -prr | [number (int)] | Extract random sequence(s)
[pull_records](SB-Pull-records) | -pr | \<regex\> [regex ...] ['full'] [path] | Get all the records with ids containing a given string
[pull_record_ends](SB-Pull-record-ends) | -pre | \<amount (int)\> | Get the ends of all sequences
[pull_records_with_feature](SB-Pull-records-with-feature) | -prf | \<regex\> [regex ...] | Get all the records with feature names/IDs containing a given string
[purge](SB-Purge) | -prg | \<Max BLAST bit-score (int)\> | Delete sequences with high similarity
[rename_ids](SB-Rename-IDs) | -ri | \<regex\> \<subs (str)\> [num] ['store'] | Replace a pattern in IDs with a new string
[replace_subseq](SB-Replace-subseq) | -rs | \<regex\> [regex ...] [replacement] | Replace a sequence pattern with something new
[reverse_complement](SB-Reverse-complement) | -rc | None | Return reverse complement of nucleotide sequences
[reverse_transcribe](SB-Reverse-transcribe) | -r2d | None | Convert RNA sequences to DNA
[screw_formats](SB-Screw-formats) | -sf | \<new format\> | Change the file format to something else
[select_frame](SB-Select-frame) | -sfr | \<frame {1, 2, 3}\> | Change the reading frame of sequences by deleting characters from the front
[shuffle_seqs](SB-Shuffle-sequences) | -ss | None | Randomly reorder primary sequence
[tail](SB-Tail) | -tl | [number (int)] | Extract record(s) from the bottom
[taxonomic_breakdown](SB-Taxonomic-breakdown)| -tb | [depth (int)] | Show taxonomic spread of sequences
[translate](SB-Translate) | -tr | None | Convert coding sequences into amino acid sequences
[translate6frames](SB-Translate-6-frames) | -tr6 | None | Translate nucleotide sequences into all six reading frames
[transcribe](SB-Transcribe) | -d2r | None | Convert DNA sequences to RNA
[transmembrane_domains](SB-Transmembrane-domains) | -tmd | [Job ID] | Identify and annotate transmembrane domains using the TOPCONS web service
[uppercase](SB-Uppercase) | -uc | None | Convert sequences to uppercase

### Modifying flags
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Flag*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | *Brief Description*
------ | ----------
-a --alpha      | Force read as dna, rna, or protein
-f --format     | Force read a [specific BioPython format](http://biopython.org/wiki/SeqIO#File_Formats). This _may_ allow you to use some of the tools on some formats not auto-read by SeqBuddy (no promises)
-i --in_place   | Rewrites the FIRST input file with the final output. Be careful!
-k --keep_temp  | Specify a directory to store any temporary files produced during execution
-o --out_format | Specify the [supported format](Supported-formats) you want the output returned in
-q --quiet      | Suppress stderr messages (not fully implemented yet)
-r --restrict   | Specify which records are modified (regular expressions are understood)
-s --random_seed | Specify a random seed
-t --test       | Run the function and return any stderr/stdout other than the alignment.