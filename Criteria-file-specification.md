Criteria files are plain text files in [YAML](http://www.yaml.org/) format. Although YAML supports writing multiple documents in one `.yml` file, `socrates` expects only one document and will probably raise an error if a criteria file contains more than one.

Briefly: a YAML document is simply a key-value dictionary (a.k.a., an associative array) that can contain other dictionaries nested arbitrarily. A key-value's pair can also contain a list as a value. YAML supports basic data types like strings, integers, floating-point numbers, and Boolean values. Comments can be added, and they begin with the hash (`#`) character.

**Note**  
In the official YAML specification, the key-value dictionary is referred to as a *map*. However, this documentation will refer to such an object as a *dictionary*, to create a convenient correspondence to Python.

## Example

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


## Top-level key-value pairs

The following key-value pairs are at the "top level" of the criteria file and describe properties of the whole criteria file.

Key name          | Type       | Description
------------------|------------|-------------------------------------------------
`name`            | string     | The name of the assignment. This value is used by `socrates` when it writes a grade file.
`due`             | dictionary | A dictionary mapping late-penalty multipliers (real numbers between 0.0 and 1.0) to dates. `socrates` compares the modification date of the files in a student's submission to these dates and takes late penalties if applicable. See *`due` date format*.
`group`           | string     | The grading group for this particular criteria. By convention, lower case letters starting from `"a"` are used.
`hooks`           | dictionary | A mapping from *triggers* to lists of *hook* file names. See [[Writing hooks]].
`files`           | list of file dictionaries | A list of files that `socrates` should expect in the student's submission directory. See *File dictionaries*.

### `due` date format

Note that the dates in the `due` dictionary should be of the following form:

    %B %d, %Y %I:%M %p

For example:

    November 7, 2014 10:10 PM

`socrates` will inspect the specified dates in chronological order and find the first date and time that comes after the date and time contained in the modification date of the file. If the modification date of the file comes before the earliest date, no late penalty is applied. For example, take this `due` definition from the example at the top of this page:

    due:
      0.10: "September 25, 2014 10:00 PM"
      1.00: "September 26, 2014 10:00 PM"

For a file last modified at 3 PM on September 25, `socrates` applies no late penalty.  
For a file last modified at 11 PM on September 25, `socrates` applies a 10% penalty.  
For a file last modified at 11 PM on September 26, `socrates` applies a 100% penalty, giving the submission no credit.

Any number of multipliers can be used. If the 1.0 multiplier is not listed, extremely late submissions will be allowed with the penalty reflected by the latest date.

A "grace period" interval can also be used, which simply extends all due dates universally by a given amount of time. See [[Configuring socrates]] for the `grace_period` configuration variable.

## File dictionaries

Minimally, a file dictionary must have the `type` and `path` attributes. Specifying `type` allows `socrates` to import the appropriate underlying implementation of the file type that knows how to parse the part of the YAML for that file. The `path` field allows `socrates`' grading code to open the file or take all the points for a file if it's missing.

In the example at the top of this page, there is only one file dictionary, the one for the `ps2pr1.py` file.

### Creating file dictionaries for particular file types

See the sidebar for detailed coverage of the supported file types. A full list of the supported file types is available on the [[About socrates]] page.