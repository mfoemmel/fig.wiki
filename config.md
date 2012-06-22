# `config`

A grouping of statements that specifies dependencies, runtime environment, and
default commands.  For all packages, there must either be a configuration named
"default" or you will always have to specify a configuration on the
command-line or in an `[[include]]` statement.

Statement order within a `config` block is significant (with the exception of
[[overrides|override]]), e.g. the order that a series of `[[add]]` statements
is in will determine the order that the directories end up in in a PATH-like
variable.

Contained statement types: [[environment variable|environment variable
statements]], `[[command]]`, `[[include]]`, and `[[override]]`.  Only one
`[[command]]` is allowed.

## Syntax

    config something
        set ...
        add ...
        override ...
        include ...
        command ...
    end

May not be nested.  If you wish to incorporate the effects of one configuration
into another, use an `[[include]]` statement.
