## --count_codons, -cc

### Description
Returns a list of residues and their frequencies for each sequence in the file.

### Examples
#### Example 1
##### input file: Mnemiopsis_cds.fa
    >Mle-Panxα9 cDNA - ML47742a.
    atgttagacatactttcaaagtttaaaggagttactccttttaaaggtataacgatagat
    gacgggtgggatcaactcaatcggagttttatgttcgtcctgctcgttgtcatgggaacg
    actgtcactgtccggcaatacaccggcagtgtcatcagttgtgacggcttcaaaaagttt
    ggatccacttttgcggaggattactgttggacccagggactgtacacagttttagaagga
    tatgaccaacccagccaaaatatcccttacccaggcctccttccagacgaggcaccaccc
    tgtacaccagtcagactcaaggacggtacgaggttaaagtgcccagaccctgatcagttg
    ttgtcaccgacgcggatatcccacctatggtaccagtgggtccctttttacttctggttg
    gcggctgctgccttcttcatgccctaccttctgtacaagaattttggcatgggagatatc
    aagcctctcgtgagattactacacaatccagtagaatcagaccaggagttaaagaagatg
    acagacaaggctgcaacatggctgttctacaagtttgacctgtacatgagcgaacagtcg

##### usage example 1
`$: sb Mnemiopsis_cds.fa -cc`

##### output 
    #### Mle-Panxα9 ####
    Codon	Amino Acid	Num	Percent
    AAA	K	3	1.5
    AAG	K	10	5.0
    AAT	N	4	2.0
    ACA	T	4	2.0
    ACC	T	2	1.0
    ACG	T	4	2.0
    ACT	T	4	2.0
    AGA	R	2	1.0
    AGC	S	2	1.0
    AGG	R	1	0.5
    AGT	S	3	1.5
    ATA	I	4	2.0
    ATC	I	3	1.5
    ATG	M	7	3.5
    CAA	Q	4	2.0
    CAC	H	2	1.0
    CAG	Q	5	2.5
    CCA	P	6	3.0
    CCC	P	3	1.5
    CCG	P	1	0.5
    CCT	P	5	2.5
    CGG	R	3	1.5
    CTA	L	2	1.0
    CTC	L	5	2.5
    CTG	L	5	2.5
    CTT	L	3	1.5
    GAA	E	3	1.5
    GAC	D	10	5.0
    GAG	E	3	1.5
    GAT	D	5	2.5
    GCA	A	2	1.0
    GCC	A	1	0.5
    GCG	A	2	1.0
    GCT	A	3	1.5
    GGA	G	6	3.0
    GGC	G	4	2.0
    GGG	G	1	0.5
    GGT	G	2	1.0
    GTA	V	1	0.5
    GTC	V	7	3.5
    GTG	V	1	0.5
    GTT	V	3	1.5
    TAC	Y	10	5.0
    TAT	Y	1	0.5
    TCA	S	3	1.5
    TCC	S	2	1.0
    TCG	S	1	0.5
    TGC	C	1	0.5
    TGG	W	6	3.0
    TGT	C	3	1.5
    TTA	L	5	2.5
    TTC	F	6	3.0
    TTG	L	3	1.5
    TTT	F	8	4.0