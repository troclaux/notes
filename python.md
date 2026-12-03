[pandas](./pandas.md)

# python

## properties

- easy to read and understand
- blocks are defined by indentation
- parentheses in `if` statements are optional
- huge variety of libraries
- object oriented
    - everything is an object

- dynamically typed
- strongly typed language
- interpreted programming language
- has garbage collection
- doesn't have hoisted declarations
- uses **function-level scope**, not block-level scope (like in JavaScript)
    - variables defined inside functions have local scope (accessible only within the function)
- functions are first-class citizens
- immutable strings
- multiplatform

## data types

- all variables are references to objects, so there are 2 categories:
    - immutable types: values that **cannot** be modified after they are created
        - behave like value types
        - int, float, complex, bool, str, tuple, frozenset, bytes
    - mutable types: values that **can** be modified after they are created
        - behave like reference types
        - list, dict, set, objects, bytearray, memoryview

- text
    - str
- numeric
    - int
    - float
    - complex: for complex numbers
- sequence
    - list
    - tuple
    - range
- map
    - dict
- set
    - set
    - frozenset
        - immutable set
- boolean
    - bool
        - True
        - False
- binary
    - bytes, bytearray, memoryview
- None

```python
age = 23
name = 'John'
tuple1 = ("apple", "banana", "orange", "apple")
tuple2 = (1, 5, 7, 9, 3)
tuple3 = (True, False, False)
tuple4 = ("abc", 34, True, [1, 2, 3], "male")
my_set1 = {1, 2, 3}
my_set2 = set([7, 8, 9])
my_set.add(4)  # Now my_set is {1, 2, 3, 4}
my_frozenset = frozenset([1, 2, 3])
```

```python
# Initialize a dictionary
person = {
    "name": "John",
    "age": 30,
    "city": "New York"
}

# Accessing elements
print(person["name"])  # Outputs: "John"

# Adding a new key-value pair
person["profession"] = "Engineer"

# Updating a value
person["city"] = "San Francisco"

# Removing a key-value pair
del person["age"]

# Iterating over a dictionary
for key, value in person.items():
    print(f"{key}: {value}")

# Checking if a key exists
if "name" in person:
    print("Name is present in the dictionary")

# Get the number of key-value pairs
print(len(person))

# Removing all items
person.clear()
```

### f-strings

- f prefix before the string
- interpolation: use curly braces `{}` to insert variables
- use `:` to format the output
    - example: `:.2f` to format a float number with 2 decimal places

```python
pi = 3.14159

formatted_pi = f"Pi is {pi:.2f}"
print(formatted_pi)  # outputs "Pi is 3.14"
```

### type checking

```python
elem = 5.1

# checks if variable is a number
isinstance(elem, (int, float)) # returns True
isinstance(5, list) # returns False
isinstance([5, 6], list) # returns True
```

### type casting

```python
# converts float number into int
int_num = int(4.9)  # Returns 4, not 5

# converts int number into float
float_num = float(4)

# converts number into string
str_num = str(5)
```

### dates

```python
import datetime
x = datetime.datetime.now()
```

### type hints/annotations

> used to indicate the expected data type of a variable, function parameter or return value

```python
# Variable annotations
age: int = 25
name: str = "Alice"
is_active: bool = True

# Function annotations
def greet(name: str, age: int) -> str:
    return f"Hello, {name}. You are {age} years old."
```

- common types:
    - `int`: integer
    - `float`: floating-point number
    - `str`: string
    - `bool`: boolean
    - `list[type]`: list of elements of specified type
    - `dict[key_type, value_type]`: dictionary with specified key and value types
    - `set[type]`: set of elements of specified type
- union types:
    - `Union[type1, type2]`: variable can be of type1 or type2
    - `Union[type1, None]` (recommended): variable can be of specified type or None
        - `Optional[type]` (not recommended): shorthand for `Union[type, None]`

classes as types

```python
class Person:
    def __init__(self, name: str):
        self.name = name

def get_person_name(one_person: Person):
    return one_person.name
```

#### metadata annotations

> used to attach additional information to variables or function parameters without affecting their runtime behavior

```python
from typing import Annotated

def say_hello(name: Annotated[str, "this is just metadata"]) -> str:
    return f"Hello {name}"
```

- the type of `name` is still `str`
- `"this is just metadata"` is just additional information that can be used by tools or libraries for documentation, validation

## if else

```python
x = 5
if x > 10:
    print("x is greater than 10")
elif x == 5:
    print("x is equal to 5")
else:
    print("x is less than 5")
```

## loops

```python
i = 0
while i < 5:
    print(i)
    i += 1

fruits = ['apple', 'banana', 'cherry']

for fruit in fruits:
    print(fruit)

for i in range(len(fruits)):
    print(fruits[i])

for i, fruit in enumerate(fruits):
    print(i, fruit)

squares = [x**2 for x in range(5)]
print(squares) # output: [0, 1, 4, 9, 16]
```

## generator expression

```python
numbers = [3, 7, 1, 5]

if all(n > 0 for n in numbers):
    print("All numbers are positive!")
else:
    print("There are negative numbers.")
```

## list comprehension

> concise method to create lists in a single line of code

```python
squares = [x**2 for x in range(5)]
# Output: [0, 1, 4, 9, 16]

evens = [x for x in range(10) if x % 2 == 0]
# Output: [0, 2, 4, 6, 8]
```

## functions

```python
def my_function(input1, input2):
    print(input1, input2)

my_function('hello', 'world')
```

### built-in functions

- `len(obj1)`: returns the number of elements in an object (string, list, set, etc)
- `type(obj1)`: returns the type of an object
- `name = input("Enter your name: ")`: reads input from the user
- `min(iter1)`: returns the minimum value of an iterable
- `max(iter1)`: returns the maximum value of an iterable
- `sum(iter1)`: returns the sum of all values in an iterable
- `any(x > 0 for x in nums)`: returns trus if at least one item is positive
- `if all(n > 0 for n in numbers):` check if all numbers are positive
- `for i, v in enumerate(lista):`: `i` receives the index and `v` the value of the current iteration

### lambda functions

> basically small functions that are declared with the `lambda` keyword

syntax: `lambda arguments: operation that will generate output`

- `map()` applies a function to each item in an iterable and returns a new iterable with the results.
- `filter()` selects items from an iterable for which a function returns True.
- `sorted()` returns a new sorted list and does not modify the original
- `list.sort()`: sorts in-place

```python
add_nums = lambda x, y: x + y
print(add_nums(2, 3)) # 5

numbers = [1, 2, 3, 4, 5]
squared = map(lambda x: x ** 2, numbers)
print(list(squared))  # Outputs: [1, 4, 9, 16, 25]

# keep only even numbers
nums = [1, 2, 3, 4, 5, 6]
evens = list(filter(lambda x: x % 2 == 0, nums))
print(evens)  # output: [2, 4, 6]

# sort words by length
words = ["apple", "fig", "banana", "kiwi"]
sorted_words = sorted(words, key=lambda w: len(w))
print(sorted_words)  # output: ['fig', 'kiwi', 'apple', 'banana']
```

## basic methods

- `str1.upper()`: return str1 in upper case
- `str1.lower()`: return str1 in lower case
- `str1.strip()`: remove leading/trailing spaces and line breaks from input string
- `str1.replace(old, new)`: replaces all occurrences of `old` with `new`
- `str1.split()`: split string into a list of strings
    - by default, the delimiter is space
    - provide string/char as input to change default delimiter
- `str1.count(str2)`: return the number of times str2 occurs in str1
- `str1.isalnum()`: returns True if all chars in string are alphanumeric, False otherwise
- `str1.isdigit()`: returns True if all chars in string are numbers, False otherwise
- `list1.append(elem1)`: appends an element to the end of a list
- `list1.copy()`: returns a copy of a list
- `list1.insert(idx, elem1)`: inserts elem1 at index idx of the list
- `list1.pop()`: removes and returns last element of list1
    - if you provide a number as input, `pop()` will try to remove the number at that index
- `list1.remove(elem1)`: first instance of elem1, if there's no instance of elem1 raises `ValueError`
    - removes element by value
- `del list1[1:3]`: removes element by index
- `list1.clear()`: removes all elements of list1
- `list1.reverse()`: reverse the order of elements in list1
- `list1.sort()`: sort elements in list1

- `dict1.clear()`: removes all elements in dict1
- `dict1.copy()`: returns copy of dict1
- `dict1.keys()`: returns a list with all keys in dict1
- `dict1.values()`: returns a list with all values in dict1
- `dict1.items()`: returns a list containing a tuple for each key-value pair

```python
fruits = ["apple", "banana", "cherry", "date"]
del fruits[1:3]  # Removes "banana" and "cherry" (index 1 to 2)
print(fruits)    # Output: ["apple", "date"]
```

```python
s = "Hello, World!"

# Convert to uppercase
upper_s = s.upper()
print(upper_s)  # Outputs: "HELLO, WORLD!"

# Convert to lowercase
lower_s = s.lower()
print(lower_s)  # Outputs: "hello, world!"
```

```python
s = "Hello, World!"
s = s.replace("World", "Python")
print(s)  # Outputs: "Hello, Python!"
```

```python
s1 = "Hello123"
s2 = "Hello, World!"

print(s1.isalnum())  # Outputs: True
print(s2.isalnum())  # Outputs: False
```

## iterators

> object that contains a countable amount of values

## classes/objects

```python
# Define a class
class Dog:
    def __init__(self, name):
        self.name = name

    def bark(self):
        return "Woof!"

# Create an object of the class Dog
my_dog = Dog("Fido")

# Access the object's attribute
print(my_dog.name)  # Outputs: "Fido"

# Call the object's method
print(my_dog.bark())  # Outputs: "Woof!"
```

## inheritance

```python

class ParentClass:
    def __init__(self, name):
        self.name = name

    def greet(self):
        print(f"Hello, {self.name}!")

# ChildClass inherits from ParentClass
class ChildClass(ParentClass):
    def __init__(self, name, age):
        # Call the constructor of ParentClass
        super().__init__(name)
        self.age = age

    def display_age(self):
        print(f"{self.name} is {self.age} years old.")

# Creating an object of the ChildClass
child = ChildClass("Alice", 20)
child.greet()         # Method inherited from ParentClass
child.display_age()   # Method of ChildClass
```

## exception handling

> gracefully handle errors without crashing

```python
try:
    number = int("abc")
    result = 10 / number
except ValueError:
    print("Could not convert string to integer.")
except ZeroDivisionError:
    print("Division by zero.")
```

```python
try:
    risky_code()
except Exception as e:
    print(f"Something went wrong: {e}")
finally:
    print("This always runs.")
```

## modules

> individual python files (.py) that can be imported and reused in other python files

- types of imports:
    - importing the whole module
        - `import module`
        - `import math`
    - importing specific attributes or functions from a module
        - `from module import attribute_or_function`
        - `from math import sqrt, pi`
    - importing all functions and variables from a module
        - `from module import *`
        - `from math import *`
    - renaming a module during import
        - `import module as alias`
        - `import numpy as np`

```python
import my_module as mm
import pandas as pd

x = dir(pd)  # returns a list of names (functions, classes, variables) defined in the pandas module
```

## packages

> groups related modules into a directory structure

- to make a directory a package, it must contain a special file called __init__.py
- the file can be empty, but its presence makes the directory importable
- you can also include initialization code in __init__.py, which will run when the package is imported

```
my_project/
├── my_package/
│   ├── __init__.py
│   ├── module_a.py
│   ├── module_b.py
│
├── tests/
│   ├── __init__.py       # Makes tests a package
│   ├── test_module_a.py  # Test file for module_a
│   └── test_module_b.py  # Test file for module_b
│
├── requirements.txt      # Project dependencies
└── main.py
```

import a module from a package:

```python
import math as m        # creates alias for module
from module import *
from my_package.module_a import *
from my_package.module_b import Node
```

## libraries

> collection of packages and modules that provide specific functionality

- can be built-in (come with Python) or third-party (need to be installed, normally using pip)
    - standard library
        - included with python
        - no need to install
        - e.g. `os`, `sys`, `math`, `random`, `datetime`, etc
    - third-party libraries
        - not included with python
        - need to be installed
        - e.g. `numpy`, `pandas`, `matplotlib`, `requests`, etc

standard library example:

```python
import math

print(math.sqrt(16))  # Outputs: 4.0
```

### pydantic

> python library for data validation and settings management using python type annotations

- ensure data conforms to specified types and constraints
- automatic parsing and conversion
- used in [FastAPI](./fastapi.md), Django, Flask, etc
- great error messages
- model-based
    - model: class that defines the structure and validation rules for data

```python
from pydantic import BaseModel

class User(BaseModel):
    id: int
    name: str
    is_active: bool = True  # default value

# ✅ valid data
user = User(id="123", name="Alice")
print(user)
# id=123 name='Alice' is_active=True
# automatically converts id from str to int

# ❌ invalid data
user = User(id="abc", name="Bob")
# Raises pydantic.error_wrappers.ValidationError
# "abc" cannot be converted to int => validation error
```

manage environment variables:

```python
from pydantic import BaseSettings

class Settings(BaseSettings):
    app_name: str = "My App"
    debug: bool = False

    class Config:
        env_file = ".env"

settings = Settings()
print(settings.app_name, settings.debug)
```

## virtual environments

> isolated python environment that allows you to manage dependencies for different projects separately

- useful when working on multiple projects with different dependencies or versions
- common tools:
    - venv: built-in module to create virtual environments
    - virtualenv: third-party tool to create virtual environments
    - conda: package and environment manager that supports multiple languages

```bash
# create a virtual environment named 'myenv'
python -m venv .venv
```

- `-m`: call a module as a script
- `venv`: module to create virtual environments
- `.venv`: name of the virtual environment folder

- activate the virtual environment
    - windows: `.venv\Scripts\activate`
    - mac/linux: `source .venv/bin/activate`

> [!TIP]
> you can name the virtual environment folder anything you want, but common names are `venv`, `.venv`, `env`, `.env`
> everytime you install a new package, activate the environment again

- `deactivate`: deactivate the virtual environment


## enums

> variable that can only take a set of fixed values

```python
from enum import Enum

# creates an Enum class named 'Color'
class Color(Enum):
    RED = 1
    GREEN = 2
    BLUE = 3

print(Color.RED)  # this works, prints 'Color.RED'

try:
    print(Color.TEAL) # this raises an exception
except AttributeError:
    print("Color.TEAL is not a valid member")
```

## poetry

- use cases:
    - manage dependencies
    - build and publish python packages
    - create and activate isolate environments automatically

- `pip install poetry`: install poetry
- `poetry add requests`: add dependency
- `poetry remove numpy`: remove dependency
- `poetry install`: update dependency

## miniconda

- conda environment is an isolated workspace that has:
    - its own python interpreter
    - its own installed packages
    - its own dependencies and version of each
- you can check if it is installed in the corrent env with `which`

- `conda env list`: list all conda environments
- `conda activate my_env`: activate a conda environment
- `conda deactivate`: deactivate a conda environment
- `conda create --name my_env python=3.10`: create a new conda environment that uses python version 3.10
- `conda env remove --name myenv`: delete a environment

- download quantique private package: `pip install quantique --extra-index-url https://prod_quantique:${AZURE_TOKEN}@pkgs.dev.azure.com/macroquant/_packaging/prod_quantique/pypi/simple/`
    - activate a conda environment that uses python 3.10 before running this command
    - also check if `AZURE_TOKEN` environment variable is set

## docstring

> documentation string used to describe a function, class or module

```python
def greet(name):
    """Return a friendly greeting.

    Args:
        name (str): Person's name.

    Returns:
        str: Greeting like "Hello, Ana!".
    """
    return f"Hello, {name}!"

print(greet.__doc__) # print the function's docstring
```

## automation with scripts

- PyAutoGUI: allows scripts to control mouse and keyboard to automate interaction with apps
- pywinauto: automates GUI testing for windows applications
- selenium: automates web browser interaction for testing web applications
- splinter: simplifies web application testing
- scrapy: web crawling framework for extracting data from websites
- windmill: tests web applications with automation and debugging tools
    - OBS: Windmill => Web
- pytest: testing framework
- ReportLab: creates pdf reports programmatically
- PDFMiner: extracts texts, images, and metadata from pdfs
- Borb: library for creating and manipulating pdfs
- OpenPyXL: reads and writes excel files
- PyXLL: allows you to create excel functions with python
- XlsxWriter: creates excel files

- pep8: provides style guidelines for writing clean and readable python code

