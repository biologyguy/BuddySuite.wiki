## --calculate_distance, -cd

### Description
Performs an all-by-all calculation of the distance between pairs of trees.

### Arguments
Calculation method: 
'wrf'/'weighted_robinson_foulds'
'uwrf'/'unweighted_robinson_foulds'
'ed'/'euclidean_distance'

### Examples
#### input file: fir.nex
    #NEXUS
    
    BEGIN TAXA;
        DIMENSIONS NTAX=8;
        TAXLABELS
            firSA26b
            firSA24a
            firSA24b
            firSA25a
            firSA26a
            firSA25b
            firSA23a
            firSA23b
      ;
    END;
    
    BEGIN TREES;
        TREE 1 = [&U] (firSA26b:3.0,firSA24a:1.0,firSA24b:1.0,firSA25a:1.0,firSA26a:1.0,firSA25b:2.0):2.0;
        TREE 2 = [&U] (((firSA24b:3.0,firSA25b:2.0):2.0,firSA24a:2.0):1.0,((firSA25a:1.0,firSA23a:1.0):2.0,firSA23b:3.0):1.0):3.0;
        TREE 3 = [&U] ((firSA26a:1.0,firSA25a:1.0,firSA26b:1.0):1.0,firSA25b:1.0,firSA24a:1.0,firSA24b:1.0):1.0;
        TREE 4 = [&U] (((((firSA24a:1.0,firSA24b:1.0):4.0,firSA26b:1.0):1.0,firSA26a:2.0):1.0,firSA25a:1.0):4.0,firSA25b:3.0):1.0;
    END;

#### usage example 1
`$: sb fir.nex -cd 'wrf'`

#### output
    Tree 1	Tree 2	Value
    tree_1	tree_2	20.0
    tree_1	tree_3	5.0
    tree_1	tree_4	15.0
    tree_2	tree_3	21.0
    tree_2	tree_4	31.0
    tree_3	tree_4	14.0
