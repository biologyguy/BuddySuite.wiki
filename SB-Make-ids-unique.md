## --make_ids_unique, -miu

### Description
It is often problematic if multiple records in a single file have the exact same ID, so use this tool to prepend numbers to the ends of repeated IDs to make them unique.

### Example
#### Input file: Duplicates.fa
```fasta
>Seq10A
mrlsekstshdckacitrshnddcarrwgitiddgwdqlnrsfmfgllvv
>Seq10B
mrlqekstshdckacitrshnedcarrwgitiddgwdqlnrsfmfgllvg
>Seq11
mlisslvqfsrlspfkeitiddgwdqlnrsfmfvlmvicgtivtvrqhtg
>Seq12
mvidilsgfkgitpfkgitlddgwdqinrsfmfvlcvlmgtvvtvrqyag
>Seq12
mkidilsgfkgitpfkgitlddgwdqinrsfmfvlcvlmgtvvtvrqyag
>Seq12
mvifilsgfkgitpfygitlddgwsqinrsfmfvlcvlmgtvvtvrqyaa
>Seq13
sfrseafvdeycwtqgiytlreaydlentkipypgiipegfpncmpyerw
```
#### Usage example

`$: sb Duplicates.fa -miu`

#### Output
```fasta
>Seq10A
mrlsekstshdckacitrshnddcarrwgitiddgwdqlnrsfmfgllvv
>Seq10B
mrlqekstshdckacitrshnedcarrwgitiddgwdqlnrsfmfgllvg
>Seq11
mlisslvqfsrlspfkeitiddgwdqlnrsfmfvlmvicgtivtvrqhtg
>Seq12-1 Seq12
mvidilsgfkgitpfkgitlddgwdqinrsfmfvlcvlmgtvvtvrqyag
>Seq12-2 Seq12
mkidilsgfkgitpfkgitlddgwdqinrsfmfvlcvlmgtvvtvrqyag
>Seq12-3 Seq12
mvifilsgfkgitpfygitlddgwsqinrsfmfvlcvlmgtvvtvrqyaa
>Seq13
sfrseafvdeycwtqgiytlreaydlentkipypgiipegfpncmpyerw
```
