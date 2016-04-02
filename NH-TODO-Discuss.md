## TODO

## Discuss
* Discuss DRS merging. Why did you implement both lazy merging via constructor and via operator? What is a situation when you might want one but not the other? Also, what is a use case for the drsCombine function?
* Show conflict? Having my SDRSTutorial loaded, I'm debugging my function which involved printing DRSs and merges thereof to the screen. Normal show works, but using `Debug normal_drs` or `Debug merged_drs` doesn't work, it says: `No instance for (Data.SDRS.Show.ShowableSDRS DRS)`
* I don't understand the difference in merging behavior in these two situations:
1. 
> let accDUs = map (\i -> mapal07 Data.Map.! i) (accessibleNodes graph 5)
> let accDRSs = [ drs | (Segment drs) <- accDUs]