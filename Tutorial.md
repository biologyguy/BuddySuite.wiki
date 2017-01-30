# Getting to know BuddySuite
So you've heard/read that the BuddySuite tool kits can [make your life easier](http://biorxiv.org/content/early/2016/12/15/040675) and you've [installed it on your machine](Installation-Guide), but now what? There are over 100 tools spread across four separate programs ([SeqBuddy](SeqBuddy), [AlignBuddy](AlignBuddy), [PhyloBuddy](PhyloBuddy), and [DatabaseBuddy](DatabaseBuddy)), which is a bit much to just dive right into. Below is a collection of workflows that you may find useful in your day-to-day work, giving you a sampling of the BuddySuite commands so you can become familiar with the general syntax and scope of the tools available.

We will start by downloading a collection of mRNAs using DatabaseBuddy, which will then be used throughout the tutorial.

### Download mRNAs for the BRICK1 gene (brk1) from GenBank using DatabaseBuddy
Below is a screen capture of a DatabaseBuddy session where mRNAs for the cytoskeleton protein BRK1 are pulled from GenBank. To get a description of what you are doing at each step, type `help` and the keyword being called before running the actual commands . For example, before running the first command `database ncbi_nuc`, do the following:
```
DbBuddy> help database
>> Reset the database(s) to be searched. Separate multiple databases with spaces.
>> Currently set to: ncbi_nuc, ncbi_prot, uniprot, ensembl
>> Valid choices: all, ncbi_nuc, ncbi_prot, uniprot, ensembl
```

And you can always type the word `help` on it's own to get a full list of available commands.

<img src="https://raw.githubusercontent.com/biologyguy/BuddySuite/master/examples/download_mRNAs/db_brk1_download.png" />

One common 'gotcha' with DatabaseBuddy happens during the final `write` step. You MUST first specify the format you want to write your fetched sequences in (in this case, we selected GenBank format), otherwise you will create a summary file with no sequence data.

