`socrates` is a command-line program. It was intended to be used
with a modern shell that knows how to do file name completion and
globbing.

`socrates` requires *at least* Python 3.3. Some features of
`socrates` may be UNIX/Linux-dependent, so your mileage may
vary on Windows or other systems.

## Installing `socrates`

To use `socrates`, clone this repository on your machine and
run the `socrates.py` file using Python 3.3 or later. All of
your interaction with `socrates` will be done using this
Python file.

### Setting up a configuration file

Coming soon!

## Using `socrates`

`socrates` runs in one of several *modes*. At present, `socrates`
has the following modes:

* *generate* mode (will probably soon be removed), a mode in which
  skeleton criteria files can be created from a solution
* *grade* mode, `socrates`' primary mode, in which a criteria file
  is specified along with the paths to files in a student's submission;
  a final grade file is written when `socrates` exits
* *batch* mode, in which `socrates` runs itself as a subprocess, once
  for each of the specified submission directories
* *submit* mode, in which graders can submit graded files to a grading
  coordinator

Though it is not required for operation, `socrates` was designed to be
used on a multi-user UNIX system, so that many graders can grade
simultaneously, using the same `socrates` source. In this usage case,
each grader uses their own criteria file, specific to the assignment
and crafted by a grading coordinator (e.g., a teaching staff member),
and final grade files for each student submission are written to a
common directory (known as the *dropbox*) that the grading
coordinator owns.

`socrates` can also be run locally. The final grade files would then
be sent by the grader to the grading coordinator using other means.