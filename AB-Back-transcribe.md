## --back_transcribe, -r2d

### Description
Convert RNA alignments to DNA.

### Examples
#### input file: Alignments_rna.phyr
     8 100
    Mle-Panxα9  ---------a uguuaga--- ---------- ---------- ----------
    Mle-Panxα1  auguacugga uauuuga--- ---------- ---------- ----------
    Mle-Panxα3  aug---uugu ugcucgg--- ---------- ---------- ----------
    Mle-Panxα4  aug------g uuauuga--- ---------- ---------- ----------
    Mle-Panxα8  aug------g ugcugga--- ---------- ---------- ----------
    Mle-Panxα6  aug------u uauugga--- ---------- ---------- ----------
    Mle-Panxα5  aug------a ucuacug--- ---------- ---------- ----------
    Mle-Panxα2  aug------g uauugga--- ---------- ---------- -------ucu
    
                cauacuuuca aaguuuaaag gaguuacucc uuuuaaaggu auaacgauag
                gauuugucaa gagauaaagc gagcucaauc cugccgaaag uucgcgauag
                cucacucgga acgaucaaga acuugagcau cuucaaagac cuguccuugg
                gcugcuagcu ggauacaaag gucugucccc guuuaaagac gcgacuguug
                agugcucgcu cucuuccccc ggcuagcccc cuucaaagug auaacucugg
                gauauuagcg aacuucaaag gagcgacacc uuucaaagaa auaguucuag
                ggugugggcg guguuuaaac ggauggcacc uuucaaggug gucacucuug
                cauuucugga agcuugaaug gcuuuuuaaa gaucaaguca guuagcaucg
    
                
                
                
                
                
                
                
                
     21 100
    Ael_PanxβA___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβB___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβC___CDS  AUGCCCAACA ACAUAUACCC AAACAGACUA UUCGUGAAGA CUAAUGAUAU
    Ael_PanxβD___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβE___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβG___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβF___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβK___CDS  AUG------- ---------- ---------- ---------- ----------
    Ael_PanxβM___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβN___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβO___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβP___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβQ___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβR___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβS___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβT___CDS  AUG------- ---------- ---------- ---------- ----------
    Ael_PanxβU___CDS  AUG------- ---------- ---------- ---------- ----------
    Ael_PanxβH___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβI___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβJ___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβL___CDS  ---------- ---------- ---------- ---------- ----------
    
                      ---------- ---------- ---------- -------AUG GUAGUCAUUC
                      ---------- ---------- ---------- -------AUG GUUGUCAUAC
                      CCCGGAAAAA UUAAACACUC CGUGGUCAUA CGAAAAAAUG GUUGUAGUGC
                      ---------- ---------- ---------- ---------- ------AUGG
                      ---------- ---------- ---------- ---------- AUGAUCGGAG
                      ---------- ---------- ---------- ----AUGGCU UUAUUAACAG
                      ---------- ---------- ---------- ----AUGGGU CCGUUUGAAG
                      ---------- ---------- ---------- ----GGGACU CUAAUUACCG
                      ---------- ---------- ---------- -------AUG GGUAUAACGG
                      ---------- ---------- ---------- ----AUGGGU UCUGCUACCG
                      ---------- ---------- ---------- -------AUG GCAGUCACAG
                      ---------- ---------- ---------- ---------- AUGAUCACGG
                      ---------- ---------- ---------- ---------- ----------
                      ---------- ---------- ---------- ----AUGGCG UUCAUAGCAA
                      ---------- ---------- ---------- ----AUGUCG UUCAUAGCAA
                      ---------- ---------- ---------- ----GCGUCG AAAGUAGCGA
                      ---------- ---------- ---------- ----GCGGGA AUGAUUGCAG
                      ---------- ---------- ---------- ----AUGUCC GGCGUUACAG
                      ---------- ---------- ---------- ----AUGUCG GGGCUUACUG
                      ---------- ---------- ---------- ----AUGUCU GGACAAAUUG
                      ---------- ---------- ---------- ---------- AUGGGUCCUC


#### usage example 1
`$: alb Alignments_rna.phyr -r2d`

#### output
     8 100
    Mle-Panxα9  ---------a tgttaga--- ---------- ---------- ----------
    Mle-Panxα1  atgtactgga tatttga--- ---------- ---------- ----------
    Mle-Panxα3  atg---ttgt tgctcgg--- ---------- ---------- ----------
    Mle-Panxα4  atg------g ttattga--- ---------- ---------- ----------
    Mle-Panxα8  atg------g tgctgga--- ---------- ---------- ----------
    Mle-Panxα6  atg------t tattgga--- ---------- ---------- ----------
    Mle-Panxα5  atg------a tctactg--- ---------- ---------- ----------
    Mle-Panxα2  atg------g tattgga--- ---------- ---------- -------tct
    
                catactttca aagtttaaag gagttactcc ttttaaaggt ataacgatag
                gatttgtcaa gagataaagc gagctcaatc ctgccgaaag ttcgcgatag
                ctcactcgga acgatcaaga acttgagcat cttcaaagac ctgtccttgg
                gctgctagct ggatacaaag gtctgtcccc gtttaaagac gcgactgttg
                agtgctcgct ctcttccccc ggctagcccc cttcaaagtg ataactctgg
                gatattagcg aacttcaaag gagcgacacc tttcaaagaa atagttctag
                ggtgtgggcg gtgtttaaac ggatggcacc tttcaaggtg gtcactcttg
                catttctgga agcttgaatg gctttttaaa gatcaagtca gttagcatcg
    
                
                
                
                
                
                
                
                
     21 100
    Ael_PanxβA___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβB___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβC___CDS  ATGCCCAACA ACATATACCC AAACAGACTA TTCGTGAAGA CTAATGATAT
    Ael_PanxβD___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβE___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβG___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβF___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβK___CDS  ATG------- ---------- ---------- ---------- ----------
    Ael_PanxβM___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβN___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβO___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβP___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβQ___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβR___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβS___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβT___CDS  ATG------- ---------- ---------- ---------- ----------
    Ael_PanxβU___CDS  ATG------- ---------- ---------- ---------- ----------
    Ael_PanxβH___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβI___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβJ___CDS  ---------- ---------- ---------- ---------- ----------
    Ael_PanxβL___CDS  ---------- ---------- ---------- ---------- ----------
    
                      ---------- ---------- ---------- -------ATG GTAGTCATTC
                      ---------- ---------- ---------- -------ATG GTTGTCATAC
                      CCCGGAAAAA TTAAACACTC CGTGGTCATA CGAAAAAATG GTTGTAGTGC
                      ---------- ---------- ---------- ---------- ------ATGG
                      ---------- ---------- ---------- ---------- ATGATCGGAG
                      ---------- ---------- ---------- ----ATGGCT TTATTAACAG
                      ---------- ---------- ---------- ----ATGGGT CCGTTTGAAG
                      ---------- ---------- ---------- ----GGGACT CTAATTACCG
                      ---------- ---------- ---------- -------ATG GGTATAACGG
                      ---------- ---------- ---------- ----ATGGGT TCTGCTACCG
                      ---------- ---------- ---------- -------ATG GCAGTCACAG
                      ---------- ---------- ---------- ---------- ATGATCACGG
                      ---------- ---------- ---------- ---------- ----------
                      ---------- ---------- ---------- ----ATGGCG TTCATAGCAA
                      ---------- ---------- ---------- ----ATGTCG TTCATAGCAA
                      ---------- ---------- ---------- ----GCGTCG AAAGTAGCGA
                      ---------- ---------- ---------- ----GCGGGA ATGATTGCAG
                      ---------- ---------- ---------- ----ATGTCC GGCGTTACAG
                      ---------- ---------- ---------- ----ATGTCG GGGCTTACTG
                      ---------- ---------- ---------- ----ATGTCT GGACAAATTG
                      ---------- ---------- ---------- ---------- ATGGGTCCTC
    
    