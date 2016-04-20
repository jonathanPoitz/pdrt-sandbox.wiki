## TODO
* highlight last label in an SDRS
* Typo in the following line in DRS/Show.hs in the function _showDRSDebug_: `showDRSDebug (LambdaDRS l) = "LambdaPDRS" ++ " "  ++ show l` to `"LambdaDRS"`

## Discuss
* Noortje said: "DRS merge is not commutative, since variables can only become bound in one direction: variables in the left argument can bind those in the right argument", but how come then the following works:
   ![](http://i.imgur.com/HBFuwKC.png)
***

* RF
  * The following example from Afantenos&Asher10 gives an example of a case where a complex constituent that is on the RF is used in a new subordinating relation. They say further that this part of the RFC was not part of the AL03 book ![](http://i.imgur.com/S9vVrm6.png).  
I don't see why. Doesn't the RFC only talk about what nodes are available and not which kinds of relations can link to it?
  * should discourse graph in case of conjuncted outscopings keep all pairs of outscopings or should it only hold the set of outscoped labels? I.e., in the al07 sdrs should 6 outscope the set `{2,5,7}` (which loses the order of nodes, which however can be reconstructed from the underlying relations) or should it be the list `[2,5,2,7]` (which seems a bit clumsy, but should be quite robust, given that there are always pairs of nodes that are outscoped) or should I make the data structure more complex with something like `[[2,5],[2,7]]`?

***

* DRS lambda structures. In DRSTutorial.hs you give the following example:

   ```haskell
exampleDRSLambda1 x = DRS [] [Rel (DRSRel "happy") [x]]
exampleDRSLambda1b = exampleDRSLambda1 (DRSRef "harm")
```
   so if I understand correctly, here _harm_ is a proper name? But so far, we formalized proper names as predicates, didn't we? Is there a convention about this? Also, how would we pass a normal variable along? Wouldn't this then need to be displayed in the universe of the DRS? 

   ```haskell
exampleDRSLambda1c x = DRS [] [Rel (DRSRel "happy") [x], Rel (DRSRel "man") [x]]
exampleDRSLambda1d = exampleDRSLambda1c (DRSRef "x")
Debug exampleDRSLambda1d` yields `DRS [] [Rel (DRSRel "happy") [DRSRef "x"],Rel (DRSRel "man") [DRSRef "x"]]
```

* Unresolved Structures in SDRT -- what structures make sense and what needs to be implemented for them?
  * An SDRS lacking one (or more?) SDRSFormulae? This could make sense for adding a new DRS to the SDRS but leave it unattached since it needs to wait for another DRS to build all relations (see example for Contrast book p. 153)
  * _because_: would be an SDRS lacking two DRSs. `sdrs_because d1 d2 = buildFromDRSs d1 "Explanation" d2`
* I started writing a String.hs module similar to yours. There I encountered the question whether we are allowing empty SDRSs, as something like `SDRS M.empty -1`?