A criteria file is a plain text file (a [YAML](http://www.yaml.org/) file) that `socrates` will read before investigating a student submission. The criteria file specifies what *files* should be present in the submission, and, for each file, what *tests* can be run. The criteria file also optionally specifies a *group*, which allows different graders to grade disjoint subsets of an assignment, which can later be recombined by the grading coordinator.

This page is a high-level overview of criteria files. If you want a complete specification of the file, its format, and what it can contain, see [[Criteria file specification]].

A criteria file is a tree-like structure: for each expected file listed, tests for the file are specified. Some file types support specification of expected elements of a file. For example, when grading Python files, the criteria file can contain specific information about which variables, functions and classes are expected. Tests can then be specified for each of those elements, and `socrates` will run all the tests for elements that are present.

## Ensuring correctness

### Syntax

As you write a criteria file, you should keep in mind the requirements of the [YAML](http://www.yaml.org/) file format. The YAML web site has a nice [reference card](http://www.yaml.org/refcard.html) page that you can consult. The format is very lightweight and easy to learn, so you will probably outgrow the need for such resources in a short time.

You might also use YAML validators or linters. [YAMLlint](http://www.yamllint.com) is a very good option. There are many others available.

### Compatibility with `socrates`

Since YAML is a very general and flexible format, and not a design specific to `socrates`, you may write a criteria file that is valid YAML but is an invalid criteria file. For example, you may specify an invalid key that `socrates` does not recognize.

To make sure that your criteria files will work when graders ultimately use them in `grade` mode, you can use `edit` mode, which opens the criteria file in a text editor and checks the file for syntax and correctness when the editor exits. In fact, this is the preferred way to edit criteria files already present in `socrates`' criteria file directory. See *Using `edit` mode* below.

## Using `edit` mode

As with any other `socrates` mode, the `-h` or `--help` flag after the mode will show usage information. Here is the usage information for `edit` mode:

    usage: socrates.py edit [-h] assignment_with_group

    Safely edit a criteria file

    positional arguments:
      assignment_with_group
                            assignment name, with group (e.g., "ps2a")

    optional arguments:
      -h, --help            show this help message and exit

`edit` mode is described as editing a criteria file *safely*, since it actually creates a temporary copy of the existing criteria file and will not overwrite the original version until it passes a syntax and correctness check.

The correctness check simply consists of opening the YAML file and checking it for the required key-value pairs and structure expected for `socrates` to grade without an unexpected runtime error. However, to be certain that a given criteria file specifies exactly the right tests you want, you should test running `socrates` in `grade` mode with the criteria file at least once.