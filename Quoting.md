# Preamble

Fig endeavors to make quoting and escaping simple, consistent, and follow the [Principle of Least Surprise](https://en.wikipedia.org/wiki/Principle_of_least_astonishment) (hereafter "PLS").  There are a few places where being consistent and following the PLS result in conflicts.

Quoting and escaping will be defined below in terms of the v1 grammar for [[Package definition files|Package definition file]], with command-line parsing described in ways that it differs from that.


# In a package definition file

Most values can appear as unquoted, double quoted, and single quoted.  For example, a simple resource can appear as any one of

    resource a-file.txt
    resource "a-file.txt"
    resource 'a-file.txt'

Unquoted and double quoted values act identically except that double quoted values allow whitespace and don't consider a single quote to be a metacharacter.  Single quoting a value disables most metacharacters and side-effects.

Escaping of metacharacters is done via backslashes ("\").  Escaping of a character that is not a metacharacter is a syntax error.  Due to the variety of [[expansions]], what the set of metacharacters is varies depends upon context; in general, backslash and one or both of single quote and double quote is considered a metacharacter.

For unquoted values, both single and double quote are considered metacharacters.  Context-specific metacharacters are in effect.

For double quoted values, single quotes are *not* metacharacters and it is a syntax error to escape one.  Context-specific metacharacters are in effect.

For single quoted values, *only* single quotes and backslash are metacharacters, regardless of context.

## Examples

### Unquoted values

Valid:

    resource bar
    resource \\bar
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

    resource "bar"
    resource "bar baz"
    resource "bar\\baz"
    resource "bar\"baz"
    resource "bar'baz"
    resource "include/*.h" # Note: this *will* glob C header files

Invalid:

    resource """         # Unbalanced quotes.
    resource "bar\'baz"  # No escaping of single quotes.
    resource "bar\nbaz"  # C-style escapes not handled (yet)


### Single quoted values

Valid:

    resource 'bar'
    resource 'bar baz'
    resource 'bar\\baz'
    resource 'bar\'baz'
    resource 'bar"baz'
    resource "include/*.h" # This will *not* glob C header files

Invalid:

    set foo='''         # Unbalanced quotes
    set foo='bar\"baz'  # No escaping of double quotes


# Command line

The `--set`/`--append` options appear to be simple: just match package definition syntax, but allow the unquoted variant to include whitespace.

    fig --set 'foo="bar baz"'
    fig --set 'foo=bar baz'
    fig --set "foo='bar baz'"

The problem is what to do about backslashes with unquoted right-hand-side: do they act like the unquoted or double-quoted statements in a package definition?

Then, given that, what to do about the quoting of commands or the `--command-extra-args` values?  What's the output of

    fig -- echo "'foo bar'"
