The Buddy tools are structured so they can be used as importable modules as well as command line programs. If you wish to contribute to the project (and we'd love the help!), new features require five components:

1. A self contained function in the 'MAIN API FUNCTIONS' section that accepts a buddy object as input and (usually) returns a new buddy object as output.
2. An entry in the relevant 'flags' dictionary in the workshop/buddy_resources.py module (e.g., sb_flags for SeqBuddy). This is processed at runtime to populate argparse, which allows the function to be called from the command line.
3. Wrapper code in the 'COMMAND LINE LOGIC' section to handle command line calls.
4. Unit tests, written for py.test, that cover both the main API function and the command line logic.
5. A wiki page describing the command line component and including at least one use case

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
- [Change log](https://github.com/biologyguy/BuddySuite/wiki/Change-log)
- [Globals](https://github.com/biologyguy/BuddySuite/wiki/Globals)
- [Core buddy class](https://github.com/biologyguy/BuddySuite/wiki/Buddy-classes)
- [Helper functions](https://github.com/biologyguy/BuddySuite/wiki/Helper-functions)
- [Main API functions](https://github.com/biologyguy/BuddySuite/wiki/API-functions)
- [Command line UI](https://github.com/biologyguy/BuddySuite/wiki/Command-line-UI)
    - Internal functions
    - Command line logic

##Unit tests
While not quite there yet, the goal is to cover over 90% of the BuddySuite code base. We have selected [pytest](http://pytest.org/latest/) as our testing suite, and have implemented an output hashing paradigm to compare test runs against expected results. Hashes were chosen instead of full string comparisons to keep the amount of test data to manageable levels; the other options were many hundreds of individual files or many thousands of lines within the actual test scripts. The unfortunate tradeoff with our hashing system is a less informative error message when tests fail, but there are workarounds (see below).

####General structure of test scripts
- Headers: Hashbang, encoding lines, and any notes 
- Imports
- Non-test functions: A hashing function and file path generator to the unit test resource directory are standard
- List of resource files: Items may be called individually but this list is more useful for loops and comprehensions
- Instantiation tests: These ensure that the buddy class is operating correctly
- List of buddy objects: Created from the list of resource files and is in the same order
- Helper function tests
- Main API function tests
- Command line UI tests

Tests are arranged in alphabetical order where appropriate.

####Getting the full file path of a unit test resource file with `resource()`
Every developer will clone the BuddySuite repo in a different location on their system, so a small function has been written to get the appropriate file paths of resource files.

```python
seqbuddy_obj = Sb.SeqBuddy(resource('Mnemiopsis_cds.fa'))
```

####Writing a single unit test
Pytest looks for and executes all functions prepended with 'test_', depending on `assert` statements as the basis of testing.

```python
def test_instantiate_seqbuddy_from_file():
    assert type(Sb.SeqBuddy(resource('Mnemiopsis_cds.fa')) == Sb.SeqBuddy 
```

####Creating hashes
If the output of a BuddySuite tool is a new/modified buddy object, then the contents of that object must be converted to an md5 hash before doing an assert comparison. Each test script has its own 'to_hash()' function (e.g., `seqs_to_hash()` in SeqBuddy, and `alignment_to_hash()` in AlignBuddy) which will converting the output of a printed buddy object to an md5 hash string. 

```python
def test_add_feature_pattern():
    tester = Sb.SeqBuddy(resource('Mnemiopsis_cds.fa')
    tester = Sb.add_feature(tester, 'test', (1, 100), _pattern='α4')
    assert seqs_to_hash(tester) == '7330c5905e216575b8bb8f54db3a0610'
``` 

The comparison hash on the right of the assert statement MUST come from your system's md5 program which has been fed the output of your new BuddySuite tool through a pipe.

```bash
$: sb Mnemiopsis_cds.fa --my_new_tool | md5
```

This ensures that the actual output of your tool jives with what's in the buddy object. Getting he proper hash can be a bit more involved depending on the expected output of your tool; if you run into any trouble let the core developers know so they can help you out.

####Using shared buddy objects
The list of buddy objects created after the instantiation tests should be used whenever possible, but always make copies first if doing anything that will modify the objects!
```python
def test_add_feature_pattern():
    tester = Sb._make_copy(sb_objects[1])
    tester = Sb.add_feature(tester, 'test', (1, 100), _pattern='α4')
    assert seqs_to_hash(tester) == '7330c5905e216575b8bb8f54db3a0610'
```

####Writing parametrized unit tests (i.e., looping)

####Testing for expected exceptions 



#### List of SeqBuddy dependencies

- blastcmd
- blastp
- blastn

#### List of AlignBuddy dependencies

- PAGAN
- PRANK
- mafft
- clustalw2
- clustal omega
- muscle

#### List of PhyloBuddy dependencies

- raxml
- phyml
- fasttree
- ETE version 3
- dendropy
