# `retrieve`

Specifies where, relative to the current directory, to copy files from packages
when an environment variable is expanded.

## Syntax

    retrieve VARIABLE->some/path

Note that there is no whitespace allowed around the "`->`".

The value of the retrieve (the right-hand side of "`->`") is subject to
[[substitution of the package name|Expansion-retrieve]].

## Reason for existence

Fig would prefer to keep the files for all dependencies in the local repository
and have your code find the actual locations via environment variables.  The
reason that this kind of statement exists is to support tools that manage their
own runtime environments, e.g. IDEs.  If you have no need for such programs,
then you don't need this kind of statement.  If you are in such a situation,
you will need to point your program configuration to the correct locations
within your project directory and you will want to periodically do:

    cd base/directory/for/project
    fig --update

## Conditions in which statement will be processed

For a retrieve to do anything, Fig must be doing an update, i.e. `--update` or
`--update-if-missing` was specified on the [[command-line]].

Furthermore, the [[environment variable|Statements-environment-variable]] that
it refers to must be manipulated in a way that requires [[variable
expansion|Expansion-variable]].

If nothing uses the environment variable indicated by the statement, the
statement will have no effect.  So, given a [[base package|Package-Base]] like

    # No retrieving done.
    retrieve CLASSPATH->some/path/to/copy/jar/files/to
    config default
        set FOO=BAR
        add WHATEVER=some/path
    end

no copying will happen because no manipulation of the CLASSPATH environment
variable is done.

Even if the variable is referenced, the statement will have no effect if the
variable doesn't require any expansion, which is always the case within a
package with no prerequisites, e.g.

    # Not going to do any copying here, either.
    retrieve CLASSPATH->some/path/to/copy/jar/files/to
    config default
        set CLASSPATH=whatever
    end

The simplest form of a retrieve that will actually do something looks like
the following.  You need to have a prerequisite package that manipulates the
variable in a way that requires expansion:

    config default
        add CLASSPATH=@/some.jar
    end

And then you need to depend upon that:

    retrieve CLASSPATH->from-dependent
    config default
        include prerequisite/1
    end

Also, only retrieve statements in the [[base package|Package-Base]] will have
any effect.  So, if you have a package "prerequisite" with the following

    retrieve CLASSPATH->from-prerequisite
    config default
        set CLASSPATH=@/whatever
    end

and a [[base package|Package-Base]] like

    config default
        include prerequisite/1
    end

then no copying will take place despite the CLASSPATH variable being set.
