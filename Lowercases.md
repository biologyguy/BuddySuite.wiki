## --lowercase, -lc
### Description
Convert all sequences in a file to lowercase characters.

### Example
#### input file: sequences.fa
    >Mle-Panxα2 - ML25998a.
    MVLDLISGSLNGFLKIKSVSIDDQWDQINRTYLVMFCILSGTIMTFKQNLGSIIHCISDA
    RGDDSSFADAHATFVQDYCAAQGLYTLKEVYDKSWPDEIPYPGILQMKTIGCFPGRQFKN
    GTPIQCPDEKDLKPFTTVYHVWYMFVPFYFCAVGIAFYFPYTVFRHLSGIYDIKPMLNSL
    ALDIGAYTEEDISRRIDNVSRWLYIKLDPYMNNMLPYTQIVHKHSIFYTVMLVKVMYLAT
    SVSIFYATHRIFDQGNFALYGYDVLMSIPQETSYKVMDTIFPKMVGCEINMWGRTGEQSE
    SLLCVLPQNIGNQYFFLIFWFLLILTILSNCISVIVTIFRFIFVSGSYKRFLATSLLNHE
    ERYKLVFTHVGTTGRYILLLCADHSNPKIFEDLLEIVCSLLIANYHKRKRSRDKGHSRAE
    GVGTKGRHGLSFVDSTV

#### usage
`$: sb sequences.fa -lc`

#### output
    >Mle-Panxα2 - ML25998a.
    mvldlisgslngflkiksvsiddqwdqinrtylvmfcilsgtimtfkqnlgsiihcisda
    rgddssfadahatfvqdycaaqglytlkevydkswpdeipypgilqmktigcfpgrqfkn
    gtpiqcpdekdlkpfttvyhvwymfvpfyfcavgiafyfpytvfrhlsgiydikpmlnsl
    aldigayteedisrridnvsrwlyikldpymnnmlpytqivhkhsifytvmlvkvmylat
    svsifyathrifdqgnfalygydvlmsipqetsykvmdtifpkmvgceinmwgrtgeqse
    sllcvlpqnignqyfflifwflliltilsncisvivtifrfifvsgsykrflatsllnhe
    eryklvfthvgttgryilllcadhsnpkifedlleivcsllianyhkrkrsrdkghsrae
    gvgtkgrhglsfvdstv
