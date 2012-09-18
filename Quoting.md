Attempting to make things simple, consistent, and follow the Principle of Least Surprise (PLS).

Quoted expression contexts:

* In package definition
    * Unquoted
    * Double quoted
    * Single quoted
* Command line


In package definition
=====================

Unquoted and double quoted expressions behave identically except that single quotes need to be escaped when unquoted.

Unquoted
--------

Valid:

    set foo=bar
    set foo=
    set foo=\\bar
    set foo=\"bar
    set foo=\'bar
    set foo=@bar
    set foo=\@bar   # Escape of «@» is specific to variable statements.
    set foo=\'bar\"

Invalid:

    set foo=\bar    # Invalid escape: «b»
    set foo=bar\    # Incomplete escape
    set foo=bar"    # Unbalanced quotes
    set foo=b"a"r   # Quotes in the middle
    set foo=bar'    # Unbalanced quotes
    set foo=b'a'r   # Quotes in the middle
    set foo=\ bar   # Invalid escape of whitespace


Double quoted
-------------

Valid:

    set foo="bar"
    set foo=""
    set foo=" "
    set foo="bar baz"
    set foo="bar\\baz"
    set foo="bar\"baz"
    set foo="bar'baz"
    set foo="@bar"
    set foo="\@bar"     # Escape of «@» is specific to variable statements.

    # Literal newlines allowed.
    set foo="
    "

Invalid:

    set foo="""         # Unbalanced quotes.
    set foo="bar\'baz"  # No escaping of single quotes. (PLS violation?)
    set foo="bar\nbaz"  # C-style escapes not handled (yet)


Single quoted
-------------

Valid:

    set foo='bar'
    set foo=''
    set foo=' '
    set foo='bar baz'
    set foo='bar\\baz'  # PLS Note: shell would treat as two backslashes
    set foo='bar\'baz'  # PLS Note: shell would consider this a syntax error
    set foo='bar"baz'
    set foo='bar@baz'   # «@» would not be expanded.

    # Literal newlines allowed.
    set foo='
    '

Invalid:

    set foo='''         # Unbalanced quotes
    set foo='bar\"baz'  # No escaping of double quotes
    set foo='\@bar'     # No escaping of «@»



Command line
============

The `--set`/`--append` options appear to be simple: just match package definition syntax, but allow the unquoted variant to include whitespace.

    fig --set 'foo="bar baz"'
    fig --set 'foo=bar baz'
    fig --set "foo='bar baz'"

The problem is what to do about backslashes with unquoted right-hand-side: do they act like the unquoted or double-quoted statements in a package definition?

Then, given that, what to do about the quoting of commands or the `--command-extra-args` values?  What's the output of

    fig -- echo "'foo bar'"


Miscellaneous
=============

Cannot break:

    command "/bin/bash -c 'CHROME_VERSION_EXTRA=DRW Chromium --user-data-dir=$HOME/.config/drw-chromium --disable-translate --no-first-run --disable-sync --disable-backing-store-limit'"
