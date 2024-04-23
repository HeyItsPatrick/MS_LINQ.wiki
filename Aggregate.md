## Definition & Remarks
Applies an accumulator function over the list, returning the result. This function works by calling `func` once for each element of the list, passing both the accumulator value and the current element. The returned value from `func` is then stored to the accumulator and used for the next iteration.

## Prototypes
```lua
aggregate(@func)
aggregate(@func, seed)
aggregate(@func, seed, @result_selector)
```

## Parameters
|Parameter|Expected Type|Details|
|:-|:-:|:-|
|func|`function(accumulator: any, element: any): any`|Required; the accumulator function to be invoked on each element. Expected to take two parameters for the accumulator value and list element, respectively.|
|seed|`any`|Optional; the initial accumulator value. Initial value will be `null` if no explicit value is passed.|
|result_selector|`function(value: any): any`|Optional; a function to transform the final accumulator value into a desired result value. Expects one parameter which is the accumulator value after interating through the entire source list. Default argument value is `null`, in which case no transformation is applied to the result.|

## Returns
`Any`

If the source list is empty, the transformed (if `result_selector` is provided) `seed` value is returned.

## Exceptions
- `func` is not a function reference
- `seed` is a function reference
- `result_selector` is not null and not a function reference

## Examples
Here's a basic example of using the Aggregate function to do some string comparisons and manipulation.
```lua
f = function(acc, el)
  if len(el) > len(acc) then return el else return acc
end function
fruits = ["apple", "mango", "orange", "passionfruit", "grape"]
print("The longest name is " + fruits.aggregate(@f))
print("The longest name with an initial comparison to 'banana' is " + fruits.aggregate(@f, "banana"))
print("The longest name, made uppercase, is " + fruits.aggregate(@f, null, @str.upper))
f = function(acc, el)
  return acc + len(el)
end function
print("All fruit name lengths added together, plus 10: " + fruits.aggregate(@f, 10, null))
f3 = function(acc, el)
  return el + " " + acc
end function
sentence = "the quick brown fox jumps over the lazy dog"
print("The reversed input sentence: " + sentence.split(" ").aggregate(@f3))
```
```
The longest name is passionfruit
The longest name with an initial comparison to 'banana' is passionfruit
The longest name, made uppercase, is PASSIONFRUIT
All fruit name lengths added together, plus 10: 43
dog lazy the over jumps fox brown quick the
```
For a slightly more advanced example in Grey Hack, Aggregate is used to call the contents of a list of functions and nicely format the output for display.
```lua
f = function(acc, el)
  return acc + el(get_shell.host_computer) + char(10) + "  "
end function
func_list = [
  @get_name,
  @network_gateway,
  @public_ip_pc,
  @lan_ip
]
print(func_list.aggregate(@f, "").trim())
```
```
entooxi
  192.168.0.1
  142.32.54.56
  192.168.195.13
```

## Source
```lua
list.aggregate = function(func = null, seed = null, result_selector = null)
  if typeof(@func) != "function" then
    print("LINQ error: Invalid argument, `func` must be a function reference")
    [][0]
  end if
  if @seed != null and typeof(@seed) == "function" then
    print("LINQ error: Invalid argument, `seed` cannot be a function reference")
    [][0]
  end if
  if @result_selector != null and typeof(@result_selector) != "function" then
    print("LINQ error: Invalid argument, `result selector` must be a function reference")
    [][0]
  end if
  acc = @seed
  for el in self
    acc = func(@acc, @el)
  end for
  if @result_selector == null then return @acc
  return result_selector(@acc)
end function
```