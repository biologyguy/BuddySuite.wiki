## --insert_seq, -is
### Description
Insert new sequence at the desired location in either all sequences or specified sequences.

### Arguments
#### Sequence ( _str_ )
The new sequence to be inserted

#### Location ( _int_ )
The location within the input sequences that the new sequence should be inserted into. The value 0 will append to the very front of the sequences and larger numbers will place the insert deeper in.

To append to the rear of the input sequences, use negative integers. For example, -1 corresponds to the very end, while larger negative numbers shift the insert deeper into the original sequences. 

#### Sequence IDs ( _regex_ )
**Optional**. Supply one or more IDs/partial IDs to specify the sequence(s) that should be modified ([regular expressions](https://docs.python.org/3.5/library/re.html) are understood).


### Examples
#### Input file: Panx_C-terms.fa
```fasta
>Mle-Panxα4 cDNA and genomic - ML129317a.
mviellagykglspfkdatv
>Mle-Panxα10A cDNA - ML32831a-1.
mrlsekstshdckacitrshnedcarrwgi
>Mle-Panxα8 cDNA - ML07312a.
mvlevlalfprlapfkv
>Mle-Panxα2 cDNA - ML25998a.
mvldlisgslngflkiksv
```

#### Usage example 1 (front of all sequences)
`$: sb Panx_C-terms.fa -is DYKDDDDK 0`

#### Output
```fasta
>Mle-Panxα4 cDNA and genomic - ML129317a.
DYKDDDDKmviellagykglspfkdatv
>Mle-Panxα10A cDNA - ML32831a-1.
DYKDDDDKmrlsekstshdckacitrshnedcarrwgi
>Mle-Panxα8 cDNA - ML07312a.
DYKDDDDKmvlevlalfprlapfkv
>Mle-Panxα2 cDNA - ML25998a.
DYKDDDDKmvldlisgslngflkiksv
```

#### Usage example 2 (end of two sequences)
`$: sb Panx_C-terms.fa -is DYKDDDDK -1 Mle-Panxα4 Mle-Panxα8`

#### Output
```fasta
>Mle-Panxα4 cDNA and genomic - ML129317a.
mviellagykglspfkdatvDYKDDDDK
>Mle-Panxα10A cDNA - ML32831a-1.
mrlsekstshdckacitrshnedcarrwgi
>Mle-Panxα8 cDNA - ML07312a.
mvlevlalfprlapfkvDYKDDDDK
>Mle-Panxα2 cDNA - ML25998a.
mvldlisgslngflkiksv
```

#### Usage example 3 (specific index in some sequences. Note that 22 is longer than Mle-Panx8.)
`$: sb Panx_C-terms.fa -is DYKDDDDK 22 α[18]`

#### Output
```fasta
>Mle-Panxα4 cDNA and genomic - ML129317a.
mviellagykglspfkdatv
>Mle-Panxα10A cDNA - ML32831a-1.
mrlsekstshdckacitrshneDYKDDDDKdcarrwgi
>Mle-Panxα8 cDNA - ML07312a.
mvlevlalfprlapfkvDYKDDDDK
>Mle-Panxα2 cDNA - ML25998a.
mvldlisgslngflkiksv
```