# --map_features_dna2prot, -fd2p

### Description
Add a feature (annotation) to selected sequences.

The parameters are as follows:

**Type** (string): Specifies what kind of feature is being added.

**Location** (string, "s1-e1,s2-e2..."): Specifies where the feature is located. (Multiple locations makes a CompoundLocation) 

**Strand** (string, +/-): Specifies which strand the annotation applies to (none if omitted)

**Qualifiers** (string, "foo=bar,hello=world...): Adds qualifiers to the annotation (none if omitted)

**Pattern** (regex string): Specifies which sequences to annotate (all if omitted)


The Type and Location parameters are required, but the rest are optional. However, the arguments must still be inputted in the right order (this is a software limitation we cannot fix).

The default output format is genbank, but this can be overridden with the -o flag.

### Examples
#### Example 1
#### input file 1: Mle-Panxα4_cds.gb
    LOCUS       Mle-Panxα4              1275 bp    DNA              UNA 02-JAN-2015
    DEFINITION  cDNA and genomic - ML129317a.
    ACCESSION   Mle-Panxα4
    VERSION     Mle-Panxα4
    KEYWORDS    .
    SOURCE
      ORGANISM  . . .
                .
    FEATURES             Location/Qualifiers
         TMD1            82..144
         TMD2            391..453
         TMD3            643..705
         TMD4            913..1005
    ORIGIN
            1 atggttattg agctgctagc tggatacaaa ggtctgtccc cgtttaaaga cgcgactgtt
           61 gacgactcat gggaccaaat aaaccgatgt tacgtgttca tcgccatggt ggtgatgggt
          121 gctgtgacta caatgaggca atactctgga acattgattg catgtgacgg gttcacgaag
          181 ttccaccctc agtttgcaga agattactgc tggagcatag gaatgtacac ggtacgcgag
          241 gcctatgact tgcccagcag tatggttgca taccccggag tgataccctg ggatatgcct
          301 gcatgtgttc cacgtctcct gaagaacgga accaggacca aatgtggcag tgagaaggac
          361 gttatgccct cagagaaaat ctaccacttg tggtaccagt gggcaagttt ctacttctgg
          421 atagtggcta tactgtacta cgcgccgtat ataatgttca aacagttggg agggggagag
          481 tacaagcccc tgatcaagct actttgtctt gcgtctggat ctcctgaaca acagatgcag
          541 gacatccagg agcgtgtcgt caagtggctt ttcttcaggt ttaagaccta catattcgct
          601 aagggttact acgcgtggct acgtaaaaac agtttcagta tcgctatcgg cgtgacaaaa
          661 ttgtcctatc tcctgataac tatccttgtg ttctacttaa caggcttcat gttcgaatat
          721 ggctctaaca cgtggtaccg gtacggtgct gactggtacg gtaccagatt ctcctcgtac
          781 cacgaaacta acaactcaat cacactcaca aaggacatca tcttcccaaa gatggtagcg
          841 tgtgagatca agcgatgggg tccctcaggg attgaggttg agaccgctca gtgcgtactt
          901 gccccgaatg tgctctacca gtaccttttc ctctttactt ggtacctcct gatcgcggta
          961 ttcttcacta acctcatcag ttgtttcctc cacatttctg agatgttctt ctctaacggt
         1021 acgtacaaca ggatgataga tcaaggaatg ttgccagaca agcccagtta tcggtacgtc
         1081 ttcatgaaca ttggcgccgg tggcagagag atagtccaga ttctaacaga caattccaac
         1141 cccctcttgt ttagcaagat atttgacgat cttaccaatt tactaatcac tacttccaaa
         1201 aacgctgacg tcattgaaaa cctgtcgaag ttggattcct ccgtaattga actaggcagc
         1261 aaagactcaa tctaa
    //

#### usage
`$: sb Mle-Panxα4_cds.gb -af test 1-10,20-30 + foo=bar,hello=world`
    
#### output
    LOCUS       Mle-Panxα4              1275 bp    DNA              UNA 02-JAN-2015
    DEFINITION  cDNA and genomic - ML129317a.
    ACCESSION   Mle-Panxα4
    VERSION     Mle-Panxα4
    KEYWORDS    .
    SOURCE
      ORGANISM  . . .
                .
    FEATURES             Location/Qualifiers
         TMD1            82..144
         TMD2            391..453
         TMD3            643..705
         TMD4            913..1005
         test            complement(order(2..10,21..30))
                         /foo="bar"
                         /hello="world"
    ORIGIN
            1 atggttattg agctgctagc tggatacaaa ggtctgtccc cgtttaaaga cgcgactgtt
           61 gacgactcat gggaccaaat aaaccgatgt tacgtgttca tcgccatggt ggtgatgggt
          121 gctgtgacta caatgaggca atactctgga acattgattg catgtgacgg gttcacgaag
          181 ttccaccctc agtttgcaga agattactgc tggagcatag gaatgtacac ggtacgcgag
          241 gcctatgact tgcccagcag tatggttgca taccccggag tgataccctg ggatatgcct
          301 gcatgtgttc cacgtctcct gaagaacgga accaggacca aatgtggcag tgagaaggac
          361 gttatgccct cagagaaaat ctaccacttg tggtaccagt gggcaagttt ctacttctgg
          421 atagtggcta tactgtacta cgcgccgtat ataatgttca aacagttggg agggggagag
          481 tacaagcccc tgatcaagct actttgtctt gcgtctggat ctcctgaaca acagatgcag
          541 gacatccagg agcgtgtcgt caagtggctt ttcttcaggt ttaagaccta catattcgct
          601 aagggttact acgcgtggct acgtaaaaac agtttcagta tcgctatcgg cgtgacaaaa
          661 ttgtcctatc tcctgataac tatccttgtg ttctacttaa caggcttcat gttcgaatat
          721 ggctctaaca cgtggtaccg gtacggtgct gactggtacg gtaccagatt ctcctcgtac
          781 cacgaaacta acaactcaat cacactcaca aaggacatca tcttcccaaa gatggtagcg
          841 tgtgagatca agcgatgggg tccctcaggg attgaggttg agaccgctca gtgcgtactt
          901 gccccgaatg tgctctacca gtaccttttc ctctttactt ggtacctcct gatcgcggta
          961 ttcttcacta acctcatcag ttgtttcctc cacatttctg agatgttctt ctctaacggt
         1021 acgtacaaca ggatgataga tcaaggaatg ttgccagaca agcccagtta tcggtacgtc
         1081 ttcatgaaca ttggcgccgg tggcagagag atagtccaga ttctaacaga caattccaac
         1141 cccctcttgt ttagcaagat atttgacgat cttaccaatt tactaatcac tacttccaaa
         1201 aacgctgacg tcattgaaaa cctgtcgaag ttggattcct ccgtaattga actaggcagc
         1261 aaagactcaa tctaa
    //
