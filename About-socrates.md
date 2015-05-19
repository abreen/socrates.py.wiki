`socrates` is a Python program that was written to make the grading process more efficient by automating the repetitive tasks ordinarily done by human graders. To this end, the program provides tools to run pre-programmed *tests* defined by an instructor or the teaching staff in a *criteria file*. The criteria file is a [YAML file][yaml] that describes the required parts of a submission, and any number of tests designed by the instructor or teaching staff. Reading this file, `socrates` will determine which parts of a submission are present, and run the tests for the parts of a submission that are present. Missing parts of a submission or failed tests constitute the deductions for a particular submission. When `socrates` has run all the tests it can, it writes a *grade file*.

Obviously, there are some cases in which an automated test for `socrates` is difficult or impossible to design. For example, examining a solution for proper code style or appropriate documentation must be done by a human grader. For this task, the `review` test was created. When `socrates` reaches a `review` test, it pauses the grading to allow the human grader to review a part of the submission and take deductions, if necessary.

There are many other test *types*, like `review` tests, that define different commonly desired ways to test files submitted by students, some of which are defined only for particular types of submitted files (for example, `eval` tests for Python files have `socrates` evaluate a function with given arguments, or test a method to ensure it changes the state of an object properly).

The ultimate goal is to automate as many tests as possible. However, `socrates` is under active development, and support for different test types and file types is continuing to expand. The following is a list of currently supported file types.

File type          | `socrates` identifier | Supported test types
-------------------|-----------------------|-------------------------------------------------
Plain text         | `plain`               | `review`, `diff`
Python             | `python`              | `review`, `diff` (inherits from `plain`), `eval`
Picobot            | `picobot`             | `review`, `diff` (inherits from `plain`), `map`
[HMMM][hmmm]       | `hmmm`                | `review`, `diff` (inherits from `plain`), `eval`
[Logisim][logisim] | `logisim`             | `eval`

It should be noted that, even if `socrates` does not support a particular file type, it can always be described as `plain` in a criteria file, and `review` tests may be used. This is a bare-bones alternative to extending `socrates` to add support for more detailed testing.


[yaml]: http://yaml.org
[hmmm]: http://www.cs.hmc.edu/~cs5grad/cs5/hmmm/documentation/documentation.html
[logisim]: http://www.cburch.com/logisim/