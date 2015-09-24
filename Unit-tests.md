##General structure of test scripts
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
The list of buddy objects created after the instantiation tests should be used whenever possible, but always make copies first if doing anything that will modify the objects! If you don't, it's going to cause tests lower down in the script to fail.

```python
def test_add_feature_pattern():
    tester = Sb._make_copy(sb_objects[1])
    tester = Sb.add_feature(tester, 'test', (1, 100), _pattern='α4')
    assert seqs_to_hash(tester) == '7330c5905e216575b8bb8f54db3a0610'
```

Copying the objects is about 3X faster than making new ones from scratch, significantly reducing the overall runtime of the test suite.

####Writing parametrized unit tests (i.e., looping)
It is often useful to run the same test on some or all of the shared buddy objects. Pytest has a special mark `@pytest.mark.parametrize()` that will allow you to iterate a test over a list.

```python
hashes = ["e4a358ca57aca0bbd220dc6c04c88795", "3366fcc6ead8f1bba4a3650e21db4ec3",
          "365bf5d08657fc553315aa9a7f764286", "10ce87a53aeb5bd4f911380ebf8e7a85",
          "8e5995813da43c7c00e98d15ea466d1a", "5891348e8659290c2355fabd0f3ba4f4"]
hashes = [(Sb._make_copy(sb_objects[indx]), value) for indx, value in enumerate(hashes)]

@pytest.mark.parametrize("seqbuddy,next_hash", hashes)
def test_complement(seqbuddy, next_hash):
    tester = Sb.complement(seqbuddy)
    assert seqs_to_hash(tester) == next_hash
```

Note that the first argument into @pytest.mark.parametrize() is a comma-separated list (in string format) of the parameters expected by the actual test function (e.g., "seqbuddy,next_hash"), and the second argument is the list to be looped over. 

####Testing for expected exceptions 
If your function raises exceptions, this code also needs to be covered by a test! Fortunately, pytest has a handy [context manager](https://pytest.org/latest/assert.html#assertions-about-expected-exceptions) for this:

```python
def test_complement_pep_exception():
    protein_sb_obj = Sb.SeqBuddy(resource("Mnemiopsis_pep.fa"))
    with pytest.raises(TypeError):
        Sb.complement(protein_sb_obj)
```
