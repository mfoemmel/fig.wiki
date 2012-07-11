# `archive`

An [[asset statement|asset statements]] that specifies an archive file (either
a local path or a URL) that is supposed to be incorporated into the package.
This is different from a `[[resource]]` in that the contents will be extracted
as part of installation.  Also unlike a `[[resource]]`, if the value is a local
path, no file globbing will be performed.

Can also be specified on the [[command-line]] via the `--archive` option.

## Syntax

    archive URL
    archive local/path

## **WARNING**

All paths are treated as relative to the current directory, even if you think
it's absolute.  I.e., on a \*nix-like system,

    archive /usr/share/dict/words.gz

will be treated as `$PWD/usr/share/dict/words.gz`.
