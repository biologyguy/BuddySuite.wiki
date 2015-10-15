## --molecular_weight, -mw

### Description
Calculates the molecular weight, in daltons, of all protein, DNA, or RNA molecules.

### Examples
#### Example 1
#### Input file: Mnemiopsis_pep.fa
    >Mle-Panxα12 cDNA - ML25997a.
    MVIDILSGFKGITPFKGITLDDGWDQINRSFMFVLCVLMGTVVTVRQYAGGIISCDGFTK
    YSGSFSEDYCWTQGLYTIKEAYDLLTMNVPYPGVIPEDMPTCIERELINGGRVSCPDPET
    VKPPTRVYHLWYQWVPFYFWLAAAAFFFPYLIYKHFGVGDLKPLIQMLHNPIVDEGDQNC
    MAEKASMWLFYKLNVFMNENTIFAILTEKHRLFFIVMLVKVLYLIISILALYLTDEMFHI
    GSFVSYGSEWATSLPEGDNETTLVKDKLFPKMVACEIKRWGPTGLEEEQGMCVLAPNVIN
    QYLFLILWFAIIFCIACNCLSVLFALTKLVFVLGSYKRLLASAFLKDELHYKHMFFNIGT
    SGRVLLQIVATNVSPRVFESIMANLATKLIAERLKGNGKGSV*
    >Mle-Panxα9 cDNA - ML47742a.
    MLDILSKFKGVTPFKGITIDDGWDQLNRSFMFVLLVVMGTTVTVRQYTGSVISCDGFKKF
    GSTFAEDYCWTQGLYTVLEGYDQPSQNIPYPGLLPDEAPPCTPVRLKDGTRLKCPDPDQL
    LSPTRISHLWYQWVPFYFWLAAAAFFMPYLLYKNFGMGDIKPLVRLLHNPVESDQELKKM
    TDKAATWLFYKFDLYMSEQSLLASLTRKHGLGLSMVFVKILYAAVSFGCFLLTAEMFSIG
    DFKTYGSEWIKKLKLEDNLATEEKDKLFPKMVACEVKRWGASGIEEEQGMCVLAPNVINQ
    YLFLILWFCLVFVMFCNIVSIFASLIKLLFTYGSYRRLLSTAFLRDDSAIKHMYFNVGSS
    GRLILHVLANNTAPRVFEDILLTLAPKLIQRKLRGNGKAL*
    >Mle-Panxα10B cDNA - ML32831a-2.
    MRLSEKSTSHDCKACITRSHNEDCARRWGITIDDGWDQLNRSFMFGLLVVMGTTVTVRQY
    TGSVISCDGFKKFGSTFAEDYCWTQGQYTVLEGYDQPNQNIPCPVPRPPSRRGSTLNTMS
    QTQGFLHNPVESDQELKKMTDKAATWLFYKFDLYMSEQSLLASLTNKHGLGLSVVFVKIL
    YAAVSFGCFLLTADMFSIGDFKTYGSEWINKLKLEDNLATEEKDKLFPKMVACEVKRWGA
    SGIEEEQGMCVLAPNVINQYLFLILWFCLVFVMFCNIVSIFASLIKLLFTYGSYRRLLST
    AFLRDDSAIKHMYFNVGSSGRLILHVLANNTAPRVFEDILLTLAPKLIQRKLRAKDYD*

#### Usage
`$: sb Mnemiopsis_pep.fa -mw`

#### Output 
    Protein     ID
    45692.99	Mle-Panxα12
    45619.81	Mle-Panxα9
    40727.33	Mle-Panxα10B

#### Example 2
#### Input file: Mnemiopsis_cds.phy
```phylip
 3 1952
Mle-Panxα9   ---------atgttagacatactttcaaagtttaaaggagttactcctt---ttaaaggtataacgatagatgacgggtgggatcaactcaatcggagttttatgtt-----------cgtcctgctcgttgtcatgggaacgactgtcactgtccggcaatacaccggcagtgt---catcagttgtgacggctt---------caaaaagtttggatccacttttgcggaggattactgttggacccagggactgtacacagttttagaaggatatgaccaacccagccaaaatatcccttacccaggcctccttccagacg-----aggcaccaccctgt---------acaccagtcagactcaaggacggtacgaggttaaagtgcccagaccctgatcagttgttgtcaccgacgcggatatcccacctatggtaccagtgggtccctttttacttctggttggcggctgctgccttcttcatgccctaccttctgtacaagaattttggcatgggagatatcaagcctctcgtgagattactacacaatccagtagaatcagaccaggagttaaagaagatgacagacaaggctgcaacatggctgttctacaagtttgacctgtacatgagcgaacagtcgctcctagcaagtctc---------------accagaaaacac------------ggtcttggtctatccatggtctttgtaaagatcctatacgccgcagtgtcgttcgggtgtttcctcctgaccgctgagatgttctcaattggagattttaaaacctatgg------atcagaatggatcaagaagttaaagttggaagataatctagctacggaggaaa--------aggataaactttttcctaagatggtggcatgtgaagtgaaacgctggggtgcatcaggtattgaggaggaacaagggatgtgtgtcctggcccccaacgtaatcaaccaatacctcttccttattctctggttctgtctggtattcgtgatgttctgcaacattgtctccatattcgcctccctcatcaagctcctcttcacctacggctcctaccgccgcctcctttccaccgccttcctgagggacgactccgccatcaaacaca---------tgtacttcaacgtggggtcgtcagggagattgatattgcacgtgctggcgaacaacaccgccccgcgcgtcttcgaggacatcctgct-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------gaccctggcccccaagctgatccaacgg-------------------------------------aaactcagaggtaacggaaaagc-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------tttgtag-----
Mle-Panxα7A  atg---ggggtggaaattctgtttcccataatcaacagagccaccgctccgatcaagtctgttaacatcgacgatttgagtagtcagctcaaccgaacttttatgtt-----------ttacttatcgctgactttcgccatcactatcaccatcaggcagcagctaggcggagcgtacattgcttgtgacggattctccagagacgaggaatatgaac---ggtttgcagaggagtggtgctggagtagtggaatctacactatcaaggaggcttatgagatgagcaacagagtcagcccttatccgggaataatcccagaaa-----atctaccagcctgt---------atagagatggagctgatatctgggggcagagtagagtgtcctgaagagaaagacgtcaagcctttcaccaggatataccaatcttggtacccatttgtgatgttttactattggctgactgctttgatgtttttcttgccgtaccagctttacaaggtctttggttttgaagacgtcaaagcggttgtagctatgttgcagaacccggtagaggatggctttgagaagaaggagctgataaaaaggggttcagtgtggctgtatcttaaatctacaatgaccctttccaacccttcagtttactcgagcttc---------------atcgtgaaacac------------agcctagctttctacgctcttactgtcaaggttatgtatttggggaacacacttcttatgtactggctgactcacaaaatgttcaagtttggatcgtttgcggagtacgg------tcttctctgggacacaa-----------gaaacccacttaacaacgtccagagccttgttcaagagaaattgttcccaaaagttgcagcgtgcgaagtaaagcgctttggtgcatcgggacttgaggaggaccaaggtatgtgcatgctggctctaaacgtccttaaccagtacctcttcttaatcttctggttctgtctccttttcgtgacaatagtcaacaccatatccctcctcctcaccctccttaacatcatctctccttgctttatgctccaacagtttctcctggcctcctctcttgataggagtccagctgtcggtgtcatatccaagctgtatcttgactgtggttcctcgctaaggttcatcatgactatatttgcttggaatgtagacccaaaattgtttggggagattttagtacagctcaactctctccttgccaaggatgaatcgcccagggctgaagtgctgaagcggcgttcaaaaaaagtgaaagttccaagtccaagaaagcctaaactcttatttcatgaagaaattaagaaaaagttaataaagaggactgaacgaaaagatgataacctaaccaatttcacgaatatgtcgaaaattagcaagaagtttgaaggcctcaaaaaaagaaatctccttcagacgaaaagcatcattaatgtaagcgttcctaagaaaatgagcgagttagaagtagaagaagatttcattcttactcctactgaagaaagtggtatccaaaacaaccctgacaccaagtatgctcaagaggatgtactggactcagagtacgtagtggtggaacaatcagtcccagaaacaatgacagagcaggaatcagtggaggaatcagtcccagagataagtaaagctgagcaagaaggcgggagctcagatcacatcgatgttgaggagaccccgccagcatcagatgttgatcgcgaagtcaactctccgattgttcagcacgaatatcaggttcagatcgacttggtttccgacgatggaagcgcccatcgtttatcgtcagatgaagctctttttccgctgcggatccctattgtgaaattgaatggcgatgttctgtcattaagatccgagagtttgcagtaa--
Mle-Panxα1   atgtactggatatttgagatttgtcaagagataaagcgagctcaatcct---gccgaaagttcgcgatagacggaccattcgactggacgaaccggattatcatgccaacactcatggtaatctgctgctttctccaaaccttcaccttcatgttcggcagca--------------acatcagctgtatcggctt---------cgagaagttggaaaggaactttgtggaggagtactgctggacccagggtatctatacaagcaaggctgcgtataacatgcc---attacatactccctacccggggattgccccctgtgtgcccgagtatgatcccgtgactcagaagtattggttaccctgtggggtggaggaagaagacaaggct-----------------------------------tatcatttgtggtatcagtgggttccgttttactttctcgctgtggccgtgggttattatttgccatttcttatcttgaagggttcaaagctgcatcaggtgaagccgctgattacgtatttgatgaaccagaggaacctggagactgatcctaaccatttggtaggaaagctatcgcattgg------------------------atcttcagacagcttgtttattcaaggtttgcggccacctctacaatcagaatgtactggcacgactgggggcttgtcctccttgtttgctctgtaaagatcctctaccttaccgtctctcttatccacctctttgccactgccaagatgttccacatcggcaactggtttacgtacgggatcatgttcgcgcggcgcagca-----------acagtcacactacccacg------------ttaaggatgtgttcttcccgaagatggtggcctgtaagatcgagacatggagtttcacagggaagaatcatcttcacgggatgtgtgttttagctctgaacgtgatgaaccaatatttgtttttgatcgtgtggtacgtcaacgtaatcatcatcttcctcaacagtatcagctgtatttacactatagtcaagttttgtagccctaacatcgttcaccaccggatagtcaactcctcctccttagacgaccaccatgactttacccgga---------tgtttggttatgtgggaccttccggacggataatcctggctaaaatgtcggaacata------------tgccggggtacatgctgaaac------------------------------------------------------------------------------------------------------------------aagtagccaagaaggtgacagagaagatagatatagagaatgaaaa--------------------------------------------------------------------------------------------------------------------------gaatagagggag-----------------------------------------agccccgactattaagtttaccaaggtt----------------------aacggtca-------gccctcagagctggccagacagc--------------------ctctcatgca-----------------------------cctgaacgctctgatgttagggatggttcctcagaatctacca-----------------------------------gaacctaaaattcaga--------atatccaacggtcgcag---------------------------------------------------------------------------------aaaaaagtacggtttctggtttaa
```

#### Usage
    `$: sb Mnemiopsis_cds.phy -mw`

#### Output
    ssDNA		dsDNA		ID
    371260.62	743495.12	Mle-Panxα9
    579978.02	1158636.92	Mle-Panxα7A
    414477.22	828738.32	Mle-Panxα1
