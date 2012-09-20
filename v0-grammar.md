# The v0 grammar

This matches the original grammar for Fig.  It has a number of limitations
addressed in the [[v1 grammar]].  In particular, except for `[[command]]`
statements, values cannot contain whitespace.  Also, no statements can contain
the comment delimiter, even escaped.

# Simplified representation

A quick summary of the v0 grammar:

    # Shell/Awk/Perl/Ruby/etc.-like comments
    #
    # Newlines are not treated differently from any other whitespace other than
    # for terminating comments.  For a file that contains no comments, all
    # newlines could be substituted with space characters and Fig will parse it
    # identically.
    #
    # Order of statements at the file level is NOT significant, except for the
    # grammar statement, which has to be the first statement in a file and
    # cannot appear anywhere other than as the first statement.

    # If the grammar statement is not present, then the v0 grammar is assumed.
    grammar v0

    resource [path | URL]
    archive  [path | URL]

    retrieve VARIABLE->relative/path/to/directory

    config name
        # Order of statements within a config IS significant (except for
        # overrides).
        set VARIABLE=value
        add VARIABLE=value
        override package/version
        include package/version:config
        command "echo some command to run"
    end

The `package/version:config` in the `[[include]]` and `package/version` in the
`[[override]]` above are [[package descriptors|package descriptor]].

See [[package definition file]] for more.
