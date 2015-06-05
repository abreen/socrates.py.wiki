**Note**  
In [[Configuring socrates]], guidance is provided for setting up the `dropbox_dir` configuration variable, which specifies the path to the dropbox directory. For the purposes of this page, we will assume that `dropbox_dir` has been set to `/home/demo/socrates/dropbox`.

## A review of `submit` mode

When `socrates` runs in `submit` mode, it takes as command line arguments the names of student submission directories. In the workflow we encourage, for a given assignment, submissions are contained in directories labeled by student name or student user name. For example, assume we are in a directory `/home/demo/ps2-submissions` which contains the following student submission directories:

    ajones/
    sthurman/
    yxi/

Assume that we are grading `ps2`, group `a`, and the files `ajones/ps2a-grade.txt`, `sthurman/ps2a-grade.txt`, and `yxi/ps2a-grade.txt` are present (in other words, we've just graded these three students' work).

When we invoke `socrates submit ps2a *`, `socrates` will copy each student's grade file into the dropbox directory (in our case, `/home/demo/socrates/dropbox`).

## Directory structure

`socrates` will use the student submission directory names to make new directories under `/home/demo/socrates/dropbox` with the same names. If directories with those names already exist, `socrates` will not overwrite them. Then `socrates` copies the grade file into the directories.

To continue our example above, the resulting dropbox directory would look like this:

    ajones/
        ps2a-grade.txt
    sthurman/
        ps2a-grade.txt
    yxi/
        ps2a-grade.txt

