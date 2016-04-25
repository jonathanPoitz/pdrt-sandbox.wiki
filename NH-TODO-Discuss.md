## TODO
* highlight last label in an SDRS
* show SDRS box using outscopings using discourse graph of SDRS. Discuss: Should we display crdRels side by side and subRels below each other? Also, what SDRSs should this method fail with? E.g. two root nodes (one node not attached)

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
* When merging two SDRSs, the target node needs to be on the RF of the SDRS. But what properties does the attaching node from the second SDRS need to exhibit? E.g. can it be 2 in the following graph? 1 ---Result---> 2?

### Structural isomorphism
I'm not sure checking structural isomorphism the way you suggested works best in my implementation. For alpha conversion, I'm iterating through the map of the SDRS and I replace each occurrence of a DisVar with its counterpart in the conversion map if it is present. If not, I'll leave it as it is.

The normalize function then first builds up a conversion map by walking through the graph and mapping each node from top to bottom to an integer. And then it calls sdrsAlphaConvert on this conversionMap. That works fine.

However, in order to check for structural isomorphism, this workflow would then involve the following steps:

1. Checking for structural isomorphism could be started by simply comparing the two maps. If they have different number of entries, result is False directly. Then, this could be continued. If it has different number of Segments -> False, same for Relation/And ... Would I want to do these pre-checks in order to entirely avoid the conversionMap building and the alpha conversion process?
1. Build conversion map from SDRS1 to SDRS2. This involves building the discourse Graphs for both SDRSs and iterating through them in parallel from root to last leaf. But then I only add a mapping if the relations and the structure is identical. So once I encountered a relation that's not identical, I would be able to stop the building of the conversion map. But since that's not the point in this function, I would simply skip this node pair and move on to the next one, right? But this would then also mean that I wouldn't expand the graph on the end node that was reached with different relations, so  basically it is aborting the building of the conversion map in some sense. Also DRS equivalence won't be taken into account here, right? So the conversion map of `1 --Result--> 2` and `3 --Result--> 4` with 1 being different to 3 and 2 to 4 would still be `{1:3,2:4}` despite the DRS inequality?
2. Then using this map, i would alpha-convert the sdrss and compare them

All in all, it feels like the conversion Map building process is already inherently checking for structural isomorphism, just with a detour via alpha conversion.