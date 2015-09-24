[_BuddySuite Module Section_](https://github.com/biologyguy/BuddySuite/wiki/Developers#structure-of-buddysuite-modules)

The change log is cleared on each new version, and populated as new features are added or bugs are fixed. Anything added to this section will be included in the release notes when the new version is officially released.

Example:

    # ################################################# CHANGE LOG for V2 ################################################ #
    # - New flag -t/--test, which runs a function but suppresses all stdout (stderr still returned)
    # - Standard-in is handled as input now, allowing SeqBuddy to be daisy chained with pipes (|)
    # - Remove the the -p flag dependencies for -prr, -li, -btr, -asl, -cts, -hsi, -frp, -drp, -ofa, -ofp, and -oi
    # - Add print method to SeqBuddy class that outputs all sequences to string
    # - Add molecular_weight() function that calculates molecular weight
    # - Add isoelectric_point() function that calculates isoelectric point
    # - Add find_CpG() function to predict CpG islands
    # - Add find_pattern() function to search sequences for specific pattern
