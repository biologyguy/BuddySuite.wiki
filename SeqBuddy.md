<p align="center"><img src="https://raw.githubusercontent.com/biologyguy/BuddySuite/master/images/SeqBuddy-logo.gif" width=40%/></p>
___
## A friend to take care of your sequence files 
SeqBuddy is a command line program and Python3 API for quickly and easily reading, writing, analyzing, and manipulating sequence files in common formats including FASTA, GenBank, and NEXUS. There is an emphasis on simplicity and interoperability, as formats are automatically detected and input can be file paths or handles, pipes, or even plain text typed right into your terminal window. The SeqBuddy tools can be broadly grouped into two classes; tools that manipulate your data and return a new sequence file and tools that perform some analysis and return a non-sequence result. Each of the 50+ tools currently implemented in the command line UI have been documented in these wiki-pages, including use cases to demonstrate the tools in action. The flags chosen are hopefully rational, and care has been taken to minimize the number of positional arguments to make the learning curve as shallow as possible.

## Command line sequence manipulation tools
### Modifying flags
*Flag* | *Brief Description*
------ | ----------
-o --out_format | Specify the format you want the output returned in.
-i --in_place | Rewrites the FIRST input file with the final output. Be careful!
-p --params | Some functions can be uniquely modified by -p; see function for details.
-q --quiet | Suppress stderr messages (not fully implemented yet).
-f --format | Force read a [specific BioPython format](http://biopython.org/wiki/SeqIO#File_Formats). This may allow you to use some of the tools on some formats not auto-read by SeqBuddy, but no promises.

### Functions
*Function* | *Flag* | *Parameters* | *Brief Description*
---------- | -------- | ---------- | ----------
[clean_seq](https://github.com/biologyguy/BuddySuite/wiki/SB-Clean-sequence) | -cs | None | Strip out non-sequence characters, such as stops (*) and gaps (-)
[uppercase](https://github.com/biologyguy/BuddySuite/wiki/SB-Uppercase) | -uc | None | Convert all sequences to uppercase
[lowercase](https://github.com/biologyguy/BuddySuite/wiki/SB-Lowercase) | -lc | None | Convert all sequences to lowercase
[delete_metadata](https://github.com/biologyguy/BuddySuite/wiki/SB-Delete-metadata) | -dm | None | Remove meta-data from file (only id is retained)
[raw_seq](https://github.com/biologyguy/BuddySuite/wiki/SB-Raw-sequence) | -rs | None | Return line break separated sequences
[translate](https://github.com/biologyguy/BuddySuite/wiki/SB-Translate) | -tr | None | Convert coding sequences into amino acid sequences
[select_frame](https://github.com/biologyguy/BuddySuite/wiki/SB-Select-frame) | -sfr | \<frame (1, 2, or 3)\> | Change the reading from of sequences by deleting characters off of the front
[translate6frames](https://github.com/biologyguy/BuddySuite/wiki/SB-Translate-6-frames) | -tr6 | None | Translate nucleotide sequences into all six reading frames
[back_translate](https://github.com/biologyguy/BuddySuite/wiki/SB-Back-translate) | -btr | None | Convert amino acid sequences into codons. Select mode/species with -p flag \['random', 'optimized'\] \['human', 'mouse', 'yeast', 'ecoli'\]
[transcribe](https://github.com/biologyguy/BuddySuite/wiki/SB-Transcribe) | -d2r | None | Convert DNA sequences to RNA
[back_transcribe](https://github.com/biologyguy/BuddySuite/wiki/SB-Back-transcribe) | -r2d | None | Convert RNA sequences to DNA
[complement](https://github.com/biologyguy/BuddySuite/wiki/SB-Complement) | -cmp | None | Return complement of nucleotide sequence
[reverse_complement](https://github.com/biologyguy/BuddySuite/wiki/SB-Reverse-complement) | -rc | None | Return reverse complement of nucleotide sequence
[list_ids](https://github.com/biologyguy/BuddySuite/wiki/SB-List-IDs) | -li | <columns(int)> optional | Output all the sequence identifiers in a file. Supply an integer value to organize IDs into that many columns.
[num_seqs](https://github.com/biologyguy/BuddySuite/wiki/SB-Number-of-sequences) | -ns | None | Counts how many sequences are present in an input file
[ave_seq_length](https://github.com/biologyguy/BuddySuite/wiki/SB-Average-sequence-length) | -asl | None | Find the average length of all sequences in an input file
[concat_seqs](https://github.com/biologyguy/BuddySuite/wiki/SB-Concatinate-sequences) | -cts | None | Concatenate a bunch of sequences into a single solid string
[map_features_dna2prot](https://github.com/biologyguy/BuddySuite/wiki/SB-Map-features-nucl2prot) | -fd2p | None | Take the features annotated onto cDNA sequences and map to protein sequences. Both a protein and cDNA file must be passed in
[map_features_prot2dna](https://github.com/biologyguy/BuddySuite/wiki/SB-Map-features-prot2nucl) | -fp2d | None | Take the features annotated onto protein sequences and map to cDNA sequences. Both a protein and cDNA file must be passed in
[rename_ids](https://github.com/biologyguy/BuddySuite/wiki/SB-Rename-IDs) | -ri | \<regex pattern\> \<subst string\> | Replace some pattern in ids with something else.
[combine_features](https://github.com/biologyguy/BuddySuite/wiki/SB-Combine-features) | -cf | None | Takes the features in two files and combines them for each sequence
[order_ids_randomly](https://github.com/biologyguy/BuddySuite/wiki/SB-Order-IDs-randomly) | -oir | None | Randomly reorder the position of records in the file
[order_ids](https://github.com/biologyguy/BuddySuite/wiki/SB-Order-IDs) | -oi | None | Sort all sequences by id in alpha-numeric order. Use -p 'rev' for reverse order.
[order_features_by_position](https://github.com/biologyguy/BuddySuite/wiki/SB-Order-features-by-position) | -ofp | None | Change the output order of sequence features, based on sequence position
[order_features_alphabetically](https://github.com/biologyguy/BuddySuite/wiki/SB-Order-features-alphabetically) | -ofa | None | Change the output order of sequence features, based on sequence position
[screw_formats](https://github.com/biologyguy/BuddySuite/wiki/SB-Screw-formats) | -sf | \<new format\> | Change the file format to something else
[hash_seq_ids](https://github.com/biologyguy/BuddySuite/wiki/SB-Hash-sequence-IDs) | -hsi | None | Rename all the identifiers in a sequence list to a 10 character hash
[pull_records](https://github.com/biologyguy/BuddySuite/wiki/SB-Pull-records) | -pr | \<regex pattern\> | Get all the records with ids containing a given string
[pull_random_record](https://github.com/biologyguy/BuddySuite/wiki/SB-Pull-random-record) | -prr | None | Extract random sequences. Use the -p flag to increase the number of sequences returned
[pull_record_ends](https://github.com/biologyguy/BuddySuite/wiki/SB-Pull-record-ends) | -pre | \<amount (int)\> \<'front'\|'rear'\> | Get the ends (front or rear) of all sequences in a file
[extract_region](https://github.com/biologyguy/BuddySuite/wiki/SB-Extract-region) | -er | \<start (int)\> \<end (int)\> | Pull out sub-sequences
[delete_records](https://github.com/biologyguy/BuddySuite/wiki/SB-Delete-records) | -dr | \<regex pattern(s)\> | Remove records from a file. The deleted IDs are sent to stderr
[delete_small](https://github.com/biologyguy/BuddySuite/wiki/SB-Delete-small) | -dlg | \<threshold (int)\> | Delete sequences with length above threshold
[delete_large](https://github.com/biologyguy/BuddySuite/wiki/SB-Delete-large) | -dsm | \<threshold (int)\> | Delete sequences with length below threshold
[delete_features](https://github.com/biologyguy/BuddySuite/wiki/SB-Delete-features) | -df | \<regex pattern(s)\> | Remove specified features from all records
[delete_repeats](https://github.com/biologyguy/BuddySuite/wiki/SB-Delete-repeats) | -drp | None | Strip repeat records (ids and/or identical sequences)
[find_repeats](https://github.com/biologyguy/BuddySuite/wiki/SB-Find-repeats) | -frp | None | Identify whether a file contains repeat sequences and/or sequence ids
[merge](https://github.com/biologyguy/BuddySuite/wiki/SB-Merge) | -mg | None | Group a bunch of seq files together
[blast](https://github.com/biologyguy/BuddySuite/wiki/SB-BLAST) | -bl | \<BLAST database\> | BLAST your sequence file using common blast settings, return the hits from blastdb
[bl2seq](https://github.com/biologyguy/BuddySuite/wiki/SB-Blast-2-seqs) | -bl2s | None | All-by-all blast among sequences using bl2seq. Only Returns top hit from each search
[purge](https://github.com/biologyguy/BuddySuite/wiki/SB-Purge) | -prg | \<Max BLAST bit-score (int)\> | Delete sequences with high similarity
[split_by_taxa](https://github.com/biologyguy/BuddySuite/wiki/SB-Split-by-taxa) | -sbt | \<split char (s)\>, \<out dir (s)\> | Removes all sequences that do not contain a specific taxa in their ID.
[find_restriction_sites](https://github.com/biologyguy/BuddySuite/wiki/SB-Find-restriction-sites) | -sbt | \<commercial (s)\>, \<num_cuts (int)\>| Returns a dictionary of all of the restriction sites and their indices for each sequence in the file. 
[find_pattern](https://github.com/biologyguy/BuddySuite/wiki/SB-Find-pattern) | -fp | \<regex pattern(s)\> | Search for subsequences. Returns the start positions of all matches.  
[molecular_weight](https://github.com/biologyguy/BuddySuite/wiki/SB-Molecular-weight) | -mw | None | Computes the molecular weight of all of the sequences found in the input file.
[isoelectric_point](https://github.com/biologyguy/BuddySuite/wiki/SB-Isoelectric-point) | -ip | None | Returns a list of isoelectric points for each protein sequence in the file.
[find_CpG](https://github.com/biologyguy/BuddySuite/wiki/SB-Find-CpG) | -fcpg | None | Predict regions under strong purifying selection based on high CpG content.
[shuffle_seqs](https://github.com/biologyguy/BuddySuite/wiki/SB-Shuffle-sequences) | -ss | None | Shuffles the letters in all the sequences.
[insert_seq](https://github.com/biologyguy/BuddySuite/wiki/SB-Insert-sequence) | -is | \<sequence\> \<location (start, end, int index)\> | Insert a sequence at the desired location.
[count_residues](https://github.com/biologyguy/BuddySuite/wiki/SB-Count-residues) | -cr | None | Generate a table of sequence compositions.
[count_codons](https://github.com/biologyguy/BuddySuite/wiki/SB-Count-codons) | -cc | None | Return codon frequency statistics.
[list_features](https://github.com/biologyguy/BuddySuite/wiki/SB-List-feature) | -lf | None | Return a dictionary mapping sequence IDs to features.
[add_feature](https://github.com/biologyguy/BuddySuite/wiki/SB-Add-feature) | -af | <name>, \<location (start1-end1,start2-end2...)\>, \<strand (+|-)\>, \<qualifiers (foo=bar,hello=world...)\>, \<regex_pattern\> | Add a feature (annotation) to selected sequences.
[split_to_file](https://github.com/biologyguy/BuddySuite/wiki/SB-Split-to-file) | -stf | None | Generate a table of sequence compositions.
[guess_alphabet](https://github.com/biologyguy/BuddySuite/wiki/SB-Guess-alphabet) | -ga | None | Return the alphabet type found in the input file
[guess_format](https://github.com/biologyguy/BuddySuite/wiki/SB-Guess-format) | -gf | None | Guess the flatfile format of the input file

