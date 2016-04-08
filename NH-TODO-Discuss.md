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