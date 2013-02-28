# Environment Variables that affect Fig

These are the environment variables that affect Fig.  See [[environment
variable statements]] for environment variables that affect your stuff.

You must either set `FIG_REMOTE_URL` or have a value for "default
FIG_REMOTE_URL" in your local [[configuration]].  All other variables are
optional.


# Package storage

## `FIG_REMOTE_URL`

URL for the remote repository.

## `FIG_HOME`

Path of local repository cache. Defaults to `$HOME/.fighome`.


# File transfer

## `FIG_USERNAME`

Required for SFTP, or FTP with `--login`, unless `$HOME/.netrc` is configured.

## `FIG_PASSWORD`

Required for SFTP, or FTP with `--login`, unless `$HOME/.netrc` is configured.

## `FIG_FTP_THREADS`

Optional - Size of FTP session pool. Defaults to 16.


# Running programs

## `SHELL` and `ComSpec`

When [[running an external program|runtime use]], Fig uses the value of
`ComSpec` on Windows and `SHELL` elsewhere.

## `FIG_SVN_EXECUTABLE` and `FIG_GIT_EXECUTABLE`

When publishing, Fig attempts to discover information from Subversion and Git.
By default, it will try to run "svn" and "git", meaning that those program will
need to be in your `PATH`, but you can set these variables to alternate
locations or to the empty string to turn off support for that specific VCS.
