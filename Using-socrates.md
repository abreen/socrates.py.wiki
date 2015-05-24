`socrates` is a command-line program. It was intended to be used with a modern shell that knows how to do file name completion and globbing.

`socrates` requires *at least* Python 3.3. Some features of `socrates` may be UNIX/Linux-dependent, so your mileage may vary on Windows or other systems.

**Note**  
This page assumes that `socrates` is installed such that simply typing `socrates` on your shell's command line will invoke `socrates`, wherever the `socrates.py` file is actually located. The common way to achieve this is to set up an *alias* in your shell's configuration file. For more on this, see [[Installing socrates]].

## Using `socrates`

`socrates` runs in one of several *modes*. At present, `socrates` has the following modes:

* *grade* mode, `socrates`' primary mode, in which an assignment is specified along with the file names in a student's submission; a final grade file is written when `socrates` exits successfully
* *batch* mode, in which `socrates` runs itself as a subprocess, once for each of the specified submission directories
* *submit* mode, in which graders can submit grade files to a grading coordinator

### Built-in usage information

Invoking `socrates` with no arguments prints usage information. Usage information is also available by specifying the `-h` or `--help` flag. For usage information for a particular mode, specify `-h` or `--help` after the mode.

The mode always comes after the program name, and flags always come after the mode and between any other arguments (e.g., the assignment name).

Here's what you should see upon invoking `socrates --help`:

    usage: socrates.py [-h] {grade,batch,submit,config,edit} ...

    Grade student work from the command line

    positional arguments:
      {grade,batch,submit,config,edit}

    optional arguments:
      -h, --help            show this help message and exit

    (try socrates grade -h, socrates batch -h, or socrates submit -h)

You can see here that `socrates` is expecting a `mode` argument (note that this argument is not a flag, like how `git` works). We'll discuss `grade`, `batch`, and `submit` here. `config` is for verifying your configuration file's values. `edit` allows a teaching staff member to safely edit a criteria file.

### `grade` mode

Here's the output of `socrates grade --help`:

    usage: socrates.py grade [-h] [--assume-missing] [--no-edit] [--overwrite]
                             [--no-late]
                             assignment_with_group
                             [submission_files [submission_files ...]]

    Start an interactive grading session

    positional arguments:
      assignment_with_group
                            assignment name, with group (e.g., "ps2a")
      submission_files      submission file(s) to grade

    optional arguments:
      -h, --help            show this help message and exit
      --assume-missing      do not prompt for misnamed files
      --no-edit             do not ask to edit grade file
      --overwrite           overwrite the grade file if it exists
      --no-late             do not check for late submissions

Note that the argument `assignment_with_group` is required. This is usually something like `ps3a` or `ps12c`, and tells `socrates` which files to expect and which tests to run, based on which criteria file corresponds to the assignment and the group.

The other flags, like `--overwrite`, can be helpful if you need to run `socrates` for a second time and you don't care about the previous grade file. `--no-late` might be useful if you don't care about late penalties, or if the modification dates of the files don't represent the actual date the files were received by the teaching staff.

Please note that, when you run `socrates` in `grade` mode, your current working directory should be the directory containing all the submitted files for a student, since `socrates` will write the grade file to the current working directory.

### `batch` mode

Here's the output of `socrates batch --help`:

    usage: socrates.py batch [-h] [--assume-missing] [--no-edit] [--no-late]
                             assignment_with_group
                             [submission_dirs [submission_dirs ...]]

    Start grading in batch mode

    positional arguments:
      assignment_with_group
                            assignment name, with group (e.g., "ps2a")
      submission_dirs       submission directories, one per student

    optional arguments:
      -h, --help            show this help message and exit
      --assume-missing      do not prompt for misnamed files
      --no-edit             do not ask to edit grade file
      --no-late             do not check for late submissions

Note that `batch` mode requires specifying *directories* containing submissions by students. This allows you to use `grade` mode for a sequence of submission directories at a time, eliminating the time you would need to spend changing directories.

The `--assume-missing`, `--no-edit`, and `--no-late` flags are taken by `batch` mode and are added to the runtime flags of the "child" `socrates` processes that are started in each of the specified directories.

### `submit` mode

Here's the output of `socrates submit --help`:

    usage: socrates.py submit [-h]
                              assignment_with_group
                              [submission_dirs [submission_dirs ...]]

    Submit graded files

    positional arguments:
      assignment_with_group
                            assignment name, with group (e.g., "ps2a")
      submission_dirs       submission directories, one per student

    optional arguments:
      -h, --help            show this help message and exit

Note that, if any of the specified submission directories do not actually contain a grade file, `socrates` will skip that directory without error. However, it will print a warning message.

This mode will copy the grade files to the *dropbox* directory, the directory that stores all the grade files for each student. The *dropbox* directory structure is as follows:

    dropbox/
        submission-directory-name/
            assignment/
                grade-for-group-a.txt
                grade-for-group-b.txt
                ...

Since submission directories usually are named for the student whose submissions it contains (e.g., with a user name of some sort), the dropbox will organize grades by the student's name, then by assignment, and finally by group. If `socrates` finds an empty dropbox, or finds that there is no existing directory for a student, it will create it with "open" permissions (if possible).

## The configuration file

In these modes, `socrates` must be able to locate a configuration file (i.e., `socrates.ini`) that is assumed to be in the same directory as `socrates.py`. Notably, the configuration file specifies the following settings:

* the file system location where criteria files for all assignments and groups are stored
* the file system location to which grade files are written (the so-called "dropbox")
* the file system locations where `socrates` can find files necessary to run certain tests (e.g., files to perform diffs against, or custom Python scripts to run)

In the next section, [[Configuring socrates]], we'll discuss how to set up these locations and other configuration options by writing a `socrates.ini` file.