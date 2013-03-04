# `config`

A grouping of statements that specifies dependencies, runtime environment, and
default commands.  For all packages, there needs to be a configuration named
"default" or you will always have to specify a configuration on the
command-line or in an `[[include]]` statement when referring to the package.

Statement order within a `config` block is significant (with the exception of
[[overrides|override]] and the `[[command]]` statement), e.g. the order that a
series of `[[add]]` statements is in will determine the order that the
directories end up in in a PATH-like variable.

Contained statement types: [[environment variable|environment variable
statements]], `[[command]]`, `[[include]]`, `[[include-file]]`, and
`[[override]]`.  Only one `[[command]]` is allowed.

# Syntax

In a [[package definition file]]:

    config name
        [[override]] ...
        [[set]] ...
        [[add]] ...
        [[include]] ...
        [[include-file]] ...    # With the [[v2 grammar]].
        [[command]] ...
    end

The name of a `config` block may only consist of alphanumerics, underscore,
hyphen, and period, as described in [[package descriptor]], and cannot be
[[quoted or escaped|v1 grammar quoting]].

Blocks may not be nested.  If you wish to incorporate the effects of one
configuration into another, use an `[[include]]` statement.

There is no difference in syntax between the [[v0|v0 grammar]] and [[v1|v1
grammar]] grammars.  The [[v2 grammar]] allows `[[include-file]]` statements.

There is no representation of this statement type on the [[command-line]], but
all values specified by
`--set`/`--append`/`--include`/`--include-file`/`--override` options are put
into an in-memory default configuration.
