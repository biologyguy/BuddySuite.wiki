# --annotate, -ano

### Description
The GenBank and EMBL flat file formats allow for rich annotation of sequences within their [specification](http://www.insdc.org/files/feature_table.html). 

### Arguments
The first two arguments are required and their order matters. The remaining arguments are optional; `annotate` will automatically detect the order in which they are being passed in. 

#### New feature type ( _str_ )
Any feature type (or 'key') can be specified, but only 16 characters will be printed to GenBank/EMBL format. Furthermore, to comply with the strict GenBank/EMBL specification, you must select from a [set of approved feature keys](http://www.insdc.org/files/feature_table.html#7.2). A warning will be printed if choosing keys outside of the specification, which can be silenced with the -q flag.

#### Location ( _str_ )
The start and end positions of the new feature should be passed in as a single string in the format 'start-end'. If the feature is compound (e.g., the coding sequence within a whole gene), multiple locations can be combined into a single string in the format 'start1-end1,start2-end2,start3-end3,...'.

#### Strand ( _str_ )
**Optional**. If working with DNA, you can specify which strand the feature is on with the '+' (sense) or '-' (anti-sense) characters.

#### Qualifiers ( _str_ )
**Optional**. Qualifiers are additional information or sub-features. The number and length of qualifiers is not restricted, although each key in the [GenBank/EMBL specification](http://www.insdc.org/files/feature_table.html#7.2) has a set group of approved qualifiers. Qualifiers are represented in the form 'qualifier_name=information', and any number of qualifiers can be specified.

#### Specify records ( _regular expression_ )
**Optional**. Specify which sequence(s) the new feature should be applied to. The [pull_recs](https://github.com/biologyguy/BuddySuite/wiki/SB-Pull-records) function is used to get the subset of sequences that will be affected, and [regular expressions](https://docs.python.org/2/library/re.html) are understood. Multiple regular expressions can be passed in if desired.

**Type** (string): Specifies what kind of feature is being added.

**Location** (string, "s1-e1,s2-e2..."): Specifies where the feature is located. (Multiple locations makes a CompoundLocation) 

**Strand** (string, +/-): Specifies which strand the annotation applies to (none if omitted)

**Qualifiers** (string, "foo=bar,hello=world...): Adds qualifiers to the annotation (none if omitted)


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