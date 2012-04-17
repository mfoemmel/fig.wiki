# Environment Variables that affect Fig

You *must* set `FIG_REMOTE_URL` for Fig to work.  All others are optional.

See [[environment variable statements|Statements-environment-variable]] for
environment variables that affect your stuff.


## Package storage

### `FIG_REMOTE_URL`

URL for the remote repository.

### `FIG_HOME`

Path of local repository cache. Defaults to `$HOME/.fighome`.


## File transfer

### `FIG_REMOTE_LOGIN`

Required for `--login`, unless `$HOME/.netrc` is configured.

### `FIG_REMOTE_USER`

Required for `--login`, unless `$HOME/.netrc` is configured.

### `FIG_FTP_THREADS`

Optional - Size of FTP session pool. Defaults to 16.
