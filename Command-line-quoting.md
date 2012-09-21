# Quoting and escaping on the command-line

Fig endeavors to make quoting and escaping simple, consistent, and follow the
[Principle of Least
Surprise](https://en.wikipedia.org/wiki/Principle_of_least_astonishment).
Unfortunately, on the command-line, being consistent and following the
Principle of Least Surprise results in conflicts.

Command-line quoting and escaping is defined in terms of the [[v1 grammar]],
with parsing described in ways that it differs from that.


# Commands

For [[runtime use]], the only metacharacters are backslash and the "@" sign;
everything else is passed through to the shell or program.  For example

    fig -- echo '"foo"'

will emit «`"foo"`» because the shell will not be involved and

    fig -- 'echo "foo"'

will emit «`foo`» because the shell will be involved.  Attempting to run

    fig -- echo '\"foo\"'

or

    fig --command-extra-args "\'foo\'"

will result in a syntax error because quotes are not metacharacters in this
context.


# `--archive`/`--resource`

Asset option values are treated like their [[equivalent statements|asset
statements]], but as if they were already inside double quotes.  Thus,

    fig --set variable=value --resource '"somepath/*"'

is a syntax error.

If globbing is not desired, the values need to be surrounded by single quotes,
e.g.

    fig --set variable=value --resource "'somepath/*'"

# `--set`/`--append`

The values are parsed identically to the syntax of their [[equivalent
statements|environment variable statements]] with the exception that an
unquoted right-hand side is treated as if there were double quotes around it.

Thus, running

    fig --set 'foo=bar baz'

is equivalent to a file containing

    set foo="bar baz"

and, while a file containing

    set foo=bar\'baz

is valid, running

    fig --set "foo=bar\'baz"

results in a syntax error.
