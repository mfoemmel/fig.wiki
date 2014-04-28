# `archive`

An [asset statement](asset statements) that specifies an archive file (either a
local path or a URL) that is supposed to be incorporated into the package.
This is different from a <code>[resource](resource)</code> in that the contents
will be extracted as part of installation.

Can also be specified on the [command-line](command-line) via the `--archive`
option.

See [asset statement](asset statements) for more on how this works.

# Syntax

The syntax in a [package definition file](package definition file) is

    archive URL
    archive local/path

On the [command-line](command-line), the syntax is

    fig --archive URL ...
    fig --archive local/path ...

Full syntax details in [asset statements](asset statements).
