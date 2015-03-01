## --find_repeats, -frp

### Description
Search through all sequences and return lists of sequences with duplicate IDs and/or identical sequences.

### Modifiers
#### --params/-p
An integer can be passed in to specify how many columns the ids of deleted sequences should be arranged in. 

### Example
#### input file: short_reads.fastq
    @EAS54_6_R1_2_1_413_324
    CCCTTCTTGTCTTCAGCGTTTCTCC
    +
    ;;3;;;;;;;;;;;;7;;;;;;;88
    @EAS54_6_R1_2_1_540_792
    TTGGCAGGCCAAGGCCGATGGATCA
    +
    ;;;;;;;;;;;7;;;;;-;;;3;83
    @EAS54_6_R1_2_1_443_348
    GTTGCTTCTGGCGTGGGTGGGGGGG
    +
    ;;;;;;;;;;;9;7;;.7;393333
    @EAS54_6_R1_2_1_413_324
    GCCTTCTTGTCTTCAGCGTTTCTCC
    +
    1;3;;;;;;;;;;;;7;;;;;;;88
    @EAS54_6_R1_2_1_443_349
    GTTGCTTCTGGCGTGGGTGGGGGGG
    +
    ;;;;93;;;;;9;3;;.7;393333
    @EAS54_6_R1_2_1_443_350
    GTTGCTTCTGGCGTGGGTGGGGGGG
    +
    ;;;;;3;;;;;9;;;;.7;393333
    @EAS54_6_R1_2_1_443_351
    GTTGCTTCTGGCGTGGGTGGGGGGG
    +
    ;;;;;3;;;;;;;3;;.7;393333

#### usage
`$: sb short_reads.fastq -frp`

#### output 
    # Records with duplicate ids deleted (first instance retained)
    EAS54_6_R1_2_1_413_324
    
    # Records with duplicate sequence deleted (first instance retained)
    [EAS54_6_R1_2_1_443_351, EAS54_6_R1_2_1_443_350, EAS54_6_R1_2_1_443_348, EAS54_6_R1_2_1_443_349]
    