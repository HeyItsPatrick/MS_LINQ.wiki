## Definition & Remarks
Split the list into a new list of chunks which are equal to the passed length, at most.

## Prototypes
```lua
chunk()
chunk(size)
```

## Parameters
|Parameter|Expected Type|Details|
|:-|:-:|:-|
|size|`number`|Required; the maximum size of each chunk. Expected to be an integer, so `size` value is automatically rounded up to the nearest positive integer to ensure this. Default value is 1, so not including this parameter is equivalent to calling `list.values`|

## Returns
`list` of `list`s which represents the subdivided source list

## Exceptions
- `size` is less than 1 or is not a number

## Examples
This basic example takes a list of numbers and breaks it up into groups of three.
```lua
for grp in range(0, 9).chunk(3)
  print(grp)
end for
```
```
[0, 1, 2]
[3, 4, 5]
[6, 7, 8]
[9]
```

## Source
```lua
list.chunk = function(sz = 1)
  if typeof(@sz) != "number" then
    print("LINQ error: Invalid argument, `size` must be a number")
    [][0]
  end if
  if sz < 1 then
    print("LINQ error: Argument out of range, `size` must be greater than 1")
    [][0]
  end if
  sz = ceil(sz)
  result = []
  chunk = []
  for el in self
    if len(chunk) < sz then
      chunk.push(@el)
    else
      result.push(chunk)
      chunk = [@el]
    end if
  end for
  result.push(chunk)
  return result
end function
```