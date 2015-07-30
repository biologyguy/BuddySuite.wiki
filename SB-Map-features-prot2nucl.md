## --map_features_prot2dna, -fp2d

### Description
Transfer protein feature annotations onto their corresponding nucleotide sequences. The nucleotide and amino acid files must be separate. 

SeqBuddy will throw a warning if it finds sequences in either file that are not also present in the other, but this can be silenced with the -q flag. 

The default output format is genbank, but this can be overridden with the -o flag.

### Examples
#### Example 1
#### input file 1: Mle-Panxα4_pep.gb
    LOCUS       Mle-Panxα4               425 aa                     UNA 02-JAN-2015
    DEFINITION  cDNA and genomic - ML129317a.
    ACCESSION   Mle-Panxα4
    VERSION     Mle-Panxα4
    KEYWORDS    .
    SOURCE
      ORGANISM  . . . .
                .
    FEATURES             Location/Qualifiers
         TMD1            28..48
         TMD2            131..151
         TMD3            215..235
         TMD4            305..335
    ORIGIN
            1 mviellagyk glspfkdatv ddswdqinrc yvfiamvvmg avttmrqysg tliacdgftk
           61 fhpqfaedyc wsigmytvre aydlpssmva ypgvipwdmp acvprllkng trtkcgsekd
          121 vmpsekiyhl wyqwasfyfw ivailyyapy imfkqlggge ykplikllcl asgspeqqmq
          181 diqervvkwl ffrfktyifa kgyyawlrkn sfsiaigvtk lsyllitilv fyltgfmfey
          241 gsntwyryga dwygtrfssy hetnnsitlt kdiifpkmva ceikrwgpsg ievetaqcvl
          301 apnvlyqylf lftwylliav fftnliscfl hisemffsng tynrmidqgm lpdkpsyryv
          361 fmnigaggre ivqiltdnsn pllfskifdd ltnllittsk nadvienlsk ldssvielgs
          421 kdsi*
    //
    
#### input file 2: Mle-Panxα4_cdna.fa
    >Mle-Panxα4 cDNA and genomic - ML129317a.
    ATGGTTATTGAGCTGCTAGCTGGATACAAAGGTCTGTCCCCGTTTAAAGACGCGACTGTT
    GACGACTCATGGGACCAAATAAACCGATGTTACGTGTTCATCGCCATGGTGGTGATGGGT
    GCTGTGACTACAATGAGGCAATACTCTGGAACATTGATTGCATGTGACGGGTTCACGAAG
    TTCCACCCTCAGTTTGCAGAAGATTACTGCTGGAGCATAGGAATGTACACGGTACGCGAG
    GCCTATGACTTGCCCAGCAGTATGGTTGCATACCCCGGAGTGATACCCTGGGATATGCCT
    GCATGTGTTCCACGTCTCCTGAAGAACGGAACCAGGACCAAATGTGGCAGTGAGAAGGAC
    GTTATGCCCTCAGAGAAAATCTACCACTTGTGGTACCAGTGGGCAAGTTTCTACTTCTGG
    ATAGTGGCTATACTGTACTACGCGCCGTATATAATGTTCAAACAGTTGGGAGGGGGAGAG
    TACAAGCCCCTGATCAAGCTACTTTGTCTTGCGTCTGGATCTCCTGAACAACAGATGCAG
    GACATCCAGGAGCGTGTCGTCAAGTGGCTTTTCTTCAGGTTTAAGACCTACATATTCGCT
    AAGGGTTACTACGCGTGGCTACGTAAAAACAGTTTCAGTATCGCTATCGGCGTGACAAAA
    TTGTCCTATCTCCTGATAACTATCCTTGTGTTCTACTTAACAGGCTTCATGTTCGAATAT
    GGCTCTAACACGTGGTACCGGTACGGTGCTGACTGGTACGGTACCAGATTCTCCTCGTAC
    CACGAAACTAACAACTCAATCACACTCACAAAGGACATCATCTTCCCAAAGATGGTAGCG
    TGTGAGATCAAGCGATGGGGTCCCTCAGGGATTGAGGTTGAGACCGCTCAGTGCGTACTT
    GCCCCGAATGTGCTCTACCAGTACCTTTTCCTCTTTACTTGGTACCTCCTGATCGCGGTA
    TTCTTCACTAACCTCATCAGTTGTTTCCTCCACATTTCTGAGATGTTCTTCTCTAACGGT
    ACGTACAACAGGATGATAGATCAAGGAATGTTGCCAGACAAGCCCAGTTATCGGTACGTC
    TTCATGAACATTGGCGCCGGTGGCAGAGAGATAGTCCAGATTCTAACAGACAATTCCAAC
    CCCCTCTTGTTTAGCAAGATATTTGACGATCTTACCAATTTACTAATCACTACTTCCAAA
    AACGCTGACGTCATTGAAAACCTGTCGAAGTTGGATTCCTCCGTAATTGAACTAGGCAGC
    AAAGACTCAATCTAA

#### usage
`$: sb Mle-Panxα4_cds.fa Mle-Panxα4_pep.gb -fp2d`
    
#### output
    LOCUS       Mle-Panxα4              1275 bp    DNA              UNK 01-JAN-1980
    DEFINITION  Mle-Panxα4 cDNA and genomic - ML129317a.
    ACCESSION   Mle-Panxα4
    VERSION     Mle-Panxα4
    KEYWORDS    .
    SOURCE      .
      ORGANISM  .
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

#### Example 2
#### input file 1: N-terminal_pep.gb
    LOCUS       Mle-Panxα3                66 aa                     UNA 02-JAN-2015
    DEFINITION  cDNA - ML036514a.
    ACCESSION   Mle-Panxα3
    VERSION     Mle-Panxα3
    KEYWORDS    .
    SOURCE
      ORGANISM  . . . . .
                .
    FEATURES             Location/Qualifiers
         CDS             order(1..50,51..66)
                         /modified_by="User"
         N-term          1..28
         TMD1            29..49
         ECL1            50..66
    ORIGIN
            1 mlllgslgti knlsifkdls lddwldqmnr tfmflllcfm gtivavsqyt gkniscdgft
           61 kfgedf
    
    //
    LOCUS       Mle-Panxα4                66 aa                     UNA 02-JAN-2015
    DEFINITION  cDNA and genomic - ML129317a.
    ACCESSION   Mle-Panxα4
    VERSION     Mle-Panxα4
    KEYWORDS    .
    SOURCE
      ORGANISM  . . . . .
                .
    FEATURES             Location/Qualifiers
         N-Term          1..27
         TMD1            28..48
         ECL1            49..66
    ORIGIN
            1 mviellagyk glspfkdatv ddswdqinrc yvfiamvvmg avttmrqysg tliacdgftk
           61 fhpqfa
    //

#### input file 2: Mle-Panxα3.fa
    >Mle-Panxα3 cDNA - ML036514a.
    ATGTTGTTGCTCGGCTCACTCGGAACGATCAAGAACTTGAGCATCTTCAAAGACCTGTCC
    TTGGACGACTGGCTGGATCAGATGAACAGGACCTTCATGTTTCTACTGCTCTGTTTCATG
    GGAACAATTGTCGCCGTTAGTCAGTACACTGGTAAAAACATATCTTGCGATGGCTTTACG
    AAGTTCGGAGAAGATTTCTCGCAAGACTACTGCTGGACCCAGGGCTTGTACACGATTAAA
    GAAGCGTACGACTTGCCCGAGTCCCAGATCCCGTATCCTGGGATTATCCCTGAAAACGTG
    CCGGCATGTAGAGAGCACGCTCTGAAAAACGGAGGAAAGATAGTCTGCCCTCCTGAAGAT
    CAAGTGAAGCCCCTGACCCGGGCTCGACATCTCTGGTACCAGTGGATACCTTTCTACTTC
    TGGGTGATAGCTCCAGTCTTCTATCTCCCTTACATGTTTGTGAAAAGGATGGGACTTGAC
    AGAATGAAACCTCTGTTGAAGATCATGAGCGACTACTACCACTGCACTACAGAGACACCT
    TCAGAGGAGATAATAGTGAAGTGTGCAGACTGGGTATACAACAGTATAGTAGACAGGCTG
    TCAGAGGGCAGCAGCTGGACAAGCTGGAGAAACAGACACGGTCTTGGTCTGGCTGTCTTG
    GTCAGCAAGTTCATGTATCTCGGAGGTAGTGTCCTCGTCATGATGATGACCACTCTCATG
    TTCCAGGTTGGTGATTTCAAGACGTACGGTATAGAGTGGTTGAGGCAGTTCCCTAATCCA
    GAAAACTATTCGACCTCAGTTAAACACAAACTATTCCCCAAAATGGTAGCCTGTGAGATA
    AAACGATGGGGCACTACCGGGCTAGAAGAGGAGAATGGAATGTGTGTCCTTGCCCCGAAT
    GTCATCTACCAGTACATTTTTCTAATCATGTGGTTCGCTCTAGCCATCACCATATGCACC
    AACTTCGGCAACATATTTTTCTATCTCTTCAAGCTGACAGCCACTAGATACACTTACAAC
    AAATTGGTGGCCACAGGACATTTCTCCCACAAGCACCCAGGTTGGAAGTTCATGTACTAC
    CGGATTGGGACGTCAGGTCGCGTTCTCCTGAACATTGTCGCTCAAAACACGAACCCTATC
    ATTTTCGGGGCTATCATGGAAAAACTGACACCTTCAGTCATTAAGCATTTGAGGATAGGT
    CACGTGCCCGGGGAGTATTTAACGGACCCAGCATAG

#### usage
`$: sb Mle-Panxα3.fa N-terminal_pep.gb -fp2d`
    
#### output
    Warning: Mle-Panxα4 is in the protein file, but not in the cDNA file
    
    LOCUS       Mle-Panxα3              1236 bp    DNA              UNK 01-JAN-1980
    DEFINITION  Mle-Panxα3 cDNA - ML036514a.
    ACCESSION   Mle-Panxα3
    VERSION     Mle-Panxα3
    KEYWORDS    .
    SOURCE      .
      ORGANISM  .
                .
    FEATURES             Location/Qualifiers
         CDS             order(1..198,1..198)
                         /label="ML036514a"
         N-term          1..84
         TMD1            85..147
         ECL1            148..198
    ORIGIN
            1 atgttgttgc tcggctcact cggaacgatc aagaacttga gcatcttcaa agacctgtcc
           61 ttggacgact ggctggatca gatgaacagg accttcatgt ttctactgct ctgtttcatg
          121 ggaacaattg tcgccgttag tcagtacact ggtaaaaaca tatcttgcga tggctttacg
          181 aagttcggag aagatttctc gcaagactac tgctggaccc agggcttgta cacgattaaa
          241 gaagcgtacg acttgcccga gtcccagatc ccgtatcctg ggattatccc tgaaaacgtg
          301 ccggcatgta gagagcacgc tctgaaaaac ggaggaaaga tagtctgccc tcctgaagat
          361 caagtgaagc ccctgacccg ggctcgacat ctctggtacc agtggatacc tttctacttc
          421 tgggtgatag ctccagtctt ctatctccct tacatgtttg tgaaaaggat gggacttgac
          481 agaatgaaac ctctgttgaa gatcatgagc gactactacc actgcactac agagacacct
          541 tcagaggaga taatagtgaa gtgtgcagac tgggtataca acagtatagt agacaggctg
          601 tcagagggca gcagctggac aagctggaga aacagacacg gtcttggtct ggctgtcttg
          661 gtcagcaagt tcatgtatct cggaggtagt gtcctcgtca tgatgatgac cactctcatg
          721 ttccaggttg gtgatttcaa gacgtacggt atagagtggt tgaggcagtt ccctaatcca
          781 gaaaactatt cgacctcagt taaacacaaa ctattcccca aaatggtagc ctgtgagata
          841 aaacgatggg gcactaccgg gctagaagag gagaatggaa tgtgtgtcct tgccccgaat
          901 gtcatctacc agtacatttt tctaatcatg tggttcgctc tagccatcac catatgcacc
          961 aacttcggca acatattttt ctatctcttc aagctgacag ccactagata cacttacaac
         1021 aaattggtgg ccacaggaca tttctcccac aagcacccag gttggaagtt catgtactac
         1081 cggattggga cgtcaggtcg cgttctcctg aacattgtcg ctcaaaacac gaaccctatc
         1141 attttcgggg ctatcatgga aaaactgaca ccttcagtca ttaagcattt gaggataggt
         1201 cacgtgcccg gggagtattt aacggaccca gcatag
    //