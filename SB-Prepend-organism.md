## --prepend_organism, -ppo

#### Implemented in version 1.3

### Description
Glean organism names from richly annotated formats, like GenBank or EMBL, and create a four character prefix that is attached to the gene id.

If there is a conflict in naming, an error message will be displayed and all conflicts will be listed. Just make the name longer if this is an issue.

### Argument
#### Prefix length ( _int_ )
**Optional**. Specify the length of the new prefix prepended to each IDs (default = 4). This is the max length, but some may be smaller if the species name is not long enough.  

### Examples
#### Input file: fish_caspase.gb
```gb
LOCUS       XP_014043849.1           200 aa                     UNK 01-JAN-1980
DEFINITION  XP_014043849.1
ACCESSION   XP_014043849
VERSION     XP_014043849.1
KEYWORDS    .
SOURCE      .
  ORGANISM  Salmo salar
            .
FEATURES             Location/Qualifiers
ORIGIN
        1 mlcikkdhkg adgnlvimkk lftdygflye ieinptiegm kktvsdfrds inrseenisc
       61 vfvvttshgn rdvivgadnk rllvkdiiep fgdelcpkmk gkpkffiina crgqntdfgv
      121 pldsaaeppa ededirtyrs srvppcindm lvaysamtdy vslmsklgsh mivnigevfg
      181 sakeeehvyd llvkvqfsye
//
LOCUS       XP_013983809.1           216 aa                     UNK 01-JAN-1980
DEFINITION  XP_013983809.1
ACCESSION   XP_013983809
VERSION     XP_013983809.1
KEYWORDS    .
SOURCE      .
  ORGANISM  Salmo salar
            .
FEATURES             Location/Qualifiers
ORIGIN
        1 mdlnaqdvyt lfkteseqpv kecflavlss hgeegcvfga dgmpvrlshi fscfnnthme
       61 gkiklffiqa crggelddgv tvetdsagsd iiedtlsqyl sipmdtavmy atapgygafm
      121 hplgavflqt fcilleeegg galeltrllt rlshrvafcf eakgrllggk kempcflsrl
      181 trevfpfavp grrawpmdfl pqhsstqstt dltnii
//
LOCUS       XP_010785938.1           221 aa                     UNK 01-JAN-1980
DEFINITION  XP_010785938.1
ACCESSION   XP_010785938
VERSION     XP_010785938.1
KEYWORDS    .
SOURCE      .
  ORGANISM  Notothenia coriiceps
            .
FEATURES             Location/Qualifiers
ORIGIN
        1 mtarngtdld aaaamktfse mgykvqfand qtvkemkqll cnasktdhsq nasfacvlls
       61 hgddgviygi dgceqleeli khfkgdrcrg lvgkpklffi qacrgsglde gscieadsvd
      121 aqsssserip veadflyays tapgyyswrn qsngswfmqs lcemlqrfsg elelmqimtr
      181 vnrkvalhfe sssnlpgysg kkqipcivsm ltkdfyfpkk i
//
```
### Usage example 1
Prefix organism identifiers to the accessions in the following BenBank records. Note that they are being converted to FASTA with the -o flag for clarity (not necessary, although the GenBank specification for accn length may be broken if trying to write the result back to GenBank)

`$: sb fish_caspase.gb -ppo -o fasta`

#### Output
```fasta
# ######################## Prefix Mapping ######################## #
Ncor: Notothenia coriiceps
Ssal: Salmo salar
# ################################################################ #

>Ssal-XP_014043849.1 XP_014043849.1
MLCIKKDHKGADGNLVIMKKLFTDYGFLYEIEINPTIEGMKKTVSDFRDSINRSEENISC
VFVVTTSHGNRDVIVGADNKRLLVKDIIEPFGDELCPKMKGKPKFFIINACRGQNTDFGV
PLDSAAEPPAEDEDIRTYRSSRVPPCINDMLVAYSAMTDYVSLMSKLGSHMIVNIGEVFG
SAKEEEHVYDLLVKVQFSYE
>Ssal-XP_013983809.1 XP_013983809.1
MDLNAQDVYTLFKTESEQPVKECFLAVLSSHGEEGCVFGADGMPVRLSHIFSCFNNTHME
GKIKLFFIQACRGGELDDGVTVETDSAGSDIIEDTLSQYLSIPMDTAVMYATAPGYGAFM
HPLGAVFLQTFCILLEEEGGGALELTRLLTRLSHRVAFCFEAKGRLLGGKKEMPCFLSRL
TREVFPFAVPGRRAWPMDFLPQHSSTQSTTDLTNII
>Ncor-XP_010785938.1 XP_010785938.1
MTARNGTDLDAAAAMKTFSEMGYKVQFANDQTVKEMKQLLCNASKTDHSQNASFACVLLS
HGDDGVIYGIDGCEQLEELIKHFKGDRCRGLVGKPKLFFIQACRGSGLDEGSCIEADSVD
AQSSSSERIPVEADFLYAYSTAPGYYSWRNQSNGSWFMQSLCEMLQRFSGELELMQIMTR
VNRKVALHFESSSNLPGYSGKKQIPCIVSMLTKDFYFPKKI
```

### Usage example 2
Make the prefix longer. This can be useful if you have naming conflicts.

`$: sb fish_caspase.gb -ppo 10 -o fasta`

#### Output
```fasta
# ######################## Prefix Mapping ######################## #
Ncoriiceps: Notothenia coriiceps
Ssalar: Salmo salar
# ################################################################ #

>Ssalar-XP_014043849.1 XP_014043849.1
MLCIKKDHKGADGNLVIMKKLFTDYGFLYEIEINPTIEGMKKTVSDFRDSINRSEENISC
VFVVTTSHGNRDVIVGADNKRLLVKDIIEPFGDELCPKMKGKPKFFIINACRGQNTDFGV
PLDSAAEPPAEDEDIRTYRSSRVPPCINDMLVAYSAMTDYVSLMSKLGSHMIVNIGEVFG
SAKEEEHVYDLLVKVQFSYE
>Ssalar-XP_013983809.1 XP_013983809.1
MDLNAQDVYTLFKTESEQPVKECFLAVLSSHGEEGCVFGADGMPVRLSHIFSCFNNTHME
GKIKLFFIQACRGGELDDGVTVETDSAGSDIIEDTLSQYLSIPMDTAVMYATAPGYGAFM
HPLGAVFLQTFCILLEEEGGGALELTRLLTRLSHRVAFCFEAKGRLLGGKKEMPCFLSRL
TREVFPFAVPGRRAWPMDFLPQHSSTQSTTDLTNII
>Ncoriiceps-XP_010785938.1 XP_010785938.1
MTARNGTDLDAAAAMKTFSEMGYKVQFANDQTVKEMKQLLCNASKTDHSQNASFACVLLS
HGDDGVIYGIDGCEQLEELIKHFKGDRCRGLVGKPKLFFIQACRGSGLDEGSCIEADSVD
AQSSSSERIPVEADFLYAYSTAPGYYSWRNQSNGSWFMQSLCEMLQRFSGELELMQIMTR
VNRKVALHFESSSNLPGYSGKKQIPCIVSMLTKDFYFPKKI
```