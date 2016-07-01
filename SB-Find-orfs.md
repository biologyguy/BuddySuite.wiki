## --find_orfs, -orf

### Description
Finds all the open reading frames in the sequences and their reverse complements.

Outputs a list of indices, and if the out format is genbank, it adds them as features.

### Examples
#### Input file: Mle-Panxα10.fa
```fasta
>Mle-Panxα10A cDNA - ML32831a-1.
atgcgtttatcagaaaagtctacatcacacgattgcaaagcttgcatcacacgatcgcac
aacgaagattgtgctaggagatggggtataacgatagatgacgggtgggatcaactcaat
cggagttttatgttcggcctgctcgttgtcatgggaacgactgtcactgtccggcaatac
accggcagtgtcatcagttgtgacggcttcaaaaagtttggatctacttttgcggaggat
tactgttggacccagggacagtacacagttttagaaggatatgaccaacccaaccaaaat
atcccctgcccattgcccgctgcgtttgctccgtaccccgggattttcccggaggagcta
tcgcactgtctggttggcgctcgtaaagccggccagtctgaggacctgattaacggtacg
aggttaaagtgcccagaccctgatcagttgttgtcaccgacgcggatatcccacctatgg
taccagtgggtccctttttacttctggctggcggctgctgccttcttcatgccctaccta
ttgtacaagaattttggcataggagatatcaagcctctcgtgagatttctacacaatcca
gtagaatcagaccaggaattgaagaagatgacagacaaggccgcaacctggctgttctac
aagtttgacctgtacatgagcgaacagtcgctcctagcaagtctgaccaataaacacggt
cttggtctatctgtggtctttgtaaagatcctatatgccgcagtttcgttcgggtgtttt
ctcctgaccgctgatatgttctcaattggagatttcaaaacctatggatcagaatggatt
aataagttgaagttggaagataatctagctacggaggaaaaggataagctttttcctaaa
atggtggcatgtgaagtgaaacgctggggtgcatcaggtattgaagaggaacaagggatg
tgtgtcctggcccccaacgtaatcaaccaatacctattccttattctctggttctgtctg
gtattcgtgatgttctgcaacattgtctccatattcgcctccctcatcaagctcctcttc
acctacggctcctaccgccgtctcctttccaccgccttcctgagggacgactccgccatc
aaacacatgtacttcaacgtggggtcgtcagggagattgatattgcacgtgctggcgaac
aacaccgccccgcgcgtcttcgaggacatcctgctgaccctggcccccaagctgatccaa
cggaaactcagagctaaggactatgactaa
```
#### Usage example 1

`$: sb Mle-Panxα10.fa -orf`

#### Output
```fasta
# Mle-Panxα10A
(+) ORFs: (0, 1290)
(-) ORFs: (1229, 110)

>Mle-Panxα10A cDNA - ML32831a-1.
ATGCGTTTATCAGAAAAGTCTACATCACACGATTGCAAAGCTTGCATCACACGATCGCAC
AACGAAGATTGTGCTAGGAGATGGGGTATAACGATAGATGACGGGTGGGATCAACTCAAT
CGGAGTTTTATGTTCGGCCTGCTCGTTGTCATGGGAACGACTGTCACTGTCCGGCAATAC
ACCGGCAGTGTCATCAGTTGTGACGGCTTCAAAAAGTTTGGATCTACTTTTGCGGAGGAT
TACTGTTGGACCCAGGGACAGTACACAGTTTTAGAAGGATATGACCAACCCAACCAAAAT
ATCCCCTGCCCATTGCCCGCTGCGTTTGCTCCGTACCCCGGGATTTTCCCGGAGGAGCTA
TCGCACTGTCTGGTTGGCGCTCGTAAAGCCGGCCAGTCTGAGGACCTGATTAACGGTACG
AGGTTAAAGTGCCCAGACCCTGATCAGTTGTTGTCACCGACGCGGATATCCCACCTATGG
TACCAGTGGGTCCCTTTTTACTTCTGGCTGGCGGCTGCTGCCTTCTTCATGCCCTACCTA
TTGTACAAGAATTTTGGCATAGGAGATATCAAGCCTCTCGTGAGATTTCTACACAATCCA
GTAGAATCAGACCAGGAATTGAAGAAGATGACAGACAAGGCCGCAACCTGGCTGTTCTAC
AAGTTTGACCTGTACATGAGCGAACAGTCGCTCCTAGCAAGTCTGACCAATAAACACGGT
CTTGGTCTATCTGTGGTCTTTGTAAAGATCCTATATGCCGCAGTTTCGTTCGGGTGTTTT
CTCCTGACCGCTGATATGTTCTCAATTGGAGATTTCAAAACCTATGGATCAGAATGGATT
AATAAGTTGAAGTTGGAAGATAATCTAGCTACGGAGGAAAAGGATAAGCTTTTTCCTAAA
ATGGTGGCATGTGAAGTGAAACGCTGGGGTGCATCAGGTATTGAAGAGGAACAAGGGATG
TGTGTCCTGGCCCCCAACGTAATCAACCAATACCTATTCCTTATTCTCTGGTTCTGTCTG
GTATTCGTGATGTTCTGCAACATTGTCTCCATATTCGCCTCCCTCATCAAGCTCCTCTTC
ACCTACGGCTCCTACCGCCGTCTCCTTTCCACCGCCTTCCTGAGGGACGACTCCGCCATC
AAACACATGTACTTCAACGTGGGGTCGTCAGGGAGATTGATATTGCACGTGCTGGCGAAC
AACACCGCCCCGCGCGTCTTCGAGGACATCCTGCTGACCCTGGCCCCCAAGCTGATCCAA
CGGAAACTCAGAGCTAAGGACTATGACTAA
```
#### Usage example 2

`$: sb Mle-Panxα10.fa -orf -o genbank`

#### Output
```genbank
# Mle-Panxα10A
(+) ORFs: (0, 1290)
(-) ORFs: (1229, 110)

LOCUS       Mle-Panxα10A            1290 bp    DNA              UNK 01-JAN-1980
DEFINITION  Mle-Panxα10A cDNA - ML32831a-1.
ACCESSION   Mle-Panxα10A
VERSION     Mle-Panxα10A
KEYWORDS    .
SOURCE      .
  ORGANISM  .
            .
FEATURES             Location/Qualifiers
     orf             1..1290
                     /added_by="SeqBuddy"
     orf             complement(1230..110)
                     /added_by="SeqBuddy"
ORIGIN
        1 atgcgtttat cagaaaagtc tacatcacac gattgcaaag cttgcatcac acgatcgcac
       61 aacgaagatt gtgctaggag atggggtata acgatagatg acgggtggga tcaactcaat
      121 cggagtttta tgttcggcct gctcgttgtc atgggaacga ctgtcactgt ccggcaatac
      181 accggcagtg tcatcagttg tgacggcttc aaaaagtttg gatctacttt tgcggaggat
      241 tactgttgga cccagggaca gtacacagtt ttagaaggat atgaccaacc caaccaaaat
      301 atcccctgcc cattgcccgc tgcgtttgct ccgtaccccg ggattttccc ggaggagcta
      361 tcgcactgtc tggttggcgc tcgtaaagcc ggccagtctg aggacctgat taacggtacg
      421 aggttaaagt gcccagaccc tgatcagttg ttgtcaccga cgcggatatc ccacctatgg
      481 taccagtggg tcccttttta cttctggctg gcggctgctg ccttcttcat gccctaccta
      541 ttgtacaaga attttggcat aggagatatc aagcctctcg tgagatttct acacaatcca
      601 gtagaatcag accaggaatt gaagaagatg acagacaagg ccgcaacctg gctgttctac
      661 aagtttgacc tgtacatgag cgaacagtcg ctcctagcaa gtctgaccaa taaacacggt
      721 cttggtctat ctgtggtctt tgtaaagatc ctatatgccg cagtttcgtt cgggtgtttt
      781 ctcctgaccg ctgatatgtt ctcaattgga gatttcaaaa cctatggatc agaatggatt
      841 aataagttga agttggaaga taatctagct acggaggaaa aggataagct ttttcctaaa
      901 atggtggcat gtgaagtgaa acgctggggt gcatcaggta ttgaagagga acaagggatg
      961 tgtgtcctgg cccccaacgt aatcaaccaa tacctattcc ttattctctg gttctgtctg
     1021 gtattcgtga tgttctgcaa cattgtctcc atattcgcct ccctcatcaa gctcctcttc
     1081 acctacggct cctaccgccg tctcctttcc accgccttcc tgagggacga ctccgccatc
     1141 aaacacatgt acttcaacgt ggggtcgtca gggagattga tattgcacgt gctggcgaac
     1201 aacaccgccc cgcgcgtctt cgaggacatc ctgctgaccc tggcccccaa gctgatccaa
     1261 cggaaactca gagctaagga ctatgactaa
//
```