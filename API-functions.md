[_BuddySuite Module Section_](https://github.com/biologyguy/BuddySuite/wiki/Developers#structure-of-buddysuite-modules)

This is where most of the data processing logic should live. The first parameter passed into every function is a buddy object, and care should be taken to limit the number of subsequent parameters to the fewest possible. If more arguments are accepted, then check them carefully! The main API section is where things should [halt and catch fire](http://www.diveintopython3.net/unit-testing.html#romantest2) if someone tries to pass in bad arguments, so do the necessary checking and raise meaningful exceptions.

Function names should be informative, and variable names within the function should not shadow any variable names in the broader scope of the program (prefixing with an underscore is the convention used to overcome naming conflicts). Also, please try hard to avoid printing anything to stdout or stderr from within these functions. The goal is to completely encapsulate everything in the main API to maximize flexibility and usability by other functions. Indeed, go ahead and call other functions in the API in your own new shiny function. No need to reinvent the wheel.

Function output falls into two categories: 1) A new/modified buddy object, 2) something else. If the output is not a buddy object, choose a data structure that is easy to parse by others. For example, if calculating a numerical property for each sequence in a seqbuddy object DO NOT create a table and return it as a string. A better option is to return a list or dictionary, or even append the new properties to the seqbuddy records directly. Make it clear in the meta data what the output should look like.

####Example function

```python
def pull_random_recs(_seqbuddy, count=1):
    """
    Return a random set of sequences (without replacement)
    :param _seqbuddy: SeqBuddy object
    :param count: The number of random records to pull
    :return: The original SeqBuddy object with only the selected records remaining
    """
    if type(count) != int:
        raise TypeError("_count parameter requires an integer as input.")
    
    count = abs(count) if abs(count) <= len(_seqbuddy.records) else len(_seqbuddy.records)
    random_recs = []
    for i in range(count):
        rand_index = randint(0, len(_seqbuddy.records) - 1)
        random_recs.append(_seqbuddy.records.pop(rand_index))

    _seqbuddy.records = random_recs
    return _seqbuddy
```