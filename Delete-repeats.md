## --delete_repeats, -drp

### Description
Search through all sequences, and remove any duplicates. On the first pass, any sequences with duplicate IDs are identified; the first instance of the ID is saved and the remaining sequences are deleted. On the second pass, all duplicate *sequences* are identified, irrespective of their IDs, and again, the first is one found is retained, while the others are removed.

The IDs of all deleted sequences is sent to stderr as a list (unless silenced with -q). 

If no duplicates are found, nothing is returned except a message to stderr stating as much.

### Modifiers
#### --params/-p
An integer can be passed in to specify how many columns the ids of deleted sequences should be arranged in. 

#### --quite/-q
Do not return the list of deleted sequences to stderr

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
`$: sb short_reads.fastq -drp`

#### output 
    # ################################################################ #
    # Records with duplicate ids deleted (first instance retained)
    EAS54_6_R1_2_1_413_324
    
    # Records with duplicate sequence deleted (first instance retained)
    [EAS54_6_R1_2_1_443_348, EAS54_6_R1_2_1_443_351, EAS54_6_R1_2_1_443_349, EAS54_6_R1_2_1_443_350]
    # ################################################################ #
    
    @EAS54_6_R1_2_1_540_792
    TTGGCAGGCCAAGGCCGATGGATCA
    +
    ;;;;;;;;;;;7;;;;;-;;;3;83
    @EAS54_6_R1_2_1_443_348
    GTTGCTTCTGGCGTGGGTGGGGGGG
    +
    ;;;;;;;;;;;9;7;;.7;393333
    @EAS54_6_R1_2_1_413_324
    CCCTTCTTGTCTTCAGCGTTTCTCC
    +
    ;;3;;;;;;;;;;;;7;;;;;;;88