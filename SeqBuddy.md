<p align="center"><img src="https://raw.githubusercontent.com/biologyguy/BuddySuite/master/buddysuite/images/SeqBuddy-logo.gif" width=40%/></p>
___
## A friend to take care of your sequence files 
SeqBuddy is a command line program and Python3 API for quickly and easily reading, writing, analyzing, and manipulating sequence files in common formats including FASTA, GenBank, and NEXUS. There is an emphasis on simplicity and interoperability, as formats are automatically detected and input can be file paths or handles, pipes, or even plain text typed right into your terminal window. The SeqBuddy tools can be broadly grouped into two classes; tools that manipulate your data and return a new sequence file and tools that perform some analysis and return a non-sequence result. Each of the 50+ tools currently implemented in the command line UI have been documented in these wiki-pages, including use cases to demonstrate the tools in action. The flags chosen are hopefully rational, and care has been taken to minimize the number of positional arguments to make the learning curve as shallow as possible.

## Command line sequence manipulation tools
### Functions
*Function* | *Flag* | *Parameters* | *Brief Description*
---------- | -------- | ---------- | ----------
[annotate](https://github.com/biologyguy/BuddySuite/wiki/SB-Annotate) | -ano | \<name\> \<location\> [strand] [qualifiers] [regex_pattern] | Add a feature (annotation) to selected sequences.
[ave_seq_length](https://github.com/biologyguy/BuddySuite/wiki/SB-Average-sequence-length) | -asl | ['clean'] | Find the average length of all sequences in an input file
[back_translate](https://github.com/biologyguy/BuddySuite/wiki/SB-Back-translate) | -btr | None | Convert amino acid sequences into codons. Select mode/species with -p flag [{'random', 'optimized'}] [{'human', 'mouse', 'yeast', 'ecoli'}]
[bl2seq](https://github.com/biologyguy/BuddySuite/wiki/SB-Blast-2-seqs) | -bl2s | None | All-by-all blast among sequences using bl2seq. Only Returns top hit from each search
[blast](https://github.com/biologyguy/BuddySuite/wiki/SB-BLAST) | -bl | \<BLAST database\> | BLAST your sequence file using common blast settings, return the hits from blastdb
[clean_seq](https://github.com/biologyguy/BuddySuite/wiki/SB-Clean-sequence) | -cs | ['strict'] [replacement character] | Strip out non-sequence characters, such as stops (*) and gaps (-)
[complement](https://github.com/biologyguy/BuddySuite/wiki/SB-Complement) | -cmp | None | Return complement of nucleotide sequence
[concat_seqs](https://github.com/biologyguy/BuddySuite/wiki/SB-Concatenate-sequences) | -cts | ['clean'] | Concatenate a bunch of sequences into a single solid string
[count_codons](https://github.com/biologyguy/BuddySuite/wiki/SB-Count-codons) | -cc | ['concatenate'] | Return codon frequency statistics.
[count_residues](https://github.com/biologyguy/BuddySuite/wiki/SB-Count-residues) | -cr | None | Generate a table of sequence compositions.
[degenerate_sequence](https://github.com/biologyguy/BuddySuite/wiki/SB-Degenerate-sequence) | -dgn | \<table (int)\> | Convert unambiguous codons to ambiguous degenerate codons
[delete_features](https://github.com/biologyguy/BuddySuite/wiki/SB-Delete-features) | -df | \<regex\> [regex ...] | Remove specified features from all records
[delete_large](https://github.com/biologyguy/BuddySuite/wiki/SB-Delete-large) | -dlg | \<threshold (int)\> | Delete sequences with length above threshold
[delete_metadata](https://github.com/biologyguy/BuddySuite/wiki/SB-Delete-metadata) | -dm | None | Remove meta-data from file (only IDs are retained)
[delete_records](https://github.com/biologyguy/BuddySuite/wiki/SB-Delete-records) | -dr | \<regex\> [regex ...] [path] [cols (int)] | Remove records from a file (deleted IDs are sent to stderr)
[delete_repeats](https://github.com/biologyguy/BuddySuite/wiki/SB-Delete-repeats) | -drp | [scope {'all', 'ids', 'seqs'}] [columns (int)] | Strip out repeat records (ids and/or identical sequences)
[delete_small](https://github.com/biologyguy/BuddySuite/wiki/SB-Delete-small) | -dsm | \<threshold (int)\> | Delete sequences with length below threshold
[extract_feature_sequences](https://github.com/biologyguy/BuddySuite/wiki/SB-Extract-feature-sequences) | -efs | \<regex\> [regex ...] | Pull out specific features from annotated sequences
[extract_regions](https://github.com/biologyguy/BuddySuite/wiki/SB-Extract-regions) | -er | \<positions (str)\> [positions] ... | Pull out sub-sequences
[find_CpG](https://github.com/biologyguy/BuddySuite/wiki/SB-Find-CpG) | -fcpg | None | Predict regions under strong purifying selection based on high CpG content
[find_orfs](https://github.com/biologyguy/BuddySuite/wiki/SB-Find-orfs) | -orf | None | Finds all the open reading frames in the sequences and their reverse complements.
[find_pattern](https://github.com/biologyguy/BuddySuite/wiki/SB-Find-pattern) | -fp | \<regex\> [regex ...] ['ambig'] | Search for sub-sequences, returning match start positions. 
[find_repeats](https://github.com/biologyguy/BuddySuite/wiki/SB-Find-repeats) | -frp | [columns (int)] | Identify whether a file contains repeat sequences and/or sequence ids
[find_restriction_sites](https://github.com/biologyguy/BuddySuite/wiki/SB-Find-restriction-sites) | -frs | [enzymes {'commercial', 'all', \<specific\>} ...] [min cuts (int)] [max cuts (int)] [order {'position', 'alpha'}]| Returns a dictionary of all of the restriction sites and their indices for each sequence in the file
[group_by_prefix](https://github.com/biologyguy/BuddySuite/wiki/SB-Group-by-prefix) | -gbp | [Split Pattern [Split pattern ...]] [length (int)] [out dir] | Sort sequences into separate files based on prefix
[group_by_regex](https://github.com/biologyguy/BuddySuite/wiki/SB-Group-by-regex) | -gbr | \<regex\> [regex ...] [Out dir (path)] | Group sequences by ID into new files based on some search criteria
[guess_alphabet](https://github.com/biologyguy/BuddySuite/wiki/SB-Guess-alphabet) | -ga | None | Return the alphabet type found in the input file
[guess_format](https://github.com/biologyguy/BuddySuite/wiki/SB-Guess-format) | -gf | None | Guess the flatfile format of the input file
[hash_seq_ids](https://github.com/biologyguy/BuddySuite/wiki/SB-Hash-sequence-IDs) | -hsi | [hash length (int)] | Rename all identifiers to random hashes
[insert_seq](https://github.com/biologyguy/BuddySuite/wiki/SB-Insert-sequence) | -is | \<sequence\> \<location {front, rear, index (int)}\> | Insert a sequence at the desired location
[isoelectric_point](https://github.com/biologyguy/BuddySuite/wiki/SB-Isoelectric-point) | -ip | None | Calculate isoelectric points
[list_features](https://github.com/biologyguy/BuddySuite/wiki/SB-List-feature) | -lf | None | Print a pretty list of sequence annotations
[list_ids](https://github.com/biologyguy/BuddySuite/wiki/SB-List-IDs) | -li | [columns (int)] | Output list of sequence identifiers in one (default) or more columns
[lowercase](https://github.com/biologyguy/BuddySuite/wiki/SB-Lowercase) | -lc | None | Convert sequences to lowercase
[make_ids_unique](https://github.com/biologyguy/BuddySuite/wiki/SB-Make-ids-unique) | -miu | [separator (string)] [padding (int)] | Add a number at the end of replicate ids to make them unique
[map_features_nucl2prot](https://github.com/biologyguy/BuddySuite/wiki/SB-Map-features-nucl2prot) | -fn2p | None | Transfer annotations from cDNA/mRNA sequences onto protein sequences
[map_features_prot2nucl](https://github.com/biologyguy/BuddySuite/wiki/SB-Map-features-prot2nucl) | -fp2n | None | Transfer annotations from protein sequences onto cDNA/mRNA sequences
[merge](https://github.com/biologyguy/BuddySuite/wiki/SB-Merge) | -mrg | None | Group a sequence files together
[molecular_weight](https://github.com/biologyguy/BuddySuite/wiki/SB-Molecular-weight) | -mw | None | Computes the molecular weight of each sequence
[num_seqs](https://github.com/biologyguy/BuddySuite/wiki/SB-Number-of-sequences) | -ns | None | Counts how many sequences are present
[order_features_alphabetically](https://github.com/biologyguy/BuddySuite/wiki/SB-Order-features-alphabetically) | -ofa | ['rev'] | Change the output order of sequence features, based on sequence position
[order_features_by_position](https://github.com/biologyguy/BuddySuite/wiki/SB-Order-features-by-position) | -ofp | ['rev'] | Change the output order of sequence features, based on sequence position
[order_ids](https://github.com/biologyguy/BuddySuite/wiki/SB-Order-IDs) | -oi | ['rev'] | Sort all sequences by id in alpha-numeric order (reverse with 'rev')
[order_ids_randomly](https://github.com/biologyguy/BuddySuite/wiki/SB-Order-IDs-randomly) | -oir | None | Randomly reorder the position of records in the file
[prosite_scan](https://github.com/biologyguy/BuddySuite/wiki/SB-Prosite-scan)| -psc | None | Annotate a DNA, RNA or protein sequence using ExPASy PROSITE website
[pull_random_record](https://github.com/biologyguy/BuddySuite/wiki/SB-Pull-random-record) | -prr | [number (int)] | Extract random sequence(s)
[pull_records](https://github.com/biologyguy/BuddySuite/wiki/SB-Pull-records) | -pr | \<regex\> [regex ...]['full'][path] | Get all the records with ids containing a given string
[pull_record_ends](https://github.com/biologyguy/BuddySuite/wiki/SB-Pull-record-ends) | -pre | \<amount (int)\> | Get the ends of all sequences
[pull_records_with_feature](https://github.com/biologyguy/BuddySuite/wiki/SB-Pull-records-with-feature) | -prf | \<regex\> [regex ...] | Get all the records with feature names/IDs containing a given string
[purge](https://github.com/biologyguy/BuddySuite/wiki/SB-Purge) | -prg | \<Max BLAST bit-score (int)\> | Delete sequences with high similarity
[rename_ids](https://github.com/biologyguy/BuddySuite/wiki/SB-Rename-IDs) | -ri | \<regex\> \<subs (str)\> [num] ['store'] | Replace a pattern in IDs with a new string
[replace_subseq](https://github.com/biologyguy/BuddySuite/wiki/SB-Replace-subseq) | -rs | \<regex\> [regex ...] [replacement] | Replace a sequence pattern with something new
[reverse_complement](https://github.com/biologyguy/BuddySuite/wiki/SB-Reverse-complement) | -rc | None | Return reverse complement of nucleotide sequences
[reverse_transcribe](https://github.com/biologyguy/BuddySuite/wiki/SB-Reverse-transcribe) | -r2d | None | Convert RNA sequences to DNA
[screw_formats](https://github.com/biologyguy/BuddySuite/wiki/SB-Screw-formats) | -sf | \<new format\> | Change the file format to something else
[select_frame](https://github.com/biologyguy/BuddySuite/wiki/SB-Select-frame) | -sfr | \<frame {1, 2, 3}\> | Change the reading frame of sequences by deleting characters from the front
[shuffle_seqs](https://github.com/biologyguy/BuddySuite/wiki/SB-Shuffle-sequences) | -ss | None | Randomly reorder primary sequence
[translate](https://github.com/biologyguy/BuddySuite/wiki/SB-Translate) | -tr | None | Convert coding sequences into amino acid sequences
[translate6frames](https://github.com/biologyguy/BuddySuite/wiki/SB-Translate-6-frames) | -tr6 | None | Translate nucleotide sequences into all six reading frames
[transcribe](https://github.com/biologyguy/BuddySuite/wiki/SB-Transcribe) | -d2r | None | Convert DNA sequences to RNA
[transmembrane_domains](https://github.com/biologyguy/BuddySuite/wiki/SB-Transmembrane-domains) | -tmd | [Job ID] | Identify and annotate transmembrane domains using the TOPCONS web service
[uppercase](https://github.com/biologyguy/BuddySuite/wiki/SB-Uppercase) | -uc | None | Convert sequences to uppercase

### Modifying flags
*Flag* | *Brief Description*
------ | ----------
-f --format | Force read a [specific BioPython format](http://biopython.org/wiki/SeqIO#File_Formats). This _may_ allow you to use some of the tools on some formats not auto-read by SeqBuddy (no promises)
-i --in_place | Rewrites the FIRST input file with the final output. Be careful!
-k --keep_temp | Specify a directory to store files produced by an alignment tool (for generate_alignment)
-o --out_format | Specify the format you want the output returned in
-q --quiet | Suppress stderr messages (not fully implemented yet)