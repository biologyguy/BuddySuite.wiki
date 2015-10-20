## --tool_name, -tn

### Description
Some text letting people know what the tool does. 
Include references and credit as appropriate.

### Argument(s)
#### Arg1 ( _type_ )
Some text explaining the argument

#### Arg2 ( _type_ )
**Optional**. Explanation

### Example(s)
#### Input file: in_file.fa

    > seq1
    ATGCTCGATGCT
    > seq2
    ATGCCCGCTAGTC

#### Usage example 1

`$: alb in_file.fa -tn arg1`

#### Output

    > seq1
    ATGCTATGCT
    > seq2
    ATGCCTAGTC

#### Usage example 2

`$: alb in_file.fa -tn arg1 arg2`

#### Output

    > seq1
    ATGCTAtgaTGCT
    > seq2
    ATGCCTcgtaAGTC