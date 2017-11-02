# docstrings

Docstrings are the best (and should be the only way) to document your Python code. They are in fact statements (and not just comments). If you create a script file you could write:

```Python
"""
This is my awesome script generating a very useful analysis.
"""
import os

def a_function(x):
    """
    This function returns nothing.
    
    Args:
       x (int): an integer

    Returns:
       None
    """
    pass

print(__doc__)
print(a_function.__doc__)

```

What is happening here? Docstrings need to be the first statement in a file, module, class, function, or method. By calling this statement the `.__doc__` property gets populated. In fact, there is no need to Google the use of a function or class in Python, you could just call 

```
python -c 'print(abs.__doc__)'
```

from the command line. 

There are packages that can generate complete documents from docstrings (http://www.sphinx-doc.org/en/stable/). It is also possible to put code usage examples and even tests in docstrings.