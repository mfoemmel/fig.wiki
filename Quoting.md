# Preamble

Fig endeavors to make quoting and escaping simple, consistent, and follow the [Principle of Least Surprise](https://en.wikipedia.org/wiki/Principle_of_least_astonishment).  Unfortunately, on the command-line, being consistent and following the Principle of Least Surprise results in conflicts.

Since the [[v0 grammar]] is lacking in ability to handle everything the command-line does, quoting and escaping will be defined in terms of the [[v1 grammar]], with command-line parsing described in ways that it differs from it.


# In a [[v1|v1 grammar]] package definition file

Most values can appear as unquoted, double quoted, and single quoted in ways similar to most Unix shells.  For example, a simple resource can appear as any one of

    resource a-file.txt
    resource "a-file.txt"
    resource 'a-file.txt'

Similarly, an environment variable can be specified as any of

    set foo=bar
    set foo="bar"
    set foo='bar'

Unquoted and double quoted values act identically except that double quoted values allow whitespace and don't consider a single quote to be a metacharacter.  Single quoting a value disables most metacharacters and side-effects.

Escaping of metacharacters is done via backslashes ("\").  Escaping of a character that is not a metacharacter is a syntax error.  Due to the variety of [[expansions]], what the set of metacharacters is varies depends upon context; in general, at least backslash and one or both of single quote and double quote are considered metacharacters.

For unquoted values, both single and double quote are considered metacharacters.  Context-specific metacharacters are in effect.

For double quoted values, single quotes are *not* metacharacters and it is a syntax error to escape one.  Context-specific metacharacters are in effect.

For single quoted values, *only* single quotes and backslash are metacharacters, regardless of context.

## Metacharacters by type of statement that supports a quoted value

* [[Asset statements]]: There are no special metacharacters.
    * Unquoted, metacharacters are backslash, and single and double quotes.
    * Double quoted, metacharacters are backslash and double quotes.
    * Single quoted, metacharacters are backslash and single quotes.  This turns off globbing.

* [[Environment variable statements]]: At sign ("@"), due to package path expansion.
    * Unquoted, metacharacters are backslash, at sign, and single and double quotes.
    * Double quoted, metacharacters are backslash, at sign, and double quotes.
    * Single quoted, metacharacters are backslash and single quotes.  No package expansion happens.

* `[[retrieve]]`: Open square bracket "[", due to "[package]" name expansion.
    * Unquoted, metacharacters are backslash, open square bracket, and single and double quotes.
    * Double quoted, metacharacters are backslash, open square bracket, and double quotes.
    * Single quoted, metacharacters are backslash and single quotes.  No "`[package]`" name happens.

* `[[command]]`: At sign ("@"), due to package path expansion.
    * Unquoted, metacharacters are backslash, at sign, and single and double quotes.
    * Double quoted, metacharacters are backslash, at sign, and double quotes.
    * Single quoted, metacharacters are backslash and single quotes.  No package expansion happens.


## Examples

In the following, the interest is in syntax.  Many examples are not practical; you hopefully don't have to deal with file names consisting of a single quote character.

### Unquoted values

Valid:

    set      foo=bar
    set      foo=
    set      foo=\\bar
    resource \"bar
    resource \'bar
    resource \'bar\"
    resource foo\'bar
    resource include/*.h

Invalid:

    resource \bar    # Invalid escape, «b» is not a metacharacter
    resource bar\    # Incomplete escape
    resource bar"    # Unbalanced quotes
    resource b"a"r   # Quotes in the middle
    resource bar'    # Unbalanced quotes
    resource b'a'r   # Quotes in the middle
    resource \ bar   # Invalid escape, whitespace is not a metacharacter


### Double quoted values

Valid:

    set      foo="bar"
    set      foo=""
    set      foo="bar baz"
    set      foo=" "
    resource "bar\\baz"
    resource "bar\"baz"
    resource "\""
    resource "bar'baz"
    resource "'"
    resource "include/*.h" # Note: this *will* glob C header files
    set      foo="\@bar"   # Escape of «@» is specific to variable statements.

    # Literal newlines allowed.
    set      foo="bar
    baz"

Invalid:

    resource """            # Unbalanced quotes.
    resource "bar\'baz"     # No escaping of single quotes.
    set      foo="bar\nbaz" # C-style escapes not handled (yet)


### Single quoted values

Valid:

    set      foo='bar'
    set      foo=''
    set      foo='bar baz'
    set      foo=' '
    resource 'bar\\baz'
    resource '\\'
    resource 'bar\'baz'
    resource '\''
    resource 'bar"baz'
    resource '"'
    resource 'include/*.h' # This will *not* glob C header files
    set      foo='bar@baz' # «@» would not be expanded.

    # Literal newlines allowed.
    set foo='bar
    baz'

Invalid:

    resource '''         # Unbalanced quotes
    resource 'bar\"baz'  # No escaping of double quotes
    set      foo='\@bar' # No escaping of «@»


# Command line

Treating the package definition syntax above as the basis, here are how various places in the command line handle escaping.

## Commands

For [[runtime use]], the only metacharacters are backslash and the "@" sign; everything else is passed through to the shell or program.  For example

    fig -- echo '"foo"'

will emit «`"foo"`» because the shell will not be involved and

    fig -- 'echo "foo"'

will emit «`foo`» because the shell will be involved.  Attempting to run

    fig -- echo '\"foo\"'

or

    fig --command-extra-args "\'foo\'"

will result in a syntax error because quotes are not metacharacters in this context.


## `--archive`/`--resource`

Asset option values are parsed as if they were inside double quotes.  If globbing is not desired, the values need to be surrounded by single quotes, e.g.

    fig --set variable=value --resource "'somepath/*'"

## `--set`/`--append`

The values are parsed identically to their [[package definition file]] syntax with the exception that an unquoted right-hand side is treated as if there were double quotes around it.

Thus, running

    fig --set 'foo=bar baz'

is equivalent to a file containing

    set foo="bar baz"

and, while a file containing

    set foo=bar\'baz

is valid, running

    fig --set "foo=bar\'baz"

results in a syntax error.
