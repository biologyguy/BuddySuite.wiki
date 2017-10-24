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
source       date         description/definition
organism     taxonomy     sequence_version
keywords     topology     data_file_division     
references   comment      dblink/dbxrefs
```

Arbitrary attributes can also be specified, but will have no visible effect from the command line. If using the API, however, then this function allows you to add/modify custom attributes.

Specifying an attribute without any further parameters will delete that attribute.

#### Substitution ( _str_ )
**Optional**. Set the attribute to a new value. If the next parameter is not specified, then the entire attribute value will be replaced.

#### Regex pattern ( _regex_ )
**Optional**. Allows you to modify a particular piece of an attribute. Only the regular expression matches will be replaced.


### Examples
The first three examples will all modify the definition line, illustrating how the three arguments are used together.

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
            for recurrence after curative gastrectomy.
COMMENT     ##Evidence-Data-START##
            Transcript exon combination :: SRR1163658.383927.1,
            RNAseq introns              :: single sample supports all introns
            ##Evidence-Data-END##
            On Nov 13, 2006 this sequence version replaced gi:7706003.
            Publication Note:  Additional publications available.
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
Delete an attribute value by only passing in a single argument

`$: sb Perp1.gb -amd definition`

#### Output
```genbank
LOCUS       NP_057543                189 aa            linear   PRI 02-OCT-2017
DEFINITION  .
ACCESSION   NP_057543
VERSION     NP_057543.2
KEYWORDS    RefSeq.
SOURCE      Homo sapiens (human)
  ORGANISM  Homo sapiens
            Eukaryota; Metazoa; Chordata; Craniata; Vertebrata; Euteleostomi;
            Mammalia; Eutheria; Euarchontoglires; Primates; Haplorrhini;
            Catarrhini; Hominidae; Homo.
...
       61 wqnlakaetk lhtsnsggrr elselvytdv ldrscsrnwq dygvrevdqv krltgpglse
      121 gpepsisvmv tggpwptrls rtclhylgef gedqiyeahq qgrgaleall cggpqgacse
      181 kvsatreel
//

```

#### Usage example 2
Replace an attribute by passing in a replacement argument

`$: sb Perp1.gb -amd definition "Dummy text passed into definition line"`
    
#### Output
```genbank
LOCUS       NP_057543                189 aa            linear   PRI 02-OCT-2017
DEFINITION  Dummy text passed into definition line.
ACCESSION   NP_057543
VERSION     NP_057543.2
KEYWORDS    RefSeq.
SOURCE      Homo sapiens (human)
  ORGANISM  Homo sapiens
            Eukaryota; Metazoa; Chordata; Craniata; Vertebrata; Euteleostomi;
            Mammalia; Eutheria; Euarchontoglires; Primates; Haplorrhini;
            Catarrhini; Hominidae; Homo.
...
       61 wqnlakaetk lhtsnsggrr elselvytdv ldrscsrnwq dygvrevdqv krltgpglse
      121 gpepsisvmv tggpwptrls rtclhylgef gedqiyeahq qgrgaleall cggpqgacse
      181 kvsatreel
//
```

#### Usage example 3
Specify a regular expression to only replace part of an attribute. *NOTE* that the regex is the *FINAL* (third) argument, which may feel awkward and will probably trip you up at some point... Apologies for this, but implementing it this way allows the three arguments to work together in a more logical and fluid fashion than the alternatives.
 
`$: sb Perp1.gb -amd definition "antibody recognition" "B\-.*specific"`

#### Output
```genbank
LOCUS       NP_057543                189 aa            linear   PRI 02-OCT-2017
DEFINITION  marginal zone antibody recognition protein precursor [Homo sapiens].
ACCESSION   NP_057543
VERSION     NP_057543.2
KEYWORDS    RefSeq.
SOURCE      Homo sapiens (human)
  ORGANISM  Homo sapiens
            Eukaryota; Metazoa; Chordata; Craniata; Vertebrata; Euteleostomi;
            Mammalia; Eutheria; Euarchontoglires; Primates; Haplorrhini;
            Catarrhini; Hominidae; Homo.
...
       61 wqnlakaetk lhtsnsggrr elselvytdv ldrscsrnwq dygvrevdqv krltgpglse
      121 gpepsisvmv tggpwptrls rtclhylgef gedqiyeahq qgrgaleall cggpqgacse
      181 kvsatreel
//
```

#### Usage example 4
Modify 'source'

`$: sb Perp1.gb -amd source "Japanese male" "human"`

#### Output
```genbank
LOCUS       NP_057543                189 aa            linear   PRI 02-OCT-2017
DEFINITION  marginal zone B- and B1-cell-specific protein precursor [Homo
            sapiens].
ACCESSION   NP_057543
VERSION     NP_057543.2
KEYWORDS    RefSeq.
SOURCE      Homo sapiens (Japanese male)
  ORGANISM  Homo sapiens
            Eukaryota; Metazoa; Chordata; Craniata; Vertebrata; Euteleostomi;
            Mammalia; Eutheria; Euarchontoglires; Primates; Haplorrhini;
            Catarrhini; Hominidae; Homo.
...
       61 wqnlakaetk lhtsnsggrr elselvytdv ldrscsrnwq dygvrevdqv krltgpglse
      121 gpepsisvmv tggpwptrls rtclhylgef gedqiyeahq qgrgaleall cggpqgacse
      181 kvsatreel
//
```

#### Usage example 5
Modify 'date'. Values are restricted to dates in the form 'DD-MMM-YYYY' (all caps); passing in a value that does not meet this constraint will result in a date of '01-JAN-1980'.

`$: sb Perp1.gb -amd date "MAR" "[A-Z]{3}"`

#### Output
```genbank
LOCUS       NP_057543                189 aa            linear   PRI 02-MAR-2017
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
...
       61 wqnlakaetk lhtsnsggrr elselvytdv ldrscsrnwq dygvrevdqv krltgpglse
      121 gpepsisvmv tggpwptrls rtclhylgef gedqiyeahq qgrgaleall cggpqgacse
      181 kvsatreel
//
```

#### Usage example 6
Modify 'comment'.

`$: sb Perp1.gb -amd comment "Oct 23, 2017 this sequence was updated." "[A-Z][a-z]{2} [0-9]{2}, [0-9]{4}.*?\."`

#### Output
```genbank
LOCUS       NP_057543                189 aa            linear   PRI 02-OCT-2017
DEFINITION  marginal zone B- and B1-cell-specific protein precursor [Homo
            sapiens].
ACCESSION   NP_057543
...
  REMARK    GeneRIF: Low MZB1 expression was an independent prognostic factor
            for recurrence after curative gastrectomy.
COMMENT     ##Evidence-Data-START##
            Transcript exon combination :: SRR1163658.383927.1,
            RNAseq introns              :: single sample supports all introns
            ##Evidence-Data-END##
            On Oct 23, 2017 this sequence was updated.
            Publication Note:  Additional publications available.
            SRR1163657.99142.1 [ECO:0000332]
            SAMEA1968540, SAMEA2155628
            [ECO:0000348]
FEATURES             Location/Qualifiers
...
       61 wqnlakaetk lhtsnsggrr elselvytdv ldrscsrnwq dygvrevdqv krltgpglse
      121 gpepsisvmv tggpwptrls rtclhylgef gedqiyeahq qgrgaleall cggpqgacse
      181 kvsatreel
//
```

#### Usage example 7
Modify 'structured comments' (still accessed using the word 'comment'). Structured comments are rather finicky under the hood, so SeqBuddy does not currently provide a mechanism for adding new ones to records. You can delete or amend those that already exist though. A structured comment looks something like this:

```text
##Evidence-Data-START##
Transcript exon combination :: SRR1163658.383927.1,
RNAseq introns              :: single sample supports all introns
##Evidence-Data-END##
```
Be aware that the hash marks (#) and '-START' '-END' are added automatically, and cannot be modified except by deleting the entire structured comment.

`$: sb Perp1.gb -amd comment "Expression Output" ".*Evidence-Data.*"`

#### Output
```genbank
LOCUS       NP_057543                189 aa            linear   PRI 02-OCT-2017
DEFINITION  marginal zone B- and B1-cell-specific protein precursor [Homo
            sapiens].
ACCESSION   NP_057543
...
  REMARK    GeneRIF: Low MZB1 expression was an independent prognostic factor
            for recurrence after curative gastrectomy.
COMMENT     ##Expression Output-START##
            Transcript exon combination :: SRR1163658.383927.1,
            RNAseq introns              :: single sample supports all introns
            ##Expression Output-END##
            On Nov 13, 2006 this sequence version replaced gi:7706003.
            Publication Note:  Additional publications available.
            SRR1163657.99142.1 [ECO:0000332]
            SAMEA1968540, SAMEA2155628
            [ECO:0000348]
FEATURES             Location/Qualifiers
...
       61 wqnlakaetk lhtsnsggrr elselvytdv ldrscsrnwq dygvrevdqv krltgpglse
      121 gpepsisvmv tggpwptrls rtclhylgef gedqiyeahq qgrgaleall cggpqgacse
      181 kvsatreel
//
```
#### Usage example 8
Modify 'organism'. *NOTE* that this does not change the long-form 'taxonomy' attribute, only the 'organism' attribute. See the next example to modify 'taxonomy'.

`$: sb Perp1.gb -amd organism "Homo sapiens sapiens"`

#### Output
```genbank
LOCUS       NP_057543                189 aa            linear   PRI 02-OCT-2017
DEFINITION  marginal zone B- and B1-cell-specific protein precursor [Homo
            sapiens].
ACCESSION   NP_057543
VERSION     NP_057543.2
KEYWORDS    RefSeq.
SOURCE      Homo sapiens (human)
  ORGANISM  Homo sapiens sapiens
            Eukaryota; Metazoa; Chordata; Craniata; Vertebrata; Euteleostomi;
            Mammalia; Eutheria; Euarchontoglires; Primates; Haplorrhini;
            Catarrhini; Hominidae; Homo.
...
       61 wqnlakaetk lhtsnsggrr elselvytdv ldrscsrnwq dygvrevdqv krltgpglse
      121 gpepsisvmv tggpwptrls rtclhylgef gedqiyeahq qgrgaleall cggpqgacse
      181 kvsatreel
//
```

#### Usage example XX
Modify 'data_file_division'. The data_file_division is a three letter upper case code from the following list of values:

```
'BCT' 'CON' 'ENV' 'EST' 'GSS' 'HTC' 'HTG' 
'INV' 'MAM' 'PAT' 'PHG' 'PLN' 'PRI' 'ROD' 
'STS' 'SYN' 'UNA' 'UNK' 'VRL' 'VRT'
```
If any other values are encountered, the output will usually be changed to 'UNK'.

`$: sb Perp1.gb -amd data_file_division "PAT"`

#### Output
```genbank
LOCUS       NP_057543                189 aa            linear   PAT 02-OCT-2017
DEFINITION  marginal zone B- and B1-cell-specific protein precursor [Homo
            sapiens].
ACCESSION   NP_057543
VERSION     NP_057543.2
...
       61 wqnlakaetk lhtsnsggrr elselvytdv ldrscsrnwq dygvrevdqv krltgpglse
      121 gpepsisvmv tggpwptrls rtclhylgef gedqiyeahq qgrgaleall cggpqgacse
      181 kvsatreel
//
```
