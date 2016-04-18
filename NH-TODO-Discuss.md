## TODO
* highlight last label in an SDRS
* Typo in the following line in DRS/Show.hs in the function _showDRSDebug_: `showDRSDebug (LambdaDRS l) = "LambdaPDRS" ++ " "  ++ show l` to `"LambdaDRS"`

## Discuss
* Feedback from Asher re: recursive defintion of SDRSFormulas? Annodis data? Examples for negated SDRSFormulae?
* Noortje said: "DRS merge is not commutative, since variables can only become bound in one direction: variables in the left argument can bind those in the right argument", but how come then the following works:
   ![](http://i.imgur.com/HBFuwKC.png)
* Discuss the data structures for relations in DataType.hs
* Building an SDRS by adding a new DRS to an existing SDRS
  * What input should throw an error and what shouldn't?
    * Adding to non-RF node? Yes, but this could make Show much more complex (given CrdRel(1,2), how would you show the (RFC-non-compliant) CrdRel(1,3), CrdRel(1,4) ...?
    * Node number that is to be attached to (i.e. if we have `SDRS [0: Relation "bla" 1 2, 1: Segment drs1, 2: Segment drs2]` and add a new DRS `drs3` with `addDRS drs3 (3, "Narration")` or `addDRS drs3 (4, "Narration")` which will yield either `4: Relation "bla" 3 3` or `4: Relation "bla" 3 4`. Both problematic.). Also, what about negative numbers?
    * How to add a negated relation to SDRS? Something along the lines of `sdrsfullal07_to4_comp = addDRS sdrsfullal07_to3 _al07_4 [(3, "not Narration")]`
  * DRSRef Binding when adding new DRS to SDRS. When a user builds up a discourse using our tool, for every new Segment to be added he needs to know the node and the relation he wants to add it to, right? But what about the DRS internal bindings? He will also have to know the DRS internal DRSRef bindings for a pronoun in a new DRS, right? E.g.: 
   ```haskell
_al07_3 = DRS [DRSRef "x2", DRSRef "r"]
                [Rel (DRSRel "=") [DRSRef "x2", DRSRef "x"]
                ,Rel (DRSRel "salmon") [DRSRef "r"]
                ,Rel (DRSRel "eat") [DRSRef "x2", DRSRef "r"]]
   ```
  * I'm not quite understanding the details of the topic constraint and of adding crdRels to a graph. If a Narration or Continuation relation is added to a node, it has to find a common topic node with the first argument of the relation. But what happens with all other CrdRels? Also, something to consider is that Elaboration entails \Downarrow, but other subRels don't. 
    * John had a great evening. He had a great meal. He won a dancing competition. Here 2+3 clearly elaborate 1 and share a topic  
   ![](http://i.imgur.com/27lQKLZ.png)  
    * John had a great evening. He had a great meal. The next morning, he had stomach cramps. Here only 2 elaborates 1, but 2+3 still share a topic, how would this be represented?  
   ![](http://i.imgur.com/EBWUFu1.png)  
    * John had a great evening. He had a great meal. The next morning, he slept in. Here only 2 elaborates 1 and 2+3 don't share a topic. I suppose it still is a Narration, right, just one with a very weak topic coherence? If not, what other relation could fit?  
   ![](http://i.imgur.com/OXZJNGg.png)

***

* RF
  * The following example from Afantenos&Asher10 gives an example of a case where a complex constituent that is on the RF is used in a new subordinating relation. They say further that this part of the RFC was not part of the AL03 book ![](http://i.imgur.com/S9vVrm6.png).  
I don't see why. Doesn't the RFC only talk about what nodes are available and not which kinds of relations can link to it?
* isomorph
  * I'm checking the structural and DRS-internal equivalence of two SDRSs, does something like this also exist on the DRS level? I.e., checking if two DRSs are alpha-equivalent instead of equal?
  * When comparing two And SDRSFormulae, I'm running into the problem where I have to check which SDRSFormula labels I have to compare to each other (they might have different labels and a different order within the And -> 2 5 7 vs. 20 7 5 if 2 is renamed to 20)
  * should discourse graph in case of conjuncted outscopings keep all pairs of outscopings or should it only hold the set of outscoped labels? I.e., in the al07 sdrs should 6 outscope `{2,5,7}` (which loses the order of nodes, which however can be reconstructed from the underlying relations) or should it be `[2,5,2,7]` (which seems a bit clumsy, but should be quite robust, given that there are always pairs of nodes that are outscoped) or should I make the data structure more complex with something like `[[2,5],[2,7]]`?

***

* Normalization of SDRS labels (SDRS don't impose constraints on the labels that are assigned. It can be 0,1,2, but also 39, -5, 1. Also it doesn't say that if you have two Segments 1 and 2, that 1 occurs before 2. These are just unstated conventions to make SDRSs more readable. But they can much differently if constructed by hand. It could make sense to be able to normalize these nodes to always yield a sequence of integers above zero that doesn't have holes. Also for the function checking for isomorphism (see above or in code), such a function would be useful (see comparison of recursive SDRSFormulas)).:
  * When building up an SDRS, it will be impossible to make sure that all DRSs are assigned the numbers 0 -- n and all CDUs n+1 -- m. Thus, a normalization achieving that would be clumsy in my opinion. One other idea is to give CDUs other kind of labels than EDUs (similar to how it's done in the book, there they get π', π'', etc. while EDUs are enumerated πs. If we stick to Integers as labels, this will be hard to achieve (we could use negative numbers for all CDUs, but is that nice?). However, the alternative, namely to use strings or sth like that as keys and discourse variables will make certain functions that work with keys more difficult.
* How to go about implementing a function that checks the RFC adherence of an SDRS
* What is meant by "dynamically"? ![](http://i.imgur.com/B6Tcgg6.png)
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

* I don't quite understand the type `LambdaDRS`. First I thought its only there for purposes of showing. But then I saw that it is also matched against in functions. So it is only for completeness' sake, right?

* Unresolved Structures in SDRT -- what structures make sense and what needs to be implemented for them?
  * An SDRS lacking one (or more?) SDRSFormulae? This could make sense for adding a new DRS to the SDRS but leave it unattached since it needs to wait for another DRS to build all relations (see example for Contrast book p. 153)
  * _because_: would be an SDRS lacking two DRSs. `sdrs_because d1 d2 = buildFromDRSs d1 "Explanation" d2`
* I started writing a String.hs module similar to yours. There I encountered the question whether we are allowing empty SDRSs, as something like `SDRS M.empty -1`?