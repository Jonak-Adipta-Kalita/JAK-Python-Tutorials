---
created: 2025-11-21 15:51
tags:
  - Programming/Python
  - Study/CS
status: Done
---
# Source Notes
- *It is a High-Level, Dynamic Typed Interpreted, General-Purpose Programming Language known for its readability and simplicity. It supports multiple programming paradigms including Procedural, Object-Oriented, and Functional programming"*

- **Created By**: *Guido van Rossum - 1991*

## Programming Token
- **Keywords**: *Reserved Words that have special meaning in a particular Programming Language*
    - Ex: `if`, `class`, `const`, `let`, `import`, etc.

- **Identifiers**: *User-defined Names used to label and reference values, operations or constructs in a Program*

- **Literals**: Programming Literals

- **Operators**: Programming Operators

- **Delimiters**: *These are Symbols used to separate Tokens*
    - Ex: `,`, `;`, `()`, `[]`, `{}`, etc.

- **Comments**: *These are Non-Executable Annotations*
    - Ex:
        - `# Hello World` in Python
        - `// Hello World` in JS/TS
        - `/* Hello World */` in SQL

- **Whitespace**: *Spaces, Tabs, Newlines that are used to separate Tokens, define Indentation (especially in Python), etc.*

### Programming Literals
- *These are Programming DataTypes that has a constant value, and is directly written in the Code*

- **String Literals**: `"hello"`, `'w'`, `'o'`, `'r'`, `'l'`, `'d'`, etc.

- **Numeric Literals**:
    - **Integer Literals**: *These are Integers :)* Can be any of the Digital Number Systems
        - Ex: `124`, `546`, etc.
    - **Floating Point Literals**: *These are Real Numbers, therefore, has a Decimal Point*
        - Ex: `124.0`, `5.46`, etc.
    - **Complex Number Literals**: Self-Explanatory
        - Ex in Python: `3 + 5j`

- **Boolean Literals**: *Is a Binary Literal, can be "true" or "false"*

- **No-Value Literal**: *Used to denote the Absence of a Value*
    - `None` in Python
    - `null` & `undefined` in JS/TS

### Programming Operators
#### Arithmetic Operators
- "*Performs Mathematical Operations on Numeric Values*"

- **Addition (+)**: *Adds the Numeric Values of the 2 Inputs*
    - Ex: $\large 3+2=5$

- **Subtraction (-)**: *Subtracts the Numeric Value of the 2nd Input from the 1st Input*
    - Ex: $\large 3-2=1$

- **Multiplication (\*)**: *Multiplies the Numeric Values of the 2 Inputs*
    - Ex: $\large 3*2=6$

- **Division (/)**: *Divides the 1st Input by the 2nd Input*
    - Ex: $\large 3/2=1.5$

- **Floor Division (//)**: *Returns the Quotient of the Division between the 2 Inputs
    - It is the equivalent of "Greatest Integer Function"
    - Ex: $\large 3//2 = 1$

- **Modulo (%)**: *Returns the Remainder of the Division between the 2 Inputs*
    - Ex: $\large 3\%2 = 1$

- **Exponent (^ or **)**: *Raises the 1st Input to the power of the 2nd Input*
    - Ex: $\large 3^2 = 9$

#### Assignment Operators
- "*Used to assign or update values in a variable*"

- **Equal-To Assign (=)**: _Assigns the right-hand value to the left-hand variable_
    - Ex: $\large x = 10$

- **Add & Assign (+=)**: _Adds right-hand value to the variable and assigns result_
    - Ex: $\large x = 3;\; x \mathrel{+}\! = 2\ \Rightarrow\ x = 5$

- **Subtract & Assign (-=)**: _Subtracts right-hand value from the variable_
    - Ex: $\large x = 5;\ x \mathrel{-}\! = 2\ \Rightarrow\ x = 3$

- **Multiply & Assign (\*=)**: _Multiplies variable by right-hand value_
    - Ex: $\large x = 4;\ x \mathrel{*}\! = 3\ \Rightarrow\ x = 12$

- **Divide & Assign (/=)**: _Divides variable by right-hand value_
    - Ex: $\large x = 9;\ x \mathrel{/}\! = 2\ \Rightarrow\ x = 4.5$

- **Floor-Divide & Assign (//=)**: _Floor-divides variable by right-hand value
    - Ex: $\large x = 9;\ x \mathrel{//}\! = 2\ \Rightarrow\ x = 4$

- **Modulo & Assign (%=)**: _Replaces variable with its remainder_
    - Ex: $\large x = 10\; x \mathrel{\%}\! = 3\ \Rightarrow\ x = 1$

- **Power & Assign (**=)**: _Raises variable to the power of right-hand value_
    - Ex: $\large x = 2;\ x \mathrel{**}\! = 3\ \Rightarrow\ x = 8$

#### Comparison Operators
- "*Used to assign or update values in a variable*"

- **Equal-To Assign (=)**: _Assigns the right-hand value to the left-hand variable_
    - Ex: $\large x = 10$

- **Add & Assign (+=)**: _Adds right-hand value to the variable and assigns result_
    - Ex: $\large x = 3;\; x \mathrel{+}\! = 2\ \Rightarrow\ x = 5$

- **Subtract & Assign (-=)**: _Subtracts right-hand value from the variable_
    - Ex: $\large x = 5;\ x \mathrel{-}\! = 2\ \Rightarrow\ x = 3$

- **Multiply & Assign (\*=)**: _Multiplies variable by right-hand value_
    - Ex: $\large x = 4;\ x \mathrel{*}\! = 3\ \Rightarrow\ x = 12$

- **Divide & Assign (/=)**: _Divides variable by right-hand value_
    - Ex: $\large x = 9;\ x \mathrel{/}\! = 2\ \Rightarrow\ x = 4.5$

- **Floor-Divide & Assign (//=)**: _Floor-divides variable by right-hand value
    - Ex: $\large x = 9;\ x \mathrel{//}\! = 2\ \Rightarrow\ x = 4$

- **Modulo & Assign (%=)**: _Replaces variable with its remainder_
    - Ex: $\large x = 10\; x \mathrel{\%}\! = 3\ \Rightarrow\ x = 1$

- **Power & Assign (=)**: _Raises variable to the power of right-hand value_
    - Ex: $\large x = 2;\ x \mathrel{**}\! = 3\ \Rightarrow\ x = 8$

#### Logical Operators
- "*Combine or invert Boolean Expressions*"

- **Logical AND ($\large and$ or $\large \&\&$)**: _True if both operands are True_
    - Ex: $\large \mathrm{True}\ \text{and}\ \mathrm{False}\ \Rightarrow\ \mathrm{False}$

- **Logical OR ($\large \text{or}$ or $\large ||$)**: _True if at least one operand is True_
    - Ex: $\large \mathrm{True}\ \text{or}\ \mathrm{False}\ \Rightarrow\ \mathrm{True}$

- **Logical NOT ($\large \text{not}$ or $\large !$)**: _Inverts the Boolean value_
    - Ex: $\large \text{not True}\ \Rightarrow\ \mathrm{False}$

#### Unary Operators
- "_Operate on a Single Operand to produce a New Value_"

- **Unary Plus (+)**: _Returns the Numeric Value unchanged_
    - Ex: $\large +5\ \Rightarrow\ 5$

- **Unary Minus (-)**: _Negates the Numeric Value_
    - Ex: $\large - \,5\ \Rightarrow -\,5$

- **Increment (++)**: *Increments the Numeric Value by 1*
    - Ex: $\large 5\text{++} = 6$

- **Decrement (--)**: *Decrements the Numeric Value by 1*
    - Ex: $\large 5\text{--} = 6$

- **Logical NOT (not / !)**: _Inverts the Boolean value_ -> Logical Operators
    - Ex: $\large \text{not False}\ \Rightarrow\ \mathrm{True}$

- **Bitwise NOT (~)**: _Flips all bits of an integer_
    - Ex: $\large \sim5\ \Rightarrow\ -6$ _(two’s complement)_

#### Bitwise Operators
- "*Perform operations directly on Bits*"

- **AND (&)**: _Bitwise AND_
    - Ex: $\large 5\ \&\ 3\ =\ 1$ (0101 & 0011 -> 0001)

- **OR (|)**: _Bitwise OR_
    - Ex: $\large 5\ |\ 3\ =\ 7$ (0101 | 0011 -> 0111)

- **XOR (^)**: _Bitwise Exclusive OR_
    - Ex: $\large 5\ ^\ 3\ =\ 6$ (0101 ^ 0011 -> 0110)

- **NOT (~)**: _Bitwise Complement_
    - Ex: $\large \sim5\ =\ -6$ (flip bits)

- **Left Shift (<<)**: _Shift Bits Left_
    - Ex: $\large 3 << 1\ =\ 6$ (0011 -> 0110)

- **Right Shift (>>)**: _Shift Bits Right_
    - Ex: $\large 8 >> 1\ =\ 4$ (1000 -> 0100)

#### Python Operators
- These are *additional special* Programming Operators for *Python*

- **Membership Operators**: Checks whether something is inside a collection
    - `{python}in`
    - `{python}not in`

- **Identity Operators**: Compare Object Identity (not Equality)
    - `{python}is`
    - `{python}not is`

- **Ternary Operator**: `{python}x if <condition> else y`

- **Slicing Operator**: `{python}object[start:end:stop]`

- **Walrus Operator**: For Assignment inside an Expression | `{python}:=`

## Programming DataTypes
- "*It defines the kind of value a variable can hold and what operations can be performed on it*"
- Based on Programming Literals

- These are generic DataTypes, Check each Language to learn about their DataTypes

### Basic Classification
#### Numeric Types
- **Integer Types**:
    - `int`: *Whole Numbers*
    - In Low-Level / Statically-Typed languages:
        - *Signed*: `int8`, `int16`, `int32`, `int64`
        - *Unsigned*: `uint8`, `uint16`, etc.

- **Floating-Point Types**:
    - `float`, `double`, `float32`, `float64` — for Decimal Values with varying precision

- **Complex Numbers**: Complex Number support is found natively in some Programming Languages

#### Logical Type
- **Boolean (`bool`)**:
    - *Represents the Logical Values* `true` and `false`
    - Distinct type in most modern languages

    - *May behave like Numeric Types in some Programming Languages*

    - -> Boolean Algebra

#### Character and String Types
- **Character (`char`)**:
    - *A single Unicode/ASCII Code character*
    - Ex: `'A'`, `'π'`, etc.

- **String (`str`, `string`)**:
    - *Sequence of Characters*
    - Ex: `"Hello"`, `"World"`, etc.

#### No-Value Types
- *Represents the Absence of Value*
- Ex: `null`, `None`, `nil`, `undefined`, `NaN`
- Behaves differently based on the Programming Language

#### Composite / Compound Types
- Made up of *Multiple Values or Elements*
- Examples are for Python

- **Array**: *Ordered Collection of Items*
    - Ex: `[45, 65]`, etc.
- **Tuple**: *Ordered, Immutable Collection of Items*
    - Ex: `(45, 65)`, etc.
- **Set**: *Unordered Collection with Unique Items* | Derived from Set
    - Ex: `{45, 65}`, etc.
- **Object** / **Map**: *Key-Value Pairs*
    - Ex: `{1: "hello", 2: "world"}`, etc.

### Mutability Classification
- *It refers to whether a DataType's Internal-State can be changed after initialization*

- **Immutable DataType**: *Can't alter its value after Initialization*
- **Mutable DataType**: *Can alter its value after Initialization*

## Python DataTypes
- Based on "Programming DataTypes" but for Python

### Numeric Types
- **Integer**: *signed* **`int`** with Arbitrary-Precision

- **Floating**: *64-bit* Double-Precision **`float`**

- **Complex Number Type**:
    - Native support is present in the Language
    - `j` is used to Denote iota

    - Ex: `3 + 4j`

    - **\* Helpers**: `{python}i.real` & `{python}i.imag`

- All of these are *Immutable*

### Logical Type
- **Boolean (`bool`)**:
    - *Immutable* Binary Value of `True` or `False`
    - It is a Subclass of `int` and so, $\large \text{False} \in {0}$ and $\large \text{True} \in \left( 0, \;\infty \right]$

### String Type
- **String (`str`)**:
    - *Immutable* sequence of Unicode Characters
    - -> Python Strings

### Composite / Compound Types
- **Array (`list`)**:
    - Ordered and *Mutable* sequence with Homogenous/Heterogeneous Elements
    - Ex: `[45, 65]`, etc.
    - -> Python Lists

- **Tuple (`tuple`)**:
    - Ordered and *Immutable* sequence
    - Ex: `(45, 65)`, etc.
    - -> Python Tuples

- **Set (`set`)**:
    - *Mutable* Unordered Collection of Unique Elements
    - Ex: `{45, 65}`, etc.

- **Frozen Set (`frozenset`)**:
    - *Immutable* version of `set`

- **Dictionary (`dict`)**:
    - *Mutable* Key-Value pairs, where the keys must be hashable
    - Ex: `{1: "hello", 2: "world"}`, etc.
    - -> Python Dictionaries

### No-Value Type
- **NoneType**:
    - Only value: `None`
    - Used to represent "no value", uninitialized state, or end of function that returns nothing

- **NotImplemented**:
    - Special return value for unsupported operations

- **Ellipsis (`...`)**:
    - Used in slicing or placeholder logic

## Programming Typing
- **Dynamic Typing**:
    - Types are checked *during program Runtime*
    - Variable can *hold different types at different moments*
    - Faster to write, more flexible but prone to errors

    - Great for scripting, quick prototyping and expressive code

- **Static Typing**:
    - Types are checked *before the program Compile Time*
    - Every variable has a fixed type that *doesn't change during execution*
    - Errors are caught early, making large codebases safer
    - Usually requires type declarations or clear interference

## Python Syntax
- This is the Basic Structure of a Python Program

- Use *Indentation* :D

- **Comments**: Use `# Single-Line` or `""" Multi-Line """`

- **Syntax Constructs**:
    - **Expressions**: Produces a Value
        - Ex: `{python}x = 2 + 3` or `{python}return x`

    - **Statements**: Complete Instruction; The Program reads it, nods and moves on
        - Ex: `{python}2 + 3`

    - **Block**: Group of *Statements* together

```python
# Main Program

def hello_world():
    print("meow")

A = 10
B = A + 20
C = A + B

if C >= 100:
    print("Value is more than 100")
else:
    print("Value is less than 100")

hello_word()
```

### Python Variable Assignment
- **Syntax**: *"`Variable X `" + {{Assignment Operators}} + "` Value`"*
- Therefore, X points to the Value, based on the operator used

- Example:
```python
name = "Suzuka Nakamoto"
age = 27.4127
vocalist = True
```

- **Multiple Assignment**:
    - 1 Value to multiple Variables: `a = b = c = 10`
    - Multiple Value to Multiple Variables: `x, y, z = 10, 20, 30`
    - Swapping Variables: `m, n = n, m`

- **\* Reassignment**:
    - If a Variable is reassigned to a new value, a *new memory address is used*
    - **\*** Not in some cases

- Programming Typing: Python uses *Dynamic Typing* with Python Type Hint

#### Python Variable Internals
- As Python is an Object Oriented Language, everything in it is an Object

- Every Python Object has 3 Key attributes associated with it
    - *type* of an object | built-in function `type()` is used
    - *value* of an object
    - *id* of an object | built-in function `id()` is used

### Python Simple IO
- For taking Input from Shell, use the built-in **`input()`** function
- For giving Output to Shell, use the built-in **`print()`** function

- Example
```python
name = str(input("Enter your Name: "))
print(f"こんいちわ, {name} さん")
```

### Python Type Cast
- *Explicit Type Conversion of a DataType to another*

- Use the `{python}int()`, `{python}str()`, `{python}float()`, `{python}bool()`, etc. Built-In Functions

## Python Math STD Module
| **S.No.** | **Function** | **Prototype**         | **Description**                                   | **Example**                                                                                        |
| --------- | ------------ | --------------------- | ------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| 1         | `ceil`       | `math.ceil(num)`      | "Least Integer Function\|Ceiling Function"        | `math.ceil(1.03)` → 2<br>`math.ceil(-103)` → -103                                                  |
| 2         | `sqrt`       | `math.sqrt(num)`      | Square Root Function                              | `math.sqrt(81.0)` → 9                                                                              |
| 3         | `exp`        | `math.exp(arg)`       | "Exponential Function"                            | `math.exp(2.0)` → e²                                                                               |
| 4         | `fabs`       | `math.fabs(num)`      | "Modulus Function"                                | `math.fabs(1.0)` → 1.0<br>`math.fabs(-1.0)` → 1.0                                                  |
| 5         | `floor`      | `math.floor(num)`     | "Greatest Integer Function\|Floor Function"       | `math.floor(1.03)` → 1<br>`math.floor(-103)` → -103                                                |
| 6         | `log`        | `math.log(num, base)` | "Logarithmic Function"                            | `math.log(1.0)` → 0<br>`math.log(1024, 2)` → 10                                                    |
| 7         | `log10`      | `math.log10(num)`     | "Logarithmic Function\|Log Function" with Base 10 | `math.log10(1.0)` → 0                                                                              |
| 8         | `pow`        | `math.pow(base, exp)` | Returns $\large \text{base}^{\text{exp}}$         | `math.pow(3.0, 0)` → 1<br>`math.pow(4.0, 2.0)` → 16                                                |
| 9         | `sin`        | `math.sin(arg)`       | "Sine Function"                                   | `math.sin(val)`                                                                                    |
| 10        | `cos`        | `math.cos(arg)`       | "Cosine Function"                                 | `math.cos(val)`                                                                                    |
| 11        | `tan`        | `math.tan(arg)`       | "Tangent Function"                                | `math.tan(val)`                                                                                    |
| 12        | `degrees`    | `math.degrees(x)`     | "Angle\|Radian -> Degree"                         | `math.degrees(3.14)` → 179.91                                                                      |
| 13        | `radians`    | `math.radians(x)`     | "Angle\|Degree -> Radian"                         | `math.radians(179.91)` → 3.14                                                                      |
| 14        | `fmod`       | `math.fmod(x, y)`     | Float "Modulus Function\|Modulus" with Sign of x  | `math.fmod(7.4, 3.3)` → 0.800…<br>`math.fmod(-7.4, 3)` → -1.400…<br>`math.fmod(-8.3, 6)` → -2.300… |
| 15        | `factorial`  | `math.factorial(arg)` | "Factorial Notation"                              | `math.factorial(4)` → 24<br>`math.factorial(6)` → 720                                              |
| 16        | `gcd`        | `math.gcd(x, y)`      | "LCM & HCF\|HCF"                                  | `math.gcd(6, 3)` → 3<br>`math.gcd(28, 20)` → 4                                                     |

## Control Flow Statements
- "*Statements are the instructions given to computer to perform any task. Task may be simple calculation, checking the condition or repeating action*"

- **3 Control Flow Statements are Supported in Python**:
    - 1) *Sequence*
    - 2) *Selection*
    - 3) *Iteration*

- **Types (MOC)**:
    - -> "Empty Statement"
    - -> "Simple Statement"
    - -> "Compound Statement"

### Empty Statement
- It is a simple Statement *which does Nothing*

- For Python, using `{python}pass`
    - Whenever python encounters it, it moves to the next statement in control flow

- **\* Utilized** where code is required but nothing to write

### Simple Statement
- *Any single executable statement*

- **Example** using Python:
```python
name = input("Enter your Name: ")
print(name)
```

### Compound Statement
- "*It represent group of statement executed as unit*"

- Has a *Header which begins with Keyword/Function and Ends with Colon (`:`)*
- Has a *Block indented at the same level* inside the header line that falls under it

## If Conditional
- These are "*control structures that lets a program make decisions based on a condition*"

- Use "Programming Operators" for Conditions

- **Common Structure**:
    - **if** Branch: *Runs only when the \<condition> is True*

    - **else-if / elif** Branch: *Tests additional Mutually Exclusive Conditions*

    - **else** Branch: *Runs when no Condition is met*

    - **\* Nested "if"**: Used for Hierarchical decisions | Often avoided for best practices

- **Execution Flow**:
    - Conditions are check from the *if* and the *else-if* blocks from top to bottom
    - If none is matched, then the *else* block is utilized

### If Conditional in Python
```python
if <condition1>:
    ...

elif <condition2>:
    ...
# more else-if(s)

else:
    ...
```

## Programming Loops
- These are "*control structures that repeats a block of code as long as condition or sequence allows*"

- **Core Purpose**:
    - Automate Repetition
    - Process (*Traverse*) Collections or Ranges of Values
    - Keep running until a condition is met

- **Common Types**:
    - **Count-Controlled Loops**: Repeat a known number of times, usually tied to a range, index or iterable
    - **Condition-Controlled Loops**: Repeat until a Boolean condition becomes false
    - **Post-Condition Loops**: Run the Body atleast once, then check the condition
    - **For-Each Loops**: Iterate directly over items in a collection without managing indices

- **Execution Flow**:
    - A Condition or Sequence is checked
    - If valid -> Loop body runs
    - After each iteration -> condition is rechecked or next value is fetched

- Use "Jump Statements" for Loop Control

### Python Loops
#### For Loop (**Count-Controlled Loops**)
- Iteratable Objects in Python:
    - -> "Python Strings"
    - -> "Python Lists"
    - -> "Python Tuples"
    - -> "Python Dictionaries" | *Keys are Looped*

    - -> "Python Range Function"

```python
for i in <iteratable>:
    ...
else:
    ... # Hit when Loop Terminates naturally, without `break`
```

#### While Loop (**Condition-Controlled Loops**)
```python
while <condition>:
    ...

else:
    ... # Hit when Loop Terminates naturally, without `break`
```

## Jump Statements
- **break**: Terminates the nearest Loop

- **continue**: Forces the Loop to go to the next iteration

- **return**: Exists a Function and hands a value back

## Python Strings
- Strings in Python are *stored as individual characters in contiguous locations*

- They are *Immutable* Datatypes

- **Depiction**: `{python}"<content>"` or `{python}'<content>'`

### Python String Indexing
- **Indexing of String**: `{python}"Hello"`
    - **Forward Indexing**:  `H` -> 0, `e` -> 1, `l` -> 2, `l` -> 3, `o` -> 4
    - **Backward Indexing**: `H` -> -5, `e` -> -4, `l` -> -3, `l` -> -2, `o` -> -1

    - `"Hello"[0] = "Hello"[-5]`

- String is Immutable so, *Item Index Assignment is not Supported*
    - `{python}"Hello"[0] = "P" ❌`

### Python String Traversing
- It is the Iterating through the Elements of a String

```python
for <item> in <String>:
    ...
```

### Python String Operators
- **String Concatenation**: `{python}"Power"+"ful"` = Powerful

- **String Replication**: `{python}3 * "Ha!"` = Ha!Ha!Ha!

- **Membership Operators**:
    - `{python}in`: returns *True* if a character or substring *exists* in a given string
    - `{python}not in`: returns *True* if a character or substring *doesn't exists* in a given string

- **Comparison Operators**: `{python}==, !=, >, <, >=, <=`
    - Checks character by character
        - Equal -> move to next character
        - Differ -> check
    - *Checking is done based on ASCII Code*
        - So, *Upper Case < Lower Case*

#### Determining Python Character's Ordinal or Unicode
- `{python}ord("<Unicode>") # Ordinal Position`

- `{python}chr("<Ordinal Position>") # Unicode Character`

### Python String Slice
- `{python}s[<start = 0>, <end = len(s)>, <step = 1>]`

- **Important Points**:
    - Can slice *Out of Bounds*; Never Raises `IndexError`

    - If `start` > `end`, slice is empty unless its a *-ve step*

    - `{python}s[:n] + s[n:]` gives `{python}s`; `n` can be any index, even -ve or out of bounds

    - **Reverse of String**: `{python} s[: : -1]`

### Python String Methods & Functions
#### Functions
| **Function** | **Prototype** | **What it Does**                             | **Example**                       |
| ------------ | ------------- | -------------------------------------------- | --------------------------------- |
| `len`        | `len(str)`    | Returns number of characters                 | `len("hello")` → 5                |
| `max`        | `max(str)`    | Returns character with highest Unicode value | `max("bat")` → `'t'`              |
| `min`        | `min(str)`    | Returns character with lowest Unicode value  | `min("bat")` → `'a'`              |
| `sorted`     | `sorted(str)` | Returns list of characters in sorted order   | `sorted("cab")` → `['a','b','c']` |

#### Methods

| **S.No.** | **Method**     | **Prototype**                            | **Description**                                     | **Example**                                                                                                                          |
| --------- | -------------- | ---------------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 1         | `capitalize`   | `str.capitalize()`                       | Returns a copy with the first character capitalized | `'computer'.capitalize()` → `'Computer'`                                                                                             |
| 2         | `find`         | `str.find(sub[, start[, end]])`          | Returns lowest index of `sub`; -1 if not found      | `s="johny johny yes papa"`<br>`s.find("johny")` → 0<br>`s.find("johny", 1)` → 6<br>`s.find("y",6,11)` → 10<br>`s.find("pinky")` → -1 |
| 3         | `isalnum`      | `str.isalnum()`                          | True if all characters are alphanumeric             | `'hello123'.isalnum()` → True<br>`"ravi@gmail.com".isalnum()` → False                                                                |
| 4         | `isalpha`      | `str.isalpha()`                          | True if all characters are alphabetic               | `"hello".isalpha()` → True<br>`"hello123".isalpha()` → False                                                                         |
| 5         | `isdigit`      | `str.isdigit()`                          | True if all characters are digits                   | `"123".isdigit()` → True<br>`"hello123".isdigit()` → False                                                                           |
| 6         | `islower`      | `str.islower()`                          | True if all characters are lowercase                | `"hello".islower()` → True                                                                                                           |
| 7         | `isspace`      | `str.isspace()`                          | True if string contains only whitespace             | `"   ".isspace()` → True<br>`"".isspace()` → False                                                                                   |
| 8         | `isupper`      | `str.isupper()`                          | True if all characters are uppercase                | `"HELLO".isupper()` → True                                                                                                           |
| 9         | `istitle`      | `str.istitle()`                          | True if each word is title-cased                    | `"Hello World".istitle()` → True<br>`"hello World".istitle()` → False                                                                |
| 10        | `lower`        | `str.lower()`                            | Returns lowercase copy of string                    | `"INDIA".lower()` → `'india'`                                                                                                        |
| 11        | `upper`        | `str.upper()`                            | Returns uppercase copy of string                    | `"india".upper()` → `'INDIA'`                                                                                                        |
| 12        | `title`        | `str.title()`                            | Converts string to title case                       | `"my name is jonak".title()` → `'My Name Is Jonak'`                                                                                  |
| 13        | `startswith`   | `str.startswith(prefix[, start[, end]])` | Checks if string starts with prefix                 | `"hello world".startswith("hello")` → True                                                                                           |
| 14        | `endswith`     | `str.endswith(suffix[, start[, end]])`   | Checks if string ends with suffix                   | `"hello world".endswith("world")` → True                                                                                             |
| 15        | `swapcase`     | `str.swapcase()`                         | Swaps case of each character                        | `"HeLLo".swapcase()` → `'hEllO'`                                                                                                     |
| 16        | `partition`    | `str.partition(sep)`                     | Splits into 3-tuple: before, sep, after             | `"hello-world".partition("-")` → `('hello', '-', 'world')`                                                                           |
| 17        | `count`        | `str.count(sub[, start[, end]])`         | Counts occurrences of substring                     | `"banana".count("a")` → 3                                                                                                            |
| 18        | `lstrip`       | `str.lstrip([chars])`                    | Removes leading chars; defaults to whitespace       | `" hello".lstrip()` → `'hello'`<br>`"National".lstrip("nat")` → `"ational"`                                                          |
| 19        | `rstrip`       | `str.rstrip([chars])`                    | Removes trailing chars; same rules as `lstrip`      | `"saregamapadhanisa".rstrip("ania")` → `'saregamapadha'`                                                                             |
| 20        | `replace`      | `str.replace(old, new[, count])`         | Replaces occurrences of substring                   | `"banana".replace("a","o")` → `'bonono'`                                                                                             |
| 21        | `split`        | `str.split(sep=None, maxsplit=-1)`       | Splits string into a list                           | `"a,b,c".split(",")` → `['a','b','c']`                                                                                               |
| 22        | `rsplit`       | `str.rsplit(sep=None, maxsplit=-1)`      | Splits string from the right                        | `"a,b,c".rsplit(",",1)` → `['a,b','c']`                                                                                              |
| 23        | `splitlines`   | `str.splitlines([keepends])`             | Splits string at line breaks                        | `"a\nb\nc".splitlines()` → `['a','b','c']`                                                                                           |
| 24        | `join`         | `str.join(iterable)`                     | Joins iterable elements into a string               | `",".join(['a','b','c'])` → `'a,b,c'`                                                                                                |
| 25        | `zfill`        | `str.zfill(width)`                       | Pads string with zeros on the left                  | `"42".zfill(5)` → `'00042'`                                                                                                          |
| 26        | `center`       | `str.center(width[, fillchar])`          | Centers string with optional fill character         | `"cat".center(5,"-")` → `'-cat-'`                                                                                                    |
| 27        | `ljust`        | `str.ljust(width[, fillchar])`           | Left-justifies string                               | `"cat".ljust(5,"-")` → `'cat--'`                                                                                                     |
| 28        | `rjust`        | `str.rjust(width[, fillchar])`           | Right-justifies string                              | `"cat".rjust(5,"-")` → `'--cat'`                                                                                                     |
| 29        | `removeprefix` | `str.removeprefix(prefix)`               | Removes prefix if present                           | `"Python".removeprefix("Py")` → `'thon'`                                                                                             |
| 30        | `removesuffix` | `str.removesuffix(suffix)`               | Removes suffix if present                           | `"Python".removesuffix("on")` → `'Pyth'`                                                                                             |

## Python Lists
- It stores *a sequence of values*, the elements can have any type

- They are *Mutable* Datatypes

- **Depiction**: `{python}[<el1>, <el2>, ...]`

### Creating List
```python
# Empty List
L = []
L = list()

# List Generated with Elements
L = [<el1>, <el2>, ...]
L = list(<iteratable>)

## From Input
L = list(input(">> ")) # Each Character (str) is an Element

## Making True Copy of another List
L = list(b) # Not L = b, that creates a shallow copy
```

### List Operations
#### List Indexing
- **Indexing of List**: `{python}[10, 20, 30, 40, 50]`
    - **Forward Indexing**: `10` -> 0, `20` -> 1, `30` -> 2, `40` -> 3, `50` -> 4
    - **Backward Indexing**: `10` -> -5, `20` -> -4, `30` -> -3, `40` -> -2, `50` -> -1

    - `[10, 20, 30, 40, 50][0] = [10, 20, 30, 40, 50][-5]`

- Lists are Mutable so, *Item Index Assignment is Supported*
    - `{python}[10, 20, 30, 40, 50][0] = 99 ✅`

- If Index is *Out of Bounds*, it will raise `IndexError`

#### List Traversing
- It is the Iterating through the Elements of a List

```python
for <item> in <List>:
    ...
```

#### List Operators
- **Joining List**: `{python}[1, 4, 9] + [2, "Su", 9]` = \[1, 4, 9, 2, "Su", 9]

- **List Replication**: `{python}3 * [2, "Su", 9]` = \[2, "Su", 9, 2, "Su", 9, 2, "Su", 9]

- **Membership Operators**:
    - `{python}in`: returns *True* if an element *exists* in a given list
    - `{python}not in`: returns *True* if an element *doesn't exist* in a given list

- **Comparison Operators**: `{python}==, !=, >, <, >=, <=`
    - Checked element by element
        - Equal -> move to next element
        - Differ -> comparison decided there
    - *Comparison is based on the elements themselves*
        - If elements are numbers -> normal numeric comparison
        - If elements are strings -> ASCII-based comparison
        - If elements are mixed types -> may raise `TypeError`

#### List Slice
- `{python}lst[<start = 0>, <end = len(lst)>, <step = 1>]`

- **Important Points**:
    - Slicing a list *can go Out of Bounds* without raising `IndexError`

    - If `start` > `end`, result is empty unless the step is *negative*

    - `{python}lst[:n] + lst[n:]` reconstructs `{python}lst`; `n` can be negative or even beyond the list length

    - **Reverse of List**: `{python}lst[: :-1]`

##### Using Python List Slice for Modification
- It is possible due to List being a Mutable datatype

- **Example**:
```python
L = [1, 2, 3, 4, 5, 6, 7, 8, 9]

L[0:2+1] = ["Zero", "One", "Two"]

L[8-1:9+1] = ["Eight", "Nine", "Ten"] # Notice the addition of "Ten" as the (10-1)th Index

# L = ['Zero', 'One', 'Two', 4, 5, 6, 7, 'Eight', 'Nine', 'Ten'] 
```

#### List Manipulation
```python
L.append(<item>) # Adding Element

L[<index or slice>] = <new_value> # Modifying/Updating Element(s)

del L[<index or slice>] # Deleting Element(s)
```

### List Methods & Functions
#### Functions
| **Function** | **Prototype**    | **What it Does**                       | **Example**                           |
| ------------ | ---------------- | -------------------------------------- | ------------------------------------- |
| `len`        | `len(list)`      | Number of items                        | `len([1,2,3])` → 3                    |
| `max`        | `max(list)`      | Largest element                        | `max([1,7,3])` → 7                    |
| `min`        | `min(list)`      | Smallest element                       | `min([1,7,3])` → 1                    |
| `sum`        | `sum(list)`      | Sum of numeric elements                | `sum([1,2,3])` → 6                    |
| `sorted`     | `sorted(list)`   | Returns a NEW sorted list              | `sorted([3,1,2])` → `[1,2,3]`         |
| `reversed`   | `reversed(list)` | Returns an iterator over reversed list | `list(reversed([1,2,3]))` → `[3,2,1]` |

#### Methods

| **S.No.** | **Method** | **Prototype**                        | **Description**                                     | **Example**                                    |
| --------- | ---------- | ------------------------------------ | --------------------------------------------------- | ---------------------------------------------- |
| 1         | `append`   | `list.append(element)`               | Adds element to end of list                         | `l=[1,2]`<br>`l.append(3)` → `[1,2,3]`         |
| 2         | `extend`   | `list.extend(iterable)`              | Adds all elements from iterable                     | `l=[1,2]`<br>`l.extend([3,4])` → `[1,2,3,4]`   |
| 3         | `insert`   | `list.insert(index, element)`        | Inserts element at specified index                  | `l=[1,2]`<br>`l.insert(1,99)` → `[1,99,2]`     |
| 4         | `pop`      | `list.pop([index])`                  | Removes and returns element at index; defaults last | `l=[1,2,3]`<br>`l.pop()` → 3<br>`l.pop(1)` → 2 |
| 5         | `remove`   | `list.remove(value)`                 | Removes first occurrence of value                   | `l=[1,2,2]`<br>`l.remove(2)` → `[1,2]`         |
| 6         | `clear`    | `list.clear()`                       | Removes all elements                                | `l=[1,2,3]`<br>`l.clear()` → `[]`              |
| 7         | `count`    | `list.count(value)`                  | Counts occurrences of value                         | `l=[1,2,2]`<br>`l.count(2)` → 2                |
| 8         | `reverse`  | `list.reverse()`                     | Reverses list in place                              | `l=[1,2,3]`<br>`l.reverse()` → `[3,2,1]`       |
| 9         | `sort`     | `list.sort(key=None, reverse=False)` | Sorts list in place                                 | `l=[3,1,2]`<br>`l.sort()` → `[1,2,3]`          |
| 10        | `index`    | `list.index(value[, start[, end]])`  | Returns first index of value                        | `l=[1,2,3,2]`<br>`l.index(2)` → 1              |
| 11        | `copy`     | `list.copy()`                        | Returns a shallow copy                              | `l=[1,2]`<br>`l.copy()` → `[1,2]`              |

### Lists vs Strings
- **Similarity**:
    - *Length*
    - *Indexing & Slicing*
    - *Membership Operators*
    - *Concatenation and Replication*

- **Difference**:
    - *Storage*: List might store a reference for large object elements, while String always uses a character
    - *Mutability*: Lists are Mutable and Strings are Immutable

## Python Tuples
- It stores *a sequence of values*, the elements can have any type

- They are *Immutable* Datatypes

- **Depiction**: `{python}(<el1>, <el2>, ...)`

### Creating Tuple (Packing)
```python
# Empty Tuple
T = ()
T = tuple()

# Tuple Generated with Elements
T = (<el1>, <el2>, ...)
T = tuple(<iteratable>)

## From Input
T = tuple(input(">> ")) # Each Character (str) is an Element

## Making True Copy of another Tuple
T = tuple(b) # Not T = b, that just assigns reference (immutable, so okay)
```

### Tuple Operations
#### Tuple Indexing
- **Indexing of Tuple**: `{python}(10, 20, 30, 40, 50)`
    - **Forward Indexing**: `10` -> 0, `20` -> 1, `30` -> 2, `40` -> 3, `50` -> 4
    - **Backward Indexing**: `10` -> -5, `20` -> -4, `30` -> -3, `40` -> -2, `50` -> -1

    - `(10, 20, 30, 40, 50)[0] = (10, 20, 30, 40, 50)[-5]`

- Tuples are Immutable so, *Item Index Assignment is Not Supported*
    - `{python}(10, 20, 30, 40, 50)[0] = 99 ❌`

- If Index is *Out of Bounds*, it will raise `IndexError`

#### Tuple Traversing
- It is the Iterating through the Elements of a Tuple

```python
for <item> in <Tuple>:
    ...
```

#### Tuple Operators
- **Joining Tuple**: `{python}(1, 4, 9) + (2, "Su", 9)` = `(1, 4, 9, 2, "Su", 9)`

- **Tuple Replication**: `{python}3 * (2, "Su", 9)` = `(2, "Su", 9, 2, "Su", 9, 2, "Su", 9)`

- **Membership Operators**:
    - `{python}in`: returns *True* if an element *exists* in a given tuple
    - `{python}not in`: returns *True* if an element *doesn't exist* in a given tuple

- **Comparison Operators**: `{python}==, !=, >, <, >=, <=`
    - Checked element by element
        - Equal -> move to next element
        - Differ -> comparison decided there
    - *Comparison is based on the elements themselves*
        - If elements are numbers -> normal numeric comparison
        - If elements are strings -> ASCII-based comparison
        - If elements are mixed types -> may raise `TypeError`

#### Tuple Slice
- `{python}tpl[<start = 0>, <end = len(tpl)>, <step = 1>]`

- **Important Points**:
    - Slicing a tuple *can go Out of Bounds* without raising `IndexError`

    - If `start` > `end`, result is empty unless the step is *negative*

    - `{python}tpl[:n] + tpl[n:]` reconstructs `{python}tpl`; `n` can be negative or even beyond the tuple length

    - **Reverse of Tuple**: `{python}tpl[: :-1]`

#### Tuple Unpacking
```python
<var1>, <var2>, <var3>, ... = (<el1>, <el2>, <el3>, ...)
```

### Tuple Methods & Functions
#### Functions
| **Function** | **Prototype**     | **What it Does**            | **Example**                            |
| ------------ | ----------------- | --------------------------- | -------------------------------------- |
| `len`        | `len(tuple)`      | Number of items             | `len((1,2,3))` → 3                     |
| `max`        | `max(tuple)`      | Largest element             | `max((1,7,3))` → 7                     |
| `min`        | `min(tuple)`      | Smallest element            | `min((1,7,3))` → 1                     |
| `sum`        | `sum(tuple)`      | Sum of numeric elements     | `sum((1,2,3))` → 6                     |
| `sorted`     | `sorted(tuple)`   | Returns a NEW sorted list   | `sorted((3,1,2))` → `[1,2,3]`          |
| `reversed`   | `reversed(tuple)` | Iterator over reverse order | `tuple(reversed((1,2,3)))` → `(3,2,1)` |

#### Methods

| **S.No.** | **Method** | **Prototype**                        | **Description**                                                       | **Example**                                                     |
| --------- | ---------- | ------------------------------------ | --------------------------------------------------------------------- | --------------------------------------------------------------- |
| 1         | `index`    | `tuple.index(value[, start[, end]])` | Returns the lowest index of `value`; raises `ValueError` if not found | `t = (1, 2, 3, 2, 4)`<br>`t.index(2)` → 1<br>`t.index(2,2)` → 3 |
| 2         | `count`    | `tuple.count(value)`                 | Returns the number of occurrences of `value`                          | `t = (1, 2, 3, 2, 4)`<br>`t.count(2)` → 2                       |

### Tuples vs Lists
- **Similarity**:
    - *Length*
    - *Indexing & Slicing*
    - *Membership Operators*
    - *Concatenation and Replication*

- **Difference**:
    - *Mutability*: Lists are Mutable and Tuples are Immutable
        - Hence, Tuples are more efficient than Lists

## Python Dictionaries
- Its an *Unordered Collection of Key-Value Pairs*

- They are *Mutable* datatype

- **Depiction**: `{python}d = {"k1": <el1>, "k2": <el2>, ...}`

- **Characteristics**:
    - Internally, they are indexed (arranged) on the basis of Keys
    - It is not a Sequence, but a Key-Value pair collection
    - Values are Mutable but Keys are Immutable
    - Keys must be unique

### Creating Dictionary
```python
# Empty Dictionary
D = {}
D = dict()

# Dictionary Generated with Elements
D = {"key1": <val1>, "key2": <val2>, ...}
D = dict([("key1", <val1>), ("key2", <val2>), ...])
D = dict(key1=<val1>, key2=<val2>, ...)

## From Input
# Example: Taking key-value pairs separated by space
D = dict(item.split(":") for item in input(">> ").split())

## Making True Copy of another Dictionary
D = dict(b) # Not D = b, that just assigns reference
```

### Dictionary Operations
#### Dictionary Accessing
- Indexing is done with the *Keys*

```python
<dict_name>["<key_name>"]
<dict_name>.get("<key_name>") # To avoid KeyError

# Accessing Keys or Values Simultaneously

keys = list(<dict_name>.keys())
values = list(<dict_name>.values())
```

#### Dictionary Traversing
- It is the Iterating through the *Keys* of a Dictionary

```python
for <key> in <Dictionary>:
    ...
```

#### Dictionary Operations
- **Joining/Updating Dictionary**: `{python}{"a": 1, "b": 2} | {"c": 3, "b": 5}` = `{"a": 1, "b": 5, "c": 3}`

- **Membership Operators**:
    - `{python}in`: returns *True* if a key *exists* in a given dictionary
    - `{python}not in`: returns *True* if a key *doesn't exist* in a given dictionary

- **Comparison Operators**: `{python}==, !=`
    - Only equality and inequality are allowed
    - Checked *key-value pair by pair*

#### Dictionary Manipulation
```python
D = {"a": 1, "b": 2}

D["c"] = 3 # Adding a key-value pair
D["b"] = 5 # Modifying existing key's value

del D["a"] # Deleting a key-value pair

D.update({"d": 7}) # Adding/Updating multiple key-value pairs
```

### Dictionary Methods & Functions
#### Functions
| **Function** | **Prototype**            | **What it Does**                              | **Example**                                |
|--------------|---------------------------|-----------------------------------------------|---------------------------------------------|
| `len`        | `len(dict)`               | Number of key–value pairs                     | `len({'a':1,'b':2})` → 2                    |
| `sorted`     | `sorted(dict)`            | Returns sorted list of keys                   | `sorted({'b':2,'a':1})` → `['a','b']`       |
| `reversed`   | `reversed(dict)`          | Reversed iteration over keys                  | `list(reversed({'a':1,'b':2}))` → `['b','a']` |

#### Methods

| **S.No.** | **Method**   | **Prototype**                     | **Description**                                                         | **Example**                                                     |
| --------- | ------------ | --------------------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------- |
| 1         | `clear`      | `dict.clear()`                    | Removes all items from the dictionary                                   | `d = {'a':1, 'b':2}`<br>`d.clear()` → `{}`                      |
| 2         | `get`        | `dict.get(key[, default])`        | Returns value for `key`; `default` if key not found                     | `d = {'a':1}`<br>`d.get('a')` → 1<br>`d.get('b', 0)` → 0        |
| 3         | `items`      | `dict.items()`                    | Returns a view of (key, value) pairs                                    | `d = {'a':1, 'b':2}`<br>`list(d.items())` → `[('a',1),('b',2)]` |
| 4         | `keys`       | `dict.keys()`                     | Returns a view of dictionary keys                                       | `d = {'a':1, 'b':2}`<br>`list(d.keys())` → `['a','b']`          |
| 5         | `values`     | `dict.values()`                   | Returns a view of dictionary values                                     | `d = {'a':1, 'b':2}`<br>`list(d.values())` → `[1,2]`            |
| 6         | `update`     | `dict.update([other])`            | Updates dictionary with items from `other` dict or iterable             | `d = {'a':1}`<br>`d.update({'b':2})` → `{'a':1,'b':2}`          |
| 7         | `pop`        | `dict.pop(key[, default])`        | Removes specified key and returns its value; `default` if key not found | `d = {'a':1,'b':2}`<br>`d.pop('a')` → 1<br>`d.pop('c',0)` → 0   |
| 8         | `popitem`    | `dict.popitem()`                  | Removes and returns last inserted (key, value) pair                     | `d={'a':1,'b':2}`<br>`d.popitem()` → `('b',2)`                  |
| 9         | `setdefault` | `dict.setdefault(key[, default])` | Returns value if key exists; else inserts key with default              | `d={'a':1}`<br>`d.setdefault('b',2)` → 2                        |
| 10        | `fromkeys`   | `dict.fromkeys(seq[, value])`     | Creates a new dict with keys from `seq` and values set to `value`       | `dict.fromkeys(['a','b'],0)` → `{'a':0,'b':0}`                  |

---
# Permanent Notes
- -> [[Python Language]]
- -> [[Programming Tokens]]
- -> [[Programming Literals]]
- -> [[Programming Operators]]
- -> [[Arithmetic Operators]]
- -> [[Assignment Operators]]
- -> [[Comparison Operators]]
- -> [[Logical Operators]]
- -> [[Unary Operators]]
- -> [[Bitwise Operators]]
- -> [[Python Operators]]
- -> [[Programming DataTypes]]
- -> [[Python DataTypes]]
- -> [[Python Syntax]]
- -> [[Python Variable Assignment]]
- -> [[Python Variable Internals]]
- -> [[Python Simple IO]]
- -> [[Python Type Cast]]
- -> [[Programming Typing]]
- -> [[Python Math STD Module]]
- -> [[Control Flow Statements]]
- -> [[Empty Statement]]
- -> [[Simple Statement]]
- -> [[Compound Statement]]
- -> [[If Conditional]]
- -> [[If Conditional in Python]]
- -> [[Programming Loops]]
- -> [[Python Loops]]
- -> [[Jump Statements]]
- -> [[Python Strings]]
- -> [[Python String Operations]]
- -> [[Python String Indexing]]
- -> [[Python String Traversing]]
- -> [[Python String Operators]]
- -> [[Determining Python Character's Ordinal or Unicode]]
- -> [[Python String Slice]]
- -> [[Python String Methods & Functions]]
- -> [[Python Lists]]
- -> [[Creating Python List]]
- -> [[Python List Indexing]]
- -> [[Python List Operations]]
- -> [[Python List Traversing]]
- -> [[Python List Operators]]
- -> [[Python List Slice]]
- -> [[Using Python List Slice for Modification]]
- -> [[Python List Manipulation]]
- -> [[Python List Methods & Functions]]
- -> [[Python Lists vs Strings]]
- -> [[Python Tuples]]
- -> [[Creating Python Tuple]]
- -> [[Python Tuple Operations]]
- -> [[Python Tuple Indexing]]
- -> [[Python Tuple Traversing]]
- -> [[Python Tuple Operators]]
- -> [[Python Tuple Slice]]
- -> [[Python Tuple Unpacking]]
- -> [[Python Tuple Methods & Functions]]
- -> [[Python Tuples vs Lists]]
- -> [[Python Dictionaries]]
- -> [[Creating Python Dictionary]]
- -> [[Python Dictionary Operations]]
- -> [[Python Dictionary Accessing]]
- -> [[Python Dictionary Traversing]]
- -> [[Python Dictionary Operators]]
- -> [[Python Dictionary Manipulation]]
- -> [[Python Dictionary Methods & Functions]]