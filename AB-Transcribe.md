## --transcribe, -d2r

### Description
Convert DNA alignments to RNA.

### Examples
#### Input file: Alignments_cds.physr
```phylipsr
 3 100
Mle-Panxα9  ---atgttagacatactttcaaagtttaaaggagttactccttttaaaggtataacgatagatgacgggtgggatcaactcaatcggagttttatgttcg
Mle-Panxα4  atggttattgagctgctagctggatacaaaggtctgtccccgtttaaagacgcgactgttgacgactcatgggaccaaataaaccgatgttacgtgttca
Mle-Panxα6  atgttattggagatattagcgaacttcaaaggagcgacacctttcaaagaaatagttctagatgacaagtgggaccagattaaccgatgttacatgttcc

 3 100
Ael_PanxβA  ---------------------------------------------------------------------------------------ATGGTAGTCATTC
Ael_PanxβB  ---------------------------------------------------------------------------------------ATGGTTGTCATAC
Ael_PanxβC  ATGCCCAACAACATATACCCAAACAGACTATTCGTGAAGACTAATGATATCCCGGAAAAATTAAACACTCCGTGGTCATACGAAAAAATGGTTGTAGTGC
```

#### Usage example
`$: alb Alignments_cds.physr -d2r`

#### Output
```phylipsr
 3 100
Mle-Panxα9  ---auguuagacauacuuucaaaguuuaaaggaguuacuccuuuuaaagguauaacgauagaugacgggugggaucaacucaaucggaguuuuauguucg
Mle-Panxα4  augguuauugagcugcuagcuggauacaaaggucuguccccguuuaaagacgcgacuguugacgacucaugggaccaaauaaaccgauguuacguguuca
Mle-Panxα6  auguuauuggagauauuagcgaacuucaaaggagcgacaccuuucaaagaaauaguucuagaugacaagugggaccagauuaaccgauguuacauguucc

 3 100
Ael_PanxβA  ---------------------------------------------------------------------------------------AUGGUAGUCAUUC
Ael_PanxβB  ---------------------------------------------------------------------------------------AUGGUUGUCAUAC
Ael_PanxβC  AUGCCCAACAACAUAUACCCAAACAGACUAUUCGUGAAGACUAAUGAUAUCCCGGAAAAAUUAAACACUCCGUGGUCAUACGAAAAAAUGGUUGUAGUGC
```