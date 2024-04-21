# MS_LINQ
MS_LINQ is a set of list class extension functions written in Miniscript, which attempt to largely replicate the features provided by C#'s LINQ library as faithfully as possible.

### What is LINQ?
Simply put, Language Integrated Query (LINQ) allows for developers to use an SQL-like syntax and flow to query lists, as opposed to databases.
For much more detailed writing about what LINQ is and the concept behind it, you can read Microsoft's introduction and overview [here.](https://learn.microsoft.com/en-us/dotnet/csharp/linq/)

### Why Miniscript?
I play a pc game called [Grey Hack](https://store.steampowered.com/app/605230/Grey_Hack/), and I was finding a lot of more complex operations that would have been made significantly easier to read and write with C# LINQ expressions. I also couldn't really find anything with broad coverage either, so here we are.

### How to read these documents
I've tried to model them after the Microsoft programming documentation, so it follows a similar structure.
> [!NOTE]
> Whenever there is a function reference as a parameter in either the Prototypes or Parameters sections, it is described in terms of its expected structure. For prototypes, it is in the form of `function<arg_type, arg_type, (...)>: return_type`. In the parameters table I try to be more expressive, so the form may sometimes include argument names, which would look like `function<arg_name: arg_type, (...)>: return_type`.

- **Definition & Remarks**

    A description of the function and any other details about it to take note of.
- **Prototypes**

    A generalized look at the function call. This contains a first line of the function call with the parameter names, followed by a table of all the valid combinations of parameters and types.

- **Parameters**

    Explanation of the data passed to the function
- **Returns**

    Expected return value and explanation
- **Exceptions**

    Conditions under which calling the function will throw an exception and crash the script.
- **Examples**

    General example code of use cases for the function, with some Grey Hack-specific ones mixed in here and there.
- **Source**

    This whole project is open source! If you only need one function and don't want to import the whole file, then simply copy the contents of this section.

> [!WARNING]
> Whenever you pass in a function reference, there's only so much I can do to validate anything about it. I try to express what expected parameters would look like for these passed functions, but I cannot reasonably validate or enforce either return types or argument types. So, just know that edge cases and unexpected implementations will likely lead to unexpected, and possibly unwanted, results.
