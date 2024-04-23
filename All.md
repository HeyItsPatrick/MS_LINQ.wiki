## Definition & Remarks
Determines whether all elements in the list satisfy a condition

## Prototypes
```lua
all(@predicate)
```

## Parameters
|Parameter|Expected Type|Details|
|:-|:-:|:-|
|predicate|`function(element: any): boolean`|Required; a function to test each element for a condition. Expects one parameter for the list element to which the condition is being applied. Note that no explicit value in a passed function will equate to returning `null`. While this may not be the expected behavior if the return statement is forgotten on accident, it will not break the functionality of the function, as `null` is considered falsy.|

## Returns
`true (1)` if all elements in the list satisfy the condition in the predicate or the source list is empty; otherwise, `false (0)`.

## Exceptions
- `predicate` is not a function reference

## Examples
This basic example tests if all elements are even.
```lua
f = function(el)
  return (el % 2) == 0
end function
print("All the numbers are even? " + [2, 4, 6, 8].all(@f))
print("All the numbers are even? " + [1, 2, 3, 4].all(@f))
```
```
1
0
```

A slightly more complex example shows how to use this function on a list of objects to test if all the pets' names start with the letter "B".
```lua
Pet = {}
Pet.New = function(n, a)
  p = new Pet
  p.name = n
  p.age = a
  return p
end function
f = function(el)
  return el.name[0] == "B"
end function
pets = [ Pet.New("Barley", 10),
         Pet.New("Boots", 4),
         Pet.New("Whiskers", 6) ]
print(pets.all(@f))
```
```
0
```
Using the classes defined in the previous example, we can even chain this with [[Where|Where]] and [[Select|Select]] calls to find all the owners who have pets older than 5.
```lua
Person = {}
Person.New = function(n, pets)
  p = new Person
  p.name = n
  p.pets = pets
  return p
end function
people = [
    Person.New("Haas", [ Pet.New("Barley", 10), Pet.New("Boots", 14), Pet.New("Whiskers", 6)]),
    Person.New("Fakhouri", [ Pet.New("Snowball", 1) ]),
    Person.New("Antebi", [ Pet.New("Belle", 8) ]),
    Person.New("Phillips", [ Pet.New("Sweetie", 2), Pet.New("Rover", 13) ]),
]
f = function(el, i)
  return el.pets.all(@f1)
end function
f1 = function(el)
  return el.age > 5
end function
f2 = function(el)
  return el.name
end function
for p in people.where(@f).select(@f2)
  print(p)
end for
```
```
Haas
Antebi
```

## Source
```lua
list.all = function(predicate = null)
  if typeof(@predicate) != "function" then
    print("LINQ error: Invalid argument, `predicate` must be a function reference")
    [][0]
  end if
  for el in self
    if not predicate(@el) then return false
  end for
  return true
end function
```