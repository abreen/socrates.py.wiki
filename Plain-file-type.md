A plain text file's type is `plain`. This type of file dictionary supports the basic key-value pairs and supports one type of test, the `review` test.

## Possible key-value pairs

Key name          | Type              | Description
------------------|-------------------|-------------------------------------------------
`type`            | string            | Set to `plain`.
`path`            | string            | The name of the file, including a file extension, if needed.
`point_value`     | integer           | The total value of the file. If the file is missing, `socrates` deducts this point value and moves on to the next file.
`tests`           | list of tests     | All tests of the file. See *Test dictionaries*.

### Example

    type: plain
    path: reflection.txt
    point_value: 10

## Test dictionaries

`plain` files support only `review` tests. See the possible key-value pairs for a `review` test dictionary below.

### `review` tests

Here are the possible key-value pairs for a `review` test dictionary.

Key name          | Type                                 | Description
------------------|--------------------------------------|-------------------------------------------------
`type`            | string                               | Set to `review`.
`description`     | string                               | A description shown to the grader before giving them a list of deductions. This description is also written to the grade file if a deduction is taken.
`deduction`       | integer **or** a [[choice pair|Choice pairs]] | If set to an integer, the grader is asked whether the test should pass or fail, and if the grader fails the test, the integer's value is used as the deduction. If a choice dictionary is used, it determines whichever deductions, if any, are used. See [[Choice pairs]].

#### Example

    type: review
    description: "reflection must be at least a paragraph long"
    deduction: 3

Here's an example that uses a choice pair:

    type: review
    description: "student must use proper code style"
    deduction:
        "*": [{2: "does not use consistent indentation"},
              {1: "uses improper variable names"},
              {3: "does not use proper comments"}]