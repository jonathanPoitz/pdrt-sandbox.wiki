## TODO
* highlight last label in an SDRS

## Discuss
* In a non-pattern-matching situation how can I easily get the fields of a data type without using extra methods and/or record syntax?
* module structure
* Recursive defintion of SDRSFormulas?
* You said: "DRS merge is not commutative, since variables can only become bound in one direction: variables in the left argument can bind those in the right argument", but how come then the following works:

![](http://i.imgur.com/HBFuwKC.png)

* In the addDRS method, am I right to assume that I should allow everything that the user wants to add as long as the type is right? So currently, the user needs to specify the DRS and a list of tuples of disVars and Labels (i.e., edges) that the newly added DRS should link to. He can pass along lots of nonsense, like giving disVars that are not part of the SDRS (or the one that the new DRS is assigned to (resulting in Relation(n, n)) or even negative DisVars, that shouldn't be admittable by all means. What of these things should I catch and what allow? Surely I should allow the user to attach to something that's not on the RF, right? But to undeclared DisVars?
* The following example from Afantenos&Asher10 gives an example of a case where a complex constituent that is on the RF is used in a new subordinating relation. They say further that this part of the RFC was not part of the AL03 book ![](http://i.imgur.com/S9vVrm6.png). I don't see why. Doesn't the RFC only talk about what nodes are available and not which kinds of relations can link to it?
* adding a new DRS to SDRS -> how to account for negation? I currently am able to add a new disVar that labels the new relation as well as conjunct a relation to an existing relation if it is outscoped by the same label (i.e., if it shares at least one variable (I think that this is the condition for conjunction)). Is this correct the way I do it? If so, how do we add negated relations to the SDRS? This also sort of depends on seeing a couple of examples for that.
* when equating two SDRSs, I might want to allow for different discourse variables and order thereof if structurally and DRS-internally are the same. This doesn't exist for DRSs, right?
* Building of an SDRS: I'm not quite understanding the details of the topic constraint and of adding crdRels to a graph. If a Narration or Continuation relation is added to a node, what happens above it? I can imagine three scenarios: 
  * John had a great evening. He had a great meal. He won a dancing competition. *Here 2+3 clearly elaborate 1 and share a topic*, see \[1\]
  * John had a great evening. He had a great meal. The next morning, he had stomach cramps. *Here only 2 elaborates 1, but 2+3 still share a topic, how would this be represented?* -> see \[2\]
  * John had a great evening. He had a great meal. The next morning, he slept in. *Here only 2 elaborates 1 and 2+3 don't share a topic. I suppose it still is a Narration, right, just one with a very weak topic coherence? If not, what other relation could fit?* -> see \[0\]

\[0\]: ![](http://i.imgur.com/27lQKLZ.png)

\[1\]: ![](http://i.imgur.com/EBWUFu1.png)

\[2\]: ![](http://i.imgur.com/OXZJNGg.png)

* Normalization:
  * When building up an SDRS, it will be impossible to make sure that all DRSs are assigned the numbers 0 -- n and all CDUs n+1 -- m. Thus, a normalization achieving that would be clumsy in my opinion. One other idea is to give CDUs other kind of labels than EDUs (similar to how it's done in the book, there they get π', π'', etc. while EDUs are enumerated πs. If we stick to Integers as labels, this will be hard to achieve (we could use negative numbers for all CDUs, but is that nice?). However, the alternative, namely to use strings or sth like that as keys and discourse variables will make certain functions that work with keys more difficult.
* How to go about implementing a function that checks the RFC adherence of an SDRS
* What is meant by "dynamically"? ![](http://i.imgur.com/B6Tcgg6.png)
* DRS lambda structures. In DRSTutorial.hs you give the following example:

`exampleDRSLambda1 x = DRS [] [Rel (DRSRel "happy") [x]]`

which you then apply on _harm_:

`exampleDRSLambda1 (DRSRef "harm")`

, so if I understand correctly, here _harm_ is a proper name? But so far, we formalized proper names as predicates, didn't we? Is there a convention about this?
Also, how would we pass a normal variable along? Wouldn't this then need to be displayed in the universe of the DRS? 

`exampleDRSLambda1c x = DRS [] [Rel (DRSRel "happy") [x], Rel (DRSRel "man") [x]]`

`exampleDRSLambda1d = exampleDRSLambda1c (DRSRef "x")`

`Debug exampleDRSLambda1d` yields `DRS [] [Rel (DRSRel "happy") [DRSRef "x"],Rel (DRSRel "man") [DRSRef "x"]]`

* I believe the following line in DRS/Show.hs in the function _showDRSDebug_ is a typo: `showDRSDebug (LambdaDRS l) = "LambdaPDRS" ++ " "  ++ show l`

* I don't quite understand the type `LambdaDRS`. First I thought its only there for purposes of showing. But then I saw that it is also matched against in functions. Is that only for completeness' sake?
