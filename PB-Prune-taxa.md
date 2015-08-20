## --prune_taxa, -pt

### Description
Remove taxa with IDs matching specified regex pattern(s).

### Arguments
One or more regex patterns.

### Examples
#### input file: fir.nex
    #NEXUS
    
    BEGIN TAXA;
        DIMENSIONS NTAX=6;
        TAXLABELS
            firSA25b
            firSA24a
            firSA25a
            firSA26b
            firSA24b
            firSA26a
      ;
    END;
    
    BEGIN TREES;
        TREE fir1 = [&U] ((firSA25b:2.0,firSA24a:1.0),((firSA25a:1.0,(firSA26b:3.0,firSA24b:1.0)),firSA26a:1.0)):2.0;
    END;

#### input tree
    #### fir1 ####
                                                        /----------------- firSA25b
    /---------------------------------------------------+                          
    |                                                   \----------------- firSA24a
    |                                                                              
    +                                  /---------------------------------- firSA25a
    |                /-----------------+                                           
    |                |                 |                /----------------- firSA26b
    \----------------+                 \----------------+                          
                     |                                  \----------------- firSA24b
                     |                                                             
                     \---------------------------------------------------- firSA26a
                                                                                   

#### usage example 1
`$: sb fir.nex -pt firSA25b firSA26a`

#### output 
    #NEXUS
    
    BEGIN TAXA;
        DIMENSIONS NTAX=4;
        TAXLABELS
            firSA24a
            firSA25a
            firSA26b
            firSA24b
      ;
    END;
    
    BEGIN TREES;
        TREE fir1 = [&U] (firSA24a:1.0,(firSA25a:1.0,(firSA26b:3.0,firSA24b:1.0))):2.0;
    END;
    
#### output tree
    #### fir1 ####
    /--------------------------------------------------------------------- firSA24a
    +                                                                              
    |                      /---------------------------------------------- firSA25a
    \----------------------+                                                       
                           |                      /----------------------- firSA26b
                           \----------------------+                                
                                                  \----------------------- firSA24b
                                                                                   