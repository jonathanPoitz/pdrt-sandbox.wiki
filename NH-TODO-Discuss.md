## TODO

## Discuss
* Discuss DRS merging. Why did you implement both lazy merging via constructor and via operator? What is a situation when you might want one but not the other? Also, what is a use case for the drsCombine function?
* Show conflict? Having my SDRSTutorial loaded, I'm debugging my function which involved printing DRSs and merges thereof to the screen. Normal show works, but using `Debug normal_drs` or `Debug merged_drs` doesn't work, it says: `No instance for (Data.SDRS.Show.ShowableSDRS DRS)`
* In a non-pattern-matching situation how can I easily get the fields of a data type without using extra methods and/or record syntax?
* I don't understand the difference in merging behavior in these two situations:

> let a = Merge (_al07_2) (_al07_1)
yields:

> ┌--------------┐
> | x1  z  x2  y |
> ├--------------┤
> | eq(x1,x)     |
> | meal(z)      |
> | great(z)     |
> | have(x1,z)   |
> | John(x2)     |
> | evening(y)   |
> | great(y)     |
> | have(x2,y)   |
> └--------------┘