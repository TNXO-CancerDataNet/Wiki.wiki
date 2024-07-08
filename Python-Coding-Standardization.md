# Key Concepts

**Formatters**
- automatically reformat code to match a defined style guide
- focus on visual and structural aspects
**Linters**
- focus on logical correctness, error detection, and adherence to coding standards
- indicates potential errors and warnings
**Pylance - rich language support**
- type checking, auto completion, display definitions 
**Docstrings and autoDocstring**
- standardized code documentation compliant with [PEP 257](https://peps.python.org/pep-0257/) 
# Pylance - rich language support
- install Pylance as VSCode extension 
- type checking
- IntelliSense: 
	- live hints while typing
	- auto-completion
	- function signatures:
		``` Python
		def add(a: int, b: int) -> int:
		    return a + b
		
		# When you type:
		result = add(
		# IntelliSense will show:
		# add(a: int, b: int) -> int
		```
	- code navigation -> preview and go to class, function, variable definitions
- pylance settings can be adjusted via `settings.json`:
``` json
{ 
"python.languageServer": "Pylance", 
"python.analysis.typeCheckingMode": "basic" // You can change this to "strict" for more rigorous type checking 
}
```
- [link to docs](https://micropython-stubs.readthedocs.io/en/main/22_vscode.html)
# Formatter
**Black Formatter**
- install black as VSCode extension and package in Python environment 
- is compliant to [PEP 8 - Style Guide for Python Code](https://peps.python.org/pep-0008/):
	- coding conventions comprising the standard library in the main python distribution
- default line limit are 88 characters instead of 79 in PEP 8
- line limit doesn't apply to docstrings and other triple-quoted strings
- formatter settings can be adjusted via `settings.json`:
```json
{
    "interactiveWindow.executeWithShiftEnter": true,
    "black-formatter.args": ["--line-length", "88"],  // sets line limit
    "[python]": {
        "editor.defaultFormatter": "ms-python.black-formatter",
        "editor.formatOnSave": true
    },
    "editor.rulers": [
        88  // shows vertical orientation line  
    ]
}
```
- black formatting settings can be configured as shared developer settings for the environment when configured in `pyproject.toml` within project root dir:
```toml
[tool.black] 
line-length = 79 // Adjust this as needed
```

# Linter
**Pylint**
- install as VSCode extension and package in Python environment 
- provide warnings and error messages to identify potential errors, enforce coding standards, and detect code quality issues
![[lint-messages.png]]
- runs by default 
# Docstrings
**autoDocstring (by Nils Werner)**
- automatically generates docstring templates -> press `Ctrl+Shift+2` (Windows/Linux) or `Cmd+Shift+2` (Mac) inside function or class, or right click
- install as VSCode extension
![Auto Generate Docstrings](https://github.com/NilsJPWerner/autoDocstring/raw/HEAD/images/demo.gif)
- customize autoDocstring template for module and class 

**Types**
- **Module Docstrings**: describe purpose and provide info about usage
- **Class Docstrings**: describe purpose and provide info about methods and attributes
- **Method/Function Docstrings**: describe purpose and provide info about its parameters, return values, and exceptions it may raise
``` Python
"""
example_module.py

This module provides an example class and functions to demonstrate module-level docstring conventions.

Classes:
    ExampleClass: A class that provides example methods.

"""

class ExampleClass:
    """
    A class to demonstrate class-level docstrings.

	Methods:
		add(a, b): Returns the sum of a and b.
		subtract(a, b): Returns the difference of a and b.
	
	def add(a, b):
	    """
	    Adds two numbers.
	
	    Args:
	        a (int, float): The first number.
	        b (int, float): The second number.
	
	    Returns:
	        int, float: The sum of the two numbers.
	    """
	    return a + b
	
	def subtract(a, b):
	    """
	    Subtracts one number from another.
	
	    Args:
	        a (int, float): The number to be subtracted from.
	        b (int, float): The number to subtract.
	
	    Returns:
	        int, float: The difference of the two numbers.
	    """
	    return a - b


```

**Conventions**
[PEP 257](https://peps.python.org/pep-0257/) defines conventions for docstrings
- **Triple Quotes**: Use triple double quotes (`"""`) for docstrings.
- **Summary Line**: Begin with a short, one-line summary of the function's purpose.
- **Blank Line**: Follow the summary line with a blank line (unless the docstring is very short).
- **Detailed Description**: Provide more details about the function's behavior, parameters, return values, and exceptions.
- **Indentation**: Indent the docstring to match the indentation level of the code it describes.

**Settings**
`settings.json`
```json
{
// DOCSTRING
"autoDocstring.docstringFormat": "google",
"autoDocstring.startOnNewLine": true,
}
```
![[AutoDocstring-settings.png]]
# Documentation Generators
[tool comparison](https://medium.com/@peterkong/comparison-of-python-documentation-generators-660203ca3804)

Example API references:
- [NumPy Documentation](https://numpy.org/devdocs/reference/index.html#reference)
- [Pandas](https://pandas.pydata.org/docs/reference/index.html#api)
- [pydicom](https://pydicom.github.io/pydicom/stable/reference/index.html)
## Sphinx
- automatically generating documentation wikis from docstrings
- [quickstart](https://www.sphinx-doc.org/en/master/usage/quickstart.html)

Install Sphinx and Napoleon extension in project Environment
```bash
pip install sphinx sphinx_rtd_theme sphinxcontrib-napoleon
```

Initialize Sphinx
```bash
sphinx-quickstart
```

Configurations
- Open the `conf.py` file in the `docs` directory
- Add `sphinx.ext.napoleon` to the list of extensions
- Optionally, set the theme to `sphinx_rtd_theme` for a clean look
```Python
# conf.py

extensions = [
    'sphinx.ext.autodoc',
    'sphinx.ext.napoleon',
    'sphinx_rtd_theme',
]

html_theme = 'sphinx_rtd_theme'
```

Documentation specs
- in the `docs` directory, create a file named `index.rst` (if not already created by `sphinx-quickstart`), and include references to our modules
```rst
.. toctree::
   :maxdepth: 2
   :caption: Contents:

.. automodule:: your_module
   :members:
   :undoc-members:
```

Build documentation in html
```bash
sphinx-build -b html docs/source docs/build
```