A Python file's type is `python`. This type of file dictionary also accepts many other key-value pairs, which are enumerated below.

## Possible key-value pairs

Key name          | Type              | Description
------------------|-------------------|-------------------------------------------------
`type`            | string            | Set to `python`.
`path`            | string            | The name of the `.py` file, including the `.py` extension. As with all other types of file dictionaries, **it is required**.
`point_value`     | integer           | The total value of the file. If the file is missing, `socrates` deducts this point value and moves on to the next file.
`error_deduction` | integer           | Deducted from a student's score when there was a fatal error importing the Python file. Any `ImportError` causes this deduction to be taken, notably `SyntaxError`. This is because Python will not load *any* part of the file as a result of a `SyntaxError`.
`tests`           | list of tests     | All tests of the entire Python file. See *Test dictionaries*.
`variables`       | list of variables | Variables in the file that should be present. See *Variable dictionaries*.
`functions`       | list of functions | Functions in the file that should be present. See *Function dictionaries*.
`classes`         | list of classes   | Classes in the file that should be present. See *Class dictionaries*.

### Example

Note that the keys given the empty list could have also been omitted entirely.

    type: python
    path: factoring.py
    point_value: 50
    error_deduction: 45
    tests: []                       # module-level test dictionaries go in here
    variables: []
    functions: []
    classes: []

## Variable dictionaries

*Variable dictionaries* specify a variable that should be defined in a Python module.

Here are the possible key-value pairs for a Python variable dictionary:

Key name          | Type              | Description
------------------|-------------------|-------------------------------------------------
`variable_name`   | string            | The name of the variable as it appears in the code.
`point_value`     | integer           | Deducted if the variable is missing.
`tests`           | list of tests     | Tests designed for this variable. See *Test dictionaries*.

### Example

Note that the `tests` key is given the empty list. This key could alternatively be omitted.

    variable_name: num_factors
    point_value: 3
    tests: []                       # test dictionaries go in here

## Function dictionaries

*Function dictionaries* specify an entire Python function, including its name, parameters and point value. `socrates` inspects a Python module after it's been imported to find the functions that were loaded. If `socrates` can't find a function, it deducts the entire point value of that function, and moves on to the next function, class, or file.

Here are the possible key-value pairs for a Python function dictionary:

Key name          | Type              | Description
------------------|-------------------|-------------------------------------------------
`function_name`   | string            | The name of the function as it appears in the code.
`point_value`     | integer           | Deducted if the function is missing.
`parameters`      | list of strings   | The names of the formal parameters. If tests of the function try to evaluate the function, it is done positionally, so the student is allowed to use different names. However, these names are used in the criteria file wherever values for them are needed.
`tests`           | list of tests     | Tests designed for this function. See *Test dictionaries*.

### Example

Note that the `tests` key is given the empty list. This key could alternatively be omitted.

    function_name: gcd
    point_value: 5
    parameters: ["a", "b"]
    tests: []                       # test dictionaries go in here

## Class dictionaries

*Class dictionaries* specify a Python class, including its name, methods, and point value. `socrates` inspects a Python module after it's been imported to find the classes that were loaded. If `socrates` can't find a class, it deducts the point value of that class, and moves on to the next function, class, or file.

Here are the possible key-value pairs for a Python class dictionary:

Key name          | Type              | Description
------------------|-------------------|-------------------------------------------------
`class_name`      | string            | The name of the class as it appears in the code.
`point_value`     | integer           | Deducted if the class is missing.
`methods`         | list of methods   | All methods that need to be tested. See *Method dictionaries*.

### Method dictionaries

Specifying methods is almost exactly the same as specifying functions. Here are the possible key-value pairs in such a dictionary:

Key name          | Type              | Description
------------------|-------------------|-------------------------------------------------
`method_name`     | string            | The name of the method as it appears in the code.
`point_value`     | integer           | Deducted if the function is missing.
`parameters`      | list of strings   | The names of the formal parameters. **Do not** specify `self`. The same rule about the names of these formal parameters given in *Function dictionaries* above holds here.
`tests`           | list of tests     | Tests designed for this method. See *Test dictionaries*.

### Example

    class_name: Date
    point_value: 15
    methods:
      - method_name: get_day_of_week
        point_value: 5
        parameters: []
        tests: []                   # test dictionaries go in here
      - method_name: add_days
        point_value: 10
        parameters: ["num_days"]
        tests: []                   # test dictionaries go in here

## Test dictionaries

Tests can be designed for modules, functions, and methods of classes. If a test is designed for a function, for example, it is listed in the function dictionary's `tests` list and that function is known as the test's *target*. 

Some tests, like the `review` test, can be simply described for any kind of target, and therefore don't have special key-value pairs that are specific to any target. Those simple test types are shown first. The test types that need special instructions based on their target type are listed last.

Type           | Description
---------------|-------------------------------------------------
`review`       | Shows the source code of a module, function, or method to the grader and waits for any deductions to be taken manually.
`eval`         | Allows the criteria file author to have `socrates` run a module, function, or method of an object with specific parameters, and `socrates` can check the output, return value, or other properties for correctness.

### `review` tests

These key-value pairs work for any kind of target. If the test's target is a module, the `review` test prints the entire module to the standard out. If the target is a function or method, the `review` test prints just the function or method definition.

Key name          | Type                                 | Description
------------------|--------------------------------------|-------------------------------------------------
`type`            | string                               | Set to `review`.
`description`     | string                               | A description shown to the grader before giving them a list of deductions. This description is also written to the grade file if a deduction is taken.
`deduction`       | integer **or** a [[choice pair|Choice pairs]] | If set to an integer, the grader is asked whether the test should pass or fail, and if the grader fails the test, the integer's value is used as the deduction. If a choice dictionary is used, it determines whichever deductions, if any, are used. See [[Choice pairs]].

### `eval` tests

Coming soon!