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

* Could there be situations where one wants to add a new segment to a complex statement, but the complex node doesn't exist yet? I.e. something like: ![](http://i.imgur.com/qPwHxLz.png) (Attaching to `[2,3]`) Cause that would be complicated for the `addDRS` method since one has to specify the node that one wants to attach to. 

### Thoughts on sensible isomorphism constraints
* I do not currently see a 