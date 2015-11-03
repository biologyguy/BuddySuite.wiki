## --lowercase, -lc
### Description
Convert all sequences to lowercase characters (if supported by the output format).

### Example
#### Input file: Panx.phy
```phylip
 4 100
Ate-PanxβG  MVAVATDLKELLVIKGKSRIDTFSDQYNRIFIVRLLMVCTIIMGFSWYTDSISCIVPETHNLD---GDFVSAACWIQGVYVFKELTSRVDK---VAYFGM
Ate-PanxβD  MASQINSIKSLLTIKPKSRNDDYTDQFHRIFMVKMSMVASLLLGLNWVKDTITCIIPGTAGIS---GDYVHQACWIQGFYIYRDLQHTPGK---FGLFGI
Hvu-PanxβI  MIGLESDLRRILTVTLKARHDDLTDQLNRLIMVKLFLVCCLIMGISWFTDSINCIVPAINTVE---TAFVSQACWIQGFYVFKPLMTRFD----VAFFGI
Che-PanxβF  M-VVVRSLKDILALKIKARHDSPCDQFSRLFMTKMFLIAAVIMGFDYFSDRISCIHPKKTDLT---KEFIHAACWISGFYVYKEMRDRPRE---SGYYGI

 2 86
Mle-Panxα9  ----mldilskf------------kgvtpfkgitiddgwdqlnrsfmfvllvvmgttvtvr-qytgsvisc--------dgfkkfg
Mle-Panxα6  -m--lleilanf------------kgatpfkeivlddkwdqinrcymfllcvifgtvvtfr-qytggiiac--------dgltkfs

```

#### Usage example
`$: alb Panx.phy -lc`

#### Output
```phylip
 4 100
Ate-PanxβG  mvavatdlkellvikgksridtfsdqynrifivrllmvctiimgfswytdsiscivpethnld---gdfvsaacwiqgvyvfkeltsrvdk---vayfgm
Ate-PanxβD  masqinsikslltikpksrnddytdqfhrifmvkmsmvaslllglnwvkdtitciipgtagis---gdyvhqacwiqgfyiyrdlqhtpgk---fglfgi
Hvu-PanxβI  miglesdlrriltvtlkarhddltdqlnrlimvklflvcclimgiswftdsincivpaintve---tafvsqacwiqgfyvfkplmtrfd----vaffgi
Che-PanxβF  m-vvvrslkdilalkikarhdspcdqfsrlfmtkmfliaavimgfdyfsdriscihpkktdlt---kefihaacwisgfyvykemrdrpre---sgyygi

 2 86
Mle-Panxα9  ----mldilskf------------kgvtpfkgitiddgwdqlnrsfmfvllvvmgttvtvr-qytgsvisc--------dgfkkfg
Mle-Panxα6  -m--lleilanf------------kgatpfkeivlddkwdqinrcymfllcvifgtvvtfr-qytggiiac--------dgltkfs
```