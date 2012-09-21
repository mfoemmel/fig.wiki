# `set`

An [[environment variable statement|environment variable statements]] that
specifies the full value of a variable, unlike [[path statements]].  Can also
be specified on the [[command-line]] via `--set`.

Values are subject to [[expansion|variable expansion]].  If expansion occurs,
`[[retrieve]]` statements may be activated.

# Syntax

In a [[package definition file]]:

    config something
        set VARIABLE=value
    end

On the [[command-line]]:

    fig --set VARIABLE=value ...

No whitespace is allowed around the equals sign.  The value can be empty.

The allowed characters in the variable name are the alphanumerics plus
underscore, similar to most Unix shells.

In the [[v0 grammar]], the value cannot contain quotes (single or double) or
whitespace.

    grammar v0

    config something
        set A=
        set B=@/path
        set C=\@/whatever   # At sign escaped, will not be expanded.
    end

In the [[v1 grammar]], the value follows standard [[quoting and
escaping|quoting]] rules.  The at sign ("@") is considered a metacharacter due
to [[expansion|variable expansion]].

    grammar v1

    config something
        set A=
        set B=""
        set C=' '
        set D="@/some path"     # At signs in double quotes are expanded.
        set E="\@/not expanded" # At sign escaped, will not be expanded.
        set F='@/not expanded'  # At signs in single quotes are expanded.
    end
