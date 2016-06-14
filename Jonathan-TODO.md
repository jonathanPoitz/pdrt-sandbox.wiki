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
* introduce abbreviation for Asher & Lascarides 2003, something like A&L03

## Implementation
* debug string parsing, implement And/Not
* How to go about implementing a function that checks the RFC adherence of an SDRS
* interaction validLast/root/rf
* merge -> figure out prechecks
* examples
  * examples for adding DRS with several relations
* Binding, possibly eliminate Set
* addDRS and merge should yield structures whose normalized version is identical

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

* addDRS sdrsfullal07_to4 _al07_5 [(2,relationFromLabel "Narration"),(2,relationFromLabel "Contrast")]
* root node !! 0
* sdrsAlphaConvert for DRSRefs
* DRSRef renaming for addDRS, buildSDRSFromDRSs, sdrsMerge
* rf extention later
* singleton SDRS
* drs alpha convert. only convert if bound, only convert overlapping vars in second drs 

* merge to non-RF node, what should be returned? (currently, I merge the two SDRSs without establishing a relation between them. This behavior is in line with addDRS where in the non-RF case the new DRS is added to the SDRS without the desired relation) -> return sdrs without established relation

* The book gives examples of SDRSs only consisting of one Segment. This doesn't in theory clash with the SDRS definitions since even though it says that all segments need to be part of a relation, relations are binary and thus a single segment cannot be part of a relation. Should we adopt that notion instead of bootstrapping SDRSs by the combination of two DRSs? It does seem cleaner to me. -> yes

* Afantenos and Asher paper -> Factoring?

* Adding multiple relations at once. What if the relations are conflicting? I.e.
  * sub vs. crd, e.g. narration and elaboration -> add both

* Background requires topic? (p 219)

-----

implementation todos:
* negate sdrsformula at certain disvar in sdrs