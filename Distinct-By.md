## Definition & Remarks
Returns the distinct elements from the list according to the passed key selector function. 

Other Set functions: [[distinct|Distinct]], [[except|Except]], [[except_by|Except_By]], [[intersect|Intersect]], [[intersect_by|Intersect_By]], [[union|Union]], [[union_by|Union_By]]

## Prototypes
```lua
distinct_by(@key_selector)
distinct_by(@key_selector, @comparer)
```

## Parameters
|Parameter|Expected Type|Details|
|:-|:-:|:-|
|key_selector|`function(element: any): any`|Required; function to extract the key for each element. Expects one parameter for a list element to transform.|
|comparer|`function(a: any, b: any): number`|Optional; function used to compare elements in the source list to determine equality. Expects two parameters for the source list element key and the comparison element keyfrom the result list, respectively. For more information, see the wiki page about [[comparer functions|Comparer Functions]]|

## Returns
`list` of `any` representing all unique values in the list

## Exceptions
- `key_selector` is not a function reference
- `comparer` is not null and not a function reference

## Examples
While the `key_selector` function will broadly be used to access object properties, it can also be applied as a secondary filter. In this example, the `key_selector` function is used to get only the first string of any unique length.
```lua
f = function(a)
  return len(a)
end function
for w in "the quick brown fox jumped over the lazy dog".split(" ").distinct_by(@f)
  print(w)
end for
```
```
the
quick
jumped
over
```

## Source
```lua
default_comparer = function(a, b)
  if a < b then return -1
  if a == b then return 0
  return 1
end function
list.distinct_by = function(key_selector = null, comparer = null)
  if typeof(@key_selector) != "function" then
    print("LINQ error: Invalid argument, `key_selector` must be a function reference")
    [][0]
  end if
  if @comparer != null and typeof(@comparer) != "function" then
    print("LINQ error: Invalid argument, `comparer` must be a function reference")
    [][0]
  end if
  if @comparer == null then comparer = @default_comparer
  result = []
  for el in self
    found_similar = false
    for res_el in result
      if comparer(key_selector(@res_el), key_selector(@el)) == 0 then
        found_similar = true
        break
      end if
    end for
    if not found_similar then result.push(@el)
  end for
  return result
end function
```