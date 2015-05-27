Before you begin, make sure you have Python 3 installed (at least version 3.3). The `socrates` repository (in its current form) contains all its [[external dependencies|third-party code]], so downloading the repository to your system should be enough.

## Installing `socrates`

Once the repository is saved to your system, running the `socrates.py` file from the command line is enough to run the program. You may run the file as command line argument to the Python interpreter, invoke the script as if it were a binary. In the latter case, your shell should read the first line of the `socrates` program (the [*hashbang*](http://en.wikipedia.org/wiki/Shebang_(Unix))) and attempt to run the Python interpreter with the file.

For example, if your installation of Python 3 is known as `python3` on your system, you can start `socrates` by typing

    $ python3 /path/to/socrates/repository/socrates.py

or

    $ /path/to/socrates/repository/socrates.py

which will rely on the hashbang.

**Troubleshooting**  
If you are using the second form to execute `socrates` and see something like `env: python3.3: No such file or directory`, your local installation of Python may not be named `python3.3`. This may be the case for versions of Python later than 3.3 (which are supported by `socrates`). Often, `python3` will work instead of `python3.3` (verify this by typing `python3` at the command line, ensuring that it starts a version of Python 3 greater than or equal to 3.3). In this case, you can modify the first line of `socrates.py` to replace `python3.3` with `python3`. This issue should be fixed in a future `socrates` version.

## Setting up an alias

With all major shells, you can set up an *alias* that allows you to simply type `socrates` at the command line, and your shell will do the work of replacing it with another string (in this case, `/path/to/socrates/repository/socrates.py`). For more detailed information about aliases, see [this Wikipedia article](http://en.wikipedia.org/wiki/Alias_(command)).

For the most common UNIX shells (`bash`, `zsh`, etc.), an alias can be created by simply typing

    $ alias socrates=/path/to/socrates/repository/socrates.py

and hereafter typing `socrates` will invoke the program. However, this alias will only remain until this particular shell session is closed. To have this alias created each time you start your shell, will need to add this line to your `*rc` file (a shell script file read each time your shell starts).

For `bash` shells, add the alias line to the file `~/.bashrc`.  
For `zsh` shells, add the alias line to the file `~/.zshrc`.  
For `csh` and other shells, see your shell's particular documentation on aliases.

## Last step: configuration

In order to run, `socrates` must be able to locate a configuration file (i.e., `socrates.ini`) that is assumed to be in the same directory as `socrates.py`. Notably, the configuration file specifies the following settings:

* the file system location where criteria files for all assignments and groups are stored
* the file system location to which grade files are written (the so-called "dropbox")
* the file system locations where `socrates` can find files necessary to run certain tests (e.g., files to perform diffs against, or custom Python scripts to run)

In the next section, [[Configuring socrates]], we'll discuss how to set up these locations and other configuration options by writing a `socrates.ini` file.