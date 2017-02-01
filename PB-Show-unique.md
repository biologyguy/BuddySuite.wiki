## --show_unique, -su

### Description
Add color to leaf branches based on whether the taxa is present in both trees. If the leaf is in both trees it is colored green, otherwise red. This function takes exactly two trees, either in the same file or split across two files, and returns the same two trees with new color attributes that can be displayed by a tree viewer (if using [FigTree](http://tree.bio.ed.ac.uk/software/figtree/), be sure to output in NEXUS format).

Note that this tool does **NOT** take into account the _shape_ of the tree, only the presence/absence of taxa labels.

### Example
#### Input file: alpha_tree.nwk
```newick
((A,(B,C)),(D,E));
(((A,B),C),(D,E,F));
```
#### Usage example

`$: pb alpha_tree.nwk -su`

#### Output

```newick
((A:1.0[&!color=#00ff00,dist=1.0,name=A,support=1.0],(B:1.0[&!color=#00ff00,dist=1.0,name=B,support=1.0],C:1.0[&!color=#00ff00,dist=1.0,name=C,support=1.0])1:1.0[&dist=1.0,support=1.0])1:1.0[&dist=1.0,support=1.0],(D:1.0[&!color=#00ff00,dist=1.0,name=D,support=1.0],E:1.0[&!color=#00ff00,dist=1.0,name=E,support=1.0])1:1.0[&dist=1.0,support=1.0]);
(((A:1.0[&!color=#00ff00,dist=1.0,name=A,support=1.0],B:1.0[&!color=#00ff00,dist=1.0,name=B,support=1.0])1:1.0[&dist=1.0,support=1.0],C:1.0[&!color=#00ff00,dist=1.0,name=C,support=1.0])1:1.0[&dist=1.0,support=1.0],(D:1.0[&!color=#00ff00,dist=1.0,name=D,support=1.0],E:1.0[&!color=#00ff00,dist=1.0,name=E,support=1.0],F:1.0[&!color=#ff0000,dist=1.0,name=F,support=1.0])1:1.0[&dist=1.0,support=1.0]);
```

#### If piped into display_tree

`$: pb alpha_tree.nwk -su | pb -dt`

#### Output
<img src="https://raw.githubusercontent.com/biologyguy/BuddySuite/master/buddysuite/images/show_unique1.png" width=40% />
<img src="https://raw.githubusercontent.com/biologyguy/BuddySuite/master/buddysuite/images/show_unique2.png" width=40% />