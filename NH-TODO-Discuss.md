## TODO

## Discuss
1. Discuss DRS merging. Why did you implement both lazy merging via constructor and via operator? What is a situation when you might want one but not the other? Also, what is a use case for the drsCombine function?
1. Show conflict? Having my SDRSTutorial loaded, I'm debugging my function which involved printing DRSs and merges thereof to the screen. Normal show works, but using `Debug normal_drs` or `Debug merged_drs` doesn't work, it says: `No instance for (Data.SDRS.Show.ShowableSDRS DRS)`
* In a non-pattern-matching situation how can I easily get the fields of a data type without using extra methods and/or record syntax?
* I don't understand the difference in merging behavior in these two situations:
  1. ![](http://i.imgur.com/gHcSe9p.png)
  2. ![](http://i.imgur.com/LcmNtwE.png)
The first one is problematic, because x is shown as free, but isProper returns True
* module structure
* Recursive defintion of SDRSFormulas?
* constraints on last node?