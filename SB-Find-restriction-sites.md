## --find_restriction_sites, -frs

### Description
Returns a dictionary of all of the restriction sites and their indices for each sequence in the file.

### Positional arguments
#### First
Enzymes to be used

#### Second
Minimum number if cuts threshold (or if maximum is omitted, only enzymes with this number of cuts will be returned.)

#### Third
Maximum number of cuts threshold

#### Fourth
Order to be returned in

### Examples
#### Example 1 - Commercial enzymes
##### input file: Mnemiopsis_cds.fa
    >Mle-Panxα9 cDNA - ML47742a.
    ATGTTAGACATACTTTCAAAGTTTAAAGGAGTTACTCCTTTTAAAGGTATAACGATAGAT
    GACGGGTGGGATCAACTCAATCGGAGTTTTATGTTCGTCCTGCTCGTTGTCATGGGAACG
    ACTGTCACTGTCCGGCAATACACCGGCAGTGTCATCAGTTGTGACGGCTTCAAAAAGTTT
    GGATCCACTTTTGCGGAGGATTACTGTTGGACCCAGGGACTGTACACAGTTTTAGAAGGA
    TATGACCAACCCAGCCAAAATATCCCTTACCCAGGCCTCCTTCCAGACGAGGCACCACCC
    TGTACACCAGTCAGACTCAAGGACGGTACGAGGTTAAAGTGCCCAGACCCTGATCAGTTG
    TTGTCACCGACGCGGATATCCCACCTATGGTACCAGTGGGTCCCTTTTTACTTCTGGTTG
    GCGGCTGCTGCCTTCTTCATGCCCTACCTTCTGTACAAGAATTTTGGCATGGGAGATATC
    AAGCCTCTCGTGAGATTACTACACAATCCAGTAGAATCAGACCAGGAGTTAAAGAAGATG
    ACAGACAAGGCTGCAACATGGCTGTTCTACAAGTTTGACCTGTACATGAGCGAACAGTCG
    CTCCTAGCAAGTCTCACCAGAAAACACGGTCTTGGTCTATCCATGGTCTTTGTAAAGATC
    CTATACGCCGCAGTGTCGTTCGGGTGTTTCCTCCTGACCGCTGAGATGTTCTCAATTGGA
    GATTTTAAAACCTATGGATCAGAATGGATCAAGAAGTTAAAGTTGGAAGATAATCTAGCT
    ACGGAGGAAAAGGATAAACTTTTTCCTAAGATGGTGGCATGTGAAGTGAAACGCTGGGGT
    GCATCAGGTATTGAGGAGGAACAAGGGATGTGTGTCCTGGCCCCCAACGTAATCAACCAA
    TACCTCTTCCTTATTCTCTGGTTCTGTCTGGTATTCGTGATGTTCTGCAACATTGTCTCC
    ATATTCGCCTCCCTCATCAAGCTCCTCTTCACCTACGGCTCCTACCGCCGCCTCCTTTCC
    ACCGCCTTCCTGAGGGACGACTCCGCCATCAAACACATGTACTTCAACGTGGGGTCGTCA
    GGGAGATTGATATTGCACGTGCTGGCGAACAACACCGCCCCGCGCGTCTTCGAGGACATC
    CTGCTGACCCTGGCCCCCAAGCTGATCCAACGGAAACTCAGAGGTAACGGAAAAGCTTTG
    TAG

##### usage example 1
`$: sb Mnemiopsis_cds.fa -frs commercial 1 1 alpha`

##### output 
    Mle-Panxα9
    Acc65I:	390
    AcsI:	460
    AcvI:	1099
    AflIII:	1056
    ApoI:	460
    Asp718I:	390
    AspLEI:	1125
    AxyI:	1031
    BaeGI:	344
    BamHI:	182
    BauI:	488
    BbrPI:	1099
    BbsI:	1120
    BclI:	352
    BmsI:	851
    BpiI:	1120
    BpuEI:	302
    BsaAI:	1099
    Bse118I:	143
    Bse21I:	1031
    BseSI:	344
    Bsp1286I:	344
    Bsp19I:	642
    BsrFI:	143
    BssAI:	143
    BssSI:	488
    BssT1I:	642
    Bst2BI:	488
    BstBAI:	1099
    BstC8I:	1104
    BstDSI:	642
    BstHHI:	1125
    BstSLI:	344
    BstV2I:	1120
    Bsu36I:	1031
    BtgI:	642
    Cac8I:	1104
    CfoI:	1125
    Cfr10I:	143
    EciI:	1033
    Eco130I:	642
    Eco147I:	276
    Eco72I:	1099
    Eco81I:	1031
    EcoO109I:	400
    EcoT14I:	642
    ErhI:	642
    FauI:	1128
    FbaI:	352
    GlaI:	1124
    HhaI:	1125
    Hin6I:	1123
    HinP1I:	1123
    HindIII:	1194
    Hpy99I:	373
    HspAI:	1123
    KflI:	400
    KpnI:	394
    Ksp22I:	352
    LweI:	851
    MfeI:	714
    MhlI:	344
    MspA1I:	701
    MunI:	714
    NcoI:	642
    PasI:	214
    PceI:	276
    PciI:	1056
    PcsI:	102
    PfeI:	515
    PmaCI:	1099
    PmlI:	1099
    Ppu21I:	1099
    PpuMI:	400
    PscI:	1056
    Psp5II:	400
    PspCI:	1099
    PspPPI:	400
    SduI:	344
    SfaNI:	851
    SmlI:	317
    SmoI:	317
    SseBI:	276
    StuI:	276
    StyI:	642
    TaqI:	1131
    TfiI:	515
    TspDTI:	427
    XapI:	460

#### Example 2 - All enzymes
##### usage example 2
    `$: sb Mnemiopsis_cds.fa -frs all 1 1 alpha`
##### output
    Mle-Panxα9
    Acc65I:	390
    AcsI:	460
    AcvI:	1099
    AflIII:	1056
    ApoI:	460
    AquII:	112
    Asp718I:	390
    AspLEI:	1125
    AxyI:	1031
    BaeGI:	344
    BamHI:	182
    BauI:	488
    Bbr7I:	1115
    BbrPI:	1099
    BbsI:	1120
    BbvII:	1120
    Bce83I:	302
    BclI:	352
    BmgI:	339
    BmsI:	851
    BpiI:	1120
    BpuEI:	302
    BsaAI:	1099
    BsbI:	1137
    BscAI:	850
    BscGI:	62
    Bse118I:	143
    Bse21I:	1031
    BseSI:	344
    BsiI:	488
    Bsp1286I:	344
    Bsp19I:	642
    BspLU11I:	1056
    BsrFI:	143
    BssAI:	143
    BssSI:	488
    BssT1I:	642
    Bst2BI:	488
    BstBAI:	1099
    BstC8I:	1104
    BstDSI:	642
    BstHHI:	1125
    BstSLI:	344
    BstV2I:	1120
    Bsu36I:	1031
    BtgI:	642
    Cac8I:	1104
    CchIII:	1182
    Cdi630V:	171
    CfoI:	1125
    Cfr10I:	143
    CjeNIII:	140
    CjeP659IV:	225
    DraII:	400
    DraRI:	345
    DrdII:	919
    DsaI:	642
    EciI:	1033
    Eco130I:	642
    Eco147I:	276
    Eco72I:	1099
    Eco81I:	1031
    EcoO109I:	400
    EcoT14I:	642
    ErhI:	642
    EsaBC3I:	1132
    FauI:	1128
    FbaI:	352
    GlaI:	1124
    HaeI:	276
    HhaI:	1125
    Hin6I:	1123
    HinP1I:	1123
    HindIII:	1194
    Hpy99I:	373
    HspAI:	1123
    Jma19592I:	47
    KflI:	400
    KpnI:	394
    Ksp22I:	352
    LweI:	851
    MfeI:	714
    MhlI:	344
    MkaDII:	703
    MspA1I:	701
    MunI:	714
    NcoI:	642
    NhaXI:	750
    NlaCI:	920
    NspBII:	701
    PasI:	214
    PceI:	276
    PciI:	1056
    PcsI:	102
    PfeI:	515
    PmaCI:	1099
    PmlI:	1099
    Ppu21I:	1099
    PpuMI:	400
    PscI:	1056
    Psp5II:	400
    PspCI:	1099
    PspPPI:	400
    PssI:	403
    RdeGBI:	668
    RflFIII:	1102
    RpaB5I:	1158
    SanDI:	400
    SauI:	1031
    SduI:	344
    SfaNI:	851
    SmlI:	317
    SmoI:	317
    SseBI:	276
    SstE37I:	1108
    StuI:	276
    StyI:	642
    TaqI:	1131
    TfiI:	515
    TspDTI:	427
    TssI:	29
    TsuI:	597
    Tth111II:	1067
    UbaF11I:	327
    UbaPI:	677
    WviI:	468
    XapI:	460

#### Example 3 - Specific enzymes
##### usage example 3
    `$: sb Mnemiopsis_cds.fa -frs HindIII EcoRI alpha`
##### output
    Mle-Panxα9
    HindIII:	1194