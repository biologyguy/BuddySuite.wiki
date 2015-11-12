## --generate_alignment, -ga

### Description
Generate a multiple sequence alignment using third party alignment tools. Basic default parameters are built into the wrapper for quick-and-dirty alignments, or you can refine the result by including further instructions. All necessary format conversions are handled by AlignBuddy and the output will be retuned in the same format as the input (unless over-ridden with the -o flag, as is normal). This is particularly useful if aligning sequences in a richly annotated format like GenBank, as the annotations are re-mapped back onto the new alignment at the end of the job.

As the job runs, any output the tool normally generates will be streamed to stderr for your reference (suppressible with the '-q' flag). If the tool generates files as part of its normal operation, these are sent to a temporary directory and deleted once AlignBuddy finishes the job. To save these files, use the '-k' flag to specify the directory they should be moved into.

### Supported Tools 
The following alignment programs are currently supported by AlignBuddy:

*Program* | *$PATH names *
------ | ----------
[MAFFT](http://mafft.cbrc.jp/alignment/software/)|mafft
[PRANK](http://wasabiapp.org/software/prank/prank_installation/)|prank
[PAGAN](http://wasabiapp.org/software/pagan/pagan_installation/)|pagan
[MUSCLE](http://www.drive5.com/muscle/downloads.htm)|muscle
[ClustalW2](http://www.clustal.org/clustal2/#Download)|clustal, clustalw, clustal2, or clustalw2
[ClustalOmega](http://www.clustal.org/omega/#Download)|clustalomega or clustalo

The binaries for these programs are not included with the BuddySuite, so must be installed separately and resolve as part of the system $PATH. AlignBuddy will attempt to run tools not officially supported, but please tread carefully if attempting this. It would be better to let us know if you are regularly using a non-supported tool; we can probably start supporting you.

### Examples
#### input file: Mnemiopsis_Panxs.gb
```genbank

```

#### Usage example 1
`$: alb Mnemiopsis_Panxs.gb -ga mafft`

#### Output 
```genbank

```
    
#### Usage example 2
`$: alb Mnemiopsis.fa -ga clustalomega -p '--iter=2' -o clustal`

#### Output 
```clustal

```                                                                
