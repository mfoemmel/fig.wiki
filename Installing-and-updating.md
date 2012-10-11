# Installing/Updating

Initial installation and updates happen by specifying `--update`/`-u` or
`--update-if-missing`/`-m` on the [[command line|Command-line]].

In order to use a package, it has to exist in the local repository
(`[[$FIG_HOME|Environment-variables]]`).  If you start with a fresh environment
and simply run

    fig package/version:config -- echo foo

you're going to get a failure.  You need to tell Fig that it can do downloads

    fig --update-if-missing package/version:config -- echo foo

Once you've got the packages in your local repository, you don't have to use
one of the update options.

On the other hand, [[retrieves|retrieve]] won't happen without doing updates,
even if the package exists in the local repository.

In terms of observed environment, there is *no* difference between `--update`
and `--update-if-missing` unless someone used `--force` with `--publish`.
Without the `--force`, barring any file corruption, there will be no difference
between the local and remote repository versions of any downloaded package
versions.  With `--update`, unnecessary re-downloading of the same data for a
given package will happen (again assuming someone did not overwrite the remote
version of the package).

Note that `--update` **always** contacts the remote repository due to having to
look for forced publishes.  If you've used `--publish-local`, you will get a
failure when to trying to use your published package from another local working
directory; just use `--update-if-missing`/`-m` instead.
