<p align="center"><img src="https://raw.githubusercontent.com/biologyguy/BuddySuite/master/images/AlignBuddy-logo.gif" width=40%/></p>
___
## A friend to take care of your alignment files 
AlignBuddy is a command line program and Python3 API for quickly and easily reading, writing, analyzing, and manipulating alignment files in common formats including NEXUS, PHYLIP, and Stockholm. There is an emphasis on simplicity and interoperability, as formats are automatically detected and input can be file paths, handles, or pipes. The AlignBuddy tools can be broadly grouped into two classes; tools that manipulate your data and return a new alignment and tools that perform some analysis and return a non-alignment result. Each of the tools currently implemented in the command line UI have been documented in these wiki-pages, including use cases to demonstrate the tools in action. The flags chosen are hopefully rational, and care has been taken to minimize the number of positional arguments to make the learning curve as shallow as possible.

## Command line sequence manipulation tools
### Modifying flags
*Flag* | *Brief Description*
------ | ----------
-o --out_format | Specify the format you want the output returned in.
-i --in_place | Rewrites the FIRST input file with the final output. Be careful!
-q --quiet | Suppress stderr messages.
-f --format | Force read a [specific BioPython format](http://biopython.org/wiki/AlignIO#File_Formats). This may allow you to use some of the tools on some formats not auto-read by AlignBuddy, but no promises.
-t --test | Run the function and return any stderr/stdout other than the alignment

### Functions
*Function* | *Flag* | *Parameters* | *Brief Description*
---------- | -------- | ---------- | ----------
[clean_seq](https://github.com/biologyguy/BuddySuite/wiki/AlignBuddy/Clean-sequence) | -cs | None | Strip out non-sequence characters, such as stops (*) and gaps (-)
[uppercase](https://github.com/biologyguy/BuddySuite/wiki/AlignBuddy/Uppercase) | -uc | None | Convert all sequences to uppercase
[lowercase](https://github.com/biologyguy/BuddySuite/wiki/AlignBuddy/Lowercase) | -lc | None | Convert all sequences to lowercase