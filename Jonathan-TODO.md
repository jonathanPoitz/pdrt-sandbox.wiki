## Writing
* mention implementation difference with boxer?

> Johan Bos defines SDRSs in Boxer in a different way; he actually treats SDRSs as being part of the DRT definition, thus obtaining recursiveness from there:
> http://svn.ask.it.usyd.edu.au/trac/candc/wiki/SDRSs
> We do not want to do it in this way, because this would mean changing the entire DRT definition, and hence losing modularity. 

* Put Pi_x macros in subscript (conflict with double math mode)
* unmathmoded subscript
* SDRSs in tex, if two labeled DRSs are side by side in an SDRS, the second label has a bigger font. wtf?
* write out definition problems	
* tikz force draw edges horizontally, even in tree mode
* make sure discourse variable, speech act discourse referent, label, key, node are understood to be synonyms

## Implementation
* make module structure better. properties -> relation checking -> discourse Graph
* think about what harm would need for show of SDRS using outscopings
* How to go about implementing a function that checks the RFC adherence of an SDRS
* change relLabels to take SDRS -> adapt in usages, possibly problematic in some cases
* continue debugging String to SDRS parsing
* validLast -> is it on RF (this would take care of left arg of relation)? Currently it inherently always is on RF
* addDRS
  * only to RF
* merge sdrss in Data.SDRS.Merge req alpha conversion
* alpha conversion
* rewrite normalize/isomorph to use alpha conversion

## Misc
* Make book pdf searchable using sth like [this](http://www.morethantechnical.com/2013/11/21/creating-a-searchable-pdf-with-opensource-tools-ghostscript-hocr2pdf-and-tesseract-ocr/)? Or problematic because of copyright?

## Theory
* Horn paper, metalinguistic negation -> ex Mary didn't go to university because her parents didn't want her to but because she got pregnant

### Topic/Structural
* I'm not quite understanding the details of the topic constraint and of adding crdRels to a graph. If a Narration or Continuation relation is added to a node, it has to find a common topic node with the first argument of the relation. But what happens with all other CrdRels? Also, something to consider is that Elaboration entails \Downarrow, but other subRels don't. 
    * John had a great evening. He had a great meal. He won a dancing competition. Here 2+3 clearly elaborate 1 and share a topic  
   ![](http://i.imgur.com/27lQKLZ.png)  
    * John had a great evening. He had a great meal. The next morning, he had stomach cramps. Here only 2 elaborates 1, but 2+3 still share a topic, how would this be represented?  
   ![](http://i.imgur.com/EBWUFu1.png)  
    * John had a great evening. He had a great meal. The next morning, he slept in. Here only 2 elaborates 1 and 2+3 don't share a topic. I suppose it still is a Narration, right, just one with a very weak topic coherence? If not, what other relation could fit?  
   ![](http://i.imgur.com/OXZJNGg.png)

### Relation entailments
* Elaboration entails \Downarrow. Idk if this needs to be put in the SDRS as a relation, but in the example that they work through on paper 227, it doesn't.
* Background entails FBP (which entails \Downarrow)
* Explanation doesn't. So if we have a Narration subordinated by an Explanation relation, we have to put an extra node (not the right arg of Explanation (as we can do it with Elab))?

### alpha conversion
* if the user does nonsense by giving an alpha conversion list that effectively merges segments (if an existing segment label is used translated into another segment label) -> that would be allowed, right?

### RF
The following example from Afantenos&Asher10 gives an example of a case where a complex constituent that is on the RF is used in a new subordinating relation. They say further that this part of the RFC was not part of the AL03 book ![](http://i.imgur.com/S9vVrm6.png).  

### Lambda
* Unresolved Structures in SDRT -- what structures make sense and what needs to be implemented for them?
  * An SDRS lacking one (or more?) SDRSFormulae? This could make sense for adding a new DRS to the SDRS but leave it unattached since it needs to wait for another DRS to build all relations (see example for Contrast book p. 153)
  * _because_: would be an SDRS lacking two DRSs. `sdrs_because d1 d2 = buildFromDRSs d1 "Explanation" d2`