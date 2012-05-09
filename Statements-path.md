# Path statement

Specifies a value to be prepended to a `PATH`-like environment variable, e.g.
`CLASSPATH` for Java.  Does not include the delimiter within the variable, just
the component value.  There are three synonymous names for this statement:
`[[add|Statement-add]]`, `[[append|Statement-append]]`, and
`[[path|Statement-path]]`.  Can also be specified by the `--append` option on
the command-line.

Component values are subject to [[expansion|Expansion-variable]].  If expansion
occurs, `[[retrieve|Statement-retrieve]]` statements may be activated.

Contrast with the `[[set|Statement-set]]` statement.

At the present time, there is no way to append a value to a path variable.

## Syntax

    config something
        add VARIABLE=value
    end

No whitespace is allowed around the equals sign.  The value cannot be empty.
No whitespace, semicolons, colons, double quotes, less-than signs, greater-than
signs, or pipe symbols are allowed in the value.

## Use

This is used to build up a `PATH`-like variable.  Each occurrence prepends a
new segment to the variable.  Given a configuration like

    config something
        add VARIABLE=foo
        add VARIABLE=bar
        add VARIABLE=baz
    end

the final value of `VARIABLE` would be "`baz:bar:foo`". (On Unix-like systems;
on Windows, the values would be semicolon delimited.)
