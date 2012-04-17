# `config`

A grouping of statements that specifies dependencies, runtime environment, and
default commands.  For all packages, there must either be a configuration named
"default" or you will always have to specify a configuration on the
command-line or in an `[[include|Statement-include]]` statement.

Statement order within a `config` block is significant, e.g. the order that a
series of `[[add|Statement-add]]` statements is in will determine the order
that the directories end up in in a PATH-like variable.

Contained statement types: `[[add|Statement-add]]`,
`[[append|Statement-append]]`, `[[command|Statement-command]]`,
`[[include|Statement-include]]`, `[[path|Statement-path]]`, and
`[[set|Statement-set]]`.

## Syntax

    config something
        set ...
        add ...
        include ...
        command ...
    end

May not be nested.  If you wish to incorporate the effects of one configuration
into another, use an `[[include|Statement-include]]` statement.
