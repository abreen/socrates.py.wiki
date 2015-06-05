The `socrates` *configuration file* is a `socrates.ini` file in the same directory as `socrates.py` (at the top-level of the repository). The file should be in the INI file format recognized by Python's [`configparser` library](https://docs.python.org/3.4/library/configparser.html).

An example configuration file `socrates.ini.example` comes with the `socrates` repository with default values. To write your own configuration file, you can copy the example file to `socrates.ini` as a starting point.

If you write your own configuration file from scratch, be sure to put the variables under a section named `[socrates]`.

## List of configuration variables

Name             | Type        | Description
-----------------|-------------|--------------------------------------------------------------
`static_dir`     | path        | The full path to the *static directory*. A directory containing any "static" files that tests might need (e.g., an output file to run a `diff` test against).
`dropbox_dir`    | path        | The full path to the *dropbox directory*. A directory to which grade files are copied when `socrates` is invoked in `submit` mode. See [[Dropbox directory structure]].
`criteria_dir`   | path        | The full path to the directory where criteria files are stored. See [[Criteria directory structure]].
`grace_period`   | integer     | The number of seconds to add to all due dates as a "grace period". This can be used to allow slightly late submissions.

Note that if you are using [Apollo](http://github.com/abreen/Apollo) to handle file uploads (the set of PHP scripts that integrate with `socrates`), you should set `grace_period` to be the same as the grace period set up in your Apollo configuration file.

## Checking your configuration variables

`socrates` provides a `config` mode that reads its configuration file and outputs their current values. This mode doesn't take any command line arguments; you can just invoke `socrates config` to check your configuration.