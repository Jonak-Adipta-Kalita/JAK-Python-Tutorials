---
created: 2025-11-01 23:44
tags:
  - Study/CS
  - Programming/Python
status: Done
---
# Source Notes
- *These are used to Re-use Code :D*

- **Module**: *A Single `.py` File, with Reusable Code*
    - **Ex**: `math.py`, `os.py`, `random.py` <- "Python STDL Modules", etc.

- **Library**: *A collection of Modules, bundled together to provide a wide range of uses*

- **Package**: Python Package

- **\* Docstrings**: *Used for Documenting in Modules*

## Importing Python Modules
### Importing Entire Module
```python
import module1 # Singular-Module Import

import module1, module2, ... # Multiple-Module Import
```

- **Processing of `import ...`**:
    - The Imported Code is Interpreted and Executed
    - Defined *Re-usable Codes are now available* in the Scope of the parent Program
    - A new Namespace is setup with the *same name as the imported module*

### Importing Specific Object(s) from Module
```python
from module1 import object1 # Singular-Object Import from Module

from module1 import object1, object2, ... # Multiple-Object Import from Module

from module1 import * # All-Objects Import from Module
```

- **Processing of `from module_name import ...`**:
    - The Imported Code is Interpreted and Executed
    - Only the *Asked* Re-usable Codes are now available in the Scope of the parent Program
    - No new Namespace is created, *instead the Imported Definitions are added to the Current* Namespace

- **\*** Redefining an Imported Object, will hide it! Be cautious

## Python Standard Library
- Python offers multiple Built-in Functions (needn't import) and Modules (needs import)

### Python STDL Built-in Functions
- These are Built-in, no need to Import :D


| **S.No.** | **Function** | **Prototype**                     | **Description**                          | **Example**                                      |
| --------- | ------------ | --------------------------------- | ---------------------------------------- | ------------------------------------------------ |
| 1         | `abs`        | `abs(x)`                          | Returns absolute value                   | `abs(-7)` → 7                                    |
| 2         | `all`        | `all(iterable)`                   | True if all elements are True            | `all([1, True, 5])` → True                       |
| 3         | `any`        | `any(iterable)`                   | True if any element is True              | `any([0, 0, 3])` → True                          |
| 4         | `bin`        | `bin(x)`                          | Converts to binary string                | `bin(10)` → `'0b1010'`                           |
| 5         | `bool`       | `bool(x)`                         | Converts to Boolean                      | `bool("")` → False                               |
| 6         | `chr`        | `chr(i)`                          | Returns character for Unicode code       | `chr(65)` → `'A'`                                |
| 7         | `dir`        | `dir(obj)`                        | Returns attributes of object             | `dir([])`                                        |
| 8         | `divmod`     | `divmod(a, b)`                    | Returns (quotient, remainder)            | `divmod(17, 5)` → `(3, 2)`                       |
| 9         | `enumerate`  | `enumerate(iter, start=0)`        | Returns index–value pairs                | `list(enumerate("abc"))`                         |
| 10        | `eval`       | `eval(expr)`                      | Evaluates a string as Python expression  | `eval("3+5")` → 8                                |
| 11        | `exec`       | `exec(code)`                      | Executes Python code                     | `exec("x=5")`                                    |
| 12        | `filter`     | `filter(func, iterable)`          | Filters elements by function             | `list(filter(str.isdigit,"a1b2"))` → `['1','2']` |
| 13        | `float`      | `float(x)`                        | Converts to float                        | `float("3.14")` → 3.14                           |
| 14        | `format`     | `format(value, spec)`             | Returns formatted string                 | `format(5.5, ".1f")` → `'5.5'`                   |
| 15        | `getattr`    | `getattr(obj, name[, default])`   | Returns attribute value                  | `getattr("hi","upper")()` → `'HI'`               |
| 16        | `hasattr`    | `hasattr(obj, name)`              | Checks if attribute exists               | `hasattr([], "append")` → True                   |
| 17        | `hash`       | `hash(x)`                         | Returns hash value                       | `hash("abc")`                                    |
| 18        | `help`       | `help(obj)`                       | Shows documentation                      | `help(len)`                                      |
| 19        | `hex`        | `hex(x)`                          | Converts to hexadecimal                  | `hex(255)` → `'0xff'`                            |
| 20        | `id`         | `id(x)`                           | Returns object identity (memory address) | `id(10)`                                         |
| 21        | `input`      | `input(prompt)`                   | Gets user input                          | `input("Name: ")`                                |
| 22        | `int`        | `int(x)`                          | Converts to integer                      | `int("10")` → 10                                 |
| 23        | `isinstance` | `isinstance(obj, type)`           | Checks type                              | `isinstance(5, int)` → True                      |
| 24        | `issubclass` | `issubclass(cls, class_or_tuple)` | Checks subclass                          | `issubclass(bool, int)` → True                   |
| 25        | `iter`       | `iter(obj)`                       | Returns iterator                         | `iter([1,2,3])`                                  |
| 26        | `len`        | `len(obj)`                        | Returns length                           | `len("hello")` → 5                               |
| 27        | `list`       | `list(iterable)`                  | Converts to list                         | `list("hi")` → `['h','i']`                       |
| 28        | `map`        | `map(func, iterable)`             | Applies function to each element         | `list(map(str.upper,"hi"))` → `['H','I']`        |
| 29        | `max`        | `max(iterable)`                   | Largest element                          | `max([1,9,3])` → 9                               |
| 30        | `min`        | `min(iterable)`                   | Smallest element                         | `min([1,9,3])` → 1                               |
| 31        | `next`       | `next(iterator[, default])`       | Gets next item                           | `next(iter("hey"))` → `'h'`                      |
| 32        | `oct`        | `oct(x)`                          | Converts to octal                        | `oct(10)` → `'0o12'`                             |
| 33        | `open`       | `open(file, mode)`                | Opens file                               | `open("a.txt","r")`                              |
| 34        | `ord`        | `ord(char)`                       | Returns Unicode code                     | `ord("A")` → 65                                  |
| 35        | `pow`        | `pow(a, b[, mod])`                | Computes power                           | `pow(2,5)` → 32                                  |
| 36        | `print`      | `print(...)`                      | Prints output                            | `print("hello")`                                 |
| 37        | `range`      | `range(start, stop[, step])`      | Creates a sequence                       | `range(5)` → 0..4                                |
| 38        | `repr`       | `repr(obj)`                       | Returns official string representation   | `repr("hi")` → "'hi'"                            |
| 39        | `reversed`   | `reversed(seq)`                   | Reverses a sequence                      | `list(reversed("abc"))` → `['c','b','a']`        |
| 40        | `round`      | `round(num[, ndigits])`           | Rounds number                            | `round(3.1415, 2)` → 3.14                        |
| 41        | `set`        | `set(iterable)`                   | Creates a set                            | `set("banana")`                                  |
| 42        | `setattr`    | `setattr(obj, name, value)`       | Sets attribute                           | `setattr(x,"a",10)`                              |
| 43        | `slice`      | `slice(start, stop[, step])`      | Creates slice object                     | `slice(1,5)`                                     |
| 44        | `sorted`     | `sorted(iterable)`                | Returns sorted list                      | `sorted([3,1,2])` → `[1,2,3]`                    |
| 45        | `str`        | `str(x)`                          | Converts to string                       | `str(10)` → `'10'`                               |
| 46        | `sum`        | `sum(iterable)`                   | Sum of elements                          | `sum([1,2,3])` → 6                               |
| 47        | `tuple`      | `tuple(iterable)`                 | Creates tuple                            | `tuple("hi")` → `('h','i')`                      |
| 48        | `type`       | `type(obj)`                       | Returns type                             | `type(5)` → `<class 'int'>`                      |
| 49        | `vars`       | `vars(obj)`                       | Returns `__dict__` of object             | `vars(obj)`                                      |
| 50        | `zip`        | `zip(*iterables)`                 | Pairs elements together                  | `list(zip("abc",[1,2,3]))`                       |
| 51        | `complex`    | `complex(real, imag)`             | Creates complex number                   | `complex(3,4)` → `3+4j`                          |
| 52        | `object`     | `object()`                        | Creates base object                      | `obj = object()`                                 |
| 53        | `frozenset`  | `frozenset(iterable)`             | Immutable set                            | `frozenset([1,2,3])`                             |
| 54        | `dict`       | `dict(**kwargs)`                  | Creates dictionary                       | `dict(a=1,b=2)` → `{'a':1,'b':2}`                |
| 55        | `compile`    | `compile(source, filename, mode)` | Compiles code into Python bytecode       | `compile("3+5","","eval")`                       |
| 56        | `locals`     | `locals()`                        | Returns local namespace                  | `locals()`                                       |
| 57        | `globals`    | `globals()`                       | Returns global namespace                 | `globals()`                                      |
| 58        | `bytearray`  | `bytearray(size source)`          | Mutable bytes                            | `bytearray(5)`                                   |
| 59        | `bytes`      | `bytes(size source)`              | Immutable bytes                          | `bytes("hi","utf-7")`                            |
| 60        | `memoryview` | `memoryview(obj)`                 | View into another binary object          | `memoryview(b"abc")`                             |
| 61        | `super`      | `super()`                         | Access parent class methods              | `super().__init__()`                             |

### Python STDL Modules
- These are Built-in, need to Import :D

#### Python Math STD Module
```python
import math

math.<method_name>()
```

#### Python Random STD Module
```python
import random

random.<method_name>()
```


| **S.No.** | **Function**      | **Prototype**                                   | **Description**                              | **Example**                                 |
| --------- | ----------------- | ----------------------------------------------- | -------------------------------------------- | ------------------------------------------- |
| 1         | `random`          | `random.random()`                               | Returns float in `[0.0, 1.0)`                | `random.random()` → `0.2371...`             |
| 2         | `randint`         | `random.randint(a, b)`                          | Random integer `N` where `a ≤ N ≤ b`         | `random.randint(1, 6)`                      |
| 3         | `randrange`       | `random.randrange(start, stop[, step])`         | Picks random number from a range             | `random.randrange(0, 10, 2)`                |
| 4         | `uniform`         | `random.uniform(a, b)`                          | Float between `a` and `b`                    | `random.uniform(1, 5)`                      |
| 5         | `choice`          | `random.choice(seq)`                            | Random element from non-empty sequence       | `random.choice([1, 2, 3])`                  |
| 6         | `choices`         | `random.choices(population, weights=None, k=1)` | Weighted selection, returns list of size `k` | `random.choices(["A","B"], [0.8,0.2], k=5)` |
| 7         | `sample`          | `random.sample(population, k)`                  | `k` unique random elements                   | `random.sample(range(10), 3)`               |
| 8         | `shuffle`         | `random.shuffle(seq)`                           | Shuffles list in place                       | `random.shuffle(cards)`                     |
| 9         | `seed`            | `random.seed(a=None)`                           | Sets seed for reproducibility                | `random.seed(42)`                           |
| 10        | `getrandbits`     | `random.getrandbits(k)`                         | Integer with `k` random bits                 | `random.getrandbits(8)`                     |
| 11        | `betavariate`     | `random.betavariate(alpha, beta)`               | Beta distribution                            | Simulation work                             |
| 12        | `expovariate`     | `random.expovariate(lambd)`                     | Exponential distribution                     | Queue theory / ML                           |
| 13        | `gammavariate`    | `random.gammavariate(alpha, beta)`              | Gamma distribution                           | Workload simulation                         |
| 14        | `gauss`           | `random.gauss(mu, sigma)`                       | Gaussian distribution (float)                | ML dummy data                               |
| 15        | `normalvariate`   | `random.normalvariate(mu, sigma)`               | Gaussian distribution                        | Statistical modeling                        |
| 16        | `lognormvariate`  | `random.lognormvariate(mu, sigma)`              | Log-normal distribution                      | Finance simulations                         |
| 17        | `triangular`      | `random.triangular(low, high, mode)`            | Triangular distribution                      | Basic simulations                           |
| 18        | `vonmisesvariate` | `random.vonmisesvariate(mu, kappa)`             | Circular distribution                        | Robotics / directional data                 |
| 19        | `weibullvariate`  | `random.weibullvariate(alpha, beta)`            | Weibull distribution                         | Reliability engineering                     |

#### Python String STD Module
```python
import string

string.<method_name>()
```


| **S.No.** | **Function / Constant**      | **Prototype / Value**                         | **Description**                                    | **Example**                                      |
| --------- | ---------------------------- | -------------------------------------------- | -------------------------------------------------- | ------------------------------------------------ |
| 1         | `ascii_letters`             | `string.ascii_letters`                        | All ASCII letters (uppercase + lowercase)         | `'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ'` |
| 2         | `ascii_lowercase`           | `string.ascii_lowercase`                      | All lowercase ASCII letters                        | `'abcdefghijklmnopqrstuvwxyz'`                 |
| 3         | `ascii_uppercase`           | `string.ascii_uppercase`                      | All uppercase ASCII letters                        | `'ABCDEFGHIJKLMNOPQRSTUVWXYZ'`                 |
| 4         | `digits`                    | `string.digits`                               | All decimal digits                                 | `'0123456789'`                                  |
| 5         | `hexdigits`                 | `string.hexdigits`                            | All hexadecimal digits (0–9, a–f, A–F)           | `'0123456789abcdefABCDEF'`                      |
| 6         | `octdigits`                 | `string.octdigits`                            | All octal digits                                   | `'01234567'`                                    |
| 7         | `punctuation`               | `string.punctuation`                          | All ASCII punctuation characters                   | `'!"#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~'`          |
| 8         | `printable`                 | `string.printable`                            | All printable ASCII characters                     | `'0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ!"#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~ \t\n\r\x0b\x0c'` |
| 9         | `whitespace`                | `string.whitespace`                           | All ASCII whitespace characters                     | `' \t\n\r\x0b\x0c'`                            |
| 10        | `capwords`                  | `string.capwords(s, sep=None)`                | Capitalizes first letter of each word in string    | `string.capwords('hello world') → 'Hello World'` |

#### Python URLLIB STD Module
```python
import urllib.request, urllib.parse

request.<method_name>
parse.<method-name>
```


| **S.No.** | **Function**       | **Prototype**                                  | **Description**                                  | **Example**                                      |
| --------- | ----------------- | --------------------------------------------- | ------------------------------------------------ | ------------------------------------------------ |
| 1         | `urlopen`         | `urllib.request.urlopen(url, data=None)`      | Opens URL and returns a response object         | `urllib.request.urlopen("http://example.com")`  |
| 2         | `Request`         | `urllib.request.Request(url, data=None)`      | Creates request object for advanced usage       | `req = urllib.request.Request("http://example.com")` |
| 3         | `urlretrieve`     | `urllib.request.urlretrieve(url, filename)`  | Downloads URL content to a file                 | `urllib.request.urlretrieve("http://example.com/img.png", "img.png")` |
| 4         | `quote`           | `urllib.parse.quote(string)`                  | Percent-encodes string for URL                  | `urllib.parse.quote("a b")` → `'a%20b'`        |
| 5         | `unquote`         | `urllib.parse.unquote(string)`                | Decodes percent-encoded string                  | `urllib.parse.unquote("a%20b")` → `'a b'`      |
| 6         | `urlencode`       | `urllib.parse.urlencode(query)`               | Encodes dict or sequence into URL parameters   | `urllib.parse.urlencode({"q": "python"})` → `'q=python'` |
| 7         | `urljoin`         | `urllib.parse.urljoin(base, url)`            | Joins base URL with another URL                 | `urllib.parse.urljoin("http://a.com", "b")` → `'http://a.com/b'` |

#### Python Webbrowser STD Module
```python
import webbrowser

webbrowser.<method_name>
```


| **S.No.** | **Function**       | **Prototype**                                  | **Description**                                  | **Example**                                      |
| --------- | ----------------- | --------------------------------------------- | ------------------------------------------------ | ------------------------------------------------ |
| 1         | `open`            | `webbrowser.open(url, new=0, autoraise=True)` | Opens URL in default browser                     | `webbrowser.open("http://example.com")`         |
| 2         | `open_new`        | `webbrowser.open_new(url)`                     | Opens URL in a new browser window               | `webbrowser.open_new("http://example.com")`     |
| 3         | `open_new_tab`    | `webbrowser.open_new_tab(url)`                 | Opens URL in a new browser tab                  | `webbrowser.open_new_tab("http://example.com")` |
| 4         | `get`             | `webbrowser.get(using=None)`                   | Returns controller object for a specific browser | `chrome = webbrowser.get('chrome')`            |

## Python Package
- "*Its a Library or a Collection of Libraries with `init.py` present*"
- **Ex**: "Python STDL", `pygame`, `numpy`, `pandas`, etc.

- "*Library*" and "*Package*" are used interchangeably

### Structure of Python Package
```
package_name/              # Package Name (A Directory)
│
├── __init__.py            # Initializes the package
├── module1.py             # First module
├── module2.py             # Second module
└── subpackage/            # Nested package
    ├── __init__.py
    └── submodule1.py
```

### Creating Python Package
- **1**) Creating a new Folder with the *Name*
- **2**) Create a `__init__.py` Empty File and place it in the directory of the Package and Sub-Modules
    - This treats this folder like a Package
    - Exposes the parallel file Modules

- **3**) Create the `.py` Modules and place them in the Folder

- The Modules can be now accessed with `<package_name>.<module_name>` from the parallel directory of the package

- Drop the folder in `site-packages` or use `pip` to use it from anywhere :D

---
# Permanent Notes
- -> [[Python Modules & Libraries]]
- -> [[Importing Python Modules]]
- -> [[Python Standard Library]]
- -> [[Python STDL Built-in Functions]]
- -> [[Python STDL Modules]]
- -> [[Python Math STD Module]]
- -> [[Python Random STD Module]]
- -> [[Python String STD Module]]
- -> [[Python URLLIB STD Module]]
- -> [[Python Webbrowser STD Module]]
- -> [[Python Package]]
- -> [[Creating Python Package]]