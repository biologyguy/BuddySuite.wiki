If you have had trouble with the [installation instructions](Installation-Guide), hopefully there are some solutions for your here. The assumption is that you have tried to run `$: pip install buddysuite`, and something crashed. Look through your crash traceback and try to match it up with the headings below.

## lib/python2
If the word 'python2' shows up anywhere in your traceback, an old version of python is almost certainly your system default. Try the following:

`$: python`

You will probably end up with a python shell that looks something like this:

```
Python 2.7.10 (default, Oct 23 2015, 19:19:21)
[GCC 4.2.1 Compatible Apple LLVM 7.0.0 (clang-700.0.59.5)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

Note the Python version. We need Python3! If you haven't installed Anaconda, [do that first](https://www.continuum.io/downloads). If you have installed Anaconda, confirm that the Anaconda version of Python is being called:

`$: which python`

The returned path should point to your anaconda/bin. If not, you should add the following line to your ~/.bash_profile or ~/.profile, depending on your system. It's fine to add it to both:

```bash
export PATH="/<Path/To>/anaconda/bin:$PATH"
```

Make sure to change the <Path/To> to the actual path to your anaconda bin.

