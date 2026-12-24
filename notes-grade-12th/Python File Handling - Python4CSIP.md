---
created: 2025-11-01 23:44
tags:
  - Study/CS
  - Programming/Python
status: Done
---
# Source Notes
- "*File Handling is a mechanism by which we can Read or Write data from Data Files*"

```python
file = open("<filename>", "<mode>")
... # Operation on File
file.close()

""" OR (My Preffered) """

with open("<filename>", "<mode>") as f:
    ... # Operation on File

    # Auto Close - No need to manually Close it
```

- **File Pointer**: The *Point* in the File Handle, where the *Operations are gonna take place in*
    - It advances as necessary with the Operators in use

    - `{python}<FileHandler>.tell()` -> Returns the *Position of File Pointer*
    - `{python}<FileHandler>.seek(offset, [mode])` -> Sets the *Position of File Pointer* to `offset`, based on `mode`
        - `mode`: `0` (Default) -> Beginning of File, `1` -> Current Position, `2` -> End of File

## Data Files
- **Text File**: `filename.txt`
    - *Stores information in ASCII Code or Unicode*
    - *Termination is done with `EOL`*, which in Python is `\n` or `\r` or both

- **Binary File**: `filename.dat`
    - *Stores information in the same format as in the Memory*, so no Translation is needed
    - Due to no Translation, *Binary Files are Faster and Easier for Reading than Text Files*
    - There is *No Delimiter for a New Line*
    - Can't be read directly by us

- **CSV (Comma Separated Values) File**: `filename.csv`
    - *Stores information in the form of Delimited Tabular Data*
    - The common delimiter is `,` but, others can be used
    - *Each line* is a Data Record, with Each Record consisting of one or more fields separated by the delimiter

## Access Modes
- **Read Only** (Default Mode)
    - **Text Mode**: `r`
    - **Binary Mode**: `rb`
    - **Description**: *Read only*
    - **Notes**:
        - File *must exist*, otherwise Python raises I/O errors
        - **File Pointer**: Beginning of file

- **Write Only**
    - **Text Mode**: `w`
    - **Binary Mode**: `wb`
    - **Description**: *Write only*
    - **Notes**:
        - If file does *not exist, it is created*
        - If file exists, Python *truncates existing data and overwrites the file*
        - **File Pointer**: Beginning of file (overwrites if file already exists)

- **Append**
    - **Text Mode**: `a`
    - **Binary Mode**: `ab`
    - **Description**: *Append*
    - **Notes**:
        - File is in write mode only
        - New data is *added to the end* of existing data (no overwriting)
        - If file does *not exist, it is created*
        - **File Pointer**: End of file if file exists, otherwise creates a new file

- **Read and Write**
    - **Text Mode**: `r+`
    - **Binary Mode**: `r+b` or `rb+`
    - **Description**: *Read and write*
    - **Notes**:
        - File *must exist*, otherwise error is raised
        - Both *reading and writing* can take place
        - **File Pointer**: Beginning of file

- **Write and Read**
    - **Text Mode**: `w+`
    - **Binary Mode**: `w+b` or `wb+`
    - **Description**: *Write and read*
    - **Notes**:
        - File is created if *not exists*
        - If file exists, *data will be truncated*
        - Both *read and write* allowed
        - **File Pointer**: Beginning of file (overwrites if file already exists)

- **Append and Read**
    - **Text Mode**: `a+`
    - **Binary Mode**: `a+b` or `ab+`
    - **Description**: *Write and read (append mode)*
    - **Notes**:
        - Same as append (`a`), but *reading is also allowed*
        - Previous content is *retained*
        - Both *read and write* allowed
        - **File Pointer**: End of file if file exists, otherwise creates a new file

## File Path
- **Absolute Path**: *File or Directory's Pathname from the Topmost Directory (or Drive) Structure*

- **Relative Path**: *File or Directory's Pathname from a Relative Directory*
    - *Current Directory* -> denoted as `.`
    - *Parent Directory* -> denoted as `..`
    - For *moving* in a Directory, use `\` or `/` based on OS

- **\*** Getting name of Current Working Directory: `import os; pwd = os.getcwd()`

## Reading Operations
- The following Operations can be used to *Read a File* in Python

```python
""" TEXT FILE """
with open("<filename>", "r") as f:
    f.read([n]) # Reads and Returns "n" Bytes, if "n" isn't specified, reads entire File

    f.readline([n]) # Reads a Line (max "n" bytes) as a String; Appends "\n" at EOL and Returs "" at EOF

    f.readlines() # Reads all the Lines and Returns them in a List

    for i in f: # Reads all the Lines and Iterates over them
        ...

""" Binary File """
import pickle
with open("<filename>", "rb") as f:
    data = pickle.load(f)
    ... # Perform Operations

""" CSV File """
import csv
with open("<filename>", "r") as f:
    reader = csv.reader(f, delimiter=",")
    for row in reader:
        ... # Perform Operations
```

- **\* Removing Trailing/Leading Whitespaces**:
    - `str.strip()` or `str.lstrip()` or `str.rstrip()` - Based on which side of the string to Strip from
    - **\*** `str.rstrip("\n")` to remove EOL

## Writing Operations
- The following Operations can be used to *Write to a File* in Python

```python
""" TEXT FILE """
with open("<filename>", "<write | append>") as f:
    f.write(str1) # Writes String `str1` to the File

    f.writelines([str1+"\n", str2+"\n", ...]) # Writes all the Strings in the List as New Lines to the File

""" Binary File """
import pickle
with open("<filename>", "wb") as f:
    data = ...
    pickle.dump(data, f)

""" CSV File """
import csv
with open("<filename>", "<write | append>") as f:
    writer = csv.writer(f, delimiter=",")

    writer.writerow([data1, data2, data3, ...]) # Write a Singular Row
    writer.writerows([[d11, d12, d13, ...], [d21, d22, d33, ...], ...]) # Write Multiple Rows
```

- **\* The Flush Function** (`flush()`): *Commits the Operations to the File Handle*, whenever it is called;
    - By default this happens automatically only when the File is closed

## Binary File Operations
- These are *Specific Methods* for Binary Files
- Use Reading Operations, Writing Operations and Pickle Module

### Pickle STD Module
- A Module for **Serializing** (Pickling) and **Deserializing** (Unpickling) Python Objects

- *Serialization (Pickling)* -> Object -> Byte Stream
- *Deserialization (Unpickling)* -> Byte Stream -> Object

- **\*** Built for Fast Serialization *for Python-only usage*

#### In-Memory Pickling
```python
obj = [1, 2, 3, "hello"]

# Serialize -> Bytes
pickled_obj = pickle.dumps(obj)

# Deserialize -> Object
unpickled_obj = pickle.loads(pickled_obj)
```

#### In-File Pickling
```python
import pickle

data = {"name": "Jonak", "age": 19, "languages": ["Python", "C++"]}

# Pickling (Save to File)
with open("data.pkl", "wb") as f:
    pickle.dump(data, f)

# Unpickling (Load from File)
with open("data.pkl", "rb") as f:
    loaded = pickle.load(f)

print(loaded)
```

- **\*** Use `with` Statement or Try-Catch Block for Binary Files as `pickle.load` will give `EOFError` at the end of the File while reading

#### Pickling & Unpickling Multiple Times
- *In the Order it was Dumped, It will be Loaded in the same Order*

```python
import pickle

data1 = {"name": "Jonak", "age": 19}
data2 = [1, 2, 3, 4]
data3 = ("Python", "C++", "Java")

with open("multi.pkl", "wb") as f:
    pickle.dump(data1, f)
    pickle.dump(data2, f)
    pickle.dump(data3, f)

# Reading them back
with open("multi.pkl", "rb") as f:
    obj1 = pickle.load(f)
    obj2 = pickle.load(f)
    obj3 = pickle.load(f)

print(obj1, obj2, obj3)
```

### Searching Data from Binary File
- 1) Open the File in Read Mode
- 2) Read the Contents Record by Record with Pickle
- 3) In each Record, check if it Matches
- 4) If found, Process as desired
- 5) If not found, read the next and continue till the end

#### Example & Summary
```python
import pickle

roll_to_search = int(input("Enter Roll Number to Search: "))

found = False
with open("<filename>", "rb") as f:
    try:
        while not found:
            record = pickle.load(f)
            if record["roll"] == roll_to_search:
                print("Found Record!")
                found = True
    except EOFError:
        pass

if not found:
    print("Record not Found")
```

### Updating Record in Binary File
#### Method 1
##### (Algorithm)
- 1) Open the file in Read & Write Binary mode (`rb+`) and go through each Record using Pickle
- 2) Use `pickle.tell()` to store the *current File Pointer* (before reading the record)
- 3) Read & Check the Record if it matches
- 4) If the Record doesn't match, continue iterating through and checking
- 5) If it matches
    - Use `pickle.seek()` to go back to the beginning of this Record
    - Overwrite it with the updated Record using `pickle.dump()`
    - Break the Loop

- **Issue**: The *Updated Data length must be same as before*, or the Data could get Corrupted

##### Example & Summary
```python
import pickle

roll_to_update = int(input("Enter Roll Number to Update: "))
new_marks = int(input("Enter New Marks: "))

found = False

with open("<filename>", "rb+") as f:
    try:
        while not found:
            pos = f.tell()
            data = pickle.load(f)

            if data["roll"] == roll_to_update:
                f.seek(pos)
                data["marks"] = new_marks
                pickle.dump(data, f)

                print("Updated Record!")

                found = True
                break
    except EOFError:
        pass

if not found:
    print("Record not Found")
```

#### Method 2 (Without `pickle.tell()` and `pickle.seek()`)
```python
import pickle

roll_to_update = int(input("Enter Roll Number to Update: "))
new_marks = int(input("Enter New Marks: "))

records = []
updated = False

# Step 1 & 2: Read all records
with open("<filename>", "rb") as f:
    try:
        while True:
            records.append(pickle.load(f))
    except EOFError:
        pass

# Step 3: Update matching record
for record in records:
    if record["roll"] == roll_to_update:
        record["marks"] = new_marks
        updated = True

# Step 4 & 5: Write back all records
with open("<filename>", "wb") as f:
    for record in records:
        pickle.dump(record, f)

if updated:
    print("Record Updated Successfully")
else:
    print("Record Not Found")
```

## Standard Streams
- Internally, the *Standard Streams in Python are implemented based on File Handling*

```python
import sys

sys.stdout.read() # Works like `input()`

sys.stdout.write(...) # Works like `print()`

sys.stdout.error(...) # Works like `print()` but with Errors
```

---
# Permanent Notes
- -> [[Python File Handling]]
- -> [[Data Files]]
- -> [[Python File Access Modes]]
- -> [[Python File Reading Operations]]
- -> [[Python File Writing Operations]]
- -> [[Python Standard Streams]]
- -> [[Python File Path]]
- -> [[Python Binary File Operations]]
- -> [[Python Pickle STD Module]]
- -> [[Searching Data from Binary File]]
- -> [[Updating Record in Binary File]]