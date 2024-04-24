## Definition & Remarks
Produces a list which represents the elements which appear in the source list and not in the passed list.

Other Set functions: [distinct](Distinct), [distinct_by](Distinct-By), [except_by](Except-By), [intersect](Intersect), [intersect_by](Intersect-By), [union](Union), [union_by](Union-By)

## Prototypes
```lua
except(second)
except(second, @comparer)
```

## Parameters
|Parameter|Expected Type|Details|
|:-|:-:|:-|
|second|`list`|Required; the comparison list|
|comparer|`function(a: any, b: any): number`|Optional; function to compare a source list element with any single element from the passed comparison list. Expects two parameters for the source and second element. For more information, see the wiki page about [comparer functions](Comparer-Functions).|

## Returns
`list` of distinct elements in the source list which do not occur in the passed list

## Exceptions
- `second` is not a list
- `comparer` is not null and not a function reference

## Examples
This is a basic example getting the difference between two lists of numbers.
```lua
numbers1 = [ 2.0, 2.0, 2.1, 2.2, 2.3, 2.3, 2.4, 2.5 ]
numbers2 = [ 2.2 ]
onlyInFirstSet = numbers1.except(numbers2)
for num in onlyInFirstSet
  print(num)
end for
```
```
2
2.1
2.3
2.4
2.5
```
For something slightly more complex, we can use a [Union](Union) call to get all the non-intersecting elements from both lists. It would almost certainly be more performant to use loops and do this manually, but this is still an option.
```lua
first = [1, 2, 3]
second = [2, 3, 4]
print(first.except(second).union(second.except(first)))
```
```
[1, 4]
```

## Source
```lua
default_comparer = function(a, b)
  if @a < @b then return -1
  if @a == @b then return 0
  return 1
end function
list.except = function(second = [], comparer = null)
  if @second == null then second = []
  if not @second isa list then
    print("LINQ error: Invalid argument, `second` must be a list")
    [][0]
  end if
  if @comparer != null and not @comparer isa funcRef then
    print("LINQ error: Invalid argument, `comparer` must be a function reference")
    [][0]
  end if
  if @comparer == null then comparer = @default_comparer
  result = []
  for el in self
    found_similar = false
    for res_el in result
      if comparer(@res_el, @el) == 0 then
        found_similar = true
        break
      end if
    end for
    if not found_similar then
      for sec_el in second
        if comparer(@sec_el, @el) == 0 then
          found_similar = true
          break
        end if
      end for
    end if
    if not found_similar then result.push(@el)
  end for
  return result
end function
```