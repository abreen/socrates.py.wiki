This document describes the code style that contributors to `socrates` should consult while writing code. If you see `socrates` code that doesn’t adhere to these rules, consider correcting it and submitting a merge request.

* Spaces, not tabs
* Four-space indents
* Lines must be kept less than 80 columns wide
* A single method or function should be kept less than 30 lines long (whenever possible)
* Local variables should follow `lower_case_with_underscores` style
* All "constants" at the module level should follow `CAPITAL_WITH_UNDERSCORES` style
* Functions and methods should follow `lower_case_with_underscores` style; the first word of their names should be an action word (e.g., `get_total_points()`)
* Class names should be upper camel case (e.g., `ReviewTest`)
* All functions and methods should have descriptive docstrings (see PEP 257)
  - For multi-line docstrings, be sure to give the ending `"""` its own line
* Do not put an empty line after a function or method's docstring before the code
  - However, put an empty line after a class' docstring, if present
* Avoid importing `*` from a module or package
* Use double quotes for English sentences, like warning text (e.g, `"no submission files specified"`)
* Use single quotes for dictionary keys, file extensions, and other keyword-like strings (e.g., `'deduction'` in a dict or `'plain'` as a file type)
* Each module should begin with:
  - global imports (e.g., importing `sys`), followed by a single empty line
  - any local imports (e.g., the `util` module), followed by a single empty line
  - module-level constants
  - two empty lines
* Imports in a function or method should be grouped together (no empty lines between them), with the global imports appearing before the local imports, and a single empty line between the imports and the code
* Classes in a module should be separated by two empty lines
* Methods in a class should be separated by one empty line