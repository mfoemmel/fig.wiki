# Expansion of "@package" in commands

All arguments of a command to be run, either from Fig's [[command-line]] or a
`[[command|Statement-command]]` statement are subject to "@package" expansion.
Anywhere in an argument that an at sign followed by a valid package name is
found, the directory for that package will be substituted.

For either the command-line

    fig -- echo 'foo@somepackage/bar'

or simply running `fig` with a [[base package|Package-Base]] containing

    config default
        command "echo foo@somepackage/bar"
    end

the output will look like the expansion of `$FIG_HOME/.../somepackage/bar`.

At signs can be escaped via backslashes, e.g.

    fig -- echo 'foo\@somepackage/bar'
