The coding style of this project is based on [PEP 8](https://www.python.org/dev/peps/pep-0008/) with a few changes.

## Basics
* Lines of code can be as long as 99 characters. Reducing line length to under 72 characters is still preferred.
* Use 4 spaces, not tabs. Your editor should have an option to automatically use spaces instead of tabs.
* Code and comment in english. Using other languages such as german makes everything confusing.

## Comments
Comments are written with a single hashtag `#`. Lines of code that are not currently used can be commented out by simply putting a single hashtag directly in front of it or at the beginning of the line. Normal comments that are used for clarifying stuff need a space after the hashtag and have to be intended correctly.
```python
#unused_code()
# comment
```

## Indentation
The indentation style is the same for assigning values explicitly and calling a function with many arguments.
The closing bracket should be one level deeper as the initial line. The values or arguments should be on the same level as the closing bracket. Operators should be at the beginning of the line, not on the end.
```python
#example 1
my_var = [
    value1,
    value2,
    value3
    ]

# example 2
my_var = my_func(
    value1,
    param2=value2
    )

# example 3
my_var = (
    bool1
    or (
        bool2
        and bool 3
        )
    )
```
This way the isolated block is represented visually. There is no need to break up every line. Feel free to mix line braking and one-liners.

## Naming conventions
There are three different naming styles with different use cases.
* `lower_case_with_underscores`: used for variables, functions and modules
* `UPPER_CASE_WITH_UNDERSCORES`: used for constants, global variables and "macro-like" functions
* `UpperCamelCase`: used for classes exclusively
* `lowerCamelCase` / `Capitalized_With_Underscores`: Don't use this!

### Classes and methods
* Always use `self` as first argument for the first argument of a method
* If the method is a `@classmethod` use `cls`

## File naming
As written in *Naming conventions* (module) files are written in `lower_case_with_underscores`. I highly recommend prefixing your python modules with an double underscore (`__mymodule.py`) and load the content explicitly in the `__init__.py` of the package. This way the module itself is some sort of private to the module user.

## Spacing at function arguments, assignments and operators
* Feel free to set spacing at brackets where you like them most but keep it consistent.
* On assignments and operators use a space before and after. On the `*` operator you may discard the both spaces.
* On function arguments don't use a space around `=` but between the arguments.
* After commas there must be a space, before commas there must not be a space.
```python
# assignments and operators
my_val = a + (3*b) # or
my_val = a + (3 * b)
# functions
def myfunc(param1, param2=None):
    pass

myfunc(a, param2=b)
```

## Blank lines
* A module begins with the explicit shebang (`#!/usr/bin/python3`) followed by at least three lines of comments. The first and the last one are blank comment lines. The middle one(s) may contain a description of the module if needed.
* Classes and top level function declarations are surrounded by two blank lines.
* Exception may be sets of dummy classes or functions. They are surrounded by two blank lines as a block and may have less or no spacing in between.
* The first child of a class (e.g. the `__init__`-method) doesn't need a blank line before them.
* Methods and attributes of classes are surrounded by one blank line.
* Single or double blank lines can be set to improve readability and separate logical block.