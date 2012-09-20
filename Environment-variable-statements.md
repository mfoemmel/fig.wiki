# Environment variable statements

Statements used to modify the runtime environment and to specify file retrieval
are `[[set]]` and [[path statements]].

All are subject to [[expansion|variable expansion]].  If expansion occurs,
`[[retrieve]]` statements may be activated.

The general syntax is

    keyword VARIABLE=value

The allowed characters in the variable name are the alphanumerics plus
underscore, similar to most Unix shells.

No whitespace is allowed around the equals sign.

In the [[v0 grammar]], the value cannot contain quotes (single or double) or
whitespace.

In the [[v1 grammar]], the value follows standard [[quoting and
escaping|quoting]] rules.  The at sign ("@") is considered a metacharacter due
to [[expansion|variable expansion]].
