The buddy_resources.py module is home to classes and functions that are shared among all the main BuddySuite modules, as well as the flags dictionaries used to populate argparse.

####Classes
#####class Contributor
`__init__(first, last, commits=None, github=None)`

*Attribute* | *Description*
----------- | -------------
first (str) | First name
last (str) | Last name
commits (int) | Total number of contributions to BuddySuite 
github (str) | URL to GitHub profile page

*Method* | *Description*
-------- | -------------
\__str\__() | Recast to a string: Prints name, number of commits, and GitHub URL

#####class CustomHelpFormatter(argparse.RawDescriptionHelpFormatter)
This is an extension of the RawDescriptionHelpFormatter class that tidies up the argparse help output. The following code snippet illustrates how to use it:

```python
import argparse

def fmt(prog):
    return br.CustomHelpFormatter(prog)

parser = argparse.ArgumentParser(prog="PhyloBuddy.py", formatter_class=fmt, add_help=False, usage=argparse.SUPPRESS,
                                 description='''\
\033[1mPhyloBuddy\033[m
Put a little bonsai into your phylogeny.

\033[1mUsage examples\033[m:
PhyloBuddy.py "/path/to/tree_file" -<cmd>
PhyloBuddy.py "/path/to/tree_file" -<cmd> | PhyloBuddy.py -<cmd>
PhyloBuddy.py "(A,(B,C));" -f "raw" -<cmd>
''')

br.flags(parser, ("trees", "Supply file path(s) or raw tree string, If piping trees into PhyloBuddy "
                           "this argument can be left blank."), br.pb_flags, br.pb_modifiers, VERSION)

```

#####class Usage
This class keeps track of usage statistics and sends reports when the user is participating in the [software improvement program](https://github.com/biologyguy/BuddySuite/wiki/SIP)

`__init__()`

*Attribute* | *Description*
----------- | -------------
config (dict) | Collection of configuration values parsed from config.ini ('install_path', 'email', 'diagnostics', 'user_hash')
stats (dict) | Collection of usage statistics 
usage_file_path (str) | System path to the actual usage log file  

*Method* | *Description*
-------- | -------------
clear_stats() | Re-initiate self.stats to {"user_hash": self.config["user_hash"]}
increment(buddy, version, tool) | Record a buddy tool usage to self.stats
save(send_report=True) | Either upload usage stats to the server or save back to usage log file
send_report() | Compile a usage report and upload to the server via ftp

#####class Version
Stores version information about a given tool with some pretty-print functionality

`__init__(name, major, minor, _contributors, release_date=None)`

*Attribute* | *Description*
----------- | -------------
name (str) | 
major (int) |  Major releases may contain significant changes in behavior from previous releases
minor (int or str) | Minor releases are for bug fixes, and should not cause changes to 'expected' behavior. Valid values include 'alpha' and 'beta' for pre-release versions, or an integer once the major version has been released
_contributors (list) | Items are Contributor objects
release_date (datatime.datetime or None) | When this particular version was released to the public (if at all)

*Method* | *Description*
-------- | -------------
contributor_string() | Returns a string with all contributors neatly organized by their number of commits
short() | Returns a string with the version number (e.g., 2.1) 
\__str\__() | Return a full version blurb, including license and contributors 


####Functions
#####def config_values()

#####def error_report()

#####def flags()

#####def send_traceback()



####Flags dictionaries