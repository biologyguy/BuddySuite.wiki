## --generate_tree, -gt

### Description
Generate a phylogenetic tree using the provided alignments and tool. Use the '-p' flag to include additional parameters to pass to the program. Use the '-k' flag followed by a directory name to save any additional files created by the alignment tool.

### Supported Tools 
Binaries not included. Tools must be in $PATH so that 'which [toolname]' returns something.
* [RAxML](http://sco.h-its.org/exelixis/web/software/raxml/index.html)
* [PHYML](http://www.atgc-montpellier.fr/phyml/versions.php)
* [FastTree](http://www.microbesonline.org/fasttree/#Install) - NOTE: Doesn't seem to be working with protein sequences at the moment.

### Examples
#### input file: Mnemiopsis.nex
    #NEXUS
    begin data;
    	dimensions ntax=5 nchar=333;
    	format datatype=dna missing=? gap=-;
    matrix
    'Mle-Panxα6'  ---atgttattggagatattagc---gaacttcaaaggagcgacacctttcaaagaaatagttctagatgacaagtgggaccagattaaccgatgttacatgttcctgctgtgtgtgattttcggaactgtcgtgacattcagacagtataccgg--tggtatcattgcttgtgacggtctgacaaagt----------------------tctcagctgcctttgcggaggactattgctggacgcagggtctttataccataaaggaggcgtatgacatagtggataattccttaccttacccaggactgctaccggaagatgcgcct---
    'Mle-Panxα9'  ------atgttagacatactttc---aaagtttaaaggagttactccttttaaaggtataacgatagatgacgggtgggatcaactcaatcggagttttatgttcgtcctgctcgttgtcatgggaacgactgtcactgtccggcaatacaccgg--cagtgtcatcagttgtgacggcttcaaaaagt----------------------ttggatccacttttgcggaggattactgttggacccagggactgtacacagttttagaaggatatgaccaacccagccaaaatatcccttacccaggcctccttccagacgaggcaccaccc
    'Mle-Panxα11' atgctgatctcgagcttagttc------agttcagcaggttatctccttttaaggagataactatagatgacgggtgggaccaacttaacaggagtttcatgttcgttctgatggttatctgtggaactatcgtcactgtccgacaacatacagg--taacatcatctcgtgtaacggtttcacaaaat----------------------acgacggatccttctccgaggactactgctggacgcagggactctacacgatcagggaggcgtaccacgtgagcgacgtcaacgtcccttatcccggagttatcccggaggagatccca---
    'Mle-Panxα3'  atgttgttgctcggctcactcgg---aacgatcaagaacttgagcatcttcaaagacctgtccttggacgactggctggatcagatgaacaggaccttcatgtttctactgctctgtttcatgggaacaattgtcgccgttagtcagtacactgg--taaaaacatatcttgcgatggctttacgaagt----------------------tcggagaagatttctcgcaagactactgctggacccagggcttgtacacgattaaagaagcgtacgacttgcccgagtcccagatcccgtatcctgggattatccctgaaaacgtg------
    'Mle-Panxα2'  ---atggtattggatctcatttctggaagcttgaatggctttttaaagatcaagtcagttagcatcgacgatcagtgggaccagattaacagaacctatttggtcatgttttgtattttatctggtacaatcatgacctttaaacagaatttaggatcaataatacactgtatatcggatgcaagaggcgacgacagttcgtttgcggatgctcatgcgacatttgtgcaagactattgtgctgctcaagggctgtacactttaaaagaagtgtatgacaag---------------tcttggccagatgaaattcct---------------
    ;
    end;

#### usage example 1
`$: alb Mnemiopsis.nex -gt phyml -p '-m GTR'`

#### output 
    ('Mle-Panxα3':0.48811145,'Mle-Panxα2':1.32249765,('Mle-Panxα11':0.26538322,('Mle-Panxα9':0.31276029,'Mle-Panxα6':0.45099639)0.739000:0.10123378)0.315000:0.12080601);
    
#### usage example 2
`$: alb Mnemiopsis.nex -gt raxml -p '-m GTRCAT -p 112358'`

#### output 
    (('Mle-Panxα9':0.3210138351992049,('Mle-Panxα3':0.606902403021969,'Mle-Panxα11':0.2665054046846879):0.10307555147917344):0.2745329411057646,'Mle-Panxα2':1.2930048140099493,'Mle-Panxα6':0.1975572026655663):0.0;