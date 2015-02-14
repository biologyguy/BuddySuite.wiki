## --concat_seqs, -cts

### Description
Concatinate a bunch of sequences into one solid string.

The default output format is genbank, which is able to keep track of where each sequence is positioned in the concatination, but this can be overriden using the -o flag. See below for an example.  

### Examples
#### input file: Drosophila.fa
    >Dme-Panxδ3
    GFIKIDNMVFRCHYRITAILFTCCIIVTANNLIGDPISCIIPMHVINTFCWITYTYTVAG
    PGLEKHSYYQWVPFVLFFQGLMFYVPHWVWKMDGKIRMITGVDDRDRILKYFVNNTHNGY
    SFYFFCELLNFINVIVNIFMVDKFLGGAFMSYGTDVLKFSNMDQDRFDPMIEIFPRLTKC
    TFHKFGPSGSVQKHDTLCVLALNILNEKIYIFLWFWFIILATISGVAVLYSVVITRTIRK
    EGDFLILHFLSQNLSTRSYSDMLQ
    >Dme-Panxδ2
    MDVFGSVKGLLKIDQVDNNVFRMHYKATVIILIAFSLLVTSRQYIGDPIDCIVEIPLGVM
    DTYCWIYSTFTVPEGRDVQPGSEKYHKYYQWVCFVLFFQAILFYVPRYLWKSWEGGRLKM
    LVDLSVNDKDRKIVDYFGNLNRHNFYAFFFVCEALNFVNVIGQIYFVDFFLDGEFSTYGS
    DVLKFTELEPDERIDPMARVFPKVTKCTFHKYGPSGSVQTHDGLCVLPLNIVNEKIYVFL
    WFWFIILSIMSISLIYRIAVAPKLRHLLLRARSRAESEVEVAIGDWFLLYQLGKNIDPLI
    YKEVISDLEMG
    >Dme-Panxδ4
    MAAVKPLSKYLQFKVHIYDAIFTLHSKVTVALLLACTFLLSSKQYFGDPIQCFGDKDMDA
    FCWIYGAYLQCAVSKVVENYITYYQWVVLVLLLESFVFYMPAFLWKIWEGGRLKHLCDFK
    RTHRVLVNYFETHFRYFVYVFCEILNLSISILNFLLLDVFFGGFWGRYRNALYNQWIAVF
    PKCAKCEYKGGPSGSSNIYDYLCLLPLNILNEKIFAFLWIWFILAMLISLKFLYRLAVLY
    PMRLQLLRPKKHLQVALNCSFGDWFVLMRVGNNISPELFRKLLEEL
    >Dme-Panxδ1
    YKLLGSLKSYLKWQIQTDNAVFRLHNSFTTVLLLTCSLIITATQYVGQPISCIVGVPHVV
    NTFCWIHSTFTMPDRREVHPGVDFKYYTYYQWVCFVLFFQAMACYTPKFLWNKFEGGLMR
    MIVGLNITRKRDALLDYLIKHVKRHKLYAYWACEFLCCINIIVQMYLMNRFFDGEFLSYG
    TNIMKLSDVPQEQRVDPMVYVFPRVTKCTFHKYGPSGSLQKHDSLCILPLNIVNEKTYVF
    IWFWFWILLVLLGLVFRCIIFPKFRPRLLNASNRIPMECRLDIGDWWLIYMLGRNLDPVI
    YKDVMSEFQVP

#### usage example 1
`$: sb Drosophila.fa -cts`

#### output 
    LOCUS       concatination           1172 aa                     UNK 01-JAN-1980
    DEFINITION  
    ACCESSION   concatination
    VERSION     concatination
    KEYWORDS    .
    SOURCE      .
      ORGANISM  .
                .
    FEATURES             Location/Qualifiers
         Dme-Panxδ3      1..264
         Dme-Panxδ2      265..575
         Dme-Panxδ4      576..861
         Dme-Panxδ1      862..1172
    ORIGIN
            1 gfikidnmvf rchyritail ftcciivtan nligdpisci ipmhvintfc witytytvag
           61 pglekhsyyq wvpfvlffqg lmfyvphwvw kmdgkirmit gvddrdrilk yfvnnthngy
          121 sfyffcelln finvivnifm vdkflggafm sygtdvlkfs nmdqdrfdpm ieifprltkc
          181 tfhkfgpsgs vqkhdtlcvl alnilnekiy iflwfwfiil atisgvavly svvitrtirk
          241 egdflilhfl sqnlstrsys dmlqmdvfgs vkgllkidqv dnnvfrmhyk atviiliafs
          301 llvtsrqyig dpidciveip lgvmdtycwi ystftvpegr dvqpgsekyh kyyqwvcfvl
          361 ffqailfyvp rylwkswegg rlkmlvdlsv ndkdrkivdy fgnlnrhnfy afffvcealn
          421 fvnvigqiyf vdffldgefs tygsdvlkft elepderidp marvfpkvtk ctfhkygpsg
          481 svqthdglcv lplnivneki yvflwfwfii lsimsisliy riavapklrh lllrarsrae
          541 sevevaigdw fllyqlgkni dpliykevis dlemgmaavk plskylqfkv hiydaiftlh
          601 skvtvallla ctfllsskqy fgdpiqcfgd kdmdafcwiy gaylqcavsk vvenyityyq
          661 wvvlvllles fvfympaflw kiweggrlkh lcdfkrthrv lvnyfethfr yfvyvfceil
          721 nlsisilnfl lldvffggfw gryrnalynq wiavfpkcak ceykggpsgs sniydylcll
          781 plnilnekif aflwiwfila mlislkflyr lavlypmrlq llrpkkhlqv alncsfgdwf
          841 vlmrvgnnis pelfrkllee lykllgslks ylkwqiqtdn avfrlhnsft tvllltcsli
          901 itatqyvgqp iscivgvphv vntfcwihst ftmpdrrevh pgvdfkyyty yqwvcfvlff
          961 qamacytpkf lwnkfegglm rmivglnitr krdalldyli khvkrhklya ywaceflcci
         1021 niivqmylmn rffdgeflsy gtnimklsdv pqeqrvdpmv yvfprvtkct fhkygpsgsl
         1081 qkhdslcilp lnivnektyv fiwfwfwill vllglvfrci ifpkfrprll nasnripmec
         1141 rldigdwwli ymlgrnldpv iykdvmsefq vp
    //

#### usage example 2
`$: sb Drosophila.fa -cts -o fasta`

#### output 
    >concatination
    GFIKIDNMVFRCHYRITAILFTCCIIVTANNLIGDPISCIIPMHVINTFCWITYTYTVAG
    PGLEKHSYYQWVPFVLFFQGLMFYVPHWVWKMDGKIRMITGVDDRDRILKYFVNNTHNGY
    SFYFFCELLNFINVIVNIFMVDKFLGGAFMSYGTDVLKFSNMDQDRFDPMIEIFPRLTKC
    TFHKFGPSGSVQKHDTLCVLALNILNEKIYIFLWFWFIILATISGVAVLYSVVITRTIRK
    EGDFLILHFLSQNLSTRSYSDMLQMDVFGSVKGLLKIDQVDNNVFRMHYKATVIILIAFS
    LLVTSRQYIGDPIDCIVEIPLGVMDTYCWIYSTFTVPEGRDVQPGSEKYHKYYQWVCFVL
    FFQAILFYVPRYLWKSWEGGRLKMLVDLSVNDKDRKIVDYFGNLNRHNFYAFFFVCEALN
    FVNVIGQIYFVDFFLDGEFSTYGSDVLKFTELEPDERIDPMARVFPKVTKCTFHKYGPSG
    SVQTHDGLCVLPLNIVNEKIYVFLWFWFIILSIMSISLIYRIAVAPKLRHLLLRARSRAE
    SEVEVAIGDWFLLYQLGKNIDPLIYKEVISDLEMGMAAVKPLSKYLQFKVHIYDAIFTLH
    SKVTVALLLACTFLLSSKQYFGDPIQCFGDKDMDAFCWIYGAYLQCAVSKVVENYITYYQ
    WVVLVLLLESFVFYMPAFLWKIWEGGRLKHLCDFKRTHRVLVNYFETHFRYFVYVFCEIL
    NLSISILNFLLLDVFFGGFWGRYRNALYNQWIAVFPKCAKCEYKGGPSGSSNIYDYLCLL
    PLNILNEKIFAFLWIWFILAMLISLKFLYRLAVLYPMRLQLLRPKKHLQVALNCSFGDWF
    VLMRVGNNISPELFRKLLEELYKLLGSLKSYLKWQIQTDNAVFRLHNSFTTVLLLTCSLI
    ITATQYVGQPISCIVGVPHVVNTFCWIHSTFTMPDRREVHPGVDFKYYTYYQWVCFVLFF
    QAMACYTPKFLWNKFEGGLMRMIVGLNITRKRDALLDYLIKHVKRHKLYAYWACEFLCCI
    NIIVQMYLMNRFFDGEFLSYGTNIMKLSDVPQEQRVDPMVYVFPRVTKCTFHKYGPSGSL
    QKHDSLCILPLNIVNEKTYVFIWFWFWILLVLLGLVFRCIIFPKFRPRLLNASNRIPMEC
    RLDIGDWWLIYMLGRNLDPVIYKDVMSEFQVP