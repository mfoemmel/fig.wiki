# Installing/Updating

Updates happen by specifying `--update` or `--update-if-missing` on the
[[command line|Command-line]].

In order to use a package, it has to exist in the local repository
(`[[$FIG_HOME|Environment-variables]]`).  If you start with a fresh environment
and simply run

    fig package/version:config -- echo foo

you're going to get a failure.  You need to tell Fig that it can do downloads

    fig --update-if-missing package/version:config -- echo foo

Also, [[retrieves|Statement-retrieve]] won't happen without including
`--update` or `--update-if-missing` on the [[command line|Command-line]], even
if the package exists in the local repository.
