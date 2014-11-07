A criteria file is a plain text file that `socrates` will read before
investigating a student submission. The criteria file specifies what
*files* should be present in the submission, and, for each file, what
*tests* can be run. The criteria file also optionally specifies a
*group*, which allows different graders to grade disjoint subsets of
an assignment, which can later be recombined by the grading coordinator.

This page is a high-level overview of criteria files. If you want a
complete specification of what a criteria file can contain,
see [[Criteria file specification]].

## File types
`socrates` currently has support for the following file types:

* plain text files
* Python (`.py`) files
* [Picobot][pb] programs (`.txt` files containing Picobot rules)
* [HMMM][hmmm] assembly programs

## Tests
Coming soon!

### Test sets
Coming soon!


[pb]: http://www.cs.hmc.edu/csforall/Introduction/Introduction.html#picobot
[hmmm]: http://www.cs.hmc.edu/~cs5grad/cs5/hmmm/documentation/documentation.html