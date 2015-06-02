A Python file's type is `python`. This type of file dictionary also accepts many other key-value pairs, which are enumerated below.

## Possible key-value pairs

Key name          | Type              | Description
------------------|-------------------|-------------------------------------------------
`type`            | string            | Set to `python`.
`path`            | string            | The name of the `.py` file, including the `.py` extension. As with all other types of file dictionaries, **it is required**.
`point_value`     | integer           | The total value of the file. If the file is missing, `socrates` deducts this point value and moves on to the next file.
`error_deduction` | integer           | Deducted from a student's score when there was a fatal error importing the Python file. Any `ImportError` causes this deduction to be taken, notably `SyntaxError`. This is because Python will not load *any* part of the file as a result of a `SyntaxError`.
`tests`           | list of tests     | All tests of the entire Python file. See *Test dictionaries* below.
`functions`       | list of functions | Functions in the file that should be present. See *Function dictionaries* below.

## Function dictionaries

*Function dictionaries* specify an entire Python function, including its name, parameters and point value. `socrates` inspects a Python module after it's been imported to find the functions that were loaded. If `socrates` can't find a function, it deducts the entire point value of that function, and moves on to the next function or file.

Here are the possible key-value pairs for a Python function dictionary:

Key name          | Type              | Description
------------------|-------------------|-------------------------------------------------
`function_name`   | string            | The name of the function as it appears in the code.
`parameters`      | list of strings   | The names of the formal parameters. If tests of the function try to evaluate the function, it is done positionally, so the student is allowed to use different names. However, these names are used in the criteria file wherever values for them are needed.
`point_value`     | integer           | Deducted if the function is missing.
`tests`           | list of tests     | All the tests designed for this function. See *Test dictionaries*.