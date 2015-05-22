`socrates` is a command-line program. It was intended to be used with a modern shell that knows how to do file name completion and globbing.

`socrates` requires *at least* Python 3.3. Some features of `socrates` may be UNIX/Linux-dependent, so your mileage may vary on Windows or other systems.

**Note**  
This page assumes that `socrates` is installed such that simply typing `socrates` on your shell's command line will invoke `socrates`, wherever the `socrates.py` file is actually located. The common way to achieve this is to set up an *alias* in your shell's configuration file. For more on this, see [[Installing socrates]].

## Using `socrates`

`socrates` runs in one of several *modes*. At present, `socrates` has the following modes:

* *grade* mode, `socrates`' primary mode, in which an assignment is specified along with the file names in a student's submission; a final grade file is written when `socrates` exits successfully
* *batch* mode, in which `socrates` runs itself as a subprocess, once for each of the specified submission directories
* *submit* mode, in which graders can submit grade files to a grading coordinator

In every mode, `socrates` must be able to locate a configuration file (i.e., `socrates.ini`) that is assumed to be in the same directory as `socrates.py`. Notably, the configuration file specifies the following settings:

* the file system location where criteria files for all assignments and groups are stored
* the file system location to which grade files are written (the so-called "dropbox")
* the file system locations where `socrates` can find files necessary to run certain tests (e.g., files to perform diffs against, or custom Python scripts to run)

In the next section, [[Configuring socrates]], we'll discuss how to set up these locations and other configuration options by writing a `socrates.ini` file.