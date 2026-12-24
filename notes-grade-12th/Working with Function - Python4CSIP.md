---
created: 2025-11-01 23:43
tags:
  - Study/CS
  - Programming/Python
status: Done
---
# Source Notes
- These are Functions in *Python*

- "*A Function is a Subprogram that acts on Data and often returns a Value*"

- **Use Cases and Usefulness**:
    - *To break down a Program into smaller Chunks*
    - *Reusing the same Code in different parts* - By Invoking multiple times
    - *Reduces File Size* - By reusing the same Code in multiple places

- **Syntax**:
```python
# Defining Function
def name_of_function(var1, var2, ...) -> ...: # "Parameters" & "Typing" is Optional
    # Body of Function (Not-Optional, can use "pass")
    ...
    return ... # "Returning" is Optional

# Calling Function (Invoking)
name_of_function(...) # "Arguments" are Optional
```

- **Types**:
    - *Built-in* -> The Language came with these Functions
    - *User-defined* -> The Programmer created these in their Program
    - *Module-defied* -> These came with the Imported Package

- **Flow of Execution (Execution Frame)**: *Invoking* -> *Definition* -> *Body* -> *Return*

- Function Composition is possible! -> `int(float("52.5") * 2)`

## Parameters & Arguments of Python Function
- **Parameters**: *Values which are Retrieved in the function's Definition*
- **Arguments**: *Values which are Passed in the function Call*

- **\*** *Multiple* Arguments can be passed *together*; Keep in mind:
    - [[#Positional/Required Arguments]] must be present in the beginning
    - Followed by, [[#Keyword (Named) Arguments]]
    - And then lastly, [[#Default Parameters]]; which are also Optional

### Types of Parameters & Arguments
#### Positional/Required Arguments
- These are passed Arguments that *must match the Function's Parameter Order and Count*

```python
def user(name, roll):
    ...

user("Jonak", 12107)
```

#### Default Parameters
- These are Parameters that *take a Preset Value if no Value is provided in Invocation*
- **\*** Specified after the [[#Positional/Required Arguments]] in both Definition and Invocation

```python
def user(name, roll, age=17): # "age" is a Default-Argument
    ...

user("Jonak", 12107) # "age" is not passed, it is Optional
```

#### Keyword (Named) Arguments
- Arguments can be passed by *Explicitly naming the Parameters, ignoring Order*

```python
def user(name, roll):
    ...

user(roll=12107, name="Jonak")
```

## Returning Values from Python Function
- **\*** Returning a Value is *Optional* in Python

- **Void Function**: No Value is Returned, or an Empty-Return

- **Non-Void Function**: Value is Returned

- **\*** Return Statement *ends a Function Execution at that instant*, be cautious!

- **\*** *Multiple Values can be Returned* in Python (some don't) | Syntax: `return val1, val2, ...`

### Example & Summary
```python
def user():
    return "Jonak", 12107

name, roll = user()
```

## Python Variable Scope
- "*Scope refers to the Region of a Program Execution where, a* **Namespace** *is recognized and can be accessed*"

- **Name Resolution**: *L->E->G->B* :D | Check in [[#Types of Scope]]

- **Namespace**: *Its a Mapping of Names that points to Objects in the Scope*

### Types of Scope
- **Local (L) Scope**: *Variables defined inside a Function*
    - Only Accessible within it
    - **Variable Lifetime**: The *Run Time* of the Function

    - *Changing Global Variable from Local Scope*: Use the `global` keyword in Function | Avoid it tho

- **Enclosing (E) Scope**: *Variables defined in outer Function*
    - Accessible in the Nested Functions

- **Global (G) Scope**: *Variables defined at the Top Level of the Program*
    - Accessible anywhere in the Program
    - **\*** Top-Level Statements are put into $\large \ce{\_\_{main}\_\_}$, and its name is stored into $\large \ce{\_\_{name}\_\_}$
    - **Variable Lifetime**: *Entire Program Run Time*

- **Built-in (B) Scope**: *The Language comes with these defined*

### Example & Summary
```python
# Global Scope
name = "Jonak"

def metadata():
    # Local & Enclosing Scope
    roll = 12107

    def sub_metadata():
        # Local Scope
        ...

def change_name(new_name):
    global name # Using "global"
    name = new_name

change_name("...") # -> name = "..."
```

## Mutable Argument behavior in Python Function
- **Immutable**: Changes are *never Reflected* in the Caller Scope

- **Mutable**:
    - Changes *are Reflected* if the Object is *Modified directly*
    - Changes *aren't Reflected* if the Parameter is reassigned to a new Object

### Example & Summary
#### Immutable
```python
def func(num_):
    num_ = 3

num = 1
func(num)
print(num) # 1 | Not 3
```

#### Mutable - Modify
```python
def func(lst):
    lst.append(10)

my_list = [1, 3]
func(my_list)
print(my_list) # [1, 3, 10]
```

#### Mutable - Reassign
```python
def func(lst):
    new_list = [5, 3]
    lst = new_list

    lst.append(10)

    print(lst) # [5, 3, 10]

my_list = [1, 3]
func(my_list)
print(my_list) # [1, 3]
```

## Built-In Functions
### Python Print Function
- Prints Output to the Console using the **`print()`** Function
- Converts all arguments to Strings (if needed) before printing

- **Forms**:
    - `{python}print(object)` -> prints the object with a newline
    - `{python}print(obj1, obj2, ...)` -> prints multiple values separated by a space
    - `{python}print(*objects, sep=' ', end='\n')`
    - `{python}print(value, file=sys.stdout)` -> redirects output to a file/stream

- **Important Parameters**:
    - `{python}sep` -> Separator between multiple values
        - Default: `{python}" "`
    - `{python}end` -> What to append after printing
        - Default: `{python}"\n"`
        - Example: `{python}end=""` -> no newline
    - `{python}file` -> "Python Standard Streams|Output Strem"

- **Examples**:
    - `{python}print("Hello")` -> `Hello`
    - `{python}print("A", "B", "C", sep="-")` -> `A-B-C`
    - `{python}print("Loading", end="...")` -> `Loading...`

### Python Input Function
- Takes User Input using the **`input()`** Function
- Always Returns a String, regardless of what the user types

- **Forms**:
    - `{python}input()` -> waits for user input with no prompt
    - `{python}input(prompt)` -> displays a prompt before input

- **Key Points**:
    - Always returns `{python}str`
    - Needs explicit conversion:
        - `{python}int(input())`
        - `{python}float(input())`
    - Input is read until the user presses Enter
    - Leading/trailing spaces remain unless explicitly stripped:
        - `{python}input().strip()`

- **Examples**:
    - `{python}name = input("Enter your name: ")`
    - `{python}age = int(input("Age: "))` -> converts user input to integer
    - `{python}x = float(input("Enter decimal: "))`

### Python Range Function
- Generates an Integer Sequence in the form of a **Range Object**
- Range Object is Lazy and more Efficient than Lists

- **Forms**:
    - `{python}range(stop)` -> 0 to $\large \text{stop} - 1$
    - `{python}range(start, stop)` -> $\large \text{start}$ to $\large \text{stop} - 1$
    - `{python}range(start, stop, step)` -> $\large \text{start}$ to $\large \text{stop} - 1$ and $\large \text{step}$ controls jump size

- **Default Values**:
    - `{python}start = 0`
    - `{python}step = 1`

- **Important Points**:
    - `{python}step` can be -ve -> supports descending ranges
    - `{python}step = 0` -> Raises **ValueError**

    - Range excludes the `{python}stop` value ("Interval Notation Types#Semi-Open/Close Interval|half-open interval")

    - `{python}list(range(n))` -> `{python}[0, ... n - 1]`

    - Scales well & Membership is fast

---
# Permanent Notes
- -> [[Python Function]]
- -> [[Parameters & Arguments of Python Function]]
- -> [[Returning Values from Python Function]]
- -> [[Python Variable Scope]]
- -> [[Mutable Argument behavior in Python Function]]
- -> [[Python Print Function]]
- -> [[Python Input Function]]
- -> [[Python Range Function]]