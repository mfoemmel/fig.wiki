# Path statement

An [[environment variable statement|environment variable statements]] that
specifies a value to be prepended to a `PATH`-like variable, e.g.  `CLASSPATH`
for Java.  Does not include the delimiter within the variable, just the
component value.  There are three synonymous names for this statement:
`[[add]]`, `[[append]]`, and `[[path]]`.  Can also be specified by the
`--append` option on the command-line.

Component values are subject to [[expansion|variable expansion]].  If expansion
occurs, `[[retrieve]]` statements may be activated.

Contrast with the `[[set]]` statement.

At the present time, there is no way to append a value to a path variable.

# Syntax

In a [[package definition file]]:

    config something
        add VARIABLE=value
    end

On the [[command-line]]:

    fig --append VARIABLE=value ...

No whitespace is allowed around the equals sign.  The value cannot be empty.

The allowed characters in the variable name are the alphanumerics plus
underscore, similar to most Unix shells.

In the [[v0 grammar]], no whitespace, semicolons, colons, quotes (single or
double), less-than signs, greater-than signs, or pipe symbols are allowed in
the value.

    grammar v0

    config something
        add A=@/path
        add B=\@/whatever   # At sign escaped, will not be expanded.
    end

In the [[v1 grammar]], the value follows standard [[quoting and
escaping|quoting]] rules.  The at sign ("@") is considered a metacharacter due
to [[expansion|variable expansion]].

    grammar v1

    config something
        add A=whereever
        add B="@/some path"     # At signs in double quotes are expanded.
        add C="\@/not expanded" # At sign escaped, will not be expanded.
        add D='@/not expanded'  # At signs in single quotes are expanded.
    end

# Use

This is used to build up a `PATH`-like variable.  Each occurrence prepends a
new segment to the variable.  Given a configuration like

    config something
        add    VARIABLE=foo
        append VARIABLE=bar
        path   VARIABLE=baz
    end

the final value of `VARIABLE` would be "`baz:bar:foo`". (On Unix-like systems;
on Windows, the values would be semicolon delimited.)
