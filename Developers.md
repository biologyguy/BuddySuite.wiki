The Buddy tools are structured so they can be used as importable modules as well as command line programs. If you wish to contribute to the project (and we'd love the help!), new features require five components:

1. A self contained function in the 'MAIN API FUNCTIONS' section that accepts a buddy object as input and (usually) returns a new buddy object as output.
2. An entry in the relevant 'flags' dictionary in the workshop/buddy_resources.py module (e.g., sb_flags for SeqBuddy). This is processed at runtime to populate argparse, which allows the function to be called from the command line.
3. Wrapper code in the 'COMMAND LINE LOGIC' section to handle command line calls.
4. Unit tests, written for py.test, that cover both the main API function and the command line logic.
5. A wiki page describing the command line component and including at least one use case

While we would prefer it if developers cover all five of these requirements for any new feature they create, we're definitely not going to turn people away! Don't be shy about asking for help if you need it. Each topic is fleshed out further below.

## Structure of BuddySuite modules
With the exception of DatabaseBuddy, all BuddySuite modules are sub-divided into the following sections

- [Header information](https://github.com/biologyguy/BuddySuite/wiki/Header-info)
- [Imports](https://github.com/biologyguy/BuddySuite/wiki/Imports)
    - Standard library packages
    - Third party packages
    - BuddySuite specific packages
- [Wish list](https://github.com/biologyguy/BuddySuite/wiki/Wish-list)
- [Change log](https://github.com/biologyguy/BuddySuite/wiki/Change-log)
- [Globals](https://github.com/biologyguy/BuddySuite/wiki/Globals)
- [Core buddy class](https://github.com/biologyguy/BuddySuite/wiki/Buddy-classes)
- [Helper functions](https://github.com/biologyguy/BuddySuite/wiki/Helper-functions)
- [Main API functions](https://github.com/biologyguy/BuddySuite/wiki/API-functions)
- [Command line UI](https://github.com/biologyguy/BuddySuite/wiki/Command-line-UI)
    - Internal functions
    - Command line logic



#### List of SeqBuddy dependencies

- blastcmd
- blastp
- blastn

#### List of AlignBuddy dependencies

- PAGAN
- PRANK
- mafft
- clustalw2
- clustal omega
- muscle

#### List of PhyloBuddy dependencies

- raxml
- phyml
- fasttree
- ETE version 3
- dendropy

The Buddy classes (i.e., SeqBuddy, AlignBuddy, etc) contain a number of core attributes and methods (see below), and act
 as a standardized input/output for all functions in the Suite. Instantiation of a buddy object is designed to be
 extremely flexible, as the detection and handling of most input types (stdin, file handles, file paths, list of
 SeqRecords, or plain text) are all cooked into the classes.

##### SeqBuddy
    sb_obj = SeqBuddy(_input, _in_format=None, _out_format=None, _alpha=None)

*Attribute* | *Description*
----------- | -------------
alpha | An IUPAC object from Bio.Alphabet (one of: IUPAC.protein, IUPAC.ambiguous_dna, or IUPAC.ambiguous_rna). Plain text representatives of each (e.g., 'dna', 'prot', 'protein', 'r') will be understood by the SeqBuddy \__init\__() method, or the alphabet will be guessed if not explicitly set.
in_format | The [flat file format](http://biopython.org/wiki/SeqIO#File_Formats) sequences are read from. If explicitly set, SeqBuddy will only attempt to read the file in the given format (returning no sequences if the wrong format is specified), otherwise it will guess the format.
out_format | Controls the format used when SeqBuddy objects are written. By default, this will be the same as in_format.
records | A list of Bio.SeqRecord objects.
 
*Method* | *Description*
-------- | -------------
to_dict() | Return a dictionary of everything in self.records using SeqRecord.id as keys
print() | Write all records to stdout using out_format
write(_file_path) | Write all records to file using out_format

##### AlignBuddy
    alb_obj = AlignBuddy(_input, _in_format=None, _out_format=None)

*Attribute* | *Description*
----------- | -------------
alpha | An IUPAC object from Bio.Alphabet, same as in SeqBuddy. The constructor does not accept this explicitly, it is guessed from the sequences in the alignment(s).
in_format | The [flat file format](http://biopython.org/wiki/AlignIO#File_Formats) sequences are read from. If explicitly set, AlignBuddy will only attempt to read the file in the given format (returning no alignments if the wrong format is specified), otherwise it will guess the format.
out_format | Controls the format used when AlignBuddy objects are written. By default, this will be the same as in_format.
alignments | A list of Bio.Align objects.
 
*Method* | *Description*
-------- | -------------
print() | Write all alignments to stdout using out_format
write(_file_path) | Write all alignments to file using out_format

##### PhyloBuddy
    pb_obj = PhyloBuddy(_input, _in_format=None, _out_format=None)

*Attribute* | *Description*
----------- | -------------
in_format | The format of incoming trees (Newick, NEXUS, or NeXML). If explicitly set, PhyloBuddy will only attempt to read the file in the given format (returning no trees if the wrong format is specified), otherwise it will guess the format.
out_format | Controls the format used when PhyloBuddy objects are written. By default, this will be the same as in_format.
trees | A list of dendropy.datamodel.treemodel.Tree objects.
 
*Method* | *Description*
-------- | -------------
print() | Write all trees to stdout using out_format
write(_file_path) | Write all trees to file using out_format
 
##### DbBuddy
    dbb_obj = DbBuddy(_input, _database=None, _out_format="summary")

Note: The core of DbBuddy is still under very active development, so expect weirdness or total inoperability.

*Attribute* | *Description*
----------- | -------------
search_terms | List of search terms used to query public databases
records | Dictionary of Record objects (not BioPython records!), using accession numbers as keys.
recycle_bin | Also a dictionary of records, but which have been filtered out of the main records dict (i.e., will not be output by print())
out_format | Controls the format used when DbBuddy objects are written. Valid formats include "summary", "full_summary", "ids", "accessions", and any of the supported [BioPython SeqIO](http://biopython.org/wiki/SeqIO#File_Formats) formats.
failures | A list of Failure objects. The Failure class is used to track issues encountered while communicating with the public databases.
databases | A list of databases that DbBuddy will query. Valid options include "all", "uniprot", "ensemble", "gb", and "refseq".
 
*Method* | *Description*
-------- | -------------
record_breakdown() | Return a dictionary with counts for 'full', 'partial', and 'accession' only records.
filter_records(regex) | Send any records not matched by 'regex' to 'recycle_bin'
restore_records(regex) | Send any records matching 'regex' from 'recycle_bin' back to 'records'
print(_num=0, quiet=False, columns=None, destination=None) | Write records to stdout or a path (set with \_destination). The number of records and the columns displayed can be set with their respective arguments.