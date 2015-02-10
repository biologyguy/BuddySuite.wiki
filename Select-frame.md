## --select_frame, -sfr

### Description
Pick the frame you want the sequences in. Frame 1 is just the current frame, while 2 and 3 will shift the sequences over by 1 and 2, respecively. The only valid values are 1, 2, and 3.

### Example
#### input file: Mle-Panxα9.gb
    LOCUS       Mle-Panxα9              1203 bp    DNA              UNA 02-JAN-2015
    DEFINITION  cDNA - ML47742a.
    ACCESSION   Mle-Panxα9
    VERSION     Mle-Panxα9
    KEYWORDS    .
    SOURCE      
      ORGANISM  . . . .
                .
    FEATURES             Location/Qualifiers
         CDS             order(1..45,46..198,199..322,323..494,495..847,848..1203)
                         /label="ML47742a"
         TMD1            79..141
         TMD2            388..450
         TMD3            640..702
         TMD4            901..993
    ORIGIN
            1 atgttagaca tactttcaaa gtttaaagga gttactcctt ttaaaggtat aacgatagat
           61 gacgggtggg atcaactcaa tcggagtttt atgttcgtcc tgctcgttgt catgggaacg
          121 actgtcactg tccggcaata caccggcagt gtcatcagtt gtgacggctt caaaaagttt
          181 ggatccactt ttgcggagga ttactgttgg acccagggac tgtacacagt tttagaagga
          241 tatgaccaac ccagccaaaa tatcccttac ccaggcctcc ttccagacga ggcaccaccc
          301 tgtacaccag tcagactcaa ggacggtacg aggttaaagt gcccagaccc tgatcagttg
          361 ttgtcaccga cgcggatatc ccacctatgg taccagtggg tcccttttta cttctggttg
          421 gcggctgctg ccttcttcat gccctacctt ctgtacaaga attttggcat gggagatatc
          481 aagcctctcg tgagattact acacaatcca gtagaatcag accaggagtt aaagaagatg
          541 acagacaagg ctgcaacatg gctgttctac aagtttgacc tgtacatgag cgaacagtcg
          601 ctcctagcaa gtctcaccag aaaacacggt cttggtctat ccatggtctt tgtaaagatc
          661 ctatacgccg cagtgtcgtt cgggtgtttc ctcctgaccg ctgagatgtt ctcaattgga
          721 gattttaaaa cctatggatc agaatggatc aagaagttaa agttggaaga taatctagct
          781 acggaggaaa aggataaact ttttcctaag atggtggcat gtgaagtgaa acgctggggt
          841 gcatcaggta ttgaggagga acaagggatg tgtgtcctgg cccccaacgt aatcaaccaa
          901 tacctcttcc ttattctctg gttctgtctg gtattcgtga tgttctgcaa cattgtctcc
          961 atattcgcct ccctcatcaa gctcctcttc acctacggct cctaccgccg cctcctttcc
         1021 accgccttcc tgagggacga ctccgccatc aaacacatgt acttcaacgt ggggtcgtca
         1081 gggagattga tattgcacgt gctggcgaac aacaccgccc cgcgcgtctt cgaggacatc
         1141 ctgctgaccc tggcccccaa gctgatccaa cggaaactca gaggtaacgg aaaagctttg
         1201 tag
    //

#### usage
`$: sb Mle-Panxα9.gb -sfr 2`

#### output
    LOCUS       Mle-Panxα9              1202 bp    DNA              UNA 02-JAN-2015
    DEFINITION  cDNA - ML47742a.
    ACCESSION   Mle-Panxα9
    VERSION     Mle-Panxα9
    KEYWORDS    .
    SOURCE      
      ORGANISM  . . . .
                .
    FEATURES             Location/Qualifiers
         CDS             order(1..44,45..197,198..321,322..493,494..846,847..1202)
                         /label="ML47742a"
         TMD1            78..140
         TMD2            387..449
         TMD3            639..701
         TMD4            900..992
    ORIGIN
            1 tgttagacat actttcaaag tttaaaggag ttactccttt taaaggtata acgatagatg
           61 acgggtggga tcaactcaat cggagtttta tgttcgtcct gctcgttgtc atgggaacga
          121 ctgtcactgt ccggcaatac accggcagtg tcatcagttg tgacggcttc aaaaagtttg
          181 gatccacttt tgcggaggat tactgttgga cccagggact gtacacagtt ttagaaggat
          241 atgaccaacc cagccaaaat atcccttacc caggcctcct tccagacgag gcaccaccct
          301 gtacaccagt cagactcaag gacggtacga ggttaaagtg cccagaccct gatcagttgt
          361 tgtcaccgac gcggatatcc cacctatggt accagtgggt ccctttttac ttctggttgg
          421 cggctgctgc cttcttcatg ccctaccttc tgtacaagaa ttttggcatg ggagatatca
          481 agcctctcgt gagattacta cacaatccag tagaatcaga ccaggagtta aagaagatga
          541 cagacaaggc tgcaacatgg ctgttctaca agtttgacct gtacatgagc gaacagtcgc
          601 tcctagcaag tctcaccaga aaacacggtc ttggtctatc catggtcttt gtaaagatcc
          661 tatacgccgc agtgtcgttc gggtgtttcc tcctgaccgc tgagatgttc tcaattggag
          721 attttaaaac ctatggatca gaatggatca agaagttaaa gttggaagat aatctagcta
          781 cggaggaaaa ggataaactt tttcctaaga tggtggcatg tgaagtgaaa cgctggggtg
          841 catcaggtat tgaggaggaa caagggatgt gtgtcctggc ccccaacgta atcaaccaat
          901 acctcttcct tattctctgg ttctgtctgg tattcgtgat gttctgcaac attgtctcca
          961 tattcgcctc cctcatcaag ctcctcttca cctacggctc ctaccgccgc ctcctttcca
         1021 ccgccttcct gagggacgac tccgccatca aacacatgta cttcaacgtg gggtcgtcag
         1081 ggagattgat attgcacgtg ctggcgaaca acaccgcccc gcgcgtcttc gaggacatcc
         1141 tgctgaccct ggcccccaag ctgatccaac ggaaactcag aggtaacgga aaagctttgt
         1201 ag
    //