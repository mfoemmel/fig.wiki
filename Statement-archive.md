# `archive`

Specifies an archive file (either a local path or a URL) that is supposed to be
incorporated into the package.  This is different from a
[[Statement-resource|`resource`]] in that the contents will be extracted as
part of installation.  Also unlike a [[Statement-resource|`resource`]], if the
value is a local path, no file globbing will be performed.

## Syntax

    archive URL
    archive local/path
