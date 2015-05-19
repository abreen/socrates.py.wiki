Criteria files are plain text files in [YAML](http://www.yaml.org/) format. Although YAML supports writing multiple documents in one `.yml` file, `socrates` expects only one document and will probably raise an error if a criteria file contains more than one.

Briefly: a YAML document is simply a key-value dictionary (a.k.a., an associative array) that can contain other dictionaries nested arbitrarily. A key-value's pair can also contain a list as a value. YAML supports basic data types like strings, integers, floating-point numbers, and Boolean values. Comments can be added, and they begin with the hash (`#`) character.

Here's a simple example of a complete criteria file:

    ---
    name: ps2
    group: b
    due:
      # after this date, a 10% late penalty is taken
      0.10: "September 25, 2014 10:00 PM"
      # after this date, a 100% penalty is taken
      1.00: "September 26, 2014 10:00 PM"

    # external programs socrates can run at various points ('triggers')
    hooks:
      # socrates will run the "ps2b-cleanup.sh" shell script before exiting
      before_exit: ['ps2b-cleanup.sh']

    files:
      - path: ps2pr1.py
        type: python
        point_value: 25
        error_deduction: 20   # taken if the Python interpreter cannot import the file
        tests:
          - type: review      # prompts a human for this deduction
            description: "file should have a comment at the top"
            deduction: 1

        functions:
          - function_name: add_spaces
            # note: student parameter names are allowed to be different
            parameters: ["s"]
            point_value: 12   # taken if this function is missing
            tests:
              - type: review
                description: "add_spaces() should have a docstring"
                deduction: 1

                # example of test set (special): if 1 sub-test fails, 2 points are taken;
                # if 3 sub-tests fail, 3 points are taken; 4 points are taken for 4+ failures
              - type: set
                deductions: {1: 2, 3: 3, 4: 4}
                members:
                  - type: eval
                    arguments: {s: "hello"}
                    value: "h e l l o"
                  - type: eval
                    arguments: {s: "x"}
                    value: "x"
                  - type: eval
                    arguments: {s: "x"}
                    value: "x"
                  - type: eval
                    arguments: {s: ""}
                    value: ""

          - function_name: num_diff
            parameters: ["s1", "s2"]
            point_value: 12
            tests:
              - type: review
                description: "num_diff() should have a docstring"
                deduction: 1
              - type: eval
                # for Python eval tests, this description is optional: if omitted, socrates
                # creates a similar one
                description: "num_diff('alien', 'allen') should return 1"
                arguments: {s1: "alien", s2: "allen"}
                value: 1
              - type: eval
                arguments: {s1: "same", s2: "same"}
                value: 0


## Top-level attributes

### `name`

A string. The name of the assignment. This value is used by `socrates` when it writes a grade file.

### `due`

A dictionary mapping late-penalty multipliers to dates. `socrates` compares the modification date of the files in a student's submission to this date and takes late penalties if applicable. This date & time string should be of the following form:

    %B %d, %Y %I:%M %p

Or, as an example:

    November 7, 2014 10:10 PM

A "grace period" interval can also be enabled which will extend all due dates by a specified interval.

### `group`

A string. The grading group for this particular criteria. `socrates` supports writing several criteria files, each for different problems from the same assignment. This allows the grader or graders in a given group to grade only a subset of the problems in an assignment.

By convention, lowercase letters have been chosen (e.g., `a` for the first problem in the assignment, `b` for the second, etc.).

### `hooks`

A dictionary mapping triggers to lists of hook file names. For a given mapping, the key must be a valid, known trigger string and the list should contain zero or more file names of executables located in the `hooks` directory. See [[Writing hooks]].

### `files`

A list of YAML dictionaries specifying the files that `socrates` should expect in the student's submission directory. The possible choices for these dictionaries are enumerated below.


## Specifying files

Minimally, a file dictionary must have the `type` and `path` attributes. Specifying `type` allows `socrates` to import the appropriate underlying implementation of the file type that knows how to parse the part of the YAML for that file. The `path` field allows `socrates`' grading code to open the file or take all the points for a file if it's missing.

### Python files

A Python file's type is `python`. `path` should specify the name of the `.py` file, including the `.py` extension. This type also accepts other attributes; these are enumerated below.

#### `point_value`

An integer or a float. The total value of the file. If the file is missing, `socrates` deducts this point value and moves on to the next file.

#### `error_deduction`

An integer or a float. This point value is deducted from a student's score when there was a fatal error importing the Python file. Any `ImportError` causes this deduction to be taken, notably `SyntaxError`. This is because Python will not load *any* part of the file as a result of a `SyntaxError`.

#### `tests`

A list of *Python file test* dictionaries. These dictionaries are tests of an entire Python file. These tests usually run the module itself and check output, for example. Possible choices of Python file tests are enumerated below, after the discussion of Python function tests.

#### `functions`

A list of *Python function* dictionaries. These dictionaries specify an entire Python function, including its name, parameters and point value. Like with files, `socrates` inspects a Python module after it's been imported to find the functions that were loaded. If `socrates` can't find a function, it takes the entire point value of that function, and moves on to the next function or file.

Functions can also have their own tests. How to specify a Python function object and how to write its tests is covered below.

### Creating Python function dictionaries and tests

A Python function dictionary has three mandatory attributes: `function_name`, a string, which specifies the name of the Python function; `parameters`, a list of strings that specify the names of the parameters in the expected order; and `point_value`, the point value of the particular function. If `socrates` can't find a function specified by a Python function dictionary, it deducts the point value of the function from the student's score.

Here's an example Python function dictionary:

    function_name: encipher
    parameters: ["str", "shift"]
    point_value: 12

This works, but it's not very useful, since `socrates` will only check for the existence of the `encipher()` function inside whatever Python file dictionary this function dictionary is nested. If we want to test whether it works on certain input, we have to add a `tests` field to the dictionary, which, like the Python file dictionary, is a list of Python function tests:

    function_name: encipher
    parameters: ["str", "shift"]
    point_value: 12
    tests:
      - type: review
        description: "enciper() should have a useful docstring"
        deduction: 2

We added a test of type `review`, which pauses the automatic grading and prompts a human. Since this is a Python function test, `socrates` also knows how to print the definition of the function to the terminal. Then, the human can decide whether to take the deduction.

#### Types of Python function tests

All Python function test objects must specify `type` and `deduction` fields. Currently, `review` and `eval` tests are supported.

##### Tests of type `review`

`review` tests print the function definition to the screen and prompt the human on whether the deduction should be taken. In addition to the `type` and `deduction` fields, `review` tests can specify the following other fields:

###### `description`

A string. Required. The string is printed so the human knows what they are deducting for.

###### `print_target`

A Boolean. Its default value is `true`. If this is set to `false`, `socrates` will not print the Python function to the terminal before prompting the human.

##### Tests of type `eval`

`eval` tests actually call the function or method with arguments specified in the criteria file. For method calls, the object's type and attributes can be specified before and after the method call is run, in addition to the return value of the method.

###### `description`

A string. Required.

###### `input`

A string. Optional (dependent on whether the Python function target actually waits for something from the standard in). While `socrates` runs the function, this input string gets sent to the program as if a human typed something on the console. Using `\n` in the YAML file simulates the human pressing Enter or Return.

###### `arguments`

A dictionary that maps strings (the name of a parameter) to values of any type (the actual argument to put in the function call). Optional (dependent on whether the Python function takes arguments at all).

###### `output`

A string. Optional (dependent on whether the Python function target actually prints something to the standard out that you care about checking). An exact string match is made between the string specified here and the output of the function. If the output doesn't match, the test fails.

*Note:* you can also have `socrates` attempt to match a regular expression on the output instead of an exact string. To do this, specify a dictionary with one key-value pair instead of a string, with the key `match`. For example:

    output: {"match": "\s*test.*"}

`socrates` will try to compile the regular expression when it reads in the criteria file. Then it will try to match the regex when the function runs. If the match fails, `socrates` fails the test.

*Second note:* you can *also* have `socrates` do an exact string match, but rather than specify a string in the criteria file, you can specify that `socrates` should try to open a file stored in its static directory for comparison. This option works similarly to the regex match option. For example:

    output: {"file": "solution1.txt"}

`socrates` will try to find the file `solution1.txt` in its static directory when it reads in the criteria file. The entire contents of that file will be matched when `socrates` tests the function. (For more information about the `socrates`' static directory and configuration, see [[the configuration and installation wiki page|Using-socrates]].)

###### `value`

Any value. Optional (dependent on whether you care about checking the function's return value). Python's `==` operator is used between what the YAML parser gets from the criteria file and the actual value returned by the function. Rudimentary type checking is done (`socrates` should fail the test if the function returns `1.0` and the criteria specified `1`). If the value does not match the expected value, or the types do not match, the test fails.

###### `before` and `after`

These should be set to *special object definitions* describing the "pre-state" and "post-state" of the object on which the method is called. `before` is required for method calls, but `after` is optional (dependent on whether you want to check the attributes of the object *after* the method is called). They are both used for `eval` tests of *methods only*.

For example, take this fragment of a criteria file:

    classes:
        - class_name: Bicycle
          point_value: 10
          methods:
            - method_name: get_color
              parameters: []
              point_value: 2
              tests:
                - type: eval
                  deduction: 1
                  before: !object:Bicycle {color: 'red', num_wheels: 2}
                  after: !object:Bicycle {color: 'red', num_wheels: 2}
                  value: 'red'

The `eval` test above specifies that the `Bicycle` object that should be created has two attributes: `color` and `num_wheels`. `socrates` will populate an object with those attributes and call its `get_color()` method. It checks the return value of the method. Here, we also specify attributes in the `after`, which means that `socrates` will fail the test if the student's `get_color()` method actually changes the `color` or `num_wheels` fields. If `after` not specified, `socrates` only checks return values or output (based on `value` or `output`). Only the attributes specified in the special object definition for `after` are checked.

###### `prompt`

A Boolean. Optional. If `true`, then `socrates` will prompt the grader *before* it is about to take a deduction. This is useful to defend against rounding errors, for example. The human grader can be instructed to prevent `socrates` from taking certain deductions under special circumstances.

###### `random_seed`

An integer. `socrates` supplies Python's built-in random number generator with this seed *just before* the function is called. This is so that you may test functions that use Python's `random` library.

###### `write_output`

A Boolean. Its default value is `true`. If `false` is specified, `socrates` will not write a diff to the grade file when a function fails an `eval` test. Usually, `socrates` writes something like this to the grade file:

    -10            function foo("test", 0) should work correctly
                       expected value: "test"
                       produced value: ""
                       expected output: "print test!\n"
                       produced output: "blah blah blah!\n"

If the expected output is too long, it can make the grade file look ugly. You can turn it off by setting `write_output` to `false`.

### Python file tests

A Python file test object is just a dictionary in a Python file dictionary's `tests` list. 