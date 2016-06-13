The [Git branching model outlined by Vincent Driessen](http://nvie.com/posts/a-successful-git-branching-model/) has been adopted for development of BuddySuite. In essence, all new work should be done on the 'develop' branch, and any new functions or significant modifications to core functionality should be worked on in a separate feature branch (to be merged with 'develop' once all unit tests pass). Merges with 'master' will be considered release versions, and will be handled by the core dev team.

The Buddy tools are structured so they can be used as importable modules as well as command line programs. If you wish to contribute to the project (and we'd love the help!), new features require five components:

1. A self contained function in the '[MAIN API FUNCTIONS](https://github.com/biologyguy/BuddySuite/wiki/API-functions)' section that accepts a buddy object as input and (usually) returns a new/modified buddy object as output.
2. An entry in the relevant 'flags' dictionary in the [workshop/buddy_resources.py module](https://github.com/biologyguy/BuddySuite/wiki/buddy_resources) (e.g., sb_flags for SeqBuddy). This is processed at runtime to populate argparse, which allows the function to be called from the command line.
3. Wrapper code in the '[COMMAND LINE LOGIC](https://github.com/biologyguy/BuddySuite/wiki/Command-line-UI)' section to handle command line calls.
4. [Unit tests](https://github.com/biologyguy/BuddySuite/wiki/Unit-tests), written for py.test, that cover both the main API function and the command line logic.
5. A [wiki page](https://github.com/biologyguy/BuddySuite/wiki/Wiki-pages) describing the command line component and including at least one use case

While we would prefer it if developers cover all five of these requirements for any new feature they create, we're definitely not going to turn people away! Don't be shy about asking for help if you need it. 

**Please follow the [PEP8 style guide](https://www.python.org/dev/peps/pep-0008/) as closely as possible.**

## Structure of BuddySuite modules
With the exception of DatabaseBuddy, all BuddySuite modules are sub-divided into the following sections

- [Header information](https://github.com/biologyguy/BuddySuite/wiki/Header-info)
- [Imports](https://github.com/biologyguy/BuddySuite/wiki/Imports)
    - Standard library packages
    - Third party packages
    - BuddySuite specific packages
- [Wish list](https://github.com/biologyguy/BuddySuite/wiki/Wish-list)
- [Globals](https://github.com/biologyguy/BuddySuite/wiki/Globals)
- [Core buddy class](https://github.com/biologyguy/BuddySuite/wiki/Buddy-classes)
- [Helper functions](https://github.com/biologyguy/BuddySuite/wiki/Helper-functions)
- [Main API functions](https://github.com/biologyguy/BuddySuite/wiki/API-functions)
- [Command line UI](https://github.com/biologyguy/BuddySuite/wiki/Command-line-UI)
    - Internal functions
    - Command line logic

##Unit tests
While not quite there yet, the goal is to cover over 90% of the BuddySuite code base. We have selected [pytest](http://pytest.org/latest/) as our testing suite, and have implemented an output hashing paradigm to compare test runs against expected results. Hashes were chosen instead of full string comparisons to keep the amount of test data to manageable levels; the other options were many hundreds of individual files or many thousands of lines within the actual test scripts. The unfortunate tradeoff with our hashing system is a less informative error message when tests fail, but there are workarounds. See the [Unit Test page](https://github.com/biologyguy/BuddySuite/wiki/Unit-tests) for details.

##Dependencies
There are a number of extra third-party programs you will need installed if you wish to run the entire test suite. These include things like RAxML for estimating phylogenetic trees and MAFFT for creating multiple sequence alignments. [The entire list of dependencies is located here](https://github.com/biologyguy/BuddySuite/wiki/Dependencies).