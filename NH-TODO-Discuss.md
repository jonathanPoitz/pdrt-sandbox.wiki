## TODO

## Discuss
* In a non-pattern-matching situation how can I easily get the fields of a data type without using extra methods and/or record syntax?
* module structure
* Recursive defintion of SDRSFormulas?
* You said: "DRS merge is not commutative, since variables can only become bound in one direction: variables in the left argument can bind those in the right argument", but how come then the following works:

![](http://i.imgur.com/HBFuwKC.png)

* In the addDRS method, am I right to assume that I should allow everything that the user wants to add as long as the type is right? So currently, the user needs to specify the DRS and a list of tuples of disVars and Labels (i.e., edges) that the newly added DRS should link to. He can pass along lots of nonsense, like giving disVars that are not part of the SDRS (or the one that the new DRS is assigned to (resulting in Relation(n, n)) or even negative DisVars, that shouldn't be admittable by all means. What of these things should I catch and what allow? Surely I should allow the user to attach to something that's not on the RF, right? But to undeclared DisVars?