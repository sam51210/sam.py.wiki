# Success-Type Endings

## End
`end()` is a function in Sam.py that _finishes_ the script. It has no values, and stops the code immediately. Its most common use is at the end of all modules.

### Format
There are is no format, simply just call `end()`.

### Actual Function
You can find it at line 53 of Sampyhub.py.
![image](https://github.com/user-attachments/assets/57d50d2b-b70a-402a-a82e-58af066b3989)

# Failure-Type Endings

## Kill
`kill(status)` is a function in Sam.py that _aborts_ the script. Its most common use is in [Search](https://github.com/sam51210/sam.py/wiki/Search-Function), when the user doesn't want to run the script.

### Format
You must provide [the most relevant status code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) to exit with. For example, when the user rejects module running, you would use `kill(499)`.

### Actual Function
You can find it at line 43 of Sampyhub.py.
![image](https://github.com/user-attachments/assets/d87fd7f3-b10e-413e-9607-59ae46f939d4)

## ImportError
`ImportError` isn't an explicit function, so there is no defined example or use case. However, you can find them at the imports section, with the first being at line 5.

### Format
```python
try:

    import MODULE                                                                   

except ImportError:                                                                 

    print("MODULE NAME MODULE DESCRIPTION")                                         

    print("MODULE NAME is not installed. Run 'pip install MODULE NAME' to continue.")
    print("MODULE NAME MODULE DESCRIPTION")
    print("Exiting in 5 seconds...")
    time.sleep(5)
    sys.exit(412)
```

### Actual Function
You can find it dotted around the script, but the first one is found on line 5.
![image](https://github.com/user-attachments/assets/70453636-7cd8-400b-9acf-b89a8a9919f3)
