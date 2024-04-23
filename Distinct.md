## Definition & Remarks
Provides the distinct elements of a list.

Other Set functions: [[distinct_by|Distinct By]], [[except|Except]], [[except_by|Except By]], [[intersect|Intersect]], [[intersect_by|Intersect By]], [[union|Union]], [[union_by|Union By]]

## Prototypes
```lua
distinct()
distinct(@comparer)
```

## Parameters
|Parameter|Expected Type|Details|
|:-|:-:|:-|
|comparer|`function(a: any, b: any): number`|Optional; function used to compare elements in the source list to determine equality. Expects two parameters for the source list element and the comparison element from the result list, respectively. For more information, see the wiki page about [comparer functions](Comparer-Functions)|

## Returns
`list` of `any` representing all unique values in the source list

## Exceptions
- `comparer` is not null and not a function reference

## Examples
While Miniscript would be able to handle this properly with the default comparer, here's a simple example using a custom implementation.
```lua
Product = {}
Product.New = function(n, i)
  p = new Product
  p.name = n
  p.id = i
  return p
end function
products = [ Product.New("apple", 9),
             Product.New("orange", 4),
             Product.New("apple", 9),
             Product.New("lemon", 12) ]
f = function(a, b)
  if a.id < b.id then return -1
  if a.id == b.id then return 0
  return 1
end function
for product in products.distinct(@f)
  print(product.name + " " + product.id)
end for
```
```
apple 9
orange 4
lemon 12
```

## Source
```lua
default_comparer = function(a, b)
  if a < b then return -1
  if a == b then return 0
  return 1
end function
list.distinct = function(comparer = null)
  if @comparer != null and typeof(@comparer) != "function" then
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
    if not found_similar then result.push(@el)
  end for
  return result
end function
```