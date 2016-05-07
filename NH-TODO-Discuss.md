## TODO
* highlight last label in an SDRS
* show SDRS box using outscopings using discourse graph of SDRS. Discuss: Should we display crdRels side by side and subRels below each other? Also, what SDRSs should this method fail with? E.g. two root nodes (one node not attached)
* DRS alpha-equivalence

## Discuss
```haskell
if -- target node is on RF
then 
  if -- if the target node is arg in a relation
  then
    if relType rel == Crd
    then 
      if not $ isTopic rel
      then -- if the crdRel is not topic, simply add it to the current level with an And
      else -- if it's a topic relation, more updates need to be done since the outscoping variables change
        if -- relation pointing to target node is subordinating and entails \Downarrow (i.e., )
        then -- put new rel under new outscope and update old references to left arg with new outscoping label
        else -- not sure, we might have to make an explicit \Downarrow relation
    else -- simply add it to the current level with an And
  else -- target node is not an arg in a relation -> this can only be the root node of the sdrs.
    if relType rel == Crd
    then -- add it to the root node, put this relation under new outscoping label. (no references to be updated, b/c root still outscopes rest)
    else -- also add to root node, put this relation under new outscoping label and update old references (b/c new DRS will now outscopes rest)
else error = "Cannot add to node that's not on the RF"
```

### Thoughts on sensible isomorphism constraints
1. structural isomorphism: Tree structure and relations must be identical, DU labels can be different, DRS contents can be different: I do not currently see a reason for implementing this. An application like authorship attribution would not profit from something like this since we only get a boolean as return. One would need to Implement a function calculating the similarity of two discourse structures in terms of their structural isomorphism which is out of scope for this thesis.
* full isomorphism: Tree structure and relations must be identical, DU labels can differ, DRSs must be alpha-equivalent. Depends on the implementation of an alpha-equivalence method of two DRSs.
* sdrs isomorphism: Tree structure and relations must be identical, DU labels can differ, DRSs must be identical. The stricter version of above full isomorphism, two structures are only isomorphic if the DRSs are equal. 

I would prefer version 2 since it comes with no apparent drawbacks compared to version 3, but offers more flexibility for (very possible differences in DRSRef naming)

* Afantenos and Asher paper -> Factoring?

* merge to non-RF node, what should be returned? (currently, I merge the two SDRSs without establishing a relation between them. This behavior is in line with addDRS where in the non-RF case the new DRS is added to the SDRS without the desired relation)

* The book gives examples of SDRSs only consisting of one Segment. This doesn't in theory clash with the SDRS definitions since even though it says that all segments need to be part of a relation, relations are binary and thus a single segment cannot be part of a relation. Should we adopt that notion instead of bootstrapping SDRSs by the combination of two DRSs? It does seem cleaner to me.

* Topic. Are all new elements that are added to an SDRS automatically in the right argument of a relation or can they also be the left one? This example from the book would give evidence for a scenario where we would need to deal with both options. (see page 15 book, the corresponding SDRS would be something like: http://i.imgur.com/pU468ax.png)