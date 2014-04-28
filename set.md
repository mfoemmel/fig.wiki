# `set`

An [environment variable statement](environment variable statements) that
specifies the full value of a variable, unlike [path statements](path
statements).  Can also be specified on the [command-line](command-line) via
`--set`.

Values are subject to [expansion](variable expansion).  If expansion occurs,
<code>[retrieve](retrieve)</code> statements may be activated.

# Syntax

In a [package definition file](package definition file):

    config something
        set VARIABLE=value
    end

On the [command-line](command-line):

    fig --set VARIABLE=value ...

The value can be empty.

Full syntax details in [environment variable statements](environment variable
statements).
