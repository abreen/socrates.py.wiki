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

Tests can be designed for modules, variables, functions, and methods of classes. If a test is designed for a function, for example, it is listed in the function dictionary's `tests` list and that function is known as the test's *target*.

Some tests, like the `review` test, can be simply described for any kind of target, and therefore don't have special key-value pairs that are specific to any target. It is shown first. The test types that need special instructions based on their target type are listed last.

Here is a list of all supported test types for Python files:

Type           | Description
---------------|-------------------------------------------------
`review`       | Shows the source code of a module, function, or method to the grader and waits for any deductions to be taken manually.
`eval`         | Allows the criteria file author to have `socrates` run a module or evaluate a variable, function, or method of an object with specific parameters, having `socrates` can check the output, return value, or other properties for a specified value.

### `review` tests

These key-value pairs work for any kind of target. If the test's target is a module, the `review` test prints the entire module to the standard out. If the target is a function or method, the `review` test prints just the function or method definition. If the target is a variable, only the line on which the variable is defined is shown.

Key name          | Type                                 | Description
------------------|--------------------------------------|----------------------------------------------
`type`            | string                               | Set to `review`.
`description`     | string                               | A description shown to the grader before giving them a list of deductions. This description is also written to the grade file if a deduction is taken.
`deduction`       | integer **or** [[choice pair|Choice pairs]] | If set to an integer, the grader is asked whether the test should pass or fail, and if the grader fails the test, the integer's value is used as the deduction. If a choice dictionary is used, it determines whichever deductions, if any, are used. See [[Choice pairs]].

#### Example

Here's an example of a `review` test for a function (although this would work for any target type):

    type: review
    description: "function must have a docstring"
    deduction: 2

`socrates` will first print the definition of the function to the screen. It will then show the description to the grader, and ask whether the deduction should apply.

### `eval` tests

`eval` tests can be written for a module, variable, function, or method. The supported key-value pairs and behavior of the tests vary based on the type of their target. However, some of the key-value pairs and their behaviors are shared across different target types.

Here are the key-value pairs that work the same across all target types:

Key name          | Type                                 | Description
------------------|--------------------------------------|----------------------------------------------
`type`            | string                               | Set to `eval`.
`description`     | string                               | A description shown to the grader before giving them a list of deductions and written to the grade file if a deduction is taken.
`deduction`       | integer                              | If `socrates` determines that the test fails, it deducts this point value.
`prompt`          | Boolean                              | Causes `socrates` to ask the grader for confirmation before failing a test automatically.

Below are the supported key-value pairs for each test target type.

#### `eval` tests of modules

`socrates` imports a Python module in order to inspect its contents, but it can also re-import and effectively re-run the module and inspect its output. It can also run the module while simulating input typed at the keyboard, in case the module contains module-level code that uses `input()`.

Key name          | Type    | Description
------------------|---------|-------------------------------------------------------------------------
`input`           | string  | This input is sent to the standard in as if it were typed at the keyboard after the module runs. Standard C-style escape sequences (e.g., `"\n"`) can be used for newlines and tabs, but *be sure to use a double-quoted string*. See section 4.1.6 of [the YAML specification](http://yaml.org/spec/current.html).
`output`          | string **or** [[match pair|Match pairs]]  | When the module is finished, all output it sent to the standard out is matched to this string. If the strings do not match, a deduction is taken. See the note for `input` above about escape sequences. Using a [[match pair|Match pairs]] also works here.

#### `eval` tests of variables

`eval` tests for variables are special; in addition to the above, they only support one more key-value pair.

Key name          | Type    | Description
------------------|---------|-------------------------------------------------------------------------
`value`           | *any*   | The test fails if the actual value of the variable differs from this. Note that, in addition to the standard Python built-in types, values of object types can also be specified; see [[Object definitions]].

#### `eval` tests of functions

`eval` tests of functions support both `input` and `output`, just as when testing modules, and also support `arguments` and `value`, for specifying the values of the arguments with which to invoke the function, and the expected return value.

A function will fail an `eval` test if either its output does not match the expected output in `output`, or its return value does not match the expected value in `value`, or both.

Key name          | Type       | Description
------------------|------------|------------------------------------------------------------------------
`arguments`       | dictionary | A dictionary mapping the names of the formal parameters to actual values `socrates` will use when calling the function. For the values, any YAML type will work, in addition to [[object definitions|Object definitions]].
`input`           | string  | This input is sent to the standard in as if it were typed at the keyboard after the function is called. See the `input` key for module tests above.
`output`          | string **or** [[match pair|Match pairs]]  | When the function returns, all output it sent to the standard out is matched. See the `output` key for module tests above. If the function's actual output doesn't match this output, the test is failed.
`value`           | *any*      | The expected return value. If the function doesn't return this value, the test is failed. [[Object definitions]] can be used in addition to the usual YAML types.

#### `eval` tests of methods

As with functions, `arguments`, `input`, `output`, and `value` are supported, and they work just as functions do. With methods, however, a called object must be specified. This is done by including the "pre-state" of the object in the `before` key. If `after` is also given, mutations to the called object can be tested.

A method will fail an `eval` test if any of the following hold: its output does not match the expected output in `output`, its return value does not match the expected value in `value`, or for any attribute given in the object definition for `after`, the state of the object after the method call does not match the expected state.

Key name          | Type       | Description
------------------|------------|------------------------------------------------------------------------
`arguments`       | dictionary | A dictionary mapping the names of the formal parameters to actual values `socrates` will use when calling the function. See the `arguments` key for function tests above.
`input`           | string  | This input is sent to the standard in as if it were typed at the keyboard after the method is called. See the `input` key for function tests above.
`output`          | string **or** [[match pair|Match pairs]]  | When the method returns, all output it sent to the standard out is matched. See the `output` key for function tests above. If the method's actual output doesn't match this output, the test is failed.
`value`           | *any*      | The expected return value. See the `value` key for function tests above. If the method doesn't return this value, the test is failed.
`before`          | [[object definition|Object definitions]] | The called object before the method is called.
`after`           | [[object definition|Object definitions]] | The called object after the method is called. `socrates` checks only the attributes specified here. If any attribute doesn't match, the test is failed.

It is worth noting that the `after` object does not need to contain all the usual attributes of the object. In fact, you should only specify the attributes that you care to check. If the object's state after the method call is irrelevant, `after` can be omitted.