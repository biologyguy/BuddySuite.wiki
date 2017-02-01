## --display_trees, -dt

### Description
Output trees one-by-one to the graphical ETE tree browser. This function draws on the ETE3 toolkit, so it _must_ be installed for this to work.

Close each window to progress to the next tree (if multiple trees are in your file).

### Example
#### Input file: tree.nwk

`((A,(B,C)),(D,E));`

#### Usage example

`$: pb tree.nwk -dt`

#### Output

<img src="https://raw.githubusercontent.com/biologyguy/BuddySuite/master/buddysuite/images/ETE_tree_browser.png" width=75% />