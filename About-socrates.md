`socrates` is a Python program that was written to make the grading process more efficient by automating the repetitive tasks ordinarily done by human graders. To this end, the program provides tools to run pre-programmed *tests* defined by an instructor or the teaching staff in a *criteria file*. The criteria file is a [YAML file][yaml] that describes the required parts of a submission, and any number of tests designed by the instructor or teaching staff. Reading this file, `socrates` will determine which parts of a submission are present, and run the tests for the parts of a submission that are present. Missing parts of a submission or failed tests constitute the deductions for a particular submission. When `socrates` has run all the tests it can, it writes a *grade file*.

For example, the simplest test that `socrates` can run is a `review` test. When `socrates` reaches a `review` test, it pauses the grading to allow the human grader to review a part of the submission and take deductions, if necessary. `review` tests are supported for all "plain text" file types.

There are many other test *types*, like `review` tests, that define different commonly desired ways to test files submitted by students, some of which are defined only for particular types of submitted files (for example, `eval` tests for Python files have `socrates` evaluate a function with given arguments, or test a method to ensure it changes the state of an object properly).

The ultimate goal is to automate as many tests as possible. However, `socrates` is under active development, and support for different test types and file types is continuing to expand. The following is a list of currently supported file types.

File type          | `socrates` identifier | Supported test types
-------------------|-----------------------|-------------------------------------------------
Plain text         | `plain`               | `review`, `diff`
Python             | `python`              | `review`, `diff` (inherits from `plain`), `eval`
Picobot            | `picobot`             | `review`, `diff` (inherits from `plain`), `map`
[HMMM][hmmm]       | `hmmm`                | `review`, `diff` (inherits from `plain`), `eval`
[Logisim][logisim] | `logisim`             | `eval`


## When built-in functionality is not enough
Since `socrates` is a free and open source program, currently in development by teaching staff at [Boston University][bu], we encourage capable developers to [[help us extend socrates|Extending socrates]]. `socrates` is written in Python, and its file type and test type system was designed with modularity in mind, so that it may be adapted to test new file types and become useful for more people.

However, we are aware that not everyone has the time or skill to contribute to `socrates` itself. In addition, we are aware that the criteria file format is *limited* in the sense that it does not allow teaching staff to write arbitrary code (e.g., a shell script) as part of a test. (For more detail about criteria files, see [[Writing criteria files]].)

If you find that `socrates` does not support the types of files you want to test (for example, your students write code in Haskell, and `socrates` does not support evaluating Haskell code automatically), you can take one or both of the following approaches:

1.  Fall back to the `plain` file type and write `review` tests. We've used this approach while testing the early versions of `socrates` in courses at BU. In this scheme, you can declare the files you want to check as plain text files, and `socrates` will simply show the contents of the file to a grader and ask the grader to choose from a list of deductions you specify. This, however, can be slower than an automated approach and can lead to unfairness if there is ambiguity in the list of deductions. This more closely represents the approach that we took prior to inventing `socrates`.

2.  Write a "custom" script and use the `script` test type. The `script` test type is defined for all file types, and causes `socrates` to load and run some external script for testing a student submission. Custom scripts can be written in Python, and can use any facilities of the Python language necessary. When a script finishes execution, `socrates` looks for a special variable to determine whether it should take a deduction, and what description should be shown on the final grade file. For more about custom scripts, see [[Writing custom scripts]].


[yaml]: http://yaml.org
[bu]: http://www.cs.bu.edu
[hmmm]: http://www.cs.hmc.edu/~cs5grad/cs5/hmmm/documentation/documentation.html
[logisim]: http://www.cburch.com/logisim/