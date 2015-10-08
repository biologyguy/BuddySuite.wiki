## --concat_seqs, -cts

### Description
Concatenate multiple sequences into a single record.

The default output format is genbank, which is able to keep track of where each sequence is positioned in the concatination, but this can be overriden using the -o flag. See below for an example.  

### Examples
#### Input file: Drosophila.fa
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

#### Usage example 1
`$: sb Drosophila.fa -cts`

#### Output 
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

#### Usage example 2
`$: sb Drosophila.fa -cts -o fasta`

#### Output 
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

#### Input file: Drosophila.nex
```nexus
#NEXUS
begin data;
	dimensions ntax=4 nchar=401;
	format datatype=protein missing=? gap=-;
matrix
'Mle-Panxα12'  mvidilsgfkgitpfkgitlddgwdqinrsfmfvlcvlmgtvvtvrqyaggiiscdgftkysgsfsedycwtqglytikeaydlltmnvpypgvipedmptcierelinggrvscpdpetvkpptrvyhlwyqwvpfyfwlaaaafffpyliykhfgvgdlkpliqmlhnpivdegdqncmaekasmwlfyklnvfmnentifailtekhrlffivmlvkvlyliisilalyltdemfhigsfvsygsewatslpegdnettlvkdklfpkmvaceikrwgptgleeeqgmcvlapnvinqylflilwfaiifciacnclsvlfaltklvfvlgsykrllasaflkdelhykhmffnigtsgrvllqivatnvsprvfesimanlatkliaerlkgngkgs
'Mle-Panxα10A' mrlsekstsedcarrwgitiddgwdqlnrsfmfgllvvmgttvtvrqytgsviscdgfkkfgstfaedycwtqgqytvlegydqpnqnipypgifpeelshclsedlingtrlkcpdpdqllsptrishlwyqwvpfyfwlaaaaffmpyllyknfgigdikplvrflhnpvesdqelkkmtdkaatwlfykfdlymseqsllasltnkhglglsvvfvkilyaavsfgcflltadmfsigdfktygsewinklklednlateekdklfpkmvacevkrwgasgieeeqgmcvlapnvinqylflilwfclvfvmfcnivsifaslikllftygsyrrllstaflrddsaikhmyfnvgssgrlilhvlanntaprvfedilltlapkliqrklrak----
'Mle-Panxα3'   lllgslgtiknlsifkdlslddwldqmnrtfmflllcfmgtivavsqytgkniscdgftkfgedfsqdycwtqglytikeaydlpesqipypgiipenvpacrehalknggkivcppedqvkpltrarhlwyqwipfyfwviapvfylpymfvkrmgldrmkpllkimsdhcttetpseeiivkcadwvynsivdrlsegsswtswrnrhglglavlvskfmylggsvlvmmmttlmfqvgdfktygiewlrqfpnpenystsvkhklfpkmvaceikrwgttgleeengmcvlapnviyqyiflimwfalaitictnfgniffylfkltatrytynklvatgfshkhpgwkfmyyrigtsgrvllnivaqntnpiifgaimekltpsvikhlrighvpge
'Mle-Panxα1'   mifeicqeikraqscrkfaidgpfdwtnriimptlmviccflqtftfmfgsniscigfeklernfveeycwtqgiytskaaynmp-lhtpypgivpeydpvtqkywlpcg----------veeedkayhlwyqwvpfyflavavgyylpflilkgsklhqvkplitylmnqrnletdpnhlvgklshwifrqlvsrfaatstirmywhdwglvllvcsvkilyltvslihlfatakmfhignwftygimfarr---snshtthvkdvffpkmvackietwsftgknhlhgmcvlalnvmnqylflivwyvnviiiflnsisciytivkfcspnivhhrivnssslddhhdftrmfgyvgpsgriilakmsehmpgymlkqvakkvtekidieneknrgrap
;
end;
```

#### Usage example 3
`$: sb Drosophila.nex -cts clean`

#### Output
```
LOCUS       concatination           1586 aa                     UNK 01-JAN-1980
DEFINITION
ACCESSION   concatination
VERSION     concatination
KEYWORDS    .
SOURCE      .
  ORGANISM  .
            .
FEATURES             Location/Qualifiers
     Mle-Panxα12     1..401
     Mle-Panxα10A    402..798
     Mle-Panxα3      799..1199
     Mle-Panxα1      1200..1586
ORIGIN
        1 mvidilsgfk gitpfkgitl ddgwdqinrs fmfvlcvlmg tvvtvrqyag giiscdgftk
       61 ysgsfsedyc wtqglytike aydlltmnvp ypgvipedmp tciereling grvscpdpet
      121 vkpptrvyhl wyqwvpfyfw laaaafffpy liykhfgvgd lkpliqmlhn pivdegdqnc
      181 maekasmwlf yklnvfmnen tifailtekh rlffivmlvk vlyliisila lyltdemfhi
      241 gsfvsygsew atslpegdne ttlvkdklfp kmvaceikrw gptgleeeqg mcvlapnvin
      301 qylflilwfa iifciacncl svlfaltklv fvlgsykrll asaflkdelh ykhmffnigt
      361 sgrvllqiva tnvsprvfes imanlatkli aerlkgngkg smrlseksts edcarrwgit
      421 iddgwdqlnr sfmfgllvvm gttvtvrqyt gsviscdgfk kfgstfaedy cwtqgqytvl
      481 egydqpnqni pypgifpeel shclsedlin gtrlkcpdpd qllsptrish lwyqwvpfyf
      541 wlaaaaffmp yllyknfgig dikplvrflh npvesdqelk kmtdkaatwl fykfdlymse
      601 qsllasltnk hglglsvvfv kilyaavsfg cflltadmfs igdfktygse winklkledn
      661 lateekdklf pkmvacevkr wgasgieeeq gmcvlapnvi nqylflilwf clvfvmfcni
      721 vsifaslikl lftygsyrrl lstaflrdds aikhmyfnvg ssgrlilhvl anntaprvfe
      781 dilltlapkl iqrklrakll lgslgtiknl sifkdlsldd wldqmnrtfm flllcfmgti
      841 vavsqytgkn iscdgftkfg edfsqdycwt qglytikeay dlpesqipyp giipenvpac
      901 rehalknggk ivcppedqvk pltrarhlwy qwipfyfwvi apvfylpymf vkrmgldrmk
      961 pllkimsdhc ttetpseeii vkcadwvyns ivdrlsegss wtswrnrhgl glavlvskfm
     1021 ylggsvlvmm mttlmfqvgd fktygiewlr qfpnpenyst svkhklfpkm vaceikrwgt
     1081 tgleeengmc vlapnviyqy iflimwfala itictnfgni ffylfkltat rytynklvat
     1141 gfshkhpgwk fmyyrigtsg rvllnivaqn tnpiifgaim ekltpsvikh lrighvpgem
     1201 ifeicqeikr aqscrkfaid gpfdwtnrii mptlmviccf lqtftfmfgs niscigfekl
     1261 ernfveeycw tqgiytskaa ynmplhtpyp givpeydpvt qkywlpcgve eedkayhlwy
     1321 qwvpfyflav avgyylpfli lkgsklhqvk plitylmnqr nletdpnhlv gklshwifrq
     1381 lvsrfaatst irmywhdwgl vllvcsvkil yltvslihlf atakmfhign wftygimfar
     1441 rsnshtthvk dvffpkmvac kietwsftgk nhlhgmcvla lnvmnqylfl ivwyvnviii
     1501 flnsisciyt ivkfcspniv hhrivnsssl ddhhdftrmf gyvgpsgrii lakmsehmpg
     1561 ymlkqvakkv tekidienek nrgrap
//
```