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
	

## Implementation
* implement DRS accessibility for SDRSs -> depends on definition of outscopes/RFC
* Graph with labeled Edges
* how to represent outscoping structure?
* check wellformedness of DRS by merging it with all acc. DRSs ad then running proper (bound) and pure (otiose) on it
* checking variable pureness of entire SDRS
* remove bool from buildOutscopeMap
* infix notation -> elem, union
* indentation
* Checking of valid Realtion label somewhere highlevel
* remove expandrecursiveformula and check allsegmentsbound
* understand scope of variables in subfunctions -> accessibleNodes()

## Misc
* Make book pdf searchable using sth like [this](http://www.morethantechnical.com/2013/11/21/creating-a-searchable-pdf-with-opensource-tools-ghostscript-hocr2pdf-and-tesseract-ocr/)? Or problematic because of copyright?