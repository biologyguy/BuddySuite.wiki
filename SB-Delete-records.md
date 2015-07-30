## --delete_records, -dr

### Description
Delete all sequences with IDs containing a regular expression pattern match. The remaining sequences are returned to stdout, and a list of the deleted sequences are sent to stderr.

### Positional argument
A simple string or [regular expression](https://docs.python.org/3.4/library/re.html#regular-expression-syntax). To avoid issues with special characters, make a habit of adding 'single quotes' around the search term.

### Modifiers
#### --params/-p
An integer can be passed in to specify how many columns the deleted ids should be arranged in.

#### --quiet/-q
Suppress the stderr list of deleted IDs.

### Examples
#### input file: C-terms.fa
    >Dme-Panxδ1
    YKLLGSLKSYLKWQIQTDNAVFRLHNSFTTVLLLTCSLIITATQYVGQPI
    >Dme-Panxδ2
    MDVFGSVKGLLKIDQVDNNVFRMHYKATVIILIAFSLLVTSRQYIGDPID
    >Dme-Panxδ3
    GFIKIDNMVFRCHYRITAILFTCCIIVTANNLIGDPISCIIPMHVINTFC
    >Dme-Panxδ4
    MAAVKPLSKYLQFKVHIYDAIFTLHSKVTVALLLACTFLLSSKQYFGDPI
    >Mle-Panxα1 cDNA - ML078817.
    MYWIFEICQEIKRAQSCRKFAIDGPFDWTNRIIMPTLMVICCFLQTFTFM
    >Mle-Panxα5 cDNA - ML223536a.
    MIYWVWAVFKRMAPFKVVTLDDRWDQMNRSFMMPLTMSFAYLIDYGIIAG
    >Mle-Panxα6 cDNA - ML25993a.
    MLLEILANFKGATPFKEIVLDDKWDQINRCYMFLLCVIFGTVVTFRQYTG
    >Mle-Panxα9 cDNA - ML47742a.
    MLDILSKFKGVTPFKGITIDDGWDQLNRSFMFVLLVVMGTTVTVRQYTGS

#### usage example 1
`$: sb C-terms.fa -dr 'Dme'`

#### output 
    # ####################### Deleted records ######################## #
    Dme-Panxδ1
    Dme-Panxδ2
    Dme-Panxδ3
    Dme-Panxδ4
    # ################################################################ #
    >Mle-Panxα1 cDNA - ML078817.
    MYWIFEICQEIKRAQSCRKFAIDGPFDWTNRIIMPTLMVICCFLQTFTFM
    >Mle-Panxα5 cDNA - ML223536a.
    MIYWVWAVFKRMAPFKVVTLDDRWDQMNRSFMMPLTMSFAYLIDYGIIAG
    >Mle-Panxα6 cDNA - ML25993a.
    MLLEILANFKGATPFKEIVLDDKWDQINRCYMFLLCVIFGTVVTFRQYTG
    >Mle-Panxα9 cDNA - ML47742a.
    MLDILSKFKGVTPFKGITIDDGWDQLNRSFMFVLLVVMGTTVTVRQYTGS

#### usage example 2
`$: sb C-terms.fa -dr '.*Panx[αδ][1-2]' -p 3`

#### output 
    # ####################### Deleted records ######################## #
    Dme-Panxδ1	Dme-Panxδ2	Mle-Panxα1
    # ################################################################ #
    >Dme-Panxδ3
    GFIKIDNMVFRCHYRITAILFTCCIIVTANNLIGDPISCIIPMHVINTFC
    >Dme-Panxδ4
    MAAVKPLSKYLQFKVHIYDAIFTLHSKVTVALLLACTFLLSSKQYFGDPI
    >Mle-Panxα5 cDNA - ML223536a.
    MIYWVWAVFKRMAPFKVVTLDDRWDQMNRSFMMPLTMSFAYLIDYGIIAG
    >Mle-Panxα6 cDNA - ML25993a.
    MLLEILANFKGATPFKEIVLDDKWDQINRCYMFLLCVIFGTVVTFRQYTG
    >Mle-Panxα9 cDNA - ML47742a.
    MLDILSKFKGVTPFKGITIDDGWDQLNRSFMFVLLVVMGTTVTVRQYTGS

#### usage example 3
`$: sb C-terms.fa -dr 'Mle' -q`

#### output
    >Dme-Panxδ1
    YKLLGSLKSYLKWQIQTDNAVFRLHNSFTTVLLLTCSLIITATQYVGQPI
    >Dme-Panxδ2
    MDVFGSVKGLLKIDQVDNNVFRMHYKATVIILIAFSLLVTSRQYIGDPID
    >Dme-Panxδ3
    GFIKIDNMVFRCHYRITAILFTCCIIVTANNLIGDPISCIIPMHVINTFC
    >Dme-Panxδ4
    MAAVKPLSKYLQFKVHIYDAIFTLHSKVTVALLLACTFLLSSKQYFGDPI