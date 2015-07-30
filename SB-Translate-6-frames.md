## --translate6frames, -tr6

### Description
Translate nucleotide sequences into all six reading frames.

### Example
#### input file: sequence.gb
    LOCUS       Unknown_EST              300 bp    DNA              UNA 02-JAN-2015
    DEFINITION  cDNA - ML47742a.
    ACCESSION   Unknown_EST
    VERSION     Unknown_EST
    KEYWORDS    .
    SOURCE      
      ORGANISM  . . . . . .
                .
    FEATURES             Location/Qualifiers
         CDS             order(1..45,46..198,199..300)
                         /label="ML47742a"
         TMD1            79..141
    ORIGIN
            1 atgttagaca tactttcaaa gtttaaagga gttactcctt ttaaaggtat aacgatagat
           61 gacgggtggg atcaactcaa tcggagtttt atgttcgtcc tgctcgttgt catgggaacg
          121 actgtcactg tccggcaata caccggcagt gtcatcagtt gtgacggctt caaaaagttt
          181 ggatccactt ttgcggagga ttactgttgg acccagggac tgtacacagt tttagaagga
          241 tatgaccaac ccagccaaaa tatcccttac ccaggcctcc ttccagacga ggcaccaccc
    //


#### usage
`$: sb sequence.gb -tr6`

#### output
    LOCUS       Unknown_EST              100 aa                     UNA 02-JAN-2015
    DEFINITION  cDNA - ML47742a.
    ACCESSION   Unknown_EST_f1
    VERSION     Unknown_EST_f1
    KEYWORDS    .
    SOURCE      
      ORGANISM  . . . . . . .
                .
    FEATURES             Location/Qualifiers
         CDS             order(1..15,16..66,67..100)
                         /label="ML47742a"
         TMD1            27..47
    ORIGIN
            1 mldilskfkg vtpfkgitid dgwdqlnrsf mfvllvvmgt tvtvrqytgs viscdgfkkf
           61 gstfaedycw tqglytvleg ydqpsqnipy pgllpdeapp
    //
    LOCUS       Unknown_EST               99 aa                     UNA 02-JAN-2015
    DEFINITION  cDNA - ML47742a.
    ACCESSION   Unknown_EST_f2
    VERSION     Unknown_EST_f2
    KEYWORDS    .
    SOURCE      
      ORGANISM  . . . . . . .
                .
    FEATURES             Location/Qualifiers
         CDS             order(1..14,15..65,66..99)
                         /label="ML47742a"
         TMD1            26..46
    ORIGIN
            1 c*tyfqslke llllkv*r*m tgginsigvl csscslswer lslsgntpav ssvvtasksl
           61 dpllrritvg prdctqf*kd mtnpakislt qasfqtrhh
    //
    LOCUS       Unknown_EST               99 aa                     UNA 02-JAN-2015
    DEFINITION  cDNA - ML47742a.
    ACCESSION   Unknown_EST_f3
    VERSION     Unknown_EST_f3
    KEYWORDS    .
    SOURCE      
      ORGANISM  . . . . . . .
                .
    FEATURES             Location/Qualifiers
         CDS             order(1..14,15..65,66..99)
                         /label="ML47742a"
         TMD1            26..46
    ORIGIN
            1 vrhtfkv*rs ysf*ryndr* rvgstqsefy vrparchgnd chcpaihrqc hql*rlqkvw
           61 ihfcggllld pgtvhsfrri *ptqpkyplp rppsrrgtt
    //
    LOCUS       Unknown_EST              100 aa                     UNA 02-JAN-2015
    DEFINITION  cDNA - ML47742a.
    ACCESSION   Unknown_EST_rf1
    VERSION     Unknown_EST_rf1
    KEYWORDS    .
    SOURCE      
      ORGANISM  . . . . . . .
                .
    FEATURES             Location/Qualifiers
         CDS             order(86..100,35..85,1..34)
                         /label="ML47742a"
         TMD1            54..74
    ORIGIN
            1 gwclvwkeaw vrdilaglvi sf*ncvqslg ptvilrksgs klfeavttdd tagvlpdsds
           61 rshdneqdeh ktpielippv iyrytfkrsn sfkl*kyv*h
    //
    LOCUS       Unknown_EST               99 aa                     UNA 02-JAN-2015
    DEFINITION  cDNA - ML47742a.
    ACCESSION   Unknown_EST_rf2
    VERSION     Unknown_EST_rf2
    KEYWORDS    .
    SOURCE      
      ORGANISM  . . . . . . .
                .
    FEATURES             Location/Qualifiers
         CDS             order(85..99,34..84,1..33)
                         /label="ML47742a"
         TMD1            53..73
    ORIGIN
            1 ggassgrrpg *gifwlgwsy psktvyspwv qq*ssakvdp nflkpsqlmt lpvycrtvtv
           61 vpmttsrtni klrls*shps siviplkgvt plnfesmsn
    //
    LOCUS       Unknown_EST               99 aa                     UNA 02-JAN-2015
    DEFINITION  cDNA - ML47742a.
    ACCESSION   Unknown_EST_rf3
    VERSION     Unknown_EST_rf3
    KEYWORDS    .
    SOURCE      
      ORGANISM  . . . . . . .
                .
    FEATURES             Location/Qualifiers
         CDS             order(85..99,34..84,1..33)
                         /label="ML47742a"
         TMD1            53..73
    ORIGIN
            1 vvprlegglg kgyfgwvghi llklctvpgs nsnppqkwiq tf*srhn**h crciagq*qs
           61 fp*qragrt* nsd*vdptrh lslyl*ke*l l*tlkvclt
    //
    