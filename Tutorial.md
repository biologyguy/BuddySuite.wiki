# Getting to know BuddySuite
So you've heard that the BuddySuite toolkits can [make your life easier](http://biorxiv.org/content/early/2016/12/15/040675) and you've [installed it on your machine](Installation-Guide), but now what? There are over 100 tools spread across four separate programs ([SeqBuddy](SeqBuddy), [AlignBuddy](AlignBuddy), [PhyloBuddy](PhyloBuddy), and [DatabaseBuddy](DatabaseBuddy)), which is a bit much to just dive right into. 

To get you started, the following tutorial will walk you through a full workflow that begins by downloading a collection of RefSeq mRNAs and ends with a phylogenetic tree describing the relationship among those sequences. This should give you a nice sampling of the BuddySuite commands, familiarize you with the general syntax and scope of the tools available, and hopefully whet your appetite for exploring the other functionality not covered here.

Note that we will be using the [short-form aliases](Installation-Guide#creating-aliases-on-unix-systems) of each toolkit throughout the tutorial (alb=AlignBuddy, db=DatabaseBuddy, pb=PhyloBuddy, sb=SeqBuddy), while all tool flags will be given in long-form in the description and short-form in the actual example (e.g., --pull_records, -pr).

So let's begin...

### Download mRNAs for the BRICK1 gene (BRK1) from GenBank using [DatabaseBuddy](DatabaseBuddy)
Below is a screen capture of a DatabaseBuddy session where [RefSeq mRNAs](https://www.ncbi.nlm.nih.gov/books/NBK50679/#RefSeqFAQ.what_is_the_difference_between) are pulled from GenBank for the cytoskeleton protein BRK1. Instead of describing each step here in the tutorial, you are referred to the `help` command inside DatabaseBuddy; simply type `help` and then the keyword before you run the actual example commands. For instance, before running the first command `database ncbi_nuc`, do the following:

```
DbBuddy> help database
>> Reset the database(s) to be searched. Separate multiple databases with spaces.
>> Currently set to: ncbi_nuc, ncbi_prot, uniprot, ensembl
>> Valid choices: all, ncbi_nuc, ncbi_prot, uniprot, ensembl
```

The output will be green in your terminal window, and explains what the `database` command does. You can also type the word `help` on it's own to get a full list of available commands.

[<img src="https://raw.githubusercontent.com/biologyguy/BuddySuite/master/examples/download_mRNAs/db_brk1_download.png" />](https://raw.githubusercontent.com/biologyguy/BuddySuite/master/examples/download_mRNAs/db_brk1_download.png)

One common 'gotcha' with DatabaseBuddy happens during the final `write` step. You MUST first specify the format you want to write your fetched sequences in (in this case, we selected GenBank format), otherwise you will create a summary file with no actual sequence data.

### Analyze and tidy up the BRK1 sequences you have downloaded with [SeqBuddy](SeqBuddy)
We downloaded well over 100 mRNAs. To get an exact count, use the [`--num_seqs`](SB-Number-of-sequences) command:

```bash
$: sb brk1_mRNA.gb -ns
>> 153
```

You may get slightly different results because GenBank is being continuously updated, but you shouldn't have a wildly different number than 153.

Now let's have a look at what was actually downloaded by listing all of the sequence IDs with the [`--list-ids`](SB-List-IDs) command. By passing in the optional argument `5`, the output will be organized into five columns:

```bash
$: sb brk1_mRNA.gb -li 5
>> XM_015069351.1	XM_002925023.3	XM_014607950.2	XM_003217549.3	XM_012471870.1
>> XM_012441180.1	NM_129400.3	NM_127829.3	XM_007254551.2	XM_014006305.1
>> ...
>> XM_008697894.1	XM_006206815.2	NM_001171700.1	NM_001171693.1	NM_001015994.2
>> XM_018093034.1	XM_005796913.1	NM_001111720.1
```

It looks like many of sequences have not been curated (i.e., they are labelled with the XM designation). Let's see exactly how many of the sequences are actually curated by piping the results of the [`--pull_records`](SB-Pull-records) command into the [`--num_seqs`](SB-Number-of-sequences) command:

```bash
$: sb brk1_mRNA.gb -pr "NM_" | sb -ns
>> 14
```

Piping data to and from BuddySuite tools is a core feature of the suite. Whether the piped data comes from a BuddySuite tool or not doesn't matter, so long as the data is sent to [stdout](https://en.wikipedia.org/wiki/Standard_streams#Standard_output_.28stdout.29) in any of the [sequence, alignment, or tree formats supported by the receiving tool](Supported-formats).