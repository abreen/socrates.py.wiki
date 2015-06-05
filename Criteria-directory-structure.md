**Note**  
This page discusses the intended structure for the directory that contains criteria files. See [[Configuring socrates]] for information about making `socrates` aware of this directory. For the purposes of this page, we will assume that `criteria_dir`, the configuration variable, has been set to `/home/demo/socrates/criteria`.

`socrates` expects that criteria files are organized first by assignment name and then by group. For example, assume that our course currently has the assignments `ps1` and `ps2`. For each assignment, there are two groups, `a` and `b`. Then our criteria directory would look like the following:

    ps1/
        ps1a.yml
        ps1b.yml
    ps2/
        ps2a.yml
        ps2b.yml