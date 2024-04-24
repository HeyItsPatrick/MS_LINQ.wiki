Some LINQ functions take custom comparer functions as parameters. This basically amounts to being able to redefine what "less than", "equal to", or "greater than" mean when comparing two values. Given how Miniscript handles determinations of object equality, it may not always be necessary to pass in a comparer function reference when comparing entire complex objects to one another. I would say a user-defined comparer would only generally be necessary if you want to compare potentially differing data types or the values of specific keys in some circumstances.

For more complex comparisons or objects, it is recommended you write and pass in your own comparer function to ensure you get the expected results. Comparer functions are expected to have two parameters and return one of three integer values:
|Return|Condition|
|:-:|:-:|
|-1|a < b|
|0|a == b|
|1|a > b|

While returning something besides one of these three values will rarely, if ever, cause fatal errors within the MS_LINQ library, doing so will certainly produce unintended results.

If a LINQ function takes a comparer function as a parameter and no comparer function reference is passed, then the default comparer function is used:
```lua
default_comparer = function(a, b)
  if @a < @b then return -1
  if @a == @b then return 0
  return 1
end function
```