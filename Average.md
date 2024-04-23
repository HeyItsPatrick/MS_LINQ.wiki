## Definition & Remarks
Computes the average of the list values. Does not inherently detect type, so be sure to include a `selector` function reference for non-numerical types.
> [!NOTE]
> Due to how Miniscript treats basic non-numerical data types, this function will not crash when attempting to handle many data types. However, use of this function without a `selector` function reference on lists containing non-numerical data types is not intended and may lead to unexpected results.

## Prototypes
```lua
average()
average(@selector)
```

## Parameters
|Parameter|Expected Type|Details|
|:-|:-:|:-|
|selector|`function(element: any): number`|Optional; a transform function to apply to each element. Expects one parameter for the list element to which the transformation will be applied. Expected to provide a number, but could theoretically return any type which works with the addition and division operators.|

## Returns
`null` if the source list is empty; otherwise a `number` representing the summation of all the numbers in the list, divided by list length.

## Exceptions
- `selector` is not null and not a function reference

## Examples
Here's an example of finding the average word length.
```lua
f = function(el)
  return len(el)
end function
print(["apple", "mango", "orange", "passionfruit", "grape"].average(@f))
```
```
6.6
```

## Source
```lua
list.average = function(selector = null)
  if @selector != null and typeof(@selector) != "function" then
    print("LINQ error: Invalid argument, `selector` must be a function reference")
    [][0]
  end if
  if len(self) == 0 then return null
  avg = 0
  for el in self
    if @selector == null then avg = avg + @el else avg = avg + selector(@el)
  end for
  return avg / len(self)
end function
```