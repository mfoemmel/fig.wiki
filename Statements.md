# Package Statement Descriptions

One point of frequent confusion revolves around which statements are concerned
with publishing packages, and which are for downloading packages and otherwise
modifying the Fig environment.  The same Fig file can contain both publish
(e.g., `append`, `resource`) and download (e.g., `include`) statements, but you
may not want to use the same dependency file for both publishing a package and
specifying that same package's dependencies, since for example its "build-time"
dependencies may differ from its "include-time" dependencies.  Multiple config
sections may be helpful in organizing these concerns.

## `add`

Specifies a value to be prepended to a `PATH`-like environment variable, e.g.
`CLASSPATH` for Java.  Does not include the delimiter within the variable, just
the component value.

### Syntax

    config something
        add VARIABLE=value
    end

No whitespace is allowed around the equals sign.  The value cannot be empty.
No whitespace, semicolons, colons, double quotes, less-than signs, greater-than
signs, or pipe symbols are allowed in the value.  At sign ("@") and retrieve
variable substitution is done on the value.

## `append`

Synonym for `add`.  Note that, despite the name, the value will be prepended,
not appended.  (At the present time, there is no way to actually append a value
to a path variable.)

## `archive`

Specifies an archive file (either a local path or a URL) that is supposed to be
incorporated into the package.  This is different from a `resource` in that the
contents will be extracted as part of installation.  Also unlike a `resource`,
if the value is a local path, no file globbing will be performed.

### Syntax

    archive URL
    archive local/path

## `command`

Specifies a default command to be run for a given `config` when no command is
given on the command-line.

    config default
        command "echo Hello there."
    end

Cannot be specified outside of a `config` statement.  There may not be multiple
commands within a given `config`.

You can use the `--command-extra-args` option to add parameters to the command.
For example, given the above package declaration, if you were to run `fig
--command-extra-args It is a nice day.`, you would get "Hello there. It is a
nice day." as output.

### Syntax

    config something
        command "command-line"
    end

The command-line must be specified in double quotes and cannot contain double
quotes.

Package names preceded by at signs ("@") will be expanded to the base
directory of that package.  For example, given

    config something
        command "echo blah@foo/whatever"
    end

the "@foo" will be replaced with the directory where Fig has the foo package
stored.

Due to Fig internals, the command-line will be split on whitespace and
reassembled with single spaces, so you can't get a whitespace character into
your program.

## `config`

A grouping of statements that specifies what is to be done.  There must either
be a configuration named "default" or you will always have to specify a
configuration on the command-line.

### Syntax

    config something
        set ...
        add ...
        include ...
        command ...
    end

May not be nested.  If you wish to incorporate the effects of one configuration
into another, use an `include` statement.

## `include`

Can be used in two ways: to affect configurations and to declare package
dependencies.

### Pull one configuration into another

You can get the effects of one configuration in another by using the name of
the other configuration preceded by a colon:

    config a
        include :b
    end

    config b
        ...
    end

### Declare a package dependency

States that one package should be installed prior to the current one; can
specify a configuration in the other package.

    config default
        include somepackage/1.2.3:some_non_default_configuration
    end

Dependency version conflicts can be resolved by using `override` clauses.

Say you've got a "base-dependency" package.  Then, in the `package.fig` for
"middle-dependency-a" you have

    config default
        include base-dependency/1.2.3
    end

And in the `package.fig` for "middle-dependency-b" you have

    config default
        include base-dependency/3.2.1
    end

Finally, in the `package.fig` for the package you're working on you've got

    config default
        include middle-dependency-a
        include middle-dependency-b
    end

This will produce a conflicting requirement on "base-dependency".  Resolve this
by either matching the version of one dependency to another:

    config default
        include middle-dependency-a override base-dependency/3.2.1
        include middle-dependency-b
    end

Or specify the same version to both:

    config default
        include middle-dependency-a override base-dependency/2.2.2
        include middle-dependency-b override base-dependency/2.2.2
    end

Multiple `override` clauses can be specified in a single `include` statement.

### Syntax

    config something
        include package-descriptor [override package/version [...]]
    end

## `path`

Synonym for `add`.

## `resource`

Specifies either a URL or a local path (that will have file globbing performed
on it) that is supposed to be incorporated into the package.  This is different
from an `archive` in that the contents will not be extracted as part of
installation.  If the value is a local path, then file globbing will be
performed on it, allowing you to do things like include all jar files below a
directory, e.g. "`resource jars/**/*.jar`".

### Syntax

    resource URL
    resource local/path

## `retrieve`

Specifies where, relative to the current directory, to copy files from packages
when an environment variable is modified.

### Syntax

    retrieve VARIABLE->some/path

Note that there is no whitespace allowed around the "`->`".

### Reason for existence

Fig would prefer to keep the files for all dependencies in the local repository
and have your code find the actual locations via environment variables.  The
reason that this kind of statement exists is to support tools that manage their
own runtime environments, e.g. IDEs.  If you have no need for such programs,
then you don't need this kind of statement.  If you are in such a situation,
you will need to point your program configuration to the correct locations
within your project directory and you will want to periodically do:

    cd base/directory/for/project
    fig --update

### Conditions in which statement will be processed

For a retrieve to do anything, the environment variable that it refers to must
be manipulated in a way that requires variable expansion.

If nothing uses the environment variable indicated by the statement, the
statement will have no effect.  So, given a package.fig like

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

The simplest form of a retrieve that will actually execute something looks like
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

Also, only retrieve statements in the base package (whether the package.fig in
the current directory or from a package descriptor specified on the command
line) will have any effect.  So, if you have a package "prerequisite" with the
following

    retrieve CLASSPATH->from-prerequisite
    config default
        set CLASSPATH=@/whatever
    end

and a package.fig in the current directory like

    config default
        include prerequisite/1
    end

then no copying will take place despite the CLASSPATH variable being set.

### Other

Substitution of the string "[package]" is done.

## `set`

Specifies the value of an environment variable.  Unlike `add`/`append`/`path`,
this is the complete value.

### Syntax

    config something
        set VARIABLE=value
    end

No whitespace is allowed around the equals sign.  The value can be empty.  No
whitespace is allowed in the value.  At sign ("@") and retrieve variable
substitution is done on the value.
