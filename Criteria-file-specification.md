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

The name of the assignment. This name doesn't have to match the `.yml` file name, although it probably should. It also does not have to be the same name used on WebSubmit. This value is used by `socrates` when it writes a grade file.

### `due`

The due date of the assignment. `socrates` compares the modification date of the files in a student's submission to this date and takes late penalties if applicable. This date & time string should be of the following form:

    %B %d, %Y %I:%M %p

Or, as an example:

    November 7, 2014 10:10 PM

### `group`

The grading group for this particular criteria. `socrates` supports writing several criteria files, each for different problems from the same assignment. This allows the grader or graders in a given group to grade only a subset of the problems in an assignment.

The `group` field is simply a string. By convention, lowercase letters have been chosen (e.g., `a` for the first problem in the assignment, `b` for the second, etc.).

### `files`

A list of YAML dictionaries specifying the files that `socrates` should expect in the student's submission directory. The possible choices for these dictionaries are enumerated below.