## Writing
* find examples for sdrs-formula "not” (definition 2 thesis) -> section 4.8 book
* circle LAST in discourse Graph
* mention implementation difference with boxer?

> Johan Bos defines SDRSs in Boxer in a different way; he actually treats SDRSs as being part of the DRT definition, thus obtaining recursiveness from there:
> http://svn.ask.it.usyd.edu.au/trac/candc/wiki/SDRSs
> We do not want to do it in this way, because this would mean changing the entire DRT definition, and hence losing modularity. 

* Horn paper, metalinguistic negation -> ex Mary didn't go to university because her parents didn't want her to but because she got pregnant
* Put Pi_x macros in subscript (conflict with double math mode)
* unmathmoded subscript
* SDRSs in tex, if two labeled DRSs are side by side in an SDRS, the second label has a bigger font. wtf?
* write out definition problems	

## Implementation
* CUR: fix isProper/isPure. Merging works in ghci, why not for method? check which things merge which dont. I now used flip. should work with it. but doesn't
* understand scope of variables in subfunctions
* make module structure better. properties -> relation checking -> discourse Graph
* Merge in order of highest to lowest
* rename sdrs pureness
* include relations in datatype along with strucutural/crd_sub information
* rewrite allREaltioinsValid with function getting label
* accessibleNodes rewrite with order
* last node checks
* adding a new DRS to SDRS
* given two DRSs and a rel between them, create SDRS
* lambda, lexical semantics "because" -> rf, checks
* accessibility properties diff between acc and rf
* relations as smart data structure in DAtatype

## Misc
* Make book pdf searchable using sth like [this](http://www.morethantechnical.com/2013/11/21/creating-a-searchable-pdf-with-opensource-tools-ghostscript-hocr2pdf-and-tesseract-ocr/)? Or problematic because of copyright?

## Current
### Thoughts on accessible nodes from a given DisVar in a given SDRS
I still haven't totally grasped that. Let's take the standard SDRS from AL07 as an example. If we take the graph and look for the nodes that are accessible from pi_5 then from looking at the graph, it seems obvious that it can only be pi_2, pi_6, pi_1 and pi_0. But how come pi_2-4 are not accessible even though, a) the occur before pi_5 in the discourse and b) at least pi_4 would seem accessible from pi_5 when looking at the text. Intuitively, it would be possible to refer to, say, cheese from pi_4. But since pi_5 doesn't do that but instead continues the narration started in pi_2, then maybe pi_4 indeed isn't accessible. But then _accessibility_ sounds a bit misleading since per se all the RF of the graph before adding pi_5 was available to pi_5, but then isn't anymore? 