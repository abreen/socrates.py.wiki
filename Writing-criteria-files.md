A criteria file is a plain text file that `socrates` will read before
investigating a student submission. The criteria file specifies what
*files* should be present in the submission, and, for each file, what
*tests* can be run. The criteria file also optionally specifies a
*group*, which allows different graders to grade disjoint subsets of
an assignment, which can later be recombined by the grading coordinator.

## JSON or YAML?
`socrates` originally read only JSON files as input for criteria files,
but it was soon discovered that JSON files are a pain to write manually.
The YAML format is much simpler and friendlier, so the PyYAML library
was included and `socrates` can read grade files that are both JSON
and YAML.

If you are just getting started, using YAML is recommended. Eventually,
JSON support may be removed.


## File types
`socrates` currently has support for the following file types:

* plain text files
* Python (`.py`) files
* [Picobot][pb] programs (`.txt` files containing Picobot rules)

More information about using these files will appear here in due time.

## Tests
Coming soon!

### Test sets
Coming soon!


[pb]: http://www.cs.hmc.edu/csforall/Introduction/Introduction.html#picobot