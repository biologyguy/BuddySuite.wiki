# Let's sprint!
Welcome to the BuddySuite sprint page for PyCon 2016. BuddySuite is a collection of four distinct modules designed to be 'one-stop-shop' command line tools for common biological data file manipulations (written in Python 3). To get an overview of the functionality, I recommend browsing the individual wikis for a couple of the tools ([SeqBuddy](https://github.com/biologyguy/BuddySuite/wiki/SeqBuddy), [AlignBuddy](https://github.com/biologyguy/BuddySuite/wiki/AlignBuddy), [PhyloBuddy](https://github.com/biologyguy/BuddySuite/wiki/PhyloBuddy), and [DatabaseBuddy](https://github.com/biologyguy/BuddySuite/wiki/DatabaseBuddy)).

While the software itself is targeted at computational biologists, a background in biology is not a prerequisite to participate in the sprint. Furthermore, the specific tasks [outlined below](https://github.com/biologyguy/BuddySuite/wiki/PyCon-Sprint#Sprint-Tasks) span the range of necessary programming prowess, so there's plenty for everyone to sink their teeth into. The primary goal is to polish up the development branch for release of V1.2.

## Setting up your development environment
BuddySuite currently runs on Linux and Mac, but is poorly tested on Windows. If you're a Windows user, I highly recommend installing [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and creating a [Linux virtual machine](https://www.linuxmint.com/).

1. [Clone/fork](https://help.github.com/articles/fork-a-repo/) the repository. 

`$: git clone https://github.com/biologyguy/BuddySuite.git`

2. Move into the repo and switch to the 'development' branch:
```
$: cd BuddySuite
$: git checkout develop
```

3. Run BuddySuite_Installer.py in developer mode

`$: ./BuddySuite_installer.py -d`

4. Read the [developer page](https://github.com/biologyguy/BuddySuite/wiki/Developers) before doing anything else. It will explain how the project is organized and direct you to install a few more development version dependencies.

# Sprint Tasks
### Review wiki pages to ensure accuracy and completeness
**Skill level: _Beginner_** — A great amount of care has been taken to build a comprehensive wiki for the BuddySuite, but documentation can almost always be made better! This task will involve systematically checking the wiki page for each function, ensuring that it is up to date, covers all major use cases, and is free of errors. This will be a great opportunity to learn how to use BuddySuite, as you'll need to kick the tires of each function.

### Expand doc strings
**Skill level: _Beginner_** — [RST info fields](http://www.sphinx-doc.org/en/stable/domains.html#info-field-lists) are being used for very basic in-line documentation, and at minimum every class/function/method should include a brief description and :param, :type, :return, and :rtype tags (maybe get fancy with :raises?). This is another excellent opportunity to familiarize yourself with the many features of the Suite.  

### Upload the project to PyPi (and possibly create a Docker container)
**Skill level: _Intermediate_ (probably?)** — This is actually something I've considered doing for quite a while, but have been putting if off for the stupid reason that I just haven't spent the time to learn how to do it. It would be awesome if users could simply `$pip install buddysuite`, so if you have experience managing software on PyPi, I would love the help on this task.

### Create 'New Version Available' check
**Skill level: _Intermediate_** — BuddySuite already talks to a server to report crashes and usage statistics (opt-in functionality), but it does not currently inform the user if their version is out of date. This task will involve hacking the usage statistics function to also do a version check.

### Full implementation of unit tests (py.test)
**Skill level: _Beginner/Intermediate/Advanced_** — This is high priority and I plan on closing it out before the end of the sprint. The Suite has good unit test coverage, but there a few tricky places that need monkey patching (advanced sprinters) and many places that need to be switched to a new resource management class (less advanced). Details for how unit tests have been implemented can be found [here](https://github.com/biologyguy/BuddySuite/wiki/Unit-tests).

### Break s**t, then fix it (a.k.a. user testing)
**Skill level: _toddler king kong_** — Aside from getting the unit test issue sorted out, I'd be fine if the entire sprint devolved into us rampaging through BuddySuite with ridiculous edge cases in an attempt to find weaknesses. Bonus points if we can also fix those weaknesses.

# Stretch goals
### Flesh out pre-print manuscript for submission to BMC Bioinformatics
**Skill level: _Any_** — If you're in academia and publications matter to you, this may be cool way to get yourself on a paper. I've already [written a short first draft](http://biorxiv.org/content/early/2016/02/22/040675), but want to flesh it out significantly for a July submission. If you're interested in this we'll need to have a candid discussion (before you commit any time to it) about what will warrant sufficient contribution to be co-author. 

### Switch to 'lazy-import'
**Skill level: _Beginner/Intermediate_** — I'm toying with the idea of breaking a PEP8 rule by moving certain imports into certain functions... Some heavy modules are required by a limited number of functions, which is slooooowwwing down execution time of the whole program. This will require some systematic analysis of every function to determine which modules are required where, and then some benchmarking. I'm also open to fancier performance ideas if anyone has them.

### Implement FASTQ support
**Skill level: _Advanced_** — This would be an ambitious task, and may require more-than-passing familiarity with BioPython. SeqBuddy currently handles a decent number of file formats, but chokes on anything that involves per-residue annotation. If anyone thinks they may be interested in looking at this, please get in touch with me ahead of time (I'll do some extra prep-work to maximize the impact of your valuable coding foo).

### Windows support
**Skill level: _Advanced_** — Supporting Windows has been a low priority because my target audience tends to be more Unix-oriented, but it would be nice to be fully cross-platform.

## Dependencies
This project has been written in Python3 and is not backwards compatible with Python2. If Python3 is not currently
 installed on your system, I highly recommend using the free [Anaconda manager](http://continuum.io/downloads#py34)
 from Continuum Analytics (if you experience any difficulty, 
 [click here](https://github.com/biologyguy/BuddySuite/wiki/anaconda)). Alternatively, the software can be downloaded 
 directly from the [Python Software Foundation](https://www.python.org/downloads/).

AlignBuddy and PhyloBuddy can be used to launch a number of third party alignment and tree building programs, but
 installation of these optional programs is up to you. For example, if you wish to use PhyloBuddy to build a 
 phylogenetic tree with RAxML, you will first need to get RAxML into your system PATH. 

All other dependencies come prepackaged with the installer, so you only need to worry about the following if you
 are using the unstable workshop version of BuddySuite.

The SeqBuddy blast, bl2seq, and purge functions require access to the blastp, blastn, and blastdbcmd binaries from the
 [NCBI C++ toolkit](http://www.ncbi.nlm.nih.gov/IEB/ToolBox/CPP_DOC/). If not already in your PATH, SeqBuddy.py will
 attempt to download the binaries if any BLAST dependant functions are called. [BioPython](http://biopython.org/) is
 used heavily by the entire suite; any version earlier than 16.6 will cause unit tests to fail. PhyloBuddy requires 
 [DendroPy](https://pythonhosted.org/DendroPy/) and version 3.0 (beta) of the
 [ETE toolkit](http://etetoolkit.org/download/).
 
## Standalone installation 
The installer will only run on Mac and Linux. If you would like to try the BuddySuite on Windows,
 you will need to install the development version
 ([see below](https://github.com/biologyguy/BuddySuite#development-version-installation)).

[Download the graphical installer](https://raw.github.com/biologyguy/BuddySuite/master/BuddySuite.py)
 and run it from the command line
    
    $: cd /path/to/download/folder
    $: chmod +x BuddySuite.py
    $: ./BuddySuite.py

By default, the installer will create short-form symbolic links for the main tools in your PATH ('sb' for SeqBuddy, 'alb'
 for AlignBuddy, 'pb' for PhyloBuddy, and 'db' for DatabaseBuddy), so they can be accessed quickly ([examples in the
 wiki](https://github.com/biologyguy/buddysuite/wiki) use these short forms). The full names of each tool will also be
 added to PATH. If working outside the context of a graphical OS (on a cluster, for example), the installer will run
 in command-line mode (also accessible with the -cmd flag on graphical systems, if you prefer that).

Once the BuddySuite moves out of beta, the installer will only bundle stable release versions of the BuddySuite. 
 If bugs are found they will be fixed, but the *expected* behavior will not be changed once the release is finalized. 
 Likewise, new features added to the development versions will not become available in the installer until the 
 next release. Versions of each tool or the installer can be displayed using the -v flag.

## Getting started
Once installed, you can access the modules from the command line using their full names:

    $: SeqBuddy -h

Or the shortcuts created by the installer:

    $: sb -h

For a detailed breakdown of the tools available within each module, check out the
 [BuddySuite wiki](https://github.com/biologyguy/BuddySuite/wiki).