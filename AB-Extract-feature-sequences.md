## --extract_feature_sequences, -efs

#### Implemented in version 1.2

### Description
Pull out the columns covered by specific features in annotated alignments. The function is very inclusive, so if any sequence in the alignment matches a search pattern then all columns that are covered by that match will be returned, even if the feature isn't present in other sequences.

### Argument
#### One or more search strings ( _regex_ )
As many simple strings or [regular expressions](https://docs.python.org/3.4/library/re.html#regular-expression-syntax) as you want. To avoid issues with special characters, make a habit of adding 'single quotes' around the search terms.

You can also include ranges that will grab all columns between two features. Use a colon between the search patters to extract a range (see [example 3](AB-Extract-feature-sequences#usage-example-4))

### Example
#### Input file: Panx_align.gb
```genbank
LOCUS       Mle-Panxα3               340 aa                     UNK 01-JAN-1980
DEFINITION
ACCESSION   Mle-Panxα3
VERSION     Mle-Panxα3
KEYWORDS    .
SOURCE      .
  ORGANISM  .
            .
FEATURES             Location/Qualifiers
     CDS             order(1..50,51..111,112..152,153..183,184..242,243..287,
                     288..340)
     TMD1            29..49
     TMD2            129..150
     TMD3            218..239
     TMD4            306..336
ORIGIN
        1 mlllgslgti knlsifkdls lddwldqmnr tfmflllcfm gtivavsqyt gkniscdgft
       61 kfgedfsqdy cwtqglytik eaydlpesqi pypgiipenv pacrehalkn ggkivcpped
      121 qvkpltrarh lwyqwipfyf wviapvfylp ymfvkrmgld rmkpllkims dyyhcttetp
      181 seeiivkcad wvynsivdrl segsswtswr nrhglglavl vskfmylggs vlvmmmttlm
      241 fqvgdfkty- giewlrqfpn -----penys tsvkhklfpk mvaceikrwg ttgleeengm
      301 cvlapnviyq yiflimwfal aitictnfgn iffylfklta
//
LOCUS       Mle-Panxα4               340 aa                     UNK 01-JAN-1980
DEFINITION
ACCESSION   Mle-Panxα4
VERSION     Mle-Panxα4
KEYWORDS    .
SOURCE      .
  ORGANISM  .
            .
FEATURES             Location/Qualifiers
     TMD1            29..49
     TMD2            132..152
     TMD3            218..238
     TMD4            308..338
ORIGIN
        1 m-viellagy kglspfkdat vddswdqinr cyvfiamvvm gavttmrqys gtliacdgft
       61 kfhpqfaedy cwsigmytvr eaydlpssmv aypgvipwdm pacvprllkn gtrtkcgsek
      121 dvmpsekiyh lwyqwasfyf wivailyyap yimfkqlggg eykplikllc lasgspeqq-
      181 mqdiqervvk wlffrfktyi fakgyyawl- rknsfsiaig vtklsyllit ilvfyltgfm
      241 feygsntwyr ygadwygtrf ssyhetnnsi tltkdiifpk mvaceikrwg psgievetaq
      301 cvlapnvlyq ylflftwyll iavfftnlis cflhisemff
//
```

#### Usage example 1
`$: alb Panx_align.gb -efs "TMD1"`

#### Output 
```genbank
LOCUS       Mle-Panxα3                21 aa                     UNK 01-JAN-1980
DEFINITION
ACCESSION   Mle-Panxα3
VERSION     Mle-Panxα3
KEYWORDS    .
SOURCE      .
  ORGANISM  .
            .
FEATURES             Location/Qualifiers
     CDS             1..21
     TMD1            1..21
ORIGIN
        1 nrtfmflllc fmgtivavsq y
//
LOCUS       Mle-Panxα4                21 aa                     UNK 01-JAN-1980
DEFINITION
ACCESSION   Mle-Panxα4
VERSION     Mle-Panxα4
KEYWORDS    .
SOURCE      .
  ORGANISM  .
            .
FEATURES             Location/Qualifiers
     TMD1            1..21
ORIGIN
        1 nrcyvfiamv vmgavttmrq y
//
```

#### Usage example 2
Adding multiple search patterns will pull each feature from the alignment.

`$: alb Panx_align.gb -efs "TMD1" "TMD2" "TMD3" "TMD4"`

#### Output 
```genbank
LOCUS       Mle-Panxα3               100 aa                     UNK 01-JAN-1980
DEFINITION
ACCESSION   Mle-Panxα3
VERSION     Mle-Panxα3
KEYWORDS    .
SOURCE      .
  ORGANISM  .
            .
FEATURES             Location/Qualifiers
     CDS             order(1..21,22..45,46..67,68..100)
     TMD1            1..21
     TMD2            22..43
     TMD3            46..67
     TMD4            68..98
ORIGIN
        1 nrtfmflllc fmgtivavsq yrhlwyqwip fyfwviapvf ylpymavlvs kfmylggsvl
       61 vmmmttlnvi yqyiflimwf alaitictnf gniffylfkl
//
LOCUS       Mle-Panxα4               100 aa                     UNK 01-JAN-1980
DEFINITION
ACCESSION   Mle-Panxα4
VERSION     Mle-Panxα4
KEYWORDS    .
SOURCE      .
  ORGANISM  .
            .
FEATURES             Location/Qualifiers
     TMD1            1..21
     TMD2            25..45
     TMD3            46..66
     TMD4            70..100
ORIGIN
        1 nrcyvfiamv vmgavttmrq yyhlwyqwas fyfwivaily yapyiaigvt klsyllitil
       61 vfyltgfnvl yqylflftwy lliavfftnl iscflhisem
//
```

#### Usage example 3
If you were to combine all of the search strings in example 2 into a single regular expression, everything between TMD1 and TMD4 will be returned because each pattern is evaluated as inclusively as possible.

`$: alb Panx_align.gb -efs "TMD[1234]"`

#### Output
```genbank
LOCUS       Mle-Panxα3               310 aa                     UNK 01-JAN-1980
DEFINITION
ACCESSION   Mle-Panxα3
VERSION     Mle-Panxα3
KEYWORDS    .
SOURCE      .
  ORGANISM  .
            .
FEATURES             Location/Qualifiers
     CDS             order(1..22,23..83,84..124,125..155,156..214,215..259,
                     260..310)
     TMD1            1..21
     TMD2            101..122
     TMD3            190..211
     TMD4            278..308
ORIGIN
        1 nrtfmflllc fmgtivavsq ytgkniscdg ftkfgedfsq dycwtqglyt ikeaydlpes
       61 qipypgiipe nvpacrehal knggkivcpp edqvkpltra rhlwyqwipf yfwviapvfy
      121 lpymfvkrmg ldrmkpllki msdyyhctte tpseeiivkc adwvynsivd rlsegsswts
      181 wrnrhglgla vlvskfmylg gsvlvmmmtt lmfqvgdfkt y-giewlrqf pn-----pen
      241 ystsvkhklf pkmvaceikr wgttgleeen gmcvlapnvi yqyiflimwf alaitictnf
      301 gniffylfkl
//
LOCUS       Mle-Panxα4               310 aa                     UNK 01-JAN-1980
DEFINITION
ACCESSION   Mle-Panxα4
VERSION     Mle-Panxα4
KEYWORDS    .
SOURCE      .
  ORGANISM  .
            .
FEATURES             Location/Qualifiers
     TMD1            1..21
     TMD2            104..124
     TMD3            190..210
     TMD4            280..310
ORIGIN
        1 nrcyvfiamv vmgavttmrq ysgtliacdg ftkfhpqfae dycwsigmyt vreaydlpss
       61 mvaypgvipw dmpacvprll kngtrtkcgs ekdvmpseki yhlwyqwasf yfwivailyy
      121 apyimfkqlg ggeykplikl lclasgspeq q-mqdiqerv vkwlffrfkt yifakgyyaw
      181 l-rknsfsia igvtklsyll itilvfyltg fmfeygsntw yrygadwygt rfssyhetnn
      241 sitltkdiif pkmvaceikr wgpsgievet aqcvlapnvl yqylflftwy lliavfftnl
      301 iscflhisem
//
```

#### Usage example 4
Grab all sequence between two patterns using the range syntax —> "pattern1:pattern2"

`$: alb Panx_align.gb -efs "TMD2:TMD3"`

#### Output
```genbank
LOCUS       Mle-Panxα3               111 aa                     UNK 01-JAN-1980
DEFINITION
ACCESSION   Mle-Panxα3
VERSION     Mle-Panxα3
KEYWORDS    .
SOURCE      .
  ORGANISM  .
            .
FEATURES             Location/Qualifiers
     CDS             order(1..24,25..55,56..111)
     TMD2            1..22
     TMD3            90..111
ORIGIN
        1 rhlwyqwipf yfwviapvfy lpymfvkrmg ldrmkpllki msdyyhctte tpseeiivkc
       61 adwvynsivd rlsegsswts wrnrhglgla vlvskfmylg gsvlvmmmtt l
//
LOCUS       Mle-Panxα4               111 aa                     UNK 01-JAN-1980
DEFINITION
ACCESSION   Mle-Panxα4
VERSION     Mle-Panxα4
KEYWORDS    .
SOURCE      .
  ORGANISM  .
            .
FEATURES             Location/Qualifiers
     TMD2            4..24
     TMD3            90..110
ORIGIN
        1 yhlwyqwasf yfwivailyy apyimfkqlg ggeykplikl lclasgspeq q-mqdiqerv
       61 vkwlffrfkt yifakgyyaw l-rknsfsia igvtklsyll itilvfyltg f
//
```