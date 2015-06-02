A criteria file is a plain text file that `socrates` will read before investigating a student submission. The criteria file specifies what *files* should be present in the submission, and, for each file, what *tests* can be run. The criteria file also optionally specifies a *group*, which allows different graders to grade disjoint subsets of an assignment, which can later be recombined by the grading coordinator.

This page is a high-level overview of criteria files. If you want a complete specification of the file, its format, and what it can contain, see [[Criteria file specification]].

A criteria file is a tree-like structure: for each expected file listed, tests for the file are specified. Some file types support specification of expected elements of a file. For example, when grading Python files, the criteria file can contain specific information about which variables, functions and classes should be expected. Tests can then be specified for each of those elements, and `socrates` will run all the tests for elements that are present.

## Tests
Coming soon!

### Test sets
Coming soon!


[pb]: http://www.cs.hmc.edu/csforall/Introduction/Introduction.html#picobot
[hmmm]: http://www.cs.hmc.edu/~cs5grad/cs5/hmmm/documentation/documentation.html