## --extract_range, -er

### Description
"Pull out sub-alignments in a given range."

### Examples
#### input file: Alignments_rna.phyr
     8 500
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
    
                atgacgggtg ggatcaactc aatcggagtt ttatgttcgt cctgctcgtt
                acggaccatt cgactggacg aaccggatta tcatgccaac actcatggta
                acgactggct ggatcagatg aacaggacct tcatgtttct actgctctgt
                acgactcatg ggaccaaata aaccgatgtt acgtgttcat cgccatggtg
                atgacgtgtg ggaccagtgg aaccggagct tcatgttcat catgacggtc
                atgacaagtg ggaccagatt aaccgatgtt acatgttcct gctgtgtgtg
                acgacaggtg ggaccagatg aaccgcagct tcatgatgcc gctaaccatg
                acgatcagtg ggaccagatt aacagaacct atttggtcat gttttgtatt
    
                gtcatgggaa cgactgtcac tgtccggcaa tacaccggca gtgt---cat
                atctgctgct ttctccaaac cttcaccttc atgttcggca gcaa---cat
                ttcatgggaa caattgtcgc cgttagtcag tacactggta aaaa---cat
                gtgatgggtg ctgtgactac aatgaggcaa tactctggaa catt---gat
                ctgtttggaa gtatagtgac tatacggtct tacacgggaa gtgt---tat
                attttcggaa ctgtcgtgac attcagacag tataccggtg gtat---cat
                tccttcgctt atctcatcga ctatgggatc attgcaggat ccac---aat
                ttatctggta caatcatgac ctttaaacag aatttaggat caata-atac
    
                cagttgtgac ggcttcaaaa agttt----- ---------- -------gga
                cagctgtatc ggcttcgaga agttg----- ---------- -------gaa
                atcttgcgat ggctttacga agttc----- ---------- -------gga
                tgcatgtgac gggttcacga agttc----- ---------- -------cac
                agaatgtgat ggctttctta aggta----- ---------- -------cca
                tgcttgtgac ggtctgacaa agttc----- ---------- -------tca
                caagtgcact ggatttgaag attcc----- ---------- -ttccgatcg
                actgtatatc ggatgcaaga ggcgacgaca gttcgtttgc ggatgctcat
    
                tccacttttg cggaggatta ctgttggacc cagggactgt acacagtttt
                aggaactttg tggaggagta ctgctggacc cagggtatct atacaagcaa
                gaagatttct cgcaagacta ctgctggacc cagggcttgt acacgattaa
                cctcagtttg cagaagatta ctgctggagc ataggaatgt acacggtacg
                gtggagtttg ctaaagatta ttgttggaca cagggaatct acactctcag
                gctgcctttg cggaggacta ttgctggacg cagggtcttt ataccataaa
                gaagcttttg tagacgagta ctgttggact cagggaatct atacactgag
                gcgacatttg tgcaagacta ttgtgctgct caagggctgt acactttaaa
    
                agaaggatat gaccaaccca gc---caaaa tatcccttac cca-------
                ggctgcgtat aacatgcca- -----ttaca tactccctac ccg-------
                agaagcgtac gacttgcccg ag---tccca gatcccgtat cct-------
                cgaggcctat gacttgccca gc---agtat ggttgcatac ccc-------
                agaaggatac gattatcaca gt---tctct cttgccatat ccc-------
                ggaggcgtat gacatagtgg at---aattc cttaccttac cca-------
                agaagcgtac gatctcgaga ac---acaaa aataccctac cca-------
                agaagtgtat gacaagtctt ggccagatga aattccttac cca-------
    
                ---------- ---------- ggcctccttc cagacgaggc accaccctgt
                ---------- ---------- gggattgccc cct---gtgt gcccgagtat
                ---------- ---------- gggattatcc ctgaaaacgt gccggcatgt
                ---------- ---------- ggagtgatac cctgggatat gcctgcatgt
                ---------- ---------- ggggtgtttc ctgaagacgc tcctggctgt
                ---------- ---------- ggactgctac cggaagatgc gcctccctgt
                ---------- ---------- ggtataatac cggagggatt cccgaactgc
                ---------- ---------- ggtattctcc aaatgaaaac aatcggttgt
    
                ---------- ------acac c---agtcag actcaag--- -----gacgg
                ---------- ------gatc ccg------- ---------- -----tgact
                ---------- ------agag a---gcacgc tctgaaa--- -----aacgg
                ---------- ------gttc c---acgtct cctgaag--- -----aacgg
                ---------- ------ttag a---caaagt attagac--- -----aatgg
                ---------- ------ctct c---cagacg attagtg--- -----tctgg
                ---------- ------atgc c---ttatga aagatgg--- -----gatgg
                ---------- ------ttcc cggggagaca gttcaaa--- -----aacgg
    
                tacgaggtta aagtgcccag accctgatca gttgttgtca ccgacgcgga
                cagaagtatt ggttaccctg tgg------- ggtggaggaa gaagacaagg
                aggaaagata gtctgccctc ctgaagatca agtgaagccc ctgacccggg
                aaccaggacc aaatgtggca gtgagaagga cgttatgccc tcagagaaaa
                aggaagggtt atttgtccca tggataaaaa gtacagaaag tatcagaggg
                tggaagaata gaatgtcctc ctgctgacct gtacttggaa ccaacaaggg
                gatgaaagtg gaatgtccca aggaggaaca gtacctgaaa cccactcggg
                aacccccatc cagtgcccgg acgagaaaga tctgaaaccc ttcacaacgg
    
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
