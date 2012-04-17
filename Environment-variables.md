# Environment Variables

You *must* set `FIG_REMOTE_URL` for Fig to work.  All others are optional.


## Package storage

### `FIG_REMOTE_URL`

Required for operations involving the remote repository.

### `FIG_HOME`

Location of local repo cache. Defaults to `$HOME/.fighome`.


## File transfer

### `FIG_REMOTE_LOGIN`

Required for `--login`, unless `$HOME/.netrc` is configured.

### `FIG_REMOTE_USER`

Required for `--login`, unless `$HOME/.netrc` is configured.

### `FIG_FTP_THREADS`

Optional - Size of FTP session pool. Defaults to 16.
