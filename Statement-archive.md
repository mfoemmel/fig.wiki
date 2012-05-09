# `archive`

An [[asset statement|Statements-asset]] that specifies an archive file (either a local
path or a URL) that is supposed to be incorporated into the package.  This is
different from a `[[resource|Statement-resource]]` in that the contents will be
extracted as part of installation.  Also unlike a
`[[resource|Statement-resource]]`, if the value is a local path, no file
globbing will be performed.

Can also be specified on the [[command-line]] via the `--archive` option.

## Syntax

    archive URL
    archive local/path
