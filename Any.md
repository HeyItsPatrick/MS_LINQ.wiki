## Definition & Remarks
Determines whether any element exists in the list or satisfies a condition.

## Prototypes
```lua
any()
any(@predicate)
```

## Parameters
|Parameter|Expected Type|Details|
|:-|:-:|:-|
|predicate|`function(element: any): boolean`|Optional; a function to test each element for a condition.|

## Returns
`true (1)` if the list is not empty or at least one element satisfies the condition in the predicate; otherwise, `false (0)`.

## Exceptions
- `predicate` is not a function reference

## Examples
This is a basic example testing if the list is empty or if any elements are greater than 4.
```lua
f = function(el)
  return el > 4
end function
print([].any())
print(range(1, 4).any())
// Are any elements greater than 4
print(range(1, 4).any(@f))
print(range(1, 5).any(@f))
```
```
0
1
0
1
```

## Source
```lua
list.any = function(predicate = null)
  if @predicate != null and typeof(@predicate) != "function" then
    print("LINQ error: Invalid argument, `predicate` must be a function reference")
    [][0]
  end if
  if @predicate == null then return len(self) > 0
  for el in self
    if predicate(@el) then return true
  end for
  return false
end function
```