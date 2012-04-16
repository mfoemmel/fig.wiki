# `config`

A grouping of statements that specifies what is to be done.  There must either
be a configuration named "default" or you will always have to specify a
configuration on the command-line.

## Syntax

    config something
        set ...
        add ...
        include ...
        command ...
    end

May not be nested.  If you wish to incorporate the effects of one configuration
into another, use an `[[include|Statement-include]]` statement.
