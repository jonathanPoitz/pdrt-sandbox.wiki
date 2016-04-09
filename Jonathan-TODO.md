## Writing
* find examples for sdrs-formula "not” (definition 2 thesis) -> section 4.8 book
* mention implementation difference with boxer?

> Johan Bos defines SDRSs in Boxer in a different way; he actually treats SDRSs as being part of the DRT definition, thus obtaining recursiveness from there:
> http://svn.ask.it.usyd.edu.au/trac/candc/wiki/SDRSs
> We do not want to do it in this way, because this would mean changing the entire DRT definition, and hence losing modularity. 

* Horn paper, metalinguistic negation -> ex Mary didn't go to university because her parents didn't want her to but because she got pregnant
* Put Pi_x macros in subscript (conflict with double math mode)
* unmathmoded subscript
* SDRSs in tex, if two labeled DRSs are side by side in an SDRS, the second label has a bigger font. wtf?
* write out definition problems	
* tikz force draw edges horizontally, even in tree mode

## Implementation
* understand scope of variables in subfunctions
* make module structure better. properties -> relation checking -> discourse Graph
* include relations in datatype along with strucutural/crd_sub information
* lambda, lexical semantics "because" -> rf, checks
* accessibility properties diff between acc and rf
* put structural constraints in RF
* addDRS: When a new DRS is added, sometimes outscopings change (presumably because relations previously linking to simple statements then link to complex statements). understand how coordinating relations and narration/continuation especially behave when it comes to being added a graph (new node or not, topic constraint or not?), test addDRS with the adding of multiple edges at once
* think about what harm would need for show of SDRS using outscopings

## Misc
* Make book pdf searchable using sth like [this](http://www.morethantechnical.com/2013/11/21/creating-a-searchable-pdf-with-opensource-tools-ghostscript-hocr2pdf-and-tesseract-ocr/)? Or problematic because of copyright?

## Current
### Thoughts on accessible nodes from a given DisVar in a given SDRS
I still haven't totally grasped that. Let's take the standard SDRS from AL07 as an example. If we take the graph and look for the nodes that are accessible from pi_5 then from looking at the graph, it seems obvious that it can only be pi_2, pi_6, pi_1 and pi_0. But how come pi_2-4 are not accessible even though, a) the occur before pi_5 in the discourse and b) at least pi_4 would seem accessible from pi_5 when looking at the text. Intuitively, it would be possible to refer to, say, cheese from pi_4. But since pi_5 doesn't do that but instead continues the narration started in pi_2, then maybe pi_4 indeed isn't accessible. But then _accessibility_ sounds a bit misleading since per se all the RF of the graph before adding pi_5 was available to pi_5, but then isn't anymore? 