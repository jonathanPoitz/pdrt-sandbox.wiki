## TODO
* highlight last label in an SDRS
* show SDRS box using outscopings using discourse graph of SDRS. Discuss: Should we display crdRels side by side and subRels below each other? Also, what SDRSs should this method fail with? E.g. two root nodes (one node not attached)
* DRS alpha-equivalence
* export DRS.LambdaCalculus.renameSubDRS
* export DRS.Variables.increase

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

* adding a relation to the SDRS that already exists, add it nonetheless or skip it? -> add it

* Would this discourse graph be right for the following example discourse:
  * Peter had a bad evening
  * His dinner was bad.
  * The next morning he got stomach cramps.
  * He went to the doctor.  
  ![](http://i.imgur.com/Pw2Zzki.jpg?2)

* Order of relation adding when adding multiple relations at once

### Thoughts on sensible isomorphism constraints
1. structural isomorphism: Tree structure and relations must be identical, DU labels can be different, DRS contents can be different: I do not currently see a reason for implementing this. An application like authorship attribution would not profit from something like this since we only get a boolean as return. One would need to Implement a function calculating the similarity of two discourse structures in terms of their structural isomorphism which is out of scope for this thesis.
* full isomorphism: Tree structure and relations must be identical, DU labels can differ, DRSs must be alpha-equivalent. Depends on the implementation of an alpha-equivalence method of two DRSs.
* sdrs isomorphism: Tree structure and relations must be identical, DU labels can differ, DRSs must be identical. The stricter version of above full isomorphism, two structures are only isomorphic if the DRSs are equal. 

I would prefer version 2 since it comes with no apparent drawbacks compared to version 3, but offers more flexibility for (very possible differences in DRSRef naming)

* Currently, only local binding, not taking acc. DRS into account. Reuse renameSubDRS with adjusted gd
* Given an SDRS, implement drsBoundRef, drsFreeRefs
* DRSRef alpha conversion only for acc. DRS (curr. i'm collecting all DRSs from the SDRS)
* to rename a DRSRef, use DRS.Variables.increase
* Adding multiple relations to SDRS, change updateRelations to work on SDRS. possibly write function that takes one relation and then write another one which works on lists

----

* can there ever be more than one new outscopes when adding for example two Narration relations?
* module structure -> relation module? if so, where to put relation data type?