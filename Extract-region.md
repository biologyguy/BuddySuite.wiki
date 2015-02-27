## --extract_region, -er

### Description
Return a sub-sequence.  

### Positional arguments
#### First
Integer value denoting the starting position of the returned sequence(s). For the programmers out there, note that the index starts at 1, not 0.

#### Second
Integer value denoting the final position of the returned sequence(s) (inclusive).

#### input file: Mle-Panxα12.gb
    LOCUS       Mle-Panxα12              403 aa                     UNA 02-JAN-2015
    DEFINITION  cDNA - ML25997a.
    ACCESSION   Mle-Panxα12
    VERSION     Mle-Panxα12
    KEYWORDS    .
    SOURCE
      ORGANISM  . . .
                .
    FEATURES             Location/Qualifiers
         CDS             1..403
                         /label="ML25997a"
                         /created_by="User"
         TMD1            28..48
         TMD2            131..151
         TMD3            215..235
         TMD4            299..329
    ORIGIN
            1 mvidilsgfk gitpfkgitl ddgwdqinrs fmfvlcvlmg tvvtvrqyag giiscdgftk
           61 ysgsfsedyc wtqglytike aydlltmnvp ypgvipedmp tciereling grvscpdpet
          121 vkpptrvyhl wyqwvpfyfw laaaafffpy liykhfgvgd lkpliqmlhn pivdegdqnc
          181 maekasmwlf yklnvfmnen tifailtekh rlffivmlvk vlyliisila lyltdemfhi
          241 gsfvsygsew atslpegdne ttlvkdklfp kmvaceikrw gptgleeeqg mcvlapnvin
          301 qylflilwfa iifciacncl svlfaltklv fvlgsykrll asaflkdelh ykhmffnigt
          361 sgrvllqiva tnvsprvfes imanlatkli aerlkgngkg sv*
    //


#### usage example
`$: sb Mle-Panxα12.gb -er 11 100`

#### output 
    LOCUS       Mle-Panxα12               90 aa                     UNA 02-JAN-2015
    DEFINITION  cDNA - ML25997a. Sub-sequence extraction, from residue 11 to 100
    ACCESSION   Mle-Panxα12
    VERSION     Mle-Panxα12
    KEYWORDS    .
    SOURCE
      ORGANISM  . . . . .
                .
    FEATURES             Location/Qualifiers
         CDS             1..90
                         /label="ML25997a"
                         /created_by="User"
         TMD1            18..38
    ORIGIN
            1 gitpfkgitl ddgwdqinrs fmfvlcvlmg tvvtvrqyag giiscdgftk ysgsfsedyc
           61 wtqglytike aydlltmnvp ypgvipedmp
    //