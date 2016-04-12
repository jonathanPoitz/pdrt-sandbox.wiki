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
* understand scope of variables in subfunctions
* make module structure better. properties -> relation checking -> discourse Graph
* include relations in datatype along with strucutural/crd_sub information
* lambda, lexical semantics "because" -> rf, checks
* accessibility properties diff between acc and rf
* put structural constraints in RF
* addDRS:
  * When a new DRS is added, sometimes outscopings change (presumably because relations previously linking to simple  statements then link to complex statements). understand how coordinating relations and narration/continuation especially behave when it comes to being added a graph (new node or not, topic constraint or not?),
  * test addDRS with the adding of multiple edges at once
  * think about how to compute the next available disVar for a new element in an SDRS. Theoretically, the disVars don't have to be a sequence of ints without holes, it just coincidentally will be if constructed using buildFromDRSs and addDRS. 
  * entailment of relations. Does the user need to pass these along or do we add them for him?
    * Elabortation entails \Downarrow. Idk if this needs to be put in the SDRS as a relation, but in the example that they work through on paper 227, it doesn't.
    * Background entails FBP (which entails \Downarrow)
    * Explanation doesn't. So if we have a Narration subordinated by an Explanation relation, we have to put an extra node (not the right arg of Explanation (as we can do it with Elab))?
* think about what harm would need for show of SDRS using outscopings
* change relLabels to take SDRS -> adapt in usages, possibly problematic in some cases
* should discourse graph in case of conjuncted outscopings keep all pairs of outscopings or should it only hold the set of outscoped labels? I.e., in the al07 sdrs should 6 outscope {2,5,7} (which loses the order of nodes, which however can be reconstructed from the underlying relations) or should it be [2,5,2,7] (which seems a bit clumsy, but should be quite robust, given that there are always pairs of nodes that are outscoped) or should I make the data structure more complex with something like [[2,5],[2,7]]?
* does discourse graph outscope negated node?
* should I implemented a function that normalizes sdrs?

## Misc
* Make book pdf searchable using sth like [this](http://www.morethantechnical.com/2013/11/21/creating-a-searchable-pdf-with-opensource-tools-ghostscript-hocr2pdf-and-tesseract-ocr/)? Or problematic because of copyright?

## Theory
* find examples for sdrs-formula "not” (definition 2 thesis) -> section 4.8 book
* Horn paper, metalinguistic negation -> ex Mary didn't go to university because her parents didn't want her to but because she got pregnant

### Thoughts on accessible nodes from a given DisVar in a given SDRS
I still haven't totally grasped that. Let's take the standard SDRS from AL07 as an example. If we take the graph and look for the nodes that are accessible from pi_5 then from looking at the graph, it seems obvious that it can only be pi_2, pi_6, pi_1 and pi_0. But how come pi_2-4 are not accessible even though, a) the occur before pi_5 in the discourse and b) at least pi_4 would seem accessible from pi_5 when looking at the text. Intuitively, it would be possible to refer to, say, cheese from pi_4. But since pi_5 doesn't do that but instead continues the narration started in pi_2, then maybe pi_4 indeed isn't accessible. But then _accessibility_ sounds a bit misleading since per se all the RF of the graph before adding pi_5 was available to pi_5, but then isn't anymore?

Yes, indeed, I read that somewhere in the book (somewhere in the attachment chapter) or maybe in an afantenos paper

### Checks when adding new edge to new DRS
What should we allow?
* Adding to node that's not on the RF. In theory yes, but this can have repercussions on the graph structure and its Show. For example, given CrdRel(1,2), how would you show the (RFC-non-compliant) CrdRel(1,3)?
* Adding to node that is not part of a relation. In theory weird b/c means that the node is not connected to the discourse graph.
* Adding to node that is neither part of a relation nor is an actual node (Segment). Also for example negative discourse variables

* If target node in SDRS is not part of a relation (not felicitous): create new label that labels the new relation? Or throw an error because we're trying to attach to something that itself is not linked to the graph?
* If target node needs topic constraint (Narration, Continuation, ?Background?) 
* Target node is part of one relation only AND node is on left side of a relation AND relation is subordinating: conjunct new relation to existing relations
* Target node is part of one relation only AND node is on left side of a relation AND relation is coordinating AND has topic constraint: 

### Felicity questions:
* Can a discourse variable be part of relations that are outscoped by more than one discourse variable? I don't think it can.
