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
  * When a new DRS is added, sometimes outscopings change (presumably because relations previously linking to simple  statements then link to complex statements). understand how coordinating relations and narration/continuation especially behave when it comes to being added a graph (new node or not, topic constraint or not?),
  * test addDRS with the adding of multiple edges at once
  * think about how to compute the next available disVar for a new element in an SDRS. Theoretically, the disVars don't have to be a sequence of ints without holes, it just coincidentally will be if constructed using buildFromDRSs and addDRS. 
  * entailment of relations. Does the user need to pass these along or do we add them for him?
    * Elabortation entails \Downarrow. Idk if this needs to be put in the SDRS as a relation, but in the example that they work through on paper 227, it doesn't.
    * Background entails FBP (which entails \Downarrow)
    * Explanation doesn't. So if we have a Narration subordinated by an Explanation relation, we have to put an extra node (not the right arg of Explanation (as we can do it with Elab))?
  * I'm not quite understanding the details of the topic constraint and of adding crdRels to a graph. If a Narration or Continuation relation is added to a node, it has to find a common topic node with the first argument of the relation. But what happens with all other CrdRels? Also, something to consider is that Elaboration entails \Downarrow, but other subRels don't. 
    * John had a great evening. He had a great meal. He won a dancing competition. Here 2+3 clearly elaborate 1 and share a topic  
   ![](http://i.imgur.com/27lQKLZ.png)  
    * John had a great evening. He had a great meal. The next morning, he had stomach cramps. Here only 2 elaborates 1, but 2+3 still share a topic, how would this be represented?  
   ![](http://i.imgur.com/EBWUFu1.png)  
    * John had a great evening. He had a great meal. The next morning, he slept in. Here only 2 elaborates 1 and 2+3 don't share a topic. I suppose it still is a Narration, right, just one with a very weak topic coherence? If not, what other relation could fit?  
   ![](http://i.imgur.com/OXZJNGg.png)
* think about what harm would need for show of SDRS using outscopings
* How to go about implementing a function that checks the RFC adherence of an SDRS

* change relLabels to take SDRS -> adapt in usages, possibly problematic in some cases
* does discourse graph outscope negated node?
* definition 15 book -> antecedents to anaphora
* continue debugging String to SDRS parsing

## Misc
* Make book pdf searchable using sth like [this](http://www.morethantechnical.com/2013/11/21/creating-a-searchable-pdf-with-opensource-tools-ghostscript-hocr2pdf-and-tesseract-ocr/)? Or problematic because of copyright?

## Theory
* find examples for sdrs-formula "not” (definition 2 thesis) -> section 4.8 book
* Horn paper, metalinguistic negation -> ex Mary didn't go to university because her parents didn't want her to but because she got pregnant

### Thoughts on accessible nodes from a given DisVar in a given SDRS
I still haven't totally grasped that. Let's take the standard SDRS from AL07 as an example. If we take the graph and look for the nodes that are accessible from pi_5 then from looking at the graph, it seems obvious that it can only be pi_2, pi_6, pi_1 and pi_0. But how come pi_2-4 are not accessible even though, a) the occur before pi_5 in the discourse and b) at least pi_4 would seem accessible from pi_5 when looking at the text. Intuitively, it would be possible to refer to, say, cheese from pi_4. But since pi_5 doesn't do that but instead continues the narration started in pi_2, then maybe pi_4 indeed isn't accessible. But then _accessibility_ sounds a bit misleading since per se all the RF of the graph before adding pi_5 was available to pi_5, but then isn't anymore?

Yes, indeed, I read that somewhere in the book (somewhere in the attachment chapter) or maybe in an afantenos paper

### Felicity questions:
* Can a discourse variable be part of relations that are outscoped by more than one discourse variable? I don't think it can.

### 19.4.
* Relations in separate datatype
* validLast -> is it on RF? this would also account for checking for left arg of relation
* addDRS
  * only to RF. if user wants to add to nonRF, then he can either write it himself or we later provide an unorthodox adding method
  * add to node number -> maxKey + 1
* merge sdrss in Data.SDRS.Merge req alpha conversion
* email asher
  * recursive def of sdrs formula -> examples
  * examples of negation
  * where does negation come from or from lex semantics
* relation data type. work on it further. current problem is that discourse graph wants empty relations for its outscopings. how to handle that? should the graph carry labels or relations? is relations, then I need to check how to make sure the checks like isStructured dont fail (bc of not existing property)
