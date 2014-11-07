Criteria files are plain text files in [YAML](http://www.yaml.org/) format. Although YAML supports writing multiple documents in one `.yml` file, `socrates` expects only one document and will probably raise an error if a criteria file contains more than one.

Briefly: a YAML document is simply a key-value dictionary (a.k.a., an associative array) that can contain other dictionaries nested arbitrarily. A key-value's pair can also contain a list as a value. YAML supports basic data types like strings, integers, floating-point numbers, and Boolean values. Comments can be added, and they begin with the hash (`#`) character.

Here's a simple example of a complete criteria file:

    ---
    name: ps2
    due: "September 25, 2014 10:10 PM"
    group: b
    files:
      - path: "ps2pr1.py"       # Hangman functions
        type: python
        point_value: 25
        error_deduction: 20
        tests:
          - type: "review"
            description: "file should have a comment at the top"
            deduction: 1
        functions:
          - function_name: "add_spaces"
            parameters: ["s"]
            point_value: 12
            tests:
              - type: "review"
                description: "add_spaces() should have a docstring"
                deduction: 1
              - type: "set"
                deductions: {1: 2, 3: 3, 4: 4}
                members:
                  - type: "eval"
                    description: "add_spaces('hello') should return 'h e l l o'"
                    arguments: {s: "hello"}
                    value: "h e l l o"
                  - type: "eval"
                    description: "add_spaces('x') should return 'x'"
                    arguments: {s: "x"}
                    value: "x"
                  - type: "eval"
                    description: "add_spaces('') should return ''"
                    arguments: {s: ""}
                    value: ""
          - function_name: "num_diff"
            parameters: ["s1", "s2"]
            point_value: 12
            tests:
              - type: "review"
                description: "num_diff() should have a docstring"
                deduction: 1
              - type: "eval"
                description: "num_diff('alien', 'allen') should return 1"
                arguments: {s1: "alien", s2: "allen"}
                value: 1
              - type: "eval"
                description: "num_diff('same', 'same') should return 0"
                arguments: {s1: "same", s2: "same"}
                value: 0


## Top-level fields

### `name`

A string. The name of the assignment. This name doesn't have to match the `.yml` file name, although it probably should. It also does not have to be the same name used on WebSubmit. This value is used by `socrates` when it writes a grade file.

### `due`

A string. The due date of the assignment. `socrates` compares the modification date of the files in a student's submission to this date and takes late penalties if applicable. This date & time string should be of the following form:

    %B %d, %Y %I:%M %p

Or, as an example:

    November 7, 2014 10:10 PM

### `group`

A string. The grading group for this particular criteria. `socrates` supports writing several criteria files, each for different problems from the same assignment. This allows the grader or graders in a given group to grade only a subset of the problems in an assignment.

By convention, lowercase letters have been chosen (e.g., `a` for the first problem in the assignment, `b` for the second, etc.).

### `files`

A list of YAML dictionaries specifying the files that `socrates` should expect in the student's submission directory. The possible choices for these dictionaries are enumerated below.


## Specifying files

Minimally, a file dictionary must have the `type` and `path` fields. Specifying `type` allows `socrates` to import the appropriate underlying implementation of the file type that knows how to read in the part of the YAML for that file. The `path` field allows `socrates`' grading code to open the file or take all the points for a file if it's missing.

### Python files

A Python file's type is `python`. `path` should specify the name of the `.py` file, including the `.py` extension. This type also accepts other fields; these are enumerated below.

#### `point_value`

An integer or a float. The total value of the file. If the file is missing, `socrates` deducts this point value and moves on to the next file.

#### `error_deduction`

An integer or a float. This point value is deducted from a student's score when there was a fatal error importing the Python file. Any `ImportError` causes this deduction to be taken, notably `SyntaxError`. This is because Python will not load *any* part of the file as a result of a `SyntaxError`.

#### `tests`

A list of *Python file test* dictionaries. These dictionaries are tests of an entire Python file. These tests usually run the module itself and check output, for example. Possible choices of Python file tests are enumerated below.

#### `functions`

A list of *Python function* dictionaries. These dictionaries specify an entire Python function, including its name, parameters and point value. Like with files, `socrates` inspects a Python module after it's been imported to find the functions that were loaded. If `socrates` can't find a function, it takes the entire point value of that function, and moves on to the next function or file.

Functions can also have their own tests. How to specify a Python function object and how to write its tests is covered below.