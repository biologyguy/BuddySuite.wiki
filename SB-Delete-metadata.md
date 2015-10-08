## --delete_metadata, -dm

### Description
Strip all information from the sequences (except id). This includes things like feature locations and descriptors (e.g., taxa, publication citations, etc...)

### Example
#### Input file: Mle-Panxα2.gb
    LOCUS       Mle-Panxα2              1314 bp    DNA              UNA 02-JAN-2015
    DEFINITION  cDNA - ML25998a.
    ACCESSION   Mle-Panxα2
    VERSION     Mle-Panxα2
    KEYWORDS    .
    SOURCE
      ORGANISM  . . .
                .
    FEATURES             Location/Qualifiers
         CDS             order(1..144,145..307,308..555,556..688,689..810,811..1314)
                         /modified_by="User"
                         /created_by="User"
                         /label
         TMD1            85..147
         splice_donor    298..307
                         /created_by="User"
                         /label="Donor"
         TMD2            421..483
         splice_acceptor complement(495..504)
                         /created_by="User"
                         /label="Acceptor"
         TMD3            682..744
         TMD4            931..1023
    ORIGIN
            1 atggtattgg atctcatttc tggaagcttg aatggctttt taaagatcaa gtcagttagc
           61 atcgacgatc agtgggacca gattaacaga acctatttgg tcatgttttg tattttatct
          121 ggtacaatca tgacctttaa acagaattta ggatcaataa tacactgtat atcggatgca
          181 agaggcgacg acagttcgtt tgcggatgct catgcgacat ttgtgcaaga ctattgtgct
          241 gctcaagggc tgtacacttt aaaagaagtg tatgacaagt cttggccaga tgaaattcct
          301 tacccaggta ttctccaaat gaaaacaatc ggttgtttcc cggggagaca gttcaaaaac
          361 ggaaccccca tccagtgccc ggacgagaaa gatctgaaac ccttcacaac ggtctatcat
          421 gtctggtaca tgttcgtacc gttctacttc tgcgctgttg gcatcgcttt ttacttcccc
          481 tacacggttt tcagacacct cagcggcatc tacgacatca agcctatgtt gaacagcctt
          541 gccctcgaca ttggggccta cacggaggag gacataagtc gacgtataga caatgtctcg
          601 aggtggttgt acatcaagtt ggatccctac atgaacaaca tgcttcctta tactcagata
          661 gttcacaaac attccatctt ttacacggtg atgttggtga aggtgatgta cctagctacc
          721 agtgtttcta ttttttacgc cactcaccgg atattcgacc aaggaaactt tgcactctac
          781 ggatacgatg ttctaatgag cataccacag gaaacaagct ataaagtgat ggacacaatc
          841 ttccctaaaa tggttggctg tgagatcaac atgtggggcc ggactggcga acagagcgaa
          901 tctcttctgt gtgtcctccc tcaaaacatc ggcaaccaat acttcttcct tatattctgg
          961 tttctcctga ttctcaccat actttccaac tgtatctctg taatagtgac catattcaga
         1021 tttatattcg ttagtgggag ctacaaaagg ttcctggcta ccagcctctt gaatcacgaa
         1081 gaacgataca agctggtgtt tacacatgtc ggcacgactg gaagatacat tttactgctc
         1141 tgtgccgatc atagcaaccc caaaatattc gaggatcttc tagagatcgt ctgttccctt
         1201 ctcatagcaa actatcacaa aagaaagagg agtcgggata agggacacag tcgagcggag
         1261 ggggtaggga ctaaagggcg acacggtctg tcttttgtgg actcaaccgt gtga
    //

#### Usage example
`$: sb Mle-Panxα2.gb -dm`

#### Output
    LOCUS       Mle-Panxα2              1314 bp    DNA              UNK 01-JAN-1980
    DEFINITION
    ACCESSION   Mle-Panxα2
    VERSION     Mle-Panxα2
    KEYWORDS    .
    SOURCE      .
      ORGANISM  .
                .
    FEATURES             Location/Qualifiers
    ORIGIN
            1 atggtattgg atctcatttc tggaagcttg aatggctttt taaagatcaa gtcagttagc
           61 atcgacgatc agtgggacca gattaacaga acctatttgg tcatgttttg tattttatct
          121 ggtacaatca tgacctttaa acagaattta ggatcaataa tacactgtat atcggatgca
          181 agaggcgacg acagttcgtt tgcggatgct catgcgacat ttgtgcaaga ctattgtgct
          241 gctcaagggc tgtacacttt aaaagaagtg tatgacaagt cttggccaga tgaaattcct
          301 tacccaggta ttctccaaat gaaaacaatc ggttgtttcc cggggagaca gttcaaaaac
          361 ggaaccccca tccagtgccc ggacgagaaa gatctgaaac ccttcacaac ggtctatcat
          421 gtctggtaca tgttcgtacc gttctacttc tgcgctgttg gcatcgcttt ttacttcccc
          481 tacacggttt tcagacacct cagcggcatc tacgacatca agcctatgtt gaacagcctt
          541 gccctcgaca ttggggccta cacggaggag gacataagtc gacgtataga caatgtctcg
          601 aggtggttgt acatcaagtt ggatccctac atgaacaaca tgcttcctta tactcagata
          661 gttcacaaac attccatctt ttacacggtg atgttggtga aggtgatgta cctagctacc
          721 agtgtttcta ttttttacgc cactcaccgg atattcgacc aaggaaactt tgcactctac
          781 ggatacgatg ttctaatgag cataccacag gaaacaagct ataaagtgat ggacacaatc
          841 ttccctaaaa tggttggctg tgagatcaac atgtggggcc ggactggcga acagagcgaa
          901 tctcttctgt gtgtcctccc tcaaaacatc ggcaaccaat acttcttcct tatattctgg
          961 tttctcctga ttctcaccat actttccaac tgtatctctg taatagtgac catattcaga
         1021 tttatattcg ttagtgggag ctacaaaagg ttcctggcta ccagcctctt gaatcacgaa
         1081 gaacgataca agctggtgtt tacacatgtc ggcacgactg gaagatacat tttactgctc
         1141 tgtgccgatc atagcaaccc caaaatattc gaggatcttc tagagatcgt ctgttccctt
         1201 ctcatagcaa actatcacaa aagaaagagg agtcgggata agggacacag tcgagcggag
         1261 ggggtaggga ctaaagggcg acacggtctg tcttttgtgg actcaaccgt gtga
    //
