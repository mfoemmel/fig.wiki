# `include-file`

Acts like an `[[include]]` of an unpublished [[package definition file]].

The details of this are still considered experimental.  Interactions of
`[[retrieve]]`s and [[asset statements]] may change.

# Syntax

    grammar v2
    config something
        include-file 'some path':config
    end

The path is required.  The config is optional; as per `[[include]]`, it
defaults to "default".

If the path is relative, it is relative to the location of including [[package
definition]].  If [[quoting|v1 grammar quoting]] is necessary, the quotes go
around the path only and not the config name.  For absolute paths on Windows,
quoting is required:

    grammar v2
    config something
        include-file 'C:/Some/Path/whatever.fig'
    end

Can also be specified on the [[command-line]] via the `--include-file` option.

Introduced in the [[v2 grammar]].

# Publishing

Packages that use this statement cannot be published.

# Retrieves

Note that `[[retrieve]]`s will not be triggered by [[environment variable
statements]] in [[package definition files|package definition file]] loaded by
this statement because the package is [[unnamed|named vs unnamed packages]].
