# --amend_metadata, -amd

#### Implemented in version 1.3

### Description
Add, delete, or modify the various forms of metadata associated with Biopython record objects. Unlike most sequence flat-file formats, GenBank and EMBL records support rich metadata, so most of what follows will only be visible if outputting to one of these formats; remember that you can always override the output format with the `-o` flag.

**Note**: *Features* cannot be modified with amend_metadata. For this, please use [--annotate](SB-Annotate).

### Arguments
Only the first argument is required. If passing in more than one argument, be aware that **order matters**!

#### Attribute ( _str_ )
Any of the following known attribute types are officially supported and described in the examples below. 

```text
source       date         description
comment      origin       references
dbxrefs      topology     data_file_division
organism
```

Arbitrary attributes can also be specified, but will have no visible effect from the command line. If using the API, however, then this function allows you to add/modify custom attributes.

Specifying an attribute without any further parameters will delete that attribute.

#### Substitution ( _str_ )
**Optional**. Set the attribute to a new value. If the next parameter is not specified, then the entire attribute value will be replaced.

#### Regex pattern ( _regex_ )
**Optional**. Allows you to modify a particular piece of an attribute. Only the regular expression matches will be replaced.


### Examples
#### Input file: Perp1.gb
```genbank
LOCUS       NP_057543                189 aa            linear   PRI 02-OCT-2017
DEFINITION  marginal zone B- and B1-cell-specific protein precursor [Homo
            sapiens].
ACCESSION   NP_057543
VERSION     NP_057543.2
KEYWORDS    RefSeq.
SOURCE      Homo sapiens (human)
  ORGANISM  Homo sapiens
            Eukaryota; Metazoa; Chordata; Craniata; Vertebrata; Euteleostomi;
            Mammalia; Eutheria; Euarchontoglires; Primates; Haplorrhini;
            Catarrhini; Hominidae; Homo.
REFERENCE   1  (residues 1 to 189)
  AUTHORS   Kanda M, Tanaka C, Kobayashi D, Tanaka H, Shimizu D, Shibata M,
            Takami H, Hayashi M, Iwata N, Niwa Y, Yamada S, Fujii T, Nakayama G,
            Fujiwara M and Kodera Y.
  TITLE     Epigenetic suppression of the immunoregulator MZB1 is associated
            with the malignant phenotype of gastric cancer
  JOURNAL   Int. J. Cancer 139 (10), 2290-2298 (2016)
   PUBMED   27459504
  REMARK    GeneRIF: Low MZB1 expression was an independent prognostic factor
            for recurrence after curative gastrectomy and was associated
            significantly with increased hematogenous recurrence. MZB1 acts as a
            suppressor of GC. Low MZB1 expression in the primary GC tissue is
            predictive of recurrence after curative resection.
COMMENT     ##Evidence-Data-START##
            Transcript exon combination :: SRR1163658.383927.1,
            RNAseq introns              :: single sample supports all introns
            ##Evidence-Data-END##
            VALIDATED REFSEQ: This record has undergone validation or
            preliminary review. The reference sequence was derived from
            BU601458.1 and BC021275.2.
            On Nov 13, 2006 this sequence version replaced gi:7706003.
            Publication Note:  This RefSeq record includes a subset of the
            publications that are available for this gene. Please see the Gene
            record to access additional publications.
            SRR1163657.99142.1 [ECO:0000332]
            SAMEA1968540, SAMEA2155628
            [ECO:0000348]
FEATURES             Location/Qualifiers
     CDS             1..189
                     /gene="MZB1"
                     /gene_synonym="MEDA-7; PACAP; pERp1"
                     /coded_by="NM_016459.3:61..630"
                     /db_xref="CCDS:CCDS47273.1"
                     /db_xref="GeneID:51237"
                     /db_xref="HGNC:HGNC:30125"
                     /db_xref="MIM:609447"
ORIGIN
        1 mrlslpllll llgawaipgg lgdrapltat apqlddeemy sahmpahlrc dacravayqm
       61 wqnlakaetk lhtsnsggrr elselvytdv ldrscsrnwq dygvrevdqv krltgpglse
      121 gpepsisvmv tggpwptrls rtclhylgef gedqiyeahq qgrgaleall cggpqgacse
      181 kvsatreel
//
```

#### Usage example 1
Modify 'source'

`$: sb Perp1.gb -amd `

#### Output
```genbank

```

#### Usage example 2

`$: sb Perp1.gb -amd `
    
#### Output
```

```

#### Usage example 3
`$: sb Perp1.gb -amd `

#### Output
```genbank

```