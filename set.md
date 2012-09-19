# `set`

An [[environment variable statement|environment variable statements]] that
specifies the full value of a variable, unlike [[path statements]].  Can also
be specified on the [[command-line]] via `--set`.

Values are subject to [[expansion|variable expansion]].  If expansion occurs,
`[[retrieve]]` statements may be activated.

## Syntax

    config something
        set VARIABLE=value
    end

No whitespace is allowed around the equals sign.  The value can be empty.  No
whitespace is allowed in the value.
