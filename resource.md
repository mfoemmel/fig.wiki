# `resource`

An [[asset statement|asset statements]] that specifies either a URL or a local
path (that will have file globbing performed on it) that is supposed to be
incorporated into the package.  This is different from an `[[archive]]` in that
the contents will not be extracted as part of installation.  If the value is a
local path, then file globbing will be performed on it, allowing you to do
things like include all jar files below a directory, e.g. "`resource
jars/**/*.jar`".

Can also be specified on the [[command-line]] via the `--resource` option.

## Syntax

    resource URL
    resource local/path

## **WARNING**

All paths are treated as relative to the current directory, even if you think
it's absolute.  I.e., on a \*nix-like system,

    resource /usr/share/dict/words.gz

will be treated as `$PWD/usr/share/dict/words`.
