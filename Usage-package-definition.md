# Package definition

The definition of a package for Fig is done using a file (by default
`package.fig`) with a simple language.  Comments consist of an octothorpe
("`#`") though end of line.  At the top level of a file, you can put
[[asset|Statements-asset]] or `[[retrieve|Statement-retrieve]]` statements and
`[[config|Statement-config]]` blocks.  At this level, order of statements is
not significant.  A `[[config|Statement-config]]` block can contain
[[environment variable|Statements-environment-variable]],
`[[include|Statement-include]]` and `[[command|Statement-command]]` statements;
order of statements within `[[config|Statement-config]]` blocks is significant.

A simple (nonsensical) example `package.fig` file that contains one of each
kind of statement:

    archive path/somefile.tar.gz
    resource foo/*.jar
    retrieve LOCATION_VARIABLE->some-relative-directory-path/[package]
    config default
        set VARIABLE=value
        add CLASSPATH=foo.jar
        include dependency/1.2.3 override indirect-dependency/4.5.6
        command "echo foo"
    end

## Package contents

You tell Fig what to include in your package using [[asset
statements|Statements-asset]] (`[[resource|Statement-resource]]` and
`[[archive|Statement-archive]]`).  The primary difference between the two is
that the contents of the files referenced by `[[archive|Statement-archive]]`
statements are extracted upon installation.  Thus, given a `package.fig` file
containing the statements

    archive path/somefile.tar.gz
    resource foo/*.jar

the bundled up package will contain all of the jar files in the `foo/`
subdirectory of the current directory and the `somefile.tar.gz` archive.  When
package is installed, the jar files will be in a `foo` subdirectory of the
package directory and the `somefile.tar.gz` contents will be extracted.

If multiple archives contain the same file, one version will end up overwriting
the other.  There are no guarantees as to which version of a file will be the
last one written.

### Caveat

In the current repository format, archives in a package are stored in a single
flat directory.  This means that if the last component of the path for an
`[[archive|Statement-archive]]` statement or a URL for a
`[[resource|Statement-resource]]` statement are not unique, you will run into
problems.  In a `package.fig` file containing:

    archive a-path/somefile.tar.gz
    archive another-path/somefile.tar.gz
    archive http://example/some/path/somefile.tar.gz
    resource ftp://whatever/foo/bar/somefile.tar.gz

all of the files would end up clobbering each other.  Fig actually checks for
this situation and will prevent publishing such a package, but it's something
you need to look out for.  Note that local resources with different paths are
fine:

    resource something/somefile.tgz
    resource wherever/somefile.tgz

## Declaring dependencies

You declare dependencies using `[[include|Statement-include]]` statements.

## Specifying runtime environment

You declare the environment via [[environment
variable|Statements-environment-variable]] and
`[[retrieve|Statement-retrieve]]` statements.

## Default commands

If a command to run is not given on the `fig` command-line, the command in a
`[[command|Statement-command]]` statement is executed.

## Where to put the contents of a depended upon package

If you need to get the contents of a package in a location outside of the
repository, you use a `[[retrieve|Statement-retrieve]]` statement.
