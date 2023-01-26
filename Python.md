## Syntax and Semantics
### Blocks
One unique aspect of python is that blocks are denoted by indentation. The start of a new block is usually denoted by a colon, and every line in the block must be indented the same amount.
For example,
```
for i in range(3):
  x = i * 2
  print(x)
print("done")
```
will print out
```
0
2
4
done
```
This enforces readable code, and it saves the programmer from having to remember where to add braces to end a block as they would in other languages.
Reference: https://python.swaroopch.com/basics.html

### Variables
To declare a new variable in Python, the syntax is simply `<identifier> = <value>`. For example `x = 3` defines a new variable x and sets it's value to 3. There are no special keywords required to declare a variable. Variables can also be re-assigned to a new value of any type. This allows programmers to write code more quickly, but can also make it less obvious what is stored in each variable, or what the types of function arguments should be when reading python code.
<br/>Reference: https://realpython.com/python-variables/

## Supported Paradigms
Python supports object oriented programming and functional programming.

### Functional Programming
In Python, functions can be passed as arguments to other functions just like any other value or variable. Then they can be called within the other function. In addition, functions that can return a value in one statement can be written as lambda functions.
<br/>Example: `lambda x, y: x + y`. This function can be directly passed to a function or stored in a variable. It returns the value of the statement `x + y`
<br/>Reference: https://www.codecademy.com/article/functional-programming-in-python

## Data Structures and Libraries
The basic data types to know in Python are: str, int, float, list, tuple, range, dict, set, bool, and NoneType
<br/>Reference: https://www.w3schools.com/python/python_datatypes.asp

### List

#### List Comprehension
Lists can also be declared using list comprehension, which can serve as a substitute for `map` and `filter` functions you might find in other languages. Example of a list comprehension:
`powers_of_two = [x**2 for x in range(10)]` creates a list with the first 10 powers of 2. Filtering of values can be performed by adding an if statement to the comprehension. `even_numbers = [x for x in range(10) if x % 2 == 0]` will create a list with even numbers up to 10.
<br>Reference: https://realpython.com/list-comprehension-python/
#### Iterating over lists
Python's for...in loop allows iterating over each element in a list by values. If you need access to the element and it's index, python provides the enumerate method.
Examples:
```
for data_point in _list:
  print(data_point)
for index, data_point in enumerate(_list):
  print(index)
  print(data_point)
```
<br/>Reference: https://realpython.com/python-enumerate/

## Under-the-hood

### Arithmetic
The basic arithmetic operators are: `+`, `-`, `*`, `/`, `//`, `%`. If either operand is a float, the result will be a float. For `/` even if both numbers are integers, the result will be a float. `//` and `%` perform integer division and modulus respectively, but the result will still be a float if either operand is a float. This is important to remember when using expressions to calculate array indexes, because floats like `1.0` cannot be used as an array index and must be converted to an integer.
<br/>Reference: https://docs.python.org/3/reference/expressions.html

### Equality checking
In some other languages the == operator checks that two objects occupy the same space in memory. In python == is implemented by objects to check if they represent equivalent values. For example `[4, 10, 16] == [4, 10, 16]` will be true where it might not be in other languages. The is operator allows for checking whether two objects actually occupy the same space in memory. This makes checking if two lists or dictionaries hold equal values much easier in python than it would be in other languages, and it still provides a way to check that two objects are actually same object if needed.
<br/>Reference: https://www.pythonmorsels.com/equality-vs-identity/