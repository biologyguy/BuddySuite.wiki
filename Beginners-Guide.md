#Installing BuddySuite
For detailed installation instructions, check out the [Installation Guide](https://github.com/biologyguy/BuddySuite/wiki/Installation-Guide).

#Getting started with BuddySuite
First and foremost, you want to make sure you've installed everything correctly. If you have the programs in your path, you should be able to say:
```
$: which seqbuddy
```
or any other tool/alias/symbolic link you have set up, and get the full path of the program. If ```which``` returns no output, then you probably did not install the programs, or they weren't added to your path for some reason.

Once you have the programs installed correctly, for information on the functions of each program, you can say
```
$: seqbuddy -h
```
to see a list of functions and some basic usage instructions. However, for more detailed descriptions of the tools and functions, check out the wiki pages.

We recommend that you set aliases which map seqbuddy as sb, alignbuddy as alb, phylobuddy as pb, and databasebuddy as db, as it's easier to write. The easiest way to do this is to copy the following into your _.bashrc_ file, located in your root (usually ~/) directory:
```
alias sb="seqbuddy"
alias alb="alignbuddy"
alias pb="phylobuddy"
alias db="databasebuddy"
```
However, make sure that these names do not conflict with any other tools or aliases you have set. In most of our documentation, we will refer to the tools by these aliases.

##Usage Examples
All of the BuddySuite modules save for DatabaseBuddy are used in this fashion:
```
$: sb "path to file" <command> <arguments>
```
For instance, the command
``` 
$: sb Mnemiopsis_cds.fa -tr
```
will take the DNA sequences in _Mnemiopsis\_cds.fa_ and translate them to amino acid sequences. The resultant file will be printed into the terminal, along with any error messages or warnings that come up. 

If you'd like to save the output to a file, you could do the following:
```
$: sb Mnemiopsis_cds.fa -tr > Mnemiopsis_pep.fa
```
The '>' operator in the bash shell redirects the output of a program into the specified file path. If the file does not exist, it will make one, but be warned, it will overwrite any file with the same path without warning. Additionally, the '>' operator will only redirect things printed to _stdout_, and not _stderr_. In practice, this means that errors and warnings will still be printed to the console and will not be sent to the file.

Let's say you wanted to take this amino acid sequence you've made and find its molecular weight. You could easily say
```
$: sb Mnemiopsis_pep.fa -mw
```
and get the result that way. However, let's say hypothetically that you didn't want to go through the trouble of running commands one by one, creating intermediate files for every single step. In that case, you could say
```
$: sb Mnemiopsis_cds.fa -tr | sb -mw
```
The '|' (pipe) operator in the bash shell redirects the output of one program as the input of another. That way, instead of feeding a file into SeqBuddy, you can redirect the output of SeqBuddy (or any other program for that matter) as the input.

By chaining commands and tools using pipes, you can use the BuddySuite to build pipelines as such:
```
$: sb Mnemiopsis_cds.fa -tr | alb -ga clustalo | alb -trm gappyout | pb -gt raxml -o nex > Mnemiopsis_tree.nex
```
This sequence of commands uses SeqBuddy to translate the DNA sequences into amino acid sequences. It then sends the output to AlignBuddy to run through clustalomega and generate a multiple sequence alignment, which then is fed back into AlignBuddy to be cleaned up using the Trimal gappyout algorithm. Finally, this is sent to PhyloBuddy which uses RAxML to build a phylogenetic tree and save it as a nexus file.

For more information on how specific functions and tools work, check out the wiki pages.