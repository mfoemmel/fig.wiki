# `command`

Specifies a default command to be run for a given `[[config|Statement-config]]`
when no command is given on the command-line.

    config default
        command "echo Hello there."
    end

Cannot be specified outside of a `[[config|Statement-config]]` statement.
There may not be multiple commands within a given
`[[config|Statement-config]]`.

You can use the `--command-extra-args` option to add parameters to the command.
For example, given the above package declaration, if you were to run `fig
--command-extra-args It is a nice day.`, you would get "Hello there. It is a
nice day." as output.

## Syntax

    config something
        command "command-line"
    end

The command-line must be specified in double quotes and cannot contain double
quotes.

Package names preceded by at signs ("@") [[will be
expanded|Expansion-command-line]] to the base directory of that package.  For
example, given

    config something
        command "echo blah@foo/whatever"
    end

the "@foo" will be replaced with the directory where Fig has the foo package
stored.

Due to Fig internals, the command-line will be split on whitespace and
reassembled with single spaces, so you can't get a whitespace character into
your program.
