## --generate_alignment, -ga

### Description
Builds an alignment. Use the '-p' flag to include additional parameters to pass to the program.

### Supported Tools 
##### Binaries not included. Tools must be in $PATH so that 'which [toolname]' returns something.
* MAFFT - (http://mafft.cbrc.jp/alignment/software/)
* PRANK - (http://wasabiapp.org/software/prank/prank_installation/)
* PAGAN - (http://wasabiapp.org/software/pagan/pagan_installation/)
* MUSCLE - (http://www.drive5.com/muscle/downloads.htm)
* ClustalW2 - (http://www.clustal.org/clustal2/#Download)
* ClustalOmega - (http://www.clustal.org/omega/#Download) 

### Examples
#### input file: Mnemiopsis.fa
    >Mle-Panxα6 cDNA - ML25993a.
    atgttattggagatattagcgaacttcaaaggagcgacacctttcaaagaaatagttcta
    gatgacaagtgggaccagattaaccgatgttacatgttcctgctgtgtgtgattttcgga
    actgtcgtgacattcagacagtataccggtggtatcattgcttgtgacggtctgacaaag
    ttctcagctgcctttgcggaggactattgctggacgcagggtctttataccataaaggag
    gcgtatgacatagtggataattccttaccttacccaggactgctaccggaagatgcgcct
    >Mle-Panxα9 cDNA - ML47742a.
    atgttagacatactttcaaagtttaaaggagttactccttttaaaggtataacgatagat
    gacgggtgggatcaactcaatcggagttttatgttcgtcctgctcgttgtcatgggaacg
    actgtcactgtccggcaatacaccggcagtgtcatcagttgtgacggcttcaaaaagttt
    ggatccacttttgcggaggattactgttggacccagggactgtacacagttttagaagga
    tatgaccaacccagccaaaatatcccttacccaggcctccttccagacgaggcaccaccc
    >Mle-Panxα11 cDNA - ML25999a.
    atgctgatctcgagcttagttcagttcagcaggttatctccttttaaggagataactata
    gatgacgggtgggaccaacttaacaggagtttcatgttcgttctgatggttatctgtgga
    actatcgtcactgtccgacaacatacaggtaacatcatctcgtgtaacggtttcacaaaa
    tacgacggatccttctccgaggactactgctggacgcagggactctacacgatcagggag
    gcgtaccacgtgagcgacgtcaacgtcccttatcccggagttatcccggaggagatccca
    >Mle-Panxα3 cDNA - ML036514a.
    atgttgttgctcggctcactcggaacgatcaagaacttgagcatcttcaaagacctgtcc
    ttggacgactggctggatcagatgaacaggaccttcatgtttctactgctctgtttcatg
    ggaacaattgtcgccgttagtcagtacactggtaaaaacatatcttgcgatggctttacg
    aagttcggagaagatttctcgcaagactactgctggacccagggcttgtacacgattaaa
    gaagcgtacgacttgcccgagtcccagatcccgtatcctgggattatccctgaaaacgtg
    >Mle-Panxα2 cDNA - ML25998a.
    atggtattggatctcatttctggaagcttgaatggctttttaaagatcaagtcagttagc
    atcgacgatcagtgggaccagattaacagaacctatttggtcatgttttgtattttatct
    ggtacaatcatgacctttaaacagaatttaggatcaataatacactgtatatcggatgca
    agaggcgacgacagttcgtttgcggatgctcatgcgacatttgtgcaagactattgtgct
    gctcaagggctgtacactttaaaagaagtgtatgacaagtcttggccagatgaaattcct

#### usage example 1
`$: alb Mnemiopsis.fa -ga clustalomega -p '--outfmt=clustal --iter=2'`

#### output 
    CLUSTAL X (1.81) multiple sequence alignment
    
    
    Mle-Panxα6                          ---atgttattggagatattagcgaacttcaaaggagcgacacctttcaa
    Mle-Panxα9                          ------atgttagacatactttcaaagtttaaaggagttactccttttaa
    Mle-Panxα11                         ---atgctgatctcgagcttagttcagttcagcaggttatctccttttaa
    Mle-Panxα3                          atgttgttgctcggctcactcggaacgatcaagaacttgagcatcttcaa
    Mle-Panxα2                          atggtattggatctcatttctggaagcttgaatggctttttaaagatcaa
                                               *                    * *               * **
    
    Mle-Panxα6                          agaaatagttctagatgacaagtgggaccagattaaccgatgttacatgt
    Mle-Panxα9                          aggtataacgatagatgacgggtgggatcaactcaatcggagttttatgt
    Mle-Panxα11                         ggagataactatagatgacgggtgggaccaacttaacaggagtttcatgt
    Mle-Panxα3                          agacctgtccttggacgactggctggatcagatgaacaggaccttcatgt
    Mle-Panxα2                          gtcagttagcatcgacgatcagtgggaccagattaacagaacctatttgg
                                             *     * ** **   *  *** **  * **  *    *   ** 
    
    Mle-Panxα6                          tcctgctgtgtgtgattttcggaactgtcgtgacattcagacagtatacc
    Mle-Panxα9                          tcgtcctgctcgttgtcatgggaacgactgtcactgtccggcaatacacc
    Mle-Panxα11                         tcgttctgatggttatctgtggaactatcgtcactgtccgacaacataca
    Mle-Panxα3                          ttctactgctctgtttcatgggaacaattgtcgccgttagtcagtacact
    Mle-Panxα2                          tcatgttttgtattttatctggtacaatcatgacctttaaacagaattta
                                        *  *  *        *    ** **     *  *  *    **  *    
    
    Mle-Panxα6                          ggtggtatcattgcttgtgacggtctgacaaagttctcagctgcc-----
    Mle-Panxα9                          ggcagtgtcatcagttgtgacggcttcaaaaagtttggatccact-----
    Mle-Panxα11                         ggtaacatcatctcgtgtaacggtttcacaaaatacgacggatcc-----
    Mle-Panxα3                          ggtaaaaacatatcttgcgatggctttacgaagttcggagaagat-----
    Mle-Panxα2                          ggatcaataatacactgtatatcggatgcaagaggcgacgacagttcgtt
                                        **       **    **             *                   
    
    Mle-Panxα6                          -------------------tttgcggaggactattgctggacgcagggtc
    Mle-Panxα9                          -------------------tttgcggaggattactgttggacccagggac
    Mle-Panxα11                         -------------------ttctccgaggactactgctggacgcagggac
    Mle-Panxα3                          -------------------ttctcgcaagactactgctggacccagggct
    Mle-Panxα2                          tgcggatgctcatgcgacatttgtgcaagactattgtgctgctcaagggc
                                                           **     * ** ** **     * ** **  
    
    Mle-Panxα6                          tttataccataaaggaggcgtatgacatagtggataattccttaccttac
    Mle-Panxα9                          tgtacacagttttagaaggatatgaccaacccagccaaaatatcccttac
    Mle-Panxα11                         tctacacgatcagggaggcgtaccacgtgagcgacgtcaacgtcccttat
    Mle-Panxα3                          tgtacacgattaaagaagcgtacgacttgcccgagtcccagatcccgtat
    Mle-Panxα2                          tgtacactttaaaagaagtgtatgacaagtcttggccagatgaaattcct
                                        * ** **  *    ** *  **  **                        
    
    Mle-Panxα6                          ccaggactgctaccggaagatgcgcct---
    Mle-Panxα9                          ccaggcctccttccagacgaggcaccaccc
    Mle-Panxα11                         cccggagttatcccggaggagatccca---
    Mle-Panxα3                          cctgggattatccctgaaaacgtg------
    Mle-Panxα2                          ------------------------------
                                                                      