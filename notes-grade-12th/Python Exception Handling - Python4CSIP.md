---
created: 2025-11-21 16:41
tags:
  - Study/CS
  - Programming/Python
status: Done
---
# Lecture Notes
```python
try:
    ... # Main Code
except ...: # Optional: Specify Exception Type | In Doubt in Exam, just leave blank
    ... # Handle Exception
else:
    ... # Runs if No-Exception Occurred
finally:
    ... # Will be executed whether Exception is present or not
```

## Python Raising & Asserting Exceptions
```python
raise <Exception> # Used to raise an Exception

assert <condition>, "<Exception Message>"
```

## Python Exceptions
- **BaseException**: The root of all exceptions  
- **Exception**: Base class for all non-system-exit exceptions

- **SyntaxError**: Raised when Python cannot parse your code because the structure is invalid
    - **IndentationError**: Raised when indentation is inconsistent or incorrect
        - **TabError**: Raised when tabs and spaces are mixed in indentation
- **NameError**: Raised when a variable or identifier is used before being defined
    - **UnboundLocalError**: Raised when a local variable is referenced before assignment inside a function
- **TypeError**: Raised when an operation or function is applied to an object of inappropriate type
- **ValueError**: Raised when the type is correct but the actual value is invalid for the operation
- **AttributeError**: Raised when an attribute reference or assignment fails because the attribute doesn’t exist
- **IndexError**: Raised when a sequence index is out of valid range
- **KeyError**: Raised when a dictionary key is not found
- **RecursionError**: Raised when maximum recursion depth is exceeded
- **AssertionError**: Raised when an assert statement condition evaluates to False

- **ZeroDivisionError**: Raised when attempting to divide by zero  
- **OverflowError**: Raised when a numerical result is too large to be represented  
- **FloatingPointError**: Raised when a floating-point operation fails

- **FileNotFoundError**: Raised when a file or directory is requested but does not exist  
- **FileExistsError**: Raised when trying to create a file or directory that already exists  
- **PermissionError**: Raised when an operation lacks the required access permissions  
- **IsADirectoryError**: Raised when a file operation is requested on a directory  
- **NotADirectoryError**: Raised when a directory operation is requested on something that is not a directory  
- **TimeoutError**: Raised when a system function times out  
- **ChildProcessError**: Raised when an operation on a child process fails  
- **ProcessLookupError**: Raised when a specified process does not exist  
- **InterruptedError**: Raised when a system call is interrupted  
- **BlockingIOError**: Raised when an operation would block on a non-blocking I/O object

- **ConnectionError**: Raised for general connection-related issues  
    - **ConnectionAbortedError**: Raised when the connection is aborted  
    - **ConnectionRefusedError**: Raised when a connection attempt is refused  
    - **ConnectionResetError**: Raised when the connection is reset  
    - **BrokenPipeError**: Raised when trying to write to a pipe or socket with no reader

- **ImportError**: Raised when an import fails  
    - **ModuleNotFoundError**: Raised when a requested module cannot be found

- **StopIteration**: Raised to signal the end of iteration  
- **StopAsyncIteration**: Raised to signal the end of async iteration

- **UnicodeDecodeError**: Raised when decoding bytes fails due to invalid data  
- **UnicodeEncodeError**: Raised when encoding a string fails  
- **UnicodeTranslateError**: Raised when translating a string fails  
- **UnicodeError**: General Unicode-related error

- **RuntimeError**: Raised for runtime issues that don’t fall under a specific category  
- **NotImplementedError**: Raised when a method or operation is declared but not implemented  
- **SystemError**: Raised when the interpreter detects an internal error  
- **ReferenceError**: Raised when accessing a weak reference’s dead object  
- **BufferError**: Raised when a buffer operation fails

- **KeyboardInterrupt**: Raised when the user interrupts execution with Ctrl+C  
- **SystemExit**: Raised by `sys.exit()` to exit the interpreter  
- **GeneratorExit**: Raised when a generator is closed

- **OSError**: General OS-related error (umbrella for many of the above)

- **BaseException**: The root of all exceptions  
- **Exception**: Base class for all non-system-exit exceptions

---
# Permanent Notes
- -> [[Python Exception Handling]]
- -> [[Python Raising & Asserting Exceptions]]
- -> [[Python Exceptions]]