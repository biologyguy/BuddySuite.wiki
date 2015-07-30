## --alphabet, -ga

### Description
Auto-detect and return the sequence type from each input file. DNA, RNA, and protein are currently supported.

### Example
#### input directory:
    ~/test_files$: ls
    Mnemiopsis_cds.gb    Dre.nex          align.st    temp.gb
    Mnemiopsis_cds.fa    N-terms.gb       fastq.txt   
    Mnemiopsis_pep.gb    N-terms_pep.txt  temp.fa
#### usage
`$: sb ./* -ga`

#### output
    Mnemiopsis_cds.gb	-->	dna
    Mnemiopsis_cds.fa	-->	dna
    Mnemiopsis_pep.gb	-->	prot
    Dre.nex				-->	prot
    N-terms.gb			-->	dna
    N-terms_pep.fa		-->	prot
    align.st			-->	rna
    fastq.txt			-->	dna
    temp.fa				-->	prot
    temp.gb				-->	rna