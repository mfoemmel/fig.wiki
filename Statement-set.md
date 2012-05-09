# `set`

Specifies the value of an environment variable.  Unlike [[path
statements|Statements-path]], this is the whole value.  Can also be specified
on the [[command-line]] via `--set`, but a `set` statement will override any
value given in a `--set` option.

Values are subject to [[expansion|Expansion-variable]].  If expansion occurs,
`[[retrieve|Statement-retrieve]]` statements may be activated.

## Syntax

    config something
        set VARIABLE=value
    end

No whitespace is allowed around the equals sign.  The value can be empty.  No
whitespace is allowed in the value.
