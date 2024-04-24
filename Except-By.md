## Definition & Remarks
Produces a list which represents the elements which appear in the source list and not in the passed list, according to a key selector function.

> [!NOTE]
> Per the functionality of the C# LINQ library, the comparer function is only used to compare the result of the `key_selector` function with the contents of the `second` list.

> [!NOTE]
> Per the functionality of the C# LINQ library, the key selector function is only applied when making a comparison with an element of the `second` list. The standard Miniscript equality operator is used when ensuring result elements are distinct. It may be necessary to use this in conjunction with [distinct_by](Distinct-By) in order to ensure the uniqueness of mixed-type data elements.

Other Set functions: [distinct](Distinct), [distinct_by](Distinct-By), [except](Except), [intersect](Intersect), [intersect_by](Intersect-By), [union](Union), [union_by](Union-By)

## Prototypes
```lua
except_by(second, @key_selector)
except_by(second, @key_selector, @comparer)
```

## Parameters
|Parameter|Expected Type|Details|
|:-|:-:|:-|
|second|`list`|Required; the comparison list|
|key_selector|`function(element: any): any`|Required; function to extract the key for each element of the source list, the result of which will be used for comparison with the elements of `second`. Expects one parameter for a list element to transform.|
|comparer|`function(a: any, b: any): number`|Optional; function used to compare the selected source list key with an element from `second`. Expects two parameters for the source and `second` list elements, respectively. For more information, see the wiki page about [comparer functions](Comparer-Functions)|

## Returns
`list` of elements in the source list which do not occur in the passed list

## Exceptions
- `second` is not a list
- `key_selector` is not a function reference
- `comparer` is not null and not a function reference

## Examples
This example provides a list of teachers who are not in the specified departments.
```lua
Teacher = {}
Teacher.New = function(fn, ln, d)
  t = new Teacher
  t.first_name = fn
  t.last_name = ln
  t.department = d
  return t
end function

teacher_list = [
  Teacher.New("Lochlan", "Wells", "English"),
  Teacher.New("Sophie", "Bright", "Math"),
  Teacher.New("Faith", "Hall", "Science"),
  Teacher.New("Henri", "Myers", "History"),
  Teacher.New("Elizabeth", "Hancock", "History"),
  Teacher.New("Bruno", "Lowery", "Science"),
  Teacher.New("Ned", "Stephens", "Math")
]
teachers_to_exclude = ["History", "English"]
f = function(el)
  return el.department
end function
for teacher in teacher_list.except_by(teachers_to_exclude, @f)
  print(teacher.last_name + ", " + teacher.first_name)
end for
```
```
Bright, Sophie
Hall, Faith
Lowery, Bruno
Stephens, Ned
```

## Source
```lua
default_comparer = function(a, b)
  if @a < @b then return -1
  if @a == @b then return 0
  return 1
end function
list.except_by = function(second = [], key_selector = null, comparer = null)
  if @second == null then second = []
  if not @second isa list then
    print("LINQ error: Invalid argument, `second` must be a list")
    [][0]
  end if
  if not @key_selector isa funcRef then
    print("LINQ error: Invalid argument, `key_selector` must be a function reference")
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
      if @res_el == @el then
        found_similar = true
        break
      end if
    end for
    if not found_similar then
      for sec_el in second
        if comparer(@sec_el, key_selector(@el)) == 0 then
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