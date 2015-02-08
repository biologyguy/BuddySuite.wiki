## --uppercase, -uc

### Description
Convert all sequences in a file to uppercase characters.

### Example
#### input file: sequences.fa
    >Mle-Panxα2 - ML25998a.
    mvldlisgslngflkiksvsiddqwdqinrtylvmfcilsgtimtfkqnlgsiihcisda
    RGDDSSFADAHATfvqdycaaqglytlkevydkswpdeipypgilqmktigcfpgrqfkn
    gtpiqcpdekdlkpfttvyhvwymfvpfyfcavgiafyfpytvfrhlsgiydikpmlnsl
    aldigayteedisrridnvsrwlyikldPYMNNMLPYTQIvhkhsifytvmlvkvmylat
    svsifyathrifdqgnfalygydvlmsipqetsykvmdtifpkmvgceinmwgrtgeqse
    sllcvlpqnignqyfflifwflliltilsncisvivtifrfifvsgsykrflatsllnhe
    ERYKLVFTHvgttgryilllcadhsnpkifedlleivcsllianyhkrkrsrdkghsrae
    gvgtkgrhglsfvdstv

#### usage
`$: sb sequences.fa -uc`

#### output
    >Mle-Panxα2 - ML25998a.
    MVLDLISGSLNGFLKIKSVSIDDQWDQINRTYLVMFCILSGTIMTFKQNLGSIIHCISDA
    RGDDSSFADAHATFVQDYCAAQGLYTLKEVYDKSWPDEIPYPGILQMKTIGCFPGRQFKN
    GTPIQCPDEKDLKPFTTVYHVWYMFVPFYFCAVGIAFYFPYTVFRHLSGIYDIKPMLNSL
    ALDIGAYTEEDISRRIDNVSRWLYIKLDPYMNNMLPYTQIVHKHSIFYTVMLVKVMYLAT
    SVSIFYATHRIFDQGNFALYGYDVLMSIPQETSYKVMDTIFPKMVGCEINMWGRTGEQSE
    SLLCVLPQNIGNQYFFLIFWFLLILTILSNCISVIVTIFRFIFVSGSYKRFLATSLLNHE
    ERYKLVFTHVGTTGRYILLLCADHSNPKIFEDLLEIVCSLLIANYHKRKRSRDKGHSRAE
    GVGTKGRHGLSFVDSTV
