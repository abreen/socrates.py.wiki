A *hook* is a program (usually a shell script) that is external to `socrates` but is executed by `socrates` at some point during the grading process. Hooks are attached to *triggers*, a name for a particular stage of an invocation of `socrates`.

For example, the `before_file_search` trigger represents the point after a criteria file is loaded, but before `socrates` starts to search the submission directory for required files. When writing a criteria file, you may realize that your tests will require certain files to be present (files that are not part of the student's submission, but may be required to run tests) in the submission directory before `socrates` starts to grade. If you write a shell script to copy the necessary files, you can place the script in the `hooks` directory and specify the script's name in the criteria file, attaching it to the `before_file_search` trigger. Then `socrates` will run that script for every submission, just before it starts to look for required files.

The working directory of a hook is the same one as the `socrates` process. (Since `socrates` invokes itself inside each submission directory when in `batch` mode, hooks should still work as expected in `batch` mode, too.)

Hooks are only run in `grade` (and therefore `batch`) mode.

When `socrates` runs a hook, the following environment variables are available to it:

*  `SOCRATES_DIR`, the absolute path to the `socrates` installation
*  `SOCRATES_CONFIG_PATH`, the absolute path to the `socrates.ini` file
*  `SOCRATES_HOOKS_DIR`, the absolute path to the directory where hooks are stored
*  `SOCRATES_STATIC_DIR`, the absolute path to the directory where static resources are stored
*  `SOCRATES_DROPBOX_DIR`, the absolute path to the dropbox directory (where grade files are submitted)
*  `SOCRATES_CRITERIA_DIR`, the absolute path to the directory containing the YAML criteria files

If a hook exits with an abnormal status code, `socrates` stops immediately.

Available hooks
----------------

*  `before_file_search`: after a criteria file is loaded, but before `socrates` starts to look for the files specified in the criteria file
*  `before_exit`: after a grade file is written, but before `socrates` exits


*More on hooks coming soon!*