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
|predicate|`function(element: any): boolean`|Optional; a function to test each element for a condition. Expects one parameter for the list element to which the condition is being applied. Note that no explicit return value in a passed function will equate to returning `null`. While this may not be the expected behavior if the return statement is forgotten on accident, it will not break the function since `null` is considered falsy.|

## Returns
`true (1)` if the list is not empty or at least one element satisfies the condition in the predicate; otherwise, `false (0)`.

## Exceptions
- `predicate` is not null and not a function reference

## Examples
This is a basic example testing if the list is empty or if any elements are greater than 4.
```lua
f = function(el)
  return el > 4
end function
print("Is the list empty?")
print([].any())
print(range(1, 4).any())
print("Are any elements greater than 4?")
print(range(1, 4).any(@f))
print(range(1, 5).any(@f))
```
```
Is the list empty?
0
1
Are any elements greater than 4?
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